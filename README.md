# SmartHealth AI

[![License: MIT](https://img.shields.io/badge/License-MIT-46e0c4.svg)](LICENSE)
[![Python 3.9+](https://img.shields.io/badge/Python-3.9%2B-3776AB?logo=python&logoColor=white)](requirements.txt)
[![PyTorch](https://img.shields.io/badge/ML-PyTorch-EE4C2C?logo=pytorch&logoColor=white)](ml/)
[![Flask](https://img.shields.io/badge/Backend-Flask-000000?logo=flask&logoColor=white)](backend/)
[![ESP32](https://img.shields.io/badge/Firmware-ESP32-E7352C?logo=espressif&logoColor=white)](firmware/esp32/)
[![Status](https://img.shields.io/badge/status-prototype%20assembled-f5b84a.svg)](docs/PLAN.md)

Deep learning-based wearable healthcare monitoring system for **Activity, Fall, Tremor, and Vital Sign** monitoring.

<p align="center">
  <img src="docs/screenshots/dashboard-desktop.png" alt="SmartHealth AI live dashboard" width="80%">
</p>

> **Academic prototype disclaimer:** This is a 2-person student project for a Healthcare Analytics course. It performs **monitoring / detection / classification** on a low-cost prototype. It is **not** a certified medical device and does **not** diagnose disease, replace clinical judgment, or provide clinically certified vital sign or fall-detection measurements. See [docs/AUDIT.md](docs/AUDIT.md) for the full scope-limits checklist.

## Contents

- [What it does](#what-it-does)
- [Dashboard](#dashboard)
- [Architecture](#architecture)
- [Results](#results)
- [Hardware prototype](#hardware-prototype)
- [Repository structure](#repository-structure)
- [Tech stack](#tech-stack)
- [Project status](#project-status)
- [Getting started](#getting-started)
- [License](#license)

## What it does

A wearable (ESP32 + MPU6050 + MAX30102) streams motion and physiological data over Wi-Fi to a Flask backend, which segments the IMU stream into sliding windows and runs deep-learning inference (1D CNN, compared against an LSTM) to classify:

- Walking, Standing, Sitting, Running, Lying
- Fall (AI prediction + rule-based verification)
- Tremor-like abnormal movement

Heart rate and estimated SpO₂ from the MAX30102 are captured as a separate, timestamp-synchronized stream. Results are stored in SQLite and shown on a real-time web dashboard, with a local buzzer and dashboard alert on a confirmed fall.

## Dashboard

Mobile-first, config-driven ([`dashboard/static/config.js`](dashboard/static/config.js)) live monitoring UI — the hero waveform is not decorative, it's the actual acceleration-magnitude signal the model classifies, rendered like an instrument readout. Screenshots below are real, taken against the live backend with the actual trained model, not mockups.

<table>
<tr>
<td width="70%" valign="top">

**Desktop, calm state**
<img src="docs/screenshots/dashboard-desktop.png" alt="SmartHealth AI dashboard showing a Walking activity, 82 bpm heart rate, 97% SpO2, live acceleration waveform, and AI confidence bars">

**Desktop, confirmed fall alert**
<img src="docs/screenshots/dashboard-alert.png" alt="SmartHealth AI dashboard showing an active FALL DETECTED alert banner, red status LED, and the alert logged in the activity log">

</td>
<td width="30%" valign="top">

**Mobile**
<img src="docs/screenshots/dashboard-mobile.png" alt="SmartHealth AI dashboard on a phone-sized viewport, single-column layout">

</td>
</tr>
</table>

## Architecture

```
MPU6050 (Ax,Ay,Az,Gx,Gy,Gz)          MAX30102 (HR, SpO2)
        │                                    │
        └───────────────┬────────────────────┘
                     ESP32 (timestamp, JSON)
                         │  Wi-Fi / REST
                         ▼
                  Flask Backend
          (validate → preprocess → sliding
           window 3s@50Hz → 150x6 tensor)
                         │
              ┌──────────┴──────────┐
              ▼                     ▼
           1D CNN                 LSTM
       (primary, deployed)   (comparison model)
              │
      Activity / Fall / Tremor
              │
       Decision Engine (AI + rule verification)
              │
        ┌─────┴─────┐
        ▼           ▼
     SQLite    Alert Logic
                    │
             ┌──────┴──────┐
             ▼             ▼
          Buzzer      Web Dashboard
```

Full technical detail (data flow, model specs, API, DB schema, config) lives in [docs/DOCUMENTATION.md](docs/DOCUMENTATION.md). The baseline architecture is fixed — changes are evaluated against it rather than added casually.

## Results

Trained on the [BITS-2 dataset](https://doi.org/10.5281/zenodo.10013090) and evaluated once on a subject-disjoint held-out split (114 windows from 6 subjects, so treat the percentages as indicative, not general).

| Model | Test accuracy | Macro-F1 | Fall recall | CPU latency | Parameters |
|---|---|---|---|---|---|
| **1D CNN (deployed)** | **85.1%** | **0.805** | **89.6%** | 0.12 ms/window | 11,813 |
| LSTM (comparison) | 81.6% | 0.755 | 87.5% | 2.11 ms/window | 52,037 |

<p align="center">
  <img src="final/assets/cnn_vs_lstm.png" alt="CNN versus LSTM on the held-out test set" width="80%">
</p>

<table>
<tr>
<td width="50%"><img src="final/assets/confusion.png" alt="CNN confusion matrix on the test set"></td>
<td width="50%"><img src="final/assets/per_class.png" alt="Per-class precision, recall and F1"></td>
</tr>
</table>

Full tables, thresholds and known failure modes are in [docs/DOCUMENTATION.md](docs/DOCUMENTATION.md).

## Hardware prototype

The assembled prototype is a NodeMCU (ESP8266) with an MPU-6050 IMU and a MAX30102 pulse oximeter, streaming over USB serial to the dashboard. The ESP32 firmware in [`firmware/esp32/`](firmware/esp32/) is the Wi-Fi variant.

<table>
<tr>
<td width="50%"><img src="final/assets/hw_parts.jpg" alt="Prototype components"></td>
<td width="50%"><img src="final/assets/hw_wired.jpg" alt="Wired prototype: ESP8266, MPU-6050 and MAX30102"></td>
</tr>
</table>

## Repository structure

```
smarthealth-ai/
├── firmware/esp32/       # ESP32 C/C++ firmware (PlatformIO)
│   └── src/               # main.cpp (live streaming), logger_main.cpp (Phase 2 CSV logger)
├── backend/              # Flask API
│   ├── routes/             # sensor ingestion + read endpoints
│   ├── services/            # validation, decision engine, live inference state
│   └── database/            # SQLite schema + access
├── ml/                   # All machine learning code
│   ├── datasets/            # BITS-2 dataset adapter + label mapping
│   ├── preprocessing/       # Shared resampling + normalization (train == inference)
│   ├── segmentation/        # Event-triggered live segmentation
│   ├── cnn/                 # 1D CNN model definition (deployed)
│   ├── lstm/                # LSTM model definition (comparison)
│   ├── training/            # Training + model-selection sweep
│   ├── evaluation/          # Threshold derivation from real data
│   └── inference/           # Real-time inference wrapper
├── dashboard/             # Mobile-first live monitoring UI (vanilla HTML/CSS/JS)
│   └── static/               # config.js, app.js, style.css
├── models/                # Trained model artifacts (gitignored)
├── data/                  # Datasets + SQLite DB (gitignored)
├── tests/                 # Simulated-device sender, end-to-end demo, 5-min live demo
├── docs/                  # Plan, technical docs, audit checklist, screenshots
├── RUN.md                # Every command to run backend/frontend/models
├── requirements.txt
└── README.md
```

## Tech stack

| Layer          | Choice                                  |
|----------------|------------------------------------------|
| Embedded       | ESP32, PlatformIO, C/C++                 |
| Sensors        | MPU6050 (IMU), MAX30102 (HR/SpO₂)        |
| ML             | Python, NumPy, Pandas, Scikit-learn, PyTorch |
| Backend        | Flask, SQLite                            |
| Dashboard      | Vanilla HTML/CSS/JS, hand-drawn Canvas traces (no chart library) |

## Project status

The full software stack is implemented and tested: data adapter, CNN and LSTM training, Flask backend, real-time inference, dashboard, decision engine and end-to-end scenarios. The prototype has been assembled (NodeMCU ESP8266 + MPU-6050 + MAX30102) and runs against the dashboard over USB serial with rule-based motion and tremor detection. The ESP32 firmware compiles against the PlatformIO toolchain but has not been run on a physical ESP32 board. See [docs/PLAN.md](docs/PLAN.md) for per-phase status and [docs/AUDIT.md](docs/AUDIT.md) for the checklist.

`Standing` and `Tremor` are not trained classes in the CNN (BITS-2 has no matching data); see [docs/DOCUMENTATION.md](docs/DOCUMENTATION.md) for the full accounting of what is and is not covered.

## Final deliverables

The report, A3 poster, project deck and tutorials deck are in [`final/`](final/README.md); the fifteen coursework tutorials (T1 to T15) are in [`tutorials/`](tutorials/README.md) and run with `python tutorials/run_all.py`. The assembled prototype (NodeMCU ESP8266 + MPU-6050 + MAX30102, USB serial) is documented in the report, Section 3.

## Getting started

```bash
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
python -m backend.app   # http://localhost:5000
```

**Full setup, model training, and verification commands (all tested) are in [RUN.md](RUN.md)** — backend, frontend, model training/accuracy, firmware compile-checks, and a one-shot "everything at once" section.

Want to see it move without hardware? With the backend running and the dashboard open, [`tests/demo_5min.py`](tests/demo_5min.py) streams a real ~5-minute activity arc (rest → walk → jog → cooldown → sit → lie down → fall → recovery) from held-out BITS-2 data so every dashboard state, including a confirmed fall alert, appears live:

```bash
python -m tests.demo_5min              # real-time, ~5 minutes
python -m tests.demo_5min --fast        # no pacing, sends as fast as possible
```

## License

[MIT](LICENSE) — see the LICENSE file for the full text.
