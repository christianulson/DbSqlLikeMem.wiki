# Performance matrix

> Gerado automaticamente a partir dos relatórios `*-report-github.md` do BenchmarkDotNet e do catálogo `benchmark-feature-map.json`.
> Percentual: valor positivo = app mais rápida; valor negativo = banco mais rápido.

## MySQL

| Feature | DbSqlLikeMem | Testcontainers | Diff | Percent | Result | Description |
|---|---:|---:|---:|---:|:---:|:---:|
| **AdvancedQuery** |  |  |  |  |  |  |
| Cross apply projection | 244,33 μs | 338.967,40 μs | 338.723,07 μs | 99,93% | :white_check_mark: | Complex query benchmark using CROSS APPLY or LATERAL semantics. |
| CTE simple | N/A | N/A | - | - | - | Backlog benchmark for common table expressions. |
| Distinct projection | 102,67 μs | 163.841,32 μs | 163.738,65 μs | 99,94% | :white_check_mark: | Complex comparison benchmark for DISTINCT projection and deduplication. |
| Group by HAVING | 202,40 μs | 191.278,34 μs | 191.075,95 μs | 99,89% | :white_check_mark: | Complex comparison benchmark for grouped aggregates with HAVING. |
| Merge basic | N/A | N/A | - | - | - | Backlog benchmark for MERGE-based upsert flows. |
| Multi-join aggregate | 195,54 μs | 331.261,47 μs | 331.065,93 μs | 99,94% | :white_check_mark: | Complex comparison benchmark for multi-join aggregate workloads. |
| Outer apply projection | 249,16 μs | 295.156,60 μs | 294.907,44 μs | 99,92% | :white_check_mark: | Complex query benchmark using OUTER APPLY or LEFT LATERAL semantics. |
| Parse auto-dialect TOP/LIMIT/FETCH | 0,23 μs | N/A | - | - | - | Parser benchmark for automatic pagination dialect adaptation. |
| Parse complex join | 0,49 μs | N/A | - | - | - | Parser-focused benchmark for larger join trees and predicates. |
| Parse insert returning | 0,30 μs | N/A | - | - | - | Parser benchmark for INSERT ... RETURNING flows. |
| Parse on conflict do update | 0,39 μs | N/A | - | - | - | Parser benchmark for PostgreSQL/SQLite style UPSERT syntax handling. |
| Parse simple select | 0,14 μs | N/A | - | - | - | Parser-focused benchmark to isolate simple SELECT parsing cost. |
| Partition pruning select | N/A | N/A | - | - | - | Backlog benchmark for partition-pruned read paths. |
| Pivot count | N/A | N/A | - | - | - | Backlog benchmark for PIVOT/UNPIVOT style transformation. |
| Returning insert | N/A | N/A | - | - | - | INSERT ... RETURNING / OUTPUT benchmark. |
| Returning update | N/A | N/A | - | - | - | UPDATE ... RETURNING / OUTPUT benchmark. |
| Select correlated count | 186,98 μs | 253.735,80 μs | 253.548,82 μs | 99,93% | :white_check_mark: | Complex comparison benchmark for correlated subquery aggregation. |
| Select EXISTS predicate | 177,80 μs | 299.035,18 μs | 298.857,38 μs | 99,94% | :white_check_mark: | Complex comparison benchmark for EXISTS subqueries over users/orders datasets. |
| Select IN subquery | 341,25 μs | 335.434,22 μs | 335.092,96 μs | 99,9% | :white_check_mark: | Complex query benchmark using an IN sub-select predicate. |
| Select scalar subquery | 293,85 μs | 337.033,00 μs | 336.739,15 μs | 99,91% | :white_check_mark: | Complex query benchmark using a scalar sub-select. |
| UNION ALL projection | 78,14 μs | 129.981,23 μs | 129.903,08 μs | 99,94% | :white_check_mark: | Complex comparison benchmark for UNION ALL projections. |
| Window LAG | N/A | N/A | - | - | - | Backlog benchmark for LAG/analytic window processing. |
| Window ROW_NUMBER | N/A | N/A | - | - | - | Backlog benchmark for ROW_NUMBER window function. |
| **Batch** |  |  |  |  |  |  |
| Batch insert 10 | 85,74 μs | 137.312,87 μs | 137.227,12 μs | 99,94% | :white_check_mark: | Multi-statement / runner-oriented batch insert scenario. |
| Batch insert 100 | 840,67 μs | 146.500,67 μs | 145.660,00 μs | 99,43% | :white_check_mark: | Multi-statement / runner-oriented batch insert 100 scenario. |
| Batch mixed read/write | 110,29 μs | 142.779,95 μs | 142.669,66 μs | 99,92% | :white_check_mark: | Mixed DML and query batch flow closer to real application scripts. |
| Batch non-query | 117,39 μs | 137.782,83 μs | 137.665,43 μs | 99,91% | :white_check_mark: | Benchmark for pure non-query batch execution. |
| Batch reader multi-result | 69,68 μs | 147.186,74 μs | 147.117,06 μs | 99,95% | :white_check_mark: | ExecuteReader and multi-result batch flow. |
| Batch scalar | 75,17 μs | 139.753,19 μs | 139.678,02 μs | 99,95% | :white_check_mark: | Multi-statement scalar pipeline benchmark. |
| Batch transaction control | 42,98 μs | 148.628,37 μs | 148.585,39 μs | 99,97% | :white_check_mark: | Batch flow with BEGIN/COMMIT/ROLLBACK or equivalent transaction control. |
| Insert batch 10 | 156,43 μs | 280.613,52 μs | 280.457,09 μs | 99,94% | :white_check_mark: | New benchmark for smaller batch size to complement InsertBatch100. |
| Insert batch 100 | 1.442,67 μs | 1.425.554,70 μs | 1.424.112,03 μs | 99,9% | :white_check_mark: | Measures the insertion of one hundred rows in a sequential batch workload. |
| Insert batch 100 parallel | 2.581,10 μs | 608.867,73 μs | 606.286,63 μs | 99,58% | :white_check_mark: | Priority benchmark to measure concurrent batch insert throughput. |
| Parse multi-statement batch | 0,60 μs | N/A | - | - | - | Parser benchmark for multi-statement scripts and batch splitting. |
| Row count in batch | 50,46 μs | 142.310,36 μs | 142.259,90 μs | 99,96% | :white_check_mark: | Rowcount tracking across batch statements. |
| **Core** |  |  |  |  |  |  |
| Connection open | 3,28 μs | 18.436,62 μs | 18.433,34 μs | 99,98% | :white_check_mark: | Measures the overhead to create and open a fresh provider connection. |
| Delete by PK | 77,28 μs | 152.673,03 μs | 152.595,76 μs | 99,95% | :white_check_mark: | Measures deleting one row identified by primary key. |
| Insert single row | 36,74 μs | 135.095,11 μs | 135.058,37 μs | 99,97% | :white_check_mark: | Measures a single-row insert path end-to-end. |
| Row count after insert | 27,31 μs | 138.356,29 μs | 138.328,98 μs | 99,98% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-insert tracking. |
| Row count after select | 56,88 μs | 152.934,86 μs | 152.877,98 μs | 99,96% | :white_check_mark: | FOUND_ROWS()/rowcount-style post-select tracking. |
| Row count after update | 64,67 μs | 152.434,96 μs | 152.370,29 μs | 99,96% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-update tracking. |
| Select by PK | 53,32 μs | 161.848,39 μs | 161.795,07 μs | 99,97% | :white_check_mark: | Measures point lookup by primary key. |
| Select join | 143,10 μs | 285.109,17 μs | 284.966,07 μs | 99,95% | :white_check_mark: | Measures a representative joined read query across benchmark tables. |
| Sequence next value | N/A | N/A | - | - | - | Measures obtaining the next value from a database sequence or equivalent. |
| Update by PK | 95,23 μs | 149.680,89 μs | 149.585,66 μs | 99,94% | :white_check_mark: | Measures updating one row identified by primary key. |
| Upsert | 72,41 μs | 128.368,64 μs | 128.296,23 μs | 99,94% | :white_check_mark: | Measures the provider-specific upsert path. |
| **Dialect** |  |  |  |  |  |  |
| Parse string aggregate within group | 0,30 μs | N/A | - | - | - | Parser benchmark for ordered-set aggregate syntax. |
| String aggregate | 79,99 μs | 145.876,00 μs | 145.796,01 μs | 99,95% | :white_check_mark: | Measures provider string aggregation with default ordering/shape. |
| String aggregate custom separator | 80,29 μs | 115.041,08 μs | 114.960,80 μs | 99,93% | :white_check_mark: | Aggregate concatenation with custom separator benchmark. |
| String aggregate distinct | 109,39 μs | 123.560,61 μs | 123.451,22 μs | 99,91% | :white_check_mark: | DISTINCT aggregate concatenation benchmark. |
| String aggregate large group | 787,68 μs | 630.441,20 μs | 629.653,52 μs | 99,88% | :white_check_mark: | Large-group concatenation benchmark to stress aggregation engine. |
| String aggregate ordered | 97,63 μs | 134.944,42 μs | 134.846,80 μs | 99,93% | :white_check_mark: | Ordered STRING_AGG / GROUP_CONCAT / LISTAGG benchmark. |
| **Json** |  |  |  |  |  |  |
| JSON insert cast | 35,51 μs | 19.740,18 μs | 19.704,67 μs | 99,82% | :white_check_mark: | JSON insert/extract flow including type coercion and cast overhead. |
| JSON path read | 40,42 μs | 17.939,87 μs | 17.899,45 μs | 99,77% | :white_check_mark: | Path-oriented JSON extraction with nested traversal. |
| JSON scalar read | 58,89 μs | 16.721,14 μs | 16.662,25 μs | 99,65% | :white_check_mark: | JSON_VALUE / JSON_EXTRACT / operator-based scalar access. |
| Parse JSON extract | 0,27 μs | N/A | - | - | - | Parser benchmark for JSON path extraction expressions. |
| **Setup** |  |  |  |  |  |  |
| Create schema | 23,42 μs | 223.984,14 μs | 223.960,72 μs | 99,99% | :white_check_mark: | Measures the cost to create the base benchmark schema and required objects. |
| **Temporal** |  |  |  |  |  |  |
| Date scalar | 5,02 μs | 17.682,79 μs | 17.677,77 μs | 99,97% | :white_check_mark: | Measures a representative scalar date/time expression. |
| Temporal current timestamp | 8,12 μs | 17.722,85 μs | 17.714,73 μs | 99,95% | :white_check_mark: | CURRENT_TIMESTAMP / NOW / GETDATE / SYSTIMESTAMP benchmark. |
| Temporal DATEADD | 32,04 μs | 17.994,92 μs | 17.962,87 μs | 99,82% | :white_check_mark: | DATEADD / DATE_ADD / TIMESTAMPADD cross-dialect benchmark. |
| Temporal NOW in ORDER BY | 109,85 μs | 146.874,67 μs | 146.764,83 μs | 99,93% | :white_check_mark: | Sort/order benchmark involving current time expressions. |
| Temporal NOW in WHERE | 67,09 μs | 130.671,43 μs | 130.604,34 μs | 99,95% | :white_check_mark: | Predicate evaluation with current time function. |
| **Transactions** |  |  |  |  |  |  |
| Nested savepoint flow | 119,55 μs | 144.856,49 μs | 144.736,94 μs | 99,92% | :white_check_mark: | Benchmark for nested savepoint orchestration in realistic transactional flows. |
| Release savepoint | 7,59 μs | 20.968,84 μs | 20.961,26 μs | 99,96% | :white_check_mark: | Benchmark for RELEASE SAVEPOINT handling. |
| Rollback to savepoint | 94,28 μs | 145.132,69 μs | 145.038,41 μs | 99,94% | :white_check_mark: | Benchmark for rollback-to-savepoint and snapshot restoration. |
| Savepoint create | 7,01 μs | 18.765,35 μs | 18.758,35 μs | 99,96% | :white_check_mark: | Benchmark for SAVEPOINT creation cost and transaction state tracking. |
| Transaction commit | 53,81 μs | 135.886,08 μs | 135.832,26 μs | 99,96% | :white_check_mark: | Measures transaction commit overhead for a small write workload. |
| Transaction rollback | 69,62 μs | 135.384,91 μs | 135.315,29 μs | 99,95% | :white_check_mark: | Measures transaction rollback overhead for a small write workload. |

