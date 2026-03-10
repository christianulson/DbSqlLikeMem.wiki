Language: English | [Português (Brasil)](FAQ-and-Troubleshooting.pt-BR)

# FAQ and Troubleshooting

## Should DbSqlLikeMem replace all real-database tests?

No. It is best used to cover fast, deterministic test layers early, while a smaller set of real-provider tests still protects release-critical behavior.

## Why does unsupported SQL fail instead of being ignored?

That is intentional. Clear failure is safer than a silent false green in a test harness.

## Why do provider pages matter so much?

Because SQL behavior is dialect-aware and often version-sensitive. A test that is valid for PostgreSQL may need a different shape for MySQL or SQL Server.

## Why are execution-plan metrics not production benchmarks?

Because the execution plan and timing surfaces are mock diagnostics. They are useful for test feedback and inspection, not for production performance tuning.

## How do I inspect what happened after a failing SQL scenario?

Use the diagnostics and trace APIs already retained on the connection:

- `LastExecutionPlan`
- `LastExecutionPlans`
- `GetDebugTraceSnapshotText()`
- `GetLastDebugTraceSnapshotJson()`
- `TryGetLastDebugTraceSnapshot(...)`

## How do I reset test state without rebuilding all tables?

Use `db.ResetVolatileData()` when you want to keep table definitions and only clear volatile rows and identity state. Use `connection.ResetAllVolatileData()` when you also want to clear connection-scoped temporary state and invalidate active savepoints.

## When should I use schema snapshots?

Use them when fixture structure is large enough that recreating it by hand becomes noisy or error-prone, or when you want a reusable structure artifact across tests.

## Why does my transaction/savepoint flow stop working after a reset?

Because `ResetAllVolatileData()` clears active transaction state and invalidates savepoints. Start a new transaction flow after a full reset.

## Related pages

- [Recipes and Common Scenarios](Recipes-and-Common-Scenarios)
- [Transactions and Volatile Data](Transactions-and-Volatile-Data)
- [Schema Snapshots and Replay](Schema-Snapshots-and-Replay)
- [Diagnostics and Execution Plans](Diagnostics-and-Execution-Plans)