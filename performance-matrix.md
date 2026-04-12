# Performance matrix

> Gerado automaticamente a partir dos relatórios `*-report-github.md` do BenchmarkDotNet e do catálogo `benchmark-feature-map.json`.
> Percentual: valor positivo = app mais rápida; valor negativo = banco mais rápido.

## MySQL

| Feature | DbSqlLikeMem | Testcontainers | Diff | Percent | Result | Description |
|---|---:|---:|---:|---:|:---:|:---:|
| **AdvancedQuery** |  |  |  |  |  |  |
| Cross apply projection | 163,43 μs | 117.670,73 μs | 117.507,30 μs | 99,86% | :white_check_mark: | Complex query benchmark using CROSS APPLY or LATERAL semantics. |
| CTE simple | N/A | N/A | - | - | - | Backlog benchmark for common table expressions. |
| Distinct projection | 45,86 μs | 1.449,02 μs | 1.403,16 μs | 96,84% | :white_check_mark: | Complex comparison benchmark for DISTINCT projection and deduplication. |
| Group by HAVING | 117,39 μs | 115.530,53 μs | 115.413,14 μs | 99,9% | :white_check_mark: | Complex comparison benchmark for grouped aggregates with HAVING. |
| Merge basic | N/A | N/A | - | - | - | Backlog benchmark for MERGE-based upsert flows. |
| Multi-join aggregate | 121,40 μs | 99.631,24 μs | 99.509,84 μs | 99,88% | :white_check_mark: | Complex comparison benchmark for multi-join aggregate workloads. |
| Outer apply projection | 166,08 μs | 107.156,03 μs | 106.989,95 μs | 99,85% | :white_check_mark: | Complex query benchmark using OUTER APPLY or LEFT LATERAL semantics. |
| Paged name projection | 36,36 μs | 1.442,59 μs | 1.406,23 μs | 97,48% | :white_check_mark: | Complex query benchmark for ordered pagination across dialects. |
| Parse auto-dialect TOP/LIMIT/FETCH | 0,25 μs | N/A | - | - | - | Parser benchmark for automatic pagination dialect adaptation. |
| Parse complex join | 0,49 μs | N/A | - | - | - | Parser-focused benchmark for larger join trees and predicates. |
| Parse insert returning | 0,28 μs | N/A | - | - | - | Parser benchmark for INSERT ... RETURNING flows. |
| Parse on conflict do update | 0,38 μs | N/A | - | - | - | Parser benchmark for PostgreSQL/SQLite style UPSERT syntax handling. |
| Parse simple select | 0,14 μs | N/A | - | - | - | Parser-focused benchmark to isolate simple SELECT parsing cost. |
| Partition pruning select | N/A | N/A | - | - | - | Backlog benchmark for partition-pruned read paths. |
| Pivot count | N/A | N/A | - | - | - | Backlog benchmark for PIVOT/UNPIVOT style transformation. |
| Returning insert | N/A | N/A | - | - | - | INSERT ... RETURNING / OUTPUT benchmark. |
| Returning update | N/A | N/A | - | - | - | UPDATE ... RETURNING / OUTPUT benchmark. |
| Select BETWEEN LIKE ORDER BY | 64,02 μs | 1.343,50 μs | 1.279,48 μs | 95,23% | :white_check_mark: | Combined predicate and ordering benchmark using BETWEEN, LIKE, and ORDER BY. |
| Select correlated count | 74,01 μs | 119.973,69 μs | 119.899,68 μs | 99,94% | :white_check_mark: | Complex comparison benchmark for correlated subquery aggregation. |
| Select EXISTS predicate | 59,70 μs | 106.848,23 μs | 106.788,53 μs | 99,94% | :white_check_mark: | Complex comparison benchmark for EXISTS subqueries over users/orders datasets. |
| Select IN subquery | 85,89 μs | 118.899,25 μs | 118.813,35 μs | 99,93% | :white_check_mark: | Complex query benchmark using an IN sub-select predicate. |
| Select LEFT JOIN anti-join | 108,28 μs | 104.098,75 μs | 103.990,47 μs | 99,9% | :white_check_mark: | Complex query benchmark using LEFT JOIN ... IS NULL anti-join semantics. |
| Select NOT EXISTS predicate | 60,94 μs | 110.083,28 μs | 110.022,34 μs | 99,94% | :white_check_mark: | Complex query benchmark using NOT EXISTS with a correlated subquery. |
| Select NOT IN subquery | 85,98 μs | 114.630,97 μs | 114.544,99 μs | 99,92% | :white_check_mark: | Complex query benchmark using a NOT IN sub-select predicate. |
| Select scalar CASE matrix | 168,51 μs | 107.565,25 μs | 107.396,74 μs | 99,84% | :white_check_mark: | Complex query benchmark combining scalar subqueries and CASE expressions. |
| Select scalar subquery | 22,04 μs | 113.657,95 μs | 113.635,91 μs | 99,98% | :white_check_mark: | Complex query benchmark using a scalar sub-select. |
| UNION ALL projection | 60,77 μs | 1.458,10 μs | 1.397,33 μs | 95,83% | :white_check_mark: | Complex comparison benchmark for UNION ALL projections. |
| UNION projection | 115,37 μs | 1.496,91 μs | 1.381,54 μs | 92,29% | :white_check_mark: | Complex query benchmark for UNION over compatible projections. |
| Window FIRST_VALUE and LAST_VALUE | 111,55 μs | 2.526,37 μs | 2.414,83 μs | 95,58% | :white_check_mark: | Backlog benchmark for first/last value window functions. |
| Window LAG | N/A | N/A | - | - | - | Backlog benchmark for LAG/analytic window processing. |
| Window LEAD | 74,14 μs | 2.710,01 μs | 2.635,87 μs | 97,26% | :white_check_mark: | Backlog benchmark for LEAD/analytic window processing. |
| Window NTH_VALUE | 83,47 μs | 1.329,52 μs | 1.246,05 μs | 93,72% | :white_check_mark: | Backlog benchmark for NTH_VALUE window function. |
| Window NTILE | 73,41 μs | 1.646,20 μs | 1.572,79 μs | 95,54% | :white_check_mark: | Backlog benchmark for NTILE distribution windows. |
| Window PERCENT_RANK and CUME_DIST | 170,04 μs | 1.168,32 μs | 998,27 μs | 85,45% | :white_check_mark: | Backlog benchmark for percentile distribution windows. |
| Window RANK and DENSE_RANK | 112,15 μs | 1.340,41 μs | 1.228,26 μs | 91,63% | :white_check_mark: | Backlog benchmark for ranking window functions. |
| Window ROW_NUMBER | N/A | N/A | - | - | - | Backlog benchmark for ROW_NUMBER window function. |
| **Batch** |  |  |  |  |  |  |
| Batch insert 10 | 233,93 μs | 18.089,88 μs | 17.855,95 μs | 98,71% | :white_check_mark: | Multi-statement / runner-oriented batch insert scenario. |
| Batch insert 100 | 2.216,63 μs | 15.331,06 μs | 13.114,43 μs | 85,54% | :white_check_mark: | Multi-statement / runner-oriented batch insert 100 scenario. |
| Batch mixed read/write | 179,84 μs | 18.728,66 μs | 18.548,82 μs | 99,04% | :white_check_mark: | Mixed DML and query batch flow closer to real application scripts. |
| Batch non-query | 168,62 μs | 14.006,08 μs | 13.837,46 μs | 98,8% | :white_check_mark: | Benchmark for pure non-query batch execution. |
| Batch reader multi-result | 108,24 μs | 14.598,67 μs | 14.490,43 μs | 99,26% | :white_check_mark: | ExecuteReader and multi-result batch flow. |
| Batch scalar | 111,06 μs | 24.193,32 μs | 24.082,27 μs | 99,54% | :white_check_mark: | Multi-statement scalar pipeline benchmark. |
| Batch transaction control | 113,53 μs | 42.507,42 μs | 42.393,89 μs | 99,73% | :white_check_mark: | Batch flow with BEGIN/COMMIT/ROLLBACK or equivalent transaction control. |
| Insert batch 10 | 422,54 μs | 120.117,62 μs | 119.695,07 μs | 99,65% | :white_check_mark: | New benchmark for smaller batch size to complement InsertBatch100. |
| Insert batch 100 | 3.858,08 μs | 1.327.475,10 μs | 1.323.617,02 μs | 99,71% | :white_check_mark: | Measures the insertion of one hundred rows in a sequential batch workload. |
| Insert batch 100 parallel | 6.057,43 μs | 465.519,17 μs | 459.461,74 μs | 98,7% | :white_check_mark: | Priority benchmark to measure concurrent batch insert throughput. |
| Parse multi-statement batch | 0,52 μs | N/A | - | - | - | Parser benchmark for multi-statement scripts and batch splitting. |
| Row count in batch | 66,83 μs | 17.391,56 μs | 17.324,73 μs | 99,62% | :white_check_mark: | Rowcount tracking across batch statements. |
| **Core** |  |  |  |  |  |  |
| Connection open | 23,37 μs | 14.799,91 μs | 14.776,54 μs | 99,84% | :white_check_mark: | Measures the overhead to create and open a fresh provider connection. |
| Delete by PK | 65,09 μs | 35.360,80 μs | 35.295,71 μs | 99,82% | :white_check_mark: | Measures deleting one row identified by primary key. |
| Insert custom start id | 258,20 μs | 77.959,21 μs | 77.701,01 μs | 99,67% | :white_check_mark: | Measures inserting rows starting from a custom id. |
| Insert single row | 48,08 μs | 22.258,07 μs | 22.209,99 μs | 99,78% | :white_check_mark: | Measures a single-row insert path end-to-end. |
| Parameter insert single | 18,77 μs | 12.512,65 μs | 12.493,87 μs | 99,85% | :white_check_mark: | Benchmark for binding parameters in a single-row INSERT. |
| Parameter projection | 115,99 μs | 1.018,47 μs | 902,48 μs | 88,61% | :white_check_mark: | Benchmark for binding a broad set of parameter types in a scalar projection. |
| Row count after insert | 50,37 μs | 14.350,05 μs | 14.299,68 μs | 99,65% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-insert tracking. |
| Row count after select | 31,94 μs | 1.103,99 μs | 1.072,05 μs | 97,11% | :white_check_mark: | FOUND_ROWS()/rowcount-style post-select tracking. |
| Row count after update | 96,52 μs | 35.668,74 μs | 35.572,22 μs | 99,73% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-update tracking. |
| Select by PK | 30,45 μs | 1.344,86 μs | 1.314,41 μs | 97,74% | :white_check_mark: | Measures point lookup by primary key. |
| Select join | 73,24 μs | 105.956,49 μs | 105.883,26 μs | 99,93% | :white_check_mark: | Measures a representative joined read query across benchmark tables. |
| Sequence next value | N/A | N/A | - | - | - | Measures obtaining the next value from a database sequence or equivalent. |
| Stored procedure call | 8,60 μs | N/A | - | - | - | Benchmark for calling a registered stored procedure in the mock runtime. |
| Update by PK | 106,33 μs | 28.514,14 μs | 28.407,82 μs | 99,63% | :white_check_mark: | Measures updating one row identified by primary key. |
| Upsert | 157,03 μs | 34.605,02 μs | 34.447,99 μs | 99,55% | :white_check_mark: | Measures the provider-specific upsert path. |
| **Dialect** |  |  |  |  |  |  |
| Parse string aggregate within group | 0,49 μs | N/A | - | - | - | Parser benchmark for ordered-set aggregate syntax. |
| String aggregate | 151,57 μs | 1.138,30 μs | 986,74 μs | 86,68% | :white_check_mark: | Measures provider string aggregation with default ordering/shape. |
| String aggregate custom separator | 127,25 μs | 1.333,04 μs | 1.205,79 μs | 90,45% | :white_check_mark: | Aggregate concatenation with custom separator benchmark. |
| String aggregate distinct | 303,92 μs | 1.136,93 μs | 833,02 μs | 73,27% | :white_check_mark: | DISTINCT aggregate concatenation benchmark. |
| String aggregate large group | 499,53 μs | 2.547,47 μs | 2.047,94 μs | 80,39% | :white_check_mark: | Large-group concatenation benchmark to stress aggregation engine. |
| String aggregate ordered | 110,07 μs | 2.435,24 μs | 2.325,17 μs | 95,48% | :white_check_mark: | Ordered STRING_AGG / GROUP_CONCAT / LISTAGG benchmark. |
| **Json** |  |  |  |  |  |  |
| JSON insert cast | 54,90 μs | 1.787,61 μs | 1.732,71 μs | 96,93% | :white_check_mark: | JSON insert/extract flow including type coercion and cast overhead. |
| JSON path read | 66,03 μs | 1.209,61 μs | 1.143,57 μs | 94,54% | :white_check_mark: | Path-oriented JSON extraction with nested traversal. |
| JSON scalar read | 72,67 μs | 1.189,21 μs | 1.116,54 μs | 93,89% | :white_check_mark: | JSON_VALUE / JSON_EXTRACT / operator-based scalar access. |
| Parse JSON extract | 0,75 μs | N/A | - | - | - | Parser benchmark for JSON path extraction expressions. |
| **Setup** |  |  |  |  |  |  |
| Create schema | 56,37 μs | 129.973,41 μs | 129.917,04 μs | 99,96% | :white_check_mark: | Measures the cost to create the base benchmark schema and required objects. |
| Create table with FK | 364,13 μs | 138.268,52 μs | 137.904,39 μs | 99,74% | :white_check_mark: | Measures the cost to create the benchmark users and orders tables with a foreign-key relationship. |
| Create table with FK insert | 664,02 μs | 168.062,14 μs | 167.398,12 μs | 99,6% | :white_check_mark: | Measures the cost to create the foreign-key tables and insert a referenced row. |
| Drop table | 96,94 μs | 131.891,64 μs | 131.794,71 μs | 99,93% | :white_check_mark: | Measures the cost to drop the benchmark users table created by the DDL workflow. |
| **Temporal** |  |  |  |  |  |  |
| Date scalar | 7,26 μs | 991,59 μs | 984,34 μs | 99,27% | :white_check_mark: | Measures a representative scalar date/time expression. |
| Temporal current timestamp | 11,63 μs | 1.187,40 μs | 1.175,77 μs | 99,02% | :white_check_mark: | CURRENT_TIMESTAMP / NOW / GETDATE / SYSTIMESTAMP benchmark. |
| Temporal DATEADD | 38,68 μs | 1.218,46 μs | 1.179,78 μs | 96,83% | :white_check_mark: | DATEADD / DATE_ADD / TIMESTAMPADD cross-dialect benchmark. |
| Temporal NOW in ORDER BY | 75,27 μs | 1.302,04 μs | 1.226,77 μs | 94,22% | :white_check_mark: | Sort/order benchmark involving current time expressions. |
| Temporal NOW in WHERE | 23,77 μs | 1.994,77 μs | 1.971,00 μs | 98,81% | :white_check_mark: | Predicate evaluation with current time function. |
| **Transactions** |  |  |  |  |  |  |
| Nested savepoint flow | 259,65 μs | 50.164,36 μs | 49.904,71 μs | 99,48% | :white_check_mark: | Benchmark for nested savepoint orchestration in realistic transactional flows. |
| Release savepoint | 4,31 μs | 6.750,23 μs | 6.745,92 μs | 99,94% | :white_check_mark: | Benchmark for RELEASE SAVEPOINT handling. |
| Rollback to savepoint | 307,11 μs | 38.533,49 μs | 38.226,38 μs | 99,2% | :white_check_mark: | Benchmark for rollback-to-savepoint and snapshot restoration. |
| Savepoint create | 2,21 μs | 3.416,80 μs | 3.414,60 μs | 99,94% | :white_check_mark: | Benchmark for SAVEPOINT creation cost and transaction state tracking. |
| Transaction commit | 212,60 μs | 29.740,87 μs | 29.528,27 μs | 99,29% | :white_check_mark: | Measures transaction commit overhead for a small write workload. |
| Transaction rollback | 62,51 μs | 11.254,31 μs | 11.191,81 μs | 99,44% | :white_check_mark: | Measures transaction rollback overhead for a small write workload. |

Source files:
- ./../../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.MySql_DbSqlLikeMem_Benchmarks-report.html
- ./../../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.MySql_Testcontainers_Benchmarks-report.html

## MariaDB

