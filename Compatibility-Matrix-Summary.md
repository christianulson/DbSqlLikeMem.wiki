Language: English | [Português (Brasil)](Compatibility-Matrix-Summary.pt-BR)

# Compatibility Matrix Summary

This page is a quick compatibility map for teams that want the main provider hotspots in one place before diving into the provider pages.

## Fast reading guide

- If your SQL uses `ON CONFLICT` or `RETURNING`, check PostgreSQL / Npgsql first.
- If your SQL uses `ON DUPLICATE KEY UPDATE`, check MySQL first.
- If your SQL uses `ON DUPLICATE KEY UPDATE` with MariaDB version gates, check MariaDB first.
- If your SQL uses `OUTPUT` or SQL Server-style write flows, check SQL Server or SQL Azure first.
- If your SQL uses `NEXT VALUE FOR`, check SQL Server, SQL Azure, or DB2.
- If your SQL uses Oracle-style `NEXTVAL`, check Oracle.

## Quick summary

| Provider | Main hotspot | Best first follow-up | Details |
| --- | --- | --- | --- |
| MySQL | `ON DUPLICATE KEY UPDATE` and MySQL-specific write shape | [Provider-Specific Recipes](Provider-Specific-Recipes) | [MySQL](Provider-MySQL) |
| MariaDB | MySQL-family SQL with MariaDB-specific version gates | [Provider-Specific Recipes](Provider-Specific-Recipes) | [MariaDB](Provider-MariaDB) |
| SQL Server | T-SQL write flows, `OUTPUT`, and savepoint-release expectations | [Troubleshooting by Provider](Troubleshooting-by-Provider) | [SQL Server](Provider-SQL-Server) |
| SQL Azure | Azure-oriented compatibility on top of SQL Server-style syntax | [Provider-Specific Recipes](Provider-Specific-Recipes) | [SQL Azure](Provider-SQL-Azure) |
| PostgreSQL / Npgsql | `ON CONFLICT`, `RETURNING`, and PostgreSQL sequence usage | [Provider-Specific Recipes](Provider-Specific-Recipes) | [PostgreSQL / Npgsql](Provider-PostgreSQL-Npgsql) |
| Oracle | Oracle sequence syntax and Oracle-specific SQL branches | [Troubleshooting by Provider](Troubleshooting-by-Provider) | [Oracle](Provider-Oracle) |
| SQLite | Fast local loops and SQLite-flavored behavior | [Examples by Architecture](Examples-by-Architecture) | [SQLite](Provider-SQLite) |
| DB2 | DB2-specific syntax and sequence expectations | [Troubleshooting by Provider](Troubleshooting-by-Provider) | [DB2](Provider-DB2) |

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
- [Troubleshooting by Provider](Troubleshooting-by-Provider)
- [MySQL](Provider-MySQL)
- [MariaDB](Provider-MariaDB)
- [SQL Server](Provider-SQL-Server)
- [SQL Azure](Provider-SQL-Azure)
- [PostgreSQL / Npgsql](Provider-PostgreSQL-Npgsql)
- [Oracle](Provider-Oracle)
- [SQLite](Provider-SQLite)
- [DB2](Provider-DB2)
