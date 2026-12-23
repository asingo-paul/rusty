# Logging infrastructure

Logs from all machines should reach one searchable place.

Common way: the app writes structured JSON to standard output, an agent collects it, and a system such as Loki or Elasticsearch stores it.

Decide how long to keep logs, remove personal data and secrets, and add a request ID so one request can be followed everywhere.
