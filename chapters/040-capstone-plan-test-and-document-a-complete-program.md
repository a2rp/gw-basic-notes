# Chapter 040: Capstone — Plan, Test, and Document a Complete Program

## Capstone goal

Build a short quiz program that asks three questions, tracks a score, calculates a percentage, and writes a report to a sequential text file.

The capstone combines:

- Arrays and OPTION BASE.
- DATA and READ.
- INPUT and string variables.
- FOR NEXT and IF.
- DEF FN.
- Sequential file output.
- A written test plan and safe file handling.

## 1. Plan the program

The program has three phases:

1. Load questions and answers from DATA into arrays.
2. Ask the learner each question and count correct answers.
3. Calculate a percentage, display the result, and write a report.

The report uses RESULTS.TXT in the current DOS directory. OPEN in output mode replaces an earlier file with that name. Run the program only in your disposable practice folder.

The answer check is case-sensitive, so the program asks for uppercase answers.

## 2. Full capstone solution

Save as QUIZ.BAS:

    5 OPTION BASE 1
    10 DEF FNPERCENT(S, T) = 100 * S / T
    20 DIM QUESTIONS$(3), ANSWERS$(3)
    30 LINE INPUT "YOUR NAME"; NAME$
    40 FOR I = 1 TO 3
    50 READ QUESTIONS$(I), ANSWERS$(I)
    60 NEXT I
    70 SCORE% = 0
    80 FOR I = 1 TO 3
    90 PRINT
    100 PRINT QUESTIONS$(I)
    110 LINE INPUT "ANSWER IN UPPERCASE"; GUESS$
    120 IF GUESS$ = ANSWERS$(I) THEN SCORE% = SCORE% + 1
    130 NEXT I
    140 PERCENT = FNPERCENT(SCORE%, 3)
    150 PRINT
    160 PRINT "QUIZ COMPLETE"
    170 PRINT "SCORE"; SCORE%; "OF 3"
    180 PRINT "PERCENT"; PERCENT
    190 OPEN "O", #1, "RESULTS.TXT"
    200 PRINT #1, "QUIZ RESULT"
    210 PRINT #1, "NAME: " + NAME$
    220 PRINT #1, "SCORE: " + STR$(SCORE%) + " OF 3"
    230 PRINT #1, "PERCENT: " + STR$(PERCENT)
    240 CLOSE #1
    250 PRINT "REPORT SAVED TO RESULTS.TXT"
    260 END
    900 DATA "WHICH STATEMENT DISPLAYS TEXT?", "PRINT"
    910 DATA "WHICH KEYWORD STARTS A COUNTED LOOP?", "FOR"
    920 DATA "WHICH COMMAND RUNS A STORED PROGRAM?", "RUN"

Run the quiz and enter PRINT, FOR, and RUN in uppercase. The score should be 3 out of 3 and the percentage 100. Run the program again with a different name and score; RESULTS.TXT will be replaced by the latest report.

## 3. Understand the combined program

- OPTION BASE 1 makes array positions start at 1.
- DIM allocates three question strings and three answer strings.
- The first FOR loop reads matching question/answer pairs from DATA.
- The second FOR loop displays each question and checks the entered answer.
- SCORE% increases only for a matching answer.
- DEF FNPERCENT names the percentage calculation.
- OPEN O creates or replaces the result file.
- PRINT # writes the report; CLOSE finishes the file.

The DATA statements are not executed in their numbered position. READ consumes their values in line-number order.

## 4. Capstone test plan

| Test | Expected result |
| --- | --- |
| All three answers correct, uppercase | Score 3; percentage 100 |
| Two answers correct | Score 2; percentage about 66.67 |
| No answers correct | Score 0; percentage 0 |
| Name contains spaces | Full name appears in report |
| Run program a second time | Latest report replaces RESULTS.TXT |
| Read report after program ends | Name, score, and percentage are present |

