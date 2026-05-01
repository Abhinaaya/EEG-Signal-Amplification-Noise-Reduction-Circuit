# 🧠 EEG Signal Amplification & Noise Reduction Circuit

## 📌 Overview
This project implements a multi-stage analog circuit designed to capture, amplify, and clean EEG (Electroencephalography) signals. EEG signals are extremely weak (microvolt range) and highly susceptible to noise, making signal conditioning essential.

The system processes raw brain signals into a usable waveform observable on an oscilloscope.

---

## 🎯 Objectives
- Capture EEG signals using electrodes
- Amplify very weak signals (~µV range)
- Reduce noise and interference
- Filter desired frequency range (β-waves: 10–32 Hz)
- Observe processed signals on an oscilloscope

---

## ⚙️ System Architecture

The circuit consists of **6 stages**:

### 1. Protection Circuit
- Prevents electrostatic discharge (ESD)
- Protects sensitive components from voltage spikes

### 2. Instrumentation Amplifier
- High input impedance
- Amplifies weak differential EEG signals
- Gain ≈ 340–375

### 3. High-Pass Filter
- Removes low-frequency drift and DC offset
- Cutoff ≈ 10 Hz

### 4. Low-Pass Filter
- Removes high-frequency noise
- Cutoff ≈ 30–35 Hz

### 5. Common Emitter Amplifier
- Provides additional gain (~5.6x)
- Introduces 180° phase shift

### 6. Notch Filter
- Eliminates 50 Hz power line interference
- Improves signal-to-noise ratio

---

## 🔄 Signal Flow
