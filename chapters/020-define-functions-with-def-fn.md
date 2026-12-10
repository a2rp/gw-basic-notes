# Chapter 020: Define Functions with DEF FN

## Goals

You will define a small reusable function with DEF FN, pass it arguments, call it after defining it, and understand what a one-expression function cannot do.

## 1. Why define a function?

A function names a calculation that you want to reuse. Instead of repeating a formula, give it a meaningful name and supply the values it needs.

GW-BASIC uses DEF FN to define a user-written function. The definition has to be executed before the program calls the function. DEF FN is not entered as a direct-mode command; put it in a stored program and run that program.

## 2. Define and call a function

This function returns the square of X:

    10 DEF FNSQUARE(X) = X * X
    20 PRINT FNSQUARE(3)
    30 PRINT FNSQUARE(5)
    40 END

Line 10 defines the function. Lines 20 and 30 call it with different arguments. The outputs are 9 and 25.

The argument X in the definition is a parameter. Each call supplies a value that is used when the expression is evaluated. A parameter in the function definition is not the same as a global program variable merely because the names look alike.

## 3. Use more than one parameter

A function can accept several arguments separated by commas:

    10 DEF FNAREA(W, H) = W * H
    20 PRINT FNAREA(4, 3)
    30 PRINT FNAREA(8, 2)
    40 END

The function receives a width and a height and returns their product. The calls return 12 and 16.

Write calls in the same order as the parameters. FNAREA(4, 3) passes 4 as W and 3 as H.

## 4. A function is one expression

A DEF FN definition is limited to one expression. It can calculate and return a value, but it does not contain a sequence of statements, a loop, or a multi-line block. For several steps, calculate with ordinary statements or use a subroutine with GOSUB and RETURN.

A function cannot call itself recursively in GW-BASIC. Do not design a DEF FN that calls the same function again.

## 5. Define before using

This program calls the function before defining it:

    10 PRINT FNSQUARE(4)
    20 DEF FNSQUARE(X) = X * X
    30 END

It can produce an undefined user function error because line 10 runs first. Put the definition before the call:

    10 DEF FNSQUARE(X) = X * X
    20 PRINT FNSQUARE(4)
    30 END

A definition may be placed on an early program line and reached during normal execution before the later call. If branching can skip the definition, be sure the function has still been defined before use.

## 6. Use a function for one clear formula

A useful function has a short name and a clear result:

    10 DEF FNCIRCLE(R) = 3.14159 * R * R
    20 INPUT "RADIUS"; RADIUS
    30 PRINT "AREA"; FNCIRCLE(RADIUS)
    40 END

This calculates a circle's area using an approximate value of pi. It does not check whether the radius is negative or whether the approximation is accurate enough for a particular purpose.

## Exercises

1. What does DEF FN do?
2. What value does FNSQUARE(6) return if the definition is X * X?
3. In DEF FNAREA(W,H) = W * H, how many parameters are there?
4. Must a DEF FN definition execute before the function is called?
5. Can a DEF FN function contain a FOR loop?
6. Can a GW-BASIC DEF FN function call itself recursively?

## Challenges

### Challenge A: Convert minutes to seconds

Define a function that converts a number of minutes to seconds. Test it with 3 and 10.

**Sample solution:**

    10 DEF FNSECONDS(M) = M * 60
    20 PRINT FNSECONDS(3)
    30 PRINT FNSECONDS(10)
    40 END

Expected results: 180 and 600.

### Challenge B: Rectangle perimeter

Define a function that returns 2 times the sum of a width and a height. Test width 5 and height 3.

**Sample solution:**

    10 DEF FNPERIMETER(W, H) = 2 * (W + H)
    20 PRINT FNPERIMETER(5, 3)
    30 END

Expected result: 16.

### Challenge C: Choose a reusable formula

Pick a simple one-line formula, such as converting kilometers to meters or doubling a value. Give the DEF FN a descriptive name, then call it with at least two inputs.

**Sample answer:**

    10 DEF FNMETERS(KM) = KM * 1000
    20 PRINT FNMETERS(1.5)
    30 PRINT FNMETERS(2)
    40 END

## Answers

1. It defines a named function written by the programmer.
2. 36.
3. Two.
4. Yes.
5. No. The function is limited to one expression.
6. No. Recursive DEF FN functions are not supported.

## Key points

- DEF FN names a reusable one-expression calculation.
- Parameters receive the values supplied by each function call.
- Execute the definition before calling the function.
- Use ordinary statements or GOSUB for multi-step work.

## References

- [Microsoft GW-BASIC User's Guide and Reference](https://bitsavers.trailing-edge.com/pdf/microsoft/gw-basic/Microsoft_GW-BASIC_Users_Guide_and_Reference_1989.pdf) — see DEF FN syntax, execution order, parameters, and limitations.
