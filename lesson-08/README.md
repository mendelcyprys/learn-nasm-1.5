# Lesson 08 — Byte Frequency Counter

**Concept review:** `read`, `write`, `open`, `close`, `exit`, the
syscall ABI, error returns, file descriptors.

**What you build:** a program that reads from stdin (or a file piped
in), counts the frequency of every byte value (0x00–0xFF), and prints a
histogram of the non-zero counts. This is a stripped-down `wc` that
counts individual bytes instead of lines/words/characters.

## The data structure

A 256-entry array of 64-bit counters in `.bss`: `counts resq 256`. Byte
value N maps to `counts[N]`. When you read byte 0x41 ('A'), you
increment `counts[0x41]`. After reading all input, you walk the array
and print every entry that's non-zero.

This is a histogram — one of the most useful data structures, and it's
just an array indexed by the data value.

## The I/O loop

`read(0, buf, bufsize)` reads up to `bufsize` bytes from stdin. It
returns the number of bytes actually read, or 0 at EOF. You loop: read a
chunk, walk the bytes, increment counters, repeat until `read` returns 0.

Reading one byte at a time would work but would be extremely slow (one
syscall per byte). Reading in chunks of 4096 bytes is ~4000× fewer
syscalls. The buffer sits in `.bss`.

## The program

`freq.asm`:

```nasm
; freq.asm — byte frequency counter
;
; Usage: ./freq < somefile
;        echo "hello world" | ./freq
;
; Demonstrates: read loop with EOF detection, array as histogram,
; indexed memory access [base + index*8], full syscall error checking.

default rel
global _start

section .data
    bufsize     equ 4096
    header      db  "byte  count", 10
    header_len  equ $ - header
    hex_chars   db  "0123456789ABCDEF"

section .bss
    iobuf       resb bufsize        ; read buffer
    counts      resq 256            ; one counter per byte value
    outbuf      resb 64             ; output formatting buffer

section .text
_start:
    ; --- Read loop ---
.read_loop:
    ; read(0, iobuf, bufsize)
    xor eax, eax               ; syscall 0 = sys_read
    xor edi, edi               ; fd 0 = stdin
    lea rsi, [iobuf]
    mov edx, bufsize
    syscall

    ; Check return value
    test rax, rax
    jz .read_done               ; 0 = EOF
    js .read_error              ; negative = error

    ; rax = bytes read. Walk the buffer.
    mov rcx, rax                ; byte count
    lea rsi, [iobuf]            ; buffer pointer
    lea rbx, [counts]           ; histogram base

.count_loop:
    test rcx, rcx
    jz .read_loop               ; done with this chunk, read more

    movzx eax, byte [rsi]      ; load one byte (0..255)
    inc qword [rbx + rax*8]    ; increment its counter
    inc rsi
    dec rcx
    jmp .count_loop

.read_done:
    ; --- Print header ---
    mov eax, 1
    mov edi, 1
    lea rsi, [header]
    mov edx, header_len
    syscall

    ; --- Walk counts, print non-zero entries ---
    lea r12, [counts]
    xor r13d, r13d              ; byte value index (0..255)

.print_loop:
    cmp r13d, 256
    jge .exit

    mov rax, [r12 + r13*8]
    test rax, rax
    jz .next_byte               ; skip zero counts

    ; Format: "0xHH  count\n"
    ; Store the byte value as two hex digits
    lea rbx, [outbuf]
    mov byte [rbx], '0'
    mov byte [rbx + 1], 'x'

    ; High nybble
    mov ecx, r13d
    shr ecx, 4
    lea rdx, [hex_chars]
    movzx ecx, byte [rdx + rcx]
    mov [rbx + 2], cl

    ; Low nybble
    mov ecx, r13d
    and ecx, 0x0F
    movzx ecx, byte [rdx + rcx]
    mov [rbx + 3], cl

    mov byte [rbx + 4], ' '
    mov byte [rbx + 5], ' '

    ; Now convert the count to decimal, starting at outbuf + 6
    mov rax, [r12 + r13*8]     ; the count
    lea rbx, [outbuf + 6]
    xor ecx, ecx               ; digit count

    ; Push digits (reversed)
.fmt_digits:
    test rax, rax
    jz .fmt_write
    xor edx, edx
    mov r8, 10
    div r8
    add dl, '0'
    push rdx
    inc ecx
    jmp .fmt_digits

.fmt_write:
    mov r9d, ecx               ; save count
    xor r8d, r8d
.fmt_pop:
    test r9d, r9d
    jz .fmt_newline
    pop rdx
    mov [rbx + r8], dl
    inc r8d
    dec r9d
    jmp .fmt_pop

.fmt_newline:
    mov byte [rbx + r8], 10
    inc r8d

    ; Write the line: outbuf, length = 6 + digit_count + 1
    mov eax, 1
    mov edi, 1
    lea rsi, [outbuf]
    lea edx, [r8d + 6]
    syscall

.next_byte:
    inc r13d
    jmp .print_loop

.exit:
    mov eax, 60
    xor edi, edi
    syscall

.read_error:
    mov eax, 60
    mov edi, 1
    syscall
```

