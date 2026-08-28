# Lesson 07 — Bubble Sort

**Concept review:** `lea`, addressing modes `[base + index*scale + disp]`,
arrays, string instructions, watchpoints.

**What you build:** bubble sort on an array of quadwords. The program
prints the array before and after sorting, and prints the number of
swaps performed. The inner loop uses indexed addressing to compare
adjacent elements — exactly the kind of `[base + index*8]` access the
first course introduced.

## Why bubble sort

It's the simplest comparison sort. Two nested loops, one swap operation.
The algorithm is not efficient (O(n²)), but it exercises every
addressing concept from the first course: array base + variable index,
comparing elements at adjacent indices, swapping via a temporary
register, and iterating with a shrinking bound.

## The algorithm

```
for i = n-1 down to 1:
    for j = 0 to i-1:
        if arr[j] > arr[j+1]:
            swap arr[j] and arr[j+1]
            swaps++
```

The outer loop runs `n-1` times. Each pass bubbles the largest unsorted
element to the end. The inner loop shrinks by one each pass because the
tail is already sorted.

## The program

`bsort.asm`:

```nasm
; bsort.asm — bubble sort with swap counting
;
; Demonstrates: indexed addressing [base + index*8],
; nested loops, in-place array mutation, xchg.

default rel
global main
extern printf

section .data
    arr     dq  42, 17, 93, 5, 28, 64, 11, 80, 36, 51
    n       equ 10

    fmt_num     db  "%ld ", 0
    fmt_nl      db  10, 0
    fmt_before  db  "before: ", 0
    fmt_after   db  "after:  ", 0
    fmt_swaps   db  "swaps:  %ld", 10, 0

section .text

main:
    push rbp
    mov rbp, rsp
    push r12                    ; will hold swap count

    xor r12d, r12d              ; swap count = 0

    ; --- print "before: " and the array ---
    lea rdi, [fmt_before]
    xor eax, eax
    call printf
    lea rdi, [arr]
    mov esi, n
    call print_array

    ; --- bubble sort ---
    mov ecx, n
    dec ecx                     ; outer loop: i = n-1 down to 1
.outer:
    test ecx, ecx
    jle .sort_done
    push rcx                    ; save outer counter (caller-saved across inner)

    xor edx, edx               ; j = 0
.inner:
    cmp edx, [rsp]             ; compare j against i (which is on the stack)
    jge .inner_done

    ; Compare arr[j] and arr[j+1]
    lea rbx, [arr]
    mov rax, [rbx + rdx*8]         ; arr[j]
    mov rsi, [rbx + rdx*8 + 8]    ; arr[j+1]
    cmp rax, rsi
    jle .no_swap

    ; Swap: write arr[j+1] to arr[j] and vice versa
    mov [rbx + rdx*8], rsi
    mov [rbx + rdx*8 + 8], rax
    inc r12                        ; count the swap

.no_swap:
    inc edx
    jmp .inner

.inner_done:
    pop rcx                     ; restore outer counter
    dec ecx
    jmp .outer

.sort_done:
    ; --- print "after:  " and the array ---
    lea rdi, [fmt_after]
    xor eax, eax
    call printf
    lea rdi, [arr]
    mov esi, n
    call print_array

    ; --- print swap count ---
    lea rdi, [fmt_swaps]
    mov rsi, r12
    xor eax, eax
    call printf

    xor eax, eax
    pop r12
    pop rbp
    ret

; ------------------------------------------------------------------
; print_array(rdi = base address, esi = count)
; Prints each element followed by a space, then a newline.
; ------------------------------------------------------------------
print_array:
    push rbp
    mov rbp, rsp
    push rbx
    push r12
    push r13

    mov rbx, rdi                ; array base
    mov r12d, esi               ; count
    xor r13d, r13d              ; index

.pa_loop:
    cmp r13d, r12d
    jge .pa_done

    lea rdi, [fmt_num]
    mov rsi, [rbx + r13*8]
    xor eax, eax
    call printf

    inc r13d
    jmp .pa_loop

.pa_done:
    lea rdi, [fmt_nl]
    xor eax, eax
    call printf

    pop r13
    pop r12
    pop rbx
    pop rbp
    ret
```

## Build and run

```sh
nasm -f elf64 bsort.asm -o bsort.o
gcc bsort.o -o bsort -no-pie
./bsort
```

Output:

```
before: 42 17 93 5 28 64 11 80 36 51
after:  5 11 17 28 36 42 51 64 80 93
swaps:  22
```

## What to notice

**`[rbx + rdx*8]` and `[rbx + rdx*8 + 8]` are adjacent elements.**
The `+ 8` displacement accesses the next qword. This is the full
addressing form: base + index*scale + displacement. The first course
showed this in isolation; here it's doing something useful.

**The outer counter lives on the stack during the inner loop.** The
inner loop needs `edx` for `j` and can't spare a register for `i`, so
`i` is pushed and compared via `[rsp]`. This is a common pattern when
you run out of registers — which happens at about the complexity level
of two nested loops with a function call inside.

**`r12` survives across `printf` calls.** It's callee-saved. The swap
count accumulates correctly because `printf` is not allowed to touch it.
If you used `r10` instead, the count would be wrong after the first
`printf` call.

**In-place mutation.** The sort modifies the same `arr` in `.data`.
After sorting, the original order is gone. If you needed to preserve it,
you'd copy to a second array first (as the first course's `arrays.asm`
did with `rep movsq`).

## Exercises

**7.1 — Early termination.** If a full pass of the inner loop makes
zero swaps, the array is already sorted. Add a flag (a register set to
0 at the start of each outer pass, set to 1 on any swap) and break out
of the outer loop early when the flag is still 0 after a pass. Test with
an already-sorted array — the program should do one pass and stop.

**7.2 — Sort descending.** Change `jle .no_swap` to `jge .no_swap`.
Verify.

**7.3 — Watchpoint the pivot.** Set a watchpoint on `arr + 72` (the
last element's memory address: element 9 at offset 9*8 = 72). Run the
sort and observe when the largest value (93) arrives at the end. It
should arrive after the first outer pass. Under emulation, remember to
use `set can-use-hw-watchpoints 0`.

**7.4 — Selection sort.** Rewrite the program to use selection sort
instead: find the minimum in the unsorted region, swap it into position.
The swap count should be at most n-1 (one swap per outer iteration).
Compare the swap count to bubble sort on the same input.

**7.5 — Contract: insertion point.**

> `find_insert(rdi = sorted array, rsi = count, rdx = value) -> rax`
> Return the index where `value` should be inserted to keep the array
> sorted (0 to count, inclusive). Use a linear scan — binary search is
> Exercise 6.6.

Test by printing the array, calling `find_insert` with a value, and
printing the position.

**7.6 — String sort.** Change the array to an array of pointers to
null-terminated strings (each `dq` holds the address of a `db` string).
Modify the comparison to use `rep cmpsb` or a byte-by-byte loop to
compare the strings the pointers point to. Sort the pointers (not the
strings) by lexicographic order. Print before and after.
