# HTTP methods

| Method | Use | Safe | Idempotent |
|---|---|---|---|
| GET | Read | Yes | Yes |
| POST | Create or start something | No | No |
| PUT | Replace | No | Yes |
| PATCH | Change part | No | Not guaranteed |
| DELETE | Remove | No | Yes |

*Safe* means it isn't meant to change anything. *Idempotent* means repeating it has the same effect as doing it once, so it can be retried.
