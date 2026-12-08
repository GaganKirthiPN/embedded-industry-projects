# Project 03 — Diesel Generator Monitoring Gateway

## Objective
Develop an IoT gateway concept for recording generator operating parameters, status events and trends.

This project extends the user's earlier academic interest in IoT-based DG monitoring into a more structured engineering portfolio.

## Suggested signals
Use simulated or authorised low-voltage interface data initially: voltage, current, frequency, temperature, run status, alarm state and runtime counter.

## Skills
- Embedded C and sensor/interface acquisition.
- Data validation, timestamping and event logs.
- MQTT/HTTP telemetry and offline buffering.
- Dashboard design and alert logic.
- Test cases for sensor faults and communication loss.

## Milestones
1. Define the generator data interface and requirements.
2. Create a synthetic dataset with clear labels.
3. Build a host-side parser and validation tests.
4. Implement an MCU gateway using safe, documented interfaces.
5. Add telemetry and local event storage.
6. Test missing, stale and out-of-range inputs.
7. Document limitations and test evidence.

Do not connect to generator power circuits or control wiring without qualified supervision and approved isolation/interface design.
