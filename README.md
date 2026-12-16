# LFR-Code-and-diagram
# STM32 High-Speed Line Follower Robot (LFR) Firmware - V3.0

A competition-grade, high-speed Line Follower Robot (LFR) firmware built for the **STM32F103C8T6 (BluePill)** microcontroller. Designed for complex racing arenas featuring sharp curves, acute angles, inverse (white-on-black) sections, and solid black finish boxes.

---

## Key Features

- **3 Independent PID Modes (Flash-Saved):** Switch instantly between `Mode 1 (Slow/Safe)`, `Mode 2 (Balanced)`, and `Mode 3 (Fast/Race)`. Each mode stores its own Base Speed, Max Speed, Turn Speed, Kp, Kd, Ki, U-Turn Timeout, and T-Stop Timeout.
- **Arc-Sensor Optimized Auto Inverse Detection:** Automatically transitions between **Black-on-White** and **White-on-Black** track sections using hysteresis and inner-side sensor checks tailored for arc-shaped 14-channel sensor arrays.
- **Reliable Ending Box Stop + Reverse Brake:** Differentiates solid black finish boxes (`>= 12` sensors with no white line in the center) from inverse sections, creeps forward to verify, and applies an instant reverse brake (`-120 PWM`) to stop cleanly inside the box.
- **On-Board OLED UI & Live Tuning:** Full interactive menu on a `0.96" I2C OLED (SSD1306)` controlled via 4 tactile buttons—no PC required at the track.
- **STM32 HAL Flash Storage:** Permanently saves all 3 PID profiles, active mode, and 14-channel sensor calibration thresholds to the last 1KB page of internal Flash (`0x0800FC00`).
- **20 kHz Ultrasonic Motor PWM:** Eliminates audible motor whine and delivers smooth torque control.
- **Built-in Diagnostics & Auto Calibration:**
  - 3-stage rotational sweep calibration.
  - Real-time 14-bar reflectance graph with weighted position (`P`), active sensor count (`S`), and `[NRM]/[INV]` status indicator.
  - Standalone motor direction and turn test utility.

---

## Hardware Requirements

- **MCU:** STM32F103C8T6 (BluePill)
- **Sensor Array:** 14-Channel Analog IR Sensor Array (Arc-shaped or straight) with 16-Channel Multiplexer (CD74HC4067)
- **Motor Driver:** Dual H-Bridge (e.g., TB6612FNG, DRV8833, or Cytron MDD10A) supporting 20 kHz PWM
- **Display:** 0.96" I2C OLED (SSD1306 128x64)
- **User Interface:** 4x Push Buttons (Active-LOW), 1x Active Buzzer, 2x Status LEDs

---

## Hardware Pin Mapping

| Subsystem | Function | STM32 Pin | Notes |
| :--- | :--- | :---: | :--- |
| **Buttons** | BTN1 (UP / +) | `PA8` | Internal Pull-up (Active-LOW) |
| | BTN2 (DOWN / -) | `PB15` | Internal Pull-up (Active-LOW) |
| | BTN3 (ENTER / Select) | `PB14` | Internal Pull-up (Active-LOW) |
| | BTN4 (BACK / E-Stop) | `PB12` | Internal Pull-up (Active-LOW) |
| **Motors (20kHz)** | Left FWD (`PWM_L1`) | `PA0` | 8-bit PWM (0–255) |
| | Left REV (`PWM_L2`) | `PA1` | 8-bit PWM (0–255) |
| | Right FWD (`PWM_R1`) | `PB8` | 8-bit PWM (0–255) |
| | Right REV (`PWM_R2`) | `PB9` | 8-bit PWM (0–255) |
| **14-Ch Sensor Mux** | `S0`, `S1`, `S2`, `S3` | `PA2`, `PA3`, `PA4`, `PA5` | Multiplexer Select Lines |
| | `SIG_PIN` | `PA6` | 12-bit ADC Input (0–4095) |
| **OLED Display** | `SCL` / `SDA` | `PB6` / `PB7` | Hardware I2C1 (400 kHz) |
| **Indicators** | Buzzer | `PB13` | Active HIGH |
| | Line Detect LED | `PC14` | ON when line detected |
| | Status / Inverse LED | `PC13` | ON during off-line / inverse / stop |

---

## Default PID Profiles

| Parameter | Mode 1 (Slow/Safe) | Mode 2 (Balanced) | Mode 3 (Fast/Race) |
| :--- | :---: | :---: | :---: |
| **Base Speed** | `115` | `145` | `185` |
| **Max Speed** | `190` | `230` | `255` |
| **Turn Speed** | `130` | `155` | `185` |
| **Kp Gain** | `3.2` | `4.0` | `5.2` |
| **Kd Gain** | `7.0` | `9.5` | `13.0` |
| **Ki Gain** | `0.0` | `0.0` | `0.0` |
| **U-Turn (ms)** | `160` | `135` | `100` |
| **T-Stop (ms)** | `40` | `35` | `30` |

---

## On-Board Menu Structure

1. **Start Follow:** Arms motors and begins autonomous line following. Press `BTN4 (BACK)` anytime for an immediate emergency stop.
2. **Select Mode:** Choose and save the active PID profile (`Mode 1`, `Mode 2`, or `Mode 3`).
3. **PID & Turn Tune:** Live-edit all 8 parameters for the currently active mode. Hold `UP/DOWN` for fast auto-repeat. Saves automatically to Flash on exit.
4. **Calibrate Sensors:** Place the robot over the track line and press `BTN3`. The robot sweeps Left-Right-Center, computes midpoint thresholds for all 14 sensors, and saves them to Flash.
5. **Sensor Graph:** Live 14-bar visualizer showing normalized reflectance, weighted position (`P`), active sensor count (`S`), and `[NRM]`/`[INV]` state.
6. **Motor Test:** Quick forward and Left/Right pivot test to verify motor wiring before a run.

---

## Installation & Flashing

1. Install **Arduino IDE** and add the **STM32duino** board package (`STM32 MCU based boards`).
2. Install the **U8g2** library (`U8g2lib.h`) via the Arduino Library Manager.
3. Select the following board settings:
   - **Board:** `Generic STM32F1 series`
   - **Board part number:** `BluePill F103C8`
   - **Upload method:** `STLink` (or `STM32CubeProgrammer (SWD)` / `HID Bootloader`)
4. Open the `.ino` firmware file, compile, and upload to your BluePill.
5. On first boot, run **`4. Calibrate Sensors`** over your track before starting a run.

---

## License

This project is open-source and available under the [MIT License](LICENSE).
