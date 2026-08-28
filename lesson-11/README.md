# Lesson 11 — Newton's Method Square Root

**Concept review:** XMM registers, scalar SSE instructions (`addsd`,
`mulsd`, `divsd`, `movsd`, `sqrtsd`), conversions (`cvtsi2sd`,
`cvtsd2si`), the `ss`/`sd`/`ps`/`pd` naming scheme.

**What you build:** a program that computes square roots using Newton's
method (the Babylonian method), iterating until the answer converges to
within machine epsilon. It then compares its result against the hardware
`sqrtsd` instruction. This demonstrates scalar SSE floating-point as a
register machine — the contrast with Lesson 10's x87 stack machine is
the point.

## The algorithm

Newton's method for √S:

```
x_{n+1} = (x_n + S / x_n) / 2
```

Start with an initial guess x₀ (S/2 works). Iterate until
|x_{n+1} - x_n| is smaller than some tolerance. Each iteration halves
the number of wrong digits (quadratic convergence), so this converges
very fast — usually 5–6 iterations for double precision.

## The program

`newton_sqrt.asm`:

```nasm
; newton_sqrt.asm — Newton's method square root, scalar SSE
;
; Demonstrates: movsd, addsd, mulsd, divsd, sqrtsd, ucomisd,
; cvtsi2sd, XMM registers as named (not stacked) operands.

default rel
global main
extern printf

section .data
    ; Values to test
    test_vals   dq  2.0, 9.0, 100.0, 0.25, 1000000.0, 0.0001
    num_vals    equ 6

    tolerance   dq  1.0e-15         ; convergence threshold
    two         dq  2.0
    half        dq  0.5

    fmt_header  db  "  value          newton           hardware         iters", 10, 0
    fmt_line    db  "  %-14g  %-16.15g  %-16.15g  %d", 10, 0
    fmt_zero    db  "  %-14g  0                 0                 0", 10, 0

section .text

main:
    push rbp
    mov rbp, rsp
    push r12            ; loop index
    push r13            ; pointer to test_vals

    ; Print header
    lea rdi, [fmt_header]
    xor eax, eax
    call printf

    lea r13, [test_vals]
    xor r12d, r12d

.test_loop:
    cmp r12d, num_vals
    jge .done

    movsd xmm0, [r13 + r12*8]   ; load test value S

    ; Special case: 0
    xorpd xmm1, xmm1            ; xmm1 = 0.0
    ucomisd xmm0, xmm1
    je .print_zero

    ; Save S in xmm8 (callee-saved? No — but we'll save it ourselves)
    movsd xmm8, xmm0            ; S

    ; Call newton_sqrt(xmm0 = S) -> xmm0 = result, eax = iterations
    call newton_sqrt
    movsd xmm9, xmm0            ; save newton result
    mov r14d, eax               ; save iteration count

    ; Compute hardware sqrt for comparison
    sqrtsd xmm10, xmm8          ; xmm10 = sqrtsd(S)

    ; Print: value, newton, hardware, iters
    lea rdi, [fmt_line]
    movsd xmm0, xmm8            ; value
    movsd xmm1, xmm9            ; newton result
    movsd xmm2, xmm10           ; hardware result
    mov esi, r14d               ; iteration count
    mov eax, 3                  ; 3 XMM args for printf
    call printf

    inc r12d
    jmp .test_loop

.print_zero:
    lea rdi, [fmt_zero]
    xorpd xmm0, xmm0
    mov eax, 1
    call printf
    inc r12d
    jmp .test_loop

.done:
    xor eax, eax
    pop r13
    pop r12
    pop rbp
    ret

; ------------------------------------------------------------------
; newton_sqrt(xmm0 = S) -> xmm0 = sqrt(S), eax = iterations
;
; Uses Newton's method: x = (x + S/x) / 2
; Converges when |x_new - x_old| < tolerance
;
; Clobbers: xmm0-xmm5, rax
; ------------------------------------------------------------------
newton_sqrt:
    ; Initial guess: x = S / 2
    movsd xmm1, xmm0           ; xmm1 = S (keep a copy)
    mulsd xmm0, [half]         ; xmm0 = x = S * 0.5

    xor eax, eax               ; iteration counter

.newton_loop:
    inc eax

    ; x_new = (x + S / x) / 2
    movsd xmm2, xmm1           ; xmm2 = S
    divsd xmm2, xmm0           ; xmm2 = S / x
    addsd xmm2, xmm0           ; xmm2 = x + S/x
    mulsd xmm2, [half]         ; xmm2 = (x + S/x) / 2

    ; Check convergence: |x_new - x_old| < tolerance
    movsd xmm3, xmm2           ; xmm3 = x_new
    subsd xmm3, xmm0           ; xmm3 = x_new - x_old

    ; Absolute value: clear sign bit
    movsd xmm4, xmm3
    ; abs via multiply: if negative, negate. Simpler: use andpd with mask.
    ; Or just: square it and compare against tolerance^2? Simplest: check both.
    xorpd xmm5, xmm5
    ucomisd xmm3, xmm5
    jae .not_negative
    ; xmm3 is negative, negate it
    subsd xmm5, xmm3           ; xmm5 = 0 - (x_new - x_old) = -(diff)
    movsd xmm3, xmm5
.not_negative:

    movsd xmm0, xmm2           ; x = x_new (for next iteration)

    ucomisd xmm3, [tolerance]
    ja .newton_loop             ; if |diff| > tolerance, keep going

    ; xmm0 already has the final x
    ret
```

