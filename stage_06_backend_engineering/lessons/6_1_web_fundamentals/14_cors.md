# CORS

Browsers normally stop JavaScript on one *origin* (scheme, host and port) from reading responses from another. **CORS** lets a server allow chosen origins with `Access-Control-Allow-Origin`.

For some requests, the browser first sends an `OPTIONS` *preflight* to ask permission.

CORS is enforced by browsers. It doesn't protect your API from `curl` or other servers, so you still need authentication.
