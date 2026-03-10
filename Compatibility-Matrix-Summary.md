Language: English | [Português (Brasil)](Compatibility-Matrix-Summary.pt-BR)

# Compatibility Matrix Summary

This page is a quick compatibility map for teams that want the main provider hotspots in one place before diving into the provider pages.

## Quick summary

| Provider | Common write pattern | Sequence style | Transaction note | Details |
| --- | --- | --- | --- | --- |
| MySQL | `ON DUPLICATE KEY UPDATE` | Provider-specific sequence expectations | Keep MySQL-specific write syntax explicit | [MySQL](Provider-MySQL) |
| SQL Server | SQL Server-style write flows and `OUTPUT` | `NEXT VALUE FOR schema.seq_name` | Reconfirm savepoint-release expectations | [SQL Server](Provider-SQL-Server) |
| SQL Azure | SQL Server-style write flows | `NEXT VALUE FOR schema.seq_name` | Azure-oriented compatibility checks | [SQL Azure](Provider-SQL-Azure) |
| PostgreSQL / Npgsql | `ON CONFLICT ... RETURNING` | `nextval(...)` | Strong returning/upsert hotspot | [PostgreSQL / Npgsql](Provider-PostgreSQL-Npgsql) |
| Oracle | Oracle-style inserts with `NEXTVAL` | `schema.seq_name.NEXTVAL` | Validate Oracle-specific syntax branches | [Oracle](Provider-Oracle) |
| SQLite | Compact local scenarios | Provider-specific lightweight flow | Great for short fast loops | [SQLite](Provider-SQLite) |
| DB2 | DB2-specific write patterns | `NEXT VALUE FOR schema.seq_name` | Keep DB2 syntax under explicit coverage | [DB2](Provider-DB2) |

## How to use this page

- Use it as a fast triage page when choosing where a new dialect-sensitive test belongs.
- Jump to the provider page before locking down SQL syntax in the suite.
- Pair it with [Provider-Specific Recipes](Provider-Specific-Recipes) when you want example-driven guidance.

## Important expectation

This is a summary for test design, not a complete feature contract. Use the provider pages and the repository compatibility material for deeper detail.

## Related pages

- [Providers and Compatibility](Providers-and-Compatibility)
- [Provider-Specific Recipes](Provider-Specific-Recipes)
- [Provider Selection](Provider-Selection)
- [MySQL](Provider-MySQL)
- [SQL Server](Provider-SQL-Server)
- [SQL Azure](Provider-SQL-Azure)
- [PostgreSQL / Npgsql](Provider-PostgreSQL-Npgsql)
- [Oracle](Provider-Oracle)
- [SQLite](Provider-SQLite)
- [DB2](Provider-DB2)