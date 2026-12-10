# Chapter 004: Interactive Mode and Program Mode

## Goals

You will distinguish an immediate command from a stored program line, predict what happens to a value entered directly, and know when to use RUN.

## 1. Two ways to give instructions

GW-BASIC can respond to an instruction immediately, or store numbered lines as a program.

An immediate command has no line number:

    PRINT "THIS APPEARS NOW"

GW-BASIC executes it as soon as you press Enter. You do not need RUN for this command.

A numbered line is stored in the current program:

    10 PRINT "THIS APPEARS WHEN THE PROGRAM RUNS"
    20 END

GW-BASIC stores the lines. It does not display the quoted message just because you typed them. Use RUN to execute the stored program.

The terms **direct mode** and **immediate mode** are used for commands executed at once. **Program mode** refers to working with stored, numbered program lines. The prompt may look the same while you enter either kind of instruction; the presence or absence of a line number is the practical clue.

## 2. Compare the results

Try these steps one at a time:

    PRINT 8 * 2
    10 PRINT 8 * 2
    LIST
    RUN

The first line calculates and displays a result immediately. The second line is stored. LIST shows it in the program listing. RUN executes it. Since both examples calculate the same expression, the output number is the same; what changes is when the calculation is performed.

## 3. Direct commands can help you experiment

Immediate mode is useful for a quick calculation or for testing a small expression:

    PRINT 10 / 4
    PRINT "A" + "B"

The second example joins two string values in classic BASIC dialects that support string concatenation with plus. If your interpreter reports an error, check that it is a GW-BASIC-compatible interpreter and that the statement was typed exactly.

You can also test a variable directly:

    N = 12
    PRINT N

The value is available in the current interpreter session. It is not automatically a saved program. To keep instructions for another session, put them on numbered lines and save the program.

## 4. A stored program is repeatable

A useful program can be run repeatedly without retyping every command:

    10 PRINT "FIRST RUN"
    20 PRINT "SECOND LINE"
    30 END

Now enter RUN twice. You should see the same two output lines twice. The stored program remains available until you clear it, replace its lines, load another program, or exit the interpreter. Save it if you want a file copy.

## 5. Don't confuse command output with program output

When you type LIST, GW-BASIC displays the source listing. When you type RUN, the program executes. LIST is an interpreter command, not a line of the example program. For instance:

    10 PRINT "HELLO"
    20 END

LIST displays these instructions. RUN displays HELLO. The distinction helps you diagnose whether a program was stored correctly or merely typed as a direct command.

## Exercises

1. Which instruction runs immediately: PRINT "NOW" or 10 PRINT "LATER"?
2. After entering 10 PRINT "LATER", what command executes the stored line?
3. What is the purpose of LIST?
4. Does a direct calculation automatically become part of a saved program?
5. What will happen when you type RUN twice after storing the section 4 example?
6. Which action displays the source code: LIST or RUN?

## Challenges

### Challenge A: Try, then save

Use direct mode to calculate 6 + 7. Then store a program that prints a label and the same calculation. Save it, clear the program, load it again, and run it.

**Sample program:**

    10 PRINT "SIX PLUS SEVEN IS"
    20 PRINT 6 + 7
    30 END

Expected output includes the label and the result 13. The direct calculation is a separate action and does not become part of this listing automatically.

### Challenge B: Explain the difference

Write a two-sentence explanation of what happens when you enter PRINT "TEST" and when you enter 10 PRINT "TEST".

**Sample answer:** The first instruction prints TEST immediately. The numbered instruction is stored as a program line and prints TEST when the program is run.

## Answers

1. PRINT "NOW" executes immediately; the numbered line is stored.
2. RUN.
3. LIST displays the current stored program.
4. No. It is an immediate action, unless you also enter it as a numbered program line and save that program.
5. It runs the stored program twice, displaying the two messages on each run.
6. LIST.

## Key points

- A line without a line number is usually an immediate command.
- A numbered line is stored in the current program.
- RUN executes stored lines; LIST displays them.
- Immediate experiments are not a substitute for saving a program.

## References

- [Microsoft GW-BASIC User's Guide and Reference](https://bitsavers.trailing-edge.com/pdf/microsoft/gw-basic/Microsoft_GW-BASIC_Users_Guide_and_Reference_1989.pdf) — see the guide's discussion of direct and indirect statements.