Source files:
- ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.MySql_DbSqlLikeMem_Benchmarks-report.html
- ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.MySql_Testcontainers_Benchmarks-report.html

## SQL Server

| Feature | DbSqlLikeMem | Testcontainers | Diff | Percent | Result | Description |
|---|---:|---:|---:|---:|:---:|:---:|
| **AdvancedQuery** |  |  |  |  |  |  |
| Cross apply projection | 445,19 μs | 159.184,84 μs | 158.739,66 μs | 99,72% | :white_check_mark: | Complex query benchmark using CROSS APPLY or LATERAL semantics. |
| CTE simple | 138,87 μs | 80.346,83 μs | 80.207,96 μs | 99,83% | :white_check_mark: | Backlog benchmark for common table expressions. |
| Distinct projection | 209,82 μs | 96.196,44 μs | 95.986,63 μs | 99,78% | :white_check_mark: | Complex comparison benchmark for DISTINCT projection and deduplication. |
| Group by HAVING | 396,93 μs | 169.741,62 μs | 169.344,68 μs | 99,77% | :white_check_mark: | Complex comparison benchmark for grouped aggregates with HAVING. |
| Merge basic | 361,64 μs | 84.895,24 μs | 84.533,61 μs | 99,57% | :white_check_mark: | Backlog benchmark for MERGE-based upsert flows. |
| Multi-join aggregate | 403,04 μs | 168.941,30 μs | 168.538,26 μs | 99,76% | :white_check_mark: | Complex comparison benchmark for multi-join aggregate workloads. |
| Outer apply projection | 454,84 μs | 140.910,48 μs | 140.455,63 μs | 99,68% | :white_check_mark: | Complex query benchmark using OUTER APPLY or LEFT LATERAL semantics. |
| Parse auto-dialect TOP/LIMIT/FETCH | 0,47 μs | N/A | - | - | - | Parser benchmark for automatic pagination dialect adaptation. |
| Parse complex join | 1,15 μs | N/A | - | - | - | Parser-focused benchmark for larger join trees and predicates. |
| Parse insert returning | 0,53 μs | N/A | - | - | - | Parser benchmark for INSERT ... RETURNING flows. |
| Parse on conflict do update | 0,73 μs | N/A | - | - | - | Parser benchmark for PostgreSQL/SQLite style UPSERT syntax handling. |
| Parse simple select | 0,26 μs | N/A | - | - | - | Parser-focused benchmark to isolate simple SELECT parsing cost. |
| Partition pruning select | 725,43 μs | N/A | - | - | - | Backlog benchmark for partition-pruned read paths. |
| Pivot count | 225,68 μs | 73.543,49 μs | 73.317,82 μs | 99,69% | :white_check_mark: | Backlog benchmark for PIVOT/UNPIVOT style transformation. |
| Returning insert | 67,37 μs | 70.992,77 μs | 70.925,41 μs | 99,91% | :white_check_mark: | INSERT ... RETURNING / OUTPUT benchmark. |
| Returning update | 186,41 μs | 89.977,02 μs | 89.790,61 μs | 99,79% | :white_check_mark: | UPDATE ... RETURNING / OUTPUT benchmark. |
| Select correlated count | 423,44 μs | 187.441,38 μs | 187.017,94 μs | 99,77% | :white_check_mark: | Complex comparison benchmark for correlated subquery aggregation. |
| Select EXISTS predicate | 371,62 μs | 170.322,17 μs | 169.950,55 μs | 99,78% | :white_check_mark: | Complex comparison benchmark for EXISTS subqueries over users/orders datasets. |
| Select IN subquery | 546,52 μs | 191.048,94 μs | 190.502,43 μs | 99,71% | :white_check_mark: | Complex query benchmark using an IN sub-select predicate. |
| Select scalar subquery | 468,62 μs | 168.447,70 μs | 167.979,08 μs | 99,72% | :white_check_mark: | Complex query benchmark using a scalar sub-select. |
| UNION ALL projection | 180,77 μs | 87.456,24 μs | 87.275,47 μs | 99,79% | :white_check_mark: | Complex comparison benchmark for UNION ALL projections. |
| Window LAG | 223,05 μs | 90.556,78 μs | 90.333,73 μs | 99,75% | :white_check_mark: | Backlog benchmark for LAG/analytic window processing. |
| Window ROW_NUMBER | 264,69 μs | 89.549,09 μs | 89.284,40 μs | 99,7% | :white_check_mark: | Backlog benchmark for ROW_NUMBER window function. |
| **Batch** |  |  |  |  |  |  |
| Batch insert 10 | 159,88 μs | 80.013,17 μs | 79.853,29 μs | 99,8% | :white_check_mark: | Multi-statement / runner-oriented batch insert scenario. |
| Batch insert 100 | 1.628,74 μs | 76.997,44 μs | 75.368,70 μs | 97,88% | :white_check_mark: | Multi-statement / runner-oriented batch insert 100 scenario. |
| Batch mixed read/write | 221,09 μs | 83.167,66 μs | 82.946,57 μs | 99,73% | :white_check_mark: | Mixed DML and query batch flow closer to real application scripts. |
| Batch non-query | 214,98 μs | 90.453,29 μs | 90.238,31 μs | 99,76% | :white_check_mark: | Benchmark for pure non-query batch execution. |
| Batch reader multi-result | 148,26 μs | 86.300,91 μs | 86.152,64 μs | 99,83% | :white_check_mark: | ExecuteReader and multi-result batch flow. |
| Batch scalar | 139,61 μs | 102.783,94 μs | 102.644,33 μs | 99,86% | :white_check_mark: | Multi-statement scalar pipeline benchmark. |
| Batch transaction control | 84,57 μs | 54.284,14 μs | 54.199,57 μs | 99,84% | :white_check_mark: | Batch flow with BEGIN/COMMIT/ROLLBACK or equivalent transaction control. |
| Insert batch 10 | 305,04 μs | 147.319,98 μs | 147.014,95 μs | 99,79% | :white_check_mark: | New benchmark for smaller batch size to complement InsertBatch100. |
| Insert batch 100 | 2.653,09 μs | 1.222.083,57 μs | 1.219.430,47 μs | 99,78% | :white_check_mark: | Measures the insertion of one hundred rows in a sequential batch workload. |
| Insert batch 100 parallel | 7.208,83 μs | 876.086,03 μs | 868.877,21 μs | 99,18% | :white_check_mark: | Priority benchmark to measure concurrent batch insert throughput. |
| Parse multi-statement batch | 1,01 μs | N/A | - | - | - | Parser benchmark for multi-statement scripts and batch splitting. |
| Row count in batch | 105,18 μs | 74.729,24 μs | 74.624,06 μs | 99,86% | :white_check_mark: | Rowcount tracking across batch statements. |
| **Core** |  |  |  |  |  |  |
| Connection open | 5,60 μs | 24.962,51 μs | 24.956,90 μs | 99,98% | :white_check_mark: | Measures the overhead to create and open a fresh provider connection. |
| Delete by PK | 135,38 μs | 106.313,85 μs | 106.178,46 μs | 99,87% | :white_check_mark: | Measures deleting one row identified by primary key. |
| Insert single row | 80,98 μs | 69.553,93 μs | 69.472,95 μs | 99,88% | :white_check_mark: | Measures a single-row insert path end-to-end. |
| Row count after insert | 55,73 μs | 67.139,65 μs | 67.083,92 μs | 99,92% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-insert tracking. |
| Row count after select | 162,00 μs | 91.587,16 μs | 91.425,16 μs | 99,82% | :white_check_mark: | FOUND_ROWS()/rowcount-style post-select tracking. |
| Row count after update | 128,77 μs | 81.845,19 μs | 81.716,42 μs | 99,84% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-update tracking. |
| Select by PK | 105,16 μs | 89.095,62 μs | 88.990,46 μs | 99,88% | :white_check_mark: | Measures point lookup by primary key. |
| Select join | 253,16 μs | 167.345,24 μs | 167.092,08 μs | 99,85% | :white_check_mark: | Measures a representative joined read query across benchmark tables. |
| Sequence next value | 66,83 μs | 68.079,36 μs | 68.012,52 μs | 99,9% | :white_check_mark: | Measures obtaining the next value from a database sequence or equivalent. |
| Update by PK | 168,91 μs | 96.596,43 μs | 96.427,52 μs | 99,83% | :white_check_mark: | Measures updating one row identified by primary key. |
| Upsert | 316,55 μs | 95.892,87 μs | 95.576,32 μs | 99,67% | :white_check_mark: | Measures the provider-specific upsert path. |
| **Dialect** |  |  |  |  |  |  |
| Parse string aggregate within group | 0,57 μs | N/A | - | - | - | Parser benchmark for ordered-set aggregate syntax. |
| String aggregate | 177,06 μs | 84.810,04 μs | 84.632,97 μs | 99,79% | :white_check_mark: | Measures provider string aggregation with default ordering/shape. |
| String aggregate custom separator | 188,78 μs | 68.519,08 μs | 68.330,30 μs | 99,72% | :white_check_mark: | Aggregate concatenation with custom separator benchmark. |
| String aggregate distinct | 236,37 μs | 108.591,58 μs | 108.355,22 μs | 99,78% | :white_check_mark: | DISTINCT aggregate concatenation benchmark. |
| String aggregate large group | 1.568,47 μs | 456.669,33 μs | 455.100,87 μs | 99,66% | :white_check_mark: | Large-group concatenation benchmark to stress aggregation engine. |
| String aggregate ordered | 198,70 μs | 74.605,70 μs | 74.407,00 μs | 99,73% | :white_check_mark: | Ordered STRING_AGG / GROUP_CONCAT / LISTAGG benchmark. |
| **Json** |  |  |  |  |  |  |
| JSON insert cast | 13,62 μs | 22.964,65 μs | 22.951,03 μs | 99,94% | :white_check_mark: | JSON insert/extract flow including type coercion and cast overhead. |
| JSON path read | 13,58 μs | 23.513,91 μs | 23.500,34 μs | 99,94% | :white_check_mark: | Path-oriented JSON extraction with nested traversal. |
| JSON scalar read | 16,88 μs | 20.322,71 μs | 20.305,82 μs | 99,92% | :white_check_mark: | JSON_VALUE / JSON_EXTRACT / operator-based scalar access. |
| Parse JSON extract | 0,39 μs | N/A | - | - | - | Parser benchmark for JSON path extraction expressions. |
| **Setup** |  |  |  |  |  |  |
| Create schema | 40,11 μs | 78.119,69 μs | 78.079,58 μs | 99,95% | :white_check_mark: | Measures the cost to create the base benchmark schema and required objects. |
| **Temporal** |  |  |  |  |  |  |
| Date scalar | 8,91 μs | 23.430,05 μs | 23.421,14 μs | 99,96% | :white_check_mark: | Measures a representative scalar date/time expression. |
| Temporal current timestamp | 10,23 μs | 20.790,83 μs | 20.780,59 μs | 99,95% | :white_check_mark: | CURRENT_TIMESTAMP / NOW / GETDATE / SYSTIMESTAMP benchmark. |
| Temporal DATEADD | 69,47 μs | 25.666,88 μs | 25.597,41 μs | 99,73% | :white_check_mark: | DATEADD / DATE_ADD / TIMESTAMPADD cross-dialect benchmark. |
| Temporal NOW in ORDER BY | 137,34 μs | 69.180,17 μs | 69.042,83 μs | 99,8% | :white_check_mark: | Sort/order benchmark involving current time expressions. |
| Temporal NOW in WHERE | 78,62 μs | 63.088,96 μs | 63.010,34 μs | 99,88% | :white_check_mark: | Predicate evaluation with current time function. |
| **Transactions** |  |  |  |  |  |  |
| Nested savepoint flow | 2.070,25 μs | 71.890,96 μs | 69.820,72 μs | 97,12% | :white_check_mark: | Benchmark for nested savepoint orchestration in realistic transactional flows. |
| Release savepoint | 1.935,09 μs | 26.618,28 μs | 24.683,19 μs | 92,73% | :white_check_mark: | Benchmark for RELEASE SAVEPOINT handling. |
| Rollback to savepoint | 1.740,96 μs | 69.329,89 μs | 67.588,93 μs | 97,49% | :white_check_mark: | Benchmark for rollback-to-savepoint and snapshot restoration. |
| Savepoint create | 2.766,93 μs | 24.498,83 μs | 21.731,89 μs | 88,71% | :white_check_mark: | Benchmark for SAVEPOINT creation cost and transaction state tracking. |
| Transaction commit | 72,65 μs | 69.867,71 μs | 69.795,06 μs | 99,9% | :white_check_mark: | Measures transaction commit overhead for a small write workload. |
| Transaction rollback | 75,36 μs | 55.769,69 μs | 55.694,33 μs | 99,86% | :white_check_mark: | Measures transaction rollback overhead for a small write workload. |

