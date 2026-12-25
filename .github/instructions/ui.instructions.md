---
applyTo: "app/**,components/**"
---

# UI implementation

- Build application UI by composing shadcn/ui components. Reuse components already in `components/ui` before adding anything.
- Do not create custom UI components, primitives, or styled replacements when shadcn/ui already provides the needed component or composition. Create a custom component only when the required UI cannot reasonably be built from shadcn/ui; keep it narrowly scoped and explain why it is necessary.
- Before implementing or changing UI, load and follow the `shadcn` skill for current usage guidance. Check the installed project configuration and component APIs rather than relying on memory: use `npx shadcn@latest info --json`, inspect the installed source, and consult `npx shadcn@latest docs <component>` when using a component.
- Use the project's configured aliases and shadcn settings as the source of truth. Current settings are `@/components/ui`, Base UI (`base-nova`), Lucide icons, Tailwind CSS v4, and `app/globals.css`.
- When a needed shadcn component is not installed, add it with the shadcn CLI instead of hand-writing a substitute. Review generated files and their imports, and preserve intentional local changes.
- Use shadcn components for controls and common UI patterns, including buttons, fields, menus, dialogs, feedback, empty states, loading states, and data display. Compose existing primitives for page-specific layouts; semantic HTML may be used for document structure.
- Prefer component variants and semantic theme tokens such as `bg-background`, `text-muted-foreground`, and `border-border`. Avoid hard-coded colors and ad hoc styling that overrides a component's intended appearance.
- Follow the shadcn skill's composition, accessibility, forms, icon, and styling rules. Preserve keyboard interaction, accessible names, and required dialog or sheet titles.
- Follow the Next.js App Router and React Server Component conventions in this project. Keep components server-rendered unless client-side state, effects, event handlers, or browser APIs require a client component.
