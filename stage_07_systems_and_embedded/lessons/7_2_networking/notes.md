# 7.2 Networking: notes

Read each part, then write your own example in the matching numbered file.

## TCP

A connection that delivers bytes reliably and in order. It is a **stream**: it doesn't keep your message boundaries, so one `write` may arrive in several reads.

_Practise in [01_tcp.rs](01_tcp.rs)_

## UDP

Sends separate messages (*datagrams*) without a connection. They may be lost, repeated or arrive out of order. Good for DNS, video and frequent readings.

_Practise in [02_udp.rs](02_udp.rs)_

## IP addressing

Identifies a network interface: IPv4 `192.168.1.10` or IPv6 `2001:db8::1`. `127.0.0.1` is this machine. `0.0.0.0` when listening means all interfaces.

_Practise in [03_ip_addressing.rs](03_ip_addressing.rs)_

## Ports

A number from 0 to 65535 that selects a program on a machine: 443 for HTTPS, 5432 for PostgreSQL. On Linux, ports below 1024 normally need extra rights.

_Practise in [04_ports.rs](04_ports.rs)_

## DNS

Translates names to addresses: A records for IPv4, AAAA for IPv6. Answers are cached for a time (TTL). Test with `dig example.com`.

_Practise in [05_dns.rs](05_dns.rs)_

## Sockets

The endpoint a program uses for communication, combining an address, a port and a protocol. Rust offers `TcpListener`, `TcpStream` and `UdpSocket`.

_Practise in [06_sockets.rs](06_sockets.rs)_

## TCP clients and servers

Server: bind, accept in a loop, and handle each connection in its own task. Client: connect, write, read. A read of **0 bytes** means the other side closed.

_Practise in [07_tcp_clients_and_servers.rs](07_tcp_clients_and_servers.rs)_

## Network protocols

An agreement on message format and order. On TCP you must mark where messages end: with a line break, or by sending the length first.

_Practise in [08_network_protocols.rs](08_network_protocols.rs)_

## Serialization

Turning data into bytes to store or send: JSON for readability, a binary format for size. In Rust, usually with `serde`.

_Practise in [09_serialization.rs](09_serialization.rs)_

## Deserialization

Turning bytes back into data. Treat input as hostile: limit the size, check lengths, and return errors instead of panicking.

_Practise in [10_deserialization.rs](10_deserialization.rs)_

## Network error handling

Expect refused connections, timeouts, resets and half-received messages. Set timeouts, and retry with growing, slightly random delays only when repeating is safe.

_Practise in [11_network_error_handling.rs](11_network_error_handling.rs)_

## Common mistakes

- Assuming one read gives one message.
- Trusting a length field without a maximum.

When you are ready, take the [quiz](quiz.md).

## My own notes

_What surprised me, what I still find difficult, my own examples._