Source files:
- ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.SqlServer_DbSqlLikeMem_Benchmarks-report.html
- ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.SqlServer_Testcontainers_Benchmarks-report.html

## SQL Azure

| Feature | DbSqlLikeMem | External | Diff | Percent | Result | Description |
|---|---:|---:|---:|---:|:---:|:---:|
| **AdvancedQuery** |  |  |  |  |  |  |
| Cross apply projection | 277,06 μs | N/A | - | - | - | Complex query benchmark using CROSS APPLY or LATERAL semantics. |
| CTE simple | 121,25 μs | N/A | - | - | - | Backlog benchmark for common table expressions. |
| Distinct projection | 146,40 μs | N/A | - | - | - | Complex comparison benchmark for DISTINCT projection and deduplication. |
| Group by HAVING | 286,14 μs | N/A | - | - | - | Complex comparison benchmark for grouped aggregates with HAVING. |
| Merge basic | 209,53 μs | N/A | - | - | - | Backlog benchmark for MERGE-based upsert flows. |
| Multi-join aggregate | 261,77 μs | N/A | - | - | - | Complex comparison benchmark for multi-join aggregate workloads. |
| Outer apply projection | 333,84 μs | N/A | - | - | - | Complex query benchmark using OUTER APPLY or LEFT LATERAL semantics. |
| Parse auto-dialect TOP/LIMIT/FETCH | 0,30 μs | N/A | - | - | - | Parser benchmark for automatic pagination dialect adaptation. |
| Parse complex join | 0,59 μs | N/A | - | - | - | Parser-focused benchmark for larger join trees and predicates. |
| Parse insert returning | 0,31 μs | N/A | - | - | - | Parser benchmark for INSERT ... RETURNING flows. |
| Parse on conflict do update | 0,48 μs | N/A | - | - | - | Parser benchmark for PostgreSQL/SQLite style UPSERT syntax handling. |
| Parse simple select | 0,19 μs | N/A | - | - | - | Parser-focused benchmark to isolate simple SELECT parsing cost. |
| Partition pruning select | 472,49 μs | N/A | - | - | - | Backlog benchmark for partition-pruned read paths. |
| Pivot count | 159,04 μs | N/A | - | - | - | Backlog benchmark for PIVOT/UNPIVOT style transformation. |
| Returning insert | 45,53 μs | N/A | - | - | - | INSERT ... RETURNING / OUTPUT benchmark. |
| Returning update | 137,44 μs | N/A | - | - | - | UPDATE ... RETURNING / OUTPUT benchmark. |
| Select correlated count | 268,29 μs | N/A | - | - | - | Complex comparison benchmark for correlated subquery aggregation. |
| Select EXISTS predicate | 258,44 μs | N/A | - | - | - | Complex comparison benchmark for EXISTS subqueries over users/orders datasets. |
| Select IN subquery | 379,46 μs | N/A | - | - | - | Complex query benchmark using an IN sub-select predicate. |
| Select scalar subquery | 308,46 μs | N/A | - | - | - | Complex query benchmark using a scalar sub-select. |
| UNION ALL projection | 113,82 μs | N/A | - | - | - | Complex comparison benchmark for UNION ALL projections. |
| Window LAG | 145,74 μs | N/A | - | - | - | Backlog benchmark for LAG/analytic window processing. |
| Window ROW_NUMBER | 187,50 μs | N/A | - | - | - | Backlog benchmark for ROW_NUMBER window function. |
| **Batch** |  |  |  |  |  |  |
| Batch insert 10 | 98,52 μs | N/A | - | - | - | Multi-statement / runner-oriented batch insert scenario. |
| Batch insert 100 | 803,39 μs | N/A | - | - | - | Multi-statement / runner-oriented batch insert 100 scenario. |
| Batch mixed read/write | 169,08 μs | N/A | - | - | - | Mixed DML and query batch flow closer to real application scripts. |
| Batch non-query | 152,10 μs | N/A | - | - | - | Benchmark for pure non-query batch execution. |
| Batch reader multi-result | 106,38 μs | N/A | - | - | - | ExecuteReader and multi-result batch flow. |
| Batch scalar | 96,19 μs | N/A | - | - | - | Multi-statement scalar pipeline benchmark. |
| Batch transaction control | 59,41 μs | N/A | - | - | - | Batch flow with BEGIN/COMMIT/ROLLBACK or equivalent transaction control. |
| Insert batch 10 | 188,61 μs | N/A | - | - | - | New benchmark for smaller batch size to complement InsertBatch100. |
| Insert batch 100 | 1.621,35 μs | N/A | - | - | - | Measures the insertion of one hundred rows in a sequential batch workload. |
| Insert batch 100 parallel | 2.989,97 μs | N/A | - | - | - | Priority benchmark to measure concurrent batch insert throughput. |
| Parse multi-statement batch | 0,72 μs | N/A | - | - | - | Parser benchmark for multi-statement scripts and batch splitting. |
| Row count in batch | 70,08 μs | N/A | - | - | - | Rowcount tracking across batch statements. |
| **Core** |  |  |  |  |  |  |
| Connection open | 4,32 μs | N/A | - | - | - | Measures the overhead to create and open a fresh provider connection. |
| Delete by PK | 74,57 μs | N/A | - | - | - | Measures deleting one row identified by primary key. |
| Insert single row | 42,32 μs | N/A | - | - | - | Measures a single-row insert path end-to-end. |
| Row count after insert | 28,38 μs | N/A | - | - | - | ROWCOUNT/ROW_COUNT/CHANGES style post-insert tracking. |
| Row count after select | 87,76 μs | N/A | - | - | - | FOUND_ROWS()/rowcount-style post-select tracking. |
| Row count after update | 61,25 μs | N/A | - | - | - | ROWCOUNT/ROW_COUNT/CHANGES style post-update tracking. |
| Select by PK | 50,40 μs | N/A | - | - | - | Measures point lookup by primary key. |
| Select join | 133,06 μs | N/A | - | - | - | Measures a representative joined read query across benchmark tables. |
| Sequence next value | 32,36 μs | N/A | - | - | - | Measures obtaining the next value from a database sequence or equivalent. |
| Update by PK | 87,43 μs | N/A | - | - | - | Measures updating one row identified by primary key. |
| Upsert | 161,04 μs | N/A | - | - | - | Measures the provider-specific upsert path. |
| **Dialect** |  |  |  |  |  |  |
| Parse string aggregate within group | 0,30 μs | N/A | - | - | - | Parser benchmark for ordered-set aggregate syntax. |
| String aggregate | 84,79 μs | N/A | - | - | - | Measures provider string aggregation with default ordering/shape. |
| String aggregate custom separator | 89,43 μs | N/A | - | - | - | Aggregate concatenation with custom separator benchmark. |
| String aggregate distinct | 116,12 μs | N/A | - | - | - | DISTINCT aggregate concatenation benchmark. |
| String aggregate large group | 779,69 μs | N/A | - | - | - | Large-group concatenation benchmark to stress aggregation engine. |
| String aggregate ordered | 103,54 μs | N/A | - | - | - | Ordered STRING_AGG / GROUP_CONCAT / LISTAGG benchmark. |
| **Json** |  |  |  |  |  |  |
| JSON insert cast | 6,81 μs | N/A | - | - | - | JSON insert/extract flow including type coercion and cast overhead. |
| JSON path read | 8,46 μs | N/A | - | - | - | Path-oriented JSON extraction with nested traversal. |
| JSON scalar read | 6,99 μs | N/A | - | - | - | JSON_VALUE / JSON_EXTRACT / operator-based scalar access. |
| Parse JSON extract | 0,22 μs | N/A | - | - | - | Parser benchmark for JSON path extraction expressions. |
| **Setup** |  |  |  |  |  |  |
| Create schema | 27,71 μs | N/A | - | - | - | Measures the cost to create the base benchmark schema and required objects. |
| **Temporal** |  |  |  |  |  |  |
| Date scalar | 5,34 μs | N/A | - | - | - | Measures a representative scalar date/time expression. |
| Temporal current timestamp | 4,97 μs | N/A | - | - | - | CURRENT_TIMESTAMP / NOW / GETDATE / SYSTIMESTAMP benchmark. |
| Temporal DATEADD | 30,50 μs | N/A | - | - | - | DATEADD / DATE_ADD / TIMESTAMPADD cross-dialect benchmark. |
| Temporal NOW in ORDER BY | 101,77 μs | N/A | - | - | - | Sort/order benchmark involving current time expressions. |
| Temporal NOW in WHERE | 37,45 μs | N/A | - | - | - | Predicate evaluation with current time function. |
| **Transactions** |  |  |  |  |  |  |
| Nested savepoint flow | 617,95 μs | N/A | - | - | - | Benchmark for nested savepoint orchestration in realistic transactional flows. |
| Release savepoint | 601,60 μs | N/A | - | - | - | Benchmark for RELEASE SAVEPOINT handling. |
| Rollback to savepoint | 641,27 μs | N/A | - | - | - | Benchmark for rollback-to-savepoint and snapshot restoration. |
| Savepoint create | 523,77 μs | N/A | - | - | - | Benchmark for SAVEPOINT creation cost and transaction state tracking. |
| Transaction commit | 35,43 μs | N/A | - | - | - | Measures transaction commit overhead for a small write workload. |
| Transaction rollback | 35,58 μs | N/A | - | - | - | Measures transaction rollback overhead for a small write workload. |

