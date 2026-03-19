# Performance matrix

> Gerado automaticamente a partir dos relatórios `*-report-github.md` do BenchmarkDotNet e do catálogo `benchmark-feature-map.json`.
> Percentual: valor positivo = app mais rápida; valor negativo = banco mais rápido.

## MySQL

| Feature | DbSqlLikeMem | Testcontainers | Diff | Percent | Result | Description |
|---|---:|---:|---:|---:|:---:|:---:|
| **AdvancedQuery** |  |  |  |  |  |  |
| Cross apply projection | 323,44 μs | 406.203,43 μs | 405.879,99 μs | 99,92% | :white_check_mark: | Complex query benchmark using CROSS APPLY or LATERAL semantics. |
| CTE simple | N/A | N/A | - | - | - | Backlog benchmark for common table expressions. |
| Distinct projection | 131,78 μs | 218.747,29 μs | 218.615,51 μs | 99,94% | :white_check_mark: | Complex comparison benchmark for DISTINCT projection and deduplication. |
| Group by HAVING | 286,61 μs | 397.520,80 μs | 397.234,19 μs | 99,93% | :white_check_mark: | Complex comparison benchmark for grouped aggregates with HAVING. |
| Merge basic | N/A | N/A | - | - | - | Backlog benchmark for MERGE-based upsert flows. |
| Multi-join aggregate | 246,62 μs | 410.715,73 μs | 410.469,12 μs | 99,94% | :white_check_mark: | Complex comparison benchmark for multi-join aggregate workloads. |
| Outer apply projection | 298,54 μs | 430.836,57 μs | 430.538,02 μs | 99,93% | :white_check_mark: | Complex query benchmark using OUTER APPLY or LEFT LATERAL semantics. |
| Parse auto-dialect TOP/LIMIT/FETCH | 0,32 μs | N/A | - | - | - | Parser benchmark for automatic pagination dialect adaptation. |
| Parse complex join | 0,61 μs | N/A | - | - | - | Parser-focused benchmark for larger join trees and predicates. |
| Parse insert returning | 0,34 μs | N/A | - | - | - | Parser benchmark for INSERT ... RETURNING flows. |
| Parse on conflict do update | 0,53 μs | N/A | - | - | - | Parser benchmark for PostgreSQL/SQLite style UPSERT syntax handling. |
| Parse simple select | 0,20 μs | N/A | - | - | - | Parser-focused benchmark to isolate simple SELECT parsing cost. |
| Partition pruning select | N/A | N/A | - | - | - | Backlog benchmark for partition-pruned read paths. |
| Pivot count | N/A | N/A | - | - | - | Backlog benchmark for PIVOT/UNPIVOT style transformation. |
| Returning insert | N/A | N/A | - | - | - | INSERT ... RETURNING / OUTPUT benchmark. |
| Returning update | N/A | N/A | - | - | - | UPDATE ... RETURNING / OUTPUT benchmark. |
| Select correlated count | 357,89 μs | 390.542,70 μs | 390.184,81 μs | 99,91% | :white_check_mark: | Complex comparison benchmark for correlated subquery aggregation. |
| Select EXISTS predicate | 308,16 μs | 450.942,70 μs | 450.634,54 μs | 99,93% | :white_check_mark: | Complex comparison benchmark for EXISTS subqueries over users/orders datasets. |
| Select IN subquery | 285,16 μs | 1.656.481,80 μs | 1.656.196,64 μs | 99,98% | :white_check_mark: | Complex query benchmark using an IN sub-select predicate. |
| Select scalar subquery | 361,93 μs | 372.304,43 μs | 371.942,50 μs | 99,9% | :white_check_mark: | Complex query benchmark using a scalar sub-select. |
| UNION ALL projection | 224,32 μs | 197.715,20 μs | 197.490,88 μs | 99,89% | :white_check_mark: | Complex comparison benchmark for UNION ALL projections. |
| Window LAG | N/A | N/A | - | - | - | Backlog benchmark for LAG/analytic window processing. |
| Window ROW_NUMBER | N/A | N/A | - | - | - | Backlog benchmark for ROW_NUMBER window function. |
| **Batch** |  |  |  |  |  |  |
| Batch insert 10 | 150,69 μs | 141.369,26 μs | 141.218,57 μs | 99,89% | :white_check_mark: | Multi-statement / runner-oriented batch insert scenario. |
| Batch insert 100 | 971,97 μs | 133.107,49 μs | 132.135,52 μs | 99,27% | :white_check_mark: | Multi-statement / runner-oriented batch insert 100 scenario. |
| Batch mixed read/write | 154,10 μs | 160.197,64 μs | 160.043,54 μs | 99,9% | :white_check_mark: | Mixed DML and query batch flow closer to real application scripts. |
| Batch non-query | 202,61 μs | 198.402,53 μs | 198.199,92 μs | 99,9% | :white_check_mark: | Benchmark for pure non-query batch execution. |
| Batch reader multi-result | 131,01 μs | 193.291,52 μs | 193.160,51 μs | 99,93% | :white_check_mark: | ExecuteReader and multi-result batch flow. |
| Batch scalar | 135,47 μs | 154.186,77 μs | 154.051,30 μs | 99,91% | :white_check_mark: | Multi-statement scalar pipeline benchmark. |
| Batch transaction control | 56,51 μs | 178.933,22 μs | 178.876,71 μs | 99,97% | :white_check_mark: | Batch flow with BEGIN/COMMIT/ROLLBACK or equivalent transaction control. |
| Insert batch 10 | 256,72 μs | 307.300,04 μs | 307.043,33 μs | 99,92% | :white_check_mark: | New benchmark for smaller batch size to complement InsertBatch100. |
| Insert batch 100 | 1.859,49 μs | 1.180.179,47 μs | 1.178.319,98 μs | 99,84% | :white_check_mark: | Measures the insertion of one hundred rows in a sequential batch workload. |
| Insert batch 100 parallel | 3.620,65 μs | 254.166,82 μs | 250.546,17 μs | 98,58% | :white_check_mark: | Priority benchmark to measure concurrent batch insert throughput. |
| Parse multi-statement batch | 0,67 μs | N/A | - | - | - | Parser benchmark for multi-statement scripts and batch splitting. |
| Row count in batch | 102,24 μs | 148.395,70 μs | 148.293,46 μs | 99,93% | :white_check_mark: | Rowcount tracking across batch statements. |
| **Core** |  |  |  |  |  |  |
| Connection open | 3,60 μs | 8.411,46 μs | 8.407,87 μs | 99,96% | :white_check_mark: | Measures the overhead to create and open a fresh provider connection. |
| Delete by PK | 129,30 μs | 177.593,48 μs | 177.464,18 μs | 99,93% | :white_check_mark: | Measures deleting one row identified by primary key. |
| Insert single row | 73,24 μs | 125.054,79 μs | 124.981,56 μs | 99,94% | :white_check_mark: | Measures a single-row insert path end-to-end. |
| Row count after insert | 37,28 μs | 163.875,79 μs | 163.838,51 μs | 99,98% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-insert tracking. |
| Row count after select | 85,83 μs | 173.850,88 μs | 173.765,05 μs | 99,95% | :white_check_mark: | FOUND_ROWS()/rowcount-style post-select tracking. |
| Row count after update | 93,59 μs | 174.118,92 μs | 174.025,34 μs | 99,95% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-update tracking. |
| Select by PK | 82,32 μs | 108.343,98 μs | 108.261,66 μs | 99,92% | :white_check_mark: | Measures point lookup by primary key. |
| Select join | 205,90 μs | 241.909,28 μs | 241.703,38 μs | 99,91% | :white_check_mark: | Measures a representative joined read query across benchmark tables. |
| Sequence next value | N/A | N/A | - | - | - | Measures obtaining the next value from a database sequence or equivalent. |
| Update by PK | 199,04 μs | 165.382,42 μs | 165.183,38 μs | 99,88% | :white_check_mark: | Measures updating one row identified by primary key. |
| Upsert | 104,13 μs | 106.882,25 μs | 106.778,12 μs | 99,9% | :white_check_mark: | Measures the provider-specific upsert path. |
| **Dialect** |  |  |  |  |  |  |
| Parse string aggregate within group | 0,64 μs | N/A | - | - | - | Parser benchmark for ordered-set aggregate syntax. |
| String aggregate | 136,08 μs | 98.562,36 μs | 98.426,28 μs | 99,86% | :white_check_mark: | Measures provider string aggregation with default ordering/shape. |
| String aggregate custom separator | 155,84 μs | 124.297,71 μs | 124.141,87 μs | 99,87% | :white_check_mark: | Aggregate concatenation with custom separator benchmark. |
| String aggregate distinct | 276,74 μs | 139.291,35 μs | 139.014,61 μs | 99,8% | :white_check_mark: | DISTINCT aggregate concatenation benchmark. |
| String aggregate large group | 1.294,85 μs | 645.082,17 μs | 643.787,32 μs | 99,8% | :white_check_mark: | Large-group concatenation benchmark to stress aggregation engine. |
| String aggregate ordered | 273,79 μs | 125.601,23 μs | 125.327,43 μs | 99,78% | :white_check_mark: | Ordered STRING_AGG / GROUP_CONCAT / LISTAGG benchmark. |
| **Json** |  |  |  |  |  |  |
| JSON insert cast | 44,12 μs | 8.437,16 μs | 8.393,05 μs | 99,48% | :white_check_mark: | JSON insert/extract flow including type coercion and cast overhead. |
| JSON path read | 49,03 μs | 8.722,41 μs | 8.673,38 μs | 99,44% | :white_check_mark: | Path-oriented JSON extraction with nested traversal. |
| JSON scalar read | 44,32 μs | 8.729,82 μs | 8.685,50 μs | 99,49% | :white_check_mark: | JSON_VALUE / JSON_EXTRACT / operator-based scalar access. |
| Parse JSON extract | 0,33 μs | N/A | - | - | - | Parser benchmark for JSON path extraction expressions. |
| **Setup** |  |  |  |  |  |  |
| Create schema | 23,87 μs | 202.390,88 μs | 202.367,00 μs | 99,99% | :white_check_mark: | Measures the cost to create the base benchmark schema and required objects. |
| **Temporal** |  |  |  |  |  |  |
| Date scalar | 22,03 μs | 9.802,02 μs | 9.780,00 μs | 99,78% | :white_check_mark: | Measures a representative scalar date/time expression. |
| Temporal current timestamp | 20,57 μs | 9.354,06 μs | 9.333,50 μs | 99,78% | :white_check_mark: | CURRENT_TIMESTAMP / NOW / GETDATE / SYSTIMESTAMP benchmark. |
| Temporal DATEADD | 31,90 μs | 9.288,41 μs | 9.256,51 μs | 99,66% | :white_check_mark: | DATEADD / DATE_ADD / TIMESTAMPADD cross-dialect benchmark. |
| Temporal NOW in ORDER BY | 92,25 μs | 116.984,45 μs | 116.892,21 μs | 99,92% | :white_check_mark: | Sort/order benchmark involving current time expressions. |
| Temporal NOW in WHERE | 82,75 μs | 105.766,73 μs | 105.683,98 μs | 99,92% | :white_check_mark: | Predicate evaluation with current time function. |
| **Transactions** |  |  |  |  |  |  |
| Nested savepoint flow | 118,74 μs | 121.454,84 μs | 121.336,10 μs | 99,9% | :white_check_mark: | Benchmark for nested savepoint orchestration in realistic transactional flows. |
| Release savepoint | 4,76 μs | 10.879,25 μs | 10.874,49 μs | 99,96% | :white_check_mark: | Benchmark for RELEASE SAVEPOINT handling. |
| Rollback to savepoint | 95,55 μs | 114.795,58 μs | 114.700,03 μs | 99,92% | :white_check_mark: | Benchmark for rollback-to-savepoint and snapshot restoration. |
| Savepoint create | 4,50 μs | 9.352,38 μs | 9.347,89 μs | 99,95% | :white_check_mark: | Benchmark for SAVEPOINT creation cost and transaction state tracking. |
| Transaction commit | 76,42 μs | 113.237,14 μs | 113.160,72 μs | 99,93% | :white_check_mark: | Measures transaction commit overhead for a small write workload. |
| Transaction rollback | 64,25 μs | 117.727,43 μs | 117.663,18 μs | 99,95% | :white_check_mark: | Measures transaction rollback overhead for a small write workload. |

