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
| Parse insert returning | 0,23 μs | N/A | - | - | - | Parser benchmark for INSERT ... RETURNING flows. |
| Parse on conflict do update | 0,35 μs | N/A | - | - | - | Parser benchmark for PostgreSQL/SQLite style UPSERT syntax handling. |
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
| Batch insert 10 | 97,95 μs | 112.300,22 μs | 112.202,27 μs | 99,91% | :white_check_mark: | Multi-statement / runner-oriented batch insert scenario. |
| Batch insert 100 | 764,46 μs | 136.260,13 μs | 135.495,67 μs | 99,44% | :white_check_mark: | Multi-statement / runner-oriented batch insert 100 scenario. |
| Batch mixed read/write | 73,26 μs | 137.063,61 μs | 136.990,34 μs | 99,95% | :white_check_mark: | Mixed DML and query batch flow closer to real application scripts. |
| Batch non-query | 100,16 μs | 153.197,06 μs | 153.096,90 μs | 99,93% | :white_check_mark: | Benchmark for pure non-query batch execution. |
| Batch reader multi-result | 61,69 μs | 125.895,04 μs | 125.833,35 μs | 99,95% | :white_check_mark: | ExecuteReader and multi-result batch flow. |
| Batch scalar | 73,80 μs | 139.888,06 μs | 139.814,26 μs | 99,95% | :white_check_mark: | Multi-statement scalar pipeline benchmark. |
| Batch transaction control | 31,17 μs | 142.530,68 μs | 142.499,51 μs | 99,98% | :white_check_mark: | Batch flow with BEGIN/COMMIT/ROLLBACK or equivalent transaction control. |
| Insert batch 10 | 139,93 μs | 157.993,22 μs | 157.853,30 μs | 99,91% | :white_check_mark: | New benchmark for smaller batch size to complement InsertBatch100. |
| Insert batch 100 | 1.284,47 μs | 598.319,73 μs | 597.035,27 μs | 99,79% | :white_check_mark: | Measures the insertion of one hundred rows in a sequential batch workload. |
| Insert batch 100 parallel | 2.077,46 μs | 241.722,52 μs | 239.645,06 μs | 99,14% | :white_check_mark: | Priority benchmark to measure concurrent batch insert throughput. |
| Parse multi-statement batch | 0,43 μs | N/A | - | - | - | Parser benchmark for multi-statement scripts and batch splitting. |
| Row count in batch | 49,66 μs | 144.832,13 μs | 144.782,48 μs | 99,97% | :white_check_mark: | Rowcount tracking across batch statements. |
| **Core** |  |  |  |  |  |  |
| Connection open | 2,17 μs | 7.251,46 μs | 7.249,29 μs | 99,97% | :white_check_mark: | Measures the overhead to create and open a fresh provider connection. |
| Delete by PK | 74,85 μs | 152.096,41 μs | 152.021,56 μs | 99,95% | :white_check_mark: | Measures deleting one row identified by primary key. |
| Insert single row | 40,54 μs | 65.498,93 μs | 65.458,38 μs | 99,94% | :white_check_mark: | Measures a single-row insert path end-to-end. |
| Row count after insert | 20,12 μs | 109.313,74 μs | 109.293,62 μs | 99,98% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-insert tracking. |
| Row count after select | 41,77 μs | 123.306,19 μs | 123.264,42 μs | 99,97% | :white_check_mark: | FOUND_ROWS()/rowcount-style post-select tracking. |
| Row count after update | 43,58 μs | 123.692,41 μs | 123.648,82 μs | 99,96% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-update tracking. |
| Select by PK | 34,57 μs | 115.895,87 μs | 115.861,30 μs | 99,97% | :white_check_mark: | Measures point lookup by primary key. |
| Select join | 98,08 μs | 249.172,58 μs | 249.074,50 μs | 99,96% | :white_check_mark: | Measures a representative joined read query across benchmark tables. |
| Sequence next value | N/A | N/A | - | - | - | Measures obtaining the next value from a database sequence or equivalent. |
| Update by PK | 64,19 μs | 125.400,41 μs | 125.336,22 μs | 99,95% | :white_check_mark: | Measures updating one row identified by primary key. |
| Upsert | 80,68 μs | 130.297,95 μs | 130.217,27 μs | 99,94% | :white_check_mark: | Measures the provider-specific upsert path. |
| **Dialect** |  |  |  |  |  |  |
| Parse string aggregate within group | 0,32 μs | N/A | - | - | - | Parser benchmark for ordered-set aggregate syntax. |
| String aggregate | 114,68 μs | 138.468,76 μs | 138.354,08 μs | 99,92% | :white_check_mark: | Measures provider string aggregation with default ordering/shape. |
| String aggregate custom separator | 58,29 μs | 124.957,23 μs | 124.898,93 μs | 99,95% | :white_check_mark: | Aggregate concatenation with custom separator benchmark. |
| String aggregate distinct | 84,18 μs | 132.097,58 μs | 132.013,41 μs | 99,94% | :white_check_mark: | DISTINCT aggregate concatenation benchmark. |
| String aggregate large group | 877,95 μs | 659.513,97 μs | 658.636,01 μs | 99,87% | :white_check_mark: | Large-group concatenation benchmark to stress aggregation engine. |
| String aggregate ordered | 94,47 μs | 134.353,17 μs | 134.258,71 μs | 99,93% | :white_check_mark: | Ordered STRING_AGG / GROUP_CONCAT / LISTAGG benchmark. |
| **Json** |  |  |  |  |  |  |
| JSON insert cast | 51,58 μs | 7.498,21 μs | 7.446,62 μs | 99,31% | :white_check_mark: | JSON insert/extract flow including type coercion and cast overhead. |
| JSON path read | 55,19 μs | 7.887,71 μs | 7.832,52 μs | 99,3% | :white_check_mark: | Path-oriented JSON extraction with nested traversal. |
| JSON scalar read | 50,97 μs | 8.173,01 μs | 8.122,04 μs | 99,38% | :white_check_mark: | JSON_VALUE / JSON_EXTRACT / operator-based scalar access. |
| Parse JSON extract | 0,22 μs | N/A | - | - | - | Parser benchmark for JSON path extraction expressions. |
| **Setup** |  |  |  |  |  |  |
| Create schema | 13,85 μs | 170.606,89 μs | 170.593,04 μs | 99,99% | :white_check_mark: | Measures the cost to create the base benchmark schema and required objects. |
| **Temporal** |  |  |  |  |  |  |
| Date scalar | 18,46 μs | 7.143,48 μs | 7.125,02 μs | 99,74% | :white_check_mark: | Measures a representative scalar date/time expression. |
| Temporal current timestamp | 18,10 μs | 8.484,88 μs | 8.466,78 μs | 99,79% | :white_check_mark: | CURRENT_TIMESTAMP / NOW / GETDATE / SYSTIMESTAMP benchmark. |
| Temporal DATEADD | 33,28 μs | 8.359,78 μs | 8.326,50 μs | 99,6% | :white_check_mark: | DATEADD / DATE_ADD / TIMESTAMPADD cross-dialect benchmark. |
| Temporal NOW in ORDER BY | 72,35 μs | 99.869,12 μs | 99.796,77 μs | 99,93% | :white_check_mark: | Sort/order benchmark involving current time expressions. |
| Temporal NOW in WHERE | 69,41 μs | 101.782,43 μs | 101.713,01 μs | 99,93% | :white_check_mark: | Predicate evaluation with current time function. |
| **Transactions** |  |  |  |  |  |  |
| Nested savepoint flow | 100,78 μs | 101.535,45 μs | 101.434,67 μs | 99,9% | :white_check_mark: | Benchmark for nested savepoint orchestration in realistic transactional flows. |
| Release savepoint | 4,04 μs | 9.428,37 μs | 9.424,33 μs | 99,96% | :white_check_mark: | Benchmark for RELEASE SAVEPOINT handling. |
| Rollback to savepoint | 83,68 μs | 100.775,74 μs | 100.692,05 μs | 99,92% | :white_check_mark: | Benchmark for rollback-to-savepoint and snapshot restoration. |
| Savepoint create | 3,72 μs | 8.798,58 μs | 8.794,86 μs | 99,96% | :white_check_mark: | Benchmark for SAVEPOINT creation cost and transaction state tracking. |
| Transaction commit | 65,03 μs | 104.716,39 μs | 104.651,36 μs | 99,94% | :white_check_mark: | Measures transaction commit overhead for a small write workload. |
| Transaction rollback | 51,34 μs | 103.962,48 μs | 103.911,14 μs | 99,95% | :white_check_mark: | Measures transaction rollback overhead for a small write workload. |

Source files:
- ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.MySql_DbSqlLikeMem_Benchmarks-report.html
- ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.MySql_Testcontainers_Benchmarks-report.html

## SQL Server

