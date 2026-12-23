# Sessions

A session connects many requests to one logged-in user. The server creates a random ID, stores the session data, and gives the ID to the browser in a cookie.

Advantage: logging out or blocking a user takes effect at once. Cost: the server needs a lookup for each request, often in Redis or the database.

Create a new ID after login, and let sessions expire.
