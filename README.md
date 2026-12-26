# Logistics Pro

Logistics Pro contains a NestJS backend for clients, inventory, suppliers, orders, shipments and dashboard data. The checked-in backend lives under backend-nest.

**Built with NestJS, TypeScript, MongoDB and PostgreSQL**

## Getting started

Use an isolated copy of `backend-nest`. Install the locked dependencies with `npm ci` there. Review database settings locally, provide disposable databases, then use `npm run start:dev`.

Keep database credentials local. The tracked dependencies and build output need separate cleanup review. Do not use production order data.

## Project guide

[Project brief](PRD.md) · [Run locally](docs/RUNBOOK.md) · [Architecture](docs/ARCHITECTURE.md) · [Review status](PROJECT_STATUS.md)

![Receive a request → Select a module → Use the database](docs/media/workflow.png)
