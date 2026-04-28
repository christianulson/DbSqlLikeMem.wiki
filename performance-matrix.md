# Performance matrix

> Gerado automaticamente a partir dos relatórios `*-report-github.md` do BenchmarkDotNet e do catálogo `benchmark-feature-map.json`.
> Percentual: valor positivo = app mais rápida; valor negativo = banco mais rápido.

## MySQL

| Feature | DbSqlLikeMem | Testcontainers | Diff | Percent | Result | Description |
|---|---:|---:|---:|---:|:---:|:---:|
| **AdvancedQuery** |  |  |  |  |  |  |
| Cross apply projection | 779,93 μs | 1.465,07 μs | 685,13 μs | 46,76% | :white_check_mark: | Complex query benchmark using CROSS APPLY or LATERAL semantics. |
| CTE simple | N/A | N/A | - | - | - | Backlog benchmark for common table expressions. |
| Distinct projection | 447,90 μs | 896,33 μs | 448,43 μs | 50,03% | :white_check_mark: | Complex comparison benchmark for DISTINCT projection and deduplication. |
| Group by HAVING | 485,68 μs | 1.616,03 μs | 1.130,35 μs | 69,95% | :white_check_mark: | Complex comparison benchmark for grouped aggregates with HAVING. |
| Merge basic | N/A | N/A | - | - | - | Provider-specific alias for the upsert path. |
| Multi-join aggregate | 646,43 μs | 896,37 μs | 249,93 μs | 27,88% | :white_check_mark: | Complex comparison benchmark for multi-join aggregate workloads. |
| Outer apply projection | 737,32 μs | 1.367,70 μs | 630,38 μs | 46,09% | :white_check_mark: | Complex query benchmark using OUTER APPLY or LEFT LATERAL semantics. |
| Paged name projection | 456,33 μs | 1.045,03 μs | 588,70 μs | 56,33% | :white_check_mark: | Complex query benchmark for ordered pagination across dialects. |
| Parse auto-dialect TOP/LIMIT/FETCH | 6,27 μs | N/A | - | - | - | Parser benchmark for automatic pagination dialect adaptation. |
| Parse complex join | 17,68 μs | N/A | - | - | - | Parser-focused benchmark for larger join trees and predicates. |
| Parse insert returning | 13,73 μs | N/A | - | - | - | Parser benchmark for INSERT ... RETURNING flows. |
| Parse on conflict do update | 12,20 μs | N/A | - | - | - | Parser benchmark for PostgreSQL/SQLite style UPSERT syntax handling. |
| Parse simple select | 16,65 μs | N/A | - | - | - | Parser-focused benchmark to isolate simple SELECT parsing cost. |
| Partition pruning select | N/A | N/A | - | - | - | Backlog benchmark for partition-pruned read paths. |
| Pivot count | N/A | N/A | - | - | - | Backlog benchmark for PIVOT/UNPIVOT style transformation. |
| Returning insert | N/A | N/A | - | - | - | MariaDB-specific INSERT RETURNING benchmark; other providers fall back to a plain insert path. |
| Returning update | N/A | N/A | - | - | - | Provider-specific alias for a plain update/readback path when RETURNING or OUTPUT is unavailable. |
| Select BETWEEN LIKE ORDER BY | 352,97 μs | 1.008,43 μs | 655,47 μs | 65% | :white_check_mark: | Combined predicate and ordering benchmark using BETWEEN, LIKE, and ORDER BY. |
| Select correlated count | 553,88 μs | 1.278,17 μs | 724,28 μs | 56,67% | :white_check_mark: | Complex comparison benchmark for correlated subquery aggregation. |
| Select EXISTS predicate | 437,88 μs | 751,13 μs | 313,25 μs | 41,7% | :white_check_mark: | Complex comparison benchmark for EXISTS subqueries over users/orders datasets. |
| Select IN subquery | 596,98 μs | 925,30 μs | 328,32 μs | 35,48% | :white_check_mark: | Complex query benchmark using an IN sub-select predicate. |
| Select LEFT JOIN anti-join | 585,83 μs | 978,30 μs | 392,47 μs | 40,12% | :white_check_mark: | Complex query benchmark using LEFT JOIN ... IS NULL anti-join semantics. |
| Select NOT EXISTS predicate | 462,53 μs | 1.183,80 μs | 721,27 μs | 60,93% | :white_check_mark: | Complex query benchmark using NOT EXISTS with a correlated subquery. |
| Select NOT IN subquery | 533,15 μs | 1.328,93 μs | 795,78 μs | 59,88% | :white_check_mark: | Complex query benchmark using a NOT IN sub-select predicate. |
| Select scalar CASE matrix | 743,53 μs | 1.510,67 μs | 767,13 μs | 50,78% | :white_check_mark: | Complex query benchmark combining scalar subqueries and CASE expressions. |
| Select scalar subquery | 249,47 μs | 1.112,63 μs | 863,17 μs | 77,58% | :white_check_mark: | Complex query benchmark using a scalar sub-select. |
| UNION ALL projection | 373,43 μs | 1.182,65 μs | 809,22 μs | 68,42% | :white_check_mark: | Complex comparison benchmark for UNION ALL projections. |
| UNION projection | 406,93 μs | 973,43 μs | 566,50 μs | 58,2% | :white_check_mark: | Complex query benchmark for UNION over compatible projections. |
| Window FIRST_VALUE and LAST_VALUE | 596,87 μs | 140,23 μs | -456,63 μs | -325,62% | :x: | Backlog benchmark for first/last value window functions. |
| Window LAG | N/A | N/A | - | - | - | Backlog benchmark for LAG/analytic window processing. |
| Window LEAD | 344,83 μs | 1.195,13 μs | 850,30 μs | 71,15% | :white_check_mark: | Backlog benchmark for LEAD/analytic window processing. |
| Window NTH_VALUE | 570,27 μs | 93,63 μs | -476,63 μs | -509,04% | :x: | Backlog benchmark for NTH_VALUE window function. |
| Window NTILE | 430,93 μs | 74,73 μs | -356,20 μs | -476,63% | :x: | Backlog benchmark for NTILE distribution windows. |
| Window PERCENT_RANK and CUME_DIST | 647,37 μs | 107,30 μs | -540,07 μs | -503,32% | :x: | Backlog benchmark for percentile distribution windows. |
| Window RANK and DENSE_RANK | 980,57 μs | 76,93 μs | -903,63 μs | -1174,57% | :x: | Backlog benchmark for ranking window functions. |
| Window ROW_NUMBER | N/A | N/A | - | - | - | Backlog benchmark for ROW_NUMBER window function. |
| **Batch** |  |  |  |  |  |  |
| Batch insert 10 | 727,07 μs | 120.347,63 μs | 119.620,57 μs | 99,4% | :white_check_mark: | Multi-statement / runner-oriented batch insert scenario. |
| Batch insert 100 | 1.782,43 μs | 135.173,07 μs | 133.390,63 μs | 98,68% | :white_check_mark: | Multi-statement / runner-oriented batch insert 100 scenario. |
| Batch mixed read/write | 636,98 μs | 121.535,73 μs | 120.898,75 μs | 99,48% | :white_check_mark: | Mixed DML and query batch flow closer to real application scripts. |
| Batch non-query | 589,17 μs | 122.343,22 μs | 121.754,05 μs | 99,52% | :white_check_mark: | Benchmark for pure non-query batch execution. |
| Batch reader multi-result | 539,87 μs | 133.539,37 μs | 132.999,50 μs | 99,6% | :white_check_mark: | ExecuteReader and multi-result batch flow. |
| Batch scalar | 718,40 μs | 137.991,30 μs | 137.272,90 μs | 99,48% | :white_check_mark: | Multi-statement scalar pipeline benchmark. |
| Batch transaction control | 487,42 μs | 114.748,47 μs | 114.261,05 μs | 99,58% | :white_check_mark: | Batch flow with BEGIN/COMMIT/ROLLBACK or equivalent transaction control. |
| Insert batch 10 | 740,50 μs | 229.871,43 μs | 229.130,93 μs | 99,68% | :white_check_mark: | New benchmark for smaller batch size to complement InsertBatch100. |
| Insert batch 100 | 2.492,53 μs | 1.086.134,17 μs | 1.083.641,63 μs | 99,77% | :white_check_mark: | Measures the insertion of one hundred rows in a sequential batch workload. |
| Insert batch 100 parallel | 4.325,00 μs | 225.385,07 μs | 221.060,07 μs | 98,08% | :white_check_mark: | Priority benchmark to measure concurrent batch insert throughput. |
| Parse multi-statement batch | 8,17 μs | N/A | - | - | - | Parser benchmark for multi-statement scripts and batch splitting. |
| Row count in batch | 417,50 μs | 133.696,07 μs | 133.278,57 μs | 99,69% | :white_check_mark: | Rowcount tracking across batch statements. |
| **Core** |  |  |  |  |  |  |
| Connection open | 74,90 μs | 7.659,85 μs | 7.584,95 μs | 99,02% | :white_check_mark: | Measures the overhead to create and open a fresh provider connection. |
| Delete by PK | 580,33 μs | 135.793,65 μs | 135.213,32 μs | 99,57% | :white_check_mark: | Measures deleting one row identified by primary key. |
| Insert custom start id | 787,73 μs | 130.706,55 μs | 129.918,82 μs | 99,4% | :white_check_mark: | Measures inserting rows starting from a custom id. |
| Insert single row | 583,32 μs | 112.044,98 μs | 111.461,67 μs | 99,48% | :white_check_mark: | Measures a single-row insert path end-to-end. |
| Parameter date and currency matrix | N/A | N/A | - | - | - | Benchmark for typed parameter projection across date and currency values. |
| Parameter insert single | 817,65 μs | 99.703,90 μs | 98.886,25 μs | 99,18% | :white_check_mark: | Benchmark for binding parameters in a single-row INSERT. |
| Parameter projection | 933,23 μs | 95.710,07 μs | 94.776,83 μs | 99,02% | :white_check_mark: | Benchmark for binding a broad set of parameter types in a scalar projection. |
| Parameter round trip matrix | N/A | N/A | - | - | - | Benchmark for a typed insert/select round trip over user columns. |
| Parameter select by id | N/A | N/A | - | - | - | Benchmark for a parameterized lookup by id over a seeded users table. |
| Parameter select by name | N/A | N/A | - | - | - | Benchmark for a parameterized lookup by name over a seeded users table. |
| Row count after insert | 380,42 μs | 90.445,23 μs | 90.064,82 μs | 99,58% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-insert tracking. |
| Row count after select | 273,43 μs | 945,13 μs | 671,70 μs | 71,07% | :white_check_mark: | FOUND_ROWS()/rowcount-style post-select tracking. |
| Row count after update | 433,37 μs | 112.320,43 μs | 111.887,07 μs | 99,61% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-update tracking. |
| Select by PK | 388,90 μs | 1.316,73 μs | 927,83 μs | 70,46% | :white_check_mark: | Measures point lookup by primary key. |
| Select join | 381,57 μs | 835,30 μs | 453,73 μs | 54,32% | :white_check_mark: | Measures a representative joined read query across benchmark tables. |
| Sequence next value | N/A | N/A | - | - | - | Measures obtaining the next value from a database sequence or equivalent. |
| Stored procedure call | 408,03 μs | N/A | - | - | - | Benchmark for calling a registered stored procedure in the mock runtime. |
| Typed field and function blend | N/A | N/A | - | - | - | Typed inserts followed by common scalar functions over numeric, text, and temporal columns. |
| Typed field calculation matrix | N/A | N/A | - | - | - | Large projection query over typed columns with casts, arithmetic, and predicates. |
| Typed field cast calculation matrix | N/A | N/A | - | - | - | Typed inserts followed by casts, arithmetic, and boolean-style calculations. |
| Typed field compound predicate matrix | N/A | N/A | - | - | - | Typed inserts followed by a compound predicate count over text and null checks. |
| Typed field function matrix | N/A | N/A | - | - | - | Large projection query over typed columns with common SQL functions. |
| Typed field null comparison matrix | N/A | N/A | - | - | - | Typed inserts followed by null-handling and comparison predicates. |
| Typed field predicate matrix | N/A | N/A | - | - | - | Typed inserts followed by LIKE, BETWEEN, and null predicates. |
| Typed field text case matrix | N/A | N/A | - | - | - | Typed inserts followed by case conversion, trimming, and text predicates. |
| Typed field text length matrix | N/A | N/A | - | - | - | Typed inserts followed by text length, trim, and comparison projections. |
| Update by PK | 785,23 μs | 119.713,63 μs | 118.928,40 μs | 99,34% | :white_check_mark: | Measures updating one row identified by primary key. |
| Upsert | 779,03 μs | 111.719,27 μs | 110.940,23 μs | 99,3% | :white_check_mark: | Measures the provider-specific upsert path. |
| **Dialect** |  |  |  |  |  |  |
| Execute block SQLSTATE 23000 | N/A | N/A | - | - | - | Firebird EXECUTE BLOCK benchmark that traps SQLSTATE 23000. |
| Parse string aggregate within group | 17,03 μs | N/A | - | - | - | Parser benchmark for ordered-set aggregate syntax. |
| String aggregate | 267,73 μs | 688,50 μs | 420,77 μs | 61,11% | :white_check_mark: | Measures provider string aggregation with default ordering/shape. |
| String aggregate custom separator | 464,80 μs | 784,10 μs | 319,30 μs | 40,72% | :white_check_mark: | Aggregate concatenation with custom separator benchmark. |
| String aggregate distinct | 466,27 μs | 1.046,57 μs | 580,30 μs | 55,45% | :white_check_mark: | DISTINCT aggregate concatenation benchmark. |
| String aggregate large group | 666,35 μs | 1.197,87 μs | 531,52 μs | 44,37% | :white_check_mark: | Large-group concatenation benchmark to stress aggregation engine. |
| String aggregate ordered | 508,87 μs | 798,50 μs | 289,63 μs | 36,27% | :white_check_mark: | Ordered STRING_AGG / GROUP_CONCAT / LISTAGG benchmark. |
| **Json** |  |  |  |  |  |  |
| JSON insert cast | 236,55 μs | 1.185,28 μs | 948,73 μs | 80,04% | :white_check_mark: | JSON insert/extract flow including type coercion and cast overhead. |
| JSON path read | 288,43 μs | 1.185,17 μs | 896,73 μs | 75,66% | :white_check_mark: | Path-oriented JSON extraction with nested traversal. |
| JSON scalar read | 346,57 μs | 1.000,43 μs | 653,87 μs | 65,36% | :white_check_mark: | JSON_VALUE / JSON_EXTRACT / operator-based scalar access. |
| Parse JSON extract | 14,22 μs | N/A | - | - | - | Parser benchmark for JSON path extraction expressions. |
| **Setup** |  |  |  |  |  |  |
| Create schema | 210,83 μs | 98.526,57 μs | 98.315,73 μs | 99,79% | :white_check_mark: | Measures the cost to create the base benchmark schema and required objects. |
| Create table with FK | 324,55 μs | 210.956,57 μs | 210.632,02 μs | 99,85% | :white_check_mark: | Measures the cost to create the benchmark users and orders tables with a foreign-key relationship. |
| Create table with FK insert | 473,07 μs | 210.668,48 μs | 210.195,42 μs | 99,78% | :white_check_mark: | Measures the cost to create the foreign-key tables and insert a referenced row. |
| Drop table | 334,37 μs | 105.216,87 μs | 104.882,50 μs | 99,68% | :white_check_mark: | Measures the cost to drop the benchmark users table created by the DDL workflow. |
| **Temporal** |  |  |  |  |  |  |
| Date scalar | 114,00 μs | 1.190,27 μs | 1.076,27 μs | 90,42% | :white_check_mark: | Measures a representative scalar date/time expression. |
| Temporal current timestamp | 169,72 μs | 774,20 μs | 604,48 μs | 78,08% | :white_check_mark: | CURRENT_TIMESTAMP / NOW / GETDATE / SYSTIMESTAMP benchmark. |
| Temporal DATEADD | 365,05 μs | 755,97 μs | 390,92 μs | 51,71% | :white_check_mark: | DATEADD / DATE_ADD / TIMESTAMPADD cross-dialect benchmark. |
| Temporal NOW in ORDER BY | 346,30 μs | 818,10 μs | 471,80 μs | 57,67% | :white_check_mark: | Sort/order benchmark involving current time expressions. |
| Temporal NOW in WHERE | 167,27 μs | 1.378,35 μs | 1.211,08 μs | 87,86% | :white_check_mark: | Predicate evaluation with current time function. |
| **Transactions** |  |  |  |  |  |  |
| Nested savepoint flow | 1.095,77 μs | 133.054,73 μs | 131.958,97 μs | 99,18% | :white_check_mark: | Benchmark for nested savepoint orchestration in realistic transactional flows. |
| Release savepoint | 97,28 μs | 2.217,23 μs | 2.119,95 μs | 95,61% | :white_check_mark: | Benchmark for RELEASE SAVEPOINT handling. |
| Rollback to savepoint | 1.080,12 μs | 113.651,50 μs | 112.571,38 μs | 99,05% | :white_check_mark: | Benchmark for rollback-to-savepoint and snapshot restoration. |
| Savepoint create | 98,75 μs | 1.284,97 μs | 1.186,22 μs | 92,31% | :white_check_mark: | Benchmark for SAVEPOINT creation cost and transaction state tracking. |
| Transaction commit | 1.054,30 μs | 109.690,37 μs | 108.636,07 μs | 99,04% | :white_check_mark: | Measures transaction commit overhead for a small write workload. |
| Transaction rollback | 1.184,63 μs | 111.729,00 μs | 110.544,37 μs | 98,94% | :white_check_mark: | Measures transaction rollback overhead for a small write workload. |

Source files:
- ./../../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.MySql_DbSqlLikeMem_Benchmarks-report.html
- ./../../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.MySql_Testcontainers_Benchmarks-report.html

## MariaDB

