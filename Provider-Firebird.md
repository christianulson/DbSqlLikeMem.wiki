Language: English | [Português (Brasil)](Provider-Firebird.pt-BR)

# Firebird

Package: `DbSqlLikeMem.Firebird`

## Use this provider when

- Your production SQL depends on Firebird-specific syntax
- You need Firebird-oriented repository and service tests
- You want fast local feedback before running real Firebird integration tests

## Simulated versions

- 2.1
- 2.5
- 3.0
- 4.0
- 5.0

## Supported today

- Firebird-flavored ADO.NET mocks
- Dialect-aware parsing and execution for common Firebird test flows
- Dapper-friendly usage on top of the standard `DbConnection` surface
- `FIRST`, `SKIP`, `ROWS`, `RETURNING`, `MERGE`, `EXECUTE BLOCK`, `EXECUTE STATEMENT`, `EXECUTE STATEMENT ... INTO`, `GEN_ID`, sequences, and Firebird context variables
- `AS CURSOR` on `FOR SELECT` and `FOR EXECUTE STATEMENT` loops in the supported `EXECUTE BLOCK` subset
- `WITH AUTONOMOUS TRANSACTION` on `EXECUTE STATEMENT` in the supported `EXECUTE BLOCK` subset
- `WITH COMMON TRANSACTION` on `ON EXTERNAL` statements keeps the operation attached to the outer transaction in the mock
- Basic `WHEN ANY DO` / `WHEN SQLCODE [<code>] DO` / `WHEN SQLSTATE <code> DO` / `WHEN GDSCODE [<name>] DO` / `WHEN EXCEPTION <name> DO` exception handling in `EXECUTE BLOCK`, with first-handler retention when multiple `WHEN ... DO` blocks are present, `WHEN EXCEPTION` matching the mock logical exception name (`E_FAIL`), `WHEN SQLCODE` matching the Firebird mock error code and also covering the Firebird `-803` constraint-violation form, `WHEN SQLSTATE` covering `23000` for the simulated integrity failures, and `WHEN GDSCODE` recognizing a small provider-specific alias map for Firebird-style simulated failures such as `no_dup`, `unique_key_violation`, `primary_key`, `primary_key_violation`, `primary_key_exists`, `primary_key_notnull`, `not_valid`, `foreign_key`, `foreign_key_violation`, `referenced_row`, and `not_null_violation`, including comma-separated selector lists for `WHEN SQLCODE` and `WHEN GDSCODE`
- `ON EXTERNAL [DATA SOURCE]`, `AS USER`, `PASSWORD`, and `ROLE` syntax on `EXECUTE STATEMENT` in the supported subset, with optional-clause ordering covered by tests, `AS USER`/`ROLE` reflected in `CURRENT_USER`/`CURRENT_ROLE` during execution, and the cloned external connection string preserving observable `DATA SOURCE`, `USER`, `ROLE`, and `PASSWORD` values for both the simple statement and `FOR EXECUTE STATEMENT`, with `DataSource` derived from the same string

## Dialect-specific behavior to watch

- Firebird version gates for DDL and `MERGE`
- Firebird `FIRST/SKIP` and `ROWS ... TO ...` pagination shapes
- `EXECUTE BLOCK` control flow and scoped parameters
- Firebird sequence aliases and legacy generator syntax

## Known limitations

- Exact optimizer and engine behavior still belongs to real Firebird validation
- Use the compatibility page before relying on advanced Firebird PSQL or dynamic SQL in test assertions
- External `EXECUTE STATEMENT` support is still a mock approximation for data-source routing and isolation handling
- The benchmark catalog already includes Firebird, and both the in-memory suite and the Firebird Testcontainers suite now cover the `ExecuteBlockSqlState23000` `EXECUTE BLOCK` `WHEN SQLSTATE` slice; broader Firebird benchmark coverage is still pending

## Related pages

- [Getting Started](Getting-Started)
- [Providers and Compatibility](Providers-and-Compatibility)
- [DbConnection Interception](DbConnection-Interception)
