# GW-BASIC Notes

A beginner-friendly, hands-on course for learning GW-BASIC programming. The 40 chapters move from the interpreter and first commands to arrays, files, graphics, sound, debugging, and complete projects.

Each chapter explains concepts in plain language and includes runnable examples, practice exercises, challenges, and answers. The course is designed for learning and experimentation; GW-BASIC is a historical language, so use a compatible emulator or environment and keep your work backed up.

## Who this course is for

These notes are for curious beginners, retro-computing learners, and programmers who want to understand classic BASIC. No programming background is required. Basic keyboard and file-management skills are useful. You can study the chapters in order; later projects reuse earlier ideas.

## How to study

1. Read the chapter explanation before typing the program.
2. Enter each example yourself instead of only copying it. Run it and compare the result with the explanation.
3. Change one value or condition at a time and observe what changes.
4. Attempt the exercises before looking at their answers.
5. Save versions of larger programs before making risky changes. File examples may create, overwrite, or append files, as explained in the relevant chapter.
6. Emulator behavior can differ from original hardware. Check the compatibility notes when a command behaves differently.

## Course contents

### Foundations

1. [Understand GW-BASIC and its history](chapters/001-understand-gw-basic-and-its-history.md)
2. [Choose a safe learning environment](chapters/002-choose-a-safe-learning-environment.md)
3. [Start the interpreter and save programs](chapters/003-start-the-interpreter-and-save-programs.md)
4. [Interactive mode and program mode](chapters/004-interactive-mode-and-program-mode.md)
5. [Program lines, numbers, and comments](chapters/005-program-lines-numbers-and-comments.md)
6. [Display output with PRINT](chapters/006-display-output-with-print.md)
7. [Read user input](chapters/007-read-user-input.md)
8. [Numbers, literals, and constants](chapters/008-numbers-literals-and-constants.md)
9. [Variables, types, and naming](chapters/009-variables-types-and-naming.md)
10. [Assign values and swap variables](chapters/010-assign-values-and-swap-variables.md)
11. [Arithmetic, relational, and logical operators](chapters/011-arithmetic-relational-and-logical-operators.md)
12. [Expressions and operator precedence](chapters/012-expressions-and-operator-precedence.md)

### Program flow and data

13. [Make decisions with IF, THEN, and ELSE](chapters/013-make-decisions-with-if-then-else.md)
14. [Repeat work with FOR and NEXT](chapters/014-repeat-work-with-for-next.md)
15. [WHILE, WEND, and loop design](chapters/015-while-wend-loops-and-loop-design.md)
16. [Branching with GOTO and ON GOTO](chapters/016-branching-with-goto-and-on-goto.md)
17. [Arrays and dimensioning](chapters/017-arrays-and-dimensioning.md)
18. [String data and string functions](chapters/018-string-data-and-string-functions.md)
19. [Numeric functions and random numbers](chapters/019-numeric-functions-and-random-numbers.md)
20. [Define functions with DEF FN](chapters/020-define-functions-with-def-fn.md)
21. [Store and read data with DATA, READ, and RESTORE](chapters/021-store-and-read-data-with-data-read-restore.md)
22. [Reuse code with GOSUB and RETURN](chapters/022-reuse-code-with-gosub-and-return.md)
23. [Detect and handle errors](chapters/023-detect-and-handle-errors.md)

### Files, devices, and graphics

24. [Sequential files and text data](chapters/024-sequential-files-and-text-data.md)
25. [Random-access files and records](chapters/025-random-access-files-and-records.md)
26. [Printer, serial, and device input/output](chapters/026-printer-serial-and-device-input-output.md)
27. [Graphics modes, colors, and coordinates](chapters/027-graphics-modes-colors-and-coordinates.md)
28. [Draw shapes and scenes](chapters/028-draw-shapes-and-scenes.md)
29. [Animate graphics and build simple games](chapters/029-animate-graphics-and-build-simple-games.md)
30. [Sound, music, and keyboard input](chapters/030-sound-music-and-keyboard-input.md)

### Maintenance and projects

31. [System commands, memory, and machine limits](chapters/031-system-commands-memory-and-machine-limits.md)
32. [Split programs and manage shared data](chapters/032-split-programs-and-manage-shared-data.md)
33. [Edit, LIST, RENUM, and debug programs](chapters/033-edit-list-renumber-and-debug-programs.md)
34. [Reliability, performance, and numeric accuracy](chapters/034-reliability-performance-and-numeric-accuracy.md)
35. [Portability, version differences, and safe practice](chapters/035-portability-version-differences-and-safe-practice.md)
36. [Project: build a menu-driven calculator](chapters/036-project-build-a-menu-driven-calculator.md)
37. [Project: create a text adventure](chapters/037-project-create-a-text-adventure.md)
38. [Project: create a file-based record manager](chapters/038-project-create-a-file-based-record-manager.md)
39. [Project: build a graphics game](chapters/039-project-build-a-graphics-game.md)
40. [Capstone: plan, test, and document a complete program](chapters/040-capstone-plan-test-and-document-a-complete-program.md)

## Requirements and compatibility

The examples target GW-BASIC syntax. You need a GW-BASIC-compatible interpreter or emulator to run them. The original environment depended on DOS-era hardware and devices; graphics, sound, printer, serial-port, and file commands may behave differently in modern emulators. Chapters call out relevant limitations and safer alternatives where practical. Do not run unfamiliar file or system commands on important data; experiment in a dedicated folder with backups.

## Reference

The course uses the historical GW-BASIC language documentation as a reference. See the [Microsoft GW-BASIC User's Guide and Reference (1989)](https://bitsavers.trailing-edge.com/pdf/microsoft/gw-basic/Microsoft_GW-BASIC_Users_Guide_and_Reference_1989.pdf) and the [Microsoft GW-BASIC source repository](https://github.com/microsoft/GW-BASIC). The manual describes the original product; your emulator may implement only part of that behavior.

## License

These notes are released under the MIT License. See [LICENSE](LICENSE). The license for these notes does not change the license or ownership of third-party tools, emulators, or referenced documentation.
