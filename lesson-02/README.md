# Lesson 02 — Hex Dumper

**Concept review:** `db`/`dw`/`dd`/`dq`, `resb`, `equ`, `$`, operand
sizes, `mov` variants, `movzx`.

**What you build:** a program that takes a few bytes of data in `.data`,
converts each byte to its two-character hex representation in a buffer,
and prints the result. You're building a tiny `xxd`.

## The core problem

You have a byte, say `0xC7`. You need to produce two ASCII characters:
`'C'` and `'7'`. That means splitting the byte into its high nybble and
low nybble, then converting each 4-bit value (0–15) into the right ASCII
character.

The conversion table:

```
value:  0  1  2  3  4  5  6  7  8  9  A  B  C  D  E  F
ASCII: 30 31 32 33 34 35 36 37 38 39 41 42 43 44 45 46
```

For 0–9, add `'0'` (0x30). For 10–15, add `'A' - 10` (0x37). You pick
which with a comparison.

## The program

`hexdump.asm`:

```nasm
; hexdump.asm — convert bytes in .data to hex and print them
;
; Demonstrates: db vs dq, movzx, shr for nybble extraction,
; building an output buffer in .bss, and computing output length
; from input length.

default rel
global _start

section .data
    ; The bytes we'll dump. Change these to anything.
    payload     db  0xDE, 0xAD, 0xBE, 0xEF, 0x00, 0xFF, 0x42
    payload_len equ $ - payload

    ; Lookup table — avoids the branch for 0-9 vs A-F
    hex_chars   db  "0123456789ABCDEF"

section .bss
    ; Each input byte becomes 2 hex chars + 1 space, plus a newline at the end
    outbuf      resb payload_len * 3 + 1

section .text
_start:
    lea r12, [payload]          ; source pointer
    lea r13, [outbuf]           ; destination pointer
    lea r14, [hex_chars]        ; lookup table base
    xor r15, r15                ; index into payload

.convert_loop:
    cmp r15, payload_len
    jge .finish

    ; Load one byte from payload
    movzx eax, byte [r12 + r15]     ; zero-extend to 32 bits

    ; High nybble: shift right 4, mask is implicit (only 4 bits left)
    mov ecx, eax                    ; copy
    shr ecx, 4                      ; high nybble in cl (0..15)
    movzx ecx, byte [r14 + rcx]    ; look up the hex character
    mov [r13], cl                   ; store it

    ; Low nybble: mask off high bits
    and eax, 0x0F                   ; low nybble (0..15)
    movzx eax, byte [r14 + rax]    ; look up the hex character
    mov [r13 + 1], al               ; store it

    ; Space separator
    mov byte [r13 + 2], ' '

    add r13, 3                      ; advance output pointer
    inc r15                         ; next input byte
    jmp .convert_loop

.finish:
    ; Overwrite the last space with a newline
    mov byte [r13 - 1], 10

    ; Write the whole buffer at once
    mov rax, 1                      ; sys_write
    mov rdi, 1                      ; stdout
    lea rsi, [outbuf]
    mov rdx, payload_len * 3        ; 3 chars per byte (last space became \n)
    syscall

    mov rax, 60
    xor rdi, rdi
    syscall
```

## Build and run

```sh
nasm -f elf64 hexdump.asm -o hexdump.o
ld hexdump.o -o hexdump
./hexdump
```

Output:

```
DE AD BE EF 00 FF 42
```

## What to notice

**Lookup table vs branching.** The first course's way to convert a
nybble would be: compare against 10, branch to one `add` or another.
The lookup table (`hex_chars`) eliminates that branch entirely. You
compute the index, load the character, done. This is a pattern you'll
see everywhere in real code — replace a conditional with a table lookup.

**`movzx` matters.** `movzx eax, byte [addr]` loads one byte and
zero-extends it to 32 bits. If you wrote `mov al, [addr]` instead, the
upper bytes of `rax` would be whatever they were before — a stale-data
bug. The first course flagged this; now you're seeing it in a real
program where getting it wrong would produce garbage hex output.

**Building an output buffer.** Instead of calling `write` once per
character (like Lesson 01), this program builds the entire output string
in `.bss` and writes it in a single syscall. One syscall instead of
twenty-one. Always prefer this.

**`resb` reserves uninitialized memory.** The `outbuf` in `.bss`
doesn't cost any bytes in the binary on disk. The kernel zeroes it at
load time. `.data` bytes are stored in the file.

## Exercises

**2.1 — Lowercase hex.** Change the output to lowercase (`de ad be ef`)
by modifying only the lookup table. Nothing else in the program changes.

**2.2 — Address column.** Modify the output to look like `xxd`:
```
0000: DE AD BE EF 00 FF 42
```
You'll need to convert the offset (starting at 0) to four hex digits
using the same nybble-extraction technique. Put the `0000: ` prefix into
the output buffer before the hex bytes.

**2.3 — 16 bytes per line.** If the payload is longer than 16 bytes,
print 16 hex bytes per line with a newline, then continue. Adjust the
loop to track position within the current line. Test with a payload of
32+ bytes.

**2.4 — ASCII sidebar.** After the hex bytes on each line, print `  |`
followed by the printable ASCII characters (0x20–0x7E), with
non-printable bytes shown as `.`. This is the full `xxd` format. You'll
need a second pass over each 16-byte chunk to generate the ASCII column.

**2.5 — Dump itself.** Use `readelf -S hexdump` to find the offset and
size of the `.text` section in the ELF binary. Modify the program to
dump a range of its own code by pointing `payload` at `_start` and
computing the length. Note that `.text` is read-only, but `mov` reads
work fine — it's writes that would fault.
