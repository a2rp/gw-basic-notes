# Chapter 026: Printer, Serial, and Device Input/Output

## Goals

You will distinguish screen output from printer output, understand the purpose of LPRINT, and recognize how GW-BASIC opened a serial communications device.

## 1. Output can go to more than the screen

PRINT sends output to the display. LPRINT sends output to the line printer device, commonly LPT1 in a DOS-era system:

    10 LPRINT "GW-BASIC PRACTICE REPORT"
    20 LPRINT "TOTAL: 12.50"
    30 END

LPRINT USING formats values in a similar way to PRINT USING:

    10 LPRINT USING "TOTAL: ###.##"; 12.5
    20 END

LLIST sends a program listing to the printer in versions that support it. Printer output depends on the emulator, DOS configuration, and whether a printer or printer-capture feature is available. If no printer is configured, an LPRINT example may produce an error or no visible output.

Start with a harmless test page and confirm the destination before printing a large listing.

## 2. Serial ports carried data to other devices

Classic PCs used serial ports for devices such as terminals and modems. A serial connection needs both ends to agree on communication settings, including speed, parity, data bits, and stop bits. GW-BASIC used OPEN COM syntax to access a communications port.

A documented form is:

    OPEN "COM1:9600,N,8,1" AS #1 LEN=64

This requests COM1, 9600 bits per second, no parity, 8 data bits, 1 stop bit, and a 64-byte communications buffer. The receiving device must use compatible settings. The syntax and available port names depend on the interpreter, DOS environment, and hardware.

Do not run a communications example against real equipment unless you know what the device expects. A serial port can transmit commands to a connected device.

## 3. Use a communications file number

Once a COM port is open, GW-BASIC uses the assigned file number for I/O:

    10 OPEN "COM1:9600,N,8,1" AS #1 LEN=64
    20 PRINT #1, "HELLO"
    30 CLOSE #1
    40 END

PRINT #1 sends data to the open communications file, not to the screen or a disk file. This example only makes sense if a compatible receiver is connected and configured. In a learning-only emulator, the port may not exist or may require special configuration.

To read a fixed number of bytes, GW-BASIC provides INPUT$ with a file number, but communication is not the same as reading an ordinary line of text. Data may arrive in pieces, include control characters, or require a protocol. Consult the manual and device documentation before writing a communications program.

## 4. Device names are environment-specific

GW-BASIC and DOS use names such as LPT1 and COM1 to refer to devices. An emulator may map those names to a host printer, a capture file, a virtual port, or nothing at all. The same source code can therefore behave differently on two machines.

Use the emulator's documentation to learn how it handles devices. Keep a text-only alternative available so that you can continue learning program logic without physical equipment.

## 5. Separate program logic from device output

If a report should work with or without a printer, calculate the report values separately and choose the output destination deliberately. For example, first compute TOTAL, then print it to the screen with PRINT. Only use LPRINT when you explicitly want printer output.

Never assume LPRINT is a safe way to preview formatting. It sends output to the printer device.

## Exercises

1. Which statement sends output to the screen?
2. Which statement sends output to a line printer?
3. What kinds of settings must match between two serial devices?
4. In the COM example, what does the file number #1 identify?
5. Does PRINT #1 send output to the screen when #1 refers to an open COM port?
6. Why should device examples be checked against the emulator and hardware documentation?

## Challenges

### Challenge A: Prepare a printer test

Write a short LPRINT report with a title and two values. Before running it, identify the printer destination configured by your emulator. If no printer is configured, do not run it; rewrite the same report using PRINT.

**Screen-only sample:**

    10 PRINT "GW-BASIC REPORT"
    20 PRINT "TOTAL"; 12.5
    30 END

### Challenge B: Explain a serial configuration

Explain what the settings in COM1:9600,N,8,1 represent. Do not connect real equipment for this paper exercise.

**Answer:** Port COM1, speed 9600 bits per second, no parity, eight data bits, and one stop bit.

### Challenge C: Choose a destination

For each task, choose PRINT, LPRINT, or PRINT # for an open communications file:

1. Show a result on the display.
2. Print a report on a configured line printer.
3. Send text to an explicitly opened serial connection.

**Answers:** PRINT, LPRINT, and PRINT # respectively.

## Answers

1. PRINT.
2. LPRINT.
3. Speed, parity, data bits, and stop bits, along with any protocol-specific settings.
4. It identifies the communications file opened by the OPEN COM statement.
5. No. PRINT #1 sends data to the device associated with file number 1.
6. Device mapping, availability, and safe behavior vary by environment; output may affect physical equipment.

## Key points

- PRINT, LPRINT, and PRINT # use different destinations.
- LPRINT sends output to a printer device; LLIST can print the listing.
- Serial communication requires compatible settings at both ends.
- Check every device example before running it against a real port or printer.

## References

- [Microsoft GW-BASIC Interpreter User's Reference (1986)](https://www.bitsavers.org/pdf/microsoft/gw-basic/410130013-320-R01-0686_Microsoft_GW-BASIC_Interpreter_Users_Reference_1986.pdf) — see LPRINT, LPRINT USING, OPEN COM, INPUT$, and device file I/O.
