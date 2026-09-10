---
title: "Lecture Notes: The Basics of Shellcoding"
date: 2020-01-04 03:00:00
categories: notes lecture
layout: post
challenges: stack4g-64 stack4g-sled-64 stack4g-32
---

A code-injection exploit supplies machine instructions as data and redirects
control flow to those bytes. The injected instructions are commonly called
**shellcode**, even when they read a file, repair process state, or perform
some other task instead of launching a shell.

In this course, you will write the first shellcode payloads by hand. This makes
the connection among assembly instructions, encoded bytes, system-call
conventions, and input restrictions visible. Pwntools `shellcraft` is useful,
but we will introduce it only after constructing and inspecting these payloads.

The Stack 4 lecture sequence divides the material into three steps:

1. `stack4g-64` introduces handwritten x86-64 shellcode and null-byte
   restrictions while providing an exact code address.
2. `stack4g-sled-64` reuses the same payload and introduces address uncertainty
   and NOP sleds.
3. `stack4g-32` translates the established payload to i386 registers, `p32()`,
   and `int 0x80`.

Each lecture problem has an instructor binary and multiple student binaries.
The exploit method is the same, but the compiler-generated saved-return offset
differs. Recover the value from your assigned artifact rather than copying the
lecture value.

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

The first Stack 4 challenge records an already-open flag descriptor, writable
scratch address, and scratch size in a C `repair_context` structure. The
shellcode loads those fields before making its `read` and `write` system calls.
This is ordinary program state rather than a private register convention. Its
sandbox permits only `read`, `write`, and process termination. A stock
shell-spawning payload or a payload that tries to open the flag therefore fails
even if its control-flow overwrite is correct.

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
address may contain nulls even though `REPAIR_CODE` may not.

### Redirecting execution

An executable stack or executable environment does not redirect control flow
by itself. The exploit must still calculate the saved-return offset and replace
the saved instruction pointer with the shellcode address. In the lecture
binaries, an ordinary C function calls `read()` with more bytes than its local
command array can hold; the pinned compiler generates the frame and `ret` that
the exploit corrupts. Use `checksec` to inspect the relevant protections and
use a cyclic pattern to measure the offset.

The first Stack 4 problem discloses the exact address of `REPAIR_CODE`. This
removes address guessing from the first shellcoding exercise. The student and
instructor binaries have different offsets, so the lecture payload still has
to be adapted to the assigned binary.

### NOP sleds

The one-byte x86 instruction `0x90` performs no operation and continues to the
next instruction. A sequence of these instructions forms a **NOP sled**. If
control flow lands anywhere in the sled, execution proceeds through the
remaining NOPs and reaches the payload.

`stack4g-sled-64` reports a lower bound that is between zero and 255 bytes
below the real environment address. Placing a 256-byte NOP sled before the
previous payload creates a range of valid targets. Work out which address is
inside that sled for every possible reported error rather than repeatedly
guessing stack addresses.

NOP sleds compensate for bounded address uncertainty. They do not correct an
incorrect saved-return offset, a non-executable target page, or invalid
shellcode.

### i386 shellcode

The i386 system-call convention uses different registers and numbers. Put the
system-call number in `eax`, place arguments in `ebx`, `ecx`, `edx`, `esi`,
`edi`, and `ebp`, and execute `int 0x80`. Addresses and saved instruction
pointers are four bytes, so use `p32()` or configure `flat()` for 32-bit words.

`stack4g-32` supplies the same logical repair-context state as the first x86-64
exercise. The structure fields and pointers are now four bytes, and the
compiler generates an ordinary i386 stack frame around the vulnerable
`read()`. The work is to translate a known read/write algorithm, not to learn a
new payload and a stack pivot at the same time. Compare the final i386 bytes
and disassembly with the x86-64 version.

### Debugging

Use GDB/GEF to inspect the process immediately before the overwritten `ret`,
at the first shellcode instruction, and before each system call. Check:

- the saved instruction-pointer offset;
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

After you can explain the handwritten payload and its encodings, pwntools
`shellcraft` becomes a useful source of candidate shellcode. Disassemble and
inspect generated payloads before using them; generated code may invoke a
forbidden system call, contain bytes rejected by the input path, or rely on
state the target does not provide.
