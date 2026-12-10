# Chapter 008: Numbers, Literals, and Constants

## Goals

You will recognize common numeric forms, distinguish a literal from a variable, use scientific notation, and understand why the displayed value may be rounded.

## 1. A number written in a program is a literal

A **literal** is a value written directly into the program:

    10 PRINT 25
    20 PRINT 3.5
    30 END

Here 25 and 3.5 are numeric literals. The program does not ask the user for them or calculate them; they are already present in the source.

A variable is a named place where a program can store a value. In the example below, 25 is a literal and COUNT is a variable:

    10 COUNT = 25
    20 PRINT COUNT
    30 END

The number assigned to COUNT can later be replaced by another value.

## 2. Whole numbers and decimal numbers

GW-BASIC can work with integer and floating-point values. An integer is a whole number such as 0, 12, or -4. A floating-point value can include a fractional part, such as 2.75 or -0.5.

Examples:

    10 PRINT 12
    20 PRINT 12.75
    30 PRINT -4
    40 PRINT 0.5
    50 END

Use a period for the decimal point. In a source program, write 1200 rather than 1,200.

## 3. Scientific notation

Scientific notation is useful for very large or very small values. In Microsoft BASIC notation, E introduces a single-precision exponent and D a double-precision exponent:

    10 PRINT 1.25E3
    20 PRINT 1.25D3
    30 PRINT 4E-2
    40 END

Mathematically, 1.25E3 means 1.25 multiplied by 10 to the third power, or 1250. 4E-2 means 4 multiplied by 10 to the negative second power, or 0.04. The D form requests double-precision representation in versions that support it.

Scientific notation is a compact way to write a number. It does not make the value exact. Floating-point numbers have finite precision.

## 4. Hexadecimal and octal integer literals

GW-BASIC supports base-prefixed integer forms in many versions:

    10 PRINT &H10
    20 PRINT &O10
    30 END

&H introduces a hexadecimal value; &O introduces an octal value. The first is sixteen in decimal. The second is eight in decimal. Use these forms only when you need to read data or examples expressed in those bases; ordinary beginner calculations are clearer in decimal.

Some interpreters and contexts restrict the range of integer constants. Check your manual when using values near a limit.

## 5. A numeric literal is not a named constant

In this course, a numeric literal means a value such as 12 written in the code. GW-BASIC does not use the modern CONST declaration form in the same way as many newer languages. A programmer can use a variable as a value intended to stay fixed:

    10 TAXRATE = 0.08
    20 PRICE = 50
    30 TAX = PRICE * TAXRATE
    40 PRINT TAX
    50 END

By convention, the program treats TAXRATE as fixed. The interpreter does not prevent a later line from changing it, so clear naming and careful editing matter.

## 6. Precision and displayed values

Floating-point representation is finite. Some decimal fractions cannot be stored exactly as binary floating-point values. A calculation can therefore produce a value that displays with extra digits or is rounded for display.

For example:

    10 VALUE = 1 / 3
    20 PRINT VALUE
    30 END

The printed result is an approximation, not an infinitely repeating decimal. Use PRINT USING when you want a controlled display format; formatting does not change the stored value. Type suffixes and numeric precision are discussed in Chapter 009 and Chapter 034.

## Exercises

1. Which of 25 and COUNT is a literal in COUNT = 25?
2. Write the decimal point correctly in a literal for one and a half.
3. What does 1.25E3 represent mathematically?
4. What base does &H indicate? What base does &O indicate?
5. Is TAXRATE in the example a protected, unchangeable constant?
6. Why might a computer display an approximation for 1 / 3?

## Challenges

### Challenge A: Show equivalent values

Write a short program that prints 1250 as an ordinary decimal literal and as a scientific-notation literal. Compare the displayed values.

**Sample solution:**

    10 PRINT 1250
    20 PRINT 1.25E3
    30 END

### Challenge B: Calculate with a named-by-convention value

Store a price and a tax rate in variables. Calculate the tax amount, not the final price, and print both the original price and the tax. Use values of your choice.

**Sample solution:**

    10 PRICE = 40
    20 TAXRATE = 0.1
    30 TAX = PRICE * TAXRATE
    40 PRINT "PRICE"; PRICE
    50 PRINT "TAX"; TAX
    60 END

### Challenge C: Recognize bases

Without running the program, convert &H10 and &O10 to decimal. Then run them in a compatible interpreter and compare.

**Answer:** &H10 is 16 in decimal. &O10 is 8 in decimal.

## Answers

1. 25 is the literal; COUNT is the variable.
2. 1.5.
3. 1.25 × 10^3, which is 1250.
4. &H indicates hexadecimal (base 16); &O indicates octal (base 8).
5. No. It is a variable used by convention as if it were fixed.
6. The decimal fraction repeats forever, and floating-point storage has finite precision.

## Key points

- Literals are values written directly into source code; variables store values that a program can change.
- E and D notation represent powers of ten in scientific notation.
- GW-BASIC supports hexadecimal and octal forms in compatible contexts.
- Floating-point results are approximations; formatting only changes their display.

## References

- [Microsoft GW-BASIC User's Guide and Reference](https://bitsavers.trailing-edge.com/pdf/microsoft/gw-basic/Microsoft_GW-BASIC_Users_Guide_and_Reference_1989.pdf) — see numeric constants and numeric variable types. Check the reference for exact ranges and supported forms in your interpreter version.
