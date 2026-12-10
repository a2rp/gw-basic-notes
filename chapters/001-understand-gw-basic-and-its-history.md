# Chapter 001: Understand GW-BASIC and Its History

## What you will learn

By the end of this chapter, you will be able to:

- Explain what GW-BASIC is and what an interpreter does.
- Recognize that GW-BASIC is one particular dialect of BASIC.
- Read a tiny numbered program and describe what it does.
- Set sensible expectations for learning a historical language today.

## 1. What is BASIC?

BASIC is a family of programming languages whose name stands for **Beginner's All-purpose Symbolic Instruction Code**. It was designed to make programming approachable to students. Over time, many computer makers and software companies created their own BASIC dialects. A dialect is a version of a language with its own exact commands, rules, and capabilities.

GW-BASIC is Microsoft's DOS-era BASIC interpreter for IBM PC-compatible computers. It became familiar because many people could start it and type commands without first using a separate editor and compiler. The language is approachable, but it still teaches real programming ideas: storing values, making decisions, repeating work, organizing a program, and handling input and output.

The letters in a language name do not guarantee compatibility. A program written for GW-BASIC may need changes to run in another BASIC, such as QBASIC, QuickBASIC, Commodore BASIC, or modern Visual Basic. Their shared family name means they have historical relationships, not identical syntax.

## 2. What does an interpreter do?

An interpreter reads instructions and carries them out. When you enter a command in GW-BASIC's direct mode, the interpreter can execute it immediately. When you type numbered program lines, GW-BASIC stores those lines as a program. You can then ask it to run the stored program.

For example, a direct command might be:

    PRINT 2 + 3

The interpreter evaluates the expression and displays:

    5

Spacing and the leading blank on positive numbers are conventions of classic Microsoft BASIC output. Do not assume that every modern emulator renders every character identically.

A small stored program can look like this:

    10 PRINT "HELLO FROM GW-BASIC"
    20 END

The first number identifies a program line. PRINT displays text. END says that this program has reached its end. When the program is run, its visible result is:

    HELLO FROM GW-BASIC

The numbers are not quantities being added here; they are labels used to identify and order program lines. Later chapters explain how to create, save, edit, and run programs.

## 3. Read a program as instructions

Read this example from top to bottom:

    10 REM A tiny introduction
    20 PRINT "WELCOME"
    30 PRINT "GW-BASIC follows instructions in order."
    40 END

- 10, 20, 30, and 40 are line numbers.
- REM starts a remark for a human reader. The interpreter does not display the remark as program output.
- Each PRINT statement displays one line of text.
- END stops the program.

The program's output is:

    WELCOME
    GW-BASIC follows instructions in order.

In classic line-numbered BASIC, the numbers also make it possible to insert a new line between existing lines. For instance, line 15 can be inserted between lines 10 and 20. This is one reason old program listings often count by tens. You will learn the editing commands separately.

## 4. The language is historical; the ideas are still useful

GW-BASIC is useful for learning programming fundamentals and understanding older software. The ideas in a short GW-BASIC program transfer to other languages:

| GW-BASIC idea | Similar idea in other languages |
| --- | --- |
| Store a value in a variable | Variable assignment |
| IF ... THEN | Conditional branch |
| FOR ... NEXT | Count-controlled loop |
| Array | Indexed collection |
| GOSUB ... RETURN | Call a reusable routine |
| OPEN, PRINT #, INPUT # | File input and output |

The exact spelling and behavior can differ. For example, modern languages commonly use braces or indentation to mark blocks, while classic GW-BASIC programs identify lines with line numbers and use statements such as FOR and NEXT.

## 5. What GW-BASIC is not

GW-BASIC is not the same thing as every language called BASIC. A code sample copied from a modern Visual Basic tutorial may use features that GW-BASIC does not have. Likewise, a GW-BASIC command may have no direct one-word equivalent in another dialect.

GW-BASIC also comes from an era when programs could interact directly with files, devices, and memory. Such examples require care. For learning, use an isolated emulator or disposable working folder, and do not run unfamiliar examples against important files or real hardware.

## 6. First reading exercise

Without running the code, predict what it displays:

    10 PRINT "FIRST"
    20 PRINT "SECOND"
    30 END

Now predict this one:

    10 PRINT "A"
    20 REM PRINT "B"
    30 PRINT "C"
    40 END

The PRINT in line 20 is part of a remark, so it is not executed as a PRINT statement.

## Exercises

Try each question before checking the answers below.

1. In your own words, what does an interpreter do?
2. What is a dialect?
3. In the first numbered example, which parts identify lines and which parts display text?
4. Will every program written for a different BASIC dialect work unchanged in GW-BASIC? Explain.
5. Predict the output of this program:

       10 PRINT "RED"
       20 PRINT "BLUE"
       30 END

6. Is 10 in 10 PRINT "HELLO" the number of times the message is printed?

## Challenges

### Challenge A: Annotate a listing

Add a REM line to the example below describing what the program does. Do not change its output.

    10 PRINT "GOOD MORNING"
    20 PRINT "READY TO LEARN?"
    30 END

**One possible answer:**

    5 REM Display a two-line greeting
    10 PRINT "GOOD MORNING"
    20 PRINT "READY TO LEARN?"
    30 END

### Challenge B: Trace the order

Write down the output of the program before looking at the answer.

    10 PRINT "START"
    20 PRINT "MIDDLE"
    30 PRINT "FINISH"
    40 END

**Answer:** START, then MIDDLE, then FINISH, each on its own output line.

### Challenge C: Explain the terminology

Complete this sentence in your own words: “GW-BASIC is a ______ that understands a particular ______ of the BASIC language.”

**Answer:** “GW-BASIC is an interpreter that understands a particular dialect of the BASIC language.”

## Exercise answers

1. An interpreter reads instructions and performs the requested operations.
2. A dialect is a particular version of a language, with its own exact syntax and behavior.
3. 10, 20, and 30 identify program lines. PRINT tells GW-BASIC to display the quoted text.
4. No. BASIC dialects differ, so a program may require changes.
5. It displays RED and then BLUE, one per line.
6. No. 10 identifies the program line. It is not a repetition count.

## Key points

- BASIC is a family; GW-BASIC is one specific dialect and interpreter.
- A direct command can run immediately; numbered lines form a stored program.
- Program lines are followed in line-number order unless control-flow statements change that order.
- Historical syntax differs from modern BASIC-family languages.

## References

- [Microsoft GW-BASIC source repository](https://github.com/microsoft/GW-BASIC) — Microsoft's historical source release. It describes the source as an interpreter snapshot from 1983; it is useful for historical context, not as a complete guide to every later GW-BASIC release.
- [Microsoft GW-BASIC User's Guide and Reference (1989 scan)](https://bitsavers.trailing-edge.com/pdf/microsoft/gw-basic/Microsoft_GW-BASIC_Users_Guide_and_Reference_1989.pdf) — contemporary primary documentation for the DOS-era interpreter.
