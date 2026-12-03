# Angular folder structure and hierarchy

Default for new projects and new features. In an existing repo, follow its layout and apply these boundaries inside it.

```
src/app/
  core/                 # app-wide singletons, loaded once
    auth/  guards/  interceptors/  services/  layout/  models/
  shared/               # reusable, no business knowledge
    ui/                 # design system components
    directives/  pipes/  validators/  utils/  models/
  features/
    orders/
      orders.routes.ts  # or orders.module.ts + orders-routing.module.ts
      pages/            # routed, smart components
      components/       # presentational, used only by this feature
      data-access/      # API service, state, DTOs, mappers
      models/
      utils/
src/styles/             # tokens, themes, mixins, global styles
```

## Boundaries
- `core` may import `shared`. It never imports a feature.
- `shared` imports neither `core` features nor business services. It communicates through inputs and outputs.
- A feature imports `core` and `shared`, never another feature's internals. If two features need the same thing, move it to `shared` (UI, utils) or `core` (singleton service).
- Move code to `shared` when a second consumer appears, not in anticipation.

## Naming
- Files in kebab-case, classes in PascalCase. Keep the repo's suffix style (`.component.ts`, `.service.ts`).
- One component, service or pipe per file.
- Use the path aliases from `tsconfig` instead of long relative paths.
- Avoid wide barrel files that pull a whole library into a lazy chunk.

## Component hierarchy
Page (smart) → section (feature component) → shared UI (presentational).
Pages read route params, call data-access services and pass data down. Presentational components never call HTTP.