Source files:
- ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.MySql_DbSqlLikeMem_Benchmarks-report.html
- ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.MySql_Testcontainers_Benchmarks-report.html

## SQL Server

| Feature | DbSqlLikeMem | Testcontainers | Diff | Percent | Result | Description |
|---|---:|---:|---:|---:|:---:|:---:|
| **AdvancedQuery** |  |  |  |  |  |  |
| Cross apply projection | 597,48 μs | 129.755,89 μs | 129.158,41 μs | 99,54% | :white_check_mark: | Complex query benchmark using CROSS APPLY or LATERAL semantics. |
| CTE simple | 228,30 μs | 65.950,01 μs | 65.721,71 μs | 99,65% | :white_check_mark: | Backlog benchmark for common table expressions. |
| Distinct projection | 253,24 μs | 101.176,61 μs | 100.923,37 μs | 99,75% | :white_check_mark: | Complex comparison benchmark for DISTINCT projection and deduplication. |
| Group by HAVING | 461,58 μs | 174.549,87 μs | 174.088,28 μs | 99,74% | :white_check_mark: | Complex comparison benchmark for grouped aggregates with HAVING. |
| Merge basic | 362,09 μs | 72.796,46 μs | 72.434,37 μs | 99,5% | :white_check_mark: | Backlog benchmark for MERGE-based upsert flows. |
| Multi-join aggregate | 458,65 μs | 156.777,20 μs | 156.318,55 μs | 99,71% | :white_check_mark: | Complex comparison benchmark for multi-join aggregate workloads. |
| Outer apply projection | 573,82 μs | 124.840,16 μs | 124.266,34 μs | 99,54% | :white_check_mark: | Complex query benchmark using OUTER APPLY or LEFT LATERAL semantics. |
| Parse auto-dialect TOP/LIMIT/FETCH | 0,40 μs | N/A | - | - | - | Parser benchmark for automatic pagination dialect adaptation. |
| Parse complex join | 0,95 μs | N/A | - | - | - | Parser-focused benchmark for larger join trees and predicates. |
| Parse insert returning | 0,46 μs | N/A | - | - | - | Parser benchmark for INSERT ... RETURNING flows. |
| Parse on conflict do update | 0,71 μs | N/A | - | - | - | Parser benchmark for PostgreSQL/SQLite style UPSERT syntax handling. |
| Parse simple select | 0,25 μs | N/A | - | - | - | Parser-focused benchmark to isolate simple SELECT parsing cost. |
| Partition pruning select | 757,46 μs | N/A | - | - | - | Backlog benchmark for partition-pruned read paths. |
| Pivot count | 315,82 μs | 61.775,77 μs | 61.459,95 μs | 99,49% | :white_check_mark: | Backlog benchmark for PIVOT/UNPIVOT style transformation. |
| Returning insert | 175,18 μs | 52.507,78 μs | 52.332,60 μs | 99,67% | :white_check_mark: | INSERT ... RETURNING / OUTPUT benchmark. |
| Returning update | 267,37 μs | 67.467,49 μs | 67.200,11 μs | 99,6% | :white_check_mark: | UPDATE ... RETURNING / OUTPUT benchmark. |
| Select correlated count | 672,61 μs | 150.931,92 μs | 150.259,32 μs | 99,55% | :white_check_mark: | Complex comparison benchmark for correlated subquery aggregation. |
| Select EXISTS predicate | 559,07 μs | 141.141,53 μs | 140.582,45 μs | 99,6% | :white_check_mark: | Complex comparison benchmark for EXISTS subqueries over users/orders datasets. |
| Select IN subquery | 503,15 μs | 147.711,21 μs | 147.208,06 μs | 99,66% | :white_check_mark: | Complex query benchmark using an IN sub-select predicate. |
| Select scalar subquery | 536,09 μs | 140.287,10 μs | 139.751,01 μs | 99,62% | :white_check_mark: | Complex query benchmark using a scalar sub-select. |
| UNION ALL projection | 470,67 μs | 93.516,70 μs | 93.046,03 μs | 99,5% | :white_check_mark: | Complex comparison benchmark for UNION ALL projections. |
| Window LAG | 283,18 μs | 73.341,16 μs | 73.057,97 μs | 99,61% | :white_check_mark: | Backlog benchmark for LAG/analytic window processing. |
| Window ROW_NUMBER | 295,46 μs | 72.974,19 μs | 72.678,72 μs | 99,6% | :white_check_mark: | Backlog benchmark for ROW_NUMBER window function. |
| **Batch** |  |  |  |  |  |  |
| Batch insert 10 | 277,23 μs | 56.820,94 μs | 56.543,71 μs | 99,51% | :white_check_mark: | Multi-statement / runner-oriented batch insert scenario. |
| Batch insert 100 | 1.301,83 μs | 64.071,57 μs | 62.769,74 μs | 97,97% | :white_check_mark: | Multi-statement / runner-oriented batch insert 100 scenario. |
| Batch mixed read/write | 276,91 μs | 69.275,58 μs | 68.998,66 μs | 99,6% | :white_check_mark: | Mixed DML and query batch flow closer to real application scripts. |
| Batch non-query | 365,61 μs | 74.654,02 μs | 74.288,42 μs | 99,51% | :white_check_mark: | Benchmark for pure non-query batch execution. |
| Batch reader multi-result | 326,38 μs | 74.129,74 μs | 73.803,37 μs | 99,56% | :white_check_mark: | ExecuteReader and multi-result batch flow. |
| Batch scalar | 352,68 μs | 66.588,55 μs | 66.235,87 μs | 99,47% | :white_check_mark: | Multi-statement scalar pipeline benchmark. |
| Batch transaction control | 101,00 μs | 54.091,83 μs | 53.990,83 μs | 99,81% | :white_check_mark: | Batch flow with BEGIN/COMMIT/ROLLBACK or equivalent transaction control. |
| Insert batch 10 | 393,57 μs | 126.412,71 μs | 126.019,14 μs | 99,69% | :white_check_mark: | New benchmark for smaller batch size to complement InsertBatch100. |
| Insert batch 100 | 2.601,40 μs | 809.535,43 μs | 806.934,03 μs | 99,68% | :white_check_mark: | Measures the insertion of one hundred rows in a sequential batch workload. |
| Insert batch 100 parallel | 5.618,11 μs | 829.130,00 μs | 823.511,89 μs | 99,32% | :white_check_mark: | Priority benchmark to measure concurrent batch insert throughput. |
| Parse multi-statement batch | 0,84 μs | N/A | - | - | - | Parser benchmark for multi-statement scripts and batch splitting. |
| Row count in batch | 194,86 μs | 66.162,38 μs | 65.967,52 μs | 99,71% | :white_check_mark: | Rowcount tracking across batch statements. |
| **Core** |  |  |  |  |  |  |
| Connection open | 5,10 μs | 18.185,62 μs | 18.180,53 μs | 99,97% | :white_check_mark: | Measures the overhead to create and open a fresh provider connection. |
| Delete by PK | 276,39 μs | 72.794,30 μs | 72.517,91 μs | 99,62% | :white_check_mark: | Measures deleting one row identified by primary key. |
| Insert single row | 181,29 μs | 45.356,34 μs | 45.175,04 μs | 99,6% | :white_check_mark: | Measures a single-row insert path end-to-end. |
| Row count after insert | 73,44 μs | 47.663,75 μs | 47.590,31 μs | 99,85% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-insert tracking. |
| Row count after select | 184,83 μs | 57.829,43 μs | 57.644,59 μs | 99,68% | :white_check_mark: | FOUND_ROWS()/rowcount-style post-select tracking. |
| Row count after update | 162,99 μs | 66.973,77 μs | 66.810,78 μs | 99,76% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-update tracking. |
| Select by PK | 163,71 μs | 55.505,30 μs | 55.341,59 μs | 99,71% | :white_check_mark: | Measures point lookup by primary key. |
| Select join | 353,71 μs | 102.467,31 μs | 102.113,60 μs | 99,65% | :white_check_mark: | Measures a representative joined read query across benchmark tables. |
| Sequence next value | 189,26 μs | 53.396,93 μs | 53.207,67 μs | 99,65% | :white_check_mark: | Measures obtaining the next value from a database sequence or equivalent. |
| Update by PK | 240,52 μs | 71.623,33 μs | 71.382,81 μs | 99,66% | :white_check_mark: | Measures updating one row identified by primary key. |
| Upsert | 460,32 μs | 68.597,39 μs | 68.137,07 μs | 99,33% | :white_check_mark: | Measures the provider-specific upsert path. |
| **Dialect** |  |  |  |  |  |  |
| Parse string aggregate within group | 0,50 μs | N/A | - | - | - | Parser benchmark for ordered-set aggregate syntax. |
| String aggregate | 258,99 μs | 72.273,55 μs | 72.014,57 μs | 99,64% | :white_check_mark: | Measures provider string aggregation with default ordering/shape. |
| String aggregate custom separator | 295,77 μs | 65.103,15 μs | 64.807,38 μs | 99,55% | :white_check_mark: | Aggregate concatenation with custom separator benchmark. |
| String aggregate distinct | 362,83 μs | 79.811,99 μs | 79.449,15 μs | 99,55% | :white_check_mark: | DISTINCT aggregate concatenation benchmark. |
| String aggregate large group | 1.496,32 μs | 457.082,70 μs | 455.586,38 μs | 99,67% | :white_check_mark: | Large-group concatenation benchmark to stress aggregation engine. |
| String aggregate ordered | 349,74 μs | 67.005,05 μs | 66.655,30 μs | 99,48% | :white_check_mark: | Ordered STRING_AGG / GROUP_CONCAT / LISTAGG benchmark. |
| **Json** |  |  |  |  |  |  |
| JSON insert cast | 74,23 μs | 18.808,87 μs | 18.734,64 μs | 99,61% | :white_check_mark: | JSON insert/extract flow including type coercion and cast overhead. |
| JSON path read | 77,55 μs | 18.419,20 μs | 18.341,66 μs | 99,58% | :white_check_mark: | Path-oriented JSON extraction with nested traversal. |
| JSON scalar read | 71,89 μs | 17.657,36 μs | 17.585,47 μs | 99,59% | :white_check_mark: | JSON_VALUE / JSON_EXTRACT / operator-based scalar access. |
| Parse JSON extract | 0,37 μs | N/A | - | - | - | Parser benchmark for JSON path extraction expressions. |
| **Setup** |  |  |  |  |  |  |
| Create schema | 90,28 μs | 96.422,97 μs | 96.332,69 μs | 99,91% | :white_check_mark: | Measures the cost to create the base benchmark schema and required objects. |
| **Temporal** |  |  |  |  |  |  |
| Date scalar | 64,61 μs | 17.536,49 μs | 17.471,88 μs | 99,63% | :white_check_mark: | Measures a representative scalar date/time expression. |
| Temporal current timestamp | 63,89 μs | 21.949,42 μs | 21.885,53 μs | 99,71% | :white_check_mark: | CURRENT_TIMESTAMP / NOW / GETDATE / SYSTIMESTAMP benchmark. |
| Temporal DATEADD | 90,17 μs | 19.786,73 μs | 19.696,56 μs | 99,54% | :white_check_mark: | DATEADD / DATE_ADD / TIMESTAMPADD cross-dialect benchmark. |
| Temporal NOW in ORDER BY | 213,86 μs | 62.183,42 μs | 61.969,56 μs | 99,66% | :white_check_mark: | Sort/order benchmark involving current time expressions. |
| Temporal NOW in WHERE | 169,49 μs | 56.939,01 μs | 56.769,52 μs | 99,7% | :white_check_mark: | Predicate evaluation with current time function. |
| **Transactions** |  |  |  |  |  |  |
| Nested savepoint flow | 1.666,27 μs | 70.792,29 μs | 69.126,02 μs | 97,65% | :white_check_mark: | Benchmark for nested savepoint orchestration in realistic transactional flows. |
| Release savepoint | 1.289,77 μs | 20.934,99 μs | 19.645,22 μs | 93,84% | :white_check_mark: | Benchmark for RELEASE SAVEPOINT handling. |
| Rollback to savepoint | 2.099,06 μs | 61.809,77 μs | 59.710,72 μs | 96,6% | :white_check_mark: | Benchmark for rollback-to-savepoint and snapshot restoration. |
| Savepoint create | 1.466,63 μs | 21.289,36 μs | 19.822,73 μs | 93,11% | :white_check_mark: | Benchmark for SAVEPOINT creation cost and transaction state tracking. |
| Transaction commit | 181,71 μs | 62.548,75 μs | 62.367,04 μs | 99,71% | :white_check_mark: | Measures transaction commit overhead for a small write workload. |
| Transaction rollback | 176,96 μs | 51.137,99 μs | 50.961,02 μs | 99,65% | :white_check_mark: | Measures transaction rollback overhead for a small write workload. |

