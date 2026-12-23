# Stage 6: Backend Engineering with Rust

**Objective:** Become capable of building complete backend services.  
**Target:** Weeks 11–13 (a target, not a deadline)

## What to expect

You build real services with a database, users and security. Much of this stage is general backend knowledge that applies in any language.

**Likely sticking point:** Long Axum handler type errors, and keeping database code separate from handler code.

## What you should be able to do

### [6.1 Web fundamentals](lessons/6_1_web_fundamentals/)

- [ ] Describe a request from the browser to the server and back
- [ ] Choose the right HTTP method and status code
- [ ] Separate authentication from authorization

### [6.2 Rust web development](lessons/6_2_rust_web_development/)

- [ ] Build routes that read input, validate it and return JSON
- [ ] Share state between handlers and add middleware

### [6.3 Databases](lessons/6_3_databases/)

- [ ] Design related tables with keys and constraints
- [ ] Write joins, and explain what an index costs and saves
- [ ] Use a transaction where partial changes would be wrong

### [6.4 Database integration](lessons/6_4_database_integration/)

- [ ] Run migrations and query PostgreSQL through a connection pool
- [ ] Turn database errors into suitable API responses

### [6.5 Authentication and security](lessons/6_5_authentication_and_security/)

- [ ] Store passwords safely and protect routes by role
- [ ] Explain how prepared statements stop SQL injection
- [ ] Keep secrets out of git

### [6.6 Production backend engineering](lessons/6_6_production_backend_engineering/)

- [ ] Trace one request through structured logs
- [ ] Shut down without dropping work in progress
- [ ] Test the API against a real test database

## What you will build

1. [User authentication API](projects/p01_user_authentication_api/README.md): Lets users register, log in and reach protected routes.
2. [Inventory REST API](projects/p02_inventory_rest_api/README.md): The inventory system as a web API.
3. [PostgreSQL-backed asset management API](projects/p03_postgresql_backed_asset_management_api/README.md): Tracks assets, who holds them and their history.
4. [Background job processing service](projects/p04_background_job_processing_service/README.md): A service that takes jobs from PostgreSQL and runs them.
5. [Multi-tenant backend application](projects/p05_multi_tenant_backend_application/README.md): One backend that serves several organisations separately.

## Ready to move on?

Pass the [exit assessment](exit_assessment/brief.md): Build and deploy a tested API using Axum, PostgreSQL, SQLx, authentication, logging and proper error handling.
