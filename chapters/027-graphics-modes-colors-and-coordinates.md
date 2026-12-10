# Chapter 027: Graphics Modes, Colors, and Coordinates

## Goals

You will switch between text and graphics modes, understand pixel coordinates, select a color palette, and place a pixel with PSET or PRESET.

## 1. Text mode and graphics mode

GW-BASIC uses SCREEN to select a display mode. SCREEN 0 is the familiar text mode. On classic IBM PC-compatible CGA configurations, SCREEN 1 is a medium-resolution graphics mode and SCREEN 2 is a higher-resolution monochrome graphics mode. Other systems and compatible interpreters may support additional modes.

The exact resolution, colors, and available modes depend on the display adapter and interpreter. Check your environment before relying on a particular mode.

A basic graphics test is:

    10 SCREEN 1
    20 PSET (160, 100), 3
    30 END

On a classic SCREEN 1 display, this selects graphics mode and plots one pixel near the middle of the screen. If the mode is not supported or the emulator uses different graphics, consult its documentation.

To return to text mode, use SCREEN 0.

## 2. Think in coordinates

Graphics coordinates identify positions on the screen. In classic GW-BASIC graphics, (0,0) is at the upper-left. X increases toward the right; Y increases downward.

The largest valid coordinate depends on the selected screen mode. For the common 320 by 200 SCREEN 1 layout, the coordinate range is 0 through 319 horizontally and 0 through 199 vertically. A coordinate outside the mode's valid area may cause an error or behave differently in a compatible interpreter.

Use small test points at the origin and near the center to learn how your emulator displays coordinates.

## 3. Draw a pixel

PSET sets a point to a specified color attribute:

    10 SCREEN 1
    20 PSET (20, 20), 1
    30 PSET (30, 20), 2
    40 PSET (40, 20), 3
    50 END

The color numbers are interpreted according to the active graphics mode and palette. Do not assume that color 1 means the same visible color in every mode or adapter.

PRESET sets a point using the mode's preset or background color:

    10 SCREEN 1
    20 PSET (100, 100), 3
    30 PRESET (100, 100)
    40 END

The second point operation erases or resets the pixel using the current preset color.

## 4. Choose colors in SCREEN 1

In SCREEN 1, COLOR has a special form for selecting a palette. A classic statement such as:

    10 SCREEN 1
    20 COLOR 1, 0
    30 PSET (100, 100), 3
    40 END

selects a foreground/palette configuration as documented for that mode, then draws a point. The second COLOR argument in SCREEN 1 selects one of the available palettes; the exact visible colors depend on the graphics hardware or emulator.

In text mode and other graphics modes, COLOR can have a different meaning and argument range. Use the SCREEN-specific documentation rather than copying a color number from another mode.

## 5. Clear and redraw

CLS clears the current screen. You will usually clear the graphics screen before drawing a new scene:

    10 SCREEN 1
    20 CLS
    30 PSET (10, 10), 3
    40 PSET (20, 20), 2
    50 END

If the screen looks blank, check the selected mode and whether the pixel coordinate is on screen. One pixel is very small, so a later chapter will introduce lines and shapes.

## 6. Graphics coordinates versus text coordinates

Graphics use pixel-style coordinates such as PSET (x,y). Text cursor statements such as LOCATE use character rows and columns. They are different coordinate systems. A row number for LOCATE is not a pixel y-coordinate.

Before drawing, write down:

- The active SCREEN mode.
- Its coordinate bounds.
- The intended point or shape coordinates.
- The palette or color attribute.

This simple plan prevents many out-of-range mistakes.

## Exercises

1. Which command selects the graphics mode?
2. In classic graphics coordinates, where is (0,0)?
3. Which direction does X increase? Which direction does Y increase?
4. What does PSET do?
5. What does PRESET do?
6. Why can a color number look different on two systems?
7. Are LOCATE row and column values pixel coordinates?

## Challenges

### Challenge A: Plot a diagonal

In SCREEN 1, place points at (10,10), (20,20), (30,30), and (40,40). Observe the diagonal pattern.

**Sample solution:**

    10 SCREEN 1
    20 CLS
    30 PSET (10, 10), 3
    40 PSET (20, 20), 3
    50 PSET (30, 30), 3
    60 PSET (40, 40), 3
    70 END

### Challenge B: Compare palettes

On a compatible emulator, select each SCREEN 1 palette documented by your version and draw the same three points. Record the visible colors. Do not assume your result will match every emulator.

### Challenge C: Return to text

Write a program that displays one graphics point, switches to SCREEN 0, and prints a text message. Check the behavior in your emulator.

**Sample solution:**

    10 SCREEN 1
    20 PSET (160, 100), 3
    30 SCREEN 0
    40 PRINT "BACK IN TEXT MODE"
    50 END

## Answers

1. SCREEN.
2. The upper-left corner.
3. X increases to the right; Y increases downward.
4. It sets a screen point to a color or attribute.
5. It sets a point to the preset/background color, commonly erasing that point.
6. Screen mode, adapter, palette, and emulator support affect color mapping.
7. No. LOCATE uses text rows and columns; PSET uses graphics coordinates.

## Key points

- SCREEN selects the display mode.
- PSET and PRESET work with graphics coordinates.
- Coordinate ranges and colors depend on the mode and hardware.
- Text cursor positions and graphics pixels use different coordinate systems.

## References

- [Microsoft GW-BASIC User's Guide and Reference](https://bitsavers.trailing-edge.com/pdf/microsoft/gw-basic/Microsoft_GW-BASIC_Users_Guide_and_Reference_1989.pdf) — see SCREEN, COLOR, PALETTE, PSET, PRESET, and graphics coordinates.
