# IoT Plant Soil-Moisture Monitoring Dashboard

A Node-RED dashboard project demonstrating soil-moisture monitoring with simulated sensor readings and threshold-based status detection.

## Project overview

The flow accepts simulated moisture values (25%, 45%, and 75%), checks each value against a 30% threshold, and updates a dashboard with:
- A soil-moisture gauge (0–100%)
- A plant status message (Water Needed / Soil Moist)
- A moisture history line chart

> **Note:** This implementation uses Node-RED Inject nodes to simulate readings. It does not yet use a physical soil-moisture sensor or ESP32.

## Decision logic

| Moisture | Condition | Dashboard status |
|---:|---|---|
| 25% | Below 30% | Water Needed |
| 45% | 30% or above | Soil Moist |
| 75% | 30% or above | Soil Moist |

## Software

- Node.js
- Node-RED
- FlowFuse Node-RED Dashboard 2.0 (`@flowfuse/node-red-dashboard`)

## Run the project

1. Install Node.js and Node-RED.
2. Install `@flowfuse/node-red-dashboard` through the Node-RED Palette Manager.
3. Open `http://localhost:1880`.
4. Import `flows.json` using **Menu → Import**.
5. Deploy the flow.
6. Open `http://localhost:1880/dashboard`.
7. Click the Inject nodes (25%, 45%, and 75%) to simulate readings.

## Repository contents

- `flows.json` — exported Node-RED flow.
- `docs/PROJECT_REPORT.md` — project report.
- `screenshots/` — dashboard and flow screenshots (to be added).

## Test results

- 25% → Water Needed — Passed
- 45% → Soil Moist — Passed
- 75% → Soil Moist — Passed

## Future improvements

- Connect a physical soil-moisture sensor to an ESP32.
- Send live readings using MQTT or HTTP.
- Add low-moisture notifications.

## Author

Rishabh Mahajan
