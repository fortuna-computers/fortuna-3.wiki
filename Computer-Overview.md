# Overview

The computer contains:

 - A Z80 microprocessor running at 6 Mhz.
 - 512 kB of RAM (divided in banks of 64 kB)
 - A main control unit (ATMEGA 2560) that provides:
   - ROM startup code
   - Serial interface (UART)
   - Interface to a real time clock (DS1602)
   - Interface to a SD Card + FAT support
   - Interface to 3 generic SPI interfaces
   - Memory operations (such as bank switching and memcpy)
   - Floating point and advanced integer operations, other math functions
   - String utilities, formatting
   - Access to EEPROM memory
   - Timers
   - A monitor program for managing memory and interfaces
 - A Raspberry PI W Zero that provides:
   - Video output (text, 2d output with sprites, 3d support)
   - Audio output
   - Wi-Fi and TCP/IP stack, plus support for common protocols

# Panel

The back panel contains three buttons:

- **RESET**: resets the computer.
- **MONITOR**: enters the monitors, that allows reading/writing to RAM and SDCard, and interacting with the RTC and LCD.
- **USR**: custom user button, causes a Z80 interrupt. Each application can use it for its own pourpose.