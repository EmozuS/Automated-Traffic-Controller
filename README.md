# Automated-Traffic-Controller
Finite State Machine design for a traffic system featuring asynchronous safety interrupts.

![Schematic Preview](Schematic/State Machine.png)
*Figure 1: Complete System Schematic featuring Control Logic, Timing Subsystems, and I/O.*

## 📌 Project Overview
This project is a fully functional **semiactuated traffic control system** designed using discrete TTL logic (7400-series). It implements a **Finite State Machine (FSM)** to manage a 4-way intersection with integrated safety overrides for rail crossings and emergency vehicles.

The system demonstrates core principles of firmware engineering, including **sequential logic design**, **asynchronous hardware interrupts**, and **timing analysis**.

## 🛠 Tech Stack & Components
* **Logic Family:** 7400-Series TTL (Transistor-Transistor Logic)
* **Simulation Environment:** [Dig]
* **Key ICs:**
    * `7474` D-Type Flip-Flops (State Memory)
    * `74163` 4-Bit Binary Counters (Timing Control)
    * `7447` BCD-to-7-Segment Decoders (Display Drivers)
    * AND/OR Logic Gates (Combinational Control)

## 🚦 Key Features
* **Finite State Machine (FSM):** A robust 4-state architecture (Main Green, Main Yellow, Side Green, Side Yellow) governing traffic flow.
* **Asynchronous Safety Interrupts:**
    * **Rail Crossing (Tr):** High-priority interrupt that immediately forces the state machine to a safe default (Main Green / Side Red) regardless of the clock cycle.
    * **Emergency Vehicle (Em):** Asynchronous override that forces all lights Red and **pauses the system state**, resuming operation only when the emergency clears.
* **Variable Timing Logic:** Implements three distinct timing intervals (8s Main Green, 5s Side Green, 2s Yellow) using cascaded counters.
* **Pedestrian Extension:** "Latching" logic allows pedestrians to extend the Main Green cycle duration.

## 📐 Logic Design
The system logic was derived using Karnaugh Maps (K-Maps) to optimize gate count.

### State Encodings (Gray Code)
| State | Encoding (S1 S0) | Description |
| :--- | :--- | :--- |
| **Main Green** | `0 0` | Default state; holds for traffic/pedestrians. |
| **Main Yellow** | `0 1` | Transition state (2s duration). |
| **Side Green** | `1 1` | Side street active (5s duration). |
| **Side Yellow** | `1 0` | Transition state (2s duration). |

### Safety Logic (Asynchronous)
The Train Sensor (`Tr`) is connected directly to the **Async CLEAR** pins of the state flip-flops. This bypasses the synchronous clock, ensuring a **zero-latency response** to oncoming trains—a critical safety feature for real-time systems.

## 📂 Repository Structure
* `/Simulation`: Source files for the circuit simulation.
* `/Docs`: Engineering documentation, including the State Transition Diagram and State Tables.
* `/Schematics`: High-resolution PDF exports of the wiring diagram.

## 🚀 How to Run
Download the Digital Simulation software here: [Digital](https://github.com/hneemann/Digital)
1.  Clone the repository.
2.  Open `simulation/Automated Traffic Controller.dig` in [Digital].
3.  Run the simulation.
4.  **Test Inputs:**

    * Click `Vs`(vehicle sensor) to initiate transition in the controller
    * Toggle `Em` to test the All-Red Pause state.
    * Pulse `Tr` to verify the immediate reset to Main Green.
    * Click `Pbm`(pedestrian button) to simulate pedestrian crossing scenario