| Feature | DbSqlLikeMem | Testcontainers | Diff | Percent | Result | Description |
|---|---:|---:|---:|---:|:---:|:---:|
| **AdvancedQuery** |  |  |  |  |  |  |
| Cross apply projection | 704,20 μs | 1.125,70 μs | 421,50 μs | 37,44% | :white_check_mark: | Complex query benchmark using CROSS APPLY or LATERAL semantics. |
| CTE simple | 430,73 μs | 1.052,83 μs | 622,10 μs | 59,09% | :white_check_mark: | Backlog benchmark for common table expressions. |
| Distinct projection | 482,13 μs | 974,80 μs | 492,67 μs | 50,54% | :white_check_mark: | Complex comparison benchmark for DISTINCT projection and deduplication. |
| Group by HAVING | 456,43 μs | 836,93 μs | 380,50 μs | 45,46% | :white_check_mark: | Complex comparison benchmark for grouped aggregates with HAVING. |
| Merge basic | 698,90 μs | N/A | - | - | - | Provider-specific alias for the upsert path. |
| Multi-join aggregate | 811,00 μs | 1.623,07 μs | 812,07 μs | 50,03% | :white_check_mark: | Complex comparison benchmark for multi-join aggregate workloads. |
| Outer apply projection | 439,42 μs | 1.079,47 μs | 640,05 μs | 59,29% | :white_check_mark: | Complex query benchmark using OUTER APPLY or LEFT LATERAL semantics. |
| Paged name projection | 300,43 μs | 1.068,17 μs | 767,73 μs | 71,87% | :white_check_mark: | Complex query benchmark for ordered pagination across dialects. |
| Parse auto-dialect TOP/LIMIT/FETCH | N/A | N/A | - | - | - | Parser benchmark for automatic pagination dialect adaptation. |
| Parse complex join | N/A | N/A | - | - | - | Parser-focused benchmark for larger join trees and predicates. |
| Parse insert returning | N/A | N/A | - | - | - | Parser benchmark for INSERT ... RETURNING flows. |
| Parse on conflict do update | N/A | N/A | - | - | - | Parser benchmark for PostgreSQL/SQLite style UPSERT syntax handling. |
| Parse simple select | N/A | N/A | - | - | - | Parser-focused benchmark to isolate simple SELECT parsing cost. |
| Partition pruning select | N/A | N/A | - | - | - | Backlog benchmark for partition-pruned read paths. |
| Pivot count | N/A | N/A | - | - | - | Backlog benchmark for PIVOT/UNPIVOT style transformation. |
| Returning insert | 527,63 μs | 54.570,07 μs | 54.042,43 μs | 99,03% | :white_check_mark: | MariaDB-specific INSERT RETURNING benchmark; other providers fall back to a plain insert path. |
| Returning update | N/A | N/A | - | - | - | Provider-specific alias for a plain update/readback path when RETURNING or OUTPUT is unavailable. |
| Select BETWEEN LIKE ORDER BY | 496,22 μs | 1.212,58 μs | 716,37 μs | 59,08% | :white_check_mark: | Combined predicate and ordering benchmark using BETWEEN, LIKE, and ORDER BY. |
| Select correlated count | 547,33 μs | 1.311,43 μs | 764,10 μs | 58,26% | :white_check_mark: | Complex comparison benchmark for correlated subquery aggregation. |
| Select EXISTS predicate | 379,67 μs | 987,00 μs | 607,33 μs | 61,53% | :white_check_mark: | Complex comparison benchmark for EXISTS subqueries over users/orders datasets. |
| Select IN subquery | 542,10 μs | 1.040,10 μs | 498,00 μs | 47,88% | :white_check_mark: | Complex query benchmark using an IN sub-select predicate. |
| Select LEFT JOIN anti-join | 479,82 μs | 1.449,70 μs | 969,88 μs | 66,9% | :white_check_mark: | Complex query benchmark using LEFT JOIN ... IS NULL anti-join semantics. |
| Select NOT EXISTS predicate | 530,42 μs | 810,73 μs | 280,32 μs | 34,58% | :white_check_mark: | Complex query benchmark using NOT EXISTS with a correlated subquery. |
| Select NOT IN subquery | 511,97 μs | 1.329,00 μs | 817,03 μs | 61,48% | :white_check_mark: | Complex query benchmark using a NOT IN sub-select predicate. |
| Select scalar CASE matrix | 913,37 μs | 885,60 μs | -27,77 μs | -3,14% | :x: | Complex query benchmark combining scalar subqueries and CASE expressions. |
| Select scalar subquery | 319,82 μs | 1.323,90 μs | 1.004,08 μs | 75,84% | :white_check_mark: | Complex query benchmark using a scalar sub-select. |
| UNION ALL projection | 367,17 μs | 1.173,53 μs | 806,37 μs | 68,71% | :white_check_mark: | Complex comparison benchmark for UNION ALL projections. |
| UNION projection | 731,07 μs | 1.130,52 μs | 399,45 μs | 35,33% | :white_check_mark: | Complex query benchmark for UNION over compatible projections. |
| Window FIRST_VALUE and LAST_VALUE | 546,03 μs | 154,90 μs | -391,13 μs | -252,51% | :x: | Backlog benchmark for first/last value window functions. |
| Window LAG | 461,38 μs | 1.178,93 μs | 717,55 μs | 60,86% | :white_check_mark: | Backlog benchmark for LAG/analytic window processing. |
| Window LEAD | 559,17 μs | 940,60 μs | 381,43 μs | 40,55% | :white_check_mark: | Backlog benchmark for LEAD/analytic window processing. |
| Window NTH_VALUE | 465,27 μs | 85,93 μs | -379,33 μs | -441,43% | :x: | Backlog benchmark for NTH_VALUE window function. |
| Window NTILE | 446,40 μs | 96,07 μs | -350,33 μs | -364,68% | :x: | Backlog benchmark for NTILE distribution windows. |
| Window PERCENT_RANK and CUME_DIST | 801,90 μs | 111,30 μs | -690,60 μs | -620,49% | :x: | Backlog benchmark for percentile distribution windows. |
| Window RANK and DENSE_RANK | 1.223,13 μs | 71,83 μs | -1.151,30 μs | -1602,74% | :x: | Backlog benchmark for ranking window functions. |
| Window ROW_NUMBER | 528,70 μs | 1.549,63 μs | 1.020,93 μs | 65,88% | :white_check_mark: | Backlog benchmark for ROW_NUMBER window function. |
| **Batch** |  |  |  |  |  |  |
| Batch insert 10 | 482,20 μs | 54.754,57 μs | 54.272,37 μs | 99,12% | :white_check_mark: | Multi-statement / runner-oriented batch insert scenario. |
| Batch insert 100 | 1.067,80 μs | 62.914,12 μs | 61.846,32 μs | 98,3% | :white_check_mark: | Multi-statement / runner-oriented batch insert 100 scenario. |
| Batch mixed read/write | 780,33 μs | 55.339,12 μs | 54.558,78 μs | 98,59% | :white_check_mark: | Mixed DML and query batch flow closer to real application scripts. |
| Batch non-query | 630,73 μs | 62.028,73 μs | 61.398,00 μs | 98,98% | :white_check_mark: | Benchmark for pure non-query batch execution. |
| Batch reader multi-result | 777,67 μs | 66.297,00 μs | 65.519,33 μs | 98,83% | :white_check_mark: | ExecuteReader and multi-result batch flow. |
| Batch scalar | 556,30 μs | 53.115,73 μs | 52.559,43 μs | 98,95% | :white_check_mark: | Multi-statement scalar pipeline benchmark. |
| Batch transaction control | 408,73 μs | 51.124,63 μs | 50.715,90 μs | 99,2% | :white_check_mark: | Batch flow with BEGIN/COMMIT/ROLLBACK or equivalent transaction control. |
| Insert batch 10 | 951,13 μs | 77.761,47 μs | 76.810,33 μs | 98,78% | :white_check_mark: | New benchmark for smaller batch size to complement InsertBatch100. |
| Insert batch 100 | 3.262,90 μs | 382.647,33 μs | 379.384,43 μs | 99,15% | :white_check_mark: | Measures the insertion of one hundred rows in a sequential batch workload. |
| Insert batch 100 parallel | 4.741,92 μs | 97.595,03 μs | 92.853,12 μs | 95,14% | :white_check_mark: | Priority benchmark to measure concurrent batch insert throughput. |
| Parse multi-statement batch | N/A | N/A | - | - | - | Parser benchmark for multi-statement scripts and batch splitting. |
| Row count in batch | 595,97 μs | 64.318,23 μs | 63.722,27 μs | 99,07% | :white_check_mark: | Rowcount tracking across batch statements. |
| **Core** |  |  |  |  |  |  |
| Connection open | 57,00 μs | 2.544,50 μs | 2.487,50 μs | 97,76% | :white_check_mark: | Measures the overhead to create and open a fresh provider connection. |
| Delete by PK | 539,63 μs | 60.128,73 μs | 59.589,10 μs | 99,1% | :white_check_mark: | Measures deleting one row identified by primary key. |
| Insert custom start id | 947,88 μs | 62.281,47 μs | 61.333,58 μs | 98,48% | :white_check_mark: | Measures inserting rows starting from a custom id. |
| Insert single row | 955,17 μs | 47.769,97 μs | 46.814,80 μs | 98% | :white_check_mark: | Measures a single-row insert path end-to-end. |
| Parameter date and currency matrix | N/A | N/A | - | - | - | Benchmark for typed parameter projection across date and currency values. |
| Parameter insert single | 828,98 μs | 54.289,00 μs | 53.460,02 μs | 98,47% | :white_check_mark: | Benchmark for binding parameters in a single-row INSERT. |
| Parameter projection | 979,50 μs | 48.021,30 μs | 47.041,80 μs | 97,96% | :white_check_mark: | Benchmark for binding a broad set of parameter types in a scalar projection. |
| Parameter round trip matrix | N/A | N/A | - | - | - | Benchmark for a typed insert/select round trip over user columns. |
| Parameter select by id | N/A | N/A | - | - | - | Benchmark for a parameterized lookup by id over a seeded users table. |
| Parameter select by name | N/A | N/A | - | - | - | Benchmark for a parameterized lookup by name over a seeded users table. |
| Row count after insert | 479,40 μs | 53.374,77 μs | 52.895,37 μs | 99,1% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-insert tracking. |
| Row count after select | 190,23 μs | 880,47 μs | 690,23 μs | 78,39% | :white_check_mark: | FOUND_ROWS()/rowcount-style post-select tracking. |
| Row count after update | 602,40 μs | 64.835,70 μs | 64.233,30 μs | 99,07% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-update tracking. |
| Select by PK | 239,10 μs | 968,70 μs | 729,60 μs | 75,32% | :white_check_mark: | Measures point lookup by primary key. |
| Select join | 352,10 μs | 1.269,57 μs | 917,47 μs | 72,27% | :white_check_mark: | Measures a representative joined read query across benchmark tables. |
| Sequence next value | pending | pending | - | - | - | Measures obtaining the next value from a database sequence or equivalent. |
| Stored procedure call | 300,17 μs | N/A | - | - | - | Benchmark for calling a registered stored procedure in the mock runtime. |
| Typed field and function blend | N/A | N/A | - | - | - | Typed inserts followed by common scalar functions over numeric, text, and temporal columns. |
| Typed field calculation matrix | N/A | N/A | - | - | - | Large projection query over typed columns with casts, arithmetic, and predicates. |
| Typed field cast calculation matrix | N/A | N/A | - | - | - | Typed inserts followed by casts, arithmetic, and boolean-style calculations. |
| Typed field compound predicate matrix | N/A | N/A | - | - | - | Typed inserts followed by a compound predicate count over text and null checks. |
| Typed field function matrix | N/A | N/A | - | - | - | Large projection query over typed columns with common SQL functions. |
| Typed field null comparison matrix | N/A | N/A | - | - | - | Typed inserts followed by null-handling and comparison predicates. |
| Typed field predicate matrix | N/A | N/A | - | - | - | Typed inserts followed by LIKE, BETWEEN, and null predicates. |
| Typed field text case matrix | N/A | N/A | - | - | - | Typed inserts followed by case conversion, trimming, and text predicates. |
| Typed field text length matrix | N/A | N/A | - | - | - | Typed inserts followed by text length, trim, and comparison projections. |
| Update by PK | 808,88 μs | 62.174,83 μs | 61.365,95 μs | 98,7% | :white_check_mark: | Measures updating one row identified by primary key. |
| Upsert | 694,57 μs | 62.452,97 μs | 61.758,40 μs | 98,89% | :white_check_mark: | Measures the provider-specific upsert path. |
| **Dialect** |  |  |  |  |  |  |
| Execute block SQLSTATE 23000 | N/A | N/A | - | - | - | Firebird EXECUTE BLOCK benchmark that traps SQLSTATE 23000. |
| Parse string aggregate within group | N/A | N/A | - | - | - | Parser benchmark for ordered-set aggregate syntax. |
| String aggregate | 387,33 μs | 850,93 μs | 463,60 μs | 54,48% | :white_check_mark: | Measures provider string aggregation with default ordering/shape. |
| String aggregate custom separator | 427,82 μs | 1.202,97 μs | 775,15 μs | 64,44% | :white_check_mark: | Aggregate concatenation with custom separator benchmark. |
| String aggregate distinct | 390,40 μs | 782,52 μs | 392,12 μs | 50,11% | :white_check_mark: | DISTINCT aggregate concatenation benchmark. |
| String aggregate large group | 477,63 μs | 909,67 μs | 432,03 μs | 47,49% | :white_check_mark: | Large-group concatenation benchmark to stress aggregation engine. |
| String aggregate ordered | 347,87 μs | 698,23 μs | 350,37 μs | 50,18% | :white_check_mark: | Ordered STRING_AGG / GROUP_CONCAT / LISTAGG benchmark. |
| **Json** |  |  |  |  |  |  |
| JSON insert cast | 226,18 μs | 1.210,13 μs | 983,95 μs | 81,31% | :white_check_mark: | JSON insert/extract flow including type coercion and cast overhead. |
| JSON path read | 216,63 μs | 1.229,03 μs | 1.012,40 μs | 82,37% | :white_check_mark: | Path-oriented JSON extraction with nested traversal. |
| JSON scalar read | 400,70 μs | 854,63 μs | 453,93 μs | 53,11% | :white_check_mark: | JSON_VALUE / JSON_EXTRACT / operator-based scalar access. |
| Parse JSON extract | N/A | N/A | - | - | - | Parser benchmark for JSON path extraction expressions. |
| **Setup** |  |  |  |  |  |  |
| Create schema | 233,23 μs | 49.433,53 μs | 49.200,30 μs | 99,53% | :white_check_mark: | Measures the cost to create the base benchmark schema and required objects. |
| Create table with FK | 286,60 μs | 106.683,07 μs | 106.396,47 μs | 99,73% | :white_check_mark: | Measures the cost to create the benchmark users and orders tables with a foreign-key relationship. |
| Create table with FK insert | 391,73 μs | 125.068,43 μs | 124.676,70 μs | 99,69% | :white_check_mark: | Measures the cost to create the foreign-key tables and insert a referenced row. |
| Drop table | 306,63 μs | 52.412,30 μs | 52.105,67 μs | 99,41% | :white_check_mark: | Measures the cost to drop the benchmark users table created by the DDL workflow. |
| **Temporal** |  |  |  |  |  |  |
| Date scalar | 134,80 μs | 851,92 μs | 717,12 μs | 84,18% | :white_check_mark: | Measures a representative scalar date/time expression. |
| Temporal current timestamp | 80,23 μs | 1.034,43 μs | 954,20 μs | 92,24% | :white_check_mark: | CURRENT_TIMESTAMP / NOW / GETDATE / SYSTIMESTAMP benchmark. |
| Temporal DATEADD | 250,40 μs | 1.297,10 μs | 1.046,70 μs | 80,7% | :white_check_mark: | DATEADD / DATE_ADD / TIMESTAMPADD cross-dialect benchmark. |
| Temporal NOW in ORDER BY | 275,80 μs | 1.191,93 μs | 916,13 μs | 76,86% | :white_check_mark: | Sort/order benchmark involving current time expressions. |
| Temporal NOW in WHERE | 175,57 μs | 761,03 μs | 585,47 μs | 76,93% | :white_check_mark: | Predicate evaluation with current time function. |
| **Transactions** |  |  |  |  |  |  |
| Nested savepoint flow | 791,80 μs | 61.652,57 μs | 60.860,77 μs | 98,72% | :white_check_mark: | Benchmark for nested savepoint orchestration in realistic transactional flows. |
| Release savepoint | 73,00 μs | 2.118,10 μs | 2.045,10 μs | 96,55% | :white_check_mark: | Benchmark for RELEASE SAVEPOINT handling. |
| Rollback to savepoint | 650,67 μs | 60.381,33 μs | 59.730,67 μs | 98,92% | :white_check_mark: | Benchmark for rollback-to-savepoint and snapshot restoration. |
| Savepoint create | 44,23 μs | 1.627,23 μs | 1.583,00 μs | 97,28% | :white_check_mark: | Benchmark for SAVEPOINT creation cost and transaction state tracking. |
| Transaction commit | 593,80 μs | 55.647,97 μs | 55.054,17 μs | 98,93% | :white_check_mark: | Measures transaction commit overhead for a small write workload. |
| Transaction rollback | 1.073,50 μs | 54.937,90 μs | 53.864,40 μs | 98,05% | :white_check_mark: | Measures transaction rollback overhead for a small write workload. |

Source files:
- ./../../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.MariaDb_DbSqlLikeMem_Benchmarks-report.html
- ./../../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.MariaDb_Testcontainers_Benchmarks-report.html

## SQL Server

