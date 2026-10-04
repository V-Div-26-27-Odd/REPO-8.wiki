# ED-2 Worksheet: Morphological Chart and Concept Sketches

## 1. Functional Analysis
To engineer a robust mechatronic system, it is necessary to distinctly separate the functional expectations of the end-user from the complex technical actuations required by the design engineer. [insert footnote 1 here] The following matrix systematically identifies the nineteen core functions of the perpetual calendar, directly contrasting the simple user interface requirements against the corresponding mechatronic processing, sensor calibration, and mechanical actuation tasks that must occur within the internal chassis. 

| Serial No. | Functions from User Perspective | Functions from Designer Perspective |
| :--- | :--- | :--- |
| 1 | display the current date[cite: 17] | actuate stepper motors to position physical dials correctly[cite: 17] |
| 2 | display the day of the week[cite: 17] | process Zeller's congruence algorithm to drive the day indicator[cite: 17] |
| 3 | month selection[cite: 17] | process physical rotary encoder signals to navigate month arrays[cite: 17] |
| 4 | year selection[cite: 17] | process tactile push-button inputs to increment or decrement the active year[cite: 17] |
| 5 | determines the correct date for the selected month and year[cite: 17] | restrict motor actuation beyond valid date ranges to prevent mechanical jamming[cite: 17] |
| 6 | leap year adjustment[cite: 17] | execute logic algorithms to automatically alter February's physical step count[cite: 17] |
| 7 | month end detection[cite: 17] | implement closed-loop sensor feedback to safely reset motor positions[cite: 17] |
| 8 | day and date matching[cite: 17] | utilise Hall effect sensors for absolute zero-position calibration upon startup[cite: 17] |
| 9 | previous month navigation[cite: 17] | reverse motor polarity to physically rotate mechanical dials backwards[cite: 17] |
| 10 | next month navigation[cite: 17] | initiate forward motor actuation for advancing the mechanical display[cite: 17] |
| 11 | previous year navigation[cite: 17] | process decrement signals safely within the microcontroller memory limits[cite: 17] |
| 12 | next year navigation[cite: 17] | maintain temporal data accuracy using a battery-backed real-time clock module[cite: 17] |
| 13 | compact design which occupies less space[cite: 17] | arrange concentric mechanical dials to minimise the overall physical footprint[cite: 17] |
| 14 | portable use[cite: 17] | select lightweight acrylic or foam board materials to reduce overall mass[cite: 17] |
| 15 | low maintenance operation[cite: 17] | regulate DC power supply to ensure sufficient torque and prevent motor stall[cite: 17] |
| 16 | easy to read display[cite: 17] | illuminate the mechanical viewing window using internal light emitting diodes[cite: 17] |
| 17 | error free date display[cite: 17] | implement optical sensors to perfectly align display elements with the outer casing[cite: 17] |
| 18 | long term usability[cite: 17] | mount all electronic and mechanical components securely on a rigid internal chassis[cite: 17] |
| 19 | easy date adjustment[cite: 17] | ensure smooth mechanical power transmission through carefully calculated gear ratios[cite: 17] |

## 2. Morphological Chart
The morphological matrix allows the design team to visualise the multiple physical and electronic pathways available to solve each isolated engineering sub-function. 

<img width="1482" height="478" alt="image" src="https://github.com/user-attachments/assets/762963db-2a26-45ed-ad10-394dd11bad90" />

## 3. Concept Design 

*(Upload the scanned image files of your four hand-drawn conceptual sketches directly into this space. Ensure that each team member's unique 2D sketch clearly reveals the internal mechanisms, such as gears, motors, and electronic boards, to the academic evaluators.)*

By combining the different physical means established in the morphological chart, four distinct conceptual architectures have been synthesised. [insert footnote 3 here] The matrix below details how each concept mathematically and mechanically addresses the primary sub-functions of the perpetual calendar, ranging from tactile incrementation loops to advanced network synchronisation protocols. 

| Serial No. | Subfunctions | Concept 1 | Concept 2 | Concept 3 | Concept 4 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | adjust the day[cite: 19] | Tactile push button increment[cite: 19] | Rotary encoder scroll selection[cite: 19] | Capacitive touch interface[cite: 19] | Matrix keypad direct entry[cite: 19] |
| 2 | adjust the date[cite: 19] | Microcontroller variable update[cite: 19] | RTC internal register overwrite[cite: 19] | Auto-sync via Wi-Fi module[cite: 19] | Potentiometer analog mapping[cite: 19] |
| 3 | adjust the month without error[cite: 19] | Software array boundary logic[cite: 19] | RTC integrated month tracking[cite: 19] | Network time server extraction[cite: 19] | Pre-programmed EEPROM lookup[cite: 19] |
| 4 | account for leap year[cite: 19] | Modulo 4 software algorithm[cite: 19] | DS3231 hardware compensation[cite: 19] | Cloud server automatic adjustment[cite: 19] | Standard C time library logic[cite: 19] |
| 5 | determine correct date for selected month and year[cite: 19] | Zeller's congruence calculation[cite: 19] | I2C bus data retrieval[cite: 19] | Network time protocol decoding[cite: 19] | Algorithm subroutine processing[cite: 19] |
| 6 | repeat the calender cycle[cite: 19] | Infinite software while loop[cite: 19] | Continuous RTC battery backup[cite: 19] | Periodic internet synchronisation[cite: 19] | Hardware timer interrupt[cite: 19] |
| 7 | provide easy resetting[cite: 19] | Hardware reset pin switch[cite: 19] | Software default state subroutine[cite: 19] | Remote web interface button[cite: 19] | Power supply cycle toggle[cite: 19] |

## 4. Function Tree

<img width="470" height="285" alt="image" src="https://github.com/user-attachments/assets/d18ce18f-06d8-447d-81da-4c8ca17424d7" />

The internal functional logic of the mechatronic calendar relies on a structured hierarchy to effectively partition the complex processing load. [insert footnote 4 here] The primary node of the mechatronic perpetual calendar branches into three vital operational arms[cite: 18]. The first arm handles taking user inputs, which further divides into the sub-tasks of adjusting the day, adjusting the date, and adjusting the month cleanly[cite: 18]. The central processing arm is responsible for doing the brain work, specifically configured to account for leap year algorithms and to determine the correct date[cite: 18]. Finally, the physical actuation arm is assigned to output and maintenance, which encompasses repeating the calendar cycle, providing easy resetting capabilities, and running the physical display mechanism for the end-user[cite: 18].