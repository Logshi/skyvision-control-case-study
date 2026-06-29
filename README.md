# SkyVision Control — Balloon Flight Safety & Telemetry Platform

> **This is a sanitized portfolio case study.** Sensitive business information, customer data, deployment details, real flight data, camera footage and proprietary implementation details are intentionally omitted.

A case study of a safety and telemetry platform designed for hot-air balloon operations: an embedded sensor module, a tablet application for the operator, RTSP camera monitoring, and AI vision modules — feeding a live telemetry dashboard.

## Problem

Hot-air balloon operations need real-time awareness of flight conditions and surroundings: position, altitude, climb/descent rate, orientation, environmental data, and a visual feed. The goal of this system is to consolidate sensor telemetry and camera monitoring into a single, readable interface that supports safer operation.

## System Overview

The platform spans four layers — embedded sensing, a mobile operator app, camera/AI monitoring, and a telemetry dashboard — connected over a local network.

## Hardware Layer

- ESP32-based sensor module
- Local power and wireless connectivity
- Designed for the constraints of an airborne, mobile environment

## Sensor Layer

The sensor module collects:

- GPS position
- Barometric altitude and pressure
- IMU (orientation / motion)
- Temperature
- Speed, heading, altitude derivatives

## Mobile App Layer

- Flutter application for an Android tablet
- Operator-facing telemetry and status screens
- Connects to the sensor module and camera layer over the local network

## Camera / AI Layer

- RTSP camera monitoring
- YOLO / TensorFlow Lite vision modules for image-processing tasks (e.g., person detection)
- Designed to run alongside the telemetry pipeline

## Telemetry Dashboard

- Live flight-data visualization
- Camera monitoring view
- Status and alerting surfaces

## Safety Use Cases

- Continuous awareness of altitude, position and environmental conditions
- Visual monitoring through onboard cameras
- Consolidated data so the operator reads one interface, not many instruments

## Architecture

```
Sensor Module
ESP32 + GPS + IMU + Barometer + Temperature/Pressure
        |
Wireless / Local Network
        |
Flutter Android Tablet App
        |
Telemetry Dashboard + Camera Monitoring
        |
AI Modules / RTSP / YOLO / TFLite
```

## Privacy Notice

This is a sanitized portfolio case study. Sensitive business information, customer data, deployment details, real flight locations, camera footage, proprietary hardware connections and commercial architecture decisions are intentionally omitted. The repository documents the engineering approach, not the production system.

## What I Learned

- Designing a multi-layer embedded + mobile + AI system
- Integrating ESP32 sensor telemetry with a Flutter operator app
- Combining RTSP camera monitoring with on-device AI vision
- Presenting live telemetry in a single, operator-friendly dashboard
- Reasoning about safety-critical, real-time data flows

## Roadmap

- [ ] Publish sanitized demo screenshots with placeholder data
- [ ] Add a small, non-sensitive demo of the telemetry data model
- [ ] Document the sensor-to-dashboard data contract (sanitized)
- [ ] Describe testing approach for the pipeline

## License

MIT — see [LICENSE](LICENSE).
