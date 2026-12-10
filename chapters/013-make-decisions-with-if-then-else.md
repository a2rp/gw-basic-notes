# Chapter 013: Make Decisions with IF THEN ELSE

## Goals

You will test a condition, choose between two actions with IF and ELSE, use line-number branches, and combine simple conditions carefully.

## 1. A condition is a question

A condition compares values and produces true or false. GW-BASIC comparisons produce -1 for true and 0 for false:

    10 SCORE = 75
    20 PRINT SCORE >= 60
    30 END

The condition is true, so the displayed comparison result is -1.

Conditions let a program choose what to do. Instead of printing the comparison result directly, use IF.

## 2. Choose an action with IF

The basic form is:

    IF condition THEN statement

Example:

    10 SCORE = 75
    20 IF SCORE >= 60 THEN PRINT "PASS"
    30 END

If SCORE is at least 60, the THEN statement runs. If the condition is false, GW-BASIC skips that statement and continues with the next line.

## 3. Choose between two actions with ELSE

Add ELSE to provide an alternative:

    10 INPUT "SCORE"; SCORE
    20 IF SCORE >= 60 THEN PRINT "PASS" ELSE PRINT "PRACTICE MORE"
    30 END

If the condition is true, the PASS message is printed. Otherwise, the ELSE action is printed. For a simple beginner program, keep each branch short and easy to read.

## 4. Branch to another numbered line

GW-BASIC can use a line number after THEN:

    10 INPUT "ENTER A NUMBER"; N
    20 IF N < 0 THEN 50
    30 PRINT "ZERO OR POSITIVE"
    40 END
    50 PRINT "NEGATIVE"
    60 END

If N is negative, execution transfers to line 50. Otherwise it continues with line 30. This uses a line number as a branch destination. Later chapters discuss GOTO and ways to avoid tangled jumps.

## 5. Combine conditions

Use AND when both conditions must be true, and OR when at least one may be true:

    10 INPUT "AGE"; AGE
    20 IF AGE >= 13 AND AGE <= 19 THEN PRINT "TEEN"
    30 IF AGE < 13 OR AGE > 19 THEN PRINT "NOT IN THE TEEN RANGE"
    40 END

Parentheses can make combined tests easier to inspect:

    10 IF (A > 0) AND (B > 0) THEN PRINT "BOTH POSITIVE"

GW-BASIC's logical operators also work bit by bit on integer values. For ordinary decision-making, use comparisons that produce -1 or 0, and avoid mixing unrelated numeric values into AND or OR expressions. Logical operator details are in the reference.

## 6. Check boundaries

Suppose a program should accept a score from 0 through 100. The words “from 0 through 100” include both endpoints, so use >= and <=:

    10 INPUT "SCORE FROM 0 TO 100"; SCORE
    20 IF SCORE >= 0 AND SCORE <= 100 THEN PRINT "IN RANGE"
    30 IF SCORE < 0 OR SCORE > 100 THEN PRINT "OUT OF RANGE"
    40 END

Test the endpoints 0 and 100, plus values just outside them. Boundary tests often reveal errors in conditions.

This program reports the range; it does not repeatedly request a correction. Loops for validation are covered later.

## 7. Conditions are not assignments

Compare these forms:

    SCORE = 60

This assigns 60 to SCORE.

    IF SCORE = 60 THEN PRINT "EXACTLY 60"

This tests whether SCORE currently equals 60. Remember to include IF when you mean to make a decision.

## Exercises

1. What does THEN introduce in an IF statement?
2. When does the ELSE statement run?
3. What result represents a true comparison in GW-BASIC?
4. What result represents a false comparison?
5. If SCORE is 59, which message appears in section 3?
6. In the branch example, where does execution go when N is negative?
7. Which operator requires both conditions to be true: AND or OR?

## Challenges

### Challenge A: Even or odd

Read a number and report whether it is even or odd by testing its remainder after division by 2.

**Sample solution:**

    10 INPUT "WHOLE NUMBER"; N
    20 IF N MOD 2 = 0 THEN PRINT "EVEN" ELSE PRINT "ODD"
    30 END

Try positive and negative whole numbers in your interpreter; note any version-specific behavior for negative MOD.

### Challenge B: Range label

Ask for a number from 1 through 10. Print IN RANGE if it is within the inclusive range; otherwise print OUT OF RANGE.

**Sample solution:**

    10 INPUT "ENTER 1 TO 10"; N
    20 IF N >= 1 AND N <= 10 THEN PRINT "IN RANGE" ELSE PRINT "OUT OF RANGE"
    30 END

### Challenge C: Smallest of two

Read A and B. Print A IS SMALLER, B IS SMALLER, or THEY ARE EQUAL.

**Sample solution:**

    10 INPUT "A"; A
    20 INPUT "B"; B
    30 IF A < B THEN PRINT "A IS SMALLER"
    40 IF B < A THEN PRINT "B IS SMALLER"
    50 IF A = B THEN PRINT "THEY ARE EQUAL"
    60 END

## Answers

1. It introduces the statement or line number to use when the condition is true.
2. When the IF condition is false.
3. -1.
4. 0.
5. PRACTICE MORE.
6. It branches to line 50.
7. AND.

## Key points

- IF tests a condition and chooses whether to run a statement.
- ELSE provides an alternative when the condition is false.
- THEN can be followed by a statement or a line number.
- Use parentheses and test boundary values in compound conditions.

## References

- [Microsoft GW-BASIC User's Guide and Reference](https://bitsavers.trailing-edge.com/pdf/microsoft/gw-basic/Microsoft_GW-BASIC_Users_Guide_and_Reference_1989.pdf) — see IF...THEN...ELSE and relational/logical operators.
