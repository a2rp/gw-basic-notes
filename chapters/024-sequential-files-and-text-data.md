# Chapter 024: Sequential Files and Text Data

## Goals

You will write text sequentially to a file, read it back, distinguish input/output/append modes, check for end-of-file, and close a file safely.

## Safety first

File operations change data. Run these examples only in the disposable course folder described in Chapter 002. OPEN for output can create a file or replace its previous contents. Do not test these examples in a folder containing important documents.

## 1. What is a sequential file?

A sequential file is read or written from beginning to end. It is a good choice for a simple text log or a short list that the program processes in order. It is not designed to jump directly to an arbitrary record; random-access files are covered next.

In classic GW-BASIC, OPEN commonly uses a mode letter:

- I means open an existing file for input.
- O means open a file for output; an existing file may be replaced.
- A means append new output to the end of an existing file in versions that support this mode.

A file number identifies the open file inside the program. Use a small positive number and remember which file it represents.

## 2. Write a new text file

The following example creates or replaces PRACTICE.TXT in the current DOS directory:

    10 OPEN "O", #1, "PRACTICE.TXT"
    20 PRINT #1, "FIRST LINE"
    30 PRINT #1, "SECOND LINE"
    40 CLOSE #1
    50 PRINT "FILE WRITTEN"
    60 END

PRINT #1 sends output to the open file instead of the screen. CLOSE #1 tells GW-BASIC that writing is finished and releases the file.

The O mode can replace an existing file. Use a disposable folder and a test filename. Do not assume SAVE and OPEN O behave the same way: SAVE stores a program listing; OPEN O writes data from your program.

## 3. Read the file line by line

Use LINE INPUT # to read one full line as text:

    10 OPEN "I", #1, "PRACTICE.TXT"
    20 IF EOF(1) THEN 60
    30 LINE INPUT #1, LINE$
    40 PRINT LINE$
    50 GOTO 20
    60 CLOSE #1
    70 END

EOF(1) reports whether the end of file has been reached. The program checks before trying to read, preventing an out-of-data read. The GOTO returns to the check after each line. CLOSE releases the file after the loop finishes.

The filename must exist in the current directory. If it does not, OPEN reports an error. For important programs, combine file operations with error handling and clear user messages.

## 4. INPUT # reads delimited data

INPUT # reads values from a sequential file using separators:

    10 OPEN "O", #1, "NUMBERS.TXT"
    20 PRINT #1, 12, 25
    30 CLOSE #1
    40 OPEN "I", #1, "NUMBERS.TXT"
    50 INPUT #1, A, B
    60 PRINT A; B
    70 CLOSE #1
    80 END

The program writes two numeric fields, then reads them into A and B. INPUT # is useful for data written in the matching format. Use LINE INPUT # when you need the exact full line as text or when commas should remain part of the text.

Do not assume that an arbitrary CSV file follows GW-BASIC's INPUT # rules. Quoting, embedded commas, and encoding conventions need to match the file format.

## 5. Append carefully

In versions that support append mode, OPEN "A" opens a file for adding output at the end:

    10 OPEN "A", #1, "LOG.TXT"
    20 PRINT #1, "ANOTHER PRACTICE ENTRY"
    30 CLOSE #1
    40 END

Append mode should preserve existing lines, but confirm the behavior of your exact interpreter before relying on it. If the file does not exist, behavior may vary; test with an unimportant filename.

## 6. File handling checklist

For every file operation, ask:

1. Is the program in the intended practice directory?
2. Could this mode overwrite existing data?
3. Was the OPEN successful?
4. Is the file number correct?
5. Does the read loop check EOF before reading?
6. Does every successful OPEN eventually reach CLOSE?

If a program exits unexpectedly while a file is open, close it or restart the isolated interpreter according to its documentation before continuing.

## Exercises

1. What does O mode mean in the classic OPEN syntax?
2. Which statement sends output to an open file?
3. What does CLOSE do?
4. Why should EOF be checked before reading the next line?
5. What is the difference between LINE INPUT # and INPUT #?
6. Why should the output example run in a disposable folder?

## Challenges

### Challenge A: Create and display a two-line file

Run the write example, then run the read example. Confirm the two lines appear in the same order.

**Expected file contents:**

    FIRST LINE
    SECOND LINE

### Challenge B: Store and retrieve numbers

Write two numeric values with PRINT #, then reopen the file for input and read both using INPUT #. Print the total.

**Sample solution:**

    10 OPEN "O", #1, "SUMDATA.TXT"
    20 PRINT #1, 14, 6
    30 CLOSE #1
    40 OPEN "I", #1, "SUMDATA.TXT"
    50 INPUT #1, A, B
    60 CLOSE #1
    70 PRINT "TOTAL"; A + B
    80 END

Expected total: 20.

### Challenge C: Build a simple text log

Append a short line to a practice log, close it, then use a separate program to display all lines. Run the append program twice and observe how the file changes. Use only a disposable test filename.

## Answers

1. Output mode; it creates or replaces the output file.
2. PRINT #.
3. It closes the file and releases the file number.
4. It prevents reading past the end of the file.
5. LINE INPUT # reads a whole line as text; INPUT # parses delimited values.
6. Output mode may replace a file with the same name.

## Key points

- Sequential files are processed from beginning to end.
- Use matching file modes and close each file.
- O mode may overwrite; A appends in compatible versions.
- Check EOF before reading and keep practice file operations isolated.

## References

- [Microsoft GW-BASIC User's Guide and Reference](https://bitsavers.trailing-edge.com/pdf/microsoft/gw-basic/Microsoft_GW-BASIC_Users_Guide_and_Reference_1989.pdf) — see OPEN, CLOSE, PRINT #, INPUT #, LINE INPUT #, and EOF.
