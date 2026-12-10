# Chapter 029: Animate Graphics and Build Simple Games

## Goals

You will animate a point by redrawing frames, move an object between screen boundaries, add a simple delay, and represent game state with variables.

## 1. Animation is a sequence of pictures

A simple animation repeatedly:

1. Draws an object at its current position.
2. Removes or redraws its old position.
3. Updates the position.
4. Waits briefly, then repeats.

In a graphics mode, PSET draws a point and PRESET can erase it using the preset color:

    10 SCREEN 1
    20 CLS
    30 FOR X = 10 TO 300
    40 PRESET (X - 1, 100)
    50 PSET (X, 100), 3
    60 FOR WAIT = 1 TO 100
    70 NEXT WAIT
    80 NEXT X
    90 END

The point moves to the right. The short loop adds a crude delay. Its speed depends on the processor and emulator, so it is only a learning example, not a precise timer.

## 2. Bounce between boundaries

Use a position and a direction to move back and forth:

    10 SCREEN 1
    20 CLS
    30 X = 20
    40 DX = 1
    50 FOR FRAME = 1 TO 500
    60 PRESET (X, 100)
    70 X = X + DX
    80 IF X >= 300 THEN DX = -1
    90 IF X <= 20 THEN DX = 1
    100 PSET (X, 100), 3
    110 FOR WAIT = 1 TO 80
    120 NEXT WAIT
    130 NEXT FRAME
    140 END

DX is the horizontal change per frame. When X reaches the right boundary, DX becomes -1. At the left boundary, DX becomes 1. The repeated drawing makes a simple bounce.

If the object moves too far or flickers, reduce its step size, adjust the delay, or erase and redraw a larger area.

## 3. Add a score and game state

A game can use variables to remember state:

- X and Y: position.
- DX and DY: movement.
- SCORE: points.
- FRAME: time step or update count.
- RUNNING: whether the game should continue.

Keep state updates separate from drawing. First calculate the next position and score, then draw the new frame. This makes bugs easier to trace.

A simple non-graphics game can use the same idea:

    10 SCORE = 0
    20 FOR ROUND = 1 TO 3
    30 INPUT "ENTER A NUMBER"; GUESS
    40 IF GUESS = ROUND THEN SCORE = SCORE + 1
    50 NEXT ROUND
    60 PRINT "SCORE"; SCORE
    70 END

This tiny score example is not yet a full game, but it shows that input, decisions, loops, and state are the building blocks.

## 4. Use GET and PUT for image buffers

GW-BASIC also has graphics GET and PUT statements. GET copies a rectangular screen image into a numeric array; PUT places it back at a chosen position. These can be used to move a stored sprite more efficiently than redrawing every line.

A sprite buffer must be large enough for the image, the array must be numeric, and the same compatible graphics mode should be used when capturing and restoring it. The required storage depends on image size and bits per pixel. Study the manual's formula before allocating the array. A too-small array can cause an error.

GET and PUT are advanced and mode-dependent. Begin with the point animation above; use a documented example for your emulator before building a sprite system.

## 5. Timing and flicker

A FOR delay loop is not a clock. It runs faster on a faster processor and may be optimized or accelerated by an emulator. For a learning demo, that is acceptable. For a game that must move at a consistent speed, investigate the timer facilities of the specific GW-BASIC version and emulator.

Flicker can happen because the program erases and redraws an object visibly. Keep the drawn object small, minimize work in each frame, and test the frame rate in the target environment.

## 6. Plan a small game

Before writing a game, answer:

- What does the player do?
- What variables represent the current state?
- What causes a point or penalty?
- What ends the game?
- Which input and graphics features does the target environment support?

Keep the first game small. One moving object and one score rule are better practice than a large untested program.

## Exercises

1. What four actions make up a simple animation frame?
2. What does DX represent in the bounce example?
3. Why is a FOR delay loop not a reliable clock?
4. Which kind of array does graphics GET require?
5. What can happen if the GET array is too small?
6. Name two variables that might represent game state.

## Challenges

### Challenge A: Move vertically

Adapt the moving point example so Y changes instead of X. Keep X fixed and make sure the point stays within the screen.

**Sample solution:**

    10 SCREEN 1
    20 CLS
    30 FOR Y = 10 TO 180
    40 PRESET (160, Y - 1)
    50 PSET (160, Y), 3
    60 FOR WAIT = 1 TO 100
    70 NEXT WAIT
    80 NEXT Y
    90 END

### Challenge B: Change the speed

Run the bounce example with two different WAIT loop limits. Record which value appears faster in your emulator. Explain why the values are not portable timing units.

**Answer:** A smaller delay loop generally moves faster, but actual timing depends on the machine and emulator.

### Challenge C: Design a game on paper

Describe one simple game in five sentences. List its state variables, input, scoring rule, and end condition. Do not start coding until each item is clear.

**Sample answer:** A point moves horizontally. The player predicts whether it will reach the left or right edge next. A correct prediction adds one point. The game lasts ten rounds. SCORE and ROUND hold the state.

## Answers

1. Draw the object, erase or redraw the old position, update coordinates/state, and wait before the next frame.
2. The horizontal movement step per frame.
3. Its duration depends on processor and emulator speed.
4. A sufficiently large numeric array.
5. The program can report an error or fail to hold the full image.
6. Examples include X, Y, SCORE, FRAME, DX, and DY.

## Key points

- Animation is repeated drawing plus a changing state.
- Keep position, direction, score, and drawing logic understandable.
- A FOR loop delay is approximate, not a clock.
- GET and PUT need correctly sized numeric buffers and compatible graphics modes.

## References

- [Microsoft GW-BASIC User's Guide and Reference](https://bitsavers.trailing-edge.com/pdf/microsoft/gw-basic/Microsoft_GW-BASIC_Users_Guide_and_Reference_1989.pdf) — see graphics GET and PUT, PSET, PRESET, SCREEN, and RND.
