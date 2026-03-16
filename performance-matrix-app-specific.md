# Performance features - App Specific

> Gerado automaticamente a partir dos relatórios `*-report-github.md` do BenchmarkDotNet e do catálogo `benchmark-feature-map.app-specific.json`.
> Tabela única com uma coluna por banco/provider.

| Feature | MySQL | SQL Server | SQL Azure | Oracle | PostgreSQL / Npgsql | SQLite | DB2 | Description |
|---|---:|---:|---:|---:|---:|---:|---:|:---:|
| **Diagnostics** |  |  |  |  |  |  |
| Debug trace batch | 48.2081 μs | 68.4988 μs | 69.2209 μs | 46.1655 μs | 31.3068 μs | 82.6115 μs | 28.3576 μs | Overhead of DebugSqlBatch and multi-statement trace generation. |
| Debug trace JSON | 0.3789 μs | 0.6177 μs | 0.4045 μs | 0.4535 μs | 0.2656 μs | 0.6700 μs | 0.2667 μs | Overhead to emit structured JSON debug/trace payloads. |
| Debug trace select | 67.2225 μs | 126.4253 μs | 123.4376 μs | 55.3898 μs | 33.8869 μs | 72.8320 μs | 34.0469 μs | Overhead of DebugSql / query trace generation on SELECT. |
| Execution plan / LastExecutionPlan | 49.4401 μs | 123.4397 μs | 124.7713 μs | 52.4511 μs | 34.5992 μs | 80.3577 μs | 33.2014 μs | Mock-only backlog seed for the wiki matrix. |
| Execution plan DML | 23.0319 μs | 47.4482 μs | 44.6082 μs | 31.6797 μs | 20.1704 μs | 44.2562 μs | 19.4943 μs | Cost to generate LastExecutionPlan for INSERT/UPDATE/DELETE. |
| Execution plan join | 118.5001 μs | 227.5368 μs | 216.5985 μs | 107.2861 μs | 70.1671 μs | 164.4961 μs | 71.4698 μs | Cost to generate LastExecutionPlan for join-heavy queries. |
| Execution plan select | 46.8215 μs | 145.3278 μs | 119.9663 μs | 54.1169 μs | 34.6220 μs | 81.4737 μs | 33.4474 μs | Cost to generate LastExecutionPlan for SELECT. |
| Last execution plans history | 58.7726 μs | 223.5746 μs | 195.4258 μs | 109.7095 μs | 51.1540 μs | 110.4417 μs | 47.8667 μs | Cost of retaining and querying LastExecutionPlans history. |
| **Setup** |  |  |  |  |  |  |
| Connection reopen after close | 2.8997 μs | 3.8816 μs | 4.8474 μs | 4.9894 μs | 2.2208 μs | 4.1873 μs | 2.2439 μs | Close -> Open session reinitialization cost. |
| Fluent scenario compose | 1.0115 μs | 1.3687 μs | 1.3625 μs | 1.6585 μs | 0.7471 μs | 1.2529 μs | 0.6269 μs | Compose a complete fluent scenario with schema + seed + execution. |
| Fluent schema build | 0.0482 μs | 0.0582 μs | 0.0698 μs | 0.0510 μs | 0.0243 μs | 0.0532 μs | 0.0256 μs | Build schema through fluent API. |
| Fluent seed 100 | 5.3639 μs | 4.6910 μs | 4.1214 μs | 6.0781 μs | 3.4485 μs | 6.0490 μs | 2.5680 μs | Seed 100 rows via fluent API. |
| Fluent seed 1000 | 36.8815 μs | 55.2285 μs | 60.2049 μs | 48.0865 μs | 44.3942 μs | 52.9639 μs | 25.6833 μs | Seed 1000 rows via fluent API. |
| Reset all volatile data | 4.6706 μs | 5.6749 μs | 4.7823 μs | 5.2040 μs | 2.0802 μs | 5.8226 μs | 2.4340 μs | Benchmark ResetAllVolatileData across broader volatile state. |
| Reset volatile data | 5.2911 μs | 5.4615 μs | 5.8076 μs | 4.6544 μs | 2.0903 μs | 4.3070 μs | 2.2834 μs | Benchmark ResetVolatileData lifecycle operation. |
| Temp table create and use | 57.9677 μs | 133.7694 μs | 177.5179 μs | 77.7126 μs | 38.7889 μs | 81.9124 μs | 38.9803 μs | Create temp table, write rows and read them back in same session. |
| Temp table cross-connection isolation | 65.3508 μs | 141.5967 μs | 109.8306 μs | 85.7097 μs | 41.5156 μs | 98.5504 μs | 42.4694 μs | Isolation of temp table state across logical connections. |
| **Snapshot** |  |  |  |  |  |  |
| Schema snapshot apply | 11.5913 μs | 7.6686 μs | 10.0200 μs | 8.1707 μs | 4.5020 μs | 10.0499 μs | 3.9513 μs | Apply snapshot into DbMock/runtime state. |
| Schema snapshot compare | 6.3754 μs | 10.2033 μs | 8.0362 μs | 8.9796 μs | 5.6677 μs | 11.5762 μs | 4.1548 μs | Compare snapshots / fingerprint / drift detection cost. |
| Schema snapshot export | 4.3484 μs | 6.9523 μs | 5.8080 μs | 5.3239 μs | 3.1490 μs | 5.9731 μs | 2.5126 μs | Export schema snapshot from runtime state. |
| Schema snapshot load JSON | 0.2509 μs | 1.1838 μs | 1.2391 μs | 1.0827 μs | 0.5485 μs | 0.9270 μs | 0.1494 μs | Load schema snapshot from JSON. |
| Schema snapshot round-trip | 8.5064 μs | 9.7620 μs | 17.6541 μs | 7.8366 μs | 5.3606 μs | 10.1496 μs | 3.7456 μs | Export + serialize + load + apply round-trip cost. |
| Schema snapshot to JSON | 6.3205 μs | 8.1615 μs | 7.8983 μs | 7.7221 μs | 4.0886 μs | 7.2877 μs | 3.3317 μs | Serialize schema snapshot to JSON. |
| **Transactions** |  |  |  |  |  |  |
| Temp table rollback | 69.6844 μs | 548.1249 μs | 501.0085 μs | 73.2189 μs | 46.7625 μs | 68.2668 μs | 32.2015 μs | Rollback behavior with temp tables and volatile state. |

## Source files

- MySQL: ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.MySql_DbSqlLikeMem_Benchmarks-report.html
- SQL Server: ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.SqlServer_DbSqlLikeMem_Benchmarks-report.html
- SQL Azure: ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.SqlAzure_DbSqlLikeMem_Benchmarks-report.html
- Oracle: ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Oracle_DbSqlLikeMem_Benchmarks-report.html
- PostgreSQL / Npgsql: ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Npgsql_DbSqlLikeMem_Benchmarks-report.html
- SQLite: ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Sqlite_DbSqlLikeMem_Benchmarks-report.html
- DB2: ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Db2_DbSqlLikeMem_Benchmarks-report.html