| Feature | DbSqlLikeMem | Testcontainers | Diff | Percent | Result | Description |
|---|---:|---:|---:|---:|:---:|:---:|
| **AdvancedQuery** |  |  |  |  |  |  |
| Cross apply projection | 154,00 μs | 55.398,41 μs | 55.244,41 μs | 99,72% | :white_check_mark: | Complex query benchmark using CROSS APPLY or LATERAL semantics. |
| CTE simple | 125,24 μs | 991,35 μs | 866,12 μs | 87,37% | :white_check_mark: | Backlog benchmark for common table expressions. |
| Distinct projection | 184,06 μs | 1.112,12 μs | 928,06 μs | 83,45% | :white_check_mark: | Complex comparison benchmark for DISTINCT projection and deduplication. |
| Group by HAVING | 215,02 μs | 56.837,15 μs | 56.622,13 μs | 99,62% | :white_check_mark: | Complex comparison benchmark for grouped aggregates with HAVING. |
| Merge basic | N/A | N/A | - | - | - | Backlog benchmark for MERGE-based upsert flows. |
| Multi-join aggregate | 311,59 μs | 55.101,88 μs | 54.790,28 μs | 99,43% | :white_check_mark: | Complex comparison benchmark for multi-join aggregate workloads. |
| Outer apply projection | 17,08 μs | 63.352,14 μs | 63.335,06 μs | 99,97% | :white_check_mark: | Complex query benchmark using OUTER APPLY or LEFT LATERAL semantics. |
| Paged name projection | 64,18 μs | 2.049,44 μs | 1.985,26 μs | 96,87% | :white_check_mark: | Complex query benchmark for ordered pagination across dialects. |
| Parse auto-dialect TOP/LIMIT/FETCH | N/A | N/A | - | - | - | Parser benchmark for automatic pagination dialect adaptation. |
| Parse complex join | N/A | N/A | - | - | - | Parser-focused benchmark for larger join trees and predicates. |
| Parse insert returning | N/A | N/A | - | - | - | Parser benchmark for INSERT ... RETURNING flows. |
| Parse on conflict do update | N/A | N/A | - | - | - | Parser benchmark for PostgreSQL/SQLite style UPSERT syntax handling. |
| Parse simple select | N/A | N/A | - | - | - | Parser-focused benchmark to isolate simple SELECT parsing cost. |
| Partition pruning select | N/A | N/A | - | - | - | Backlog benchmark for partition-pruned read paths. |
| Pivot count | N/A | N/A | - | - | - | Backlog benchmark for PIVOT/UNPIVOT style transformation. |
| Returning insert | 213,81 μs | 19.640,03 μs | 19.426,22 μs | 98,91% | :white_check_mark: | INSERT ... RETURNING / OUTPUT benchmark. |
| Returning update | N/A | N/A | - | - | - | UPDATE ... RETURNING / OUTPUT benchmark. |
| Select BETWEEN LIKE ORDER BY | 204,65 μs | 2.479,41 μs | 2.274,77 μs | 91,75% | :white_check_mark: | Combined predicate and ordering benchmark using BETWEEN, LIKE, and ORDER BY. |
| Select correlated count | 179,07 μs | 61.440,28 μs | 61.261,21 μs | 99,71% | :white_check_mark: | Complex comparison benchmark for correlated subquery aggregation. |
| Select EXISTS predicate | 175,95 μs | 57.992,20 μs | 57.816,26 μs | 99,7% | :white_check_mark: | Complex comparison benchmark for EXISTS subqueries over users/orders datasets. |
| Select IN subquery | 184,36 μs | 57.453,41 μs | 57.269,05 μs | 99,68% | :white_check_mark: | Complex query benchmark using an IN sub-select predicate. |
| Select LEFT JOIN anti-join | 184,01 μs | 60.501,59 μs | 60.317,58 μs | 99,7% | :white_check_mark: | Complex query benchmark using LEFT JOIN ... IS NULL anti-join semantics. |
| Select NOT EXISTS predicate | 190,08 μs | 59.731,23 μs | 59.541,15 μs | 99,68% | :white_check_mark: | Complex query benchmark using NOT EXISTS with a correlated subquery. |
| Select NOT IN subquery | 261,91 μs | 57.191,26 μs | 56.929,35 μs | 99,54% | :white_check_mark: | Complex query benchmark using a NOT IN sub-select predicate. |
| Select scalar CASE matrix | 496,26 μs | 65.476,64 μs | 64.980,38 μs | 99,24% | :white_check_mark: | Complex query benchmark combining scalar subqueries and CASE expressions. |
| Select scalar subquery | 39,54 μs | 58.341,75 μs | 58.302,21 μs | 99,93% | :white_check_mark: | Complex query benchmark using a scalar sub-select. |
| UNION ALL projection | 198,70 μs | 2.244,04 μs | 2.045,34 μs | 91,15% | :white_check_mark: | Complex comparison benchmark for UNION ALL projections. |
| UNION projection | 224,82 μs | 1.643,14 μs | 1.418,32 μs | 86,32% | :white_check_mark: | Complex query benchmark for UNION over compatible projections. |
| Window FIRST_VALUE and LAST_VALUE | 412,21 μs | 1.267,89 μs | 855,68 μs | 67,49% | :white_check_mark: | Backlog benchmark for first/last value window functions. |
| Window LAG | 111,64 μs | 1.264,15 μs | 1.152,51 μs | 91,17% | :white_check_mark: | Backlog benchmark for LAG/analytic window processing. |
| Window LEAD | 256,28 μs | 1.238,08 μs | 981,80 μs | 79,3% | :white_check_mark: | Backlog benchmark for LEAD/analytic window processing. |
| Window NTH_VALUE | 411,38 μs | 1.347,82 μs | 936,44 μs | 69,48% | :white_check_mark: | Backlog benchmark for NTH_VALUE window function. |
| Window NTILE | 182,78 μs | 1.325,90 μs | 1.143,12 μs | 86,21% | :white_check_mark: | Backlog benchmark for NTILE distribution windows. |
| Window PERCENT_RANK and CUME_DIST | 267,50 μs | 1.426,29 μs | 1.158,79 μs | 81,24% | :white_check_mark: | Backlog benchmark for percentile distribution windows. |
| Window RANK and DENSE_RANK | 298,47 μs | 1.095,13 μs | 796,66 μs | 72,75% | :white_check_mark: | Backlog benchmark for ranking window functions. |
| Window ROW_NUMBER | 331,92 μs | 1.330,89 μs | 998,96 μs | 75,06% | :white_check_mark: | Backlog benchmark for ROW_NUMBER window function. |
| **Batch** |  |  |  |  |  |  |
| Batch insert 10 | 658,29 μs | 8.565,98 μs | 7.907,70 μs | 92,32% | :white_check_mark: | Multi-statement / runner-oriented batch insert scenario. |
| Batch insert 100 | 4.917,32 μs | 4.603,19 μs | -314,13 μs | -6,82% | :x: | Multi-statement / runner-oriented batch insert 100 scenario. |
| Batch mixed read/write | 685,37 μs | 8.941,70 μs | 8.256,33 μs | 92,34% | :white_check_mark: | Mixed DML and query batch flow closer to real application scripts. |
| Batch non-query | 754,76 μs | 9.367,92 μs | 8.613,16 μs | 91,94% | :white_check_mark: | Benchmark for pure non-query batch execution. |
| Batch reader multi-result | 202,83 μs | 5.019,69 μs | 4.816,86 μs | 95,96% | :white_check_mark: | ExecuteReader and multi-result batch flow. |
| Batch scalar | 162,04 μs | 8.303,67 μs | 8.141,63 μs | 98,05% | :white_check_mark: | Multi-statement scalar pipeline benchmark. |
| Batch transaction control | 202,09 μs | 22.727,21 μs | 22.525,12 μs | 99,11% | :white_check_mark: | Batch flow with BEGIN/COMMIT/ROLLBACK or equivalent transaction control. |
| Insert batch 10 | 878,21 μs | 48.822,60 μs | 47.944,38 μs | 98,2% | :white_check_mark: | New benchmark for smaller batch size to complement InsertBatch100. |
| Insert batch 100 | 6.515,22 μs | 470.903,47 μs | 464.388,25 μs | 98,62% | :white_check_mark: | Measures the insertion of one hundred rows in a sequential batch workload. |
| Insert batch 100 parallel | 17.607,49 μs | 204.683,31 μs | 187.075,82 μs | 91,4% | :white_check_mark: | Priority benchmark to measure concurrent batch insert throughput. |
| Parse multi-statement batch | N/A | N/A | - | - | - | Parser benchmark for multi-statement scripts and batch splitting. |
| Row count in batch | 185,87 μs | 4.410,59 μs | 4.224,72 μs | 95,79% | :white_check_mark: | Rowcount tracking across batch statements. |
| **Core** |  |  |  |  |  |  |
| Connection open | 38,35 μs | 5.651,35 μs | 5.613,00 μs | 99,32% | :white_check_mark: | Measures the overhead to create and open a fresh provider connection. |
| Delete by PK | 177,81 μs | 10.145,22 μs | 9.967,40 μs | 98,25% | :white_check_mark: | Measures deleting one row identified by primary key. |
| Insert custom start id | 618,55 μs | 32.423,59 μs | 31.805,04 μs | 98,09% | :white_check_mark: | Measures inserting rows starting from a custom id. |
| Insert single row | 84,65 μs | 9.269,74 μs | 9.185,09 μs | 99,09% | :white_check_mark: | Measures a single-row insert path end-to-end. |
| Parameter insert single | 59,74 μs | 4.879,36 μs | 4.819,62 μs | 98,78% | :white_check_mark: | Benchmark for binding parameters in a single-row INSERT. |
| Parameter projection | 367,07 μs | 985,52 μs | 618,44 μs | 62,75% | :white_check_mark: | Benchmark for binding a broad set of parameter types in a scalar projection. |
| Row count after insert | 76,68 μs | 4.239,85 μs | 4.163,17 μs | 98,19% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-insert tracking. |
| Row count after select | 81,34 μs | 1.865,80 μs | 1.784,46 μs | 95,64% | :white_check_mark: | FOUND_ROWS()/rowcount-style post-select tracking. |
| Row count after update | 108,96 μs | 10.445,42 μs | 10.336,45 μs | 98,96% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-update tracking. |
| Select by PK | 151,02 μs | 1.195,40 μs | 1.044,37 μs | 87,37% | :white_check_mark: | Measures point lookup by primary key. |
| Select join | 175,91 μs | 66.932,04 μs | 66.756,13 μs | 99,74% | :white_check_mark: | Measures a representative joined read query across benchmark tables. |
| Sequence next value | pending | pending | - | - | - | Measures obtaining the next value from a database sequence or equivalent. |
| Stored procedure call | 12,42 μs | N/A | - | - | - | Benchmark for calling a registered stored procedure in the mock runtime. |
| Update by PK | 175,07 μs | 15.986,19 μs | 15.811,11 μs | 98,9% | :white_check_mark: | Measures updating one row identified by primary key. |
| Upsert | 305,07 μs | 15.647,09 μs | 15.342,03 μs | 98,05% | :white_check_mark: | Measures the provider-specific upsert path. |
| **Dialect** |  |  |  |  |  |  |
| Parse string aggregate within group | N/A | N/A | - | - | - | Parser benchmark for ordered-set aggregate syntax. |
| String aggregate | 100,22 μs | 2.532,29 μs | 2.432,07 μs | 96,04% | :white_check_mark: | Measures provider string aggregation with default ordering/shape. |
| String aggregate custom separator | 116,54 μs | 1.279,81 μs | 1.163,27 μs | 90,89% | :white_check_mark: | Aggregate concatenation with custom separator benchmark. |
| String aggregate distinct | 222,32 μs | 1.043,07 μs | 820,75 μs | 78,69% | :white_check_mark: | DISTINCT aggregate concatenation benchmark. |
| String aggregate large group | 200,15 μs | 1.231,91 μs | 1.031,75 μs | 83,75% | :white_check_mark: | Large-group concatenation benchmark to stress aggregation engine. |
| String aggregate ordered | 234,68 μs | 1.474,14 μs | 1.239,45 μs | 84,08% | :white_check_mark: | Ordered STRING_AGG / GROUP_CONCAT / LISTAGG benchmark. |
| **Json** |  |  |  |  |  |  |
| JSON insert cast | 38,20 μs | 2.656,96 μs | 2.618,76 μs | 98,56% | :white_check_mark: | JSON insert/extract flow including type coercion and cast overhead. |
| JSON path read | 33,66 μs | 1.432,97 μs | 1.399,31 μs | 97,65% | :white_check_mark: | Path-oriented JSON extraction with nested traversal. |
| JSON scalar read | 33,08 μs | 1.179,58 μs | 1.146,50 μs | 97,2% | :white_check_mark: | JSON_VALUE / JSON_EXTRACT / operator-based scalar access. |
| Parse JSON extract | N/A | N/A | - | - | - | Parser benchmark for JSON path extraction expressions. |
| **Setup** |  |  |  |  |  |  |
| Create schema | 201,79 μs | 48.250,04 μs | 48.048,25 μs | 99,58% | :white_check_mark: | Measures the cost to create the base benchmark schema and required objects. |
| Create table with FK | 100,63 μs | 123.065,60 μs | 122.964,96 μs | 99,92% | :white_check_mark: | Measures the cost to create the benchmark users and orders tables with a foreign-key relationship. |
| Create table with FK insert | 278,87 μs | 97.152,38 μs | 96.873,51 μs | 99,71% | :white_check_mark: | Measures the cost to create the foreign-key tables and insert a referenced row. |
| Drop table | 58,96 μs | 72.470,84 μs | 72.411,89 μs | 99,92% | :white_check_mark: | Measures the cost to drop the benchmark users table created by the DDL workflow. |
| **Temporal** |  |  |  |  |  |  |
| Date scalar | 11,51 μs | 1.644,73 μs | 1.633,22 μs | 99,3% | :white_check_mark: | Measures a representative scalar date/time expression. |
| Temporal current timestamp | 3,45 μs | 2.045,67 μs | 2.042,22 μs | 99,83% | :white_check_mark: | CURRENT_TIMESTAMP / NOW / GETDATE / SYSTIMESTAMP benchmark. |
| Temporal DATEADD | 25,18 μs | 1.378,02 μs | 1.352,85 μs | 98,17% | :white_check_mark: | DATEADD / DATE_ADD / TIMESTAMPADD cross-dialect benchmark. |
| Temporal NOW in ORDER BY | 29,41 μs | 2.255,04 μs | 2.225,62 μs | 98,7% | :white_check_mark: | Sort/order benchmark involving current time expressions. |
| Temporal NOW in WHERE | 11,03 μs | 1.961,71 μs | 1.950,67 μs | 99,44% | :white_check_mark: | Predicate evaluation with current time function. |
| **Transactions** |  |  |  |  |  |  |
| Nested savepoint flow | 168,33 μs | 23.218,17 μs | 23.049,84 μs | 99,27% | :white_check_mark: | Benchmark for nested savepoint orchestration in realistic transactional flows. |
| Release savepoint | 2,04 μs | 4.602,68 μs | 4.600,64 μs | 99,96% | :white_check_mark: | Benchmark for RELEASE SAVEPOINT handling. |
| Rollback to savepoint | 104,44 μs | 16.287,34 μs | 16.182,90 μs | 99,36% | :white_check_mark: | Benchmark for rollback-to-savepoint and snapshot restoration. |
| Savepoint create | 1,20 μs | 2.065,19 μs | 2.063,99 μs | 99,94% | :white_check_mark: | Benchmark for SAVEPOINT creation cost and transaction state tracking. |
| Transaction commit | 70,24 μs | 19.370,43 μs | 19.300,19 μs | 99,64% | :white_check_mark: | Measures transaction commit overhead for a small write workload. |
| Transaction rollback | 40,28 μs | 5.856,36 μs | 5.816,07 μs | 99,31% | :white_check_mark: | Measures transaction rollback overhead for a small write workload. |

Source files:
- ./../../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.MariaDb_DbSqlLikeMem_Benchmarks-report.html
- ./../../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.MariaDb_Testcontainers_Benchmarks-report.html

## SQL Server

