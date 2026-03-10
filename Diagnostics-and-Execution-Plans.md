Language: English | [Português (Brasil)](Diagnostics-and-Execution-Plans.pt-BR)

# Diagnostics and Execution Plans

DbSqlLikeMem can expose mock execution-plan information and runtime-oriented diagnostics so tests can verify query shape, inspect behavior, and capture useful signals when a scenario fails.

## Core diagnostics surfaces

- `LastExecutionPlan`
- `LastExecutionPlans`
- Execution-plan metrics such as `EstimatedCost`, `EstimatedRowsRead`, `ActualRows`, `SelectivityPct`, `RowsPerMs`, and `ElapsedMs`
- Interception-based event streams through recorder, logging, `DiagnosticListener`, and `ActivitySource`

## Practical uses

- Assert that a statement ran through the expected test path
- Inspect the last executed SQL flow in a failing test
- Compare relative behavior between scenarios inside the same test harness
- Collect structured traces without switching to a real database server

## Important limits

- Mock execution plans are diagnostic, not production plans.
- Runtime metrics are relative test signals, not performance benchmarks.
- Final production tuning should still be validated against the real provider.

## Related pages

- [DbConnection Interception](DbConnection-Interception)
- [Limitations and Known Gaps](Limitations-and-Known-Gaps)
- [Providers and Compatibility](Providers-and-Compatibility)