If an answer is typed in lowercase, it will not match the uppercase DATA value. This is expected for this simple version.

## 5. Safe file workflow

Before running the capstone:

1. Confirm the emulator is in the disposable course directory.
2. Check whether RESULTS.TXT already contains data you need.
3. Remember that output mode replaces that file.
4. Run the program and close it normally.
5. Inspect the result with a text editor or DOS command.
6. Keep another copy if you want to compare runs.

The program intentionally demonstrates overwrite behavior for one clearly named practice file. Never point it at an important existing report.

## Exercises

1. Why does OPTION BASE appear before DIM?
2. Which loop loads questions from DATA?
3. Which variable counts correct answers?
4. What value does the percentage function return for 2 correct out of 3?
5. What does OPEN in output mode do if RESULTS.TXT already exists?
6. Why does the sample ask for uppercase answers?
7. Which statement ensures the report is finished before the program exits?

## Challenges

### Challenge A: Add a fourth question

Add one question and answer. Update both array dimensions, both loop limits, the total used by FNPERCENT, every displayed “out of” value, and the DATA list.

**Solution checklist:**

- Change DIM from 3 to 4.
- Change both loops to 1 TO 4.
- Change FNPERCENT(SCORE%, 3) to FNPERCENT(SCORE%, 4).
- Change the score labels and report text to “OF 4”.
- Add one matching DATA question/answer pair.

### Challenge B: Accept lowercase answers

Convert the user's answer to uppercase before comparing, if your interpreter includes a compatible uppercase function. Verify the function exists in your GW-BASIC reference. If it does not, explain the limitation and keep uppercase input as part of the prompt.

**Answer:** Do not assume a function from another BASIC dialect exists in GW-BASIC. The portable beginner solution is to require uppercase input.

### Challenge C: Keep multiple reports

Change the program to append each report to a log rather than replacing the previous report. Use append mode and include a separator line between reports. Test with disposable data and check that two runs produce two report sections.

**Solution outline:** Replace the output mode with append mode, print a separator and the report fields, then close the file. Verify that your interpreter's append behavior matches the reference.

### Challenge D: Review code quality

Add three REM comments: one for the question-loading section, one for the scoring section, and one warning that the output file is overwritten.

**Sample comments:**

    35 REM LOAD THE QUESTION AND ANSWER ARRAYS
    75 REM ASK QUESTIONS AND COUNT CORRECT ANSWERS
    185 REM OUTPUT MODE REPLACES AN EXISTING RESULTS FILE

## Answers

1. The array lower bound must be chosen before arrays are dimensioned and used.
2. The FOR loop at lines 40–60.
3. SCORE%.
4. About 66.67 percent.
5. It replaces the existing file contents.
6. GW-BASIC string comparison is case-sensitive.
7. CLOSE #1.
8. To add a fourth question, update the arrays, loops, denominator, report labels, and DATA list together.

## Capstone review checklist

- [ ] Every array index is in range.
- [ ] Every READ has matching DATA of the correct type.
- [ ] Score starts at zero.
- [ ] The percentage denominator matches the number of questions.
- [ ] User input matches the intended answer format.
- [ ] The output path is the disposable course directory.
- [ ] The report file is closed.
- [ ] Tests cover perfect, partial, and zero scores.
- [ ] The code comments explain intent and data-loss behavior.

## Key points

- A complete program is planned in phases and tested with known cases.
- Arrays, DATA, loops, functions, and files work together to solve a useful task.
- Keep output files in a disposable folder because output mode replaces old contents.
- Document assumptions such as case-sensitive answers and the required interpreter.

## References

- [Microsoft GW-BASIC User's Guide and Reference](https://bitsavers.trailing-edge.com/pdf/microsoft/gw-basic/Microsoft_GW-BASIC_Users_Guide_and_Reference_1989.pdf) — see OPTION BASE, DIM, DATA/READ, DEF FN, OPEN, PRINT #, and CLOSE.
