# Performance features - App Specific

> Gerado automaticamente a partir dos relatórios `*-report-github.md` do BenchmarkDotNet e do catálogo `benchmark-feature-map.app-specific.json`.
> Tabela única com uma coluna por banco/provider.

| Feature | MySQL | SQL Server | SQL Azure | Oracle | PostgreSQL / Npgsql | SQLite | DB2 | Description |
|---|---:|---:|---:|---:|---:|---:|---:|:---:|
| **Diagnostics** |  |  |  |  |  |  |
| Debug trace batch | 60,80 μs | 97,13 μs | 67,35 μs | 70,81 μs | 44,35 μs | 98,82 μs | 38,75 μs | Overhead of DebugSqlBatch and multi-statement trace generation. |
| Debug trace JSON | 0,46 μs | 0,53 μs | 0,61 μs | 0,50 μs | 0,27 μs | 0,56 μs | 0,29 μs | Overhead to emit structured JSON debug/trace payloads. |
| Debug trace select | 66,72 μs | 175,19 μs | 158,46 μs | 72,59 μs | 46,25 μs | 132,25 μs | 46,91 μs | Overhead of DebugSql / query trace generation on SELECT. |
| Execution plan / LastExecutionPlan | 84,13 μs | 197,25 μs | 137,54 μs | 78,39 μs | 69,66 μs | 122,35 μs | 46,98 μs | Mock-only backlog seed for the wiki matrix. |
| Execution plan DML | 44,02 μs | 79,76 μs | 45,05 μs | 48,22 μs | 25,69 μs | 78,90 μs | 25,85 μs | Cost to generate LastExecutionPlan for INSERT/UPDATE/DELETE. |
| Execution plan join | 167,47 μs | 315,05 μs | 235,36 μs | 150,58 μs | 86,59 μs | 235,79 μs | 93,40 μs | Cost to generate LastExecutionPlan for join-heavy queries. |
| Execution plan select | 83,24 μs | 168,23 μs | 157,77 μs | 73,82 μs | 43,78 μs | 131,43 μs | 46,86 μs | Cost to generate LastExecutionPlan for SELECT. |
| Last execution plans history | 68,39 μs | 272,14 μs | 238,94 μs | 112,08 μs | 65,92 μs | 163,01 μs | 70,74 μs | Cost of retaining and querying LastExecutionPlans history. |
| **Setup** |  |  |  |  |  |  |
| Connection reopen after close | 3,38 μs | 4,87 μs | 5,02 μs | 4,75 μs | 2,37 μs | 5,02 μs | 2,53 μs | Close -> Open session reinitialization cost. |
| Fluent scenario compose | 0,78 μs | 1,15 μs | 1,18 μs | 1,27 μs | 0,71 μs | 1,37 μs | 0,67 μs | Compose a complete fluent scenario with schema + seed + execution. |
| Fluent schema build | 0,03 μs | 0,05 μs | 0,05 μs | 0,04 μs | 0,02 μs | 0,05 μs | 0,02 μs | Build schema through fluent API. |
| Fluent seed 100 | 3,45 μs | 5,12 μs | 4,73 μs | 4,72 μs | 2,60 μs | 4,83 μs | 4,38 μs | Seed 100 rows via fluent API. |
| Fluent seed 1000 | 34,63 μs | 50,44 μs | 51,98 μs | 56,10 μs | 30,30 μs | 50,57 μs | 33,81 μs | Seed 1000 rows via fluent API. |
| Reset all volatile data | 3,43 μs | 5,71 μs | 4,70 μs | 4,32 μs | 2,50 μs | 4,65 μs | 2,66 μs | Benchmark ResetAllVolatileData across broader volatile state. |
| Reset volatile data | 3,84 μs | 4,55 μs | 4,75 μs | 4,46 μs | 2,37 μs | 4,61 μs | 2,47 μs | Benchmark ResetVolatileData lifecycle operation. |
| Temp table create and use | 55,86 μs | 118,77 μs | 135,88 μs | 66,17 μs | 36,29 μs | 59,71 μs | 36,18 μs | Create temp table, write rows and read them back in same session. |
| Temp table cross-connection isolation | 27,16 μs | 34,83 μs | 38,60 μs | 35,82 μs | 19,29 μs | 37,66 μs | 20,54 μs | Isolation of temp table state across logical connections. |
| **Snapshot** |  |  |  |  |  |  |
| Schema snapshot apply | 5,52 μs | 8,10 μs | 9,18 μs | 8,55 μs | 4,11 μs | 9,19 μs | 4,66 μs | Apply snapshot into DbMock/runtime state. |
| Schema snapshot compare | 7,07 μs | 10,47 μs | 9,57 μs | 9,22 μs | 5,11 μs | 9,52 μs | 6,71 μs | Compare snapshots / fingerprint / drift detection cost. |
| Schema snapshot export | 3,76 μs | 6,12 μs | 6,07 μs | 5,65 μs | 2,94 μs | 6,26 μs | 3,23 μs | Export schema snapshot from runtime state. |
| Schema snapshot load JSON | 0,21 μs | 1,23 μs | 1,20 μs | 1,21 μs | 0,67 μs | 1,21 μs | 0,16 μs | Load schema snapshot from JSON. |
| Schema snapshot round-trip | 5,95 μs | 11,12 μs | 9,03 μs | 8,58 μs | 4,66 μs | 8,80 μs | 4,67 μs | Export + serialize + load + apply round-trip cost. |
| Schema snapshot to JSON | 5,45 μs | 7,63 μs | 7,08 μs | 7,03 μs | 4,15 μs | 8,86 μs | 4,68 μs | Serialize schema snapshot to JSON. |
| **Transactions** |  |  |  |  |  |  |
| Temp table rollback | 68,77 μs | 1.414,11 μs | 1.589,70 μs | 87,77 μs | 44,81 μs | 79,60 μs | 56,65 μs | Rollback behavior with temp tables and volatile state. |

## Source files

- MySQL: ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.MySql_DbSqlLikeMem_Benchmarks-report.html
- SQL Server: ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.SqlServer_DbSqlLikeMem_Benchmarks-report.html
- SQL Azure: ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.SqlAzure_DbSqlLikeMem_Benchmarks-report.html
- Oracle: ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Oracle_DbSqlLikeMem_Benchmarks-report.html
- PostgreSQL / Npgsql: ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Npgsql_DbSqlLikeMem_Benchmarks-report.html
- SQLite: ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Sqlite_DbSqlLikeMem_Benchmarks-report.html
- DB2: ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Db2_DbSqlLikeMem_Benchmarks-report.html
