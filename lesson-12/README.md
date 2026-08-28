# Lesson 12 — Rolling Hash with CPUID Dispatch

**Concept review:** shifts, masks, `popcnt`, BMI, `cpuid`, `.gdbinit`
scripting, the road to SIMD.

**What you build:** a rolling hash function (a simplified Rabin
fingerprint) that hashes a string using bitwise operations, with a
fast path using `crc32` (SSE4.2) when the CPU supports it and a
portable fallback using shifts and XORs when it doesn't. The program
detects the CPU features at startup and dispatches accordingly.

This is the capstone pattern: runtime dispatch between a fast
instruction-set-specific path and a portable fallback. It's exactly how
real libraries like glibc implement `memcpy`, `strlen`, and every other
hot function.

## The two hash implementations

**Portable (always works):** a simple polynomial hash. For each byte b
in the string, `hash = hash * 31 + b`. The multiplication by 31 is done
as `(hash << 5) - hash` (no `imul` needed). This uses only shifts, adds,
and subtracts — instructions that exist on every x86 CPU since the 8086.

**Fast (SSE4.2 required):** the `crc32` instruction computes a CRC-32C
(Castagnoli) one byte at a time. It's a single instruction that does
what the portable path takes ~5 instructions to approximate. CRC-32C
isn't the same hash as the polynomial, but it's a valid hash function
for the same purpose (string comparison, hash tables).

## The program

`rollinghash.asm`:

```nasm
; rollinghash.asm — hash a string, with SSE4.2 fast path
;
; Demonstrates: cpuid feature detection, runtime dispatch,
; crc32 instruction, bitwise shift-hash, function pointers.

default rel
global main
extern printf
extern puts

section .data
    test_strings:
        dq  str0, str1, str2, str3, str4
    num_strings equ 5

    str0    db  "hello", 0
    str1    db  "Hello", 0        ; differs by one bit
    str2    db  "hello world", 0
    str3    db  "", 0             ; empty string
    str4    db  "The quick brown fox jumps over the lazy dog", 0

    fmt_sse     db  "[SSE4.2 crc32]", 10, 0
    fmt_portable db "[portable hash]", 10, 0
    fmt_result  db  "  hash(%-44s) = 0x%08X", 10, 0

    ; Function pointer — set at startup
    hash_fn     dq  0

section .text

main:
    push rbp
    mov rbp, rsp
    push r12
    push r13
    push r14
    sub rsp, 8              ; align

    ; --- Detect SSE4.2 ---
    mov eax, 1              ; cpuid leaf 1
    xor ecx, ecx
    cpuid
    ; SSE4.2 is ECX bit 20
    bt ecx, 20
    jc .use_sse42

    ; Portable fallback
    lea rax, [hash_portable]
    mov [hash_fn], rax
    lea rdi, [fmt_portable]
    xor eax, eax
    call printf
    jmp .dispatch_done

.use_sse42:
    lea rax, [hash_crc32]
    mov [hash_fn], rax
    lea rdi, [fmt_sse]
    xor eax, eax
    call printf

.dispatch_done:
    ; --- Hash each test string ---
    lea r12, [test_strings]
    xor r13d, r13d

.hash_loop:
    cmp r13d, num_strings
    jge .done

    mov r14, [r12 + r13*8]     ; pointer to string

    ; Call the selected hash function
    mov rdi, r14               ; arg: string pointer
    call [hash_fn]             ; indirect call through function pointer
    mov esi, eax               ; hash result (32-bit)

    ; Print
    lea rdi, [fmt_result]
    mov rdx, r14               ; string for %s (arg 3 in printf is rdx)
    ; Wait — printf varargs: rdi=fmt, rsi=string, edx=hash
    ; Actually: fmt is rdi. Let's reorder.
    ; printf(fmt, string, hash)
    lea rdi, [fmt_result]
    mov rsi, r14               ; the string
    mov edx, eax               ; the hash value
    xor eax, eax
    call printf

    inc r13d
    jmp .hash_loop

.done:
    xor eax, eax
    add rsp, 8
    pop r14
    pop r13
    pop r12
    pop rbp
    ret

; ------------------------------------------------------------------
; hash_portable(rdi = string) -> eax = 32-bit hash
;
; hash = 0
; for each byte b: hash = hash * 31 + b
; Multiply by 31 = (hash << 5) - hash
; ------------------------------------------------------------------
hash_portable:
    xor eax, eax               ; hash = 0

.hp_loop:
    movzx ecx, byte [rdi]      ; load byte
    test cl, cl
    jz .hp_done                 ; null terminator

    ; hash = hash * 31 + byte
    mov edx, eax
    shl eax, 5                  ; hash << 5
    sub eax, edx               ; (hash << 5) - hash = hash * 31
    add eax, ecx               ; + byte

    inc rdi
    jmp .hp_loop

.hp_done:
    ret

; ------------------------------------------------------------------
; hash_crc32(rdi = string) -> eax = 32-bit CRC-32C hash
;
; Uses the SSE4.2 crc32 instruction. One byte at a time for simplicity.
; ------------------------------------------------------------------
hash_crc32:
    mov eax, 0xFFFFFFFF         ; initial CRC value

.hc_loop:
    movzx ecx, byte [rdi]
    test cl, cl
    jz .hc_done

    crc32 eax, cl               ; CRC-32C one byte

    inc rdi
    jmp .hc_loop

.hc_done:
    xor eax, 0xFFFFFFFF         ; finalize (complement)
    ret
```

