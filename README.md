<div align="center">

<img src="images/banner.svg" alt="Animated 7-segment clock rolling over from 11:59:59 to 12:00:00, above the timing diagram of its seconds counter" width="100%">

# Digital Clock Logic Design

**A 12-hour clock built from flip-flops and logic gates, plus an Arduino alarm clock on real hardware.**

[![CircuitVerse: run the circuit](https://img.shields.io/badge/CircuitVerse-Run_the_circuit-2f9e4f?style=for-the-badge)](https://circuitverse.org/users/314404/projects/dld-project-digital-clock-7c141b49-149c-4030-aa90-9b93980269f5)
[![Wokwi: simulate the Arduino](https://img.shields.io/badge/Wokwi-Simulate_the_Arduino-e0382b?style=for-the-badge)](https://wokwi.com/projects/431505393163214849)
[![Read the project report](https://img.shields.io/badge/PDF-Read_the_report-b06a00?style=for-the-badge)](Digital%20Clock%20Document%202.pdf)

[Logic circuit](#the-logic-circuit) · [Arduino alarm clock](#the-arduino-alarm-clock) · [Run it](#run-it) · [Testing](#testing) · [Limitations](#known-limitations) · [Team](#team)

</div>

The banner shows what the circuit does at the end of a 12-hour cycle. Lines A to D are the four output bits of the counter for the last digit. When the count goes from 9 back to 0, the yellow carry line rises and moves the next digit forward.

This repository holds two independent builds, made for CSC120 Digital Logic Design at Misr International University (MIU), Spring 2025:

| | Logic circuit | Arduino alarm clock |
| --- | --- | --- |
| **Built with** | J-K flip-flops and logic gates | Arduino Uno and a real-time clock module |
| **Where it runs** | CircuitVerse, in the browser | Real hardware |
| **Display** | Six 7-segment digits, 12-hour | 16x2 LCD, 24-hour time and date |
| **Main feature** | Every digit is counted by logic alone | Alarm set from a keypad |

## The logic circuit

![The full clock circuit in CircuitVerse, with hours at the top, then minutes, then seconds](images/circuit.png)

Each digit has its own counter and its own decoder. The digits form a chain, and each one clocks the next.

```mermaid
flowchart LR
    CLK([Clock]) --> S["<b>Seconds</b><br/>mod-10 → mod-6"]
    S -->|after 59| M["<b>Minutes</b><br/>mod-10 → mod-6"]
    M -->|after 59| H["<b>Hours</b><br/>mod-10 → mod-2"]
    H -->|at 12| D["D flip-flop"]
    D -->|reset on next pulse| H
```

### Building blocks

| Block | Made from | Used for |
| --- | --- | --- |
| Mod-10 counter | 4 J-K flip-flops, 3 AND | Ones digit of seconds, minutes and hours |
| Mod-6 counter | 3 J-K flip-flops, 2 AND | Tens digit of seconds and minutes |
| Mod-2 counter | 1 J-K flip-flop | Tens digit of hours |
| 7-segment decoder | 29 AND, 7 OR, 5 NOT | All six digits, with a lamp test input (`/LT`) |

The full clock uses **19 J-K flip-flops and 1 D flip-flop**. We worked out the J and K inputs by hand with state tables and Karnaugh maps, all shown in the [report](Digital%20Clock%20Document%202.pdf).

### Two details worth a look

**Carrying to the next digit.** A NAND gate watches for the last value of each digit: 9 for ones, 5 for tens. Its output stays low during that value and rises when the digit returns to 0. That rising edge is the clock pulse for the next counter.

**Showing 12 before the reset.** Resetting as soon as the hours reach 12 would wipe the 12 off the display immediately. Instead, a D flip-flop holds the reset until the next clock pulse, so 12:00:00 stays visible for a full second:

```text
11:59:58  →  11:59:59  →  12:00:00  →  00:00:01
```

## The Arduino alarm clock

<table>
  <tr>
    <td width="50%"><img src="images/arduino-hardware.jpeg" alt="Arduino Uno wired to a keypad, buzzer, clock module and LCD"></td>
    <td width="50%"><img src="images/arduino-lcd.jpeg" alt="LCD showing the time 20:49:55 and the date 24/05/2025"></td>
  </tr>
  <tr>
    <td align="center">The full build</td>
    <td align="center">Time and date on the LCD</td>
  </tr>
</table>

A DS3231 module keeps the time, the LCD shows it, and the buzzer beeps at the alarm time until you press `B`.

```mermaid
stateDiagram-v2
    direction LR
    [*] --> Clock
    Clock --> Setting: press A
    Setting --> Clock: confirm
    Clock --> Ringing: alarm time reached
    Ringing --> Clock: press B
```

### Keypad

| Key | Action |
| :---: | --- |
| `A` | Start setting the alarm |
| `0`-`9` | Enter the time as HHMM, for example `0730` |
| `C` | Delete the last digit |
| `#` | Confirm the alarm |
| `B` | Stop the alarm while it is ringing |

### Wiring

| Part | Arduino Uno pins |
| --- | --- |
| LCD 16x2 (I2C, address `0x27`) | SDA to A4, SCL to A5 |
| DS3231 real-time clock (I2C) | SDA to A4, SCL to A5 |
| Buzzer | Pin 10 and GND |
| Keypad rows 1-4 | Pins 9, 8, 7, 6 |
| Keypad columns 1-4 | Pins 5, 4, 3, 2 |

The LCD and the clock module also need 5V and GND.

## Run it

### Logic circuit

Open the [CircuitVerse project](https://circuitverse.org/users/314404/projects/dld-project-digital-clock-7c141b49-149c-4030-aa90-9b93980269f5) and launch the simulator. There is nothing to install.

To use the copy in this repository, open the [CircuitVerse simulator](https://circuitverse.org/simulator), import `DLD Project (Digital Clock).cv` from the project menu, and select the **Digital Clock** tab.

### Arduino on a real board

1. Wire the parts using the table above.
2. Open [`digital_clock/digital_clock.ino`](digital_clock/digital_clock.ino) in the Arduino IDE.
3. Install `LiquidCrystal_I2C`, `RTClib` and `Keypad` from the Library Manager.
4. Select **Arduino Uno** and your port, then upload.

### Arduino in the browser

Open the [Wokwi project](https://wokwi.com/projects/431505393163214849), which is already wired, and start the simulation.

> [!NOTE]
> The Wokwi project runs an earlier version of the sketch. Its alarm buzzes for 10 seconds and cannot be stopped with `B`, and it uses a DS1307 clock module instead of the DS3231.

## Testing

**Logic circuit.** We checked the circuit file once with a separate gate-level script, which is not in this repository. It ran for more than 43,200 clock pulses, a full 12-hour cycle. The display counted correctly from 00:00:00 to 11:59:59, showed 12:00:00 for one second, continued at 00:00:01, and repeated. This was not a run inside CircuitVerse itself.

**Arduino.** The clock was built on real hardware, and the photos show it displaying the time and date. There is no written test record for the alarm or keypad.

There are no automated tests, and the steps in [Run it](#run-it) have not been checked from a clean setup.

## Known limitations

<details>
<summary><b>Logic circuit</b></summary>

- There are no controls to set the time. It starts at 00:00:00.
- Noon and midnight show as 12:00:00 for one second, then as 00. There is no AM/PM indicator.

</details>

<details>
<summary><b>Arduino alarm clock</b></summary>

- The alarm rings only once. Set it again to ring another time.
- The alarm time is not validated, so a value such as 9999 is accepted.
- The alarm is not saved. After a restart it goes back to 04:30.
- The clock can only be set in code, and that line is commented out and needs correcting (`__DATE__` and `__TIME__`).
- The alarm is checked only at second 0 of the minute, so one of the sketch's delays can make it miss.

</details>

## Project structure

```text
├── DLD Project (Digital Clock).cv   CircuitVerse circuit
├── Digital Clock Document 2.pdf     Report: circuits, state tables, Karnaugh maps
├── digital_clock/
│   └── digital_clock.ino            Arduino sketch
└── images/                          Banner, circuit screenshot, hardware photos
```

## Team

We worked on every part of this project together.

**Mina Samaan** (repository owner) · **Mahmoud Sayed** · **Omar Mohamed Abass** · **Temothy Nader** · **Mina Michel**
