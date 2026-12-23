# HTTP

HTTP is a request-and-response protocol. A request has a method, a path, headers and sometimes a body. A response has a status code, headers and usually a body.

It is **stateless**: the server doesn't remember earlier requests by itself. Cookies or tokens identify returning users.

Try `curl -v https://example.com` to see a real exchange.
