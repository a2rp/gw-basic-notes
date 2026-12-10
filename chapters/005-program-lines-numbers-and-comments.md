# Chapter 005: Program Lines, Line Numbers, and Comments

## Goals

You will read a numbered program, add and replace lines, use REM comments, and understand why line-number spacing is helpful.

## 1. A program is a numbered listing

A classic GW-BASIC program is made of program lines. A line begins with a number followed by one or more statements:

    10 PRINT "WELCOME"
    20 PRINT "THIS IS LINE 20"
    30 END

The numbers identify lines. They are not instructions to wait ten or twenty seconds, and they do not mean “repeat this many times.” GW-BASIC uses the line numbers to identify program lines and, when execution proceeds normally, follow them in numeric order.

Use LIST to inspect the program and RUN to execute it.

## 2. Leave gaps between numbers

Programmers often count by tens:

    10 PRINT "A"
    20 PRINT "C"
    30 END

If you later want to insert a line between 10 and 20, use a number such as 15:

    15 PRINT "B"

LIST will show the lines in numeric order, and RUN will display A, B, and C. The exact gap is a convenience, not a requirement. It gives you room to insert a few lines without renumbering the whole program.

## 3. Replace or remove a line

Entering a new line with a number already in the program replaces that numbered line. For example, if line 20 says PRINT "OLD", enter this:

    20 PRINT "NEW"

Then LIST the program. Line 20 now contains the new instruction.

In classic GW-BASIC, entering a line number by itself deletes that line from the current program:

    20

Try this only in a practice program. Then use LIST to confirm that line 20 is gone. You can re-enter it if needed.

## 4. Add comments with REM

A comment helps a person understand the program. GW-BASIC's REM statement marks a remark:

    10 REM Display the course title
    20 PRINT "GW-BASIC NOTES"
    30 END

The comment is not printed as program output. It is part of the program listing, so another person can read it. Write comments that explain a purpose or a non-obvious decision. A comment such as REM PRINT THE TITLE simply repeats what the next line already says.

REM starts a remark for the rest of that program line. For clarity, put a REM comment on its own numbered line.

## 5. More than one statement on a line

GW-BASIC allows statements to be separated by a colon in many contexts:

    10 A = 3: PRINT A

This is legal in classic Microsoft BASIC and displays the value of A. For beginners, prefer one main statement per numbered line. Separate lines are easier to list, edit, debug, and discuss:

    10 A = 3
    20 PRINT A
    30 END

## 6. Put the ideas together

Here is a commented version:

    10 REM Print a three-item list
    20 PRINT "PENCILS"
    30 PRINT "PAPER"
    40 PRINT "ERASER"
    50 END

Try changing line 30 by re-entering it with the same line number. Then add a new item between lines 30 and 40 using a number between them. Use LIST before RUN to check your edits.

## Exercises

1. Are line numbers quantities, delays, or identifiers for program lines?
2. Why might someone use 10, 20, and 30 instead of 1, 2, and 3?
3. What happens if you re-enter a line using a number that already exists?
4. What does REM do?
5. What does a line-number-only entry do in classic GW-BASIC?
6. Will the listing below print A, B, or C first? Explain.

       30 PRINT "C"
       10 PRINT "A"
       20 PRINT "B"
       40 END

## Challenges

### Challenge A: Insert and edit

Enter a three-line program that prints ONE and THREE. Insert a line that prints TWO between them. Then replace TWO with SECOND and confirm the listing before running it.

**Sample solution:**

    10 PRINT "ONE"
    15 PRINT "SECOND"
    20 PRINT "THREE"
    30 END

### Challenge B: Comment carefully

Add two useful REM comments to a small program that prints your name or a made-up character name. One comment should describe the whole program; the other should explain a meaningful section.

**Sample solution:**

    5 REM Print a short character profile
    10 REM First display the character's name
    20 PRINT "MIRA"
    30 PRINT "EXPLORER"
    40 END

## Answers

1. They identify program lines.
2. Gaps make it easier to insert new lines between existing ones.
3. The line with that number is replaced by the new text.
4. It marks a remark for the programmer; the text is not normal program output.
5. It deletes that numbered line from the current program.
6. A is printed first, then B, then C, because execution normally follows increasing line-number order, not the order in which lines were typed.

## Key points

- Line numbers organize a program listing and provide targets for later control-flow statements.
- Reusing a line number replaces the old line; a line number alone deletes a line.
- REM adds a human-readable comment.
- Gaps are useful; one main statement per line is easier to maintain.

## References

- [Microsoft GW-BASIC User's Guide and Reference](https://bitsavers.trailing-edge.com/pdf/microsoft/gw-basic/Microsoft_GW-BASIC_Users_Guide_and_Reference_1989.pdf) — see the sections on program lines, remarks, and line editing.
