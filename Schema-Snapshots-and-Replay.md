Language: English | [Português (Brasil)](Schema-Snapshots-and-Replay.pt-BR)

# Schema Snapshots and Replay

Schema snapshot support helps teams bootstrap fixtures, compare structure, and replay a known schema into a fresh mock database without rebuilding everything by hand.

## Main connection helpers

- `ExportSchemaSnapshot()`
- `ExportSchemaSnapshotJson()`
- `ExportSchemaSnapshotToFile(path)`
- `ImportSchemaSnapshot(json)`
- `ImportSchemaSnapshot(json, ensureCompatibility: true)`
- `ImportSchemaSnapshotFromFile(path)`
- `ImportSchemaSnapshotFromFile(path, ensureCompatibility: true)`
- `GetSchemaSnapshotSupportProfile()`
- `GetSchemaSnapshotSupportProfileText()`

## What this is good for

- Reusing a known schema across many tests
- Moving a structure from one mock database to another
- Storing fixture structure as JSON or file-based artifacts
- Failing early when dialect or version compatibility does not match the target
- Comparing current schema state with an expected snapshot

## Practical expectations

The current snapshot story covers structural schema replay, not table-row replay. For the exact supported subset, treat `GetSchemaSnapshotSupportProfileText()` as the source of truth for the connection you are using.

## Example: JSON round-trip

```csharp
using var sourceConnection = new SqliteConnectionMock(sourceDb);
var json = sourceConnection.ExportSchemaSnapshotJson();

using var targetConnection = new SqliteConnectionMock(targetDb);
targetConnection.ImportSchemaSnapshot(json, ensureCompatibility: true);
```

## Example: file-based round-trip

```csharp
sourceConnection.ExportSchemaSnapshotToFile(path);
targetConnection.ImportSchemaSnapshotFromFile(path, ensureCompatibility: true);
```

For a CI-oriented version of this pattern, see [Snapshot Fixture in CI](Snapshot-Fixture-in-CI).

## Compatibility note

Strict import mode is useful when the target provider or version must match the source snapshot expectations. If compatibility fails, import should be rejected before mutating the target structure.

## Related pages

- [Snapshot Fixture in CI](Snapshot-Fixture-in-CI)
- [Recipes and Common Scenarios](Recipes-and-Common-Scenarios)
- [Providers and Compatibility](Providers-and-Compatibility)
- [Performance of Test Suites](Performance-of-Test-Suites)
- [Maintainer Resources](Maintainer-Resources)