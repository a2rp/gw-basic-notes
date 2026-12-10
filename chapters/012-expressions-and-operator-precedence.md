# Chapter 012: Expressions and Operator Precedence

## Goals

You will read expressions, use parentheses to make intent clear, follow GW-BASIC's arithmetic order, and learn the special rounding behavior of integer division and MOD.

## 1. An expression produces a value

An expression can be a single number, a variable, or a combination of values and operators:

    12
    PRICE
    PRICE * QUANTITY
    (WIDTH + HEIGHT) * 2

The interpreter evaluates an expression and produces one value. You can print it or assign it to a variable:

    10 WIDTH = 5
    20 HEIGHT = 3
    30 PERIMETER = 2 * (WIDTH + HEIGHT)
    40 PRINT PERIMETER
    50 END

The result is 16.

## 2. Parentheses make the intended order clear

Operations inside parentheses are evaluated first:

    10 PRINT 2 + 3 * 4
    20 PRINT (2 + 3) * 4
    30 END

The first expression is 14 because multiplication comes before addition. The second is 20 because the parentheses make the addition happen first.

When an expression is important, use parentheses even if you already know the precedence. They help another reader check your intent.

## 3. GW-BASIC arithmetic order

The broad order for arithmetic operators in GW-BASIC is:

1. Parenthesized expressions first.
2. Exponentiation with ^.
3. Negation.
4. Multiplication and floating-point division with * and /.
5. Integer division with backslash.
6. Remainder with MOD.
7. Addition and subtraction with + and -.

Operations at the same level are evaluated according to GW-BASIC's rules. Do not rely on a vague memory when an expression is difficult to read; add parentheses and check the result in your interpreter.

For example:

    10 PRINT 2 + 3 * 4
    20 PRINT (2 + 3) * 4
    30 PRINT 10 - 6 / 2
    40 END

The answers are 14, 20, and 7.

## 4. Integer division has a GW-BASIC detail

The backslash operator performs integer division. GW-BASIC first rounds each operand to an integer (within the supported integer range), then divides and truncates the quotient to an integer.

    10 PRINT 10  4
    20 PRINT 25.68  6.99
    30 END

The first result is 2. For the second, the operands are rounded to 26 and 7; the quotient is 3 after truncation.

This behavior differs from simply taking the decimal division result and chopping off its fractional part. If you are learning, use integer operands with backslash unless you specifically need to study this conversion rule.

## 5. MOD returns the remainder

MOD returns the integer remainder after integer division:

    10 PRINT 10 MOD 4
    20 PRINT 25.68 MOD 6.99
    30 END

The results are 2 and 5. In the second expression, the rounded operands are 26 and 7, and 26 divided by 7 leaves remainder 5.

MOD is useful for questions such as “Is this value even?” or “How many items remain after making complete groups?” Learn its behavior for negative operands from your version's reference before depending on it.

## 6. Arithmetic happens before comparisons

In a mixed arithmetic and relational expression, GW-BASIC performs arithmetic before the comparison:

    10 PRINT 2 + 3 < 10
    20 PRINT (2 + 3) < 10
    30 PRINT (2 + 3) * 2 < 10
    40 END

The first two are true; the third is false. As shown in Chapter 011, a true comparison prints as -1 and a false comparison as 0.

Logical operators come after arithmetic and relational operations. Their precedence and bitwise behavior can be subtle; use parentheses around each comparison when combining conditions.

## 7. Avoid crowded expressions

This line is valid but harder to inspect:

    10 TOTAL = PRICE * COUNT + SHIPPING - DISCOUNT

A clearer version can show the business rule:

    10 SUBTOTAL = PRICE * COUNT
    20 TOTAL = SUBTOTAL + SHIPPING - DISCOUNT

Or use parentheses:

    10 TOTAL = (PRICE * COUNT) + (SHIPPING - DISCOUNT)

Choosing clearer steps is often better than compressing everything into one expression.

## Exercises

1. What is the result of 2 + 3 * 4?
2. What is the result of (2 + 3) * 4?
3. What does GW-BASIC round before performing integer division with backslash?
4. What is 10 MOD 4?
5. For 25.68  6.99, what integer operands are used after rounding?
6. Which part is evaluated first in 3 + 5 ^ 2?
7. Why are parentheses useful even when you know operator precedence?

## Challenges

### Challenge A: Make a calculation readable

Calculate the average of three scores. Use separate variables and put the sum in parentheses before dividing.

**Sample solution:**

    10 A = 80
    20 B = 90
    30 C = 100
    40 AVERAGE = (A + B + C) / 3
    50 PRINT AVERAGE
    60 END

### Challenge B: Group count and remainder

There are 23 objects and boxes that hold 5 objects each. Print the number of full boxes using integer division and the number left over using MOD.

**Sample solution:**

    10 OBJECTS = 23
    20 CAPACITY = 5
    30 PRINT OBJECTS  CAPACITY
    40 PRINT OBJECTS MOD CAPACITY
    50 END

Expected results: 4 full boxes and 3 objects left.

### Challenge C: Predict before running

Write down the results, then test:

    10 PRINT 8 - 2 * 3
    20 PRINT (8 - 2) * 3
    30 PRINT 18 / 3 + 2
    40 END

**Answers:** 2, 18, and 8.

## Answers

1. 14; multiplication is performed first.
2. 20; the parenthesized addition is performed first.
3. Each operand is rounded to an integer before division; the quotient is then truncated to an integer.
4. 2.
5. 26 and 7.
6. Exponentiation, so 5 ^ 2 is evaluated before the addition.
7. They make the intended calculation visible and reduce mistakes during edits.

## Key points

- Parentheses are evaluated first.
- Multiplication and division occur before addition and subtraction.
- GW-BASIC backslash division rounds operands before dividing.
- MOD returns a remainder based on integer division.
- Write complicated expressions in clear steps.

## References

- [Microsoft GW-BASIC User's Guide and Reference](https://bitsavers.trailing-edge.com/pdf/microsoft/gw-basic/Microsoft_GW-BASIC_Users_Guide_and_Reference_1989.pdf) — sections on expressions, operator precedence, integer division, MOD, and relational operators.
