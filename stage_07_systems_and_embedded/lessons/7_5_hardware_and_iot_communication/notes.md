# 7.5 Hardware and IoT communication: notes

Read each part, then write your own example in the matching numbered file.

## Serial communication

Bytes over a wire: baud rate, data bits, parity and stop bits must match, as in "9600 8N1". RS-232 joins two devices; RS-485 allows many on longer cables.

_Practise in [01_serial_communication.rs](01_serial_communication.rs)_

## Modbus RTU

An industrial protocol over serial, usually RS-485. One master asks, and the addressed slave answers. A frame has address, function, data and a CRC-16. Silence separates the frames.

_Practise in [02_modbus_rtu.rs](02_modbus_rtu.rs)_

## Modbus TCP

The same functions over TCP, normally port 502. A 7-byte MBAP header replaces the address and CRC. It has no encryption or login, so keep it on a protected network.

_Practise in [03_modbus_tcp.rs](03_modbus_tcp.rs)_

## MQTT

Publish and subscribe through a **broker**. Clients publish to topics such as `site1/pump/temp`. QoS 0 is at most once, 1 at least once (duplicates possible) and 2 exactly once.

_Practise in [04_mqtt.rs](04_mqtt.rs)_

## Device communication

Requests need a timeout, a limited number of retries and a check that the answer fits the question. Give one task ownership of the port, and send it requests over a channel.

_Practise in [05_device_communication.rs](05_device_communication.rs)_

## Sensor data processing

Convert raw values (scale and offset), check that they are plausible, smooth them if needed, and keep the unit and time of measurement.

_Practise in [06_sensor_data_processing.rs](06_sensor_data_processing.rs)_

## Protocol parsing

Work step by step: find the start, check the length, check the CRC, then read the fields. Return "need more data" separately from "invalid". Test with damaged frames.

_Practise in [07_protocol_parsing.rs](07_protocol_parsing.rs)_

## Device state management

Use an enum such as `Connecting`, `Online`, `Faulted`, `Offline`. Impossible combinations disappear, and every change of state is visible.

_Practise in [08_device_state_management.rs](08_device_state_management.rs)_

## Telemetry

Measurements sent to a central place with device ID, time, value and unit. Use the time of measurement, not of arrival. Send in batches to save data.

_Practise in [09_telemetry.rs](09_telemetry.rs)_

## Edge computing

Process data near the device: filter, combine and react locally. The system keeps working when the connection fails, and sends stored data later.

_Practise in [10_edge_computing.rs](10_edge_computing.rs)_

## Common mistakes

- Mixing up word order when two registers form a 32-bit value.
- Treating the last known value as current after the device has gone silent.

When you are ready, take the [quiz](quiz.md).

## My own notes

_What surprised me, what I still find difficult, my own examples._
