# Chapter 030: Sound, Music, and Keyboard Input

## Goals

You will play a simple tone, use the PLAY music macro language, read a key without waiting for a full line, and build a small interactive loop.

## 1. Make a tone with SOUND

SOUND plays a tone using a frequency and a duration:

    10 SOUND 440, 10
    20 END

The numbers control the pitch and duration in the legacy interpreter's units. The resulting sound depends on the speaker, emulator, and hardware configuration. If you hear nothing, check the emulator's audio settings before changing the program.

Do not assume the same frequency sounds equally loud on every system. This example is for learning only.

## 2. Play notes with PLAY

PLAY accepts a music string containing note names and music commands:

    10 PLAY "CDEFGAB"
    20 END

A slightly more explicit phrase sets note length and octave:

    10 PLAY "O4L4CDEFGAB"
    20 END

O selects the octave and L selects the default note length. GW-BASIC's PLAY language also includes commands for tempo, rests, articulation, and octave changes. Consult the PLAY reference before writing a long melody; a malformed music string can produce an error.

Audio support varies by emulator and sound hardware. Keep sound optional if the program should run in text-only environments.

## 3. Read a key with INKEY$

INKEY$ checks the keyboard immediately and returns a string:

    10 K$ = INKEY$
    20 PRINT K$
    30 END

If no key is waiting, INKEY$ returns an empty string. Because the check does not wait, a program often tests for the empty string first.

    10 PRINT "PRESS A KEY"
    20 K$ = INKEY$
    30 IF K$ = "" THEN 20
    40 PRINT "YOU PRESSED "; K$
    50 END

The loop checks repeatedly until a key is available. This is a busy loop, so do not leave it running forever without a clear way to stop.

## 4. Use a key to control a loop

A game can read a key and make a decision:

    10 PRINT "PRESS A OR Q TO QUIT"
    20 K$ = INKEY$
    30 IF K$ = "" THEN 20
    40 IF K$ = "A" THEN PRINT "ACTION"
    50 IF K$ <> "Q" THEN 20
    60 PRINT "GOODBYE"
    70 END

INKEY$ does not display the typed key automatically. The program chooses what message or action to perform. This simple example recognizes uppercase A and Q. Case-sensitive string comparisons mean lowercase input may need its own test.

Some extended keys are returned as a two-character string whose first character is a zero byte. Handle those keys according to the manual if your program needs arrow keys or function keys.

## 5. INKEY$ versus INPUT and INPUT$

Use INPUT when you want a person to enter a value or a complete response and press Enter. Use INKEY$ when you want to check one key while the program is running. INPUT$ reads a fixed number of characters and does not echo keyboard characters in the same way as normal INPUT. Choose the simplest input form that matches the task.

## 6. Keep an exit path

Every interactive loop should have a clear exit key or condition. Test it early. If the program gets stuck in a loop, use the emulator's documented break key to stop it; the exact key combination can vary.

Avoid making a key press control something risky, such as deleting a file or communicating with real equipment.

## Exercises

1. What two values does SOUND use?
2. What is PLAY used for?
3. What does INKEY$ return when no key is waiting?
4. Does INKEY$ wait for the user to type a full line?
5. Why does the example compare K$ with an empty string?
6. What may an extended key return?
7. Why should every keyboard loop have a quit path?

## Challenges

### Challenge A: Play a short scale

Use PLAY to play notes C through G. Then try changing the octave or note length in your compatible interpreter.

**Sample solution:**

    10 PLAY "O4L4CDEFG"
    20 END

### Challenge B: Press Q to stop

Write a loop that waits for keys. For any key other than Q, print a short acknowledgment and keep waiting. Press Q to exit.

**Sample solution:**

    10 PRINT "PRESS A KEY; Q QUITS"
    20 K$ = INKEY$
    30 IF K$ = "" THEN 20
    40 IF K$ = "Q" THEN 80
    50 PRINT "KEY RECEIVED"
    60 GOTO 20
    80 PRINT "DONE"
    90 END

### Challenge C: Keyboard-controlled score

Make a loop where pressing A adds one point, and Q ends the program. Print the score at the end. Use an integer variable and initialize it before the loop.

**Sample solution:**

    10 SCORE% = 0
    20 PRINT "A ADDS A POINT; Q QUITS"
    30 K$ = INKEY$
    40 IF K$ = "" THEN 30
    50 IF K$ = "Q" THEN 90
    60 IF K$ = "A" THEN SCORE% = SCORE% + 1
    70 GOTO 30
    90 PRINT "SCORE"; SCORE%
    100 END

## Answers

1. A frequency and a duration.
2. To play notes and music commands described by a music string.
3. An empty string.
4. No. It checks immediately and returns.
5. To detect that no key has arrived yet.
6. A two-character string with a leading zero byte followed by a scan code.
7. It gives the user a controlled way to finish the program.

## Key points

- SOUND makes a tone; PLAY interprets a music string.
- INKEY$ polls without waiting and returns an empty string when no key is ready.
- Use an explicit exit condition in keyboard loops.
- Sound and extended key support depend on hardware and emulator settings.

## References

- [Microsoft GW-BASIC User's Guide and Reference](https://bitsavers.trailing-edge.com/pdf/microsoft/gw-basic/Microsoft_GW-BASIC_Users_Guide_and_Reference_1989.pdf) — see INKEY$, INPUT$, PLAY, SOUND, and KEY.