Source files:
- ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.SqlServer_DbSqlLikeMem_Benchmarks-report.html
- ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.SqlServer_Testcontainers_Benchmarks-report.html

## SQL Azure

| Feature | DbSqlLikeMem | External | Diff | Percent | Result | Description |
|---|---:|---:|---:|---:|:---:|:---:|
| **AdvancedQuery** |  |  |  |  |  |  |
| Cross apply projection | 511,90 μs | N/A | - | - | - | Complex query benchmark using CROSS APPLY or LATERAL semantics. |
| CTE simple | 152,93 μs | N/A | - | - | - | Backlog benchmark for common table expressions. |
| Distinct projection | 212,21 μs | N/A | - | - | - | Complex comparison benchmark for DISTINCT projection and deduplication. |
| Group by HAVING | 394,41 μs | N/A | - | - | - | Complex comparison benchmark for grouped aggregates with HAVING. |
| Merge basic | 338,73 μs | N/A | - | - | - | Backlog benchmark for MERGE-based upsert flows. |
| Multi-join aggregate | 364,56 μs | N/A | - | - | - | Complex comparison benchmark for multi-join aggregate workloads. |
| Outer apply projection | 469,84 μs | N/A | - | - | - | Complex query benchmark using OUTER APPLY or LEFT LATERAL semantics. |
| Parse auto-dialect TOP/LIMIT/FETCH | 0,36 μs | N/A | - | - | - | Parser benchmark for automatic pagination dialect adaptation. |
| Parse complex join | 0,83 μs | N/A | - | - | - | Parser-focused benchmark for larger join trees and predicates. |
| Parse insert returning | 0,47 μs | N/A | - | - | - | Parser benchmark for INSERT ... RETURNING flows. |
| Parse on conflict do update | 0,70 μs | N/A | - | - | - | Parser benchmark for PostgreSQL/SQLite style UPSERT syntax handling. |
| Parse simple select | 0,23 μs | N/A | - | - | - | Parser-focused benchmark to isolate simple SELECT parsing cost. |
| Partition pruning select | 676,89 μs | N/A | - | - | - | Backlog benchmark for partition-pruned read paths. |
| Pivot count | 265,72 μs | N/A | - | - | - | Backlog benchmark for PIVOT/UNPIVOT style transformation. |
| Returning insert | 138,66 μs | N/A | - | - | - | INSERT ... RETURNING / OUTPUT benchmark. |
| Returning update | 211,35 μs | N/A | - | - | - | UPDATE ... RETURNING / OUTPUT benchmark. |
| Select correlated count | 495,98 μs | N/A | - | - | - | Complex comparison benchmark for correlated subquery aggregation. |
| Select EXISTS predicate | 494,85 μs | N/A | - | - | - | Complex comparison benchmark for EXISTS subqueries over users/orders datasets. |
| Select IN subquery | 481,03 μs | N/A | - | - | - | Complex query benchmark using an IN sub-select predicate. |
| Select scalar subquery | 439,49 μs | N/A | - | - | - | Complex query benchmark using a scalar sub-select. |
| UNION ALL projection | 433,77 μs | N/A | - | - | - | Complex comparison benchmark for UNION ALL projections. |
| Window LAG | 232,41 μs | N/A | - | - | - | Backlog benchmark for LAG/analytic window processing. |
| Window ROW_NUMBER | 265,79 μs | N/A | - | - | - | Backlog benchmark for ROW_NUMBER window function. |
| **Batch** |  |  |  |  |  |  |
| Batch insert 10 | 245,07 μs | N/A | - | - | - | Multi-statement / runner-oriented batch insert scenario. |
| Batch insert 100 | 1.418,04 μs | N/A | - | - | - | Multi-statement / runner-oriented batch insert 100 scenario. |
| Batch mixed read/write | 231,60 μs | N/A | - | - | - | Mixed DML and query batch flow closer to real application scripts. |
| Batch non-query | 369,28 μs | N/A | - | - | - | Benchmark for pure non-query batch execution. |
| Batch reader multi-result | 287,03 μs | N/A | - | - | - | ExecuteReader and multi-result batch flow. |
| Batch scalar | 276,51 μs | N/A | - | - | - | Multi-statement scalar pipeline benchmark. |
| Batch transaction control | 71,89 μs | N/A | - | - | - | Batch flow with BEGIN/COMMIT/ROLLBACK or equivalent transaction control. |
| Insert batch 10 | 366,93 μs | N/A | - | - | - | New benchmark for smaller batch size to complement InsertBatch100. |
| Insert batch 100 | 2.631,04 μs | N/A | - | - | - | Measures the insertion of one hundred rows in a sequential batch workload. |
| Insert batch 100 parallel | 5.962,89 μs | N/A | - | - | - | Priority benchmark to measure concurrent batch insert throughput. |
| Parse multi-statement batch | 0,93 μs | N/A | - | - | - | Parser benchmark for multi-statement scripts and batch splitting. |
| Row count in batch | 181,54 μs | N/A | - | - | - | Rowcount tracking across batch statements. |
| **Core** |  |  |  |  |  |  |
| Connection open | 4,72 μs | N/A | - | - | - | Measures the overhead to create and open a fresh provider connection. |
| Delete by PK | 226,53 μs | N/A | - | - | - | Measures deleting one row identified by primary key. |
| Insert single row | 141,65 μs | N/A | - | - | - | Measures a single-row insert path end-to-end. |
| Row count after insert | 43,82 μs | N/A | - | - | - | ROWCOUNT/ROW_COUNT/CHANGES style post-insert tracking. |
| Row count after select | 159,17 μs | N/A | - | - | - | FOUND_ROWS()/rowcount-style post-select tracking. |
| Row count after update | 95,58 μs | N/A | - | - | - | ROWCOUNT/ROW_COUNT/CHANGES style post-update tracking. |
| Select by PK | 137,66 μs | N/A | - | - | - | Measures point lookup by primary key. |
| Select join | 307,65 μs | N/A | - | - | - | Measures a representative joined read query across benchmark tables. |
| Sequence next value | 183,34 μs | N/A | - | - | - | Measures obtaining the next value from a database sequence or equivalent. |
| Update by PK | 209,14 μs | N/A | - | - | - | Measures updating one row identified by primary key. |
| Upsert | 304,36 μs | N/A | - | - | - | Measures the provider-specific upsert path. |
| **Dialect** |  |  |  |  |  |  |
| Parse string aggregate within group | 0,52 μs | N/A | - | - | - | Parser benchmark for ordered-set aggregate syntax. |
| String aggregate | 222,40 μs | N/A | - | - | - | Measures provider string aggregation with default ordering/shape. |
| String aggregate custom separator | 254,91 μs | N/A | - | - | - | Aggregate concatenation with custom separator benchmark. |
| String aggregate distinct | 324,80 μs | N/A | - | - | - | DISTINCT aggregate concatenation benchmark. |
| String aggregate large group | 1.582,21 μs | N/A | - | - | - | Large-group concatenation benchmark to stress aggregation engine. |
| String aggregate ordered | 304,04 μs | N/A | - | - | - | Ordered STRING_AGG / GROUP_CONCAT / LISTAGG benchmark. |
| **Json** |  |  |  |  |  |  |
| JSON insert cast | 79,30 μs | N/A | - | - | - | JSON insert/extract flow including type coercion and cast overhead. |
| JSON path read | 75,56 μs | N/A | - | - | - | Path-oriented JSON extraction with nested traversal. |
| JSON scalar read | 72,09 μs | N/A | - | - | - | JSON_VALUE / JSON_EXTRACT / operator-based scalar access. |
| Parse JSON extract | 0,37 μs | N/A | - | - | - | Parser benchmark for JSON path extraction expressions. |
| **Setup** |  |  |  |  |  |  |
| Create schema | 34,45 μs | N/A | - | - | - | Measures the cost to create the base benchmark schema and required objects. |
| **Temporal** |  |  |  |  |  |  |
| Date scalar | 67,14 μs | N/A | - | - | - | Measures a representative scalar date/time expression. |
| Temporal current timestamp | 63,70 μs | N/A | - | - | - | CURRENT_TIMESTAMP / NOW / GETDATE / SYSTIMESTAMP benchmark. |
| Temporal DATEADD | 86,33 μs | N/A | - | - | - | DATEADD / DATE_ADD / TIMESTAMPADD cross-dialect benchmark. |
| Temporal NOW in ORDER BY | 184,11 μs | N/A | - | - | - | Sort/order benchmark involving current time expressions. |
| Temporal NOW in WHERE | 146,86 μs | N/A | - | - | - | Predicate evaluation with current time function. |
| **Transactions** |  |  |  |  |  |  |
| Nested savepoint flow | 2.021,12 μs | N/A | - | - | - | Benchmark for nested savepoint orchestration in realistic transactional flows. |
| Release savepoint | 1.366,64 μs | N/A | - | - | - | Benchmark for RELEASE SAVEPOINT handling. |
| Rollback to savepoint | 1.774,26 μs | N/A | - | - | - | Benchmark for rollback-to-savepoint and snapshot restoration. |
| Savepoint create | 1.247,71 μs | N/A | - | - | - | Benchmark for SAVEPOINT creation cost and transaction state tracking. |
| Transaction commit | 142,94 μs | N/A | - | - | - | Measures transaction commit overhead for a small write workload. |
| Transaction rollback | 139,72 μs | N/A | - | - | - | Measures transaction rollback overhead for a small write workload. |

