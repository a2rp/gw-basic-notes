# Chapter 033: Edit, List, Renumber, and Debug Programs

## Goals

You will inspect and edit numbered lines, use AUTO and RENUM carefully, trace program execution, and follow a repeatable debugging routine.

## 1. Inspect the program with LIST

LIST displays the current program:

    LIST

You can also list a range of lines using the line-range form supported by your GW-BASIC version. Listing a smaller section helps when a program is long. LLIST sends the listing to a configured line printer; use it only when you intend to print.

Before changing a program, use LIST and save a backup. This gives you a known version to return to if an edit goes wrong.

## 2. Edit numbered lines

To replace a line, re-enter its number with the new contents:

    20 PRINT "UPDATED MESSAGE"

To remove a line, enter its line number by itself, or use DELETE with a line or range. Deleting lines changes the program in memory; save a backup first if the current version matters.

EDIT line-number opens the interpreter's editor at the chosen line. Its keys and behavior depend on the GW-BASIC version and emulator keyboard mapping. Use the manual for the exact editor commands.

AUTO can generate line numbers while you enter a program. A common form is AUTO followed by a starting line and optional increment. Because editor behavior differs slightly among implementations, practice AUTO and EDIT on a short disposable program before using them on important work.

## 3. Renumber a program with RENUM

RENUM changes program line numbers and adjusts many line-number references, such as GOTO, GOSUB, and RESTORE targets. The full command accepts an optional new starting line, an optional old line at which to begin, and an optional increment.

For example, in a copy of a short program, you can try:

    RENUM 100, 10, 10

This starts renumbering at 100 for the original lines from 10 onward, using increments of 10. Check the command syntax for your version before relying on an exact form. RENUM may report an error if a referenced line does not exist or cannot be renumbered.

After renumbering, use LIST and test the program. Do not assume every number stored as ordinary data or computed at runtime can be recognized as a line reference.

## 4. Trace execution with TRON and TROFF

TRON turns on a line trace that displays line numbers as the program runs. TROFF turns that trace off:

    TRON
    RUN
    TROFF

The trace helps show which lines execute and in what order. It can reveal a branch that skips a line or a loop that repeats unexpectedly. Trace output can become noisy in a long loop, so turn it off after the test.

## 5. Stop and continue during debugging

STOP pauses program execution. CONT resumes after a stop or break when the program state still permits it. Use these commands for controlled investigation, not as a substitute for an exit path in a finished program.

If you change program lines after a stop, CONT may no longer be valid. Restart the program when the current state is uncertain.

## 6. Debug one problem at a time

A reliable debugging sequence is:

1. Reproduce the problem with the same input.
2. Read the error message and note the line.
3. LIST the relevant section.
4. Trace values by hand or use TRON.
5. Change one thing.
6. RUN again with the same input.
7. Save a working version after the fix.

For a wrong total, check whether the accumulator was initialized and whether each loop pass adds to the old value. For a wrong branch, check the comparison and target line. For a file error, check the current directory and filename.

## Exercises

1. Which command displays the program listing?
2. Which command sends a listing to a printer?
3. What does RENUM change?
4. What do TRON and TROFF do?
5. What can CONT do after a STOP?
6. Why should you save a backup before DELETE or RENUM?
7. If a program calculates a wrong total, what should you inspect first?

## Challenges

### Challenge A: Fix the accumulator

This program prints the wrong total. Identify the mistake and fix it:

    10 TOTAL = 0
    20 FOR I = 1 TO 5
    30 TOTAL = I
    40 NEXT I
    50 PRINT TOTAL
    60 END

**Solution:** Line 30 replaces TOTAL instead of adding to it. Change it to:

    30 TOTAL = TOTAL + I

The result should be 15.

### Challenge B: Trace a branch

Turn on TRON and run this program. Write down which lines are executed:

    10 N = 2
    20 IF N = 2 THEN 40
    30 PRINT "SKIPPED"
    40 PRINT "DONE"
    50 END

**Answer:** Line 10, line 20, line 40, and line 50 execute. Line 30 is skipped.

### Challenge C: Renumber a copy

Save a copy of a small program, run RENUM on the copy, LIST it, then run it. Confirm that branches still reach the intended lines. Keep the original file unchanged for comparison.

## Answers

1. LIST.
2. LLIST.
3. It changes program line numbers and adjusts recognized line references.
4. TRON displays executed line numbers; TROFF turns that trace off.
5. It resumes execution after a stop or break if the program state remains valid.
6. Those operations change or remove the current listing and can be hard to undo.
7. Check initialization and whether the loop accumulates or overwrites the value.

## Key points

- LIST, EDIT, AUTO, DELETE, and RENUM help maintain line-numbered programs.
- Save a backup before large edits or renumbering.
- TRON/TROFF reveal execution order.
- Change one thing at a time and rerun with the same input.

## References

- [Microsoft GW-BASIC User's Guide and Reference](https://bitsavers.trailing-edge.com/pdf/microsoft/gw-basic/Microsoft_GW-BASIC_Users_Guide_and_Reference_1989.pdf) — see AUTO, CONT, DELETE, EDIT, LIST, LLIST, RENUM, STOP, TRON, and TROFF.
