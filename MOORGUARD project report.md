# MOORGUARD — Vessel Mooring Line Load & Snap-Risk Monitor

### Technical Project Report

**Team Members:**

| Name | Roll Number | 
| ----- | ----- | 
| M. Harshith Kumar | 2620030453 | 
| SB Praveen Kumar | 2620080019 | 
| K. Eshanth | 2620030492 | 

## 1. Abstract & Executive Summary

**MOORGUARD** is an embedded tension- and shock-monitoring system designed to measure pulling or mooring line loads up to **5.0 kg** using an **ESP32** microcontroller paired with an **HX711** 24-bit load cell amplifier and a **5 kg load cell**. To support continuous monitoring and early hazard awareness, the system applies signal smoothing, tracks peak recorded load, detects abrupt single-step snap/shock surges, presents real-time metrics and status on a **0.96-inch SSD1306 OLED** display, indicates load states via **Green, Yellow, and Red LEDs**, and activates an **active-low buzzer** alarm at loads of **2.0 kg and above**. Interactive calibration and zeroing are supported over USB serial at **115200 baud**, with calibration factors persisted in ESP32 non-volatile memory (`Preferences`).

## 2. Problem Statement & Motivation

Mooring and towing lines experience dynamic forces caused by wind gusts, wave motion, currents, and vessel shifting. Excessive steady tension or sudden snap loads can degrade line integrity or create hazardous operating conditions if unnoticed. A compact, real-time monitoring node that combines smoothed load measurement, shock-jump detection, clear visual and audible indicators, and persistent calibration provides a practical prototype for low-load benchtop/scale-model tension testing and mooring risk awareness.

## 3. System Architecture & Functional Overview

The system operates as a closed-loop embedded measurement and alerting node centered on the **ESP32**:

1. **Sensor Acquisition & Conditioning:** A **5 kg load cell** converts mechanical tension into a differential analog signal, which is amplified and digitized by the **HX711** module interfaced via `DT` (GPIO 19) and `SCK` (GPIO 18).

2. **Signal Processing & State Logic:** Incoming readings are smoothed to reduce noise while tracking **peak load**. Between samples/updates, the firmware checks for sudden **snap/shock jumps** exceeding **20% of full scale (`1.0 kg` out of `5.0 kg`)** in a single step.

3. **User & Operator Feedback:**

   * **OLED Display (`SSD1306`, I2C `0x3C`):** Displays real-time load measurements, peak/status information, and operating state over I2C (`SDA` on GPIO 23, `SCL` on GPIO 22).

   * **LED Indicators:** **Green**, **Yellow**, and **Red** LEDs (current-limited through **220 Ω** resistors) communicate load zones.

   * **Audible Alarm:** A **3-pin active buzzer** configured as **Active LOW** on GPIO 5 pulses when load reaches **≥ 2.0 kg** or during a latched snap-event alert.

4. **Calibration & Non-Volatile Storage:** Users interact via the **Serial Monitor (115200 baud)** to tare (`t`) and calibrate (`c <known_weight_kg>`), saving calibration data in ESP32 `Preferences` so it persists across power cycles.

## 4. Hardware Components & Pin Mapping

### 4.1 Bill of Materials (Hardware Used)

* **ESP32 Microcontroller**

* **5 kg Load Cell**

* **HX711 Load Cell Amplifier Module**

* **0.96-inch OLED Display** (`SSD1306`, I2C address `0x3C`)

* **3-Pin Active Buzzer Module** (configured as Active LOW in code)

* **Status LEDs** (Green, Yellow, Red)

* **220 Ω Resistors**

* **Breadboard**

* **Jumper Wires**

* **Header Pins**

### 4.2 Pin Connection Table

| Component | Pin / Signal | ESP32 GPIO | Notes | 
| ----- | ----- | ----- | ----- | 
| HX711 Module | `DT` (Data) | GPIO 19 | Serial data output from HX711 | 
| HX711 Module | `SCK` (Clock) | GPIO 18 | Serial clock input to HX711 | 
| 0.96" OLED Display | `SDA` | GPIO 23 | I2C data line (address `0x3C`) | 
| 0.96" OLED Display | `SCL` | GPIO 22 | I2C clock line (address `0x3C`) | 
| 3-Pin Active Buzzer | Signal (`IN`) | GPIO 5 | Configured as **Active LOW** in code | 
| Green LED | Anode (via `220 Ω` resistor) | GPIO 25 | Safe / normal zone indicator (up to `1.0 kg`) | 
| Yellow LED | Anode (via `220 Ω` resistor) | GPIO 27 | Warning zone indicator (`1.5 kg` to `< 2.0 kg`) | 
| Red LED | Anode (via `220 Ω` resistor) | GPIO 26 | Danger / high-load / snap alert indicator | 

## 5. Load Thresholds, Snap Detection & Alert Logic

### 5.1 Load Zones & Indicators

| Load Condition | Threshold Range | LED & Buzzer Behavior | Operational Meaning | 
| ----- | ----- | ----- | ----- | 
| **Safe / Normal** | `< 1.5 kg` (Green LED active up to `1.0 kg`) | **Green LED** (up to `1.0 kg`), buzzer off | Normal mooring/pulling load within safe operating range | 
| **Warning** | `1.5 kg` to `< 2.0 kg` | **Yellow LED** active, buzzer off | Elevated tension caution; monitor line closely | 
| **Danger / High Load** | `>= 2.0 kg` | **Red LED** active + **Active-LOW Buzzer** pulsing | High-load threshold exceeded; immediate attention required | 

### 5.2 Snap / Shock Jump Detection

* **Trigger Condition:** A sudden single-step load jump greater than **20% of the `5.0 kg` capacity (`> 1.0 kg`)**.

* **Alert Hold Behavior:** Flags a shock/snap event and holds the high-load alert state for **3 seconds**.

## 6. Calibration & Serial Command Procedure

1. Connect the **ESP32** to a computer via USB and open the **Serial Monitor** at **115200 baud**.

2. Ensure no load is applied to the load cell, then send **`t`** to **tare / zero** the scale baseline.

3. Place a known reference mass on the load cell (for example, `1.000 kg`) and send **`c 1.000`** to compute and store the calibration factor in ESP32 non-volatile memory (`Preferences`).

## 7. Testing, Limitations & Future Scope

* **Benchtop Verification Checklist:**

  * Verify zero drift and repeatability after sending `t` and saving calibration with `c <weight>`.

  * Test transitions across `< 1.0 kg`, `1.0 kg`–`< 1.5 kg`, `1.5 kg`–`< 2.0 kg`, and `>= 2.0 kg` to confirm LED states, OLED readouts, and active-low buzzer pulsing.

  * Apply a rapid load step exceeding `1.0 kg` (`> 20%` of `5.0 kg`) to confirm snap detection and the **3-second** high-load alert hold.

* **Current Scope & Limitations:** Designed as a **5.0 kg** rated load-cell prototype; real-world marine deployments would require marine-grade enclosures, higher-capacity load cells/shackles, and environmental protection suited to saltwater exposure.

* **Future Enhancements:** Add data logging (SD card or Wi-Fi/MQTT telemetry), configurable threshold profiles for different line ratings, and visual/audible event counters for snap occurrences.
