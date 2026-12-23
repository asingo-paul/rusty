# Authentication versus authorization

**Authentication** answers "who are you?". **Authorization** answers "may you do this?".

Authentication comes first. If it fails, answer 401; if the user is known but not permitted, answer 403.

Check permission on every request, including for the specific record: a logged-in user may still not be allowed to read invoice 7.
