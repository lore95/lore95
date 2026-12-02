  # Hey, I'm Lorenzo 👋
<p align="center">
    <img src="image.jpg" width="500"/>
</p>
I'm a biomechanics and sport technology engineer from Italy. I build measurement systems that help athletes perform better and recover from injuries, things like: force plates, IMU tools, radar-based monitors, and the software to make sense of it all.

I recently finished my MSc in Sport Technology at KTH in Stockholm and did a research stint at the University of Minnesota. Before that, I spent 2+ years at Microgate building software for gait analysis systems (OptoGait, OptoJump) and IMU sensors. Currently working at the IBMS biomechanics lab in Offenburg, Germany.

When I'm not in the lab, I'm probably playing basketball — 20+ years competitive, including semi-pro in Italy and Sweden.

---

## What I build
### 🦺 Cable Perturbation System for Treadmill Gait — `BumpemServer` / `BumpemUI`

At the IBMS lab in Offenburg I'm rebuilding the software and electronics of a Bump'em system, a cable-driven perturbation device based on the Stanford design. Four motorized cable towers around a GRAIL treadmill pull a waist harness to push walking subjects off balance in a controlled direction. The previous setup was an Arduino sketch driven by MATLAB scripts. I replaced it with new Teensy 4.1 firmware, a documented serial protocol, a Python server and a web UI that lets anyone in the lab run tests without an IDE.

- **Firmware:** 100 Hz closed-loop force control (PD + feedforward) per tower, Maxon BLDC motors through ESCON drivers via an MCP4728 DAC, force limits, fault detection and emergency stop on the board
- **Server:** FastAPI + WebSocket, perturbations by angle and amplitude (direction mapped onto the cables), saved board settings, full-rate CSV recording, and a simulator so everything runs without hardware
- **Vicon integration:** live ground reaction forces from the treadmill's force plates over the Vicon DataStream SDK, recorded in sync with the cable forces
- **Lab deployment:** offline Windows install and one-click update packages for the locked-down lab PCs
- **Hardware:** carrier PCB in KiCad for the Teensy, DAC and load-cell inputs

Tech: Teensy 4.1 (C++), Python (FastAPI, multiprocessing, pytest), JavaScript, Vicon DataStream SDK, Maxon ESCON, KiCad

### 🏋️ Portable Force Plates — `WiiBoardForcePlating` / `DataFusion`

Turned Wii Balance Board load cells into actual lab-grade force plates. Designed a custom PCB in KiCad (ESP32-C6 + ADS131M04 24-bit ADC), equipped the boards with CS132 amplifier chips, and wrote the firmware and Python acquisition stack. 400 Hz sampling, ±2 N accuracy. Currently deployed in multiple gyms and used in PhD research.

The same PCB is reused across all my force-sensing projects — one board design, three applications.

`DataFusion` extends this into rehab: fuses force plate data with YOLOv8 skeleton tracking for 3D movement modeling in post-surgery knee assessment.

**Tech:** KiCad, ESP32-C6, ADS131M04, SPI, BLE, Python (multithreaded acquisition), YOLOv8, C++

---

### 💪 3-Axis Force Handles for Olympic Athletes — `dual3axisforcehandler`

Rebuilt a force handle platform used by Swedish Olympic skiers and bobsleigh athletes. The original system was a mess of bulky amplifier boxes and MATLAB scripts. I desoldered everything, kept the strain gauge bridges, and wired them into the same custom PCB. Now it's wireless, compact, and 24-bit.

**Tech:** Strain gauge bridges, ADS131M04, ESP32-C6, KiCad, BLE

---

### 🛷 Turf Friction Evaluator — `StepperMotorFrictionEvaluator`

Built a motorized system to measure how different turf surfaces affect sled friction in HYROX competitions. Designed a planetary gear system in Onshape, wrote stepper motor control firmware in MicroPython (Raspberry Pi Pico), and built a full Python pipeline for force data acquisition and friction coefficient extraction. Published at ECSS 2026.

**Hardware:** Stepper motor + CL86Y driver, planetary gearbox (56T/16T, 4.5:1), inline load cell at 100 Hz via Bluetooth

**Firmware:** Two motion modes (constant speed + ramp-up), emergency stop, timestamp sync

**Signal processing:** Hampel filtering, automatic signal truncation, static/dynamic friction extraction

**Tech:** MicroPython, Onshape, Python (NumPy, SciPy, GUI), Bluetooth

---

### 🫁 Contactless Breathing Monitor — mmWave Radar

End-to-end vital-sign monitoring using a TI AWR1843BOOST 77 GHz radar + DCA1000 capture card. Tracks sub-millimeter chest displacement through phase extraction and converts it to breathing rate. Validated against a Vernier respiration belt over BLE.

**Pipeline:** UDP capture → I/Q parsing → range-FFT → background subtraction → target locking → phase unwrapping → polynomial detrending → λ/(4π) displacement → Butterworth bandpass → spectral BPM

**Dashboard:** Real-time matplotlib with threaded architecture — separate threads for UDP, BLE belt, and visualization.

**Tech:** Python (NumPy, SciPy, socket, threading, matplotlib), FMCW radar, BLE (godirect)

---

### 🦴 OpenSim Biomechanical Simulation — `OpenSimSO`

Python pipelines for musculoskeletal simulation: inverse kinematics, residual reduction, and static optimization using the gait2392 model. Data from the KTH Movability Lab (12-camera motion capture, 4 force plates, bilateral EMG). Investigated optimal PathSpring stiffness for a compromised Soleus muscle.

**Tech:** OpenSim, Python, motion capture, force plates, EMG

---

### 📱 Exercise Recognition iOS App — `RepRite` / `MoveSenseSwiftCom`

iOS app that recognizes and counts reps of five exercises in real time from Polar/MoveSense IMU data streamed over BLE. `MoveSenseSwiftCom` is a companion project for reading MoveSense sensor data and plotting joint angles live.

**Tech:** Swift, CoreBluetooth, Polar SDK, MoveSense

---

### 🤖 Cobot Driver for IMU Calibration — Microgate

Real-time driver in C with ROS for a Doosan M1013 cobot on RT Ubuntu. Records user-guided trajectories at 0.5 ms resolution and replays them autonomously at 1 ms for IMU sensor calibration. Built at Microgate for Gyko IMU production calibration.

**Tech:** C, ROS, real-time Ubuntu, Doosan SDK

---

## Tech Stack

**Hardware:** KiCad (PCB design), Onshape (mechanical), hand soldering, ESP32-C6, ADS131M04, strain gauges, load cells, stepper motors

**Embedded:** ESP32-C6 (SPI, BLE/WiFi), Raspberry Pi Pico (MicroPython), real-time Ubuntu + ROS

**Languages:** Python, C/C++, Swift, MicroPython, .NET/C#

**Signal Processing:** Butterworth filtering, FFT, FMCW radar processing, phase unwrapping, Hampel filtering

**Biomechanics:** OpenSim, motion capture, force plates, EMG, YOLOv8 pose estimation

**Other:** NumPy, SciPy, matplotlib, Git, SQL, Blazor

---

## Publications

**"Leveling the Turf Field"** — accepted at ECSS 2026 (European College of Sport Science)

---

## Get in touch

📧 [lorlucchi@outlook.com](mailto:lorlucchi@outlook.com)
🔗 [LinkedIn](https://www.linkedin.com/in/lorenzo-lucchini-b3a08a18a/)
