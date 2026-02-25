# 🫀 Real-Time ECG Peak Detection & BPM Monitor

An embedded Digital Signal Processing (DSP) project that extracts real-time Heart Rate (BPM) directly from raw analog ECG signals using a custom peak-detection algorithm on an Arduino, completely bypassing the need for external processing libraries.

## 🚀 The Engineering Challenge
During the development of a multimodal biotelemetry system, a hardware failure (I2C bus lockup) occurred with a digital pulse oximeter module. Instead of relying on replacement hardware, the system architecture was redesigned to extract BPM dynamically from a single-lead analog ECG sensor (AD8232). 

This project demonstrates how software algorithms can overcome hardware constraints in medical device prototyping.

## 🧠 Algorithm & DSP Logic
The core of this project is a lightweight, real-time C++ algorithm running on a bare-metal microcontroller:
* **Dynamic Peak Detection:** Continuously samples the analog voltage to identify the QRS complex (R-peaks).
* **Absolute Refractory Period:** Implements a strict `300ms` software lockout window post-detection. This physiological thresholding filters out T-waves and muscular (EMG) noise, preventing false-positive heartbeats and baseline wander issues.
* **On-the-fly R-R Interval Calculation:** Computes the time delta between valid R-peaks to output highly stable BPM values without using blocking functions like `delay()`.

## 🛠️ Hardware Requirements
* 1x Arduino Uno (or any compatible microcontroller)
* 1x AD8232 Single-Lead ECG Sensor Module
* 3x ECG Electrodes & Snap Cables
* Jumper Wires

## 🔌 Circuit Schematic (Pinout)
| AD8232 Pin | Arduino Pin | Description |
| :--- | :--- | :--- |
| **3.3V** | 3.3V | Power (Do NOT use 5V) |
| **GND** | GND | Ground |
| **OUTPUT** | A0 | Analog ECG Signal In |
| **LO+** | D10 | Leads-off Detection (+) |
| **LO-** | D11 | Leads-off Detection (-) |

*Note: The built-in LED (Pin 13) is programmed to blink synchronously with the detected heartbeat.*

## 📈 How to Run & Visualize
1. Connect the hardware according to the pinout table.
2. Place the ECG electrodes on your body (Standard Lead I configuration recommended).
3. Upload the `ECG_BPM_DSP.ino` code to your Arduino.
4. Open the **Arduino IDE Serial Plotter** (Set baud rate to `115200`).
5. **Output:** You will see two simultaneous data streams:
   * **Blue Line:** The raw analog ECG waveform.
   * **Red Line:** The dynamically calculated, stable BPM value.

## 📄 License
This project is licensed under the MIT License - see the LICENSE file for details.
