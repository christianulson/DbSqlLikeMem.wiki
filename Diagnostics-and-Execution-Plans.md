Language: English | [Português (Brasil)](Diagnostics-and-Execution-Plans.pt-BR)

# Diagnostics and Execution Plans

DbSqlLikeMem can expose mock execution-plan information and runtime-oriented diagnostics so tests can verify query shape, inspect behavior, and capture useful signals when a scenario fails.

## Core diagnostics surfaces

- `LastExecutionPlan`
- `LastExecutionPlans`
- `GetDebugTraceSnapshot()`
- `GetDebugTraceSnapshotText()`
- `GetDebugTraceSnapshotJson()`
- `GetLastDebugTraceSnapshot()`
- `TryGetLastDebugTraceSnapshot(...)`
- `GetLastDebugTraceSnapshotText()`
- `GetLastDebugTraceSnapshotJson()`

## Practical uses

- Assert that a statement ran through the expected test path
- Inspect the last executed SQL flow in a failing test
- Compare relative behavior between scenarios inside the same test harness
- Export retained debug traces without rerunning SQL
- Collect structured traces without switching to a real database server

## Suggested workflow after a failure

1. Check `LastExecutionPlan` or `LastExecutionPlans`.
2. Export the retained batch traces with `GetDebugTraceSnapshotText()`.
3. Export the last retained trace as JSON when you want to attach a compact artifact to an issue or test failure.
4. Move to [Observability and Debugging](Observability-and-Debugging) if you need interception-based logging, event recording, or runtime hooks.

## Important limits

- Mock execution plans are diagnostic, not production plans.
- Runtime metrics are relative test signals, not performance benchmarks.
- Final production tuning should still be validated against the real provider.

## Related pages

- [Observability and Debugging](Observability-and-Debugging)
- [DbConnection Interception](DbConnection-Interception)
- [Recipes and Common Scenarios](Recipes-and-Common-Scenarios)
- [FAQ and Troubleshooting](FAQ-and-Troubleshooting)
- [Limitations and Known Gaps](Limitations-and-Known-Gaps)
- [Providers and Compatibility](Providers-and-Compatibility)