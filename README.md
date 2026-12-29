# 🏍️ Smart Bluetooth Motorcycle Helmet

A DIY wireless audio, navigation, and rider intercom system built into a motorcycle helmet. Engineered using a **BC417143BQN Bluetooth audio receiver**, a **PAM8403 (HW-104) Class-D stereo amplifier**, **USB Type-C rechargeable power**, and **Arduino IDE / Edge Machine Learning** integration for smart audio control.

![Circuit Wiring Diagram](assets/circuit-diagram.png)
<img width="1344" height="756" alt="image_235e9839" src="https://github.com/user-attachments/assets/7f4835fa-3129-463a-8c69-059626b0fc5f" />


---

## ✨ Features
* **Wireless Stereo Audio:** Seamless Bluetooth connectivity for turn-by-turn GPS navigation, music streaming, and hands-free calls.
* **Dual-Channel Amplification:** Crisp stereo output powered by the **PAM8403** 3W+3W Class-D mini amplifier.
* **USB Type-C Fast Charging:** Convenient modern Type-C charging delivering up to **5 hours of playback** per charge.
* **Smart Control & Edge ML Ready:** Built with **Arduino IDE** support to integrate voice triggers, ambient wind/engine noise level monitoring, and automatic volume adjustment.

---

## 🛠️ Hardware Components (BOM)

| Component | Model / Specification | Purpose |
| :--- | :--- | :--- |
| **Bluetooth Module** | BC417143BQN (24MHz Crystal) | Wireless A2DP/HFP audio receiver |
| **Stereo Amplifier** | HW-104 (PAM8403 IC, 5V) | Dual-channel 3W+3W audio amplification |
| **Speakers** | 2x Stereo Speakers (4Ω / 3W) | Left & Right helmet ear-pad audio output |
| **Charging & Power** | USB Type-C Charging + 3.7V Li-Po + 5V Boost | Portable power supply (~5 hours runtime) |
| **Microcontroller** | Arduino Nano / ESP32 *(Optional Smart Layer)* | Voice command inference & auto-volume control |

---

## 🔌 Wiring & Pinout Guide

### 1. Bluetooth Module ➔ PAM8403 Amplifier (Audio Signal)

| Bluetooth Pin | Wire Color | PAM8403 Pin | Description |
| :--- | :--- | :--- | :--- |
| **L** | 🟢 Green | **L** | Left Audio Channel Input |
| **AGND** | ⚫ Black | **⊥ (GND)** | Common Audio Ground |
| **R** | 🔵 Blue | **R** | Right Audio Channel Input |

### 2. PAM8403 Amplifier ➔ Helmet Speakers

| Amplifier Pad | Wire Color | Speaker Terminal |
| :--- | :--- | :--- |
| **L OUT (+)** | 🔴 Red | Left Speaker Positive (`+`) |
| **L OUT (-)** | ⚫ Black | Left Speaker Negative (`-`) |
| **R OUT (+)** | 🔴 Red | Right Speaker Positive (`+`) |
| **R OUT (-)** | ⚫ Black | Right Speaker Negative (`-`) |

### 3. Power Distribution (5V Regulated)
* **5V Boost Output (+)** ➔ PAM8403 `5V (+)` & Bluetooth `VCC`
* **5V Boost Output (-)** ➔ PAM8403 `5V (-)` & Bluetooth `GND`

> ⚠️ **Hardware Tip:** Keep power ground and audio signal ground clean to prevent alternator or switching buzz inside the helmet speakers. Do not exceed **5.5V DC** on the PAM8403 input.


---


<img width="759" height="644" alt="diagram (3)" src="https://github.com/user-attachments/assets/e4de6c42-9b9b-4ad5-aa4a-e4c0f01be723" />


---

## 🧠 Software & Machine Learning Integration (Arduino IDE)
This hardware architecture supports an optional microcontroller layer programmed via **Arduino IDE** to add intelligent riding features:
1. **Wake-Word / Voice Trigger (TinyML):** Run lightweight keyword spotting (e.g., *"Answer"*, *"Next"*, *"Volume Up"*) using Edge Impulse + Arduino IDE without taking hands off the handlebars.
2. **Adaptive Wind-Noise Compensation:** Sample ambient helmet microphone dB levels to dynamically scale audio gain at highway speeds.

---

## 🚀 Installation & Helmet Mounting
1. Solder the 3-wire audio bridge (`L`, `GND`, `R`) between the Bluetooth module and the `HW-104` amplifier board.
2. Route thin, flexible speaker wires through the helmet's inner EPS foam channels to the left and right ear pockets.
3. House the PCB modules and insulated Li-Po battery inside a compact 3D-printed or ABS side-pod enclosure with external access to the **USB Type-C port**.
4. Pair with your smartphone via Bluetooth and test stereo L/R channel balance before sealing the enclosure.


---


<img width="607" height="800" alt="diagram (1)" src="https://github.com/user-attachments/assets/dd958dd3-4b57-41cf-b01d-95031d501708" />


---


## 🪖 Internal Helmet Integration Architecture
Unlike bulky external clip-on intercoms, **all electronics are fully integrated inside the helmet's inner liner** for zero aerodynamic drag and a clean OEM appearance:

* **Stealth Cavity Mounting:** The Bluetooth receiver (`BC417143BQN`), `PAM8403` stereo amplifier, and charging circuitry sit tucked inside the lower rear neck-roll cavity behind the comfort padding—preserving the structural integrity of the protective EPS foam.
* **Flush Ear-Pocket Speakers:** Dual 3" / slim helmet drivers are recessed into the left and right ear pockets with concealed wire routing along the inner liner channels.
* **Accessible Type-C Charging:** The USB Type-C charging port is positioned along the lower rear trim for effortless plug-in charging (~5 hours playback per charge).
* **Moisture & Battery Isolation:** Boards are insulated with heat-shrink/Kapton tape to prevent sweat-induced shorts, and the Li-Po cell is isolated inside a protective sleeve.


---


## 📜 License
Open-source hardware & software project — feel free to fork, modify, and contribute!

---
Made by: RAVINDRA PRIYADARSHI