| Feature | DbSqlLikeMem | Testcontainers | Diff | Percent | Result | Description |
|---|---:|---:|---:|---:|:---:|:---:|
| **AdvancedQuery** |  |  |  |  |  |  |
| Cross apply projection | pending | pending | - | - | - | Complex query benchmark using CROSS APPLY or LATERAL semantics. |
| CTE simple | 122,51 μs | 48.813,91 μs | 48.691,40 μs | 99,75% | :white_check_mark: | Backlog benchmark for common table expressions. |
| Distinct projection | pending | pending | - | - | - | Complex comparison benchmark for DISTINCT projection and deduplication. |
| Group by HAVING | pending | pending | - | - | - | Complex comparison benchmark for grouped aggregates with HAVING. |
| Merge basic | 425,99 μs | 73.652,74 μs | 73.226,76 μs | 99,42% | :white_check_mark: | Backlog benchmark for MERGE-based upsert flows. |
| Multi-join aggregate | pending | pending | - | - | - | Complex comparison benchmark for multi-join aggregate workloads. |
| Outer apply projection | pending | pending | - | - | - | Complex query benchmark using OUTER APPLY or LEFT LATERAL semantics. |
| Parse auto-dialect TOP/LIMIT/FETCH | 0,46 μs | N/A | - | - | - | Parser benchmark for automatic pagination dialect adaptation. |
| Parse complex join | 0,96 μs | N/A | - | - | - | Parser-focused benchmark for larger join trees and predicates. |
| Parse insert returning | 0,49 μs | N/A | - | - | - | Parser benchmark for INSERT ... RETURNING flows. |
| Parse on conflict do update | 0,62 μs | N/A | - | - | - | Parser benchmark for PostgreSQL/SQLite style UPSERT syntax handling. |
| Parse simple select | 0,15 μs | N/A | - | - | - | Parser-focused benchmark to isolate simple SELECT parsing cost. |
| Partition pruning select | 402,76 μs | N/A | - | - | - | Backlog benchmark for partition-pruned read paths. |
| Pivot count | 169,29 μs | 63.920,44 μs | 63.751,15 μs | 99,74% | :white_check_mark: | Backlog benchmark for PIVOT/UNPIVOT style transformation. |
| Returning insert | 179,69 μs | 52.389,61 μs | 52.209,93 μs | 99,66% | :white_check_mark: | INSERT ... RETURNING / OUTPUT benchmark. |
| Returning update | 126,03 μs | 72.749,48 μs | 72.623,45 μs | 99,83% | :white_check_mark: | UPDATE ... RETURNING / OUTPUT benchmark. |
| Select correlated count | pending | pending | - | - | - | Complex comparison benchmark for correlated subquery aggregation. |
| Select EXISTS predicate | pending | pending | - | - | - | Complex comparison benchmark for EXISTS subqueries over users/orders datasets. |
| Select IN subquery | pending | pending | - | - | - | Complex query benchmark using an IN sub-select predicate. |
| Select scalar subquery | pending | pending | - | - | - | Complex query benchmark using a scalar sub-select. |
| UNION ALL projection | pending | pending | - | - | - | Complex comparison benchmark for UNION ALL projections. |
| Window LAG | 473,84 μs | 66.013,60 μs | 65.539,76 μs | 99,28% | :white_check_mark: | Backlog benchmark for LAG/analytic window processing. |
| Window ROW_NUMBER | 226,33 μs | 60.152,95 μs | 59.926,62 μs | 99,62% | :white_check_mark: | Backlog benchmark for ROW_NUMBER window function. |
| **Batch** |  |  |  |  |  |  |
| Batch insert 10 | 292,91 μs | 83.580,57 μs | 83.287,67 μs | 99,65% | :white_check_mark: | Multi-statement / runner-oriented batch insert scenario. |
| Batch insert 100 | 1.085,23 μs | 59.621,24 μs | 58.536,01 μs | 98,18% | :white_check_mark: | Multi-statement / runner-oriented batch insert 100 scenario. |
| Batch mixed read/write | 260,52 μs | 75.380,39 μs | 75.119,87 μs | 99,65% | :white_check_mark: | Mixed DML and query batch flow closer to real application scripts. |
| Batch non-query | 331,47 μs | 123.939,76 μs | 123.608,28 μs | 99,73% | :white_check_mark: | Benchmark for pure non-query batch execution. |
| Batch reader multi-result | 177,05 μs | 70.039,50 μs | 69.862,44 μs | 99,75% | :white_check_mark: | ExecuteReader and multi-result batch flow. |
| Batch scalar | 242,46 μs | 112.199,73 μs | 111.957,27 μs | 99,78% | :white_check_mark: | Multi-statement scalar pipeline benchmark. |
| Batch transaction control | 79,16 μs | 51.224,84 μs | 51.145,68 μs | 99,85% | :white_check_mark: | Batch flow with BEGIN/COMMIT/ROLLBACK or equivalent transaction control. |
| Insert batch 10 | 406,13 μs | 109.394,43 μs | 108.988,30 μs | 99,63% | :white_check_mark: | New benchmark for smaller batch size to complement InsertBatch100. |
| Insert batch 100 | 2.045,83 μs | 1.273.217,53 μs | 1.271.171,70 μs | 99,84% | :white_check_mark: | Measures the insertion of one hundred rows in a sequential batch workload. |
| Insert batch 100 parallel | 7.600,57 μs | 430.948,03 μs | 423.347,46 μs | 98,24% | :white_check_mark: | Priority benchmark to measure concurrent batch insert throughput. |
| Parse multi-statement batch | 0,78 μs | N/A | - | - | - | Parser benchmark for multi-statement scripts and batch splitting. |
| Row count in batch | 119,14 μs | 68.594,42 μs | 68.475,29 μs | 99,83% | :white_check_mark: | Rowcount tracking across batch statements. |
| **Core** |  |  |  |  |  |  |
| Connection open | 3,24 μs | 19.953,05 μs | 19.949,81 μs | 99,98% | :white_check_mark: | Measures the overhead to create and open a fresh provider connection. |
| Delete by PK | 260,66 μs | 116.152,81 μs | 115.892,15 μs | 99,78% | :white_check_mark: | Measures deleting one row identified by primary key. |
| Insert single row | 141,92 μs | 58.424,83 μs | 58.282,91 μs | 99,76% | :white_check_mark: | Measures a single-row insert path end-to-end. |
| Row count after insert | 45,22 μs | 57.429,09 μs | 57.383,87 μs | 99,92% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-insert tracking. |
| Row count after select | 90,38 μs | 72.043,31 μs | 71.952,93 μs | 99,87% | :white_check_mark: | FOUND_ROWS()/rowcount-style post-select tracking. |
| Row count after update | 79,39 μs | 78.375,28 μs | 78.295,88 μs | 99,9% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-update tracking. |
| Select by PK | 77,29 μs | 66.091,47 μs | 66.014,18 μs | 99,88% | :white_check_mark: | Measures point lookup by primary key. |
| Select join | 368,54 μs | 140.069,15 μs | 139.700,61 μs | 99,74% | :white_check_mark: | Measures a representative joined read query across benchmark tables. |
| Sequence next value | 61,38 μs | 49.712,77 μs | 49.651,39 μs | 99,88% | :white_check_mark: | Measures obtaining the next value from a database sequence or equivalent. |
| Update by PK | 117,09 μs | 82.489,16 μs | 82.372,06 μs | 99,86% | :white_check_mark: | Measures updating one row identified by primary key. |
| Upsert | 294,08 μs | 78.367,13 μs | 78.073,05 μs | 99,62% | :white_check_mark: | Measures the provider-specific upsert path. |
| **Dialect** |  |  |  |  |  |  |
| Parse string aggregate within group | 0,77 μs | N/A | - | - | - | Parser benchmark for ordered-set aggregate syntax. |
| String aggregate | 161,02 μs | 106.716,87 μs | 106.555,85 μs | 99,85% | :white_check_mark: | Measures provider string aggregation with default ordering/shape. |
| String aggregate custom separator | 296,05 μs | 56.666,81 μs | 56.370,76 μs | 99,48% | :white_check_mark: | Aggregate concatenation with custom separator benchmark. |
| String aggregate distinct | 200,45 μs | 79.409,07 μs | 79.208,62 μs | 99,75% | :white_check_mark: | DISTINCT aggregate concatenation benchmark. |
| String aggregate large group | 1.129,21 μs | 421.094,10 μs | 419.964,89 μs | 99,73% | :white_check_mark: | Large-group concatenation benchmark to stress aggregation engine. |
| String aggregate ordered | 169,07 μs | 60.513,91 μs | 60.344,85 μs | 99,72% | :white_check_mark: | Ordered STRING_AGG / GROUP_CONCAT / LISTAGG benchmark. |
| **Json** |  |  |  |  |  |  |
| JSON insert cast | 70,45 μs | 23.141,15 μs | 23.070,70 μs | 99,7% | :white_check_mark: | JSON insert/extract flow including type coercion and cast overhead. |
| JSON path read | 86,76 μs | 28.855,57 μs | 28.768,82 μs | 99,7% | :white_check_mark: | Path-oriented JSON extraction with nested traversal. |
| JSON scalar read | 63,66 μs | 13.723,77 μs | 13.660,10 μs | 99,54% | :white_check_mark: | JSON_VALUE / JSON_EXTRACT / operator-based scalar access. |
| Parse JSON extract | 0,39 μs | N/A | - | - | - | Parser benchmark for JSON path extraction expressions. |
| **Setup** |  |  |  |  |  |  |
| Create schema | 37,09 μs | 95.749,51 μs | 95.712,43 μs | 99,96% | :white_check_mark: | Measures the cost to create the base benchmark schema and required objects. |
| **Temporal** |  |  |  |  |  |  |
| Date scalar | 50,75 μs | 19.959,79 μs | 19.909,04 μs | 99,75% | :white_check_mark: | Measures a representative scalar date/time expression. |
| Temporal current timestamp | 68,22 μs | 17.268,16 μs | 17.199,94 μs | 99,6% | :white_check_mark: | CURRENT_TIMESTAMP / NOW / GETDATE / SYSTIMESTAMP benchmark. |
| Temporal DATEADD | 127,26 μs | 19.549,22 μs | 19.421,96 μs | 99,35% | :white_check_mark: | DATEADD / DATE_ADD / TIMESTAMPADD cross-dialect benchmark. |
| Temporal NOW in ORDER BY | 145,47 μs | 70.367,70 μs | 70.222,24 μs | 99,79% | :white_check_mark: | Sort/order benchmark involving current time expressions. |
| Temporal NOW in WHERE | 133,36 μs | 51.916,66 μs | 51.783,29 μs | 99,74% | :white_check_mark: | Predicate evaluation with current time function. |
| **Transactions** |  |  |  |  |  |  |
| Nested savepoint flow | 454,77 μs | 92.259,79 μs | 91.805,02 μs | 99,51% | :white_check_mark: | Benchmark for nested savepoint orchestration in realistic transactional flows. |
| Release savepoint | 243,90 μs | 20.485,98 μs | 20.242,07 μs | 98,81% | :white_check_mark: | Benchmark for RELEASE SAVEPOINT handling. |
| Rollback to savepoint | 544,13 μs | 66.613,55 μs | 66.069,42 μs | 99,18% | :white_check_mark: | Benchmark for rollback-to-savepoint and snapshot restoration. |
| Savepoint create | 298,71 μs | 20.971,62 μs | 20.672,91 μs | 98,58% | :white_check_mark: | Benchmark for SAVEPOINT creation cost and transaction state tracking. |
| Transaction commit | 117,96 μs | 40.219,23 μs | 40.101,27 μs | 99,71% | :white_check_mark: | Measures transaction commit overhead for a small write workload. |
| Transaction rollback | 124,38 μs | 44.346,67 μs | 44.222,29 μs | 99,72% | :white_check_mark: | Measures transaction rollback overhead for a small write workload. |

