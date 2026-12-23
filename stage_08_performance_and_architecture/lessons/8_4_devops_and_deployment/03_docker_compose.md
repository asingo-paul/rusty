# Docker Compose

Compose describes several containers in one file, for example your API, PostgreSQL and Redis. `docker compose up` starts them all.

Services reach each other by name, so the database host is `db` and not `localhost`. Use a **volume** to keep database data.

`depends_on` alone waits only for the container to start; add a health check to wait until it is ready.
