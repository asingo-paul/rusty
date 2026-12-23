# Stage 7: Systems Programming and Hardware Integration

**Objective:** Understand the lower-level engineering capabilities that make Rust powerful.  
**Target:** Week 14 onward (a target, not a deadline)

## What to expect

You go below the application: the operating system, raw bytes, network sockets and hardware. Projects can use simulated devices, so you can start without buying a board.

**Likely sticking point:** Byte order, partial reads from sockets and serial ports, and proving that an `unsafe` block is sound.

## What you should be able to do

### [7.1 Operating systems fundamentals](lessons/7_1_operating_systems_fundamentals/)

- [ ] Explain processes, threads, system calls and virtual memory
- [ ] Use Linux tools to inspect a running program

### [7.2 Networking](lessons/7_2_networking/)

- [ ] Write a TCP client and server that cope with partial reads and disconnects
- [ ] Choose between TCP and UDP for a given job

### [7.3 Low-level Rust](lessons/7_3_low_level_rust/)

- [ ] Say what `unsafe` allows and what you must then guarantee yourself
- [ ] Call a C function from Rust
- [ ] Read and write binary data with the correct byte order

### [7.4 Embedded Rust](lessons/7_4_embedded_rust/)

- [ ] Explain what `no_std` removes
- [ ] Describe when to use GPIO, UART, SPI and I2C
- [ ] Cross-compile and flash a program, or run one in an emulator

### [7.5 Hardware and IoT communication](lessons/7_5_hardware_and_iot_communication/)

- [ ] Parse a Modbus frame and check its CRC
- [ ] Publish telemetry over MQTT
- [ ] Handle a device that goes silent

## What you will build

1. [TCP client and server](projects/p01_tcp_client_and_server/README.md): A server with several clients, using a protocol you design.
2. [Serial communication utility](projects/p02_serial_communication_utility/README.md): Sends and receives data over a serial port.
3. [Modbus device reader](projects/p03_modbus_device_reader/README.md): Reads registers from a Modbus device or simulator.
4. [Sensor monitoring application](projects/p04_sensor_monitoring_application/README.md): Collects readings and raises alerts.
5. [Rust-based IoT gateway](projects/p05_rust_based_iot_gateway/README.md): Connects Modbus devices to an MQTT broker.

## Ready to move on?

Pass the [exit assessment](exit_assessment/brief.md): Build a Rust application that communicates with an external device or simulates a hardware communication protocol.
