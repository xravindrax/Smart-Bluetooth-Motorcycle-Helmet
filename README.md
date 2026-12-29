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

flowchart LR
    subgraph Power["🔋 Power & Charging Unit"]
        USBC["USB Type-C Port"] --> BMS["TP4056 Charging & 5V Boost"]
        BAT["3.7V Li-Po Battery\n(~5 Hrs Playback)"] <--> BMS
    end

    subgraph Wireless["📡 Wireless Audio & Control"]
        PHONE["📱 Rider Smartphone\n(Music / Nav / Intercom)"] -. "Bluetooth A2DP / HFP" .-> BT["Bluetooth Module\n(BC417143BQN)"]
        MCU["Arduino / Edge ML Node\n(Voice Commands & Noise Detection)"] <--> BT
    end

    subgraph Audio["🔊 Amplification & Output"]
        BT -- "L / GND / R Audio" --> AMP["PAM8403 (HW-104)\n3W+3W Class-D Amp"]
        AMP -- "L OUT (+/-)" --> SPKL["🎧 Left Helmet Speaker"]
        AMP -- "R OUT (+/-)" --> SPKR["🎧 Right Helmet Speaker"]
    end

    BMS -- "5V DC" --> BT
    BMS -- "5V DC" --> AMP
    BMS -- "5V DC" --> MCU


## 📜 License
Open-source hardware & software project — feel free to fork, modify, and contribute!
