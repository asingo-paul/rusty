# Database backups

A backup counts only once you have **restored** it successfully.

Use `pg_dump` for small databases, and base backups with WAL archiving to return to a chosen moment. Copies in another place protect against losing the server. A replica isn't a backup: it copies mistakes too.

Decide two numbers: how much data you may lose (RPO) and how long recovery may take (RTO).
