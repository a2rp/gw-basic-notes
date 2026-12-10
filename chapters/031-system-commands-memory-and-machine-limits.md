# Chapter 031: System Commands, Memory, and Machine Limits

## Goals

You will recognize commands that interact with DOS or the computer, inspect files safely, understand why memory operations are advanced, and avoid running destructive examples casually.

## 1. GW-BASIC lives inside an environment

GW-BASIC programs run within an interpreter and, traditionally, the DOS operating system. Some commands inspect or change the current directory, run an external command, or return to DOS. These operations are different from ordinary calculations.

A harmless file-listing command can show files in the current directory:

    FILES "*.BAS"

This is useful for confirming that a practice program exists. Wildcard behavior and path syntax follow the DOS environment or emulator.

## 2. Directory and file commands change the environment

Commands such as CHDIR, MKDIR, and RMDIR change or manage directories. KILL deletes a file. SHELL runs a DOS command. SYSTEM exits GW-BASIC and returns to DOS.

These are not ordinary print statements. A wrong path or filename can change important data. Do not copy a KILL, RMDIR, or SHELL example unless you understand exactly what it will affect. Keep all experiments within the disposable folder from Chapter 002.

For safe learning, first practice the read-only FILES command. Learn file creation and output separately with Chapter 024, and do not test deletion commands on real documents.

## 3. Memory is limited and visible

GW-BASIC was designed for computers with much less memory and processing power than modern machines. Program size, arrays, string storage, and graphics buffers all consume resources.

FRE can report available string memory:

    10 PRINT FRE(0)
    20 END

The reported value depends on the interpreter and environment. Calling the string form of FRE can trigger memory cleanup, which may take time on a real legacy system. The function is useful for studying resource limits; it is not a modern operating-system memory monitor.

Large arrays and many long strings may exhaust available memory. Use the smallest array and string sizes that fit the task.

## 4. PEEK and POKE access memory directly

PEEK reads a byte from a memory address. POKE writes a byte to an address. DEF SEG selects a memory segment used by some low-level operations. These features can access hardware-specific memory locations and can corrupt the running program or display if used incorrectly.

Do not run arbitrary PEEK, POKE, DEF SEG, BLOAD, BSAVE, CALL, or USR examples from an unknown listing. Only study such code with documentation for the exact machine and emulator, and use a fully isolated environment. This course explains what these features mean; it does not require writing to real hardware memory.

## 5. Binary memory files are not ordinary documents

BSAVE and BLOAD store or restore memory blocks. These files are binary data, not text files. Their addresses, sizes, and content depend on the target machine and program. A file that is valid for one graphics adapter or interpreter may be invalid on another.

Use the sequential file techniques from Chapter 024 for ordinary readable text. Use binary memory operations only when you have a clear format specification and a safe test setup.

## 6. Keep portability in mind

Old programs may assume a particular:

- DOS version and directory structure.
- Amount and organization of available memory.
- Display adapter, graphics mode, or palette.
- Printer or serial device.
- Keyboard layout or character encoding.

When a program fails on a modern emulator, record the interpreter and emulator versions, isolate the smallest failing example, and compare it with the original reference. Do not assume the problem is in your code alone; the environment may be different.

## Exercises

1. Which command lists files matching a pattern?
2. Which command returns from GW-BASIC to DOS?
3. Is KILL a read-only command?
4. What does FRE report?
5. What can POKE do?
6. Why are BSAVE files not normal text documents?
7. Name two environmental assumptions that can make an old program nonportable.

## Challenges

### Challenge A: Inspect without changing

In your disposable folder, use FILES to list the GW-BASIC program files. Record which files you see. Do not create, rename, or delete anything for this challenge.

**Sample command:**

    FILES "*.BAS"

### Challenge B: Research a command safely

Choose one command from CHDIR, MKDIR, RMDIR, SHELL, or SYSTEM. Read its manual entry. Write a short note describing its effect and one reason to be cautious. Do not execute a command that changes or deletes anything.

### Challenge C: Estimate resource needs

Plan a numeric array with 100 values. Before allocating it, write down the highest subscript under OPTION BASE 0 and under OPTION BASE 1. Explain why array memory and element type matter.

**Answer:** With base 0, indices 0 through 99 provide 100 elements. With base 1, indices 1 through 100 provide 100 elements. The variable type affects the storage used per element.

## Answers

1. FILES.
2. SYSTEM.
3. No. KILL deletes a file.
4. Available string memory in the GW-BASIC environment.
5. It writes a byte directly to a memory address, which can affect hardware or program state.
6. They contain binary memory data with machine-dependent addresses and structures.
7. Examples: display adapter, DOS paths, available memory, printer, serial device, or interpreter version.

## Key points

- File and system commands can affect the environment outside the program.
- Treat deletion, shell, and memory operations as advanced.
- Legacy hardware assumptions affect compatibility.
- Use isolated folders and read the reference before running unfamiliar commands.

## References

- [Microsoft GW-BASIC User's Guide and Reference](https://bitsavers.trailing-edge.com/pdf/microsoft/gw-basic/Microsoft_GW-BASIC_Users_Guide_and_Reference_1989.pdf) — see FILES, SYSTEM, SHELL, FRE, PEEK, POKE, DEF SEG, BLOAD, and BSAVE.
