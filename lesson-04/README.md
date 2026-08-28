# Lesson 04 — Collatz Conjecture Stepper

**Concept review:** `cmp`, `test`, `jcc`, conditional moves, loop
shapes, signed vs unsigned comparisons.

**What you build:** a program that takes a starting number (hardcoded),
applies the Collatz rule repeatedly, and prints every value in the
sequence until it reaches 1. It also prints the total number of steps.

## The Collatz rule

Start with any positive integer n. At each step:
- If n is even, divide by 2.
- If n is odd, compute 3n + 1.

The conjecture says you always reach 1 eventually. Nobody has proved it.
Your program doesn't need to worry about that — it just runs until it
sees 1.

## The control flow decisions

**Even vs odd:** `test rax, 1` checks the lowest bit. If ZF=1, the
number is even. This is faster than `div` by 2 and checking the
remainder — you're testing a single bit.

**Divide by 2:** `shr rax, 1`. A right shift by 1 is unsigned division
by 2, and it's one cycle instead of the ~30 cycles `div` takes.

**Multiply by 3 and add 1:** `lea rax, [rax + rax*2 + 1]`. One
instruction, no flags clobbered (but we don't care about flags here
anyway). This uses `lea` as arithmetic — the first course covered this
in Lesson 07, and you need it here in Lesson 04.

## The program

`collatz.asm`:

```nasm
; collatz.asm — Collatz sequence from a starting value to 1
;
; Demonstrates: test for even/odd, shr as divide-by-2,
; lea as multiply-add, a loop with two branches,
; conditional jump selection (jz/jnz).

default rel
global _start

section .data
    start_val   equ 27          ; try different values here
    arrow       db  " -> "
    arrow_len   equ $ - arrow
    done_msg    db  10, "reached 1 in "
    done_len    equ $ - done_msg
    steps_msg   db  " steps", 10
    steps_len   equ $ - steps_msg

section .bss
    buf         resb 32

section .text
_start:
    mov r12, start_val          ; current value
    xor r13, r13                ; step counter

    ; Print the starting value
    mov rdi, r12
    call print_u64_inline

.collatz_loop:
    cmp r12, 1
    je .done

    inc r13                     ; count this step

    ; Print " -> "
    mov rax, 1
    mov rdi, 1
    lea rsi, [arrow]
    mov rdx, arrow_len
    syscall

    ; Even or odd?
    test r12, 1                 ; check bit 0
    jnz .odd

.even:
    shr r12, 1                  ; n = n / 2
    jmp .print_and_continue

.odd:
    lea r12, [r12 + r12*2 + 1]  ; n = 3n + 1

.print_and_continue:
    mov rdi, r12
    call print_u64_inline
    jmp .collatz_loop

.done:
    ; Print summary
    mov rax, 1
    mov rdi, 1
    lea rsi, [done_msg]
    mov rdx, done_len
    syscall

    mov rdi, r13
    call print_u64_inline

    mov rax, 1
    mov rdi, 1
    lea rsi, [steps_msg]
    mov rdx, steps_len
    syscall

    mov rax, 60
    xor rdi, rdi
    syscall

; ------------------------------------------------------------------
; print_u64_inline — print unsigned 64-bit int, no newline
; Clobbers: rax, rcx, rdx, rdi, rsi, r8, r9
; Preserves: r12-r15, rbx, rbp
; ------------------------------------------------------------------
print_u64_inline:
    mov rax, rdi
    lea rbx, [buf]
    xor rcx, rcx

    test rax, rax
    jnz .digit_loop
    mov byte [rbx], '0'
    mov rcx, 1
    jmp .do_write

.digit_loop:
    test rax, rax
    jz .reverse
    xor rdx, rdx
    mov r8, 10
    div r8
    add dl, '0'
    push rdx
    inc rcx
    jmp .digit_loop

.reverse:
    mov r9, rcx
    xor r8, r8
.pop_digit:
    test r9, r9
    jz .do_write
    pop rdx
    mov [rbx + r8], dl
    inc r8
    dec r9
    jmp .pop_digit

.do_write:
    mov rax, 1
    mov rdi, 1
    lea rsi, [buf]
    mov rdx, rcx
    syscall
    ret
```

## Build and run

```sh
nasm -f elf64 collatz.asm -o collatz.o
ld collatz.o -o collatz
./collatz
```

With `start_val` set to 27, the output should be:

```
27 -> 82 -> 41 -> 124 -> 62 -> 31 -> 94 -> 47 -> 142 -> 71 -> ...
reached 1 in 111 steps
```

(27 is famous for being a small number with a surprisingly long Collatz
sequence — 111 steps.)

## What to notice

**`test r12, 1` is the even/odd idiom.** `test` computes the bitwise
AND but throws away the result, keeping only the flags. Bit 0 is 1 for
odd numbers, 0 for even. ZF tells you which. This is cheaper than
`and` because it doesn't modify the register.

**`shr` as division.** Shifting right by 1 is division by 2, but only
for unsigned values. For signed values you'd need `sar`, which
sign-extends (the first course covered this in Lesson 12). Collatz
values are always positive, so `shr` is fine.

**`lea` as 3n+1.** `[r12 + r12*2 + 1]` computes `r12 * 3 + 1` in one
instruction. The address unit doesn't know or care that this has nothing
to do with memory addresses.

**The loop has two exits.** The `cmp r12, 1` / `je .done` at the top is
a while-loop test. Inside the body, the even/odd branch is a second
control flow decision. Nested conditional branches are the norm in real
code — the first course showed the shapes in isolation; here they
combine.

## Exercises

**4.1 — Try larger starting values.** Change `start_val` to 7, 15,
`97`, `871`, `6171`. The step counts are 16, 17, 118, 178, 261.
Verify.

**4.2 — Detect potential overflow.** 3n+1 can overflow 64 bits for
large starting values. Add a check: before the `lea`, compare `r12`
against `(2^64 - 1) / 3`. If it's larger, print an error and exit.
What's the threshold value?

**4.3 — Branchless even/odd.** Replace the `jnz .odd` branch with
conditional moves. You'll need to compute *both* results (n/2 and
3n+1) and then select the right one based on the parity bit. Compare
the instruction count against the branching version with `objdump -d`.

**4.4 — Peak tracker.** Track the highest value reached during the
sequence. Print it at the end alongside the step count. For starting
value 27, the peak is 9232. Use `cmp` + `cmovg` (or `cmova` — which
is correct here, and why?).

**4.5 — Longest sequence search.** Modify the program to try every
starting value from 1 to 1000 and print which one has the longest
Collatz sequence. You'll need a nested loop: the outer loop iterates
starting values, the inner loop runs the Collatz sequence. 871 should
win with 178 steps.

**4.6 — Shortcut optimization.** When n is odd, 3n+1 is always even
(because odd*odd = odd, +1 = even). So you can combine the odd step
with the following even step: compute `(3n+1)/2` in one go as
`n + (n >> 1) + 1`. Implement this and verify it produces the same
final step count (but fewer iterations of the loop).