| Feature | DbSqlLikeMem | Testcontainers | Diff | Percent | Result | Description |
|---|---:|---:|---:|---:|:---:|:---:|
| **AdvancedQuery** |  |  |  |  |  |  |
| Cross apply projection | 420,76 μs | 1.370,24 μs | 949,48 μs | 69,29% | :white_check_mark: | Complex query benchmark using CROSS APPLY or LATERAL semantics. |
| CTE simple | 91,37 μs | 1.349,00 μs | 1.257,63 μs | 93,23% | :white_check_mark: | Backlog benchmark for common table expressions. |
| Distinct projection | 75,70 μs | 979,85 μs | 904,15 μs | 92,27% | :white_check_mark: | Complex comparison benchmark for DISTINCT projection and deduplication. |
| Group by HAVING | 289,26 μs | 1.984,99 μs | 1.695,73 μs | 85,43% | :white_check_mark: | Complex comparison benchmark for grouped aggregates with HAVING. |
| Merge basic | 462,10 μs | 18.625,24 μs | 18.163,14 μs | 97,52% | :white_check_mark: | Backlog benchmark for MERGE-based upsert flows. |
| Multi-join aggregate | 205,41 μs | 1.922,12 μs | 1.716,71 μs | 89,31% | :white_check_mark: | Complex comparison benchmark for multi-join aggregate workloads. |
| Outer apply projection | 366,47 μs | 2.152,06 μs | 1.785,59 μs | 82,97% | :white_check_mark: | Complex query benchmark using OUTER APPLY or LEFT LATERAL semantics. |
| Paged name projection | 76,83 μs | 1.329,98 μs | 1.253,14 μs | 94,22% | :white_check_mark: | Complex query benchmark for ordered pagination across dialects. |
| Parse auto-dialect TOP/LIMIT/FETCH | 0,43 μs | N/A | - | - | - | Parser benchmark for automatic pagination dialect adaptation. |
| Parse complex join | 0,90 μs | N/A | - | - | - | Parser-focused benchmark for larger join trees and predicates. |
| Parse insert returning | 0,59 μs | N/A | - | - | - | Parser benchmark for INSERT ... RETURNING flows. |
| Parse on conflict do update | 0,69 μs | N/A | - | - | - | Parser benchmark for PostgreSQL/SQLite style UPSERT syntax handling. |
| Parse simple select | 0,56 μs | N/A | - | - | - | Parser-focused benchmark to isolate simple SELECT parsing cost. |
| Partition pruning select | 333,30 μs | N/A | - | - | - | Backlog benchmark for partition-pruned read paths. |
| Pivot count | 138,30 μs | 1.000,78 μs | 862,48 μs | 86,18% | :white_check_mark: | Backlog benchmark for PIVOT/UNPIVOT style transformation. |
| Returning insert | 120,17 μs | 14.667,39 μs | 14.547,22 μs | 99,18% | :white_check_mark: | INSERT ... RETURNING / OUTPUT benchmark. |
| Returning update | 389,42 μs | 21.715,09 μs | 21.325,66 μs | 98,21% | :white_check_mark: | UPDATE ... RETURNING / OUTPUT benchmark. |
| Select BETWEEN LIKE ORDER BY | 128,10 μs | 1.296,02 μs | 1.167,91 μs | 90,12% | :white_check_mark: | Combined predicate and ordering benchmark using BETWEEN, LIKE, and ORDER BY. |
| Select correlated count | 135,49 μs | 1.371,94 μs | 1.236,46 μs | 90,12% | :white_check_mark: | Complex comparison benchmark for correlated subquery aggregation. |
| Select EXISTS predicate | 110,75 μs | 1.300,56 μs | 1.189,81 μs | 91,48% | :white_check_mark: | Complex comparison benchmark for EXISTS subqueries over users/orders datasets. |
| Select IN subquery | 121,23 μs | 1.897,14 μs | 1.775,90 μs | 93,61% | :white_check_mark: | Complex query benchmark using an IN sub-select predicate. |
| Select LEFT JOIN anti-join | 151,72 μs | 1.425,60 μs | 1.273,88 μs | 89,36% | :white_check_mark: | Complex query benchmark using LEFT JOIN ... IS NULL anti-join semantics. |
| Select NOT EXISTS predicate | 146,81 μs | 1.624,99 μs | 1.478,17 μs | 90,97% | :white_check_mark: | Complex query benchmark using NOT EXISTS with a correlated subquery. |
| Select NOT IN subquery | 148,97 μs | 1.091,65 μs | 942,68 μs | 86,35% | :white_check_mark: | Complex query benchmark using a NOT IN sub-select predicate. |
| Select scalar CASE matrix | 375,24 μs | 1.527,71 μs | 1.152,47 μs | 75,44% | :white_check_mark: | Complex query benchmark combining scalar subqueries and CASE expressions. |
| Select scalar subquery | 48,72 μs | 1.323,04 μs | 1.274,32 μs | 96,32% | :white_check_mark: | Complex query benchmark using a scalar sub-select. |
| UNION ALL projection | 121,69 μs | 2.547,56 μs | 2.425,86 μs | 95,22% | :white_check_mark: | Complex comparison benchmark for UNION ALL projections. |
| UNION projection | 238,35 μs | 1.146,72 μs | 908,37 μs | 79,21% | :white_check_mark: | Complex query benchmark for UNION over compatible projections. |
| Window FIRST_VALUE and LAST_VALUE | 119,57 μs | 1.455,41 μs | 1.335,84 μs | 91,78% | :white_check_mark: | Backlog benchmark for first/last value window functions. |
| Window LAG | 117,67 μs | 1.518,89 μs | 1.401,22 μs | 92,25% | :white_check_mark: | Backlog benchmark for LAG/analytic window processing. |
| Window LEAD | 151,39 μs | 1.017,14 μs | 865,75 μs | 85,12% | :white_check_mark: | Backlog benchmark for LEAD/analytic window processing. |
| Window NTH_VALUE | 0,00 μs | 456,12 μs | 456,12 μs | 100% | :white_check_mark: | Backlog benchmark for NTH_VALUE window function. |
| Window NTILE | 162,06 μs | 1.469,88 μs | 1.307,82 μs | 88,97% | :white_check_mark: | Backlog benchmark for NTILE distribution windows. |
| Window PERCENT_RANK and CUME_DIST | 339,72 μs | 2.405,82 μs | 2.066,10 μs | 85,88% | :white_check_mark: | Backlog benchmark for percentile distribution windows. |
| Window RANK and DENSE_RANK | 151,92 μs | 1.980,39 μs | 1.828,47 μs | 92,33% | :white_check_mark: | Backlog benchmark for ranking window functions. |
| Window ROW_NUMBER | 169,30 μs | 2.687,99 μs | 2.518,69 μs | 93,7% | :white_check_mark: | Backlog benchmark for ROW_NUMBER window function. |
| **Batch** |  |  |  |  |  |  |
| Batch insert 10 | 496,76 μs | 10.934,17 μs | 10.437,41 μs | 95,46% | :white_check_mark: | Multi-statement / runner-oriented batch insert scenario. |
| Batch insert 100 | 4.325,83 μs | 8.979,60 μs | 4.653,77 μs | 51,83% | :white_check_mark: | Multi-statement / runner-oriented batch insert 100 scenario. |
| Batch mixed read/write | 596,50 μs | 10.012,92 μs | 9.416,42 μs | 94,04% | :white_check_mark: | Mixed DML and query batch flow closer to real application scripts. |
| Batch non-query | 451,74 μs | 16.206,86 μs | 15.755,13 μs | 97,21% | :white_check_mark: | Benchmark for pure non-query batch execution. |
| Batch reader multi-result | 324,36 μs | 9.056,00 μs | 8.731,64 μs | 96,42% | :white_check_mark: | ExecuteReader and multi-result batch flow. |
| Batch scalar | 397,57 μs | 9.042,96 μs | 8.645,38 μs | 95,6% | :white_check_mark: | Multi-statement scalar pipeline benchmark. |
| Batch transaction control | 364,53 μs | 30.207,34 μs | 29.842,81 μs | 98,79% | :white_check_mark: | Batch flow with BEGIN/COMMIT/ROLLBACK or equivalent transaction control. |
| Insert batch 10 | 1.435,70 μs | 97.494,28 μs | 96.058,58 μs | 98,53% | :white_check_mark: | New benchmark for smaller batch size to complement InsertBatch100. |
| Insert batch 100 | 12.340,15 μs | 1.422.044,10 μs | 1.409.703,95 μs | 99,13% | :white_check_mark: | Measures the insertion of one hundred rows in a sequential batch workload. |
| Insert batch 100 parallel | 25.159,92 μs | 976.727,58 μs | 951.567,67 μs | 97,42% | :white_check_mark: | Priority benchmark to measure concurrent batch insert throughput. |
| Parse multi-statement batch | 1,67 μs | N/A | - | - | - | Parser benchmark for multi-statement scripts and batch splitting. |
| Row count in batch | 211,13 μs | 5.791,26 μs | 5.580,13 μs | 96,35% | :white_check_mark: | Rowcount tracking across batch statements. |
| **Core** |  |  |  |  |  |  |
| Connection open | 47,50 μs | 28.720,92 μs | 28.673,42 μs | 99,83% | :white_check_mark: | Measures the overhead to create and open a fresh provider connection. |
| Delete by PK | 161,10 μs | 44.073,10 μs | 43.911,99 μs | 99,63% | :white_check_mark: | Measures deleting one row identified by primary key. |
| Insert custom start id | 604,26 μs | 54.081,13 μs | 53.476,87 μs | 98,88% | :white_check_mark: | Measures inserting rows starting from a custom id. |
| Insert single row | 131,28 μs | 11.960,97 μs | 11.829,69 μs | 98,9% | :white_check_mark: | Measures a single-row insert path end-to-end. |
| Parameter insert single | 50,54 μs | 10.276,75 μs | 10.226,21 μs | 99,51% | :white_check_mark: | Benchmark for binding parameters in a single-row INSERT. |
| Parameter projection | 406,50 μs | 2.909,43 μs | 2.502,92 μs | 86,03% | :white_check_mark: | Benchmark for binding a broad set of parameter types in a scalar projection. |
| Row count after insert | 124,58 μs | 10.030,32 μs | 9.905,74 μs | 98,76% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-insert tracking. |
| Row count after select | 77,73 μs | 1.217,62 μs | 1.139,89 μs | 93,62% | :white_check_mark: | FOUND_ROWS()/rowcount-style post-select tracking. |
| Row count after update | 236,01 μs | 15.891,55 μs | 15.655,55 μs | 98,51% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-update tracking. |
| Select by PK | 99,50 μs | 1.168,76 μs | 1.069,25 μs | 91,49% | :white_check_mark: | Measures point lookup by primary key. |
| Select join | 201,92 μs | 1.706,91 μs | 1.505,00 μs | 88,17% | :white_check_mark: | Measures a representative joined read query across benchmark tables. |
| Sequence next value | 23,65 μs | 845,84 μs | 822,18 μs | 97,2% | :white_check_mark: | Measures obtaining the next value from a database sequence or equivalent. |
| Stored procedure call | 13,46 μs | N/A | - | - | - | Benchmark for calling a registered stored procedure in the mock runtime. |
| Update by PK | 164,69 μs | 23.311,87 μs | 23.147,19 μs | 99,29% | :white_check_mark: | Measures updating one row identified by primary key. |
| Upsert | 380,87 μs | 28.324,36 μs | 27.943,49 μs | 98,66% | :white_check_mark: | Measures the provider-specific upsert path. |
| **Dialect** |  |  |  |  |  |  |
| Parse string aggregate within group | 0,65 μs | N/A | - | - | - | Parser benchmark for ordered-set aggregate syntax. |
| String aggregate | 127,61 μs | 1.614,15 μs | 1.486,54 μs | 92,09% | :white_check_mark: | Measures provider string aggregation with default ordering/shape. |
| String aggregate custom separator | 129,86 μs | 755,81 μs | 625,95 μs | 82,82% | :white_check_mark: | Aggregate concatenation with custom separator benchmark. |
| String aggregate distinct | 306,12 μs | 828,40 μs | 522,28 μs | 63,05% | :white_check_mark: | DISTINCT aggregate concatenation benchmark. |
| String aggregate large group | 539,35 μs | 763,08 μs | 223,73 μs | 29,32% | :white_check_mark: | Large-group concatenation benchmark to stress aggregation engine. |
| String aggregate ordered | 177,05 μs | 719,10 μs | 542,05 μs | 75,38% | :white_check_mark: | Ordered STRING_AGG / GROUP_CONCAT / LISTAGG benchmark. |
| **Json** |  |  |  |  |  |  |
| JSON insert cast | 20,17 μs | 785,44 μs | 765,27 μs | 97,43% | :white_check_mark: | JSON insert/extract flow including type coercion and cast overhead. |
| JSON path read | 27,70 μs | 802,36 μs | 774,66 μs | 96,55% | :white_check_mark: | Path-oriented JSON extraction with nested traversal. |
| JSON scalar read | 22,27 μs | 661,95 μs | 639,69 μs | 96,64% | :white_check_mark: | JSON_VALUE / JSON_EXTRACT / operator-based scalar access. |
| Parse JSON extract | 0,68 μs | N/A | - | - | - | Parser benchmark for JSON path extraction expressions. |
| **Setup** |  |  |  |  |  |  |
| Create schema | 111,65 μs | 32.616,08 μs | 32.504,43 μs | 99,66% | :white_check_mark: | Measures the cost to create the base benchmark schema and required objects. |
| Create table with FK | 353,90 μs | 49.759,03 μs | 49.405,12 μs | 99,29% | :white_check_mark: | Measures the cost to create the benchmark users and orders tables with a foreign-key relationship. |
| Create table with FK insert | 689,03 μs | 79.789,21 μs | 79.100,17 μs | 99,14% | :white_check_mark: | Measures the cost to create the foreign-key tables and insert a referenced row. |
| Drop table | 189,55 μs | 16.538,09 μs | 16.348,54 μs | 98,85% | :white_check_mark: | Measures the cost to drop the benchmark users table created by the DDL workflow. |
| **Temporal** |  |  |  |  |  |  |
| Date scalar | 6,98 μs | 2.348,89 μs | 2.341,91 μs | 99,7% | :white_check_mark: | Measures a representative scalar date/time expression. |
| Temporal current timestamp | 9,22 μs | 746,14 μs | 736,93 μs | 98,76% | :white_check_mark: | CURRENT_TIMESTAMP / NOW / GETDATE / SYSTIMESTAMP benchmark. |
| Temporal DATEADD | 36,70 μs | 746,88 μs | 710,18 μs | 95,09% | :white_check_mark: | DATEADD / DATE_ADD / TIMESTAMPADD cross-dialect benchmark. |
| Temporal NOW in ORDER BY | 41,55 μs | 753,55 μs | 712,00 μs | 94,49% | :white_check_mark: | Sort/order benchmark involving current time expressions. |
| Temporal NOW in WHERE | 21,04 μs | 692,03 μs | 670,99 μs | 96,96% | :white_check_mark: | Predicate evaluation with current time function. |
| **Transactions** |  |  |  |  |  |  |
| Nested savepoint flow | 257,18 μs | 27.805,93 μs | 27.548,74 μs | 99,08% | :white_check_mark: | Benchmark for nested savepoint orchestration in realistic transactional flows. |
| Release savepoint | 0,02 μs | 0,00 μs | -0,02 μs | -723,81% | :x: | Benchmark for RELEASE SAVEPOINT handling. |
| Rollback to savepoint | 302,77 μs | 17.584,92 μs | 17.282,15 μs | 98,28% | :white_check_mark: | Benchmark for rollback-to-savepoint and snapshot restoration. |
| Savepoint create | 1,47 μs | 1.620,23 μs | 1.618,77 μs | 99,91% | :white_check_mark: | Benchmark for SAVEPOINT creation cost and transaction state tracking. |
| Transaction commit | 185,29 μs | 16.152,65 μs | 15.967,36 μs | 98,85% | :white_check_mark: | Measures transaction commit overhead for a small write workload. |
| Transaction rollback | 92,56 μs | 2.751,33 μs | 2.658,76 μs | 96,64% | :white_check_mark: | Measures transaction rollback overhead for a small write workload. |

Source files:
- ./../../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.SqlServer_DbSqlLikeMem_Benchmarks-report.html
- ./../../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.SqlServer_Testcontainers_Benchmarks-report.html

## SQL Azure

