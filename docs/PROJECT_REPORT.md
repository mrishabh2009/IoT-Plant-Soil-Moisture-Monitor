# Project Report: IoT Plant Soil-Moisture Monitoring Dashboard

## 1. Introduction

The IoT Plant Soil-Moisture Monitoring Dashboard is a Node-RED project that demonstrates how moisture readings can be monitored and classified using a dashboard. Simulated readings are processed and displayed through Dashboard 2.0.

## 2. Objectives

- Display soil-moisture readings on a dashboard.
- Show the latest moisture percentage using a gauge.
- Detect readings below a 30% threshold.
- Display whether watering is needed.
- Plot moisture readings on a line chart.

## 3. Software and Tools

- Node.js
- Node-RED
- FlowFuse Node-RED Dashboard 2.0
- Inject, Switch, Change, Gauge, Text, and Chart nodes

## 4. System Architecture

Inject nodes generate numeric moisture readings. The Switch node checks whether `msg.payload` is less than 30. Its first output represents low moisture and sets the status to **Water Needed**. Its second output represents 30% or above and sets the status to **Soil Moist**. The dashboard displays the reading, status, and history chart.

## 5. Implementation

### 5.1 Simulated inputs

Three Inject nodes provide numeric values: 25, 45, and 75.

### 5.2 Threshold decision

The Switch node applies the rule `msg.payload < 30`. Values below 30 follow the low-moisture output. All other values follow the second output.

### 5.3 Status generation

Two Change nodes set the payload to either `Water Needed` or `Soil Moist`, which is displayed by a Dashboard Text widget.

### 5.4 Dashboard

The Dashboard 2.0 page contains a gauge for the current moisture percentage, a text widget for plant status, and a line chart for moisture history.

## 6. Testing and Results

| Input | Expected status | Result |
|---:|---|---|
| 25% | Water Needed | Passed |
| 45% | Soil Moist | Passed |
| 75% | Soil Moist | Passed |

All three simulated test cases were verified in the dashboard.

## 7. Conclusion

The project demonstrates a basic IoT-style monitoring workflow using Node-RED. Simulated moisture data is evaluated against a 30% threshold and presented through a dashboard. A future version could replace the Inject nodes with a physical soil-moisture sensor connected to an ESP32.

## 8. Scope and Limitation

The current implementation uses simulated values. It does not claim to measure real soil moisture or automatically control a water pump.
