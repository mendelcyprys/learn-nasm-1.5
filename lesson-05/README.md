# Lesson 05 — RPN Calculator

**Concept review:** `push`, `pop`, `rsp`, stack frames, stack as
scratch memory.

**What you build:** a reverse-Polish-notation calculator that evaluates
a hardcoded expression like `3 4 + 2 *` (which means (3+4)*2 = 14) and
prints the result. The data stack used to hold intermediate values is
*the hardware stack itself* — `push` and `pop` are the calculator's
operations.

## Why RPN is a perfect stack exercise

Every pocket calculator from the HP-35 onward worked this way. The
algorithm is:

1. Scan left to right.
2. If you see a number, push it.
3. If you see an operator, pop two operands, apply the operator, push
   the result.
4. When you're done, the answer is the single value left on the stack.

The x86 stack is exactly the right data structure. The first course
taught `push`/`pop` mechanically — now you'll use them for their
designed purpose.

## Encoding the expression

There's no string parser here. The expression is encoded as an array
of tagged entries in `.data`: each entry is a qword where the high byte
is a tag (0 = number, 1 = add, 2 = subtract, 3 = multiply, 4 =
divide) and the low 7 bytes hold the value (for number entries).

This avoids string parsing (which would be a lesson in itself) and
keeps the focus on the stack operations.

## The program

`rpn.asm`:

```nasm
; rpn.asm — RPN calculator using the hardware stack
;
; Expression: 3 4 + 2 * = (3 + 4) * 2 = 14
;
; Demonstrates: push/pop as a data stack, rsp management,
; saving/restoring rsp around the computation.

default rel
global _start

; Tags for expression tokens
%define T_NUM  0
%define T_ADD  1
%define T_SUB  2
%define T_MUL  3
%define T_DIV  4
%define T_END  0xFF

section .data
    ; Expression: 3 4 + 2 *
    ; Each token is 16 bytes: [tag (8 bytes), value (8 bytes)]
    expr:
        dq T_NUM,  3        ; push 3
        dq T_NUM,  4        ; push 4
        dq T_ADD,  0        ; pop 4 and 3, push 7
        dq T_NUM,  2        ; push 2
        dq T_MUL,  0        ; pop 2 and 7, push 14
        dq T_END,  0        ; done

    token_size equ 16       ; bytes per token
    result_msg  db "result: "
    result_len  equ $ - result_msg
    nl          db 10

section .bss
    buf     resb 32

section .text
_start:
    ; Save the initial stack pointer so we can find the result later
    mov rbp, rsp

    lea r12, [expr]         ; pointer to current token

.eval_loop:
    mov rax, [r12]          ; load tag
    cmp rax, T_END
    je .eval_done

    cmp rax, T_NUM
    je .push_num
    cmp rax, T_ADD
    je .do_add
    cmp rax, T_SUB
    je .do_sub
    cmp rax, T_MUL
    je .do_mul
    cmp rax, T_DIV
    je .do_div
    jmp .error              ; unknown tag

.push_num:
    mov rax, [r12 + 8]     ; load value
    push rax                ; push onto data stack
    jmp .next_token

.do_add:
    pop rbx                 ; second operand (pushed last)
    pop rax                 ; first operand
    add rax, rbx
    push rax
    jmp .next_token

.do_sub:
    pop rbx                 ; second operand
    pop rax                 ; first operand
    sub rax, rbx            ; first - second
    push rax
    jmp .next_token

.do_mul:
    pop rbx                 ; second operand
    pop rax                 ; first operand
    imul rax, rbx
    push rax
    jmp .next_token

.do_div:
    pop rbx                 ; divisor
    pop rax                 ; dividend
    xor rdx, rdx            ; clear high bits for div
    div rbx
    push rax                ; push quotient
    jmp .next_token

.next_token:
    add r12, token_size     ; advance to next token
    jmp .eval_loop

.eval_done:
    ; The result should be the single value on the stack
    pop r12                 ; result

    ; Restore stack pointer (in case extra values were left)
    mov rsp, rbp

    ; Print "result: "
    mov rax, 1
    mov rdi, 1
    lea rsi, [result_msg]
    mov rdx, result_len
    syscall

    ; Print the number
    mov rdi, r12
    call print_u64

    ; exit(0)
    mov rax, 60
    xor rdi, rdi
    syscall

.error:
    mov rax, 60
    mov rdi, 1
    syscall

; ------------------------------------------------------------------
; print_u64 — print unsigned 64-bit int followed by newline
; ------------------------------------------------------------------
print_u64:
    push rbx
    push rbp
    mov rax, rdi
    lea rbx, [buf]
    xor rcx, rcx

    test rax, rax
    jnz .pl_digit_loop
    mov byte [rbx], '0'
    mov rcx, 1
    jmp .pl_write

.pl_digit_loop:
    test rax, rax
    jz .pl_reverse
    xor rdx, rdx
    mov r8, 10
    div r8
    add dl, '0'
    push rdx
    inc rcx
    jmp .pl_digit_loop

.pl_reverse:
    mov r9, rcx
    xor r8, r8
.pl_pop:
    test r9, r9
    jz .pl_newline
    pop rdx
    mov [rbx + r8], dl
    inc r8
    dec r9
    jmp .pl_pop

.pl_newline:
    mov byte [rbx + rcx], 10
    inc rcx

.pl_write:
    mov rax, 1
    mov rdi, 1
    lea rsi, [buf]
    mov rdx, rcx
    syscall

    pop rbp
    pop rbx
    ret
```

