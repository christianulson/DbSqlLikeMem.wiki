# Performance features - App Specific

> Gerado automaticamente a partir dos relatórios `*-report-github.md` do BenchmarkDotNet e do catálogo `benchmark-feature-map.app-specific.json`.
> Tabela única com uma coluna por banco/provider.

| Feature | MySQL | MariaDB | SQL Server | SQL Azure | Oracle | PostgreSQL / Npgsql | SQLite | Firebird | DB2 | Description |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|:---:|
| **Diagnostics** |  |  |  |  |  |  |
| Debug trace batch | 173,27 μs | 133,81 μs | 211,94 μs | 221,17 μs | 136,80 μs | 221,91 μs | 179,43 μs | 252,39 μs | 71,23 μs | Overhead of DebugSqlBatch and multi-statement trace generation. |
| Debug trace JSON | 0,69 μs | 1,01 μs | 0,74 μs | 0,64 μs | 0,76 μs | 0,51 μs | 1,00 μs | 0,78 μs | 0,29 μs | Overhead to emit structured JSON debug/trace payloads. |
| Debug trace select | 54,41 μs | 114,71 μs | 98,37 μs | 96,19 μs | 124,15 μs | 72,26 μs | 47,61 μs | 44,38 μs | 28,71 μs | Overhead of DebugSql / query trace generation on SELECT. |
| Execution plan / LastExecutionPlan | 39,01 μs | 89,40 μs | 55,36 μs | 91,49 μs | 77,98 μs | 57,64 μs | 77,00 μs | 95,31 μs | 31,03 μs | Mock-only backlog seed for the wiki matrix. |
| Execution plan DML | 68,65 μs | 101,86 μs | 141,32 μs | 68,50 μs | 44,86 μs | 60,94 μs | 103,68 μs | 111,51 μs | 36,28 μs | Cost to generate LastExecutionPlan for INSERT/UPDATE/DELETE. |
| Execution plan join | 144,67 μs | 190,19 μs | 147,48 μs | 117,20 μs | 111,03 μs | 280,56 μs | 99,45 μs | 142,72 μs | 58,06 μs | Cost to generate LastExecutionPlan for join-heavy queries. |
| Execution plan select | 50,55 μs | 91,58 μs | 57,46 μs | 91,01 μs | 62,97 μs | 73,10 μs | 46,62 μs | 42,02 μs | 28,75 μs | Cost to generate LastExecutionPlan for SELECT. |
| Last execution plans history | 73,65 μs | 64,90 μs | 93,76 μs | 82,93 μs | 85,88 μs | 72,71 μs | 57,00 μs | 75,92 μs | 37,49 μs | Cost of retaining and querying LastExecutionPlans history. |
| **Setup** |  |  |  |  |  |  |
| Connection reopen after close | 62,91 μs | 25,78 μs | 35,86 μs | 52,48 μs | 76,77 μs | 57,55 μs | 51,86 μs | 39,85 μs | 24,36 μs | Close -> Open session reinitialization cost. |
| Fluent scenario compose | 1,68 μs | 0,69 μs | 1,17 μs | 1,05 μs | 1,29 μs | 1,33 μs | 2,16 μs | 2,67 μs | 0,69 μs | Compose a complete fluent scenario with schema + seed + execution. |
| Fluent schema build | 0,06 μs | 0,03 μs | 0,06 μs | 0,04 μs | 0,04 μs | 0,08 μs | 0,07 μs | 0,06 μs | 0,03 μs | Build schema through fluent API. |
| Fluent seed 100 | 11,14 μs | 2,94 μs | 10,60 μs | 10,33 μs | 7,18 μs | 4,65 μs | 7,83 μs | 5,83 μs | 2,95 μs | Seed 100 rows via fluent API. |
| Fluent seed 1000 | 69,25 μs | 31,88 μs | 86,90 μs | 44,72 μs | 51,27 μs | 61,70 μs | 73,76 μs | 47,86 μs | 31,25 μs | Seed 1000 rows via fluent API. |
| Reset all volatile data | 52,44 μs | 25,25 μs | 91,30 μs | 47,98 μs | 50,61 μs | 38,29 μs | 65,36 μs | 86,77 μs | 59,94 μs | Benchmark ResetAllVolatileData across broader volatile state. |
| Reset volatile data | 42,40 μs | 30,35 μs | 42,84 μs | 47,67 μs | 55,23 μs | 35,79 μs | 64,07 μs | 43,76 μs | 23,26 μs | Benchmark ResetVolatileData lifecycle operation. |
| Temp table create and use | 794,58 μs | 298,95 μs | 796,51 μs | 665,16 μs | 662,04 μs | 568,28 μs | 397,87 μs | 1.207,04 μs | 248,86 μs | Create temp table, write rows and read them back in same session. |
| Temp table cross-connection isolation | 689,35 μs | 210,79 μs | 364,40 μs | 318,97 μs | 309,87 μs | 409,59 μs | 270,17 μs | 1.665,58 μs | 113,79 μs | Isolation of temp table state across logical connections. |
| **Snapshot** |  |  |  |  |  |  |
| Schema snapshot apply | 1,94 μs | 0,55 μs | 1,39 μs | 1,35 μs | 1,22 μs | 1,30 μs | 0,89 μs | 3,69 μs | 1,62 μs | Apply snapshot into DbMock/runtime state. |
| Schema snapshot compare | 6,03 μs | 4,16 μs | 7,34 μs | 11,02 μs | 10,61 μs | 9,60 μs | 13,04 μs | 23,39 μs | 9,30 μs | Compare snapshots / fingerprint / drift detection cost. |
| Schema snapshot export | 1,35 μs | 0,51 μs | 0,99 μs | 1,08 μs | 1,03 μs | 1,55 μs | 0,86 μs | 5,16 μs | 1,60 μs | Export schema snapshot from runtime state. |
| Schema snapshot load JSON | 0,66 μs | 0,21 μs | 1,34 μs | 0,71 μs | 1,09 μs | 0,68 μs | 0,72 μs | 0,72 μs | 0,19 μs | Load schema snapshot from JSON. |
| Schema snapshot round-trip | 5,97 μs | 2,48 μs | 3,92 μs | 7,08 μs | 3,87 μs | 4,88 μs | 7,72 μs | 42,80 μs | 7,21 μs | Export + serialize + load + apply round-trip cost. |
| Schema snapshot to JSON | 0,44 μs | 0,14 μs | 0,30 μs | 0,57 μs | 0,29 μs | 0,36 μs | 0,58 μs | 0,32 μs | 0,12 μs | Serialize schema snapshot to JSON. |
| **Transactions** |  |  |  |  |  |  |
| Temp table rollback | 449,08 μs | 176,23 μs | 399,58 μs | 385,06 μs | 313,09 μs | 132,48 μs | 179,89 μs | 5.639,24 μs | 245,10 μs | Rollback behavior with temp tables and volatile state. |

## Source files

- MySQL: ./../../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.MySql_DbSqlLikeMem_Benchmarks-report.html
- MariaDB: ./../../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.MariaDb_DbSqlLikeMem_Benchmarks-report.html
- SQL Server: ./../../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.SqlServer_DbSqlLikeMem_Benchmarks-report.html
- SQL Azure: ./../../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.SqlAzure_DbSqlLikeMem_Benchmarks-report.html
- Oracle: ./../../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Oracle_DbSqlLikeMem_Benchmarks-report.html
- PostgreSQL / Npgsql: ./../../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Npgsql_DbSqlLikeMem_Benchmarks-report.html
- SQLite: ./../../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Sqlite_DbSqlLikeMem_Benchmarks-report.html
- Firebird: ./../../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Firebird_DbSqlLikeMem_Benchmarks-report.html
- DB2: ./../../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Db2_DbSqlLikeMem_Benchmarks-report.html