Source files:
- ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.SqlAzure_DbSqlLikeMem_Benchmarks-report.html

## Oracle

| Feature | DbSqlLikeMem | Testcontainers | Diff | Percent | Result | Description |
|---|---:|---:|---:|---:|:---:|:---:|
| **AdvancedQuery** |  |  |  |  |  |  |
| Cross apply projection | 575,88 μs | 318.545,37 μs | 317.969,49 μs | 99,82% | :white_check_mark: | Complex query benchmark using CROSS APPLY or LATERAL semantics. |
| CTE simple | 1.362,94 μs | 195.905,38 μs | 194.542,44 μs | 99,3% | :white_check_mark: | Backlog benchmark for common table expressions. |
| Distinct projection | 210,31 μs | 217.161,17 μs | 216.950,86 μs | 99,9% | :white_check_mark: | Complex comparison benchmark for DISTINCT projection and deduplication. |
| Group by HAVING | 388,68 μs | 342.314,47 μs | 341.925,79 μs | 99,89% | :white_check_mark: | Complex comparison benchmark for grouped aggregates with HAVING. |
| Merge basic | N/A | N/A | - | - | - | Backlog benchmark for MERGE-based upsert flows. |
| Multi-join aggregate | 407,03 μs | 339.727,25 μs | 339.320,22 μs | 99,88% | :white_check_mark: | Complex comparison benchmark for multi-join aggregate workloads. |
| Outer apply projection | 537,69 μs | 308.450,63 μs | 307.912,94 μs | 99,83% | :white_check_mark: | Complex query benchmark using OUTER APPLY or LEFT LATERAL semantics. |
| Parse auto-dialect TOP/LIMIT/FETCH | 0,80 μs | N/A | - | - | - | Parser benchmark for automatic pagination dialect adaptation. |
| Parse complex join | 0,97 μs | N/A | - | - | - | Parser-focused benchmark for larger join trees and predicates. |
| Parse insert returning | 0,62 μs | N/A | - | - | - | Parser benchmark for INSERT ... RETURNING flows. |
| Parse on conflict do update | 1,03 μs | N/A | - | - | - | Parser benchmark for PostgreSQL/SQLite style UPSERT syntax handling. |
| Parse simple select | 0,26 μs | N/A | - | - | - | Parser-focused benchmark to isolate simple SELECT parsing cost. |
| Partition pruning select | 1.537,31 μs | N/A | - | - | - | Backlog benchmark for partition-pruned read paths. |
| Pivot count | N/A | N/A | - | - | - | Backlog benchmark for PIVOT/UNPIVOT style transformation. |
| Returning insert | 108,11 μs | 220.155,27 μs | 220.047,15 μs | 99,95% | :white_check_mark: | INSERT ... RETURNING / OUTPUT benchmark. |
| Returning update | 1.678,52 μs | 215.665,20 μs | 213.986,68 μs | 99,22% | :white_check_mark: | UPDATE ... RETURNING / OUTPUT benchmark. |
| Select correlated count | 404,62 μs | 375.323,20 μs | 374.918,58 μs | 99,89% | :white_check_mark: | Complex comparison benchmark for correlated subquery aggregation. |
| Select EXISTS predicate | 358,37 μs | 358.096,37 μs | 357.737,99 μs | 99,9% | :white_check_mark: | Complex comparison benchmark for EXISTS subqueries over users/orders datasets. |
| Select IN subquery | 484,57 μs | 368.078,87 μs | 367.594,29 μs | 99,87% | :white_check_mark: | Complex query benchmark using an IN sub-select predicate. |
| Select scalar subquery | 453,34 μs | 340.837,33 μs | 340.383,99 μs | 99,87% | :white_check_mark: | Complex query benchmark using a scalar sub-select. |
| UNION ALL projection | 168,52 μs | 196.941,02 μs | 196.772,51 μs | 99,91% | :white_check_mark: | Complex comparison benchmark for UNION ALL projections. |
| Window LAG | 229,66 μs | 199.603,14 μs | 199.373,49 μs | 99,88% | :white_check_mark: | Backlog benchmark for LAG/analytic window processing. |
| Window ROW_NUMBER | 257,97 μs | 238.236,02 μs | 237.978,05 μs | 99,89% | :white_check_mark: | Backlog benchmark for ROW_NUMBER window function. |
| **Batch** |  |  |  |  |  |  |
| Batch insert 10 | 210,34 μs | 216.351,58 μs | 216.141,24 μs | 99,9% | :white_check_mark: | Multi-statement / runner-oriented batch insert scenario. |
| Batch insert 100 | 1.587,03 μs | 220.557,74 μs | 218.970,71 μs | 99,28% | :white_check_mark: | Multi-statement / runner-oriented batch insert 100 scenario. |
| Batch mixed read/write | 974,22 μs | 199.371,39 μs | 198.397,17 μs | 99,51% | :white_check_mark: | Mixed DML and query batch flow closer to real application scripts. |
| Batch non-query | 245,82 μs | 309.022,33 μs | 308.776,51 μs | 99,92% | :white_check_mark: | Benchmark for pure non-query batch execution. |
| Batch reader multi-result | 147,12 μs | 267.235,60 μs | 267.088,48 μs | 99,94% | :white_check_mark: | ExecuteReader and multi-result batch flow. |
| Batch scalar | 1.115,11 μs | 220.818,12 μs | 219.703,01 μs | 99,5% | :white_check_mark: | Multi-statement scalar pipeline benchmark. |
| Batch transaction control | 89,79 μs | 235.570,86 μs | 235.481,07 μs | 99,96% | :white_check_mark: | Batch flow with BEGIN/COMMIT/ROLLBACK or equivalent transaction control. |
| Insert batch 10 | 501,14 μs | 265.812,07 μs | 265.310,93 μs | 99,81% | :white_check_mark: | New benchmark for smaller batch size to complement InsertBatch100. |
| Insert batch 100 | 3.276,53 μs | 828.934,63 μs | 825.658,10 μs | 99,6% | :white_check_mark: | Measures the insertion of one hundred rows in a sequential batch workload. |
| Insert batch 100 parallel | 7.072,02 μs | 16.922.084,53 μs | 16.915.012,51 μs | 99,96% | :white_check_mark: | Priority benchmark to measure concurrent batch insert throughput. |
| Parse multi-statement batch | 1,02 μs | N/A | - | - | - | Parser benchmark for multi-statement scripts and batch splitting. |
| Row count in batch | 103,79 μs | 244.135,90 μs | 244.032,11 μs | 99,96% | :white_check_mark: | Rowcount tracking across batch statements. |
| **Core** |  |  |  |  |  |  |
| Connection open | 4,82 μs | 69.121,92 μs | 69.117,10 μs | 99,99% | :white_check_mark: | Measures the overhead to create and open a fresh provider connection. |
| Delete by PK | 162,13 μs | 240.795,08 μs | 240.632,94 μs | 99,93% | :white_check_mark: | Measures deleting one row identified by primary key. |
| Insert single row | 71,75 μs | 204.088,71 μs | 204.016,96 μs | 99,96% | :white_check_mark: | Measures a single-row insert path end-to-end. |
| Row count after insert | 55,54 μs | 195.824,83 μs | 195.769,30 μs | 99,97% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-insert tracking. |
| Row count after select | 113,15 μs | 240.887,20 μs | 240.774,05 μs | 99,95% | :white_check_mark: | FOUND_ROWS()/rowcount-style post-select tracking. |
| Row count after update | 128,91 μs | 230.730,83 μs | 230.601,93 μs | 99,94% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-update tracking. |
| Select by PK | 794,32 μs | 227.031,17 μs | 226.236,85 μs | 99,65% | :white_check_mark: | Measures point lookup by primary key. |
| Select join | 1.100,95 μs | 354.519,87 μs | 353.418,92 μs | 99,69% | :white_check_mark: | Measures a representative joined read query across benchmark tables. |
| Sequence next value | 65,33 μs | 100.825,82 μs | 100.760,49 μs | 99,94% | :white_check_mark: | Measures obtaining the next value from a database sequence or equivalent. |
| Update by PK | 1.097,13 μs | 225.013,42 μs | 223.916,29 μs | 99,51% | :white_check_mark: | Measures updating one row identified by primary key. |
| Upsert | 1.477,19 μs | 272.567,53 μs | 271.090,34 μs | 99,46% | :white_check_mark: | Measures the provider-specific upsert path. |
| **Dialect** |  |  |  |  |  |  |
| Parse string aggregate within group | 0,57 μs | N/A | - | - | - | Parser benchmark for ordered-set aggregate syntax. |
| String aggregate | 213,53 μs | 255.274,23 μs | 255.060,71 μs | 99,92% | :white_check_mark: | Measures provider string aggregation with default ordering/shape. |
| String aggregate custom separator | 176,34 μs | 224.242,44 μs | 224.066,11 μs | 99,92% | :white_check_mark: | Aggregate concatenation with custom separator benchmark. |
| String aggregate distinct | 240,45 μs | 227.958,52 μs | 227.718,07 μs | 99,89% | :white_check_mark: | DISTINCT aggregate concatenation benchmark. |
| String aggregate large group | 1.543,12 μs | 547.241,87 μs | 545.698,74 μs | 99,72% | :white_check_mark: | Large-group concatenation benchmark to stress aggregation engine. |
| String aggregate ordered | 249,98 μs | 231.901,67 μs | 231.651,69 μs | 99,89% | :white_check_mark: | Ordered STRING_AGG / GROUP_CONCAT / LISTAGG benchmark. |
| **Json** |  |  |  |  |  |  |
| JSON insert cast | 13,33 μs | 67.164,13 μs | 67.150,80 μs | 99,98% | :white_check_mark: | JSON insert/extract flow including type coercion and cast overhead. |
| JSON path read | 16,28 μs | 70.605,73 μs | 70.589,45 μs | 99,98% | :white_check_mark: | Path-oriented JSON extraction with nested traversal. |
| JSON scalar read | 13,70 μs | 62.322,87 μs | 62.309,17 μs | 99,98% | :white_check_mark: | JSON_VALUE / JSON_EXTRACT / operator-based scalar access. |
| Parse JSON extract | 0,42 μs | N/A | - | - | - | Parser benchmark for JSON path extraction expressions. |
| **Setup** |  |  |  |  |  |  |
| Create schema | 41,25 μs | 151.149,40 μs | 151.108,15 μs | 99,97% | :white_check_mark: | Measures the cost to create the base benchmark schema and required objects. |
| **Temporal** |  |  |  |  |  |  |
| Date scalar | 10,11 μs | 84.403,78 μs | 84.393,66 μs | 99,99% | :white_check_mark: | Measures a representative scalar date/time expression. |
| Temporal current timestamp | 9,97 μs | 101.194,83 μs | 101.184,86 μs | 99,99% | :white_check_mark: | CURRENT_TIMESTAMP / NOW / GETDATE / SYSTIMESTAMP benchmark. |
| Temporal DATEADD | 40,55 μs | 46.397,80 μs | 46.357,25 μs | 99,91% | :white_check_mark: | DATEADD / DATE_ADD / TIMESTAMPADD cross-dialect benchmark. |
| Temporal NOW in ORDER BY | 175,57 μs | 155.488,36 μs | 155.312,79 μs | 99,89% | :white_check_mark: | Sort/order benchmark involving current time expressions. |
| Temporal NOW in WHERE | 93,68 μs | 144.422,33 μs | 144.328,65 μs | 99,94% | :white_check_mark: | Predicate evaluation with current time function. |
| **Transactions** |  |  |  |  |  |  |
| Nested savepoint flow | 2.002,08 μs | 152.703,30 μs | 150.701,22 μs | 98,69% | :white_check_mark: | Benchmark for nested savepoint orchestration in realistic transactional flows. |
| Release savepoint | 1.608,18 μs | 44.483,52 μs | 42.875,34 μs | 96,38% | :white_check_mark: | Benchmark for RELEASE SAVEPOINT handling. |
| Rollback to savepoint | 100,34 μs | 142.406,78 μs | 142.306,44 μs | 99,93% | :white_check_mark: | Benchmark for rollback-to-savepoint and snapshot restoration. |
| Savepoint create | 7,17 μs | 42.159,92 μs | 42.152,75 μs | 99,98% | :white_check_mark: | Benchmark for SAVEPOINT creation cost and transaction state tracking. |
| Transaction commit | 74,36 μs | 140.813,13 μs | 140.738,76 μs | 99,95% | :white_check_mark: | Measures transaction commit overhead for a small write workload. |
| Transaction rollback | 89,07 μs | 150.490,92 μs | 150.401,86 μs | 99,94% | :white_check_mark: | Measures transaction rollback overhead for a small write workload. |

