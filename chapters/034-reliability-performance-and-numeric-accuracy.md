# Chapter 034: Reliability, Performance, and Numeric Accuracy

## Goals

You will choose numeric types deliberately, understand rounding and floating-point limits, test boundary cases, and avoid unsafe assumptions about performance.

## 1. Numeric types have different limits

GW-BASIC offers integer, single-precision, and double-precision numeric variables. Integer values have a limited range; the documented integer range is -32768 through 32767. Single precision provides roughly seven significant decimal digits of useful precision, while double precision provides substantially more, at a cost in memory and calculation time.

Use an integer variable when the data is a small whole number, such as a loop count. Use single precision for ordinary calculations. Use double precision when the problem needs more precision and the target interpreter supports it.

An integer suffix does not make an unlimited whole number:

    10 COUNT% = 32767
    20 PRINT COUNT%
    30 END

A value beyond the supported range can cause overflow. Check the manual for the exact limits in your version.

## 2. Conversion can round a value

When a floating-point value is converted to an integer variable, the fractional part is rounded according to GW-BASIC's conversion rules:

    10 VALUE = 55.88
    20 WHOLE% = VALUE
    30 PRINT WHOLE%
    40 END

The integer result is 56. This is different from INT and FIX:

- INT(2.7) returns 2.
- FIX(2.7) returns 2.
- INT(-2.7) returns -3.
- FIX(-2.7) returns -2.

Use the conversion that matches your intended meaning. Do not rely on an implicit conversion when the rounding rule matters; write it explicitly and test it.

## 3. Floating-point values are approximations

Some decimal fractions cannot be represented exactly in binary floating-point. A value such as one third has an infinite decimal expansion, so the computer stores an approximation:

    10 A = 1 / 3
    20 PRINT A
    30 END

The result contains only a finite number of digits. If the value is used in later calculations, tiny representation differences can accumulate. Use PRINT USING to control display width, but remember that formatting does not add precision to the stored value.

## 4. Use double precision when justified

A double-precision variable can preserve more digits than a single-precision variable:

    10 SINGLE! = 1! / 3!
    20 DOUBLE# = 1# / 3#
    30 PRINT SINGLE!
    40 PRINT DOUBLE#
    50 END

The displays may differ because the two variable types carry different precision. Actual formatting depends on the interpreter. More digits do not automatically make a calculation correct; the formula and input quality still matter.

## 5. Guard limits and invalid operations

A reliable program checks assumptions before using a value:

- Check divisors before division.
- Check array bounds before indexing.
- Keep integer calculations within their range.
- Check input ranges and expected types.
- Avoid relying on overflow or division-by-zero behavior.

Some runtime conditions, including division by zero and overflow in the documented interpreter, cannot be handled by the normal ON ERROR trap. Validate them in advance.

## 6. Write understandable code before optimizing

On an old machine, execution and memory were limited. Still, beginners should first make the program correct and readable. Measure a real bottleneck before replacing clear code with a clever shortcut.

Simple improvements that help reliability and speed include:

- Use a loop instead of copying the same statements many times.
- Avoid recalculating a value unnecessarily inside a loop.
- Choose arrays that fit the problem.
- Close files when finished.
- Use explicit types where they make intent clear.

A modern emulator may run a program far faster than the original hardware, so timing observations may not transfer to a real DOS computer.

## 7. Test normal and edge cases

For a score range of 0 through 100, test 0, 100, -1, and 101. For a loop, test its first and last iteration. For a function, test zero, positive, and negative inputs when they are valid. For a file, test an empty file and a file with one record.

A small test table helps:

| Test | Input | Expected behavior |
| --- | --- | --- |
| Lower boundary | 0 | Accepted |
| Upper boundary | 100 | Accepted |
| Below range | -1 | Rejected |
| Above range | 101 | Rejected |

Record what you expect before running the program. Then investigate any difference.

## Exercises

1. What is the documented integer range for GW-BASIC?
2. Approximately how many significant digits are available in single precision?
3. What is the difference between INT(-2.7) and FIX(-2.7)?
4. What result is produced when 55.88 is converted to an integer variable in the documented behavior?
5. Does PRINT USING increase stored numeric precision?
6. Name two operations that should be guarded before execution.
7. Why should a timing test note the emulator or hardware?

## Challenges

### Challenge A: Test the score boundaries

Write a program that accepts scores from 0 through 100 and reports whether the value is in range. Create a test table for 0, 100, -1, and 101 before running it.

**Sample condition:**

    10 INPUT "SCORE"; S
    20 IF S >= 0 AND S <= 100 THEN PRINT "ACCEPTED" ELSE PRINT "REJECTED"
    30 END

Expected: 0 and 100 accepted; -1 and 101 rejected.

### Challenge B: Compare conversion methods

Print a positive and negative fractional value using INT, FIX, and integer assignment. Write down what each expression means before running it.

**Sample solution:**

    10 X = -2.7
    20 PRINT INT(X)
    30 PRINT FIX(X)
    40 Y% = X
    50 PRINT Y%
    60 END

The first two results are -3 and -2. Integer assignment follows the interpreter's conversion rule; test the target version.

### Challenge C: Review a risky calculation

A program divides a total by a count. List the checks that should happen before division.

**Sample answer:** Confirm the count is not zero, the input values are numeric and in range, and the total has not overflowed its chosen type.

## Answers

1. -32768 through 32767.
2. Roughly seven significant decimal digits.
3. INT rounds downward to -3; FIX truncates toward zero to -2.
4. 56.
5. No. It changes only how the value is displayed.
6. Division by zero and an out-of-range array subscript are two examples.
7. Processing speed and timing behavior vary between hardware and emulators.

## Key points

- Every numeric type has a range and precision limit.
- Integer conversion rounds; INT and FIX behave differently for negative fractions.
- Floating-point values are approximations.
- Test boundaries and prevent invalid operations before they occur.

## References

- [Microsoft GW-BASIC User's Guide and Reference](https://bitsavers.trailing-edge.com/pdf/microsoft/gw-basic/Microsoft_GW-BASIC_Users_Guide_and_Reference_1989.pdf) — see variable types, numeric conversion, overflow, and division by zero.
