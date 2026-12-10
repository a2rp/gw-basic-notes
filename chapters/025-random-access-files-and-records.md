# Chapter 025: Random-Access Files and Records

## Goals

You will understand fixed-length records, allocate a record buffer with FIELD, write and read a record using PUT and GET, and convert numeric values to and from stored strings.

## Safety and compatibility

Random files contain structured binary data. Practice only in a disposable folder. The examples below use a dedicated filename and a simple record layout. Files made by one dialect or version may not be portable to another computer or programming language.

## 1. Sequential versus random access

A sequential file is normally read from start to finish. A random-access file is divided into fixed-length records, so the program can request a particular record number directly.

Imagine a card file where every card has the same number of spaces:

- Record 1 contains one person's data.
- Record 2 contains another person's data.
- Every record has the same byte length and field layout.

GW-BASIC uses OPEN in R mode for random access, FIELD to map parts of the record buffer to string variables, PUT to write a record, and GET to read one.

## 2. Plan the record layout

This example uses a 22-byte record:

| Field | Width | Stored representation |
| --- | ---: | --- |
| Name | 20 bytes | Text, padded with spaces |
| Age | 2 bytes | Integer converted with MKI$ |

The field widths add up to the record length: 20 + 2 = 22. When you change the layout, update the record length and all field widths together.

## 3. Write record number 1

    10 OPEN "R", #1, "PEOPLE.DAT", 22
    20 FIELD #1, 20 AS FIELDNAME$, 2 AS FIELDAGE$
    30 NAME$ = "MIRA"
    40 AGE% = 12
    50 LSET FIELDNAME$ = NAME$
    60 LSET FIELDAGE$ = MKI$(AGE%)
    70 PUT #1, 1
    80 CLOSE #1
    90 END

OPEN R selects random-access mode and specifies a 22-byte record. FIELD divides the record buffer into two string fields. LSET copies the ordinary values into the mapped fields. PUT #1, 1 writes the buffer to record 1. CLOSE releases the file.

In the FIELD statement, FIELDNAME$ and FIELDAGE$ refer to positions in the random-file buffer. Do not use a fielded variable as the target of INPUT or LET; doing so changes its relationship to the buffer. Copy from an ordinary variable with LSET or RSET.

## 4. Read the record back

After the writing program has closed the file, run this separate reader:

    10 OPEN "R", #1, "PEOPLE.DAT", 22
    20 FIELD #1, 20 AS FIELDNAME$, 2 AS FIELDAGE$
    30 GET #1, 1
    40 PRINT "NAME"; FIELDNAME$
    50 PRINT "AGE"; CVI(FIELDAGE$)
    60 CLOSE #1
    70 END

GET #1, 1 loads record 1 into the file buffer. The name is already text. The age was stored in a two-byte integer representation, so CVI converts the field back to an integer.

The exact display may include padding spaces because the name field is 20 bytes wide. The fixed width is part of the record layout.

## 5. Store floating-point values

GW-BASIC provides conversion functions for numeric values placed in a random-file buffer:

- MKI$ converts an integer to a string representation; CVI converts it back.
- MKS$ converts a single-precision value; CVS converts it back.
- MKD$ converts a double-precision value; CVD converts it back.

The field must be wide enough for the representation. Integer, single, and double values use different widths. Confirm the width in the reference for the interpreter you use.

For example, to store a single-precision score, allocate a four-byte field, place MKS$(SCORE) into it, write the record, then use CVS on the field after GET. Binary numeric fields are not meant to be read as ordinary text.

## 6. Record numbers and updates

GET #1, n reads record n. PUT #1, n writes the current buffer as record n. Reusing the same record number replaces that record's contents. Use a new record number to add a record at a chosen position.

Do not assume the file has a record just because you asked for its number. Check the file layout and length first. LOF and LOC can help inspect file size and record position, but their behavior depends on the open mode and should be learned from the reference.

## Exercises

1. What is the main difference between sequential and random-access files?
2. What does FIELD do?
3. If a record is 20 bytes of name plus 2 bytes of age, what is its length?
4. Which statement writes a record? Which statement reads one?
5. What does MKI$ do? What does CVI do?
6. Why should a fielded string variable not be used as the target of INPUT or LET?
7. Are random-access numeric fields plain text?

## Challenges

### Challenge A: Store and read one record

Run the writer in section 3, then the reader. Confirm that MIRA and 12 are displayed. Check the file only inside your disposable course folder.

**Expected result:** The name is shown with possible trailing spaces; the converted age is 12.

### Challenge B: Change the record number

Modify the writer to store another test record at record number 2. Then write a reader that uses GET #1, 2. Do not overwrite record 1.

**Sample variation:** Use NAME$ = "NOAH", AGE% = 15, and PUT #1, 2.

### Challenge C: Extend the schema

Plan a record with a 20-byte name, a 2-byte integer age, and a 4-byte single-precision score. Write down the total record length and which conversion functions you need.

**Answer:** 26 bytes total. Use MKI$/CVI for the age and MKS$/CVS for the score.

## Answers

1. Sequential files are processed from the beginning in order; random files use fixed-size records that can be accessed by number.
2. It allocates byte positions in the random-file buffer to string variables.
3. 22 bytes.
4. PUT writes a record; GET reads one.
5. MKI$ converts an integer to its stored string representation; CVI converts the representation back to an integer.
6. A fielded variable points into the random-file buffer; INPUT or LET changes that pointer relationship.
7. No. Numeric values are stored in binary string representations using MKI$, MKS$, or MKD$.

## Key points

- Every random-access record has a fixed length and layout.
- FIELD maps portions of the record buffer to string variables.
- Use PUT and GET with a record number.
- Convert numeric values with matching MK* and CV* functions.
- Keep binary data isolated and document the record layout.

## References

- [Microsoft GW-BASIC User's Guide and Reference](https://bitsavers.trailing-edge.com/pdf/microsoft/gw-basic/Microsoft_GW-BASIC_Users_Guide_and_Reference_1989.pdf) — see random-access files, OPEN, FIELD, LSET/RSET, PUT, GET, and MKI$/MKS$/MKD$/CVI/CVS/CVD.