Source files:
- ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Oracle_DbSqlLikeMem_Benchmarks-report.html
- ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Oracle_Testcontainers_Benchmarks-report.html

## PostgreSQL / Npgsql

| Feature | DbSqlLikeMem | Testcontainers | Diff | Percent | Result | Description |
|---|---:|---:|---:|---:|:---:|:---:|
| **AdvancedQuery** |  |  |  |  |  |  |
| Cross apply projection | 442,09 μs | 81.192,67 μs | 80.750,58 μs | 99,46% | :white_check_mark: | Complex query benchmark using CROSS APPLY or LATERAL semantics. |
| CTE simple | 141,37 μs | 46.452,38 μs | 46.311,01 μs | 99,7% | :white_check_mark: | Backlog benchmark for common table expressions. |
| Distinct projection | 188,57 μs | 57.389,44 μs | 57.200,87 μs | 99,67% | :white_check_mark: | Complex comparison benchmark for DISTINCT projection and deduplication. |
| Group by HAVING | 493,26 μs | 84.139,90 μs | 83.646,64 μs | 99,41% | :white_check_mark: | Complex comparison benchmark for grouped aggregates with HAVING. |
| Merge basic | 157,78 μs | 42.819,13 μs | 42.661,35 μs | 99,63% | :white_check_mark: | Backlog benchmark for MERGE-based upsert flows. |
| Multi-join aggregate | 422,80 μs | 83.318,47 μs | 82.895,66 μs | 99,49% | :white_check_mark: | Complex comparison benchmark for multi-join aggregate workloads. |
| Outer apply projection | 480,34 μs | 80.577,22 μs | 80.096,88 μs | 99,4% | :white_check_mark: | Complex query benchmark using OUTER APPLY or LEFT LATERAL semantics. |
| Parse auto-dialect TOP/LIMIT/FETCH | 0,44 μs | N/A | - | - | - | Parser benchmark for automatic pagination dialect adaptation. |
| Parse complex join | 1,01 μs | N/A | - | - | - | Parser-focused benchmark for larger join trees and predicates. |
| Parse insert returning | 0,57 μs | N/A | - | - | - | Parser benchmark for INSERT ... RETURNING flows. |
| Parse on conflict do update | 0,69 μs | N/A | - | - | - | Parser benchmark for PostgreSQL/SQLite style UPSERT syntax handling. |
| Parse simple select | 0,25 μs | N/A | - | - | - | Parser-focused benchmark to isolate simple SELECT parsing cost. |
| Partition pruning select | 697,72 μs | N/A | - | - | - | Backlog benchmark for partition-pruned read paths. |
| Pivot count | N/A | N/A | - | - | - | Backlog benchmark for PIVOT/UNPIVOT style transformation. |
| Returning insert | 72,41 μs | 63.078,58 μs | 63.006,17 μs | 99,89% | :white_check_mark: | INSERT ... RETURNING / OUTPUT benchmark. |
| Returning update | 206,87 μs | 43.664,65 μs | 43.457,78 μs | 99,53% | :white_check_mark: | UPDATE ... RETURNING / OUTPUT benchmark. |
| Select correlated count | 389,09 μs | 87.473,07 μs | 87.083,98 μs | 99,56% | :white_check_mark: | Complex comparison benchmark for correlated subquery aggregation. |
| Select EXISTS predicate | 423,39 μs | 100.993,22 μs | 100.569,83 μs | 99,58% | :white_check_mark: | Complex comparison benchmark for EXISTS subqueries over users/orders datasets. |
| Select IN subquery | 578,55 μs | 85.438,76 μs | 84.860,21 μs | 99,32% | :white_check_mark: | Complex query benchmark using an IN sub-select predicate. |
| Select scalar subquery | 441,43 μs | 103.668,34 μs | 103.226,91 μs | 99,57% | :white_check_mark: | Complex query benchmark using a scalar sub-select. |
| UNION ALL projection | 198,23 μs | 56.056,11 μs | 55.857,88 μs | 99,65% | :white_check_mark: | Complex comparison benchmark for UNION ALL projections. |
| Window LAG | 275,42 μs | 54.109,92 μs | 53.834,50 μs | 99,49% | :white_check_mark: | Backlog benchmark for LAG/analytic window processing. |
| Window ROW_NUMBER | 234,03 μs | 54.716,40 μs | 54.482,37 μs | 99,57% | :white_check_mark: | Backlog benchmark for ROW_NUMBER window function. |
| **Batch** |  |  |  |  |  |  |
| Batch insert 10 | 159,34 μs | 50.841,57 μs | 50.682,23 μs | 99,69% | :white_check_mark: | Multi-statement / runner-oriented batch insert scenario. |
| Batch insert 100 | 1.577,33 μs | 41.297,65 μs | 39.720,32 μs | 96,18% | :white_check_mark: | Multi-statement / runner-oriented batch insert 100 scenario. |
| Batch mixed read/write | 210,17 μs | 45.234,79 μs | 45.024,62 μs | 99,54% | :white_check_mark: | Mixed DML and query batch flow closer to real application scripts. |
| Batch non-query | 212,86 μs | 45.481,37 μs | 45.268,51 μs | 99,53% | :white_check_mark: | Benchmark for pure non-query batch execution. |
| Batch reader multi-result | 149,63 μs | 57.942,80 μs | 57.793,17 μs | 99,74% | :white_check_mark: | ExecuteReader and multi-result batch flow. |
| Batch scalar | 147,33 μs | 45.551,96 μs | 45.404,63 μs | 99,68% | :white_check_mark: | Multi-statement scalar pipeline benchmark. |
| Batch transaction control | 79,68 μs | 42.944,10 μs | 42.864,42 μs | 99,81% | :white_check_mark: | Batch flow with BEGIN/COMMIT/ROLLBACK or equivalent transaction control. |
| Insert batch 10 | 298,51 μs | 83.055,26 μs | 82.756,74 μs | 99,64% | :white_check_mark: | New benchmark for smaller batch size to complement InsertBatch100. |
| Insert batch 100 | 2.767,44 μs | 508.624,33 μs | 505.856,89 μs | 99,46% | :white_check_mark: | Measures the insertion of one hundred rows in a sequential batch workload. |
| Insert batch 100 parallel | 7.031,36 μs | 654.481,73 μs | 647.450,37 μs | 98,93% | :white_check_mark: | Priority benchmark to measure concurrent batch insert throughput. |
| Parse multi-statement batch | 0,97 μs | N/A | - | - | - | Parser benchmark for multi-statement scripts and batch splitting. |
| Row count in batch | 89,21 μs | 47.946,01 μs | 47.856,80 μs | 99,81% | :white_check_mark: | Rowcount tracking across batch statements. |
| **Core** |  |  |  |  |  |  |
| Connection open | 6,24 μs | 20.895,76 μs | 20.889,51 μs | 99,97% | :white_check_mark: | Measures the overhead to create and open a fresh provider connection. |
| Delete by PK | 168,78 μs | 49.759,06 μs | 49.590,28 μs | 99,66% | :white_check_mark: | Measures deleting one row identified by primary key. |
| Insert single row | 66,15 μs | 40.584,31 μs | 40.518,15 μs | 99,84% | :white_check_mark: | Measures a single-row insert path end-to-end. |
| Row count after insert | 63,91 μs | 40.604,38 μs | 40.540,47 μs | 99,84% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-insert tracking. |
| Row count after select | 115,04 μs | 45.040,54 μs | 44.925,50 μs | 99,74% | :white_check_mark: | FOUND_ROWS()/rowcount-style post-select tracking. |
| Row count after update | 122,25 μs | 47.174,12 μs | 47.051,87 μs | 99,74% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-update tracking. |
| Select by PK | 147,10 μs | 40.550,59 μs | 40.403,50 μs | 99,64% | :white_check_mark: | Measures point lookup by primary key. |
| Select join | 297,16 μs | 66.191,53 μs | 65.894,37 μs | 99,55% | :white_check_mark: | Measures a representative joined read query across benchmark tables. |
| Sequence next value | 59,65 μs | 39.114,77 μs | 39.055,12 μs | 99,85% | :white_check_mark: | Measures obtaining the next value from a database sequence or equivalent. |
| Update by PK | 177,55 μs | 52.155,54 μs | 51.977,99 μs | 99,66% | :white_check_mark: | Measures updating one row identified by primary key. |
| Upsert | 159,58 μs | 44.651,76 μs | 44.492,19 μs | 99,64% | :white_check_mark: | Measures the provider-specific upsert path. |
| **Dialect** |  |  |  |  |  |  |
| Parse string aggregate within group | 0,63 μs | N/A | - | - | - | Parser benchmark for ordered-set aggregate syntax. |
| String aggregate | 178,03 μs | 49.597,38 μs | 49.419,34 μs | 99,64% | :white_check_mark: | Measures provider string aggregation with default ordering/shape. |
| String aggregate custom separator | 160,64 μs | 47.853,92 μs | 47.693,28 μs | 99,66% | :white_check_mark: | Aggregate concatenation with custom separator benchmark. |
| String aggregate distinct | 242,41 μs | 57.825,70 μs | 57.583,29 μs | 99,58% | :white_check_mark: | DISTINCT aggregate concatenation benchmark. |
| String aggregate large group | 1.632,95 μs | 297.878,63 μs | 296.245,68 μs | 99,45% | :white_check_mark: | Large-group concatenation benchmark to stress aggregation engine. |
| String aggregate ordered | 187,32 μs | 50.024,98 μs | 49.837,65 μs | 99,63% | :white_check_mark: | Ordered STRING_AGG / GROUP_CONCAT / LISTAGG benchmark. |
| **Json** |  |  |  |  |  |  |
| JSON insert cast | 49,13 μs | 27.708,47 μs | 27.659,34 μs | 99,82% | :white_check_mark: | JSON insert/extract flow including type coercion and cast overhead. |
| JSON path read | 66,13 μs | 23.737,17 μs | 23.671,04 μs | 99,72% | :white_check_mark: | Path-oriented JSON extraction with nested traversal. |
| JSON scalar read | 54,13 μs | 23.144,02 μs | 23.089,89 μs | 99,77% | :white_check_mark: | JSON_VALUE / JSON_EXTRACT / operator-based scalar access. |
| Parse JSON extract | 0,38 μs | N/A | - | - | - | Parser benchmark for JSON path extraction expressions. |
| **Setup** |  |  |  |  |  |  |
| Create schema | 41,86 μs | 44.497,73 μs | 44.455,86 μs | 99,91% | :white_check_mark: | Measures the cost to create the base benchmark schema and required objects. |
| **Temporal** |  |  |  |  |  |  |
| Date scalar | 11,21 μs | 21.918,61 μs | 21.907,40 μs | 99,95% | :white_check_mark: | Measures a representative scalar date/time expression. |
| Temporal current timestamp | 9,64 μs | 22.658,70 μs | 22.649,06 μs | 99,96% | :white_check_mark: | CURRENT_TIMESTAMP / NOW / GETDATE / SYSTIMESTAMP benchmark. |
| Temporal DATEADD | 39,62 μs | 21.461,43 μs | 21.421,81 μs | 99,82% | :white_check_mark: | DATEADD / DATE_ADD / TIMESTAMPADD cross-dialect benchmark. |
| Temporal NOW in ORDER BY | 138,96 μs | 47.797,64 μs | 47.658,67 μs | 99,71% | :white_check_mark: | Sort/order benchmark involving current time expressions. |
| Temporal NOW in WHERE | 79,72 μs | 40.458,31 μs | 40.378,59 μs | 99,8% | :white_check_mark: | Predicate evaluation with current time function. |
| **Transactions** |  |  |  |  |  |  |
| Nested savepoint flow | 155,01 μs | 46.717,33 μs | 46.562,32 μs | 99,67% | :white_check_mark: | Benchmark for nested savepoint orchestration in realistic transactional flows. |
| Release savepoint | 9,15 μs | 24.819,16 μs | 24.810,01 μs | 99,96% | :white_check_mark: | Benchmark for RELEASE SAVEPOINT handling. |
| Rollback to savepoint | 102,81 μs | 47.849,95 μs | 47.747,14 μs | 99,79% | :white_check_mark: | Benchmark for rollback-to-savepoint and snapshot restoration. |
| Savepoint create | 8,50 μs | 25.956,33 μs | 25.947,83 μs | 99,97% | :white_check_mark: | Benchmark for SAVEPOINT creation cost and transaction state tracking. |
| Transaction commit | 71,07 μs | 42.120,72 μs | 42.049,64 μs | 99,83% | :white_check_mark: | Measures transaction commit overhead for a small write workload. |
| Transaction rollback | 84,78 μs | 38.594,74 μs | 38.509,96 μs | 99,78% | :white_check_mark: | Measures transaction rollback overhead for a small write workload. |