| Feature | DbSqlLikeMem | Testcontainers | Diff | Percent | Result | Description |
|---|---:|---:|---:|---:|:---:|:---:|
| **AdvancedQuery** |  |  |  |  |  |  |
| Cross apply projection | 661,20 μs | 2.041,00 μs | 1.379,80 μs | 67,6% | :white_check_mark: | Complex query benchmark using CROSS APPLY or LATERAL semantics. |
| CTE simple | 436,00 μs | 1.605,43 μs | 1.169,43 μs | 72,84% | :white_check_mark: | Backlog benchmark for common table expressions. |
| Distinct projection | 473,27 μs | 2.228,43 μs | 1.755,17 μs | 78,76% | :white_check_mark: | Complex comparison benchmark for DISTINCT projection and deduplication. |
| Group by HAVING | 557,63 μs | 1.697,90 μs | 1.140,27 μs | 67,16% | :white_check_mark: | Complex comparison benchmark for grouped aggregates with HAVING. |
| Merge basic | 1.101,75 μs | 69.090,62 μs | 67.988,87 μs | 98,41% | :white_check_mark: | Provider-specific alias for the upsert path. |
| Multi-join aggregate | 634,03 μs | 1.957,07 μs | 1.323,03 μs | 67,6% | :white_check_mark: | Complex comparison benchmark for multi-join aggregate workloads. |
| Outer apply projection | 696,52 μs | 1.690,25 μs | 993,73 μs | 58,79% | :white_check_mark: | Complex query benchmark using OUTER APPLY or LEFT LATERAL semantics. |
| Paged name projection | 426,30 μs | 1.823,83 μs | 1.397,53 μs | 76,63% | :white_check_mark: | Complex query benchmark for ordered pagination across dialects. |
| Parse auto-dialect TOP/LIMIT/FETCH | 18,07 μs | N/A | - | - | - | Parser benchmark for automatic pagination dialect adaptation. |
| Parse complex join | 10,23 μs | N/A | - | - | - | Parser-focused benchmark for larger join trees and predicates. |
| Parse insert returning | 18,67 μs | N/A | - | - | - | Parser benchmark for INSERT ... RETURNING flows. |
| Parse on conflict do update | 26,33 μs | N/A | - | - | - | Parser benchmark for PostgreSQL/SQLite style UPSERT syntax handling. |
| Parse simple select | 14,03 μs | N/A | - | - | - | Parser-focused benchmark to isolate simple SELECT parsing cost. |
| Partition pruning select | 512,65 μs | N/A | - | - | - | Backlog benchmark for partition-pruned read paths. |
| Pivot count | 451,13 μs | 1.997,00 μs | 1.545,87 μs | 77,41% | :white_check_mark: | Backlog benchmark for PIVOT/UNPIVOT style transformation. |
| Returning insert | 864,12 μs | 57.681,88 μs | 56.817,77 μs | 98,5% | :white_check_mark: | MariaDB-specific INSERT RETURNING benchmark; other providers fall back to a plain insert path. |
| Returning update | 908,70 μs | 67.977,65 μs | 67.068,95 μs | 98,66% | :white_check_mark: | Provider-specific alias for a plain update/readback path when RETURNING or OUTPUT is unavailable. |
| Select BETWEEN LIKE ORDER BY | 476,60 μs | 1.754,33 μs | 1.277,73 μs | 72,83% | :white_check_mark: | Combined predicate and ordering benchmark using BETWEEN, LIKE, and ORDER BY. |
| Select correlated count | 745,30 μs | 1.914,43 μs | 1.169,13 μs | 61,07% | :white_check_mark: | Complex comparison benchmark for correlated subquery aggregation. |
| Select EXISTS predicate | 461,50 μs | 2.106,07 μs | 1.644,57 μs | 78,09% | :white_check_mark: | Complex comparison benchmark for EXISTS subqueries over users/orders datasets. |
| Select IN subquery | 695,97 μs | 2.201,30 μs | 1.505,33 μs | 68,38% | :white_check_mark: | Complex query benchmark using an IN sub-select predicate. |
| Select LEFT JOIN anti-join | 477,50 μs | 1.382,08 μs | 904,58 μs | 65,45% | :white_check_mark: | Complex query benchmark using LEFT JOIN ... IS NULL anti-join semantics. |
| Select NOT EXISTS predicate | 561,88 μs | 1.679,55 μs | 1.117,67 μs | 66,55% | :white_check_mark: | Complex query benchmark using NOT EXISTS with a correlated subquery. |
| Select NOT IN subquery | 747,78 μs | 2.487,47 μs | 1.739,68 μs | 69,94% | :white_check_mark: | Complex query benchmark using a NOT IN sub-select predicate. |
| Select scalar CASE matrix | 777,58 μs | 1.843,60 μs | 1.066,02 μs | 57,82% | :white_check_mark: | Complex query benchmark combining scalar subqueries and CASE expressions. |
| Select scalar subquery | 356,33 μs | 2.154,67 μs | 1.798,33 μs | 83,46% | :white_check_mark: | Complex query benchmark using a scalar sub-select. |
| UNION ALL projection | 481,83 μs | 1.838,60 μs | 1.356,77 μs | 73,79% | :white_check_mark: | Complex comparison benchmark for UNION ALL projections. |
| UNION projection | 489,22 μs | 1.891,23 μs | 1.402,02 μs | 74,13% | :white_check_mark: | Complex query benchmark for UNION over compatible projections. |
| Window FIRST_VALUE and LAST_VALUE | 568,27 μs | 193,07 μs | -375,20 μs | -194,34% | :x: | Backlog benchmark for first/last value window functions. |
| Window LAG | 605,17 μs | 1.590,88 μs | 985,72 μs | 61,96% | :white_check_mark: | Backlog benchmark for LAG/analytic window processing. |
| Window LEAD | 451,20 μs | 2.040,78 μs | 1.589,58 μs | 77,89% | :white_check_mark: | Backlog benchmark for LEAD/analytic window processing. |
| Window NTH_VALUE | 3,10 μs | 43,00 μs | 39,90 μs | 92,79% | :white_check_mark: | Backlog benchmark for NTH_VALUE window function. |
| Window NTILE | 489,83 μs | 180,73 μs | -309,10 μs | -171,03% | :x: | Backlog benchmark for NTILE distribution windows. |
| Window PERCENT_RANK and CUME_DIST | 711,72 μs | 207,43 μs | -504,28 μs | -243,11% | :x: | Backlog benchmark for percentile distribution windows. |
| Window RANK and DENSE_RANK | 1.190,32 μs | 183,80 μs | -1.006,52 μs | -547,62% | :x: | Backlog benchmark for ranking window functions. |
| Window ROW_NUMBER | 451,40 μs | 2.194,58 μs | 1.743,18 μs | 79,43% | :white_check_mark: | Backlog benchmark for ROW_NUMBER window function. |
| **Batch** |  |  |  |  |  |  |
| Batch insert 10 | 731,25 μs | 46.404,18 μs | 45.672,93 μs | 98,42% | :white_check_mark: | Multi-statement / runner-oriented batch insert scenario. |
| Batch insert 100 | 1.503,33 μs | 60.747,78 μs | 59.244,45 μs | 97,53% | :white_check_mark: | Multi-statement / runner-oriented batch insert 100 scenario. |
| Batch mixed read/write | 993,00 μs | 60.138,43 μs | 59.145,43 μs | 98,35% | :white_check_mark: | Mixed DML and query batch flow closer to real application scripts. |
| Batch non-query | 737,32 μs | 60.350,38 μs | 59.613,07 μs | 98,78% | :white_check_mark: | Benchmark for pure non-query batch execution. |
| Batch reader multi-result | 794,75 μs | 56.829,38 μs | 56.034,63 μs | 98,6% | :white_check_mark: | ExecuteReader and multi-result batch flow. |
| Batch scalar | 1.046,40 μs | 64.269,47 μs | 63.223,07 μs | 98,37% | :white_check_mark: | Multi-statement scalar pipeline benchmark. |
| Batch transaction control | 529,47 μs | 38.690,57 μs | 38.161,10 μs | 98,63% | :white_check_mark: | Batch flow with BEGIN/COMMIT/ROLLBACK or equivalent transaction control. |
| Insert batch 10 | 1.270,40 μs | 115.346,07 μs | 114.075,67 μs | 98,9% | :white_check_mark: | New benchmark for smaller batch size to complement InsertBatch100. |
| Insert batch 100 | 4.071,97 μs | 1.083.610,57 μs | 1.079.538,60 μs | 99,62% | :white_check_mark: | Measures the insertion of one hundred rows in a sequential batch workload. |
| Insert batch 100 parallel | 4.380,05 μs | 409.445,78 μs | 405.065,73 μs | 98,93% | :white_check_mark: | Priority benchmark to measure concurrent batch insert throughput. |
| Parse multi-statement batch | 20,77 μs | N/A | - | - | - | Parser benchmark for multi-statement scripts and batch splitting. |
| Row count in batch | 657,27 μs | 44.962,28 μs | 44.305,02 μs | 98,54% | :white_check_mark: | Rowcount tracking across batch statements. |
| **Core** |  |  |  |  |  |  |
| Connection open | 79,97 μs | 20.352,13 μs | 20.272,17 μs | 99,61% | :white_check_mark: | Measures the overhead to create and open a fresh provider connection. |
| Delete by PK | 1.084,82 μs | 66.722,80 μs | 65.637,98 μs | 98,37% | :white_check_mark: | Measures deleting one row identified by primary key. |
| Insert custom start id | 888,57 μs | 81.380,87 μs | 80.492,30 μs | 98,91% | :white_check_mark: | Measures inserting rows starting from a custom id. |
| Insert single row | 928,63 μs | 41.697,27 μs | 40.768,63 μs | 97,77% | :white_check_mark: | Measures a single-row insert path end-to-end. |
| Parameter date and currency matrix | N/A | N/A | - | - | - | Benchmark for typed parameter projection across date and currency values. |
| Parameter insert single | 928,53 μs | 45.837,70 μs | 44.909,17 μs | 97,97% | :white_check_mark: | Benchmark for binding parameters in a single-row INSERT. |
| Parameter projection | 1.123,12 μs | 34.296,40 μs | 33.173,28 μs | 96,73% | :white_check_mark: | Benchmark for binding a broad set of parameter types in a scalar projection. |
| Parameter round trip matrix | N/A | N/A | - | - | - | Benchmark for a typed insert/select round trip over user columns. |
| Parameter select by id | N/A | N/A | - | - | - | Benchmark for a parameterized lookup by id over a seeded users table. |
| Parameter select by name | N/A | N/A | - | - | - | Benchmark for a parameterized lookup by name over a seeded users table. |
| Row count after insert | 537,00 μs | 39.852,17 μs | 39.315,17 μs | 98,65% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-insert tracking. |
| Row count after select | 321,50 μs | 1.733,57 μs | 1.412,07 μs | 81,45% | :white_check_mark: | FOUND_ROWS()/rowcount-style post-select tracking. |
| Row count after update | 710,47 μs | 62.226,77 μs | 61.516,30 μs | 98,86% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-update tracking. |
| Select by PK | 396,83 μs | 2.219,70 μs | 1.822,87 μs | 82,12% | :white_check_mark: | Measures point lookup by primary key. |
| Select join | 440,53 μs | 1.457,80 μs | 1.017,27 μs | 69,78% | :white_check_mark: | Measures a representative joined read query across benchmark tables. |
| Sequence next value | 412,63 μs | 2.805,23 μs | 2.392,60 μs | 85,29% | :white_check_mark: | Measures obtaining the next value from a database sequence or equivalent. |
| Stored procedure call | 423,20 μs | N/A | - | - | - | Benchmark for calling a registered stored procedure in the mock runtime. |
| Typed field and function blend | N/A | N/A | - | - | - | Typed inserts followed by common scalar functions over numeric, text, and temporal columns. |
| Typed field calculation matrix | N/A | N/A | - | - | - | Large projection query over typed columns with casts, arithmetic, and predicates. |
| Typed field cast calculation matrix | N/A | N/A | - | - | - | Typed inserts followed by casts, arithmetic, and boolean-style calculations. |
| Typed field compound predicate matrix | N/A | N/A | - | - | - | Typed inserts followed by a compound predicate count over text and null checks. |
| Typed field function matrix | N/A | N/A | - | - | - | Large projection query over typed columns with common SQL functions. |
| Typed field null comparison matrix | N/A | N/A | - | - | - | Typed inserts followed by null-handling and comparison predicates. |
| Typed field predicate matrix | N/A | N/A | - | - | - | Typed inserts followed by LIKE, BETWEEN, and null predicates. |
| Typed field text case matrix | N/A | N/A | - | - | - | Typed inserts followed by case conversion, trimming, and text predicates. |
| Typed field text length matrix | N/A | N/A | - | - | - | Typed inserts followed by text length, trim, and comparison projections. |
| Update by PK | 916,63 μs | 64.611,58 μs | 63.694,95 μs | 98,58% | :white_check_mark: | Measures updating one row identified by primary key. |
| Upsert | 1.098,90 μs | 70.742,60 μs | 69.643,70 μs | 98,45% | :white_check_mark: | Measures the provider-specific upsert path. |
| **Dialect** |  |  |  |  |  |  |
| Execute block SQLSTATE 23000 | N/A | N/A | - | - | - | Firebird EXECUTE BLOCK benchmark that traps SQLSTATE 23000. |
| Parse string aggregate within group | 14,52 μs | N/A | - | - | - | Parser benchmark for ordered-set aggregate syntax. |
| String aggregate | 351,43 μs | 1.959,53 μs | 1.608,10 μs | 82,07% | :white_check_mark: | Measures provider string aggregation with default ordering/shape. |
| String aggregate custom separator | 559,77 μs | 1.870,37 μs | 1.310,60 μs | 70,07% | :white_check_mark: | Aggregate concatenation with custom separator benchmark. |
| String aggregate distinct | 597,77 μs | 1.626,13 μs | 1.028,37 μs | 63,24% | :white_check_mark: | DISTINCT aggregate concatenation benchmark. |
| String aggregate large group | 763,50 μs | 2.120,18 μs | 1.356,68 μs | 63,99% | :white_check_mark: | Large-group concatenation benchmark to stress aggregation engine. |
| String aggregate ordered | 663,23 μs | 2.059,13 μs | 1.395,90 μs | 67,79% | :white_check_mark: | Ordered STRING_AGG / GROUP_CONCAT / LISTAGG benchmark. |
| **Json** |  |  |  |  |  |  |
| JSON insert cast | 158,30 μs | 1.748,75 μs | 1.590,45 μs | 90,95% | :white_check_mark: | JSON insert/extract flow including type coercion and cast overhead. |
| JSON path read | 203,07 μs | 1.697,30 μs | 1.494,23 μs | 88,04% | :white_check_mark: | Path-oriented JSON extraction with nested traversal. |
| JSON scalar read | 159,92 μs | 1.804,70 μs | 1.644,78 μs | 91,14% | :white_check_mark: | JSON_VALUE / JSON_EXTRACT / operator-based scalar access. |
| Parse JSON extract | 20,60 μs | N/A | - | - | - | Parser benchmark for JSON path extraction expressions. |
| **Setup** |  |  |  |  |  |  |
| Create schema | 343,32 μs | 23.131,35 μs | 22.788,03 μs | 98,52% | :white_check_mark: | Measures the cost to create the base benchmark schema and required objects. |
| Create table with FK | 603,18 μs | 80.654,75 μs | 80.051,57 μs | 99,25% | :white_check_mark: | Measures the cost to create the benchmark users and orders tables with a foreign-key relationship. |
| Create table with FK insert | 520,23 μs | 80.519,22 μs | 79.998,98 μs | 99,35% | :white_check_mark: | Measures the cost to create the foreign-key tables and insert a referenced row. |
| Drop table | 280,33 μs | 28.504,00 μs | 28.223,67 μs | 99,02% | :white_check_mark: | Measures the cost to drop the benchmark users table created by the DDL workflow. |
| **Temporal** |  |  |  |  |  |  |
| Date scalar | 132,37 μs | 1.548,87 μs | 1.416,50 μs | 91,45% | :white_check_mark: | Measures a representative scalar date/time expression. |
| Temporal current timestamp | 189,13 μs | 2.456,68 μs | 2.267,55 μs | 92,3% | :white_check_mark: | CURRENT_TIMESTAMP / NOW / GETDATE / SYSTIMESTAMP benchmark. |
| Temporal DATEADD | 337,22 μs | 2.509,97 μs | 2.172,75 μs | 86,56% | :white_check_mark: | DATEADD / DATE_ADD / TIMESTAMPADD cross-dialect benchmark. |
| Temporal NOW in ORDER BY | 342,80 μs | 2.911,40 μs | 2.568,60 μs | 88,23% | :white_check_mark: | Sort/order benchmark involving current time expressions. |
| Temporal NOW in WHERE | 159,77 μs | 2.843,35 μs | 2.683,58 μs | 94,38% | :white_check_mark: | Predicate evaluation with current time function. |
| **Transactions** |  |  |  |  |  |  |
| Nested savepoint flow | 1.270,07 μs | 61.291,17 μs | 60.021,10 μs | 97,93% | :white_check_mark: | Benchmark for nested savepoint orchestration in realistic transactional flows. |
| Release savepoint | 7,07 μs | 1,63 μs | -5,43 μs | -332,68% | :x: | Benchmark for RELEASE SAVEPOINT handling. |
| Rollback to savepoint | 1.132,85 μs | 47.679,13 μs | 46.546,28 μs | 97,62% | :white_check_mark: | Benchmark for rollback-to-savepoint and snapshot restoration. |
| Savepoint create | 93,33 μs | 4.425,97 μs | 4.332,63 μs | 97,89% | :white_check_mark: | Benchmark for SAVEPOINT creation cost and transaction state tracking. |
| Transaction commit | 921,15 μs | 44.170,13 μs | 43.248,98 μs | 97,91% | :white_check_mark: | Measures transaction commit overhead for a small write workload. |
| Transaction rollback | 1.031,77 μs | 39.363,17 μs | 38.331,40 μs | 97,38% | :white_check_mark: | Measures transaction rollback overhead for a small write workload. |

Source files:
- ./../../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.SqlServer_DbSqlLikeMem_Benchmarks-report.html
- ./../../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.SqlServer_Testcontainers_Benchmarks-report.html

## SQL Azure

