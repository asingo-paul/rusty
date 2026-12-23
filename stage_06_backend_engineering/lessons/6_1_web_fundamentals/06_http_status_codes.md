# HTTP status codes

The first digit gives the group: 2xx success, 3xx redirect, 4xx the client's request is the problem, 5xx the server failed.

The most useful: 200 OK, 201 Created, 204 No Content, 400 Bad Request, 401 not authenticated, 403 not allowed, 404 Not Found, 409 Conflict, 422 invalid content, 429 Too Many Requests, 500 Internal Server Error, 503 Unavailable.

Don't return 200 with an error inside the body.
