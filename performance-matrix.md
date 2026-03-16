# Performance matrix

> Gerado automaticamente a partir dos relatórios `*-report-github.md` do BenchmarkDotNet e do catálogo `benchmark-feature-map.json`.
> Percentual: valor positivo = app mais rápida; valor negativo = banco mais rápido.

## MySQL

| Feature | DbSqlLikeMem | Testcontainers | Diff | Percent | Result | Description |
|---|---:|---:|---:|---:|:---:|:---:|
| **AdvancedQuery** |  |  |  |  |  |  |
| Cross apply projection | pending | pending | - | - | - | Complex query benchmark using CROSS APPLY or LATERAL semantics. |
| CTE simple | N/A | N/A | - | - | - | Backlog benchmark for common table expressions. |
| Distinct projection | pending | pending | - | - | - | Complex comparison benchmark for DISTINCT projection and deduplication. |
| Group by HAVING | pending | pending | - | - | - | Complex comparison benchmark for grouped aggregates with HAVING. |
| Merge basic | N/A | N/A | - | - | - | Backlog benchmark for MERGE-based upsert flows. |
| Multi-join aggregate | pending | pending | - | - | - | Complex comparison benchmark for multi-join aggregate workloads. |
| Outer apply projection | pending | pending | - | - | - | Complex query benchmark using OUTER APPLY or LEFT LATERAL semantics. |
| Parse auto-dialect TOP/LIMIT/FETCH | 0,21 μs | N/A | - | - | - | Parser benchmark for automatic pagination dialect adaptation. |
| Parse complex join | 0,43 μs | N/A | - | - | - | Parser-focused benchmark for larger join trees and predicates. |
| Parse insert returning | 0,24 μs | N/A | - | - | - | Parser benchmark for INSERT ... RETURNING flows. |
| Parse on conflict do update | 0,34 μs | N/A | - | - | - | Parser benchmark for PostgreSQL/SQLite style UPSERT syntax handling. |
| Parse simple select | 0,12 μs | N/A | - | - | - | Parser-focused benchmark to isolate simple SELECT parsing cost. |
| Partition pruning select | N/A | N/A | - | - | - | Backlog benchmark for partition-pruned read paths. |
| Pivot count | N/A | N/A | - | - | - | Backlog benchmark for PIVOT/UNPIVOT style transformation. |
| Returning insert | N/A | N/A | - | - | - | INSERT ... RETURNING / OUTPUT benchmark. |
| Returning update | N/A | N/A | - | - | - | UPDATE ... RETURNING / OUTPUT benchmark. |
| Select correlated count | pending | pending | - | - | - | Complex comparison benchmark for correlated subquery aggregation. |
| Select EXISTS predicate | pending | pending | - | - | - | Complex comparison benchmark for EXISTS subqueries over users/orders datasets. |
| Select IN subquery | pending | pending | - | - | - | Complex query benchmark using an IN sub-select predicate. |
| Select scalar subquery | pending | pending | - | - | - | Complex query benchmark using a scalar sub-select. |
| UNION ALL projection | pending | pending | - | - | - | Complex comparison benchmark for UNION ALL projections. |
| Window LAG | N/A | N/A | - | - | - | Backlog benchmark for LAG/analytic window processing. |
| Window ROW_NUMBER | N/A | N/A | - | - | - | Backlog benchmark for ROW_NUMBER window function. |
| **Batch** |  |  |  |  |  |  |
| Batch insert 10 | 103,07 μs | 383.479,80 μs | 383.376,73 μs | 99,97% | :white_check_mark: | Multi-statement / runner-oriented batch insert scenario. |
| Batch insert 100 | 772,41 μs | 363.325,17 μs | 362.552,75 μs | 99,79% | :white_check_mark: | Multi-statement / runner-oriented batch insert 100 scenario. |
| Batch mixed read/write | 79,81 μs | 454.421,57 μs | 454.341,76 μs | 99,98% | :white_check_mark: | Mixed DML and query batch flow closer to real application scripts. |
| Batch non-query | 99,56 μs | 394.907,31 μs | 394.807,75 μs | 99,97% | :white_check_mark: | Benchmark for pure non-query batch execution. |
| Batch reader multi-result | 66,04 μs | 469.919,82 μs | 469.853,78 μs | 99,99% | :white_check_mark: | ExecuteReader and multi-result batch flow. |
| Batch scalar | 66,66 μs | 457.954,37 μs | 457.887,71 μs | 99,99% | :white_check_mark: | Multi-statement scalar pipeline benchmark. |
| Batch transaction control | 30,47 μs | 406.829,37 μs | 406.798,90 μs | 99,99% | :white_check_mark: | Batch flow with BEGIN/COMMIT/ROLLBACK or equivalent transaction control. |
| Insert batch 10 | 141,41 μs | 827.804,00 μs | 827.662,59 μs | 99,98% | :white_check_mark: | New benchmark for smaller batch size to complement InsertBatch100. |
| Insert batch 100 | 1.263,56 μs | 3.999.124,07 μs | 3.997.860,50 μs | 99,97% | :white_check_mark: | Measures the insertion of one hundred rows in a sequential batch workload. |
| Insert batch 100 parallel | 2.295,79 μs | 464.493,63 μs | 462.197,84 μs | 99,51% | :white_check_mark: | Priority benchmark to measure concurrent batch insert throughput. |
| Parse multi-statement batch | 0,43 μs | N/A | - | - | - | Parser benchmark for multi-statement scripts and batch splitting. |
| Row count in batch | 50,68 μs | 422.968,47 μs | 422.917,78 μs | 99,99% | :white_check_mark: | Rowcount tracking across batch statements. |
| **Core** |  |  |  |  |  |  |
| Connection open | 2,19 μs | 9.996,45 μs | 9.994,26 μs | 99,98% | :white_check_mark: | Measures the overhead to create and open a fresh provider connection. |
| Delete by PK | 112,14 μs | 365.208,20 μs | 365.096,06 μs | 99,97% | :white_check_mark: | Measures deleting one row identified by primary key. |
| Insert single row | 39,51 μs | 312.780,42 μs | 312.740,91 μs | 99,99% | :white_check_mark: | Measures a single-row insert path end-to-end. |
| Row count after insert | 17,91 μs | 402.117,78 μs | 402.099,87 μs | 100% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-insert tracking. |
| Row count after select | 41,66 μs | 375.664,70 μs | 375.623,04 μs | 99,99% | :white_check_mark: | FOUND_ROWS()/rowcount-style post-select tracking. |
| Row count after update | 44,20 μs | 392.328,00 μs | 392.283,80 μs | 99,99% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-update tracking. |
| Select by PK | 35,09 μs | 286.626,67 μs | 286.591,58 μs | 99,99% | :white_check_mark: | Measures point lookup by primary key. |
| Select join | 91,20 μs | 812.098,43 μs | 812.007,23 μs | 99,99% | :white_check_mark: | Measures a representative joined read query across benchmark tables. |
| Sequence next value | N/A | N/A | - | - | - | Measures obtaining the next value from a database sequence or equivalent. |
| Update by PK | 61,59 μs | 436.624,17 μs | 436.562,57 μs | 99,99% | :white_check_mark: | Measures updating one row identified by primary key. |
| Upsert | 72,95 μs | 404.670,78 μs | 404.597,83 μs | 99,98% | :white_check_mark: | Measures the provider-specific upsert path. |
| **Dialect** |  |  |  |  |  |  |
| Parse string aggregate within group | 0,29 μs | N/A | - | - | - | Parser benchmark for ordered-set aggregate syntax. |
| String aggregate | 108,62 μs | 399.042,03 μs | 398.933,41 μs | 99,97% | :white_check_mark: | Measures provider string aggregation with default ordering/shape. |
| String aggregate custom separator | 74,59 μs | 458.927,30 μs | 458.852,71 μs | 99,98% | :white_check_mark: | Aggregate concatenation with custom separator benchmark. |
| String aggregate distinct | 134,97 μs | 503.791,02 μs | 503.656,04 μs | 99,97% | :white_check_mark: | DISTINCT aggregate concatenation benchmark. |
| String aggregate large group | 1.140,02 μs | 1.827.927,63 μs | 1.826.787,62 μs | 99,94% | :white_check_mark: | Large-group concatenation benchmark to stress aggregation engine. |
| String aggregate ordered | 100,24 μs | 319.176,73 μs | 319.076,49 μs | 99,97% | :white_check_mark: | Ordered STRING_AGG / GROUP_CONCAT / LISTAGG benchmark. |
| **Json** |  |  |  |  |  |  |
| JSON insert cast | 52,36 μs | 19.241,63 μs | 19.189,26 μs | 99,73% | :white_check_mark: | JSON insert/extract flow including type coercion and cast overhead. |
| JSON path read | 60,25 μs | 21.081,58 μs | 21.021,33 μs | 99,71% | :white_check_mark: | Path-oriented JSON extraction with nested traversal. |
| JSON scalar read | 47,16 μs | 15.415,75 μs | 15.368,59 μs | 99,69% | :white_check_mark: | JSON_VALUE / JSON_EXTRACT / operator-based scalar access. |
| Parse JSON extract | 0,24 μs | N/A | - | - | - | Parser benchmark for JSON path extraction expressions. |
| **Setup** |  |  |  |  |  |  |
| Create schema | 13,65 μs | 687.786,13 μs | 687.772,49 μs | 100% | :white_check_mark: | Measures the cost to create the base benchmark schema and required objects. |
| **Temporal** |  |  |  |  |  |  |
| Date scalar | 22,62 μs | 21.621,25 μs | 21.598,64 μs | 99,9% | :white_check_mark: | Measures a representative scalar date/time expression. |
| Temporal current timestamp | 28,53 μs | 13.848,72 μs | 13.820,19 μs | 99,79% | :white_check_mark: | CURRENT_TIMESTAMP / NOW / GETDATE / SYSTIMESTAMP benchmark. |
| Temporal DATEADD | 35,35 μs | 16.826,96 μs | 16.791,61 μs | 99,79% | :white_check_mark: | DATEADD / DATE_ADD / TIMESTAMPADD cross-dialect benchmark. |
| Temporal NOW in ORDER BY | 109,16 μs | 496.342,35 μs | 496.233,19 μs | 99,98% | :white_check_mark: | Sort/order benchmark involving current time expressions. |
| Temporal NOW in WHERE | 174,59 μs | 320.856,05 μs | 320.681,46 μs | 99,95% | :white_check_mark: | Predicate evaluation with current time function. |
| **Transactions** |  |  |  |  |  |  |
| Nested savepoint flow | 166,10 μs | 493.384,78 μs | 493.218,68 μs | 99,97% | :white_check_mark: | Benchmark for nested savepoint orchestration in realistic transactional flows. |
| Release savepoint | 7,68 μs | 20.356,62 μs | 20.348,93 μs | 99,96% | :white_check_mark: | Benchmark for RELEASE SAVEPOINT handling. |
| Rollback to savepoint | 83,52 μs | 441.053,45 μs | 440.969,93 μs | 99,98% | :white_check_mark: | Benchmark for rollback-to-savepoint and snapshot restoration. |
| Savepoint create | 7,45 μs | 12.415,22 μs | 12.407,77 μs | 99,94% | :white_check_mark: | Benchmark for SAVEPOINT creation cost and transaction state tracking. |
| Transaction commit | 89,41 μs | 248.183,97 μs | 248.094,56 μs | 99,96% | :white_check_mark: | Measures transaction commit overhead for a small write workload. |
| Transaction rollback | 73,72 μs | 397.387,43 μs | 397.313,72 μs | 99,98% | :white_check_mark: | Measures transaction rollback overhead for a small write workload. |

