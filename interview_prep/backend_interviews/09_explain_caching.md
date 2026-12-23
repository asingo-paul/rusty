# Explain caching

Try to answer aloud for one or two minutes before reading on.

## Model answer

Caching keeps a result to avoid repeating slow work. With *cache-aside*, I look in the cache first, and on a miss read the database and store the result with an expiry time. The hard part is outdated data, so I decide how old it may be, and remove entries on changes. I measure before adding one.

## Points to mention

- Cache-aside
- Expiry
- Invalidation

## Likely follow-up questions

- What is a cache stampede?
- What should never be cached for everyone?

## My version

_Write your own answer, with an example from one of your projects._
