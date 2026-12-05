# Components, design system and styling

## Choosing UI, in order
1. Our own shared component.
2. Angular Material, wrapped in a shared component if used in more than one place with the same setup.
3. A new shared component built on Material or the CDK.
4. Bootstrap or Tailwind utilities for layout and spacing only, and only the one this repo already has.

Do not mix Bootstrap or Tailwind component styles into Material controls, and do not add a second utility framework.

## Styling
- Use design tokens (CSS custom properties or SCSS variables) for color, spacing, radius, type and z-index. No new hard-coded hex values.
- Component styles stay scoped. Avoid `::ng-deep` and `!important`; use Material theming APIs or tokens. If unavoidable, scope under `:host` and comment why.
- Responsive by default. Use the project's breakpoints.

## Components
- `ChangeDetectionStrategy.OnPush` for new components. When converting an old one, check for in-place mutation first.
- Keep templates declarative: no method calls that compute values; use `computed`, pure pipes or precomputed view models.
- Rough limits that signal a split: 300 lines of TypeScript, 150 of template, or more than one responsibility.
- Content projection over a growing list of boolean inputs.
- Subscriptions: prefer `async` pipe or signals. Any manual subscribe must be torn down. Never nest subscribes; use `switchMap`, `concatMap`, `exhaustMap` by intent.

## Listing pages
- Every list has the same toolbar: a Rows dropdown (10, 100, 500, 1000; default 10) on the left and a search box on the right. Use it on every new list, and move existing lists to it when you change them. Full markup and states: `erp-ui-ux` `references/listing-pages.md`.
- Do not add page-specific toolbar class names or a second search box.
- Dropdowns with search use `app-mat-form-select-filter` (see `erp-ui-ux` `references/dropdowns.md`).

## Forms
- Typed reactive forms. Validators in `shared/validators`. One shared way to show field errors.
- Disable or guard submit while a request is in flight.

## Accessibility
Labels on every control, keyboard access, visible focus, `alt` text, buttons for actions and links for navigation.

## State
Local state in the component, feature state in a data-access service. Add a state library only if the repo already uses one.
