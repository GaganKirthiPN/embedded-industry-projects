# Project 01 — Industrial Motor Condition Monitoring

## Objective
Build an educational monitoring node that collects documented motor-related signals and presents condition trends. Begin with synthetic data or low-voltage bench signals before any physical motor instrumentation.

## Skills
- Embedded C and peripheral drivers.
- Sensor interfaces and ADC sampling.
- Sampling, filtering, RMS and windowed features.
- MQTT telemetry and dashboard integration.
- Data validation and anomaly-detection baselines.
- Unit and integration testing.

## Suggested architecture
Sensor / safe signal source -> MCU sampling -> filtering and feature extraction -> local event logic -> MQTT gateway -> dashboard and data store.

## Milestones
1. Define requirements, sensor characteristics and safety boundaries.
2. Parse the repository synthetic telemetry dataset.
3. Implement host-side feature extraction and tests.
4. Implement MCU acquisition using a documented sensor and board.
5. Add communications, reconnect and buffering behaviour.
6. Compare a transparent baseline with a documented ML model.
7. Measure latency, memory and communication reliability.
8. Publish test evidence and limitations.

## Acceptance evidence
- Dataset card and units.
- Reproducible feature extraction.
- Unit tests including invalid input.
- Firmware build and target identity.
- Hardware test logs only if actually performed.
- Dashboard screenshots and limitations.

Do not claim predictive maintenance capability from a small synthetic sample.
