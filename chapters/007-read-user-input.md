# Chapter 007: Read User Input

## Goals

You will use INPUT to read a value, keep text in a string variable, display a result, and understand when LINE INPUT is useful.

## 1. Ask for a value

A program becomes interactive when it can receive information from the person using it. INPUT pauses the program and waits for a value:

    10 INPUT "WHAT IS YOUR NAME"; N$
    20 PRINT "HELLO, "; N$
    30 END

N$ is a string variable. The dollar sign indicates text in GW-BASIC; variable naming and type suffixes are explained in Chapter 009. When the program runs, enter a name and press Enter. The program then greets the entered text.

The exact prompt punctuation can vary with the INPUT form and interpreter. The important sequence is: display a prompt, wait for input, store the value, then continue.

## 2. Read numbers

A numeric variable can receive a numeric answer:

    10 INPUT "HOW MANY BOOKS"; BOOKS
    20 PRINT "YOU ENTERED"; BOOKS
    30 END

Run the program and try entering 4. Then try a decimal such as 4.5. The variable type and precision determine which values are appropriate; number types are covered in Chapter 008 and Chapter 009.

If you enter text where a numeric value is expected, the interpreter may ask you to re-enter the value or report an input error. The exact behavior depends on the INPUT form and version. Type the kind of value the prompt asks for.

## 3. Store, then use the answer

Input is useful because the program can use the value later:

    10 INPUT "PRICE"; PRICE
    20 INPUT "QUANTITY"; QUANTITY
    30 TOTAL = PRICE * QUANTITY
    40 PRINT "TOTAL"; TOTAL
    50 END

For example, a price of 2.5 and a quantity of 4 gives a total of 10. The program stores each answer, calculates with the values, and displays the result.

## 4. Read a whole line with LINE INPUT

INPUT treats commas as separators between answers in some forms. If a user should be able to type a sentence that contains spaces or commas, use LINE INPUT with a string variable:

    10 LINE INPUT "WRITE A SHORT SENTENCE: "; SENTENCE$
    20 PRINT "YOU WROTE: "; SENTENCE$
    30 END

LINE INPUT reads the entered line as text. It is useful for a sentence, a phrase, or text such as a comma-separated address that should remain one string. It does not automatically convert that text into a number.

## 5. Ask clear questions

A useful prompt tells the user what kind of answer is expected:

- Enter a whole number from 1 to 5
- Type your first name
- Enter the price of one item

A vague prompt such as VALUE? makes the program harder to use. Classic GW-BASIC input does not automatically validate every range or business rule. Later chapters will show how decisions and loops can check an answer.

## 6. A complete practice program

    10 INPUT "YOUR NAME"; NAME$
    20 INPUT "FAVORITE NUMBER"; NUMBER
    30 PRINT
    40 PRINT "HELLO, "; NAME$
    50 PRINT "DOUBLE YOUR NUMBER IS"; NUMBER * 2
    60 END

Try different names and values. Notice that text is kept in NAME$ while arithmetic uses NUMBER.

## Exercises

1. Which statement pauses for user input: PRINT or INPUT?
2. Why does the name variable in the example end with a dollar sign?
3. What kind of input is LINE INPUT designed to read?
4. If a program asks for a number, should you type a word?
5. What is the result when PRICE is 3 and QUANTITY is 5 in section 3?
6. Why should a prompt tell the user what kind of value to enter?

## Challenges

### Challenge A: Personalized greeting

Ask for a first name and a favorite activity, then print a two-line greeting that includes both answers.

**Sample solution:**

    10 INPUT "FIRST NAME"; NAME$
    20 INPUT "FAVORITE ACTIVITY"; ACTIVITY$
    30 PRINT "HELLO, "; NAME$
    40 PRINT "ENJOY "; ACTIVITY$
    50 END

### Challenge B: Rectangle report

Ask for a rectangle's width and height. Print the area, calculated as width multiplied by height. For this exercise, enter positive numbers.

**Sample solution:**

    10 INPUT "WIDTH"; W
    20 INPUT "HEIGHT"; H
    30 AREA = W * H
    40 PRINT "AREA"; AREA
    50 END

**Try this test:** Enter width 3 and height 4. The area should be 12.

### Challenge C: Preserve punctuation

Use LINE INPUT to read a short sentence containing at least one comma. Print the sentence again. Observe that LINE INPUT captures the whole line as text.

## Answers

1. INPUT.
2. The suffix $ marks a string variable, which stores text.
3. One whole line of text.
4. No. Enter the kind of value requested; nonnumeric text is not a valid numeric answer.
5. 15.
6. A clear prompt helps the user provide the correct kind of input and avoid errors.

## Key points

- INPUT reads values while the program is running.
- Use a string variable for text and an appropriate numeric variable for arithmetic.
- LINE INPUT reads a complete line as text.
- Later, combine input with decisions to validate answers.

## References

- [Microsoft GW-BASIC User's Guide and Reference](https://bitsavers.trailing-edge.com/pdf/microsoft/gw-basic/Microsoft_GW-BASIC_Users_Guide_and_Reference_1989.pdf) — see INPUT and LINE INPUT.
