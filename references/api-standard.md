# API module standard

## Backend structure

```
src/
  config/        # env loading and validation, database clients
  modules/
    orders/
      orders.routes.ts       # paths and middleware only
      orders.controller.ts   # HTTP in and out
      orders.service.ts      # business rules, transactions
      orders.repository.ts   # the only place that touches the database
      orders.validation.ts   # request schemas
      orders.types.ts
  shared/        # middleware, errors, logger, utils
  app.ts         # wiring
  server.ts      # listen and graceful shutdown
```
Use `.js` equivalents in JavaScript projects. If the project uses NestJS, map these layers to its modules, controllers, providers and DTOs.

- Controllers hold no SQL and no business rules.
- Services know nothing about `req` or `res`.
- Validate params, query and body at the boundary with the project's validation library.
- One central error handler. Throw typed errors (`NotFoundError`, `ValidationError`, `ConflictError`). On Express 4 wrap async handlers; Express 5 forwards rejected promises itself.
- Never send stack traces or database messages to clients. Log with a request id; never log passwords or tokens.
- Authentication and authorisation on every non-public route, including ownership checks.

## Contract (new APIs)

```json
{ "success": true, "data": {}, "meta": { "page": 1, "pageSize": 20, "total": 134 } }
{ "success": false, "error": { "code": "ORDER_NOT_FOUND", "message": "Order not found", "details": [] } }
```
- REST nouns, plural: `GET /api/v1/orders/:id`.
- 200, 201, 204, 400, 401, 403, 404, 409, 422, 500 used for their real meaning.
- Lists are paginated with a capped `pageSize`.
- **Existing endpoints keep their current shape and paths.** Changing them needs approval, because other clients may depend on them.

## Frontend API layer

```ts
export interface ApiResponse<T> { success: boolean; data: T; meta?: PageMeta; }
export interface PageMeta { page: number; pageSize: number; total: number; }
```
- Components never inject `HttpClient`. Each feature has a service in `data-access/`.
- Base URL from environment configuration. Reuse the project's base API service if one exists.
- Interceptors handle auth token, correlation id and global errors.
- Map DTOs to view models in the data-access layer so templates do not depend on column names.
- Retry only safe, idempotent requests.
