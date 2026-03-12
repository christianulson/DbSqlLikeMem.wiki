# Performance features - App Specific

> Gerado automaticamente a partir dos relatórios `*-report-github.md` do BenchmarkDotNet e do catálogo `benchmark-feature-map.app-specific.json`.
> Tabela única com uma coluna por banco/provider.

| Feature | MySQL | SQL Server | SQL Azure | Oracle | PostgreSQL / Npgsql | SQLite | DB2 | Description |
|---|---:|---:|---:|---:|---:|---:|---:|:---:|
| **Diagnostics** |  |  |  |  |  |  |
| Debug trace batch | pending | pending | pending | pending | pending | pending | pending | $notes |
| Debug trace JSON | pending | pending | pending | pending | pending | pending | pending | $notes |
| Debug trace select | pending | pending | pending | pending | pending | pending | pending | $notes |
| Execution plan DML | pending | pending | pending | pending | pending | pending | pending | $notes |
| Execution plan join | pending | pending | pending | pending | pending | pending | pending | $notes |
| Execution plan select | pending | pending | pending | pending | pending | pending | pending | $notes |
| Last execution plans history | pending | pending | pending | pending | pending | pending | pending | $notes |
| **Setup** |  |  |  |  |  |  |
| Connection reopen after close | pending | pending | pending | pending | pending | pending | pending | $notes |
| Fluent scenario compose | pending | pending | pending | pending | pending | pending | pending | $notes |
| Fluent schema build | pending | pending | pending | pending | pending | pending | pending | $notes |
| Fluent seed 100 | pending | pending | pending | pending | pending | pending | pending | $notes |
| Fluent seed 1000 | pending | pending | pending | pending | pending | pending | pending | $notes |
| Reset all volatile data | pending | pending | pending | pending | pending | pending | pending | $notes |
| Reset volatile data | pending | pending | pending | pending | pending | pending | pending | $notes |
| Temp table create and use | pending | pending | pending | pending | pending | pending | pending | $notes |
| Temp table cross-connection isolation | pending | pending | pending | pending | pending | pending | pending | $notes |
| **Snapshot** |  |  |  |  |  |  |
| Schema snapshot apply | pending | pending | pending | pending | pending | pending | pending | $notes |
| Schema snapshot compare | pending | pending | pending | pending | pending | pending | pending | $notes |
| Schema snapshot export | pending | pending | pending | pending | pending | pending | pending | $notes |
| Schema snapshot load JSON | pending | pending | pending | pending | pending | pending | pending | $notes |
| Schema snapshot round-trip | pending | pending | pending | pending | pending | pending | pending | $notes |
| Schema snapshot to JSON | pending | pending | pending | pending | pending | pending | pending | $notes |
| **Transactions** |  |  |  |  |  |  |
| Temp table rollback | pending | pending | pending | pending | pending | pending | pending | $notes |

## Source files

- MySQL: ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.MySql_DbSqlLikeMem_Benchmarks-report.html
- SQL Server: ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.SqlServer_DbSqlLikeMem_Benchmarks-report.html
- SQL Azure: ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.SqlAzure_DbSqlLikeMem_Benchmarks-report.html
- Oracle: ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Oracle_DbSqlLikeMem_Benchmarks-report.html
- PostgreSQL / Npgsql: ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Npgsql_DbSqlLikeMem_Benchmarks-report.html
- SQLite: ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Sqlite_DbSqlLikeMem_Benchmarks-report.html
- DB2: ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Db2_DbSqlLikeMem_Benchmarks-report.html