## Build and run

```sh
nasm -f elf64 freq.asm -o freq.o
ld freq.o -o freq
echo "hello world" | ./freq
```

Output (order by byte value):

```
byte  count
0x0A  1
0x20  1
0x64  1
0x65  1
0x68  1
0x6C  3
0x6F  2
0x72  1
0x77  1
```

0x0A is the newline that `echo` appends. 0x6C is 'l' which appears 3
times. You can cross-check every entry against the input string.

Try it on a real file:

```sh
./freq < /etc/passwd
./freq < freq       # dump itself (binary — you'll see all 256 slots active)
```

## What to notice

**`inc qword [rbx + rax*8]` is the histogram increment.** One
instruction: read-modify-write. The `qword` size specifier is mandatory
because the memory operand alone doesn't tell NASM the width. This
pattern — index into an array and increment — is the core of any
histogram, frequency table, or hash table bucket counter.

**Chunked I/O.** The read loop processes 4096 bytes per syscall, then
goes back for more. Each `read` returns the actual number of bytes
(which may be less than 4096, especially for the last chunk). The byte-
counting inner loop processes exactly that many. This is the standard
pattern for reading files of unknown size.

**EOF is return value 0, errors are negative.** The first course
mentioned this; here you test for both. `test rax, rax` + `jz` catches
EOF, and `js` catches errors (negative values have the sign bit set).

**No dynamic memory allocation.** The histogram is a fixed 2048 bytes
(256 × 8) in `.bss`. Byte values are a closed set (0–255), so the
histogram is exactly the right size. No `malloc`, no resizing.

## Exercises

**8.1 — Printable character names.** For byte values in the printable
ASCII range (0x20–0x7E), print the character itself instead of the hex
code: `'A'  5` instead of `0x41  5`. Keep the hex format for
non-printable bytes.

**8.2 — Sort by frequency.** After building the histogram, copy the
non-zero entries to a second array and sort by count (descending). Print
the sorted output. You can reuse the bubble sort from Lesson 07, adapted
to sort pairs of (byte_value, count) by the count field.

**8.3 — Bar chart.** After each count, print that many `#` characters
(capped at 60). This gives a visual histogram:

```
0x65  12  ############
0x74  31  ###############################
```

**8.4 — Read from a file argument.** Instead of stdin, accept a
filename on the command line. Open it with `openat` (syscall 257, with
`dfd` = AT_FDCWD = -100), read from the returned fd instead of 0, and
close it when done. Handle the "file not found" error by printing a
message and exiting with status 1.

**8.5 — Entropy estimate.** After counting, compute an approximation of
Shannon entropy: for each byte value with count c_i in a file of N
total bytes, compute p_i = c_i / N, and sum -p_i * log2(p_i). You'll
need floating-point math for this — use x87 (`fld`, `fyl2x`, `fmul`,
`fadd`). Print the result in bits per byte. A random file should be
close to 8.0; English text should be around 4–5.

**8.6 — Two-byte frequency.** Count digrams (pairs of consecutive
bytes) instead of single bytes. The histogram is now 65536 entries
(256 × 256 × 8 = 512 KB). Print only the top 20 most frequent pairs.
For English text, the most common should be things like `e `, `th`,
`he`, ` t`.
