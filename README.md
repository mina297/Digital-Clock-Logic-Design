# Digital Clock

A 12-hour digital clock built from logic gates and flip-flops in CircuitVerse, with a separate Arduino alarm clock.

**Try it online**

- [Logic circuit on CircuitVerse](https://circuitverse.org/users/314404/projects/dld-project-digital-clock-7c141b49-149c-4030-aa90-9b93980269f5)
- [Arduino alarm clock on Wokwi](https://wokwi.com/projects/431505393163214849) (earlier version of the sketch)

## Overview

This is a team project for CSC120 Digital Logic Design at Misr International University (MIU), Spring 2025.

It has two independent parts:

1. **Logic circuit (main part).** A clock that counts hours, minutes and seconds with J-K flip-flops and logic gates, and shows the time on six 7-segment displays. It does not use a microcontroller.
2. **Arduino alarm clock.** A hardware build with a sketch that reads the time from a real-time clock module, shows it on an LCD, and sounds a buzzer at an alarm time set on a keypad.

The two parts are not connected to each other.

**Logic circuit in CircuitVerse**

![Full digital clock circuit in CircuitVerse](images/circuit.png)

**Arduino alarm clock**

<img src="images/arduino-hardware.jpeg" alt="Arduino Uno wired to a keypad, buzzer, clock module and LCD" width="400"> <img src="images/arduino-lcd.jpeg" alt="LCD showing the time and date" width="400">

## Features

**Logic circuit**

- Shows the time as HH:MM:SS on six 7-segment displays
- Uses reusable subcircuits: mod-10, mod-6 and mod-2 counters, and a 7-segment decoder
- The decoder is made only of AND, OR and NOT gates, and has a lamp test input (`/LT`)
- Returns to 00 automatically after 12:00:00

**Arduino alarm clock**

- Shows the time (24-hour) and date on a 16x2 LCD
- Sets the alarm from a 4x4 keypad
- Beeps repeatedly until the alarm is stopped from the keypad

| Key | Action |
| --- | --- |
| `A` | Start setting the alarm |
| `0`-`9` | Enter the time as HHMM |
| `C` | Delete the last digit |
| `#` | Confirm the alarm |
| `B` | Stop the alarm while it is ringing |

## Tech stack

- **Circuit:** CircuitVerse
- **Sketch:** Arduino C++ with the `Wire`, `LiquidCrystal_I2C`, `RTClib` and `Keypad` libraries
- **Hardware:** Arduino Uno, DS3231 real-time clock, 16x2 I2C LCD, 4x4 keypad, buzzer
- **Arduino simulation:** Wokwi

## How it works

### Logic circuit

```text
Clock -> Seconds (mod-10, mod-6) -> Minutes (mod-10, mod-6) -> Hours (mod-10, mod-2)
              |                          |                          |
              +------------ 7-segment decoder for each digit -------+
```

- **Counters.** Each digit has its own counter. The J and K inputs were worked out by hand with state tables and Karnaugh maps, which are in the project report.
- **Carry between digits.** A NAND gate detects the last value of a digit (9, or 5 for the tens of seconds and minutes). When the digit returns to 0, the NAND output rises and clocks the next counter.
- **Hours reset.** An AND gate with three inverted inputs detects 12. A D flip-flop holds that signal until the next clock pulse, then resets the hour counters. This keeps 12:00:00 on the display for one second.
- **Flip-flops.** The full clock uses 19 J-K flip-flops and 1 D flip-flop. These are CircuitVerse's built-in elements.

### Arduino alarm clock

The main loop reads the keypad, updates the LCD about once a second, and compares the current time with the alarm time. When they match, it beeps until `B` is pressed.

| Part | Connection |
| --- | --- |
| LCD 16x2 (I2C, address `0x27`) | SDA to A4, SCL to A5 |
| DS3231 real-time clock (I2C) | SDA to A4, SCL to A5 |
| Buzzer | Pin 10 |
| Keypad rows 1-4 | Pins 9, 8, 7, 6 |
| Keypad columns 1-4 | Pins 5, 4, 3, 2 |

The LCD and clock module also need 5V and GND. The buzzer's other pin goes to GND.

## Project structure

```text
DLD Project (Digital Clock).cv   CircuitVerse circuit
Digital Clock Document 2.pdf     Project report: circuit images, state tables, Karnaugh maps
digital_clock/                   Arduino sketch
images/                          Circuit screenshot and hardware photos
```

## Setup and run

The logic circuit runs in a browser. The Arduino clock runs on a real board, or in a browser with Wokwi.

### Logic circuit (steps not tested)

Open the [project on CircuitVerse](https://circuitverse.org/users/314404/projects/dld-project-digital-clock-7c141b49-149c-4030-aa90-9b93980269f5) and launch the simulator.

To use the file from this repository instead:

1. Open the CircuitVerse simulator:

   ```powershell
   Start-Process "https://circuitverse.org/simulator"
   ```

2. Import `DLD Project (Digital Clock).cv` from the project menu.
3. Open the **Digital Clock** tab. The clock is saved as enabled, so it should start counting.

### Arduino alarm clock (steps not tested)

**On a real board**

1. Wire the parts as shown in the table above.
2. Open the sketch in the Arduino IDE:

   ```powershell
   Start-Process "digital_clock\digital_clock.ino"
   ```

3. Install the `LiquidCrystal_I2C`, `RTClib` and `Keypad` libraries from the Library Manager.
4. Select **Arduino Uno** and the correct port, then upload.

**In Wokwi**

1. Open the Wokwi project, which already has the parts and wiring:

   ```powershell
   Start-Process "https://wokwi.com/projects/431505393163214849"
   ```

2. Start the simulation.

The Wokwi project is an earlier version of the sketch. Its alarm buzzes for 10 seconds and cannot be stopped with `B`, and it uses a DS1307 clock module in place of the DS3231.

## Tests

The project has no automated tests.

The circuit file was checked once with a separate gate-level script, which is not included here. It ran for more than 43,200 clock pulses, a full 12-hour cycle. The display counted correctly from 00:00:00 to 11:59:59, showed 12:00:00 for one second, continued at 00:00:01, and then repeated. This was not a run inside CircuitVerse itself.

The Arduino clock was built on real hardware, and the photos above show it displaying the time and date. There is no written test record for the alarm or keypad.

## Limitations

**Logic circuit**

- There are no controls to set the time. It starts at 00:00:00.
- Midnight and noon show as 12:00:00 for one second, then as 00. There is no AM/PM indicator.

**Arduino alarm clock**

- The alarm rings only once. It must be set again to ring another time.
- The alarm time is not checked, so an invalid value such as 9999 is accepted.
- The alarm is not saved. After a restart it goes back to 04:30.
- The clock can only be set in code, and that line is commented out and needs correcting (`__DATE__` and `__TIME__`).
- The alarm is only checked at second 0 of the minute, so it can be missed during one of the sketch's delays.

## Team

- Mahmoud Sayed
- Omar Mohamed Abass
- Temothy Nader
- Mina Samaan (owner of this repository)
- Mina Michel

We worked on all parts of the project together as a team.