Source files:
- ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.MySql_DbSqlLikeMem_Benchmarks-report.html
- ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.MySql_Testcontainers_Benchmarks-report.html

## SQL Server

| Feature | DbSqlLikeMem | Testcontainers | Diff | Percent | Result | Description |
|---|---:|---:|---:|---:|:---:|:---:|
| **AdvancedQuery** |  |  |  |  |  |  |
| Cross apply projection | pending | pending | - | - | - | Complex query benchmark using CROSS APPLY or LATERAL semantics. |
| CTE simple | 230,35 μs | 154.786,72 μs | 154.556,37 μs | 99,85% | :white_check_mark: | Backlog benchmark for common table expressions. |
| Distinct projection | pending | pending | - | - | - | Complex comparison benchmark for DISTINCT projection and deduplication. |
| Group by HAVING | pending | pending | - | - | - | Complex comparison benchmark for grouped aggregates with HAVING. |
| Merge basic | 276,45 μs | 85.247,99 μs | 84.971,54 μs | 99,68% | :white_check_mark: | Backlog benchmark for MERGE-based upsert flows. |
| Multi-join aggregate | pending | pending | - | - | - | Complex comparison benchmark for multi-join aggregate workloads. |
| Outer apply projection | pending | pending | - | - | - | Complex query benchmark using OUTER APPLY or LEFT LATERAL semantics. |
| Parse auto-dialect TOP/LIMIT/FETCH | 0,39 μs | N/A | - | - | - | Parser benchmark for automatic pagination dialect adaptation. |
| Parse complex join | 1,11 μs | N/A | - | - | - | Parser-focused benchmark for larger join trees and predicates. |
| Parse insert returning | 0,53 μs | N/A | - | - | - | Parser benchmark for INSERT ... RETURNING flows. |
| Parse on conflict do update | 0,74 μs | N/A | - | - | - | Parser benchmark for PostgreSQL/SQLite style UPSERT syntax handling. |
| Parse simple select | 0,24 μs | N/A | - | - | - | Parser-focused benchmark to isolate simple SELECT parsing cost. |
| Partition pruning select | 641,27 μs | N/A | - | - | - | Backlog benchmark for partition-pruned read paths. |
| Pivot count | 202,05 μs | 65.733,63 μs | 65.531,58 μs | 99,69% | :white_check_mark: | Backlog benchmark for PIVOT/UNPIVOT style transformation. |
| Returning insert | 150,61 μs | 54.287,55 μs | 54.136,94 μs | 99,72% | :white_check_mark: | INSERT ... RETURNING / OUTPUT benchmark. |
| Returning update | 163,73 μs | 74.982,27 μs | 74.818,54 μs | 99,78% | :white_check_mark: | UPDATE ... RETURNING / OUTPUT benchmark. |
| Select correlated count | pending | pending | - | - | - | Complex comparison benchmark for correlated subquery aggregation. |
| Select EXISTS predicate | pending | pending | - | - | - | Complex comparison benchmark for EXISTS subqueries over users/orders datasets. |
| Select IN subquery | pending | pending | - | - | - | Complex query benchmark using an IN sub-select predicate. |
| Select scalar subquery | pending | pending | - | - | - | Complex query benchmark using a scalar sub-select. |
| UNION ALL projection | pending | pending | - | - | - | Complex comparison benchmark for UNION ALL projections. |
| Window LAG | 371,84 μs | 70.501,75 μs | 70.129,91 μs | 99,47% | :white_check_mark: | Backlog benchmark for LAG/analytic window processing. |
| Window ROW_NUMBER | 176,04 μs | 63.749,77 μs | 63.573,73 μs | 99,72% | :white_check_mark: | Backlog benchmark for ROW_NUMBER window function. |
| **Batch** |  |  |  |  |  |  |
| Batch insert 10 | 241,61 μs | 58.855,87 μs | 58.614,26 μs | 99,59% | :white_check_mark: | Multi-statement / runner-oriented batch insert scenario. |
| Batch insert 100 | 1.447,72 μs | 63.466,91 μs | 62.019,19 μs | 97,72% | :white_check_mark: | Multi-statement / runner-oriented batch insert 100 scenario. |
| Batch mixed read/write | 224,20 μs | 80.118,74 μs | 79.894,54 μs | 99,72% | :white_check_mark: | Mixed DML and query batch flow closer to real application scripts. |
| Batch non-query | 291,24 μs | 78.888,40 μs | 78.597,15 μs | 99,63% | :white_check_mark: | Benchmark for pure non-query batch execution. |
| Batch reader multi-result | 354,11 μs | 88.288,51 μs | 87.934,40 μs | 99,6% | :white_check_mark: | ExecuteReader and multi-result batch flow. |
| Batch scalar | 241,17 μs | 75.842,81 μs | 75.601,64 μs | 99,68% | :white_check_mark: | Multi-statement scalar pipeline benchmark. |
| Batch transaction control | 52,20 μs | 54.376,60 μs | 54.324,40 μs | 99,9% | :white_check_mark: | Batch flow with BEGIN/COMMIT/ROLLBACK or equivalent transaction control. |
| Insert batch 10 | 325,63 μs | 141.498,08 μs | 141.172,44 μs | 99,77% | :white_check_mark: | New benchmark for smaller batch size to complement InsertBatch100. |
| Insert batch 100 | 2.916,69 μs | 1.099.243,87 μs | 1.096.327,18 μs | 99,73% | :white_check_mark: | Measures the insertion of one hundred rows in a sequential batch workload. |
| Insert batch 100 parallel | 4.122,29 μs | 848.235,37 μs | 844.113,08 μs | 99,51% | :white_check_mark: | Priority benchmark to measure concurrent batch insert throughput. |
| Parse multi-statement batch | 0,98 μs | N/A | - | - | - | Parser benchmark for multi-statement scripts and batch splitting. |
| Row count in batch | 168,23 μs | 68.396,40 μs | 68.228,17 μs | 99,75% | :white_check_mark: | Rowcount tracking across batch statements. |
| **Core** |  |  |  |  |  |  |
| Connection open | 5,25 μs | 24.222,96 μs | 24.217,71 μs | 99,98% | :white_check_mark: | Measures the overhead to create and open a fresh provider connection. |
| Delete by PK | 210,15 μs | 104.595,05 μs | 104.384,90 μs | 99,8% | :white_check_mark: | Measures deleting one row identified by primary key. |
| Insert single row | 142,13 μs | 59.068,61 μs | 58.926,48 μs | 99,76% | :white_check_mark: | Measures a single-row insert path end-to-end. |
| Row count after insert | 41,05 μs | 56.946,10 μs | 56.905,05 μs | 99,93% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-insert tracking. |
| Row count after select | 99,34 μs | 66.671,70 μs | 66.572,36 μs | 99,85% | :white_check_mark: | FOUND_ROWS()/rowcount-style post-select tracking. |
| Row count after update | 100,70 μs | 81.034,69 μs | 80.934,00 μs | 99,88% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-update tracking. |
| Select by PK | 121,02 μs | 68.838,18 μs | 68.717,15 μs | 99,82% | :white_check_mark: | Measures point lookup by primary key. |
| Select join | 265,48 μs | 123.207,74 μs | 122.942,26 μs | 99,78% | :white_check_mark: | Measures a representative joined read query across benchmark tables. |
| Sequence next value | 92,21 μs | 51.732,61 μs | 51.640,39 μs | 99,82% | :white_check_mark: | Measures obtaining the next value from a database sequence or equivalent. |
| Update by PK | 179,69 μs | 77.123,91 μs | 76.944,22 μs | 99,77% | :white_check_mark: | Measures updating one row identified by primary key. |
| Upsert | 281,99 μs | 69.718,79 μs | 69.436,80 μs | 99,6% | :white_check_mark: | Measures the provider-specific upsert path. |
| **Dialect** |  |  |  |  |  |  |
| Parse string aggregate within group | 0,64 μs | N/A | - | - | - | Parser benchmark for ordered-set aggregate syntax. |
| String aggregate | 213,08 μs | 107.252,29 μs | 107.039,21 μs | 99,8% | :white_check_mark: | Measures provider string aggregation with default ordering/shape. |
| String aggregate custom separator | 194,35 μs | 59.612,20 μs | 59.417,85 μs | 99,67% | :white_check_mark: | Aggregate concatenation with custom separator benchmark. |
| String aggregate distinct | 242,83 μs | 77.884,39 μs | 77.641,57 μs | 99,69% | :white_check_mark: | DISTINCT aggregate concatenation benchmark. |
| String aggregate large group | 1.515,14 μs | 495.311,07 μs | 493.795,92 μs | 99,69% | :white_check_mark: | Large-group concatenation benchmark to stress aggregation engine. |
| String aggregate ordered | 255,36 μs | 67.242,65 μs | 66.987,29 μs | 99,62% | :white_check_mark: | Ordered STRING_AGG / GROUP_CONCAT / LISTAGG benchmark. |
| **Json** |  |  |  |  |  |  |
| JSON insert cast | 88,60 μs | 23.369,05 μs | 23.280,45 μs | 99,62% | :white_check_mark: | JSON insert/extract flow including type coercion and cast overhead. |
| JSON path read | 84,89 μs | 22.525,98 μs | 22.441,09 μs | 99,62% | :white_check_mark: | Path-oriented JSON extraction with nested traversal. |
| JSON scalar read | 86,09 μs | 19.082,89 μs | 18.996,80 μs | 99,55% | :white_check_mark: | JSON_VALUE / JSON_EXTRACT / operator-based scalar access. |
| Parse JSON extract | 0,43 μs | N/A | - | - | - | Parser benchmark for JSON path extraction expressions. |
| **Setup** |  |  |  |  |  |  |
| Create schema | 31,80 μs | 66.120,50 μs | 66.088,70 μs | 99,95% | :white_check_mark: | Measures the cost to create the base benchmark schema and required objects. |
| **Temporal** |  |  |  |  |  |  |
| Date scalar | 59,57 μs | 16.143,50 μs | 16.083,94 μs | 99,63% | :white_check_mark: | Measures a representative scalar date/time expression. |
| Temporal current timestamp | 59,76 μs | 19.309,12 μs | 19.249,36 μs | 99,69% | :white_check_mark: | CURRENT_TIMESTAMP / NOW / GETDATE / SYSTIMESTAMP benchmark. |
| Temporal DATEADD | 105,20 μs | 19.211,18 μs | 19.105,97 μs | 99,45% | :white_check_mark: | DATEADD / DATE_ADD / TIMESTAMPADD cross-dialect benchmark. |
| Temporal NOW in ORDER BY | 149,94 μs | 59.334,15 μs | 59.184,21 μs | 99,75% | :white_check_mark: | Sort/order benchmark involving current time expressions. |
| Temporal NOW in WHERE | 139,10 μs | 49.801,39 μs | 49.662,29 μs | 99,72% | :white_check_mark: | Predicate evaluation with current time function. |
| **Transactions** |  |  |  |  |  |  |
| Nested savepoint flow | 392,34 μs | 61.158,33 μs | 60.765,98 μs | 99,36% | :white_check_mark: | Benchmark for nested savepoint orchestration in realistic transactional flows. |
| Release savepoint | 221,53 μs | 21.555,67 μs | 21.334,14 μs | 98,97% | :white_check_mark: | Benchmark for RELEASE SAVEPOINT handling. |
| Rollback to savepoint | 417,16 μs | 56.310,06 μs | 55.892,90 μs | 99,26% | :white_check_mark: | Benchmark for rollback-to-savepoint and snapshot restoration. |
| Savepoint create | 253,32 μs | 21.170,17 μs | 20.916,84 μs | 98,8% | :white_check_mark: | Benchmark for SAVEPOINT creation cost and transaction state tracking. |
| Transaction commit | 115,62 μs | 53.079,01 μs | 52.963,39 μs | 99,78% | :white_check_mark: | Measures transaction commit overhead for a small write workload. |
| Transaction rollback | 102,37 μs | 49.673,78 μs | 49.571,41 μs | 99,79% | :white_check_mark: | Measures transaction rollback overhead for a small write workload. |

