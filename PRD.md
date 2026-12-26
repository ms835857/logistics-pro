# Logistics Pro · Project brief

Logistics Pro contains a NestJS backend for clients, inventory, suppliers, orders, shipments and dashboard data. The checked-in backend lives under backend-nest.

## User story

As a logistics developer, I want to trace how an order and a shipment reach their storage layers.

## Scope

Receive a request → Select a module → Use the database

Keep database credentials local. The tracked dependencies and build output need separate cleanup review. Do not use production order data.

## Acceptance checks

- [ ] Run `npm run build` and `npm test -- --runInBand` in the backend folder.
- [ ] Inspect module wiring before integration testing.