| Feature | DbSqlLikeMem | External | Diff | Percent | Result | Description |
|---|---:|---:|---:|---:|:---:|:---:|
| **AdvancedQuery** |  |  |  |  |  |  |
| Cross apply projection | 449,61 μs | N/A | - | - | - | Complex query benchmark using CROSS APPLY or LATERAL semantics. |
| CTE simple | 110,55 μs | N/A | - | - | - | Backlog benchmark for common table expressions. |
| Distinct projection | 71,30 μs | N/A | - | - | - | Complex comparison benchmark for DISTINCT projection and deduplication. |
| Group by HAVING | 189,64 μs | N/A | - | - | - | Complex comparison benchmark for grouped aggregates with HAVING. |
| Merge basic | 425,57 μs | N/A | - | - | - | Backlog benchmark for MERGE-based upsert flows. |
| Multi-join aggregate | 323,21 μs | N/A | - | - | - | Complex comparison benchmark for multi-join aggregate workloads. |
| Outer apply projection | 416,76 μs | N/A | - | - | - | Complex query benchmark using OUTER APPLY or LEFT LATERAL semantics. |
| Paged name projection | 68,51 μs | pending | - | - | - | Complex query benchmark for ordered pagination across dialects. |
| Parse auto-dialect TOP/LIMIT/FETCH | 0,54 μs | N/A | - | - | - | Parser benchmark for automatic pagination dialect adaptation. |
| Parse complex join | 1,05 μs | N/A | - | - | - | Parser-focused benchmark for larger join trees and predicates. |
| Parse insert returning | 0,60 μs | N/A | - | - | - | Parser benchmark for INSERT ... RETURNING flows. |
| Parse on conflict do update | 0,78 μs | N/A | - | - | - | Parser benchmark for PostgreSQL/SQLite style UPSERT syntax handling. |
| Parse simple select | 0,27 μs | N/A | - | - | - | Parser-focused benchmark to isolate simple SELECT parsing cost. |
| Partition pruning select | 151,14 μs | N/A | - | - | - | Backlog benchmark for partition-pruned read paths. |
| Pivot count | 190,08 μs | N/A | - | - | - | Backlog benchmark for PIVOT/UNPIVOT style transformation. |
| Returning insert | 79,86 μs | N/A | - | - | - | INSERT ... RETURNING / OUTPUT benchmark. |
| Returning update | 260,20 μs | N/A | - | - | - | UPDATE ... RETURNING / OUTPUT benchmark. |
| Select BETWEEN LIKE ORDER BY | 170,92 μs | pending | - | - | - | Combined predicate and ordering benchmark using BETWEEN, LIKE, and ORDER BY. |
| Select correlated count | 115,95 μs | N/A | - | - | - | Complex comparison benchmark for correlated subquery aggregation. |
| Select EXISTS predicate | 111,23 μs | N/A | - | - | - | Complex comparison benchmark for EXISTS subqueries over users/orders datasets. |
| Select IN subquery | 121,65 μs | N/A | - | - | - | Complex query benchmark using an IN sub-select predicate. |
| Select LEFT JOIN anti-join | 308,20 μs | pending | - | - | - | Complex query benchmark using LEFT JOIN ... IS NULL anti-join semantics. |
| Select NOT EXISTS predicate | 119,44 μs | pending | - | - | - | Complex query benchmark using NOT EXISTS with a correlated subquery. |
| Select NOT IN subquery | 347,66 μs | pending | - | - | - | Complex query benchmark using a NOT IN sub-select predicate. |
| Select scalar CASE matrix | 345,44 μs | pending | - | - | - | Complex query benchmark combining scalar subqueries and CASE expressions. |
| Select scalar subquery | 60,02 μs | N/A | - | - | - | Complex query benchmark using a scalar sub-select. |
| UNION ALL projection | 162,38 μs | N/A | - | - | - | Complex comparison benchmark for UNION ALL projections. |
| UNION projection | 167,37 μs | pending | - | - | - | Complex query benchmark for UNION over compatible projections. |
| Window FIRST_VALUE and LAST_VALUE | 206,11 μs | pending | - | - | - | Backlog benchmark for first/last value window functions. |
| Window LAG | 95,46 μs | N/A | - | - | - | Backlog benchmark for LAG/analytic window processing. |
| Window LEAD | 204,59 μs | pending | - | - | - | Backlog benchmark for LEAD/analytic window processing. |
| Window NTH_VALUE | 0,01 μs | pending | - | - | - | Backlog benchmark for NTH_VALUE window function. |
| Window NTILE | 154,91 μs | pending | - | - | - | Backlog benchmark for NTILE distribution windows. |
| Window PERCENT_RANK and CUME_DIST | 346,29 μs | pending | - | - | - | Backlog benchmark for percentile distribution windows. |
| Window RANK and DENSE_RANK | 227,51 μs | pending | - | - | - | Backlog benchmark for ranking window functions. |
| Window ROW_NUMBER | 162,24 μs | N/A | - | - | - | Backlog benchmark for ROW_NUMBER window function. |
| **Batch** |  |  |  |  |  |  |
| Batch insert 10 | 482,72 μs | N/A | - | - | - | Multi-statement / runner-oriented batch insert scenario. |
| Batch insert 100 | 5.386,21 μs | N/A | - | - | - | Multi-statement / runner-oriented batch insert 100 scenario. |
| Batch mixed read/write | 648,14 μs | N/A | - | - | - | Mixed DML and query batch flow closer to real application scripts. |
| Batch non-query | 306,05 μs | N/A | - | - | - | Benchmark for pure non-query batch execution. |
| Batch reader multi-result | 421,18 μs | N/A | - | - | - | ExecuteReader and multi-result batch flow. |
| Batch scalar | 382,29 μs | N/A | - | - | - | Multi-statement scalar pipeline benchmark. |
| Batch transaction control | 371,40 μs | N/A | - | - | - | Batch flow with BEGIN/COMMIT/ROLLBACK or equivalent transaction control. |
| Insert batch 10 | 812,59 μs | N/A | - | - | - | New benchmark for smaller batch size to complement InsertBatch100. |
| Insert batch 100 | 12.317,72 μs | N/A | - | - | - | Measures the insertion of one hundred rows in a sequential batch workload. |
| Insert batch 100 parallel | 20.597,36 μs | N/A | - | - | - | Priority benchmark to measure concurrent batch insert throughput. |
| Parse multi-statement batch | 1,25 μs | N/A | - | - | - | Parser benchmark for multi-statement scripts and batch splitting. |
| Row count in batch | 211,60 μs | N/A | - | - | - | Rowcount tracking across batch statements. |
| **Core** |  |  |  |  |  |  |
| Connection open | 91,01 μs | N/A | - | - | - | Measures the overhead to create and open a fresh provider connection. |
| Delete by PK | 147,71 μs | N/A | - | - | - | Measures deleting one row identified by primary key. |
| Insert custom start id | 1.289,28 μs | N/A | - | - | - | Measures inserting rows starting from a custom id. |
| Insert single row | 111,70 μs | N/A | - | - | - | Measures a single-row insert path end-to-end. |
| Parameter insert single | 49,68 μs | pending | - | - | - | Benchmark for binding parameters in a single-row INSERT. |
| Parameter projection | 298,05 μs | pending | - | - | - | Benchmark for binding a broad set of parameter types in a scalar projection. |
| Row count after insert | 81,13 μs | N/A | - | - | - | ROWCOUNT/ROW_COUNT/CHANGES style post-insert tracking. |
| Row count after select | 70,02 μs | N/A | - | - | - | FOUND_ROWS()/rowcount-style post-select tracking. |
| Row count after update | 145,13 μs | N/A | - | - | - | ROWCOUNT/ROW_COUNT/CHANGES style post-update tracking. |
| Select by PK | 90,19 μs | N/A | - | - | - | Measures point lookup by primary key. |
| Select join | 207,06 μs | N/A | - | - | - | Measures a representative joined read query across benchmark tables. |
| Sequence next value | 16,04 μs | N/A | - | - | - | Measures obtaining the next value from a database sequence or equivalent. |
| Stored procedure call | 13,55 μs | N/A | - | - | - | Benchmark for calling a registered stored procedure in the mock runtime. |
| Update by PK | 301,39 μs | N/A | - | - | - | Measures updating one row identified by primary key. |
| Upsert | 227,47 μs | N/A | - | - | - | Measures the provider-specific upsert path. |
| **Dialect** |  |  |  |  |  |  |
| Parse string aggregate within group | 0,63 μs | N/A | - | - | - | Parser benchmark for ordered-set aggregate syntax. |
| String aggregate | 182,63 μs | N/A | - | - | - | Measures provider string aggregation with default ordering/shape. |
| String aggregate custom separator | 151,68 μs | N/A | - | - | - | Aggregate concatenation with custom separator benchmark. |
| String aggregate distinct | 146,69 μs | N/A | - | - | - | DISTINCT aggregate concatenation benchmark. |
| String aggregate large group | 752,47 μs | N/A | - | - | - | Large-group concatenation benchmark to stress aggregation engine. |
| String aggregate ordered | 202,39 μs | N/A | - | - | - | Ordered STRING_AGG / GROUP_CONCAT / LISTAGG benchmark. |
| **Json** |  |  |  |  |  |  |
| JSON insert cast | 31,77 μs | N/A | - | - | - | JSON insert/extract flow including type coercion and cast overhead. |
| JSON path read | 37,67 μs | N/A | - | - | - | Path-oriented JSON extraction with nested traversal. |
| JSON scalar read | 23,44 μs | N/A | - | - | - | JSON_VALUE / JSON_EXTRACT / operator-based scalar access. |
| Parse JSON extract | 0,34 μs | N/A | - | - | - | Parser benchmark for JSON path extraction expressions. |
| **Setup** |  |  |  |  |  |  |
| Create schema | 163,99 μs | N/A | - | - | - | Measures the cost to create the base benchmark schema and required objects. |
| Create table with FK | 316,86 μs | N/A | - | - | - | Measures the cost to create the benchmark users and orders tables with a foreign-key relationship. |
| Create table with FK insert | 984,33 μs | N/A | - | - | - | Measures the cost to create the foreign-key tables and insert a referenced row. |
| Drop table | 86,48 μs | N/A | - | - | - | Measures the cost to drop the benchmark users table created by the DDL workflow. |
| **Temporal** |  |  |  |  |  |  |
| Date scalar | 6,35 μs | N/A | - | - | - | Measures a representative scalar date/time expression. |
| Temporal current timestamp | 5,48 μs | N/A | - | - | - | CURRENT_TIMESTAMP / NOW / GETDATE / SYSTIMESTAMP benchmark. |
| Temporal DATEADD | 25,64 μs | N/A | - | - | - | DATEADD / DATE_ADD / TIMESTAMPADD cross-dialect benchmark. |
| Temporal NOW in ORDER BY | 87,88 μs | N/A | - | - | - | Sort/order benchmark involving current time expressions. |
| Temporal NOW in WHERE | 20,90 μs | N/A | - | - | - | Predicate evaluation with current time function. |
| **Transactions** |  |  |  |  |  |  |
| Nested savepoint flow | 258,21 μs | N/A | - | - | - | Benchmark for nested savepoint orchestration in realistic transactional flows. |
| Release savepoint | 0,02 μs | N/A | - | - | - | Benchmark for RELEASE SAVEPOINT handling. |
| Rollback to savepoint | 156,50 μs | N/A | - | - | - | Benchmark for rollback-to-savepoint and snapshot restoration. |
| Savepoint create | 1,16 μs | N/A | - | - | - | Benchmark for SAVEPOINT creation cost and transaction state tracking. |
| Transaction commit | 179,50 μs | N/A | - | - | - | Measures transaction commit overhead for a small write workload. |
| Transaction rollback | 70,15 μs | N/A | - | - | - | Measures transaction rollback overhead for a small write workload. |

Source files:
- ./../../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.SqlAzure_DbSqlLikeMem_Benchmarks-report.html

## Oracle

