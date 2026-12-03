# Lazy loading, loading states and performance

## Routes
Every feature is lazy loaded.

```ts
// Angular 15+ standalone
export const routes: Routes = [
  { path: 'orders', loadChildren: () => import('./features/orders/orders.routes').then(m => m.ORDERS_ROUTES) },
  { path: 'profile', loadComponent: () => import('./features/profile/profile.component').then(m => m.ProfileComponent) },
];

// NgModule projects
{ path: 'orders', loadChildren: () => import('./features/orders/orders.module').then(m => m.OrdersModule) }
```

- Never statically import a lazy feature from eager code; it silently pulls it into the main bundle.
- Guard before loading with `canMatch` (14.2+) or `canLoad` on older versions. Server authorisation is still required.
- Choose a preloading strategy deliberately; preload only likely next routes in large apps.

## Inside a page
- Where `@defer` is allowed, use it for charts, editors, below-the-fold and rarely opened panels, with `@placeholder`, `@loading` and `@error`.
- Otherwise use dynamic `import()` with `ViewContainerRef.createComponent`.
- Load heavy libraries (charts, PDF, Excel) with dynamic `import()`.

## States
Show loading (skeleton or shared loader), error (message and retry), empty and data. A global interceptor may handle error toasts; the page still needs its own error view.

```ts
type ViewState<T> =
  | { status: 'loading' }
  | { status: 'error'; message: string }
  | { status: 'ready'; data: T };
```
Empty is `ready` with no items.

## Performance
- `trackBy` or `@for ... track` with a stable id.
- Server-side pagination for large lists; virtual scroll where needed.
- Debounce search and cancel stale requests with `switchMap`.
- `NgOptimizedImage` (15+) for images.
- Check bundle budgets after the build.
