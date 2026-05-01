# 🧠 EEG Signal Amplification & Noise Reduction Circuit

[![Demo Video](https://img.shields.io/badge/Watch-Demo_Video-red?style=for-the-badge&logo=youtube)](YOUR_VIDEO_LINK_HERE)
> *Click the badge above to watch the project demo video.*

## 📌 Overview

This project focuses on designing and implementing a multi-stage analog circuit to capture, amplify, and clean EEG (Electroencephalography) signals. EEG signals are extremely weak (typically on the order of microvolts, with input amplitudes around 5mV) and highly susceptible to noise[cite: 1]. The goal of this system is to extract a usable signal from a noisy real-world input, achieving an overall maximum voltage gain of approximately 535 times[cite: 1].

## 🎯 Objectives

*   Capture weak EEG signals using electrodes.
*   Amplify very weak biological signals to observable levels suitable for an oscilloscope.
*   Reduce noise and power line interference.
*   Filter out unwanted frequencies to isolate specific brain wave bands.

## ⚙️ System Architecture

The circuit is built using a 6-stage architecture to achieve the necessary gain and noise reduction[cite: 1]:

### 1. Protection Circuit
*   Protects the circuit from electrostatic discharge (ESD) events that can occur during human contact[cite: 1].
*   Utilizes reverse-biased diodes that offer high impedance during normal operation but shunt high voltage surges away from sensitive circuitry[cite: 1].

### 2. Instrumentation Amplifier
*   Amplifies the weak differential EEG signals while providing high input impedance and rejecting common-mode noise[cite: 1].
*   Provides an initial voltage gain of approximately 340[cite: 1].

### 3. Band-Pass Filter (High-Pass + Low-Pass)
*   Designed using cascaded second-order Sallen-Key active filters[cite: 1].
*   **High-pass filter:** Removes low-frequency noise, with an effective cutoff frequency of 10.5 Hz[cite: 1].
*   **Low-pass filter:** Removes high-frequency noise, with an effective cutoff frequency of 34.7 Hz[cite: 1].
*   Allows only the useful EEG frequency range specifically targeting β-waves (10–32 Hz)[cite: 1].

### 4. Common Emitter (CE) Amplifier
*   Further amplifies the filtered signal for better visibility[cite: 1].
*   Provides an additional voltage gain of magnitude ~5.45 and introduces a 180° phase shift[cite: 1].

### 5. Notch Filter
*   An active filter tuned specifically to 50 Hz to remove power line interference[cite: 1].
*   Improves the overall Signal-to-Noise Ratio (SNR) without significantly impacting the target EEG frequencies[cite: 1].

## 🔄 Signal Flow

**EEG Input (Fp1/Fp2)** → **ESD Protection** → **Instrumentation Amp** → **High-Pass Filter** → **Low-Pass Filter** → **Common Emitter Amp** → **50Hz Notch Filter** → **Final Output**

## 🧪 Testing & Acquisition

*   **Electrode Placement:** Electrodes were placed on the frontal lobe (regions Fp1 and Fp2)[cite: 1].
*   **Noise Cancellation:** Electrode wires were twisted together to create a canceling effect against electromagnetic interference[cite: 1].
*   **Grounding:** A ground electrode was positioned near the ankle to connect the body's common ground to the circuit for realistic readings[cite: 1].
*   **Observation:** Output was observed using an oscilloscope, successfully verifying a non-sinusoidal output in the 10–32 Hz β-wave frequency range[cite: 1].

## 🛠️ Tech Stack / Components

*   Operational Amplifiers (UA741)
*   Transistor (BC547C for CE amplifier)
*   Resistors & Capacitors (for passive filtering and biasing)
*   Diodes (1N4007 for ESD protection)
*   Breadboard implementation
*   Oscilloscope (Keysight Technologies)

## 🔍 Observations & Learnings

*   **Coupling & Biasing:** Proper coupling and discrete biasing between cascaded stages are required to ensure one stage does not perturb the operating point of another[cite: 1].
*   **Frequency Response:** The overall frequency response is the product of all individual stage responses; non-linearities require intentional offset tuning (e.g., targeting 10.5Hz/34.7Hz to achieve the actual 10-32Hz band)[cite: 1].
*   **Hardware Safety:** The ESD protection circuit is vital for safeguarding both the sensitive op-amps and the user wearing the electrodes[cite: 1].
*   **Practical Hardware Debugging:** Handling real-world noisy biological signals requires robust signal conditioning.

## 🚀 Future Improvements

*   Digitize the analog signal for software analysis.
*   Apply Machine Learning (ML) models for EEG classification and intent recognition.
*   Implement the design on a compact, custom-printed PCB to further reduce parasitic noise compared to a breadboard setup.

---
*If you find this project interesting or helpful, feel free to star the repository!*
