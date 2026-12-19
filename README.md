# Morse Code Interpreter

![Platform: Arduino](https://img.shields.io/badge/platform-Arduino-00979D)
![Language: C++](https://img.shields.io/badge/language-C%2B%2B-00599C)
![License: Apache 2.0](https://img.shields.io/badge/license-Apache%202.0-blue)

An Arduino project that turns Morse code into readable text. Key in dots and dashes with a single push button and the decoded letters appear on a 16x2 LCD, while two LEDs show whether the current press counts as a dot or a dash.

<p align="center">
  <img src="Imgs/result_preview.gif" width="500" alt="Morse Code Interpreter running on an Arduino Uno: the LCD shows Listening morse while a finger taps the push button">
</p>

## Features

- **Single-button input**: a short press is a dot, a long press is a dash.
- **Live feedback**: the green LED lights while a press still counts as a dot, the red LED takes over once it has become a dash.
- **Automatic letter separation**: a pause of one second ends the current letter, which is decoded and printed.
- **37 supported characters**: the letters `a` to `z`, the digits `0` to `9` and the full stop `.`.
- **LCD output**: the first line shows `Listening morse`, the second line shows the decoded text and starts over once its 16 columns are full.
- **Adjustable timings**: the dot/dash threshold and the letter pause are two constants in `Time.h`.

## How it works

The sketch polls the button on every iteration of `loop()` and reacts to four states: newly pressed, held, newly released and idle (`ButtonState.cpp`).

| State | What happens |
| --- | --- |
| Newly pressed | Green LED on, timer restarted |
| Held | Green LED while the press is shorter than 500 ms, red LED from 500 ms on |
| Newly released | The press is stored as a dot (under 500 ms) or a dash (500 ms or more), LEDs off, timer restarted |
| Idle for 1000 ms | The stored signals are looked up in the Morse table, the matching character is printed on the LCD, and the signals are cleared |

A sequence that matches no character in the table is discarded without printing anything. Timings are measured with `millis()`, so the program never blocks.

| Constant | File | Default | Meaning |
| --- | --- | --- | --- |
| `LONGPRESS_DELAY` | `Time.h` | `500` ms | Minimum press length for a dash |
| `NOPRESS_DELAY` | `Time.h` | `1000` ms | Pause that ends a letter |

## Hardware

<p align="center">
  <img src="Imgs/hardware_preview.png" width="450" alt="Breadboard circuit plan: Arduino Uno wired to a push button, a green LED, a red LED, a potentiometer and a 16x2 LCD">
</p>

### Bill of materials

| Qty | Component | Role |
| --- | --- | --- |
| 1 | Arduino Uno (or a compatible board) | Runs the sketch |
| 1 | 16x2 character LCD, HD44780 compatible | Displays the decoded text |
| 1 | Push button | Morse key |
| 1 | Green LED | Dot indicator |
| 1 | Red LED | Dash indicator |
| 1 | Potentiometer | LCD contrast |
| 4 | Resistors | Button pull-up, one per LED, LCD backlight |
| 1 | Breadboard and jumper wires | Connections |

The repository does not specify resistor or potentiometer values; pick them for your LEDs and LCD module.

### Wiring

Pin numbers come from the `pinIndex` enum in `Lcd.h`.

| Arduino pin | Connected to |
| --- | --- |
| D2 | Push button. The sketch reads the pin as `INPUT` and treats `LOW` as pressed, so the button connects the pin to GND and a resistor pulls it up to 5V. |
| D3 | Green LED, through a resistor, to GND |
| D4 | Red LED, through a resistor, to GND |
| D8 | LCD RS |
| D9 | LCD E (enable) |
| D10 | LCD D4 |
| D11 | LCD D5 |
| D12 | LCD D6 |
| D13 | LCD D7 |

The LCD is driven in 4-bit mode. Its power, ground, contrast (potentiometer) and backlight connections are shown in the circuit plan above.

## Software requirements

- [Arduino IDE](https://www.arduino.cc/en/software)
- The `LiquidCrystal` library, which is bundled with the Arduino IDE

## Build and upload

1. Clone the repository into a folder named after the sketch. The Arduino IDE requires the folder name to match the `.ino` file:

   ```bash
   git clone https://github.com/kortescode/Morse-Code-Interpreter.git MorseCodeInterpreter
   ```

2. Open `MorseCodeInterpreter/MorseCodeInterpreter.ino` in the Arduino IDE. The `.cpp` and `.h` files open as tabs of the same sketch.
3. Select your board (for example **Arduino Uno**) and its port in the **Tools** menu.
4. Click **Upload**.

## Usage

1. Power the board. The LCD shows `Listening morse` on its first line.
2. Key in a letter: tap the button for a dot, hold it until the red LED lights for a dash.
3. Release the button and wait one second. The decoded character appears on the second line.
4. Carry on with the next letter. When the second line is full, it is cleared and writing resumes from its first column.

For example, `. . .` then a pause, `- - -` then a pause, `. . .` then a pause prints `sos`.

### Supported characters

Letters are displayed in lower case. `.` is a dot (short press) and `-` a dash (long press).

| Char | Code | Char | Code | Char | Code | Char | Code |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `a` | `. -` | `k` | `- . -` | `u` | `. . -` | `4` | `. . . . -` |
| `b` | `- . . .` | `l` | `. - . .` | `v` | `. . . -` | `5` | `. . . . .` |
| `c` | `- . - .` | `m` | `- -` | `w` | `. - -` | `6` | `- . . . .` |
| `d` | `- . .` | `n` | `- .` | `x` | `- . . -` | `7` | `- - . . .` |
| `e` | `.` | `o` | `- - -` | `y` | `- . - -` | `8` | `- - - . .` |
| `f` | `. . - .` | `p` | `. - - .` | `z` | `- - . .` | `9` | `- - - - .` |
| `g` | `- - .` | `q` | `- - . -` | `0` | `- - - - -` | `.` | `. - . - . -` |
| `h` | `. . . .` | `r` | `. - .` | `1` | `. - - - -` | | |
| `i` | `. .` | `s` | `. . .` | `2` | `. . - - -` | | |
| `j` | `. - - -` | `t` | `-` | `3` | `. . . - -` | | |

There is no word separator: characters are written one after another.

## Project structure

```
.
├── MorseCodeInterpreter.ino   setup() and loop(): pin and LCD initialisation, button state tracking
├── ButtonState.cpp/.h         Actions for each button state (pressed, held, released, idle)
├── Button.cpp/.h              Button reading and dot/dash classification
├── Time.cpp/.h                Timer based on millis() and the timing constants
├── Signal.cpp/.h              Buffer of the dots and dashes keyed in for the current letter
├── MorseCharacter.cpp/.h      Morse table and lookup
├── Led.cpp/.h                 Green and red LED control
├── Lcd.cpp/.h                 LCD output and the pin assignments
└── Imgs/                      Demo GIF and circuit plan
```

Comments in the source code are written in French.

## License

Distributed under the [Apache License, Version 2.0](https://www.apache.org/licenses/LICENSE-2.0). See [`LICENSE`](LICENSE) for more information.
