# Version-aware Angular

Projects range from Angular 14 upward. Read `@angular/core` in `package.json` first and use only what that version supports. Do not upgrade or migrate style unasked.

| Feature | Use from | Before that |
|---|---|---|
| `inject()`, typed reactive forms, `loadComponent` | 14 | - |
| Standalone components | 15 (preview in 14) | NgModules |
| Functional guards and interceptors, `provideHttpClient` | 15 | class-based |
| `takeUntilDestroyed`, `DestroyRef`, required inputs | 16 | `takeUntil` with a destroy subject |
| `signal`, `computed` | 17 (preview in 16) | `BehaviorSubject` + `async` pipe |
| `@if` `@for` `@switch`, `@defer` | 18 (preview in 17) | `*ngIf`, `*ngFor` with `trackBy`, lazy routes |
| `input()`, `output()`, `model()` | 19 (preview in 17.x) | `@Input`, `@Output` |
| Standalone by default | 19 | set `standalone: true` |

Rules:
- Avoid preview and experimental APIs in production code unless the repo already uses them.
- In an NgModule feature, stay with NgModules unless asked to migrate. Consistency inside a feature matters more than newness.
- Newer does not mean mixed: do not combine `*ngIf` and `@if` in one template.
