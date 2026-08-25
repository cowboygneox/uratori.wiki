**uratori** (裏取り) is a definition engine you deploy: write what your
numbers *mean* in a small definition language, push facts at the engine, and
read back computed, versioned, explainable answers -- over HTTP and over a
websocket.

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
| [The definition language](Language) | Writing `.fig`: indexes, measures, figures, readings, projections. |

These pages are rendered from
[`docs/`](https://github.com/cowboygneox/uratori/tree/main/docs) on every
change to them. Edits belong there, not here -- anything written directly in
the wiki is overwritten by the next sync.
