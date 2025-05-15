## CityCat Marine Vehicle Docking Monitor at the UQ Lake Station

---

## 1. Project Description
This project implements a real-time docking monitor for UQ Lake’s CityCat ferries using a Software Defined Radio (SDR) front-end and Zephyr RTOS–based embedded nodes. The system tracks each vessel’s AIS transmissions (which broadcast vessel ID, GPS position, speed, etc.) to estimate its time-to-dock at the UQ Lake terminal. It then issues multi-modal alerts when the ferry is:
- **5 minutes from docking**  
- **Currently docking**  
- **Departed the dock**  

All sensor data and alert events are relayed via an MQTT broker for loose coupling between nodes.

---

## 2. Project Block Diagram

The CityCat ferry (left) broadcasts AIS radio messages containing its identity, position, and navigational status. Node 1 (AIS Receiver) captures these VHF signals via an RTL-SDR dongle and decodes them on a Zephyr-powered embedded board. The decoded ship position data is published over Wi-Fi to the MQTT Broker (central hub). Node 2 (ETA & Audio Alert) subscribes to the AIS data feed and computes the vessel’s ETA to the dock by comparing the ferry’s reported GPS position and speed to the known coordinates of the UQ Lake Station. When the ETA crosses certain thresholds (e.g. 5 minutes away, or arriving/departing), Node 2 generates an alert event. It outputs an audible alert through a connected speaker (e.g. a buzzer or audio module) to notify nearby users. Simultaneously, Node 2 publishes an “alert” message to the MQTT broker indicating the ferry’s status (such as 5-minutes, docking, or departed). Node 3 (Display & Vibration) is an M5Core2 device that subscribes to these alert messages. Upon receiving an alert, Node 3 updates its screen display (showing statuses like “Ferry arriving in 5 min” or “Ferry docking now”) and triggers a vibration motor to provide haptic feedback. All communication between nodes is handled through the MQTT broker, which wirelessly relays the AIS information and alert events. The block diagram illustrates these functional nodes and data flows: AIS reception/decoding in Node 1, ETA calculation and alert broadcasting in Node 2, visual display and vibration feedback in Node 3, and the MQTT network that interconnects them.
![Project Block Diagram](https://github.com/user-attachments/assets/fb418f4f-d96b-450e-bf12-881382cbf4dc)

---

## 3. DIKW Pyramid Abstraction
Data: Raw AIS radio messages (MMSI, latitude, longitude, speed).

Information: Decoded vessel position & speed published as JSON.

Knowledge: ETA and docking status inferred from distance & speed (e.g. “5-min away”, “docking”, “departed”).

Wisdom: Multi-modal alerts (audio, visual, haptic) to inform users/platforms for decision-making.

---

## 4. System Integration
Node 1 (AIS Reception & Decoding):

Hardware: RTL2832U TV Tuner + VHF AIS antenna + Zephyr-compatible MCU (e.g. Nucleo L496).

Software: Zephyr RTOS runs librtlsdr to sample IQ data, decodes AIS frames, parses into JSON, publishes to MQTT /ais/data.

Node 2 (ETA Calculation & Alert):

Hardware: ESP32-C3 DevKit + speaker or buzzer.

Software: Zephyr RTOS subscribes to /ais/data, computes distance (Haversine) and ETA, checks thresholds (5 min, docking radius, departure), drives speaker for audio alerts and publishes status to /ais/event.

Node 3 (Visualization & Vibration):

Hardware: M5 Core2 (ESP32-based with touchscreen & vibration motor).

Software: Zephyr RTOS subscribes to /ais/event, updates display (textual status & ETA) and triggers vibration on “docking” events.

MQTT Broker: Central hub (on local server or Raspberry Pi) running Mosquitto; relays messages between all nodes over Wi-Fi.

## 5. Flowchart
<img width="531" alt="flowchart" src="https://github.com/user-attachments/assets/b3a4d7b9-b1db-44b9-8662-9e74a018f7a1" />

## 6. KPI
|      | Deliverable                   | KPI (acceptance threshold)                       |
| ---- | ----------------------------- | ------------------------------------------------ |
| D1   | Node‑1 (AIS Rx & decode)      | ≥ 90 % valid AIS frames / 5 s                    |
| D2   | ETA algorithm module          | ETA error ≤ ±1min (vs. actual docking)           |
| D3   | Audio alert (buzzer ≥70 dB)   | Alert latency ≤ 1 s from threshold               |
| D4   | Visual + haptic UI (M5 Core2) | Screen update period ≤ 1 s; vibration on docking |
| D5   | 24 h stability test           | System runs 2 h with **0** crash / reboot        |

## 7.  Wireless Network Communications
![WirelessNetworkCommunications](https://github.com/user-attachments/assets/b71ec83b-8669-42cd-b004-8a0f3a80eece)


