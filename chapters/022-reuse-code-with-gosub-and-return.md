# Chapter 022: Reuse Code with GOSUB and RETURN

## Goals

You will call a reusable subroutine, return to the statement after the call, pass information through shared variables, and select a subroutine with ON...GOSUB.

## 1. What is a subroutine?

A subroutine is a section of a program that performs a task. In GW-BASIC, GOSUB transfers execution to a numbered line. RETURN transfers execution back to the statement after the matching GOSUB.

    10 PRINT "MAIN PROGRAM"
    20 GOSUB 100
    30 PRINT "BACK IN MAIN"
    40 END
    100 PRINT "INSIDE SUBROUTINE"
    110 RETURN

The output order is MAIN PROGRAM, INSIDE SUBROUTINE, BACK IN MAIN. Line 40 ends the main program before execution can fall through into the subroutine listing.

## 2. Call one subroutine several times

    10 FOR I = 1 TO 3
    20 GOSUB 100
    30 NEXT I
    40 END
    100 PRINT "HELLO"
    110 RETURN

Each GOSUB call enters line 100. RETURN resumes at line 30, which advances the loop. The same routine prints HELLO three times.

Subroutine code is still part of the same program and uses the program's variables. GW-BASIC does not automatically give each subroutine a separate local copy of ordinary variables.

## 3. Share values through variables

A common pattern is to set a variable, call a subroutine, and let the routine use that variable:

    10 MESSAGE$ = "WELCOME"
    20 GOSUB 100
    30 MESSAGE$ = "KEEP PRACTICING"
    40 GOSUB 100
    50 END
    100 PRINT MESSAGE$
    110 RETURN

The subroutine reads MESSAGE$ each time it is called. The second call sees the new value.

This is not a parameter list like DEF FN. The subroutine and main program share the same variables, so choose clear names and document which values a routine expects.

## 4. Use ON...GOSUB for a small menu

ON...GOSUB selects a subroutine from a list of line numbers:

    10 PRINT "1 - GREETING"
    20 PRINT "2 - GOODBYE"
    30 INPUT "CHOICE"; CHOICE
    40 ON CHOICE GOSUB 100, 200
    50 PRINT "MENU FINISHED"
    60 END
    100 PRINT "HELLO"
    110 RETURN
    200 PRINT "GOODBYE"
    210 RETURN

Choice 1 calls line 100; choice 2 calls line 200. RETURN comes back to line 50. If the choice is outside the list's valid positions, execution continues after the ON...GOSUB statement. The example then prints MENU FINISHED, so for a real menu you should check the choice and provide an explicit invalid-choice message.

## 5. GOSUB is different from GOTO

GOTO transfers to a line and does not remember a return point. GOSUB records where it came from so RETURN can resume there.

Use GOSUB for a routine that should finish and return. Use GOTO for a deliberate branch where no automatic return is expected. Mixing them carelessly can cause a RETURN without a matching GOSUB or leave the program at the wrong line.

## 6. Keep subroutine destinations organized

Place subroutines after the main program's END or in a clearly marked section. Use REM comments to label them:

    100 REM PRINT THE CURRENT STATUS
    110 PRINT STATUS$
    120 RETURN

Each call should have a matching RETURN path. If a routine can branch to several places, check that every successful path returns correctly.

## Exercises

1. What does GOSUB remember?
2. Which statement returns from a subroutine?
3. Where does execution continue after RETURN?
4. Does GOSUB automatically create local variables?
5. How does GOSUB differ from GOTO?
6. In ON CHOICE GOSUB 100, 200, which target is selected for CHOICE equal to 2?

## Challenges

### Challenge A: Reusable heading

Write a subroutine that prints a title and a separator. Call it twice from the main program.

**Sample solution:**

    10 TITLE$ = "FIRST REPORT"
    20 GOSUB 100
    30 TITLE$ = "SECOND REPORT"
    40 GOSUB 100
    50 END
    100 PRINT TITLE$
    110 PRINT "------------"
    120 RETURN

### Challenge B: Two menu routines

Create a menu where choice 1 prints a greeting and choice 2 prints a help message. Use ON...GOSUB and include an invalid-choice response.

**Sample solution:**

    10 PRINT "1 - GREET"
    20 PRINT "2 - HELP"
    30 INPUT "CHOICE"; C
    40 IF C < 1 OR C > 2 THEN 70
    50 ON C GOSUB 100, 200
    60 GOTO 80
    70 PRINT "INVALID CHOICE"
    80 END
    100 PRINT "HELLO"
    110 RETURN
    200 PRINT "TYPE A NUMBER TO SELECT"
    210 RETURN

### Challenge C: Document shared data

Create one variable that a subroutine reads. Add REM comments stating which variable the routine expects and what it prints.

## Answers

1. It remembers the line to resume after the call.
2. RETURN.
3. At the statement following the matching GOSUB call.
4. No. Ordinary variables are shared by the main program and subroutine.
5. GOSUB records a return point; GOTO does not.
6. Line 200, the second target.

## Key points

- GOSUB calls a numbered subroutine; RETURN resumes after the call.
- Subroutines share ordinary program variables.
- ON...GOSUB selects a routine by position in a target list.
- Put a main-program END before a subroutine section to prevent accidental fall-through.

## References

- [Microsoft GW-BASIC User's Guide and Reference](https://bitsavers.trailing-edge.com/pdf/microsoft/gw-basic/Microsoft_GW-BASIC_Users_Guide_and_Reference_1989.pdf) — see GOSUB, RETURN, and ON...GOSUB.
