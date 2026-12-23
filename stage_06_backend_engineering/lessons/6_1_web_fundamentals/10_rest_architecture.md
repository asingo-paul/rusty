# REST architecture

REST organises an API around **resources** with addresses, and uses HTTP methods for actions: `GET /assets/7`, not `/getAsset?id=7`.

Good habits: plural nouns, correct status codes, stateless requests, pagination for lists, and one consistent error format.

Many "REST" APIs follow only part of the original definition. Consistency matters most.
