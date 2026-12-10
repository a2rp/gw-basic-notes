# Chapter 037: Project — Create a Text Adventure

## Project goal

Create a tiny text adventure with three locations: a hall, a library, and a locked vault. The player must collect a key before entering the vault.

This project practices variables, INPUT, IF, GOTO, and clear game state. It uses no graphics or sound, so it can run in a text-only interpreter.

## Plan

Two variables remember the current state:

- ROOM% is 1 for the hall, 2 for the library, and 3 for the vault.
- KEY% is 0 before the key is found and 1 after it is found.

The program prints the room that matches ROOM%, asks for a choice, updates the state, and returns to the room-selection section. The vault checks KEY% before allowing the player to win.

## Full solution

Save as ADVENTURE.BAS:

    10 KEY% = 0
    20 ROOM% = 1
    30 IF ROOM% = 1 THEN 100
    40 IF ROOM% = 2 THEN 200
    50 IF ROOM% = 3 THEN 300
    60 END
    100 PRINT
    110 PRINT "YOU ARE IN THE HALL."
    120 PRINT "1 LIBRARY  2 VAULT  3 QUIT"
    130 INPUT "CHOICE"; C
    140 IF C = 1 THEN 160
    150 IF C = 2 THEN 170
    155 IF C = 3 THEN END
    156 PRINT "CHOOSE 1, 2, OR 3"
    157 GOTO 100
    160 ROOM% = 2
    165 GOTO 30
    170 ROOM% = 3
    175 GOTO 30
    200 PRINT
    210 PRINT "YOU ARE IN THE LIBRARY."
    220 PRINT "1 TAKE THE KEY  2 RETURN TO HALL"
    230 INPUT "CHOICE"; C
    240 IF C = 1 THEN 260
    250 IF C = 2 THEN 280
    255 PRINT "CHOOSE 1 OR 2"
    256 GOTO 200
    260 KEY% = 1
    270 PRINT "YOU TAKE THE KEY."
    275 ROOM% = 1
    276 GOTO 30
    280 ROOM% = 1
    290 GOTO 30
    300 PRINT
    310 IF KEY% = 1 THEN 350
    320 PRINT "THE VAULT IS LOCKED."
    330 ROOM% = 1
    340 GOTO 30
    350 PRINT "THE KEY OPENS THE VAULT!"
    360 PRINT "YOU FOUND THE TREASURE. YOU WIN!"
    370 END

Run the program and explore each choice. Enter the library, take the key, return to the hall, and enter the vault. Then restart and try the vault before collecting the key.

## How the solution works

- Lines 10 and 20 initialize the game state.
- Lines 30–50 branch to the room that matches ROOM%.
- Lines 100–175 display the hall and change rooms.
- Lines 200–290 display the library and set KEY% when the player takes it.
- Lines 300–370 check the key and end with either a locked message or a win.
- Invalid choices print a message and return to the same room.

The game uses line-number branches rather than subroutines because a room transition changes the game state and does not need to return to the old room's exact statement.

## Test plan

| Path | Expected result |
| --- | --- |
| Hall → Vault before taking key | Locked message, return to hall |
| Hall → Library → Return | Hall appears again |
| Hall → Library → Take key → Hall → Vault | Win message |
| Enter invalid choice in hall | Hall menu appears again |
| Enter invalid choice in library | Library menu appears again |
| Choose 3 in hall | Program ends |

Test each path. If an invalid answer leads to the wrong room, inspect the branch target and ROOM% assignment.

## Exercises

1. What does ROOM% represent?
2. What values can KEY% hold in this game?
3. Why does the vault check KEY%?
4. Which line returns control to the room-selection logic?
5. What happens when the user enters an invalid hall choice?
6. Why does entering the vault before collecting the key not end the game?

## Challenges

### Challenge A: Add a garden

Add a fourth room called the garden. Give the player a choice to visit it from the hall and return to the hall from the garden.

**Solution outline:** Give the garden a new ROOM% value, add a room-selection IF branch, add a hall menu choice and destination, then write a garden section that returns ROOM% to 1.

### Challenge B: Add a second item

Add a lamp that the player can collect in the library. Require both the key and the lamp to enter the vault. Use a second state variable, such as LAMP%.

**Sample rule:** The vault opens only if KEY% = 1 AND LAMP% = 1.

### Challenge C: Improve the story

Replace the room descriptions with your own short story. Keep the same state transitions and test plan.

## Answers

1. The current room: 1 hall, 2 library, or 3 vault.
2. 0 means no key; 1 means the player has the key.
3. To decide whether entry is allowed.
4. The room sections use GOTO 30 after changing the room state.
5. The program displays a message and shows the hall menu again.
6. It displays the locked message and sends the player back to the hall.

## Key points

- State variables remember what the player has done.
- Room numbers select which part of the story runs.
- Choices change state and branch to the next room.
- Test both successful and unsuccessful paths.

## References

- [Microsoft GW-BASIC User's Guide and Reference](https://bitsavers.trailing-edge.com/pdf/microsoft/gw-basic/Microsoft_GW-BASIC_Users_Guide_and_Reference_1989.pdf) — see IF, INPUT, GOTO, and integer variables.