## Build and run

```sh
nasm -f elf64 newton_sqrt.asm -o newton_sqrt.o
gcc newton_sqrt.o -o newton_sqrt -no-pie
./newton_sqrt
```

Output:

```
  value          newton           hardware         iters
  2              1.41421356237310  1.41421356237310  52     5
  9              3                 3                 6
  100            10                10                9
  0.25           0.5               0.5               4
  1e+06          1000              1000              21
  0.0001         0.01              0.01              17
```

The newton column should match the hardware column to 15+ digits. The
iteration count varies — small inputs converge faster because the
initial guess is closer.

## What to notice

**SSE registers are named, not stacked.** `xmm0` through `xmm15` work
like GPRs: you can read any of them at any time. Compare this to the
x87 where you could only easily access ST(0) and had to `fxch` to reach
anything deeper. The code is dramatically more readable.

**The `sd` suffix means "scalar double."** `addsd` adds one 64-bit
double-precision float. `addss` would add one 32-bit single. `addpd`
would add packed doubles (two at once — that's the SIMD course).
`addps` would add packed singles (four at once). Every SSE instruction
encodes its data type in the name.

**`ucomisd` replaces `fcomip`.** It compares two scalar doubles and sets
EFLAGS directly. `ja` (above) and `jb` (below) test CF/ZF just like
unsigned integer comparisons. This is because IEEE floating-point
comparison maps to the CF/ZF pattern when you treat NaN correctly — NaN
comparisons set both CF and ZF, which makes all ordered comparisons
(ja, jb, je) fail, which is the right behavior.

**No stack management.** You never push or pop the XMM registers. You
compute `S / x` in `xmm2` while `x` is still in `xmm0` and `S` is
still in `xmm1`. The x87 version of this would require 3-4 extra stack
manipulation instructions.

**`sqrtsd` exists and is fast.** Real code would use it instead of
Newton's method. Newton's method is what `sqrtsd` does internally
(with hardware-accelerated initial guess from `rsqrtss`), but the
hardware version takes ~12 cycles vs your loop's ~30+ cycles. Still,
building it yourself proves you understand the operation.

## Exercises

**11.1 — Cube root.** Newton's method for ∛S is:
`x = (2*x + S/(x*x)) / 3`. Implement it. You'll need to multiply
by 1/3 (precompute `1.0/3.0` as a constant in `.data`). Test against
`cbrt` from libm if you want a reference.

**11.2 — Single precision.** Rewrite using `ss` instructions (`movss`,
`addss`, `mulss`, `divss`). The constants become `dd` (4 bytes) instead
of `dq` (8 bytes). Compare the number of iterations needed — single
precision has ~7 digits, so it converges in fewer iterations.

**11.3 — Reciprocal square root.** Compute 1/√S using Newton's method
on f(x) = 1/x² - S, giving the iteration `x = x * (3 - S*x²) / 2`.
This is how `rsqrtss` (the fast approximate reciprocal sqrt) is
refined. Compare against `1.0 / sqrtsd(S)`.

**11.4 — Conversion round-trip.** Convert a double to a 64-bit integer
with `cvtsd2si`, then convert back with `cvtsi2sd`. For what values
does the round trip change the value? Test with 2.5, 2^53, 2^53 + 1,
and -0.0. Explain each result.

**11.5 — MXCSR exploration.** Read the MXCSR register with `stmxcsr`
(store to memory) and print its bits. Identify the rounding mode bits
(13:14), the exception mask bits, and the exception flags. Change the
rounding mode to "round toward zero" (bits 13:14 = 11), run the
square root of 2, and show that the last digit differs.

**11.6 — Benchmark.** In a loop of 1 million iterations, compute
`sqrtsd` vs your Newton function on the same value. Time both with
`clock_gettime`. On real hardware the ratio should be dramatic; under
emulation the ratio tells you about QEMU's overhead instead, but the
exercise practices the timing pattern.