Source files:
- ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.SqlServer_DbSqlLikeMem_Benchmarks-report.html
- ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.SqlServer_Testcontainers_Benchmarks-report.html

## SQL Azure

| Feature | DbSqlLikeMem | External | Diff | Percent | Result | Description |
|---|---:|---:|---:|---:|:---:|:---:|
| **AdvancedQuery** |  |  |  |  |  |  |
| Cross apply projection | pending | N/A | - | - | - | Complex query benchmark using CROSS APPLY or LATERAL semantics. |
| CTE simple | 178,05 μs | N/A | - | - | - | Backlog benchmark for common table expressions. |
| Distinct projection | pending | N/A | - | - | - | Complex comparison benchmark for DISTINCT projection and deduplication. |
| Group by HAVING | pending | N/A | - | - | - | Complex comparison benchmark for grouped aggregates with HAVING. |
| Merge basic | 284,67 μs | N/A | - | - | - | Backlog benchmark for MERGE-based upsert flows. |
| Multi-join aggregate | pending | N/A | - | - | - | Complex comparison benchmark for multi-join aggregate workloads. |
| Outer apply projection | pending | N/A | - | - | - | Complex query benchmark using OUTER APPLY or LEFT LATERAL semantics. |
| Parse auto-dialect TOP/LIMIT/FETCH | 0,48 μs | N/A | - | - | - | Parser benchmark for automatic pagination dialect adaptation. |
| Parse complex join | 1,00 μs | N/A | - | - | - | Parser-focused benchmark for larger join trees and predicates. |
| Parse insert returning | 0,51 μs | N/A | - | - | - | Parser benchmark for INSERT ... RETURNING flows. |
| Parse on conflict do update | 0,74 μs | N/A | - | - | - | Parser benchmark for PostgreSQL/SQLite style UPSERT syntax handling. |
| Parse simple select | 0,24 μs | N/A | - | - | - | Parser-focused benchmark to isolate simple SELECT parsing cost. |
| Partition pruning select | 574,76 μs | N/A | - | - | - | Backlog benchmark for partition-pruned read paths. |
| Pivot count | 234,13 μs | N/A | - | - | - | Backlog benchmark for PIVOT/UNPIVOT style transformation. |
| Returning insert | 119,00 μs | N/A | - | - | - | INSERT ... RETURNING / OUTPUT benchmark. |
| Returning update | 178,30 μs | N/A | - | - | - | UPDATE ... RETURNING / OUTPUT benchmark. |
| Select correlated count | pending | N/A | - | - | - | Complex comparison benchmark for correlated subquery aggregation. |
| Select EXISTS predicate | pending | N/A | - | - | - | Complex comparison benchmark for EXISTS subqueries over users/orders datasets. |
| Select IN subquery | pending | N/A | - | - | - | Complex query benchmark using an IN sub-select predicate. |
| Select scalar subquery | pending | N/A | - | - | - | Complex query benchmark using a scalar sub-select. |
| UNION ALL projection | pending | N/A | - | - | - | Complex comparison benchmark for UNION ALL projections. |
| Window LAG | 243,58 μs | N/A | - | - | - | Backlog benchmark for LAG/analytic window processing. |
| Window ROW_NUMBER | 234,99 μs | N/A | - | - | - | Backlog benchmark for ROW_NUMBER window function. |
| **Batch** |  |  |  |  |  |  |
| Batch insert 10 | 334,62 μs | N/A | - | - | - | Multi-statement / runner-oriented batch insert scenario. |
| Batch insert 100 | 1.751,04 μs | N/A | - | - | - | Multi-statement / runner-oriented batch insert 100 scenario. |
| Batch mixed read/write | 294,56 μs | N/A | - | - | - | Mixed DML and query batch flow closer to real application scripts. |
| Batch non-query | 312,41 μs | N/A | - | - | - | Benchmark for pure non-query batch execution. |
| Batch reader multi-result | 236,13 μs | N/A | - | - | - | ExecuteReader and multi-result batch flow. |
| Batch scalar | 195,42 μs | N/A | - | - | - | Multi-statement scalar pipeline benchmark. |
| Batch transaction control | 72,08 μs | N/A | - | - | - | Batch flow with BEGIN/COMMIT/ROLLBACK or equivalent transaction control. |
| Insert batch 10 | 373,45 μs | N/A | - | - | - | New benchmark for smaller batch size to complement InsertBatch100. |
| Insert batch 100 | 2.321,60 μs | N/A | - | - | - | Measures the insertion of one hundred rows in a sequential batch workload. |
| Insert batch 100 parallel | 4.924,18 μs | N/A | - | - | - | Priority benchmark to measure concurrent batch insert throughput. |
| Parse multi-statement batch | 0,99 μs | N/A | - | - | - | Parser benchmark for multi-statement scripts and batch splitting. |
| Row count in batch | 171,98 μs | N/A | - | - | - | Rowcount tracking across batch statements. |
| **Core** |  |  |  |  |  |  |
| Connection open | 5,86 μs | N/A | - | - | - | Measures the overhead to create and open a fresh provider connection. |
| Delete by PK | 199,77 μs | N/A | - | - | - | Measures deleting one row identified by primary key. |
| Insert single row | 157,38 μs | N/A | - | - | - | Measures a single-row insert path end-to-end. |
| Row count after insert | 45,08 μs | N/A | - | - | - | ROWCOUNT/ROW_COUNT/CHANGES style post-insert tracking. |
| Row count after select | 142,64 μs | N/A | - | - | - | FOUND_ROWS()/rowcount-style post-select tracking. |
| Row count after update | 102,52 μs | N/A | - | - | - | ROWCOUNT/ROW_COUNT/CHANGES style post-update tracking. |
| Select by PK | 116,46 μs | N/A | - | - | - | Measures point lookup by primary key. |
| Select join | 298,56 μs | N/A | - | - | - | Measures a representative joined read query across benchmark tables. |
| Sequence next value | 85,74 μs | N/A | - | - | - | Measures obtaining the next value from a database sequence or equivalent. |
| Update by PK | 178,73 μs | N/A | - | - | - | Measures updating one row identified by primary key. |
| Upsert | 265,97 μs | N/A | - | - | - | Measures the provider-specific upsert path. |
| **Dialect** |  |  |  |  |  |  |
| Parse string aggregate within group | 0,50 μs | N/A | - | - | - | Parser benchmark for ordered-set aggregate syntax. |
| String aggregate | 169,93 μs | N/A | - | - | - | Measures provider string aggregation with default ordering/shape. |
| String aggregate custom separator | 217,54 μs | N/A | - | - | - | Aggregate concatenation with custom separator benchmark. |
| String aggregate distinct | 304,91 μs | N/A | - | - | - | DISTINCT aggregate concatenation benchmark. |
| String aggregate large group | 1.550,08 μs | N/A | - | - | - | Large-group concatenation benchmark to stress aggregation engine. |
| String aggregate ordered | 162,66 μs | N/A | - | - | - | Ordered STRING_AGG / GROUP_CONCAT / LISTAGG benchmark. |
| **Json** |  |  |  |  |  |  |
| JSON insert cast | 68,65 μs | N/A | - | - | - | JSON insert/extract flow including type coercion and cast overhead. |
| JSON path read | 87,54 μs | N/A | - | - | - | Path-oriented JSON extraction with nested traversal. |
| JSON scalar read | 78,89 μs | N/A | - | - | - | JSON_VALUE / JSON_EXTRACT / operator-based scalar access. |
| Parse JSON extract | 0,43 μs | N/A | - | - | - | Parser benchmark for JSON path extraction expressions. |
| **Setup** |  |  |  |  |  |  |
| Create schema | 31,45 μs | N/A | - | - | - | Measures the cost to create the base benchmark schema and required objects. |
| **Temporal** |  |  |  |  |  |  |
| Date scalar | 92,46 μs | N/A | - | - | - | Measures a representative scalar date/time expression. |
| Temporal current timestamp | 65,76 μs | N/A | - | - | - | CURRENT_TIMESTAMP / NOW / GETDATE / SYSTIMESTAMP benchmark. |
| Temporal DATEADD | 110,57 μs | N/A | - | - | - | DATEADD / DATE_ADD / TIMESTAMPADD cross-dialect benchmark. |
| Temporal NOW in ORDER BY | 154,60 μs | N/A | - | - | - | Sort/order benchmark involving current time expressions. |
| Temporal NOW in WHERE | 149,59 μs | N/A | - | - | - | Predicate evaluation with current time function. |
| **Transactions** |  |  |  |  |  |  |
| Nested savepoint flow | 638,44 μs | N/A | - | - | - | Benchmark for nested savepoint orchestration in realistic transactional flows. |
| Release savepoint | 280,36 μs | N/A | - | - | - | Benchmark for RELEASE SAVEPOINT handling. |
| Rollback to savepoint | 422,89 μs | N/A | - | - | - | Benchmark for rollback-to-savepoint and snapshot restoration. |
| Savepoint create | 238,83 μs | N/A | - | - | - | Benchmark for SAVEPOINT creation cost and transaction state tracking. |
| Transaction commit | 139,11 μs | N/A | - | - | - | Measures transaction commit overhead for a small write workload. |
| Transaction rollback | 116,09 μs | N/A | - | - | - | Measures transaction rollback overhead for a small write workload. |

