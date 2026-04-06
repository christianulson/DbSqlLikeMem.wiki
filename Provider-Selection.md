Language: English | [Português (Brasil)](Provider-Selection.pt-BR)

# Provider Selection

## Choose the package by dialect

| Provider | Package | Choose this when |
| --- | --- | --- |
| MySQL | `DbSqlLikeMem.MySql` | Your production SQL depends on MySQL-specific write and dialect behavior |
| MariaDB | `DbSqlLikeMem.MariaDb` | Your production SQL depends on the MySQL family with MariaDB-specific syntax and version gates |
| Firebird | `DbSqlLikeMem.Firebird` | Your production SQL depends on Firebird-specific syntax such as `FIRST`, `ROWS`, `EXECUTE BLOCK`, or Firebird sequence behavior |
| SQL Server | `DbSqlLikeMem.SqlServer` | Your application ships T-SQL and SQL Server-specific test flows |
| SQL Azure | `DbSqlLikeMem.SqlAzure` | Your target is Azure SQL and you want Azure-oriented compatibility checks |
| PostgreSQL | `DbSqlLikeMem.Npgsql` | Your application depends on PostgreSQL or Npgsql-specific syntax such as `ON CONFLICT` |
| Oracle | `DbSqlLikeMem.Oracle` | Your tests rely on Oracle syntax or sequence-driven insert flows |
| SQLite | `DbSqlLikeMem.Sqlite` | You want SQLite-flavored behavior and a very lightweight local loop |
| DB2 | `DbSqlLikeMem.Db2` | Your SQL and test behavior are anchored in DB2-specific syntax |

## Quick decisions

- If the code depends on `ON CONFLICT` or `RETURNING`, start with PostgreSQL / Npgsql.
- If the code depends on `ON DUPLICATE KEY UPDATE`, start with MySQL.
- If the code depends on `FIRST`, `ROWS`, `EXECUTE BLOCK`, or Firebird sequences, start with Firebird.
- If the code depends on `OUTPUT` or SQL Server-style write flows, start with SQL Server or SQL Azure.
- If the code depends on `NEXTVAL` in Oracle form, start with Oracle.
- If you only want a fast local loop, do not automatically default to SQLite unless production also ships SQLite-flavored SQL.

## Selection checklist

- Match the provider package to the SQL dialect you ship against.
- Check the simulated-version range before relying on version-sensitive syntax.
- Prefer one provider package per test project or test suite when possible.
- Use [Providers and Compatibility](Providers-and-Compatibility) before documenting support assumptions in your own codebase.

## Good next pages

- Use [Compatibility Matrix Summary](Compatibility-Matrix-Summary) for a quick hotspot comparison.
- Use [Provider-Specific Recipes](Provider-Specific-Recipes) when the team needs example-driven dialect guidance.
- Use [Troubleshooting by Provider](Troubleshooting-by-Provider) when a SQL shape works in one provider but fails in another.

## Related pages

- [Getting Started](Getting-Started)
- [Providers and Compatibility](Providers-and-Compatibility)
- [Compatibility Matrix Summary](Compatibility-Matrix-Summary)
- [Troubleshooting by Provider](Troubleshooting-by-Provider)
- [MySQL](Provider-MySQL)
- [MariaDB](Provider-MariaDB)
- [Firebird](Provider-Firebird)
- [SQL Server](Provider-SQL-Server)
- [SQL Azure](Provider-SQL-Azure)
- [PostgreSQL / Npgsql](Provider-PostgreSQL-Npgsql)
- [Oracle](Provider-Oracle)
- [SQLite](Provider-SQLite)
- [DB2](Provider-DB2)