Source files:
- ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.SqlAzure_DbSqlLikeMem_Benchmarks-report.html

## Oracle

| Feature | DbSqlLikeMem | Testcontainers | Diff | Percent | Result | Description |
|---|---:|---:|---:|---:|:---:|:---:|
| **AdvancedQuery** |  |  |  |  |  |  |
| Cross apply projection | 1.594,70 μs | 291.722,60 μs | 290.127,90 μs | 99,45% | :white_check_mark: | Complex query benchmark using CROSS APPLY or LATERAL semantics. |
| CTE simple | 764,47 μs | 187.357,31 μs | 186.592,84 μs | 99,59% | :white_check_mark: | Backlog benchmark for common table expressions. |
| Distinct projection | 156,01 μs | 175.778,62 μs | 175.622,61 μs | 99,91% | :white_check_mark: | Complex comparison benchmark for DISTINCT projection and deduplication. |
| Group by HAVING | 381,53 μs | 355.709,20 μs | 355.327,67 μs | 99,89% | :white_check_mark: | Complex comparison benchmark for grouped aggregates with HAVING. |
| Merge basic | N/A | N/A | - | - | - | Backlog benchmark for MERGE-based upsert flows. |
| Multi-join aggregate | 337,41 μs | 290.342,97 μs | 290.005,56 μs | 99,88% | :white_check_mark: | Complex comparison benchmark for multi-join aggregate workloads. |
| Outer apply projection | 1.577,92 μs | 313.022,48 μs | 311.444,56 μs | 99,5% | :white_check_mark: | Complex query benchmark using OUTER APPLY or LEFT LATERAL semantics. |
| Parse auto-dialect TOP/LIMIT/FETCH | 0,41 μs | N/A | - | - | - | Parser benchmark for automatic pagination dialect adaptation. |
| Parse complex join | 0,93 μs | N/A | - | - | - | Parser-focused benchmark for larger join trees and predicates. |
| Parse insert returning | 0,52 μs | N/A | - | - | - | Parser benchmark for INSERT ... RETURNING flows. |
| Parse on conflict do update | 0,64 μs | N/A | - | - | - | Parser benchmark for PostgreSQL/SQLite style UPSERT syntax handling. |
| Parse simple select | 0,21 μs | N/A | - | - | - | Parser-focused benchmark to isolate simple SELECT parsing cost. |
| Partition pruning select | 631,28 μs | N/A | - | - | - | Backlog benchmark for partition-pruned read paths. |
| Pivot count | N/A | N/A | - | - | - | Backlog benchmark for PIVOT/UNPIVOT style transformation. |
| Returning insert | 83,14 μs | 158.523,72 μs | 158.440,58 μs | 99,95% | :white_check_mark: | INSERT ... RETURNING / OUTPUT benchmark. |
| Returning update | 897,17 μs | 205.572,02 μs | 204.674,85 μs | 99,56% | :white_check_mark: | UPDATE ... RETURNING / OUTPUT benchmark. |
| Select correlated count | 502,21 μs | 318.111,95 μs | 317.609,74 μs | 99,84% | :white_check_mark: | Complex comparison benchmark for correlated subquery aggregation. |
| Select EXISTS predicate | 411,60 μs | 298.959,58 μs | 298.547,98 μs | 99,86% | :white_check_mark: | Complex comparison benchmark for EXISTS subqueries over users/orders datasets. |
| Select IN subquery | 397,67 μs | 311.670,05 μs | 311.272,38 μs | 99,87% | :white_check_mark: | Complex query benchmark using an IN sub-select predicate. |
| Select scalar subquery | 282,74 μs | 311.700,13 μs | 311.417,39 μs | 99,91% | :white_check_mark: | Complex query benchmark using a scalar sub-select. |
| UNION ALL projection | 297,30 μs | 191.344,54 μs | 191.047,24 μs | 99,84% | :white_check_mark: | Complex comparison benchmark for UNION ALL projections. |
| Window LAG | 227,79 μs | 194.357,42 μs | 194.129,63 μs | 99,88% | :white_check_mark: | Backlog benchmark for LAG/analytic window processing. |
| Window ROW_NUMBER | 206,96 μs | 192.433,10 μs | 192.226,14 μs | 99,89% | :white_check_mark: | Backlog benchmark for ROW_NUMBER window function. |
| **Batch** |  |  |  |  |  |  |
| Batch insert 10 | 183,31 μs | 178.112,28 μs | 177.928,97 μs | 99,9% | :white_check_mark: | Multi-statement / runner-oriented batch insert scenario. |
| Batch insert 100 | 1.497,30 μs | 224.008,87 μs | 222.511,56 μs | 99,33% | :white_check_mark: | Multi-statement / runner-oriented batch insert 100 scenario. |
| Batch mixed read/write | 1.020,93 μs | 210.743,01 μs | 209.722,08 μs | 99,52% | :white_check_mark: | Mixed DML and query batch flow closer to real application scripts. |
| Batch non-query | 250,22 μs | 204.407,69 μs | 204.157,47 μs | 99,88% | :white_check_mark: | Benchmark for pure non-query batch execution. |
| Batch reader multi-result | 142,95 μs | 223.482,68 μs | 223.339,73 μs | 99,94% | :white_check_mark: | ExecuteReader and multi-result batch flow. |
| Batch scalar | 960,00 μs | 248.915,98 μs | 247.955,98 μs | 99,61% | :white_check_mark: | Multi-statement scalar pipeline benchmark. |
| Batch transaction control | 65,03 μs | 193.232,30 μs | 193.167,27 μs | 99,97% | :white_check_mark: | Batch flow with BEGIN/COMMIT/ROLLBACK or equivalent transaction control. |
| Insert batch 10 | 386,73 μs | 230.697,41 μs | 230.310,68 μs | 99,83% | :white_check_mark: | New benchmark for smaller batch size to complement InsertBatch100. |
| Insert batch 100 | 3.012,43 μs | 733.907,57 μs | 730.895,13 μs | 99,59% | :white_check_mark: | Measures the insertion of one hundred rows in a sequential batch workload. |
| Insert batch 100 parallel | 5.535,24 μs | 9.107.818,50 μs | 9.102.283,26 μs | 99,94% | :white_check_mark: | Priority benchmark to measure concurrent batch insert throughput. |
| Parse multi-statement batch | 0,99 μs | N/A | - | - | - | Parser benchmark for multi-statement scripts and batch splitting. |
| Row count in batch | 99,80 μs | 206.014,54 μs | 205.914,74 μs | 99,95% | :white_check_mark: | Rowcount tracking across batch statements. |
| **Core** |  |  |  |  |  |  |
| Connection open | 4,20 μs | 53.401,67 μs | 53.397,47 μs | 99,99% | :white_check_mark: | Measures the overhead to create and open a fresh provider connection. |
| Delete by PK | 172,72 μs | 235.037,90 μs | 234.865,18 μs | 99,93% | :white_check_mark: | Measures deleting one row identified by primary key. |
| Insert single row | 81,28 μs | 180.915,30 μs | 180.834,02 μs | 99,96% | :white_check_mark: | Measures a single-row insert path end-to-end. |
| Row count after insert | 54,47 μs | 203.220,00 μs | 203.165,53 μs | 99,97% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-insert tracking. |
| Row count after select | 93,02 μs | 192.131,70 μs | 192.038,68 μs | 99,95% | :white_check_mark: | FOUND_ROWS()/rowcount-style post-select tracking. |
| Row count after update | 105,08 μs | 194.954,39 μs | 194.849,31 μs | 99,95% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-update tracking. |
| Select by PK | 675,71 μs | 201.139,90 μs | 200.464,19 μs | 99,66% | :white_check_mark: | Measures point lookup by primary key. |
| Select join | 1.088,10 μs | 285.853,90 μs | 284.765,80 μs | 99,62% | :white_check_mark: | Measures a representative joined read query across benchmark tables. |
| Sequence next value | 55,60 μs | 88.391,93 μs | 88.336,33 μs | 99,94% | :white_check_mark: | Measures obtaining the next value from a database sequence or equivalent. |
| Update by PK | 1.207,12 μs | 206.528,30 μs | 205.321,18 μs | 99,42% | :white_check_mark: | Measures updating one row identified by primary key. |
| Upsert | 1.148,15 μs | 213.528,06 μs | 212.379,91 μs | 99,46% | :white_check_mark: | Measures the provider-specific upsert path. |
| **Dialect** |  |  |  |  |  |  |
| Parse string aggregate within group | 0,49 μs | N/A | - | - | - | Parser benchmark for ordered-set aggregate syntax. |
| String aggregate | 218,16 μs | 192.252,29 μs | 192.034,13 μs | 99,89% | :white_check_mark: | Measures provider string aggregation with default ordering/shape. |
| String aggregate custom separator | 174,52 μs | 193.230,97 μs | 193.056,45 μs | 99,91% | :white_check_mark: | Aggregate concatenation with custom separator benchmark. |
| String aggregate distinct | 262,54 μs | 211.612,26 μs | 211.349,72 μs | 99,88% | :white_check_mark: | DISTINCT aggregate concatenation benchmark. |
| String aggregate large group | 1.547,13 μs | 467.309,03 μs | 465.761,90 μs | 99,67% | :white_check_mark: | Large-group concatenation benchmark to stress aggregation engine. |
| String aggregate ordered | 244,19 μs | 193.627,52 μs | 193.383,33 μs | 99,87% | :white_check_mark: | Ordered STRING_AGG / GROUP_CONCAT / LISTAGG benchmark. |
| **Json** |  |  |  |  |  |  |
| JSON insert cast | 36,10 μs | 57.280,81 μs | 57.244,71 μs | 99,94% | :white_check_mark: | JSON insert/extract flow including type coercion and cast overhead. |
| JSON path read | 31,46 μs | 57.508,62 μs | 57.477,16 μs | 99,95% | :white_check_mark: | Path-oriented JSON extraction with nested traversal. |
| JSON scalar read | 32,11 μs | 55.976,98 μs | 55.944,87 μs | 99,94% | :white_check_mark: | JSON_VALUE / JSON_EXTRACT / operator-based scalar access. |
| Parse JSON extract | 0,33 μs | N/A | - | - | - | Parser benchmark for JSON path extraction expressions. |
| **Setup** |  |  |  |  |  |  |
| Create schema | 32,27 μs | 146.941,89 μs | 146.909,62 μs | 99,98% | :white_check_mark: | Measures the cost to create the base benchmark schema and required objects. |
| **Temporal** |  |  |  |  |  |  |
| Date scalar | 27,80 μs | 56.818,36 μs | 56.790,56 μs | 99,95% | :white_check_mark: | Measures a representative scalar date/time expression. |
| Temporal current timestamp | 24,96 μs | 56.539,81 μs | 56.514,85 μs | 99,96% | :white_check_mark: | CURRENT_TIMESTAMP / NOW / GETDATE / SYSTIMESTAMP benchmark. |
| Temporal DATEADD | 27,98 μs | 60.952,43 μs | 60.924,45 μs | 99,95% | :white_check_mark: | DATEADD / DATE_ADD / TIMESTAMPADD cross-dialect benchmark. |
| Temporal NOW in ORDER BY | 156,61 μs | 200.618,78 μs | 200.462,16 μs | 99,92% | :white_check_mark: | Sort/order benchmark involving current time expressions. |
| Temporal NOW in WHERE | 90,73 μs | 191.198,87 μs | 191.108,13 μs | 99,95% | :white_check_mark: | Predicate evaluation with current time function. |
| **Transactions** |  |  |  |  |  |  |
| Nested savepoint flow | 127,50 μs | 208.292,07 μs | 208.164,57 μs | 99,94% | :white_check_mark: | Benchmark for nested savepoint orchestration in realistic transactional flows. |
| Release savepoint | 7,84 μs | 80.330,61 μs | 80.322,76 μs | 99,99% | :white_check_mark: | Benchmark for RELEASE SAVEPOINT handling. |
| Rollback to savepoint | 119,24 μs | 217.389,20 μs | 217.269,96 μs | 99,95% | :white_check_mark: | Benchmark for rollback-to-savepoint and snapshot restoration. |
| Savepoint create | 6,09 μs | 67.524,38 μs | 67.518,29 μs | 99,99% | :white_check_mark: | Benchmark for SAVEPOINT creation cost and transaction state tracking. |
| Transaction commit | 82,17 μs | 192.364,64 μs | 192.282,47 μs | 99,96% | :white_check_mark: | Measures transaction commit overhead for a small write workload. |
| Transaction rollback | 88,08 μs | 247.615,27 μs | 247.527,18 μs | 99,96% | :white_check_mark: | Measures transaction rollback overhead for a small write workload. |

