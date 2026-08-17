# restorm-template-server-dotnet

The official Restorm code-generation template for an **Express +
TypeScript** server. Restorm's API designer feeds it the design's JSON
context (models, enums, route groups) and it renders a runnable project:
typed models and an in-memory data layer seeded from the design's named
examples, and one Express router per route group with the design's auth
and cache contracts applied.

## Fork this repo

Community templates are forks of this one:

1. Fork, then edit `template/` (Jinja2, Copier format — `copier.yml`
   drives it; the design context is available as `ctx`).
2. Keep `restorm-template.json` accurate — `contextVersions` declares the
   Restorm context versions your template understands; Restorm refuses a
   mismatch before rendering anything.
3. In Restorm, point the Code section's *Repository* source at your fork
   (`owner/repo`) — or at a local checkout while developing.
4. The context shape is documented by `docs/design-codegen-context.schema.json`
   (copied from the Restorm repo, one file per context version).

Notes for template authors:
- Restorm renders templates in a SANDBOX (Pyodide MEMFS). Shell-based
  `_tasks`/`_migrations` are refused there — keep logic in the template
  or in sandboxed `hooks/pre_gen.py` / `hooks/post_gen.py`.
- A route's `cacheSeconds` intention becomes a `Cache-Control` header
  here; volumetry/traffic intentions travel in the context but real
  caching strategy is each template's own choice.

## CI

Every push regenerates the project from `reference/answers.yml` (the
petstore reference design) with REAL Copier, builds it, boots it and
smoke-tests a served route — a broken template cannot ship.
