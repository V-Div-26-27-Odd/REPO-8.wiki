# ED-3 Worksheet: Pugh Decision Matrix and Scoring Justification

## 1. Need Statement and Evaluation Objectives
The fundamental need statement for this engineering exploration project is to design and manufacture a mechatronic perpetual calendar that autonomously tracks and updates the date without manual user intervention or reliance on hazardous chemical battery backups. To quantitatively evaluate the four conceptual designs generated in the previous phase, specific objectives have been extracted from this need statement and assigned meaningful weights on a scale of one to ten. [insert footnote 1 here] Safety is established as the most critical objective with a weight of nine, as the device must operate safely within a domestic or academic environment without leaking battery acid. [insert footnote 2 here] Ease of use is assigned a weight of seven to ensure the final product requires minimal manual calibration. Both the use of standard mechatronic parts and the overall manufacturing cost are given a weight of six to reflect the constraints of the institutional modular kit. Finally, portability is assigned a weight of five, as the calendar is primarily intended to be a stationary desktop device rather than a mobile unit. [insert footnote 3 here]

## 2. Conceptual 2D Sketches
*(Upload the scanned image files of your four conceptual 2D sketches directly into this space to provide immediate visual context for the evaluators reading the decision matrix below.)*

## 3. Pugh Decision Matrix
The Pugh decision matrix acts as a mathematical evaluation tool to select the optimal mechatronic architecture. [insert footnote 4 here] The calculations below have been independently verified: Design 3 achieves a positive score of 22 against a negative score of 11, resulting in the highest net total of 11, mathematically confirming the ESP32 network architecture as the winning concept. 

| Design Objectives[cite: 22] | Weights[cite: 22] | Design 1[cite: 22] | Design 2[cite: 22] | Design 3[cite: 22] | Design 4[cite: 22] |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Safety[cite: 22] | 9[cite: 22] | s[cite: 22] | s[cite: 22] | +[cite: 22] | s[cite: 22] |
| Ease of use[cite: 22] | 7[cite: 22] | s[cite: 22] | +[cite: 22] | +[cite: 22] | +[cite: 22] |
| Portability[cite: 22] | 5[cite: 22] | s[cite: 22] | s[cite: 22] | -[cite: 22] | s[cite: 22] |
| Use of standard parts[cite: 22] | 6[cite: 22] | s[cite: 22] | +[cite: 22] | +[cite: 22] | +[cite: 22] |
| Cost[cite: 22] | 6[cite: 22] | s[cite: 22] | -[cite: 22] | -[cite: 22] | -[cite: 22] |
| **Score (+)**[cite: 22] | | **0**[cite: 22] | **13**[cite: 22] | **22**[cite: 22] | **13**[cite: 22] |
| **Score (-)**[cite: 22] | | **0**[cite: 22] | **6**[cite: 22] | **11**[cite: 22] | **6**[cite: 22] |
| **Total**[cite: 22] | | **0**[cite: 22] | **7**[cite: 22] | **11**[cite: 22] | **7**[cite: 22] |

## 4. Justification for the Scores Given

| Design No.[cite: 21] | Objective[cite: 21] | Score Allocated[cite: 21] | Justification for the Score[cite: 21] |
| :--- | :--- | :--- | :--- |
| **1**[cite: 21] | Safety[cite: 21] | s[cite: 21] | Serves as the fundamental baseline datum for all comparative measurements in the Pugh chart.[cite: 21] |
| | Ease of use[cite: 21] | s[cite: 21] | Serves as the fundamental baseline datum for all comparative measurements in the Pugh chart.[cite: 21] |
| | Portability[cite: 21] | s[cite: 21] | Serves as the fundamental baseline datum for all comparative measurements in the Pugh chart.[cite: 21] |
| | Use of standard parts[cite: 21] | s[cite: 21] | Serves as the fundamental baseline datum for all comparative measurements in the Pugh chart.[cite: 21] |
| | Cost[cite: 21] | s[cite: 21] | Serves as the fundamental baseline datum for all comparative measurements in the Pugh chart.[cite: 21] |
| **2**[cite: 21] | Safety[cite: 21] | s[cite: 21] | Retains chemical backup batteries, offering no safety enhancement over the baseline.[cite: 21] |
| | Ease of use[cite: 21] | +[cite: 21] | Automates calendar tracking through RTC hardware, reducing manual inputs.[cite: 21] |
| | Portability[cite: 21] | s[cite: 21] | Operates independently of external networks, mirroring the baseline model.[cite: 21] |
| | Use of standard parts[cite: 21] | +[cite: 21] | Integrates standard I2C communication protocols for reliable data transfer.[cite: 21] |
| | Cost[cite: 21] | -[cite: 21] | Procurement of dedicated RTC hardware increases overall component expenses.[cite: 21] |
| **3**[cite: 21] | Safety[cite: 21] | +[cite: 21] | Eliminates hazardous chemical batteries by relying on internet time servers.[cite: 21] |
| | Ease of use[cite: 21] | +[cite: 21] | Completely automates temporal synchronisation via Network Time Protocol.[cite: 21] |
| | Portability[cite: 21] | -[cite: 21] | Strictly requires a continuous Wi-Fi connection to function correctly.[cite: 21] |
| | Use of standard parts[cite: 21] | +[cite: 21] | Implements globally recognised wireless communication standards.[cite: 21] |
| | Cost[cite: 21] | -[cite: 21] | ESP32 chip and multi-sensor displays significantly raise manufacturing costs.[cite: 21] |
| **4**[cite: 21] | Safety[cite: 21] | s[cite: 21] | Relies on standard hardware power cycles with no specific safety upgrades.[cite: 21] |
| | Ease of use[cite: 21] | +[cite: 21] | Simplifies user interaction using matrix keypads and standard libraries.[cite: 21] |
| | Portability[cite: 21] | s[cite: 21] | Functions as a standalone local device without network restrictions.[cite: 21] |
| | Use of standard parts[cite: 21] | +[cite: 21] | Utilises standard C programming libraries and pre-programmed EEPROM.[cite: 21] |
| | Cost[cite: 21] | -[cite: 21] | Additional interface hardware components elevate the final prototype cost.[cite: 21] |