# Performance features - App Specific

> Gerado automaticamente a partir dos relatórios `*-report-github.md` do BenchmarkDotNet e do catálogo `benchmark-feature-map.app-specific.json`.
> Tabela única com uma coluna por banco/provider.

| Feature | MySQL | SQL Server | SQL Azure | Oracle | PostgreSQL / Npgsql | SQLite | DB2 | Description |
|---|---:|---:|---:|---:|---:|---:|---:|:---:|
| **Diagnostics** |  |  |  |  |  |  |
| Debug trace batch | 48,21 μs | 68,50 μs | 69,22 μs | 46,17 μs | 31,31 μs | 82,61 μs | 28,36 μs | Overhead of DebugSqlBatch and multi-statement trace generation. |
| Debug trace JSON | 0,38 μs | 0,62 μs | 0,40 μs | 0,45 μs | 0,27 μs | 0,67 μs | 0,27 μs | Overhead to emit structured JSON debug/trace payloads. |
| Debug trace select | 67,22 μs | 126,43 μs | 123,44 μs | 55,39 μs | 33,89 μs | 72,83 μs | 34,05 μs | Overhead of DebugSql / query trace generation on SELECT. |
| Execution plan / LastExecutionPlan | 49,44 μs | 123,44 μs | 124,77 μs | 52,45 μs | 34,60 μs | 80,36 μs | 33,20 μs | Mock-only backlog seed for the wiki matrix. |
| Execution plan DML | 23,03 μs | 47,45 μs | 44,61 μs | 31,68 μs | 20,17 μs | 44,26 μs | 19,49 μs | Cost to generate LastExecutionPlan for INSERT/UPDATE/DELETE. |
| Execution plan join | 118,50 μs | 227,54 μs | 216,60 μs | 107,29 μs | 70,17 μs | 164,50 μs | 71,47 μs | Cost to generate LastExecutionPlan for join-heavy queries. |
| Execution plan select | 46,82 μs | 145,33 μs | 119,97 μs | 54,12 μs | 34,62 μs | 81,47 μs | 33,45 μs | Cost to generate LastExecutionPlan for SELECT. |
| Last execution plans history | 58,77 μs | 223,57 μs | 195,43 μs | 109,71 μs | 51,15 μs | 110,44 μs | 47,87 μs | Cost of retaining and querying LastExecutionPlans history. |
| **Setup** |  |  |  |  |  |  |
| Connection reopen after close | 2,90 μs | 3,88 μs | 4,85 μs | 4,99 μs | 2,22 μs | 4,19 μs | 2,24 μs | Close -> Open session reinitialization cost. |
| Fluent scenario compose | 1,01 μs | 1,37 μs | 1,36 μs | 1,66 μs | 0,75 μs | 1,25 μs | 0,63 μs | Compose a complete fluent scenario with schema + seed + execution. |
| Fluent schema build | 0,05 μs | 0,06 μs | 0,07 μs | 0,05 μs | 0,02 μs | 0,05 μs | 0,03 μs | Build schema through fluent API. |
| Fluent seed 100 | 5,36 μs | 4,69 μs | 4,12 μs | 6,08 μs | 3,45 μs | 6,05 μs | 2,57 μs | Seed 100 rows via fluent API. |
| Fluent seed 1000 | 36,88 μs | 55,23 μs | 60,20 μs | 48,09 μs | 44,39 μs | 52,96 μs | 25,68 μs | Seed 1000 rows via fluent API. |
| Reset all volatile data | 4,67 μs | 5,67 μs | 4,78 μs | 5,20 μs | 2,08 μs | 5,82 μs | 2,43 μs | Benchmark ResetAllVolatileData across broader volatile state. |
| Reset volatile data | 5,29 μs | 5,46 μs | 5,81 μs | 4,65 μs | 2,09 μs | 4,31 μs | 2,28 μs | Benchmark ResetVolatileData lifecycle operation. |
| Temp table create and use | 57,97 μs | 133,77 μs | 177,52 μs | 77,71 μs | 38,79 μs | 81,91 μs | 38,98 μs | Create temp table, write rows and read them back in same session. |
| Temp table cross-connection isolation | 65,35 μs | 141,60 μs | 109,83 μs | 85,71 μs | 41,52 μs | 98,55 μs | 42,47 μs | Isolation of temp table state across logical connections. |
| **Snapshot** |  |  |  |  |  |  |
| Schema snapshot apply | 11,59 μs | 7,67 μs | 10,02 μs | 8,17 μs | 4,50 μs | 10,05 μs | 3,95 μs | Apply snapshot into DbMock/runtime state. |
| Schema snapshot compare | 6,38 μs | 10,20 μs | 8,04 μs | 8,98 μs | 5,67 μs | 11,58 μs | 4,15 μs | Compare snapshots / fingerprint / drift detection cost. |
| Schema snapshot export | 4,35 μs | 6,95 μs | 5,81 μs | 5,32 μs | 3,15 μs | 5,97 μs | 2,51 μs | Export schema snapshot from runtime state. |
| Schema snapshot load JSON | 0,25 μs | 1,18 μs | 1,24 μs | 1,08 μs | 0,55 μs | 0,93 μs | 0,15 μs | Load schema snapshot from JSON. |
| Schema snapshot round-trip | 8,51 μs | 9,76 μs | 17,65 μs | 7,84 μs | 5,36 μs | 10,15 μs | 3,75 μs | Export + serialize + load + apply round-trip cost. |
| Schema snapshot to JSON | 6,32 μs | 8,16 μs | 7,90 μs | 7,72 μs | 4,09 μs | 7,29 μs | 3,33 μs | Serialize schema snapshot to JSON. |
| **Transactions** |  |  |  |  |  |  |
| Temp table rollback | 69,68 μs | 548,12 μs | 501,01 μs | 73,22 μs | 46,76 μs | 68,27 μs | 32,20 μs | Rollback behavior with temp tables and volatile state. |

## Source files

- MySQL: ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.MySql_DbSqlLikeMem_Benchmarks-report.html
- SQL Server: ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.SqlServer_DbSqlLikeMem_Benchmarks-report.html
- SQL Azure: ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.SqlAzure_DbSqlLikeMem_Benchmarks-report.html
- Oracle: ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Oracle_DbSqlLikeMem_Benchmarks-report.html
- PostgreSQL / Npgsql: ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Npgsql_DbSqlLikeMem_Benchmarks-report.html
- SQLite: ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Sqlite_DbSqlLikeMem_Benchmarks-report.html
- DB2: ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Db2_DbSqlLikeMem_Benchmarks-report.html
