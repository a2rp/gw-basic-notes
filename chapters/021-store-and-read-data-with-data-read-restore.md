# Chapter 021: Store and Read Data with DATA READ RESTORE

## Goals

You will place fixed values in DATA statements, read them in order, reset the read position with RESTORE, and avoid type mismatches.

## 1. DATA holds fixed values

DATA stores constants in the program listing. It does not display them and is not executed like PRINT:

    10 DATA 12, 18, 24
    20 END

The values are read later with READ. DATA can be placed in different program lines; GW-BASIC treats data as a sequence in line-number order.

DATA holds constants, not calculations. Write DATA 5, 6 when you want two values, then calculate their sum after reading them. DATA 2+3 is not a request to calculate 5.

## 2. READ consumes values in order

    10 READ A
    20 READ B
    30 PRINT A + B
    40 DATA 7, 9
    50 END

The first READ gets 7 and the second gets 9. The program prints 16. The values in DATA do not have to appear before the READ lines; the interpreter scans DATA statements in line-number order.

Each READ advances the current data position. If the program tries to read past the available data, GW-BASIC reports an out-of-data error.

## 3. Read strings and numbers

A READ variable's type must match the next DATA value:

    10 READ NAME$, SCORE
    20 PRINT NAME$; " SCORED "; SCORE
    30 DATA "MIRA", 95
    40 END

The first item is text and goes into NAME$. The second is numeric and goes into SCORE. If the types do not match, GW-BASIC reports a type mismatch.

Quote string data that includes commas, colons, or significant leading or trailing spaces. Quoting ordinary text consistently makes the data easier to inspect.

## 4. Read a list into an array

    10 OPTION BASE 1
    20 DIM VALUES(4)
    30 FOR I = 1 TO 4
    40 READ VALUES(I)
    50 NEXT I
    60 FOR I = 1 TO 4
    70 PRINT VALUES(I)
    80 NEXT I
    90 DATA 6, 12, 18, 24
    100 END

The first loop reads the four constants into the array. The second loop displays them.

## 5. Reset the data position with RESTORE

RESTORE moves the data pointer back to the beginning so the values can be read again:

    10 DATA "NORTH", "SOUTH"
    20 READ A$
    30 PRINT A$
    40 RESTORE
    50 READ B$
    60 PRINT B$
    70 END

Both output lines display NORTH. After the first READ, the pointer is at SOUTH. RESTORE resets it, so the next READ starts at NORTH again.

Some GW-BASIC versions allow RESTORE with a line number to begin reading at the DATA statements at or after a selected line. Check the reference for that option before using it.

## 6. Think of DATA as a queue

A useful mental model is a queue of items:

    DATA 10, 20, 30

The first READ takes 10, the second takes 20, and the third takes 30. A fourth READ has no item available. RESTORE starts the reading position over. This makes DATA useful for small built-in tables, test cases, and fixed configuration values.

## Exercises

1. Does DATA print its values on screen?
2. Which statement retrieves a value from DATA?
3. What value does the second READ receive from DATA 4, 8, 12?
4. What statement resets the data-reading position?
5. What can happen if a numeric READ tries to read a string item?
6. Can DATA contain an expression such as 2+3 and ask GW-BASIC to calculate it?

## Challenges

### Challenge A: Read and total

Read four fixed numbers from DATA, add them, and print the total.

**Sample solution:**

    10 TOTAL = 0
    20 FOR I = 1 TO 4
    30 READ N
    40 TOTAL = TOTAL + N
    50 NEXT I
    60 PRINT TOTAL
    70 DATA 3, 5, 7, 9
    80 END

Expected result: 24.

### Challenge B: Print names

Store three quoted names in DATA and read and print each one with a FOR loop.

**Sample solution:**

    10 FOR I = 1 TO 3
    20 READ NAME$
    30 PRINT NAME$
    40 NEXT I
    50 DATA "ANA", "BO", "CY"
    60 END

### Challenge C: Read the same value again

Read and print the first item, RESTORE, then read and print it again. Predict the output before running.

**Sample solution:**

    10 DATA 42, 84
    20 READ A
    30 PRINT A
    40 RESTORE
    50 READ B
    60 PRINT B
    70 END

Expected output: 42, then 42.

## Answers

1. No. DATA stores constants for READ.
2. READ.
3. 8.
4. RESTORE.
5. A type mismatch error.
6. No. DATA contains constants; perform calculations after using READ.

## Key points

- READ consumes DATA items in order.
- The type of each READ variable must match its corresponding DATA item.
- RESTORE resets the data-reading position.
- DATA statements can appear anywhere in the numbered listing; they are processed in line-number order.

## References

- [Microsoft GW-BASIC User's Guide and Reference](https://bitsavers.trailing-edge.com/pdf/microsoft/gw-basic/Microsoft_GW-BASIC_Users_Guide_and_Reference_1989.pdf) — see DATA, READ, RESTORE, and out-of-data/type mismatch errors.
