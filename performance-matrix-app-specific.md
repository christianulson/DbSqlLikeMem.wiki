# Performance features - App Specific

> Gerado automaticamente a partir dos relatórios `*-report-github.md` do BenchmarkDotNet e do catálogo `benchmark-feature-map.app-specific.json`.
> Tabela única com uma coluna por banco/provider.
> Ambiente: profile=full; runId=full-20260530031957069; jobId=Full; os=Microsoft Windows 10.0.26200; framework=net8.0; runtime=.NET 8.0.27; timestampUtc=2026-05-30T03:19:57.1442771+00:00

| Feature | Status | MySQL | MariaDB | SQL Server | SQL Azure | Oracle | PostgreSQL / Npgsql | SQLite | Firebird | DB2 | Description |
|---|:---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|:---:|
| **Diagnostics** |  |  |  |  |  |  |  |  |  |  |  |
| Debug trace batch | Active | 664,88 μs | 706,20 μs | 1.380,40 μs | 1.192,82 μs | 672,90 μs | 630,64 μs | 534,77 μs | 577,66 μs | 322,42 μs | Overhead of DebugSqlBatch and multi-statement trace generation. |
| Debug trace JSON | Active | 62,18 μs | 59,56 μs | 64,15 μs | 133,18 μs | 58,98 μs | 65,12 μs | 55,68 μs | 53,22 μs | 32,28 μs | Overhead to emit structured JSON debug/trace payloads. |
| Debug trace select | Active | 493,88 μs | 586,78 μs | 880,13 μs | 643,38 μs | 548,48 μs | 454,52 μs | 345,93 μs | 344,38 μs | 188,58 μs | Overhead of DebugSql / query trace generation on SELECT. |
| Execution plan / LastExecutionPlan | Active | 663,42 μs | 541,22 μs | 421,32 μs | 451,45 μs | 514,17 μs | 500,08 μs | 461,68 μs | 395,58 μs | 259,92 μs | Mock-only backlog seed for the wiki matrix. |
| Execution plan DML | Active | 370,30 μs | 802,04 μs | 853,31 μs | 646,03 μs | 384,58 μs | 392,18 μs | 318,70 μs | 368,33 μs | 207,48 μs | Cost to generate LastExecutionPlan for INSERT/UPDATE/DELETE. |
| Execution plan join | Active | 831,18 μs | 955,22 μs | 1.001,80 μs | 810,55 μs | 796,00 μs | 839,10 μs | 805,34 μs | 538,67 μs | 421,43 μs | Cost to generate LastExecutionPlan for join-heavy queries. |
| Execution plan select | Active | 655,18 μs | 666,16 μs | 362,68 μs | 574,50 μs | 664,19 μs | 635,55 μs | 597,08 μs | 317,75 μs | 231,88 μs | Cost to generate LastExecutionPlan for SELECT. |
| Last execution plans history | Active | 626,85 μs | 676,02 μs | 734,86 μs | 906,10 μs | 650,86 μs | 667,88 μs | 594,32 μs | 386,03 μs | 232,18 μs | Cost of retaining and querying LastExecutionPlans history. |
| **Dialect** |  |  |  |  |  |  |  |  |  |  |  |
| Execute block SQLSTATE 23000 | Active | N/A | N/A | N/A | N/A | N/A | N/A | N/A | 1.079,40 μs | N/A | Firebird EXECUTE BLOCK benchmark that traps SQLSTATE 23000. |
| **Setup** |  |  |  |  |  |  |  |  |  |  |  |
| Connection reopen after close | Active | 66,57 μs | 71,18 μs | 64,48 μs | 71,70 μs | 76,74 μs | 67,06 μs | 91,60 μs | 62,20 μs | 37,42 μs | Close -> Open session reinitialization cost. |
| Fluent scenario compose | Active | 19,05 μs | 19,84 μs | 12,90 μs | 19,82 μs | 19,88 μs | 15,38 μs | 26,91 μs | 15,94 μs | 8,85 μs | Compose a complete fluent scenario with schema + seed + execution. |
| Fluent schema build | Active | 6,90 μs | 9,34 μs | 9,16 μs | 5,78 μs | 7,41 μs | 7,65 μs | 9,46 μs | 5,75 μs | 4,30 μs | Build schema through fluent API. |
| Fluent seed 100 | Active | 29,54 μs | 26,36 μs | 28,68 μs | 31,23 μs | 22,28 μs | 25,48 μs | 45,91 μs | 18,73 μs | 13,92 μs | Seed 100 rows via fluent API. |
| Fluent seed 1000 | Active | 113,45 μs | 135,94 μs | 105,90 μs | 118,98 μs | 98,88 μs | 72,95 μs | 143,45 μs | 113,85 μs | 42,70 μs | Seed 1000 rows via fluent API. |
| Reset all volatile data | Active | 93,23 μs | 106,78 μs | 90,55 μs | 101,00 μs | 117,22 μs | 86,30 μs | 94,10 μs | 102,17 μs | 105,66 μs | Benchmark ResetAllVolatileData across broader volatile state. |
| Reset volatile data | Active | 84,82 μs | 133,12 μs | 84,35 μs | 90,00 μs | 92,38 μs | 71,32 μs | 118,09 μs | 72,53 μs | 39,58 μs | Benchmark ResetVolatileData lifecycle operation. |
| Temp table create and use | Active | 2.293,55 μs | 2.216,55 μs | 2.063,50 μs | 2.448,50 μs | 2.326,78 μs | 1.938,80 μs | 1.915,63 μs | 1.611,75 μs | 1.080,08 μs | Create temp table, write rows and read them back in same session. |
| Temp table cross-connection isolation | Active | 1.748,15 μs | 2.439,94 μs | 1.402,00 μs | 1.245,15 μs | 1.322,48 μs | 1.233,58 μs | 1.615,28 μs | 1.026,43 μs | 702,80 μs | Isolation of temp table state across logical connections. |
| **Snapshot** |  |  |  |  |  |  |  |  |  |  |  |
| Schema snapshot apply | Active | 38,60 μs | 50,65 μs | 50,54 μs | 55,24 μs | 43,90 μs | 48,45 μs | 44,06 μs | 53,63 μs | 23,95 μs | Apply snapshot into DbMock/runtime state. |
| Schema snapshot compare | Active | 92,40 μs | 177,70 μs | 78,13 μs | 84,40 μs | 123,73 μs | 71,10 μs | 153,40 μs | 169,20 μs | 85,78 μs | Compare snapshots / fingerprint / drift detection cost. |
| Schema snapshot export | Active | 46,57 μs | 31,35 μs | 37,06 μs | 43,82 μs | 32,50 μs | 39,70 μs | 40,96 μs | 42,80 μs | 33,50 μs | Export schema snapshot from runtime state. |
| Schema snapshot load JSON | Active | 13,60 μs | 33,30 μs | 26,74 μs | 26,82 μs | 26,10 μs | 27,45 μs | 35,83 μs | 35,62 μs | 13,10 μs | Load schema snapshot from JSON. |
| Schema snapshot round-trip | Active | 164,61 μs | 60,90 μs | 108,03 μs | 161,70 μs | 123,40 μs | 162,80 μs | 133,93 μs | 173,20 μs | 122,74 μs | Export + serialize + load + apply round-trip cost. |
| Schema snapshot to JSON | Active | 35,60 μs | 48,98 μs | 43,90 μs | 45,60 μs | 21,33 μs | 36,53 μs | 41,90 μs | 35,90 μs | 18,12 μs | Serialize schema snapshot to JSON. |
| **Transactions** |  |  |  |  |  |  |  |  |  |  |  |
| Temp table rollback | Active | 1.311,23 μs | 1.301,58 μs | 1.189,97 μs | 978,62 μs | 1.463,40 μs | 1.005,93 μs | 877,25 μs | 1.191,18 μs | 692,28 μs | Rollback behavior with temp tables and volatile state. |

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
