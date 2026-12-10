# Chapter 003: Start the Interpreter and Save Programs

## Goals

In this chapter you will learn the difference between starting GW-BASIC and running a program, enter a numbered program, save it, list it, and load it again.

## 1. Start GW-BASIC

At the DOS prompt, enter the command or path that starts your GW-BASIC interpreter. When you see its prompt, you can enter GW-BASIC commands. The prompt is commonly Ok, though startup messages can differ by version.

If you are using an emulator, first make sure it is in your learning folder. The emulator's DOS prompt and GW-BASIC's prompt are separate places. A GW-BASIC command entered at DOS may be reported as an unknown command; a DOS command entered at the GW-BASIC prompt may produce a syntax error.

## 2. Enter a program

Type these lines at the GW-BASIC prompt, pressing Enter after each line:

    10 PRINT "MY FIRST SAVED PROGRAM"
    20 PRINT 4 + 6
    30 END

A line beginning with a number is stored in the program. To inspect the stored listing, enter:

    LIST

GW-BASIC should show the numbered lines. To execute the current program, enter:

    RUN

Expected visible output:

    MY FIRST SAVED PROGRAM
    10

The numeric PRINT formatting can include spaces depending on the dialect and emulator.

## 3. Save your work

At the GW-BASIC prompt, save the current program with a filename:

    SAVE "FIRST.BAS"

This saves the program in the current DOS directory as a GW-BASIC program file. The normal saved form is tokenized for the interpreter. The ASCII option stores a text listing instead:

    SAVE "FIRST.TXT",A

Use filenames that are simple and recognizable. The original DOS environment commonly used short filenames; emulator and version behavior can vary. Confirm the exact file exists by returning to DOS and using the directory-list command, or by using the file listing feature supported by your interpreter.

Saving is different from running. RUN executes what is currently in memory; SAVE writes that program to a file so it can be used later.

## 4. Load a saved program

To load a program file back into GW-BASIC, use:

    LOAD "FIRST.BAS"

Then check it with:

    LIST

And run it with:

    RUN

Loading replaces the current program in memory. Save any unsaved work before loading a different file. A program stored with the ASCII option can also be loaded by name in compatible GW-BASIC versions; consult the manual if you move files between dialects.

## 5. A complete save-and-reload practice

At the GW-BASIC prompt:

    NEW
    10 PRINT "SAVE, THEN LOAD"
    20 PRINT "PRACTICE MAKES PROGRAMMING CLEARER"
    30 END
    SAVE "PRACTICE.BAS"
    NEW
    LIST
    LOAD "PRACTICE.BAS"
    LIST
    RUN

NEW clears the program from memory. The first LIST after NEW should show no program lines. LOAD brings the saved program back. If the text appears in LIST and RUN displays the two sentences, the round trip worked.

Use NEW only after saving anything you want to keep. It clears the in-memory program; it does not mean “save a new version.”

## 6. Keep files organized

Use one folder for this course and choose filenames that describe their contents. For example:

- HELLO.BAS — first greeting
- LOOP1.BAS — a loop exercise
- GAME.BAS — a small game

If you save multiple versions, use simple version suffixes such as CALC1.BAS and CALC2.BAS. Do not overwrite your only working copy until you have confirmed the new file runs.

## Exercises

1. What does LIST do? What does RUN do?
2. Which command writes the current program to FIRST.BAS?
3. What does NEW do to the program currently in memory?
4. Why should you save before loading a different file?
5. Enter the two-line program in section 5, save it, clear memory, load it, and run it.
6. What is the difference between SAVE "FIRST.BAS" and SAVE "FIRST.TXT",A?

## Challenges

### Challenge A: Make a personalized greeting

Write a program with three PRINT statements: one greeting, your chosen learning goal, and a final encouragement. Save it using a descriptive filename, clear memory, load it, and run it.

**Sample solution:**

    10 PRINT "WELCOME TO MY GW-BASIC PRACTICE"
    20 PRINT "TODAY I AM LEARNING TO SAVE PROGRAMS"
    30 PRINT "KEEP GOING"
    40 END

Save it as GREET.BAS, then use NEW, LOAD "GREET.BAS", and RUN.

### Challenge B: Compare the two save forms

Save a short program once in the normal form and once using the ASCII option. Return to DOS and inspect the file names and sizes. Do not edit or delete them during this exercise.

**Expected observation:** Both files represent the same program, but the normal saved file is intended for the GW-BASIC interpreter while the ASCII option is a text listing. Exact file sizes depend on the program and interpreter version.

## Answers

1. LIST displays the stored program listing. RUN executes the stored program.
2. SAVE "FIRST.BAS".
3. It clears the current program from memory.
4. Loading replaces the current in-memory program, so unsaved edits could be lost.
5. The two sentences should appear, in order, after RUN.
6. The first is the normal saved program format. The second requests ASCII text output; the A option is part of GW-BASIC's SAVE syntax.

## Key points

- Use LIST to inspect, RUN to execute, SAVE to preserve, and LOAD to restore a program.
- NEW clears the in-memory program; it does not save it.
- Keep a backup before replacing important work.

## References

- [Microsoft GW-BASIC User's Guide and Reference](https://bitsavers.trailing-edge.com/pdf/microsoft/gw-basic/Microsoft_GW-BASIC_Users_Guide_and_Reference_1989.pdf) — see the sections on immediate commands and the SAVE, LOAD, LIST, RUN, and NEW commands. Exact options may vary in compatible interpreters.
