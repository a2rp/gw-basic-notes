# Chapter 023: Detect and Handle Errors

## Goals

You will distinguish prevention from error handling, inspect an error number and line, install a simple ON ERROR handler, and understand when to resume or stop.

## 1. Errors are information

A runtime error happens while a program runs. Examples include trying to use an invalid array subscript, reading past the available DATA, or opening a file that cannot be found. GW-BASIC reports an error and may stop normal execution.

Read the message carefully. It often identifies the kind of mistake and the line where it occurred. Correcting the cause is better than hiding the message.

## 2. Prevent predictable errors first

If a program knows a value must not be zero before division, check it:

    10 INPUT "DIVISOR"; D
    20 IF D = 0 THEN PRINT "DIVISOR MUST NOT BE ZERO": END
    30 PRINT 100 / D
    40 END

This validates a known condition before doing the calculation. Similarly, check array indices, confirm a file is in the expected practice folder, and make sure loops do not read beyond their data.

Some GW-BASIC errors, including division by zero and overflow in the documented interpreter, are not handled by ordinary ON ERROR trapping. Prevention is especially important for those cases.

## 3. Install an error handler

ON ERROR GOTO sends a trappable runtime error to a numbered handler line:

    10 ON ERROR GOTO 100
    20 OPEN "NOFILE.DAT" FOR INPUT AS #1
    30 PRINT "FILE OPENED"
    40 CLOSE #1
    50 END
    100 PRINT "COULD NOT OPEN THE PRACTICE FILE"
    110 PRINT "ERROR CODE"; ERR
    120 PRINT "ERROR LINE"; ERL
    130 RESUME 50

This example expects NOFILE.DAT not to exist in the disposable working folder. The OPEN operation raises a trappable file error, the handler displays ERR (the error code) and ERL (the line where the error occurred), then RESUME 50 returns to a safe end point. If the file does exist, the normal path prints FILE OPENED and closes it.

Use this only in the isolated practice folder. Do not create a missing-file test in a directory containing important data.

## 4. RESUME choices

After a handler deals with an error, it must tell GW-BASIC where execution should continue:

- RESUME repeats the statement that caused the error.
- RESUME NEXT continues with the next program line after the error.
- RESUME line-number continues at the specified line.

Choose deliberately. Repeating an operation that will fail again can create a loop of errors. Continuing after a failed file operation may leave later code without the data it expects. In the previous example, RESUME 50 exits safely.

## 5. Turn off a handler when appropriate

ON ERROR GOTO 0 disables the current error handler. Do this when error trapping should no longer apply, and document why. A handler should not silently ignore every error: an unexpected error can mean the program's assumptions are wrong.

An error handler cannot safely assume that all operations succeeded. It should report useful context, close only resources that are known to be open, and stop or resume at a well-defined point.

## 6. A practical debugging sequence

When you see an error:

1. Record the exact message and reported line.
2. LIST that line and the nearby lines.
3. Check types, bounds, file paths, and assumptions.
4. Reproduce the problem with the smallest safe example.
5. Correct the cause and run the test again.

Use ON ERROR when an operation can fail during normal use and the program has a safe response. Do not use it to conceal programming mistakes.

## Exercises

1. What do ERR and ERL report?
2. What does ON ERROR GOTO do?
3. What is the difference between RESUME and RESUME NEXT?
4. Why is it safer to validate a divisor before dividing?
5. Does an error handler guarantee that every error can be caught?
6. Why should an error handler choose a safe, explicit destination?

## Challenges

### Challenge A: Safe input check

Ask for a divisor. If it is zero, print a message and stop. Otherwise, divide 100 by it and print the result. Do not use an error handler for this predictable condition.

**Sample solution:**

    10 INPUT "DIVISOR"; D
    20 IF D = 0 THEN PRINT "ZERO IS NOT ALLOWED": END
    30 RESULT = 100 / D
    40 PRINT RESULT
    50 END

### Challenge B: Practice a trappable file error

In a disposable folder, use the example in section 3 with a filename that does not exist. Confirm that ERR and ERL are displayed and that the program resumes at the safe line. If your environment reports a different behavior, record its interpreter version and consult its reference.

### Challenge C: Improve a vague handler

Change a handler that only prints ERROR into one that reports the error code and line number, then stops at a clear destination.

**Sample lines:**

    100 PRINT "ERROR CODE"; ERR
    110 PRINT "ERROR LINE"; ERL
    120 RESUME 200
    200 END

## Answers

1. ERR is the error code; ERL is the line number where the error occurred.
2. It directs trappable runtime errors to the specified handler line.
3. RESUME repeats the failing line; RESUME NEXT continues after it.
4. A zero divisor is known in advance to be invalid; checking prevents the unsafe operation.
5. No. Some errors cannot be trapped this way; behavior also depends on the interpreter.
6. So the program does not continue with invalid or incomplete data.

## Key points

- Prevent known errors before performing the risky operation.
- ON ERROR handles only errors that the interpreter allows to be trapped.
- ERR and ERL help report what happened and where.
- RESUME destinations must leave the program in a safe state.

## References

- [Microsoft GW-BASIC User's Guide and Reference](https://bitsavers.trailing-edge.com/pdf/microsoft/gw-basic/Microsoft_GW-BASIC_Users_Guide_and_Reference_1989.pdf) — see ON ERROR, ERR, ERL, RESUME, and the notes on errors not trapped by the handler.
