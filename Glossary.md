Language: English | [Português (Brasil)](Glossary.pt-BR)

# Glossary

## `DbMock`

The in-memory database state used by the mock provider connections.

## `DbConnection` mock

A provider-specific mock connection such as `SqliteConnectionMock`, `SqlServerConnectionMock`, `MySqlConnectionMock`, or `MariaDbConnectionMock`.

## `Volatile data`

Rows, identity state, and other mutable runtime state that can be reset between tests without rebuilding the whole schema.

## `Connection-scoped temporary table`

Temporary state tied to a specific connection session.

## `Global temporary table`

A temporary structure with broader visibility rules than a connection-only temporary table, but still part of volatile test state.

## `Schema snapshot`

A reusable exported representation of database structure that can be imported into another mock connection or fixture.

## `Execution plan`

A mock diagnostic representation of the executed path. Useful for tests, not for production performance tuning.

## `Debug trace`

The retained structured trace information that can be exported as text or JSON after SQL execution.

## `Interception pipeline`

The ADO.NET wrapper chain that adds recording, logging, fault injection, or diagnostics around `DbConnection` usage.

## `Recording interceptor`

`RecordingDbConnectionInterceptor`, which captures connection, command, and transaction events in memory.

## `Fault injection`

A deterministic way to inject latency or failures through `FaultInjectionDbConnectionInterceptor`.

## `Compatibility gate`

The provider-aware rule that allows or blocks SQL based on dialect or simulated version expectations.

## `Savepoint`

A named transactional checkpoint that can be created, rolled back to, or sometimes released depending on provider behavior.

## Related pages

- [Testing Strategy](Testing-Strategy)
- [Transactions and Volatile Data](Transactions-and-Volatile-Data)
- [Schema Snapshots and Replay](Schema-Snapshots-and-Replay)
- [DbConnection Interception](DbConnection-Interception)
- [Compatibility Matrix Summary](Compatibility-Matrix-Summary)
