# How the internet works

The internet is a network of networks. Data is cut into **packets**, and routers pass each packet on toward its **IP address**.

When you open a site: DNS turns the name into an address, the browser opens a connection (TCP, or QUIC for HTTP/3), sets up encryption, sends an HTTP request, and receives a response.

Each layer relies on the one below: HTTP on TCP, TCP on IP.
