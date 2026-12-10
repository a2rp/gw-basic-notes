# Chapter 006: Display Output with PRINT

## Goals

You will display text and numbers, combine output on one line, choose between commas and semicolons, and format a number for a simple report.

## 1. Display text and values

PRINT displays text in quotation marks or the value of an expression:

    10 PRINT "WELCOME"
    20 PRINT 3 + 4
    30 END

RUN displays WELCOME and then the result of the addition. The interpreter may place a leading blank before a positive number. That is traditional Microsoft BASIC numeric formatting.

A comma in a number such as 1,000 is not how you write a numeric literal in GW-BASIC. Use 1000.

## 2. PRINT normally ends the output line

Each PRINT statement normally advances to a new line after it finishes:

    10 PRINT "FIRST"
    20 PRINT "SECOND"
    30 END

The words appear on separate lines.

An empty PRINT creates a blank output line:

    10 PRINT "TITLE"
    20 PRINT
    30 PRINT "DETAIL"
    40 END

This can make a simple report easier to read.

## 3. Semicolon and comma have different jobs

A semicolon keeps output together without moving to a new line immediately:

    10 PRINT "GOOD";
    20 PRINT " MORNING"
    30 END

The output is GOOD MORNING on one line. The leading space is part of the second quoted string.

A comma separates output into print zones, which is useful for rough columns:

    10 PRINT "NAME", "SCORE"
    20 PRINT "ANA", 8
    30 PRINT "BO", 10
    40 END

The comma does not mean “put exactly one space here.” GW-BASIC advances to a following print zone. The amount of spacing depends on the display width and interpreter. Use commas for quick columns, and test the result in your target environment.

Compare semicolon and comma:

    10 PRINT "LEFT"; "RIGHT"
    20 PRINT "LEFT", "RIGHT"
    30 END

The first line places the two strings directly beside each other (the quoted text itself contains no separating space). The second places the values in separate print zones.

## 4. Keep a line open

A trailing semicolon can keep the next PRINT on the same output line:

    10 PRINT "YOUR ANSWER: ";
    20 PRINT 42
    30 END

The value follows the prompt. This is useful when output is assembled from several pieces. A trailing comma also affects where the next output begins, so prefer a semicolon when you specifically want to continue at the current position.

## 5. Use TAB and SPC for spacing

TAB moves the output position to a column on the current line. SPC inserts a number of spaces. For example:

    10 PRINT "ITEM"; TAB(12); "PRICE"
    20 PRINT "PEN"; TAB(12); 2
    30 PRINT "BOOK"; TAB(12); 15
    40 END

The exact visual columns depend on the display and the interpreter's rules. TAB is useful for simple text layouts, but it is not a full table or page-layout system.

SPC can create a small gap:

    10 PRINT "RED"; SPC(3); "BLUE"
    20 END

SPC(3) asks PRINT to insert three spaces between the strings. Do not use a negative spacing count.

## 6. Format numbers with PRINT USING

PRINT USING applies a format pattern to printed values. The number sign (#) reserves a numeric character position. For example:

    10 PRINT USING "###"; 7
    20 PRINT USING "###.##"; 7.5
    30 END

The first pattern reserves three positions. The second includes two decimal positions. Exact rounding and overflow behavior should be tested with the GW-BASIC version you are using.

A report can include literal text in the pattern:

    10 PRINT USING "TOTAL: ###.##"; 12.5
    20 END

Use PRINT USING when you need readable, aligned numeric output. It changes display formatting; it does not change the value stored in a variable.

## 7. Build a small report

    10 PRINT "INVENTORY"
    20 PRINT "----------"
    30 PRINT "PENCILS"; TAB(16); 12
    40 PRINT "NOTEBOOKS"; TAB(16); 4
    50 PRINT
    60 PRINT "END OF REPORT"
    70 END

Run it, then adjust the TAB column so the quantities line up in your display. Classic text screens have limited width, so keep headings short.

## Exercises

1. What happens at the end of a normal PRINT statement?
2. In PRINT "A"; "B", what does the semicolon do?
3. Does a comma in PRINT always insert exactly one space?
4. What does SPC(3) request?
5. Does PRINT USING change the number stored in a variable?
6. Predict whether the two values in PRINT "FIRST"; "SECOND" or PRINT "FIRST", "SECOND" are closer together.

## Challenges

### Challenge A: Create a receipt

Print a title, a blank line, two item names with quantities, and a total formatted with two decimal places. Use semicolons or TAB for a readable layout.

**Sample solution:**

    10 PRINT "SMALL RECEIPT"
    20 PRINT
    30 PRINT "PENCILS"; TAB(18); 3
    40 PRINT "NOTEBOOK"; TAB(18); 2
    50 PRINT "TOTAL"; TAB(18);
    60 PRINT USING "###.##"; 7.5
    70 END

The numeric values are examples; the alignment may need adjustment for your interpreter's screen.

### Challenge B: Experiment with separators

Write one line that prints two words with no extra space between them, and another line that prints them in separate zones. Observe the difference.

**Sample solution:**

    10 PRINT "SUN"; "RISE"
    20 PRINT "SUN", "RISE"
    30 END

## Answers

1. It normally advances output to the next line.
2. It keeps adjacent output together on the same line.
3. No. A comma advances to a print zone; spacing depends on the display and interpreter.
4. Insert three spaces in the PRINT output.
5. No. It affects how a value is displayed.
6. The semicolon version places the strings directly together; the comma version advances to a print zone.

## Key points

- PRINT can display strings, numbers, expressions, and formatted values.
- A semicolon joins output; a comma advances to a print zone.
- TAB and SPC help with basic layout.
- Verify formatted output in the interpreter you plan to use.

## References

- [Microsoft GW-BASIC User's Guide and Reference](https://bitsavers.trailing-edge.com/pdf/microsoft/gw-basic/Microsoft_GW-BASIC_Users_Guide_and_Reference_1989.pdf) — see PRINT, PRINT USING, TAB, and SPC.