Source files:
- ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Oracle_DbSqlLikeMem_Benchmarks-report.html
- ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Oracle_Testcontainers_Benchmarks-report.html

## PostgreSQL / Npgsql

| Feature | DbSqlLikeMem | Testcontainers | Diff | Percent | Result | Description |
|---|---:|---:|---:|---:|:---:|:---:|
| **AdvancedQuery** |  |  |  |  |  |  |
| Cross apply projection | 197,49 μs | 61.688,96 μs | 61.491,47 μs | 99,68% | :white_check_mark: | Complex query benchmark using CROSS APPLY or LATERAL semantics. |
| CTE simple | 63,98 μs | 27.519,65 μs | 27.455,67 μs | 99,77% | :white_check_mark: | Backlog benchmark for common table expressions. |
| Distinct projection | 86,58 μs | 42.481,07 μs | 42.394,49 μs | 99,8% | :white_check_mark: | Complex comparison benchmark for DISTINCT projection and deduplication. |
| Group by HAVING | 192,60 μs | 63.400,38 μs | 63.207,78 μs | 99,7% | :white_check_mark: | Complex comparison benchmark for grouped aggregates with HAVING. |
| Merge basic | 65,60 μs | 33.898,81 μs | 33.833,21 μs | 99,81% | :white_check_mark: | Backlog benchmark for MERGE-based upsert flows. |
| Multi-join aggregate | 173,59 μs | 60.915,39 μs | 60.741,80 μs | 99,72% | :white_check_mark: | Complex comparison benchmark for multi-join aggregate workloads. |
| Outer apply projection | 204,63 μs | 66.664,12 μs | 66.459,49 μs | 99,69% | :white_check_mark: | Complex query benchmark using OUTER APPLY or LEFT LATERAL semantics. |
| Parse auto-dialect TOP/LIMIT/FETCH | 0,21 μs | N/A | - | - | - | Parser benchmark for automatic pagination dialect adaptation. |
| Parse complex join | 0,44 μs | N/A | - | - | - | Parser-focused benchmark for larger join trees and predicates. |
| Parse insert returning | 0,24 μs | N/A | - | - | - | Parser benchmark for INSERT ... RETURNING flows. |
| Parse on conflict do update | 0,37 μs | N/A | - | - | - | Parser benchmark for PostgreSQL/SQLite style UPSERT syntax handling. |
| Parse simple select | 0,12 μs | N/A | - | - | - | Parser-focused benchmark to isolate simple SELECT parsing cost. |
| Partition pruning select | 338,59 μs | N/A | - | - | - | Backlog benchmark for partition-pruned read paths. |
| Pivot count | N/A | N/A | - | - | - | Backlog benchmark for PIVOT/UNPIVOT style transformation. |
| Returning insert | 42,74 μs | 31.761,23 μs | 31.718,48 μs | 99,87% | :white_check_mark: | INSERT ... RETURNING / OUTPUT benchmark. |
| Returning update | 88,95 μs | 35.457,11 μs | 35.368,16 μs | 99,75% | :white_check_mark: | UPDATE ... RETURNING / OUTPUT benchmark. |
| Select correlated count | 210,66 μs | 60.343,19 μs | 60.132,53 μs | 99,65% | :white_check_mark: | Complex comparison benchmark for correlated subquery aggregation. |
| Select EXISTS predicate | 195,08 μs | 63.709,42 μs | 63.514,34 μs | 99,69% | :white_check_mark: | Complex comparison benchmark for EXISTS subqueries over users/orders datasets. |
| Select IN subquery | 192,45 μs | 65.086,03 μs | 64.893,58 μs | 99,7% | :white_check_mark: | Complex query benchmark using an IN sub-select predicate. |
| Select scalar subquery | 166,95 μs | 54.539,13 μs | 54.372,19 μs | 99,69% | :white_check_mark: | Complex query benchmark using a scalar sub-select. |
| UNION ALL projection | 198,46 μs | 35.868,03 μs | 35.669,57 μs | 99,45% | :white_check_mark: | Complex comparison benchmark for UNION ALL projections. |
| Window LAG | 105,44 μs | 37.900,04 μs | 37.794,61 μs | 99,72% | :white_check_mark: | Backlog benchmark for LAG/analytic window processing. |
| Window ROW_NUMBER | 109,07 μs | 34.556,35 μs | 34.447,28 μs | 99,68% | :white_check_mark: | Backlog benchmark for ROW_NUMBER window function. |
| **Batch** |  |  |  |  |  |  |
| Batch insert 10 | 99,74 μs | 28.947,34 μs | 28.847,59 μs | 99,66% | :white_check_mark: | Multi-statement / runner-oriented batch insert scenario. |
| Batch insert 100 | 765,41 μs | 29.990,18 μs | 29.224,77 μs | 97,45% | :white_check_mark: | Multi-statement / runner-oriented batch insert 100 scenario. |
| Batch mixed read/write | 96,73 μs | 29.560,37 μs | 29.463,65 μs | 99,67% | :white_check_mark: | Mixed DML and query batch flow closer to real application scripts. |
| Batch non-query | 154,81 μs | 29.398,91 μs | 29.244,10 μs | 99,47% | :white_check_mark: | Benchmark for pure non-query batch execution. |
| Batch reader multi-result | 93,68 μs | 30.642,43 μs | 30.548,75 μs | 99,69% | :white_check_mark: | ExecuteReader and multi-result batch flow. |
| Batch scalar | 99,66 μs | 29.088,32 μs | 28.988,66 μs | 99,66% | :white_check_mark: | Multi-statement scalar pipeline benchmark. |
| Batch transaction control | 39,15 μs | 27.020,20 μs | 26.981,04 μs | 99,86% | :white_check_mark: | Batch flow with BEGIN/COMMIT/ROLLBACK or equivalent transaction control. |
| Insert batch 10 | 159,60 μs | 66.636,55 μs | 66.476,95 μs | 99,76% | :white_check_mark: | New benchmark for smaller batch size to complement InsertBatch100. |
| Insert batch 100 | 1.818,71 μs | 384.338,97 μs | 382.520,26 μs | 99,53% | :white_check_mark: | Measures the insertion of one hundred rows in a sequential batch workload. |
| Insert batch 100 parallel | 2.729,09 μs | 245.401,97 μs | 242.672,88 μs | 98,89% | :white_check_mark: | Priority benchmark to measure concurrent batch insert throughput. |
| Parse multi-statement batch | 0,44 μs | N/A | - | - | - | Parser benchmark for multi-statement scripts and batch splitting. |
| Row count in batch | 58,61 μs | 30.125,42 μs | 30.066,81 μs | 99,81% | :white_check_mark: | Rowcount tracking across batch statements. |
| **Core** |  |  |  |  |  |  |
| Connection open | 3,01 μs | 11.198,78 μs | 11.195,77 μs | 99,97% | :white_check_mark: | Measures the overhead to create and open a fresh provider connection. |
| Delete by PK | 143,71 μs | 38.324,13 μs | 38.180,42 μs | 99,63% | :white_check_mark: | Measures deleting one row identified by primary key. |
| Insert single row | 72,59 μs | 30.211,47 μs | 30.138,88 μs | 99,76% | :white_check_mark: | Measures a single-row insert path end-to-end. |
| Row count after insert | 34,94 μs | 25.857,64 μs | 25.822,70 μs | 99,86% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-insert tracking. |
| Row count after select | 91,56 μs | 32.021,69 μs | 31.930,13 μs | 99,71% | :white_check_mark: | FOUND_ROWS()/rowcount-style post-select tracking. |
| Row count after update | 92,23 μs | 32.322,04 μs | 32.229,81 μs | 99,71% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-update tracking. |
| Select by PK | 66,14 μs | 25.961,77 μs | 25.895,63 μs | 99,75% | :white_check_mark: | Measures point lookup by primary key. |
| Select join | 174,99 μs | 42.293,91 μs | 42.118,92 μs | 99,59% | :white_check_mark: | Measures a representative joined read query across benchmark tables. |
| Sequence next value | 27,43 μs | 26.480,28 μs | 26.452,85 μs | 99,9% | :white_check_mark: | Measures obtaining the next value from a database sequence or equivalent. |
| Update by PK | 121,20 μs | 39.333,01 μs | 39.211,81 μs | 99,69% | :white_check_mark: | Measures updating one row identified by primary key. |
| Upsert | 65,36 μs | 30.595,63 μs | 30.530,27 μs | 99,79% | :white_check_mark: | Measures the provider-specific upsert path. |
| **Dialect** |  |  |  |  |  |  |
| Parse string aggregate within group | 0,42 μs | N/A | - | - | - | Parser benchmark for ordered-set aggregate syntax. |
| String aggregate | 91,41 μs | 41.284,62 μs | 41.193,21 μs | 99,78% | :white_check_mark: | Measures provider string aggregation with default ordering/shape. |
| String aggregate custom separator | 76,12 μs | 36.773,46 μs | 36.697,34 μs | 99,79% | :white_check_mark: | Aggregate concatenation with custom separator benchmark. |
| String aggregate distinct | 112,88 μs | 37.985,31 μs | 37.872,43 μs | 99,7% | :white_check_mark: | DISTINCT aggregate concatenation benchmark. |
| String aggregate large group | 736,90 μs | 248.281,70 μs | 247.544,80 μs | 99,7% | :white_check_mark: | Large-group concatenation benchmark to stress aggregation engine. |
| String aggregate ordered | 103,14 μs | 42.486,93 μs | 42.383,78 μs | 99,76% | :white_check_mark: | Ordered STRING_AGG / GROUP_CONCAT / LISTAGG benchmark. |
| **Json** |  |  |  |  |  |  |
| JSON insert cast | 22,28 μs | 18.916,64 μs | 18.894,35 μs | 99,88% | :white_check_mark: | JSON insert/extract flow including type coercion and cast overhead. |
| JSON path read | 31,49 μs | 14.769,54 μs | 14.738,05 μs | 99,79% | :white_check_mark: | Path-oriented JSON extraction with nested traversal. |
| JSON scalar read | 20,87 μs | 16.461,25 μs | 16.440,38 μs | 99,87% | :white_check_mark: | JSON_VALUE / JSON_EXTRACT / operator-based scalar access. |
| Parse JSON extract | 0,20 μs | N/A | - | - | - | Parser benchmark for JSON path extraction expressions. |
| **Setup** |  |  |  |  |  |  |
| Create schema | 24,69 μs | 28.627,42 μs | 28.602,73 μs | 99,91% | :white_check_mark: | Measures the cost to create the base benchmark schema and required objects. |
| **Temporal** |  |  |  |  |  |  |
| Date scalar | 18,29 μs | 18.811,65 μs | 18.793,36 μs | 99,9% | :white_check_mark: | Measures a representative scalar date/time expression. |
| Temporal current timestamp | 13,62 μs | 19.469,58 μs | 19.455,96 μs | 99,93% | :white_check_mark: | CURRENT_TIMESTAMP / NOW / GETDATE / SYSTIMESTAMP benchmark. |
| Temporal DATEADD | 664,70 μs | 20.046,66 μs | 19.381,96 μs | 96,68% | :white_check_mark: | DATEADD / DATE_ADD / TIMESTAMPADD cross-dialect benchmark. |
| Temporal NOW in ORDER BY | 57,45 μs | 41.938,35 μs | 41.880,90 μs | 99,86% | :white_check_mark: | Sort/order benchmark involving current time expressions. |
| Temporal NOW in WHERE | 49,52 μs | 33.501,21 μs | 33.451,69 μs | 99,85% | :white_check_mark: | Predicate evaluation with current time function. |
| **Transactions** |  |  |  |  |  |  |
| Nested savepoint flow | 77,46 μs | 42.244,83 μs | 42.167,36 μs | 99,82% | :white_check_mark: | Benchmark for nested savepoint orchestration in realistic transactional flows. |
| Release savepoint | 3,74 μs | 19.926,24 μs | 19.922,50 μs | 99,98% | :white_check_mark: | Benchmark for RELEASE SAVEPOINT handling. |
| Rollback to savepoint | 59,63 μs | 52.044,66 μs | 51.985,03 μs | 99,89% | :white_check_mark: | Benchmark for rollback-to-savepoint and snapshot restoration. |
| Savepoint create | 3,09 μs | 19.205,26 μs | 19.202,16 μs | 99,98% | :white_check_mark: | Benchmark for SAVEPOINT creation cost and transaction state tracking. |
| Transaction commit | 44,48 μs | 38.893,18 μs | 38.848,70 μs | 99,89% | :white_check_mark: | Measures transaction commit overhead for a small write workload. |
| Transaction rollback | 41,34 μs | 36.250,59 μs | 36.209,25 μs | 99,89% | :white_check_mark: | Measures transaction rollback overhead for a small write workload. |

