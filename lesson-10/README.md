# Lesson 10 — Mandelbrot Set Tester

**Concept review:** x87 FPU stack, `fld`, `fst`, `fadd`, `fmul`,
`fsub`, `fcom`, the ST(0)/ST(1) register model, `fxch`.

**What you build:** a program that tests whether a given complex number
c = (cre, cim) is in the Mandelbrot set, by iterating z = z² + c
starting from z = 0 and checking whether |z| exceeds 2 within a
maximum number of iterations. It prints a small ASCII grid of the set.

## The math

The iteration is:

```
z_re_new = z_re² - z_im² + c_re
z_im_new = 2 * z_re * z_im + c_im
```

The escape test is: `z_re² + z_im² > 4` (which is |z|² > 4, i.e.
|z| > 2). If the point hasn't escaped after `max_iter` iterations, it's
(probably) in the set.

Each step requires several floating-point multiplies and adds. The x87
FPU stack is well-suited to this — you load values, operate on them in
stack order, and store the results. It's awkward compared to SSE, but
that's the point: you learn the stack machine before the register
machine (Lesson 11).

## The program

`mandelbrot.asm`:

```nasm
; mandelbrot.asm — ASCII Mandelbrot set
;
; Prints a grid of '.' (in set) and ' ' (escaped) characters
; covering the region (-2, -1.2) to (0.7, 1.2).
;
; Demonstrates: x87 FPU stack arithmetic, fld/fst/fmul/fadd/fsub,
; fcomip for comparison, nested loops with floating-point state.

default rel
global main
extern putchar
extern printf

section .data
    ; Grid parameters
    x_min   dq  -2.0
    x_max   dq   0.7
    y_min   dq  -1.2
    y_max   dq   1.2
    cols    equ  72          ; characters wide
    rows    equ  36          ; characters tall

    max_iter equ 80
    escape  dq   4.0         ; |z|^2 threshold

    fmt_nl  db  10, 0
    two     dq  2.0

section .bss
    ; Step sizes (computed at startup)
    x_step  resq 1
    y_step  resq 1

section .text

main:
    push rbp
    mov rbp, rsp
    push r12            ; row counter
    push r13            ; col counter
    push r14            ; iteration counter
    sub rsp, 8          ; align stack to 16

    ; Compute x_step = (x_max - x_min) / cols
    fld qword [x_max]
    fsub qword [x_min]
    mov eax, cols
    push rax
    fild qword [rsp]    ; load cols as integer
    add rsp, 8
    fdivp               ; ST(0) = (x_max - x_min) / cols
    fstp qword [x_step]

    ; Compute y_step = (y_max - y_min) / rows
    fld qword [y_max]
    fsub qword [y_min]
    mov eax, rows
    push rax
    fild qword [rsp]
    add rsp, 8
    fdivp
    fstp qword [y_step]

    ; --- Row loop ---
    xor r12d, r12d      ; row = 0

.row_loop:
    cmp r12d, rows
    jge .done

    ; --- Column loop ---
    xor r13d, r13d      ; col = 0

.col_loop:
    cmp r13d, cols
    jge .end_row

    ; Compute c_re = x_min + col * x_step
    ; Compute c_im = y_max - row * y_step  (top to bottom)
    ; We need these for the iteration. Store on the regular stack.
    sub rsp, 16         ; space for c_re and c_im

    ; c_re
    push r13
    fild qword [rsp]    ; ST(0) = col
    add rsp, 8
    fmul qword [x_step] ; ST(0) = col * x_step
    fadd qword [x_min]  ; ST(0) = x_min + col * x_step
    fstp qword [rsp]     ; store c_re at [rsp]

    ; c_im
    push r12
    fild qword [rsp]    ; ST(0) = row
    add rsp, 8
    fmul qword [y_step] ; ST(0) = row * y_step
    fld qword [y_max]
    fsubrp               ; ST(0) = y_max - row * y_step
    fstp qword [rsp + 8] ; store c_im at [rsp + 8]

    ; Now [rsp] = c_re, [rsp+8] = c_im
    ; Iterate: z = 0, z = z^2 + c
    fldz                 ; z_im = 0  (ST(0))
    fldz                 ; z_re = 0  (ST(0), z_im is now ST(1))

    xor r14d, r14d       ; iteration count

.iter_loop:
    cmp r14d, max_iter
    jge .in_set

    ; Stack: ST(0)=z_re, ST(1)=z_im
    ; Compute z_re^2
    fld st0              ; dup z_re: ST(0)=z_re, ST(1)=z_re, ST(2)=z_im
    fmul st0, st0        ; ST(0) = z_re^2

    ; Compute z_im^2
    fld st2              ; ST(0)=z_im, ST(1)=z_re^2, ST(2)=z_re, ST(3)=z_im
    fmul st0, st0        ; ST(0) = z_im^2

    ; Escape test: z_re^2 + z_im^2 > 4?
    fld st1              ; ST(0) = z_re^2
    fadd st0, st1        ; ST(0) = z_re^2 + z_im^2
    fld qword [escape]   ; ST(0) = 4.0
    fcomip st0, st1      ; compare 4.0 with (z_re^2 + z_im^2), pop 4.0
    fstp st0             ; pop the sum
    jb .escaped          ; if 4.0 < sum, escaped (CF set)

    ; Stack now: ST(0)=z_im^2, ST(1)=z_re^2, ST(2)=z_re, ST(3)=z_im
    ; z_re_new = z_re^2 - z_im^2 + c_re
    fsubp st1, st0       ; ST(0) = z_re^2 - z_im^2, ST(1)=z_re, ST(2)=z_im
    fadd qword [rsp]     ; ST(0) = z_re^2 - z_im^2 + c_re

    ; z_im_new = 2 * z_re * z_im + c_im
    fxch st1             ; ST(0) = z_re(old), ST(1) = z_re_new, ST(2) = z_im
    fmul st0, st2        ; ST(0) = z_re * z_im
    fadd st0, st0        ; ST(0) = 2 * z_re * z_im
    fadd qword [rsp + 8] ; ST(0) = 2*z_re*z_im + c_im

    ; Stack: ST(0) = z_im_new, ST(1) = z_re_new, ST(2) = z_im_old
    ; Pop the old z_im
    fstp st2             ; z_im_new goes to where z_im_old was, old is gone
    ; Now: ST(0) = z_re_new, ST(1) = z_im_new

    inc r14d
    jmp .iter_loop

.escaped:
    ; Clean FPU stack (pop remaining values)
    fstp st0
    fstp st0
    fstp st0
    fstp st0

    add rsp, 16         ; free c_re, c_im

    ; Print space (not in set)
    mov edi, ' '
    call putchar

    inc r13d
    jmp .col_loop

.in_set:
    ; Clean FPU stack
    fstp st0
    fstp st0

    add rsp, 16         ; free c_re, c_im

    ; Print '#' (in set)
    mov edi, '#'
    call putchar

    inc r13d
    jmp .col_loop

.end_row:
    mov edi, 10          ; newline
    call putchar
    inc r12d
    jmp .row_loop

.done:
    add rsp, 8           ; undo alignment
    pop r14
    pop r13
    pop r12
    pop rbp
    xor eax, eax
    ret
```

