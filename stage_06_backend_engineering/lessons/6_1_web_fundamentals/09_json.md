# JSON

JSON is a text format for data: objects `{}`, arrays `[]`, strings, numbers, `true`, `false` and `null`.

Example: `{"id": 7, "name": "Pump", "active": true}`. Keys need double quotes, and comments and trailing commas aren't allowed.

In Rust, `serde` with `serde_json` converts between JSON and structs. Dates have no JSON type; use ISO 8601 text such as `2026-01-31T10:00:00Z`.