Source files:
- ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Npgsql_DbSqlLikeMem_Benchmarks-report.html
- ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Npgsql_Testcontainers_Benchmarks-report.html

## SQLite

| Feature | DbSqlLikeMem | Native | Diff | Percent | Result | Description |
|---|---:|---:|---:|---:|:---:|:---:|
| **AdvancedQuery** |  |  |  |  |  |  |
| Cross apply projection | N/A | N/A | - | - | - | Complex query benchmark using CROSS APPLY or LATERAL semantics. |
| CTE simple | 183,40 μs | 64,12 μs | -119,28 μs | -186,03% | :x: | Backlog benchmark for common table expressions. |
| Distinct projection | 190,27 μs | 82,63 μs | -107,64 μs | -130,27% | :x: | Complex comparison benchmark for DISTINCT projection and deduplication. |
| Group by HAVING | 380,78 μs | 145,78 μs | -235,00 μs | -161,2% | :x: | Complex comparison benchmark for grouped aggregates with HAVING. |
| Merge basic | N/A | N/A | - | - | - | Backlog benchmark for MERGE-based upsert flows. |
| Multi-join aggregate | 405,80 μs | 147,89 μs | -257,91 μs | -174,39% | :x: | Complex comparison benchmark for multi-join aggregate workloads. |
| Outer apply projection | N/A | N/A | - | - | - | Complex query benchmark using OUTER APPLY or LEFT LATERAL semantics. |
| Parse auto-dialect TOP/LIMIT/FETCH | 0,47 μs | N/A | - | - | - | Parser benchmark for automatic pagination dialect adaptation. |
| Parse complex join | 0,80 μs | N/A | - | - | - | Parser-focused benchmark for larger join trees and predicates. |
| Parse insert returning | 0,45 μs | N/A | - | - | - | Parser benchmark for INSERT ... RETURNING flows. |
| Parse on conflict do update | 0,67 μs | N/A | - | - | - | Parser benchmark for PostgreSQL/SQLite style UPSERT syntax handling. |
| Parse simple select | 0,26 μs | N/A | - | - | - | Parser-focused benchmark to isolate simple SELECT parsing cost. |
| Partition pruning select | 653,21 μs | N/A | - | - | - | Backlog benchmark for partition-pruned read paths. |
| Pivot count | N/A | N/A | - | - | - | Backlog benchmark for PIVOT/UNPIVOT style transformation. |
| Returning insert | 128,43 μs | 66,78 μs | -61,64 μs | -92,3% | :x: | INSERT ... RETURNING / OUTPUT benchmark. |
| Returning update | 190,42 μs | 68,17 μs | -122,25 μs | -179,33% | :x: | UPDATE ... RETURNING / OUTPUT benchmark. |
| Select correlated count | 507,17 μs | 142,26 μs | -364,91 μs | -256,52% | :x: | Complex comparison benchmark for correlated subquery aggregation. |
| Select EXISTS predicate | 519,99 μs | 136,05 μs | -383,94 μs | -282,21% | :x: | Complex comparison benchmark for EXISTS subqueries over users/orders datasets. |
| Select IN subquery | 498,02 μs | 143,11 μs | -354,91 μs | -248% | :x: | Complex query benchmark using an IN sub-select predicate. |
| Select scalar subquery | 506,91 μs | 159,23 μs | -347,68 μs | -218,35% | :x: | Complex query benchmark using a scalar sub-select. |
| UNION ALL projection | 409,88 μs | 88,34 μs | -321,54 μs | -364% | :x: | Complex comparison benchmark for UNION ALL projections. |
| Window LAG | 230,73 μs | 83,23 μs | -147,50 μs | -177,21% | :x: | Backlog benchmark for LAG/analytic window processing. |
| Window ROW_NUMBER | 183,07 μs | 97,77 μs | -85,30 μs | -87,25% | :x: | Backlog benchmark for ROW_NUMBER window function. |
| **Batch** |  |  |  |  |  |  |
| Batch insert 10 | 245,80 μs | 79,36 μs | -166,44 μs | -209,71% | :x: | Multi-statement / runner-oriented batch insert scenario. |
| Batch insert 100 | 1.397,56 μs | 200,76 μs | -1.196,80 μs | -596,14% | :x: | Multi-statement / runner-oriented batch insert 100 scenario. |
| Batch mixed read/write | 277,17 μs | 82,96 μs | -194,21 μs | -234,09% | :x: | Mixed DML and query batch flow closer to real application scripts. |
| Batch non-query | 314,13 μs | 81,46 μs | -232,67 μs | -285,62% | :x: | Benchmark for pure non-query batch execution. |
| Batch reader multi-result | 185,44 μs | 75,52 μs | -109,91 μs | -145,54% | :x: | ExecuteReader and multi-result batch flow. |
| Batch scalar | 198,06 μs | 89,30 μs | -108,76 μs | -121,79% | :x: | Multi-statement scalar pipeline benchmark. |
| Batch transaction control | 98,01 μs | 71,85 μs | -26,15 μs | -36,4% | :x: | Batch flow with BEGIN/COMMIT/ROLLBACK or equivalent transaction control. |
| Insert batch 10 | 334,47 μs | 108,91 μs | -225,56 μs | -207,11% | :x: | New benchmark for smaller batch size to complement InsertBatch100. |
| Insert batch 100 | 2.711,34 μs | 561,00 μs | -2.150,33 μs | -383,3% | :x: | Measures the insertion of one hundred rows in a sequential batch workload. |
| Insert batch 100 parallel | 5.482,46 μs | 16.191,03 μs | 10.708,56 μs | 66,14% | :white_check_mark: | Priority benchmark to measure concurrent batch insert throughput. |
| Parse multi-statement batch | 0,93 μs | N/A | - | - | - | Parser benchmark for multi-statement scripts and batch splitting. |
| Row count in batch | 140,26 μs | 79,19 μs | -61,07 μs | -77,12% | :x: | Rowcount tracking across batch statements. |
| **Core** |  |  |  |  |  |  |
| Connection open | 4,69 μs | 17,65 μs | 12,96 μs | 73,43% | :white_check_mark: | Measures the overhead to create and open a fresh provider connection. |
| Delete by PK | 199,48 μs | 74,81 μs | -124,67 μs | -166,64% | :x: | Measures deleting one row identified by primary key. |
| Insert single row | 122,08 μs | 69,13 μs | -52,95 μs | -76,6% | :x: | Measures a single-row insert path end-to-end. |
| Row count after insert | 80,65 μs | 62,41 μs | -18,24 μs | -29,22% | :x: | ROWCOUNT/ROW_COUNT/CHANGES style post-insert tracking. |
| Row count after select | 139,29 μs | 66,50 μs | -72,80 μs | -109,48% | :x: | FOUND_ROWS()/rowcount-style post-select tracking. |
| Row count after update | 140,73 μs | 65,21 μs | -75,51 μs | -115,8% | :x: | ROWCOUNT/ROW_COUNT/CHANGES style post-update tracking. |
| Select by PK | 125,51 μs | 63,02 μs | -62,49 μs | -99,16% | :x: | Measures point lookup by primary key. |
| Select join | 324,36 μs | 134,12 μs | -190,24 μs | -141,85% | :x: | Measures a representative joined read query across benchmark tables. |
| Sequence next value | N/A | N/A | - | - | - | Measures obtaining the next value from a database sequence or equivalent. |
| Update by PK | 172,02 μs | 76,15 μs | -95,87 μs | -125,89% | :x: | Measures updating one row identified by primary key. |
| Upsert | 160,21 μs | 72,68 μs | -87,53 μs | -120,43% | :x: | Measures the provider-specific upsert path. |
| **Dialect** |  |  |  |  |  |  |
| Parse string aggregate within group | 0,54 μs | N/A | - | - | - | Parser benchmark for ordered-set aggregate syntax. |
| String aggregate | 203,43 μs | 81,14 μs | -122,30 μs | -150,73% | :x: | Measures provider string aggregation with default ordering/shape. |
| String aggregate custom separator | 199,32 μs | 81,71 μs | -117,61 μs | -143,94% | :x: | Aggregate concatenation with custom separator benchmark. |
| String aggregate distinct | 252,71 μs | 86,58 μs | -166,13 μs | -191,89% | :x: | DISTINCT aggregate concatenation benchmark. |
| String aggregate large group | 1.576,54 μs | 344,05 μs | -1.232,49 μs | -358,24% | :x: | Large-group concatenation benchmark to stress aggregation engine. |
| String aggregate ordered | 226,04 μs | 85,59 μs | -140,45 μs | -164,1% | :x: | Ordered STRING_AGG / GROUP_CONCAT / LISTAGG benchmark. |
| **Json** |  |  |  |  |  |  |
| JSON insert cast | 44,57 μs | 21,80 μs | -22,76 μs | -104,4% | :x: | JSON insert/extract flow including type coercion and cast overhead. |
| JSON path read | 38,41 μs | 21,58 μs | -16,83 μs | -77,96% | :x: | Path-oriented JSON extraction with nested traversal. |
| JSON scalar read | 35,65 μs | 21,61 μs | -14,05 μs | -65,01% | :x: | JSON_VALUE / JSON_EXTRACT / operator-based scalar access. |
| Parse JSON extract | 0,35 μs | N/A | - | - | - | Parser benchmark for JSON path extraction expressions. |
| **Setup** |  |  |  |  |  |  |
| Create schema | 99,31 μs | 99,51 μs | 0,21 μs | 0,21% | :white_check_mark: | Measures the cost to create the base benchmark schema and required objects. |
| **Temporal** |  |  |  |  |  |  |
| Date scalar | 26,69 μs | 19,45 μs | -7,24 μs | -37,22% | :x: | Measures a representative scalar date/time expression. |
| Temporal current timestamp | 26,13 μs | 21,32 μs | -4,82 μs | -22,61% | :x: | CURRENT_TIMESTAMP / NOW / GETDATE / SYSTIMESTAMP benchmark. |
| Temporal DATEADD | 32,34 μs | 24,51 μs | -7,84 μs | -31,97% | :x: | DATEADD / DATE_ADD / TIMESTAMPADD cross-dialect benchmark. |
| Temporal NOW in ORDER BY | 178,62 μs | 76,55 μs | -102,06 μs | -133,32% | :x: | Sort/order benchmark involving current time expressions. |
| Temporal NOW in WHERE | 139,34 μs | 65,81 μs | -73,53 μs | -111,73% | :x: | Predicate evaluation with current time function. |
| **Transactions** |  |  |  |  |  |  |
| Nested savepoint flow | 196,65 μs | 90,87 μs | -105,78 μs | -116,42% | :x: | Benchmark for nested savepoint orchestration in realistic transactional flows. |
| Release savepoint | 7,38 μs | 27,83 μs | 20,45 μs | 73,48% | :white_check_mark: | Benchmark for RELEASE SAVEPOINT handling. |
| Rollback to savepoint | 150,06 μs | 74,44 μs | -75,62 μs | -101,59% | :x: | Benchmark for rollback-to-savepoint and snapshot restoration. |
| Savepoint create | 6,14 μs | 27,05 μs | 20,91 μs | 77,29% | :white_check_mark: | Benchmark for SAVEPOINT creation cost and transaction state tracking. |
| Transaction commit | 119,02 μs | 86,62 μs | -32,39 μs | -37,4% | :x: | Measures transaction commit overhead for a small write workload. |
| Transaction rollback | 115,17 μs | 73,20 μs | -41,97 μs | -57,34% | :x: | Measures transaction rollback overhead for a small write workload. |

