# Chapter 011: Arithmetic, Relational, and Logical Operators

## Goals

You will use arithmetic operators, compare values, recognize GW-BASIC's true and false results, and identify the logical operators used in conditions.

## 1. Arithmetic operators

An operator asks the interpreter to perform an operation on values.

| Operator | Meaning | Example |
| --- | --- | --- |
| + | Addition | 7 + 2 gives 9 |
| - | Subtraction or negative sign | 7 - 2 gives 5 |
| * | Multiplication | 7 * 2 gives 14 |
| / | Division | 7 / 2 gives 3.5 |
| ^ | Exponentiation | 2 ^ 3 gives 8 |
|  | Integer division | 7  2 gives an integer quotient |
| MOD | Remainder | 7 MOD 2 gives 1 |

Use / when you want ordinary division. Integer division and MOD are useful when a problem is about whole groups and leftovers. Exact integer conversion and precedence rules are important; the next chapter examines them in more detail.

Examples:

    10 PRINT 7 + 2
    20 PRINT 7 / 2
    30 PRINT 2 ^ 3
    40 PRINT 7 MOD 2
    50 END

## 2. Relational operators compare values

A relational operator asks whether a relationship is true:

| Operator | Meaning |
| --- | --- |
| = | Equal to |
| <> | Not equal to |
| < | Less than |
| > | Greater than |
| <= | Less than or equal to |
| >= | Greater than or equal to |

GW-BASIC represents a true comparison as -1 and a false comparison as 0:

    10 PRINT 5 = 5
    20 PRINT 5 <> 5
    30 PRINT 3 < 9
    40 PRINT 9 < 3
    50 END

The results are -1, 0, -1, and 0. In everyday language, read -1 as true and 0 as false. The numeric encoding is a GW-BASIC convention; it is not the word TRUE printed on screen.

Do not confuse assignment with comparison. A = 5 stores 5 in A. A = 5 inside an IF condition asks whether A equals 5.

## 3. Logical operators

GW-BASIC provides logical operators including NOT, AND, OR, XOR, EQV, and IMP. They are commonly used to combine or transform conditions. For example, a condition can require that a value be above one limit AND below another.

GW-BASIC's logical operators work with numeric representations and have bitwise behavior. In simple Boolean-style conditions, zero represents false and a nonzero relational result represents true; relational comparisons produce -1 for true. Because bitwise behavior can surprise beginners, begin by using comparisons in IF statements and study the reference before applying logical operators to arbitrary numeric values.

The next decision chapter shows readable compound conditions.

## 4. Make the question clear

A comparison is easiest to understand when you can say it aloud:

    10 PRINT 12 >= 10
    20 PRINT 12 = 10
    30 PRINT 12 <> 10
    40 END

The first asks, “Is 12 greater than or equal to 10?” The second asks, “Is 12 equal to 10?” The third asks, “Is 12 not equal to 10?”

## 5. Operators on text

In GW-BASIC, + can join string values:

    10 FIRST$ = "HELLO"
    20 SECOND$ = "WORLD"
    30 PRINT FIRST$ + " " + SECOND$
    40 END

The plus signs here concatenate text; they do not perform numeric addition. Both operands need to be strings for string concatenation.

## Exercises

1. Which operator performs multiplication?
2. What is the result of 2 ^ 4?
3. What values does GW-BASIC use for a true and a false comparison?
4. What question does 8 <= 8 ask?
5. What is the difference between A = 8 and the comparison A = 8 inside an IF condition?
6. Which operator returns a remainder?
7. Does FIRST$ + SECOND$ add numeric values or join text?

## Challenges

### Challenge A: Arithmetic report

Create a program that prints the sum, difference, and product of two numbers stored in variables.

**Sample solution:**

    10 A = 12
    20 B = 5
    30 PRINT "SUM"; A + B
    40 PRINT "DIFFERENCE"; A - B
    50 PRINT "PRODUCT"; A * B
    60 END

### Challenge B: Comparison table

Print the result of 6 = 6, 6 <> 6, 6 > 2, and 6 < 2. Label each result. Translate -1 to “true” and 0 to “false” in your explanation.

**Sample solution:**

    10 PRINT "6 EQUALS 6"; 6 = 6
    20 PRINT "6 NOT EQUAL 6"; 6 <> 6
    30 PRINT "6 GREATER THAN 2"; 6 > 2
    40 PRINT "6 LESS THAN 2"; 6 < 2
    50 END

### Challenge C: Groups and leftovers

Choose two whole numbers and print their integer quotient and remainder using the backslash and MOD operators. For example, 17 divided into groups of 5 makes 3 complete groups and 2 left over.

**Sample solution:**

    10 PRINT 17  5
    20 PRINT 17 MOD 5
    30 END

## Answers

1. The asterisk (*).
2. 16.
3. True is -1; false is 0.
4. It asks whether 8 is less than or equal to 8.
5. The assignment stores 8. The IF comparison tests whether the current value equals 8.
6. MOD.
7. It joins the text strings.

## Key points

- Arithmetic operators calculate; relational operators compare.
- GW-BASIC comparisons return -1 for true and 0 for false.
- Logical operators have numeric and bitwise behavior; use them carefully.
- Plus can add numbers or concatenate strings, depending on operand types.

## References

- [Microsoft GW-BASIC User's Guide and Reference](https://bitsavers.trailing-edge.com/pdf/microsoft/gw-basic/Microsoft_GW-BASIC_Users_Guide_and_Reference_1989.pdf) — see expressions and operators for precedence and logical operation details.
