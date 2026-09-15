# Performance features - App Specific

> Gerado automaticamente a partir dos relatórios `*-report-github.md` do BenchmarkDotNet e do catálogo `benchmark-feature-map.app-specific.json`.
> Tabela única com uma coluna por banco/provider.
> Ambiente: profile=full; runId=full-20260915020023744; jobId=Full; os=Microsoft Windows 10.0.26200; framework=net8.0; runtime=.NET 8.0.31; timestampUtc=2026-09-15T02:00:23.7860424+00:00

| Feature | Status | MySQL | MariaDB | SQL Server | SQL Azure | Oracle | PostgreSQL / Npgsql | SQLite | Firebird | DB2 | Description |
|---|:---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|:---:|
| **Diagnostics** |  |  |  |  |  |  |  |  |  |  |  |
| Debug trace batch | Active | 335,78 μs | 343,24 μs | 388,00 μs | 365,57 μs | 329,00 μs | 337,30 μs | 385,44 μs | 288,38 μs | 333,04 μs | Overhead of DebugSqlBatch and multi-statement trace generation. |
| Debug trace JSON | Active | 52,32 μs | 64,00 μs | 54,90 μs | 56,14 μs | 57,70 μs | 55,40 μs | 79,02 μs | 86,00 μs | 60,05 μs | Overhead to emit structured JSON debug/trace payloads. |
| Debug trace select | Active | 254,12 μs | 260,32 μs | 288,94 μs | 256,48 μs | 295,98 μs | 246,14 μs | 292,48 μs | 231,60 μs | 202,08 μs | Overhead of DebugSql / query trace generation on SELECT. |
| Execution plan / LastExecutionPlan | Active | 240,90 μs | 261,84 μs | 217,36 μs | 282,20 μs | 246,94 μs | 265,18 μs | 281,75 μs | 234,42 μs | 222,44 μs | Mock-only backlog seed for the wiki matrix. |
| Execution plan DML | Active | 142,90 μs | 164,11 μs | 235,70 μs | 213,18 μs | 171,78 μs | 174,88 μs | 253,63 μs | 176,25 μs | 155,22 μs | Cost to generate LastExecutionPlan for INSERT/UPDATE/DELETE. |
| Execution plan join | Active | 365,24 μs | 359,08 μs | 429,86 μs | 364,76 μs | 381,68 μs | 348,50 μs | 424,26 μs | 326,36 μs | 317,00 μs | Cost to generate LastExecutionPlan for join-heavy queries. |
| Execution plan select | Active | 274,08 μs | 258,88 μs | 307,21 μs | 214,98 μs | 266,84 μs | 234,56 μs | 266,62 μs | 241,38 μs | 217,00 μs | Cost to generate LastExecutionPlan for SELECT. |
| Last execution plans history | Active | 306,30 μs | 322,76 μs | 351,10 μs | 322,02 μs | 283,73 μs | 298,80 μs | 385,00 μs | 299,30 μs | 289,82 μs | Cost of retaining and querying LastExecutionPlans history. |
| **Dialect** |  |  |  |  |  |  |  |  |  |  |  |
| Execute block SQLSTATE 23000 | Active | N/A | N/A | N/A | N/A | N/A | N/A | N/A | 842,76 μs | N/A | Firebird EXECUTE BLOCK benchmark that traps SQLSTATE 23000. |
| **Setup** |  |  |  |  |  |  |  |  |  |  |  |
| Connection reopen after close | Active | 63,42 μs | 65,95 μs | 63,70 μs | 62,54 μs | 73,80 μs | 55,12 μs | 78,30 μs | 75,90 μs | 48,20 μs | Close -> Open session reinitialization cost. |
| Fluent scenario compose | Active | 21,42 μs | 16,82 μs | 18,33 μs | 21,35 μs | 20,18 μs | 16,86 μs | 22,85 μs | 17,45 μs | 21,22 μs | Compose a complete fluent scenario with schema + seed + execution. |
| Fluent schema build | Active | 10,73 μs | 7,26 μs | 8,02 μs | 8,84 μs | 9,80 μs | 9,88 μs | 8,80 μs | 10,68 μs | 7,16 μs | Build schema through fluent API. |
| Fluent seed 100 | Active | 20,96 μs | 19,95 μs | 19,50 μs | 21,28 μs | 17,44 μs | 18,34 μs | 26,17 μs | 16,55 μs | 24,28 μs | Seed 100 rows via fluent API. |
| Fluent seed 1000 | Active | 41,30 μs | 44,10 μs | 50,53 μs | 46,70 μs | 50,53 μs | 45,03 μs | 55,82 μs | 48,70 μs | 46,35 μs | Seed 1000 rows via fluent API. |
| Reset all volatile data | Active | 89,13 μs | 85,50 μs | 77,50 μs | 81,86 μs | 93,15 μs | 82,40 μs | 94,20 μs | 93,11 μs | 152,78 μs | Benchmark ResetAllVolatileData across broader volatile state. |
| Reset volatile data | Active | 74,88 μs | 88,92 μs | 65,82 μs | 62,10 μs | 68,30 μs | 68,60 μs | 83,74 μs | 91,10 μs | 97,90 μs | Benchmark ResetVolatileData lifecycle operation. |
| Temp table create and use | Active | 788,30 μs | 793,84 μs | 739,28 μs | 778,34 μs | 946,68 μs | 611,78 μs | 786,52 μs | 974,34 μs | 1.057,38 μs | Create temp table, write rows and read them back in same session. |
| Temp table cross-connection isolation | Active | 636,53 μs | 729,35 μs | 543,50 μs | 541,56 μs | 629,52 μs | 578,32 μs | 697,49 μs | 603,17 μs | 856,27 μs | Isolation of temp table state across logical connections. |
| **Snapshot** |  |  |  |  |  |  |  |  |  |  |  |
| Schema snapshot apply | Active | 28,40 μs | 39,13 μs | 32,74 μs | 38,10 μs | 37,38 μs | 34,36 μs | 45,82 μs | 62,42 μs | 62,55 μs | Apply snapshot into DbMock/runtime state. |
| Schema snapshot compare | Active | 86,08 μs | 106,16 μs | 91,45 μs | 88,60 μs | 83,16 μs | 87,98 μs | 101,33 μs | 144,15 μs | 213,33 μs | Compare snapshots / fingerprint / drift detection cost. |
| Schema snapshot export | Active | 34,17 μs | 36,86 μs | 34,06 μs | 30,95 μs | 30,10 μs | 35,24 μs | 34,35 μs | 65,52 μs | 81,52 μs | Export schema snapshot from runtime state. |
| Schema snapshot load JSON | Active | 22,70 μs | 26,58 μs | 23,82 μs | 25,30 μs | 21,20 μs | 23,54 μs | 25,46 μs | 25,10 μs | 25,62 μs | Load schema snapshot from JSON. |
| Schema snapshot round-trip | Active | 61,98 μs | 58,10 μs | 67,40 μs | 69,16 μs | 63,00 μs | 65,66 μs | 78,03 μs | 132,68 μs | 182,38 μs | Export + serialize + load + apply round-trip cost. |
| Schema snapshot to JSON | Active | 27,65 μs | 25,58 μs | 28,08 μs | 27,62 μs | 27,98 μs | 26,80 μs | 33,60 μs | 32,34 μs | 67,71 μs | Serialize schema snapshot to JSON. |
| **Transactions** |  |  |  |  |  |  |  |  |  |  |  |
| Temp table rollback | Active | 529,80 μs | 548,85 μs | 437,18 μs | 406,05 μs | 625,73 μs | 392,09 μs | 649,55 μs | 557,06 μs | 474,18 μs | Rollback behavior with temp tables and volatile state. |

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
