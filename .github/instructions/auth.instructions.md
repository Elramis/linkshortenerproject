---
applyTo: "**/*"
---

# Authentication and authorization

- Clerk is the only authentication and identity provider in this application. Use Clerk for sign-in, sign-up, session management, user identity, and authentication checks.
- Before generating or changing any Clerk-related code, load and follow the `clerk-nextjs-patterns` skill. Treat the skill and the installed Clerk SDK as the source of truth for current APIs and Next.js conventions.
- Do not add another authentication provider or implement authentication independently. This includes custom password handling, session or token issuance, auth cookies, and alternative auth libraries or services.
- Use Clerk's server APIs in Server Components, Route Handlers, and Server Actions, and its client APIs in Client Components, following the skill's server/client guidance. Do not mix the two.
- Protect each protected page, Route Handler, and Server Action at the resource itself using the current Clerk pattern from the skill. Middleware or `proxy.ts` setup alone is not authorization.
- Keep `clerkMiddleware()` bare unless the skill specifically calls for otherwise; do not introduce deprecated route matcher patterns.
- Use Clerk's user ID as the identity key when application data needs to be associated with an authenticated user. Keep application-specific access rules separate from authentication, and base them on the verified Clerk identity.
