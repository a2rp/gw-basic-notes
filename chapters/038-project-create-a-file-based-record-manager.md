# Chapter 038: Project — Create a File-Based Record Manager

## Project goal

Build a small contacts manager that appends a name and phone number to a sequential text file, then lists saved records. This project practices menus, subroutines, LINE INPUT, OPEN, PRINT #, LINE INPUT #, EOF, and CLOSE.

## Safety and setup

Run the project only in the disposable GW-BASIC practice folder. The initialization program below opens CONTACTS.TXT in output mode, which creates it or replaces its contents. Run it only once when you intentionally want an empty contacts file. Do not run it after adding records unless you are willing to erase them.

## Step 1: Initialize the file once

Save this separately as INIT.BAS:

    10 OPEN "O", #1, "CONTACTS.TXT"
    20 CLOSE #1
    30 PRINT "EMPTY CONTACTS FILE READY"
    40 END

Run INIT.BAS once in your disposable folder. It intentionally creates or clears the test file. After it is initialized, do not run INIT.BAS again unless you intentionally want to erase the records.

## Step 2: Build the manager

Save this as CONTACTS.BAS:

    10 PRINT
    20 PRINT "CONTACTS MANAGER"
    30 PRINT "1 ADD  2 LIST  3 QUIT"
    40 INPUT "CHOICE"; CHOICE
    50 IF CHOICE = 1 THEN GOSUB 100
    60 IF CHOICE = 2 THEN GOSUB 200
    70 IF CHOICE = 3 THEN END
    80 IF CHOICE < 1 OR CHOICE > 3 THEN PRINT "INVALID CHOICE"
    90 GOTO 10
    100 LINE INPUT "NAME"; NAME$
    110 LINE INPUT "PHONE"; PHONE$
    120 OPEN "A", #1, "CONTACTS.TXT"
    130 PRINT #1, NAME$ + " | " + PHONE$
    140 CLOSE #1
    150 PRINT "CONTACT SAVED"
    160 RETURN
    200 OPEN "I", #1, "CONTACTS.TXT"
    210 IF EOF(1) THEN 250
    220 LINE INPUT #1, RECORD$
    230 PRINT RECORD$
    240 GOTO 210
    250 CLOSE #1
    260 RETURN

Run CONTACTS.BAS. Choose 1 to add a contact, 2 to list saved contacts, and 3 to quit. The program stores each contact as one text line with a vertical bar between the name and phone number.

## How the program works

- The menu calls the add or list subroutine.
- LINE INPUT accepts a full line of text, including spaces and commas.
- OPEN in append mode adds a new record at the end of the file.
- PRINT # writes one contact line to the file.
- The list routine opens the file for input, checks EOF before reading, and closes it when finished.
- Each subroutine uses RETURN to continue at the menu.

The record manager does not search, edit, or delete entries. Those features need a more carefully designed data format and validation rules.

## Example session

One possible session:

    CHOICE? 1
    NAME? Ana Lee
    PHONE? 555-0101
    CONTACT SAVED

Choose 1 again to add another record, then choose 2. The list might display:

    Ana Lee | 555-0101
    Bo Kim | 555-0102

The file is ordinary text, so it can also be inspected from the emulator's DOS prompt. Do not edit it while the manager has it open.

## Test plan

1. Run INIT.BAS once and confirm it reports that the empty file is ready.
2. Run CONTACTS.BAS and list contacts before adding any.
3. Add a name and phone number containing spaces.
4. Add a second contact.
5. List again and confirm both entries appear in order.
6. Quit and run CONTACTS.BAS again; confirm the entries remain.
7. Do not rerun INIT.BAS unless you intend to clear the practice data.

## Exercises

1. Why should INIT.BAS be run only once?
2. Which OPEN mode adds data to the end of the file?
3. Why is LINE INPUT used for names and phone numbers?
4. What does EOF(1) prevent?
5. Why does each subroutine close the file before RETURN?
6. Does this project support editing or deleting a contact?

## Challenges

### Challenge A: Add a third field

Add an email address. Ask for it with LINE INPUT and save it on the same line after a second separator. Update the displayed format in your notes.

**Sample record:** Ana Lee | 555-0101 | ana@example.test

### Challenge B: Add a count

Count how many lines are listed and print the number at the end. Initialize the counter before reading and increment it once per record.

**Solution outline:** Set COUNT% = 0 before the read loop; after each LINE INPUT #, add one; after EOF, close the file and print COUNT%.

### Challenge C: Search for a name

Plan a search that reads every line and checks whether a name appears. Consider how the program should behave when no match is found. You may treat the whole record as text for this beginner extension.

## Answers

1. It opens the file in output mode, which replaces existing contents.
2. Append mode, written as A in the classic OPEN syntax.
3. It reads a complete text line, including spaces and commas.
4. It prevents reading beyond the end of the file.
5. Closing releases the file and file number so a later operation can open it safely.
6. No. It only appends and lists records.

## Key points

- Use a separate, clearly labeled initializer when an output-mode file must be created or cleared.
- Append mode preserves earlier records in compatible versions.
- Check EOF before reading and always close the file.
- Test persistence by exiting and running the manager again.

## References

- [Microsoft GW-BASIC User's Guide and Reference](https://bitsavers.trailing-edge.com/pdf/microsoft/gw-basic/Microsoft_GW-BASIC_Users_Guide_and_Reference_1989.pdf) — see OPEN, CLOSE, PRINT #, LINE INPUT #, EOF, and GOSUB/RETURN.
