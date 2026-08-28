# Lesson 09 — Command-Line Base Converter

**Concept review:** linking with `gcc`, calling `printf`/`scanf`/
`strtoul`, the PLT, `malloc`, the `main` signature, `argc`/`argv`.

**What you build:** a program that takes a number on the command line
and prints it in decimal, hexadecimal, octal, and binary. It uses
`strtoul` from libc to parse the input (which handles `0x` prefixes
automatically) and `printf` for decimal/hex/octal output. The binary
output is hand-rolled, since `printf` has no binary format specifier.

## Why this program

The first course showed you how to *call* `printf` and `malloc`. This
lesson uses those tools to build a complete command-line utility. You'll
handle `argc`/`argv`, detect errors from `strtoul`, and combine libc
calls with hand-written bit manipulation.

## The program

`baseconv.asm`:

```nasm
; baseconv.asm — print a number in four bases
;
; Usage: ./baseconv 255
;        ./baseconv 0xFF
;        ./baseconv 0777
;
; Demonstrates: main(argc, argv), strtoul, printf, argc checking,
; hand-rolled binary conversion using bit shifts.

default rel
global main
extern printf
extern strtoul
extern puts
extern exit

section .data
    usage       db  "usage: baseconv <number>", 0
    parse_err   db  "error: invalid number", 0
    fmt_dec     db  "dec: %lu", 10, 0
    fmt_hex     db  "hex: 0x%lX", 10, 0
    fmt_oct     db  "oct: 0%lo", 10, 0
    fmt_bin_hdr db  "bin: ", 0
    newline     db  10, 0

section .bss
    binbuf      resb 65         ; 64 bits + null terminator

section .text

main:
    push rbp
    mov rbp, rsp
    push r12                    ; will hold the parsed value
    push r13                    ; will hold argv

    mov r13, rsi                ; save argv

    ; Check argc >= 2
    cmp edi, 2
    jl .usage_exit

    ; Parse argv[1] with strtoul(str, &endptr, 0)
    ; Base 0 means auto-detect: 0x prefix = hex, 0 prefix = octal, else decimal
    mov rdi, [r13 + 8]         ; argv[1]
    xor esi, esi                ; endptr = NULL (we'll check differently)
    xor edx, edx               ; base = 0 (auto-detect)
    call strtoul

    ; strtoul returns 0 on failure with no way to distinguish from a real 0
    ; unless we check endptr. For simplicity, treat 0 as valid.
    mov r12, rax                ; save the parsed value

    ; Print decimal
    lea rdi, [fmt_dec]
    mov rsi, r12
    xor eax, eax
    call printf

    ; Print hex
    lea rdi, [fmt_hex]
    mov rsi, r12
    xor eax, eax
    call printf

    ; Print octal
    lea rdi, [fmt_oct]
    mov rsi, r12
    xor eax, eax
    call printf

    ; Print binary (hand-rolled)
    lea rdi, [fmt_bin_hdr]
    xor eax, eax
    call printf

    ; Convert to binary string
    mov rdi, r12
    call print_binary

    ; Newline
    lea rdi, [newline]
    call puts

    xor eax, eax               ; return 0
    pop r13
    pop r12
    pop rbp
    ret

.usage_exit:
    lea rdi, [usage]
    call puts
    mov edi, 1
    call exit

; ------------------------------------------------------------------
; print_binary — print 64-bit value in rdi as binary, no leading zeros
;
; Strategy: find the highest set bit, then shift and test from there
; down to bit 0. If the value is 0, just print "0".
; ------------------------------------------------------------------
print_binary:
    push rbx
    push r12

    mov rbx, rdi               ; the value
    lea r12, [binbuf]           ; output buffer

    ; Special case: 0
    test rbx, rbx
    jnz .find_msb
    mov byte [r12], '0'
    mov byte [r12 + 1], 0
    jmp .print_it

.find_msb:
    ; Find the position of the highest set bit using bsr
    bsr rcx, rbx               ; rcx = bit index of highest set bit (63..0)
    ; We'll iterate from bit rcx down to 0
    xor edx, edx               ; buffer index

.bit_loop:
    cmp ecx, -1                ; we go through bits 63..0 but started at bsr result
    jl .terminate               ; done when we go below 0 (ecx wraps or hits -1)
    bt rbx, rcx                ; test bit ecx of rbx
    jc .one
    mov byte [r12 + rdx], '0'
    jmp .next_bit
.one:
    mov byte [r12 + rdx], '1'
.next_bit:
    inc edx
    dec ecx
    cmp ecx, -1
    jge .bit_loop

.terminate:
    mov byte [r12 + rdx], 0    ; null-terminate

.print_it:
    lea rdi, [binbuf]
    xor eax, eax
    call printf

    pop r12
    pop rbx
    ret
```