Source files:
- ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.SqlServer_DbSqlLikeMem_Benchmarks-report.html
- ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.SqlServer_Testcontainers_Benchmarks-report.html

## SQL Azure

| Feature | DbSqlLikeMem | External | Diff | Percent | Result | Description |
|---|---:|---:|---:|---:|:---:|:---:|
| **AdvancedQuery** |  |  |  |  |  |  |
| Cross apply projection | pending | N/A | - | - | - | Complex query benchmark using CROSS APPLY or LATERAL semantics. |
| CTE simple | 177,46 μs | N/A | - | - | - | Backlog benchmark for common table expressions. |
| Distinct projection | pending | N/A | - | - | - | Complex comparison benchmark for DISTINCT projection and deduplication. |
| Group by HAVING | pending | N/A | - | - | - | Complex comparison benchmark for grouped aggregates with HAVING. |
| Merge basic | 211,86 μs | N/A | - | - | - | Backlog benchmark for MERGE-based upsert flows. |
| Multi-join aggregate | pending | N/A | - | - | - | Complex comparison benchmark for multi-join aggregate workloads. |
| Outer apply projection | pending | N/A | - | - | - | Complex query benchmark using OUTER APPLY or LEFT LATERAL semantics. |
| Parse auto-dialect TOP/LIMIT/FETCH | 0,42 μs | N/A | - | - | - | Parser benchmark for automatic pagination dialect adaptation. |
| Parse complex join | 1,07 μs | N/A | - | - | - | Parser-focused benchmark for larger join trees and predicates. |
| Parse insert returning | 0,46 μs | N/A | - | - | - | Parser benchmark for INSERT ... RETURNING flows. |
| Parse on conflict do update | 0,53 μs | N/A | - | - | - | Parser benchmark for PostgreSQL/SQLite style UPSERT syntax handling. |
| Parse simple select | 0,18 μs | N/A | - | - | - | Parser-focused benchmark to isolate simple SELECT parsing cost. |
| Partition pruning select | 836,56 μs | N/A | - | - | - | Backlog benchmark for partition-pruned read paths. |
| Pivot count | 211,96 μs | N/A | - | - | - | Backlog benchmark for PIVOT/UNPIVOT style transformation. |
| Returning insert | 93,05 μs | N/A | - | - | - | INSERT ... RETURNING / OUTPUT benchmark. |
| Returning update | 188,64 μs | N/A | - | - | - | UPDATE ... RETURNING / OUTPUT benchmark. |
| Select correlated count | pending | N/A | - | - | - | Complex comparison benchmark for correlated subquery aggregation. |
| Select EXISTS predicate | pending | N/A | - | - | - | Complex comparison benchmark for EXISTS subqueries over users/orders datasets. |
| Select IN subquery | pending | N/A | - | - | - | Complex query benchmark using an IN sub-select predicate. |
| Select scalar subquery | pending | N/A | - | - | - | Complex query benchmark using a scalar sub-select. |
| UNION ALL projection | pending | N/A | - | - | - | Complex comparison benchmark for UNION ALL projections. |
| Window LAG | 220,95 μs | N/A | - | - | - | Backlog benchmark for LAG/analytic window processing. |
| Window ROW_NUMBER | 229,40 μs | N/A | - | - | - | Backlog benchmark for ROW_NUMBER window function. |
| **Batch** |  |  |  |  |  |  |
| Batch insert 10 | 345,19 μs | N/A | - | - | - | Multi-statement / runner-oriented batch insert scenario. |
| Batch insert 100 | 1.179,32 μs | N/A | - | - | - | Multi-statement / runner-oriented batch insert 100 scenario. |
| Batch mixed read/write | 219,75 μs | N/A | - | - | - | Mixed DML and query batch flow closer to real application scripts. |
| Batch non-query | 216,55 μs | N/A | - | - | - | Benchmark for pure non-query batch execution. |
| Batch reader multi-result | 193,53 μs | N/A | - | - | - | ExecuteReader and multi-result batch flow. |
| Batch scalar | 203,91 μs | N/A | - | - | - | Multi-statement scalar pipeline benchmark. |
| Batch transaction control | 76,32 μs | N/A | - | - | - | Batch flow with BEGIN/COMMIT/ROLLBACK or equivalent transaction control. |
| Insert batch 10 | 251,23 μs | N/A | - | - | - | New benchmark for smaller batch size to complement InsertBatch100. |
| Insert batch 100 | 1.993,40 μs | N/A | - | - | - | Measures the insertion of one hundred rows in a sequential batch workload. |
| Insert batch 100 parallel | 6.838,10 μs | N/A | - | - | - | Priority benchmark to measure concurrent batch insert throughput. |
| Parse multi-statement batch | 0,84 μs | N/A | - | - | - | Parser benchmark for multi-statement scripts and batch splitting. |
| Row count in batch | 173,24 μs | N/A | - | - | - | Rowcount tracking across batch statements. |
| **Core** |  |  |  |  |  |  |
| Connection open | 5,15 μs | N/A | - | - | - | Measures the overhead to create and open a fresh provider connection. |
| Delete by PK | 169,41 μs | N/A | - | - | - | Measures deleting one row identified by primary key. |
| Insert single row | 230,98 μs | N/A | - | - | - | Measures a single-row insert path end-to-end. |
| Row count after insert | 31,71 μs | N/A | - | - | - | ROWCOUNT/ROW_COUNT/CHANGES style post-insert tracking. |
| Row count after select | 87,99 μs | N/A | - | - | - | FOUND_ROWS()/rowcount-style post-select tracking. |
| Row count after update | 110,38 μs | N/A | - | - | - | ROWCOUNT/ROW_COUNT/CHANGES style post-update tracking. |
| Select by PK | 78,93 μs | N/A | - | - | - | Measures point lookup by primary key. |
| Select join | 251,06 μs | N/A | - | - | - | Measures a representative joined read query across benchmark tables. |
| Sequence next value | 52,29 μs | N/A | - | - | - | Measures obtaining the next value from a database sequence or equivalent. |
| Update by PK | 158,28 μs | N/A | - | - | - | Measures updating one row identified by primary key. |
| Upsert | 269,29 μs | N/A | - | - | - | Measures the provider-specific upsert path. |
| **Dialect** |  |  |  |  |  |  |
| Parse string aggregate within group | 0,69 μs | N/A | - | - | - | Parser benchmark for ordered-set aggregate syntax. |
| String aggregate | 166,11 μs | N/A | - | - | - | Measures provider string aggregation with default ordering/shape. |
| String aggregate custom separator | 376,82 μs | N/A | - | - | - | Aggregate concatenation with custom separator benchmark. |
| String aggregate distinct | 161,66 μs | N/A | - | - | - | DISTINCT aggregate concatenation benchmark. |
| String aggregate large group | 998,19 μs | N/A | - | - | - | Large-group concatenation benchmark to stress aggregation engine. |
| String aggregate ordered | 228,84 μs | N/A | - | - | - | Ordered STRING_AGG / GROUP_CONCAT / LISTAGG benchmark. |
| **Json** |  |  |  |  |  |  |
| JSON insert cast | 69,27 μs | N/A | - | - | - | JSON insert/extract flow including type coercion and cast overhead. |
| JSON path read | 162,32 μs | N/A | - | - | - | Path-oriented JSON extraction with nested traversal. |
| JSON scalar read | 81,71 μs | N/A | - | - | - | JSON_VALUE / JSON_EXTRACT / operator-based scalar access. |
| Parse JSON extract | 0,29 μs | N/A | - | - | - | Parser benchmark for JSON path extraction expressions. |
| **Setup** |  |  |  |  |  |  |
| Create schema | 21,35 μs | N/A | - | - | - | Measures the cost to create the base benchmark schema and required objects. |
| **Temporal** |  |  |  |  |  |  |
| Date scalar | 62,64 μs | N/A | - | - | - | Measures a representative scalar date/time expression. |
| Temporal current timestamp | 51,70 μs | N/A | - | - | - | CURRENT_TIMESTAMP / NOW / GETDATE / SYSTIMESTAMP benchmark. |
| Temporal DATEADD | 77,43 μs | N/A | - | - | - | DATEADD / DATE_ADD / TIMESTAMPADD cross-dialect benchmark. |
| Temporal NOW in ORDER BY | 140,68 μs | N/A | - | - | - | Sort/order benchmark involving current time expressions. |
| Temporal NOW in WHERE | 204,43 μs | N/A | - | - | - | Predicate evaluation with current time function. |
| **Transactions** |  |  |  |  |  |  |
| Nested savepoint flow | 502,02 μs | N/A | - | - | - | Benchmark for nested savepoint orchestration in realistic transactional flows. |
| Release savepoint | 279,06 μs | N/A | - | - | - | Benchmark for RELEASE SAVEPOINT handling. |
| Rollback to savepoint | 465,55 μs | N/A | - | - | - | Benchmark for rollback-to-savepoint and snapshot restoration. |
| Savepoint create | 300,02 μs | N/A | - | - | - | Benchmark for SAVEPOINT creation cost and transaction state tracking. |
| Transaction commit | 124,82 μs | N/A | - | - | - | Measures transaction commit overhead for a small write workload. |
| Transaction rollback | 130,80 μs | N/A | - | - | - | Measures transaction rollback overhead for a small write workload. |

