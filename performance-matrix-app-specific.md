# Performance features - App Specific

> Gerado automaticamente a partir dos relatórios `*-report-github.md` do BenchmarkDotNet e do catálogo `benchmark-feature-map.app-specific.json`.
> Tabela única com uma coluna por banco/provider.

| Feature | MySQL | SQL Server | SQL Azure | Oracle | PostgreSQL / Npgsql | SQLite | DB2 | Description |
|---|---:|---:|---:|---:|---:|---:|---:|:---:|
| **Diagnostics** |  |  |  |  |  |  |
| Debug trace batch | 41,15 μs | 88,47 μs | 59,01 μs | 84,99 μs | 84,90 μs | 33,03 μs | 53,86 μs | Overhead of DebugSqlBatch and multi-statement trace generation. |
| Debug trace JSON | 0,31 μs | 0,58 μs | 0,45 μs | 0,63 μs | 0,64 μs | 0,31 μs | 0,41 μs | Overhead to emit structured JSON debug/trace payloads. |
| Debug trace select | 49,67 μs | 95,96 μs | 76,60 μs | 114,56 μs | 114,70 μs | 40,64 μs | 71,43 μs | Overhead of DebugSql / query trace generation on SELECT. |
| Execution plan / LastExecutionPlan | 50,75 μs | 99,69 μs | 71,20 μs | 100,51 μs | 116,13 μs | 50,93 μs | 71,60 μs | Mock-only backlog seed for the wiki matrix. |
| Execution plan DML | 28,82 μs | 55,87 μs | 40,88 μs | 58,95 μs | 60,72 μs | 27,95 μs | 34,07 μs | Cost to generate LastExecutionPlan for INSERT/UPDATE/DELETE. |
| Execution plan join | 102,17 μs | 205,22 μs | 162,07 μs | 188,49 μs | 210,73 μs | 105,08 μs | 154,42 μs | Cost to generate LastExecutionPlan for join-heavy queries. |
| Execution plan select | 51,94 μs | 103,14 μs | 74,44 μs | 90,85 μs | 102,31 μs | 49,63 μs | 75,84 μs | Cost to generate LastExecutionPlan for SELECT. |
| Last execution plans history | 57,81 μs | 105,64 μs | 88,63 μs | 116,20 μs | 111,25 μs | 56,61 μs | 80,75 μs | Cost of retaining and querying LastExecutionPlans history. |
| **Setup** |  |  |  |  |  |  |
| Connection reopen after close | 4,53 μs | 7,18 μs | 3,06 μs | 5,74 μs | 6,22 μs | 5,47 μs | 4,68 μs | Close -> Open session reinitialization cost. |
| Fluent scenario compose | 1,08 μs | 1,30 μs | 0,69 μs | 1,28 μs | 1,23 μs | 1,48 μs | 0,75 μs | Compose a complete fluent scenario with schema + seed + execution. |
| Fluent schema build | 0,04 μs | 0,05 μs | 0,02 μs | 0,05 μs | 0,05 μs | 0,05 μs | 0,03 μs | Build schema through fluent API. |
| Fluent seed 100 | 5,12 μs | 6,31 μs | 2,95 μs | 6,47 μs | 5,92 μs | 5,84 μs | 3,59 μs | Seed 100 rows via fluent API. |
| Fluent seed 1000 | 43,37 μs | 58,49 μs | 29,36 μs | 57,79 μs | 60,77 μs | 58,80 μs | 38,55 μs | Seed 1000 rows via fluent API. |
| Reset all volatile data | 5,13 μs | 5,26 μs | 3,25 μs | 5,44 μs | 6,91 μs | 5,07 μs | 4,86 μs | Benchmark ResetAllVolatileData across broader volatile state. |
| Reset volatile data | 4,42 μs | 5,58 μs | 2,86 μs | 5,95 μs | 6,13 μs | 5,09 μs | 3,34 μs | Benchmark ResetVolatileData lifecycle operation. |
| Temp table create and use | 33,84 μs | 53,57 μs | 23,56 μs | 49,94 μs | 48,03 μs | 32,63 μs | 33,96 μs | Create temp table, write rows and read them back in same session. |
| Temp table cross-connection isolation | 31,52 μs | 40,85 μs | 22,76 μs | 51,92 μs | 47,80 μs | 33,24 μs | 34,39 μs | Isolation of temp table state across logical connections. |
| **Snapshot** |  |  |  |  |  |  |
| Schema snapshot apply | 8,02 μs | 9,71 μs | 4,71 μs | 9,22 μs | 9,64 μs | 9,84 μs | 5,25 μs | Apply snapshot into DbMock/runtime state. |
| Schema snapshot compare | 9,73 μs | 11,91 μs | 5,88 μs | 11,18 μs | 12,33 μs | 10,93 μs | 6,09 μs | Compare snapshots / fingerprint / drift detection cost. |
| Schema snapshot export | 5,38 μs | 7,28 μs | 3,43 μs | 7,32 μs | 8,43 μs | 6,94 μs | 3,98 μs | Export schema snapshot from runtime state. |
| Schema snapshot load JSON | 0,29 μs | 1,44 μs | 0,72 μs | 1,33 μs | 1,43 μs | 1,35 μs | 0,17 μs | Load schema snapshot from JSON. |
| Schema snapshot round-trip | 8,59 μs | 11,06 μs | 5,33 μs | 10,74 μs | 10,77 μs | 11,93 μs | 5,91 μs | Export + serialize + load + apply round-trip cost. |
| Schema snapshot to JSON | 6,70 μs | 8,93 μs | 4,85 μs | 9,40 μs | 8,07 μs | 9,06 μs | 6,01 μs | Serialize schema snapshot to JSON. |
| **Transactions** |  |  |  |  |  |  |
| Temp table rollback | 66,54 μs | 1.830,44 μs | 595,63 μs | 92,91 μs | 79,99 μs | 60,65 μs | 41,15 μs | Rollback behavior with temp tables and volatile state. |

## Source files

- MySQL: ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.MySql_DbSqlLikeMem_Benchmarks-report.html
- SQL Server: ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.SqlServer_DbSqlLikeMem_Benchmarks-report.html
- SQL Azure: ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.SqlAzure_DbSqlLikeMem_Benchmarks-report.html
- Oracle: ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Oracle_DbSqlLikeMem_Benchmarks-report.html
- PostgreSQL / Npgsql: ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Npgsql_DbSqlLikeMem_Benchmarks-report.html
- SQLite: ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Sqlite_DbSqlLikeMem_Benchmarks-report.html
- DB2: ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Db2_DbSqlLikeMem_Benchmarks-report.html