## Build and run

```sh
nasm -f elf64 rpn.asm -o rpn.o
ld rpn.o -o rpn
./rpn
```

Output:

```
result: 14
```

## What to notice

**The hardware stack is a real data structure.** You're using `push` and
`pop` the way a high-level stack class would use `.push()` and `.pop()`.
The operand order matters: `3 4 +` means push 3, push 4, pop 4 (top),
pop 3 (second), compute 3+4. The last-pushed value comes out first.

**`rbp` as a save point.** Before the evaluation loop, `mov rbp, rsp`
saves the stack position. After evaluation, `mov rsp, rbp` restores it.
This is the same pattern as a function prologue/epilogue, used here to
ensure the stack is clean regardless of how many pushes and pops the
expression did.

**Subtraction and division are not commutative.** `3 4 -` should give
-1, not 1. The second operand popped is the first operand of the
operation. Getting this backwards is a classic RPN calculator bug.

**The encoding is verbose by design.** 16 bytes per token is wasteful.
A real RPN calculator would use a byte-coded instruction stream. But
qword-aligned tokens mean you can load them with simple `mov` without
worrying about alignment, and the code stays readable.

## Exercises

**5.1 — Different expressions.** Modify the `expr` array to evaluate:
- `10 3 /` → 3 (integer division)
- `5 1 2 + 4 * + 3 -` → 14
- `2 3 + 4 5 + *` → 45

Verify each by hand first.

**5.2 — Stack depth tracking.** Add a register that tracks the current
stack depth (how many values are currently pushed). Print it at the end.
If it's not 1, the expression was malformed. Test with `3 4` (depth 2,
no operator) and `+ 3` (would underflow — what happens?).

**5.3 — Signed results.** Change the expression to `3 5 -` (result =
-2). The `print_u64` function will print a huge number because it
treats the value as unsigned. Write a `print_i64` that checks the sign
bit, prints a `-` if negative, negates with `neg`, and then prints the
magnitude.

**5.4 — Modulo operator.** Add tag `T_MOD = 5` and implement it using
`div` (the remainder is in `rdx`). Test with `17 5 %` → 2.

**5.5 — Duplicate and swap.** Add two stack manipulation operators:
`T_DUP = 6` (duplicate top of stack) and `T_SWAP = 7` (swap top two).
`T_DUP` is `pop rax; push rax; push rax`. `T_SWAP` is
`pop rax; pop rbx; push rax; push rbx`. Test with `3 DUP *` → 9 and
`3 5 SWAP -` → 2.

**5.6 — Show your work.** After each token is processed, print the
current stack contents (read them with `mov rax, [rsp + i*8]` without
popping). This turns the program into a step-by-step RPN evaluator.
