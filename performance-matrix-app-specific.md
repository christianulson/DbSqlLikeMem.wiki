# Performance features - App Specific

> Gerado automaticamente a partir dos relatórios `*-report-github.md` do BenchmarkDotNet e do catálogo `benchmark-feature-map.app-specific.json`.
> Tabela única com uma coluna por banco/provider.

| Feature | MySQL | MariaDB | SQL Server | SQL Azure | Oracle | PostgreSQL / Npgsql | SQLite | Firebird | DB2 | Description |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|:---:|
| **Diagnostics** |  |  |  |  |  |  |
| Debug trace batch | 366,20 μs | 290,37 μs | 405,57 μs | 352,60 μs | 241,53 μs | 373,97 μs | 308,58 μs | 292,47 μs | 340,53 μs | Overhead of DebugSqlBatch and multi-statement trace generation. |
| Debug trace JSON | 71,10 μs | 74,32 μs | 86,97 μs | 58,68 μs | 67,48 μs | 70,23 μs | 64,00 μs | 68,25 μs | 43,43 μs | Overhead to emit structured JSON debug/trace payloads. |
| Debug trace select | 279,13 μs | 389,40 μs | 351,75 μs | 348,20 μs | 379,60 μs | 358,80 μs | 218,33 μs | 252,98 μs | 366,50 μs | Overhead of DebugSql / query trace generation on SELECT. |
| Execution plan / LastExecutionPlan | 259,17 μs | 343,25 μs | 446,67 μs | 408,15 μs | 262,77 μs | 291,68 μs | 353,00 μs | 390,23 μs | 354,95 μs | Mock-only backlog seed for the wiki matrix. |
| Execution plan DML | 123,22 μs | 276,40 μs | 199,08 μs | 166,25 μs | 126,20 μs | 141,50 μs | 158,43 μs | 221,30 μs | 185,67 μs | Cost to generate LastExecutionPlan for INSERT/UPDATE/DELETE. |
| Execution plan join | 511,07 μs | 557,10 μs | 417,23 μs | 463,47 μs | 520,23 μs | 421,40 μs | 451,92 μs | 352,03 μs | 337,78 μs | Cost to generate LastExecutionPlan for join-heavy queries. |
| Execution plan select | 238,80 μs | 400,50 μs | 466,77 μs | 409,43 μs | 383,08 μs | 212,87 μs | 267,03 μs | 231,02 μs | 268,00 μs | Cost to generate LastExecutionPlan for SELECT. |
| Last execution plans history | 261,52 μs | 393,77 μs | 419,77 μs | 402,87 μs | 369,87 μs | 397,30 μs | 388,20 μs | 396,53 μs | 451,92 μs | Cost of retaining and querying LastExecutionPlans history. |
| **Setup** |  |  |  |  |  |  |
| Connection reopen after close | 100,58 μs | 157,40 μs | 86,92 μs | 75,08 μs | 70,83 μs | 60,27 μs | 66,43 μs | 53,98 μs | 60,67 μs | Close -> Open session reinitialization cost. |
| Fluent scenario compose | 10,77 μs | 20,95 μs | 20,33 μs | 25,80 μs | 21,67 μs | 21,13 μs | 20,55 μs | 17,43 μs | 14,57 μs | Compose a complete fluent scenario with schema + seed + execution. |
| Fluent schema build | 3,87 μs | 6,02 μs | 8,03 μs | 12,18 μs | 7,50 μs | 5,90 μs | 12,60 μs | 8,08 μs | 5,10 μs | Build schema through fluent API. |
| Fluent seed 100 | 32,23 μs | 15,53 μs | 20,70 μs | 32,25 μs | 15,20 μs | 15,73 μs | 17,38 μs | 15,20 μs | 17,97 μs | Seed 100 rows via fluent API. |
| Fluent seed 1000 | 54,18 μs | 64,32 μs | 58,63 μs | 49,73 μs | 55,03 μs | 72,57 μs | 55,58 μs | 46,40 μs | 54,87 μs | Seed 1000 rows via fluent API. |
| Reset all volatile data | 171,43 μs | 96,92 μs | 113,33 μs | 138,80 μs | 156,53 μs | 137,07 μs | 111,40 μs | 93,07 μs | 148,03 μs | Benchmark ResetAllVolatileData across broader volatile state. |
| Reset volatile data | 91,40 μs | 85,73 μs | 144,82 μs | 86,30 μs | 133,23 μs | 110,10 μs | 114,27 μs | 107,33 μs | 123,42 μs | Benchmark ResetVolatileData lifecycle operation. |
| Temp table create and use | 940,42 μs | 893,83 μs | 977,30 μs | 1.075,00 μs | 1.150,77 μs | 1.165,93 μs | 1.079,57 μs | 833,60 μs | 1.140,78 μs | Create temp table, write rows and read them back in same session. |
| Temp table cross-connection isolation | 814,80 μs | 912,22 μs | 642,27 μs | 583,53 μs | 578,63 μs | 860,37 μs | 684,23 μs | 687,18 μs | 662,70 μs | Isolation of temp table state across logical connections. |
| **Snapshot** |  |  |  |  |  |  |
| Schema snapshot apply | 34,53 μs | 51,23 μs | 80,80 μs | 51,23 μs | 43,58 μs | 41,28 μs | 87,08 μs | 90,43 μs | 66,50 μs | Apply snapshot into DbMock/runtime state. |
| Schema snapshot compare | 153,70 μs | 194,50 μs | 199,30 μs | 179,03 μs | 160,62 μs | 246,87 μs | 214,08 μs | 161,20 μs | 296,90 μs | Compare snapshots / fingerprint / drift detection cost. |
| Schema snapshot export | 72,82 μs | 36,70 μs | 61,75 μs | 32,50 μs | 39,80 μs | 38,18 μs | 78,12 μs | 89,17 μs | 48,50 μs | Export schema snapshot from runtime state. |
| Schema snapshot load JSON | 28,03 μs | 57,40 μs | 34,43 μs | 55,47 μs | 48,23 μs | 42,78 μs | 51,30 μs | 20,23 μs | 40,73 μs | Load schema snapshot from JSON. |
| Schema snapshot round-trip | 200,12 μs | 139,60 μs | 136,03 μs | 172,88 μs | 177,77 μs | 103,78 μs | 129,88 μs | 167,18 μs | 208,90 μs | Export + serialize + load + apply round-trip cost. |
| Schema snapshot to JSON | 59,68 μs | 78,13 μs | 65,88 μs | 62,48 μs | 57,22 μs | 40,15 μs | 62,78 μs | 37,92 μs | 48,27 μs | Serialize schema snapshot to JSON. |
| **Transactions** |  |  |  |  |  |  |
| Temp table rollback | 518,00 μs | 470,22 μs | 462,30 μs | 393,12 μs | 533,02 μs | 396,77 μs | 865,00 μs | 704,58 μs | 935,20 μs | Rollback behavior with temp tables and volatile state. |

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
