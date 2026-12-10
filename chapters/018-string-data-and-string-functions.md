# Chapter 018: String Data and String Functions

## Goals

You will join text, measure a string, extract part of it, search for a substring, and convert between a character and its character code.

## 1. Strings store text

A string is a sequence of characters. In GW-BASIC, string variables end with $:

    10 FIRST$ = "GW"
    20 SECOND$ = "BASIC"
    30 PRINT FIRST$ + "-" + SECOND$
    40 END

The plus operator joins strings. The output is GW-BASIC. The hyphen is a character inside a quoted string.

GW-BASIC strings have a finite maximum length (up to 255 characters in the documented interpreter). Check the manual for limits and behavior of your exact version.

## 2. Measure with LEN

LEN returns the number of characters in a string:

    10 WORD$ = "COMPUTER"
    20 PRINT LEN(WORD$)
    30 END

The result is 8. Spaces and punctuation inside a string are counted too:

    10 TEXT$ = "A B!"
    20 PRINT LEN(TEXT$)
    30 END

The result is 4: A, a space, B, and an exclamation mark.

## 3. Extract part with LEFT$, RIGHT$, and MID$

LEFT$ returns the leftmost characters. RIGHT$ returns the rightmost characters. MID$ starts at a position and can take a chosen length:

    10 WORD$ = "COMPUTER"
    20 PRINT LEFT$(WORD$, 3)
    30 PRINT RIGHT$(WORD$, 3)
    40 PRINT MID$(WORD$, 4, 3)
    50 END

The results are COM, TER, and PUT. String positions begin at 1, not 0. If a requested starting position is beyond the end, MID$ returns an empty string. A count of zero for LEFT$ or RIGHT$ also returns an empty string.

These functions return pieces of a string; they do not change the original variable.

## 4. Search with INSTR

INSTR searches for text and returns the position of the first match. If the text is not found, it returns 0:

    10 TEXT$ = "BANANA"
    20 PRINT INSTR(TEXT$, "N")
    30 PRINT INSTR(TEXT$, "Z")
    40 END

The first result is 3 because the first N is the third character. The second result is 0 because Z is not present.

You can specify an optional starting position:

    10 TEXT$ = "BANANA"
    20 PRINT INSTR(4, TEXT$, "N")
    30 END

The search begins at position 4, so the next N is found at position 5. The optional start position must be a valid positive position for the interpreter.

## 5. Repeat spaces or characters

SPACE$ returns a string containing a requested number of spaces. STRING$ repeats a character:

    10 PRINT "NAME"; SPACE$(3); "SCORE"
    20 PRINT STRING$(10, "-")
    30 END

The second line prints ten hyphens. STRING$ can also use a character code in versions that support that form. Check your reference when using non-printing or extended characters.

## 6. Convert between characters and codes

ASC returns the character code for the first character in a string. CHR$ returns the character represented by a code:

    10 CODE = ASC("A")
    20 PRINT CODE
    30 PRINT CHR$(65)
    40 END

In the classic ASCII range, the code for A is 65, so the final line displays A. Character sets and extended codes can differ between systems; stick to the familiar basic characters when portability matters.

## 7. Compare strings carefully

GW-BASIC compares strings character by character using character codes. For example:

    10 PRINT "ALPHA" = "ALPHA"
    20 PRINT "ALPHA" = "alpha"
    30 END

The first comparison is true. The second is false in a case-sensitive code comparison because uppercase and lowercase letters have different codes. Normalize input if a program should treat upper- and lowercase as equivalent; do not assume the interpreter does that automatically.

## Exercises

1. What does the $ suffix mean in WORD$?
2. What does LEN("A B") return?
3. What does LEFT$("COMPUTER", 3) return?
4. What does MID$("COMPUTER", 4, 3) return?
5. What does INSTR("BANANA", "Z") return?
6. At what position does the first N occur in BANANA?
7. What does CHR$(65) return on a classic ASCII-compatible system?

## Challenges

### Challenge A: Format a name

Store a first and last name in separate string variables. Join them with one space, print the result, and print its length.

**Sample solution:**

    10 FIRST$ = "ADA"
    20 LAST$ = "LOVELACE"
    30 FULL$ = FIRST$ + " " + LAST$
    40 PRINT FULL$
    50 PRINT LEN(FULL$)
    60 END

### Challenge B: Find a code word

Search a sentence for the word CODE. Print FOUND when INSTR returns a nonzero position; otherwise print NOT FOUND.

**Sample solution:**

    10 SENTENCE$ = "LEARN GW-BASIC CODE"
    20 POS = INSTR(SENTENCE$, "CODE")
    30 IF POS > 0 THEN PRINT "FOUND" ELSE PRINT "NOT FOUND"
    40 END

### Challenge C: Extract a short identifier

Use LEFT$, MID$, and RIGHT$ to print the first two, middle three, and last two characters of a seven-character word. Choose a word and check your starting positions carefully.

**Sample answer:** For ABCDEFG, use LEFT$(WORD$, 2), MID$(WORD$, 3, 3), and RIGHT$(WORD$, 2). The results are AB, CDE, and FG.

## Answers

1. It marks a string variable.
2. 3, because the space is counted.
3. COM.
4. PUT.
5. 0, meaning no match.
6. Position 3.
7. A.

## Key points

- String positions start at 1.
- LEN counts spaces and punctuation.
- LEFT$, RIGHT$, and MID$ return substrings; INSTR returns a position or 0.
- String comparisons use character codes, so case can matter.

## References

- [Microsoft GW-BASIC User's Guide and Reference](https://bitsavers.trailing-edge.com/pdf/microsoft/gw-basic/Microsoft_GW-BASIC_Users_Guide_and_Reference_1989.pdf) — see LEN, LEFT$, MID$, RIGHT$, INSTR, ASC, CHR$, SPACE$, and string comparisons.