| Feature | DbSqlLikeMem | Testcontainers | Diff | Percent | Result | Description |
|---|---:|---:|---:|---:|:---:|:---:|
| **AdvancedQuery** |  |  |  |  |  |  |
| Cross apply projection | 257,98 μs | 2.742,51 μs | 2.484,53 μs | 90,59% | :white_check_mark: | Complex query benchmark using CROSS APPLY or LATERAL semantics. |
| CTE simple | 10,82 μs | 1.217,71 μs | 1.206,89 μs | 99,11% | :white_check_mark: | Backlog benchmark for common table expressions. |
| Distinct projection | 113,01 μs | 1.180,31 μs | 1.067,30 μs | 90,43% | :white_check_mark: | Complex comparison benchmark for DISTINCT projection and deduplication. |
| Group by HAVING | 314,83 μs | 1.228,61 μs | 913,77 μs | 74,37% | :white_check_mark: | Complex comparison benchmark for grouped aggregates with HAVING. |
| Merge basic | N/A | N/A | - | - | - | Backlog benchmark for MERGE-based upsert flows. |
| Multi-join aggregate | 218,39 μs | 1.504,75 μs | 1.286,37 μs | 85,49% | :white_check_mark: | Complex comparison benchmark for multi-join aggregate workloads. |
| Outer apply projection | 296,56 μs | 1.263,50 μs | 966,94 μs | 76,53% | :white_check_mark: | Complex query benchmark using OUTER APPLY or LEFT LATERAL semantics. |
| Paged name projection | 75,07 μs | 1.342,34 μs | 1.267,27 μs | 94,41% | :white_check_mark: | Complex query benchmark for ordered pagination across dialects. |
| Parse auto-dialect TOP/LIMIT/FETCH | 0,41 μs | N/A | - | - | - | Parser benchmark for automatic pagination dialect adaptation. |
| Parse complex join | 1,02 μs | N/A | - | - | - | Parser-focused benchmark for larger join trees and predicates. |
| Parse insert returning | 0,58 μs | N/A | - | - | - | Parser benchmark for INSERT ... RETURNING flows. |
| Parse on conflict do update | 1,13 μs | N/A | - | - | - | Parser benchmark for PostgreSQL/SQLite style UPSERT syntax handling. |
| Parse simple select | 0,24 μs | N/A | - | - | - | Parser-focused benchmark to isolate simple SELECT parsing cost. |
| Partition pruning select | 142,79 μs | N/A | - | - | - | Backlog benchmark for partition-pruned read paths. |
| Pivot count | N/A | N/A | - | - | - | Backlog benchmark for PIVOT/UNPIVOT style transformation. |
| Returning insert | 96,84 μs | 8.123,73 μs | 8.026,90 μs | 98,81% | :white_check_mark: | INSERT ... RETURNING / OUTPUT benchmark. |
| Returning update | 374,07 μs | 14.131,14 μs | 13.757,07 μs | 97,35% | :white_check_mark: | UPDATE ... RETURNING / OUTPUT benchmark. |
| Select BETWEEN LIKE ORDER BY | 120,08 μs | 1.325,70 μs | 1.205,62 μs | 90,94% | :white_check_mark: | Combined predicate and ordering benchmark using BETWEEN, LIKE, and ORDER BY. |
| Select correlated count | 177,21 μs | 1.260,64 μs | 1.083,44 μs | 85,94% | :white_check_mark: | Complex comparison benchmark for correlated subquery aggregation. |
| Select EXISTS predicate | 151,68 μs | 1.246,98 μs | 1.095,31 μs | 87,84% | :white_check_mark: | Complex comparison benchmark for EXISTS subqueries over users/orders datasets. |
| Select IN subquery | 143,92 μs | 1.126,31 μs | 982,38 μs | 87,22% | :white_check_mark: | Complex query benchmark using an IN sub-select predicate. |
| Select LEFT JOIN anti-join | 334,92 μs | 1.971,57 μs | 1.636,65 μs | 83,01% | :white_check_mark: | Complex query benchmark using LEFT JOIN ... IS NULL anti-join semantics. |
| Select NOT EXISTS predicate | 159,63 μs | 1.847,38 μs | 1.687,75 μs | 91,36% | :white_check_mark: | Complex query benchmark using NOT EXISTS with a correlated subquery. |
| Select NOT IN subquery | 185,56 μs | 1.986,18 μs | 1.800,62 μs | 90,66% | :white_check_mark: | Complex query benchmark using a NOT IN sub-select predicate. |
| Select scalar CASE matrix | 407,27 μs | 2.765,53 μs | 2.358,26 μs | 85,27% | :white_check_mark: | Complex query benchmark combining scalar subqueries and CASE expressions. |
| Select scalar subquery | 79,70 μs | 2.443,15 μs | 2.363,45 μs | 96,74% | :white_check_mark: | Complex query benchmark using a scalar sub-select. |
| UNION ALL projection | 91,62 μs | 2.420,83 μs | 2.329,21 μs | 96,22% | :white_check_mark: | Complex comparison benchmark for UNION ALL projections. |
| UNION projection | 323,63 μs | 1.299,40 μs | 975,77 μs | 75,09% | :white_check_mark: | Complex query benchmark for UNION over compatible projections. |
| Window FIRST_VALUE and LAST_VALUE | 208,68 μs | 1.410,82 μs | 1.202,14 μs | 85,21% | :white_check_mark: | Backlog benchmark for first/last value window functions. |
| Window LAG | 187,75 μs | 1.257,51 μs | 1.069,76 μs | 85,07% | :white_check_mark: | Backlog benchmark for LAG/analytic window processing. |
| Window LEAD | 188,04 μs | 1.252,72 μs | 1.064,68 μs | 84,99% | :white_check_mark: | Backlog benchmark for LEAD/analytic window processing. |
| Window NTH_VALUE | 145,02 μs | 2.049,52 μs | 1.904,50 μs | 92,92% | :white_check_mark: | Backlog benchmark for NTH_VALUE window function. |
| Window NTILE | 267,08 μs | 1.659,35 μs | 1.392,27 μs | 83,9% | :white_check_mark: | Backlog benchmark for NTILE distribution windows. |
| Window PERCENT_RANK and CUME_DIST | 304,48 μs | 1.955,63 μs | 1.651,15 μs | 84,43% | :white_check_mark: | Backlog benchmark for percentile distribution windows. |
| Window RANK and DENSE_RANK | 355,08 μs | 2.076,74 μs | 1.721,66 μs | 82,9% | :white_check_mark: | Backlog benchmark for ranking window functions. |
| Window ROW_NUMBER | 180,85 μs | 1.396,18 μs | 1.215,33 μs | 87,05% | :white_check_mark: | Backlog benchmark for ROW_NUMBER window function. |
| **Batch** |  |  |  |  |  |  |
| Batch insert 10 | 369,38 μs | 10.813,20 μs | 10.443,81 μs | 96,58% | :white_check_mark: | Multi-statement / runner-oriented batch insert scenario. |
| Batch insert 100 | 1.898,61 μs | 12.728,18 μs | 10.829,56 μs | 85,08% | :white_check_mark: | Multi-statement / runner-oriented batch insert 100 scenario. |
| Batch mixed read/write | 308,90 μs | 13.797,67 μs | 13.488,77 μs | 97,76% | :white_check_mark: | Mixed DML and query batch flow closer to real application scripts. |
| Batch non-query | 384,14 μs | 9.935,41 μs | 9.551,27 μs | 96,13% | :white_check_mark: | Benchmark for pure non-query batch execution. |
| Batch reader multi-result | 195,26 μs | 8.855,99 μs | 8.660,73 μs | 97,8% | :white_check_mark: | ExecuteReader and multi-result batch flow. |
| Batch scalar | 204,21 μs | 16.264,41 μs | 16.060,20 μs | 98,74% | :white_check_mark: | Multi-statement scalar pipeline benchmark. |
| Batch transaction control | 149,99 μs | 16.313,53 μs | 16.163,54 μs | 99,08% | :white_check_mark: | Batch flow with BEGIN/COMMIT/ROLLBACK or equivalent transaction control. |
| Insert batch 10 | 668,22 μs | 68.348,79 μs | 67.680,56 μs | 99,02% | :white_check_mark: | New benchmark for smaller batch size to complement InsertBatch100. |
| Insert batch 100 | 7.006,97 μs | 658.773,43 μs | 651.766,46 μs | 98,94% | :white_check_mark: | Measures the insertion of one hundred rows in a sequential batch workload. |
| Insert batch 100 parallel | 19.263,21 μs | 6.334.044,30 μs | 6.314.781,09 μs | 99,7% | :white_check_mark: | Priority benchmark to measure concurrent batch insert throughput. |
| Parse multi-statement batch | 1,05 μs | N/A | - | - | - | Parser benchmark for multi-statement scripts and batch splitting. |
| Row count in batch | 140,29 μs | 8.918,02 μs | 8.777,73 μs | 98,43% | :white_check_mark: | Rowcount tracking across batch statements. |
| **Core** |  |  |  |  |  |  |
| Connection open | 41,76 μs | 70.463,60 μs | 70.421,84 μs | 99,94% | :white_check_mark: | Measures the overhead to create and open a fresh provider connection. |
| Delete by PK | 93,36 μs | 14.826,28 μs | 14.732,91 μs | 99,37% | :white_check_mark: | Measures deleting one row identified by primary key. |
| Insert custom start id | 525,63 μs | 48.813,52 μs | 48.287,89 μs | 98,92% | :white_check_mark: | Measures inserting rows starting from a custom id. |
| Insert single row | 58,08 μs | 8.887,09 μs | 8.829,01 μs | 99,35% | :white_check_mark: | Measures a single-row insert path end-to-end. |
| Parameter insert single | 52,90 μs | 6.995,60 μs | 6.942,70 μs | 99,24% | :white_check_mark: | Benchmark for binding parameters in a single-row INSERT. |
| Parameter projection | 308,32 μs | 1.279,06 μs | 970,74 μs | 75,89% | :white_check_mark: | Benchmark for binding a broad set of parameter types in a scalar projection. |
| Row count after insert | 78,19 μs | 10.023,77 μs | 9.945,58 μs | 99,22% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-insert tracking. |
| Row count after select | 47,14 μs | 2.351,48 μs | 2.304,34 μs | 98% | :white_check_mark: | FOUND_ROWS()/rowcount-style post-select tracking. |
| Row count after update | 219,61 μs | 9.809,00 μs | 9.589,39 μs | 97,76% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-update tracking. |
| Select by PK | 54,09 μs | 1.808,65 μs | 1.754,56 μs | 97,01% | :white_check_mark: | Measures point lookup by primary key. |
| Select join | 320,46 μs | 1.329,67 μs | 1.009,21 μs | 75,9% | :white_check_mark: | Measures a representative joined read query across benchmark tables. |
| Sequence next value | 43,17 μs | 1.778,00 μs | 1.734,84 μs | 97,57% | :white_check_mark: | Measures obtaining the next value from a database sequence or equivalent. |
| Stored procedure call | 14,94 μs | N/A | - | - | - | Benchmark for calling a registered stored procedure in the mock runtime. |
| Update by PK | 192,87 μs | 21.319,77 μs | 21.126,90 μs | 99,1% | :white_check_mark: | Measures updating one row identified by primary key. |
| Upsert | 275,07 μs | 9.669,25 μs | 9.394,18 μs | 97,16% | :white_check_mark: | Measures the provider-specific upsert path. |
| **Dialect** |  |  |  |  |  |  |
| Parse string aggregate within group | 0,48 μs | N/A | - | - | - | Parser benchmark for ordered-set aggregate syntax. |
| String aggregate | 391,46 μs | 2.227,68 μs | 1.836,21 μs | 82,43% | :white_check_mark: | Measures provider string aggregation with default ordering/shape. |
| String aggregate custom separator | 235,23 μs | 1.194,51 μs | 959,27 μs | 80,31% | :white_check_mark: | Aggregate concatenation with custom separator benchmark. |
| String aggregate distinct | 181,75 μs | 1.343,95 μs | 1.162,21 μs | 86,48% | :white_check_mark: | DISTINCT aggregate concatenation benchmark. |
| String aggregate large group | 399,87 μs | 1.766,77 μs | 1.366,90 μs | 77,37% | :white_check_mark: | Large-group concatenation benchmark to stress aggregation engine. |
| String aggregate ordered | 275,56 μs | 1.924,89 μs | 1.649,33 μs | 85,68% | :white_check_mark: | Ordered STRING_AGG / GROUP_CONCAT / LISTAGG benchmark. |
| **Json** |  |  |  |  |  |  |
| JSON insert cast | 20,23 μs | 1.324,97 μs | 1.304,73 μs | 98,47% | :white_check_mark: | JSON insert/extract flow including type coercion and cast overhead. |
| JSON path read | 31,03 μs | 1.592,88 μs | 1.561,85 μs | 98,05% | :white_check_mark: | Path-oriented JSON extraction with nested traversal. |
| JSON scalar read | 19,50 μs | 1.737,77 μs | 1.718,28 μs | 98,88% | :white_check_mark: | JSON_VALUE / JSON_EXTRACT / operator-based scalar access. |
| Parse JSON extract | 0,51 μs | N/A | - | - | - | Parser benchmark for JSON path extraction expressions. |
| **Setup** |  |  |  |  |  |  |
| Create schema | 118,71 μs | 48.921,70 μs | 48.802,99 μs | 99,76% | :white_check_mark: | Measures the cost to create the base benchmark schema and required objects. |
| Create table with FK | 196,70 μs | 95.191,65 μs | 94.994,95 μs | 99,79% | :white_check_mark: | Measures the cost to create the benchmark users and orders tables with a foreign-key relationship. |
| Create table with FK insert | 692,72 μs | 454.988,70 μs | 454.295,98 μs | 99,85% | :white_check_mark: | Measures the cost to create the foreign-key tables and insert a referenced row. |
| Drop table | 803,71 μs | 58.328,89 μs | 57.525,19 μs | 98,62% | :white_check_mark: | Measures the cost to drop the benchmark users table created by the DDL workflow. |
| **Temporal** |  |  |  |  |  |  |
| Date scalar | 10,91 μs | 1.521,16 μs | 1.510,25 μs | 99,28% | :white_check_mark: | Measures a representative scalar date/time expression. |
| Temporal current timestamp | 10,80 μs | 1.226,97 μs | 1.216,17 μs | 99,12% | :white_check_mark: | CURRENT_TIMESTAMP / NOW / GETDATE / SYSTIMESTAMP benchmark. |
| Temporal DATEADD | 94,53 μs | 1.287,42 μs | 1.192,90 μs | 92,66% | :white_check_mark: | DATEADD / DATE_ADD / TIMESTAMPADD cross-dialect benchmark. |
| Temporal NOW in ORDER BY | 88,69 μs | 1.717,93 μs | 1.629,24 μs | 94,84% | :white_check_mark: | Sort/order benchmark involving current time expressions. |
| Temporal NOW in WHERE | 26,12 μs | 1.342,36 μs | 1.316,24 μs | 98,05% | :white_check_mark: | Predicate evaluation with current time function. |
| **Transactions** |  |  |  |  |  |  |
| Nested savepoint flow | 338,07 μs | 19.929,35 μs | 19.591,27 μs | 98,3% | :white_check_mark: | Benchmark for nested savepoint orchestration in realistic transactional flows. |
| Release savepoint | 0,01 μs | 0,01 μs | 0,00 μs | -71,43% | :x: | Benchmark for RELEASE SAVEPOINT handling. |
| Rollback to savepoint | 160,69 μs | 15.958,57 μs | 15.797,88 μs | 98,99% | :white_check_mark: | Benchmark for rollback-to-savepoint and snapshot restoration. |
| Savepoint create | 2,69 μs | 2.497,43 μs | 2.494,74 μs | 99,89% | :white_check_mark: | Benchmark for SAVEPOINT creation cost and transaction state tracking. |
| Transaction commit | 182,04 μs | 13.144,77 μs | 12.962,74 μs | 98,62% | :white_check_mark: | Measures transaction commit overhead for a small write workload. |
| Transaction rollback | 76,78 μs | 8.179,66 μs | 8.102,89 μs | 99,06% | :white_check_mark: | Measures transaction rollback overhead for a small write workload. |

Source files:
- ./../../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Oracle_DbSqlLikeMem_Benchmarks-report.html
- ./../../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Oracle_Testcontainers_Benchmarks-report.html

## PostgreSQL / Npgsql

| Feature | DbSqlLikeMem | Testcontainers | Diff | Percent | Result | Description |
|---|---:|---:|---:|---:|:---:|:---:|
| **AdvancedQuery** |  |  |  |  |  |  |
| Cross apply projection | 420,06 μs | 1.030,26 μs | 610,20 μs | 59,23% | :white_check_mark: | Complex query benchmark using CROSS APPLY or LATERAL semantics. |
| CTE simple | 192,73 μs | 2.087,69 μs | 1.894,96 μs | 90,77% | :white_check_mark: | Backlog benchmark for common table expressions. |
| Distinct projection | 120,62 μs | 1.448,73 μs | 1.328,10 μs | 91,67% | :white_check_mark: | Complex comparison benchmark for DISTINCT projection and deduplication. |
| Group by HAVING | 244,12 μs | 2.124,90 μs | 1.880,78 μs | 88,51% | :white_check_mark: | Complex comparison benchmark for grouped aggregates with HAVING. |
| Merge basic | 140,41 μs | 12.833,20 μs | 12.692,79 μs | 98,91% | :white_check_mark: | Backlog benchmark for MERGE-based upsert flows. |
| Multi-join aggregate | 158,86 μs | 1.429,22 μs | 1.270,36 μs | 88,89% | :white_check_mark: | Complex comparison benchmark for multi-join aggregate workloads. |
| Outer apply projection | 222,60 μs | 1.438,08 μs | 1.215,49 μs | 84,52% | :white_check_mark: | Complex query benchmark using OUTER APPLY or LEFT LATERAL semantics. |
| Paged name projection | 83,83 μs | 954,78 μs | 870,95 μs | 91,22% | :white_check_mark: | Complex query benchmark for ordered pagination across dialects. |
| Parse auto-dialect TOP/LIMIT/FETCH | 0,75 μs | N/A | - | - | - | Parser benchmark for automatic pagination dialect adaptation. |
| Parse complex join | 1,03 μs | N/A | - | - | - | Parser-focused benchmark for larger join trees and predicates. |
| Parse insert returning | 0,47 μs | N/A | - | - | - | Parser benchmark for INSERT ... RETURNING flows. |
| Parse on conflict do update | 0,93 μs | N/A | - | - | - | Parser benchmark for PostgreSQL/SQLite style UPSERT syntax handling. |
| Parse simple select | 0,33 μs | N/A | - | - | - | Parser-focused benchmark to isolate simple SELECT parsing cost. |
| Partition pruning select | 201,23 μs | N/A | - | - | - | Backlog benchmark for partition-pruned read paths. |
| Pivot count | N/A | N/A | - | - | - | Backlog benchmark for PIVOT/UNPIVOT style transformation. |
| Returning insert | 92,70 μs | 5.090,32 μs | 4.997,63 μs | 98,18% | :white_check_mark: | INSERT ... RETURNING / OUTPUT benchmark. |
| Returning update | 292,81 μs | 16.496,29 μs | 16.203,48 μs | 98,23% | :white_check_mark: | UPDATE ... RETURNING / OUTPUT benchmark. |
| Select BETWEEN LIKE ORDER BY | 154,86 μs | 2.339,78 μs | 2.184,91 μs | 93,38% | :white_check_mark: | Combined predicate and ordering benchmark using BETWEEN, LIKE, and ORDER BY. |
| Select correlated count | 274,56 μs | 2.389,06 μs | 2.114,50 μs | 88,51% | :white_check_mark: | Complex comparison benchmark for correlated subquery aggregation. |
| Select EXISTS predicate | 119,01 μs | 2.654,24 μs | 2.535,22 μs | 95,52% | :white_check_mark: | Complex comparison benchmark for EXISTS subqueries over users/orders datasets. |
| Select IN subquery | 218,43 μs | 1.171,35 μs | 952,92 μs | 81,35% | :white_check_mark: | Complex query benchmark using an IN sub-select predicate. |
| Select LEFT JOIN anti-join | 193,47 μs | 1.259,63 μs | 1.066,15 μs | 84,64% | :white_check_mark: | Complex query benchmark using LEFT JOIN ... IS NULL anti-join semantics. |
| Select NOT EXISTS predicate | 123,34 μs | 1.105,30 μs | 981,97 μs | 88,84% | :white_check_mark: | Complex query benchmark using NOT EXISTS with a correlated subquery. |
| Select NOT IN subquery | 132,84 μs | 1.293,61 μs | 1.160,77 μs | 89,73% | :white_check_mark: | Complex query benchmark using a NOT IN sub-select predicate. |
| Select scalar CASE matrix | 291,15 μs | 1.196,15 μs | 905,00 μs | 75,66% | :white_check_mark: | Complex query benchmark combining scalar subqueries and CASE expressions. |
| Select scalar subquery | 84,85 μs | 2.100,52 μs | 2.015,67 μs | 95,96% | :white_check_mark: | Complex query benchmark using a scalar sub-select. |
| UNION ALL projection | 101,53 μs | 1.690,98 μs | 1.589,45 μs | 94% | :white_check_mark: | Complex comparison benchmark for UNION ALL projections. |
| UNION projection | 253,69 μs | 1.105,81 μs | 852,13 μs | 77,06% | :white_check_mark: | Complex query benchmark for UNION over compatible projections. |
| Window FIRST_VALUE and LAST_VALUE | 392,67 μs | 1.326,99 μs | 934,31 μs | 70,41% | :white_check_mark: | Backlog benchmark for first/last value window functions. |
| Window LAG | 138,57 μs | 1.229,12 μs | 1.090,54 μs | 88,73% | :white_check_mark: | Backlog benchmark for LAG/analytic window processing. |
| Window LEAD | 155,68 μs | 1.302,58 μs | 1.146,90 μs | 88,05% | :white_check_mark: | Backlog benchmark for LEAD/analytic window processing. |
| Window NTH_VALUE | 167,07 μs | 974,40 μs | 807,33 μs | 82,85% | :white_check_mark: | Backlog benchmark for NTH_VALUE window function. |
| Window NTILE | 159,23 μs | 1.384,63 μs | 1.225,40 μs | 88,5% | :white_check_mark: | Backlog benchmark for NTILE distribution windows. |
| Window PERCENT_RANK and CUME_DIST | 245,99 μs | 2.747,49 μs | 2.501,51 μs | 91,05% | :white_check_mark: | Backlog benchmark for percentile distribution windows. |
| Window RANK and DENSE_RANK | 209,82 μs | 1.433,28 μs | 1.223,46 μs | 85,36% | :white_check_mark: | Backlog benchmark for ranking window functions. |
| Window ROW_NUMBER | 191,30 μs | 1.112,02 μs | 920,71 μs | 82,8% | :white_check_mark: | Backlog benchmark for ROW_NUMBER window function. |
| **Batch** |  |  |  |  |  |  |
| Batch insert 10 | 676,95 μs | 6.272,46 μs | 5.595,51 μs | 89,21% | :white_check_mark: | Multi-statement / runner-oriented batch insert scenario. |
| Batch insert 100 | 4.641,79 μs | 5.205,21 μs | 563,43 μs | 10,82% | :white_check_mark: | Multi-statement / runner-oriented batch insert 100 scenario. |
| Batch mixed read/write | 233,94 μs | 10.140,30 μs | 9.906,36 μs | 97,69% | :white_check_mark: | Mixed DML and query batch flow closer to real application scripts. |
| Batch non-query | 325,99 μs | 5.697,10 μs | 5.371,11 μs | 94,28% | :white_check_mark: | Benchmark for pure non-query batch execution. |
| Batch reader multi-result | 153,01 μs | 9.533,77 μs | 9.380,76 μs | 98,4% | :white_check_mark: | ExecuteReader and multi-result batch flow. |
| Batch scalar | 306,33 μs | 5.874,22 μs | 5.567,89 μs | 94,79% | :white_check_mark: | Multi-statement scalar pipeline benchmark. |
| Batch transaction control | 387,91 μs | 19.125,70 μs | 18.737,79 μs | 97,97% | :white_check_mark: | Batch flow with BEGIN/COMMIT/ROLLBACK or equivalent transaction control. |
| Insert batch 10 | 781,71 μs | 49.263,49 μs | 48.481,78 μs | 98,41% | :white_check_mark: | New benchmark for smaller batch size to complement InsertBatch100. |
| Insert batch 100 | 8.478,28 μs | 417.042,80 μs | 408.564,52 μs | 97,97% | :white_check_mark: | Measures the insertion of one hundred rows in a sequential batch workload. |
| Insert batch 100 parallel | 21.286,88 μs | 788.432,80 μs | 767.145,92 μs | 97,3% | :white_check_mark: | Priority benchmark to measure concurrent batch insert throughput. |
| Parse multi-statement batch | 0,87 μs | N/A | - | - | - | Parser benchmark for multi-statement scripts and batch splitting. |
| Row count in batch | 311,59 μs | 4.658,58 μs | 4.346,99 μs | 93,31% | :white_check_mark: | Rowcount tracking across batch statements. |
| **Core** |  |  |  |  |  |  |
| Connection open | 39,83 μs | 30.881,72 μs | 30.841,89 μs | 99,87% | :white_check_mark: | Measures the overhead to create and open a fresh provider connection. |
| Delete by PK | 135,18 μs | 8.847,03 μs | 8.711,86 μs | 98,47% | :white_check_mark: | Measures deleting one row identified by primary key. |
| Insert custom start id | 675,84 μs | 30.612,73 μs | 29.936,89 μs | 97,79% | :white_check_mark: | Measures inserting rows starting from a custom id. |
| Insert single row | 71,29 μs | 5.225,76 μs | 5.154,47 μs | 98,64% | :white_check_mark: | Measures a single-row insert path end-to-end. |
| Parameter insert single | 54,69 μs | 4.588,66 μs | 4.533,97 μs | 98,81% | :white_check_mark: | Benchmark for binding parameters in a single-row INSERT. |
| Parameter projection | 252,63 μs | 11.632,55 μs | 11.379,92 μs | 97,83% | :white_check_mark: | Benchmark for binding a broad set of parameter types in a scalar projection. |
| Row count after insert | 123,36 μs | 3.922,21 μs | 3.798,85 μs | 96,85% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-insert tracking. |
| Row count after select | 50,35 μs | 1.051,06 μs | 1.000,71 μs | 95,21% | :white_check_mark: | FOUND_ROWS()/rowcount-style post-select tracking. |
| Row count after update | 216,43 μs | 9.094,23 μs | 8.877,80 μs | 97,62% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-update tracking. |
| Select by PK | 64,88 μs | 1.093,95 μs | 1.029,07 μs | 94,07% | :white_check_mark: | Measures point lookup by primary key. |
| Select join | 122,72 μs | 1.259,05 μs | 1.136,33 μs | 90,25% | :white_check_mark: | Measures a representative joined read query across benchmark tables. |
| Sequence next value | 21,33 μs | 1.387,24 μs | 1.365,91 μs | 98,46% | :white_check_mark: | Measures obtaining the next value from a database sequence or equivalent. |
| Stored procedure call | 9,54 μs | N/A | - | - | - | Benchmark for calling a registered stored procedure in the mock runtime. |
| Update by PK | 240,47 μs | 10.548,69 μs | 10.308,22 μs | 97,72% | :white_check_mark: | Measures updating one row identified by primary key. |
| Upsert | 151,92 μs | 10.710,06 μs | 10.558,14 μs | 98,58% | :white_check_mark: | Measures the provider-specific upsert path. |
| **Dialect** |  |  |  |  |  |  |
| Parse string aggregate within group | 1,23 μs | N/A | - | - | - | Parser benchmark for ordered-set aggregate syntax. |
| String aggregate | 150,05 μs | 2.064,06 μs | 1.914,01 μs | 92,73% | :white_check_mark: | Measures provider string aggregation with default ordering/shape. |
| String aggregate custom separator | 146,18 μs | 1.125,44 μs | 979,26 μs | 87,01% | :white_check_mark: | Aggregate concatenation with custom separator benchmark. |
| String aggregate distinct | 261,93 μs | 1.382,96 μs | 1.121,03 μs | 81,06% | :white_check_mark: | DISTINCT aggregate concatenation benchmark. |
| String aggregate large group | 281,26 μs | 2.365,73 μs | 2.084,47 μs | 88,11% | :white_check_mark: | Large-group concatenation benchmark to stress aggregation engine. |
| String aggregate ordered | 118,41 μs | 904,74 μs | 786,33 μs | 86,91% | :white_check_mark: | Ordered STRING_AGG / GROUP_CONCAT / LISTAGG benchmark. |
| **Json** |  |  |  |  |  |  |
| JSON insert cast | 53,33 μs | 1.236,18 μs | 1.182,85 μs | 95,69% | :white_check_mark: | JSON insert/extract flow including type coercion and cast overhead. |
| JSON path read | 52,00 μs | 1.929,71 μs | 1.877,72 μs | 97,31% | :white_check_mark: | Path-oriented JSON extraction with nested traversal. |
| JSON scalar read | 70,14 μs | 1.277,37 μs | 1.207,23 μs | 94,51% | :white_check_mark: | JSON_VALUE / JSON_EXTRACT / operator-based scalar access. |
| Parse JSON extract | 0,69 μs | N/A | - | - | - | Parser benchmark for JSON path extraction expressions. |
| **Setup** |  |  |  |  |  |  |
| Create schema | 98,61 μs | 18.206,11 μs | 18.107,51 μs | 99,46% | :white_check_mark: | Measures the cost to create the base benchmark schema and required objects. |
| Create table with FK | 238,16 μs | 48.906,79 μs | 48.668,63 μs | 99,51% | :white_check_mark: | Measures the cost to create the benchmark users and orders tables with a foreign-key relationship. |
| Create table with FK insert | 462,36 μs | 42.450,27 μs | 41.987,91 μs | 98,91% | :white_check_mark: | Measures the cost to create the foreign-key tables and insert a referenced row. |
| Drop table | 118,33 μs | 18.269,16 μs | 18.150,84 μs | 99,35% | :white_check_mark: | Measures the cost to drop the benchmark users table created by the DDL workflow. |
| **Temporal** |  |  |  |  |  |  |
| Date scalar | 5,54 μs | 874,30 μs | 868,76 μs | 99,37% | :white_check_mark: | Measures a representative scalar date/time expression. |
| Temporal current timestamp | 9,47 μs | 2.865,11 μs | 2.855,64 μs | 99,67% | :white_check_mark: | CURRENT_TIMESTAMP / NOW / GETDATE / SYSTIMESTAMP benchmark. |
| Temporal DATEADD | 35,64 μs | 1.374,60 μs | 1.338,96 μs | 97,41% | :white_check_mark: | DATEADD / DATE_ADD / TIMESTAMPADD cross-dialect benchmark. |
| Temporal NOW in ORDER BY | 52,62 μs | 1.016,69 μs | 964,08 μs | 94,82% | :white_check_mark: | Sort/order benchmark involving current time expressions. |
| Temporal NOW in WHERE | 33,38 μs | 2.329,24 μs | 2.295,86 μs | 98,57% | :white_check_mark: | Predicate evaluation with current time function. |
| **Transactions** |  |  |  |  |  |  |
| Nested savepoint flow | 391,05 μs | 32.710,94 μs | 32.319,89 μs | 98,8% | :white_check_mark: | Benchmark for nested savepoint orchestration in realistic transactional flows. |
| Release savepoint | 6,26 μs | 2.143,20 μs | 2.136,94 μs | 99,71% | :white_check_mark: | Benchmark for RELEASE SAVEPOINT handling. |
| Rollback to savepoint | 190,62 μs | 18.393,93 μs | 18.203,31 μs | 98,96% | :white_check_mark: | Benchmark for rollback-to-savepoint and snapshot restoration. |
| Savepoint create | 1,94 μs | 1.927,83 μs | 1.925,89 μs | 99,9% | :white_check_mark: | Benchmark for SAVEPOINT creation cost and transaction state tracking. |
| Transaction commit | 227,59 μs | 9.758,42 μs | 9.530,83 μs | 97,67% | :white_check_mark: | Measures transaction commit overhead for a small write workload. |
| Transaction rollback | 52,07 μs | 5.053,66 μs | 5.001,59 μs | 98,97% | :white_check_mark: | Measures transaction rollback overhead for a small write workload. |

