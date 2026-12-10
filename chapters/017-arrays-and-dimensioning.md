# Chapter 017: Arrays and DIMensioning

## Goals

You will group related values in an array, declare its bounds with DIM, access elements by subscript, and avoid an out-of-range index.

## 1. Why use an array?

Suppose a program needs to remember five quiz scores. Separate variables work:

    SCORE1 = 8
    SCORE2 = 7
    SCORE3 = 10

But a longer list becomes awkward. An array stores related values under one name, and a subscript identifies each element:

    SCORES(1) = 8
    SCORES(2) = 7
    SCORES(3) = 10

The parentheses here hold an array subscript. This is a different use from parentheses around a normal calculation.

## 2. Declare bounds with DIM

Use DIM to declare an array and its highest subscript:

    10 OPTION BASE 1
    20 DIM SCORES(5)
    30 SCORES(1) = 8
    40 SCORES(2) = 7
    50 SCORES(3) = 10
    60 PRINT SCORES(2)
    70 END

OPTION BASE 1 makes the lowest subscript 1. With DIM SCORES(5), valid indices are 1 through 5, so there are five elements. Set the option before using arrays, and do not try to change the base after arrays have been established.

Without OPTION BASE 1, the default lower bound is 0. Then DIM SCORES(5) allows indices 0 through 5, which is six elements. DIM gives the largest subscript, not the number of elements. Remember this distinction.

## 3. Fill and process an array with a loop

    10 OPTION BASE 1
    20 DIM SCORES(5)
    30 FOR I = 1 TO 5
    40 INPUT "ENTER A SCORE"; SCORES(I)
    50 NEXT I
    60 TOTAL = 0
    70 FOR I = 1 TO 5
    80 TOTAL = TOTAL + SCORES(I)
    90 NEXT I
    100 PRINT "TOTAL"; TOTAL
    110 PRINT "AVERAGE"; TOTAL / 5
    120 END

The first loop fills each element. The second loop reads each value and adds it to TOTAL. The same index variable is reused after the first loop has finished; the loops are not nested.

## 4. Array names also have types

An array can hold numbers or strings:

    10 OPTION BASE 1
    20 DIM NAMES$(3)
    30 NAMES$(1) = "ANA"
    40 NAMES$(2) = "BO"
    50 NAMES$(3) = "CY"
    60 FOR I = 1 TO 3
    70 PRINT NAMES$(I)
    80 NEXT I
    90 END

The dollar sign marks a string array. Numeric type suffixes can also be used for numeric arrays when a particular type is needed.

## 5. Two-dimensional arrays

A two-dimensional array uses two subscripts, commonly thought of as row and column:

    10 OPTION BASE 1
    20 DIM GRID(2, 3)
    30 GRID(1, 1) = 5
    40 GRID(1, 2) = 8
    50 GRID(2, 3) = 9
    60 PRINT GRID(2, 3)
    70 END

The first dimension selects a row and the second a column. With OPTION BASE 1 and DIM GRID(2, 3), valid rows are 1 through 2 and valid columns are 1 through 3. A two-dimensional array can represent a small table, game board, or grid.

Nested loops are a natural way to visit every row and column; see Chapter 014.

## 6. Bounds and memory

Using a subscript outside the declared bounds causes a subscript-out-of-range error. Check:

- The lowest index selected by OPTION BASE.
- The highest subscript in DIM.
- The start and end values of your loops.
- Whether you are treating the DIM argument as a count or a highest index.

Large arrays use memory. Allocate only the space the program needs, particularly in an environment designed for older machines.

## Exercises

1. What does an array store?
2. With the default base of 0, what are the valid subscripts after DIM A(4)?
3. With OPTION BASE 1, what are the valid subscripts after DIM A(4)?
4. What happens if a program accesses an index outside the declared bounds?
5. What does the first subscript usually represent in a two-dimensional table?
6. What type of values does NAMES$ hold?

## Challenges

### Challenge A: Find the largest of four values

Store four values in an array, then scan them to find the largest. Use OPTION BASE 1 and DIM.

**Sample solution:**

    10 OPTION BASE 1
    20 DIM A(4)
    30 FOR I = 1 TO 4
    40 INPUT "VALUE"; A(I)
    50 NEXT I
    60 LARGEST = A(1)
    70 FOR I = 2 TO 4
    80 IF A(I) > LARGEST THEN LARGEST = A(I)
    90 NEXT I
    100 PRINT "LARGEST"; LARGEST
    110 END

### Challenge B: Create a small table

Use a two-dimensional array with two rows and three columns. Store six values and print them by using nested loops.

**Sample solution:**

    10 OPTION BASE 1
    20 DIM T(2, 3)
    30 FOR R = 1 TO 2
    40 FOR C = 1 TO 3
    50 T(R, C) = R * 10 + C
    60 NEXT C
    70 NEXT R
    80 FOR R = 1 TO 2
    90 FOR C = 1 TO 3
    100 PRINT T(R, C);
    110 NEXT C
    120 PRINT
    130 NEXT R
    140 END

## Answers

1. A related collection of values accessed by one name and an index.
2. 0 through 4, which is five elements.
3. 1 through 4, which is four elements.
4. GW-BASIC reports a subscript out-of-range error.
5. The row.
6. Text strings.

## Key points

- DIM declares the highest subscript for each array dimension.
- The default lower bound is 0; OPTION BASE 1 changes it to 1.
- With base 0, DIM A(4) contains five positions (0 through 4).
- Use loops to fill or process arrays, and keep every index within its bounds.

## References

- [Microsoft GW-BASIC User's Guide and Reference](https://bitsavers.trailing-edge.com/pdf/microsoft/gw-basic/Microsoft_GW-BASIC_Users_Guide_and_Reference_1989.pdf) — see arrays, DIM, OPTION BASE, and subscript errors.
