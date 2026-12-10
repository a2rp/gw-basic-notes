# Chapter 014: Repeat Work with FOR NEXT

## Goals

You will use FOR NEXT for a counted loop, control the increment with STEP, accumulate a total, and recognize an off-by-one mistake.

## 1. Repeat a known number of times

A FOR loop is useful when you know how many repetitions you want:

    10 FOR I = 1 TO 5
    20 PRINT I
    30 NEXT I
    40 END

The loop starts with I equal to 1. It prints the value, reaches NEXT I, advances the counter, and repeats until the end value is passed. The output is 1 through 5.

The loop includes both the starting and ending values when the step reaches the ending value exactly. So 1 TO 5 prints five values, not four.

## 2. Change the step

STEP controls how much the counter changes each time:

    10 FOR I = 2 TO 10 STEP 2
    20 PRINT I
    30 NEXT I
    40 END

This prints 2, 4, 6, 8, and 10. A negative step counts downward:

    10 FOR I = 5 TO 1 STEP -1
    20 PRINT I
    30 NEXT I
    40 END

If STEP is omitted, it is 1. Make sure the step direction can reach the end value. For example, a positive step does not count down toward a smaller end value.

## 3. Accumulate a total

A loop can update a variable each time it runs:

    10 TOTAL = 0
    20 FOR I = 1 TO 5
    30 TOTAL = TOTAL + I
    40 NEXT I
    50 PRINT "SUM"; TOTAL
    60 END

TOTAL begins at zero. Each pass adds the current I. At the end, TOTAL is 15.

Initialize the accumulator before the loop. If it is not reset where expected, a previous value may be included.

## 4. Nested FOR loops

A loop can sit inside another loop. Each loop needs its own counter variable:

    10 FOR ROW = 1 TO 3
    20 FOR COL = 1 TO 2
    30 PRINT ROW; COL
    40 NEXT COL
    50 NEXT ROW
    60 END

The inner loop completes for each outer-loop value. This is useful for rows and columns, tables, and grids. Use distinct counters so you can tell which loop is changing.

## 5. Read and debug a loop

To understand a loop, trace four facts:

1. The starting counter value.
2. The statements that run during one pass.
3. The STEP value.
4. The ending value and when the loop stops.

If a loop prints one too many or too few values, check the start and end values. These are common “off-by-one” errors.

## Exercises

1. How many values does FOR I = 1 TO 4 print?
2. What values are printed by FOR N = 3 TO 9 STEP 3?
3. What does STEP -1 do?
4. What is the default STEP when it is omitted?
5. What is the sum from 1 through 4?
6. Why should nested loops use different counter variables?

## Challenges

### Challenge A: Count by fives

Print 5, 10, 15, 20, and 25 using FOR and STEP.

**Sample solution:**

    10 FOR N = 5 TO 25 STEP 5
    20 PRINT N
    30 NEXT N
    40 END

### Challenge B: Sum the even numbers

Add the even numbers from 2 through 10 and print the total.

**Sample solution:**

    10 TOTAL = 0
    20 FOR N = 2 TO 10 STEP 2
    30 TOTAL = TOTAL + N
    40 NEXT N
    50 PRINT TOTAL
    60 END

Expected result: 30.

### Challenge C: Make a multiplication table

Use nested loops to print products for rows 1 through 3 and columns 1 through 4.

**Sample solution:**

    10 FOR ROW = 1 TO 3
    20 FOR COL = 1 TO 4
    30 PRINT ROW; " X "; COL; " = "; ROW * COL
    40 NEXT COL
    50 PRINT
    60 NEXT ROW
    70 END

## Answers

1. Four values: 1, 2, 3, and 4.
2. 3, 6, and 9.
3. It decreases the counter by one each pass, allowing a downward count.
4. 1.
5. 10.
6. Reusing one counter can interfere with the other loop and makes the program harder to reason about.

## Key points

- FOR sets a counter's start and end; NEXT advances it.
- The default STEP is 1. A negative STEP counts down.
- Loops include the ending value when the counter reaches it.
- Initialize totals before the loop and use separate counters for nested loops.

## References

- [Microsoft GW-BASIC User's Guide and Reference](https://bitsavers.trailing-edge.com/pdf/microsoft/gw-basic/Microsoft_GW-BASIC_Users_Guide_and_Reference_1989.pdf) — see FOR and NEXT, STEP, and nested loops.
