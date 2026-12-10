# Chapter 016: Branching with GOTO and ON GOTO

## Goals

You will transfer execution to a numbered line, choose a destination from a short list, and recognize when a jump makes a program difficult to follow.

## 1. GOTO transfers control

Normally, a program runs through its numbered lines in ascending order. GOTO changes that order by transferring execution to a specified line:

    10 PRINT "START"
    20 GOTO 50
    30 PRINT "THIS LINE IS SKIPPED"
    40 END
    50 PRINT "DESTINATION"
    60 END

The program prints START and DESTINATION. It skips lines 30 and 40 because line 20 jumps to 50.

A GOTO target must be a line that exists in the program. If the target is missing, GW-BASIC reports an error.

## 2. Use a condition to choose whether to jump

An IF statement can branch to a line number:

    10 INPUT "ENTER A NUMBER"; N
    20 IF N < 0 THEN 50
    30 PRINT "ZERO OR POSITIVE"
    40 END
    50 PRINT "NEGATIVE"
    60 END

Only a negative input jumps to line 50. Otherwise, execution continues at line 30.

This is useful for small programs, but many jumps can make it hard to tell where a program goes next. Use IF with short statements or loops where they better express the task.

## 3. Choose from several destinations with ON GOTO

ON...GOTO chooses a line from a list using a numeric selector:

    10 INPUT "CHOOSE 1 OR 2"; CHOICE
    20 ON CHOICE GOTO 100, 200
    30 PRINT "PLEASE CHOOSE 1 OR 2"
    40 END
    100 PRINT "YOU CHOSE ONE"
    110 END
    200 PRINT "YOU CHOSE TWO"
    210 END

Choice 1 branches to the first line in the list, 100. Choice 2 branches to the second, 200. If the selector is outside the list's valid positions, execution continues with the next line after ON...GOTO; in this example that is line 30. Always provide a safe invalid-choice path.

## 4. A small menu example

    10 PRINT "1 - GREET"
    20 PRINT "2 - ADD TWO NUMBERS"
    30 INPUT "YOUR CHOICE"; CHOICE
    40 ON CHOICE GOTO 100, 200
    50 PRINT "INVALID CHOICE"
    60 END
    100 PRINT "HELLO"
    110 END
    200 INPUT "FIRST NUMBER"; A
    210 INPUT "SECOND NUMBER"; B
    220 PRINT "SUM"; A + B
    230 END

The branches are grouped at clear destinations. As a program grows, a separate routine may be better; GOSUB and RETURN are introduced in Chapter 022.

## 5. Avoid tangled jumps

A program with jumps that move both upward and downward can become difficult to maintain. A future reader has to trace every target to understand the flow. To keep a GOTO program manageable:

- Use meaningful comments beside unusual branches.
- Keep each destination close to the feature it handles when practical.
- Include a default path for invalid selector values.
- Prefer FOR NEXT or WHILE WEND for repetition.
- Prefer GOSUB for a reusable routine that should return to its caller.

GOTO is part of GW-BASIC and is useful for reading old programs. Learning it does not mean every new program should be built from unrestricted jumps.

## Exercises

1. What does GOTO 50 do?
2. In ON CHOICE GOTO 100, 200, which line receives a selector of 2?
3. What happens when a selector is outside the list?
4. Why should a menu have an invalid-choice path?
5. Which loop structures are usually clearer for repetition?
6. Is GOTO useful when reading historical programs?

## Challenges

### Challenge A: Two-way sign check

Ask for a number and branch to a message for negative, zero, or positive. Use IF and line-number branches.

**Sample solution:**

    10 INPUT "NUMBER"; N
    20 IF N < 0 THEN 100
    30 IF N = 0 THEN 200
    40 GOTO 300
    100 PRINT "NEGATIVE"
    110 END
    200 PRINT "ZERO"
    210 END
    300 PRINT "POSITIVE"
    310 END

### Challenge B: Three-choice menu

Create a three-choice menu using ON...GOTO. Include a default message for invalid values.

**Sample solution:**

    10 PRINT "1 - RED"
    20 PRINT "2 - GREEN"
    30 PRINT "3 - BLUE"
    40 INPUT "CHOICE"; C
    50 ON C GOTO 100, 200, 300
    60 PRINT "INVALID CHOICE"
    70 END
    100 PRINT "RED"
    110 END
    200 PRINT "GREEN"
    210 END
    300 PRINT "BLUE"
    310 END

## Answers

1. It transfers execution to program line 50.
2. Line 200, the second target.
3. Control continues at the statement following ON...GOTO.
4. It tells the user what happened and avoids silently continuing as if the choice were valid.
5. FOR NEXT or WHILE WEND, depending on whether the count is known or condition-based.
6. Yes. GOTO is part of GW-BASIC and appears in many old listings, even though unstructured jumps can make new programs harder to understand.

## Key points

- GOTO changes the normal sequential flow.
- ON...GOTO maps selector 1 to the first target, selector 2 to the second, and so on.
- Provide a safe path for invalid selectors.
- Use loops and subroutines when they communicate the intent more clearly.

## References

- [Microsoft GW-BASIC User's Guide and Reference](https://bitsavers.trailing-edge.com/pdf/microsoft/gw-basic/Microsoft_GW-BASIC_Users_Guide_and_Reference_1989.pdf) — see GOTO, IF...THEN, and ON...GOTO.