Source files:
- ./../../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Npgsql_DbSqlLikeMem_Benchmarks-report.html
- ./../../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Npgsql_Testcontainers_Benchmarks-report.html

## SQLite

| Feature | DbSqlLikeMem | Native | Diff | Percent | Result | Description |
|---|---:|---:|---:|---:|:---:|:---:|
| **AdvancedQuery** |  |  |  |  |  |  |
| Cross apply projection | N/A | N/A | - | - | - | Complex query benchmark using CROSS APPLY or LATERAL semantics. |
| CTE simple | 112,46 μs | 6,96 μs | -105,50 μs | -1514,95% | :x: | Backlog benchmark for common table expressions. |
| Distinct projection | 68,39 μs | 10,20 μs | -58,19 μs | -570,39% | :x: | Complex comparison benchmark for DISTINCT projection and deduplication. |
| Group by HAVING | 330,25 μs | 11,29 μs | -318,97 μs | -2825,83% | :x: | Complex comparison benchmark for grouped aggregates with HAVING. |
| Merge basic | N/A | N/A | - | - | - | Backlog benchmark for MERGE-based upsert flows. |
| Multi-join aggregate | 314,69 μs | 11,00 μs | -303,69 μs | -2760,85% | :x: | Complex comparison benchmark for multi-join aggregate workloads. |
| Outer apply projection | N/A | N/A | - | - | - | Complex query benchmark using OUTER APPLY or LEFT LATERAL semantics. |
| Paged name projection | 94,31 μs | 8,56 μs | -85,74 μs | -1001,41% | :x: | Complex query benchmark for ordered pagination across dialects. |
| Parse auto-dialect TOP/LIMIT/FETCH | 0,55 μs | N/A | - | - | - | Parser benchmark for automatic pagination dialect adaptation. |
| Parse complex join | 1,38 μs | N/A | - | - | - | Parser-focused benchmark for larger join trees and predicates. |
| Parse insert returning | 0,63 μs | N/A | - | - | - | Parser benchmark for INSERT ... RETURNING flows. |
| Parse on conflict do update | 0,79 μs | N/A | - | - | - | Parser benchmark for PostgreSQL/SQLite style UPSERT syntax handling. |
| Parse simple select | 0,38 μs | N/A | - | - | - | Parser-focused benchmark to isolate simple SELECT parsing cost. |
| Partition pruning select | 310,77 μs | N/A | - | - | - | Backlog benchmark for partition-pruned read paths. |
| Pivot count | N/A | N/A | - | - | - | Backlog benchmark for PIVOT/UNPIVOT style transformation. |
| Returning insert | 63,43 μs | 66,37 μs | 2,94 μs | 4,43% | :white_check_mark: | INSERT ... RETURNING / OUTPUT benchmark. |
| Returning update | 258,35 μs | 15,32 μs | -243,03 μs | -1586,35% | :x: | UPDATE ... RETURNING / OUTPUT benchmark. |
| Select BETWEEN LIKE ORDER BY | 89,55 μs | 11,97 μs | -77,58 μs | -647,85% | :x: | Combined predicate and ordering benchmark using BETWEEN, LIKE, and ORDER BY. |
| Select correlated count | 105,90 μs | 7,01 μs | -98,89 μs | -1410,46% | :x: | Complex comparison benchmark for correlated subquery aggregation. |
| Select EXISTS predicate | 94,60 μs | 8,28 μs | -86,32 μs | -1042,71% | :x: | Complex comparison benchmark for EXISTS subqueries over users/orders datasets. |
| Select IN subquery | 184,66 μs | 18,47 μs | -166,18 μs | -899,56% | :x: | Complex query benchmark using an IN sub-select predicate. |
| Select LEFT JOIN anti-join | 227,99 μs | 8,87 μs | -219,11 μs | -2469,31% | :x: | Complex query benchmark using LEFT JOIN ... IS NULL anti-join semantics. |
| Select NOT EXISTS predicate | 118,99 μs | 9,61 μs | -109,37 μs | -1137,71% | :x: | Complex query benchmark using NOT EXISTS with a correlated subquery. |
| Select NOT IN subquery | 179,50 μs | 9,29 μs | -170,21 μs | -1831,69% | :x: | Complex query benchmark using a NOT IN sub-select predicate. |
| Select scalar CASE matrix | 322,58 μs | 31,53 μs | -291,05 μs | -923,04% | :x: | Complex query benchmark combining scalar subqueries and CASE expressions. |
| Select scalar subquery | 37,56 μs | 7,12 μs | -30,44 μs | -427,68% | :x: | Complex query benchmark using a scalar sub-select. |
| UNION ALL projection | 88,10 μs | 7,56 μs | -80,55 μs | -1066,09% | :x: | Complex comparison benchmark for UNION ALL projections. |
| UNION projection | 145,08 μs | 18,13 μs | -126,95 μs | -700,19% | :x: | Complex query benchmark for UNION over compatible projections. |
| Window FIRST_VALUE and LAST_VALUE | 232,32 μs | 29,66 μs | -202,66 μs | -683,25% | :x: | Backlog benchmark for first/last value window functions. |
| Window LAG | 76,20 μs | 23,11 μs | -53,09 μs | -229,68% | :x: | Backlog benchmark for LAG/analytic window processing. |
| Window LEAD | 181,22 μs | 18,84 μs | -162,39 μs | -862,1% | :x: | Backlog benchmark for LEAD/analytic window processing. |
| Window NTH_VALUE | 141,19 μs | 22,28 μs | -118,91 μs | -533,8% | :x: | Backlog benchmark for NTH_VALUE window function. |
| Window NTILE | 90,50 μs | 50,67 μs | -39,83 μs | -78,62% | :x: | Backlog benchmark for NTILE distribution windows. |
| Window PERCENT_RANK and CUME_DIST | 195,53 μs | 59,15 μs | -136,39 μs | -230,59% | :x: | Backlog benchmark for percentile distribution windows. |
| Window RANK and DENSE_RANK | 187,33 μs | 73,34 μs | -113,99 μs | -155,43% | :x: | Backlog benchmark for ranking window functions. |
| Window ROW_NUMBER | 79,75 μs | 18,03 μs | -61,71 μs | -342,2% | :x: | Backlog benchmark for ROW_NUMBER window function. |
| **Batch** |  |  |  |  |  |  |
| Batch insert 10 | 399,17 μs | 38,10 μs | -361,07 μs | -947,8% | :x: | Multi-statement / runner-oriented batch insert scenario. |
| Batch insert 100 | 5.617,00 μs | 291,88 μs | -5.325,12 μs | -1824,39% | :x: | Multi-statement / runner-oriented batch insert 100 scenario. |
| Batch mixed read/write | 345,35 μs | 33,40 μs | -311,95 μs | -934,04% | :x: | Mixed DML and query batch flow closer to real application scripts. |
| Batch non-query | 358,49 μs | 33,33 μs | -325,16 μs | -975,62% | :x: | Benchmark for pure non-query batch execution. |
| Batch reader multi-result | 193,34 μs | 30,35 μs | -162,99 μs | -537,02% | :x: | ExecuteReader and multi-result batch flow. |
| Batch scalar | 187,90 μs | 26,66 μs | -161,24 μs | -604,76% | :x: | Multi-statement scalar pipeline benchmark. |
| Batch transaction control | 128,89 μs | 31,56 μs | -97,34 μs | -308,46% | :x: | Batch flow with BEGIN/COMMIT/ROLLBACK or equivalent transaction control. |
| Insert batch 10 | 848,30 μs | 420,11 μs | -428,19 μs | -101,92% | :x: | New benchmark for smaller batch size to complement InsertBatch100. |
| Insert batch 100 | 10.137,01 μs | 2.164,00 μs | -7.973,02 μs | -368,44% | :x: | Measures the insertion of one hundred rows in a sequential batch workload. |
| Insert batch 100 parallel | 12.409,04 μs | 20.343,06 μs | 7.934,03 μs | 39% | :white_check_mark: | Priority benchmark to measure concurrent batch insert throughput. |
| Parse multi-statement batch | 1,01 μs | N/A | - | - | - | Parser benchmark for multi-statement scripts and batch splitting. |
| Row count in batch | 118,67 μs | 25,04 μs | -93,62 μs | -373,86% | :x: | Rowcount tracking across batch statements. |
| **Core** |  |  |  |  |  |  |
| Connection open | 64,00 μs | 19,54 μs | -44,46 μs | -227,55% | :x: | Measures the overhead to create and open a fresh provider connection. |
| Delete by PK | 105,24 μs | 27,63 μs | -77,60 μs | -280,81% | :x: | Measures deleting one row identified by primary key. |
| Insert custom start id | 687,55 μs | 45,82 μs | -641,74 μs | -1400,66% | :x: | Measures inserting rows starting from a custom id. |
| Insert single row | 74,09 μs | 98,95 μs | 24,85 μs | 25,12% | :white_check_mark: | Measures a single-row insert path end-to-end. |
| Parameter insert single | 39,99 μs | 7,52 μs | -32,47 μs | -431,84% | :x: | Benchmark for binding parameters in a single-row INSERT. |
| Parameter projection | 406,26 μs | 27,73 μs | -378,53 μs | -1365,04% | :x: | Benchmark for binding a broad set of parameter types in a scalar projection. |
| Row count after insert | 80,32 μs | 14,79 μs | -65,53 μs | -443,14% | :x: | ROWCOUNT/ROW_COUNT/CHANGES style post-insert tracking. |
| Row count after select | 51,73 μs | 13,25 μs | -38,49 μs | -290,48% | :x: | FOUND_ROWS()/rowcount-style post-select tracking. |
| Row count after update | 155,60 μs | 19,44 μs | -136,17 μs | -700,64% | :x: | ROWCOUNT/ROW_COUNT/CHANGES style post-update tracking. |
| Select by PK | 39,81 μs | 4,02 μs | -35,79 μs | -890,23% | :x: | Measures point lookup by primary key. |
| Select join | 121,64 μs | 13,20 μs | -108,44 μs | -821,58% | :x: | Measures a representative joined read query across benchmark tables. |
| Sequence next value | N/A | N/A | - | - | - | Measures obtaining the next value from a database sequence or equivalent. |
| Stored procedure call | 51,88 μs | N/A | - | - | - | Benchmark for calling a registered stored procedure in the mock runtime. |
| Update by PK | 150,74 μs | 21,05 μs | -129,69 μs | -616,09% | :x: | Measures updating one row identified by primary key. |
| Upsert | 181,16 μs | 16,88 μs | -164,27 μs | -972,97% | :x: | Measures the provider-specific upsert path. |
| **Dialect** |  |  |  |  |  |  |
| Parse string aggregate within group | 1,04 μs | N/A | - | - | - | Parser benchmark for ordered-set aggregate syntax. |
| String aggregate | 108,55 μs | 11,66 μs | -96,88 μs | -830,56% | :x: | Measures provider string aggregation with default ordering/shape. |
| String aggregate custom separator | 88,23 μs | 7,92 μs | -80,31 μs | -1014,62% | :x: | Aggregate concatenation with custom separator benchmark. |
| String aggregate distinct | 77,39 μs | 8,72 μs | -68,68 μs | -787,89% | :x: | DISTINCT aggregate concatenation benchmark. |
| String aggregate large group | 284,17 μs | 38,40 μs | -245,77 μs | -639,97% | :x: | Large-group concatenation benchmark to stress aggregation engine. |
| String aggregate ordered | 111,10 μs | 8,59 μs | -102,51 μs | -1193,22% | :x: | Ordered STRING_AGG / GROUP_CONCAT / LISTAGG benchmark. |
| **Json** |  |  |  |  |  |  |
| JSON insert cast | 28,80 μs | 4,47 μs | -24,33 μs | -544,6% | :x: | JSON insert/extract flow including type coercion and cast overhead. |
| JSON path read | 25,06 μs | 3,39 μs | -21,67 μs | -639,4% | :x: | Path-oriented JSON extraction with nested traversal. |
| JSON scalar read | 20,54 μs | 6,83 μs | -13,71 μs | -200,72% | :x: | JSON_VALUE / JSON_EXTRACT / operator-based scalar access. |
| Parse JSON extract | 0,53 μs | N/A | - | - | - | Parser benchmark for JSON path extraction expressions. |
| **Setup** |  |  |  |  |  |  |
| Create schema | 69,56 μs | 65,88 μs | -3,69 μs | -5,6% | :x: | Measures the cost to create the base benchmark schema and required objects. |
| Create table with FK | 131,71 μs | 405,74 μs | 274,03 μs | 67,54% | :white_check_mark: | Measures the cost to create the benchmark users and orders tables with a foreign-key relationship. |
| Create table with FK insert | 765,97 μs | 260,53 μs | -505,44 μs | -194% | :x: | Measures the cost to create the foreign-key tables and insert a referenced row. |
| Drop table | 139,33 μs | 81,65 μs | -57,68 μs | -70,65% | :x: | Measures the cost to drop the benchmark users table created by the DDL workflow. |
| **Temporal** |  |  |  |  |  |  |
| Date scalar | 5,22 μs | 3,66 μs | -1,56 μs | -42,81% | :x: | Measures a representative scalar date/time expression. |
| Temporal current timestamp | 5,25 μs | 4,31 μs | -0,94 μs | -21,71% | :x: | CURRENT_TIMESTAMP / NOW / GETDATE / SYSTIMESTAMP benchmark. |
| Temporal DATEADD | 21,25 μs | 5,93 μs | -15,33 μs | -258,65% | :x: | DATEADD / DATE_ADD / TIMESTAMPADD cross-dialect benchmark. |
| Temporal NOW in ORDER BY | 73,03 μs | 11,75 μs | -61,28 μs | -521,58% | :x: | Sort/order benchmark involving current time expressions. |
| Temporal NOW in WHERE | 20,09 μs | 4,33 μs | -15,76 μs | -364,06% | :x: | Predicate evaluation with current time function. |
| **Transactions** |  |  |  |  |  |  |
| Nested savepoint flow | 235,77 μs | 59,83 μs | -175,94 μs | -294,06% | :x: | Benchmark for nested savepoint orchestration in realistic transactional flows. |
| Release savepoint | 4,41 μs | 7,46 μs | 3,05 μs | 40,88% | :white_check_mark: | Benchmark for RELEASE SAVEPOINT handling. |
| Rollback to savepoint | 174,41 μs | 41,15 μs | -133,26 μs | -323,82% | :x: | Benchmark for rollback-to-savepoint and snapshot restoration. |
| Savepoint create | 2,38 μs | 8,42 μs | 6,03 μs | 71,67% | :white_check_mark: | Benchmark for SAVEPOINT creation cost and transaction state tracking. |
| Transaction commit | 72,92 μs | 25,57 μs | -47,35 μs | -185,19% | :x: | Measures transaction commit overhead for a small write workload. |
| Transaction rollback | 77,87 μs | 19,05 μs | -58,82 μs | -308,81% | :x: | Measures transaction rollback overhead for a small write workload. |