## Build and run

```sh
nasm -f elf64 baseconv.asm -o baseconv.o
gcc baseconv.o -o baseconv -no-pie
./baseconv 255
./baseconv 0xFF
./baseconv 0777
./baseconv 42
./baseconv 0
```

Output for `./baseconv 255`:

```
dec: 255
hex: 0xFF
oct: 0377
bin: 11111111
```

Output for `./baseconv 42`:

```
dec: 42
hex: 0x2A
oct: 052
bin: 101010
```

## What to notice

**`argv` is an array of pointers.** `rsi` (the second argument to
`main`) points to an array of `char*` pointers. `[r13]` is `argv[0]`
(the program name), `[r13 + 8]` is `argv[1]` (the first argument).
Each pointer is 8 bytes (a qword) because this is 64-bit code.

**`strtoul` with base 0 is the most useful parsing function.** It
handles `0x` for hex, `0` for octal, and bare digits for decimal,
all automatically. The first course had you call `printf`; `strtoul`
is the input-side counterpart.

**`bsr` (bit scan reverse) finds the highest set bit.** This tells you
how many binary digits the number has. Without it, you'd have to shift
left 63 times to find the first 1. `bsr` is one instruction. The first
course covered `bsf`/`bsr` in Lesson 12.

**`bt` (bit test) checks one bit.** `bt rbx, rcx` tests bit number
`rcx` and puts the result in CF. Then `jc .one` branches on it. This
is cleaner than shifting and masking.

**`printf` has no binary format specifier.** `%d`, `%x`, `%o` exist,
but `%b` doesn't (even C23's `%b` is optional). This is why the binary
output is hand-rolled. Real programs face this kind of gap between what
the library gives you and what you need.

## Exercises

**9.1 — Proper error checking.** Use the `endptr` parameter of
`strtoul`: pass the address of a local qword as the second argument.
After the call, check that `*endptr == '\0'` (the parser consumed the
whole string). If not, print an error. Test with `./baseconv abc` and
`./baseconv 123abc`.

**9.2 — Multiple arguments.** Accept multiple numbers on the command
line (`./baseconv 10 255 0xFF`) and print the conversion for each.
Loop from `argv[1]` through `argv[argc-1]`.

**9.3 — 8-bit grouping.** Modify the binary output to insert a space
every 8 bits: `11111111 11111111` instead of `1111111111111111`. This
makes binary readable.

**9.4 — `malloc` a buffer.** Instead of using the fixed `binbuf` in
`.bss`, call `malloc(65)` at runtime, store the returned pointer, use
it, and call `free` when done. This is pointless for a fixed-size buffer
but practices the `malloc`/`free` pattern.

**9.5 — Two's complement display.** Add a `signed:` line that
interprets the value as signed 64-bit and prints it with `%ld`. For
values above 2^63 - 1, this will be negative. Test with
`./baseconv 0xFFFFFFFFFFFFFFFF` → signed: -1.

**9.6 — Reverse direction.** Write a second program, `parsebinary`,
that takes a binary string (`10101010`) on the command line and prints
the decimal value. Parse the string yourself, left to right, using
`shl rax, 1` / `or rax, bit_value`. Don't use `strtoul` for this one.
