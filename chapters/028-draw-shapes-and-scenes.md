# Chapter 028: Draw Shapes and Scenes

## Goals

You will draw lines and boxes, create circles, fill enclosed regions, and combine simple shapes into a scene.

## 1. Draw a line with LINE

LINE draws between two coordinate pairs:

    10 SCREEN 1
    20 CLS
    30 LINE (20, 20)-(120, 80), 3
    40 END

The first pair is the starting point; the second is the ending point. The optional attribute selects a color or display attribute valid for the active mode.

Coordinates must be within the current graphics screen. The exact visual appearance depends on the selected screen mode and adapter.

## 2. Draw a box

Add B to draw a box whose opposite corners are the two coordinates:

    10 SCREEN 1
    20 CLS
    30 LINE (30, 30)-(120, 90), 2, B
    40 END

Add BF to draw and fill a box:

    10 SCREEN 1
    20 CLS
    30 LINE (30, 30)-(120, 90), 2, BF
    40 END

Try different corners and colors. If the corners are reversed or outside the screen, check the exact behavior in your interpreter.

## 3. Draw circles

CIRCLE draws a circle or an arc. The basic form gives a center point, radius, and optional color:

    10 SCREEN 1
    20 CLS
    30 CIRCLE (160, 100), 40, 2
    40 END

A larger radius creates a larger circle. The circle must fit within the screen if you want to see the whole outline. More advanced CIRCLE options control arcs and aspect ratio; consult the reference before using them.

## 4. Fill an enclosed shape with PAINT

PAINT fills a bounded region starting from a point inside it:

    10 SCREEN 1
    20 CLS
    30 CIRCLE (160, 100), 40, 1
    40 PAINT (160, 100), 2, 1
    50 END

The start point must be inside the shape, and the boundary must be closed. If there is a gap, paint can spill into a larger part of the screen. Always test PAINT with simple shapes before using it in a detailed picture.

Color arguments for PAINT and CIRCLE are mode-dependent. The example uses a classic SCREEN 1 style; adjust only after checking your emulator's palette.

## 5. Draw a path with DRAW

DRAW follows a short command string. Commands such as U, D, L, and R move up, down, left, and right. B moves without drawing; M moves to an absolute coordinate. A small example draws a rectangle path:

    10 SCREEN 1
    20 CLS
    30 DRAW "BM80,60;R60;D40;L60;U40"
    40 END

BM moves to (80,60) without drawing. The following commands draw right, down, left, and up. DRAW has a compact mini-language; add one command at a time and inspect the result.

## 6. Build a simple scene

This example combines a ground line, a house outline, and a circular sun:

    10 SCREEN 1
    20 CLS
    30 CIRCLE (260, 40), 20, 3
    40 LINE (0, 150)-(319, 150), 2
    50 LINE (90, 90)-(150, 150), 3
    60 LINE (90, 90)-(210, 90), 3
    70 LINE (210, 90)-(210, 150), 3
    80 LINE (150, 150)-(90, 90), 3
    90 END

The house lines are intentionally simple. Coordinates may need adjusting for other modes. Once the outlines work, add a door or windows with more LINE calls.

## 7. A drawing workflow

A reliable way to create a scene is:

1. Select the screen mode and clear it.
2. Draw the largest outline first.
3. Add smaller shapes inside it.
4. Add color or fill only after boundaries are closed.
5. Test at the smallest useful program size.

When a shape looks wrong, temporarily remove PAINT and color arguments so that you can inspect the outline.

## Exercises

1. Which statement draws a line between two points?
2. What is the difference between B and BF in the LINE statement?
3. What information does CIRCLE need for a basic circle?
4. Where should the PAINT start point be?
5. What can happen if a PAINT boundary contains a gap?
6. In DRAW, what does U mean? What does B do?
7. Why is it safer to add fill after checking the outline?

## Challenges

### Challenge A: Draw a window

Draw a rectangular house wall, then add a smaller rectangular window. Use LINE with B for each rectangle.

**Sample solution:**

    10 SCREEN 1
    20 CLS
    30 LINE (50, 40)-(200, 160), 3, B
    40 LINE (80, 70)-(120, 110), 2, B
    50 END

### Challenge B: Make a target

Draw three circles with the same center and different radii. Use a valid coordinate and radii that fit in your selected screen mode.

**Sample solution:**

    10 SCREEN 1
    20 CLS
    30 CIRCLE (160, 100), 50, 1
    40 CIRCLE (160, 100), 30, 2
    50 CIRCLE (160, 100), 10, 3
    60 END

### Challenge C: DRAW a stepped path

Use DRAW to move without drawing to a start position, then create a repeated staircase with R and D commands. Add more commands until the path reaches the desired endpoint.

**Sample starter:**

    10 SCREEN 1
    20 CLS
    30 DRAW "BM40,40;R20;D20;R20;D20;R20;D20"
    40 END

## Answers

1. LINE.
2. B draws a box outline; BF draws a filled box.
3. A center coordinate and a radius; color is optional.
4. Inside the enclosed boundary.
5. The fill may escape and cover a larger region.
6. U moves up; B moves without drawing.
7. An open boundary can let fill spill outside the intended shape.

## Key points

- LINE, CIRCLE, PAINT, and DRAW are the main tools in this chapter.
- Graphics coordinates and color attributes depend on the active screen mode.
- PAINT requires a closed boundary and an interior start point.
- Build a scene from simple shapes and test each stage.

## References

- [Microsoft GW-BASIC User's Guide and Reference](https://bitsavers.trailing-edge.com/pdf/microsoft/gw-basic/Microsoft_GW-BASIC_Users_Guide_and_Reference_1989.pdf) — see LINE, CIRCLE, PAINT, DRAW, COLOR, and SCREEN.