| Feature | DbSqlLikeMem | External | Diff | Percent | Result | Description |
|---|---:|---:|---:|---:|:---:|:---:|
| **AdvancedQuery** |  |  |  |  |  |  |
| Cross apply projection | 735,55 μs | N/A | - | - | - | Complex query benchmark using CROSS APPLY or LATERAL semantics. |
| CTE simple | 382,83 μs | N/A | - | - | - | Backlog benchmark for common table expressions. |
| Distinct projection | 458,50 μs | N/A | - | - | - | Complex comparison benchmark for DISTINCT projection and deduplication. |
| Group by HAVING | 555,85 μs | N/A | - | - | - | Complex comparison benchmark for grouped aggregates with HAVING. |
| Merge basic | 1.318,80 μs | N/A | - | - | - | Provider-specific alias for the upsert path. |
| Multi-join aggregate | 725,95 μs | N/A | - | - | - | Complex comparison benchmark for multi-join aggregate workloads. |
| Outer apply projection | 671,13 μs | N/A | - | - | - | Complex query benchmark using OUTER APPLY or LEFT LATERAL semantics. |
| Paged name projection | 523,12 μs | pending | - | - | - | Complex query benchmark for ordered pagination across dialects. |
| Parse auto-dialect TOP/LIMIT/FETCH | 9,30 μs | N/A | - | - | - | Parser benchmark for automatic pagination dialect adaptation. |
| Parse complex join | 11,77 μs | N/A | - | - | - | Parser-focused benchmark for larger join trees and predicates. |
| Parse insert returning | 15,90 μs | N/A | - | - | - | Parser benchmark for INSERT ... RETURNING flows. |
| Parse on conflict do update | 12,12 μs | N/A | - | - | - | Parser benchmark for PostgreSQL/SQLite style UPSERT syntax handling. |
| Parse simple select | 18,82 μs | N/A | - | - | - | Parser-focused benchmark to isolate simple SELECT parsing cost. |
| Partition pruning select | 441,53 μs | N/A | - | - | - | Backlog benchmark for partition-pruned read paths. |
| Pivot count | 434,67 μs | N/A | - | - | - | Backlog benchmark for PIVOT/UNPIVOT style transformation. |
| Returning insert | 713,03 μs | N/A | - | - | - | MariaDB-specific INSERT RETURNING benchmark; other providers fall back to a plain insert path. |
| Returning update | 877,80 μs | N/A | - | - | - | Provider-specific alias for a plain update/readback path when RETURNING or OUTPUT is unavailable. |
| Select BETWEEN LIKE ORDER BY | 391,50 μs | pending | - | - | - | Combined predicate and ordering benchmark using BETWEEN, LIKE, and ORDER BY. |
| Select correlated count | 673,23 μs | N/A | - | - | - | Complex comparison benchmark for correlated subquery aggregation. |
| Select EXISTS predicate | 553,73 μs | N/A | - | - | - | Complex comparison benchmark for EXISTS subqueries over users/orders datasets. |
| Select IN subquery | 627,98 μs | N/A | - | - | - | Complex query benchmark using an IN sub-select predicate. |
| Select LEFT JOIN anti-join | 472,65 μs | pending | - | - | - | Complex query benchmark using LEFT JOIN ... IS NULL anti-join semantics. |
| Select NOT EXISTS predicate | 574,93 μs | pending | - | - | - | Complex query benchmark using NOT EXISTS with a correlated subquery. |
| Select NOT IN subquery | 575,88 μs | pending | - | - | - | Complex query benchmark using a NOT IN sub-select predicate. |
| Select scalar CASE matrix | 748,93 μs | pending | - | - | - | Complex query benchmark combining scalar subqueries and CASE expressions. |
| Select scalar subquery | 226,02 μs | N/A | - | - | - | Complex query benchmark using a scalar sub-select. |
| UNION ALL projection | 535,60 μs | N/A | - | - | - | Complex comparison benchmark for UNION ALL projections. |
| UNION projection | 471,33 μs | pending | - | - | - | Complex query benchmark for UNION over compatible projections. |
| Window FIRST_VALUE and LAST_VALUE | 510,13 μs | pending | - | - | - | Backlog benchmark for first/last value window functions. |
| Window LAG | 549,70 μs | N/A | - | - | - | Backlog benchmark for LAG/analytic window processing. |
| Window LEAD | 409,07 μs | pending | - | - | - | Backlog benchmark for LEAD/analytic window processing. |
| Window NTH_VALUE | 9,30 μs | pending | - | - | - | Backlog benchmark for NTH_VALUE window function. |
| Window NTILE | 450,20 μs | pending | - | - | - | Backlog benchmark for NTILE distribution windows. |
| Window PERCENT_RANK and CUME_DIST | 754,65 μs | pending | - | - | - | Backlog benchmark for percentile distribution windows. |
| Window RANK and DENSE_RANK | 1.259,83 μs | pending | - | - | - | Backlog benchmark for ranking window functions. |
| Window ROW_NUMBER | 506,17 μs | N/A | - | - | - | Backlog benchmark for ROW_NUMBER window function. |
| **Batch** |  |  |  |  |  |  |
| Batch insert 10 | 867,00 μs | N/A | - | - | - | Multi-statement / runner-oriented batch insert scenario. |
| Batch insert 100 | 1.402,87 μs | N/A | - | - | - | Multi-statement / runner-oriented batch insert 100 scenario. |
| Batch mixed read/write | 973,62 μs | N/A | - | - | - | Mixed DML and query batch flow closer to real application scripts. |
| Batch non-query | 875,17 μs | N/A | - | - | - | Benchmark for pure non-query batch execution. |
| Batch reader multi-result | 860,20 μs | N/A | - | - | - | ExecuteReader and multi-result batch flow. |
| Batch scalar | 731,35 μs | N/A | - | - | - | Multi-statement scalar pipeline benchmark. |
| Batch transaction control | 564,63 μs | N/A | - | - | - | Batch flow with BEGIN/COMMIT/ROLLBACK or equivalent transaction control. |
| Insert batch 10 | 1.460,70 μs | N/A | - | - | - | New benchmark for smaller batch size to complement InsertBatch100. |
| Insert batch 100 | 3.563,93 μs | N/A | - | - | - | Measures the insertion of one hundred rows in a sequential batch workload. |
| Insert batch 100 parallel | 4.620,73 μs | N/A | - | - | - | Priority benchmark to measure concurrent batch insert throughput. |
| Parse multi-statement batch | 18,13 μs | N/A | - | - | - | Parser benchmark for multi-statement scripts and batch splitting. |
| Row count in batch | 633,05 μs | N/A | - | - | - | Rowcount tracking across batch statements. |
| **Core** |  |  |  |  |  |  |
| Connection open | 68,57 μs | N/A | - | - | - | Measures the overhead to create and open a fresh provider connection. |
| Delete by PK | 1.020,95 μs | N/A | - | - | - | Measures deleting one row identified by primary key. |
| Insert custom start id | 896,40 μs | N/A | - | - | - | Measures inserting rows starting from a custom id. |
| Insert single row | 786,95 μs | N/A | - | - | - | Measures a single-row insert path end-to-end. |
| Parameter date and currency matrix | N/A | N/A | - | - | - | Benchmark for typed parameter projection across date and currency values. |
| Parameter insert single | 999,37 μs | pending | - | - | - | Benchmark for binding parameters in a single-row INSERT. |
| Parameter projection | 1.194,00 μs | pending | - | - | - | Benchmark for binding a broad set of parameter types in a scalar projection. |
| Parameter round trip matrix | N/A | N/A | - | - | - | Benchmark for a typed insert/select round trip over user columns. |
| Parameter select by id | N/A | N/A | - | - | - | Benchmark for a parameterized lookup by id over a seeded users table. |
| Parameter select by name | N/A | N/A | - | - | - | Benchmark for a parameterized lookup by name over a seeded users table. |
| Row count after insert | 614,30 μs | N/A | - | - | - | ROWCOUNT/ROW_COUNT/CHANGES style post-insert tracking. |
| Row count after select | 387,28 μs | N/A | - | - | - | FOUND_ROWS()/rowcount-style post-select tracking. |
| Row count after update | 777,70 μs | N/A | - | - | - | ROWCOUNT/ROW_COUNT/CHANGES style post-update tracking. |
| Select by PK | 453,80 μs | N/A | - | - | - | Measures point lookup by primary key. |
| Select join | 500,17 μs | N/A | - | - | - | Measures a representative joined read query across benchmark tables. |
| Sequence next value | 386,60 μs | N/A | - | - | - | Measures obtaining the next value from a database sequence or equivalent. |
| Stored procedure call | 245,00 μs | N/A | - | - | - | Benchmark for calling a registered stored procedure in the mock runtime. |
| Typed field and function blend | N/A | N/A | - | - | - | Typed inserts followed by common scalar functions over numeric, text, and temporal columns. |
| Typed field calculation matrix | N/A | N/A | - | - | - | Large projection query over typed columns with casts, arithmetic, and predicates. |
| Typed field cast calculation matrix | N/A | N/A | - | - | - | Typed inserts followed by casts, arithmetic, and boolean-style calculations. |
| Typed field compound predicate matrix | N/A | N/A | - | - | - | Typed inserts followed by a compound predicate count over text and null checks. |
| Typed field function matrix | N/A | N/A | - | - | - | Large projection query over typed columns with common SQL functions. |
| Typed field null comparison matrix | N/A | N/A | - | - | - | Typed inserts followed by null-handling and comparison predicates. |
| Typed field predicate matrix | N/A | N/A | - | - | - | Typed inserts followed by LIKE, BETWEEN, and null predicates. |
| Typed field text case matrix | N/A | N/A | - | - | - | Typed inserts followed by case conversion, trimming, and text predicates. |
| Typed field text length matrix | N/A | N/A | - | - | - | Typed inserts followed by text length, trim, and comparison projections. |
| Update by PK | 995,68 μs | N/A | - | - | - | Measures updating one row identified by primary key. |
| Upsert | 1.231,83 μs | N/A | - | - | - | Measures the provider-specific upsert path. |
| **Dialect** |  |  |  |  |  |  |
| Execute block SQLSTATE 23000 | N/A | N/A | - | - | - | Firebird EXECUTE BLOCK benchmark that traps SQLSTATE 23000. |
| Parse string aggregate within group | 17,40 μs | N/A | - | - | - | Parser benchmark for ordered-set aggregate syntax. |
| String aggregate | 378,23 μs | N/A | - | - | - | Measures provider string aggregation with default ordering/shape. |
| String aggregate custom separator | 565,17 μs | N/A | - | - | - | Aggregate concatenation with custom separator benchmark. |
| String aggregate distinct | 627,60 μs | N/A | - | - | - | DISTINCT aggregate concatenation benchmark. |
| String aggregate large group | 738,07 μs | N/A | - | - | - | Large-group concatenation benchmark to stress aggregation engine. |
| String aggregate ordered | 547,83 μs | N/A | - | - | - | Ordered STRING_AGG / GROUP_CONCAT / LISTAGG benchmark. |
| **Json** |  |  |  |  |  |  |
| JSON insert cast | 154,65 μs | N/A | - | - | - | JSON insert/extract flow including type coercion and cast overhead. |
| JSON path read | 147,20 μs | N/A | - | - | - | Path-oriented JSON extraction with nested traversal. |
| JSON scalar read | 248,42 μs | N/A | - | - | - | JSON_VALUE / JSON_EXTRACT / operator-based scalar access. |
| Parse JSON extract | 16,82 μs | N/A | - | - | - | Parser benchmark for JSON path extraction expressions. |
| **Setup** |  |  |  |  |  |  |
| Create schema | 319,60 μs | N/A | - | - | - | Measures the cost to create the base benchmark schema and required objects. |
| Create table with FK | 468,65 μs | N/A | - | - | - | Measures the cost to create the benchmark users and orders tables with a foreign-key relationship. |
| Create table with FK insert | 409,50 μs | N/A | - | - | - | Measures the cost to create the foreign-key tables and insert a referenced row. |
| Drop table | 252,95 μs | N/A | - | - | - | Measures the cost to drop the benchmark users table created by the DDL workflow. |
| **Temporal** |  |  |  |  |  |  |
| Date scalar | 118,55 μs | N/A | - | - | - | Measures a representative scalar date/time expression. |
| Temporal current timestamp | 94,10 μs | N/A | - | - | - | CURRENT_TIMESTAMP / NOW / GETDATE / SYSTIMESTAMP benchmark. |
| Temporal DATEADD | 340,02 μs | N/A | - | - | - | DATEADD / DATE_ADD / TIMESTAMPADD cross-dialect benchmark. |
| Temporal NOW in ORDER BY | 269,48 μs | N/A | - | - | - | Sort/order benchmark involving current time expressions. |
| Temporal NOW in WHERE | 159,17 μs | N/A | - | - | - | Predicate evaluation with current time function. |
| **Transactions** |  |  |  |  |  |  |
| Nested savepoint flow | 1.121,70 μs | N/A | - | - | - | Benchmark for nested savepoint orchestration in realistic transactional flows. |
| Release savepoint | 8,33 μs | N/A | - | - | - | Benchmark for RELEASE SAVEPOINT handling. |
| Rollback to savepoint | 961,92 μs | N/A | - | - | - | Benchmark for rollback-to-savepoint and snapshot restoration. |
| Savepoint create | 106,50 μs | N/A | - | - | - | Benchmark for SAVEPOINT creation cost and transaction state tracking. |
| Transaction commit | 920,73 μs | N/A | - | - | - | Measures transaction commit overhead for a small write workload. |
| Transaction rollback | 786,10 μs | N/A | - | - | - | Measures transaction rollback overhead for a small write workload. |

Source files:
- ./../../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.SqlAzure_DbSqlLikeMem_Benchmarks-report.html

## Oracle

| Feature | DbSqlLikeMem | Testcontainers | Diff | Percent | Result | Description |
|---|---:|---:|---:|---:|:---:|:---:|
| **AdvancedQuery** |  |  |  |  |  |  |
| Cross apply projection | 628,53 μs | 1.363,23 μs | 734,70 μs | 53,89% | :white_check_mark: | Complex query benchmark using CROSS APPLY or LATERAL semantics. |
| CTE simple | 349,73 μs | 1.948,63 μs | 1.598,90 μs | 82,05% | :white_check_mark: | Backlog benchmark for common table expressions. |
| Distinct projection | 448,50 μs | 1.274,67 μs | 826,17 μs | 64,81% | :white_check_mark: | Complex comparison benchmark for DISTINCT projection and deduplication. |
| Group by HAVING | 661,88 μs | 1.363,90 μs | 702,02 μs | 51,47% | :white_check_mark: | Complex comparison benchmark for grouped aggregates with HAVING. |
| Merge basic | N/A | N/A | - | - | - | Provider-specific alias for the upsert path. |
| Multi-join aggregate | 793,87 μs | 1.644,20 μs | 850,33 μs | 51,72% | :white_check_mark: | Complex comparison benchmark for multi-join aggregate workloads. |
| Outer apply projection | 580,98 μs | 1.435,08 μs | 854,10 μs | 59,52% | :white_check_mark: | Complex query benchmark using OUTER APPLY or LEFT LATERAL semantics. |
| Paged name projection | 398,28 μs | 1.218,87 μs | 820,58 μs | 67,32% | :white_check_mark: | Complex query benchmark for ordered pagination across dialects. |
| Parse auto-dialect TOP/LIMIT/FETCH | 9,10 μs | N/A | - | - | - | Parser benchmark for automatic pagination dialect adaptation. |
| Parse complex join | 11,23 μs | N/A | - | - | - | Parser-focused benchmark for larger join trees and predicates. |
| Parse insert returning | 15,78 μs | N/A | - | - | - | Parser benchmark for INSERT ... RETURNING flows. |
| Parse on conflict do update | 14,13 μs | N/A | - | - | - | Parser benchmark for PostgreSQL/SQLite style UPSERT syntax handling. |
| Parse simple select | 9,72 μs | N/A | - | - | - | Parser-focused benchmark to isolate simple SELECT parsing cost. |
| Partition pruning select | 369,83 μs | N/A | - | - | - | Backlog benchmark for partition-pruned read paths. |
| Pivot count | N/A | N/A | - | - | - | Backlog benchmark for PIVOT/UNPIVOT style transformation. |
| Returning insert | 698,18 μs | 181.503,53 μs | 180.805,35 μs | 99,62% | :white_check_mark: | MariaDB-specific INSERT RETURNING benchmark; other providers fall back to a plain insert path. |
| Returning update | 654,90 μs | 148.225,43 μs | 147.570,53 μs | 99,56% | :white_check_mark: | Provider-specific alias for a plain update/readback path when RETURNING or OUTPUT is unavailable. |
| Select BETWEEN LIKE ORDER BY | 551,73 μs | 1.258,97 μs | 707,23 μs | 56,18% | :white_check_mark: | Combined predicate and ordering benchmark using BETWEEN, LIKE, and ORDER BY. |
| Select correlated count | 614,18 μs | 1.299,27 μs | 685,08 μs | 52,73% | :white_check_mark: | Complex comparison benchmark for correlated subquery aggregation. |
| Select EXISTS predicate | 556,50 μs | 1.713,92 μs | 1.157,42 μs | 67,53% | :white_check_mark: | Complex comparison benchmark for EXISTS subqueries over users/orders datasets. |
| Select IN subquery | 547,33 μs | 1.674,47 μs | 1.127,13 μs | 67,31% | :white_check_mark: | Complex query benchmark using an IN sub-select predicate. |
| Select LEFT JOIN anti-join | 638,60 μs | 1.501,73 μs | 863,13 μs | 57,48% | :white_check_mark: | Complex query benchmark using LEFT JOIN ... IS NULL anti-join semantics. |
| Select NOT EXISTS predicate | 473,80 μs | 1.560,35 μs | 1.086,55 μs | 69,64% | :white_check_mark: | Complex query benchmark using NOT EXISTS with a correlated subquery. |
| Select NOT IN subquery | 463,07 μs | 1.728,80 μs | 1.265,73 μs | 73,21% | :white_check_mark: | Complex query benchmark using a NOT IN sub-select predicate. |
| Select scalar CASE matrix | 691,33 μs | 1.601,47 μs | 910,13 μs | 56,83% | :white_check_mark: | Complex query benchmark combining scalar subqueries and CASE expressions. |
| Select scalar subquery | 308,83 μs | 1.162,38 μs | 853,55 μs | 73,43% | :white_check_mark: | Complex query benchmark using a scalar sub-select. |
| UNION ALL projection | 394,53 μs | 955,87 μs | 561,33 μs | 58,73% | :white_check_mark: | Complex comparison benchmark for UNION ALL projections. |
| UNION projection | 498,00 μs | 1.456,57 μs | 958,57 μs | 65,81% | :white_check_mark: | Complex query benchmark for UNION over compatible projections. |
| Window FIRST_VALUE and LAST_VALUE | 461,92 μs | 71,00 μs | -390,92 μs | -550,59% | :x: | Backlog benchmark for first/last value window functions. |
| Window LAG | 425,97 μs | 1.113,60 μs | 687,63 μs | 61,75% | :white_check_mark: | Backlog benchmark for LAG/analytic window processing. |
| Window LEAD | 501,53 μs | 1.075,10 μs | 573,57 μs | 53,35% | :white_check_mark: | Backlog benchmark for LEAD/analytic window processing. |
| Window NTH_VALUE | 549,47 μs | 66,87 μs | -482,60 μs | -721,73% | :x: | Backlog benchmark for NTH_VALUE window function. |
| Window NTILE | 541,98 μs | 69,83 μs | -472,15 μs | -676,11% | :x: | Backlog benchmark for NTILE distribution windows. |
| Window PERCENT_RANK and CUME_DIST | 580,80 μs | 77,73 μs | -503,07 μs | -647,17% | :x: | Backlog benchmark for percentile distribution windows. |
| Window RANK and DENSE_RANK | 1.218,82 μs | 59,93 μs | -1.158,88 μs | -1933,62% | :x: | Backlog benchmark for ranking window functions. |
| Window ROW_NUMBER | 557,70 μs | 1.741,80 μs | 1.184,10 μs | 67,98% | :white_check_mark: | Backlog benchmark for ROW_NUMBER window function. |
| **Batch** |  |  |  |  |  |  |
| Batch insert 10 | 680,33 μs | 192.994,60 μs | 192.314,27 μs | 99,65% | :white_check_mark: | Multi-statement / runner-oriented batch insert scenario. |
| Batch insert 100 | 845,27 μs | 181.880,45 μs | 181.035,18 μs | 99,54% | :white_check_mark: | Multi-statement / runner-oriented batch insert 100 scenario. |
| Batch mixed read/write | 887,93 μs | 250.423,33 μs | 249.535,40 μs | 99,65% | :white_check_mark: | Mixed DML and query batch flow closer to real application scripts. |
| Batch non-query | 666,92 μs | 148.810,17 μs | 148.143,25 μs | 99,55% | :white_check_mark: | Benchmark for pure non-query batch execution. |
| Batch reader multi-result | 760,20 μs | 187.533,67 μs | 186.773,47 μs | 99,59% | :white_check_mark: | ExecuteReader and multi-result batch flow. |
| Batch scalar | 784,48 μs | 183.940,90 μs | 183.156,42 μs | 99,57% | :white_check_mark: | Multi-statement scalar pipeline benchmark. |
| Batch transaction control | 482,67 μs | 179.655,60 μs | 179.172,93 μs | 99,73% | :white_check_mark: | Batch flow with BEGIN/COMMIT/ROLLBACK or equivalent transaction control. |
| Insert batch 10 | 860,10 μs | 240.705,77 μs | 239.845,67 μs | 99,64% | :white_check_mark: | New benchmark for smaller batch size to complement InsertBatch100. |
| Insert batch 100 | 2.513,17 μs | 643.403,80 μs | 640.890,63 μs | 99,61% | :white_check_mark: | Measures the insertion of one hundred rows in a sequential batch workload. |
| Insert batch 100 parallel | 3.154,77 μs | 415.948,72 μs | 412.793,95 μs | 99,24% | :white_check_mark: | Priority benchmark to measure concurrent batch insert throughput. |
| Parse multi-statement batch | 17,40 μs | N/A | - | - | - | Parser benchmark for multi-statement scripts and batch splitting. |
| Row count in batch | 681,52 μs | 171.726,10 μs | 171.044,58 μs | 99,6% | :white_check_mark: | Rowcount tracking across batch statements. |
| **Core** |  |  |  |  |  |  |
| Connection open | 58,50 μs | 41.675,90 μs | 41.617,40 μs | 99,86% | :white_check_mark: | Measures the overhead to create and open a fresh provider connection. |
| Delete by PK | 755,48 μs | 128.582,22 μs | 127.826,73 μs | 99,41% | :white_check_mark: | Measures deleting one row identified by primary key. |
| Insert custom start id | 776,47 μs | 215.698,53 μs | 214.922,07 μs | 99,64% | :white_check_mark: | Measures inserting rows starting from a custom id. |
| Insert single row | 773,98 μs | 143.954,37 μs | 143.180,38 μs | 99,46% | :white_check_mark: | Measures a single-row insert path end-to-end. |
| Parameter date and currency matrix | N/A | N/A | - | - | - | Benchmark for typed parameter projection across date and currency values. |
| Parameter insert single | 1.014,78 μs | 153.976,03 μs | 152.961,25 μs | 99,34% | :white_check_mark: | Benchmark for binding parameters in a single-row INSERT. |
| Parameter projection | 835,05 μs | 43.247,43 μs | 42.412,38 μs | 98,07% | :white_check_mark: | Benchmark for binding a broad set of parameter types in a scalar projection. |
| Parameter round trip matrix | N/A | N/A | - | - | - | Benchmark for a typed insert/select round trip over user columns. |
| Parameter select by id | N/A | N/A | - | - | - | Benchmark for a parameterized lookup by id over a seeded users table. |
| Parameter select by name | N/A | N/A | - | - | - | Benchmark for a parameterized lookup by name over a seeded users table. |
| Row count after insert | 399,05 μs | 167.331,37 μs | 166.932,32 μs | 99,76% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-insert tracking. |
| Row count after select | 301,37 μs | 2.332,20 μs | 2.030,83 μs | 87,08% | :white_check_mark: | FOUND_ROWS()/rowcount-style post-select tracking. |
| Row count after update | 773,83 μs | 187.943,42 μs | 187.169,58 μs | 99,59% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-update tracking. |
| Select by PK | 251,47 μs | 4.324,17 μs | 4.072,70 μs | 94,18% | :white_check_mark: | Measures point lookup by primary key. |
| Select join | 625,32 μs | 2.173,13 μs | 1.547,82 μs | 71,23% | :white_check_mark: | Measures a representative joined read query across benchmark tables. |
| Sequence next value | 204,10 μs | 2.828,70 μs | 2.624,60 μs | 92,78% | :white_check_mark: | Measures obtaining the next value from a database sequence or equivalent. |
| Stored procedure call | 437,22 μs | N/A | - | - | - | Benchmark for calling a registered stored procedure in the mock runtime. |
| Typed field and function blend | N/A | N/A | - | - | - | Typed inserts followed by common scalar functions over numeric, text, and temporal columns. |
| Typed field calculation matrix | N/A | N/A | - | - | - | Large projection query over typed columns with casts, arithmetic, and predicates. |
| Typed field cast calculation matrix | N/A | N/A | - | - | - | Typed inserts followed by casts, arithmetic, and boolean-style calculations. |
| Typed field compound predicate matrix | N/A | N/A | - | - | - | Typed inserts followed by a compound predicate count over text and null checks. |
| Typed field function matrix | N/A | N/A | - | - | - | Large projection query over typed columns with common SQL functions. |
| Typed field null comparison matrix | N/A | N/A | - | - | - | Typed inserts followed by null-handling and comparison predicates. |
| Typed field predicate matrix | N/A | N/A | - | - | - | Typed inserts followed by LIKE, BETWEEN, and null predicates. |
| Typed field text case matrix | N/A | N/A | - | - | - | Typed inserts followed by case conversion, trimming, and text predicates. |
| Typed field text length matrix | N/A | N/A | - | - | - | Typed inserts followed by text length, trim, and comparison projections. |
| Update by PK | 774,27 μs | 183.836,68 μs | 183.062,42 μs | 99,58% | :white_check_mark: | Measures updating one row identified by primary key. |
| Upsert | 1.192,93 μs | 200.576,37 μs | 199.383,43 μs | 99,41% | :white_check_mark: | Measures the provider-specific upsert path. |
| **Dialect** |  |  |  |  |  |  |
| Execute block SQLSTATE 23000 | N/A | N/A | - | - | - | Firebird EXECUTE BLOCK benchmark that traps SQLSTATE 23000. |
| Parse string aggregate within group | 10,10 μs | N/A | - | - | - | Parser benchmark for ordered-set aggregate syntax. |
| String aggregate | 647,33 μs | 1.399,93 μs | 752,60 μs | 53,76% | :white_check_mark: | Measures provider string aggregation with default ordering/shape. |
| String aggregate custom separator | 672,52 μs | 1.765,03 μs | 1.092,52 μs | 61,9% | :white_check_mark: | Aggregate concatenation with custom separator benchmark. |
| String aggregate distinct | 726,47 μs | 1.933,83 μs | 1.207,37 μs | 62,43% | :white_check_mark: | DISTINCT aggregate concatenation benchmark. |
| String aggregate large group | 745,53 μs | 1.843,67 μs | 1.098,13 μs | 59,56% | :white_check_mark: | Large-group concatenation benchmark to stress aggregation engine. |
| String aggregate ordered | 763,20 μs | 2.059,77 μs | 1.296,57 μs | 62,95% | :white_check_mark: | Ordered STRING_AGG / GROUP_CONCAT / LISTAGG benchmark. |
| **Json** |  |  |  |  |  |  |
| JSON insert cast | 225,80 μs | 1.734,78 μs | 1.508,98 μs | 86,98% | :white_check_mark: | JSON insert/extract flow including type coercion and cast overhead. |
| JSON path read | 170,00 μs | 2.171,57 μs | 2.001,57 μs | 92,17% | :white_check_mark: | Path-oriented JSON extraction with nested traversal. |
| JSON scalar read | 237,53 μs | 2.082,53 μs | 1.845,00 μs | 88,59% | :white_check_mark: | JSON_VALUE / JSON_EXTRACT / operator-based scalar access. |
| Parse JSON extract | 12,70 μs | N/A | - | - | - | Parser benchmark for JSON path extraction expressions. |
| **Setup** |  |  |  |  |  |  |
| Create schema | 382,62 μs | 40.612,20 μs | 40.229,58 μs | 99,06% | :white_check_mark: | Measures the cost to create the base benchmark schema and required objects. |
| Create table with FK | 448,58 μs | 85.098,27 μs | 84.649,68 μs | 99,47% | :white_check_mark: | Measures the cost to create the benchmark users and orders tables with a foreign-key relationship. |
| Create table with FK insert | 375,95 μs | 83.783,20 μs | 83.407,25 μs | 99,55% | :white_check_mark: | Measures the cost to create the foreign-key tables and insert a referenced row. |
| Drop table | 254,12 μs | 46.101,17 μs | 45.847,05 μs | 99,45% | :white_check_mark: | Measures the cost to drop the benchmark users table created by the DDL workflow. |
| **Temporal** |  |  |  |  |  |  |
| Date scalar | 157,33 μs | 1.956,70 μs | 1.799,37 μs | 91,96% | :white_check_mark: | Measures a representative scalar date/time expression. |
| Temporal current timestamp | 112,23 μs | 2.353,63 μs | 2.241,40 μs | 95,23% | :white_check_mark: | CURRENT_TIMESTAMP / NOW / GETDATE / SYSTIMESTAMP benchmark. |
| Temporal DATEADD | 541,13 μs | 1.874,93 μs | 1.333,80 μs | 71,14% | :white_check_mark: | DATEADD / DATE_ADD / TIMESTAMPADD cross-dialect benchmark. |
| Temporal NOW in ORDER BY | 414,75 μs | 2.691,38 μs | 2.276,63 μs | 84,59% | :white_check_mark: | Sort/order benchmark involving current time expressions. |
| Temporal NOW in WHERE | 205,43 μs | 1.419,30 μs | 1.213,87 μs | 85,53% | :white_check_mark: | Predicate evaluation with current time function. |
| **Transactions** |  |  |  |  |  |  |
| Nested savepoint flow | 1.070,17 μs | 162.238,50 μs | 161.168,33 μs | 99,34% | :white_check_mark: | Benchmark for nested savepoint orchestration in realistic transactional flows. |
| Release savepoint | 11,67 μs | 1,70 μs | -9,97 μs | -586,29% | :x: | Benchmark for RELEASE SAVEPOINT handling. |
| Rollback to savepoint | 844,62 μs | 198.713,55 μs | 197.868,93 μs | 99,57% | :white_check_mark: | Benchmark for rollback-to-savepoint and snapshot restoration. |
| Savepoint create | 112,42 μs | 2.433,83 μs | 2.321,42 μs | 95,38% | :white_check_mark: | Benchmark for SAVEPOINT creation cost and transaction state tracking. |
| Transaction commit | 1.004,97 μs | 161.990,45 μs | 160.985,48 μs | 99,38% | :white_check_mark: | Measures transaction commit overhead for a small write workload. |
| Transaction rollback | 763,20 μs | 163.212,80 μs | 162.449,60 μs | 99,53% | :white_check_mark: | Measures transaction rollback overhead for a small write workload. |

