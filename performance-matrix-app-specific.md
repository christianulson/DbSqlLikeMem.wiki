# Performance features - App Specific

> Gerado automaticamente a partir dos relatórios `*-report-github.md` do BenchmarkDotNet e do catálogo `benchmark-feature-map.app-specific.json`.
> Tabela única com uma coluna por banco/provider.

| Feature | MySQL | SQL Server | SQL Azure | Oracle | PostgreSQL / Npgsql | SQLite | DB2 | Description |
|---|---:|---:|---:|---:|---:|---:|---:|:---:|
| **Diagnostics** |  |  |  |  |  |  |
| Debug trace batch | 33,28 μs | 59,62 μs | 72,07 μs | 32,20 μs | 40,95 μs | 87,51 μs | 30,89 μs | Overhead of DebugSqlBatch and multi-statement trace generation. |
| Debug trace JSON | 0,27 μs | 0,65 μs | 0,42 μs | 0,28 μs | 0,38 μs | 0,40 μs | 0,28 μs | Overhead to emit structured JSON debug/trace payloads. |
| Debug trace select | 33,91 μs | 142,06 μs | 97,34 μs | 36,40 μs | 52,19 μs | 54,20 μs | 37,21 μs | Overhead of DebugSql / query trace generation on SELECT. |
| Execution plan / LastExecutionPlan | 34,92 μs | 114,82 μs | 145,14 μs | 36,26 μs | 53,12 μs | 76,20 μs | 36,46 μs | Mock-only backlog seed for the wiki matrix. |
| Execution plan DML | 20,16 μs | 31,70 μs | 41,16 μs | 21,26 μs | 26,47 μs | 53,21 μs | 22,61 μs | Cost to generate LastExecutionPlan for INSERT/UPDATE/DELETE. |
| Execution plan join | 72,99 μs | 269,63 μs | 134,83 μs | 77,53 μs | 114,26 μs | 121,97 μs | 86,83 μs | Cost to generate LastExecutionPlan for join-heavy queries. |
| Execution plan select | 34,61 μs | 93,86 μs | 98,93 μs | 36,60 μs | 52,99 μs | 75,24 μs | 36,64 μs | Cost to generate LastExecutionPlan for SELECT. |
| Last execution plans history | 93,28 μs | 155,71 μs | 241,59 μs | 55,45 μs | 86,45 μs | 84,86 μs | 55,56 μs | Cost of retaining and querying LastExecutionPlans history. |
| **Setup** |  |  |  |  |  |  |
| Connection reopen after close | 2,66 μs | 9,25 μs | 6,67 μs | 2,16 μs | 2,58 μs | 5,18 μs | 2,27 μs | Close -> Open session reinitialization cost. |
| Fluent scenario compose | 0,76 μs | 1,64 μs | 1,47 μs | 0,61 μs | 0,75 μs | 0,95 μs | 0,67 μs | Compose a complete fluent scenario with schema + seed + execution. |
| Fluent schema build | 0,02 μs | 0,04 μs | 0,03 μs | 0,02 μs | 0,03 μs | 0,06 μs | 0,03 μs | Build schema through fluent API. |
| Fluent seed 100 | 3,27 μs | 9,92 μs | 4,80 μs | 2,55 μs | 3,26 μs | 4,00 μs | 2,78 μs | Seed 100 rows via fluent API. |
| Fluent seed 1000 | 32,63 μs | 49,94 μs | 44,97 μs | 27,67 μs | 32,96 μs | 67,59 μs | 27,88 μs | Seed 1000 rows via fluent API. |
| Reset all volatile data | 2,72 μs | 3,86 μs | 3,33 μs | 2,21 μs | 2,58 μs | 5,27 μs | 2,29 μs | Benchmark ResetAllVolatileData across broader volatile state. |
| Reset volatile data | 2,62 μs | 4,38 μs | 4,96 μs | 2,18 μs | 2,84 μs | 4,82 μs | 2,21 μs | Benchmark ResetVolatileData lifecycle operation. |
| Temp table create and use | 50,85 μs | 135,07 μs | 103,57 μs | 31,38 μs | 51,09 μs | 57,32 μs | 33,72 μs | Create temp table, write rows and read them back in same session. |
| Temp table cross-connection isolation | 22,31 μs | 34,27 μs | 26,11 μs | 19,00 μs | 21,75 μs | 69,90 μs | 17,75 μs | Isolation of temp table state across logical connections. |
| **Snapshot** |  |  |  |  |  |  |
| Schema snapshot apply | 5,07 μs | 4,92 μs | 11,69 μs | 3,72 μs | 4,47 μs | 8,04 μs | 3,70 μs | Apply snapshot into DbMock/runtime state. |
| Schema snapshot compare | 5,59 μs | 8,95 μs | 13,13 μs | 4,26 μs | 5,89 μs | 10,13 μs | 4,34 μs | Compare snapshots / fingerprint / drift detection cost. |
| Schema snapshot export | 3,17 μs | 7,01 μs | 6,74 μs | 2,57 μs | 3,29 μs | 5,76 μs | 2,60 μs | Export schema snapshot from runtime state. |
| Schema snapshot load JSON | 0,18 μs | 1,51 μs | 0,84 μs | 0,56 μs | 0,55 μs | 1,10 μs | 0,15 μs | Load schema snapshot from JSON. |
| Schema snapshot round-trip | 5,41 μs | 8,18 μs | 8,86 μs | 4,26 μs | 5,56 μs | 8,45 μs | 3,77 μs | Export + serialize + load + apply round-trip cost. |
| Schema snapshot to JSON | 4,68 μs | 5,14 μs | 6,38 μs | 3,32 μs | 4,28 μs | 6,50 μs | 3,46 μs | Serialize schema snapshot to JSON. |
| **Transactions** |  |  |  |  |  |  |
| Temp table rollback | 55,04 μs | 346,25 μs | 356,92 μs | 40,45 μs | 54,22 μs | 63,71 μs | 40,10 μs | Rollback behavior with temp tables and volatile state. |

## Source files

- MySQL: ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.MySql_DbSqlLikeMem_Benchmarks-report.html
- SQL Server: ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.SqlServer_DbSqlLikeMem_Benchmarks-report.html
- SQL Azure: ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.SqlAzure_DbSqlLikeMem_Benchmarks-report.html
- Oracle: ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Oracle_DbSqlLikeMem_Benchmarks-report.html
- PostgreSQL / Npgsql: ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Npgsql_DbSqlLikeMem_Benchmarks-report.html
- SQLite: ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Sqlite_DbSqlLikeMem_Benchmarks-report.html
- DB2: ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Db2_DbSqlLikeMem_Benchmarks-report.html