Source files:
- ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.SqlAzure_DbSqlLikeMem_Benchmarks-report.html

## Oracle

| Feature | DbSqlLikeMem | Testcontainers | Diff | Percent | Result | Description |
|---|---:|---:|---:|---:|:---:|:---:|
| **AdvancedQuery** |  |  |  |  |  |  |
| Cross apply projection | pending | pending | - | - | - | Complex query benchmark using CROSS APPLY or LATERAL semantics. |
| CTE simple | 52,97 μs | 179.379,43 μs | 179.326,46 μs | 99,97% | :white_check_mark: | Backlog benchmark for common table expressions. |
| Distinct projection | pending | pending | - | - | - | Complex comparison benchmark for DISTINCT projection and deduplication. |
| Group by HAVING | pending | pending | - | - | - | Complex comparison benchmark for grouped aggregates with HAVING. |
| Merge basic | N/A | N/A | - | - | - | Backlog benchmark for MERGE-based upsert flows. |
| Multi-join aggregate | pending | pending | - | - | - | Complex comparison benchmark for multi-join aggregate workloads. |
| Outer apply projection | pending | pending | - | - | - | Complex query benchmark using OUTER APPLY or LEFT LATERAL semantics. |
| Parse auto-dialect TOP/LIMIT/FETCH | 0,22 μs | N/A | - | - | - | Parser benchmark for automatic pagination dialect adaptation. |
| Parse complex join | 0,48 μs | N/A | - | - | - | Parser-focused benchmark for larger join trees and predicates. |
| Parse insert returning | 0,26 μs | N/A | - | - | - | Parser benchmark for INSERT ... RETURNING flows. |
| Parse on conflict do update | 0,38 μs | N/A | - | - | - | Parser benchmark for PostgreSQL/SQLite style UPSERT syntax handling. |
| Parse simple select | 0,13 μs | N/A | - | - | - | Parser-focused benchmark to isolate simple SELECT parsing cost. |
| Partition pruning select | 314,79 μs | N/A | - | - | - | Backlog benchmark for partition-pruned read paths. |
| Pivot count | N/A | N/A | - | - | - | Backlog benchmark for PIVOT/UNPIVOT style transformation. |
| Returning insert | 40,00 μs | 402.380,79 μs | 402.340,79 μs | 99,99% | :white_check_mark: | INSERT ... RETURNING / OUTPUT benchmark. |
| Returning update | 70,24 μs | 512.071,80 μs | 512.001,56 μs | 99,99% | :white_check_mark: | UPDATE ... RETURNING / OUTPUT benchmark. |
| Select correlated count | pending | pending | - | - | - | Complex comparison benchmark for correlated subquery aggregation. |
| Select EXISTS predicate | pending | pending | - | - | - | Complex comparison benchmark for EXISTS subqueries over users/orders datasets. |
| Select IN subquery | pending | pending | - | - | - | Complex query benchmark using an IN sub-select predicate. |
| Select scalar subquery | pending | pending | - | - | - | Complex query benchmark using a scalar sub-select. |
| UNION ALL projection | pending | pending | - | - | - | Complex comparison benchmark for UNION ALL projections. |
| Window LAG | 104,77 μs | 431.336,80 μs | 431.232,03 μs | 99,98% | :white_check_mark: | Backlog benchmark for LAG/analytic window processing. |
| Window ROW_NUMBER | 94,89 μs | 437.995,10 μs | 437.900,21 μs | 99,98% | :white_check_mark: | Backlog benchmark for ROW_NUMBER window function. |
| **Batch** |  |  |  |  |  |  |
| Batch insert 10 | 116,79 μs | 516.407,82 μs | 516.291,03 μs | 99,98% | :white_check_mark: | Multi-statement / runner-oriented batch insert scenario. |
| Batch insert 100 | 852,11 μs | 553.687,30 μs | 552.835,19 μs | 99,85% | :white_check_mark: | Multi-statement / runner-oriented batch insert 100 scenario. |
| Batch mixed read/write | 80,48 μs | 326.713,25 μs | 326.632,77 μs | 99,98% | :white_check_mark: | Mixed DML and query batch flow closer to real application scripts. |
| Batch non-query | 109,48 μs | 531.367,20 μs | 531.257,73 μs | 99,98% | :white_check_mark: | Benchmark for pure non-query batch execution. |
| Batch reader multi-result | 134,64 μs | 816.811,73 μs | 816.677,10 μs | 99,98% | :white_check_mark: | ExecuteReader and multi-result batch flow. |
| Batch scalar | 73,59 μs | 459.665,41 μs | 459.591,82 μs | 99,98% | :white_check_mark: | Multi-statement scalar pipeline benchmark. |
| Batch transaction control | 46,23 μs | 355.887,47 μs | 355.841,24 μs | 99,99% | :white_check_mark: | Batch flow with BEGIN/COMMIT/ROLLBACK or equivalent transaction control. |
| Insert batch 10 | 156,59 μs | 408.428,53 μs | 408.271,95 μs | 99,96% | :white_check_mark: | New benchmark for smaller batch size to complement InsertBatch100. |
| Insert batch 100 | 2.754,77 μs | 1.505.243,33 μs | 1.502.488,56 μs | 99,82% | :white_check_mark: | Measures the insertion of one hundred rows in a sequential batch workload. |
| Insert batch 100 parallel | 4.685,27 μs | 10.472.751,37 μs | 10.468.066,09 μs | 99,96% | :white_check_mark: | Priority benchmark to measure concurrent batch insert throughput. |
| Parse multi-statement batch | 0,82 μs | N/A | - | - | - | Parser benchmark for multi-statement scripts and batch splitting. |
| Row count in batch | 63,22 μs | 423.468,43 μs | 423.405,22 μs | 99,99% | :white_check_mark: | Rowcount tracking across batch statements. |
| **Core** |  |  |  |  |  |  |
| Connection open | 3,58 μs | 93.823,87 μs | 93.820,29 μs | 100% | :white_check_mark: | Measures the overhead to create and open a fresh provider connection. |
| Delete by PK | 90,61 μs | 319.629,90 μs | 319.539,29 μs | 99,97% | :white_check_mark: | Measures deleting one row identified by primary key. |
| Insert single row | 55,82 μs | 228.203,97 μs | 228.148,15 μs | 99,98% | :white_check_mark: | Measures a single-row insert path end-to-end. |
| Row count after insert | 54,33 μs | 335.939,40 μs | 335.885,07 μs | 99,98% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-insert tracking. |
| Row count after select | 96,58 μs | 340.035,63 μs | 339.939,06 μs | 99,97% | :white_check_mark: | FOUND_ROWS()/rowcount-style post-select tracking. |
| Row count after update | 90,41 μs | 390.604,07 μs | 390.513,65 μs | 99,98% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-update tracking. |
| Select by PK | 58,06 μs | 348.275,63 μs | 348.217,58 μs | 99,98% | :white_check_mark: | Measures point lookup by primary key. |
| Select join | 162,95 μs | 494.064,53 μs | 493.901,58 μs | 99,97% | :white_check_mark: | Measures a representative joined read query across benchmark tables. |
| Sequence next value | 37,22 μs | 132.441,59 μs | 132.404,37 μs | 99,97% | :white_check_mark: | Measures obtaining the next value from a database sequence or equivalent. |
| Update by PK | 84,67 μs | 436.495,03 μs | 436.410,36 μs | 99,98% | :white_check_mark: | Measures updating one row identified by primary key. |
| Upsert | 203,99 μs | 350.058,05 μs | 349.854,06 μs | 99,94% | :white_check_mark: | Measures the provider-specific upsert path. |
| **Dialect** |  |  |  |  |  |  |
| Parse string aggregate within group | 0,46 μs | N/A | - | - | - | Parser benchmark for ordered-set aggregate syntax. |
| String aggregate | 133,95 μs | 334.188,63 μs | 334.054,68 μs | 99,96% | :white_check_mark: | Measures provider string aggregation with default ordering/shape. |
| String aggregate custom separator | 116,64 μs | 250.138,02 μs | 250.021,37 μs | 99,95% | :white_check_mark: | Aggregate concatenation with custom separator benchmark. |
| String aggregate distinct | 165,20 μs | 306.420,27 μs | 306.255,07 μs | 99,95% | :white_check_mark: | DISTINCT aggregate concatenation benchmark. |
| String aggregate large group | 1.238,53 μs | 1.159.975,30 μs | 1.158.736,78 μs | 99,89% | :white_check_mark: | Large-group concatenation benchmark to stress aggregation engine. |
| String aggregate ordered | 136,25 μs | 293.618,60 μs | 293.482,35 μs | 99,95% | :white_check_mark: | Ordered STRING_AGG / GROUP_CONCAT / LISTAGG benchmark. |
| **Json** |  |  |  |  |  |  |
| JSON insert cast | 37,91 μs | 81.184,88 μs | 81.146,97 μs | 99,95% | :white_check_mark: | JSON insert/extract flow including type coercion and cast overhead. |
| JSON path read | 44,29 μs | 65.900,83 μs | 65.856,54 μs | 99,93% | :white_check_mark: | Path-oriented JSON extraction with nested traversal. |
| JSON scalar read | 39,34 μs | 99.279,96 μs | 99.240,62 μs | 99,96% | :white_check_mark: | JSON_VALUE / JSON_EXTRACT / operator-based scalar access. |
| Parse JSON extract | 0,49 μs | N/A | - | - | - | Parser benchmark for JSON path extraction expressions. |
| **Setup** |  |  |  |  |  |  |
| Create schema | 21,63 μs | 180.584,34 μs | 180.562,72 μs | 99,99% | :white_check_mark: | Measures the cost to create the base benchmark schema and required objects. |
| **Temporal** |  |  |  |  |  |  |
| Date scalar | 24,28 μs | 77.656,90 μs | 77.632,62 μs | 99,97% | :white_check_mark: | Measures a representative scalar date/time expression. |
| Temporal current timestamp | 29,67 μs | 64.054,21 μs | 64.024,53 μs | 99,95% | :white_check_mark: | CURRENT_TIMESTAMP / NOW / GETDATE / SYSTIMESTAMP benchmark. |
| Temporal DATEADD | 55,48 μs | 66.680,61 μs | 66.625,13 μs | 99,92% | :white_check_mark: | DATEADD / DATE_ADD / TIMESTAMPADD cross-dialect benchmark. |
| Temporal NOW in ORDER BY | 146,08 μs | 228.046,40 μs | 227.900,32 μs | 99,94% | :white_check_mark: | Sort/order benchmark involving current time expressions. |
| Temporal NOW in WHERE | 71,98 μs | 308.097,57 μs | 308.025,59 μs | 99,98% | :white_check_mark: | Predicate evaluation with current time function. |
| **Transactions** |  |  |  |  |  |  |
| Nested savepoint flow | 145,04 μs | 296.259,67 μs | 296.114,63 μs | 99,95% | :white_check_mark: | Benchmark for nested savepoint orchestration in realistic transactional flows. |
| Release savepoint | 7,84 μs | 75.805,90 μs | 75.798,06 μs | 99,99% | :white_check_mark: | Benchmark for RELEASE SAVEPOINT handling. |
| Rollback to savepoint | 116,41 μs | 299.969,47 μs | 299.853,05 μs | 99,96% | :white_check_mark: | Benchmark for rollback-to-savepoint and snapshot restoration. |
| Savepoint create | 7,38 μs | 64.123,31 μs | 64.115,93 μs | 99,99% | :white_check_mark: | Benchmark for SAVEPOINT creation cost and transaction state tracking. |
| Transaction commit | 90,80 μs | 285.171,52 μs | 285.080,71 μs | 99,97% | :white_check_mark: | Measures transaction commit overhead for a small write workload. |
| Transaction rollback | 75,76 μs | 277.402,30 μs | 277.326,54 μs | 99,97% | :white_check_mark: | Measures transaction rollback overhead for a small write workload. |