Source files:
- ./../../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Oracle_DbSqlLikeMem_Benchmarks-report.html
- ./../../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Oracle_Testcontainers_Benchmarks-report.html

## PostgreSQL / Npgsql

| Feature | DbSqlLikeMem | Testcontainers | Diff | Percent | Result | Description |
|---|---:|---:|---:|---:|:---:|:---:|
| **AdvancedQuery** |  |  |  |  |  |  |
| Cross apply projection | 610,72 μs | 1.004,53 μs | 393,82 μs | 39,2% | :white_check_mark: | Complex query benchmark using CROSS APPLY or LATERAL semantics. |
| CTE simple | 425,25 μs | 1.220,00 μs | 794,75 μs | 65,14% | :white_check_mark: | Backlog benchmark for common table expressions. |
| Distinct projection | 356,88 μs | 1.192,85 μs | 835,97 μs | 70,08% | :white_check_mark: | Complex comparison benchmark for DISTINCT projection and deduplication. |
| Group by HAVING | 515,53 μs | 1.196,93 μs | 681,40 μs | 56,93% | :white_check_mark: | Complex comparison benchmark for grouped aggregates with HAVING. |
| Merge basic | 643,67 μs | 19.634,20 μs | 18.990,53 μs | 96,72% | :white_check_mark: | Provider-specific alias for the upsert path. |
| Multi-join aggregate | 635,93 μs | 1.523,63 μs | 887,70 μs | 58,26% | :white_check_mark: | Complex comparison benchmark for multi-join aggregate workloads. |
| Outer apply projection | 600,53 μs | 1.263,90 μs | 663,37 μs | 52,49% | :white_check_mark: | Complex query benchmark using OUTER APPLY or LEFT LATERAL semantics. |
| Paged name projection | 406,92 μs | 785,33 μs | 378,42 μs | 48,19% | :white_check_mark: | Complex query benchmark for ordered pagination across dialects. |
| Parse auto-dialect TOP/LIMIT/FETCH | 10,43 μs | N/A | - | - | - | Parser benchmark for automatic pagination dialect adaptation. |
| Parse complex join | 14,33 μs | N/A | - | - | - | Parser-focused benchmark for larger join trees and predicates. |
| Parse insert returning | 7,87 μs | N/A | - | - | - | Parser benchmark for INSERT ... RETURNING flows. |
| Parse on conflict do update | 19,47 μs | N/A | - | - | - | Parser benchmark for PostgreSQL/SQLite style UPSERT syntax handling. |
| Parse simple select | 11,43 μs | N/A | - | - | - | Parser-focused benchmark to isolate simple SELECT parsing cost. |
| Partition pruning select | 457,93 μs | N/A | - | - | - | Backlog benchmark for partition-pruned read paths. |
| Pivot count | N/A | N/A | - | - | - | Backlog benchmark for PIVOT/UNPIVOT style transformation. |
| Returning insert | 806,23 μs | 12.469,87 μs | 11.663,63 μs | 93,53% | :white_check_mark: | MariaDB-specific INSERT RETURNING benchmark; other providers fall back to a plain insert path. |
| Returning update | 858,93 μs | 19.983,50 μs | 19.124,57 μs | 95,7% | :white_check_mark: | Provider-specific alias for a plain update/readback path when RETURNING or OUTPUT is unavailable. |
| Select BETWEEN LIKE ORDER BY | 327,23 μs | 1.847,07 μs | 1.519,83 μs | 82,28% | :white_check_mark: | Combined predicate and ordering benchmark using BETWEEN, LIKE, and ORDER BY. |
| Select correlated count | 686,73 μs | 1.999,28 μs | 1.312,55 μs | 65,65% | :white_check_mark: | Complex comparison benchmark for correlated subquery aggregation. |
| Select EXISTS predicate | 498,12 μs | 775,57 μs | 277,45 μs | 35,77% | :white_check_mark: | Complex comparison benchmark for EXISTS subqueries over users/orders datasets. |
| Select IN subquery | 557,98 μs | 1.078,60 μs | 520,62 μs | 48,27% | :white_check_mark: | Complex query benchmark using an IN sub-select predicate. |
| Select LEFT JOIN anti-join | 480,77 μs | 903,10 μs | 422,33 μs | 46,76% | :white_check_mark: | Complex query benchmark using LEFT JOIN ... IS NULL anti-join semantics. |
| Select NOT EXISTS predicate | 376,52 μs | 1.161,83 μs | 785,32 μs | 67,59% | :white_check_mark: | Complex query benchmark using NOT EXISTS with a correlated subquery. |
| Select NOT IN subquery | 512,83 μs | 1.395,63 μs | 882,80 μs | 63,25% | :white_check_mark: | Complex query benchmark using a NOT IN sub-select predicate. |
| Select scalar CASE matrix | 705,20 μs | 1.071,27 μs | 366,07 μs | 34,17% | :white_check_mark: | Complex query benchmark combining scalar subqueries and CASE expressions. |
| Select scalar subquery | 193,03 μs | 1.293,72 μs | 1.100,68 μs | 85,08% | :white_check_mark: | Complex query benchmark using a scalar sub-select. |
| UNION ALL projection | 613,95 μs | 1.706,33 μs | 1.092,38 μs | 64,02% | :white_check_mark: | Complex comparison benchmark for UNION ALL projections. |
| UNION projection | 390,65 μs | 1.186,47 μs | 795,82 μs | 67,07% | :white_check_mark: | Complex query benchmark for UNION over compatible projections. |
| Window FIRST_VALUE and LAST_VALUE | 523,30 μs | 72,53 μs | -450,77 μs | -621,46% | :x: | Backlog benchmark for first/last value window functions. |
| Window LAG | 438,08 μs | 863,02 μs | 424,93 μs | 49,24% | :white_check_mark: | Backlog benchmark for LAG/analytic window processing. |
| Window LEAD | 400,47 μs | 1.015,60 μs | 615,13 μs | 60,57% | :white_check_mark: | Backlog benchmark for LEAD/analytic window processing. |
| Window NTH_VALUE | 483,67 μs | 58,03 μs | -425,63 μs | -733,43% | :x: | Backlog benchmark for NTH_VALUE window function. |
| Window NTILE | 476,27 μs | 75,50 μs | -400,77 μs | -530,82% | :x: | Backlog benchmark for NTILE distribution windows. |
| Window PERCENT_RANK and CUME_DIST | 508,57 μs | 75,43 μs | -433,13 μs | -574,19% | :x: | Backlog benchmark for percentile distribution windows. |
| Window RANK and DENSE_RANK | 1.029,62 μs | 52,75 μs | -976,87 μs | -1851,88% | :x: | Backlog benchmark for ranking window functions. |
| Window ROW_NUMBER | 349,37 μs | 1.435,77 μs | 1.086,40 μs | 75,67% | :white_check_mark: | Backlog benchmark for ROW_NUMBER window function. |
| **Batch** |  |  |  |  |  |  |
| Batch insert 10 | 528,87 μs | 20.386,60 μs | 19.857,73 μs | 97,41% | :white_check_mark: | Multi-statement / runner-oriented batch insert scenario. |
| Batch insert 100 | 1.151,43 μs | 17.578,33 μs | 16.426,90 μs | 93,45% | :white_check_mark: | Multi-statement / runner-oriented batch insert 100 scenario. |
| Batch mixed read/write | 781,77 μs | 22.220,38 μs | 21.438,62 μs | 96,48% | :white_check_mark: | Mixed DML and query batch flow closer to real application scripts. |
| Batch non-query | 832,93 μs | 17.787,83 μs | 16.954,90 μs | 95,32% | :white_check_mark: | Benchmark for pure non-query batch execution. |
| Batch reader multi-result | 607,35 μs | 19.089,43 μs | 18.482,08 μs | 96,82% | :white_check_mark: | ExecuteReader and multi-result batch flow. |
| Batch scalar | 616,60 μs | 15.431,87 μs | 14.815,27 μs | 96% | :white_check_mark: | Multi-statement scalar pipeline benchmark. |
| Batch transaction control | 423,12 μs | 14.876,50 μs | 14.453,38 μs | 97,16% | :white_check_mark: | Batch flow with BEGIN/COMMIT/ROLLBACK or equivalent transaction control. |
| Insert batch 10 | 872,47 μs | 42.190,20 μs | 41.317,73 μs | 97,93% | :white_check_mark: | New benchmark for smaller batch size to complement InsertBatch100. |
| Insert batch 100 | 2.736,90 μs | 344.645,33 μs | 341.908,43 μs | 99,21% | :white_check_mark: | Measures the insertion of one hundred rows in a sequential batch workload. |
| Insert batch 100 parallel | 3.600,45 μs | 161.918,57 μs | 158.318,12 μs | 97,78% | :white_check_mark: | Priority benchmark to measure concurrent batch insert throughput. |
| Parse multi-statement batch | 12,03 μs | N/A | - | - | - | Parser benchmark for multi-statement scripts and batch splitting. |
| Row count in batch | 601,03 μs | 20.010,60 μs | 19.409,57 μs | 97% | :white_check_mark: | Rowcount tracking across batch statements. |
| **Core** |  |  |  |  |  |  |
| Connection open | 96,43 μs | 9.796,17 μs | 9.699,73 μs | 99,02% | :white_check_mark: | Measures the overhead to create and open a fresh provider connection. |
| Delete by PK | 624,90 μs | 19.071,47 μs | 18.446,57 μs | 96,72% | :white_check_mark: | Measures deleting one row identified by primary key. |
| Insert custom start id | 827,77 μs | 23.056,97 μs | 22.229,20 μs | 96,41% | :white_check_mark: | Measures inserting rows starting from a custom id. |
| Insert single row | 567,15 μs | 12.968,00 μs | 12.400,85 μs | 95,63% | :white_check_mark: | Measures a single-row insert path end-to-end. |
| Parameter date and currency matrix | N/A | N/A | - | - | - | Benchmark for typed parameter projection across date and currency values. |
| Parameter insert single | 888,45 μs | 18.106,50 μs | 17.218,05 μs | 95,09% | :white_check_mark: | Benchmark for binding parameters in a single-row INSERT. |
| Parameter projection | 976,05 μs | 13.661,67 μs | 12.685,62 μs | 92,86% | :white_check_mark: | Benchmark for binding a broad set of parameter types in a scalar projection. |
| Parameter round trip matrix | N/A | N/A | - | - | - | Benchmark for a typed insert/select round trip over user columns. |
| Parameter select by id | N/A | N/A | - | - | - | Benchmark for a parameterized lookup by id over a seeded users table. |
| Parameter select by name | N/A | N/A | - | - | - | Benchmark for a parameterized lookup by name over a seeded users table. |
| Row count after insert | 374,77 μs | 22.881,70 μs | 22.506,93 μs | 98,36% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-insert tracking. |
| Row count after select | 284,50 μs | 2.169,75 μs | 1.885,25 μs | 86,89% | :white_check_mark: | FOUND_ROWS()/rowcount-style post-select tracking. |
| Row count after update | 520,77 μs | 30.939,97 μs | 30.419,20 μs | 98,32% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-update tracking. |
| Select by PK | 381,17 μs | 1.005,12 μs | 623,95 μs | 62,08% | :white_check_mark: | Measures point lookup by primary key. |
| Select join | 487,47 μs | 1.034,43 μs | 546,97 μs | 52,88% | :white_check_mark: | Measures a representative joined read query across benchmark tables. |
| Sequence next value | 153,92 μs | 1.898,87 μs | 1.744,95 μs | 91,89% | :white_check_mark: | Measures obtaining the next value from a database sequence or equivalent. |
| Stored procedure call | 403,03 μs | N/A | - | - | - | Benchmark for calling a registered stored procedure in the mock runtime. |
| Typed field and function blend | N/A | N/A | - | - | - | Typed inserts followed by common scalar functions over numeric, text, and temporal columns. |
| Typed field calculation matrix | N/A | N/A | - | - | - | Large projection query over typed columns with casts, arithmetic, and predicates. |
| Typed field cast calculation matrix | N/A | N/A | - | - | - | Typed inserts followed by casts, arithmetic, and boolean-style calculations. |
| Typed field compound predicate matrix | N/A | N/A | - | - | - | Typed inserts followed by a compound predicate count over text and null checks. |
| Typed field function matrix | N/A | N/A | - | - | - | Large projection query over typed columns with common SQL functions. |
| Typed field null comparison matrix | N/A | N/A | - | - | - | Typed inserts followed by null-handling and comparison predicates. |
| Typed field predicate matrix | N/A | N/A | - | - | - | Typed inserts followed by LIKE, BETWEEN, and null predicates. |
| Typed field text case matrix | N/A | N/A | - | - | - | Typed inserts followed by case conversion, trimming, and text predicates. |
| Typed field text length matrix | N/A | N/A | - | - | - | Typed inserts followed by text length, trim, and comparison projections. |
| Update by PK | 903,00 μs | 19.237,70 μs | 18.334,70 μs | 95,31% | :white_check_mark: | Measures updating one row identified by primary key. |
| Upsert | 868,00 μs | 24.818,18 μs | 23.950,18 μs | 96,5% | :white_check_mark: | Measures the provider-specific upsert path. |
| **Dialect** |  |  |  |  |  |  |
| Execute block SQLSTATE 23000 | N/A | N/A | - | - | - | Firebird EXECUTE BLOCK benchmark that traps SQLSTATE 23000. |
| Parse string aggregate within group | 19,08 μs | N/A | - | - | - | Parser benchmark for ordered-set aggregate syntax. |
| String aggregate | 458,73 μs | 1.460,37 μs | 1.001,63 μs | 68,59% | :white_check_mark: | Measures provider string aggregation with default ordering/shape. |
| String aggregate custom separator | 493,07 μs | 1.037,50 μs | 544,43 μs | 52,48% | :white_check_mark: | Aggregate concatenation with custom separator benchmark. |
| String aggregate distinct | 501,60 μs | 1.416,60 μs | 915,00 μs | 64,59% | :white_check_mark: | DISTINCT aggregate concatenation benchmark. |
| String aggregate large group | 520,67 μs | 1.135,93 μs | 615,27 μs | 54,16% | :white_check_mark: | Large-group concatenation benchmark to stress aggregation engine. |
| String aggregate ordered | 507,17 μs | 1.260,90 μs | 753,73 μs | 59,78% | :white_check_mark: | Ordered STRING_AGG / GROUP_CONCAT / LISTAGG benchmark. |
| **Json** |  |  |  |  |  |  |
| JSON insert cast | 344,57 μs | 1.211,37 μs | 866,80 μs | 71,56% | :white_check_mark: | JSON insert/extract flow including type coercion and cast overhead. |
| JSON path read | 236,87 μs | 1.195,30 μs | 958,43 μs | 80,18% | :white_check_mark: | Path-oriented JSON extraction with nested traversal. |
| JSON scalar read | 359,77 μs | 1.126,13 μs | 766,37 μs | 68,05% | :white_check_mark: | JSON_VALUE / JSON_EXTRACT / operator-based scalar access. |
| Parse JSON extract | 12,92 μs | N/A | - | - | - | Parser benchmark for JSON path extraction expressions. |
| **Setup** |  |  |  |  |  |  |
| Create schema | 301,73 μs | 11.111,80 μs | 10.810,07 μs | 97,28% | :white_check_mark: | Measures the cost to create the base benchmark schema and required objects. |
| Create table with FK | 287,63 μs | 30.068,25 μs | 29.780,62 μs | 99,04% | :white_check_mark: | Measures the cost to create the benchmark users and orders tables with a foreign-key relationship. |
| Create table with FK insert | 497,00 μs | 29.583,13 μs | 29.086,13 μs | 98,32% | :white_check_mark: | Measures the cost to create the foreign-key tables and insert a referenced row. |
| Drop table | 233,53 μs | 9.861,97 μs | 9.628,43 μs | 97,63% | :white_check_mark: | Measures the cost to drop the benchmark users table created by the DDL workflow. |
| **Temporal** |  |  |  |  |  |  |
| Date scalar | 204,20 μs | 1.070,07 μs | 865,87 μs | 80,92% | :white_check_mark: | Measures a representative scalar date/time expression. |
| Temporal current timestamp | 59,22 μs | 1.237,35 μs | 1.178,13 μs | 95,21% | :white_check_mark: | CURRENT_TIMESTAMP / NOW / GETDATE / SYSTIMESTAMP benchmark. |
| Temporal DATEADD | 293,67 μs | 877,00 μs | 583,33 μs | 66,51% | :white_check_mark: | DATEADD / DATE_ADD / TIMESTAMPADD cross-dialect benchmark. |
| Temporal NOW in ORDER BY | 272,35 μs | 1.185,23 μs | 912,88 μs | 77,02% | :white_check_mark: | Sort/order benchmark involving current time expressions. |
| Temporal NOW in WHERE | 161,18 μs | 1.310,17 μs | 1.148,98 μs | 87,7% | :white_check_mark: | Predicate evaluation with current time function. |
| **Transactions** |  |  |  |  |  |  |
| Nested savepoint flow | 767,03 μs | 21.385,53 μs | 20.618,50 μs | 96,41% | :white_check_mark: | Benchmark for nested savepoint orchestration in realistic transactional flows. |
| Release savepoint | 66,37 μs | 1.971,90 μs | 1.905,53 μs | 96,63% | :white_check_mark: | Benchmark for RELEASE SAVEPOINT handling. |
| Rollback to savepoint | 890,13 μs | 17.642,70 μs | 16.752,57 μs | 94,95% | :white_check_mark: | Benchmark for rollback-to-savepoint and snapshot restoration. |
| Savepoint create | 44,83 μs | 1.298,40 μs | 1.253,57 μs | 96,55% | :white_check_mark: | Benchmark for SAVEPOINT creation cost and transaction state tracking. |
| Transaction commit | 813,23 μs | 15.314,03 μs | 14.500,80 μs | 94,69% | :white_check_mark: | Measures transaction commit overhead for a small write workload. |
| Transaction rollback | 847,50 μs | 12.796,43 μs | 11.948,93 μs | 93,38% | :white_check_mark: | Measures transaction rollback overhead for a small write workload. |

