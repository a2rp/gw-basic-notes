# Chapter 009: Variables, Types, and Naming

## Goals

You will give values useful names, distinguish text from numbers, read GW-BASIC's type suffixes, and use DEF type statements carefully.

## 1. A variable has a name and a value

A variable is a named place for a value. The name helps you remember what the value means:

    10 SCORE = 12
    20 PRINT SCORE
    30 END

The assignment stores 12 in SCORE. PRINT SCORE displays the value. If the program later assigns a different value to SCORE, the current value changes.

Choose names that explain their purpose. TOTAL is more helpful than X when the value represents a total. A name cannot contain spaces; use a short clear word or join words, such as TOTALCOST.

## 2. GW-BASIC has numeric and string variables

A numeric variable stores a number:

    PRICE = 2.5

A string variable stores text and ends in a dollar sign:

    NAME$ = "MIRA"

The dollar sign is a **type declaration character**. It is part of the variable name and tells GW-BASIC that the variable is a string. NAME and NAME$ are different variables. Do not assign text to a numeric variable or a number to a string variable unless you deliberately convert it using the appropriate functions; otherwise, a type mismatch can occur.

## 3. Numeric type suffixes

GW-BASIC recognizes these type declaration characters:

| Suffix | Variable type | Example |
| --- | --- | --- |
| % | Integer | COUNT% |
| ! | Single-precision number | PRICE! |
| # | Double-precision number | DISTANCE# |
| $ | String (text) | NAME$ |

If there is no numeric type suffix and no other declaration changes the default, a numeric variable is single-precision. Double precision can represent values with more precision, at a cost in memory and calculation time. Use the type that suits the data rather than adding suffixes without understanding them.

Classic GW-BASIC integer variables have a limited range. Avoid assuming that an integer variable can hold any size of whole number. Consult the reference for the exact range and conversion behavior of your version.

## 4. Explicit suffixes are easy to see

    10 COUNT% = 5
    20 PRICE! = 3.25
    30 DISTANCE# = 123456.789
    40 TITLE$ = "EXAMPLE"
    50 PRINT COUNT%
    60 PRINT PRICE!
    70 PRINT DISTANCE#
    80 PRINT TITLE$
    90 END

Each suffix makes the intended type visible. This can prevent mistakes when a program grows. Keep names simple while learning, and avoid names that differ only in punctuation.

## 5. Set default types by first letter

GW-BASIC includes DEFINT, DEFSNG, DEFDBL, and DEFSTR statements. They set the default type for variable names beginning with specified letters. For example:

    10 DEFINT I-N
    20 ITEMCOUNT = 4
    30 PRICE = 2.5
    40 PRINT ITEMCOUNT
    50 PRINT PRICE
    60 END

Names beginning with I through N are integer by default in this program. PRICE begins with P, so it remains the normal default numeric type. A type suffix takes precedence over a DEF type rule:

    10 DEFINT I-N
    20 NAME$ = "LEE"
    30 PRINT NAME$
    40 END

The explicit dollar sign still makes NAME$ a string. DEF type statements affect variables by their first letter; they do not rename a variable. Beginners can use explicit suffixes until they are comfortable with these rules.

## 6. Naming rules and good habits

GW-BASIC variable names begin with a letter. Letters and numbers can follow, and the type suffix may appear at the end. Names are not case-sensitive, so SCORE and score refer to the same variable. Reserved words used for statements, functions, and operators cannot be used by themselves as variable names.

GW-BASIC accepts long variable names, but only the first 40 characters are significant. Short names are easier to read in a line-numbered listing. Choose names that are distinct near the beginning, too.

Helpful names:

- AGE for an age
- PRICE for a price
- NAME$ for a name
- ITEMCOUNT% for a small whole-number count

Unhelpful names include A for every unrelated value, or two long names that differ only after the first 40 characters.

## 7. Values at the start of a program

In GW-BASIC, a numeric variable that has not been assigned normally starts at zero, and a string variable starts as an empty string. Still, initialize values deliberately:

    10 COUNT% = 0
    20 TOTAL = 0
    30 MESSAGE$ = "READY"

Explicit initialization makes the program easier for a reader to follow and protects against mistakes when code is changed.

## Exercises

1. Which variable stores text: SCORE or NAME$?
2. What type does the suffix % indicate?
3. What is the default type of a numeric variable with no suffix if no DEF statement changes it?
4. In DEFINT I-N, which first letters are declared integer by default?
5. Which takes precedence: DEFINT N or the explicit suffix $ on NAME$?
6. Are SCORE and score different variable names in GW-BASIC?
7. What is the initial value of a numeric variable that has not been assigned?

## Challenges

### Challenge A: Create typed data

Make a short program with a string variable for a person's name, an integer variable for the number of books, and a numeric variable for the total cost. Print all three values with labels.

**Sample solution:**

    10 NAME$ = "RAVI"
    20 BOOKS% = 3
    30 TOTAL = 18.5
    40 PRINT "NAME: "; NAME$
    50 PRINT "BOOKS: "; BOOKS%
    60 PRINT "COST: "; TOTAL
    70 END

### Challenge B: Predict DEF behavior

Read the program and decide which variables are strings and which are integers:

    10 DEFINT A-C
    20 AGE = 12
    30 NAME$ = "KIM"
    40 PRINT AGE
    50 PRINT NAME$
    60 END

**Answer:** AGE is integer because it begins with A. NAME$ is a string because its explicit suffix overrides the DEFINT rule.

### Challenge C: Improve the names

Replace X, Y, and Z with clear names in a program that stores item price, quantity, and total. Keep the variable types appropriate.

**Sample answer:** Use PRICE, QUANTITY%, and TOTAL; then assign TOTAL = PRICE * QUANTITY%.

## Answers

1. NAME$.
2. Integer.
3. Single-precision.
4. I, J, K, L, M, and N.
5. The explicit suffix $; NAME$ remains a string.
6. No. GW-BASIC variable names are not case-sensitive.
7. Zero for a numeric variable; an unassigned string starts empty.

## Key points

- A variable name identifies stored data; a type determines what kind of data it holds.
- The suffixes %, !, #, and $ indicate integer, single, double, and string types.
- Numeric variables default to single precision unless a DEF statement changes the default.
- Explicit suffixes override DEF type declarations.

## References

- [Microsoft GW-BASIC User's Guide and Reference](https://bitsavers.trailing-edge.com/pdf/microsoft/gw-basic/Microsoft_GW-BASIC_Users_Guide_and_Reference_1989.pdf) — see variable names, type declaration characters, default types, and DEFINT/DEFSNG/DEFDBL/DEFSTR. The guide documents a 40-character significant-name limit and type conversion rules.
