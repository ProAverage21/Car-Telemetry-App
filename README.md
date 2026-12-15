# Car Telemetry & OBD-II HUD

🌐 **Live App:** [https://cartelemetryapp.vercel.app](https://cartelemetryapp.vercel.app)

A real-time automotive instrument cluster and sensor telemetry web application built with **Python (FastAPI)**, **HTML5 Canvas**, and **Web Bluetooth**.

## Key Features
- **Live OBD-II ECU Telemetry:** Connects directly to Bluetooth Low Energy (BLE) OBD-II adapters via the Web Bluetooth API to decode real-time Engine RPM (`010C`), Vehicle Speed (`010D`), and Diagnostic Trouble Codes (`03`).
- **60fps Custom Instrument Cluster:** Bespoke HTML5 `<canvas>` dial gauges for Speedometer, Tachometer (with dynamic redline shift feedback), and a friction-circle G-Force radar.
- **Mobile Accelerometer Integration:** Reads real-time 3-axis lateral and longitudinal G-forces via the `DeviceMotion` API with one-tap calibration.
- **Offline Demo Simulation:** Built-in telemetry simulator for testing gauges without an active vehicle connection.

## Tech Stack
- **Backend:** Python, FastAPI, Uvicorn
- **Frontend:** HTML5 Canvas, Vanilla JavaScript (ES6+), CSS3, PWA Manifest
- **Deployment:** Vercel CLI

## Run Locally
1. Install dependencies: `pip install -r requirements.txt`
2. Start the server: `uvicorn main:app --reload`
3. Open `http://localhost:8000` in your browser.