Source files:
- ./../../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Npgsql_DbSqlLikeMem_Benchmarks-report.html
- ./../../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Npgsql_Testcontainers_Benchmarks-report.html

## SQLite

| Feature | DbSqlLikeMem | Native | Diff | Percent | Result | Description |
|---|---:|---:|---:|---:|:---:|:---:|
| **AdvancedQuery** |  |  |  |  |  |  |
| Cross apply projection | N/A | N/A | - | - | - | Complex query benchmark using CROSS APPLY or LATERAL semantics. |
| CTE simple | 293,07 μs | 92,63 μs | -200,43 μs | -216,37% | :x: | Backlog benchmark for common table expressions. |
| Distinct projection | 255,57 μs | 92,93 μs | -162,63 μs | -175% | :x: | Complex comparison benchmark for DISTINCT projection and deduplication. |
| Group by HAVING | 490,32 μs | 82,57 μs | -407,75 μs | -493,84% | :x: | Complex comparison benchmark for grouped aggregates with HAVING. |
| Merge basic | N/A | N/A | - | - | - | Provider-specific alias for the upsert path. |
| Multi-join aggregate | 627,63 μs | 106,57 μs | -521,07 μs | -488,96% | :x: | Complex comparison benchmark for multi-join aggregate workloads. |
| Outer apply projection | N/A | N/A | - | - | - | Complex query benchmark using OUTER APPLY or LEFT LATERAL semantics. |
| Paged name projection | 356,37 μs | 84,70 μs | -271,67 μs | -320,74% | :x: | Complex query benchmark for ordered pagination across dialects. |
| Parse auto-dialect TOP/LIMIT/FETCH | 17,90 μs | N/A | - | - | - | Parser benchmark for automatic pagination dialect adaptation. |
| Parse complex join | 10,27 μs | N/A | - | - | - | Parser-focused benchmark for larger join trees and predicates. |
| Parse insert returning | 22,90 μs | N/A | - | - | - | Parser benchmark for INSERT ... RETURNING flows. |
| Parse on conflict do update | 13,20 μs | N/A | - | - | - | Parser benchmark for PostgreSQL/SQLite style UPSERT syntax handling. |
| Parse simple select | 10,97 μs | N/A | - | - | - | Parser-focused benchmark to isolate simple SELECT parsing cost. |
| Partition pruning select | 433,58 μs | N/A | - | - | - | Backlog benchmark for partition-pruned read paths. |
| Pivot count | N/A | N/A | - | - | - | Backlog benchmark for PIVOT/UNPIVOT style transformation. |
| Returning insert | 506,58 μs | 286,90 μs | -219,68 μs | -76,57% | :x: | MariaDB-specific INSERT RETURNING benchmark; other providers fall back to a plain insert path. |
| Returning update | 854,65 μs | 230,27 μs | -624,38 μs | -271,16% | :x: | Provider-specific alias for a plain update/readback path when RETURNING or OUTPUT is unavailable. |
| Select BETWEEN LIKE ORDER BY | 258,53 μs | 87,13 μs | -171,40 μs | -196,71% | :x: | Combined predicate and ordering benchmark using BETWEEN, LIKE, and ORDER BY. |
| Select correlated count | 763,00 μs | 88,77 μs | -674,23 μs | -759,56% | :x: | Complex comparison benchmark for correlated subquery aggregation. |
| Select EXISTS predicate | 433,05 μs | 73,03 μs | -360,02 μs | -492,95% | :x: | Complex comparison benchmark for EXISTS subqueries over users/orders datasets. |
| Select IN subquery | 724,97 μs | 76,93 μs | -648,03 μs | -842,33% | :x: | Complex query benchmark using an IN sub-select predicate. |
| Select LEFT JOIN anti-join | 550,33 μs | 101,30 μs | -449,03 μs | -443,27% | :x: | Complex query benchmark using LEFT JOIN ... IS NULL anti-join semantics. |
| Select NOT EXISTS predicate | 366,27 μs | 87,47 μs | -278,80 μs | -318,75% | :x: | Complex query benchmark using NOT EXISTS with a correlated subquery. |
| Select NOT IN subquery | 850,57 μs | 59,73 μs | -790,83 μs | -1323,94% | :x: | Complex query benchmark using a NOT IN sub-select predicate. |
| Select scalar CASE matrix | 942,90 μs | 105,30 μs | -837,60 μs | -795,44% | :x: | Complex query benchmark combining scalar subqueries and CASE expressions. |
| Select scalar subquery | 186,63 μs | 52,27 μs | -134,37 μs | -257,08% | :x: | Complex query benchmark using a scalar sub-select. |
| UNION ALL projection | 454,07 μs | 89,17 μs | -364,90 μs | -409,23% | :x: | Complex comparison benchmark for UNION ALL projections. |
| UNION projection | 432,85 μs | 114,53 μs | -318,32 μs | -277,93% | :x: | Complex query benchmark for UNION over compatible projections. |
| Window FIRST_VALUE and LAST_VALUE | 431,40 μs | 125,43 μs | -305,97 μs | -243,93% | :x: | Backlog benchmark for first/last value window functions. |
| Window LAG | 369,70 μs | 97,20 μs | -272,50 μs | -280,35% | :x: | Backlog benchmark for LAG/analytic window processing. |
| Window LEAD | 407,82 μs | 100,03 μs | -307,78 μs | -307,68% | :x: | Backlog benchmark for LEAD/analytic window processing. |
| Window NTH_VALUE | 574,72 μs | 121,80 μs | -452,92 μs | -371,85% | :x: | Backlog benchmark for NTH_VALUE window function. |
| Window NTILE | 398,07 μs | 129,43 μs | -268,63 μs | -207,55% | :x: | Backlog benchmark for NTILE distribution windows. |
| Window PERCENT_RANK and CUME_DIST | 417,73 μs | 143,40 μs | -274,33 μs | -191,31% | :x: | Backlog benchmark for percentile distribution windows. |
| Window RANK and DENSE_RANK | 1.218,67 μs | 524,10 μs | -694,57 μs | -132,53% | :x: | Backlog benchmark for ranking window functions. |
| Window ROW_NUMBER | 376,17 μs | 81,50 μs | -294,67 μs | -361,55% | :x: | Backlog benchmark for ROW_NUMBER window function. |
| **Batch** |  |  |  |  |  |  |
| Batch insert 10 | 657,77 μs | 353,90 μs | -303,87 μs | -85,86% | :x: | Multi-statement / runner-oriented batch insert scenario. |
| Batch insert 100 | 1.208,33 μs | 591,77 μs | -616,57 μs | -104,19% | :x: | Multi-statement / runner-oriented batch insert 100 scenario. |
| Batch mixed read/write | 624,15 μs | 246,90 μs | -377,25 μs | -152,79% | :x: | Mixed DML and query batch flow closer to real application scripts. |
| Batch non-query | 563,97 μs | 307,60 μs | -256,37 μs | -83,34% | :x: | Benchmark for pure non-query batch execution. |
| Batch reader multi-result | 656,83 μs | 275,83 μs | -381,00 μs | -138,13% | :x: | ExecuteReader and multi-result batch flow. |
| Batch scalar | 745,65 μs | 231,10 μs | -514,55 μs | -222,65% | :x: | Multi-statement scalar pipeline benchmark. |
| Batch transaction control | 452,82 μs | 275,53 μs | -177,28 μs | -64,34% | :x: | Batch flow with BEGIN/COMMIT/ROLLBACK or equivalent transaction control. |
| Insert batch 10 | 846,15 μs | 298,53 μs | -547,62 μs | -183,44% | :x: | New benchmark for smaller batch size to complement InsertBatch100. |
| Insert batch 100 | 2.355,42 μs | 865,53 μs | -1.489,88 μs | -172,13% | :x: | Measures the insertion of one hundred rows in a sequential batch workload. |
| Insert batch 100 parallel | 3.047,60 μs | 2.720,00 μs | -327,60 μs | -12,04% | :x: | Priority benchmark to measure concurrent batch insert throughput. |
| Parse multi-statement batch | 15,10 μs | N/A | - | - | - | Parser benchmark for multi-statement scripts and batch splitting. |
| Row count in batch | 539,83 μs | 266,70 μs | -273,13 μs | -102,41% | :x: | Rowcount tracking across batch statements. |
| **Core** |  |  |  |  |  |  |
| Connection open | 63,07 μs | 44,80 μs | -18,27 μs | -40,77% | :x: | Measures the overhead to create and open a fresh provider connection. |
| Delete by PK | 721,30 μs | 237,17 μs | -484,13 μs | -204,13% | :x: | Measures deleting one row identified by primary key. |
| Insert custom start id | 681,10 μs | 213,07 μs | -468,03 μs | -219,67% | :x: | Measures inserting rows starting from a custom id. |
| Insert single row | 546,77 μs | 221,00 μs | -325,77 μs | -147,41% | :x: | Measures a single-row insert path end-to-end. |
| Parameter date and currency matrix | N/A | N/A | - | - | - | Benchmark for typed parameter projection across date and currency values. |
| Parameter insert single | 714,85 μs | 323,90 μs | -390,95 μs | -120,7% | :x: | Benchmark for binding parameters in a single-row INSERT. |
| Parameter projection | 979,03 μs | 381,10 μs | -597,93 μs | -156,9% | :x: | Benchmark for binding a broad set of parameter types in a scalar projection. |
| Parameter round trip matrix | N/A | N/A | - | - | - | Benchmark for a typed insert/select round trip over user columns. |
| Parameter select by id | N/A | N/A | - | - | - | Benchmark for a parameterized lookup by id over a seeded users table. |
| Parameter select by name | N/A | N/A | - | - | - | Benchmark for a parameterized lookup by name over a seeded users table. |
| Row count after insert | 319,20 μs | 174,43 μs | -144,77 μs | -82,99% | :x: | ROWCOUNT/ROW_COUNT/CHANGES style post-insert tracking. |
| Row count after select | 180,45 μs | 52,63 μs | -127,82 μs | -242,84% | :x: | FOUND_ROWS()/rowcount-style post-select tracking. |
| Row count after update | 626,48 μs | 200,43 μs | -426,05 μs | -212,56% | :x: | ROWCOUNT/ROW_COUNT/CHANGES style post-update tracking. |
| Select by PK | 304,43 μs | 60,80 μs | -243,63 μs | -400,71% | :x: | Measures point lookup by primary key. |
| Select join | 322,13 μs | 80,00 μs | -242,13 μs | -302,67% | :x: | Measures a representative joined read query across benchmark tables. |
| Sequence next value | N/A | N/A | - | - | - | Measures obtaining the next value from a database sequence or equivalent. |
| Stored procedure call | 404,08 μs | N/A | - | - | - | Benchmark for calling a registered stored procedure in the mock runtime. |
| Typed field and function blend | N/A | N/A | - | - | - | Typed inserts followed by common scalar functions over numeric, text, and temporal columns. |
| Typed field calculation matrix | N/A | N/A | - | - | - | Large projection query over typed columns with casts, arithmetic, and predicates. |
| Typed field cast calculation matrix | N/A | N/A | - | - | - | Typed inserts followed by casts, arithmetic, and boolean-style calculations. |
| Typed field compound predicate matrix | N/A | N/A | - | - | - | Typed inserts followed by a compound predicate count over text and null checks. |
| Typed field function matrix | N/A | N/A | - | - | - | Large projection query over typed columns with common SQL functions. |
| Typed field null comparison matrix | N/A | N/A | - | - | - | Typed inserts followed by null-handling and comparison predicates. |
| Typed field predicate matrix | N/A | N/A | - | - | - | Typed inserts followed by LIKE, BETWEEN, and null predicates. |
| Typed field text case matrix | N/A | N/A | - | - | - | Typed inserts followed by case conversion, trimming, and text predicates. |
| Typed field text length matrix | N/A | N/A | - | - | - | Typed inserts followed by text length, trim, and comparison projections. |
| Update by PK | 751,65 μs | 241,23 μs | -510,42 μs | -211,59% | :x: | Measures updating one row identified by primary key. |
| Upsert | 764,27 μs | 224,20 μs | -540,07 μs | -240,89% | :x: | Measures the provider-specific upsert path. |
| **Dialect** |  |  |  |  |  |  |
| Execute block SQLSTATE 23000 | N/A | N/A | - | - | - | Firebird EXECUTE BLOCK benchmark that traps SQLSTATE 23000. |
| Parse string aggregate within group | 9,65 μs | N/A | - | - | - | Parser benchmark for ordered-set aggregate syntax. |
| String aggregate | 374,70 μs | 56,53 μs | -318,17 μs | -562,8% | :x: | Measures provider string aggregation with default ordering/shape. |
| String aggregate custom separator | 413,77 μs | 96,82 μs | -316,95 μs | -327,37% | :x: | Aggregate concatenation with custom separator benchmark. |
| String aggregate distinct | 392,77 μs | 62,03 μs | -330,73 μs | -533,16% | :x: | DISTINCT aggregate concatenation benchmark. |
| String aggregate large group | 538,27 μs | 66,72 μs | -471,55 μs | -706,8% | :x: | Large-group concatenation benchmark to stress aggregation engine. |
| String aggregate ordered | 314,33 μs | 60,37 μs | -253,97 μs | -420,71% | :x: | Ordered STRING_AGG / GROUP_CONCAT / LISTAGG benchmark. |
| **Json** |  |  |  |  |  |  |
| JSON insert cast | 160,83 μs | 42,80 μs | -118,03 μs | -275,78% | :x: | JSON insert/extract flow including type coercion and cast overhead. |
| JSON path read | 137,45 μs | 51,40 μs | -86,05 μs | -167,41% | :x: | Path-oriented JSON extraction with nested traversal. |
| JSON scalar read | 182,23 μs | 117,10 μs | -65,13 μs | -55,62% | :x: | JSON_VALUE / JSON_EXTRACT / operator-based scalar access. |
| Parse JSON extract | 13,63 μs | N/A | - | - | - | Parser benchmark for JSON path extraction expressions. |
| **Setup** |  |  |  |  |  |  |
| Create schema | 219,43 μs | 156,23 μs | -63,20 μs | -40,45% | :x: | Measures the cost to create the base benchmark schema and required objects. |
| Create table with FK | 387,83 μs | 257,17 μs | -130,67 μs | -50,81% | :x: | Measures the cost to create the benchmark users and orders tables with a foreign-key relationship. |
| Create table with FK insert | 372,03 μs | 231,90 μs | -140,13 μs | -60,43% | :x: | Measures the cost to create the foreign-key tables and insert a referenced row. |
| Drop table | 225,83 μs | 125,77 μs | -100,07 μs | -79,57% | :x: | Measures the cost to drop the benchmark users table created by the DDL workflow. |
| **Temporal** |  |  |  |  |  |  |
| Date scalar | 162,23 μs | 36,97 μs | -125,27 μs | -338,86% | :x: | Measures a representative scalar date/time expression. |
| Temporal current timestamp | 110,47 μs | 50,00 μs | -60,47 μs | -120,93% | :x: | CURRENT_TIMESTAMP / NOW / GETDATE / SYSTIMESTAMP benchmark. |
| Temporal DATEADD | 162,68 μs | 59,30 μs | -103,38 μs | -174,34% | :x: | DATEADD / DATE_ADD / TIMESTAMPADD cross-dialect benchmark. |
| Temporal NOW in ORDER BY | 251,60 μs | 71,33 μs | -180,27 μs | -252,71% | :x: | Sort/order benchmark involving current time expressions. |
| Temporal NOW in WHERE | 191,07 μs | 111,27 μs | -79,80 μs | -71,72% | :x: | Predicate evaluation with current time function. |
| **Transactions** |  |  |  |  |  |  |
| Nested savepoint flow | 836,50 μs | 355,77 μs | -480,73 μs | -135,13% | :x: | Benchmark for nested savepoint orchestration in realistic transactional flows. |
| Release savepoint | 69,43 μs | 39,50 μs | -29,93 μs | -75,78% | :x: | Benchmark for RELEASE SAVEPOINT handling. |
| Rollback to savepoint | 898,33 μs | 454,00 μs | -444,33 μs | -97,87% | :x: | Benchmark for rollback-to-savepoint and snapshot restoration. |
| Savepoint create | 64,00 μs | 55,93 μs | -8,07 μs | -14,42% | :x: | Benchmark for SAVEPOINT creation cost and transaction state tracking. |
| Transaction commit | 890,83 μs | 473,20 μs | -417,63 μs | -88,26% | :x: | Measures transaction commit overhead for a small write workload. |
| Transaction rollback | 757,40 μs | 542,23 μs | -215,17 μs | -39,68% | :x: | Measures transaction rollback overhead for a small write workload. |