Source files:
- ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Sqlite_DbSqlLikeMem_Benchmarks-report.html
- ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Sqlite_Native_Benchmarks-report.html

## DB2

| Feature | DbSqlLikeMem | Testcontainers | Diff | Percent | Result | Description |
|---|---:|---:|---:|---:|:---:|:---:|
| **AdvancedQuery** |  |  |  |  |  |  |
| Cross apply projection | 209,43 μs | 1.385.752,07 μs | 1.385.542,64 μs | 99,98% | :white_check_mark: | Complex query benchmark using CROSS APPLY or LATERAL semantics. |
| CTE simple | 130,51 μs | 745.096,13 μs | 744.965,63 μs | 99,98% | :white_check_mark: | Backlog benchmark for common table expressions. |
| Distinct projection | 102,40 μs | 749.895,87 μs | 749.793,47 μs | 99,99% | :white_check_mark: | Complex comparison benchmark for DISTINCT projection and deduplication. |
| Group by HAVING | 180,27 μs | 1.362.502,00 μs | 1.362.321,73 μs | 99,99% | :white_check_mark: | Complex comparison benchmark for grouped aggregates with HAVING. |
| Merge basic | 824,79 μs | 570.110,43 μs | 569.285,65 μs | 99,86% | :white_check_mark: | Backlog benchmark for MERGE-based upsert flows. |
| Multi-join aggregate | 189,93 μs | 1.113.261,97 μs | 1.113.072,04 μs | 99,98% | :white_check_mark: | Complex comparison benchmark for multi-join aggregate workloads. |
| Outer apply projection | 214,35 μs | 1.471.042,50 μs | 1.470.828,15 μs | 99,99% | :white_check_mark: | Complex query benchmark using OUTER APPLY or LEFT LATERAL semantics. |
| Parse auto-dialect TOP/LIMIT/FETCH | 0,23 μs | N/A | - | - | - | Parser benchmark for automatic pagination dialect adaptation. |
| Parse complex join | 0,47 μs | N/A | - | - | - | Parser-focused benchmark for larger join trees and predicates. |
| Parse insert returning | 0,27 μs | N/A | - | - | - | Parser benchmark for INSERT ... RETURNING flows. |
| Parse on conflict do update | 0,43 μs | N/A | - | - | - | Parser benchmark for PostgreSQL/SQLite style UPSERT syntax handling. |
| Parse simple select | 0,13 μs | N/A | - | - | - | Parser-focused benchmark to isolate simple SELECT parsing cost. |
| Partition pruning select | 345,23 μs | N/A | - | - | - | Backlog benchmark for partition-pruned read paths. |
| Pivot count | N/A | N/A | - | - | - | Backlog benchmark for PIVOT/UNPIVOT style transformation. |
| Returning insert | 44,14 μs | 603.720,57 μs | 603.676,43 μs | 99,99% | :white_check_mark: | INSERT ... RETURNING / OUTPUT benchmark. |
| Returning update | 81,46 μs | 574.240,73 μs | 574.159,27 μs | 99,99% | :white_check_mark: | UPDATE ... RETURNING / OUTPUT benchmark. |
| Select correlated count | 237,22 μs | 1.125.424,50 μs | 1.125.187,28 μs | 99,98% | :white_check_mark: | Complex comparison benchmark for correlated subquery aggregation. |
| Select EXISTS predicate | 222,64 μs | 1.114.739,77 μs | 1.114.517,13 μs | 99,98% | :white_check_mark: | Complex comparison benchmark for EXISTS subqueries over users/orders datasets. |
| Select IN subquery | 195,79 μs | 1.610.440,43 μs | 1.610.244,64 μs | 99,99% | :white_check_mark: | Complex query benchmark using an IN sub-select predicate. |
| Select scalar subquery | 176,57 μs | 1.291.875,00 μs | 1.291.698,43 μs | 99,99% | :white_check_mark: | Complex query benchmark using a scalar sub-select. |
| UNION ALL projection | 176,23 μs | 834.287,47 μs | 834.111,24 μs | 99,98% | :white_check_mark: | Complex comparison benchmark for UNION ALL projections. |
| Window LAG | 119,08 μs | 614.156,60 μs | 614.037,52 μs | 99,98% | :white_check_mark: | Backlog benchmark for LAG/analytic window processing. |
| Window ROW_NUMBER | 111,32 μs | 704.686,00 μs | 704.574,68 μs | 99,98% | :white_check_mark: | Backlog benchmark for ROW_NUMBER window function. |
| **Batch** |  |  |  |  |  |  |
| Batch insert 10 | 115,16 μs | 564.555,93 μs | 564.440,77 μs | 99,98% | :white_check_mark: | Multi-statement / runner-oriented batch insert scenario. |
| Batch insert 100 | 936,44 μs | 668.250,87 μs | 667.314,43 μs | 99,86% | :white_check_mark: | Multi-statement / runner-oriented batch insert 100 scenario. |
| Batch mixed read/write | 99,27 μs | 698.278,43 μs | 698.179,16 μs | 99,99% | :white_check_mark: | Mixed DML and query batch flow closer to real application scripts. |
| Batch non-query | 139,44 μs | 666.370,10 μs | 666.230,66 μs | 99,98% | :white_check_mark: | Benchmark for pure non-query batch execution. |
| Batch reader multi-result | 80,44 μs | 732.807,23 μs | 732.726,79 μs | 99,99% | :white_check_mark: | ExecuteReader and multi-result batch flow. |
| Batch scalar | 92,03 μs | 516.113,17 μs | 516.021,13 μs | 99,98% | :white_check_mark: | Multi-statement scalar pipeline benchmark. |
| Batch transaction control | 39,45 μs | 621.858,73 μs | 621.819,29 μs | 99,99% | :white_check_mark: | Batch flow with BEGIN/COMMIT/ROLLBACK or equivalent transaction control. |
| Insert batch 10 | 171,37 μs | 576.930,60 μs | 576.759,23 μs | 99,97% | :white_check_mark: | New benchmark for smaller batch size to complement InsertBatch100. |
| Insert batch 100 | 1.417,82 μs | 1.306.649,57 μs | 1.305.231,74 μs | 99,89% | :white_check_mark: | Measures the insertion of one hundred rows in a sequential batch workload. |
| Insert batch 100 parallel | 2.553,00 μs | 1.192.582,60 μs | 1.190.029,60 μs | 99,79% | :white_check_mark: | Priority benchmark to measure concurrent batch insert throughput. |
| Parse multi-statement batch | 0,51 μs | N/A | - | - | - | Parser benchmark for multi-statement scripts and batch splitting. |
| Row count in batch | 58,73 μs | 634.634,03 μs | 634.575,31 μs | 99,99% | :white_check_mark: | Rowcount tracking across batch statements. |
| **Core** |  |  |  |  |  |  |
| Connection open | 2,43 μs | 9.140,45 μs | 9.138,02 μs | 99,97% | :white_check_mark: | Measures the overhead to create and open a fresh provider connection. |
| Delete by PK | 92,21 μs | 806.349,40 μs | 806.257,19 μs | 99,99% | :white_check_mark: | Measures deleting one row identified by primary key. |
| Insert single row | 44,38 μs | 624.951,70 μs | 624.907,32 μs | 99,99% | :white_check_mark: | Measures a single-row insert path end-to-end. |
| Row count after insert | 24,85 μs | 439.152,90 μs | 439.128,05 μs | 99,99% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-insert tracking. |
| Row count after select | 57,31 μs | 491.367,10 μs | 491.309,79 μs | 99,99% | :white_check_mark: | FOUND_ROWS()/rowcount-style post-select tracking. |
| Row count after update | 59,73 μs | 486.960,33 μs | 486.900,60 μs | 99,99% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-update tracking. |
| Select by PK | 47,18 μs | 843.250,97 μs | 843.203,78 μs | 99,99% | :white_check_mark: | Measures point lookup by primary key. |
| Select join | 131,11 μs | 1.418.763,97 μs | 1.418.632,86 μs | 99,99% | :white_check_mark: | Measures a representative joined read query across benchmark tables. |
| Sequence next value | 9,11 μs | 46.015,59 μs | 46.006,48 μs | 99,98% | :white_check_mark: | Measures obtaining the next value from a database sequence or equivalent. |
| Update by PK | 83,56 μs | 457.575,57 μs | 457.492,01 μs | 99,98% | :white_check_mark: | Measures updating one row identified by primary key. |
| Upsert | 787,69 μs | 453.007,07 μs | 452.219,38 μs | 99,83% | :white_check_mark: | Measures the provider-specific upsert path. |
| **Dialect** |  |  |  |  |  |  |
| Parse string aggregate within group | 0,29 μs | N/A | - | - | - | Parser benchmark for ordered-set aggregate syntax. |
| String aggregate | 125,91 μs | 490.867,40 μs | 490.741,49 μs | 99,97% | :white_check_mark: | Measures provider string aggregation with default ordering/shape. |
| String aggregate custom separator | 106,36 μs | 407.539,27 μs | 407.432,91 μs | 99,97% | :white_check_mark: | Aggregate concatenation with custom separator benchmark. |
| String aggregate distinct | 143,26 μs | 388.259,80 μs | 388.116,54 μs | 99,96% | :white_check_mark: | DISTINCT aggregate concatenation benchmark. |
| String aggregate large group | 863,19 μs | 614.017,40 μs | 613.154,21 μs | 99,86% | :white_check_mark: | Large-group concatenation benchmark to stress aggregation engine. |
| String aggregate ordered | 129,10 μs | 487.625,83 μs | 487.496,74 μs | 99,97% | :white_check_mark: | Ordered STRING_AGG / GROUP_CONCAT / LISTAGG benchmark. |
| **Json** |  |  |  |  |  |  |
| JSON insert cast | 384,61 μs | 9.969,66 μs | 9.585,05 μs | 96,14% | :white_check_mark: | JSON insert/extract flow including type coercion and cast overhead. |
| JSON path read | 380,50 μs | 12.680,34 μs | 12.299,84 μs | 97% | :white_check_mark: | Path-oriented JSON extraction with nested traversal. |
| JSON scalar read | 383,50 μs | 10.792,45 μs | 10.408,95 μs | 96,45% | :white_check_mark: | JSON_VALUE / JSON_EXTRACT / operator-based scalar access. |
| Parse JSON extract | 0,20 μs | N/A | - | - | - | Parser benchmark for JSON path extraction expressions. |
| **Setup** |  |  |  |  |  |  |
| Create schema | 17,49 μs | 1.255.323,17 μs | 1.255.305,67 μs | 100% | :white_check_mark: | Measures the cost to create the base benchmark schema and required objects. |
| **Temporal** |  |  |  |  |  |  |
| Date scalar | 422,27 μs | 12.983,45 μs | 12.561,18 μs | 96,75% | :white_check_mark: | Measures a representative scalar date/time expression. |
| Temporal current timestamp | 387,27 μs | 9.244,65 μs | 8.857,39 μs | 95,81% | :white_check_mark: | CURRENT_TIMESTAMP / NOW / GETDATE / SYSTIMESTAMP benchmark. |
| Temporal DATEADD | 395,51 μs | 10.004,24 μs | 9.608,74 μs | 96,05% | :white_check_mark: | DATEADD / DATE_ADD / TIMESTAMPADD cross-dialect benchmark. |
| Temporal NOW in ORDER BY | 76,95 μs | 370.381,03 μs | 370.304,08 μs | 99,98% | :white_check_mark: | Sort/order benchmark involving current time expressions. |
| Temporal NOW in WHERE | 51,68 μs | 350.269,53 μs | 350.217,85 μs | 99,99% | :white_check_mark: | Predicate evaluation with current time function. |
| **Transactions** |  |  |  |  |  |  |
| Nested savepoint flow | 1.230,20 μs | 370.058,27 μs | 368.828,07 μs | 99,67% | :white_check_mark: | Benchmark for nested savepoint orchestration in realistic transactional flows. |
| Release savepoint | 1.118,65 μs | 10.196,07 μs | 9.077,42 μs | 89,03% | :white_check_mark: | Benchmark for RELEASE SAVEPOINT handling. |
| Rollback to savepoint | 3.839,88 μs | 348.644,60 μs | 344.804,72 μs | 98,9% | :white_check_mark: | Benchmark for rollback-to-savepoint and snapshot restoration. |
| Savepoint create | 3,98 μs | 9.810,83 μs | 9.806,84 μs | 99,96% | :white_check_mark: | Benchmark for SAVEPOINT creation cost and transaction state tracking. |
| Transaction commit | 89,71 μs | 365.460,07 μs | 365.370,35 μs | 99,98% | :white_check_mark: | Measures transaction commit overhead for a small write workload. |
| Transaction rollback | 49,55 μs | 359.377,13 μs | 359.327,58 μs | 99,99% | :white_check_mark: | Measures transaction rollback overhead for a small write workload. |

Source files:
- ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Db2_DbSqlLikeMem_Benchmarks-report.html
- ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Db2_Testcontainers_Benchmarks-report.html

