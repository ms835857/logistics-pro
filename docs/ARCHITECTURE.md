# Logistics Pro · Code map

NestJS, TypeScript, MongoDB and PostgreSQL

[Follow the workflow](WORKFLOW.md)

- [`backend-nest/src/main.ts`](../backend-nest/src/main.ts)
- [`backend-nest/src/app.module.ts`](../backend-nest/src/app.module.ts)
- [`backend-nest/src/modules`](../backend-nest/src/modules)
- [`backend-nest/src/database`](../backend-nest/src/database)

## Integration boundaries

Keep database credentials local. The tracked dependencies and build output need separate cleanup review. Do not use production order data.

[Local validation](RUNBOOK.md)
