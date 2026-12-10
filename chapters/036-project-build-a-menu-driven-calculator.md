# Chapter 036: Project — Build a Menu-Driven Calculator

## Project goal

Build a small calculator that repeatedly offers addition, subtraction, multiplication, and division. The program uses INPUT, decisions, ON...GOSUB, shared variables, and a safe divide-by-zero check.

## Plan before coding

The calculator needs:

- A menu choice from 1 through 5.
- Two numeric values for choices 1 through 4.
- One subroutine for each operation.
- A division check before dividing.
- A quit choice.
- A loop that returns to the menu after each result.

The program uses A, B, and RESULT as shared variables. The subroutines use GOSUB and RETURN, so they can read those values.

## Full solution

Type and save this program as CALC.BAS:

    10 PRINT "SIMPLE CALCULATOR"
    20 PRINT "1 ADD  2 SUBTRACT  3 MULTIPLY  4 DIVIDE  5 QUIT"
    30 INPUT "CHOICE"; CHOICE
    40 IF CHOICE = 5 THEN END
    50 IF CHOICE < 1 OR CHOICE > 4 THEN 80
    60 INPUT "FIRST NUMBER"; A
    70 INPUT "SECOND NUMBER"; B
    75 ON CHOICE GOSUB 100, 200, 300, 400
    76 GOTO 10
    80 PRINT "CHOOSE A NUMBER FROM 1 TO 5"
    90 GOTO 10
    100 RESULT = A + B
    110 PRINT "SUM"; RESULT
    120 RETURN
    200 RESULT = A - B
    210 PRINT "DIFFERENCE"; RESULT
    220 RETURN
    300 RESULT = A * B
    310 PRINT "PRODUCT"; RESULT
    320 RETURN
    400 IF B <> 0 THEN 430
    410 PRINT "CANNOT DIVIDE BY ZERO"
    420 RETURN
    430 RESULT = A / B
    440 PRINT "QUOTIENT"; RESULT
    450 RETURN

RUN the program. Try each operation, then choose 5 to stop. If you enter an invalid menu number, the program prints a helpful message and displays the menu again.

## How the solution works

- Lines 10–30 display the menu and collect a choice.
- Line 40 ends the program when the user chooses 5.
- Line 50 sends invalid choices to the message at line 80.
- Lines 60–70 collect the operands.
- ON...GOSUB selects the matching arithmetic routine.
- Each routine prints its result and RETURN sends execution to line 76.
- Line 76 returns to the menu.
- The division routine checks B before dividing.

## Test plan

| Choice | A | B | Expected result |
| ---: | ---: | ---: | --- |
| 1 | 8 | 3 | Sum is 11 |
| 2 | 8 | 3 | Difference is 5 |
| 3 | 8 | 3 | Product is 24 |
| 4 | 8 | 2 | Quotient is 4 |
| 4 | 8 | 0 | Division warning; no division performed |
| 9 | — | — | Invalid-choice message |
| 5 | — | — | Program ends |

Test each menu path. The calculator assumes numeric input; it does not yet recover from a word typed where a number is expected.

## Exercises

1. Which line makes the calculator repeat the menu?
2. Which statement selects an operation routine?
3. Why is B checked before division?
4. Where does a subroutine return after it prints a result?
5. What happens when CHOICE is 9?
6. Change the menu to use choice 0 for quit. Which line must change?

## Challenges

### Challenge A: Add a remainder operation

Add a sixth menu option that calculates A MOD B. Validate that B is not zero before calling the new routine.

**Solution outline:** Change the menu text and valid choice range, add a sixth destination to ON...GOSUB, then create a routine that checks B before calculating A MOD B.

### Challenge B: Add a percentage operation

Add an operation that calculates A percent of B, using B * A / 100. Test with A = 15 and B = 80; the result should be 12.

### Challenge C: Improve number input

Use a clear prompt that tells the user to enter numeric values. In a written note, explain that classic INPUT does not provide modern exception handling for arbitrary text.

## Answers

1. Line 76, GOTO 10.
2. ON CHOICE GOSUB 100, 200, 300, 400.
3. Division by zero is invalid, so checking prevents that operation.
4. To the statement after the ON...GOSUB call, line 76.
5. The program prints the invalid-choice message and returns to the menu.
6. Change line 40 to test CHOICE = 0, and update the displayed menu choices.

## Extension ideas

- Format results to a fixed number of decimal places with PRINT USING.
- Add a history array to remember the last few calculations.
- Save results to a sequential file in the disposable practice folder.
- Split calculator operations into separate chained programs after studying Chapter 032.

## Key points

- A menu maps choices to actions.
- ON...GOSUB is useful for a small fixed list of routines.
- Shared variables let the routines use the entered operands.
- Always guard a division before performing it.

## References

- [Microsoft GW-BASIC User's Guide and Reference](https://bitsavers.trailing-edge.com/pdf/microsoft/gw-basic/Microsoft_GW-BASIC_Users_Guide_and_Reference_1989.pdf) — see INPUT, IF, ON...GOSUB, RETURN, and arithmetic operators.
