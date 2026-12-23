# Rust-based IoT gateway

Connects Modbus devices to an MQTT broker.

**Stage:** [7: Systems Programming and Hardware Integration](../../goals.md)  
**Practises:** everything in Stage 7, async, resilience

## Requirements

- [ ] Polls devices and publishes telemetry
- [ ] Stores readings while the network is down
- [ ] Devices are set in a config file

## Test data to create

These files are empty. Fill them with your own data, including awkward cases: `samples/gateway.toml`, `samples/telemetry.json`.

## Finished when

- [ ] Everything above works
- [ ] `cargo fmt` has been run and `cargo clippy` gives no warnings
- [ ] You can explain the design without looking at the code

## Stretch goal

Accept commands from MQTT and send them to devices.

## My notes

_What was hard, what I would change, what I learned._
