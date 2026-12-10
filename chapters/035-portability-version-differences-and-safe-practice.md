# Chapter 035: Portability, Version Differences, and Safe Practice

## Goals

You will identify assumptions that make GW-BASIC programs environment-specific, compare dialects carefully, preserve program files safely, and prepare a portability checklist.

## 1. GW-BASIC versions and related interpreters differ

GW-BASIC is one interpreter and dialect in a wider BASIC family. Different versions and related products may vary in commands, graphics modes, keyboard behavior, file syntax, memory limits, and error messages.

Microsoft's open-source historical snapshot is valuable for studying the interpreter's history, but it does not mean every commercial GW-BASIC release is identical or that all old GW-BASIC features are available in a modern emulator. Check the version and manual that match the program you are running.

## 2. A program can depend on its environment

Before sharing or moving a program, check whether it assumes:

- A particular DOS path or filename format.
- A screen mode, color palette, or graphics adapter.
- A printer, serial port, or other device.
- A specific character set or keyboard layout.
- A particular record length or binary file layout.
- A certain amount of memory or a specific interpreter version.

A text-only calculator will usually be easier to move than a program that accesses hardware memory or uses a graphics mode.

## 3. Save formats matter

GW-BASIC's normal SAVE form stores an interpreter-oriented program file. The ASCII option stores a text listing:

    SAVE "PROGRAM.BAS"
    SAVE "PROGRAM.TXT", A

The text listing is useful for reading, exchanging, and using operations that require ASCII source, such as CHAIN MERGE. Keep a working native copy as well. If a target interpreter cannot load the tokenized file, try a documented ASCII workflow rather than assuming the file is corrupt.

Always test a saved copy before replacing your only version.

## 4. Porting to another BASIC is a translation task

Do not rename a GW-BASIC file and assume it will run unchanged in QBASIC, QuickBASIC, Visual Basic, or another BASIC. Compare:

- Line-number rules and control flow.
- Variable typing and conversion behavior.
- String functions and comparison rules.
- INPUT and file I/O syntax.
- Graphics and sound commands.
- Error handling and system access.
- Reserved words and function names.

Translate one feature at a time and test after each change. Keep the original program unchanged so that you can compare behavior.

## 5. Safe practice with old system features

Use a disposable folder and an isolated emulator. Be especially careful with:

- KILL, RMDIR, and output mode, which can remove or replace files.
- SHELL, which runs a command in the surrounding environment.
- COM and LPT devices, which may send data to real hardware.
- PEEK, POKE, DEF SEG, CALL, BLOAD, and BSAVE, which can interact with machine memory.
- Random files, which use binary layouts that may not be portable.

Read a command's reference entry before running an unfamiliar example. Do not copy a command from a random source into a directory containing important data.

## 6. Document your environment

When an example behaves differently, record:

- Interpreter name and version.
- Emulator and version.
- Selected screen mode.
- Host and emulated working directories.
- Exact input and error message.
- The smallest program that reproduces the behavior.

This turns “it does not work” into a useful report that can be investigated.

## 7. A portability checklist

Before sharing a program, ask:

1. Does it use only features available in the target interpreter?
2. Are file paths relative to a known working folder?
3. Does it avoid machine-specific addresses and device assumptions?
4. Are screen modes and color attributes documented?
5. Are numeric types and conversion rules appropriate?
6. Does the receiver know whether the program is tokenized or ASCII?
7. Have the examples been tested in the intended environment?

If a feature cannot be made portable, state the limitation clearly rather than implying universal compatibility.

## Exercises

1. Why might the 1983 source snapshot differ from a later commercial release?
2. What is the difference between normal SAVE and SAVE with the ASCII option?
3. Name three features that can make a program environment-specific.
4. Is porting a program to another BASIC just a matter of renaming the file?
5. Why should the original source remain unchanged during a port?
6. What environment details help reproduce a bug?
7. Which operations should only be tested in an isolated folder?

## Challenges

### Challenge A: Audit a sample

Choose a small program you wrote. Mark every line that depends on a specific screen mode, file path, device, memory address, or interpreter feature. Rewrite the comments so another learner knows the assumptions.

**Sample note:** “Requires a GW-BASIC-compatible interpreter with SCREEN 1 support. Uses only text output otherwise.”

### Challenge B: Save in both forms

Save a copy of a short program in the native format and ASCII. Confirm that you can list or load each form using the commands supported by your interpreter. Do not overwrite your original.

### Challenge C: Porting plan

Choose a GW-BASIC feature and explain what you would check before translating it to another BASIC dialect.

**Sample answer:** For PRINT USING, compare format-string syntax and rounding rules, then test representative values in both interpreters.

## Answers

1. The source snapshot represents a particular historical state; later interpreter releases may contain changes.
2. Normal SAVE stores a GW-BASIC-oriented program file; the ASCII option stores a text listing.
3. Examples: screen mode, printer or serial device, memory access, path syntax, binary record layout, or version-specific command.
4. No. Syntax and behavior differ between dialects.
5. The original is the reference for comparison and can be restored if the translation fails.
6. Interpreter and emulator versions, mode, paths, input, and the exact error message.
7. File deletion/replacement, shell commands, device I/O, and direct memory operations.

## Key points

- Version and emulator differences affect behavior.
- Keep both readable and native program copies when useful.
- Porting requires deliberate translation and testing.
- Isolate destructive, device, and memory operations.

## References

- [Microsoft GW-BASIC source repository](https://github.com/microsoft/GW-BASIC) — historical source release and its stated scope.
- [Microsoft GW-BASIC User's Guide and Reference](https://bitsavers.trailing-edge.com/pdf/microsoft/gw-basic/Microsoft_GW-BASIC_Users_Guide_and_Reference_1989.pdf) — primary reference for syntax and version-era behavior.
