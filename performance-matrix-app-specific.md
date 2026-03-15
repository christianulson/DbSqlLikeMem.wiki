# Performance features - App Specific

> Gerado automaticamente a partir dos relatórios `*-report-github.md` do BenchmarkDotNet e do catálogo `benchmark-feature-map.app-specific.json`.
> Tabela única com uma coluna por banco/provider.

| Feature | MySQL | SQL Server | SQL Azure | Oracle | PostgreSQL / Npgsql | SQLite | DB2 | Description |
|---|---:|---:|---:|---:|---:|---:|---:|:---:|
| **Diagnostics** |  |  |  |  |  |  |
| Debug trace batch | 33.6232 μs | 29.9658 μs | 56.9101 μs | 50.4319 μs | 46.2224 μs | 31.0007 μs | 30.2116 μs | Overhead of DebugSqlBatch and multi-statement trace generation. |
| Debug trace JSON | 0.2983 μs | 0.2663 μs | 0.3762 μs | 0.4056 μs | 0.5993 μs | 0.2629 μs | 0.2644 μs | Overhead to emit structured JSON debug/trace payloads. |
| Debug trace select | 34.7347 μs | 52.9274 μs | 112.0327 μs | 62.5471 μs | 64.8235 μs | 33.9485 μs | 32.8359 μs | Overhead of DebugSql / query trace generation on SELECT. |
| Execution plan / LastExecutionPlan | 32.4346 μs | 48.2686 μs | 81.5490 μs | 57.8031 μs | 54.4507 μs | 36.8052 μs | 35.4949 μs | Mock-only backlog seed for the wiki matrix. |
| Execution plan DML | 19.4241 μs | 21.8798 μs | 32.2150 μs | 28.8752 μs | 49.6088 μs | 19.7451 μs | 18.7935 μs | Cost to generate LastExecutionPlan for INSERT/UPDATE/DELETE. |
| Execution plan join | 63.2342 μs | 84.1751 μs | 155.0746 μs | 143.5686 μs | 90.1004 μs | 68.7654 μs | 62.6893 μs | Cost to generate LastExecutionPlan for join-heavy queries. |
| Execution plan select | 34.4633 μs | 49.6469 μs | 80.9661 μs | 68.0730 μs | 75.6417 μs | 35.3246 μs | 32.8542 μs | Cost to generate LastExecutionPlan for SELECT. |
| Last execution plans history | 46.5051 μs | 81.8404 μs | 125.6629 μs | 81.5077 μs | 82.9535 μs | 46.0780 μs | 44.4222 μs | Cost of retaining and querying LastExecutionPlans history. |
| **Setup** |  |  |  |  |  |  |
| Connection reopen after close | 2.0075 μs | 2.0071 μs | 4.5087 μs | 4.9874 μs | 4.5336 μs | 1.9397 μs | 2.0319 μs | Close -> Open session reinitialization cost. |
| Fluent scenario compose | 0.5696 μs | 0.5811 μs | 1.3257 μs | 1.9653 μs | 1.1763 μs | 0.6026 μs | 0.5963 μs | Compose a complete fluent scenario with schema + seed + execution. |
| Fluent schema build | 0.0231 μs | 0.0245 μs | 0.0317 μs | 0.0304 μs | 0.0512 μs | 0.0258 μs | 0.0224 μs | Build schema through fluent API. |
| Fluent seed 100 | 2.4364 μs | 2.4863 μs | 5.4520 μs | 5.1321 μs | 3.6335 μs | 2.8538 μs | 2.5011 μs | Seed 100 rows via fluent API. |
| Fluent seed 1000 | 24.3805 μs | 25.5604 μs | 39.6641 μs | 42.9274 μs | 58.9905 μs | 25.7060 μs | 25.8174 μs | Seed 1000 rows via fluent API. |
| Reset all volatile data | 2.0189 μs | 1.9917 μs | 4.3519 μs | 4.4243 μs | 4.1689 μs | 2.0891 μs | 2.1540 μs | Benchmark ResetAllVolatileData across broader volatile state. |
| Reset volatile data | 2.0162 μs | 2.0820 μs | 4.7291 μs | 4.7436 μs | 3.8892 μs | 2.0412 μs | 2.0905 μs | Benchmark ResetVolatileData lifecycle operation. |
| Temp table create and use | 35.0164 μs | 49.3578 μs | 80.5487 μs | 71.4090 μs | 57.5951 μs | 33.4381 μs | 34.8247 μs | Create temp table, write rows and read them back in same session. |
| Temp table cross-connection isolation | 34.4642 μs | 52.7445 μs | 125.8875 μs | 61.7638 μs | 89.1148 μs | 37.6950 μs | 34.3303 μs | Isolation of temp table state across logical connections. |
| **Snapshot** |  |  |  |  |  |  |
| Schema snapshot apply | 3.3803 μs | 3.9080 μs | 11.4479 μs | 7.1117 μs | 9.8832 μs | 3.5638 μs | 3.4027 μs | Apply snapshot into DbMock/runtime state. |
| Schema snapshot compare | 4.0183 μs | 4.0372 μs | 9.1097 μs | 9.0099 μs | 7.2660 μs | 3.9973 μs | 3.9728 μs | Compare snapshots / fingerprint / drift detection cost. |
| Schema snapshot export | 2.4110 μs | 2.5191 μs | 4.3557 μs | 3.5558 μs | 3.7806 μs | 2.4040 μs | 2.4401 μs | Export schema snapshot from runtime state. |
| Schema snapshot load JSON | 0.1498 μs | 0.6164 μs | 1.0476 μs | 1.0179 μs | 1.0667 μs | 0.6118 μs | 0.1385 μs | Load schema snapshot from JSON. |
| Schema snapshot round-trip | 3.8705 μs | 3.9275 μs | 5.4924 μs | 8.7162 μs | 6.3683 μs | 4.2458 μs | 4.0496 μs | Export + serialize + load + apply round-trip cost. |
| Schema snapshot to JSON | 3.1330 μs | 3.1497 μs | 5.6456 μs | 7.4481 μs | 6.7988 μs | 3.1170 μs | 3.1197 μs | Serialize schema snapshot to JSON. |
| **Transactions** |  |  |  |  |  |  |
| Temp table rollback | 29.8882 μs | 164.3332 μs | 464.5071 μs | 53.3632 μs | 51.3538 μs | 31.9705 μs | 29.0324 μs | Rollback behavior with temp tables and volatile state. |

## Source files

- MySQL: ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.MySql_DbSqlLikeMem_Benchmarks-report.html
- SQL Server: ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.SqlServer_DbSqlLikeMem_Benchmarks-report.html
- SQL Azure: ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.SqlAzure_DbSqlLikeMem_Benchmarks-report.html
- Oracle: ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Oracle_DbSqlLikeMem_Benchmarks-report.html
- PostgreSQL / Npgsql: ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Npgsql_DbSqlLikeMem_Benchmarks-report.html
- SQLite: ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Sqlite_DbSqlLikeMem_Benchmarks-report.html
- DB2: ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Db2_DbSqlLikeMem_Benchmarks-report.html
