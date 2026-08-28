# x86-64 Assembly with NASM — Second Pass

A second time through the same twelve topics, with different programs.
The first course taught the mechanics — registers, flags, the ABI, GDB.
This one assumes you remember all that and uses it to build things that
actually do something: a Collatz stepper, a bubble sort, an RPN
calculator, a Mandelbrot tester, a hex dumper.

Every lesson revisits the same concept from the first course but applies
it to a harder, more interesting problem. The exercises are harder too.

## Prerequisites

Everything from the first course. Same Alpine VM, same tools:

```sh
apk add build-base nasm gdb nano
```

## Lessons

| # | Same topic as before | This time you build |
|---|---|---|
| [01](lesson-01/) | Toolchain, sections, first binary | A program that prints a countdown: `5 4 3 2 1 0` |
| [02](lesson-02/) | NASM syntax, data, `mov` | A hex dumper that prints its own data section |
| [03](lesson-03/) | Arithmetic and flags | Fibonacci with overflow detection |
| [04](lesson-04/) | Control flow | Collatz conjecture stepper |
| [05](lesson-05/) | The stack | RPN expression evaluator |
| [06](lesson-06/) | Functions and the ABI | Recursive Towers of Hanoi |
| [07](lesson-07/) | Addressing and memory | Bubble sort with swap counting |
| [08](lesson-08/) | Linux syscalls | Byte frequency counter (a mini `wc -c` that tallies bytes) |
| [09](lesson-09/) | Calling C and libc | Command-line base converter |
| [10](lesson-10/) | x87 FPU | Mandelbrot set membership tester |
| [11](lesson-11/) | Scalar SSE | Newton's method square root |
| [12](lesson-12/) | Bits and CPU features | A rolling hash with CPUID dispatch |

## How this differs from the first course

The first course explained each concept with a minimal demo program.
This one explains less (you already know the instructions) and spends
the space on programs that combine concepts. By Lesson 05 you're
managing multiple data structures; by Lesson 08 you're doing real I/O;
by Lesson 12 you have a program with three cooperating modules.

The GDB column is gone. You know GDB. Use it.
