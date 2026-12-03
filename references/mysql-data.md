# MySQL data access

The codebase uses raw mysql queries, Sequelize and Prisma. **Use whichever the module already uses.** Do not mix two in one module or migrate between them without approval. For a new module, ask if the project map does not say.

All access lives in repositories, which return typed objects so services do not care which tool is underneath.

## Raw mysql / mysql2
```ts
const [rows] = await pool.execute<OrderRow[]>(
  'SELECT id, status, total FROM orders WHERE customer_id = ? AND status = ?',
  [customerId, status],
);
```
- Use one shared pool. Release connections in `finally`.
- Identifiers and sort direction cannot be parameters: map user input through an allowlist.
- For `LIMIT`/`OFFSET`, validate bounded integers; if `execute` rejects them as parameters, use `pool.query` with placeholders.
- The legacy `mysql` package has no `execute` or promises: use `query` with `?` and a small promise wrapper.

Transaction:
```ts
const conn = await pool.getConnection();
try {
  await conn.beginTransaction();
  // all statements use conn
  await conn.commit();
} catch (e) {
  await conn.rollback();
  throw e;
} finally {
  conn.release();
}
```

## Sequelize
- Managed transactions (`sequelize.transaction(async t => ...)`) and pass `transaction: t` to every call.
- Select needed `attributes`; use `include` deliberately to avoid N+1.
- Raw queries use `replacements` or `bind`.
- No `sync({ force: true })` or `sync({ alter: true })` outside throwaway local work.

## Prisma
- One shared `PrismaClient`.
- `select` / `include` only what is needed; `$transaction` for multi-step writes, using the `tx` client inside.
- `$queryRaw` tagged templates only; avoid `$queryRawUnsafe` with any user input.

## Schema and performance
- Every schema change is a migration in the project's tool, with a rollback path. Never edit an applied migration.
- Never run destructive statements or migrations against a shared or production database. Show them and ask.
- No `SELECT *`. No queries inside loops. Index columns used in joins, filters and ordering; check with `EXPLAIN`.
- `snake_case` names, `utf8mb4`, foreign keys, `DECIMAL` for money, one time zone policy (store UTC).
