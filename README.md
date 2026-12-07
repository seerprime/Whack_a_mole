<div align="center">

# 🔨 Whack-a-Mole — ESP32-S3 Edition

### A physical reflex game built with 4 LEDs, 4 buttons, and an ESP32-S3

**An LED lights up. Hit its button before it goes dark. The game gets faster as you score. You have 3 lives.**

![Platform](https://img.shields.io/badge/platform-ESP32--S3-E7352C?style=for-the-badge&logo=espressif&logoColor=white)
![Framework](https://img.shields.io/badge/framework-Arduino-00979D?style=for-the-badge&logo=arduino&logoColor=white)
![Language](https://img.shields.io/badge/language-C%2B%2B-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![Schematic](https://img.shields.io/badge/schematic-KiCad-314CB0?style=for-the-badge&logo=kicad&logoColor=white)
![Lines of code](https://img.shields.io/badge/firmware-97%20lines-success?style=for-the-badge)

[🎬 Demo](#-demo) · [🕹️ How to Play](#️-how-to-play) · [🧰 Hardware](#-hardware) · [🔌 Wiring](#-wiring) · [🚀 Quick Start](#-quick-start) · [🧠 How It Works](#-how-the-firmware-works) · [🛠️ Customize](#️-customization) · [🩺 Troubleshooting](#-troubleshooting)

</div>

---

## 📖 Table of Contents

- [About the Project](#-about-the-project)
- [Features](#-features)
- [Demo](#-demo)
- [How to Play](#️-how-to-play)
- [Hardware](#-hardware)
- [Wiring](#-wiring)
- [Quick Start](#-quick-start)
- [Serial Monitor Output](#-serial-monitor-output)
- [How the Firmware Works](#-how-the-firmware-works)
- [Difficulty Curve](#-difficulty-curve)
- [Customization](#️-customization)
- [Troubleshooting](#-troubleshooting)
- [Known Issues & Notes](#️-known-issues--notes)
- [Roadmap / Ideas](#-roadmap--ideas)
- [Project Structure](#-project-structure)
- [Contributing](#-contributing)
- [License](#-license)

---

## 🎯 About the Project

This is a hardware take on the arcade game **Whack-a-Mole**. In place of plastic moles popping out of holes, there are **4 LEDs**. Each LED is a "hole" and has its own **push button**.

When an LED lights up, a mole has appeared. Press the matching button before the LED turns off and you score a point. Press the wrong button, or wait too long, and you lose a life. Each point you score shortens the time the next mole stays lit, so the game speeds up until you run out of lives.

The whole game runs in **under 100 lines of Arduino C++** on an **ESP32-S3**. It needs no display or buzzer, and no libraries. The LEDs and the Serial Monitor give all the feedback.

> 💡 **Why it's a good learning project:** it covers digital input with internal pull-ups, software debouncing, non-blocking timing with `millis()`, a simple game state machine, a hardware random seed, and a difficulty curve that adapts to the player. It's all in one small file you can read in a few minutes.

---

## ✨ Features

| | Feature | Details |
|---|---|---|
| 🎲 | **Random mole spawns** | Seeded with `esp_random()`, the ESP32's hardware random number generator, so no two games play the same |
| ⚡ | **Progressive difficulty** | Mole time drops from **1200 ms** to a minimum of **350 ms**, 35 ms faster per point |
| ❤️ | **3 lives** | Wrong button or too slow costs a life |
| 🧹 | **Debounced buttons** | Edge detection plus a 40 ms debounce window per button, so a single press can't register twice |
| 🌀 | **Idle "attract mode"** | A chase animation runs across the LEDs while the game waits for you to start |
| 💡 | **Light-based feedback** | Different blink patterns for a miss, game over, and your final score |
| 🖥️ | **Serial game log** | Live hits, misses, lives, and final score at 115200 baud |
| 🔧 | **No external components on the buttons** | Uses the ESP32's internal `INPUT_PULLUP`, so the buttons need no resistors |
| 🧪 | **Power-on LED test** | Each LED lights in turn at boot so you can check your wiring right away |

---

## 🎬 Demo

A short video of the working prototype is in the repo:

📁 **[`demo_prototype/DEMO_VID.mp4`](demo_prototype/DEMO_VID.mp4)**

> GitHub won't play a video stored in the repo inside the README. To embed a player here, edit this README on github.com, drag the `.mp4` into the editor (files up to 10 MB on free accounts), and GitHub will insert a playable `https://github.com/user-attachments/...` link. A short GIF also works well.

---

## 🕹️ How to Play

```
 ┌──────────────────────────────────────────────────────────────┐
 │  1. Power on      → each LED lights once (wiring self-test)  │
 │  2. Idle mode     → LEDs chase in a loop: 1 → 2 → 3 → 4 → …  │
 │  3. Press ANY button to start                                │
 │  4. An LED lights up → press THAT LED's button, fast!        │
 │  5. Keep going until you lose all 3 lives                    │
 │  6. Your score is blinked out → back to idle mode            │
 └──────────────────────────────────────────────────────────────┘
```

### Rules

| Event | Result |
|---|---|
| ✅ Press the button under the lit LED | **+1 point**, the next mole gets faster |
| ❌ Press a button whose LED is off | **−1 life** |
| ❌ Press a button while no mole is showing | **−1 life** (no early guessing) |
| ⏰ Mole times out before you press | **−1 life** |
| 💀 Lives reach 0 | **Game over** |

### Reading the lights

| Pattern | Meaning |
|---|---|
| LEDs light one at a time, looping | Idle. Press any button to play |
| One LED on | A mole. Hit it! |
| All 4 LEDs blink **twice, fast** (100 ms) | You missed and lost a life |
| All 4 LEDs blink **3 times, slow** (400 ms) | Game over |
| Then all 4 LEDs blink **N times, quickly** (150 ms) | **Your score.** Count the blinks |

> 🎯 **Tip:** when the game ends, count the quick blinks to get your score, or read it in the Serial Monitor.

---

## 🧰 Hardware

### Bill of Materials

| # | Component | Specification | Qty | Notes |
|:-:|---|---|:-:|---|
| 1 | Microcontroller board | **ESP32-S3-N16R8** (16 MB flash / 8 MB PSRAM) | 1 | Any ESP32-S3 DevKit works |
| 2 | LED | 5 mm, any colour | 4 | The "moles" |
| 3 | Resistor | 220 Ω | 4 | Current limit, one per LED |
| 4 | Push button | Tactile switch, 4-pin (6×6 mm or 12×12 mm) | 4 | ⚠️ *Missing from [`BOM/bom.md`](BOM/bom.md), but required. See [Known Issues](#️-known-issues--notes)* |
| 5 | Jumper wires | Male-to-Male | 1 pack | |
| 6 | Breadboard | Full or half size | 1 | Recommended |
| 7 | USB cable | USB-C (check your board) | 1 | For power and flashing |

**Estimated cost:** about ₹800–₹1,200 / US$10–15, most of it for the ESP32-S3 board.

### Why a 220 Ω resistor?

The ESP32-S3's GPIOs output **3.3 V**. A typical 5 mm LED drops about 2 V, which leaves 1.3 V across the resistor:

```
I = (3.3 V − 2.0 V) / 220 Ω ≈ 6 mA
```

6 mA is bright enough to see and well under the ESP32's safe per-pin limit.

---

## 🔌 Wiring

### Pin Map (from `firmware/main.ino`)

| Hole | Button pin | LED pin |
|:-:|:-:|:-:|
| **Mole 0** | GPIO **4** | GPIO **15** |
| **Mole 1** | GPIO **5** | GPIO **16** |
| **Mole 2** | GPIO **6** | GPIO **17** |
| **Mole 3** | GPIO **7** | GPIO **18** |

```cpp
const uint8_t btnPins[4] = {4, 5, 6, 7};
const uint8_t ledPins[4] = {15, 16, 17, 18};
```

> ⚠️ **Heads-up:** the KiCad schematic in [`Schematics/pin_sheet.pdf`](Schematics/pin_sheet.pdf) puts the LEDs on **GPIO 9–12**, but the firmware uses **GPIO 15–18**. The buttons match on GPIO 4–7. **The firmware is what actually runs**, so wire the LEDs to 15–18, or change `ledPins` to `{9, 10, 11, 12}` if you followed the schematic.

### Circuit for each hole (×4)

```
 BUTTON (active-LOW, internal pull-up)          LED (active-HIGH)

   ESP32 GPIO 4/5/6/7 ──┐                ESP32 GPIO 15/16/17/18
                        │                          │
                      ┌─┴─┐                     ┌──┴──┐
                      │ ○ │  push button        │ 220Ω│ resistor
                      │ ○ │                     └──┬──┘
                      └─┬─┘                        │
                        │                         ─┴─  LED anode (+, long leg)
   ESP32 GND ───────────┘                         \ /
                                                  ─┬─  LED cathode (−, short leg)
                                                   │
                                          ESP32 GND┘
```

### Block diagram

```mermaid
flowchart LR
    subgraph ESP["ESP32-S3-N16R8"]
        G4[GPIO 4]
        G5[GPIO 5]
        G6[GPIO 6]
        G7[GPIO 7]
        G15[GPIO 15]
        G16[GPIO 16]
        G17[GPIO 17]
        G18[GPIO 18]
        GND[GND]
    end

    G4 --- SW1([Button 0]) --- GND
    G5 --- SW2([Button 1]) --- GND
    G6 --- SW3([Button 2]) --- GND
    G7 --- SW4([Button 3]) --- GND

    G15 --- R1[220Ω] --- L1((LED 0)) --- GND
    G16 --- R2[220Ω] --- L2((LED 1)) --- GND
    G17 --- R3[220Ω] --- L3((LED 2)) --- GND
    G18 --- R4[220Ω] --- L4((LED 3)) --- GND
```

### Wiring tips

- 🔘 **4-pin tactile buttons:** pins on the **same side** are always connected to each other. Wire across the **diagonal** (pin 1 to pin 4) and the switch will work whichever way it's turned.
- 💡 **LED polarity:** the long leg (anode) goes toward the GPIO and resistor. The short leg, on the flat side of the rim, goes to GND.
- 🧭 **Layout:** put each button directly below its LED so the game feels natural.
- 🔁 **Shared ground:** run one GND rail on the breadboard and connect all 4 buttons and 4 LED cathodes to it.

---

## 🚀 Quick Start

### Option A: Arduino IDE (easiest)

1. **Install the [Arduino IDE](https://www.arduino.cc/en/software)** (2.x recommended).
2. **Add ESP32 board support:**
   - *File → Preferences → Additional Boards Manager URLs*, then paste:
     ```
     https://espressif.github.io/arduino-esp32/package_esp32_index.json
     ```
   - *Tools → Board → Boards Manager*, search **esp32**, and install **"esp32 by Espressif Systems"**.
3. **Clone the repo:**
   ```bash
   git clone https://github.com/seerprime/Whack_a_mole.git
   ```
4. **Open the sketch.** The Arduino IDE requires the `.ino` file to sit in a folder with the same name. Either rename `firmware/main.ino` to `firmware/firmware.ino`, or let the IDE create a `main/` folder for it when it asks.
5. **Select the board settings:**

   | Setting | Value |
   |---|---|
   | Board | **ESP32S3 Dev Module** |
   | Flash Size | **16MB (128Mb)** |
   | PSRAM | **OPI PSRAM** |
   | USB CDC On Boot | **Enabled** *(if you're plugged into the native USB port)* |
   | Port | Your board's COM / `/dev/ttyACM*` port |

6. **Upload** (→). If the upload doesn't start, hold **BOOT**, tap **RESET**, and release **BOOT**.
7. **Open the Serial Monitor** at **115200 baud** and press a button to play. 🎉

### Option B: `arduino-cli`

```bash
arduino-cli core install esp32:esp32
mv firmware/main.ino firmware/firmware.ino
arduino-cli compile --fqbn esp32:esp32:esp32s3:FlashSize=16M,PSRAM=opi,CDCOnBoot=cdc firmware
arduino-cli upload  --fqbn esp32:esp32:esp32s3 -p /dev/ttyACM0 firmware
arduino-cli monitor -p /dev/ttyACM0 -c baudrate=115200
```

### Option C: PlatformIO

`platformio.ini`:

```ini
[env:esp32-s3]
platform = espressif32
board = esp32-s3-devkitc-1
framework = arduino
monitor_speed = 115200
board_build.arduino.memory_type = qio_opi
board_upload.flash_size = 16MB
build_flags = -DARDUINO_USB_CDC_ON_BOOT=1
```

Move `firmware/main.ino` to `src/main.cpp`, add `#include <Arduino.h>` at the top, and declare `void gameOver();` above `loseLife()`. The Arduino IDE generates function prototypes for you, but PlatformIO doesn't. Then run `pio run -t upload -t monitor`.

---

## 🖥️ Serial Monitor Output

A typical game at **115200 baud**:

```
Game start! Lives: 3
Hit! Score: 1
Hit! Score: 2
Hit! Score: 3
Missed! Lives left: 2
Hit! Score: 4
Hit! Score: 5
Missed! Lives left: 1
Hit! Score: 6
Missed! Lives left: 0
GAME OVER. Score: 6
```

---

## 🧠 How the Firmware Works

The full game is in [`firmware/main.ino`](firmware/main.ino). Here it is piece by piece.

### 1. Game state machine

```mermaid
stateDiagram-v2
    [*] --> Boot
    Boot --> Idle: LED self-test done
    Idle --> Playing: any button pressed
    state Playing {
        [*] --> Waiting
        Waiting --> MoleUp: nextSpawn reached
        MoleUp --> Waiting: correct button → score++
        MoleUp --> LifeLost: wrong button / timeout
        Waiting --> LifeLost: button pressed with no mole
        LifeLost --> Waiting: lives > 0
    }
    Playing --> GameOver: lives == 0
    GameOver --> Idle: score blinked out
```

Three variables hold the whole game state:

| Variable | Purpose |
|---|---|
| `playing` | `false` means idle/attract mode, `true` means a game is running |
| `mole` | Index (0–3) of the lit LED, or `-1` when no mole is showing |
| `score`, `lives` | The scoreboard |
| `moleStart`, `moleTime`, `nextSpawn` | Timestamps from `millis()` that control timing |

### 2. Button reading with edge detection and debounce

```cpp
int readButtons() {
  static bool last[4];
  static uint32_t t[4];
  int r = -1;
  for (int i = 0; i < 4; i++) {
    bool p = !digitalRead(btnPins[i]);                 // active-LOW → invert
    if (p && !last[i] && millis() - t[i] > 40) {       // new press + 40 ms since last
      r = i; t[i] = millis();
    }
    last[i] = p;
  }
  return r;                                            // -1 = nothing pressed
}
```

- **`INPUT_PULLUP`**: each pin reads `HIGH` when released and `LOW` when pressed, so the code inverts it with `!`.
- **Edge detection** (`p && !last[i]`): a press counts only on the change from released to pressed. Holding a button down does nothing.
- **Debounce** (`> 40 ms`): mechanical contacts bounce for a few milliseconds. Ignoring new presses within 40 ms of the last one filters that noise out.
- **`static` arrays**: they keep their values between calls without needing global variables.

### 3. Spawning a mole

```cpp
if (mole < 0 && millis() >= nextSpawn) {
  mole = random(4);                             // pick a hole 0–3
  moleStart = millis();
  moleTime = max(350, 1200 - score * 35);       // the difficulty curve
  digitalWrite(ledPins[mole], HIGH);
}
```

After a hit, the next mole appears after a random **250–700 ms** gap. After a miss, the gap is **400–900 ms**, which gives you a moment to recover. The random gap means you can't predict the timing.

### 4. Hit / miss logic

```cpp
if (b >= 0) {                                   // a button was pressed
  if (mole >= 0 && b == mole) { /* HIT  */ }
  else                        { loseLife(); }   // wrong hole OR no mole
} else if (mole >= 0 && millis() - moleStart > moleTime) {
  loseLife();                                   // too slow
}
```

### 5. Non-blocking vs. blocking

During play, `loop()` never waits. Timing is done by comparing against `millis()`, so a button press is caught within microseconds. The `blinkAll()` effects use `delay()`, but they only run *between* moles (on a miss or game over), when blocking doesn't matter.

### 6. True randomness

```cpp
randomSeed(esp_random());
```

`esp_random()` reads the ESP32's **hardware RNG**, which uses RF and thermal noise. Without a seed, `random()` would produce the same mole sequence after every reset.

---

## 📈 Difficulty Curve

`moleTime = max(350, 1200 − score × 35)`

| Score | Mole visible for | Feels like |
|:-:|:-:|---|
| 0 | 1200 ms | 🐢 Warm-up |
| 5 | 1025 ms | 🙂 Comfortable |
| 10 | 850 ms | 😐 Focus |
| 15 | 675 ms | 😬 Getting tight |
| 20 | 500 ms | 😰 Fast |
| **25+** | **350 ms** (floor) | 🔥 Near human reaction limits |

```mermaid
xychart-beta
    title "Mole visible time vs. score"
    x-axis "Score" [0, 5, 10, 15, 20, 25, 30]
    y-axis "Time (ms)" 0 --> 1300
    line [1200, 1025, 850, 675, 500, 350, 350]
```

> 🧪 Typical human visual reaction time is about 200–250 ms. Add the time to move your finger to the right button, and 350 ms is hard to beat. A score above **25** is very good.

---

## 🛠️ Customization

Everything can be tuned by changing a few numbers:

| What | Where | Default | Try |
|---|---|---|---|
| Starting lives | `startGame()` → `lives = 3` | 3 | 5 for beginners, 1 for hardcore mode |
| Slowest mole | `1200` in `moleTime` | 1200 ms | 1500 for kids |
| Speed-up per point | `35` in `moleTime` | 35 ms | 50 to ramp up faster |
| Fastest mole | `350` in `moleTime` | 350 ms | 250 if you think you're fast |
| Gap after a hit | `random(250, 700)` | 250–700 ms | Shorter for frantic play |
| Debounce window | `> 40` in `readButtons()` | 40 ms | Raise it if a cheap button double-triggers |
| Number of holes | `btnPins[]` / `ledPins[]` + every `4` | 4 | 6 or 8 (replace the `4`s with a `#define NUM_HOLES`) |

### Ideas for mods

- 🔊 **Add a buzzer:** `tone()` on a hit, a low buzz on a miss.
- 📟 **Add an OLED (SSD1306):** show the live score, lives, and high score.
- 💾 **Save a high score** in flash with the `Preferences` library so it survives power-off.
- 🌈 **Use WS2812 RGB LEDs:** green for a good mole, red for a "bomb" mole you must **not** hit.
- 📶 **Wi-Fi leaderboard:** the ESP32-S3 has Wi-Fi, so it could post scores to a small web page.
- 👥 **2-player mode:** two sets of buttons, first to hit scores.

---

## 🩺 Troubleshooting

| Problem | Likely cause | Fix |
|---|---|---|
| No LEDs light at boot | LED pins don't match the firmware | Check that the LEDs are on GPIO **15–18**, not 9–12 ([see above](#-wiring)) |
| One LED never lights | LED is backwards | Flip it so the long leg is toward the resistor/GPIO |
| LEDs are very dim | Resistor value too high | Use 220 Ω (not 2.2 kΩ, red-red-red) |
| Pressing a button does nothing | Wired across the wrong pins of a 4-pin button | Use **diagonal** pins |
| One press counts twice | Switch bounce | Raise the debounce from `40` to `60–80` |
| Game starts by itself | Button pin floating or shorted to GND | Check that the button only connects GPIO to GND when pressed |
| Serial Monitor is blank | Native USB port with CDC disabled | Set *Tools → USB CDC On Boot → Enabled*, or use the UART port |
| Upload fails / "Failed to connect" | Board not in download mode | Hold **BOOT**, tap **RESET**, release **BOOT**, then upload again |
| `'gameOver' was not declared` | Building outside the Arduino IDE | Add `void gameOver();` near the top of the file |
| `.ino` won't open in the Arduino IDE | Folder name doesn't match the file name | Rename to `firmware/firmware.ino` |

---

## ⚠️ Known Issues & Notes

Things I noticed while reading the repo. Most are quick fixes:

1. **Schematic vs. firmware LED pins don't match.** The schematic wires the LEDs to **GPIO 9–12**, but `main.ino` uses **GPIO 15–18**. One of them should be updated so they agree.
2. **The BOM leaves out the push buttons.** The firmware and schematic (`SW1–SW4`) both need 4 push buttons, but [`BOM/bom.md`](BOM/bom.md) doesn't list them. A breadboard is also worth adding.
3. **Schematic resistor values are blank.** R1–R4 are labelled only `R`. The BOM says **220 Ω**, so the schematic could say so too.
4. **The score readout can take a long time.** `blinkAll(score, 150)` takes 300 ms per point, so a score of 30 takes about 9 seconds to blink out, and button presses are ignored until it finishes. You could cap it, or blink tens and ones separately.
5. **The demo video is about 72 MB.** That makes every clone slower. Consider tracking `*.mp4` with **Git LFS**, compressing it (`ffmpeg -i in.mp4 -vcodec libx264 -crf 28 out.mp4`), or linking to an uploaded copy.
6. **Pressing a button between moles costs a life.** This is a deliberate rule that stops players from mashing buttons. It's worth knowing about, and you can relax it by wrapping the `else` branch in `if (mole >= 0)`.

---

## 🗺️ Roadmap / Ideas

- [ ] Fix the schematic / firmware LED pin mismatch
- [ ] Add push buttons and a breadboard to the BOM
- [ ] Add a buzzer for sound effects
- [ ] Add a high score saved with `Preferences`
- [ ] Add an OLED scoreboard
- [ ] Make the hole count configurable with `#define NUM_HOLES`
- [ ] Design a 3D-printed or laser-cut enclosure
- [ ] Add a `platformio.ini` for one-command builds
- [ ] Add a photo of the prototype and a GIF to this README

---

## 📂 Project Structure

```
Whack_a_mole/
├── 📁 BOM/
│   └── bom.md              # Bill of materials
├── 📁 Schematics/
│   └── pin_sheet.pdf       # KiCad schematic (ESP32-S3, SW1–SW4, D1–D4, R1–R4)
├── 📁 demo_prototype/
│   └── DEMO_VID.mp4        # Video of the working prototype
├── 📁 firmware/
│   └── main.ino            # The entire game (~97 lines, Arduino C++)
├── .gitattributes
└── README.md               # You are here 👋
```

---

## 🤝 Contributing

Contributions are welcome, whether it's a bug fix, a new game mode, or better docs.

1. Fork the repo
2. Create a branch: `git checkout -b feature/buzzer-sfx`
3. Commit your changes: `git commit -m "Add buzzer sound effects"`
4. Push: `git push origin feature/buzzer-sfx`
5. Open a Pull Request 🚀

If you build one, open an issue with a photo or video. It would be great to see.

---

## 📜 License

This repository doesn't include a license yet, which means all rights are reserved by default. To let others use, modify, and share it, add a `LICENSE` file. The **[MIT License](https://choosealicense.com/licenses/mit/)** is a common choice for hobby hardware and firmware projects.

---

<div align="center">

### ⭐ If this project made you smile (or rage-quit), give it a star!

**Made with ⚡ an ESP32-S3, 4 LEDs, and fast reflexes**

[⬆ Back to top](#-whack-a-mole--esp32-s3-edition)

</div>
