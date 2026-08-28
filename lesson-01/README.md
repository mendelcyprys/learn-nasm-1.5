# Lesson 01 — Countdown

**Concept review:** sections, `mov`, `syscall`, register sizes.

**What you build:** a program that prints `5 4 3 2 1 0` followed by a
newline. No loops — six explicit `write` syscalls. The point is to get
your hands back on the toolchain and see how data layout and `write`
interact when you have to print *different* things each time.

## Why no loop

The first course already taught loops. This program is about something
different: converting a number in a register to a character you can
print. `write` sends bytes from memory — not register values. So to
print the digit `5` you need the byte `0x35` (ASCII '5') sitting in
memory somewhere.

The simplest approach: put all the digit characters in `.data` ahead of
time, and point `write` at the right one each time. Each digit is one
byte. The space character between them is also one byte.

## The program

`countdown.asm`:

```nasm
; countdown.asm — print "5 4 3 2 1 0\n" using six writes
;
; Concept: write() sends bytes from memory, not register values.
; To print a digit, you need its ASCII byte in a buffer.

global _start

section .data
    digits  db  '0', '1', '2', '3', '4', '5'   ; ASCII 0x30..0x35
    space   db  ' '
    newline db  10

section .text
_start:
    ; --- print '5' ---
    mov rax, 1              ; sys_write
    mov rdi, 1              ; stdout
    lea rsi, [digits + 5]   ; point at the '5' byte
    mov rdx, 1              ; one byte
    syscall

    ; --- space ---
    mov rax, 1
    mov rdi, 1
    lea rsi, [space]
    mov rdx, 1
    syscall

    ; --- print '4' ---
    mov rax, 1
    mov rdi, 1
    lea rsi, [digits + 4]
    mov rdx, 1
    syscall

    ; space
    mov rax, 1
    mov rdi, 1
    lea rsi, [space]
    mov rdx, 1
    syscall

    ; --- print '3' ---
    mov rax, 1
    mov rdi, 1
    lea rsi, [digits + 3]
    mov rdx, 1
    syscall

    ; space
    mov rax, 1
    mov rdi, 1
    lea rsi, [space]
    mov rdx, 1
    syscall

    ; --- print '2' ---
    mov rax, 1
    mov rdi, 1
    lea rsi, [digits + 2]
    mov rdx, 1
    syscall

    ; space
    mov rax, 1
    mov rdi, 1
    lea rsi, [space]
    mov rdx, 1
    syscall

    ; --- print '1' ---
    mov rax, 1
    mov rdi, 1
    lea rsi, [digits + 1]
    mov rdx, 1
    syscall

    ; space
    mov rax, 1
    mov rdi, 1
    lea rsi, [space]
    mov rdx, 1
    syscall

    ; --- print '0' ---
    mov rax, 1
    mov rdi, 1
    lea rsi, [digits + 0]
    mov rdx, 1
    syscall

    ; --- newline ---
    mov rax, 1
    mov rdi, 1
    lea rsi, [newline]
    mov rdx, 1
    syscall

    ; --- exit(0) ---
    mov rax, 60
    xor rdi, rdi
    syscall
```

## Build and run

```sh
nasm -f elf64 countdown.asm -o countdown.o
ld countdown.o -o countdown
./countdown
```

Output:

```
5 4 3 2 1 0
```

## What to notice

**The digit table is just ASCII math.** `'0'` is `0x30`, `'1'` is
`0x31`, and so on. So `digits + 5` points at byte `0x35` = `'5'`. This
is why number-to-character conversion in assembly boils down to
`add al, '0'` — you'll use that pattern in later lessons.

**The repetition is painful.** Twelve syscalls for one line of output.
That's the motivation for loops (Lesson 04 in the first course) and for
building a buffer and writing it all at once (which you'll do in Lesson
02).

**`syscall` clobbers `rcx` and `r11`.** You saw this in the first
course but it matters here: `rdi` and `rax` happen to survive because
the kernel restores them (they're the return value and a scratch
register), but `rcx` and `r11` are gone after every `syscall`. If you
were using a counter in `rcx` across these writes, it would silently
break.

## Exercises

**1.1 — Count up instead.** Modify the program to print `0 1 2 3 4 5`.
You only need to change the order of the `lea` offsets.

**1.2 — Prove the clobber.** Set `rcx` to `0xDEADBEEF` before the first
`syscall`. Break after the `syscall` returns and check `rcx`. Then check
`r11`. Note what's in them — `r11` holds the saved `rflags`, and `rcx`
holds the saved `rip` (the return address to userspace). This is the
`syscall`/`sysret` mechanism at work.

**1.3 — One big write.** Lay out the entire string `"5 4 3 2 1 0\n"` as
a single `db` in `.data` and print it with one `write`. Compare the
binary sizes with `ls -l`. The single-write version is both smaller and
faster.

**1.4 — Use the exit code.** Make the program exit with status equal to
the number of characters it printed (13, if you include the newline).
Verify with `echo $?`. Then add another digit to the sequence and
confirm the exit code updates correctly.

**1.5 — Hex digits.** Extend the `digits` table to include `'A'`
through `'F'` and print a countdown from F to 0. You'll need 16 writes
(plus spaces). This is ugly but sets up Lesson 02.