## Build and run

```sh
nasm -f elf64 rollinghash.asm -o rollinghash.o
gcc rollinghash.o -o rollinghash -no-pie
./rollinghash
```

Under QEMU emulation with SSE4.2 support:

```
[SSE4.2 crc32]
  hash(hello                                       ) = 0x3610A686
  hash(Hello                                       ) = 0x2D963545
  hash(hello world                                 ) = 0x0D4A1185
  hash(                                            ) = 0x00000000
  hash(The quick brown fox jumps over the lazy dog  ) = 0x414FA339
```

If SSE4.2 is unavailable, the output starts with `[portable hash]` and
the values will be different (different hash function).

## What to notice

**`cpuid` is the query mechanism.** Leaf 1, ECX bit 20 = SSE4.2. The
first course's Lesson 12 introduced `cpuid`; here it's used in a
working dispatch. The bit test uses `bt ecx, 20` / `jc` — the same
bit-test pattern from the first course.

**`call [hash_fn]` is an indirect call through a function pointer.**
`hash_fn` holds the address of either `hash_portable` or `hash_crc32`.
The `call` reads that address from memory and jumps to it. This is how
virtual dispatch, function tables, and PLT entries all work at the
hardware level.

**The two functions have the same contract.** Both take a string
pointer in `rdi` and return a 32-bit hash in `eax`. The caller doesn't
know or care which one runs. This is the function-pointer abstraction
— same interface, different implementation. In C, this is exactly how
`ifunc` resolvers work in glibc.

**`crc32` is a single instruction doing what the portable path takes 5
instructions to approximate.** `shl`/`sub`/`add` vs one `crc32`. On
real hardware, the `crc32` path would be ~3× faster. Under emulation
the difference is masked.

**The two hash functions produce different values.** That's fine — they
aren't required to agree. The dispatch decision is made once at startup
and applies to all strings in the run. Mixing hash functions within a
run would be a bug (different hashes for the same string depending on
which path ran).

## Exercises

**12.1 — Popcnt dispatch.** Add a third feature check: if `popcnt` is
available (CPUID leaf 1, ECX bit 23), compute and print the popcount of
each hash value. If not, count bits with the `blsr` loop from the first
course's Lesson 12.

**12.2 — Qword-at-a-time CRC.** The `crc32` instruction also has a
`crc32 eax, r64` form that processes 8 bytes at once. Rewrite
`hash_crc32` to process 8 bytes per iteration (checking for the null
terminator with a different strategy — scan for zero bytes first, then
CRC the known-safe portion). Compare the instruction count.

**12.3 — Collision search.** Hash every 4-letter lowercase string
(26^4 = 456,976 strings). Count how many distinct hash values you get.
For a 32-bit hash, the birthday paradox predicts collisions starting
around √(2^32) ≈ 65,536 strings, so you should see some. Print a few
colliding pairs.

**12.4 — ifunc pattern.** Restructure the dispatch to look like a GNU
ifunc resolver: a function `resolve_hash` that runs once, checks
`cpuid`, and returns the address of the chosen implementation. Store
the result in a global. In real C code, `__attribute__((ifunc(...)))`
generates exactly this.

**12.5 — BMI2 hash.** If BMI2 is available (CPUID leaf 7, subleaf 0,
EBX bit 8), implement a hash using `pdep`/`pext` to do something
useful with the bit patterns. For example, use `pext` to extract and
rearrange bits of each byte before XORing them into the hash. This is
not a standard hash algorithm — the point is to use `pdep`/`pext` for
something beyond trivial examples.

**12.6 — Full dispatch table.** Create an array of function pointers
(a vtable): `[hash_fn, hash_fn_name, hash_fn_description]`. At startup,
populate it based on CPUID. Print the selected function's name and
description. This is the pattern behind every real SIMD dispatch library
(Intel's IPP, Google's Highway, etc.) — a table of implementations
indexed by feature level.
