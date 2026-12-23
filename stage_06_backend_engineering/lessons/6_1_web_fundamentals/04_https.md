# HTTPS

HTTPS is HTTP inside an encrypted TLS connection. It gives **privacy** (others can't read it), **integrity** (others can't change it unnoticed) and **identity** (a certificate shows the server controls that domain).

It doesn't prove that a site is honest.

Use it everywhere. In production, a proxy in front of your app often handles the certificates.