Source files:
- ./../../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Sqlite_DbSqlLikeMem_Benchmarks-report.html
- ./../../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Sqlite_Native_Benchmarks-report.html

## Firebird

| Feature | DbSqlLikeMem | External | Diff | Percent | Result | Description |
|---|---:|---:|---:|---:|:---:|:---:|
| **AdvancedQuery** |  |  |  |  |  |  |
| Cross apply projection | N/A | N/A | - | - | - | Complex query benchmark using CROSS APPLY or LATERAL semantics. |
| CTE simple | 144,11 μs | N/A | - | - | - | Backlog benchmark for common table expressions. |
| Distinct projection | 77,31 μs | N/A | - | - | - | Complex comparison benchmark for DISTINCT projection and deduplication. |
| Group by HAVING | 379,79 μs | N/A | - | - | - | Complex comparison benchmark for grouped aggregates with HAVING. |
| Merge basic | N/A | N/A | - | - | - | Backlog benchmark for MERGE-based upsert flows. |
| Multi-join aggregate | 199,24 μs | N/A | - | - | - | Complex comparison benchmark for multi-join aggregate workloads. |
| Outer apply projection | N/A | N/A | - | - | - | Complex query benchmark using OUTER APPLY or LEFT LATERAL semantics. |
| Paged name projection | 98,72 μs | N/A | - | - | - | Complex query benchmark for ordered pagination across dialects. |
| Parse auto-dialect TOP/LIMIT/FETCH | 0,53 μs | N/A | - | - | - | Parser benchmark for automatic pagination dialect adaptation. |
| Parse complex join | 1,39 μs | N/A | - | - | - | Parser-focused benchmark for larger join trees and predicates. |
| Parse insert returning | 0,66 μs | N/A | - | - | - | Parser benchmark for INSERT ... RETURNING flows. |
| Parse on conflict do update | 1,03 μs | N/A | - | - | - | Parser benchmark for PostgreSQL/SQLite style UPSERT syntax handling. |
| Parse simple select | 0,40 μs | N/A | - | - | - | Parser-focused benchmark to isolate simple SELECT parsing cost. |
| Partition pruning select | 139,59 μs | N/A | - | - | - | Backlog benchmark for partition-pruned read paths. |
| Pivot count | N/A | N/A | - | - | - | Backlog benchmark for PIVOT/UNPIVOT style transformation. |
| Returning insert | 62,09 μs | N/A | - | - | - | INSERT ... RETURNING / OUTPUT benchmark. |
| Returning update | 285,48 μs | N/A | - | - | - | UPDATE ... RETURNING / OUTPUT benchmark. |
| Select BETWEEN LIKE ORDER BY | 164,31 μs | N/A | - | - | - | Combined predicate and ordering benchmark using BETWEEN, LIKE, and ORDER BY. |
| Select correlated count | 156,34 μs | N/A | - | - | - | Complex comparison benchmark for correlated subquery aggregation. |
| Select EXISTS predicate | 88,05 μs | N/A | - | - | - | Complex comparison benchmark for EXISTS subqueries over users/orders datasets. |
| Select IN subquery | 184,79 μs | N/A | - | - | - | Complex query benchmark using an IN sub-select predicate. |
| Select LEFT JOIN anti-join | 171,44 μs | N/A | - | - | - | Complex query benchmark using LEFT JOIN ... IS NULL anti-join semantics. |
| Select NOT EXISTS predicate | 109,07 μs | N/A | - | - | - | Complex query benchmark using NOT EXISTS with a correlated subquery. |
| Select NOT IN subquery | 171,61 μs | N/A | - | - | - | Complex query benchmark using a NOT IN sub-select predicate. |
| Select scalar CASE matrix | 356,46 μs | N/A | - | - | - | Complex query benchmark combining scalar subqueries and CASE expressions. |
| Select scalar subquery | 40,67 μs | N/A | - | - | - | Complex query benchmark using a scalar sub-select. |
| UNION ALL projection | 69,31 μs | N/A | - | - | - | Complex comparison benchmark for UNION ALL projections. |
| UNION projection | 209,30 μs | N/A | - | - | - | Complex query benchmark for UNION over compatible projections. |
| Window FIRST_VALUE and LAST_VALUE | 238,44 μs | N/A | - | - | - | Backlog benchmark for first/last value window functions. |
| Window LAG | 73,17 μs | N/A | - | - | - | Backlog benchmark for LAG/analytic window processing. |
| Window LEAD | 168,33 μs | N/A | - | - | - | Backlog benchmark for LEAD/analytic window processing. |
| Window NTH_VALUE | 155,19 μs | N/A | - | - | - | Backlog benchmark for NTH_VALUE window function. |
| Window NTILE | 200,82 μs | N/A | - | - | - | Backlog benchmark for NTILE distribution windows. |
| Window PERCENT_RANK and CUME_DIST | 618,76 μs | N/A | - | - | - | Backlog benchmark for percentile distribution windows. |
| Window RANK and DENSE_RANK | 159,40 μs | N/A | - | - | - | Backlog benchmark for ranking window functions. |
| Window ROW_NUMBER | 84,32 μs | N/A | - | - | - | Backlog benchmark for ROW_NUMBER window function. |
| **Batch** |  |  |  |  |  |  |
| Batch insert 10 | 737,94 μs | N/A | - | - | - | Multi-statement / runner-oriented batch insert scenario. |
| Batch insert 100 | 3.687,82 μs | N/A | - | - | - | Multi-statement / runner-oriented batch insert 100 scenario. |
| Batch mixed read/write | 309,34 μs | N/A | - | - | - | Mixed DML and query batch flow closer to real application scripts. |
| Batch non-query | 261,87 μs | N/A | - | - | - | Benchmark for pure non-query batch execution. |
| Batch reader multi-result | 206,49 μs | N/A | - | - | - | ExecuteReader and multi-result batch flow. |
| Batch scalar | 127,35 μs | N/A | - | - | - | Multi-statement scalar pipeline benchmark. |
| Batch transaction control | 162,31 μs | N/A | - | - | - | Batch flow with BEGIN/COMMIT/ROLLBACK or equivalent transaction control. |
| Insert batch 10 | 938,36 μs | N/A | - | - | - | New benchmark for smaller batch size to complement InsertBatch100. |
| Insert batch 100 | 10.573,42 μs | N/A | - | - | - | Measures the insertion of one hundred rows in a sequential batch workload. |
| Insert batch 100 parallel | 19.765,16 μs | N/A | - | - | - | Priority benchmark to measure concurrent batch insert throughput. |
| Parse multi-statement batch | 1,27 μs | N/A | - | - | - | Parser benchmark for multi-statement scripts and batch splitting. |
| Row count in batch | 143,11 μs | N/A | - | - | - | Rowcount tracking across batch statements. |
| **Core** |  |  |  |  |  |  |
| Connection open | 45,25 μs | N/A | - | - | - | Measures the overhead to create and open a fresh provider connection. |
| Delete by PK | 123,98 μs | N/A | - | - | - | Measures deleting one row identified by primary key. |
| Insert custom start id | 501,79 μs | N/A | - | - | - | Measures inserting rows starting from a custom id. |
| Insert single row | 66,53 μs | N/A | - | - | - | Measures a single-row insert path end-to-end. |
| Parameter insert single | 33,00 μs | N/A | - | - | - | Benchmark for binding parameters in a single-row INSERT. |
| Parameter projection | 223,16 μs | N/A | - | - | - | Benchmark for binding a broad set of parameter types in a scalar projection. |
| Row count after insert | 100,76 μs | N/A | - | - | - | ROWCOUNT/ROW_COUNT/CHANGES style post-insert tracking. |
| Row count after select | 34,24 μs | N/A | - | - | - | FOUND_ROWS()/rowcount-style post-select tracking. |
| Row count after update | 172,35 μs | N/A | - | - | - | ROWCOUNT/ROW_COUNT/CHANGES style post-update tracking. |
| Select by PK | 75,67 μs | N/A | - | - | - | Measures point lookup by primary key. |
| Select join | 103,31 μs | N/A | - | - | - | Measures a representative joined read query across benchmark tables. |
| Sequence next value | pending | N/A | - | - | - | Measures obtaining the next value from a database sequence or equivalent. |
| Stored procedure call | 13,04 μs | N/A | - | - | - | Benchmark for calling a registered stored procedure in the mock runtime. |
| Update by PK | 186,44 μs | N/A | - | - | - | Measures updating one row identified by primary key. |
| Upsert | 206,61 μs | N/A | - | - | - | Measures the provider-specific upsert path. |
| **Dialect** |  |  |  |  |  |  |
| Parse string aggregate within group | 0,69 μs | N/A | - | - | - | Parser benchmark for ordered-set aggregate syntax. |
| String aggregate | 117,37 μs | N/A | - | - | - | Measures provider string aggregation with default ordering/shape. |
| String aggregate custom separator | 113,41 μs | N/A | - | - | - | Aggregate concatenation with custom separator benchmark. |
| String aggregate distinct | 187,97 μs | N/A | - | - | - | DISTINCT aggregate concatenation benchmark. |
| String aggregate large group | 224,38 μs | N/A | - | - | - | Large-group concatenation benchmark to stress aggregation engine. |
| String aggregate ordered | 69,71 μs | N/A | - | - | - | Ordered STRING_AGG / GROUP_CONCAT / LISTAGG benchmark. |
| **Json** |  |  |  |  |  |  |
| JSON insert cast | N/A | N/A | - | - | - | JSON insert/extract flow including type coercion and cast overhead. |
| JSON path read | N/A | N/A | - | - | - | Path-oriented JSON extraction with nested traversal. |
| JSON scalar read | N/A | N/A | - | - | - | JSON_VALUE / JSON_EXTRACT / operator-based scalar access. |
| Parse JSON extract | 0,59 μs | N/A | - | - | - | Parser benchmark for JSON path extraction expressions. |
| **Setup** |  |  |  |  |  |  |
| Create schema | 120,38 μs | N/A | - | - | - | Measures the cost to create the base benchmark schema and required objects. |
| Create table with FK | 316,47 μs | N/A | - | - | - | Measures the cost to create the benchmark users and orders tables with a foreign-key relationship. |
| Create table with FK insert | 715,65 μs | N/A | - | - | - | Measures the cost to create the foreign-key tables and insert a referenced row. |
| Drop table | 733,97 μs | N/A | - | - | - | Measures the cost to drop the benchmark users table created by the DDL workflow. |
| **Temporal** |  |  |  |  |  |  |
| Date scalar | 37,50 μs | N/A | - | - | - | Measures a representative scalar date/time expression. |
| Temporal current timestamp | 19,41 μs | N/A | - | - | - | CURRENT_TIMESTAMP / NOW / GETDATE / SYSTIMESTAMP benchmark. |
| Temporal DATEADD | 44,63 μs | N/A | - | - | - | DATEADD / DATE_ADD / TIMESTAMPADD cross-dialect benchmark. |
| Temporal NOW in ORDER BY | 56,84 μs | N/A | - | - | - | Sort/order benchmark involving current time expressions. |
| Temporal NOW in WHERE | 29,44 μs | N/A | - | - | - | Predicate evaluation with current time function. |
| **Transactions** |  |  |  |  |  |  |
| Nested savepoint flow | 250,47 μs | N/A | - | - | - | Benchmark for nested savepoint orchestration in realistic transactional flows. |
| Release savepoint | 7,41 μs | N/A | - | - | - | Benchmark for RELEASE SAVEPOINT handling. |
| Rollback to savepoint | 158,62 μs | N/A | - | - | - | Benchmark for rollback-to-savepoint and snapshot restoration. |
| Savepoint create | 2,83 μs | N/A | - | - | - | Benchmark for SAVEPOINT creation cost and transaction state tracking. |
| Transaction commit | 169,77 μs | N/A | - | - | - | Measures transaction commit overhead for a small write workload. |
| Transaction rollback | 84,34 μs | N/A | - | - | - | Measures transaction rollback overhead for a small write workload. |

