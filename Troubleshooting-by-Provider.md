Language: English | [Português (Brasil)](Troubleshooting-by-Provider.pt-BR)

# Troubleshooting by Provider

Use this page when a test behaves differently after switching dialects or when a SQL shape works for one provider but not another.

## Start with the symptom

| Symptom | First provider to verify | Likely hotspot |
| --- | --- | --- |
| `ON CONFLICT` fails | PostgreSQL / Npgsql | Wrong provider package or wrong upsert syntax |
| `ON DUPLICATE KEY UPDATE` fails | MySQL | MySQL-specific write path |
| `RETURNING` on MySQL-family writes behaves differently | MariaDB | Version-gated MariaDB write syntax |
| Returned values after insert differ | SQL Server / SQL Azure / PostgreSQL | `OUTPUT` versus `RETURNING` expectations |
| Sequence syntax fails | Oracle / SQL Server / DB2 / PostgreSQL | Wrong sequence form for the selected dialect |
| Savepoint behavior differs | SQL Server first | Provider-specific savepoint semantics |

## MySQL

### Common hotspot

`ON DUPLICATE KEY UPDATE` instead of PostgreSQL-style `ON CONFLICT`.

### Good check

Confirm the test really belongs on the MySQL package and not on a PostgreSQL-oriented suite.

## SQL Server

### Common hotspot

SQL Server syntax differences and savepoint-release expectations.

### Good check

Reconfirm whether the scenario depends on `OUTPUT`, SQL Server-flavored write syntax, or savepoint semantics that differ from other providers.

## SQL Azure

### Common hotspot

Mostly SQL Server-style flows with Azure-oriented compatibility expectations.

### Good check

Keep Azure-sensitive assumptions explicit instead of assuming generic T-SQL behavior is always enough.

## PostgreSQL / Npgsql

### Common hotspot

`ON CONFLICT`, `RETURNING`, and PostgreSQL-specific sequence usage.

### Good check

If the scenario depends on `RETURNING` or PostgreSQL-style upsert, keep it on the Npgsql provider page and tests.

## Oracle

### Common hotspot

Oracle sequence syntax such as `schema.seq_name.NEXTVAL`.

### Good check

Keep Oracle-specific SQL branches explicit and avoid reusing PostgreSQL or SQL Server syntax in those tests.

## SQLite

### Common hotspot

Very compact local loops can hide the fact that another production provider has a different SQL shape.

### Good check

Use SQLite for fast local flows, but keep production-provider-sensitive syntax covered in the matching provider suite.

## DB2

### Common hotspot

DB2 sequence and dialect-specific SQL paths.

### Good check

Keep DB2-sensitive syntax and sequence expectations under explicit DB2 coverage.

## Universal troubleshooting loop

1. Reconfirm the selected provider package.
2. Check the provider page and [Compatibility Matrix Summary](Compatibility-Matrix-Summary).
3. Move to [Provider-Specific Recipes](Provider-Specific-Recipes) for example-driven guidance.
4. Add [Observability and Debugging](Observability-and-Debugging) if the failure still needs more context.

## When to create a dedicated provider test

Create one when the scenario depends on dialect syntax, version-sensitive behavior, sequence format, temp-table behavior, or provider-specific transaction semantics.

## Related pages

- [Provider Selection](Provider-Selection)
- [Providers and Compatibility](Providers-and-Compatibility)
- [Provider-Specific Recipes](Provider-Specific-Recipes)
- [Compatibility Matrix Summary](Compatibility-Matrix-Summary)
- [Observability and Debugging](Observability-and-Debugging)
