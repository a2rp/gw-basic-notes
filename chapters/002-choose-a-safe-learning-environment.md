# Chapter 002: Choose a Safe Learning Environment

## Goals

You will choose a place to run GW-BASIC, keep practice files separate from important data, and check that the interpreter is ready before writing lessons.

## 1. Understand the parts

A usable learning setup has three parts:

1. **An interpreter** that understands GW-BASIC programs.
2. **An environment** that can run the interpreter. The original software expected DOS-era systems. On a modern computer, learners commonly use a DOS emulator.
3. **A working folder** where your practice programs and data live.

GW-BASIC was commercial software. Use a copy you are legally entitled to use. Microsoft's public source release is historically valuable, but it is source code from an early interpreter snapshot; it is not automatically a ready-to-run copy of the later GW-BASIC program. A compatible interpreter or emulator may also differ in graphics, sound, file handling, and available commands.

## 2. Make a disposable working folder

Keep exercises away from documents you care about. For example, create a folder named C:RETROGWLEARN on the host computer. In a DOS emulator, mount only that folder as a DOS drive for practice. A typical DOSBox-style session may use:

    MOUNT C C:RETROGWLEARN
    C:
    DIR

The first command tells the emulator which host folder to expose as drive C. The second changes to that emulated drive. The third lists its contents. Emulator commands are not GW-BASIC statements; they are entered at the emulator's DOS prompt.

Use the emulator documentation for your exact product and version. Some applications provide a graphical folder-mounting interface instead of these commands.

## 3. Start the interpreter

At the DOS prompt, run the interpreter executable using its installed name or full path. In a common setup the command may be:

    GWBASIC

If the command is recognized, GW-BASIC displays its prompt, commonly Ok. The exact prompt and startup banner can vary. At this point you are talking to GW-BASIC, rather than the DOS command prompt.

You can test that it is responding with a harmless direct command:

    PRINT "READY"

It should display READY. To leave GW-BASIC, the SYSTEM command returns to DOS in classic versions. Verify the behavior in your own environment before using unfamiliar commands.

## 4. A safe setup checklist

Before doing file exercises, check these items:

- You know which host folder is mounted.
- The mounted folder contains only practice files or disposable copies.
- You can distinguish the emulator prompt from the GW-BASIC Ok prompt.
- You know how to return to the emulator or close it.
- You have not enabled access to real devices or shared folders that the exercise does not need.
- You have confirmed which GW-BASIC-compatible version is running.

Programs in this course that write, rename, or delete files will be introduced later and marked clearly. Until then, do not type a command from an unknown listing just because it looks short.

## 5. Common setup problems

### “Bad command or file name”

You may be at the DOS prompt and the executable is not in the current directory or search path. Check the path and the emulator's mounted drive. Do not download a random executable to solve the problem.

### GW-BASIC starts but a feature looks different

The interpreter version, emulator, and emulated hardware may affect output. Keep a note of the versions you are using. For text-only examples, a visible difference may be harmless; for graphics and sound, compare against the documentation for your exact environment.

### Your file is not where you expect

The emulator sees mounted folders as DOS drives. Check the current drive and directory inside the emulator. Also remember that a host operating system and a DOS environment may display paths differently.

## Exercises

1. Name the three parts of a learning setup described above.
2. Why should practice happen in a disposable folder?
3. Is MOUNT C C:RETROGWLEARN a GW-BASIC command? Where would you enter it?
4. What should you do if an old example tries to access a device your emulator does not provide?
5. At which prompt would you type PRINT "READY": the DOS prompt or GW-BASIC's prompt?

## Challenges

### Challenge A: Draw your environment

Write down the path to your host practice folder, how it appears inside the emulator, and the command or menu action that starts GW-BASIC. Do not include passwords or personal paths in shared notes.

**Sample answer:** Host folder C:RETROGWLEARN; mounted as DOS drive C; run GWBASIC at the emulator's DOS prompt.

### Challenge B: Safe start and exit

In your environment, start GW-BASIC, run the harmless READY test, then leave the interpreter using the documented exit method. Record which prompt you see before and after. Do not create or remove files for this challenge.

**Sample result:** DOS prompt → GW-BASIC Ok prompt → PRINT "READY" → READY appears → SYSTEM → DOS prompt.

## Answers

1. An interpreter, an environment that runs it, and a working folder.
2. A disposable folder prevents experiments from changing important files.
3. No. It is a DOSBox-style emulator command, entered at the emulator's DOS prompt.
4. Skip the example or configure a documented, isolated emulated device. Never point it at important real hardware or data.
5. At GW-BASIC's prompt.

## Key points

- Keep the emulator, interpreter, and host working folder distinct in your mind.
- Use software you are entitled to use and consult the documentation for your exact version.
- Start with harmless text-only commands and a disposable working folder.

## References

- [Microsoft GW-BASIC source repository](https://github.com/microsoft/GW-BASIC) — historical interpreter source; its README describes the released snapshot and its historical purpose.
- [Microsoft GW-BASIC User's Guide and Reference](https://bitsavers.trailing-edge.com/pdf/microsoft/gw-basic/Microsoft_GW-BASIC_Users_Guide_and_Reference_1989.pdf) — primary reference material for the DOS interpreter. Emulator setup instructions vary by product; consult the emulator's own manual.
