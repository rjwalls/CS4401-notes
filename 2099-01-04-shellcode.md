---
title: "Lecture Notes: The Basics of Shellcoding"
date: 2020-01-04 03:00:00
categories: notes lecture
layout: post
challenges: stack4g-64 stack4g-sled-64 stack4g-stage-zero-64 stack4g-32
---

A code-injection exploit supplies machine instructions as data and redirects
control flow to those bytes. The injected instructions are commonly called
**shellcode**, even when they read a file, repair process state, or perform
some other task instead of launching a shell.

In this course, you will write the first shellcode payloads by hand. This makes
the connection among assembly instructions, encoded bytes, system-call
conventions, and input restrictions visible. Pwntools `shellcraft` is useful,
but we will introduce it only after constructing and inspecting these payloads.

The Stack 4 lecture sequence divides the material into four steps:

1. `stack4g-64` introduces handwritten x86-64 shellcode and null-byte
   restrictions while providing an exact payload address.
2. `stack4g-sled-64` introduces stack-use-after-return, pwntools-generated
   shellcode, environment placement, address uncertainty, and NOP sleds.
3. `stack4g-stage-zero-64` uses the same stale callback in a remote service,
   where an eight-byte first stage must read the complete payload.
4. `stack4g-32` moves to i386 shellcode and introduces an indexed off-by-one,
   a partial saved-frame-pointer overwrite, and a `leave`-based stack pivot
   under ASLR.

Each lecture problem has an instructor binary and multiple student binaries.
The first challenge varies its compiler-generated saved-return offset. The
sled and Stage Zero challenges use two overlapping 16-byte stack objects. The
32-bit challenge varies its workspace and route-table sizes. The sled target
depends on the startup environment of the user and invocation running it,
while Stage Zero discloses its remote workspace. Recover values from your
assigned artifact and execution environment rather than copying them from the
lecture.

### Shellcode is machine code

Pwntools can assemble a string of instructions into bytes:

```python
from pwn import *

context.arch = "amd64"
code = asm("""
    xor eax, eax
    /* additional instructions */
""")

print(code.hex())
print(disasm(code))
```

The processor executes the bytes, not the assembly text. Inspect both the hex
encoding and disassembly. An instruction that looks harmless in assembly may
encode an immediate using several zero bytes.

### Direct system calls

A normal C program usually invokes a library wrapper such as `read()`. Small
shellcode payloads invoke the kernel directly because the injected code cannot
assume that a convenient library call or linkage entry is available.

For x86-64 Linux, place the system-call number in `rax`, put the first six
arguments in `rdi`, `rsi`, `rdx`, `r10`, `r8`, and `r9`, and execute
`syscall`. The return value is placed in `rax`.

For example, a `read(fd, buffer, count)` call uses:

```asm
rax = 0       /* __NR_read */
rdi = fd
rsi = buffer
rdx = count
syscall
```

The first Stack 4 challenge permits only `read`, `write`, and process
termination. Before deciding what those operations can accomplish, inspect the
setup performed before the policy takes effect and the ordinary global state
the program retains. A restricted process may already hold resources that
remain useful after a policy prevents it from acquiring new ones. A stock
shell-spawning payload does not solve this problem even if its control-flow
overwrite is correct.

### Avoiding null bytes

Some input paths represent the payload as a C string or environment variable.
A null byte terminates such a value, so a payload containing `00` may be
truncated before execution. Source-level constants do not tell you whether an
instruction contains null bytes. Check the assembled result:

```python
assert b"\x00" not in code
```

Common ways to construct small values without embedding full-width zero-padded
immediates include clearing a register with `xor`, writing only the low byte,
and using `inc` or another arithmetic instruction. These are encoding choices,
not different system-call semantics.

The address of a non-PIE global may itself contain a zero byte when encoded as
an immediate. One solution is to shift the desired address left by eight bits,
replace the unused low byte with a nonzero value, load that encoded integer,
and shift the register right by eight bits at runtime. Inspect the resulting
bytes and arithmetic rather than assuming that an address written in assembly
will survive the environment-variable input path.

Null bytes in a packed saved-return address are a separate issue. The Stack 4
problems accept the overwrite through a raw input operation, so the packed
address may contain nulls even though `MAINTENANCE_PAYLOAD` may not.

### Redirecting execution

An executable stack or executable environment does not redirect control flow
by itself. In `stack4g-64`, the exploit must still calculate the saved-return
offset and replace the saved instruction pointer with the shellcode address.
An ordinary C function calls `read()` with more bytes than its local command
array can hold; the pinned compiler generates the frame and `ret` that the
exploit corrupts. Use `checksec` to inspect the relevant protections and use a
cyclic pattern to measure the offset.

The first Stack 4 problem discloses the exact address of
`MAINTENANCE_PAYLOAD`. This
removes address guessing from the first shellcoding exercise. The student and
instructor binaries have different offsets, so the lecture payload still has
to be adapted to the assigned binary.

### NOP sleds

The one-byte x86 instruction `0x90` performs no operation and continues to the
next instruction. A sequence of these instructions forms a **NOP sled**. If
control flow lands anywhere in the sled, execution proceeds through the
remaining NOPs and reaches the payload.

