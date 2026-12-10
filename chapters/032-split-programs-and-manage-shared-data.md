# Chapter 032: Split Programs and Manage Shared Data

## Goals

You will divide a program into separate files, transfer control with CHAIN, pass selected values with COMMON, and understand when CHAIN MERGE is needed.

## 1. Why split a program?

A large program may be easier to maintain when related tasks are separated. A menu program can collect information, then CHAIN to a report program. Both programs remain GW-BASIC programs, but each file has a clear responsibility.

Splitting files is not the same as GOSUB. GOSUB calls a routine in the current program and returns. CHAIN transfers control to another program file.

## 2. Pass selected values with COMMON

When using CHAIN without ALL, COMMON names the variables that should be passed to the next program. Put the same COMMON declaration in both programs.

Save this as MAIN.BAS:

    10 COMMON NAME$, SCORE%
    20 NAME$ = "ANA"
    30 SCORE% = 92
    40 CHAIN "REPORT.BAS"

Save this as REPORT.BAS:

    10 COMMON NAME$, SCORE%
    20 PRINT "NAME"; NAME$
    30 PRINT "SCORE"; SCORE%
    40 END

Run MAIN.BAS. It assigns values, then transfers to REPORT.BAS. The second program can use NAME$ and SCORE% because both programs declared them COMMON.

Only list the variables the next program needs. Use matching names and types in both programs. Arrays can also be listed with parentheses after the variable name in the COMMON declaration; consult the manual for exact array syntax.

## 3. Pass every variable with ALL

CHAIN can use the ALL option to pass all current variables:

    40 CHAIN "REPORT.BAS",,ALL

The omitted second argument means execution begins at the first line of the chained program. ALL is convenient for small examples but can pass more state than intended. Explicit COMMON makes the interface between the two files easier to understand.

## 4. What happens to program definitions?

A chained program should repeat any DEFINT, DEFSNG, DEFDBL, DEFSTR, or DEF FN declarations it needs. Do not assume those declarations are carried over from the previous program. CHAIN also performs RESTORE, so DATA reading starts from the beginning in the next program.

Document which variables cross the boundary and what values they contain. A clear interface prevents the next program from depending on unrelated state.

## 5. CHAIN MERGE and ASCII files

CHAIN MERGE overlays a program file with the currently running program and can begin execution at a chosen line. The file being merged must be saved as ASCII, using the ASCII option of SAVE. It is an advanced technique with rules about line numbers, open files, and function definitions.

For example, the general form is:

    CHAIN MERGE "MODULE.BAS", 1000

Before using this, study the CHAIN and MERGE reference entries. The merged file may replace lines with matching numbers, and an incorrect line-number plan can change the active program unexpectedly. Keep backups of both files.

## 6. Plan a program boundary

Before splitting a project, write down:

- The name of each program file.
- Which file starts the application.
- Which variables are passed with COMMON.
- Whether a program returns by GOSUB or transfers with CHAIN.
- Where files and DATA are located.
- Which DEF statements each program needs.

A small interface table can help:

| Program | Receives | Purpose |
| --- | --- | --- |
| MAIN.BAS | none | Collects input and starts the report |
| REPORT.BAS | NAME$, SCORE% | Displays the saved values |

## Exercises

1. What does CHAIN do?
2. What is COMMON used for?
3. If ALL is specified, must COMMON be used to pass every variable?
4. What should the chained program repeat if it relies on a DEFINT or DEF FN declaration?
5. What happens to the DATA read position when CHAIN starts the next program?
6. What file form is required for a program being merged with CHAIN MERGE?
7. How is CHAIN different from GOSUB?

## Challenges

### Challenge A: Main and summary files

Create MAIN.BAS that sets a name and a total, declares both COMMON, then chains to SUMMARY.BAS. SUMMARY.BAS should declare the same variables and print them.

**Sample MAIN.BAS:**

    10 COMMON NAME$, TOTAL
    20 NAME$ = "PRACTICE"
    30 TOTAL = 25
    40 CHAIN "SUMMARY.BAS"

**Sample SUMMARY.BAS:**

    10 COMMON NAME$, TOTAL
    20 PRINT NAME$
    30 PRINT TOTAL
    40 END

Run them from the disposable course folder.

### Challenge B: Design a boundary

Split a made-up application into three program files. For each file, list its purpose and the COMMON variables it needs. Keep the interface small.

**Sample design:** MENU.BAS collects a user choice; DATA.BAS computes a result; REPORT.BAS prints NAME$ and RESULT. Each transition passes only the needed variables.

### Challenge C: Explain CHAIN MERGE risk

In a few sentences, explain why an ASCII overlay with conflicting line numbers can be dangerous.

**Sample answer:** Merged lines can replace existing program lines. If the line plan is not coordinated, the active program may change in unexpected ways. Back up files and test the overlay in a disposable copy.

## Answers

1. It transfers execution to another program file.
2. It lists selected variables that should pass to a chained program.
3. No. ALL passes the program's variables, so COMMON is not required for that purpose.
4. Repeat the needed DEF type declarations and user-defined function definitions.
5. CHAIN performs RESTORE, so DATA reading starts at the beginning.
6. An ASCII-saved program file.
7. GOSUB returns to the caller in the same program; CHAIN transfers to another program.

## Key points

- Use CHAIN to transfer control to another program file.
- Use matching COMMON declarations to pass selected variables.
- ALL passes every variable; explicit COMMON makes interfaces clearer.
- CHAIN MERGE requires ASCII and careful line-number planning.

## References

- [Microsoft GW-BASIC User's Guide and Reference](https://bitsavers.trailing-edge.com/pdf/microsoft/gw-basic/Microsoft_GW-BASIC_Users_Guide_and_Reference_1989.pdf) — see CHAIN, COMMON, and MERGE.
