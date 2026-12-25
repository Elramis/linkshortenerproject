---
applyTo: "app/**,components/**,data/**"
---

# Data mutations

- Perform all application data mutations through Server Actions. Do not mutate application data directly from Client Components, Server Components, Route Handlers, or client-side requests.
- Call Server Actions from Client Components. Keep the action boundary explicit; do not call an action from a Server Component.
- Give every Server Action strict, explicit argument types. Accept typed, serializable values rather than `FormData`; do not use `FormData` as an argument type.
- Validate every value received by a Server Action with a Zod schema before using it or passing it to a data helper. Derive action argument types from the schema where practical, and handle validation failures explicitly.
- Keep database mutation helpers in the root `data/` directory. Helpers should expose focused, typed operations and encapsulate Drizzle ORM queries.
- Server Actions must delegate database work to helpers in `data/`. Never import or interact with Drizzle directly, build database queries, or execute raw SQL in a Server Action.
- Apply the application's authentication and authorization requirements to each Server Action before performing a mutation.
