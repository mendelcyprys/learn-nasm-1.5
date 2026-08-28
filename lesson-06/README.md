# Lesson 06 — Recursive Towers of Hanoi

**Concept review:** System V AMD64 ABI, argument registers, callee-saved
registers, stack alignment, `call`/`ret`, proper stack frames.

**What you build:** a recursive solution to the Towers of Hanoi puzzle.
The function calls itself twice per invocation, producing 2^n - 1 moves.
Each move is printed as `"Move disk N from A to C"`. This is a real test
of understanding the ABI — if you get the caller/callee-saved split wrong,
the recursion silently corrupts your state.

## Why recursion tests the ABI

An iterative program can often get away with sloppy register use. A
recursive one cannot: every level of recursion shares the same register
file. If your function uses `rbx` without saving it, and then calls
itself, the inner call overwrites `rbx`, and when it returns, the outer
call's value is gone.

The ABI rule: `rbx`, `rbp`, `r12`–`r15` are callee-saved. If you use
them, push them on entry, pop on exit. `rdi`, `rsi`, `rdx`, `rcx`,
`r8`, `r9` are caller-saved (argument registers). `rax`, `r10`, `r11`
are also caller-saved.

## The algorithm

```
hanoi(n, from, to, via):
    if n == 0: return
    hanoi(n-1, from, via, to)
    print "Move disk n from {from} to {to}"
    hanoi(n-1, via, to, from)
```

Three arguments after `n` are the peg names. We'll use ASCII characters
'A', 'B', 'C'.

## The program

`hanoi.asm`:

```nasm
; hanoi.asm — recursive Towers of Hanoi
;
; Demonstrates: recursive calls, callee-saved registers,
; stack frames, the ABI argument registers.
;
; Linked with gcc for printf access.

default rel
global main
extern printf

section .data
    fmt     db  "Move disk %d from %c to %c", 10, 0
    num_disks equ 4

section .text

; ------------------------------------------------------------------
; main — entry point (linked via gcc)
; ------------------------------------------------------------------
main:
    push rbp
    mov rbp, rsp

    ; hanoi(n=4, from='A', to='C', via='B')
    mov edi, num_disks
    mov esi, 'A'
    mov edx, 'C'
    mov ecx, 'B'
    call hanoi

    xor eax, eax            ; return 0
    pop rbp
    ret

; ------------------------------------------------------------------
; hanoi(edi=n, esi=from, edx=to, ecx=via)
; Prints all moves. Follows System V AMD64 ABI.
; ------------------------------------------------------------------
hanoi:
    ; Base case: n == 0
    test edi, edi
    jz .base_case

    push rbp
    mov rbp, rsp

    ; Save arguments in callee-saved registers so they survive
    ; the recursive calls and the printf call
    push rbx
    push r12
    push r13
    push r14

    mov ebx, edi            ; n
    mov r12d, esi           ; from
    mov r13d, edx           ; to
    mov r14d, ecx           ; via

    ; --- hanoi(n-1, from, via, to) ---
    lea edi, [rbx - 1]      ; n - 1
    mov esi, r12d           ; from
    mov edx, r14d           ; via  (destination for this sub-problem)
    mov ecx, r13d           ; to   (the spare peg)
    call hanoi

    ; --- print "Move disk n from {from} to {to}" ---
    lea rdi, [fmt]
    mov esi, ebx            ; disk number = n
    mov edx, r12d           ; from
    mov ecx, r13d           ; to
    xor eax, eax            ; no vector args for printf
    call printf

    ; --- hanoi(n-1, via, to, from) ---
    lea edi, [rbx - 1]      ; n - 1
    mov esi, r14d           ; via  (source for this sub-problem)
    mov edx, r13d           ; to
    mov ecx, r12d           ; from (the spare peg)
    call hanoi

    pop r14
    pop r13
    pop r12
    pop rbx
    pop rbp
    ret

.base_case:
    ret
```

## Build and run

```sh
nasm -f elf64 hanoi.asm -o hanoi.o
gcc hanoi.o -o hanoi -no-pie
./hanoi
```

Output for 4 disks (15 moves):

```
Move disk 1 from A to B
Move disk 2 from A to C
Move disk 1 from B to C
Move disk 3 from A to B
Move disk 1 from C to A
Move disk 2 from C to B
Move disk 1 from A to B
Move disk 4 from A to C
Move disk 1 from B to C
Move disk 2 from B to A
Move disk 1 from C to A
Move disk 3 from B to C
Move disk 1 from A to B
Move disk 2 from A to C
Move disk 1 from B to C
```

## What to notice

**The callee-saved saves are the whole game.** `rbx`, `r12`, `r13`,
`r14` are pushed at the start and popped at the end. Without those
pushes, the first recursive call would overwrite the saved `from`/`to`/
`via` values, and the `printf` and second recursive call would use
garbage. Step through a 2-disk version in GDB and watch the callee-saved
registers hold their values across the inner `call hanoi`.

**The peg arguments are shuffled, not recomputed.** The first recursive
call swaps `to` and `via`; the second swaps `from` and `via`. No new
values are created — the same three characters cycle through different
argument positions. This is a standard technique: pass the same data in
a different arrangement rather than computing new data.

**`lea edi, [rbx - 1]` is not a memory access.** It computes `rbx - 1`
and puts it in `edi`. This is subtraction via `lea`, avoiding the need
to `mov edi, ebx` then `dec edi` (two instructions). You saw this trick
in Lesson 07 of the first course.

**`xor eax, eax` before `printf`.** The System V ABI requires `al` to
hold the number of vector (SSE/AVX) arguments passed to a variadic
function. `printf` is variadic. We're passing no floating-point
arguments, so `al` must be 0. Forgetting this is a silent ABI violation
that may or may not crash, depending on what `printf` does with stale
XMM registers.

## Exercises

**6.1 — Count the moves.** Add a counter. Use a callee-saved register
that you initialize in `main` and increment in `hanoi` before each
`printf`. Print the total after `hanoi` returns to `main`. For n disks
the count should be 2^n - 1. Verify for n = 1, 3, 5, 10.

**6.2 — Iterative Hanoi.** Rewrite the algorithm iteratively. The
iterative rule: on odd moves, move the smallest disk one peg to the
right (wrapping); on even moves, make the only legal move that doesn't
involve the smallest disk. This eliminates all recursion. Verify it
produces the same output as the recursive version for n = 4.

**6.3 — Crash it on purpose.** Remove the `push r12` / `pop r12` pair
and rebuild. Run with n = 3. Describe what happens and at which point
the corruption becomes visible in GDB. The bug may not crash — it may
just print wrong peg names. That's the dangerous kind.

**6.4 — Stack depth.** For n = 20, how deep does the recursion go?
Each call pushes a frame (4 callee-saved regs + rbp = 40 bytes, plus
the return address = 48 bytes, but the stack may need alignment
padding). Compute the total stack usage. The default Linux stack is 8 MB
— how large can n be before you run out?

**6.5 — Contract: recursive factorial.**

> `factorial(rdi = n) -> rax = n!`
> Follow the ABI exactly. Callee-saved registers preserved.

Test with `factorial(20)` = 2432902008176640000. This is the largest
factorial that fits in signed 64 bits.

**6.6 — Contract: recursive binary search.**

> `bsearch(rdi = array base, rsi = count, rdx = target) -> rax = index, or -1`
> Array contains sorted unsigned qwords.

Build a sorted array in `.data` and test with values that are present,
absent, at the boundaries, and the sole element.
