# Cookies

A cookie is a small piece of text the server asks the browser to keep with `Set-Cookie`. The browser sends it back automatically.

For login cookies set `HttpOnly` (hidden from JavaScript), `Secure` (HTTPS only) and `SameSite` (limits sending from other sites).

Because cookies are sent automatically, consider **CSRF**: another site causing requests in the user's name.
