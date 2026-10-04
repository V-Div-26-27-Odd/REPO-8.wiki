# ED-1 Worksheet: Problem Definition and Market Research

## A. Market Research (Existing Products)
*(Upload your pictures of existing calendars here by dragging and dropping the image files directly into this editor.)*

**Product 1: Standard Digital Desk Calendar**
*   **Specifications:** LCD display, requires manual leap year adjustment, powered by AA or coin-cell chemical batteries. 
*   **Limitations:** Lacks network connectivity, requires manual intervention, uses hazardous batteries.

**Product 2: Smart Display / Network Clock**
*   **Specifications:** Wi-Fi enabled, automatic time synchronization, mains powered.
*   **Limitations:** Expensive, closed-source hardware, cannot be easily integrated with custom mechatronic prototypes.

---

## B. Problem Definition Parameters

### 1. Objectives
*   To eliminate the need for manual date adjustment and hazardous chemical backup batteries (RTCs).
*   To achieve continuous, highly accurate time synchronization using internet time servers.
*   To safely and ergonomically house the institutional modular electronics kit (160mm x 150mm x 60mm).
*   To provide a clear, modern digital readout of the day, date, month, and auxiliary data (e.g., local weather).

### 2. Functions (Designer Perspective)
*   **Process Data:** Extract Network Time Protocol (NTP) data via the ESP32 Wi-Fi module.
*   **Display Output:** Render the synchronized temporal and environmental data on a digital screen.
*   **House Components:** Structurally support and ventilate the centralized electronic control circuits.

### 3. Constraints
*   **Geometric:** The internal chassis strictly must accommodate the 160x150x60mm provided modular kit without compressing cables.
*   **Connectivity:** The system is constrained to operating environments with a stable 2.4GHz Wi-Fi network.
*   **Manufacturing:** The outer shell must be optimized for 3D printing and rapid prototyping within the campus facilities.

---

## C. Final Problem Definition
To design, fabricate, and program a network-synchronized mechatronic perpetual calendar utilizing an ESP32 microcontroller architecture. The prototype must autonomously track and update the date without manual user intervention or chemical battery backups, while physically integrating a standardized 160x150x60mm modular electronics kit within a safely ventilated, 3D-printable custom enclosure.