Source files:
- ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.SqlAzure_DbSqlLikeMem_Benchmarks-report.html

## Oracle

| Feature | DbSqlLikeMem | Testcontainers | Diff | Percent | Result | Description |
|---|---:|---:|---:|---:|:---:|:---:|
| **AdvancedQuery** |  |  |  |  |  |  |
| Cross apply projection | pending | pending | - | - | - | Complex query benchmark using CROSS APPLY or LATERAL semantics. |
| CTE simple | 51,61 μs | 112.822,30 μs | 112.770,69 μs | 99,95% | :white_check_mark: | Backlog benchmark for common table expressions. |
| Distinct projection | pending | pending | - | - | - | Complex comparison benchmark for DISTINCT projection and deduplication. |
| Group by HAVING | pending | pending | - | - | - | Complex comparison benchmark for grouped aggregates with HAVING. |
| Merge basic | N/A | N/A | - | - | - | Backlog benchmark for MERGE-based upsert flows. |
| Multi-join aggregate | pending | pending | - | - | - | Complex comparison benchmark for multi-join aggregate workloads. |
| Outer apply projection | pending | pending | - | - | - | Complex query benchmark using OUTER APPLY or LEFT LATERAL semantics. |
| Parse auto-dialect TOP/LIMIT/FETCH | 0,21 μs | N/A | - | - | - | Parser benchmark for automatic pagination dialect adaptation. |
| Parse complex join | 0,45 μs | N/A | - | - | - | Parser-focused benchmark for larger join trees and predicates. |
| Parse insert returning | 0,23 μs | N/A | - | - | - | Parser benchmark for INSERT ... RETURNING flows. |
| Parse on conflict do update | 0,32 μs | N/A | - | - | - | Parser benchmark for PostgreSQL/SQLite style UPSERT syntax handling. |
| Parse simple select | 0,12 μs | N/A | - | - | - | Parser-focused benchmark to isolate simple SELECT parsing cost. |
| Partition pruning select | 303,22 μs | N/A | - | - | - | Backlog benchmark for partition-pruned read paths. |
| Pivot count | N/A | N/A | - | - | - | Backlog benchmark for PIVOT/UNPIVOT style transformation. |
| Returning insert | 39,21 μs | 103.212,09 μs | 103.172,88 μs | 99,96% | :white_check_mark: | INSERT ... RETURNING / OUTPUT benchmark. |
| Returning update | 62,78 μs | 123.806,41 μs | 123.743,63 μs | 99,95% | :white_check_mark: | UPDATE ... RETURNING / OUTPUT benchmark. |
| Select correlated count | pending | pending | - | - | - | Complex comparison benchmark for correlated subquery aggregation. |
| Select EXISTS predicate | pending | pending | - | - | - | Complex comparison benchmark for EXISTS subqueries over users/orders datasets. |
| Select IN subquery | pending | pending | - | - | - | Complex query benchmark using an IN sub-select predicate. |
| Select scalar subquery | pending | pending | - | - | - | Complex query benchmark using a scalar sub-select. |
| UNION ALL projection | pending | pending | - | - | - | Complex comparison benchmark for UNION ALL projections. |
| Window LAG | 86,58 μs | 125.070,97 μs | 124.984,39 μs | 99,93% | :white_check_mark: | Backlog benchmark for LAG/analytic window processing. |
| Window ROW_NUMBER | 88,94 μs | 143.596,38 μs | 143.507,44 μs | 99,94% | :white_check_mark: | Backlog benchmark for ROW_NUMBER window function. |
| **Batch** |  |  |  |  |  |  |
| Batch insert 10 | 119,83 μs | 121.565,12 μs | 121.445,29 μs | 99,9% | :white_check_mark: | Multi-statement / runner-oriented batch insert scenario. |
| Batch insert 100 | 918,32 μs | 128.223,53 μs | 127.305,20 μs | 99,28% | :white_check_mark: | Multi-statement / runner-oriented batch insert 100 scenario. |
| Batch mixed read/write | 79,07 μs | 127.343,73 μs | 127.264,66 μs | 99,94% | :white_check_mark: | Mixed DML and query batch flow closer to real application scripts. |
| Batch non-query | 108,28 μs | 125.353,78 μs | 125.245,50 μs | 99,91% | :white_check_mark: | Benchmark for pure non-query batch execution. |
| Batch reader multi-result | 71,91 μs | 134.821,32 μs | 134.749,41 μs | 99,95% | :white_check_mark: | ExecuteReader and multi-result batch flow. |
| Batch scalar | 70,67 μs | 145.227,14 μs | 145.156,47 μs | 99,95% | :white_check_mark: | Multi-statement scalar pipeline benchmark. |
| Batch transaction control | 34,53 μs | 144.036,42 μs | 144.001,90 μs | 99,98% | :white_check_mark: | Batch flow with BEGIN/COMMIT/ROLLBACK or equivalent transaction control. |
| Insert batch 10 | 153,59 μs | 164.444,48 μs | 164.290,89 μs | 99,91% | :white_check_mark: | New benchmark for smaller batch size to complement InsertBatch100. |
| Insert batch 100 | 1.408,35 μs | 635.816,37 μs | 634.408,01 μs | 99,78% | :white_check_mark: | Measures the insertion of one hundred rows in a sequential batch workload. |
| Insert batch 100 parallel | 2.155,80 μs | 16.820.983,67 μs | 16.818.827,87 μs | 99,99% | :white_check_mark: | Priority benchmark to measure concurrent batch insert throughput. |
| Parse multi-statement batch | 0,43 μs | N/A | - | - | - | Parser benchmark for multi-statement scripts and batch splitting. |
| Row count in batch | 53,51 μs | 126.848,06 μs | 126.794,55 μs | 99,96% | :white_check_mark: | Rowcount tracking across batch statements. |
| **Core** |  |  |  |  |  |  |
| Connection open | 2,22 μs | 36.354,55 μs | 36.352,33 μs | 99,99% | :white_check_mark: | Measures the overhead to create and open a fresh provider connection. |
| Delete by PK | 80,00 μs | 143.269,10 μs | 143.189,10 μs | 99,94% | :white_check_mark: | Measures deleting one row identified by primary key. |
| Insert single row | 37,85 μs | 120.402,60 μs | 120.364,75 μs | 99,97% | :white_check_mark: | Measures a single-row insert path end-to-end. |
| Row count after insert | 20,79 μs | 122.996,09 μs | 122.975,29 μs | 99,98% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-insert tracking. |
| Row count after select | 45,07 μs | 136.193,09 μs | 136.148,02 μs | 99,97% | :white_check_mark: | FOUND_ROWS()/rowcount-style post-select tracking. |
| Row count after update | 48,74 μs | 129.213,38 μs | 129.164,64 μs | 99,96% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-update tracking. |
| Select by PK | 37,05 μs | 145.780,88 μs | 145.743,83 μs | 99,97% | :white_check_mark: | Measures point lookup by primary key. |
| Select join | 101,82 μs | 205.567,89 μs | 205.466,07 μs | 99,95% | :white_check_mark: | Measures a representative joined read query across benchmark tables. |
| Sequence next value | 24,95 μs | 66.708,23 μs | 66.683,28 μs | 99,96% | :white_check_mark: | Measures obtaining the next value from a database sequence or equivalent. |
| Update by PK | 68,88 μs | 147.659,71 μs | 147.590,83 μs | 99,95% | :white_check_mark: | Measures updating one row identified by primary key. |
| Upsert | 109,94 μs | 172.834,34 μs | 172.724,41 μs | 99,94% | :white_check_mark: | Measures the provider-specific upsert path. |
| **Dialect** |  |  |  |  |  |  |
| Parse string aggregate within group | 0,26 μs | N/A | - | - | - | Parser benchmark for ordered-set aggregate syntax. |
| String aggregate | 88,09 μs | 148.117,46 μs | 148.029,37 μs | 99,94% | :white_check_mark: | Measures provider string aggregation with default ordering/shape. |
| String aggregate custom separator | 69,08 μs | 148.451,08 μs | 148.382,01 μs | 99,95% | :white_check_mark: | Aggregate concatenation with custom separator benchmark. |
| String aggregate distinct | 90,63 μs | 161.957,46 μs | 161.866,83 μs | 99,94% | :white_check_mark: | DISTINCT aggregate concatenation benchmark. |
| String aggregate large group | 738,52 μs | 359.687,93 μs | 358.949,41 μs | 99,79% | :white_check_mark: | Large-group concatenation benchmark to stress aggregation engine. |
| String aggregate ordered | 81,05 μs | 142.329,85 μs | 142.248,80 μs | 99,94% | :white_check_mark: | Ordered STRING_AGG / GROUP_CONCAT / LISTAGG benchmark. |
| **Json** |  |  |  |  |  |  |
| JSON insert cast | 23,34 μs | 53.475,95 μs | 53.452,61 μs | 99,96% | :white_check_mark: | JSON insert/extract flow including type coercion and cast overhead. |
| JSON path read | 27,32 μs | 51.747,29 μs | 51.719,97 μs | 99,95% | :white_check_mark: | Path-oriented JSON extraction with nested traversal. |
| JSON scalar read | 27,49 μs | 49.731,48 μs | 49.703,99 μs | 99,94% | :white_check_mark: | JSON_VALUE / JSON_EXTRACT / operator-based scalar access. |
| Parse JSON extract | 0,17 μs | N/A | - | - | - | Parser benchmark for JSON path extraction expressions. |
| **Setup** |  |  |  |  |  |  |
| Create schema | 13,80 μs | 101.552,50 μs | 101.538,70 μs | 99,99% | :white_check_mark: | Measures the cost to create the base benchmark schema and required objects. |
| **Temporal** |  |  |  |  |  |  |
| Date scalar | 16,26 μs | 58.675,71 μs | 58.659,45 μs | 99,97% | :white_check_mark: | Measures a representative scalar date/time expression. |
| Temporal current timestamp | 13,74 μs | 66.509,14 μs | 66.495,41 μs | 99,98% | :white_check_mark: | CURRENT_TIMESTAMP / NOW / GETDATE / SYSTIMESTAMP benchmark. |
| Temporal DATEADD | 26,27 μs | 54.414,42 μs | 54.388,15 μs | 99,95% | :white_check_mark: | DATEADD / DATE_ADD / TIMESTAMPADD cross-dialect benchmark. |
| Temporal NOW in ORDER BY | 62,68 μs | 184.684,87 μs | 184.622,19 μs | 99,97% | :white_check_mark: | Sort/order benchmark involving current time expressions. |
| Temporal NOW in WHERE | 44,85 μs | 206.752,97 μs | 206.708,12 μs | 99,98% | :white_check_mark: | Predicate evaluation with current time function. |
| **Transactions** |  |  |  |  |  |  |
| Nested savepoint flow | 75,27 μs | 216.544,76 μs | 216.469,49 μs | 99,97% | :white_check_mark: | Benchmark for nested savepoint orchestration in realistic transactional flows. |
| Release savepoint | 3,65 μs | 77.880,50 μs | 77.876,85 μs | 100% | :white_check_mark: | Benchmark for RELEASE SAVEPOINT handling. |
| Rollback to savepoint | 57,10 μs | 174.756,80 μs | 174.699,70 μs | 99,97% | :white_check_mark: | Benchmark for rollback-to-savepoint and snapshot restoration. |
| Savepoint create | 3,33 μs | 58.268,62 μs | 58.265,29 μs | 99,99% | :white_check_mark: | Benchmark for SAVEPOINT creation cost and transaction state tracking. |
| Transaction commit | 41,23 μs | 191.887,90 μs | 191.846,67 μs | 99,98% | :white_check_mark: | Measures transaction commit overhead for a small write workload. |
| Transaction rollback | 35,24 μs | 195.772,54 μs | 195.737,31 μs | 99,98% | :white_check_mark: | Measures transaction rollback overhead for a small write workload. |

