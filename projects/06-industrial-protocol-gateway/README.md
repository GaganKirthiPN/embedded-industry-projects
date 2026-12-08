# Project 06 — Industrial Protocol Gateway

## Objective
Build a protocol gateway demonstrator that receives data over a serial interface and forwards structured telemetry to an application or cloud endpoint.

## Skills
- UART and RS-485 physical-layer concepts.
- Modbus RTU framing, CRC and register mapping.
- Timeouts, retries and malformed-frame handling.
- MQTT or HTTP application-layer integration.
- Watchdogs, bounded buffers and reconnect logic.

## Milestones
1. Study the exact transceiver and MCU datasheets.
2. Implement a host-side frame parser and tests.
3. Test CRC, length, timeout and invalid-address cases.
4. Connect an isolated low-voltage lab setup.
5. Add telemetry forwarding and reconnect behaviour.
6. Document bus termination, biasing and electrical constraints.

Use an isolated, current-limited lab setup. Do not connect to a live industrial bus without authorisation and an approved test plan.