Source files:
- ./../../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Sqlite_DbSqlLikeMem_Benchmarks-report.html
- ./../../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Sqlite_Native_Benchmarks-report.html

## Firebird

| Feature | DbSqlLikeMem | Testcontainers | Diff | Percent | Result | Description |
|---|---:|---:|---:|---:|:---:|:---:|
| **AdvancedQuery** |  |  |  |  |  |  |
| Cross apply projection | 545,07 μs | 8.553,97 μs | 8.008,90 μs | 93,63% | :white_check_mark: | Complex query benchmark using CROSS APPLY or LATERAL semantics. |
| CTE simple | 350,53 μs | 6.392,43 μs | 6.041,90 μs | 94,52% | :white_check_mark: | Backlog benchmark for common table expressions. |
| Distinct projection | 276,07 μs | 7.096,12 μs | 6.820,05 μs | 96,11% | :white_check_mark: | Complex comparison benchmark for DISTINCT projection and deduplication. |
| Group by HAVING | 578,57 μs | 11.402,15 μs | 10.823,58 μs | 94,93% | :white_check_mark: | Complex comparison benchmark for grouped aggregates with HAVING. |
| Merge basic | N/A | 301.698,43 μs | - | - | - | Provider-specific alias for the upsert path. |
| Multi-join aggregate | 669,13 μs | 7.676,00 μs | 7.006,87 μs | 91,28% | :white_check_mark: | Complex comparison benchmark for multi-join aggregate workloads. |
| Outer apply projection | 472,90 μs | 6.547,90 μs | 6.075,00 μs | 92,78% | :white_check_mark: | Complex query benchmark using OUTER APPLY or LEFT LATERAL semantics. |
| Paged name projection | 301,73 μs | 5.498,70 μs | 5.196,97 μs | 94,51% | :white_check_mark: | Complex query benchmark for ordered pagination across dialects. |
| Parse auto-dialect TOP/LIMIT/FETCH | 2,77 μs | 4,38 μs | 1,62 μs | 36,88% | :white_check_mark: | Parser benchmark for automatic pagination dialect adaptation. |
| Parse complex join | 6,80 μs | 6,10 μs | -0,70 μs | -11,48% | :x: | Parser-focused benchmark for larger join trees and predicates. |
| Parse insert returning | 5,57 μs | 4,53 μs | -1,03 μs | -22,8% | :x: | Parser benchmark for INSERT ... RETURNING flows. |
| Parse on conflict do update | 3,33 μs | 7,77 μs | 4,43 μs | 57,08% | :white_check_mark: | Parser benchmark for PostgreSQL/SQLite style UPSERT syntax handling. |
| Parse simple select | 5,87 μs | 5,15 μs | -0,72 μs | -13,92% | :x: | Parser-focused benchmark to isolate simple SELECT parsing cost. |
| Partition pruning select | 365,43 μs | 6.041,53 μs | 5.676,10 μs | 93,95% | :white_check_mark: | Backlog benchmark for partition-pruned read paths. |
| Pivot count | 307,90 μs | 6.134,67 μs | 5.826,77 μs | 94,98% | :white_check_mark: | Backlog benchmark for PIVOT/UNPIVOT style transformation. |
| Returning insert | 892,77 μs | 284.339,70 μs | 283.446,93 μs | 99,69% | :white_check_mark: | MariaDB-specific INSERT RETURNING benchmark; other providers fall back to a plain insert path. |
| Returning update | 1.123,53 μs | 297.958,80 μs | 296.835,27 μs | 99,62% | :white_check_mark: | Provider-specific alias for a plain update/readback path when RETURNING or OUTPUT is unavailable. |
| Select BETWEEN LIKE ORDER BY | 401,20 μs | 8.187,63 μs | 7.786,43 μs | 95,1% | :white_check_mark: | Combined predicate and ordering benchmark using BETWEEN, LIKE, and ORDER BY. |
| Select correlated count | 640,47 μs | 6.610,13 μs | 5.969,67 μs | 90,31% | :white_check_mark: | Complex comparison benchmark for correlated subquery aggregation. |
| Select EXISTS predicate | 465,57 μs | 6.674,30 μs | 6.208,73 μs | 93,02% | :white_check_mark: | Complex comparison benchmark for EXISTS subqueries over users/orders datasets. |
| Select IN subquery | 441,60 μs | 7.148,90 μs | 6.707,30 μs | 93,82% | :white_check_mark: | Complex query benchmark using an IN sub-select predicate. |
| Select LEFT JOIN anti-join | 518,10 μs | 7.060,30 μs | 6.542,20 μs | 92,66% | :white_check_mark: | Complex query benchmark using LEFT JOIN ... IS NULL anti-join semantics. |
| Select NOT EXISTS predicate | 479,60 μs | 8.091,97 μs | 7.612,37 μs | 94,07% | :white_check_mark: | Complex query benchmark using NOT EXISTS with a correlated subquery. |
| Select NOT IN subquery | 446,93 μs | 5.755,97 μs | 5.309,03 μs | 92,24% | :white_check_mark: | Complex query benchmark using a NOT IN sub-select predicate. |
| Select scalar CASE matrix | 1.062,03 μs | 8.225,80 μs | 7.163,77 μs | 87,09% | :white_check_mark: | Complex query benchmark combining scalar subqueries and CASE expressions. |
| Select scalar subquery | 214,27 μs | 5.525,73 μs | 5.311,47 μs | 96,12% | :white_check_mark: | Complex query benchmark using a scalar sub-select. |
| UNION ALL projection | 455,73 μs | 6.459,23 μs | 6.003,50 μs | 92,94% | :white_check_mark: | Complex comparison benchmark for UNION ALL projections. |
| UNION projection | 524,23 μs | 7.588,43 μs | 7.064,20 μs | 93,09% | :white_check_mark: | Complex query benchmark for UNION over compatible projections. |
| Window FIRST_VALUE and LAST_VALUE | 628,27 μs | 164,30 μs | -463,97 μs | -282,39% | :x: | Backlog benchmark for first/last value window functions. |
| Window LAG | 421,07 μs | 8.937,07 μs | 8.516,00 μs | 95,29% | :white_check_mark: | Backlog benchmark for LAG/analytic window processing. |
| Window LEAD | 462,77 μs | 6.060,80 μs | 5.598,03 μs | 92,36% | :white_check_mark: | Backlog benchmark for LEAD/analytic window processing. |
| Window NTH_VALUE | 435,57 μs | 413,83 μs | -21,73 μs | -5,25% | :x: | Backlog benchmark for NTH_VALUE window function. |
| Window NTILE | 451,07 μs | 146,10 μs | -304,97 μs | -208,74% | :x: | Backlog benchmark for NTILE distribution windows. |
| Window PERCENT_RANK and CUME_DIST | 1.674,47 μs | 544,90 μs | -1.129,57 μs | -207,3% | :x: | Backlog benchmark for percentile distribution windows. |
| Window RANK and DENSE_RANK | 1.045,03 μs | 299,20 μs | -745,83 μs | -249,28% | :x: | Backlog benchmark for ranking window functions. |
| Window ROW_NUMBER | 375,53 μs | 6.685,00 μs | 6.309,47 μs | 94,38% | :white_check_mark: | Backlog benchmark for ROW_NUMBER window function. |
| **Batch** |  |  |  |  |  |  |
| Batch insert 10 | 1.792,83 μs | 432.265,50 μs | 430.472,67 μs | 99,59% | :white_check_mark: | Multi-statement / runner-oriented batch insert scenario. |
| Batch insert 100 | 3.961,57 μs | 400.868,73 μs | 396.907,17 μs | 99,01% | :white_check_mark: | Multi-statement / runner-oriented batch insert 100 scenario. |
| Batch mixed read/write | 1.127,43 μs | 413.609,60 μs | 412.482,17 μs | 99,73% | :white_check_mark: | Mixed DML and query batch flow closer to real application scripts. |
| Batch non-query | 1.122,77 μs | 455.923,13 μs | 454.800,37 μs | 99,75% | :white_check_mark: | Benchmark for pure non-query batch execution. |
| Batch reader multi-result | 1.057,87 μs | 489.143,23 μs | 488.085,37 μs | 99,78% | :white_check_mark: | ExecuteReader and multi-result batch flow. |
| Batch scalar | 1.076,57 μs | 444.151,32 μs | 443.074,75 μs | 99,76% | :white_check_mark: | Multi-statement scalar pipeline benchmark. |
| Batch transaction control | 859,23 μs | 508.117,67 μs | 507.258,43 μs | 99,83% | :white_check_mark: | Batch flow with BEGIN/COMMIT/ROLLBACK or equivalent transaction control. |
| Insert batch 10 | 1.718,23 μs | 478.902,00 μs | 477.183,77 μs | 99,64% | :white_check_mark: | New benchmark for smaller batch size to complement InsertBatch100. |
| Insert batch 100 | 7.731,37 μs | 2.028.077,73 μs | 2.020.346,37 μs | 99,62% | :white_check_mark: | Measures the insertion of one hundred rows in a sequential batch workload. |
| Insert batch 100 parallel | 9.739,47 μs | 8.598.128,07 μs | 8.588.388,60 μs | 99,89% | :white_check_mark: | Priority benchmark to measure concurrent batch insert throughput. |
| Parse multi-statement batch | 5,07 μs | 5,20 μs | 0,13 μs | 2,56% | :white_check_mark: | Parser benchmark for multi-statement scripts and batch splitting. |
| Row count in batch | 915,80 μs | 485.122,30 μs | 484.206,50 μs | 99,81% | :white_check_mark: | Rowcount tracking across batch statements. |
| **Core** |  |  |  |  |  |  |
| Connection open | 42,73 μs | 110.001,07 μs | 109.958,33 μs | 99,96% | :white_check_mark: | Measures the overhead to create and open a fresh provider connection. |
| Delete by PK | 1.248,80 μs | 454.772,75 μs | 453.523,95 μs | 99,73% | :white_check_mark: | Measures deleting one row identified by primary key. |
| Insert custom start id | 1.168,57 μs | 521.614,28 μs | 520.445,72 μs | 99,78% | :white_check_mark: | Measures inserting rows starting from a custom id. |
| Insert single row | 866,63 μs | 603.684,47 μs | 602.817,83 μs | 99,86% | :white_check_mark: | Measures a single-row insert path end-to-end. |
| Parameter date and currency matrix | 1.058,20 μs | 441.227,53 μs | 440.169,33 μs | 99,76% | :white_check_mark: | Benchmark for typed parameter projection across date and currency values. |
| Parameter insert single | 899,18 μs | 450.383,67 μs | 449.484,48 μs | 99,8% | :white_check_mark: | Benchmark for binding parameters in a single-row INSERT. |
| Parameter projection | N/A | N/A | - | - | - | Benchmark for binding a broad set of parameter types in a scalar projection. |
| Parameter round trip matrix | 1.394,70 μs | 465.316,03 μs | 463.921,33 μs | 99,7% | :white_check_mark: | Benchmark for a typed insert/select round trip over user columns. |
| Parameter select by id | 263,82 μs | 6.474,23 μs | 6.210,42 μs | 95,93% | :white_check_mark: | Benchmark for a parameterized lookup by id over a seeded users table. |
| Parameter select by name | 357,13 μs | 6.088,43 μs | 5.731,30 μs | 94,13% | :white_check_mark: | Benchmark for a parameterized lookup by name over a seeded users table. |
| Row count after insert | 770,30 μs | 453.396,90 μs | 452.626,60 μs | 99,83% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-insert tracking. |
| Row count after select | 163,47 μs | 6.193,40 μs | 6.029,93 μs | 97,36% | :white_check_mark: | FOUND_ROWS()/rowcount-style post-select tracking. |
| Row count after update | 938,17 μs | 470.888,77 μs | 469.950,60 μs | 99,8% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-update tracking. |
| Select by PK | 192,63 μs | 8.589,43 μs | 8.396,80 μs | 97,76% | :white_check_mark: | Measures point lookup by primary key. |
| Select join | 340,53 μs | 7.826,10 μs | 7.485,57 μs | 95,65% | :white_check_mark: | Measures a representative joined read query across benchmark tables. |
| Sequence next value | 345,50 μs | N/A | - | - | - | Measures obtaining the next value from a database sequence or equivalent. |
| Stored procedure call | 236,23 μs | 0,73 μs | -235,50 μs | -32115,1% | :x: | Benchmark for calling a registered stored procedure in the mock runtime. |
| Typed field and function blend | 2.918,17 μs | 481.530,38 μs | 478.612,22 μs | 99,39% | :white_check_mark: | Typed inserts followed by common scalar functions over numeric, text, and temporal columns. |
| Typed field calculation matrix | 2.488,87 μs | 438.083,90 μs | 435.595,03 μs | 99,43% | :white_check_mark: | Large projection query over typed columns with casts, arithmetic, and predicates. |
| Typed field cast calculation matrix | 2.629,40 μs | 415.909,70 μs | 413.280,30 μs | 99,37% | :white_check_mark: | Typed inserts followed by casts, arithmetic, and boolean-style calculations. |
| Typed field compound predicate matrix | 1.142,77 μs | 434.947,03 μs | 433.804,27 μs | 99,74% | :white_check_mark: | Typed inserts followed by a compound predicate count over text and null checks. |
| Typed field function matrix | 2.202,78 μs | 477.396,07 μs | 475.193,28 μs | 99,54% | :white_check_mark: | Large projection query over typed columns with common SQL functions. |
| Typed field null comparison matrix | 2.415,37 μs | 474.459,55 μs | 472.044,18 μs | 99,49% | :white_check_mark: | Typed inserts followed by null-handling and comparison predicates. |
| Typed field predicate matrix | 1.898,03 μs | 610.587,30 μs | 608.689,27 μs | 99,69% | :white_check_mark: | Typed inserts followed by LIKE, BETWEEN, and null predicates. |
| Typed field text case matrix | 2.311,27 μs | 546.756,53 μs | 544.445,27 μs | 99,58% | :white_check_mark: | Typed inserts followed by case conversion, trimming, and text predicates. |
| Typed field text length matrix | 2.915,70 μs | 664.068,53 μs | 661.152,83 μs | 99,56% | :white_check_mark: | Typed inserts followed by text length, trim, and comparison projections. |
| Update by PK | 1.065,57 μs | 469.046,13 μs | 467.980,57 μs | 99,77% | :white_check_mark: | Measures updating one row identified by primary key. |
| Upsert | 1.292,53 μs | 588.842,17 μs | 587.549,63 μs | 99,78% | :white_check_mark: | Measures the provider-specific upsert path. |
| **Dialect** |  |  |  |  |  |  |
| Execute block SQLSTATE 23000 | 969,07 μs | 581.223,77 μs | 580.254,70 μs | 99,83% | :white_check_mark: | Firebird EXECUTE BLOCK benchmark that traps SQLSTATE 23000. |
| Parse string aggregate within group | 4,33 μs | 3,93 μs | -0,40 μs | -10,17% | :x: | Parser benchmark for ordered-set aggregate syntax. |
| String aggregate | 285,27 μs | 9.690,97 μs | 9.405,70 μs | 97,06% | :white_check_mark: | Measures provider string aggregation with default ordering/shape. |
| String aggregate custom separator | 283,90 μs | 9.157,50 μs | 8.873,60 μs | 96,9% | :white_check_mark: | Aggregate concatenation with custom separator benchmark. |
| String aggregate distinct | 321,83 μs | 8.481,50 μs | 8.159,67 μs | 96,21% | :white_check_mark: | DISTINCT aggregate concatenation benchmark. |
| String aggregate large group | 365,82 μs | 9.420,07 μs | 9.054,25 μs | 96,12% | :white_check_mark: | Large-group concatenation benchmark to stress aggregation engine. |
| String aggregate ordered | 331,57 μs | 8.155,03 μs | 7.823,47 μs | 95,93% | :white_check_mark: | Ordered STRING_AGG / GROUP_CONCAT / LISTAGG benchmark. |
| **Json** |  |  |  |  |  |  |
| JSON insert cast | N/A | N/A | - | - | - | JSON insert/extract flow including type coercion and cast overhead. |
| JSON path read | N/A | N/A | - | - | - | Path-oriented JSON extraction with nested traversal. |
| JSON scalar read | N/A | N/A | - | - | - | JSON_VALUE / JSON_EXTRACT / operator-based scalar access. |
| Parse JSON extract | 6,40 μs | 4,33 μs | -2,07 μs | -47,69% | :x: | Parser benchmark for JSON path extraction expressions. |
| **Setup** |  |  |  |  |  |  |
| Create schema | 524,47 μs | 438.351,43 μs | 437.826,97 μs | 99,88% | :white_check_mark: | Measures the cost to create the base benchmark schema and required objects. |
| Create table with FK | 948,07 μs | 944.091,40 μs | 943.143,33 μs | 99,9% | :white_check_mark: | Measures the cost to create the benchmark users and orders tables with a foreign-key relationship. |
| Create table with FK insert | 954,77 μs | 994.309,53 μs | 993.354,77 μs | 99,9% | :white_check_mark: | Measures the cost to create the foreign-key tables and insert a referenced row. |
| Drop table | 518,57 μs | 479.623,28 μs | 479.104,72 μs | 99,89% | :white_check_mark: | Measures the cost to drop the benchmark users table created by the DDL workflow. |
| **Temporal** |  |  |  |  |  |  |
| Date scalar | 174,63 μs | 10.283,37 μs | 10.108,73 μs | 98,3% | :white_check_mark: | Measures a representative scalar date/time expression. |
| Temporal current timestamp | 154,50 μs | 6.781,00 μs | 6.626,50 μs | 97,72% | :white_check_mark: | CURRENT_TIMESTAMP / NOW / GETDATE / SYSTIMESTAMP benchmark. |
| Temporal DATEADD | 233,37 μs | 6.052,80 μs | 5.819,43 μs | 96,14% | :white_check_mark: | DATEADD / DATE_ADD / TIMESTAMPADD cross-dialect benchmark. |
| Temporal NOW in ORDER BY | 187,93 μs | 5.663,27 μs | 5.475,33 μs | 96,68% | :white_check_mark: | Sort/order benchmark involving current time expressions. |
| Temporal NOW in WHERE | 96,70 μs | 6.234,73 μs | 6.138,03 μs | 98,45% | :white_check_mark: | Predicate evaluation with current time function. |
| **Transactions** |  |  |  |  |  |  |
| Nested savepoint flow | 1.168,87 μs | 518.415,13 μs | 517.246,27 μs | 99,77% | :white_check_mark: | Benchmark for nested savepoint orchestration in realistic transactional flows. |
| Release savepoint | 76,90 μs | 5.656,83 μs | 5.579,93 μs | 98,64% | :white_check_mark: | Benchmark for RELEASE SAVEPOINT handling. |
| Rollback to savepoint | 1.046,50 μs | 615.943,43 μs | 614.896,93 μs | 99,83% | :white_check_mark: | Benchmark for rollback-to-savepoint and snapshot restoration. |
| Savepoint create | 35,90 μs | 5.781,07 μs | 5.745,17 μs | 99,38% | :white_check_mark: | Benchmark for SAVEPOINT creation cost and transaction state tracking. |
| Transaction commit | 931,90 μs | 498.882,98 μs | 497.951,08 μs | 99,81% | :white_check_mark: | Measures transaction commit overhead for a small write workload. |
| Transaction rollback | 1.052,57 μs | 474.654,67 μs | 473.602,10 μs | 99,78% | :white_check_mark: | Measures transaction rollback overhead for a small write workload. |

