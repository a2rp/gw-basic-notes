# Chapter 015: WHILE WEND Loops and Loop Design

## Goals

You will use WHILE WEND when a repetition depends on a condition, prevent accidental infinite loops, and compare condition-controlled loops with FOR NEXT.

## 1. WHILE checks before each pass

WHILE evaluates a condition before running the loop body. If the condition is true, the body runs. WEND marks the end of the loop; execution returns to the WHILE test.

    10 N = 1
    20 WHILE N <= 5
    30 PRINT N
    40 N = N + 1
    50 WEND
    60 END

This prints 1 through 5. N changes inside the loop, so eventually N <= 5 becomes false.

If the condition is false the first time it is checked, the body runs zero times:

    10 N = 8
    20 WHILE N <= 5
    30 PRINT N
    40 N = N + 1
    50 WEND
    60 PRINT "LOOP FINISHED"
    70 END

The message appears, but the loop body does not run.

## 2. Make sure the condition can become false

This loop does not finish:

    10 N = 1
    20 WHILE N <= 5
    30 PRINT N
    40 WEND
    50 END

N never changes, so N <= 5 remains true forever. This is an infinite loop. Do not run it unless you know how to stop the interpreter safely.

A reliable loop has:

- An initial value before WHILE.
- A condition that describes when to continue.
- A change inside the loop that eventually makes the condition false.

## 3. Use WHILE for input validation

A condition-controlled loop can repeat until a value is inside an allowed range:

    10 INPUT "ENTER A NUMBER FROM 1 TO 5"; N
    20 WHILE N < 1 OR N > 5
    30 PRINT "OUT OF RANGE. TRY AGAIN."
    40 INPUT "ENTER A NUMBER FROM 1 TO 5"; N
    50 WEND
    60 PRINT "THANK YOU"
    70 END

If the first answer is valid, the loop body is skipped. If not, the program keeps asking. This is better than accepting a bad value and silently continuing.

## 4. Choose the right loop

Use FOR NEXT when the number of repetitions is known or naturally counted:

    10 FOR I = 1 TO 5
    20 PRINT I
    30 NEXT I

Use WHILE WEND when repetition should continue as long as a condition remains true:

    10 INPUT "ENTER A POSITIVE VALUE"; N
    20 WHILE N <= 0
    30 INPUT "TRY A POSITIVE VALUE"; N
    40 WEND

Both loop forms can be used for many of the same jobs, but choosing the one that communicates intent makes a program easier to read.

## 5. Trace a WHILE loop

For each pass, write down N before the test, whether the condition is true, what the body does, and the new N:

    10 N = 3
    20 WHILE N > 0
    30 PRINT N
    40 N = N - 1
    50 WEND
    60 PRINT "LIFT OFF"
    70 END

The body runs with N equal to 3, 2, and 1. Then N becomes 0; the test fails and the program prints LIFT OFF.

## Exercises

1. At what point does WHILE test its condition?
2. What statement marks the end of a WHILE loop?
3. Why does the loop in section 2 run forever?
4. How many times does the body run when the condition is false at the first test?
5. Should a known five-count repetition usually use FOR NEXT or WHILE WEND?
6. What values are printed by the countdown example in section 5?

## Challenges

### Challenge A: Count by twos with WHILE

Print 2, 4, 6, 8, and 10 using WHILE WEND.

**Sample solution:**

    10 N = 2
    20 WHILE N <= 10
    30 PRINT N
    40 N = N + 2
    50 WEND
    60 END

### Challenge B: Keep asking until nonnegative

Ask for a number and repeat the prompt while the number is negative. When it is zero or positive, print ACCEPTED.

**Sample solution:**

    10 INPUT "ENTER ZERO OR MORE"; N
    20 WHILE N < 0
    30 INPUT "TRY AGAIN"; N
    40 WEND
    50 PRINT "ACCEPTED"
    60 END

### Challenge C: Sum until zero

Ask the user for numbers and keep a running total until the user enters zero. Do not include the zero in the total.

**Sample solution:**

    10 TOTAL = 0
    20 INPUT "NUMBER (0 TO STOP)"; N
    30 WHILE N <> 0
    40 TOTAL = TOTAL + N
    50 INPUT "NUMBER (0 TO STOP)"; N
    60 WEND
    70 PRINT "TOTAL"; TOTAL
    80 END

## Answers

1. Before each pass through the loop body.
2. WEND.
3. Its condition is always true because N never changes.
4. Zero times.
5. FOR NEXT.
6. 3, 2, and 1, followed by LIFT OFF.

## Key points

- WHILE WEND repeats while its condition is true.
- The condition is checked before the body.
- Change relevant values inside the loop so it can stop.
- Use FOR NEXT for counted repetition and WHILE WEND for condition-controlled repetition.

## References

- [Microsoft GW-BASIC User's Guide and Reference](https://bitsavers.trailing-edge.com/pdf/microsoft/gw-basic/Microsoft_GW-BASIC_Users_Guide_and_Reference_1989.pdf) — see the WHILE and WEND statements.
