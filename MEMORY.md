# Logistics Pro · Maintenance decisions

Retain NestJS, TypeScript, MongoDB and PostgreSQL to preserve the existing workflow from receive a request to use the database.

Keep database credentials local. The tracked dependencies and build output need separate cleanup review. Do not use production order data.

[Code map](docs/ARCHITECTURE.md)
