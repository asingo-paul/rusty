# TCP client and server

A server with several clients, using a protocol you design.

**Stage:** [7: Systems Programming and Hardware Integration](../../goals.md)  
**Practises:** sockets, framing, serialization

## Requirements

- [ ] Serves several clients at once
- [ ] Messages are framed, so partial reads are handled
- [ ] A client leaving doesn't affect the others

## Test data to create

These files are empty. Fill them with your own data, including awkward cases: `samples/messages.txt`.

## Finished when

- [ ] Everything above works
- [ ] `cargo fmt` has been run and `cargo clippy` gives no warnings
- [ ] You can explain the design without looking at the code

## Stretch goal

Turn it into a chat server.

## My notes

_What was hard, what I would change, what I learned._
