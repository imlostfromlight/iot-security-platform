# IoT Security Platform

Monitoring platform for a small ESP32 IoT network: it collects sensor data over MQTT, watches network traffic, and raises alerts on anomalies such as traffic spikes, unusual ports and unknown devices.

## Parts
- `esp32/`: Arduino sketches for three nodes: `sensor_node` (sensor readings), `monitor_node` (WiFi traffic sniffing in promiscuous mode, reports packet rates), `camera_node` (camera stream).
- `backend/`: FastAPI service with an MQTT handler, anomaly detection (`anomaly.py`, thresholds in `config.py`), REST routers, a WebSocket feed to the UI and a built-in `simulator.py` so you can try it without hardware.
- `frontend/`: React + Vite + Tailwind dashboard (devices, sensors, network monitor, alerts, camera).
- `mosquitto/`: broker config with an ACL; credentials are created locally (see `mosquitto/README.txt`).

## Run
```bash
cd backend && pip install -r requirements.txt && uvicorn main:app --reload
cd frontend && npm install && npm run dev
```
Without ESP32 hardware the simulator feeds demo devices and alerts. For real nodes, set your own WiFi and MQTT credentials in each sketch (the values in the repo are placeholders).

## Stack
Python, FastAPI, MQTT (Mosquitto), React, Vite, Tailwind CSS, ESP32 (Arduino)