Source files:
- ./../../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Firebird_DbSqlLikeMem_Benchmarks-report.html
- ./../../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Firebird_Testcontainers_Benchmarks-report.html

## DB2

| Feature | DbSqlLikeMem | Testcontainers | Diff | Percent | Result | Description |
|---|---:|---:|---:|---:|:---:|:---:|
| **AdvancedQuery** |  |  |  |  |  |  |
| Cross apply projection | 723,93 μs | 2.366,87 μs | 1.642,93 μs | 69,41% | :white_check_mark: | Complex query benchmark using CROSS APPLY or LATERAL semantics. |
| CTE simple | 793,10 μs | 2.923,07 μs | 2.129,97 μs | 72,87% | :white_check_mark: | Backlog benchmark for common table expressions. |
| Distinct projection | 422,90 μs | 1.917,93 μs | 1.495,03 μs | 77,95% | :white_check_mark: | Complex comparison benchmark for DISTINCT projection and deduplication. |
| Group by HAVING | 589,17 μs | 1.638,33 μs | 1.049,17 μs | 64,04% | :white_check_mark: | Complex comparison benchmark for grouped aggregates with HAVING. |
| Merge basic | 1.044,63 μs | 261.454,30 μs | 260.409,67 μs | 99,6% | :white_check_mark: | Provider-specific alias for the upsert path. |
| Multi-join aggregate | 896,53 μs | 1.853,77 μs | 957,23 μs | 51,64% | :white_check_mark: | Complex comparison benchmark for multi-join aggregate workloads. |
| Outer apply projection | 757,75 μs | 1.808,72 μs | 1.050,97 μs | 58,11% | :white_check_mark: | Complex query benchmark using OUTER APPLY or LEFT LATERAL semantics. |
| Paged name projection | 613,28 μs | 2.851,33 μs | 2.238,05 μs | 78,49% | :white_check_mark: | Complex query benchmark for ordered pagination across dialects. |
| Parse auto-dialect TOP/LIMIT/FETCH | 5,67 μs | N/A | - | - | - | Parser benchmark for automatic pagination dialect adaptation. |
| Parse complex join | 8,40 μs | N/A | - | - | - | Parser-focused benchmark for larger join trees and predicates. |
| Parse insert returning | 14,07 μs | N/A | - | - | - | Parser benchmark for INSERT ... RETURNING flows. |
| Parse on conflict do update | 12,80 μs | N/A | - | - | - | Parser benchmark for PostgreSQL/SQLite style UPSERT syntax handling. |
| Parse simple select | 8,47 μs | N/A | - | - | - | Parser-focused benchmark to isolate simple SELECT parsing cost. |
| Partition pruning select | 386,60 μs | N/A | - | - | - | Backlog benchmark for partition-pruned read paths. |
| Pivot count | N/A | N/A | - | - | - | Backlog benchmark for PIVOT/UNPIVOT style transformation. |
| Returning insert | 711,30 μs | 250.015,10 μs | 249.303,80 μs | 99,72% | :white_check_mark: | MariaDB-specific INSERT RETURNING benchmark; other providers fall back to a plain insert path. |
| Returning update | 998,12 μs | 256.497,55 μs | 255.499,43 μs | 99,61% | :white_check_mark: | Provider-specific alias for a plain update/readback path when RETURNING or OUTPUT is unavailable. |
| Select BETWEEN LIKE ORDER BY | 603,13 μs | 1.350,42 μs | 747,28 μs | 55,34% | :white_check_mark: | Combined predicate and ordering benchmark using BETWEEN, LIKE, and ORDER BY. |
| Select correlated count | 680,48 μs | 2.367,77 μs | 1.687,28 μs | 71,26% | :white_check_mark: | Complex comparison benchmark for correlated subquery aggregation. |
| Select EXISTS predicate | 483,80 μs | 1.904,87 μs | 1.421,07 μs | 74,6% | :white_check_mark: | Complex comparison benchmark for EXISTS subqueries over users/orders datasets. |
| Select IN subquery | 726,53 μs | 2.210,13 μs | 1.483,60 μs | 67,13% | :white_check_mark: | Complex query benchmark using an IN sub-select predicate. |
| Select LEFT JOIN anti-join | 649,40 μs | 3.066,62 μs | 2.417,22 μs | 78,82% | :white_check_mark: | Complex query benchmark using LEFT JOIN ... IS NULL anti-join semantics. |
| Select NOT EXISTS predicate | 464,63 μs | 1.573,00 μs | 1.108,37 μs | 70,46% | :white_check_mark: | Complex query benchmark using NOT EXISTS with a correlated subquery. |
| Select NOT IN subquery | 823,50 μs | 2.090,37 μs | 1.266,87 μs | 60,6% | :white_check_mark: | Complex query benchmark using a NOT IN sub-select predicate. |
| Select scalar CASE matrix | 954,00 μs | 1.835,57 μs | 881,57 μs | 48,03% | :white_check_mark: | Complex query benchmark combining scalar subqueries and CASE expressions. |
| Select scalar subquery | 479,28 μs | 1.673,95 μs | 1.194,67 μs | 71,37% | :white_check_mark: | Complex query benchmark using a scalar sub-select. |
| UNION ALL projection | 499,52 μs | 1.478,00 μs | 978,48 μs | 66,2% | :white_check_mark: | Complex comparison benchmark for UNION ALL projections. |
| UNION projection | 568,17 μs | 2.380,00 μs | 1.811,83 μs | 76,13% | :white_check_mark: | Complex query benchmark for UNION over compatible projections. |
| Window FIRST_VALUE and LAST_VALUE | 1.099,92 μs | 8.708,78 μs | 7.608,87 μs | 87,37% | :white_check_mark: | Backlog benchmark for first/last value window functions. |
| Window LAG | 1.230,67 μs | 1.451,27 μs | 220,60 μs | 15,2% | :white_check_mark: | Backlog benchmark for LAG/analytic window processing. |
| Window LEAD | 1.049,37 μs | 2.399,23 μs | 1.349,87 μs | 56,26% | :white_check_mark: | Backlog benchmark for LEAD/analytic window processing. |
| Window NTH_VALUE | 594,63 μs | 1.987,85 μs | 1.393,22 μs | 70,09% | :white_check_mark: | Backlog benchmark for NTH_VALUE window function. |
| Window NTILE | 516,00 μs | 1.783,83 μs | 1.267,83 μs | 71,07% | :white_check_mark: | Backlog benchmark for NTILE distribution windows. |
| Window PERCENT_RANK and CUME_DIST | 834,87 μs | 1.818,25 μs | 983,38 μs | 54,08% | :white_check_mark: | Backlog benchmark for percentile distribution windows. |
| Window RANK and DENSE_RANK | 1.928,43 μs | 3.722,47 μs | 1.794,03 μs | 48,19% | :white_check_mark: | Backlog benchmark for ranking window functions. |
| Window ROW_NUMBER | 1.120,98 μs | 1.365,15 μs | 244,17 μs | 17,89% | :white_check_mark: | Backlog benchmark for ROW_NUMBER window function. |
| **Batch** |  |  |  |  |  |  |
| Batch insert 10 | 666,53 μs | 257.167,63 μs | 256.501,10 μs | 99,74% | :white_check_mark: | Multi-statement / runner-oriented batch insert scenario. |
| Batch insert 100 | 3.248,87 μs | 268.078,23 μs | 264.829,37 μs | 98,79% | :white_check_mark: | Multi-statement / runner-oriented batch insert 100 scenario. |
| Batch mixed read/write | 823,00 μs | 260.894,03 μs | 260.071,03 μs | 99,68% | :white_check_mark: | Mixed DML and query batch flow closer to real application scripts. |
| Batch non-query | 670,42 μs | 245.946,02 μs | 245.275,60 μs | 99,73% | :white_check_mark: | Benchmark for pure non-query batch execution. |
| Batch reader multi-result | 622,50 μs | 257.565,48 μs | 256.942,98 μs | 99,76% | :white_check_mark: | ExecuteReader and multi-result batch flow. |
| Batch scalar | 984,88 μs | 250.209,10 μs | 249.224,22 μs | 99,61% | :white_check_mark: | Multi-statement scalar pipeline benchmark. |
| Batch transaction control | 565,65 μs | 244.136,33 μs | 243.570,68 μs | 99,77% | :white_check_mark: | Batch flow with BEGIN/COMMIT/ROLLBACK or equivalent transaction control. |
| Insert batch 10 | 1.330,52 μs | 270.454,28 μs | 269.123,77 μs | 99,51% | :white_check_mark: | New benchmark for smaller batch size to complement InsertBatch100. |
| Insert batch 100 | 4.228,50 μs | 968.227,00 μs | 963.998,50 μs | 99,56% | :white_check_mark: | Measures the insertion of one hundred rows in a sequential batch workload. |
| Insert batch 100 parallel | 13.955,53 μs | 1.558.200,20 μs | 1.544.244,67 μs | 99,1% | :white_check_mark: | Priority benchmark to measure concurrent batch insert throughput. |
| Parse multi-statement batch | 8,78 μs | N/A | - | - | - | Parser benchmark for multi-statement scripts and batch splitting. |
| Row count in batch | 543,13 μs | 267.790,43 μs | 267.247,30 μs | 99,8% | :white_check_mark: | Rowcount tracking across batch statements. |
| **Core** |  |  |  |  |  |  |
| Connection open | 45,80 μs | 7.666,73 μs | 7.620,93 μs | 99,4% | :white_check_mark: | Measures the overhead to create and open a fresh provider connection. |
| Delete by PK | 648,23 μs | 539.764,32 μs | 539.116,08 μs | 99,88% | :white_check_mark: | Measures deleting one row identified by primary key. |
| Insert custom start id | 797,63 μs | 532.863,97 μs | 532.066,33 μs | 99,85% | :white_check_mark: | Measures inserting rows starting from a custom id. |
| Insert single row | 949,53 μs | 444.264,13 μs | 443.314,60 μs | 99,79% | :white_check_mark: | Measures a single-row insert path end-to-end. |
| Parameter date and currency matrix | N/A | N/A | - | - | - | Benchmark for typed parameter projection across date and currency values. |
| Parameter insert single | 856,27 μs | 537.064,23 μs | 536.207,97 μs | 99,84% | :white_check_mark: | Benchmark for binding parameters in a single-row INSERT. |
| Parameter projection | 1.607,73 μs | 534.831,17 μs | 533.223,43 μs | 99,7% | :white_check_mark: | Benchmark for binding a broad set of parameter types in a scalar projection. |
| Parameter round trip matrix | N/A | N/A | - | - | - | Benchmark for a typed insert/select round trip over user columns. |
| Parameter select by id | N/A | N/A | - | - | - | Benchmark for a parameterized lookup by id over a seeded users table. |
| Parameter select by name | N/A | N/A | - | - | - | Benchmark for a parameterized lookup by name over a seeded users table. |
| Row count after insert | 543,47 μs | 559.506,10 μs | 558.962,63 μs | 99,9% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-insert tracking. |
| Row count after select | 194,83 μs | 2.377,87 μs | 2.183,03 μs | 91,81% | :white_check_mark: | FOUND_ROWS()/rowcount-style post-select tracking. |
| Row count after update | 483,83 μs | 574.202,15 μs | 573.718,32 μs | 99,92% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-update tracking. |
| Select by PK | 253,50 μs | 2.014,00 μs | 1.760,50 μs | 87,41% | :white_check_mark: | Measures point lookup by primary key. |
| Select join | 341,30 μs | 1.431,20 μs | 1.089,90 μs | 76,15% | :white_check_mark: | Measures a representative joined read query across benchmark tables. |
| Sequence next value | 109,47 μs | 2.713,27 μs | 2.603,80 μs | 95,97% | :white_check_mark: | Measures obtaining the next value from a database sequence or equivalent. |
| Stored procedure call | 317,02 μs | N/A | - | - | - | Benchmark for calling a registered stored procedure in the mock runtime. |
| Typed field and function blend | N/A | N/A | - | - | - | Typed inserts followed by common scalar functions over numeric, text, and temporal columns. |
| Typed field calculation matrix | N/A | N/A | - | - | - | Large projection query over typed columns with casts, arithmetic, and predicates. |
| Typed field cast calculation matrix | N/A | N/A | - | - | - | Typed inserts followed by casts, arithmetic, and boolean-style calculations. |
| Typed field compound predicate matrix | N/A | N/A | - | - | - | Typed inserts followed by a compound predicate count over text and null checks. |
| Typed field function matrix | N/A | N/A | - | - | - | Large projection query over typed columns with common SQL functions. |
| Typed field null comparison matrix | N/A | N/A | - | - | - | Typed inserts followed by null-handling and comparison predicates. |
| Typed field predicate matrix | N/A | N/A | - | - | - | Typed inserts followed by LIKE, BETWEEN, and null predicates. |
| Typed field text case matrix | N/A | N/A | - | - | - | Typed inserts followed by case conversion, trimming, and text predicates. |
| Typed field text length matrix | N/A | N/A | - | - | - | Typed inserts followed by text length, trim, and comparison projections. |
| Update by PK | 921,40 μs | 558.224,83 μs | 557.303,43 μs | 99,83% | :white_check_mark: | Measures updating one row identified by primary key. |
| Upsert | 1.074,32 μs | 572.176,10 μs | 571.101,78 μs | 99,81% | :white_check_mark: | Measures the provider-specific upsert path. |
| **Dialect** |  |  |  |  |  |  |
| Execute block SQLSTATE 23000 | N/A | N/A | - | - | - | Firebird EXECUTE BLOCK benchmark that traps SQLSTATE 23000. |
| Parse string aggregate within group | 8,32 μs | N/A | - | - | - | Parser benchmark for ordered-set aggregate syntax. |
| String aggregate | 472,90 μs | 1.234,77 μs | 761,87 μs | 61,7% | :white_check_mark: | Measures provider string aggregation with default ordering/shape. |
| String aggregate custom separator | 451,07 μs | 1.370,60 μs | 919,53 μs | 67,09% | :white_check_mark: | Aggregate concatenation with custom separator benchmark. |
| String aggregate distinct | 435,20 μs | 1.348,47 μs | 913,27 μs | 67,73% | :white_check_mark: | DISTINCT aggregate concatenation benchmark. |
| String aggregate large group | 813,83 μs | 1.684,53 μs | 870,70 μs | 51,69% | :white_check_mark: | Large-group concatenation benchmark to stress aggregation engine. |
| String aggregate ordered | 640,73 μs | 1.816,67 μs | 1.175,93 μs | 64,73% | :white_check_mark: | Ordered STRING_AGG / GROUP_CONCAT / LISTAGG benchmark. |
| **Json** |  |  |  |  |  |  |
| JSON insert cast | 477,95 μs | 2.928,77 μs | 2.450,82 μs | 83,68% | :white_check_mark: | JSON insert/extract flow including type coercion and cast overhead. |
| JSON path read | 384,88 μs | 1.753,37 μs | 1.368,48 μs | 78,05% | :white_check_mark: | Path-oriented JSON extraction with nested traversal. |
| JSON scalar read | 336,73 μs | 2.895,33 μs | 2.558,60 μs | 88,37% | :white_check_mark: | JSON_VALUE / JSON_EXTRACT / operator-based scalar access. |
| Parse JSON extract | 12,87 μs | N/A | - | - | - | Parser benchmark for JSON path extraction expressions. |
| **Setup** |  |  |  |  |  |  |
| Create schema | 422,07 μs | 329.990,30 μs | 329.568,23 μs | 99,87% | :white_check_mark: | Measures the cost to create the base benchmark schema and required objects. |
| Create table with FK | 584,80 μs | 1.325.776,32 μs | 1.325.191,52 μs | 99,96% | :white_check_mark: | Measures the cost to create the benchmark users and orders tables with a foreign-key relationship. |
| Create table with FK insert | 440,30 μs | 1.028.610,17 μs | 1.028.169,87 μs | 99,96% | :white_check_mark: | Measures the cost to create the foreign-key tables and insert a referenced row. |
| Drop table | 377,87 μs | 479.571,67 μs | 479.193,80 μs | 99,92% | :white_check_mark: | Measures the cost to drop the benchmark users table created by the DDL workflow. |
| **Temporal** |  |  |  |  |  |  |
| Date scalar | 216,93 μs | 1.350,00 μs | 1.133,07 μs | 83,93% | :white_check_mark: | Measures a representative scalar date/time expression. |
| Temporal current timestamp | 318,37 μs | 1.341,73 μs | 1.023,37 μs | 76,27% | :white_check_mark: | CURRENT_TIMESTAMP / NOW / GETDATE / SYSTIMESTAMP benchmark. |
| Temporal DATEADD | 229,87 μs | 1.565,93 μs | 1.336,07 μs | 85,32% | :white_check_mark: | DATEADD / DATE_ADD / TIMESTAMPADD cross-dialect benchmark. |
| Temporal NOW in ORDER BY | 316,02 μs | 2.516,43 μs | 2.200,42 μs | 87,44% | :white_check_mark: | Sort/order benchmark involving current time expressions. |
| Temporal NOW in WHERE | 168,98 μs | 2.082,97 μs | 1.913,98 μs | 91,89% | :white_check_mark: | Predicate evaluation with current time function. |
| **Transactions** |  |  |  |  |  |  |
| Nested savepoint flow | 1.135,20 μs | 561.746,43 μs | 560.611,23 μs | 99,8% | :white_check_mark: | Benchmark for nested savepoint orchestration in realistic transactional flows. |
| Release savepoint | 140,45 μs | 1.948,57 μs | 1.808,12 μs | 92,79% | :white_check_mark: | Benchmark for RELEASE SAVEPOINT handling. |
| Rollback to savepoint | 801,32 μs | 495.223,00 μs | 494.421,68 μs | 99,84% | :white_check_mark: | Benchmark for rollback-to-savepoint and snapshot restoration. |
| Savepoint create | 94,70 μs | 1.767,80 μs | 1.673,10 μs | 94,64% | :white_check_mark: | Benchmark for SAVEPOINT creation cost and transaction state tracking. |
| Transaction commit | 661,07 μs | 464.102,13 μs | 463.441,07 μs | 99,86% | :white_check_mark: | Measures transaction commit overhead for a small write workload. |
| Transaction rollback | 892,77 μs | 471.230,20 μs | 470.337,43 μs | 99,81% | :white_check_mark: | Measures transaction rollback overhead for a small write workload. |

Source files:
- ./../../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Db2_DbSqlLikeMem_Benchmarks-report.html
- ./../../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Db2_Testcontainers_Benchmarks-report.html

