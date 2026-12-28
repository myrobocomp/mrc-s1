# MRC-S1 — Autonomous Sumo Robot (ESP32 + 3× VL53L0X)

![Platform](https://img.shields.io/badge/Platform-ESP32-blue?logo=espressif)
![Framework](https://img.shields.io/badge/Framework-Arduino%20Core%20v3.x-00979D?logo=arduino)
![IDE](https://img.shields.io/badge/IDE-pioarduino%20%7C%20Arduino%20IDE%202.x-007ACC)
![Sensors](https://img.shields.io/badge/Sensors-3%C3%97%20VL53L0X%20ToF%20%2B%203%C3%97%20IR-success)
![Motor Driver](https://img.shields.io/badge/Motor%20Driver-Rhino%20(DIR%2FPWM)-orange)

[![Watch Demo Reel](https://img.shields.io/badge/Watch%20How%20It%20Works-Instagram%20Reel-E4405F?logo=instagram&logoColor=white)](https://www.instagram.com/reel/DgkWhRFysij)
[![Instagram](https://img.shields.io/badge/Instagram-%40mrc.components-E4405F?logo=instagram&logoColor=white)](https://www.instagram.com/mrc.components/)
[![YouTube](https://img.shields.io/badge/YouTube-%40MyRoboComp-FF0000?logo=youtube&logoColor=white)](https://www.youtube.com/@MyRoboComp)

An open-source **ESP32-based autonomous sumo robot** powered by **three inward-angled (crossed-beam) VL53L0X Time-of-Flight (ToF) laser distance sensors**, **three IR ring-edge sensors**, a **Rhino-style DIR/PWM dual motor driver**, and an **RF start/stop remote**.

> **See it in action:** Watch how the robot works on [Instagram Reel](https://www.instagram.com/reel/DgkWhRFysij) — and follow [@mrc.components](https://www.instagram.com/mrc.components/) on Instagram & [@MyRoboComp](https://www.youtube.com/@MyRoboComp) on YouTube for more robotics builds and tutorials.

This guide is written so that **both experienced programmers and complete beginners** can upload the code (using either **VS Code + `pioarduino`** or **Arduino IDE**), understand the crossed-beam sensor layout, test every sensor safely, and tune the robot's behavior for any sumo ring.

---

## Table of Contents

1. [Overview & Key Features](#overview--key-features)
2. [How to Upload the Code (VS Code & Arduino IDE)](#how-to-upload-the-code-vs-code--arduino-ide)
   - [Step 0: Install the USB Driver & Find Your COM Port](#step-0-install-the-usb-driver--find-your-com-port)
   - [1. Upload Using VS Code (`pioarduino`)](#1-upload-using-vs-code-pioarduino)
   - [2. Upload Using Arduino IDE 2.x (Copy-Paste — Easiest for Beginners)](#2-upload-using-arduino-ide-2x-copy-paste--easiest-for-beginners)
3. [Visual Architecture & Robot Layout](#visual-architecture--robot-layout)
   - [Top-Down Sensor Layout & Crossed-Beam Geometry](#top-down-sensor-layout--crossed-beam-geometry)
   - [Hardware Wiring Block Diagram](#hardware-wiring-block-diagram)
   - [Autonomous Decision State Machine](#autonomous-decision-state-machine)
   - [VL53L0X Multi-Sensor Boot Sequence (XSHUT)](#vl53l0x-multi-sensor-boot-sequence-xshut)
4. [Hardware Requirements (BOM) & Complete Pinout](#hardware-requirements-bom--complete-pinout)
5. [Pre-Match Hardware Testing (Do This First!)](#pre-match-hardware-testing-do-this-first)
6. [How the Code Works](#how-the-code-works)
   - [Edge Avoidance Behavior Matrix](#edge-avoidance-behavior-matrix)
   - [Opponent Attack Zone Matrix](#opponent-attack-zone-matrix)
7. [Configuration & Tuning Reference Table](#configuration--tuning-reference-table)
8. ["What to Change" — Behavior Tuning & Troubleshooting Cookbook](#what-to-change--behavior-tuning--troubleshooting-cookbook)
   - [Common Build, Upload & Sensor Errors](#common-build-upload--sensor-errors)
9. [Repository Structure](#repository-structure)
10. [Contributing & License](#contributing--license)

---

## Overview & Key Features

- **Crossed-Beam 3× VL53L0X Laser Sensing:** The left-mounted sensor bends **inward** to watch the **right** side, the right-mounted sensor bends **inward** to watch the **left** side, and the center sensor locks straight ahead — eliminating front-blade blind spots! Uses hardware `XSHUT` pins to assign unique I²C addresses (`0x30`, `0x31`, `0x33`) on a single 100 kHz I²C bus (`SDA = 21`, `SCL = 22`).
- **Priority-Based Autonomous Combat Logic:**
  1. **RF Remote Gate:** Waits safely until the start signal is received (`RF_ON_PIN`).
  2. **Opening Rush:** Optional forward dash (`rushLimit = 500 ms`) at match start.
  3. **Edge Avoidance (Highest Priority):** 200 Hz (`5 ms` interval) non-blocking IR ring boundary check with adaptive reversal speed and duration.
  4. **Target Acquisition & Attack:** Re-checks front IR sensors before committing to aggressive attacks. Uses two speed tiers (`CLOSE_ROBOT_RANGE = 150 mm` vs. `SEARCH_RANGE = 500 mm`).
  5. **Opponent Search:** Spins in place (`turnDirection`) when no target is in range.
- **Built-In Hardware Diagnostic Loops:** Three ready-to-uncomment test loops at the bottom of `src/main.cpp` for testing motors, VL53L0X sensors, and IR sensors independently.
- **ESP32 Hardware PWM:** Smooth, quiet **10 kHz, 8-bit** (`0–255`) motor speed control via ESP32 Arduino Core v3.x LEDC API.

> [!IMPORTANT]
> **Critical Requirement — ESP32 Arduino Core v3.x:**
> `src/main.cpp` uses `ledcAttachChannel()` and pin-based `ledcWrite(pin, duty)`, which **only exist in ESP32 Arduino Core v3.0 and newer**. Older Core v2.x installations will fail to compile. Both upload methods below walk you through getting the correct version automatically.

---

## How to Upload the Code (VS Code & Arduino IDE)

You can upload this project in **two ways**:

| Method | Best For | Setup Effort |
| :--- | :--- | :--- |
| **1. VS Code (`pioarduino`)** | Programmers, GitHub cloning, automatic dependency management | Easy (everything in `platformio.ini` installs automatically) |
| **2. Arduino IDE 2.x** | Beginners & non-programmers (copy-paste one file) | Easiest visual interface |

---

### Step 0: Install the USB Driver & Find Your COM Port

Before using either VS Code or Arduino IDE, plug your ESP32 into your computer with a **data-capable** micro-USB / USB-C cable:

- **Windows:** Open **Device Manager → Ports (COM & LPT)**. Look for `Silicon Labs CP210x USB to UART Bridge (COMx)` or `USB-SERIAL CH340 (COMx)`.
  - If you see a yellow warning triangle or no COM port appears, install the matching driver:
    - [CP210x Windows/Mac Driver (Silicon Labs)](https://www.silabs.com/developers/usb-to-uart-bridge-vcp-drivers)
    - [CH340 Driver (WCH)](https://www.wch-ic.com/downloads/CH341SER_EXE.html)
- **macOS / Linux:** Usually works out of the box (`/dev/cu.usbserial-*` or `/dev/ttyUSB0`).
- **Charge-only cable trap:** If nothing appears in Device Manager when you plug in the ESP32, try a different USB cable!

---

### 1. Upload Using VS Code (`pioarduino`)

> [!NOTE]
> **Why `pioarduino` instead of standard PlatformIO?**
> Standard PlatformIO's default `espressif32` platform lags behind ESP32 Arduino Core v3.x. The **`pioarduino`** extension (`pioarduino.pioarduino-ide`) is a drop-in fork that natively supports ESP32 Arduino Core v3.x — which this code requires for `ledcAttachChannel()`.

#### Step 1: Install Required Prerequisites (Git & Python 3)
Before installing the **`pioarduino IDE`** extension, install **both** of these required dependencies:

1. **Git** — [Download Git](https://git-scm.com/downloads)
   - Run the installer using the default options.
   - *Why needed:* `pioarduino` uses Git to download ESP32 Arduino Core v3.x packages and to clone this repository.
2. **Python 3** — [Download Python 3](https://www.python.org/downloads/)
   - **Windows users:** On the very first installer screen, **check the box labeled `Add python.exe to PATH`** before clicking **Install Now**.
   - *Why needed:* `pioarduino` core tools run on Python 3.

> [!TIP]
> **Verify both are installed** by opening a new terminal / Command Prompt and running:
> ```bash
> git --version
> python --version
> ```
> If you installed Git or Python while VS Code was already open, **close and reopen VS Code** so it detects them.

#### Step 2: Install Visual Studio Code & `pioarduino`
1. Download and install [Visual Studio Code](https://code.visualstudio.com/).
2. Open VS Code and click the **Extensions** icon on the left sidebar (or press `Ctrl + Shift + X`).
3. Search for **`pioarduino IDE`** (extension ID: `pioarduino.pioarduino-ide`).
4. Click **Install** and wait for the setup to finish (it may take a few minutes to download its core tools).
5. Restart VS Code when prompted.

> [!TIP]
> **Do not enable both** `platformio.platformio-ide` and `pioarduino.pioarduino-ide` at the same time — disable or uninstall the older PlatformIO extension if you get conflicts with Core v3.x functions.

#### Step 3: Download / Clone This Project
- **Using Git:**
  ```bash
  git clone https://github.com/myrobocomp/mrc-s1.git
  ```
- **Without Git (ZIP):** On GitHub, click the green **`<> Code`** button → **Download ZIP** → extract the folder to an easy location (avoid paths with special characters).

#### Step 4: Open the Folder & Review Dependencies
Open VS Code → **File → Open Folder...** → select the `mrc-s1` folder (the one containing `platformio.ini`).

Your `platformio.ini` already declares every required dependency — **no manual library installation is needed**:

```ini
[env:esp32doit-devkit-v1]
platform = espressif32
board = esp32doit-devkit-v1
framework = arduino
monitor_speed = 115200
lib_deps =
    VL53L0X
    ArduinoJson
```

| Dependency | Registry Name | Tested Version | Purpose |
| :--- | :--- | :---: | :--- |
| **`VL53L0X`** | `pololu/VL53L0X` | `1.3.1` | Communicates with the 3× ST VL53L0X ToF sensors |
| **`ArduinoJson`** | `bblanchon/ArduinoJson` | `7.4.3` | Included in `src/main.cpp` (for optional JSON telemetry) |
| **`Wire`** & **`Arduino`** | Built into ESP32 Core v3.x | Core v3.x | I²C bus and core ESP32 hardware functions |

#### Step 5: Build, Upload & Open Serial Monitor

**Using VS Code bottom toolbar icons:**
1. **Build (Checkmark `✓`):** Compiles the project and downloads `VL53L0X` and `ArduinoJson` automatically on the first build.
2. **Upload (Right Arrow `→`):** Flashes the firmware to your connected ESP32.
3. **Serial Monitor (Plug icon):** Opens the monitor at **`115200` baud** to view sensor readings and status messages.

**Or using the terminal (CLI):**
```bash
pio run                      # Build project and install dependencies
pio run --target upload      # Upload firmware to ESP32
pio device monitor           # Open Serial Monitor at 115200 baud
```

---

### 2. Upload Using Arduino IDE 2.x (Copy-Paste — Easiest for Beginners)

You do **not** need VS Code or Git to upload this robot! Just follow these 5 steps.

#### Step 1: Install Arduino IDE 2.x
Download and install [Arduino IDE 2.x](https://www.arduino.cc/en/software).

#### Step 2: Install the ESP32 Board Package (Version 3.x)
1. Open Arduino IDE and go to **File → Preferences** (on macOS: **Arduino IDE → Settings**).
2. Find the box labeled **Additional boards manager URLs** and paste this exact URL:
   ```text
   https://espressif.github.io/arduino-esp32/package_esp32_index.json
   ```
   *(If you already have URLs in that box, click the small icon next to it and put this URL on a new line.)*
3. Click **OK**.
4. Open the **Boards Manager** (left sidebar icon that looks like a circuit board, or **Tools → Board → Boards Manager...**).
5. Search for **`esp32`**.
6. Find **`esp32` by Espressif Systems**.
7. Make sure a **`3.x.x`** version is selected in the dropdown (do **NOT** pick `2.x.x`!) and click **Install**.

#### Step 3: Install Required Libraries (Exact Names!)
Open the **Library Manager** (left sidebar icon that looks like stacked books, or **Sketch → Include Library → Manage Libraries...**). Install these two libraries carefully:

| Exact Library Name to Search | Exact Author | Tested Version | Action |
| :--- | :--- | :---: | :--- |
| **`VL53L0X`** | **Pololu** | `1.3.1` | Click **Install** |
| **`ArduinoJson`** | **Benoit Blanchon** | `7.4.3` | Click **Install** |

> [!CAUTION]
> **Install the RIGHT `VL53L0X` library!**
> There are several VL53L0X libraries in Library Manager. You **MUST** install **`VL53L0X` by Pololu**. Do **NOT** install `Adafruit_VL53L0X` — it uses completely different function names and will NOT compile with this code.

> [!NOTE]
> `Wire.h` and `Arduino.h` are built into the ESP32 core — you do **not** need to install them.
> `ArduinoJson` is currently included at line 6 of `src/main.cpp` (`#include <ArduinoJson.h>`) even though JSON telemetry is not active in this version. Install it to run the code as-is, **or** delete line 6 if you prefer not to install it.

#### Step 4: Copy & Paste the Code
1. Open [`src/main.cpp`](src/main.cpp) in this repository (click it on GitHub and click the **Copy raw file** icon).
2. In Arduino IDE, click **File → New Sketch**.
3. Select **everything** in the new sketch (`Ctrl + A`) and delete it.
4. Paste (`Ctrl + V`) the entire contents of `src/main.cpp`.
5. Save the sketch (e.g. `mrc-s1.ino`).

#### Step 5: Select Board, Port & Upload
1. Click **Tools → Board → esp32 → DOIT ESP32 DEVKIT V1**.
2. Click **Tools → Port** and select your ESP32's COM port (found in [Step 0](#step-0-install-the-usb-driver--find-your-com-port)).
3. Click the **Verify** button (checkmark **`✓`**) to confirm there are no errors.
4. Click the **Upload** button (right arrow **`→`**).
   - **Tip:** If the bottom console gets stuck on `Connecting........_____.....`, hold down the **`BOOT`** button on the ESP32 board until you see `Writing at 0x00010000...`, then release it.
5. After `Done uploading.` appears, open **Tools → Serial Monitor** and set the baud rate dropdown to **`115200`**.

---

## Visual Architecture & Robot Layout

### Top-Down Sensor Layout & Crossed-Beam Geometry

<p align="center">
  <img src="assets/sensor-layout.jpg" alt="MRC-S1 Crossed-Beam VL53L0X Sensor Layout" width="420" />
  <br />
  <sub>Watch how the crossed-beam sensor logic works in action: <a href="https://www.instagram.com/reel/DgkWhRFysij">Instagram Reel</a></sub>
</p>

> **Why Crossed-Beam (Inward-Angled) Sensors?**
> Unlike straight or outward-facing mounts, angling the side ToF sensors **inward** so their beams cross in front of the blade eliminates front-corner blind spots, improves opponent lock-on right at the wedge, and keeps the sensor modules tucked safely behind the chassis armor.

```text
                [ Opponent Search Zone: 500 mm (SEARCH_RANGE) ]

                    RToF Beam          CToF Beam          LToF Beam
                   (sees LEFT)        (straight)         (sees RIGHT)
                        \                  |                  /
                         \                 |                 /
                          \                |                /
                           \       [ Close: 150 mm ]       /
                            \              |              /
                             \             |             /
                              \            |            /
                               \           |           /
                                \          |          /
                                 \         |         /
                                  \        |        /
                                   \       |       /
                                    \      |      /
                                     \     |     /
                                      \    |    /
                                       \   |   /
                                        \  |  /
                                         \ | /
                                           X   <-- Cross Point
                                         / | \
                                        /  |  \
                                       /   |   \
                                      /    |    \
                                     /     |     \
                                    /      |      \
                                   /       |       \
                                  /        |        \
                                 /         |         \
                  .-------------/----------|----------\-------------.
                  |          [LToF]     [CToF]     [RToF]           |
                  |          (0x31)     (0x33)     (0x30)           |
                  |          XSH:13     XSH:26     XSH:19           |
                  |                                                 |
                  | [IR_L]                                   [IR_R] |
                  | GPIO 33       (IR sensors face DOWN)    GPIO 32 |
       Left Wheel |                                                 | Right Wheel
       (Motor 1)  |             +---------------------+             | (Motor 2)
      [DIR1=12]  ===            |    ESP32 DevKit     |            === [DIR2=14]
      [PWM1=27]  ===            |   RF_ON:  GPIO 4    |            === [PWM2=15]
                  |             |   RF_OFF: GPIO 25   |             |
                  |             |   LED:    GPIO 5    |             |
                  |             +---------------------+             |
                  |                    [IR_BACK]                    |
                  '---------------------GPIO 34---------------------'
```

- **Left-mounted sensor (`LToF`, `0x31`, `XSHUT = GPIO 13`):** Bends **inward** and looks across toward the **RIGHT** side. When `LToF` triggers, the opponent is on your **right**, so the code turns **right**!
- **Right-mounted sensor (`RToF`, `0x30`, `XSHUT = GPIO 19`):** Bends **inward** and looks across toward the **LEFT** side. When `RToF` triggers, the opponent is on your **left**, so the code turns **left**!
- **Center sensor (`CToF`, `0x33`, `XSHUT = GPIO 26`):** Looks **straight ahead** — triggers a **full-throttle charge** (`CENTRE SENSOR → ATTACK`).
- **IR Sensors (`IR_LEFT`, `IR_RIGHT`, `IR_BACK`):** Look straight down at the sumo ring surface (`HIGH` / `1` = Black safe mat, `LOW` / `0` = White border danger).

### Hardware Wiring Block Diagram

```mermaid
flowchart LR
    subgraph SENSORS["Sensors (3.3V Logic)"]
        TOF_L["VL53L0X Left Mount (0x31 - Aims RIGHT)"]
        TOF_C["VL53L0X Center (0x33 - Aims STRAIGHT)"]
        TOF_R["VL53L0X Right Mount (0x30 - Aims LEFT)"]
        IR_L["IR Left (Edge)"]
        IR_R["IR Right (Edge)"]
        IR_B["IR Back (Edge)"]
    end

    subgraph MCU["ESP32 DOIT DevKit V1"]
        ESP["ESP32 Controller"]
    end

    subgraph CONTROL["Remote & Status"]
        RF["RF Receiver Module"]
        LED["Status LED"]
    end

    subgraph DRIVE["Motor Subsystem"]
        DRV["Rhino Motor Driver (DIR + PWM)"]
        M1["Motor 1 (Left Wheel)"]
        M2["Motor 2 (Right Wheel)"]
    end

    TOF_L -- "I2C SDA=21, SCL=22" --> ESP
    TOF_C -- "I2C SDA=21, SCL=22" --> ESP
    TOF_R -- "I2C SDA=21, SCL=22" --> ESP
    ESP -- "XSHUT: GPIO 13" --> TOF_L
    ESP -- "XSHUT: GPIO 26" --> TOF_C
    ESP -- "XSHUT: GPIO 19" --> TOF_R

    IR_L -- "GPIO 33" --> ESP
    IR_R -- "GPIO 32" --> ESP
    IR_B -- "GPIO 34 (Input Only)" --> ESP

    RF -- "RF_ON: GPIO 4 / RF_OFF: GPIO 25" --> ESP
    ESP -- "GPIO 5" --> LED

    ESP -- "DIR1=12, PWM1=27 (Ch 0)" --> DRV
    ESP -- "DIR2=14, PWM2=15 (Ch 1)" --> DRV
    DRV --> M1
    DRV --> M2
```

### Autonomous Decision State Machine

```mermaid
flowchart TD
    START(["loop() Starts"]) --> RF{"RF_ON (GPIO 4) == HIGH?\nRF_OFF (GPIO 25) == HIGH?"}
    RF -- "Update isRunning & Status LED (GPIO 5)" --> RUN{"isRunning == true?"}
    RUN -- "No (Standby)" --> STOP["motorControl(0, 0)\nWait for RF_ON"]
    STOP --> START

    RUN -- "Yes" --> RUSH{"isRushing == true?"}
    RUSH -- "Yes (First Run Only)" --> DORUSH["Drive forward at speed - 100\nfor rushLimit (500 ms)\nSet isRushing = false"]
    DORUSH --> EDGE

    RUSH -- "No" --> EDGE["Priority 1: avoidEdge()\nCheck IR_L, IR_R, IR_B (every 5 ms)"]
    EDGE --> ISAVOID{"isAvoidingEdge == true?"}
    ISAVOID -- "Yes (Maneuver Active)" --> RET["Return (Skip attack/search)"]
    RET --> START

    ISAVOID -- "No (Safe on Black)" --> TOF["Priority 2: checkToFSensors(SEARCH_RANGE)\nRead CToF, LToF, RToF"]
    TOF --> SEEN{"Any ToF <= 500 mm?"}

    SEEN -- "No" --> SEARCH["Priority 3: searchOpponent()\nRotate in turnDirection at TURN_SPEED"]
    SEARCH --> DLY["delay(50)"]

    SEEN -- "Yes" --> DBL{"Double-check Front IRs:\nIR_L == LOW or IR_R == LOW?"}
    DBL -- "Yes (Edge Warning!)" --> REEDGE["Call avoidEdge() & Return"]
    REEDGE --> START
    DBL -- "No (Clear)" --> ATTACK["attackTarget(tof)\nCharge / Pivot toward opponent"]
    ATTACK --> DLY
    DLY --> START
```

### VL53L0X Multi-Sensor Boot Sequence (XSHUT)

Every VL53L0X sensor wakes up with the same default I²C address (`0x29`). To use three sensors on the same `SDA`/`SCL` bus without address conflicts, `setup()` holds all `XSHUT` pins `LOW` (reset) and wakes them one by one:

```mermaid
sequenceDiagram
    participant ESP as ESP32 (setup)
    participant L as Left Mount ToF (GPIO 13)
    participant R as Right Mount ToF (GPIO 19)
    participant C as Center ToF (GPIO 26)

    ESP->>L: XSHUT = LOW (Reset)
    ESP->>R: XSHUT = LOW (Reset)
    ESP->>C: XSHUT = LOW (Reset)
    Note over L,C: All sensors asleep for 20 ms

    ESP->>L: XSHUT = HIGH (Wake at default 0x29)
    ESP->>L: init() + setAddress(0x31) + startContinuous()

    ESP->>R: XSHUT = HIGH (Wake at default 0x29)
    ESP->>R: init() + setAddress(0x30) + startContinuous()

    ESP->>C: XSHUT = HIGH (Wake at default 0x29)
    ESP->>C: init() + setAddress(0x33) + startContinuous()

    Note over ESP,C: Wait 100 ms to stabilize. Ready!
```

---

## Hardware Requirements (BOM) & Complete Pinout

### Bill of Materials

| Qty | Component | Specification / Notes |
| :---: | :--- | :--- |
| 1 | **Microcontroller** | ESP32 DOIT DevKit V1 (`esp32doit-devkit-v1`, 30-pin or 38-pin) |
| 3 | **ToF Distance Sensors** | VL53L0X laser ranging breakout modules (with `XSHUT` pin broken out) |
| 3 | **IR Edge Sensors** | Digital IR line/obstacle modules (`HIGH` on black, `LOW` on white) |
| 1 | **Dual Motor Driver** | Rhino / DIR + PWM motor driver (compatible with 3.3V logic, 10 kHz PWM) |
| 2 | **DC Gear Motors** | High-torque sumo motors + high-grip rubber wheels |
| 1 | **RF Remote Module** | 2-channel digital receiver (`HIGH` output for ON and OFF signals) |
| 1 | **Status LED** | Standard LED + ~220 Ω–330 Ω current-limiting resistor |
| 1 | **Power System** | LiPo battery (sized for your motors/driver) + buck converter for 5V/3.3V ESP32 rail |
| 1 | **Chassis & Blade** | Sumo robot frame with angled front wedge and inward-angled ToF mounts |

### Complete ESP32 Pin Mapping

| Subsystem | Code Constant | ESP32 GPIO | Direction / Logic | Notes |
| :--- | :--- | :---: | :--- | :--- |
| **VL53L0X I²C Data** | `VL53L0X_SDA` | `21` | Bidirectional (I²C) | Shared by all 3 ToF sensors (100 kHz) |
| **VL53L0X I²C Clock** | `VL53L0X_SCL` | `22` | Output (I²C) | Shared by all 3 ToF sensors (100 kHz) |
| **Left-Mount ToF XSHUT** | `VL53L0X_LEFT` | `13` | Output | Address: **`0x31`** (`LToF`) — **angled inward, sees RIGHT** |
| **Right-Mount ToF XSHUT** | `VL53L0X_RIGHT` | `19` | Output | Address: **`0x30`** (`RToF`) — **angled inward, sees LEFT** |
| **Center ToF XSHUT** | `VL53L0X_CENTER` | `26` | Output | Address: **`0x33`** (`CToF`) — **aims STRAIGHT ahead** |
| **Left Edge IR** | `IR_LEFT` | `33` | Input | `HIGH` = Black (safe), `LOW` = White (edge) |
| **Right Edge IR** | `IR_RIGHT` | `32` | Input | `HIGH` = Black (safe), `LOW` = White (edge) |
| **Back Edge IR** | `IR_BACK` | `34` | Input *(input-only)* | `HIGH` = Black (safe), `LOW` = White (edge) |
| **Left Motor Direction** | `DIR1` | `12` | Output ⚠️ | `0` = Forward, `1` = Reverse |
| **Left Motor Speed** | `PWM1` | `27` | Output (LEDC Ch 0) | 10 kHz, 8-bit PWM (`0–255`) |
| **Right Motor Direction** | `DIR2` | `14` | Output | `1` = Forward, `0` = Reverse *(mirrored)* |
| **Right Motor Speed** | `PWM2` | `15` | Output (LEDC Ch 1) | 10 kHz, 8-bit PWM (`0–255`) |
| **RF Start Trigger** | `RF_ON_PIN` | `4` | Input | `HIGH` sets `isRunning = true` |
| **RF Stop Trigger** | `RF_OFF_PIN` | `25` | Input | `HIGH` sets `isRunning = false` |
| **Status LED** | `ROBOT_STATUS_LED` | `5` | Output | `HIGH` = Running, `LOW` = Stopped |

> [!WARNING]
> **Electrical & Wiring Safety — Read Before Powering On!**
> 1. **ESP32 pins are 3.3V ONLY (NOT 5V tolerant).** Power your VL53L0X modules and IR sensors from **3.3V** (or use a voltage divider / level shifter on any 5V signal output) to avoid permanently damaging the ESP32.
> 2. **Common Ground (`GND`):** Connect the `GND` of the battery/motor driver, ESP32, VL53L0X sensors, IR sensors, and RF receiver together.
> 3. **ESP32 Strapping Pins (`GPIO 12` and `GPIO 15`):** `GPIO 12` (`DIR1`) must NOT be pulled `HIGH` during boot/flashing, or the ESP32 can fail to start (flash voltage mismatch error). If the board refuses to flash or boot, temporarily disconnect `DIR1` (`GPIO 12`) and `PWM2` (`GPIO 15`) while uploading.
> 4. **Always lift the wheels off the table** (place the robot on a box or stand) during first uploads and tests so it cannot suddenly launch off your desk.

---

## Pre-Match Hardware Testing (Do This First!)

**Never put the robot straight into a sumo ring before verifying all 3 subsystems!**

At the bottom of [`src/main.cpp`](src/main.cpp) (lines 460–489), there are **three built-in test loops** commented out. To run any test:
1. Temporarily comment out the main `void loop() { ... }` (put `/*` before it and `*/` after its closing `}`), **OR** rename it to `void mainLoop()`.
2. Remove the `//` from **one** test `loop()` below and upload.
3. Open **Serial Monitor** at **`115200` baud**.
4. When finished testing, re-comment the test loop and restore the main `loop()`.

### Test 1: VL53L0X ToF Sensors (Lines 470–476)
```cpp
void loop() {
  // test Tof sensors by printing values to serial
  tof = checkToFSensors(100); // Check with a range limit of 100mm
  Serial.printf("LEFT: %d mm, \tRIGHT: %d mm, \tCENTER: %d mm", tof.L, tof.R, tof.C);
  Serial.println();
  delay(200); // Print every 200ms
}
```
**What to verify:**
- On startup, you should see:
  ```text
  Initializing sensor at xshut pin 13
  Initialized Sensor at xshut pin 13
  Initializing sensor at xshut pin 19
  Initialized Sensor at xshut pin 19
  Initializing sensor at xshut pin 26
  Initialized Sensor at xshut pin 26
  ```
- Place your hand in front of the **RIGHT** side of the robot (past the beam cross point) → **`LEFT` (`LToF`, `0x31`)** should drop!
- Place your hand in front of the **LEFT** side of the robot (past the beam cross point) → **`RIGHT` (`RToF`, `0x30`)** should drop!
- Place your hand **straight ahead** → **`CENTER` (`CToF`, `0x33`)** should drop!

### Test 2: IR Edge Sensors (Lines 480–489)
```cpp
void loop() {
  // test IR sensors by printing values to serial
  LIR_val = digitalRead(IR_LEFT);
  RIR_val = digitalRead(IR_RIGHT);
  BIR_val = digitalRead(IR_BACK);

  Serial.printf("LIR: %d, \tRIR: %d, \tBIR: %d", LIR_val, RIR_val, BIR_val);
  Serial.println();
  delay(200); // Print every 200ms
}
```
**What to verify:**
- Place the sensor over the **black** ring surface → should read **`1`** (`HIGH`).
- Place the sensor over the **white** border line → should read **`0`** (`LOW`).
- If any sensor stays stuck at `0` or `1`, slowly turn the small blue potentiometer screw on that IR module until it cleanly switches between black and white.

### Test 3: Motor Direction Test (Lines 461–464)
Lift the robot's wheels off the ground and test known values:
```cpp
void loop() {
  motorControl(120, 120);   // Both wheels should spin FORWARD
  // motorControl(0, 0);    // Stop
}
```
**What to verify:**
- `motorControl(120, 120)` → **Both** wheels spin forward.
- `motorControl(-120, -120)` → **Both** wheels spin backward.
- `motorControl(-120, 120)` → Robot spins **left** (left wheel back, right wheel forward).
- `motorControl(120, -120)` → Robot spins **right** (left wheel forward, right wheel back).

---

## How the Code Works

### Edge Avoidance Behavior Matrix

`avoidEdge()` checks the IR sensors at up to **200 Hz** (`IR_CHECK_INTERVAL = 5 ms`) and overrides all attack/search commands. Conditions are evaluated in the exact order below (`HIGH` = black/safe, `LOW` = white/edge):

| `IR_LEFT` | `IR_RIGHT` | `IR_BACK` | Action Taken | Left / Right Speed | Duration |
| :---: | :---: | :---: | :--- | :---: | :---: |
| `HIGH` | `HIGH` | `HIGH` | Safe inside ring — continue normally | Unchanged | — |
| `LOW` | `LOW` | *Any* | **CRITICAL:** Both front wheels on edge — hard reverse | `-200 / -200` (`-(BACK_SPEED+50)`) | `600 ms` (`1.5×`) & flips `turnDirection` if still `LOW` |
| `LOW` | `HIGH` | *Any* | Left wheel on edge — reverse & curve away | `-150 / -75` | `400 ms` |
| `HIGH` | `LOW` | *Any* | Right wheel on edge — reverse & curve away | `-75 / -150` | `400 ms` |
| `HIGH` | `HIGH` | `LOW` | Back edge only — dash forward to stay in ring | `+255 / +255` | `400 ms` |

*(If a front sensor stays `LOW` during the maneuver, the timer automatically extends so the robot keeps escaping until clear.)*

### Opponent Attack Zone Matrix

Because the side VL53L0X sensors use **crossed-beam geometry**, `LToF` (left-mounted) watches the **RIGHT** side and `RToF` (right-mounted) watches the **LEFT** side. When all IR sensors are safe (`HIGH`), `checkToFSensors(SEARCH_RANGE)` reads all three sensors and runs `attackTarget(tof)` (or `searchOpponent()` if none are in range):

| Triggered Sensor | Opponent Position | Distance Condition | `motorControl(left, right)` | Physical Turn / Action |
| :--- | :--- | :--- | :---: | :--- |
| `C`, `L`, `R` | Dead center (close) | All ≤ `500 mm` | `(+255, +255)` | Full-throttle straight charge |
| `C` | Straight ahead | `C` ≤ `500 mm` | `(+255, +255)` | Full-throttle straight charge |
| `LToF` *(close)* | **RIGHT** side *(crossed beam)* | `L` < `150 mm` | `(+255, -255)` | Fast pivot **RIGHT** toward opponent |
| `LToF` *(far)* | **RIGHT** side *(crossed beam)* | `150` ≤ `L` ≤ `500 mm` | `(+30, -30)` | Slow pivot **RIGHT** to lock on |
| `RToF` *(close)* | **LEFT** side *(crossed beam)* | `R` < `150 mm` | `(-255, +255)` | Fast pivot **LEFT** toward opponent |
| `RToF` *(far)* | **LEFT** side *(crossed beam)* | `150` ≤ `R` ≤ `500 mm` | `(-30, +30)` | Slow pivot **LEFT** to lock on |
| None | Not visible | All > `500 mm` | `(-30, +30)` if `turnDirection == 0` / `(+30, -30)` if `1` | Spin in place searching |

> [!NOTE]
> **Crossed-Beam Logic Note:**
> Because **`LToF`** (mounted on the left) aims across toward the **RIGHT**, `attackTarget()` intentionally sends `(+speed, -speed)` to turn **right** when `tof.L_inRange` is true — and because **`RToF`** (mounted on the right) aims across toward the **LEFT**, `attackTarget()` intentionally sends `(-speed, +speed)` to turn **left** when `tof.R_inRange` is true.
> *(Note: `attackTarget()` also currently sets `turnDirection = 0` inside the `LToF` branch and `turnDirection = 1` inside the `RToF` branch; if you want post-loss search rotation to continue in the exact same direction the robot was just turning, swap those two `turnDirection` assignments too.)*

---

## Configuration & Tuning Reference Table

Every main setting lives near the top of [`src/main.cpp`](src/main.cpp) (lines 41–74):

| Variable / `#define` | Default Value | Unit / Range | What It Controls |
| :--- | :---: | :---: | :--- |
| `debug` | `true` | `true` / `false` | Flag reserved for Serial debugging |
| `TURN_SPEED` | `30` | PWM (`0–255`) | Pivot speed during search and far-range target tracking |
| `SEARCH_SPEED` | `30` | PWM (`0–255`) | Defined constant (currently `searchOpponent()` uses `TURN_SPEED`) |
| `TURN_DELAY` | `100` | `ms` | Defined turning delay constant (reserved for tuning) |
| `BACK_SPEED` | `150` | PWM (`0–255`) | Base reverse speed during edge avoidance (`+50` = `200` for critical double-edge) |
| `SEARCH_RANGE` | `500` | `mm` | Max distance for VL53L0X sensors to consider an object an opponent |
| `CLOSE_ROBOT_RANGE` | `150` | `mm` | Distance below which side-turn attacks switch to full power (`255`) |
| `turnDirection` | `0` | `0` or `1` | Initial search spin direction (`0` = left, `1` = right) |
| `LEFT_MOTOR_SPEED` | `255` | PWM (`0–255`) | Full forward/attack speed for left motor (`Motor1`) |
| `RIGHT_MOTOR_SPEED` | `255` | PWM (`0–255`) | Full forward/attack speed for right motor (`Motor2`) |
| `isRushing` | `true` | `true` / `false` | Enable/disable the initial opening dash right after start |
| `rushLimit` | `500` | `ms` | How long the opening rush lasts (speed is `MOTOR_SPEED - 100` = `155`) |
| `IR_CHECK_INTERVAL` | `5` | `ms` | Minimum interval between IR edge checks (`5 ms` = 200 Hz) |
| `edgeAvoidanceTime` | `400` | `ms` | Duration of single-sensor edge reversal (`600 ms` for both front IRs) |
| `isRunning` | `false` | `true` / `false` | Startup state (`false` waits for RF remote `HIGH` signal) |
| `PWM_FREQUENCY` | `10000` | `Hz` | Motor driver PWM switching frequency |
| `PWM_RESOLUTION` | `8` | bits | PWM resolution (`8` bits = values `0` to `255`) |

---

## "What to Change" — Behavior Tuning & Troubleshooting Cookbook

Don't know how to code? No problem — find your situation below and edit just the line shown in `src/main.cpp`.

### 1. Running or Testing **Without** an RF Remote
By default, the robot sits still waiting for `RF_ON_PIN` (`GPIO 4`) to go `HIGH`. To start automatically when powered on:

```cpp
// Before (waits for RF remote):
bool isRunning = false;

// After (runs immediately on power-up):
bool isRunning = true;
```
> [!TIP]
> Most sumo competitions require a **5-second start delay** if you don't use an RF module. Add `delay(5000);` at the very end of `setup()` (right before the closing `}` of `setup()`), and keep the robot clear while it counts down!
> Also, if `GPIO 4` or `GPIO 25` is left floating (nothing connected), remove or comment out the two `if (digitalRead(RF_...))` lines at the top of `loop()` so electrical noise doesn't randomly stop the robot.

---

### 2. Robot Drives Backward or Spins in Circles Instead of Going Straight
During Test 3 (`motorControl(120, 120)`), if one or both wheels spin backward:
- **Hardware fix:** Swap the two wires of the backward motor on the motor driver terminal block.
- **Software fix:** Flip `0` and `1` inside `Motor1()` or `Motor2()`:
  ```cpp
  // In Motor1(int speed) — flip 0 and 1 if LEFT wheel spins backward:
  if (speed > 0) {
    digitalWrite(DIR1, 1);  // was 0
    ledcWrite(PWM1, speed);
  } else if (speed < 0) {
    digitalWrite(DIR1, 0);  // was 1
    ledcWrite(PWM1, abs(speed));
  }
  ```

---

### 3. Robot Drifts Left or Right When Driving Straight
One DC motor is often slightly faster than the other. Lower the speed of the **faster** wheel slightly:

```cpp
// Example: Robot curves slightly to the RIGHT (left wheel is faster):
const int LEFT_MOTOR_SPEED = 235;  // lowered from 255
const int RIGHT_MOTOR_SPEED = 255; // keep at max
```
Keep adjusting in steps of `5–10` until the robot drives straight down the ring.

---

### 4. Using Straight/Outward-Facing Sensors OR Robot Turns Away from Opponent
This code is configured for **crossed-beam (inward-angled)** sensors (`LToF` aims RIGHT, `RToF` aims LEFT).
If you instead mount your side ToF sensors **straight or angled outward** (so `LToF` sees the **LEFT** side and `RToF` sees the **RIGHT** side) — OR if the robot turns away from your hand during testing:
1. First verify in [Test 1](#test-1-vl53l0x-tof-sensors-lines-470476) which sensor actually triggers on each side.
2. Flip the `-` signs inside `attackTarget()` so `LToF` turns **LEFT** (`-left, +right`) and `RToF` turns **RIGHT** (`+left, -right`):
   ```cpp
   else if (tof.L_inRange) {
     turnDirection = 0;
     if (tof.L < CLOSE_ROBOT_RANGE) {
       motorControl(-LEFT_MOTOR_SPEED, RIGHT_MOTOR_SPEED); // turns LEFT (for outward-facing sensors)
     } else {
       motorControl(-TURN_SPEED, TURN_SPEED);              // turns LEFT (for outward-facing sensors)
     }
   }
   else if (tof.R_inRange) {
     turnDirection = 1;
     if (tof.R < CLOSE_ROBOT_RANGE) {
       motorControl(LEFT_MOTOR_SPEED, -RIGHT_MOTOR_SPEED); // turns RIGHT (for outward-facing sensors)
     } else {
       motorControl(TURN_SPEED, -TURN_SPEED);              // turns RIGHT (for outward-facing sensors)
     }
   }
   ```

---

### 5. Robot Barely Moves or Makes a Humming Sound When Searching
The default `TURN_SPEED = 30` (about 12% power) is very gentle and may not overcome the friction of heavy robots or high-torque gearboxes.

```cpp
// Before:
#define TURN_SPEED 30

// After (try 70–130 depending on your motors and floor grip):
#define TURN_SPEED 90
```

---

### 6. Robot Chases Audience/Walls OR Misses Opponents
Tune the detection distances (measured in **millimeters**, where `1000 mm = 1 meter`):

```cpp
// Small ring / robot chases referees standing near ring → DECREASE:
const int SEARCH_RANGE = 350;       // was 500

// Large ring / robot spins without seeing opponent → INCREASE:
const int SEARCH_RANGE = 700;       // was 500

// Switch to full-speed turn earlier → INCREASE CLOSE_ROBOT_RANGE:
const int CLOSE_ROBOT_RANGE = 250;  // was 150
```

---

### 7. Robot Slides Off the White Ring Edge
If the robot hits the white border but fails to stop in time:
1. Run [Test 2](#test-2-ir-edge-sensors-lines-480489) and adjust each IR sensor's potentiometer screw.
2. Increase reversal power and duration:
   ```cpp
   #define BACK_SPEED 200          // was 150 (note: critical double-edge uses BACK_SPEED + 50, keep <= 255!)
   int edgeAvoidanceTime = 500;    // was 400
   ```
   *(Be careful: if `BACK_SPEED` exceeds `205`, `BACK_SPEED + 50` exceeds the 8-bit PWM max of `255`! Cap critical speed with `min(BACK_SPEED + 50, 255)` if you raise `BACK_SPEED` above `205`.)*
3. **Faster reaction time:** Currently, `checkToFSensors()` has `delay(50);` **and** the bottom of `loop()` has another `delay(50);` — totaling ~100 ms per loop. Reducing both `delay(50);` lines to `delay(10);` (or `delay(5);`) makes edge detection react significantly faster!

---

### 8. Using an Inverted Arena (White Ring with Black Border)
Standard sumo rings are **black with a white border**. If your competition ring is **white with a black border**, invert `HIGH` and `LOW` in `avoidEdge()` and the double-check in `loop()`:
- Where `avoidEdge()` checks `LIR_val == HIGH && RIR_val == HIGH && BIR_val == HIGH` (safe) → change to `LOW`.
- Where `avoidEdge()` and `loop()` check `== LOW` (danger/edge) → change to `== HIGH`.

---

### 9. Change or Disable the Opening Rush
At match start, the robot rushes forward at `LEFT_MOTOR_SPEED - 100` (`155`) for `500 ms` (`rushLimit`).
- **Disable completely:**
  ```cpp
  bool isRushing = false;   // was true
  ```
- **Rush longer or shorter:**
  ```cpp
  unsigned long rushLimit = 300; // milliseconds (was 500)
  ```
- **Rush at full speed:** Inside `loop()`, change `motorControl(LEFT_MOTOR_SPEED - 100, RIGHT_MOTOR_SPEED - 100);` to `motorControl(LEFT_MOTOR_SPEED, RIGHT_MOTOR_SPEED);`.

---

### Common Build, Upload & Sensor Errors

| Error Message / Symptom | Cause | Exact Fix |
| :--- | :--- | :--- |
| `'ledcAttachChannel' was not declared in this scope` | Using ESP32 Arduino Core **v2.x** instead of **v3.x** | **Arduino IDE:** Update `esp32` by Espressif to `3.x.x` in Boards Manager. **VS Code:** Use **`pioarduino IDE`** instead of old PlatformIO. |
| `VL53L0X.h: No such file or directory` | Library missing or wrong library installed | Install **`VL53L0X` by Pololu** (NOT `Adafruit_VL53L0X`). |
| `ArduinoJson.h: No such file or directory` | Library missing | Install **`ArduinoJson` by Benoit Blanchon**, or remove line 6 (`#include <ArduinoJson.h>`). |
| `ERROR: sensor.init() timed out at xshut pin XX` | Loose wire, wrong `XSHUT`/`SDA`/`SCL` pin, or no 3.3V power on that ToF | Check continuity on `3.3V`, `GND`, `SDA (21)`, `SCL (22)`, and the reported `XSHUT` pin (`13`, `19`, or `26`). |
| `Failed to connect to ESP32: Timed out waiting for packet header` | ESP32 not entering bootloader mode | Hold **`BOOT`** button while `Connecting...` appears; release once `Writing at...` starts. |
| Board fails to flash/boot when motor driver is plugged in | `GPIO 12` (`DIR1`) or `GPIO 15` (`PWM2`) strapping pin pulled at boot | Unplug `DIR1` / `PWM2` during upload, or verify your motor driver doesn't pull `GPIO 12` `HIGH` at power-up. |
| Serial Monitor shows gibberish characters (`⸮⸮x⸮`) | Wrong baud rate | Set Serial Monitor baud rate to **`115200`**. |

---

## Repository Structure

```text
mrc-s1/
├── assets/
│   └── sensor-layout.jpg # Crossed-beam VL53L0X sensor layout visual
├── src/
│   └── main.cpp          # Complete robot firmware + built-in hardware test loops
├── include/              # Optional header files (PlatformIO convention)
├── lib/                  # Optional local libraries (PlatformIO convention)
├── test/                 # Optional unit tests (PlatformIO convention)
├── platformio.ini        # Board, framework, baud rate & library dependencies
└── readme.md             # This documentation
```

---

## Contributing & License

Pull requests, hardware wiring photos, PCB schematics, and tuning improvements are welcome! If you build your own **MRC-S1** sumo robot, feel free to fork the repository and open an issue to share your build or ask questions.

- **Repository:** [github.com/myrobocomp/mrc-s1](https://github.com/myrobocomp/mrc-s1)
- **Demo Video (How It Works):** [Watch on Instagram Reels](https://www.instagram.com/reel/DgkWhRFysij)
- **Instagram:** [@mrc.components](https://www.instagram.com/mrc.components/)
- **YouTube:** [@MyRoboComp](https://www.youtube.com/@MyRoboComp)