Source files:
- ./../../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Firebird_DbSqlLikeMem_Benchmarks-report.html

## DB2

| Feature | DbSqlLikeMem | Testcontainers | Diff | Percent | Result | Description |
|---|---:|---:|---:|---:|:---:|:---:|
| **AdvancedQuery** |  |  |  |  |  |  |
| Cross apply projection | 160,63 μs | 2.231,71 μs | 2.071,09 μs | 92,8% | :white_check_mark: | Complex query benchmark using CROSS APPLY or LATERAL semantics. |
| CTE simple | 73,80 μs | 2.203,93 μs | 2.130,13 μs | 96,65% | :white_check_mark: | Backlog benchmark for common table expressions. |
| Distinct projection | 43,88 μs | 1.970,73 μs | 1.926,85 μs | 97,77% | :white_check_mark: | Complex comparison benchmark for DISTINCT projection and deduplication. |
| Group by HAVING | 110,28 μs | 2.423,09 μs | 2.312,81 μs | 95,45% | :white_check_mark: | Complex comparison benchmark for grouped aggregates with HAVING. |
| Merge basic | 136,15 μs | 14.398,91 μs | 14.262,75 μs | 99,05% | :white_check_mark: | Backlog benchmark for MERGE-based upsert flows. |
| Multi-join aggregate | 110,88 μs | 2.426,45 μs | 2.315,57 μs | 95,43% | :white_check_mark: | Complex comparison benchmark for multi-join aggregate workloads. |
| Outer apply projection | 155,72 μs | 2.160,53 μs | 2.004,82 μs | 92,79% | :white_check_mark: | Complex query benchmark using OUTER APPLY or LEFT LATERAL semantics. |
| Paged name projection | 36,21 μs | 3.667,25 μs | 3.631,04 μs | 99,01% | :white_check_mark: | Complex query benchmark for ordered pagination across dialects. |
| Parse auto-dialect TOP/LIMIT/FETCH | 0,26 μs | N/A | - | - | - | Parser benchmark for automatic pagination dialect adaptation. |
| Parse complex join | 0,51 μs | N/A | - | - | - | Parser-focused benchmark for larger join trees and predicates. |
| Parse insert returning | 0,30 μs | N/A | - | - | - | Parser benchmark for INSERT ... RETURNING flows. |
| Parse on conflict do update | 0,39 μs | N/A | - | - | - | Parser benchmark for PostgreSQL/SQLite style UPSERT syntax handling. |
| Parse simple select | 0,14 μs | N/A | - | - | - | Parser-focused benchmark to isolate simple SELECT parsing cost. |
| Partition pruning select | 99,65 μs | N/A | - | - | - | Backlog benchmark for partition-pruned read paths. |
| Pivot count | N/A | N/A | - | - | - | Backlog benchmark for PIVOT/UNPIVOT style transformation. |
| Returning insert | 49,61 μs | 9.353,04 μs | 9.303,42 μs | 99,47% | :white_check_mark: | INSERT ... RETURNING / OUTPUT benchmark. |
| Returning update | 96,33 μs | 13.664,15 μs | 13.567,82 μs | 99,3% | :white_check_mark: | UPDATE ... RETURNING / OUTPUT benchmark. |
| Select BETWEEN LIKE ORDER BY | 63,05 μs | 3.471,70 μs | 3.408,64 μs | 98,18% | :white_check_mark: | Combined predicate and ordering benchmark using BETWEEN, LIKE, and ORDER BY. |
| Select correlated count | 75,49 μs | 3.391,39 μs | 3.315,90 μs | 97,77% | :white_check_mark: | Complex comparison benchmark for correlated subquery aggregation. |
| Select EXISTS predicate | 72,82 μs | 2.215,35 μs | 2.142,53 μs | 96,71% | :white_check_mark: | Complex comparison benchmark for EXISTS subqueries over users/orders datasets. |
| Select IN subquery | 82,47 μs | 2.129,14 μs | 2.046,66 μs | 96,13% | :white_check_mark: | Complex query benchmark using an IN sub-select predicate. |
| Select LEFT JOIN anti-join | 103,17 μs | 4.642,14 μs | 4.538,97 μs | 97,78% | :white_check_mark: | Complex query benchmark using LEFT JOIN ... IS NULL anti-join semantics. |
| Select NOT EXISTS predicate | 62,68 μs | 2.574,13 μs | 2.511,45 μs | 97,57% | :white_check_mark: | Complex query benchmark using NOT EXISTS with a correlated subquery. |
| Select NOT IN subquery | 95,68 μs | 2.845,34 μs | 2.749,66 μs | 96,64% | :white_check_mark: | Complex query benchmark using a NOT IN sub-select predicate. |
| Select scalar CASE matrix | 172,18 μs | 2.133,64 μs | 1.961,47 μs | 91,93% | :white_check_mark: | Complex query benchmark combining scalar subqueries and CASE expressions. |
| Select scalar subquery | 21,91 μs | 2.603,86 μs | 2.581,94 μs | 99,16% | :white_check_mark: | Complex query benchmark using a scalar sub-select. |
| UNION ALL projection | 56,55 μs | 2.589,79 μs | 2.533,24 μs | 97,82% | :white_check_mark: | Complex comparison benchmark for UNION ALL projections. |
| UNION projection | 122,60 μs | 5.184,05 μs | 5.061,45 μs | 97,64% | :white_check_mark: | Complex query benchmark for UNION over compatible projections. |
| Window FIRST_VALUE and LAST_VALUE | 142,72 μs | 2.083,45 μs | 1.940,73 μs | 93,15% | :white_check_mark: | Backlog benchmark for first/last value window functions. |
| Window LAG | 73,88 μs | 2.594,81 μs | 2.520,93 μs | 97,15% | :white_check_mark: | Backlog benchmark for LAG/analytic window processing. |
| Window LEAD | 91,31 μs | 1.959,42 μs | 1.868,10 μs | 95,34% | :white_check_mark: | Backlog benchmark for LEAD/analytic window processing. |
| Window NTH_VALUE | 88,01 μs | 2.152,45 μs | 2.064,44 μs | 95,91% | :white_check_mark: | Backlog benchmark for NTH_VALUE window function. |
| Window NTILE | 90,75 μs | 3.914,38 μs | 3.823,64 μs | 97,68% | :white_check_mark: | Backlog benchmark for NTILE distribution windows. |
| Window PERCENT_RANK and CUME_DIST | 173,31 μs | 2.195,08 μs | 2.021,77 μs | 92,1% | :white_check_mark: | Backlog benchmark for percentile distribution windows. |
| Window RANK and DENSE_RANK | 136,48 μs | 4.261,75 μs | 4.125,27 μs | 96,8% | :white_check_mark: | Backlog benchmark for ranking window functions. |
| Window ROW_NUMBER | 83,76 μs | 4.705,32 μs | 4.621,56 μs | 98,22% | :white_check_mark: | Backlog benchmark for ROW_NUMBER window function. |
| **Batch** |  |  |  |  |  |  |
| Batch insert 10 | 219,29 μs | 20.378,76 μs | 20.159,48 μs | 98,92% | :white_check_mark: | Multi-statement / runner-oriented batch insert scenario. |
| Batch insert 100 | 2.042,55 μs | 37.985,70 μs | 35.943,15 μs | 94,62% | :white_check_mark: | Multi-statement / runner-oriented batch insert 100 scenario. |
| Batch mixed read/write | 150,49 μs | 12.739,80 μs | 12.589,31 μs | 98,82% | :white_check_mark: | Mixed DML and query batch flow closer to real application scripts. |
| Batch non-query | 150,07 μs | 20.072,53 μs | 19.922,46 μs | 99,25% | :white_check_mark: | Benchmark for pure non-query batch execution. |
| Batch reader multi-result | 93,44 μs | 11.927,43 μs | 11.833,99 μs | 99,22% | :white_check_mark: | ExecuteReader and multi-result batch flow. |
| Batch scalar | 100,72 μs | 12.145,63 μs | 12.044,91 μs | 99,17% | :white_check_mark: | Multi-statement scalar pipeline benchmark. |
| Batch transaction control | 107,35 μs | 22.484,37 μs | 22.377,03 μs | 99,52% | :white_check_mark: | Batch flow with BEGIN/COMMIT/ROLLBACK or equivalent transaction control. |
| Insert batch 10 | 411,08 μs | 64.845,63 μs | 64.434,56 μs | 99,37% | :white_check_mark: | New benchmark for smaller batch size to complement InsertBatch100. |
| Insert batch 100 | 3.709,02 μs | 951.553,93 μs | 947.844,91 μs | 99,61% | :white_check_mark: | Measures the insertion of one hundred rows in a sequential batch workload. |
| Insert batch 100 parallel | 6.212,13 μs | 494.185,02 μs | 487.972,89 μs | 98,74% | :white_check_mark: | Priority benchmark to measure concurrent batch insert throughput. |
| Parse multi-statement batch | 0,52 μs | N/A | - | - | - | Parser benchmark for multi-statement scripts and batch splitting. |
| Row count in batch | 64,79 μs | 9.333,32 μs | 9.268,54 μs | 99,31% | :white_check_mark: | Rowcount tracking across batch statements. |
| **Core** |  |  |  |  |  |  |
| Connection open | 25,76 μs | 15.534,31 μs | 15.508,54 μs | 99,83% | :white_check_mark: | Measures the overhead to create and open a fresh provider connection. |
| Delete by PK | 69,38 μs | 14.850,02 μs | 14.780,64 μs | 99,53% | :white_check_mark: | Measures deleting one row identified by primary key. |
| Insert custom start id | 239,23 μs | 42.819,31 μs | 42.580,08 μs | 99,44% | :white_check_mark: | Measures inserting rows starting from a custom id. |
| Insert single row | 45,20 μs | 18.598,64 μs | 18.553,44 μs | 99,76% | :white_check_mark: | Measures a single-row insert path end-to-end. |
| Parameter insert single | 17,27 μs | 4.864,31 μs | 4.847,04 μs | 99,64% | :white_check_mark: | Benchmark for binding parameters in a single-row INSERT. |
| Parameter projection | 117,20 μs | 7.784,10 μs | 7.666,90 μs | 98,49% | :white_check_mark: | Benchmark for binding a broad set of parameter types in a scalar projection. |
| Row count after insert | 38,65 μs | 7.028,75 μs | 6.990,10 μs | 99,45% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-insert tracking. |
| Row count after select | 17,80 μs | 3.252,12 μs | 3.234,32 μs | 99,45% | :white_check_mark: | FOUND_ROWS()/rowcount-style post-select tracking. |
| Row count after update | 68,23 μs | 10.543,12 μs | 10.474,90 μs | 99,35% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-update tracking. |
| Select by PK | 30,34 μs | 2.835,80 μs | 2.805,47 μs | 98,93% | :white_check_mark: | Measures point lookup by primary key. |
| Select join | 63,21 μs | 2.031,71 μs | 1.968,50 μs | 96,89% | :white_check_mark: | Measures a representative joined read query across benchmark tables. |
| Sequence next value | 1,14 μs | 2.589,50 μs | 2.588,36 μs | 99,96% | :white_check_mark: | Measures obtaining the next value from a database sequence or equivalent. |
| Stored procedure call | 5,40 μs | N/A | - | - | - | Benchmark for calling a registered stored procedure in the mock runtime. |
| Update by PK | 98,19 μs | 18.285,01 μs | 18.186,82 μs | 99,46% | :white_check_mark: | Measures updating one row identified by primary key. |
| Upsert | 128,49 μs | 14.025,11 μs | 13.896,62 μs | 99,08% | :white_check_mark: | Measures the provider-specific upsert path. |
| **Dialect** |  |  |  |  |  |  |
| Parse string aggregate within group | 0,30 μs | N/A | - | - | - | Parser benchmark for ordered-set aggregate syntax. |
| String aggregate | 105,32 μs | 2.612,63 μs | 2.507,31 μs | 95,97% | :white_check_mark: | Measures provider string aggregation with default ordering/shape. |
| String aggregate custom separator | 95,05 μs | 2.730,73 μs | 2.635,68 μs | 96,52% | :white_check_mark: | Aggregate concatenation with custom separator benchmark. |
| String aggregate distinct | 107,39 μs | 2.781,43 μs | 2.674,03 μs | 96,14% | :white_check_mark: | DISTINCT aggregate concatenation benchmark. |
| String aggregate large group | 210,20 μs | 2.611,89 μs | 2.401,69 μs | 91,95% | :white_check_mark: | Large-group concatenation benchmark to stress aggregation engine. |
| String aggregate ordered | 95,52 μs | 2.243,53 μs | 2.148,01 μs | 95,74% | :white_check_mark: | Ordered STRING_AGG / GROUP_CONCAT / LISTAGG benchmark. |
| **Json** |  |  |  |  |  |  |
| JSON insert cast | 22,71 μs | 3.429,13 μs | 3.406,42 μs | 99,34% | :white_check_mark: | JSON insert/extract flow including type coercion and cast overhead. |
| JSON path read | 22,69 μs | 3.074,97 μs | 3.052,28 μs | 99,26% | :white_check_mark: | Path-oriented JSON extraction with nested traversal. |
| JSON scalar read | 22,01 μs | 3.530,10 μs | 3.508,09 μs | 99,38% | :white_check_mark: | JSON_VALUE / JSON_EXTRACT / operator-based scalar access. |
| Parse JSON extract | 0,21 μs | N/A | - | - | - | Parser benchmark for JSON path extraction expressions. |
| **Setup** |  |  |  |  |  |  |
| Create schema | 45,33 μs | 540.913,70 μs | 540.868,37 μs | 99,99% | :white_check_mark: | Measures the cost to create the base benchmark schema and required objects. |
| Create table with FK | 90,66 μs | 1.413.953,17 μs | 1.413.862,51 μs | 99,99% | :white_check_mark: | Measures the cost to create the benchmark users and orders tables with a foreign-key relationship. |
| Create table with FK insert | 273,11 μs | 1.108.646,30 μs | 1.108.373,19 μs | 99,98% | :white_check_mark: | Measures the cost to create the foreign-key tables and insert a referenced row. |
| Drop table | 172,17 μs | 488.309,83 μs | 488.137,66 μs | 99,96% | :white_check_mark: | Measures the cost to drop the benchmark users table created by the DDL workflow. |
| **Temporal** |  |  |  |  |  |  |
| Date scalar | 22,96 μs | 2.508,27 μs | 2.485,31 μs | 99,08% | :white_check_mark: | Measures a representative scalar date/time expression. |
| Temporal current timestamp | 24,50 μs | 3.642,52 μs | 3.618,01 μs | 99,33% | :white_check_mark: | CURRENT_TIMESTAMP / NOW / GETDATE / SYSTIMESTAMP benchmark. |
| Temporal DATEADD | 76,18 μs | 3.502,14 μs | 3.425,96 μs | 97,82% | :white_check_mark: | DATEADD / DATE_ADD / TIMESTAMPADD cross-dialect benchmark. |
| Temporal NOW in ORDER BY | 50,60 μs | 2.253,98 μs | 2.203,38 μs | 97,76% | :white_check_mark: | Sort/order benchmark involving current time expressions. |
| Temporal NOW in WHERE | 14,24 μs | 2.505,41 μs | 2.491,17 μs | 99,43% | :white_check_mark: | Predicate evaluation with current time function. |
| **Transactions** |  |  |  |  |  |  |
| Nested savepoint flow | 241,30 μs | 30.915,14 μs | 30.673,83 μs | 99,22% | :white_check_mark: | Benchmark for nested savepoint orchestration in realistic transactional flows. |
| Release savepoint | 5,61 μs | 3.475,36 μs | 3.469,75 μs | 99,84% | :white_check_mark: | Benchmark for RELEASE SAVEPOINT handling. |
| Rollback to savepoint | 143,02 μs | 20.824,27 μs | 20.681,25 μs | 99,31% | :white_check_mark: | Benchmark for rollback-to-savepoint and snapshot restoration. |
| Savepoint create | 2,42 μs | 4.190,42 μs | 4.188,01 μs | 99,94% | :white_check_mark: | Benchmark for SAVEPOINT creation cost and transaction state tracking. |
| Transaction commit | 107,05 μs | 15.714,49 μs | 15.607,45 μs | 99,32% | :white_check_mark: | Measures transaction commit overhead for a small write workload. |
| Transaction rollback | 66,17 μs | 11.746,76 μs | 11.680,59 μs | 99,44% | :white_check_mark: | Measures transaction rollback overhead for a small write workload. |

Source files:
- ./../../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Db2_DbSqlLikeMem_Benchmarks-report.html
- ./../../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Db2_Testcontainers_Benchmarks-report.html

