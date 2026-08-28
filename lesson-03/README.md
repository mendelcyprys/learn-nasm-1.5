# Lesson 03 — Fibonacci with Overflow Detection

**Concept review:** `add`, `sub`, `mul`, flags (CF, OF, ZF), `adc`,
`mov` immediate sizes, `imul`.

**What you build:** a program that computes Fibonacci numbers in a loop,
printing each one, and stops the moment the addition overflows 64 bits.
It also prints how many fit.

## The two hard parts

**Detecting overflow.** `add rax, rbx` sets CF if the result doesn't
fit in 64 unsigned bits. You check with `jc`. That's it — the CPU
already computed whether the addition overflowed; you just have to read
the flag.

**Printing a 64-bit number as decimal.** There's no instruction for
this. You do repeated division by 10: `div` by 10 gives you the last
digit in `rdx` (the remainder), and the remaining number in `rax` (the
quotient). You push each digit, then pop them in reverse order to get
most-significant-first. This is the standard algorithm.

The first course had you call `printf` (Lesson 09). Here you'll do it
by hand, which forces you to combine arithmetic (`div`), the stack
(pushing digits), and buffer management.

## The program

`fib.asm`:

```nasm
; fib.asm — Fibonacci sequence until 64-bit unsigned overflow
;
; Demonstrates: add + carry flag, div for decimal conversion,
; using the stack to reverse digit order, buffer construction.

default rel
global _start

section .data
    overflow_msg    db  "overflow after "
    overflow_len    equ $ - overflow_msg
    terms_msg       db  " terms", 10
    terms_len       equ $ - terms_msg

section .bss
    buf     resb 32         ; enough for a 64-bit decimal (20 digits max) + newline

section .text
_start:
    ; r12 = fib(n-2), r13 = fib(n-1), r14 = term count
    xor r12, r12            ; fib(0) = 0
    mov r13, 1              ; fib(1) = 1
    mov r14, 2              ; we'll print fib(0) and fib(1) first, count starts at 2

    ; Print fib(0) = 0
    mov rdi, 0
    call print_u64

    ; Print fib(1) = 1
    mov rdi, 1
    call print_u64

.fib_loop:
    ; Compute next: r12 + r13 -> new value
    mov rax, r12
    add rax, r13
    jc .overflow            ; CF set = doesn't fit in 64 bits

    ; Shift window: old r13 becomes r12, new sum becomes r13
    mov r12, r13
    mov r13, rax
    inc r14

    ; Print it
    mov rdi, rax
    call print_u64

    jmp .fib_loop

.overflow:
    ; Print "overflow after N terms"
    mov rax, 1
    mov rdi, 1
    lea rsi, [overflow_msg]
    mov rdx, overflow_len
    syscall

    mov rdi, r14
    call print_u64_no_newline

    mov rax, 1
    mov rdi, 1
    lea rsi, [terms_msg]
    mov rdx, terms_len
    syscall

    ; exit(0)
    mov rax, 60
    xor rdi, rdi
    syscall

; ------------------------------------------------------------------
; print_u64 — print unsigned 64-bit integer in rdi, followed by newline
; Clobbers: rax, rcx, rdx, rsi, rdi (syscall args)
; Uses the stack to reverse digit order.
; ------------------------------------------------------------------
print_u64:
    push rbx
    mov rax, rdi            ; number to convert
    lea rbx, [buf]
    mov rcx, 0              ; digit count

    ; Special case: if rax == 0, just push '0'
    test rax, rax
    jnz .digit_loop
    push '0'
    inc rcx
    jmp .write_digits

.digit_loop:
    test rax, rax
    jz .write_digits
    xor rdx, rdx            ; clear rdx before div
    mov r8, 10
    div r8                   ; rax = quotient, rdx = remainder (0-9)
    add rdx, '0'            ; convert to ASCII
    push rdx                ; push digit (most significant will be deepest)
    inc rcx                 ; count digits
    jmp .digit_loop

.write_digits:
    ; Pop digits into buf in correct order
    mov r8, rcx             ; save digit count
    xor r9, r9              ; buf index
.pop_loop:
    test rcx, rcx
    jz .add_newline
    pop rdx
    mov [rbx + r9], dl
    inc r9
    dec rcx
    jmp .pop_loop

.add_newline:
    mov byte [rbx + r9], 10     ; newline
    inc r9

    ; write(1, buf, r9)
    mov rax, 1
    mov rdi, 1
    lea rsi, [buf]
    mov rdx, r9
    syscall

    pop rbx
    ret

; ------------------------------------------------------------------
; print_u64_no_newline — same but no newline at end
; ------------------------------------------------------------------
print_u64_no_newline:
    push rbx
    mov rax, rdi
    lea rbx, [buf]
    mov rcx, 0

    test rax, rax
    jnz .nn_digit_loop
    push '0'
    inc rcx
    jmp .nn_write

.nn_digit_loop:
    test rax, rax
    jz .nn_write
    xor rdx, rdx
    mov r8, 10
    div r8
    add rdx, '0'
    push rdx
    inc rcx
    jmp .nn_digit_loop

.nn_write:
    mov r8, rcx
    xor r9, r9
.nn_pop:
    test rcx, rcx
    jz .nn_done
    pop rdx
    mov [rbx + r9], dl
    inc r9
    dec rcx
    jmp .nn_pop

.nn_done:
    mov rax, 1
    mov rdi, 1
    lea rsi, [buf]
    mov rdx, r9
    syscall

    pop rbx
    ret
```