Source files:
- ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Npgsql_DbSqlLikeMem_Benchmarks-report.html
- ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Npgsql_Testcontainers_Benchmarks-report.html

## SQLite

| Feature | DbSqlLikeMem | Native | Diff | Percent | Result | Description |
|---|---:|---:|---:|---:|:---:|:---:|
| **AdvancedQuery** |  |  |  |  |  |  |
| Cross apply projection | N/A | N/A | - | - | - | Complex query benchmark using CROSS APPLY or LATERAL semantics. |
| CTE simple | 65,01 μs | 76,96 μs | 11,95 μs | 15,52% | :white_check_mark: | Backlog benchmark for common table expressions. |
| Distinct projection | 87,20 μs | 99,36 μs | 12,16 μs | 12,24% | :white_check_mark: | Complex comparison benchmark for DISTINCT projection and deduplication. |
| Group by HAVING | 161,42 μs | 172,24 μs | 10,82 μs | 6,28% | :white_check_mark: | Complex comparison benchmark for grouped aggregates with HAVING. |
| Merge basic | N/A | N/A | - | - | - | Backlog benchmark for MERGE-based upsert flows. |
| Multi-join aggregate | 167,25 μs | 180,83 μs | 13,58 μs | 7,51% | :white_check_mark: | Complex comparison benchmark for multi-join aggregate workloads. |
| Outer apply projection | N/A | N/A | - | - | - | Complex query benchmark using OUTER APPLY or LEFT LATERAL semantics. |
| Parse auto-dialect TOP/LIMIT/FETCH | 0,23 μs | N/A | - | - | - | Parser benchmark for automatic pagination dialect adaptation. |
| Parse complex join | 0,48 μs | N/A | - | - | - | Parser-focused benchmark for larger join trees and predicates. |
| Parse insert returning | 0,27 μs | N/A | - | - | - | Parser benchmark for INSERT ... RETURNING flows. |
| Parse on conflict do update | 0,38 μs | N/A | - | - | - | Parser benchmark for PostgreSQL/SQLite style UPSERT syntax handling. |
| Parse simple select | 0,13 μs | N/A | - | - | - | Parser-focused benchmark to isolate simple SELECT parsing cost. |
| Partition pruning select | 271,36 μs | N/A | - | - | - | Backlog benchmark for partition-pruned read paths. |
| Pivot count | N/A | N/A | - | - | - | Backlog benchmark for PIVOT/UNPIVOT style transformation. |
| Returning insert | 29,18 μs | 80,28 μs | 51,09 μs | 63,65% | :white_check_mark: | INSERT ... RETURNING / OUTPUT benchmark. |
| Returning update | 73,21 μs | 91,45 μs | 18,24 μs | 19,94% | :white_check_mark: | UPDATE ... RETURNING / OUTPUT benchmark. |
| Select correlated count | 165,35 μs | 158,31 μs | -7,04 μs | -4,45% | :x: | Complex comparison benchmark for correlated subquery aggregation. |
| Select EXISTS predicate | 146,37 μs | 168,51 μs | 22,15 μs | 13,14% | :white_check_mark: | Complex comparison benchmark for EXISTS subqueries over users/orders datasets. |
| Select IN subquery | 228,12 μs | 198,10 μs | -30,03 μs | -15,16% | :x: | Complex query benchmark using an IN sub-select predicate. |
| Select scalar subquery | 179,46 μs | 164,02 μs | -15,44 μs | -9,41% | :x: | Complex query benchmark using a scalar sub-select. |
| UNION ALL projection | 63,97 μs | 98,20 μs | 34,23 μs | 34,86% | :white_check_mark: | Complex comparison benchmark for UNION ALL projections. |
| Window LAG | 92,96 μs | 107,10 μs | 14,14 μs | 13,2% | :white_check_mark: | Backlog benchmark for LAG/analytic window processing. |
| Window ROW_NUMBER | 96,53 μs | 192,67 μs | 96,13 μs | 49,9% | :white_check_mark: | Backlog benchmark for ROW_NUMBER window function. |
| **Batch** |  |  |  |  |  |  |
| Batch insert 10 | 78,64 μs | 93,88 μs | 15,24 μs | 16,24% | :white_check_mark: | Multi-statement / runner-oriented batch insert scenario. |
| Batch insert 100 | 759,39 μs | 234,05 μs | -525,34 μs | -224,46% | :x: | Multi-statement / runner-oriented batch insert 100 scenario. |
| Batch mixed read/write | 87,76 μs | 97,37 μs | 9,61 μs | 9,87% | :white_check_mark: | Mixed DML and query batch flow closer to real application scripts. |
| Batch non-query | 92,73 μs | 105,28 μs | 12,55 μs | 11,92% | :white_check_mark: | Benchmark for pure non-query batch execution. |
| Batch reader multi-result | 57,82 μs | 95,37 μs | 37,55 μs | 39,37% | :white_check_mark: | ExecuteReader and multi-result batch flow. |
| Batch scalar | 57,41 μs | 110,15 μs | 52,74 μs | 47,88% | :white_check_mark: | Multi-statement scalar pipeline benchmark. |
| Batch transaction control | 36,30 μs | 86,63 μs | 50,33 μs | 58,1% | :white_check_mark: | Batch flow with BEGIN/COMMIT/ROLLBACK or equivalent transaction control. |
| Insert batch 10 | 117,17 μs | 130,05 μs | 12,88 μs | 9,9% | :white_check_mark: | New benchmark for smaller batch size to complement InsertBatch100. |
| Insert batch 100 | 1.020,38 μs | 644,05 μs | -376,33 μs | -58,43% | :x: | Measures the insertion of one hundred rows in a sequential batch workload. |
| Insert batch 100 parallel | 1.600,53 μs | 20.163,16 μs | 18.562,63 μs | 92,06% | :white_check_mark: | Priority benchmark to measure concurrent batch insert throughput. |
| Parse multi-statement batch | 0,49 μs | N/A | - | - | - | Parser benchmark for multi-statement scripts and batch splitting. |
| Row count in batch | 39,14 μs | 87,73 μs | 48,59 μs | 55,39% | :white_check_mark: | Rowcount tracking across batch statements. |
| **Core** |  |  |  |  |  |  |
| Connection open | 2,73 μs | 19,55 μs | 16,82 μs | 86,03% | :white_check_mark: | Measures the overhead to create and open a fresh provider connection. |
| Delete by PK | 62,83 μs | 96,62 μs | 33,79 μs | 34,97% | :white_check_mark: | Measures deleting one row identified by primary key. |
| Insert single row | 28,51 μs | 72,61 μs | 44,10 μs | 60,73% | :white_check_mark: | Measures a single-row insert path end-to-end. |
| Row count after insert | 23,62 μs | 80,19 μs | 56,57 μs | 70,54% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-insert tracking. |
| Row count after select | 45,74 μs | 80,41 μs | 34,67 μs | 43,11% | :white_check_mark: | FOUND_ROWS()/rowcount-style post-select tracking. |
| Row count after update | 52,12 μs | 90,07 μs | 37,95 μs | 42,13% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-update tracking. |
| Select by PK | 41,77 μs | 86,31 μs | 44,54 μs | 51,6% | :white_check_mark: | Measures point lookup by primary key. |
| Select join | 105,11 μs | 170,11 μs | 64,99 μs | 38,21% | :white_check_mark: | Measures a representative joined read query across benchmark tables. |
| Sequence next value | N/A | N/A | - | - | - | Measures obtaining the next value from a database sequence or equivalent. |
| Update by PK | 72,45 μs | 80,59 μs | 8,13 μs | 10,09% | :white_check_mark: | Measures updating one row identified by primary key. |
| Upsert | 60,67 μs | 91,03 μs | 30,36 μs | 33,35% | :white_check_mark: | Measures the provider-specific upsert path. |
| **Dialect** |  |  |  |  |  |  |
| Parse string aggregate within group | 0,44 μs | N/A | - | - | - | Parser benchmark for ordered-set aggregate syntax. |
| String aggregate | 70,65 μs | 102,39 μs | 31,73 μs | 30,99% | :white_check_mark: | Measures provider string aggregation with default ordering/shape. |
| String aggregate custom separator | 93,76 μs | 85,97 μs | -7,78 μs | -9,05% | :x: | Aggregate concatenation with custom separator benchmark. |
| String aggregate distinct | 114,61 μs | 102,67 μs | -11,94 μs | -11,63% | :x: | DISTINCT aggregate concatenation benchmark. |
| String aggregate large group | 1.182,12 μs | 401,90 μs | -780,22 μs | -194,13% | :x: | Large-group concatenation benchmark to stress aggregation engine. |
| String aggregate ordered | 117,31 μs | 100,29 μs | -17,01 μs | -16,97% | :x: | Ordered STRING_AGG / GROUP_CONCAT / LISTAGG benchmark. |
| **Json** |  |  |  |  |  |  |
| JSON insert cast | 11,57 μs | 25,54 μs | 13,97 μs | 54,7% | :white_check_mark: | JSON insert/extract flow including type coercion and cast overhead. |
| JSON path read | 11,04 μs | 27,66 μs | 16,61 μs | 60,07% | :white_check_mark: | Path-oriented JSON extraction with nested traversal. |
| JSON scalar read | 9,91 μs | 25,59 μs | 15,67 μs | 61,25% | :white_check_mark: | JSON_VALUE / JSON_EXTRACT / operator-based scalar access. |
| Parse JSON extract | 0,31 μs | N/A | - | - | - | Parser benchmark for JSON path extraction expressions. |
| **Setup** |  |  |  |  |  |  |
| Create schema | 21,22 μs | 117,06 μs | 95,84 μs | 81,87% | :white_check_mark: | Measures the cost to create the base benchmark schema and required objects. |
| **Temporal** |  |  |  |  |  |  |
| Date scalar | 4,77 μs | 24,48 μs | 19,70 μs | 80,5% | :white_check_mark: | Measures a representative scalar date/time expression. |
| Temporal current timestamp | 10,73 μs | 24,74 μs | 14,00 μs | 56,62% | :white_check_mark: | CURRENT_TIMESTAMP / NOW / GETDATE / SYSTIMESTAMP benchmark. |
| Temporal DATEADD | 11,87 μs | 23,81 μs | 11,94 μs | 50,15% | :white_check_mark: | DATEADD / DATE_ADD / TIMESTAMPADD cross-dialect benchmark. |
| Temporal NOW in ORDER BY | 122,08 μs | 102,64 μs | -19,44 μs | -18,94% | :x: | Sort/order benchmark involving current time expressions. |
| Temporal NOW in WHERE | 59,81 μs | 80,91 μs | 21,10 μs | 26,07% | :white_check_mark: | Predicate evaluation with current time function. |
| **Transactions** |  |  |  |  |  |  |
| Nested savepoint flow | 107,34 μs | 105,37 μs | -1,97 μs | -1,87% | :x: | Benchmark for nested savepoint orchestration in realistic transactional flows. |
| Release savepoint | 8,58 μs | 30,17 μs | 21,59 μs | 71,56% | :white_check_mark: | Benchmark for RELEASE SAVEPOINT handling. |
| Rollback to savepoint | 78,88 μs | 99,08 μs | 20,21 μs | 20,39% | :white_check_mark: | Benchmark for rollback-to-savepoint and snapshot restoration. |
| Savepoint create | 8,46 μs | 29,87 μs | 21,41 μs | 71,67% | :white_check_mark: | Benchmark for SAVEPOINT creation cost and transaction state tracking. |
| Transaction commit | 60,60 μs | 88,84 μs | 28,24 μs | 31,79% | :white_check_mark: | Measures transaction commit overhead for a small write workload. |
| Transaction rollback | 59,85 μs | 86,63 μs | 26,78 μs | 30,91% | :white_check_mark: | Measures transaction rollback overhead for a small write workload. |