Source files:
- ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Oracle_DbSqlLikeMem_Benchmarks-report.html
- ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Oracle_Testcontainers_Benchmarks-report.html

## PostgreSQL / Npgsql

| Feature | DbSqlLikeMem | Testcontainers | Diff | Percent | Result | Description |
|---|---:|---:|---:|---:|:---:|:---:|
| **AdvancedQuery** |  |  |  |  |  |  |
| Cross apply projection | pending | pending | - | - | - | Complex query benchmark using CROSS APPLY or LATERAL semantics. |
| CTE simple | 85,42 μs | 26.174,81 μs | 26.089,39 μs | 99,67% | :white_check_mark: | Backlog benchmark for common table expressions. |
| Distinct projection | pending | pending | - | - | - | Complex comparison benchmark for DISTINCT projection and deduplication. |
| Group by HAVING | pending | pending | - | - | - | Complex comparison benchmark for grouped aggregates with HAVING. |
| Merge basic | 77,63 μs | 28.113,53 μs | 28.035,90 μs | 99,72% | :white_check_mark: | Backlog benchmark for MERGE-based upsert flows. |
| Multi-join aggregate | pending | pending | - | - | - | Complex comparison benchmark for multi-join aggregate workloads. |
| Outer apply projection | pending | pending | - | - | - | Complex query benchmark using OUTER APPLY or LEFT LATERAL semantics. |
| Parse auto-dialect TOP/LIMIT/FETCH | 0,28 μs | N/A | - | - | - | Parser benchmark for automatic pagination dialect adaptation. |
| Parse complex join | 0,53 μs | N/A | - | - | - | Parser-focused benchmark for larger join trees and predicates. |
| Parse insert returning | 0,27 μs | N/A | - | - | - | Parser benchmark for INSERT ... RETURNING flows. |
| Parse on conflict do update | 0,41 μs | N/A | - | - | - | Parser benchmark for PostgreSQL/SQLite style UPSERT syntax handling. |
| Parse simple select | 0,16 μs | N/A | - | - | - | Parser-focused benchmark to isolate simple SELECT parsing cost. |
| Partition pruning select | 376,13 μs | N/A | - | - | - | Backlog benchmark for partition-pruned read paths. |
| Pivot count | N/A | N/A | - | - | - | Backlog benchmark for PIVOT/UNPIVOT style transformation. |
| Returning insert | 46,16 μs | 28.003,62 μs | 27.957,46 μs | 99,84% | :white_check_mark: | INSERT ... RETURNING / OUTPUT benchmark. |
| Returning update | 93,06 μs | 28.746,98 μs | 28.653,92 μs | 99,68% | :white_check_mark: | UPDATE ... RETURNING / OUTPUT benchmark. |
| Select correlated count | pending | pending | - | - | - | Complex comparison benchmark for correlated subquery aggregation. |
| Select EXISTS predicate | pending | pending | - | - | - | Complex comparison benchmark for EXISTS subqueries over users/orders datasets. |
| Select IN subquery | pending | pending | - | - | - | Complex query benchmark using an IN sub-select predicate. |
| Select scalar subquery | pending | pending | - | - | - | Complex query benchmark using a scalar sub-select. |
| UNION ALL projection | pending | pending | - | - | - | Complex comparison benchmark for UNION ALL projections. |
| Window LAG | 126,89 μs | 39.224,06 μs | 39.097,17 μs | 99,68% | :white_check_mark: | Backlog benchmark for LAG/analytic window processing. |
| Window ROW_NUMBER | 127,82 μs | 31.530,31 μs | 31.402,49 μs | 99,59% | :white_check_mark: | Backlog benchmark for ROW_NUMBER window function. |
| **Batch** |  |  |  |  |  |  |
| Batch insert 10 | 137,97 μs | 38.801,35 μs | 38.663,39 μs | 99,64% | :white_check_mark: | Multi-statement / runner-oriented batch insert scenario. |
| Batch insert 100 | 993,70 μs | 34.715,76 μs | 33.722,06 μs | 97,14% | :white_check_mark: | Multi-statement / runner-oriented batch insert 100 scenario. |
| Batch mixed read/write | 113,57 μs | 26.654,27 μs | 26.540,70 μs | 99,57% | :white_check_mark: | Mixed DML and query batch flow closer to real application scripts. |
| Batch non-query | 158,64 μs | 31.554,12 μs | 31.395,48 μs | 99,5% | :white_check_mark: | Benchmark for pure non-query batch execution. |
| Batch reader multi-result | 103,31 μs | 30.970,48 μs | 30.867,17 μs | 99,67% | :white_check_mark: | ExecuteReader and multi-result batch flow. |
| Batch scalar | 105,61 μs | 31.521,95 μs | 31.416,34 μs | 99,66% | :white_check_mark: | Multi-statement scalar pipeline benchmark. |
| Batch transaction control | 42,51 μs | 28.811,13 μs | 28.768,62 μs | 99,85% | :white_check_mark: | Batch flow with BEGIN/COMMIT/ROLLBACK or equivalent transaction control. |
| Insert batch 10 | 200,23 μs | 62.331,44 μs | 62.131,21 μs | 99,68% | :white_check_mark: | New benchmark for smaller batch size to complement InsertBatch100. |
| Insert batch 100 | 1.721,10 μs | 352.903,73 μs | 351.182,63 μs | 99,51% | :white_check_mark: | Measures the insertion of one hundred rows in a sequential batch workload. |
| Insert batch 100 parallel | 2.194,21 μs | 715.998,98 μs | 713.804,77 μs | 99,69% | :white_check_mark: | Priority benchmark to measure concurrent batch insert throughput. |
| Parse multi-statement batch | 0,55 μs | N/A | - | - | - | Parser benchmark for multi-statement scripts and batch splitting. |
| Row count in batch | 85,13 μs | 33.618,90 μs | 33.533,77 μs | 99,75% | :white_check_mark: | Rowcount tracking across batch statements. |
| **Core** |  |  |  |  |  |  |
| Connection open | 2,48 μs | 18.346,89 μs | 18.344,41 μs | 99,99% | :white_check_mark: | Measures the overhead to create and open a fresh provider connection. |
| Delete by PK | 118,17 μs | 37.265,34 μs | 37.147,17 μs | 99,68% | :white_check_mark: | Measures deleting one row identified by primary key. |
| Insert single row | 65,63 μs | 29.206,84 μs | 29.141,22 μs | 99,78% | :white_check_mark: | Measures a single-row insert path end-to-end. |
| Row count after insert | 28,51 μs | 27.738,35 μs | 27.709,83 μs | 99,9% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-insert tracking. |
| Row count after select | 61,40 μs | 37.974,08 μs | 37.912,69 μs | 99,84% | :white_check_mark: | FOUND_ROWS()/rowcount-style post-select tracking. |
| Row count after update | 65,34 μs | 35.138,65 μs | 35.073,32 μs | 99,81% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-update tracking. |
| Select by PK | 52,18 μs | 38.846,88 μs | 38.794,70 μs | 99,87% | :white_check_mark: | Measures point lookup by primary key. |
| Select join | 144,39 μs | 91.532,49 μs | 91.388,10 μs | 99,84% | :white_check_mark: | Measures a representative joined read query across benchmark tables. |
| Sequence next value | 35,15 μs | 23.932,48 μs | 23.897,34 μs | 99,85% | :white_check_mark: | Measures obtaining the next value from a database sequence or equivalent. |
| Update by PK | 94,86 μs | 32.554,90 μs | 32.460,04 μs | 99,71% | :white_check_mark: | Measures updating one row identified by primary key. |
| Upsert | 76,75 μs | 30.963,19 μs | 30.886,44 μs | 99,75% | :white_check_mark: | Measures the provider-specific upsert path. |
| **Dialect** |  |  |  |  |  |  |
| Parse string aggregate within group | 0,31 μs | N/A | - | - | - | Parser benchmark for ordered-set aggregate syntax. |
| String aggregate | 108,03 μs | 34.651,26 μs | 34.543,23 μs | 99,69% | :white_check_mark: | Measures provider string aggregation with default ordering/shape. |
| String aggregate custom separator | 96,92 μs | 33.686,72 μs | 33.589,80 μs | 99,71% | :white_check_mark: | Aggregate concatenation with custom separator benchmark. |
| String aggregate distinct | 127,44 μs | 35.316,74 μs | 35.189,29 μs | 99,64% | :white_check_mark: | DISTINCT aggregate concatenation benchmark. |
| String aggregate large group | 835,63 μs | 192.693,02 μs | 191.857,39 μs | 99,57% | :white_check_mark: | Large-group concatenation benchmark to stress aggregation engine. |
| String aggregate ordered | 115,53 μs | 34.326,12 μs | 34.210,59 μs | 99,66% | :white_check_mark: | Ordered STRING_AGG / GROUP_CONCAT / LISTAGG benchmark. |
| **Json** |  |  |  |  |  |  |
| JSON insert cast | 52,33 μs | 13.232,78 μs | 13.180,44 μs | 99,6% | :white_check_mark: | JSON insert/extract flow including type coercion and cast overhead. |
| JSON path read | 82,61 μs | 13.697,30 μs | 13.614,70 μs | 99,4% | :white_check_mark: | Path-oriented JSON extraction with nested traversal. |
| JSON scalar read | 52,01 μs | 13.651,38 μs | 13.599,37 μs | 99,62% | :white_check_mark: | JSON_VALUE / JSON_EXTRACT / operator-based scalar access. |
| Parse JSON extract | 0,21 μs | N/A | - | - | - | Parser benchmark for JSON path extraction expressions. |
| **Setup** |  |  |  |  |  |  |
| Create schema | 18,51 μs | 43.847,44 μs | 43.828,92 μs | 99,96% | :white_check_mark: | Measures the cost to create the base benchmark schema and required objects. |
| **Temporal** |  |  |  |  |  |  |
| Date scalar | 17,93 μs | 16.063,67 μs | 16.045,74 μs | 99,89% | :white_check_mark: | Measures a representative scalar date/time expression. |
| Temporal current timestamp | 18,35 μs | 12.804,12 μs | 12.785,78 μs | 99,86% | :white_check_mark: | CURRENT_TIMESTAMP / NOW / GETDATE / SYSTIMESTAMP benchmark. |
| Temporal DATEADD | 106,93 μs | 11.774,53 μs | 11.667,59 μs | 99,09% | :white_check_mark: | DATEADD / DATE_ADD / TIMESTAMPADD cross-dialect benchmark. |
| Temporal NOW in ORDER BY | 78,51 μs | 28.473,37 μs | 28.394,85 μs | 99,72% | :white_check_mark: | Sort/order benchmark involving current time expressions. |
| Temporal NOW in WHERE | 70,60 μs | 26.089,72 μs | 26.019,12 μs | 99,73% | :white_check_mark: | Predicate evaluation with current time function. |
| **Transactions** |  |  |  |  |  |  |
| Nested savepoint flow | 109,45 μs | 34.173,85 μs | 34.064,40 μs | 99,68% | :white_check_mark: | Benchmark for nested savepoint orchestration in realistic transactional flows. |
| Release savepoint | 4,47 μs | 13.444,31 μs | 13.439,84 μs | 99,97% | :white_check_mark: | Benchmark for RELEASE SAVEPOINT handling. |
| Rollback to savepoint | 88,12 μs | 26.664,59 μs | 26.576,47 μs | 99,67% | :white_check_mark: | Benchmark for rollback-to-savepoint and snapshot restoration. |
| Savepoint create | 4,69 μs | 10.374,32 μs | 10.369,63 μs | 99,95% | :white_check_mark: | Benchmark for SAVEPOINT creation cost and transaction state tracking. |
| Transaction commit | 67,73 μs | 26.636,49 μs | 26.568,76 μs | 99,75% | :white_check_mark: | Measures transaction commit overhead for a small write workload. |
| Transaction rollback | 52,77 μs | 21.703,53 μs | 21.650,76 μs | 99,76% | :white_check_mark: | Measures transaction rollback overhead for a small write workload. |

