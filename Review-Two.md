# Review Two

The following images document the CAD models and components for the perpetual calendar.

## Full Assembly
![Full Assembly]
<img width="1917" height="1198" alt="Screenshot 2026-11-12 100804" src="https://github.com/user-attachments/assets/bff60861-b44c-44da-8f4f-898348196efc" />


## Stepper Motor
![Stepper Motor]
<img width="1917" height="1198" alt="Screenshot 2026-11-12 100757" src="https://github.com/user-attachments/assets/a51c36cd-1495-4e63-a78e-36223e9f1383" />


## Ring Gear
![Ring Gear]
<img width="1917" height="1198" alt="Screenshot 2026-11-12 100750" src="https://github.com/user-attachments/assets/9c8e2f93-4f10-4114-8b29-5fe905e83a28" />


## Planet Carrier
![Planet Carrier]
<img width="1917" height="1198" alt="Screenshot 2026-11-12 100744" src="https://github.com/user-attachments/assets/f20fe940-f4a2-4075-902a-a16ab64b8af3" />


## Planet Gear
![Planet Gear]
<img width="1917" height="1198" alt="Screenshot 2026-11-12 100738" src="https://github.com/user-attachments/assets/5a2205c3-434b-4188-b84e-be5b87bb6c94" />


## Spur Gear (12 teeth)
![Spur Gear 12 teeth]
<img width="1912" height="1195" alt="Screenshot 2026-11-12 100731" src="https://github.com/user-attachments/assets/57805153-3556-4ff6-b598-850a6d8a119a" />


## Screws
![Screws]
<img width="1917" height="1198" alt="Screenshot 2026-11-12 100709" src="https://github.com/user-attachments/assets/961026ea-09e8-4d69-ae2c-cdb96614c1ed" />


## Removable Base
![Removable Base]
<img width="1917" height="1198" alt="Screenshot 2026-11-12 100703" src="https://github.com/user-attachments/assets/315f3928-d897-4016-89ea-3e9f1aa84b7f" />


## Main Body
![Main Body]
<img width="1917" height="1198" alt="Screenshot 2026-11-12 100656" src="https://github.com/user-attachments/assets/dd6f92b9-adc5-4d00-8e02-23091fef46b9" />
## Circuit Diagram
![Circuit Diagram]
<img width="1917" height="1198" alt="Screenshot 2026-11-12 100546" src="https://github.com/user-attachments/assets/76b0d3ab-7edc-4f40-a0cf-7f2e121f2c21" />

## Bill of Materials

| Sr. No. | Component Name | Specification | Quantity |
| :--- | :--- | :--- | :--- |
| 1 | ESP32 Development board | ESP32-WROOM-32, 30 pin | 1 |
| 2 | TFT LCD display | 2.8 inch SPI, ILI9341, 240x320 | 1 |
| 3 | Stepper Motor | 28BYJ-48, 5V | 1 |
| 4 | Motor Driver | ULN2003 Driver Board | 1 |
| 5 | RTC Module | DS3231 high-precision RTC | 1 |
| 6 | Homing Sensor | Micro limit switch / A3144 | 1 |
| 7 | Tactile Push buttons | 6mm tact switches | 4 |
| 8 | USB-C Connector | USB-C Breakout | 1 |
| 9 | Power Adapter | 5V, 2A DC Adapter | 1 |
| 10 | Bread board | Circuit prototyping | 1 |
| 11 | Jumper wires | Male to Male / Female | 1 Set |
| 12 | Perfboard | Permanent Assembly | 1 |
| 13 | Capacitor | 1000 uF, 16V | 1 |

![BIM]
<img width="950" height="760" alt="image" src="https://github.com/user-attachments/assets/f2447cf0-f7c8-4dbe-961f-ee12804402c4" />


## Cost Breakdown

| Component | Quantity | Estimated Price (INR) |
| :--- | :--- | :--- |
| ESP32 WROOM-32 Board | 1 | 280-490 |
| 2.8 inch SPI TFT LCD (ILI9341) | 1 | 1,000-1,300 |
| 3.4 inch TFT LCD Display | 1 | 1,000-1,300 |
| 28BYJ-48 Stepper Motor + ULN2003 Driver | 1 | 120-160 |
| DS3231 High-Precision RTC Module | 1 | 240-290 |
| Microswitch / Hall-Effect Homing Sensor | 1 | 30-50 |
| Tactile Push Buttons (4-pack) | 4 | 20-40 |
| 5V 2A Power Adapter / USB-C Breakout | 1 | 150-200 |
| Breadboard, Jumper Wires & Perfboard | 1 Set | 100-150 |
| **Total Estimated Budget** | | **~1,940-2,680** |
![Cost Estimation]
<img width="1002" height="837" alt="image" src="https://github.com/user-attachments/assets/7cd14110-c2f3-4d92-824e-09f2bab9f09f" />

## System Architecture & Flowchart

Start -> Initialize System -> Get Time -> Display Calendar

(Splits into Dual-Core Parallel Processing)

Core 0: Connectivity & UI
- Maintain Wi-Fi Connection
- Sync with NTP (every 24h)
- Handle Buttons
- Refresh TFT Display

Core 1: Actuation & Sensing
- Check Homing Sensor -> Index Position Reached?
- Operate Stepper Motor (Day/Night Function)
- Update Display with New Date
![Flow chart]
<img width="606" height="787" alt="image" src="https://github.com/user-attachments/assets/a298b2c1-1d06-40c2-9048-d25b774ddb78" />