## Build and run

```sh
nasm -f elf64 mandelbrot.asm -o mandelbrot.o
gcc mandelbrot.o -o mandelbrot -no-pie
./mandelbrot
```

You should see an ASCII Mandelbrot set — the classic cardioid shape with
the circular bulb to its left, made of `#` characters against a
background of spaces. It's recognizable even at 72×36.

## What to notice

**The x87 is a stack machine.** Every operation works on ST(0) and
ST(1). You spend as much time managing the stack (duplicating values
with `fld st0`, discarding with `fstp st0`, reordering with `fxch`) as
you do on the actual math. This is the fundamental design of the x87,
and it's why SSE replaced it — SSE has named registers you can access
in any order.

**`fcomip` sets the CPU flags directly.** Older x87 comparison (`fcom`)
set the x87 status word, which you'd then load into the CPU flags with
`fstsw ax` / `sahf`. `fcomip` (introduced with the P6 in 1995) sets
EFLAGS directly and pops one operand. Always use `fcomip` when
available.

**Cleaning the FPU stack is your responsibility.** If you leave values
on the FPU stack when returning from the iteration, they accumulate.
The x87 stack is only 8 entries deep; if it overflows you get garbage
results with no crash. The `fstp st0` sequences at `escaped` and
`in_set` are cleanup.

**The output is an image.** Each character corresponds to a point in
the complex plane. This is the simplest form of "computing a pixel" —
Lesson 11 will do the same calculation with SSE, and the SIMD course
does it with packed vectors.

## Exercises

**10.1 — Iteration count display.** Instead of `#` and ` `, print a
character that represents how many iterations it took to escape. Map
0–9 to `'0'`–`'9'`, 10–35 to `'A'`–`'Z'`, 36+ to `'.'`, and
non-escaped points to `'#'`. This gives a much more detailed image.

**10.2 — Zoom in.** Change the coordinate ranges to zoom into the
boundary of the set. Try x = (-0.8, -0.7), y = (0.05, 0.15) with
max_iter = 200. You should see intricate detail at the boundary.

**10.3 — Julia set.** Instead of iterating z = z² + c with c varying
and z₀ = 0, fix c at (-0.7, 0.27015) and vary z₀ across the grid.
Everything else is the same. You get a Julia set instead of a Mandelbrot
set.

**10.4 — Quadratic formula.** Write a separate program that solves
ax² + bx + c = 0 using the x87. Compute the discriminant b² - 4ac,
check its sign, and print the real roots (or "no real roots"). Use
`fsqrt` for the square root. Test with (1, -3, 2) → roots 1.0 and 2.0,
and (1, 0, 1) → no real roots.

**10.5 — Double-precision constants.** Verify with `info float` in GDB
that `fld qword [x_min]` loads -2.0 as 80-bit extended precision
internally. Print ST(0) and compare the bits to the IEEE 754
double-precision encoding of -2.0. The extended precision has a 64-bit
significand vs double's 53-bit.