Source files:
- ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Npgsql_DbSqlLikeMem_Benchmarks-report.html
- ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Npgsql_Testcontainers_Benchmarks-report.html

## SQLite

| Feature | DbSqlLikeMem | Native | Diff | Percent | Result | Description |
|---|---:|---:|---:|---:|:---:|:---:|
| **AdvancedQuery** |  |  |  |  |  |  |
| Cross apply projection | N/A | N/A | - | - | - | Complex query benchmark using CROSS APPLY or LATERAL semantics. |
| CTE simple | 103,70 μs | 157,16 μs | 53,46 μs | 34,01% | :white_check_mark: | Backlog benchmark for common table expressions. |
| Distinct projection | pending | pending | - | - | - | Complex comparison benchmark for DISTINCT projection and deduplication. |
| Group by HAVING | pending | pending | - | - | - | Complex comparison benchmark for grouped aggregates with HAVING. |
| Merge basic | N/A | N/A | - | - | - | Backlog benchmark for MERGE-based upsert flows. |
| Multi-join aggregate | pending | pending | - | - | - | Complex comparison benchmark for multi-join aggregate workloads. |
| Outer apply projection | N/A | N/A | - | - | - | Complex query benchmark using OUTER APPLY or LEFT LATERAL semantics. |
| Parse auto-dialect TOP/LIMIT/FETCH | 0,34 μs | N/A | - | - | - | Parser benchmark for automatic pagination dialect adaptation. |
| Parse complex join | 1,15 μs | N/A | - | - | - | Parser-focused benchmark for larger join trees and predicates. |
| Parse insert returning | 0,44 μs | N/A | - | - | - | Parser benchmark for INSERT ... RETURNING flows. |
| Parse on conflict do update | 0,89 μs | N/A | - | - | - | Parser benchmark for PostgreSQL/SQLite style UPSERT syntax handling. |
| Parse simple select | 0,35 μs | N/A | - | - | - | Parser-focused benchmark to isolate simple SELECT parsing cost. |
| Partition pruning select | 641,60 μs | N/A | - | - | - | Backlog benchmark for partition-pruned read paths. |
| Pivot count | N/A | N/A | - | - | - | Backlog benchmark for PIVOT/UNPIVOT style transformation. |
| Returning insert | 137,90 μs | 90,45 μs | -47,44 μs | -52,45% | :x: | INSERT ... RETURNING / OUTPUT benchmark. |
| Returning update | 89,46 μs | 77,09 μs | -12,37 μs | -16,05% | :x: | UPDATE ... RETURNING / OUTPUT benchmark. |
| Select correlated count | pending | pending | - | - | - | Complex comparison benchmark for correlated subquery aggregation. |
| Select EXISTS predicate | pending | pending | - | - | - | Complex comparison benchmark for EXISTS subqueries over users/orders datasets. |
| Select IN subquery | pending | pending | - | - | - | Complex query benchmark using an IN sub-select predicate. |
| Select scalar subquery | pending | pending | - | - | - | Complex query benchmark using a scalar sub-select. |
| UNION ALL projection | pending | pending | - | - | - | Complex comparison benchmark for UNION ALL projections. |
| Window LAG | 151,57 μs | 99,81 μs | -51,75 μs | -51,85% | :x: | Backlog benchmark for LAG/analytic window processing. |
| Window ROW_NUMBER | 149,30 μs | 96,21 μs | -53,09 μs | -55,17% | :x: | Backlog benchmark for ROW_NUMBER window function. |
| **Batch** |  |  |  |  |  |  |
| Batch insert 10 | 209,25 μs | 85,72 μs | -123,53 μs | -144,12% | :x: | Multi-statement / runner-oriented batch insert scenario. |
| Batch insert 100 | 2.475,79 μs | 285,66 μs | -2.190,13 μs | -766,7% | :x: | Multi-statement / runner-oriented batch insert 100 scenario. |
| Batch mixed read/write | 152,89 μs | 96,66 μs | -56,23 μs | -58,18% | :x: | Mixed DML and query batch flow closer to real application scripts. |
| Batch non-query | 169,27 μs | 106,16 μs | -63,11 μs | -59,45% | :x: | Benchmark for pure non-query batch execution. |
| Batch reader multi-result | 133,18 μs | 101,80 μs | -31,38 μs | -30,82% | :x: | ExecuteReader and multi-result batch flow. |
| Batch scalar | 101,83 μs | 65,03 μs | -36,80 μs | -56,58% | :x: | Multi-statement scalar pipeline benchmark. |
| Batch transaction control | 162,56 μs | 125,52 μs | -37,04 μs | -29,51% | :x: | Batch flow with BEGIN/COMMIT/ROLLBACK or equivalent transaction control. |
| Insert batch 10 | 233,65 μs | 127,80 μs | -105,85 μs | -82,83% | :x: | New benchmark for smaller batch size to complement InsertBatch100. |
| Insert batch 100 | 3.563,72 μs | 813,53 μs | -2.750,19 μs | -338,06% | :x: | Measures the insertion of one hundred rows in a sequential batch workload. |
| Insert batch 100 parallel | 4.006,74 μs | 21.814,41 μs | 17.807,67 μs | 81,63% | :white_check_mark: | Priority benchmark to measure concurrent batch insert throughput. |
| Parse multi-statement batch | 1,12 μs | N/A | - | - | - | Parser benchmark for multi-statement scripts and batch splitting. |
| Row count in batch | 76,44 μs | 87,55 μs | 11,11 μs | 12,69% | :white_check_mark: | Rowcount tracking across batch statements. |
| **Core** |  |  |  |  |  |  |
| Connection open | 4,19 μs | 9,98 μs | 5,79 μs | 57,99% | :white_check_mark: | Measures the overhead to create and open a fresh provider connection. |
| Delete by PK | 162,35 μs | 99,44 μs | -62,91 μs | -63,27% | :x: | Measures deleting one row identified by primary key. |
| Insert single row | 53,18 μs | 69,00 μs | 15,81 μs | 22,92% | :white_check_mark: | Measures a single-row insert path end-to-end. |
| Row count after insert | 33,59 μs | 61,52 μs | 27,93 μs | 45,4% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-insert tracking. |
| Row count after select | 75,42 μs | 79,70 μs | 4,28 μs | 5,38% | :white_check_mark: | FOUND_ROWS()/rowcount-style post-select tracking. |
| Row count after update | 69,12 μs | 93,93 μs | 24,82 μs | 26,42% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-update tracking. |
| Select by PK | 122,92 μs | 70,81 μs | -52,10 μs | -73,57% | :x: | Measures point lookup by primary key. |
| Select join | 153,86 μs | 162,40 μs | 8,54 μs | 5,26% | :white_check_mark: | Measures a representative joined read query across benchmark tables. |
| Sequence next value | N/A | N/A | - | - | - | Measures obtaining the next value from a database sequence or equivalent. |
| Update by PK | 131,23 μs | 75,17 μs | -56,06 μs | -74,58% | :x: | Measures updating one row identified by primary key. |
| Upsert | 100,65 μs | 88,08 μs | -12,57 μs | -14,27% | :x: | Measures the provider-specific upsert path. |
| **Dialect** |  |  |  |  |  |  |
| Parse string aggregate within group | 0,43 μs | N/A | - | - | - | Parser benchmark for ordered-set aggregate syntax. |
| String aggregate | 147,88 μs | 157,32 μs | 9,44 μs | 6% | :white_check_mark: | Measures provider string aggregation with default ordering/shape. |
| String aggregate custom separator | 135,82 μs | 80,81 μs | -55,00 μs | -68,06% | :x: | Aggregate concatenation with custom separator benchmark. |
| String aggregate distinct | 158,40 μs | 75,76 μs | -82,64 μs | -109,07% | :x: | DISTINCT aggregate concatenation benchmark. |
| String aggregate large group | 1.507,49 μs | 357,85 μs | -1.149,64 μs | -321,26% | :x: | Large-group concatenation benchmark to stress aggregation engine. |
| String aggregate ordered | 146,26 μs | 138,22 μs | -8,04 μs | -5,82% | :x: | Ordered STRING_AGG / GROUP_CONCAT / LISTAGG benchmark. |
| **Json** |  |  |  |  |  |  |
| JSON insert cast | 38,26 μs | 30,09 μs | -8,18 μs | -27,18% | :x: | JSON insert/extract flow including type coercion and cast overhead. |
| JSON path read | 39,66 μs | 30,14 μs | -9,51 μs | -31,56% | :x: | Path-oriented JSON extraction with nested traversal. |
| JSON scalar read | 41,48 μs | 15,96 μs | -25,52 μs | -159,84% | :x: | JSON_VALUE / JSON_EXTRACT / operator-based scalar access. |
| Parse JSON extract | 0,36 μs | N/A | - | - | - | Parser benchmark for JSON path extraction expressions. |
| **Setup** |  |  |  |  |  |  |
| Create schema | 35,19 μs | 181,80 μs | 146,61 μs | 80,64% | :white_check_mark: | Measures the cost to create the base benchmark schema and required objects. |
| **Temporal** |  |  |  |  |  |  |
| Date scalar | 26,64 μs | 16,22 μs | -10,42 μs | -64,28% | :x: | Measures a representative scalar date/time expression. |
| Temporal current timestamp | 34,75 μs | 25,22 μs | -9,53 μs | -37,78% | :x: | CURRENT_TIMESTAMP / NOW / GETDATE / SYSTIMESTAMP benchmark. |
| Temporal DATEADD | 36,19 μs | 14,68 μs | -21,51 μs | -146,5% | :x: | DATEADD / DATE_ADD / TIMESTAMPADD cross-dialect benchmark. |
| Temporal NOW in ORDER BY | 92,86 μs | 97,14 μs | 4,28 μs | 4,41% | :white_check_mark: | Sort/order benchmark involving current time expressions. |
| Temporal NOW in WHERE | 70,66 μs | 107,18 μs | 36,52 μs | 34,07% | :white_check_mark: | Predicate evaluation with current time function. |
| **Transactions** |  |  |  |  |  |  |
| Nested savepoint flow | 155,87 μs | 111,39 μs | -44,48 μs | -39,93% | :x: | Benchmark for nested savepoint orchestration in realistic transactional flows. |
| Release savepoint | 9,36 μs | 22,26 μs | 12,90 μs | 57,95% | :white_check_mark: | Benchmark for RELEASE SAVEPOINT handling. |
| Rollback to savepoint | 99,02 μs | 134,64 μs | 35,62 μs | 26,45% | :white_check_mark: | Benchmark for rollback-to-savepoint and snapshot restoration. |
| Savepoint create | 5,05 μs | 24,93 μs | 19,88 μs | 79,73% | :white_check_mark: | Benchmark for SAVEPOINT creation cost and transaction state tracking. |
| Transaction commit | 105,72 μs | 66,38 μs | -39,34 μs | -59,26% | :x: | Measures transaction commit overhead for a small write workload. |
| Transaction rollback | 50,57 μs | 88,58 μs | 38,00 μs | 42,9% | :white_check_mark: | Measures transaction rollback overhead for a small write workload. |

