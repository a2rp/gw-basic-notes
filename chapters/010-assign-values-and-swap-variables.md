# Chapter 010: Assign Values and Swap Variables

## Goals

You will assign numbers and text to variables, understand that the equal sign assigns a value in a LET statement, and exchange two values with SWAP.

## 1. Assignment stores a value

The assignment statement evaluates the expression on the right and stores the result in the variable on the left:

    10 SCORE = 10
    20 PRINT SCORE
    30 END

After line 10, SCORE contains 10. The line can also be written with LET:

    10 LET SCORE = 10

LET is optional in GW-BASIC. Both forms assign the expression's value to SCORE.

## 2. Assignment is not the same as a comparison

In an assignment, the left-hand variable receives the result:

    SCORE = 10

A comparison asks whether two values are equal. Comparisons are used in statements such as IF, covered in Chapter 013:

    IF SCORE = 10 THEN PRINT "TEN"

The equal sign appears in both places, but context tells you its job. In the assignment above, a variable is on the left. In the IF condition, the expression asks a question.

## 3. The right side is evaluated first

    10 PRICE = 3
    20 QUANTITY = 4
    30 TOTAL = PRICE * QUANTITY
    40 PRINT TOTAL
    50 END

The interpreter multiplies the current values of PRICE and QUANTITY and stores the result in TOTAL. If a value changes later, TOTAL does not automatically update; you must calculate it again.

An assignment can also use the variable's old value:

    10 COUNT = 2
    20 COUNT = COUNT + 1
    30 PRINT COUNT
    40 END

The right side uses the old COUNT value, calculates 3, then stores 3 back in COUNT.

## 4. Assign text to string variables

A string variable ends with $:

    10 FIRST$ = "ADA"
    20 LAST$ = "LOVELACE"
    30 FULL$ = FIRST$ + " " + LAST$
    40 PRINT FULL$
    50 END

In GW-BASIC, plus joins string values. The quoted space between the names is part of the resulting text.

Keep data types compatible. Assigning text to a numeric variable or a number to a string variable causes a type mismatch unless you explicitly convert the value with a suitable function.

## 5. Exchange values with SWAP

Suppose LEFT and RIGHT hold values 1 and 2. To exchange them, use:

    10 LEFT = 1
    20 RIGHT = 2
    30 SWAP LEFT, RIGHT
    40 PRINT LEFT
    50 PRINT RIGHT
    60 END

After SWAP, LEFT contains 2 and RIGHT contains 1. SWAP exchanges the values; it does not add them together.

Both variables should have compatible types. Avoid trying to swap a string variable and a numeric variable.

## 6. Trace assignments carefully

Follow this program one line at a time:

    10 A = 4
    20 B = A
    30 A = 9
    40 PRINT A
    50 PRINT B
    60 END

Line 20 copies A's current value into B. It does not make B a permanent alias for A. When A later changes, B still holds the value it received earlier.

This tracing habit is useful whenever a program has many assignments.

## Exercises

1. What does SCORE = 7 do?
2. What is the difference between A = 5 and IF A = 5 THEN PRINT "YES"?
3. If X is 2, what value is stored after X = X + 3?
4. If A is 4 and B is 9, what values do they contain after SWAP A, B?
5. In the tracing example, what are the final values of A and B?
6. What variable type should hold FULL$ = "HELLO"?

## Challenges

### Challenge A: Running total

Start TOTAL at zero. Add 5, then add 7 to the existing total, then print TOTAL.

**Sample solution:**

    10 TOTAL = 0
    20 TOTAL = TOTAL + 5
    30 TOTAL = TOTAL + 7
    40 PRINT TOTAL
    50 END

Expected result: 12.

### Challenge B: Swap two labels

Store two short words in string variables, exchange them with SWAP, and print the values afterward.

**Sample solution:**

    10 FIRST$ = "SUN"
    20 SECOND$ = "MOON"
    30 SWAP FIRST$, SECOND$
    40 PRINT FIRST$
    50 PRINT SECOND$
    60 END

### Challenge C: Copy versus exchange

Write a program that first copies A into B, changes A, and prints both. Then modify it to use SWAP instead. Explain the difference.

**Sample explanation:** Copying leaves the original value in A and makes B receive a copy. SWAP exchanges both variables' values.

## Answers

1. It stores 7 in SCORE.
2. The first assigns 5 to A. The second tests whether A equals 5 and prints YES if it does.
3. 5.
4. A contains 9 and B contains 4.
5. A is 9 and B is 4.
6. A string variable, indicated by the $ suffix.

## Key points

- Assignment evaluates the right side and stores its value on the left.
- LET is optional in classic GW-BASIC.
- A = A + 1 uses the old value of A, then stores the increased value.
- SWAP exchanges two compatible variables.

## References

- [Microsoft GW-BASIC User's Guide and Reference](https://bitsavers.trailing-edge.com/pdf/microsoft/gw-basic/Microsoft_GW-BASIC_Users_Guide_and_Reference_1989.pdf) — see LET, SWAP, variable types, and string expressions.
