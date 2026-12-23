# S2G05
# MOORGUARD — Vessel Mooring Line Load & Snap-Risk Monitor

## Project Description
**MOORGUARD** is an embedded load-monitoring system built on an **ESP32** microcontroller and an **HX711** load cell amplifier to measure mooring/pulling tension up to **5.0 kg**. It smooths incoming sensor readings, tracks peak load, detects sudden snap/shock jumps, displays real-time load and status on a **0.96-inch SSD1306 OLED** display, indicates safety zones using **Green, Yellow, and Red LEDs**, and triggers an active-low **buzzer** alarm at **2.0 kg** and above.

## Team Members
| Name | Roll Number |
| :--- | :--- |
| M. Harshith Kumar | 2620030453 |
| SB Praveen Kumar | 2620080019 |
| K. Eshanth | 2620030492 |

## Hardware Components Used
- **ESP32 Microcontroller**
- **5 kg Load Cell**
- **HX711 Load Cell Amplifier Module**
- **0.96-inch OLED Display** (`SSD1306`, I2C address `0x3C`)
- **3-Pin Active Buzzer Module** (configured as Active LOW in code)
- **Status LEDs** (Green, Yellow, Red)
- **220 Ω Resistors**
- **Breadboard**
- **Jumper Wires**
- **Header Pins**

## Pin Connections
| Component | Pin / Signal | ESP32 GPIO |
| :--- | :--- | :--- |
| HX711 Module | `DT` (Data) | GPIO 19 |
| HX711 Module | `SCK` (Clock) | GPIO 18 |
| 0.96" OLED Display | `SDA` | GPIO 23 |
| 0.96" OLED Display | `SCL` | GPIO 22 |
| 3-Pin Active Buzzer | Signal (`IN`) | GPIO 5 |
| Green LED | Anode (via `220 Ω` resistor) | GPIO 25 |
| Yellow LED | Anode (via `220 Ω` resistor) | GPIO 27 |
| Red LED | Anode (via `220 Ω` resistor) | GPIO 26 |

## Load Thresholds & Alert Behavior
- **Safe / Normal (`< 1.5 kg`, Green LED up to `1.0 kg`):** Normal mooring load monitoring.
- **Warning (`1.5 kg` to `< 2.0 kg`, Yellow LED):** Elevated load caution.
- **Danger / High Load (`>= 2.0 kg`, Red LED + Buzzer):** High tension alert; buzzer pulses when load is `>= 2.0 kg`.
- **Snap / Shock Detection:** A sudden single-step jump greater than **20% of `5.0 kg` (`1.0 kg`)** flags a shock event and holds the high-load alert state for **3 seconds**.

## Calibration & Serial Commands
1. Connect the ESP32 via USB and open the **Serial Monitor** at **115200 baud**.
2. Send `t` (with no load on the sensor) to **tare / zero** the scale.
3. Place a known reference weight (e.g., `1.000 kg`) and send `c 1.000` to calibrate and save the factor in ESP32 non-volatile memory (`Preferences`).

# MOORGUARD — Vessel Mooring Line Load & Snap-Risk Monitor

## Project Description
**MOORGUARD** is an embedded load-monitoring system built on an **ESP32** microcontroller and an **HX711** load cell amplifier to measure mooring/pulling tension up to **5.0 kg**. It smooths incoming sensor readings, tracks peak load, detects sudden snap/shock jumps, displays real-time load and status on a **0.96-inch SSD1306 OLED** display, indicates safety zones using **Green, Yellow, and Red LEDs**, and triggers an active-low **buzzer** alarm at **2.0 kg** and above.

## Team Members
| Name | Roll Number |
| :--- | :--- |
| M. Harshith Kumar | 2620030453 |
| SB Praveen Kumar | 2620080019 |
| K. Eshanth | 2620030492 |

## Hardware Components Used
- **ESP32 Microcontroller**
- **5 kg Load Cell**
- **HX711 Load Cell Amplifier Module**
- **0.96-inch OLED Display** (`SSD1306`, I2C address `0x3C`)
- **3-Pin Active Buzzer Module** (configured as Active LOW in code)
- **Status LEDs** (Green, Yellow, Red)
- **220 Ω Resistors**
- **Breadboard**
- **Jumper Wires**
- **Header Pins**

## Pin Connections
| Component | Pin / Signal | ESP32 GPIO |
| :--- | :--- | :--- |
| HX711 Module | `DT` (Data) | GPIO 19 |
| HX711 Module | `SCK` (Clock) | GPIO 18 |
| 0.96" OLED Display | `SDA` | GPIO 23 |
| 0.96" OLED Display | `SCL` | GPIO 22 |
| 3-Pin Active Buzzer | Signal (`IN`) | GPIO 5 |
| Green LED | Anode (via `220 Ω` resistor) | GPIO 25 |
| Yellow LED | Anode (via `220 Ω` resistor) | GPIO 27 |
| Red LED | Anode (via `220 Ω` resistor) | GPIO 26 |

## Load Thresholds & Alert Behavior
- **Safe / Normal (`< 1.5 kg`, Green LED up to `1.0 kg`):** Normal mooring load monitoring.
- **Warning (`1.5 kg` to `< 2.0 kg`, Yellow LED):** Elevated load caution.
- **Danger / High Load (`>= 2.0 kg`, Red LED + Buzzer):** High tension alert; buzzer pulses when load is `>= 2.0 kg`.
- **Snap / Shock Detection:** A sudden single-step jump greater than **20% of `5.0 kg` (`1.0 kg`)** flags a shock event and holds the high-load alert state for **3 seconds**.

## Calibration & Serial Commands
1. Connect the ESP32 via USB and open the **Serial Monitor** at **115200 baud**.
2. Send `t` (with no load on the sensor) to **tare / zero** the scale.
3. Place a known reference weight (e.g., `1.000 kg`) and send `c 1.000` to calibrate and save the factor in ESP32 non-volatile memory (`Preferences`).

