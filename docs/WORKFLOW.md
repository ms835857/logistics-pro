# Logistics Pro workflow

```mermaid
flowchart LR
    A["Receive a request"] --> B["Select a module"] --> C["Use the database"]
```

![Receive a request → Select a module → Use the database](media/workflow.png)

Run `npm run build` and `npm test -- --runInBand` in the backend folder. Inspect module wiring before integration testing.