Source files:
- ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Sqlite_DbSqlLikeMem_Benchmarks-report.html
- ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Sqlite_Native_Benchmarks-report.html

## DB2

| Feature | DbSqlLikeMem | Testcontainers | Diff | Percent | Result | Description |
|---|---:|---:|---:|---:|:---:|:---:|
| **AdvancedQuery** |  |  |  |  |  |  |
| Cross apply projection | pending | pending | - | - | - | Complex query benchmark using CROSS APPLY or LATERAL semantics. |
| CTE simple | 109,03 μs | 585.643,87 μs | 585.534,83 μs | 99,98% | :white_check_mark: | Backlog benchmark for common table expressions. |
| Distinct projection | pending | pending | - | - | - | Complex comparison benchmark for DISTINCT projection and deduplication. |
| Group by HAVING | pending | pending | - | - | - | Complex comparison benchmark for grouped aggregates with HAVING. |
| Merge basic | 142,77 μs | 552.291,57 μs | 552.148,79 μs | 99,97% | :white_check_mark: | Backlog benchmark for MERGE-based upsert flows. |
| Multi-join aggregate | pending | pending | - | - | - | Complex comparison benchmark for multi-join aggregate workloads. |
| Outer apply projection | pending | pending | - | - | - | Complex query benchmark using OUTER APPLY or LEFT LATERAL semantics. |
| Parse auto-dialect TOP/LIMIT/FETCH | 0,21 μs | N/A | - | - | - | Parser benchmark for automatic pagination dialect adaptation. |
| Parse complex join | 0,43 μs | N/A | - | - | - | Parser-focused benchmark for larger join trees and predicates. |
| Parse insert returning | 0,23 μs | N/A | - | - | - | Parser benchmark for INSERT ... RETURNING flows. |
| Parse on conflict do update | 0,33 μs | N/A | - | - | - | Parser benchmark for PostgreSQL/SQLite style UPSERT syntax handling. |
| Parse simple select | 0,11 μs | N/A | - | - | - | Parser-focused benchmark to isolate simple SELECT parsing cost. |
| Partition pruning select | 288,56 μs | N/A | - | - | - | Backlog benchmark for partition-pruned read paths. |
| Pivot count | N/A | N/A | - | - | - | Backlog benchmark for PIVOT/UNPIVOT style transformation. |
| Returning insert | 36,91 μs | 534.002,10 μs | 533.965,19 μs | 99,99% | :white_check_mark: | INSERT ... RETURNING / OUTPUT benchmark. |
| Returning update | 60,44 μs | 550.016,90 μs | 549.956,46 μs | 99,99% | :white_check_mark: | UPDATE ... RETURNING / OUTPUT benchmark. |
| Select correlated count | pending | pending | - | - | - | Complex comparison benchmark for correlated subquery aggregation. |
| Select EXISTS predicate | pending | pending | - | - | - | Complex comparison benchmark for EXISTS subqueries over users/orders datasets. |
| Select IN subquery | pending | pending | - | - | - | Complex query benchmark using an IN sub-select predicate. |
| Select scalar subquery | pending | pending | - | - | - | Complex query benchmark using a scalar sub-select. |
| UNION ALL projection | pending | pending | - | - | - | Complex comparison benchmark for UNION ALL projections. |
| Window LAG | 86,08 μs | 578.878,40 μs | 578.792,32 μs | 99,99% | :white_check_mark: | Backlog benchmark for LAG/analytic window processing. |
| Window ROW_NUMBER | 87,21 μs | 630.569,40 μs | 630.482,19 μs | 99,99% | :white_check_mark: | Backlog benchmark for ROW_NUMBER window function. |
| **Batch** |  |  |  |  |  |  |
| Batch insert 10 | 105,09 μs | 904.417,20 μs | 904.312,11 μs | 99,99% | :white_check_mark: | Multi-statement / runner-oriented batch insert scenario. |
| Batch insert 100 | 810,52 μs | 744.300,57 μs | 743.490,05 μs | 99,89% | :white_check_mark: | Multi-statement / runner-oriented batch insert 100 scenario. |
| Batch mixed read/write | 76,52 μs | 582.886,77 μs | 582.810,25 μs | 99,99% | :white_check_mark: | Mixed DML and query batch flow closer to real application scripts. |
| Batch non-query | 98,50 μs | 603.900,30 μs | 603.801,80 μs | 99,98% | :white_check_mark: | Benchmark for pure non-query batch execution. |
| Batch reader multi-result | 72,85 μs | 681.370,47 μs | 681.297,61 μs | 99,99% | :white_check_mark: | ExecuteReader and multi-result batch flow. |
| Batch scalar | 68,22 μs | 587.058,50 μs | 586.990,28 μs | 99,99% | :white_check_mark: | Multi-statement scalar pipeline benchmark. |
| Batch transaction control | 29,91 μs | 670.628,90 μs | 670.599,00 μs | 100% | :white_check_mark: | Batch flow with BEGIN/COMMIT/ROLLBACK or equivalent transaction control. |
| Insert batch 10 | 144,25 μs | 549.411,93 μs | 549.267,68 μs | 99,97% | :white_check_mark: | New benchmark for smaller batch size to complement InsertBatch100. |
| Insert batch 100 | 1.284,96 μs | 796.525,73 μs | 795.240,77 μs | 99,84% | :white_check_mark: | Measures the insertion of one hundred rows in a sequential batch workload. |
| Insert batch 100 parallel | 1.961,65 μs | 574.592,03 μs | 572.630,38 μs | 99,66% | :white_check_mark: | Priority benchmark to measure concurrent batch insert throughput. |
| Parse multi-statement batch | 0,45 μs | N/A | - | - | - | Parser benchmark for multi-statement scripts and batch splitting. |
| Row count in batch | 49,42 μs | 544.037,10 μs | 543.987,68 μs | 99,99% | :white_check_mark: | Rowcount tracking across batch statements. |
| **Core** |  |  |  |  |  |  |
| Connection open | 2,08 μs | 5.533,43 μs | 5.531,35 μs | 99,96% | :white_check_mark: | Measures the overhead to create and open a fresh provider connection. |
| Delete by PK | 73,24 μs | 350.737,27 μs | 350.664,03 μs | 99,98% | :white_check_mark: | Measures deleting one row identified by primary key. |
| Insert single row | 37,61 μs | 365.701,10 μs | 365.663,49 μs | 99,99% | :white_check_mark: | Measures a single-row insert path end-to-end. |
| Row count after insert | 19,60 μs | 476.079,17 μs | 476.059,57 μs | 100% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-insert tracking. |
| Row count after select | 41,80 μs | 386.189,73 μs | 386.147,94 μs | 99,99% | :white_check_mark: | FOUND_ROWS()/rowcount-style post-select tracking. |
| Row count after update | 49,51 μs | 618.194,57 μs | 618.145,05 μs | 99,99% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-update tracking. |
| Select by PK | 36,87 μs | 350.497,07 μs | 350.460,20 μs | 99,99% | :white_check_mark: | Measures point lookup by primary key. |
| Select join | 103,59 μs | 684.400,40 μs | 684.296,81 μs | 99,98% | :white_check_mark: | Measures a representative joined read query across benchmark tables. |
| Sequence next value | 5,80 μs | 42.941,55 μs | 42.935,75 μs | 99,99% | :white_check_mark: | Measures obtaining the next value from a database sequence or equivalent. |
| Update by PK | 61,95 μs | 379.390,67 μs | 379.328,72 μs | 99,98% | :white_check_mark: | Measures updating one row identified by primary key. |
| Upsert | 151,25 μs | 463.505,40 μs | 463.354,15 μs | 99,97% | :white_check_mark: | Measures the provider-specific upsert path. |
| **Dialect** |  |  |  |  |  |  |
| Parse string aggregate within group | 0,26 μs | N/A | - | - | - | Parser benchmark for ordered-set aggregate syntax. |
| String aggregate | 105,04 μs | 448.384,50 μs | 448.279,46 μs | 99,98% | :white_check_mark: | Measures provider string aggregation with default ordering/shape. |
| String aggregate custom separator | 87,13 μs | 621.554,17 μs | 621.467,04 μs | 99,99% | :white_check_mark: | Aggregate concatenation with custom separator benchmark. |
| String aggregate distinct | 115,01 μs | 597.135,37 μs | 597.020,36 μs | 99,98% | :white_check_mark: | DISTINCT aggregate concatenation benchmark. |
| String aggregate large group | 751,61 μs | 889.890,10 μs | 889.138,49 μs | 99,92% | :white_check_mark: | Large-group concatenation benchmark to stress aggregation engine. |
| String aggregate ordered | 110,40 μs | 690.896,83 μs | 690.786,44 μs | 99,98% | :white_check_mark: | Ordered STRING_AGG / GROUP_CONCAT / LISTAGG benchmark. |
| **Json** |  |  |  |  |  |  |
| JSON insert cast | 81,88 μs | 7.992,99 μs | 7.911,11 μs | 98,98% | :white_check_mark: | JSON insert/extract flow including type coercion and cast overhead. |
| JSON path read | 80,93 μs | 7.593,18 μs | 7.512,25 μs | 98,93% | :white_check_mark: | Path-oriented JSON extraction with nested traversal. |
| JSON scalar read | 77,73 μs | 7.440,33 μs | 7.362,60 μs | 98,96% | :white_check_mark: | JSON_VALUE / JSON_EXTRACT / operator-based scalar access. |
| Parse JSON extract | 0,21 μs | N/A | - | - | - | Parser benchmark for JSON path extraction expressions. |
| **Setup** |  |  |  |  |  |  |
| Create schema | 13,13 μs | 680.793,70 μs | 680.780,57 μs | 100% | :white_check_mark: | Measures the cost to create the base benchmark schema and required objects. |
| **Temporal** |  |  |  |  |  |  |
| Date scalar | 74,88 μs | 6.874,23 μs | 6.799,34 μs | 98,91% | :white_check_mark: | Measures a representative scalar date/time expression. |
| Temporal current timestamp | 71,99 μs | 6.635,51 μs | 6.563,53 μs | 98,92% | :white_check_mark: | CURRENT_TIMESTAMP / NOW / GETDATE / SYSTIMESTAMP benchmark. |
| Temporal DATEADD | 75,05 μs | 6.759,91 μs | 6.684,86 μs | 98,89% | :white_check_mark: | DATEADD / DATE_ADD / TIMESTAMPADD cross-dialect benchmark. |
| Temporal NOW in ORDER BY | 50,95 μs | 156.790,83 μs | 156.739,87 μs | 99,97% | :white_check_mark: | Sort/order benchmark involving current time expressions. |
| Temporal NOW in WHERE | 42,57 μs | 157.132,14 μs | 157.089,57 μs | 99,97% | :white_check_mark: | Predicate evaluation with current time function. |
| **Transactions** |  |  |  |  |  |  |
| Nested savepoint flow | 138,98 μs | 227.079,74 μs | 226.940,77 μs | 99,94% | :white_check_mark: | Benchmark for nested savepoint orchestration in realistic transactional flows. |
| Release savepoint | 74,14 μs | 7.471,42 μs | 7.397,28 μs | 99,01% | :white_check_mark: | Benchmark for RELEASE SAVEPOINT handling. |
| Rollback to savepoint | 139,33 μs | 159.696,93 μs | 159.557,61 μs | 99,91% | :white_check_mark: | Benchmark for rollback-to-savepoint and snapshot restoration. |
| Savepoint create | 3,34 μs | 6.212,97 μs | 6.209,62 μs | 99,95% | :white_check_mark: | Benchmark for SAVEPOINT creation cost and transaction state tracking. |
| Transaction commit | 40,19 μs | 350.241,07 μs | 350.200,88 μs | 99,99% | :white_check_mark: | Measures transaction commit overhead for a small write workload. |
| Transaction rollback | 39,89 μs | 341.747,95 μs | 341.708,06 μs | 99,99% | :white_check_mark: | Measures transaction rollback overhead for a small write workload. |

Source files:
- ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Db2_DbSqlLikeMem_Benchmarks-report.html
- ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Db2_Testcontainers_Benchmarks-report.html