Source files:
- ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Oracle_DbSqlLikeMem_Benchmarks-report.html
- ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Oracle_Testcontainers_Benchmarks-report.html

## PostgreSQL / Npgsql

| Feature | DbSqlLikeMem | Testcontainers | Diff | Percent | Result | Description |
|---|---:|---:|---:|---:|:---:|:---:|
| **AdvancedQuery** |  |  |  |  |  |  |
| Cross apply projection | pending | pending | - | - | - | Complex query benchmark using CROSS APPLY or LATERAL semantics. |
| CTE simple | 68,08 μs | 27.866,68 μs | 27.798,59 μs | 99,76% | :white_check_mark: | Backlog benchmark for common table expressions. |
| Distinct projection | pending | pending | - | - | - | Complex comparison benchmark for DISTINCT projection and deduplication. |
| Group by HAVING | pending | pending | - | - | - | Complex comparison benchmark for grouped aggregates with HAVING. |
| Merge basic | 56,28 μs | 23.741,99 μs | 23.685,71 μs | 99,76% | :white_check_mark: | Backlog benchmark for MERGE-based upsert flows. |
| Multi-join aggregate | pending | pending | - | - | - | Complex comparison benchmark for multi-join aggregate workloads. |
| Outer apply projection | pending | pending | - | - | - | Complex query benchmark using OUTER APPLY or LEFT LATERAL semantics. |
| Parse auto-dialect TOP/LIMIT/FETCH | 0,40 μs | N/A | - | - | - | Parser benchmark for automatic pagination dialect adaptation. |
| Parse complex join | 1,23 μs | N/A | - | - | - | Parser-focused benchmark for larger join trees and predicates. |
| Parse insert returning | 0,68 μs | N/A | - | - | - | Parser benchmark for INSERT ... RETURNING flows. |
| Parse on conflict do update | 0,52 μs | N/A | - | - | - | Parser benchmark for PostgreSQL/SQLite style UPSERT syntax handling. |
| Parse simple select | 0,39 μs | N/A | - | - | - | Parser-focused benchmark to isolate simple SELECT parsing cost. |
| Partition pruning select | 279,13 μs | N/A | - | - | - | Backlog benchmark for partition-pruned read paths. |
| Pivot count | N/A | N/A | - | - | - | Backlog benchmark for PIVOT/UNPIVOT style transformation. |
| Returning insert | 88,29 μs | 21.332,77 μs | 21.244,48 μs | 99,59% | :white_check_mark: | INSERT ... RETURNING / OUTPUT benchmark. |
| Returning update | 69,03 μs | 24.626,94 μs | 24.557,91 μs | 99,72% | :white_check_mark: | UPDATE ... RETURNING / OUTPUT benchmark. |
| Select correlated count | pending | pending | - | - | - | Complex comparison benchmark for correlated subquery aggregation. |
| Select EXISTS predicate | pending | pending | - | - | - | Complex comparison benchmark for EXISTS subqueries over users/orders datasets. |
| Select IN subquery | pending | pending | - | - | - | Complex query benchmark using an IN sub-select predicate. |
| Select scalar subquery | pending | pending | - | - | - | Complex query benchmark using a scalar sub-select. |
| UNION ALL projection | pending | pending | - | - | - | Complex comparison benchmark for UNION ALL projections. |
| Window LAG | 138,96 μs | 33.236,73 μs | 33.097,77 μs | 99,58% | :white_check_mark: | Backlog benchmark for LAG/analytic window processing. |
| Window ROW_NUMBER | 271,05 μs | 32.206,99 μs | 31.935,94 μs | 99,16% | :white_check_mark: | Backlog benchmark for ROW_NUMBER window function. |
| **Batch** |  |  |  |  |  |  |
| Batch insert 10 | 105,44 μs | 22.978,52 μs | 22.873,08 μs | 99,54% | :white_check_mark: | Multi-statement / runner-oriented batch insert scenario. |
| Batch insert 100 | 819,85 μs | 24.051,66 μs | 23.231,81 μs | 96,59% | :white_check_mark: | Multi-statement / runner-oriented batch insert 100 scenario. |
| Batch mixed read/write | 141,62 μs | 26.372,48 μs | 26.230,86 μs | 99,46% | :white_check_mark: | Mixed DML and query batch flow closer to real application scripts. |
| Batch non-query | 123,45 μs | 26.729,38 μs | 26.605,93 μs | 99,54% | :white_check_mark: | Benchmark for pure non-query batch execution. |
| Batch reader multi-result | 76,59 μs | 37.364,01 μs | 37.287,42 μs | 99,8% | :white_check_mark: | ExecuteReader and multi-result batch flow. |
| Batch scalar | 119,87 μs | 118.221,21 μs | 118.101,35 μs | 99,9% | :white_check_mark: | Multi-statement scalar pipeline benchmark. |
| Batch transaction control | 33,82 μs | 23.076,18 μs | 23.042,36 μs | 99,85% | :white_check_mark: | Batch flow with BEGIN/COMMIT/ROLLBACK or equivalent transaction control. |
| Insert batch 10 | 143,64 μs | 50.582,42 μs | 50.438,78 μs | 99,72% | :white_check_mark: | New benchmark for smaller batch size to complement InsertBatch100. |
| Insert batch 100 | 1.271,26 μs | 371.184,87 μs | 369.913,60 μs | 99,66% | :white_check_mark: | Measures the insertion of one hundred rows in a sequential batch workload. |
| Insert batch 100 parallel | 1.551,19 μs | 173.608,18 μs | 172.056,99 μs | 99,11% | :white_check_mark: | Priority benchmark to measure concurrent batch insert throughput. |
| Parse multi-statement batch | 0,47 μs | N/A | - | - | - | Parser benchmark for multi-statement scripts and batch splitting. |
| Row count in batch | 52,23 μs | 31.394,13 μs | 31.341,90 μs | 99,83% | :white_check_mark: | Rowcount tracking across batch statements. |
| **Core** |  |  |  |  |  |  |
| Connection open | 2,15 μs | 8.452,55 μs | 8.450,40 μs | 99,97% | :white_check_mark: | Measures the overhead to create and open a fresh provider connection. |
| Delete by PK | 70,27 μs | 33.660,81 μs | 33.590,54 μs | 99,79% | :white_check_mark: | Measures deleting one row identified by primary key. |
| Insert single row | 39,20 μs | 31.120,64 μs | 31.081,44 μs | 99,87% | :white_check_mark: | Measures a single-row insert path end-to-end. |
| Row count after insert | 21,49 μs | 28.997,52 μs | 28.976,03 μs | 99,93% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-insert tracking. |
| Row count after select | 41,94 μs | 613.845,33 μs | 613.803,39 μs | 99,99% | :white_check_mark: | FOUND_ROWS()/rowcount-style post-select tracking. |
| Row count after update | 43,20 μs | 837.437,00 μs | 837.393,80 μs | 99,99% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-update tracking. |
| Select by PK | 34,84 μs | 25.703,09 μs | 25.668,25 μs | 99,86% | :white_check_mark: | Measures point lookup by primary key. |
| Select join | 96,21 μs | 39.447,01 μs | 39.350,81 μs | 99,76% | :white_check_mark: | Measures a representative joined read query across benchmark tables. |
| Sequence next value | 18,81 μs | 23.233,87 μs | 23.215,07 μs | 99,92% | :white_check_mark: | Measures obtaining the next value from a database sequence or equivalent. |
| Update by PK | 61,44 μs | 31.664,36 μs | 31.602,92 μs | 99,81% | :white_check_mark: | Measures updating one row identified by primary key. |
| Upsert | 50,13 μs | 26.870,68 μs | 26.820,54 μs | 99,81% | :white_check_mark: | Measures the provider-specific upsert path. |
| **Dialect** |  |  |  |  |  |  |
| Parse string aggregate within group | 0,25 μs | N/A | - | - | - | Parser benchmark for ordered-set aggregate syntax. |
| String aggregate | 68,68 μs | 36.297,30 μs | 36.228,62 μs | 99,81% | :white_check_mark: | Measures provider string aggregation with default ordering/shape. |
| String aggregate custom separator | 58,96 μs | 29.444,85 μs | 29.385,89 μs | 99,8% | :white_check_mark: | Aggregate concatenation with custom separator benchmark. |
| String aggregate distinct | 78,92 μs | 37.767,50 μs | 37.688,58 μs | 99,79% | :white_check_mark: | DISTINCT aggregate concatenation benchmark. |
| String aggregate large group | 617,23 μs | 205.792,91 μs | 205.175,68 μs | 99,7% | :white_check_mark: | Large-group concatenation benchmark to stress aggregation engine. |
| String aggregate ordered | 71,85 μs | 34.785,05 μs | 34.713,19 μs | 99,79% | :white_check_mark: | Ordered STRING_AGG / GROUP_CONCAT / LISTAGG benchmark. |
| **Json** |  |  |  |  |  |  |
| JSON insert cast | 33,19 μs | 11.892,52 μs | 11.859,34 μs | 99,72% | :white_check_mark: | JSON insert/extract flow including type coercion and cast overhead. |
| JSON path read | 45,31 μs | 10.097,05 μs | 10.051,74 μs | 99,55% | :white_check_mark: | Path-oriented JSON extraction with nested traversal. |
| JSON scalar read | 31,20 μs | 11.610,76 μs | 11.579,56 μs | 99,73% | :white_check_mark: | JSON_VALUE / JSON_EXTRACT / operator-based scalar access. |
| Parse JSON extract | 0,18 μs | N/A | - | - | - | Parser benchmark for JSON path extraction expressions. |
| **Setup** |  |  |  |  |  |  |
| Create schema | 13,67 μs | 37.944,71 μs | 37.931,04 μs | 99,96% | :white_check_mark: | Measures the cost to create the base benchmark schema and required objects. |
| **Temporal** |  |  |  |  |  |  |
| Date scalar | 12,03 μs | 8.938,01 μs | 8.925,98 μs | 99,87% | :white_check_mark: | Measures a representative scalar date/time expression. |
| Temporal current timestamp | 18,39 μs | 10.420,23 μs | 10.401,84 μs | 99,82% | :white_check_mark: | CURRENT_TIMESTAMP / NOW / GETDATE / SYSTIMESTAMP benchmark. |
| Temporal DATEADD | 105,16 μs | 11.393,58 μs | 11.288,42 μs | 99,08% | :white_check_mark: | DATEADD / DATE_ADD / TIMESTAMPADD cross-dialect benchmark. |
| Temporal NOW in ORDER BY | 72,91 μs | 62.674,28 μs | 62.601,37 μs | 99,88% | :white_check_mark: | Sort/order benchmark involving current time expressions. |
| Temporal NOW in WHERE | 67,89 μs | 49.964,60 μs | 49.896,71 μs | 99,86% | :white_check_mark: | Predicate evaluation with current time function. |
| **Transactions** |  |  |  |  |  |  |
| Nested savepoint flow | 105,47 μs | 92.726,83 μs | 92.621,36 μs | 99,89% | :white_check_mark: | Benchmark for nested savepoint orchestration in realistic transactional flows. |
| Release savepoint | 4,48 μs | 13.518,26 μs | 13.513,78 μs | 99,97% | :white_check_mark: | Benchmark for RELEASE SAVEPOINT handling. |
| Rollback to savepoint | 88,44 μs | 63.970,39 μs | 63.881,95 μs | 99,86% | :white_check_mark: | Benchmark for rollback-to-savepoint and snapshot restoration. |
| Savepoint create | 3,75 μs | 12.074,84 μs | 12.071,09 μs | 99,97% | :white_check_mark: | Benchmark for SAVEPOINT creation cost and transaction state tracking. |
| Transaction commit | 66,72 μs | 44.097,84 μs | 44.031,11 μs | 99,85% | :white_check_mark: | Measures transaction commit overhead for a small write workload. |
| Transaction rollback | 51,29 μs | 36.307,60 μs | 36.256,30 μs | 99,86% | :white_check_mark: | Measures transaction rollback overhead for a small write workload. |

