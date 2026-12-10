# Chapter 039: Project — Build a Graphics Game

## Project goal

Build a small coordinate-guessing game called Find the Star. The computer hides a point on a graphics screen. The player enters coordinates and receives directional hints. Each round permits five guesses.

This project uses SCREEN, PSET, CIRCLE, RND, RANDOMIZE, FOR NEXT, INPUT, IF, ABS, and state variables.

## Game rules

- There are three rounds.
- The hidden target is placed at a coordinate within a safe part of the screen.
- The player enters an X coordinate from 0 to 319 and a Y coordinate from 0 to 199.
- A guess within 10 pixels on both axes finds the target.
- Each round allows five valid guesses.
- The program shows the final score.

The coordinates assume the common classic SCREEN 1 layout. If your emulator uses different graphics dimensions, adjust the limits and target ranges to match its documentation.

## Full solution

Save as FINDSTAR.BAS:

    10 SCREEN 1
    20 RANDOMIZE 2468
    30 SCORE% = 0
    40 FOR ROUND% = 1 TO 3
    50 CLS
    60 TX = INT(RND(1) * 21) * 10 + 50
    70 TY = INT(RND(1) * 13) * 10 + 40
    80 FOUND% = 0
    90 PRINT "ROUND"; ROUND%; "OF 3"
    100 PRINT "FIND THE HIDDEN STAR"
    110 FOR TRY% = 1 TO 5
    120 INPUT "GUESS X (0 TO 319)"; GX
    130 IF GX >= 0 AND GX <= 319 THEN 150
    140 PRINT "X MUST BE FROM 0 TO 319"
    145 GOTO 120
    150 INPUT "GUESS Y (0 TO 199)"; GY
    160 IF GY >= 0 AND GY <= 199 THEN 180
    170 PRINT "Y MUST BE FROM 0 TO 199"
    175 GOTO 150
    180 PSET (GX, GY), 1
    190 IF ABS(GX - TX) <= 10 AND ABS(GY - TY) <= 10 THEN 220
    200 PRINT "NOT FOUND"
    205 IF GX < TX THEN PRINT "TARGET IS TO THE RIGHT"
    210 IF GX > TX THEN PRINT "TARGET IS TO THE LEFT"
    215 IF GY < TY THEN PRINT "TARGET IS LOWER"
    216 IF GY > TY THEN PRINT "TARGET IS HIGHER"
    217 GOTO 230
    220 PRINT "YOU FOUND THE STAR"
    225 FOUND% = 1
    226 CIRCLE (TX, TY), 5, 3
    230 NEXT TRY%
    240 IF FOUND% = 1 THEN 270
    250 PRINT "OUT OF GUESSES. THE STAR WAS AT:"
    260 PRINT TX; TY
    270 IF FOUND% = 1 THEN 290
    280 GOTO 300
    290 SCORE% = SCORE% + 1
    300 NEXT ROUND%
    310 PRINT
    320 PRINT "FINAL SCORE"; SCORE%; "OF 3"
    330 SCREEN 0
    340 END

Run the program and enter coordinates. A visible point marks each guess. The hidden star is shown after a successful guess; after five misses, the program reveals its position in text. The fixed random seed makes test runs repeatable. Change it when you want a different pseudorandom sequence.

## How the solution works

- Lines 10–30 select graphics mode, initialize the pseudorandom generator, and reset the score.
- Lines 40–70 begin each round and select hidden coordinates.
- Lines 110–230 allow up to five valid guesses.
- Lines 130–175 reject coordinates outside the screen.
- Lines 190–226 test distance, give hints, and draw the target when found.
- Lines 240–300 reveal misses or add a point, then begin the next round.
- Lines 320–340 show the score and return to text mode.

The target coordinates are multiples of 10 in the ranges X = 50 through 250 and Y = 40 through 160. The player can enter any on-screen coordinate.

## Test plan

1. Enter a coordinate outside the screen and confirm that the program asks again without consuming a try.
2. Enter a valid guess far to the left and above the target; check the hints.
3. Enter a valid guess within 10 units on both axes; confirm the target is found.
4. Miss all five times; confirm the target position is revealed.
5. Finish all three rounds; confirm the score is between 0 and 3.
6. Run again with the same seed; the sequence should be repeatable in the same interpreter.

## Exercises

1. What do TX and TY store?
2. Why are coordinates checked before PSET?
3. What does FOUND% represent?
4. How many valid guesses are allowed per round?
5. What does ABS(GX - TX) measure?
6. Why does the fixed seed help when testing?

## Challenges

### Challenge A: Change the tolerance

Make the target easier to find by accepting guesses within 20 units on each axis. Update the comparison and test a guess that is 15 units away.

**Solution change:** Replace both comparisons to 10 on line 190 with comparisons to 20.

### Challenge B: Add a bonus point

Award two points if the guess lands exactly on the target and one point if it is only within the tolerance. Keep the existing FOUND% state or add a separate exact-match test.

**Solution outline:** Before the tolerance check, test GX = TX AND GY = TY. Add 2 for an exact match; otherwise add 1 for a near match. Ensure score is not awarded twice for one round.

### Challenge C: Adapt to another mode

If your interpreter's graphics mode has different dimensions, update the input limits, target ranges, and screen mode. Explain why all three must agree.

**Answer:** The input limits prevent out-of-range drawing, target coordinates must fit on screen, and SCREEN selects the coordinate system and graphics capabilities.

## Answers

1. The hidden target's X and Y coordinates.
2. To avoid drawing outside the active graphics mode's valid area.
3. Whether the current round's target was found.
4. Five valid guesses.
5. The horizontal distance between the guess and target.
6. It makes the pseudorandom target sequence repeat, so the same test can be reproduced.

## Key points

- Keep game state such as round, score, and target coordinates in variables.
- Validate coordinates before drawing.
- Use ABS to compare distances without caring which direction the guess is from.
- Test both the win path and the out-of-guesses path.
- Screen dimensions vary by environment, so adapt the coordinate limits when necessary.

## References

- [Microsoft GW-BASIC User's Guide and Reference](https://bitsavers.trailing-edge.com/pdf/microsoft/gw-basic/Microsoft_GW-BASIC_Users_Guide_and_Reference_1989.pdf) — see SCREEN, PSET, CIRCLE, RND, RANDOMIZE, FOR/NEXT, and relational operators.
