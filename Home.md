**uratori** (裏取り) makes every number in your product mean something both
sides can read: what a number means is written down in a small definition
language a product owner can review, the engine computes exactly what is
written, and every answer carries the versioned definition that produced it
-- over HTTP and over a websocket.

```bash
docker run -p 8080:8080 \
  -e DATABASE_URL=postgres://user:pass@your-postgres:5432/uratori \
  cowboygneox/uratori:latest
```

| | |
|---|---|
| [Concepts](Concepts) | Facts, schemas, definitions, versions, tenants -- the model in full. Start here. |
| [Setup](Setup) | Deploying the container: environment, database, token, health, upgrades. |
| [HTTP & websocket API](HTTP-API) | Every route and frame, with request and response shapes. |
| [The definition language](Language) | Writing `.fig`: facts, groups, filters, measures, figures, readings, projections, summaries. |
| [The built-in UI](UI) | The investigation surface at `/ui/`: definitions as written, dependency traces, facts, and the activity log. |

These pages are rendered from
[`docs/`](https://github.com/cowboygneox/uratori/tree/main/docs) on every
change to them. Edits belong there, not here -- anything written directly in
the wiki is overwritten by the next sync.
