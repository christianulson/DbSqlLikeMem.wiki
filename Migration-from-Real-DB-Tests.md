Language: English | [Português (Brasil)](Migration-from-Real-DB-Tests.pt-BR)

# Migration from Real DB Tests

Use this page when you want to reduce slow or flaky database tests without losing the final confidence provided by a smaller real-provider suite.

## Good candidates to migrate first

- Repository tests that mostly validate SQL shape and returned data.
- Service tests that depend on seeded rows and transaction boundaries.
- Scenarios slowed down mainly by database startup, teardown, or network overhead.
- Tests that fail intermittently because of environment availability instead of application logic.

## Keep these on the real provider

- Production-performance analysis.
- Query-plan validation against the real engine.
- Migration scripts and infrastructure provisioning.
- Permission, collation, server configuration, or vendor-tool behavior.
- Release-critical end-to-end flows that must prove the production stack.

## A practical migration path

1. Pick one slow or flaky test class.
2. Map it to the correct provider package.
3. Recreate only the needed schema and seed data, or import a schema snapshot.
4. Replace the real connection with the provider-specific mock connection.
5. Keep the original real-provider coverage only if it protects a production-critical branch.

## Migration checklist

- The test still exercises the intended SQL behavior.
- The provider page matches the dialect-sensitive syntax under test.
- The test does not depend on production-performance numbers.
- Any removed real-provider test was either redundant or replaced by a smaller verification layer.

## Common mistakes

- Migrating everything and losing the final real-provider confidence layer.
- Copying too much schema into every test instead of using fixtures or snapshots.
- Ignoring provider-specific syntax and accidentally testing the wrong dialect.

## Related pages

- [Testing Strategy](Testing-Strategy)
- [Provider Selection](Provider-Selection)
- [Schema Snapshots and Replay](Schema-Snapshots-and-Replay)
- [Examples by Architecture](Examples-by-Architecture)
- [Performance of Test Suites](Performance-of-Test-Suites)