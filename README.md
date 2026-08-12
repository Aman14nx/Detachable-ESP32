<img width="2560" height="1920" alt="PCB" src="https://github.com/user-attachments/assets/ad17b95d-5579-4296-bc63-d0521f41e687" />
# Detachable-ESP32

A custom-designed ESP32 controller board developed as part of my **Smart Light IoT project**.

The goal of this project was to design a compact, modular controller that can be detached from the main lighting hardware while still providing the processing, power management, USB programming, and control interfaces needed for the system.

## 📸 PCB Design

### Top Layer

<img width="2160" height="481" alt="PCB_PCB1_2026-08-11" src="https://github.com/user-attachments/assets/39171af5-1959-4b8c-ac40-ea25a401b358" />


### PCB
<img width="803" height="333" alt="main" src="https://github.com/user-attachments/assets/23a8a9ff-2dcb-4827-9874-f3c8465d3ba0" />

<img width="4698" height="3326" alt="SCH_Schematic1_1-P1_2026-08-11" src="https://github.com/user-attachments/assets/6759a894-ba64-48c9-92b1-f63f3168ec7a" />


## 🔧 Main Features

* ESP32-based wireless controller
* Detachable board architecture
* USB interface for programming and communication
* 3.3V regulated power supply
* Hardware protection components
* Status LEDs
* Push buttons for local control/debugging
* Modular header connections
* Custom PCB designed specifically for the Smart Light system

## 🧠 Main Components

| Component          | Purpose                                          |
| ------------------ | ------------------------------------------------ |
| ESP32-WROOM-32E    | Main microcontroller and wireless connectivity   |
| CP2102N            | USB-to-UART communication/programming            |
| AMS1117-3.3V       | 3.3V voltage regulation                          |
| USB Connector      | Power and USB communication                      |
| LEDs               | Status indication                                |
| Push Buttons       | User input / control                             |
| Header Connectors  | Detachable connections to the rest of the system |
| TVS/ESD Protection | Protection against electrical transients         |

The current BOM includes an ESP32-WROOM-32E, CP2102N USB interface, AMS1117-3.3V regulator, USB connector, protection devices, LEDs, switches, and multiple detachable header connections.

## ⚡ Design Approach

One of the main ideas behind this board was **modularity**.

Instead of permanently integrating the ESP32 controller into the lighting assembly, the controller can be disconnected through the board's header interfaces. This makes the system easier to test, modify, troubleshoot, and potentially reuse in other IoT projects.

The PCB also integrates the supporting circuitry needed around the ESP32, including power regulation, USB communication, status indication, input switches, and protection.

## 🛠️ Tools & Technologies

* ESP32
* PCB Design
* KiCad / PCB CAD
* Embedded Systems
* IoT
* USB-to-UART
* Voltage Regulation
* Hardware Prototyping
* SMD PCB Assembly

## 📂 Repository Structure

```text
├── README.md
│   ├── schematic
│   ├── pcb/
│   └── fabrication
│   └── BOM.xlsx
└── Documentation
    
```

## 🚧 Project Status

**Hardware:** PCB designed
**Firmware:** In development
**System:** Smart Light IoT project

This repository will be updated as the hardware and firmware continue to develop.

## 🎯 Future Improvements

* Complete firmware documentation
* Add detailed schematics
* Add PCB manufacturing files
* Document assembly
* Add firmware examples
* Add testing results
* Integrate the controller with the complete Smart Light system

---

**Built as part of an ESP32-based Smart Light IoT project.**


<img width="2560" height="1920" alt="PCB 2" src="https://github.com/user-attachments/assets/9feffde4-7049-43c2-8ab5-28d986416db8" />
<img width="2560" height="1920" alt="PCB" src="https://github.com/user-attachments/assets/76e5a8e3-9e59-4a57-a566-59ebf34ac174" />



