# Chapter 019: Numeric Functions and Random Numbers

## Goals

You will use common numeric functions, distinguish INT from FIX for negative values, work with trigonometric functions in radians, and create repeatable random-number examples.

## 1. Functions calculate a value

A function takes input and returns a result. Put its argument in parentheses:

    10 PRINT ABS(-12)
    20 PRINT SQR(81)
    30 END

ABS returns an absolute value, so the first result is 12. SQR returns a square root, so the second result is 9.

Common numeric functions include:

| Function | Purpose |
| --- | --- |
| ABS(x) | Absolute value |
| SGN(x) | Sign: negative, zero, or positive |
| SQR(x) | Square root |
| INT(x) | Greatest integer less than or equal to x |
| FIX(x) | Remove the fractional part toward zero |
| CINT(x) | Convert to an integer using rounding rules |
| SIN(x), COS(x), TAN(x) | Trigonometric functions |
| ATN(x) | Inverse tangent |
| LOG(x) | Natural logarithm |
| EXP(x) | Exponential function |

Check the reference for each function's valid input range and exact conversion behavior.

## 2. INT and FIX differ for negatives

For a positive value, INT and FIX may look similar. For a negative fraction, they differ:

    10 PRINT INT(2.7)
    20 PRINT FIX(2.7)
    30 PRINT INT(-2.7)
    40 PRINT FIX(-2.7)
    50 END

INT returns the greatest integer less than or equal to the value: INT(-2.7) is -3. FIX removes the fractional part toward zero: FIX(-2.7) is -2. Use the function that matches the mathematical operation you want.

## 3. Trigonometry uses radians

GW-BASIC's trigonometric functions use radians, not degrees. A right angle is approximately 1.5708 radians. If your input is measured in degrees, convert it before calling SIN, COS, or TAN.

For a simple example, the sine of zero radians is zero:

    10 PRINT SIN(0)
    20 END

Many beginner mistakes come from passing a degree value such as 90 directly to SIN and expecting the sine of 90 degrees. Convert degrees to radians using radians = degrees * PI / 180, where PI is stored as an approximate value in your program.

## 4. Convert numbers and text

VAL converts a numeric string to a number. STR$ converts a number to a string:

    10 AMOUNT = VAL("12.5")
    20 LABEL$ = "AMOUNT: " + STR$(AMOUNT)
    30 PRINT LABEL$
    40 END

STR$ may include a leading blank for a positive value to preserve the sign position. If you are building user-facing text, test the exact output and trim or format it as needed using functions supported by your version.

## 5. Generate random values with RND

RND returns a pseudorandom value. A pseudorandom sequence is produced by a deterministic algorithm, so it can be repeatable when initialized with the same seed.

    10 RANDOMIZE 12345
    20 FOR I = 1 TO 5
    30 PRINT RND(1)
    40 NEXT I
    50 END

The argument 1 requests the next positive pseudorandom value in classic Microsoft BASIC. The values are between 0 and 1, not including 1. A fixed seed is useful for a repeatable test. Use a seed that varies between runs if you need different demonstrations, while remembering that this is not cryptographic randomness.

## 6. Convert a random fraction to a die roll

Multiplying a random value by 6 gives a value from 0 up to (but not including) 6. INT truncates it to one of 0 through 5. Add 1 to shift the result to 1 through 6:

    10 RANDOMIZE 12345
    20 FOR I = 1 TO 10
    30 DIE = INT(RND(1) * 6) + 1
    40 PRINT DIE
    50 NEXT I
    60 END

The result simulates a six-sided die for learning and games. It is not suitable for security or gambling applications.

## Exercises

1. What does ABS(-9) return?
2. What is SQR(49)?
3. What is the difference between INT(-2.7) and FIX(-2.7)?
4. Are SIN and COS given degrees or radians in GW-BASIC?
5. What range does RND(1) return?
6. Why can a fixed RANDOMIZE seed be helpful during testing?
7. Why is RND not suitable for passwords or cryptographic keys?

## Challenges

### Challenge A: Temperature conversion

Convert a temperature in Celsius to Fahrenheit using F = C * 9 / 5 + 32. Print both values.

**Sample solution:**

    10 C = 20
    20 F = C * 9 / 5 + 32
    30 PRINT "CELSIUS"; C
    40 PRINT "FAHRENHEIT"; F
    50 END

### Challenge B: Simulate ten die rolls

Print ten die values, each from 1 to 6. Use RANDOMIZE and RND.

**Sample solution:**

    10 RANDOMIZE 42
    20 FOR I = 1 TO 10
    30 D = INT(RND(1) * 6) + 1
    40 PRINT D
    50 NEXT I
    60 END

### Challenge C: Degrees to radians

Ask for an angle in degrees, convert it to radians using an approximate PI value, and print its sine.

**Sample solution:**

    10 INPUT "ANGLE IN DEGREES"; D
    20 PI = 3.14159265
    30 R = D * PI / 180
    40 PRINT "SINE"; SIN(R)
    50 END

## Answers

1. 9.
2. 7.
3. INT(-2.7) is -3; FIX(-2.7) is -2.
4. Radians.
5. A value from 0 up to but not including 1.
6. It makes the pseudorandom sequence repeat, which helps compare test runs.
7. It is predictable and is not designed to resist attackers.

## Key points

- Functions return values that can be printed or used in expressions.
- INT rounds downward; FIX truncates toward zero.
- GW-BASIC trigonometric functions use radians.
- RND is pseudorandom; use RANDOMIZE for controlled test sequences, never for security.

## References

- [Microsoft GW-BASIC User's Guide and Reference](https://bitsavers.trailing-edge.com/pdf/microsoft/gw-basic/Microsoft_GW-BASIC_Users_Guide_and_Reference_1989.pdf) — see ABS, ATN, CINT, COS, EXP, FIX, INT, LOG, RND, RANDOMIZE, SGN, SIN, SQR, STR$, TAN, and VAL.
