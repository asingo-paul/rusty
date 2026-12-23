# Design an authentication system

Try to answer aloud for one or two minutes before reading on.

## Model answer

First I would ask who the clients are and whether access must be cancelled at once. For a web app: hash passwords with Argon2id, create a random session ID after login, and send it in a `Secure`, `HttpOnly`, `SameSite` cookie. Middleware loads the user, and each action checks permission. I would add rate limits, equal error messages, a safe password reset and an audit log.

## Points to mention

- Hashing
- Sessions versus tokens
- Rate limits
- Authorization per record

## Likely follow-up questions

- How do you cancel a JWT?
- How do you prevent CSRF?

## My version

_Write your own answer, with an example from one of your projects._
