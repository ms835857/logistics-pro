# Logistics Pro · Local guide

## Requirements

NestJS, TypeScript, MongoDB and PostgreSQL

## Setup and review

Use an isolated copy of `backend-nest`. Install the locked dependencies with `npm ci` there. Review database settings locally, provide disposable databases, then use `npm run start:dev`.

## Verify the result

Run `npm run build` and `npm test -- --runInBand` in the backend folder. Inspect module wiring before integration testing.

## Before sharing

Keep database credentials local. The tracked dependencies and build output need separate cleanup review. Do not use production order data.

[Recorded checks](../PROJECT_STATUS.md)
