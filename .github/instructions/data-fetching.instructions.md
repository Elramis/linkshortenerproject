---
applyTo: "app/**,data/**"
---

# Data fetching

- Fetch application data only from React Server Components. Server Components must call the data helper functions directly; do not fetch application data from Client Components or through client-side effects, hooks, browser requests, or client-side query libraries.
- Put database-access helper functions in the root `data/` directory. These helpers should expose focused, typed operations and encapsulate the Drizzle ORM queries.
- Do not import the database client or Drizzle ORM into Server Components, build queries there, or execute raw SQL there. Server Components should call a helper from `data/` and render its result.
- Keep modules in `data/` server-only. Never import data helpers into Client Components or modules used by the client bundle. For interactive UI, fetch in a Server Component and pass the required serializable data to Client Components as props.
