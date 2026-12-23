# Request headers

Request headers carry information about the request.

Common ones: `Host` (which site), `Content-Type` (format of the body), `Accept` (wanted format), `Authorization` (credentials), `Cookie`, and `User-Agent` (the client program).

Names aren't case-sensitive. Clients can send anything, so treat header values as untrusted input.