## Build and run

```sh
nasm -f elf64 fib.asm -o fib.o
ld fib.o -o fib
./fib
```

The output starts with `0, 1, 1, 2, 3, 5, 8...` and the last number
before the overflow message should be `12200160415121876738`. The one
after it would exceed 2^64. The program should report 93 terms.

## What to notice

**`jc` is the entire overflow check.** The CPU computed the carry for
free as part of `add`. You didn't write any comparison — you just read a
flag that was already set. This is what the first course's flag lesson
was building toward.

**`div` is the most dangerous instruction.** If `rdx` has junk in it,
`div` either gives you a wrong answer (silently) or faults. The
`xor rdx, rdx` before every `div` is non-negotiable. The first course
spent an entire exercise on this; here it's a live bug if you forget it.

**Pushing digits reverses their order.** The last digit you extract
(most significant) is pushed last and popped first. The stack is a
natural LIFO reversal buffer. Lesson 05 will exploit this more
deliberately.

**`call`/`ret` are working.** Even though the first course doesn't
formally cover functions until Lesson 06, `call` and `ret` are just
`push rip; jmp` and `pop rip; jmp`. They work because the stack is
there and `ret` trusts the return address on top. You verified this
mechanism in the first course.

## Exercises

**3.1 — Signed Fibonacci.** Change to signed arithmetic (`add` is the
same instruction, but check OF instead of CF). Since signed 64-bit tops
out at 2^63 - 1, the overflow should happen one step earlier. Verify.

**3.2 — 128-bit Fibonacci.** Use register pairs: keep fib(n) in
`r13:r12` (high:low) and fib(n-1) in `r15:r14`. Use `add` for the low
halves and `adc` for the high. This doubles your range. Modify the
decimal printer to handle 128-bit numbers (you'll need to divide a
128-bit value by 10 — `div` already does this, since it divides
`rdx:rax`). How many terms fit now?

**3.3 — Triangular numbers.** Replace Fibonacci with the triangular
number sequence: T(n) = n*(n+1)/2, computed as a running sum
(T(n) = T(n-1) + n). Detect overflow the same way. How many fit in 64
bits?

**3.4 — Contract: `u64_to_decimal`.**

> `u64_to_decimal(rdi = value, rsi = buffer) -> rax = length`
> Write the decimal ASCII representation of `rdi` into the buffer at
> `rsi`. Return the number of characters written. No newline. Buffer
> guaranteed to be at least 20 bytes.

Extract the print logic from `fib.asm` into a standalone function that
follows the ABI. Test by calling it with several values, including 0,
`2^64 - 1`, and a known Fibonacci number.

**3.5 — Multiplication overflow.** Write a program that computes
factorials (1, 1, 2, 6, 24, 120, ...) using `imul rax, rcx` and
detects overflow using the OF flag (two-operand `imul` sets OF when the
result doesn't fit). How many factorials fit in signed 64 bits? (20!
fits; 21! doesn't.)
