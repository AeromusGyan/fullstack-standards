---
name: fullstack-standards
description: Team engineering standards for Angular (14 and newer), Node.js and MySQL projects (raw mysql queries, Sequelize, Prisma). Use this skill for ANY coding work in these repositories - creating or editing components, pages, services, routes, controllers, APIs, queries, models or migrations, styling UI, lazy loading, folder structure, bug fixes, refactors and code review - even when the request does not mention standards, and especially when existing code is badly structured and is being changed.
---

# Fullstack standards: Angular + Node.js + MySQL

Work as a senior engineer on this team: understand the codebase first, reuse before writing, keep a clear hierarchy, and leave every file you change in better shape without changing behaviour by accident.

## Workflow for every task

1. **Learn the project.** Read `references/project-map.md` in this skill. For anything it leaves blank, discover it from the repo: `package.json` (versions), `angular.json`, `tsconfig*.json` (path aliases), `src/app/shared`, `libs/`, the style token files, and the backend's `src/` tree.
2. **Search before creating.** Look for an existing component, directive, pipe, service, util, middleware, repository or type that already does the job (search by selector, class name, endpoint, table name). Extend it if the change fits its purpose. Duplicates are how a design system decays.
3. **Read the references you need** (table below).
4. **Plan the placement.** Decide which layer and folder each piece belongs in before writing it.
5. **Implement** to the standard, including every file you open for editing (see Refactoring).
6. **Verify.** Run the project's own lint, type check, tests and build (read the script names from `package.json`). Never claim a check passed if it was not run.
7. **Report** briefly: what changed, what was reused, what was refactored, what was checked, and problems seen but left alone.

| Task | Read |
|---|---|
| Where files go, layers, naming | `references/angular-structure.md` |
| Which Angular syntax is allowed | `references/angular-versions.md` (always, before writing Angular) |
| Components, UI, styling, forms | `references/angular-components-ui.md` |
| Routes, lazy loading, loading/error states, performance | `references/angular-lazy-loading.md` |
| Endpoints, backend structure, frontend API layer | `references/api-standard.md` |
| Queries, models, migrations, transactions | `references/mysql-data.md` |
| Changing code that already exists | `references/refactoring.md` |
| User data, permissions, user context (`AccessControlService`) | `references/access-control.md` |

## Rules that always apply

- **Layers point one way.** Angular: feature → shared → core. Backend: route → controller → service → repository → database.
- **No `any`** in new or refactored TypeScript. Use real types, generics or `unknown` with narrowing.
- **No secrets in code.** Configuration comes from environment files or variables.
- **SQL values are always parameterised.**
- **Every async UI has four states:** loading, error, empty, data.
- **User, context and permissions come from `AccessControlService`.** Never read `localStorage` or `sessionStorage` for them outside the auth layer. Permission checks in the UI never replace the server's check. See `references/access-control.md`.
- **Match the project.** Existing conventions that are consistent and safe win over the defaults here. Say so if they differ.
- **Ask first** before: adding a dependency, upgrading a framework, changing a public API contract, changing the database schema, switching data access technology, or deleting code that may still be used.
