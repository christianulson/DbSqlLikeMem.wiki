Language: English | [Português (Brasil)](Provider-Specific-Recipes.pt-BR)

# Provider-Specific Recipes

Use this page when the test behavior depends on dialect details instead of generic SQL shape.

## Start with the provider hotspot

| Provider | Good first recipe | Common hotspot |
| --- | --- | --- |
| MySQL | `ON DUPLICATE KEY UPDATE` | MySQL-specific upsert shape |
| MariaDB | `ON DUPLICATE KEY UPDATE ... RETURNING` | MariaDB version-gated MySQL-family write flows |
| SQL Server | `OUTPUT inserted...` | Savepoint-release differences and SQL Server syntax |
| SQL Azure | SQL Server-style syntax | Azure-flavored compatibility expectations |
| PostgreSQL / Npgsql | `ON CONFLICT ... RETURNING` | PostgreSQL-style upsert and returning clauses |
| Oracle | `seq_name.NEXTVAL` | Sequence-driven inserts and Oracle syntax |
| SQLite | Small, fast local scenarios | Compact provider-specific test loops |
| DB2 | `NEXT VALUE FOR schema.seq` | DB2 sequence and dialect-specific syntax |

## Common recipe families

### Upsert and returning patterns

- MySQL: prefer `ON DUPLICATE KEY UPDATE`.
- MariaDB: prefer `ON DUPLICATE KEY UPDATE` and only use `RETURNING` on supported versions.
- PostgreSQL / Npgsql: prefer `ON CONFLICT ... DO UPDATE` and `RETURNING`.
- SQL Server / SQL Azure: prefer SQL Server-style write flows such as `OUTPUT inserted...` when the scenario depends on returned values.

### Sequence-driven inserts

- SQL Server / SQL Azure: `NEXT VALUE FOR schema.seq_name`
- PostgreSQL / Npgsql: `nextval('schema.seq_name')`
- Oracle: `schema.seq_name.NEXTVAL`
- DB2: `NEXT VALUE FOR schema.seq_name`

### Temporary data and transaction-sensitive tests

- Keep provider-sensitive savepoint or temporary-table tests close to the provider page.
- Use [Transactions and Volatile Data](Transactions-and-Volatile-Data) when the scenario mixes rollback, temp state, and reset behavior.
- Reconfirm SQL Server savepoint-release expectations before building tests that depend on release semantics.

## Recommended team practice

- Keep provider-sensitive tests named after the dialect feature they exercise.
- Link the test fixture or test project to the matching provider page.
- Keep a smaller real-provider verification layer for the most production-critical dialect branches.

## Related pages

- [Compatibility Matrix Summary](Compatibility-Matrix-Summary)
- [Providers and Compatibility](Providers-and-Compatibility)
- [Provider Selection](Provider-Selection)
- [Recipes and Common Scenarios](Recipes-and-Common-Scenarios)
- [MySQL](Provider-MySQL)
- [MariaDB](Provider-MariaDB)
- [SQL Server](Provider-SQL-Server)
- [SQL Azure](Provider-SQL-Azure)
- [PostgreSQL / Npgsql](Provider-PostgreSQL-Npgsql)
- [Oracle](Provider-Oracle)
- [SQLite](Provider-SQLite)
- [DB2](Provider-DB2)
