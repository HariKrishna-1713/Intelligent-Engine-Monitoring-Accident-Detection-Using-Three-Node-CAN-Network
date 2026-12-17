# Intelligent Engine Monitoring, Accident Detection and Dashboard Alert System

A three-node CAN network built on **LPC2129 (ARM7)** microcontrollers in Embedded C. One node monitors the engine, one watches for accidents, and one drives the dashboard.

## Contents
- [System Block Diagram](#system-block-diagram)
- [Features](#features)
- [Hardware Components Required](#hardware-components-required)
- [Pin Connections](#pin-connections)
- [CAN Messages](#can-messages)
- [Data Flow](#data-flow)
- [Dashboard LEDs](#dashboard-leds)
- [Output Demo](#output-demo)
- [Project Structure](#project-structure)
- [How to Run](#how-to-run)
- [Test Cases](#test-cases)
- [Limitations](#limitations)
- [Future Scope](#future-scope)

## System Block Diagram

![System block diagram](https://github.com/HariKrishna-1713/Intelligent-Engine-Monitoring-Accident-Detection-Using-Three-Node-CAN-Network/blob/main/Project_Images/System_Block_Diagram.png)

## Features
- Engine temperature measurement with a DS18B20 (1-Wire, 10-bit, CRC checked)
- Fuel percentage calculated from a fuel gauge through the on-chip ADC
- Movement and accident detection with an MMA7660 accelerometer (I²C), confirmed over 3 samples
- Warnings and readings on a 20×4 LCD and 8 LEDs
- Node supervision with a 3-second communication timeout
- Priority through CAN arbitration (accident warning has the lowest ID)

## Hardware Components Required
| Component | Qty | Used in |
|---|---|---|
| LPC2129 development board | 3 | All nodes |
| MCP2551 CAN transceiver | 3 | All nodes |
| DS18B20 temperature sensor | 1 | Node 1 |
| Fuel gauge | 1 | Node 1 |
| MMA7660 accelerometer | 1 | Node 2 |
| 20×4 LCD | 1 | Node 3 |
| LEDs | 8 | Node 3 |
| 120 Ω termination resistors | 2 | Both ends of the bus |
| CAN bus wires (CANH and CANL, twisted pair) | 1 pair | Connects all three nodes |
| Connecting (jumper) wires | As required | All nodes |

## Pin Connections
| Node | Signal | LPC2129 pin |
|---|---|---|
| All | CAN1 receive (RD1) | P0.25 (TD1 is a dedicated pin) |
| 1 | DS18B20 DQ (with pull-up, about 4.7 kΩ) | P0.10 |
| 1 | Fuel gauge output | P0.28 (AD0.1) |
| 2 | MMA7660 SCL / SDA | P0.2 / P0.3 |
| 3 | LCD D0-D7 | P0.0-P0.7 |
| 3 | LCD RS / RW / EN | P0.15 / P0.10 / P0.16 |
| 3 | LEDs (active low) | P0.21-P0.24, P1.27-P1.30 |

## CAN Messages
125 kbps, standard 11-bit identifiers.

| ID | Sender | Meaning | DLC | Data |
|---|---|---|---|---|
| `0x080` | Node 2 | Accident / movement warning | 1 | 0 = clear, 1 = accident, 2 = movement |
| `0x100` | Node 1 | Engine overheat (above 80 °C) | 1 | 0 = clear, 1 = active |
| `0x110` | Node 1 | Low fuel (below 15 %) | 1 | 0 = clear, 1 = active |
| `0x200` | Node 1 | Temperature and fuel | 3 | Bytes 0-1: temperature ×10, byte 2: fuel % |
| `0x700` | Node 1 | Node 1 status | 2 | Status, rolling counter |
| `0x701` | Node 2 | Node 2 status | 2 | Status, rolling counter |

## Data Flow

```mermaid
flowchart LR
    T["DS18B20"] -->|1-Wire| N1["Node 1<br/>LPC2129"]
    F["Fuel gauge"] -->|ADC| N1
    M["MMA7660"] -->|I2C| N2["Node 2<br/>LPC2129"]
    N1 -->|"0x100, 0x110, 0x200, 0x700"| BUS(("CAN bus<br/>125 kbps"))
    N2 -->|"0x080, 0x701"| BUS
    BUS --> N3["Node 3<br/>LPC2129"]
    N3 --> LCD["20x4 LCD"]
    N3 --> LED["8 LEDs"]
```

Each node connects to the bus through its own MCP2551 transceiver.

### Node 1: engine monitoring
```mermaid
flowchart TD
    A["Initialise ADC, CAN, DS18B20"] --> B["Read fuel ADC and calculate %"]
    B --> C["Read temperature"]
    C --> D{"Sensor read OK?"}
    D -->|No| E["Wait 1 s"] --> B
    D -->|Yes| F["Send 0x200: temperature and fuel"]
    F --> G["Send 0x100: overheat state"]
    G --> H["Send 0x110: low fuel state"]
    H --> I["Send 0x700: node status"] --> B
```

If the temperature read fails, Node 1 sends nothing for that cycle.

### Node 2: accident detection
```mermaid
flowchart TD
    A["Initialise I2C, MMA7660, CAN"] --> B["Read X, Y, Z"]
    B --> C["Classify: clear, movement or accident"]
    C --> D{"Same result 3 times?"}
    D -->|Yes| E["Update confirmed state"]
    D -->|No| F["Keep previous state"]
    E --> G["Send 0x080 on change, and repeat while a warning is active"]
    F --> G
    G --> H["Send 0x701 status about every 1 s"]
    H --> I["Wait 50 ms"] --> B
```

| Result | Condition (raw counts) |
|---|---|
| Accident | X or Y magnitude 18 or more, adjusted Z magnitude 12 or more, or adjusted Z -14 or less |
| Movement | X or Y magnitude 14 or more |
| Clear | None of the above |

Adjusted Z is the raw Z value + 18, so it reads about 0 when the board is flat.

### Node 3: dashboard
```mermaid
flowchart TD
    A["Initialise CAN, LCD, Timer1, LEDs"] --> B["Read all waiting CAN frames"]
    B --> C["Check 3 s node timeouts"]
    C --> D{"200 ms passed?"}
    D -->|No| B
    D -->|Yes| E["Update LCD line 1, line 2 and LEDs"] --> B
```

LCD line 2 shows one message, chosen in this order:

1. Accident alert
2. Node 1 and 2 offline
3. Node 1 offline
4. Node 2 offline
5. Movement warning
6. Overheat and low fuel
7. Engine overheat
8. Low fuel
9. Fuel percentage (normal)

## Dashboard LEDs
| Pin | Function |
|---|---|
| P0.21 | Valid temperature data |
| P0.22 | Engine overheat |
| P0.23 | Low fuel |
| P0.22 + P0.23 | Engine overheat and low fuel |
| P0.24 | Accident warning |
| P1.27 | Movement warning |
| P1.28 | Valid fuel data |
| P1.29 | Node 1 or Node 2 offline |
| P1.30 | Node 1 and Node 2 offline |

![LED functions](https://github.com/HariKrishna-1713/Intelligent-Engine-Monitoring-Accident-Detection-Using-Three-Node-CAN-Network/blob/main/Project_Images/LED_Indication_Block.png)

### Real Hardware Output
Photos of the Node 3 LCD on the board, in the same order as the demo above.

| Normal Operation | Low Fuel |
|---|---|
| <img src="https://github.com/HariKrishna-1713/Intelligent-Engine-Monitoring-Accident-Detection-Using-Three-Node-CAN-Network/blob/main/Project_Images/Normal_Operation.png" width="380" alt="Normal Operation"> | <img src="https://github.com/HariKrishna-1713/Intelligent-Engine-Monitoring-Accident-Detection-Using-Three-Node-CAN-Network/blob/main/Project_Images/Low_Fuel.png" width="380" alt="Low Fuel"> |

| Engine Overheat | Overheat + Low Fuel |
|---|---|
| <img src="https://github.com/HariKrishna-1713/Intelligent-Engine-Monitoring-Accident-Detection-Using-Three-Node-CAN-Network/blob/main/Project_Images/Engine_OverHeat.png" width="380" alt="Engine Overheat"> | <img src="https://github.com/HariKrishna-1713/Intelligent-Engine-Monitoring-Accident-Detection-Using-Three-Node-CAN-Network/blob/main/Project_Images/Hot%2BLow_Fuel.png" width="380" alt="Overheat + Low Fuel"> |

| Movement Warning | Accident Alert |
|---|---|
| <img src="https://github.com/HariKrishna-1713/Intelligent-Engine-Monitoring-Accident-Detection-Using-Three-Node-CAN-Network/blob/main/Project_Images/Movement_Warning.png" width="380" alt="Movement Warning"> | <img src="https://github.com/HariKrishna-1713/Intelligent-Engine-Monitoring-Accident-Detection-Using-Three-Node-CAN-Network/blob/main/Project_Images/Accident_Warning.png" width="380" alt="Accident Alert"> |

| Node 1 Offline | Node 2 Offline |
|---|---|
| <img src="https://github.com/HariKrishna-1713/Intelligent-Engine-Monitoring-Accident-Detection-Using-Three-Node-CAN-Network/blob/main/Project_Images/Node1.png" width="380" alt="Node 1 Offline"> | <img src="https://github.com/HariKrishna-1713/Intelligent-Engine-Monitoring-Accident-Detection-Using-Three-Node-CAN-Network/blob/main/Project_Images/Node2.png" width="380" alt="Node 2 Offline"> |

| Node 1 & 2 Offline |
|---|
| <img src="https://github.com/HariKrishna-1713/Intelligent-Engine-Monitoring-Accident-Detection-Using-Three-Node-CAN-Network/blob/main/Project_Images/Node1%262.png" width="380" alt="Node 1 & 2 Offline"> |

### Output Screens
One animation for each output of the dashboard.

| LED_ANIMATION |
|---|
| <img src="https://github.com/HariKrishna-1713/Intelligent-Engine-Monitoring-Accident-Detection-Using-Three-Node-CAN-Network/blob/main/Project_Images/LED_Animation.gif" alt="LED FUNCTIONS"> |

## Project Structure
| Files | Purpose |
|---|---|
| `Node1_Tx.c` | Engine monitoring application |
| `Node2_Tx.c` | Accident detection application |
| `Node3_Rx.c` | Dashboard application |
| `CAN.c`, `CAN.h`, `CAN_Defines.h` | CAN1 driver and message IDs |
| `ADC.c`, `ADC.h`, `ADC_Defines.h` | ADC driver |
| `DS18B20.c`, `DS18B20.h` | 1-Wire temperature driver |
| `MMA7660.C`, `MMA7660.h` | I²C and accelerometer driver |
| `LCD.c`, `LCD.h`, `LCD_Defines.h` | LCD driver |
| `delay.c`, `delay.h`, `types.h` | Delays and type definitions |

</details>

---

```
Intelligent-Engine_Monitoring-Accident-Detection-Using-Three-Node-CAN-Network/
│
├── Node1
|    ├── CAN_Defines.h
|    ├── CAN.h
|    ├── CAN.c
|    ├── types.h
|    ├── delay.h
|    ├── delay.c
|    ├── ADC_Defines.h
|    ├── ADC.h
|    ├── ADC.c
|    ├── DS18B20.h
|    ├── DS18B20.c
│    └── Node1_Tx.c
│
├── Node2
|    ├── CAN_Defines.h
|    ├── CAN.h
|    ├── CAN.c
|    ├── types.h
|    ├── delay.h
|    ├── delay.c
|    ├── MMA7600.h
|    ├── MMA7600.c
│    └── Node2_Tx.c
│
├── Node3
|    ├── CAN_Defines.h
|    ├── CAN.h
|    ├── CAN.c
|    ├── types.h
|    ├── delay.h
|    ├── delay.c
|    ├── LCD_Defines.h
|    ├── LCD.h
|    ├── LCD.c
│    └── Node3_Rx.c
│
├── Project_Images/
│   ├── Block_Diagram
│   └── Animated_Output_Images
```

</details>

---

## How to Run

### 1. Requirements
- Keil µVision with ARM7 (LPC21xx) support
- Flash Magic
- A serial (or USB-to-serial) cable for programming
- The hardware listed above

### 2. Get the code
```bash
git clone <your-repository-url>
cd <repository-folder>
```

### 3. Create one Keil project per node
1. Choose **Project > New µVision Project** and select **NXP > LPC2129**.
2. Accept the option to add the `Startup.s` file.
3. Add the files for that node:

| Node | Source files (`.c`) | Header files (`.h`) |
|---|---|---|
| 1 | `Node1_Tx.c`, `CAN.c`, `ADC.c`, `DS18B20.c`, `delay.c` | `CAN.h`, `CAN_Defines.h`, `ADC.h`, `ADC_Defines.h`, `DS18B20.h`, `delay.h`, `types.h` |
| 2 | `Node2_Tx.c`, `CAN.c`, `MMA7660.C`, `delay.c` | `CAN.h`, `CAN_Defines.h`, `MMA7660.h`, `delay.h`, `types.h` |
| 3 | `Node3_Rx.c`, `CAN.c`, `LCD.c`, `delay.c` | `CAN.h`, `CAN_Defines.h`, `LCD.h`, `LCD_Defines.h`, `delay.h`, `types.h` |

Keep the header files in the same folder as the source files. The compiler picks them up through `#include`, so you don't have to add them to the project.

4. In **Options for Target > Target**, set the crystal to **12.0 MHz**.
5. In **Options for Target > Output**, tick **Create HEX File**.
6. In `Startup.s`, check that the PLL gives CCLK = 60 MHz and that PCLK = CCLK/4 (15 MHz). The CAN bit rate depends on this.
7. Press **F7** to build.

### 4. Flash each board
1. Put the board into ISP (programming) mode.
2. In Flash Magic, select **LPC2129**, the correct COM port and a **12 MHz** oscillator.
3. Tick the option to erase the blocks used by the HEX file.
4. Browse to the node's HEX file and click **Start**.
5. Return the board to run mode and reset it.

### 5. Connect the system
1. Wire the sensors, LCD and LEDs as shown in [Pin Connections](#pin-connections).
2. Connect CANH to CANH and CANL to CANL on all three transceivers.
3. Fit a 120 Ω resistor at each end of the bus.

### 6. Run and check
1. Power Node 3 first. The LCD shows `CAN RECEIVER` and `WAITING...`.
2. Power Node 1 and Node 2.
3. The LCD shows temperature and fuel percentage.
4. Try the [test cases](#test-cases) below.

### Troubleshooting
| Symptom | Check |
|---|---|
| A node shows offline | Its power, CANH/CANL wiring, termination and status handling in Node 3 |
| Temperature never updates | DS18B20 pull-up resistor and P0.10 wiring |
| Program stops at CAN transmit | At least one other node must be powered to acknowledge the frame |
| LCD is blank | Contrast potentiometer and LCD pin wiring |

## Test Cases
| # | Condition | Expected result |
|---|---|---|
| 1 | Normal temperature and fuel | Temperature and fuel % on LCD |
| 2 | Fuel below 15 % | `LOW FUEL LEVEL`, P0.23 on |
| 3 | Temperature above 80 °C | `ENGINE OVERHEAT`, P0.22 on |
| 4 | Both of the above | `HOT + LOW FUEL`, P0.22 and P0.23 on |
| 5 | Tilt the MMA7660 | `MOVEMENT WARNING`, P1.27 on |
| 6 | Shake or overturn the MMA7660 | `ACCIDENT ALERT`, P0.24 on |
| 7 | Disconnect Node 1 | `NODE 1 OFFLINE`, P1.29 on |
| 8 | Disconnect Node 2 | `NODE 2 OFFLINE`, P1.29 on |
| 9 | Disconnect Nodes 1 and 2 | `NODE 1&2 OFFLINE`, P1.30 on |

## Limitations
- Accident detection is a classroom simulation, not a certified crash sensor.
- Temperature and fuel thresholds are demonstration values.
- The fuel gauge needs calibration (`EMPTY_TANK`, `FULL_TANK`).
- Not intended for safety-critical use.

## Future Scope
- Split the sensors into separate nodes, giving **four nodes**: three sensing nodes and one receiving node.
- Add buzzer alerts with a different pattern for each warning.
- Add a vehicle speed monitoring node.
- Log CAN messages and faults for later diagnosis.
- Show the readings on a graphical dashboard.
- Add a CAN-to-IoT gateway for remote monitoring.
- Improve sensor fault diagnostics and report them on the dashboard.
- Move to automotive-grade sensors, including a proper crash sensor.

The four-node arrangement would look like this:

```mermaid
flowchart LR
    N1["Node 1<br/>DS18B20 temperature"] --- BUS(("CAN bus"))
    N2["Node 2<br/>Fuel gauge"] --- BUS
    N3["Node 3<br/>MMA7660 accelerometer"] --- BUS
    BUS --- N4["Node 4<br/>Receiver and dashboard"]
```

## Author
**Koteswar Rao Golgani**
