Language: English | [Português (Brasil)](Performance-of-Test-Suites.pt-BR)

# Performance of Test Suites

DbSqlLikeMem is already built for fast feedback, but test suites still get dramatically better when setup, fixtures, and reset strategy are intentional.

## Biggest wins first

- Reuse schema through fixtures or schema snapshots.
- Reset volatile state instead of rebuilding every table in every test.
- Keep interception enabled only in tests that truly need extra diagnostics.
- Keep the real-provider suite smaller and targeted.

## Practical optimization patterns

### Reuse structure, reset data

- Use `ExportSchemaSnapshot()` or `ExportSchemaSnapshotJson()` for reusable structures.
- Use `ImportSchemaSnapshot(...)` in fixtures.
- Use `db.ResetVolatileData()` or `connection.ResetAllVolatileData()` between cases.

### Keep test data local to the scenario

- Seed only the rows the scenario needs.
- Avoid giant all-purpose fixtures when a smaller fixture is enough.
- Prefer scenario-focused builders over one global setup object that grows forever.

### Limit expensive diagnostics

- Start with retained traces before enabling extra interception.
- Turn on logging only in the fixtures or suites where debugging value justifies the noise.
- Keep performance comparison work on the real provider, not on mock metrics.

## CI-friendly defaults

- Keep the DbSqlLikeMem layer as the main fast-feedback suite.
- Run the smaller real-provider suite later or in a narrower gate.
- Attach retained traces or logs only for failures that need more detail.

## Common slowdowns to avoid

- Rebuilding large schemas in every test method.
- Using a very large shared fixture when only a few tables are needed.
- Leaving heavy interception and verbose logging on for the entire suite.
- Treating real-provider verification as the everyday default instead of the final confidence layer.

## Related pages

- [Testing Strategy](Testing-Strategy)
- [Schema Snapshots and Replay](Schema-Snapshots-and-Replay)
- [Transactions and Volatile Data](Transactions-and-Volatile-Data)
- [Observability and Debugging](Observability-and-Debugging)
- [Migration from Real DB Tests](Migration-from-Real-DB-Tests)