`stack4g-sled-64` uses a different control-flow bug. One function returns the
address of a 16-byte local repair record. After that function returns, a
diagnostic function reuses the same stack slot for a different 16-byte
structure. The second eight-byte field of the diagnostic record overlaps the
expired repair callback. Queueing prepare, diagnose, and run therefore lets the
diagnostic input supply a callback address without overwriting a saved return
address.

The eight-byte command field is too small for the pwntools-generated
`cat("flag.txt")` payload. The intended exploit places a 64 KiB NOP sled and
the shellcode in an environment variable. The challenge program does not read
that variable by name; the operating system places arguments and environment
strings in the initial stack mapping when it creates the process.

Use GDB to inspect the approximate address of the environment payload. The
address observed under the debugger may differ from an ordinary launch because
the executable path, arguments, debugger, and surrounding environment all
affect the initial stack layout. Aim near the middle of the sled so that these
ordinary differences do not require an exact address. Shell 1 disables ASLR,
which keeps the uncertainty small enough for this technique; a NOP sled does
not defeat full 64-bit ASLR.

NOP sleds compensate for bounded address uncertainty. They do not correct an
incorrect saved-return offset, a non-executable target page, or invalid
shellcode.

### Stage Zero loaders

A remote service controls its own environment, so the environment-variable
payload from the local sled exercise is not available to the student.
`stack4g-stage-zero-64` retains the same operation sequence and overlapping
structures but discloses the diagnostic workspace for the current connection.
The leak supplies the address at which the eight-byte first stage begins
executing.

The callback receives the input descriptor in `rdi`, a separate stack staging
area in `rsi`, and its capacity in `rdx`. The first stage has only eight bytes.
It pushes `rsi` to
save the staging address, clears `rax` to select `read`, executes `syscall`,
and uses `ret` to load the saved address into `rip` after the second stage
arrives. The final two bytes are padding.

The second transmission contains the complete flag-reading payload. This small
first-stage program is commonly called a read stager or Stage Zero loader.

### i386 shellcode

The i386 system-call convention uses different registers and numbers. Put the
system-call number in `eax`, place arguments in `ebx`, `ecx`, `edx`, `esi`,
`edi`, and `ebp`, and execute `int 0x80`. Addresses and saved instruction
pointers are four bytes, so use `p32()` or configure `flat()` for 32-bit words.

`stack4g-32` runs on the ASLR-enabled shell and does not disclose its stack
workspace. The program safely reads generated i386 shellcode into an
executable local array. The bug is instead an indexed write to a route-status
array: the check permits the first index beyond the end of the array. With the
compiler-generated layout used by the supplied binary, that one-byte write
clears the low byte of the caller's saved `ebp`.

This partial overwrite preserves the randomized high bytes of the stack
address. When the caller later executes `leave`, the modified frame pointer
pivots `esp` into the diagnostic workspace. The exact page-relative landing
position is not disclosed, so the end of the workspace contains repeated fake
frames rather than one assumed stack address.

The vulnerable helper also returns the real workspace pointer. The i386 ABI
places that return value in `eax`. A separate callback helper, written as an
ordinary C indirect call, causes the pinned compiler to emit a `call eax`
instruction. The executable is non-PIE, so the instruction has a stable
address even though the stack does not. The fake frames make `ret` reach that
instruction, and `call eax` then transfers control to the shellcode at the
randomized workspace address.

This sequence adds several GDB questions beyond translating system-call
numbers. Locate the route array relative to `ebp`, determine which index
reaches the saved frame pointer, trace both function epilogues, confirm the
return value in `eax`, and find the indirect call in the executable text.

### Debugging

Use GDB/GEF to inspect the process immediately before the overwritten `ret`,
at the first shellcode instruction, and before each system call. Check:

- the saved instruction-pointer offset;
- the saved frame pointer and the effect of `leave` when the challenge uses a
  pivot;
- the target page's execute permission;
- the actual shellcode bytes in memory;
- system-call numbers and argument registers; and
- the return value after each system call.

A negative system-call return value represents `-errno`. Negate it and use
`errno -l` to identify the error. An `int3` byte (`0xcc`) can provide a useful
debugging stop, but remove it from the submitted payload.

### After the lecture sequence

`Change of Address` combines the established i386 payload with an ECX-based
stack pivot and an address sled. Its pivot is the realignment epilogue generated
by GCC for an ordinary C function that must accept an older caller's stack
alignment while maintaining a 16-byte-aligned local buffer. `Life Support`
removes the usable stack and requires RIP-relative continuation addresses
through a trusted syscall gateway. `Wrong Number` examines a seccomp filter
that checks syscall numbers without checking the syscall architecture.

After you can explain the handwritten payload and its encodings from
`stack4g-64`, the sled and Stage Zero challenges use pwntools `shellcraft`
to generate the complete flag-reading payload. Disassemble and inspect
generated payloads before using them; generated code may invoke an unavailable
system call, contain bytes rejected by the input path, or rely on state the
target does not provide.
