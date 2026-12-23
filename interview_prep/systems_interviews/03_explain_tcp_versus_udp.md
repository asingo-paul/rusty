# Explain TCP versus UDP

Try to answer aloud for one or two minutes before reading on.

## Model answer

TCP makes a connection and delivers bytes reliably and in order, with flow and congestion control. UDP sends separate messages without guarantees, with little overhead. TCP suits web and database traffic; UDP suits DNS, live media, and protocols that add their own reliability, such as QUIC.

## Points to mention

- Reliable stream
- Separate datagrams
- Message framing

## Likely follow-up questions

- Why does TCP need message framing?
- Why does HTTP/3 use QUIC?

## My version

_Write your own answer, with an example from one of your projects._
