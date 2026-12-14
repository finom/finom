---
name: react-app
description: Where things go in a React or Next.js app. Load before adding or moving a React hook, or when a component, a page or a lib file holds a hook.
---

# React app layout

## Hooks

- Every hook lives in `src/hooks/`. Never next to a component, in `src/components/`, in `src/lib/` or in a module.
- One file per hook, named after it in kebab-case: `useRegistry` is `src/hooks/use-registry.tsx`, `useDatabasePolling` is `src/hooks/use-database-polling.ts`.
- A hook written inside a component file moves to `src/hooks/` as soon as it has a name.
