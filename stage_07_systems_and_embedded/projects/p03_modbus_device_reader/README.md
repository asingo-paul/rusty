# Modbus device reader

Reads registers from a Modbus device or simulator.

**Stage:** [7: Systems Programming and Hardware Integration](../../goals.md)  
**Practises:** binary parsing, byte order, protocols

## Requirements

- [ ] Builds requests and parses responses
- [ ] Checks the CRC for RTU and the header for TCP
- [ ] Reports Modbus exception codes clearly

## Test data to create

These files are empty. Fill them with your own data, including awkward cases: `samples/register_map.csv`, `samples/rtu_frames.txt`, `samples/tcp_frames.txt`.

## Finished when

- [ ] Everything above works
- [ ] `cargo fmt` has been run and `cargo clippy` gives no warnings
- [ ] You can explain the design without looking at the code

## Stretch goal

Write registers as well as reading them.

## My notes

_What was hard, what I would change, what I learned._
