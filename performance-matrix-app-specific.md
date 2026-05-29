# Performance features - App Specific

> Gerado automaticamente a partir dos relatórios `*-report-github.md` do BenchmarkDotNet e do catálogo `benchmark-feature-map.app-specific.json`.
> Tabela única com uma coluna por banco/provider.
> Ambiente: profile=full; runId=full-20260529015828031; jobId=Full; os=Microsoft Windows 10.0.26200; framework=net8.0; runtime=.NET 8.0.27; timestampUtc=2026-05-29T01:58:28.0881605+00:00

| Feature | Status | MySQL | MariaDB | SQL Server | SQL Azure | Oracle | PostgreSQL / Npgsql | SQLite | Firebird | DB2 | Description |
|---|:---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|:---:|
| **Diagnostics** |  |  |  |  |  |  |  |  |  |  |  |
| Debug trace batch | Active | 719,78 μs | 709,02 μs | 2.338,32 μs | 898,64 μs | 661,58 μs | 677,02 μs | 553,06 μs | 703,52 μs | 385,00 μs | Overhead of DebugSqlBatch and multi-statement trace generation. |
| Debug trace JSON | Active | 42,84 μs | 65,82 μs | 73,10 μs | 83,49 μs | 69,51 μs | 59,48 μs | 66,50 μs | 33,43 μs | 28,54 μs | Overhead to emit structured JSON debug/trace payloads. |
| Debug trace select | Active | 545,61 μs | 589,45 μs | 788,66 μs | 513,36 μs | 706,08 μs | 440,08 μs | 560,86 μs | 461,67 μs | 247,10 μs | Overhead of DebugSql / query trace generation on SELECT. |
| Execution plan / LastExecutionPlan | Active | 498,88 μs | 529,38 μs | 344,12 μs | 461,78 μs | 546,86 μs | 466,07 μs | 463,03 μs | 457,88 μs | 196,78 μs | Mock-only backlog seed for the wiki matrix. |
| Execution plan DML | Active | 328,78 μs | 387,15 μs | 359,65 μs | 526,16 μs | 267,88 μs | 446,30 μs | 439,55 μs | 313,75 μs | 135,78 μs | Cost to generate LastExecutionPlan for INSERT/UPDATE/DELETE. |
| Execution plan join | Active | 592,00 μs | 798,63 μs | 605,96 μs | 947,84 μs | 1.072,15 μs | 866,84 μs | 770,39 μs | 630,50 μs | 380,44 μs | Cost to generate LastExecutionPlan for join-heavy queries. |
| Execution plan select | Active | 580,52 μs | 552,54 μs | 228,14 μs | 675,60 μs | 485,60 μs | 521,08 μs | 460,45 μs | 524,20 μs | 218,75 μs | Cost to generate LastExecutionPlan for SELECT. |
| Last execution plans history | Active | 539,20 μs | 640,15 μs | 442,82 μs | 684,32 μs | 595,44 μs | 544,78 μs | 615,60 μs | 670,49 μs | 289,36 μs | Cost of retaining and querying LastExecutionPlans history. |
| **Setup** |  |  |  |  |  |  |  |  |  |  |  |
| Connection reopen after close | Active | 76,28 μs | 113,58 μs | 113,58 μs | 93,90 μs | 59,98 μs | 88,42 μs | 115,76 μs | 96,25 μs | 40,50 μs | Close -> Open session reinitialization cost. |
| Fluent scenario compose | Active | 24,05 μs | 10,90 μs | 16,30 μs | 6,10 μs | 15,39 μs | 24,49 μs | 18,98 μs | 14,20 μs | 9,95 μs | Compose a complete fluent scenario with schema + seed + execution. |
| Fluent schema build | Active | 6,70 μs | 8,52 μs | 8,90 μs | 8,63 μs | 9,06 μs | 7,53 μs | 12,42 μs | 6,73 μs | 3,28 μs | Build schema through fluent API. |
| Fluent seed 100 | Active | 32,03 μs | 36,40 μs | 23,63 μs | 34,04 μs | 35,06 μs | 24,10 μs | 35,10 μs | 23,73 μs | 11,00 μs | Seed 100 rows via fluent API. |
| Fluent seed 1000 | Active | 83,45 μs | 105,53 μs | 112,58 μs | 107,35 μs | 112,75 μs | 110,18 μs | 86,50 μs | 106,08 μs | 46,90 μs | Seed 1000 rows via fluent API. |
| Reset all volatile data | Active | 106,66 μs | 159,52 μs | 107,85 μs | 132,02 μs | 124,65 μs | 112,70 μs | 97,75 μs | 99,58 μs | 38,90 μs | Benchmark ResetAllVolatileData across broader volatile state. |
| Reset volatile data | Active | 111,54 μs | 110,82 μs | 138,80 μs | 140,40 μs | 84,73 μs | 105,08 μs | 161,78 μs | 107,43 μs | 43,04 μs | Benchmark ResetVolatileData lifecycle operation. |
| Temp table create and use | Active | 2.569,63 μs | 3.438,03 μs | 2.329,50 μs | 2.282,65 μs | 2.522,82 μs | 2.007,50 μs | 2.243,50 μs | 1.880,63 μs | 1.199,15 μs | Create temp table, write rows and read them back in same session. |
| Temp table cross-connection isolation | Active | 1.720,50 μs | 2.502,40 μs | 1.636,06 μs | 1.929,19 μs | 1.445,56 μs | 1.315,44 μs | 1.745,78 μs | 1.509,06 μs | 696,10 μs | Isolation of temp table state across logical connections. |
| **Snapshot** |  |  |  |  |  |  |  |  |  |  |  |
| Schema snapshot apply | Active | 37,78 μs | 51,86 μs | 42,20 μs | 46,95 μs | 40,95 μs | 43,70 μs | 49,83 μs | 55,91 μs | 34,85 μs | Apply snapshot into DbMock/runtime state. |
| Schema snapshot compare | Active | 59,08 μs | 99,33 μs | 159,13 μs | 214,76 μs | 127,91 μs | 168,89 μs | 111,41 μs | 220,64 μs | 55,23 μs | Compare snapshots / fingerprint / drift detection cost. |
| Schema snapshot export | Active | 47,00 μs | 46,54 μs | 39,26 μs | 34,12 μs | 29,48 μs | 47,68 μs | 39,95 μs | 46,40 μs | 30,13 μs | Export schema snapshot from runtime state. |
| Schema snapshot load JSON | Active | 25,08 μs | 33,24 μs | 25,95 μs | 26,76 μs | 26,12 μs | 26,98 μs | 23,87 μs | 32,05 μs | 14,18 μs | Load schema snapshot from JSON. |
| Schema snapshot round-trip | Active | 86,55 μs | 161,70 μs | 129,58 μs | 141,18 μs | 76,13 μs | 122,05 μs | 111,30 μs | 222,25 μs | 118,36 μs | Export + serialize + load + apply round-trip cost. |
| Schema snapshot to JSON | Active | 36,66 μs | 44,18 μs | 40,05 μs | 54,08 μs | 54,80 μs | 56,34 μs | 33,74 μs | 39,85 μs | 21,66 μs | Serialize schema snapshot to JSON. |
| **Transactions** |  |  |  |  |  |  |  |  |  |  |  |
| Temp table rollback | Active | 1.314,44 μs | 1.455,65 μs | 1.084,93 μs | 1.175,97 μs | 1.402,70 μs | 1.087,12 μs | 1.360,10 μs | 1.183,87 μs | 659,66 μs | Rollback behavior with temp tables and volatile state. |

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