Source files:
- ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Sqlite_DbSqlLikeMem_Benchmarks-report.html
- ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Sqlite_Native_Benchmarks-report.html

## DB2

| Feature | DbSqlLikeMem | Testcontainers | Diff | Percent | Result | Description |
|---|---:|---:|---:|---:|:---:|:---:|
| **AdvancedQuery** |  |  |  |  |  |  |
| Cross apply projection | 247,20 μs | 1.123.835,77 μs | 1.123.588,56 μs | 99,98% | :white_check_mark: | Complex query benchmark using CROSS APPLY or LATERAL semantics. |
| CTE simple | 154,72 μs | 571.676,30 μs | 571.521,58 μs | 99,97% | :white_check_mark: | Backlog benchmark for common table expressions. |
| Distinct projection | 98,24 μs | 523.047,10 μs | 522.948,86 μs | 99,98% | :white_check_mark: | Complex comparison benchmark for DISTINCT projection and deduplication. |
| Group by HAVING | 196,27 μs | 981.596,30 μs | 981.400,03 μs | 99,98% | :white_check_mark: | Complex comparison benchmark for grouped aggregates with HAVING. |
| Merge basic | 189,82 μs | 366.364,27 μs | 366.174,44 μs | 99,95% | :white_check_mark: | Backlog benchmark for MERGE-based upsert flows. |
| Multi-join aggregate | 197,35 μs | 971.071,00 μs | 970.873,65 μs | 99,98% | :white_check_mark: | Complex comparison benchmark for multi-join aggregate workloads. |
| Outer apply projection | 231,77 μs | 972.471,37 μs | 972.239,60 μs | 99,98% | :white_check_mark: | Complex query benchmark using OUTER APPLY or LEFT LATERAL semantics. |
| Parse auto-dialect TOP/LIMIT/FETCH | 0,32 μs | N/A | - | - | - | Parser benchmark for automatic pagination dialect adaptation. |
| Parse complex join | 0,63 μs | N/A | - | - | - | Parser-focused benchmark for larger join trees and predicates. |
| Parse insert returning | 0,34 μs | N/A | - | - | - | Parser benchmark for INSERT ... RETURNING flows. |
| Parse on conflict do update | 0,46 μs | N/A | - | - | - | Parser benchmark for PostgreSQL/SQLite style UPSERT syntax handling. |
| Parse simple select | 0,13 μs | N/A | - | - | - | Parser-focused benchmark to isolate simple SELECT parsing cost. |
| Partition pruning select | 515,84 μs | N/A | - | - | - | Backlog benchmark for partition-pruned read paths. |
| Pivot count | N/A | N/A | - | - | - | Backlog benchmark for PIVOT/UNPIVOT style transformation. |
| Returning insert | 49,13 μs | 380.332,90 μs | 380.283,77 μs | 99,99% | :white_check_mark: | INSERT ... RETURNING / OUTPUT benchmark. |
| Returning update | 126,16 μs | 343.843,27 μs | 343.717,11 μs | 99,96% | :white_check_mark: | UPDATE ... RETURNING / OUTPUT benchmark. |
| Select correlated count | 184,64 μs | 988.229,03 μs | 988.044,39 μs | 99,98% | :white_check_mark: | Complex comparison benchmark for correlated subquery aggregation. |
| Select EXISTS predicate | 176,96 μs | 928.112,93 μs | 927.935,97 μs | 99,98% | :white_check_mark: | Complex comparison benchmark for EXISTS subqueries over users/orders datasets. |
| Select IN subquery | 264,46 μs | 909.866,83 μs | 909.602,37 μs | 99,97% | :white_check_mark: | Complex query benchmark using an IN sub-select predicate. |
| Select scalar subquery | 789,63 μs | 1.129.252,90 μs | 1.128.463,27 μs | 99,93% | :white_check_mark: | Complex query benchmark using a scalar sub-select. |
| UNION ALL projection | 76,65 μs | 513.584,77 μs | 513.508,11 μs | 99,99% | :white_check_mark: | Complex comparison benchmark for UNION ALL projections. |
| Window LAG | 120,58 μs | 483.805,27 μs | 483.684,68 μs | 99,98% | :white_check_mark: | Backlog benchmark for LAG/analytic window processing. |
| Window ROW_NUMBER | 119,06 μs | 483.642,97 μs | 483.523,90 μs | 99,98% | :white_check_mark: | Backlog benchmark for ROW_NUMBER window function. |
| **Batch** |  |  |  |  |  |  |
| Batch insert 10 | 123,01 μs | 315.279,27 μs | 315.156,26 μs | 99,96% | :white_check_mark: | Multi-statement / runner-oriented batch insert scenario. |
| Batch insert 100 | 1.049,54 μs | 297.016,30 μs | 295.966,76 μs | 99,65% | :white_check_mark: | Multi-statement / runner-oriented batch insert 100 scenario. |
| Batch mixed read/write | 164,67 μs | 359.718,15 μs | 359.553,48 μs | 99,95% | :white_check_mark: | Mixed DML and query batch flow closer to real application scripts. |
| Batch non-query | 131,55 μs | 356.726,47 μs | 356.594,92 μs | 99,96% | :white_check_mark: | Benchmark for pure non-query batch execution. |
| Batch reader multi-result | 103,46 μs | 419.628,57 μs | 419.525,11 μs | 99,98% | :white_check_mark: | ExecuteReader and multi-result batch flow. |
| Batch scalar | 101,53 μs | 369.275,23 μs | 369.173,70 μs | 99,97% | :white_check_mark: | Multi-statement scalar pipeline benchmark. |
| Batch transaction control | 63,35 μs | 398.595,37 μs | 398.532,02 μs | 99,98% | :white_check_mark: | Batch flow with BEGIN/COMMIT/ROLLBACK or equivalent transaction control. |
| Insert batch 10 | 209,71 μs | 350.438,70 μs | 350.228,99 μs | 99,94% | :white_check_mark: | New benchmark for smaller batch size to complement InsertBatch100. |
| Insert batch 100 | 1.885,45 μs | 1.040.299,53 μs | 1.038.414,08 μs | 99,82% | :white_check_mark: | Measures the insertion of one hundred rows in a sequential batch workload. |
| Insert batch 100 parallel | 2.994,28 μs | 615.590,63 μs | 612.596,36 μs | 99,51% | :white_check_mark: | Priority benchmark to measure concurrent batch insert throughput. |
| Parse multi-statement batch | 0,62 μs | N/A | - | - | - | Parser benchmark for multi-statement scripts and batch splitting. |
| Row count in batch | 63,40 μs | 477.415,70 μs | 477.352,30 μs | 99,99% | :white_check_mark: | Rowcount tracking across batch statements. |
| **Core** |  |  |  |  |  |  |
| Connection open | 3,79 μs | 7.258,60 μs | 7.254,81 μs | 99,95% | :white_check_mark: | Measures the overhead to create and open a fresh provider connection. |
| Delete by PK | 108,35 μs | 352.580,53 μs | 352.472,18 μs | 99,97% | :white_check_mark: | Measures deleting one row identified by primary key. |
| Insert single row | 46,91 μs | 411.881,47 μs | 411.834,55 μs | 99,99% | :white_check_mark: | Measures a single-row insert path end-to-end. |
| Row count after insert | 37,83 μs | 483.031,33 μs | 482.993,51 μs | 99,99% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-insert tracking. |
| Row count after select | 72,13 μs | 530.919,10 μs | 530.846,97 μs | 99,99% | :white_check_mark: | FOUND_ROWS()/rowcount-style post-select tracking. |
| Row count after update | 86,40 μs | 349.675,33 μs | 349.588,93 μs | 99,98% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-update tracking. |
| Select by PK | 77,60 μs | 354.338,57 μs | 354.260,96 μs | 99,98% | :white_check_mark: | Measures point lookup by primary key. |
| Select join | 191,30 μs | 730.588,80 μs | 730.397,50 μs | 99,97% | :white_check_mark: | Measures a representative joined read query across benchmark tables. |
| Sequence next value | 11,72 μs | 28.959,73 μs | 28.948,02 μs | 99,96% | :white_check_mark: | Measures obtaining the next value from a database sequence or equivalent. |
| Update by PK | 144,30 μs | 347.670,57 μs | 347.526,27 μs | 99,96% | :white_check_mark: | Measures updating one row identified by primary key. |
| Upsert | 180,90 μs | 542.718,77 μs | 542.537,87 μs | 99,97% | :white_check_mark: | Measures the provider-specific upsert path. |
| **Dialect** |  |  |  |  |  |  |
| Parse string aggregate within group | 0,38 μs | N/A | - | - | - | Parser benchmark for ordered-set aggregate syntax. |
| String aggregate | 179,06 μs | 382.090,17 μs | 381.911,11 μs | 99,95% | :white_check_mark: | Measures provider string aggregation with default ordering/shape. |
| String aggregate custom separator | 177,70 μs | 344.120,13 μs | 343.942,43 μs | 99,95% | :white_check_mark: | Aggregate concatenation with custom separator benchmark. |
| String aggregate distinct | 210,44 μs | 340.893,80 μs | 340.683,36 μs | 99,94% | :white_check_mark: | DISTINCT aggregate concatenation benchmark. |
| String aggregate large group | 1.107,50 μs | 532.589,27 μs | 531.481,77 μs | 99,79% | :white_check_mark: | Large-group concatenation benchmark to stress aggregation engine. |
| String aggregate ordered | 178,13 μs | 336.760,00 μs | 336.581,87 μs | 99,95% | :white_check_mark: | Ordered STRING_AGG / GROUP_CONCAT / LISTAGG benchmark. |
| **Json** |  |  |  |  |  |  |
| JSON insert cast | 461,52 μs | 10.422,51 μs | 9.960,98 μs | 95,57% | :white_check_mark: | JSON insert/extract flow including type coercion and cast overhead. |
| JSON path read | 468,65 μs | 10.123,13 μs | 9.654,48 μs | 95,37% | :white_check_mark: | Path-oriented JSON extraction with nested traversal. |
| JSON scalar read | 470,40 μs | 10.245,11 μs | 9.774,70 μs | 95,41% | :white_check_mark: | JSON_VALUE / JSON_EXTRACT / operator-based scalar access. |
| Parse JSON extract | 0,24 μs | N/A | - | - | - | Parser benchmark for JSON path extraction expressions. |
| **Setup** |  |  |  |  |  |  |
| Create schema | 23,27 μs | 813.629,97 μs | 813.606,70 μs | 100% | :white_check_mark: | Measures the cost to create the base benchmark schema and required objects. |
| **Temporal** |  |  |  |  |  |  |
| Date scalar | 491,27 μs | 11.794,24 μs | 11.302,96 μs | 95,83% | :white_check_mark: | Measures a representative scalar date/time expression. |
| Temporal current timestamp | 478,19 μs | 7.747,64 μs | 7.269,45 μs | 93,83% | :white_check_mark: | CURRENT_TIMESTAMP / NOW / GETDATE / SYSTIMESTAMP benchmark. |
| Temporal DATEADD | 505,29 μs | 8.249,72 μs | 7.744,43 μs | 93,88% | :white_check_mark: | DATEADD / DATE_ADD / TIMESTAMPADD cross-dialect benchmark. |
| Temporal NOW in ORDER BY | 79,61 μs | 306.162,58 μs | 306.082,97 μs | 99,97% | :white_check_mark: | Sort/order benchmark involving current time expressions. |
| Temporal NOW in WHERE | 40,52 μs | 304.150,07 μs | 304.109,55 μs | 99,99% | :white_check_mark: | Predicate evaluation with current time function. |
| **Transactions** |  |  |  |  |  |  |
| Nested savepoint flow | 72,81 μs | 350.453,73 μs | 350.380,93 μs | 99,98% | :white_check_mark: | Benchmark for nested savepoint orchestration in realistic transactional flows. |
| Release savepoint | 4,72 μs | 9.911,10 μs | 9.906,37 μs | 99,95% | :white_check_mark: | Benchmark for RELEASE SAVEPOINT handling. |
| Rollback to savepoint | 51,97 μs | 333.229,43 μs | 333.177,46 μs | 99,98% | :white_check_mark: | Benchmark for rollback-to-savepoint and snapshot restoration. |
| Savepoint create | 4,15 μs | 8.488,92 μs | 8.484,77 μs | 99,95% | :white_check_mark: | Benchmark for SAVEPOINT creation cost and transaction state tracking. |
| Transaction commit | 34,26 μs | 299.291,18 μs | 299.256,92 μs | 99,99% | :white_check_mark: | Measures transaction commit overhead for a small write workload. |
| Transaction rollback | 35,68 μs | 351.977,27 μs | 351.941,59 μs | 99,99% | :white_check_mark: | Measures transaction rollback overhead for a small write workload. |

Source files:
- ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Db2_DbSqlLikeMem_Benchmarks-report.html
- ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Db2_Testcontainers_Benchmarks-report.html