Source files:
- ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Npgsql_DbSqlLikeMem_Benchmarks-report.html
- ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Npgsql_Testcontainers_Benchmarks-report.html

## SQLite

| Feature | DbSqlLikeMem | Native | Diff | Percent | Result | Description |
|---|---:|---:|---:|---:|:---:|:---:|
| **AdvancedQuery** |  |  |  |  |  |  |
| Cross apply projection | N/A | N/A | - | - | - | Complex query benchmark using CROSS APPLY or LATERAL semantics. |
| CTE simple | 115,76 μs | 110,84 μs | -4,92 μs | -4,44% | :x: | Backlog benchmark for common table expressions. |
| Distinct projection | pending | pending | - | - | - | Complex comparison benchmark for DISTINCT projection and deduplication. |
| Group by HAVING | pending | pending | - | - | - | Complex comparison benchmark for grouped aggregates with HAVING. |
| Merge basic | N/A | N/A | - | - | - | Backlog benchmark for MERGE-based upsert flows. |
| Multi-join aggregate | pending | pending | - | - | - | Complex comparison benchmark for multi-join aggregate workloads. |
| Outer apply projection | N/A | N/A | - | - | - | Complex query benchmark using OUTER APPLY or LEFT LATERAL semantics. |
| Parse auto-dialect TOP/LIMIT/FETCH | 0,51 μs | N/A | - | - | - | Parser benchmark for automatic pagination dialect adaptation. |
| Parse complex join | 1,15 μs | N/A | - | - | - | Parser-focused benchmark for larger join trees and predicates. |
| Parse insert returning | 0,54 μs | N/A | - | - | - | Parser benchmark for INSERT ... RETURNING flows. |
| Parse on conflict do update | 0,74 μs | N/A | - | - | - | Parser benchmark for PostgreSQL/SQLite style UPSERT syntax handling. |
| Parse simple select | 0,24 μs | N/A | - | - | - | Parser-focused benchmark to isolate simple SELECT parsing cost. |
| Partition pruning select | 465,72 μs | N/A | - | - | - | Backlog benchmark for partition-pruned read paths. |
| Pivot count | N/A | N/A | - | - | - | Backlog benchmark for PIVOT/UNPIVOT style transformation. |
| Returning insert | 66,06 μs | 92,27 μs | 26,21 μs | 28,4% | :white_check_mark: | INSERT ... RETURNING / OUTPUT benchmark. |
| Returning update | 197,39 μs | 102,71 μs | -94,68 μs | -92,17% | :x: | UPDATE ... RETURNING / OUTPUT benchmark. |
| Select correlated count | pending | pending | - | - | - | Complex comparison benchmark for correlated subquery aggregation. |
| Select EXISTS predicate | pending | pending | - | - | - | Complex comparison benchmark for EXISTS subqueries over users/orders datasets. |
| Select IN subquery | pending | pending | - | - | - | Complex query benchmark using an IN sub-select predicate. |
| Select scalar subquery | pending | pending | - | - | - | Complex query benchmark using a scalar sub-select. |
| UNION ALL projection | pending | pending | - | - | - | Complex comparison benchmark for UNION ALL projections. |
| Window LAG | 192,30 μs | 129,08 μs | -63,22 μs | -48,98% | :x: | Backlog benchmark for LAG/analytic window processing. |
| Window ROW_NUMBER | 184,64 μs | 122,19 μs | -62,46 μs | -51,11% | :x: | Backlog benchmark for ROW_NUMBER window function. |
| **Batch** |  |  |  |  |  |  |
| Batch insert 10 | 219,16 μs | 118,75 μs | -100,41 μs | -84,56% | :x: | Multi-statement / runner-oriented batch insert scenario. |
| Batch insert 100 | 1.494,53 μs | 225,62 μs | -1.268,91 μs | -562,42% | :x: | Multi-statement / runner-oriented batch insert 100 scenario. |
| Batch mixed read/write | 167,86 μs | 115,50 μs | -52,35 μs | -45,32% | :x: | Mixed DML and query batch flow closer to real application scripts. |
| Batch non-query | 281,09 μs | 123,76 μs | -157,33 μs | -127,12% | :x: | Benchmark for pure non-query batch execution. |
| Batch reader multi-result | 141,97 μs | 124,47 μs | -17,50 μs | -14,06% | :x: | ExecuteReader and multi-result batch flow. |
| Batch scalar | 166,76 μs | 117,57 μs | -49,18 μs | -41,83% | :x: | Multi-statement scalar pipeline benchmark. |
| Batch transaction control | 67,04 μs | 122,38 μs | 55,34 μs | 45,22% | :white_check_mark: | Batch flow with BEGIN/COMMIT/ROLLBACK or equivalent transaction control. |
| Insert batch 10 | 323,42 μs | 148,88 μs | -174,54 μs | -117,24% | :x: | New benchmark for smaller batch size to complement InsertBatch100. |
| Insert batch 100 | 2.975,31 μs | 677,83 μs | -2.297,48 μs | -338,95% | :x: | Measures the insertion of one hundred rows in a sequential batch workload. |
| Insert batch 100 parallel | 4.447,56 μs | 37.632,14 μs | 33.184,58 μs | 88,18% | :white_check_mark: | Priority benchmark to measure concurrent batch insert throughput. |
| Parse multi-statement batch | 1,15 μs | N/A | - | - | - | Parser benchmark for multi-statement scripts and batch splitting. |
| Row count in batch | 81,98 μs | 148,15 μs | 66,16 μs | 44,66% | :white_check_mark: | Rowcount tracking across batch statements. |
| **Core** |  |  |  |  |  |  |
| Connection open | 5,29 μs | 15,11 μs | 9,82 μs | 65% | :white_check_mark: | Measures the overhead to create and open a fresh provider connection. |
| Delete by PK | 157,64 μs | 121,61 μs | -36,03 μs | -29,63% | :x: | Measures deleting one row identified by primary key. |
| Insert single row | 106,14 μs | 95,05 μs | -11,09 μs | -11,67% | :x: | Measures a single-row insert path end-to-end. |
| Row count after insert | 64,11 μs | 108,52 μs | 44,41 μs | 40,93% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-insert tracking. |
| Row count after select | 97,52 μs | 104,91 μs | 7,39 μs | 7,05% | :white_check_mark: | FOUND_ROWS()/rowcount-style post-select tracking. |
| Row count after update | 95,21 μs | 110,26 μs | 15,05 μs | 13,65% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-update tracking. |
| Select by PK | 79,85 μs | 97,97 μs | 18,12 μs | 18,5% | :white_check_mark: | Measures point lookup by primary key. |
| Select join | 220,82 μs | 209,00 μs | -11,82 μs | -5,66% | :x: | Measures a representative joined read query across benchmark tables. |
| Sequence next value | N/A | N/A | - | - | - | Measures obtaining the next value from a database sequence or equivalent. |
| Update by PK | 143,48 μs | 109,80 μs | -33,68 μs | -30,68% | :x: | Measures updating one row identified by primary key. |
| Upsert | 124,74 μs | 126,23 μs | 1,49 μs | 1,18% | :white_check_mark: | Measures the provider-specific upsert path. |
| **Dialect** |  |  |  |  |  |  |
| Parse string aggregate within group | 0,55 μs | N/A | - | - | - | Parser benchmark for ordered-set aggregate syntax. |
| String aggregate | 135,49 μs | 101,99 μs | -33,51 μs | -32,85% | :x: | Measures provider string aggregation with default ordering/shape. |
| String aggregate custom separator | 147,25 μs | 133,57 μs | -13,68 μs | -10,24% | :x: | Aggregate concatenation with custom separator benchmark. |
| String aggregate distinct | 168,21 μs | 130,69 μs | -37,51 μs | -28,7% | :x: | DISTINCT aggregate concatenation benchmark. |
| String aggregate large group | 1.489,13 μs | 272,24 μs | -1.216,89 μs | -447% | :x: | Large-group concatenation benchmark to stress aggregation engine. |
| String aggregate ordered | 129,46 μs | 146,99 μs | 17,53 μs | 11,93% | :white_check_mark: | Ordered STRING_AGG / GROUP_CONCAT / LISTAGG benchmark. |
| **Json** |  |  |  |  |  |  |
| JSON insert cast | 35,62 μs | 22,31 μs | -13,31 μs | -59,68% | :x: | JSON insert/extract flow including type coercion and cast overhead. |
| JSON path read | 48,07 μs | 21,94 μs | -26,13 μs | -119,08% | :x: | Path-oriented JSON extraction with nested traversal. |
| JSON scalar read | 36,21 μs | 18,30 μs | -17,91 μs | -97,86% | :x: | JSON_VALUE / JSON_EXTRACT / operator-based scalar access. |
| Parse JSON extract | 0,39 μs | N/A | - | - | - | Parser benchmark for JSON path extraction expressions. |
| **Setup** |  |  |  |  |  |  |
| Create schema | 35,94 μs | 139,98 μs | 104,05 μs | 74,33% | :white_check_mark: | Measures the cost to create the base benchmark schema and required objects. |
| **Temporal** |  |  |  |  |  |  |
| Date scalar | 29,05 μs | 19,06 μs | -9,99 μs | -52,39% | :x: | Measures a representative scalar date/time expression. |
| Temporal current timestamp | 23,01 μs | 20,19 μs | -2,81 μs | -13,93% | :x: | CURRENT_TIMESTAMP / NOW / GETDATE / SYSTIMESTAMP benchmark. |
| Temporal DATEADD | 48,42 μs | 21,76 μs | -26,67 μs | -122,57% | :x: | DATEADD / DATE_ADD / TIMESTAMPADD cross-dialect benchmark. |
| Temporal NOW in ORDER BY | 116,14 μs | 114,06 μs | -2,08 μs | -1,82% | :x: | Sort/order benchmark involving current time expressions. |
| Temporal NOW in WHERE | 70,46 μs | 110,40 μs | 39,94 μs | 36,17% | :white_check_mark: | Predicate evaluation with current time function. |
| **Transactions** |  |  |  |  |  |  |
| Nested savepoint flow | 129,63 μs | 129,43 μs | -0,20 μs | -0,15% | :x: | Benchmark for nested savepoint orchestration in realistic transactional flows. |
| Release savepoint | 7,50 μs | 30,03 μs | 22,54 μs | 75,04% | :white_check_mark: | Benchmark for RELEASE SAVEPOINT handling. |
| Rollback to savepoint | 110,32 μs | 132,15 μs | 21,83 μs | 16,52% | :white_check_mark: | Benchmark for rollback-to-savepoint and snapshot restoration. |
| Savepoint create | 6,23 μs | 27,54 μs | 21,31 μs | 77,36% | :white_check_mark: | Benchmark for SAVEPOINT creation cost and transaction state tracking. |
| Transaction commit | 71,65 μs | 90,93 μs | 19,28 μs | 21,2% | :white_check_mark: | Measures transaction commit overhead for a small write workload. |
| Transaction rollback | 69,95 μs | 147,09 μs | 77,14 μs | 52,44% | :white_check_mark: | Measures transaction rollback overhead for a small write workload. |

Source files:
- ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Sqlite_DbSqlLikeMem_Benchmarks-report.html
- ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Sqlite_Native_Benchmarks-report.html

## DB2

| Feature | DbSqlLikeMem | Testcontainers | Diff | Percent | Result | Description |
|---|---:|---:|---:|---:|:---:|:---:|
| **AdvancedQuery** |  |  |  |  |  |  |
| Cross apply projection | pending | pending | - | - | - | Complex query benchmark using CROSS APPLY or LATERAL semantics. |
| CTE simple | 150,00 μs | 640.185,17 μs | 640.035,16 μs | 99,98% | :white_check_mark: | Backlog benchmark for common table expressions. |
| Distinct projection | pending | pending | - | - | - | Complex comparison benchmark for DISTINCT projection and deduplication. |
| Group by HAVING | pending | pending | - | - | - | Complex comparison benchmark for grouped aggregates with HAVING. |
| Merge basic | 142,01 μs | 466.082,57 μs | 465.940,56 μs | 99,97% | :white_check_mark: | Backlog benchmark for MERGE-based upsert flows. |
| Multi-join aggregate | pending | pending | - | - | - | Complex comparison benchmark for multi-join aggregate workloads. |
| Outer apply projection | pending | pending | - | - | - | Complex query benchmark using OUTER APPLY or LEFT LATERAL semantics. |
| Parse auto-dialect TOP/LIMIT/FETCH | 0,20 μs | N/A | - | - | - | Parser benchmark for automatic pagination dialect adaptation. |
| Parse complex join | 0,40 μs | N/A | - | - | - | Parser-focused benchmark for larger join trees and predicates. |
| Parse insert returning | 0,23 μs | N/A | - | - | - | Parser benchmark for INSERT ... RETURNING flows. |
| Parse on conflict do update | 0,38 μs | N/A | - | - | - | Parser benchmark for PostgreSQL/SQLite style UPSERT syntax handling. |
| Parse simple select | 0,12 μs | N/A | - | - | - | Parser-focused benchmark to isolate simple SELECT parsing cost. |
| Partition pruning select | 265,55 μs | N/A | - | - | - | Backlog benchmark for partition-pruned read paths. |
| Pivot count | N/A | N/A | - | - | - | Backlog benchmark for PIVOT/UNPIVOT style transformation. |
| Returning insert | 34,98 μs | 440.228,67 μs | 440.193,68 μs | 99,99% | :white_check_mark: | INSERT ... RETURNING / OUTPUT benchmark. |
| Returning update | 57,56 μs | 406.440,63 μs | 406.383,07 μs | 99,99% | :white_check_mark: | UPDATE ... RETURNING / OUTPUT benchmark. |
| Select correlated count | pending | pending | - | - | - | Complex comparison benchmark for correlated subquery aggregation. |
| Select EXISTS predicate | pending | pending | - | - | - | Complex comparison benchmark for EXISTS subqueries over users/orders datasets. |
| Select IN subquery | pending | pending | - | - | - | Complex query benchmark using an IN sub-select predicate. |
| Select scalar subquery | pending | pending | - | - | - | Complex query benchmark using a scalar sub-select. |
| UNION ALL projection | pending | pending | - | - | - | Complex comparison benchmark for UNION ALL projections. |
| Window LAG | 84,96 μs | 754.787,67 μs | 754.702,70 μs | 99,99% | :white_check_mark: | Backlog benchmark for LAG/analytic window processing. |
| Window ROW_NUMBER | 78,97 μs | 668.880,97 μs | 668.802,00 μs | 99,99% | :white_check_mark: | Backlog benchmark for ROW_NUMBER window function. |
| **Batch** |  |  |  |  |  |  |
| Batch insert 10 | 97,04 μs | 513.951,00 μs | 513.853,96 μs | 99,98% | :white_check_mark: | Multi-statement / runner-oriented batch insert scenario. |
| Batch insert 100 | 767,81 μs | 547.370,83 μs | 546.603,02 μs | 99,86% | :white_check_mark: | Multi-statement / runner-oriented batch insert 100 scenario. |
| Batch mixed read/write | 72,57 μs | 570.718,17 μs | 570.645,60 μs | 99,99% | :white_check_mark: | Mixed DML and query batch flow closer to real application scripts. |
| Batch non-query | 95,13 μs | 505.140,47 μs | 505.045,34 μs | 99,98% | :white_check_mark: | Benchmark for pure non-query batch execution. |
| Batch reader multi-result | 61,26 μs | 523.020,43 μs | 522.959,17 μs | 99,99% | :white_check_mark: | ExecuteReader and multi-result batch flow. |
| Batch scalar | 62,24 μs | 491.315,67 μs | 491.253,43 μs | 99,99% | :white_check_mark: | Multi-statement scalar pipeline benchmark. |
| Batch transaction control | 28,81 μs | 355.916,53 μs | 355.887,73 μs | 99,99% | :white_check_mark: | Batch flow with BEGIN/COMMIT/ROLLBACK or equivalent transaction control. |
| Insert batch 10 | 139,85 μs | 535.663,20 μs | 535.523,35 μs | 99,97% | :white_check_mark: | New benchmark for smaller batch size to complement InsertBatch100. |
| Insert batch 100 | 1.194,83 μs | 835.382,47 μs | 834.187,63 μs | 99,86% | :white_check_mark: | Measures the insertion of one hundred rows in a sequential batch workload. |
| Insert batch 100 parallel | 1.470,95 μs | 641.188,60 μs | 639.717,65 μs | 99,77% | :white_check_mark: | Priority benchmark to measure concurrent batch insert throughput. |
| Parse multi-statement batch | 0,42 μs | N/A | - | - | - | Parser benchmark for multi-statement scripts and batch splitting. |
| Row count in batch | 48,70 μs | 530.517,33 μs | 530.468,64 μs | 99,99% | :white_check_mark: | Rowcount tracking across batch statements. |
| **Core** |  |  |  |  |  |  |
| Connection open | 2,03 μs | 5.211,74 μs | 5.209,71 μs | 99,96% | :white_check_mark: | Measures the overhead to create and open a fresh provider connection. |
| Delete by PK | 68,30 μs | 707.416,52 μs | 707.348,22 μs | 99,99% | :white_check_mark: | Measures deleting one row identified by primary key. |
| Insert single row | 38,75 μs | 332.444,90 μs | 332.406,15 μs | 99,99% | :white_check_mark: | Measures a single-row insert path end-to-end. |
| Row count after insert | 18,33 μs | 499.660,20 μs | 499.641,87 μs | 100% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-insert tracking. |
| Row count after select | 39,87 μs | 420.891,13 μs | 420.851,26 μs | 99,99% | :white_check_mark: | FOUND_ROWS()/rowcount-style post-select tracking. |
| Row count after update | 41,43 μs | 666.563,40 μs | 666.521,97 μs | 99,99% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-update tracking. |
| Select by PK | 33,82 μs | 344.591,63 μs | 344.557,81 μs | 99,99% | :white_check_mark: | Measures point lookup by primary key. |
| Select join | 87,30 μs | 700.301,93 μs | 700.214,63 μs | 99,99% | :white_check_mark: | Measures a representative joined read query across benchmark tables. |
| Sequence next value | 6,12 μs | 47.475,02 μs | 47.468,90 μs | 99,99% | :white_check_mark: | Measures obtaining the next value from a database sequence or equivalent. |
| Update by PK | 59,04 μs | 332.390,93 μs | 332.331,89 μs | 99,98% | :white_check_mark: | Measures updating one row identified by primary key. |
| Upsert | 157,01 μs | 579.699,47 μs | 579.542,46 μs | 99,97% | :white_check_mark: | Measures the provider-specific upsert path. |
| **Dialect** |  |  |  |  |  |  |
| Parse string aggregate within group | 0,28 μs | N/A | - | - | - | Parser benchmark for ordered-set aggregate syntax. |
| String aggregate | 108,30 μs | 488.622,23 μs | 488.513,93 μs | 99,98% | :white_check_mark: | Measures provider string aggregation with default ordering/shape. |
| String aggregate custom separator | 93,36 μs | 542.506,90 μs | 542.413,54 μs | 99,98% | :white_check_mark: | Aggregate concatenation with custom separator benchmark. |
| String aggregate distinct | 117,86 μs | 705.921,77 μs | 705.803,90 μs | 99,98% | :white_check_mark: | DISTINCT aggregate concatenation benchmark. |
| String aggregate large group | 727,80 μs | 787.607,83 μs | 786.880,03 μs | 99,91% | :white_check_mark: | Large-group concatenation benchmark to stress aggregation engine. |
| String aggregate ordered | 108,48 μs | 665.251,30 μs | 665.142,82 μs | 99,98% | :white_check_mark: | Ordered STRING_AGG / GROUP_CONCAT / LISTAGG benchmark. |
| **Json** |  |  |  |  |  |  |
| JSON insert cast | 80,35 μs | 7.027,54 μs | 6.947,20 μs | 98,86% | :white_check_mark: | JSON insert/extract flow including type coercion and cast overhead. |
| JSON path read | 83,15 μs | 7.805,89 μs | 7.722,74 μs | 98,93% | :white_check_mark: | Path-oriented JSON extraction with nested traversal. |
| JSON scalar read | 77,05 μs | 8.761,67 μs | 8.684,62 μs | 99,12% | :white_check_mark: | JSON_VALUE / JSON_EXTRACT / operator-based scalar access. |
| Parse JSON extract | 0,20 μs | N/A | - | - | - | Parser benchmark for JSON path extraction expressions. |
| **Setup** |  |  |  |  |  |  |
| Create schema | 12,89 μs | 676.004,23 μs | 675.991,35 μs | 100% | :white_check_mark: | Measures the cost to create the base benchmark schema and required objects. |
| **Temporal** |  |  |  |  |  |  |
| Date scalar | 86,01 μs | 7.331,02 μs | 7.245,01 μs | 98,83% | :white_check_mark: | Measures a representative scalar date/time expression. |
| Temporal current timestamp | 73,22 μs | 6.299,02 μs | 6.225,81 μs | 98,84% | :white_check_mark: | CURRENT_TIMESTAMP / NOW / GETDATE / SYSTIMESTAMP benchmark. |
| Temporal DATEADD | 76,20 μs | 6.857,74 μs | 6.781,55 μs | 98,89% | :white_check_mark: | DATEADD / DATE_ADD / TIMESTAMPADD cross-dialect benchmark. |
| Temporal NOW in ORDER BY | 50,54 μs | 362.751,73 μs | 362.701,19 μs | 99,99% | :white_check_mark: | Sort/order benchmark involving current time expressions. |
| Temporal NOW in WHERE | 38,42 μs | 354.007,77 μs | 353.969,35 μs | 99,99% | :white_check_mark: | Predicate evaluation with current time function. |
| **Transactions** |  |  |  |  |  |  |
| Nested savepoint flow | 138,86 μs | 363.894,37 μs | 363.755,51 μs | 99,96% | :white_check_mark: | Benchmark for nested savepoint orchestration in realistic transactional flows. |
| Release savepoint | 76,04 μs | 8.111,00 μs | 8.034,96 μs | 99,06% | :white_check_mark: | Benchmark for RELEASE SAVEPOINT handling. |
| Rollback to savepoint | 127,22 μs | 374.353,73 μs | 374.226,51 μs | 99,97% | :white_check_mark: | Benchmark for rollback-to-savepoint and snapshot restoration. |
| Savepoint create | 3,30 μs | 6.754,02 μs | 6.750,72 μs | 99,95% | :white_check_mark: | Benchmark for SAVEPOINT creation cost and transaction state tracking. |
| Transaction commit | 38,19 μs | 364.172,27 μs | 364.134,08 μs | 99,99% | :white_check_mark: | Measures transaction commit overhead for a small write workload. |
| Transaction rollback | 35,74 μs | 353.205,15 μs | 353.169,41 μs | 99,99% | :white_check_mark: | Measures transaction rollback overhead for a small write workload. |

Source files:
- ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Db2_DbSqlLikeMem_Benchmarks-report.html
- ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Db2_Testcontainers_Benchmarks-report.html

