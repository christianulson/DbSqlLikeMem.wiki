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
| Parse auto-dialect TOP/LIMIT/FETCH | 0.2227 μs | N/A | - | - | - | Parser benchmark for automatic pagination dialect adaptation. |
| Parse complex join | 0.4498 μs | N/A | - | - | - | Parser-focused benchmark for larger join trees and predicates. |
| Parse insert returning | 0.2255 μs | N/A | - | - | - | Parser benchmark for INSERT ... RETURNING flows. |
| Parse on conflict do update | 0.3252 μs | N/A | - | - | - | Parser benchmark for PostgreSQL/SQLite style UPSERT syntax handling. |
| Parse simple select | 0.1161 μs | N/A | - | - | - | Parser-focused benchmark to isolate simple SELECT parsing cost. |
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
| Batch insert 10 | 88.2629 μs | 124,175.2750 μs | 124.087,012 us | 99,93% | :white_check_mark: | Multi-statement / runner-oriented batch insert scenario. |
| Batch insert 100 | 700.0495 μs | 167,231.5083 μs | 166.531,459 us | 99,58% | :white_check_mark: | Multi-statement / runner-oriented batch insert 100 scenario. |
| Batch mixed read/write | 67.4581 μs | 147,215.6250 μs | 147.148,167 us | 99,95% | :white_check_mark: | Mixed DML and query batch flow closer to real application scripts. |
| Batch non-query | 97.8965 μs | 149,563.3167 μs | 149.465,420 us | 99,93% | :white_check_mark: | Benchmark for pure non-query batch execution. |
| Batch reader multi-result | 55.2533 μs | 157,934.3250 μs | 157.879,072 us | 99,97% | :white_check_mark: | ExecuteReader and multi-result batch flow. |
| Batch scalar | 56.0713 μs | 145,835.5667 μs | 145.779,495 us | 99,96% | :white_check_mark: | Multi-statement scalar pipeline benchmark. |
| Batch transaction control | 28.1306 μs | 164,671.1167 μs | 164.642,986 us | 99,98% | :white_check_mark: | Batch flow with BEGIN/COMMIT/ROLLBACK or equivalent transaction control. |
| Insert batch 10 | 124.9502 μs | 210,165.3667 μs | 210.040,417 us | 99,94% | :white_check_mark: | New benchmark for smaller batch size to complement InsertBatch100. |
| Insert batch 100 | 1,157.5530 μs | 1,218,716.4333 μs | 1.217.558,880 us | 99,91% | :white_check_mark: | Measures the insertion of one hundred rows in a sequential batch workload. |
| Insert batch 100 parallel | 1,411.3569 μs | 254,618.7167 μs | 253.207,360 us | 99,45% | :white_check_mark: | Priority benchmark to measure concurrent batch insert throughput. |
| Parse multi-statement batch | 0.4268 μs | N/A | - | - | - | Parser benchmark for multi-statement scripts and batch splitting. |
| Row count in batch | 44.0979 μs | 119,309.2833 μs | 119.265,185 us | 99,96% | :white_check_mark: | Rowcount tracking across batch statements. |
| **Core** |  |  |  |  |  |  |
| Connection open | 1.9457 μs | 6,537.2402 μs | 6.535,295 us | 99,97% | :white_check_mark: | Measures the overhead to create and open a fresh provider connection. |
| Delete by PK | 63.2435 μs | 212,085.2222 μs | 212.021,979 us | 99,97% | :white_check_mark: | Measures deleting one row identified by primary key. |
| Insert single row | 32.2786 μs | 133,901.9600 μs | 133.869,681 us | 99,98% | :white_check_mark: | Measures a single-row insert path end-to-end. |
| Row count after insert | 19.3463 μs | 126,738.4067 μs | 126.719,060 us | 99,98% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-insert tracking. |
| Row count after select | 37.9590 μs | 119,209.6467 μs | 119.171,688 us | 99,97% | :white_check_mark: | FOUND_ROWS()/rowcount-style post-select tracking. |
| Row count after update | 39.7212 μs | 126,775.2067 μs | 126.735,486 us | 99,97% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-update tracking. |
| Select by PK | 31.2856 μs | 148,146.6917 μs | 148.115,406 us | 99,98% | :white_check_mark: | Measures point lookup by primary key. |
| Select join | 80.2647 μs | 258,956.7167 μs | 258.876,452 us | 99,97% | :white_check_mark: | Measures a representative joined read query across benchmark tables. |
| Sequence next value | N/A | N/A | - | - | - | Measures obtaining the next value from a database sequence or equivalent. |
| Update by PK | 56.2263 μs | 158,294.2333 μs | 158.238,007 us | 99,96% | :white_check_mark: | Measures updating one row identified by primary key. |
| Upsert | 46.7434 μs | 124,709.3533 μs | 124.662,610 us | 99,96% | :white_check_mark: | Measures the provider-specific upsert path. |
| **Diagnostics** |  |  |  |  |  |  |
| Execution plan / LastExecutionPlan | 32.4346 μs | N/A | - | - | - | Mock-only backlog seed for the wiki matrix. |
| **Dialect** |  |  |  |  |  |  |
| Parse string aggregate within group | 0.2465 μs | N/A | - | - | - | Parser benchmark for ordered-set aggregate syntax. |
| String aggregate | 61.6420 μs | 123,893.1333 μs | 123.831,491 us | 99,95% | :white_check_mark: | Measures provider string aggregation with default ordering/shape. |
| String aggregate custom separator | 49.2660 μs | 124,810.4083 μs | 124.761,142 us | 99,96% | :white_check_mark: | Aggregate concatenation with custom separator benchmark. |
| String aggregate distinct | 68.1373 μs | 131,190.1583 μs | 131.122,021 us | 99,95% | :white_check_mark: | DISTINCT aggregate concatenation benchmark. |
| String aggregate large group | 587.8380 μs | 1,163,508.2333 μs | 1.162.920,395 us | 99,95% | :white_check_mark: | Large-group concatenation benchmark to stress aggregation engine. |
| String aggregate ordered | 65.8061 μs | 133,249.4417 μs | 133.183,636 us | 99,95% | :white_check_mark: | Ordered STRING_AGG / GROUP_CONCAT / LISTAGG benchmark. |
| **Json** |  |  |  |  |  |  |
| JSON insert cast | 18.8105 μs | 10,334.4174 μs | 10.315,607 us | 99,82% | :white_check_mark: | JSON insert/extract flow including type coercion and cast overhead. |
| JSON path read | 18.7831 μs | 10,734.3438 μs | 10.715,561 us | 99,83% | :white_check_mark: | Path-oriented JSON extraction with nested traversal. |
| JSON scalar read | 18.5588 μs | 18,064.7687 μs | 18.046,210 us | 99,9% | :white_check_mark: | JSON_VALUE / JSON_EXTRACT / operator-based scalar access. |
| Parse JSON extract | 0.1780 μs | N/A | - | - | - | Parser benchmark for JSON path extraction expressions. |
| **Setup** |  |  |  |  |  |  |
| Create schema | 12.8120 μs | 208,983.2667 μs | 208.970,455 us | 99,99% | :white_check_mark: | Measures the cost to create the base benchmark schema and required objects. |
| **Temporal** |  |  |  |  |  |  |
| Date scalar | 10.6925 μs | 14,227.7130 μs | 14.217,021 us | 99,92% | :white_check_mark: | Measures a representative scalar date/time expression. |
| Temporal current timestamp | 10.7464 μs | 11,001.4203 μs | 10.990,674 us | 99,9% | :white_check_mark: | CURRENT_TIMESTAMP / NOW / GETDATE / SYSTIMESTAMP benchmark. |
| Temporal DATEADD | 16.9412 μs | 21,881.8281 μs | 21.864,887 us | 99,92% | :white_check_mark: | DATEADD / DATE_ADD / TIMESTAMPADD cross-dialect benchmark. |
| Temporal NOW in ORDER BY | 44.4583 μs | 128,352.2778 μs | 128.307,820 us | 99,97% | :white_check_mark: | Sort/order benchmark involving current time expressions. |
| Temporal NOW in WHERE | 35.3156 μs | 90,163.8222 μs | 90.128,507 us | 99,96% | :white_check_mark: | Predicate evaluation with current time function. |
| **Transactions** |  |  |  |  |  |  |
| Nested savepoint flow | 59.5302 μs | 102,720.5533 μs | 102.661,023 us | 99,94% | :white_check_mark: | Benchmark for nested savepoint orchestration in realistic transactional flows. |
| Release savepoint | 3.3545 μs | 25,219.5594 μs | 25.216,205 us | 99,99% | :white_check_mark: | Benchmark for RELEASE SAVEPOINT handling. |
| Rollback to savepoint | 45.6906 μs | 112,237.8583 μs | 112.192,168 us | 99,96% | :white_check_mark: | Benchmark for rollback-to-savepoint and snapshot restoration. |
| Savepoint create | 3.0633 μs | 12,793.7156 μs | 12.790,652 us | 99,98% | :white_check_mark: | Benchmark for SAVEPOINT creation cost and transaction state tracking. |
| Transaction commit | 32.6084 μs | 112,330.3733 μs | 112.297,765 us | 99,97% | :white_check_mark: | Measures transaction commit overhead for a small write workload. |
| Transaction rollback | 32.0339 μs | 121,008.3667 μs | 120.976,333 us | 99,97% | :white_check_mark: | Measures transaction rollback overhead for a small write workload. |

Source files:
- ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.MySql_DbSqlLikeMem_Benchmarks-report.html
- ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.MySql_Testcontainers_Benchmarks-report.html

## SQL Server

| Feature | DbSqlLikeMem | Testcontainers | Diff | Percent | Result | Description |
|---|---:|---:|---:|---:|:---:|:---:|
| **AdvancedQuery** |  |  |  |  |  |  |
| Cross apply projection | pending | pending | - | - | - | Complex query benchmark using CROSS APPLY or LATERAL semantics. |
| CTE simple | 63.9486 μs | 37,256.4154 μs | 37.192,467 us | 99,83% | :white_check_mark: | Backlog benchmark for common table expressions. |
| Distinct projection | pending | pending | - | - | - | Complex comparison benchmark for DISTINCT projection and deduplication. |
| Group by HAVING | pending | pending | - | - | - | Complex comparison benchmark for grouped aggregates with HAVING. |
| Merge basic | 129.1780 μs | 52,826.5700 μs | 52.697,392 us | 99,76% | :white_check_mark: | Backlog benchmark for MERGE-based upsert flows. |
| Multi-join aggregate | pending | pending | - | - | - | Complex comparison benchmark for multi-join aggregate workloads. |
| Outer apply projection | pending | pending | - | - | - | Complex query benchmark using OUTER APPLY or LEFT LATERAL semantics. |
| Parse auto-dialect TOP/LIMIT/FETCH | 0.2088 μs | N/A | - | - | - | Parser benchmark for automatic pagination dialect adaptation. |
| Parse complex join | 0.4101 μs | N/A | - | - | - | Parser-focused benchmark for larger join trees and predicates. |
| Parse insert returning | 0.2427 μs | N/A | - | - | - | Parser benchmark for INSERT ... RETURNING flows. |
| Parse on conflict do update | 0.3304 μs | N/A | - | - | - | Parser benchmark for PostgreSQL/SQLite style UPSERT syntax handling. |
| Parse simple select | 0.1168 μs | N/A | - | - | - | Parser-focused benchmark to isolate simple SELECT parsing cost. |
| Partition pruning select | 310.7011 μs | N/A | - | - | - | Backlog benchmark for partition-pruned read paths. |
| Pivot count | 83.7356 μs | 38,414.1897 μs | 38.330,454 us | 99,78% | :white_check_mark: | Backlog benchmark for PIVOT/UNPIVOT style transformation. |
| Returning insert | 49.2137 μs | 35,659.4896 μs | 35.610,276 us | 99,86% | :white_check_mark: | INSERT ... RETURNING / OUTPUT benchmark. |
| Returning update | 96.4206 μs | 50,482.8000 μs | 50.386,379 us | 99,81% | :white_check_mark: | UPDATE ... RETURNING / OUTPUT benchmark. |
| Select correlated count | pending | pending | - | - | - | Complex comparison benchmark for correlated subquery aggregation. |
| Select EXISTS predicate | pending | pending | - | - | - | Complex comparison benchmark for EXISTS subqueries over users/orders datasets. |
| Select IN subquery | pending | pending | - | - | - | Complex query benchmark using an IN sub-select predicate. |
| Select scalar subquery | pending | pending | - | - | - | Complex query benchmark using a scalar sub-select. |
| UNION ALL projection | pending | pending | - | - | - | Complex comparison benchmark for UNION ALL projections. |
| Window LAG | 97.4496 μs | 47,881.8028 μs | 47.784,353 us | 99,8% | :white_check_mark: | Backlog benchmark for LAG/analytic window processing. |
| Window ROW_NUMBER | 92.2639 μs | 47,004.5333 μs | 46.912,269 us | 99,8% | :white_check_mark: | Backlog benchmark for ROW_NUMBER window function. |
| **Batch** |  |  |  |  |  |  |
| Batch insert 10 | 115.9121 μs | 35,472.8738 μs | 35.356,962 us | 99,67% | :white_check_mark: | Multi-statement / runner-oriented batch insert scenario. |
| Batch insert 100 | 757.4245 μs | 40,626.3179 μs | 39.868,893 us | 98,14% | :white_check_mark: | Multi-statement / runner-oriented batch insert 100 scenario. |
| Batch mixed read/write | 107.3852 μs | 49,476.3636 μs | 49.368,978 us | 99,78% | :white_check_mark: | Mixed DML and query batch flow closer to real application scripts. |
| Batch non-query | 114.1725 μs | 58,184.8600 μs | 58.070,688 us | 99,8% | :white_check_mark: | Benchmark for pure non-query batch execution. |
| Batch reader multi-result | 100.7096 μs | 55,065.4100 μs | 54.964,700 us | 99,82% | :white_check_mark: | ExecuteReader and multi-result batch flow. |
| Batch scalar | 102.9124 μs | 50,210.0758 μs | 50.107,163 us | 99,8% | :white_check_mark: | Multi-statement scalar pipeline benchmark. |
| Batch transaction control | 31.0299 μs | 32,564.0356 μs | 32.533,006 us | 99,9% | :white_check_mark: | Batch flow with BEGIN/COMMIT/ROLLBACK or equivalent transaction control. |
| Insert batch 10 | 156.5307 μs | 96,147.4833 μs | 95.990,953 us | 99,84% | :white_check_mark: | New benchmark for smaller batch size to complement InsertBatch100. |
| Insert batch 100 | 1,213.0557 μs | 764,040.5000 μs | 762.827,444 us | 99,84% | :white_check_mark: | Measures the insertion of one hundred rows in a sequential batch workload. |
| Insert batch 100 parallel | 1,523.8176 μs | 252,603.4667 μs | 251.079,649 us | 99,4% | :white_check_mark: | Priority benchmark to measure concurrent batch insert throughput. |
| Parse multi-statement batch | 0.4651 μs | N/A | - | - | - | Parser benchmark for multi-statement scripts and batch splitting. |
| Row count in batch | 67.9318 μs | 46,469.1818 μs | 46.401,250 us | 99,85% | :white_check_mark: | Rowcount tracking across batch statements. |
| **Core** |  |  |  |  |  |  |
| Connection open | 2.1448 μs | 10,310.8464 μs | 10.308,702 us | 99,98% | :white_check_mark: | Measures the overhead to create and open a fresh provider connection. |
| Delete by PK | 81.1011 μs | 68,130.8778 μs | 68.049,777 us | 99,88% | :white_check_mark: | Measures deleting one row identified by primary key. |
| Insert single row | 48.3794 μs | 38,467.5833 μs | 38.419,204 us | 99,87% | :white_check_mark: | Measures a single-row insert path end-to-end. |
| Row count after insert | 20.2154 μs | 55,114.7889 μs | 55.094,574 us | 99,96% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-insert tracking. |
| Row count after select | 56.9081 μs | 43,712.8967 μs | 43.655,989 us | 99,87% | :white_check_mark: | FOUND_ROWS()/rowcount-style post-select tracking. |
| Row count after update | 46.4280 μs | 56,925.8222 μs | 56.879,394 us | 99,92% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-update tracking. |
| Select by PK | 53.8274 μs | 48,986.5303 μs | 48.932,703 us | 99,89% | :white_check_mark: | Measures point lookup by primary key. |
| Select join | 105.7677 μs | 81,905.4333 μs | 81.799,666 us | 99,87% | :white_check_mark: | Measures a representative joined read query across benchmark tables. |
| Sequence next value | 35.3424 μs | 42,655.5641 μs | 42.620,222 us | 99,92% | :white_check_mark: | Measures obtaining the next value from a database sequence or equivalent. |
| Update by PK | 73.8537 μs | 58,710.5889 μs | 58.636,735 us | 99,87% | :white_check_mark: | Measures updating one row identified by primary key. |
| Upsert | 123.3178 μs | 52,566.7633 μs | 52.443,446 us | 99,77% | :white_check_mark: | Measures the provider-specific upsert path. |
| **Diagnostics** |  |  |  |  |  |  |
| Execution plan / LastExecutionPlan | 48.2686 μs | N/A | - | - | - | Mock-only backlog seed for the wiki matrix. |
| **Dialect** |  |  |  |  |  |  |
| Parse string aggregate within group | 0.2524 μs | N/A | - | - | - | Parser benchmark for ordered-set aggregate syntax. |
| String aggregate | 75.7672 μs | 47,793.1424 μs | 47.717,375 us | 99,84% | :white_check_mark: | Measures provider string aggregation with default ordering/shape. |
| String aggregate custom separator | 76.8620 μs | 45,392.8750 μs | 45.316,013 us | 99,83% | :white_check_mark: | Aggregate concatenation with custom separator benchmark. |
| String aggregate distinct | 97.8552 μs | 59,049.8111 μs | 58.951,956 us | 99,83% | :white_check_mark: | DISTINCT aggregate concatenation benchmark. |
| String aggregate large group | 694.8191 μs | 362,789.2333 μs | 362.094,414 us | 99,81% | :white_check_mark: | Large-group concatenation benchmark to stress aggregation engine. |
| String aggregate ordered | 86.5889 μs | 53,658.0600 μs | 53.571,471 us | 99,84% | :white_check_mark: | Ordered STRING_AGG / GROUP_CONCAT / LISTAGG benchmark. |
| **Json** |  |  |  |  |  |  |
| JSON insert cast | 30.1581 μs | 10,192.9214 μs | 10.162,763 us | 99,7% | :white_check_mark: | JSON insert/extract flow including type coercion and cast overhead. |
| JSON path read | 31.4908 μs | 10,151.9083 μs | 10.120,418 us | 99,69% | :white_check_mark: | Path-oriented JSON extraction with nested traversal. |
| JSON scalar read | 38.9375 μs | 9,961.4833 μs | 9.922,546 us | 99,61% | :white_check_mark: | JSON_VALUE / JSON_EXTRACT / operator-based scalar access. |
| Parse JSON extract | 0.1812 μs | N/A | - | - | - | Parser benchmark for JSON path extraction expressions. |
| **Setup** |  |  |  |  |  |  |
| Create schema | 13.8706 μs | 45,243.2600 μs | 45.229,389 us | 99,97% | :white_check_mark: | Measures the cost to create the base benchmark schema and required objects. |
| **Temporal** |  |  |  |  |  |  |
| Date scalar | 26.8501 μs | 10,232.8359 μs | 10.205,986 us | 99,74% | :white_check_mark: | Measures a representative scalar date/time expression. |
| Temporal current timestamp | 26.9563 μs | 10,584.0115 μs | 10.557,055 us | 99,75% | :white_check_mark: | CURRENT_TIMESTAMP / NOW / GETDATE / SYSTIMESTAMP benchmark. |
| Temporal DATEADD | 36.3132 μs | 10,494.7563 μs | 10.458,443 us | 99,65% | :white_check_mark: | DATEADD / DATE_ADD / TIMESTAMPADD cross-dialect benchmark. |
| Temporal NOW in ORDER BY | 63.6158 μs | 33,990.6458 μs | 33.927,030 us | 99,81% | :white_check_mark: | Sort/order benchmark involving current time expressions. |
| Temporal NOW in WHERE | 53.8343 μs | 36,971.1381 μs | 36.917,304 us | 99,85% | :white_check_mark: | Predicate evaluation with current time function. |
| **Transactions** |  |  |  |  |  |  |
| Nested savepoint flow | 156.3322 μs | 36,750.5583 μs | 36.594,226 us | 99,57% | :white_check_mark: | Benchmark for nested savepoint orchestration in realistic transactional flows. |
| Release savepoint | 76.0061 μs | 11,242.0406 μs | 11.166,035 us | 99,32% | :white_check_mark: | Benchmark for RELEASE SAVEPOINT handling. |
| Rollback to savepoint | 127.3620 μs | 33,167.2578 μs | 33.039,896 us | 99,62% | :white_check_mark: | Benchmark for rollback-to-savepoint and snapshot restoration. |
| Savepoint create | 78.9437 μs | 11,076.8841 μs | 10.997,940 us | 99,29% | :white_check_mark: | Benchmark for SAVEPOINT creation cost and transaction state tracking. |
| Transaction commit | 53.7819 μs | 31,187.4792 μs | 31.133,697 us | 99,83% | :white_check_mark: | Measures transaction commit overhead for a small write workload. |
| Transaction rollback | 50.4958 μs | 29,865.7917 μs | 29.815,296 us | 99,83% | :white_check_mark: | Measures transaction rollback overhead for a small write workload. |

Source files:
- ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.SqlServer_DbSqlLikeMem_Benchmarks-report.html
- ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.SqlServer_Testcontainers_Benchmarks-report.html

## SQL Azure

| Feature | DbSqlLikeMem | External | Diff | Percent | Result | Description |
|---|---:|---:|---:|---:|:---:|:---:|
| **AdvancedQuery** |  |  |  |  |  |  |
| Cross apply projection | pending | N/A | - | - | - | Complex query benchmark using CROSS APPLY or LATERAL semantics. |
| CTE simple | 116.8380 μs | N/A | - | - | - | Backlog benchmark for common table expressions. |
| Distinct projection | pending | N/A | - | - | - | Complex comparison benchmark for DISTINCT projection and deduplication. |
| Group by HAVING | pending | N/A | - | - | - | Complex comparison benchmark for grouped aggregates with HAVING. |
| Merge basic | 160.4394 μs | N/A | - | - | - | Backlog benchmark for MERGE-based upsert flows. |
| Multi-join aggregate | pending | N/A | - | - | - | Complex comparison benchmark for multi-join aggregate workloads. |
| Outer apply projection | pending | N/A | - | - | - | Complex query benchmark using OUTER APPLY or LEFT LATERAL semantics. |
| Parse auto-dialect TOP/LIMIT/FETCH | 0.4807 μs | N/A | - | - | - | Parser benchmark for automatic pagination dialect adaptation. |
| Parse complex join | 0.8432 μs | N/A | - | - | - | Parser-focused benchmark for larger join trees and predicates. |
| Parse insert returning | 0.3637 μs | N/A | - | - | - | Parser benchmark for INSERT ... RETURNING flows. |
| Parse on conflict do update | 0.5107 μs | N/A | - | - | - | Parser benchmark for PostgreSQL/SQLite style UPSERT syntax handling. |
| Parse simple select | 0.2427 μs | N/A | - | - | - | Parser-focused benchmark to isolate simple SELECT parsing cost. |
| Partition pruning select | 455.6306 μs | N/A | - | - | - | Backlog benchmark for partition-pruned read paths. |
| Pivot count | 141.7821 μs | N/A | - | - | - | Backlog benchmark for PIVOT/UNPIVOT style transformation. |
| Returning insert | 86.3226 μs | N/A | - | - | - | INSERT ... RETURNING / OUTPUT benchmark. |
| Returning update | 176.3062 μs | N/A | - | - | - | UPDATE ... RETURNING / OUTPUT benchmark. |
| Select correlated count | pending | N/A | - | - | - | Complex comparison benchmark for correlated subquery aggregation. |
| Select EXISTS predicate | pending | N/A | - | - | - | Complex comparison benchmark for EXISTS subqueries over users/orders datasets. |
| Select IN subquery | pending | N/A | - | - | - | Complex query benchmark using an IN sub-select predicate. |
| Select scalar subquery | pending | N/A | - | - | - | Complex query benchmark using a scalar sub-select. |
| UNION ALL projection | pending | N/A | - | - | - | Complex comparison benchmark for UNION ALL projections. |
| Window LAG | 169.5489 μs | N/A | - | - | - | Backlog benchmark for LAG/analytic window processing. |
| Window ROW_NUMBER | 175.5698 μs | N/A | - | - | - | Backlog benchmark for ROW_NUMBER window function. |
| **Batch** |  |  |  |  |  |  |
| Batch insert 10 | 166.0444 μs | N/A | - | - | - | Multi-statement / runner-oriented batch insert scenario. |
| Batch insert 100 | 1,514.0911 μs | N/A | - | - | - | Multi-statement / runner-oriented batch insert 100 scenario. |
| Batch mixed read/write | 174.0964 μs | N/A | - | - | - | Mixed DML and query batch flow closer to real application scripts. |
| Batch non-query | 227.2294 μs | N/A | - | - | - | Benchmark for pure non-query batch execution. |
| Batch reader multi-result | 200.8769 μs | N/A | - | - | - | ExecuteReader and multi-result batch flow. |
| Batch scalar | 142.7837 μs | N/A | - | - | - | Multi-statement scalar pipeline benchmark. |
| Batch transaction control | 57.6230 μs | N/A | - | - | - | Batch flow with BEGIN/COMMIT/ROLLBACK or equivalent transaction control. |
| Insert batch 10 | 369.1318 μs | N/A | - | - | - | New benchmark for smaller batch size to complement InsertBatch100. |
| Insert batch 100 | 3,511.2382 μs | N/A | - | - | - | Measures the insertion of one hundred rows in a sequential batch workload. |
| Insert batch 100 parallel | 3,171.1344 μs | N/A | - | - | - | Priority benchmark to measure concurrent batch insert throughput. |
| Parse multi-statement batch | 0.6725 μs | N/A | - | - | - | Parser benchmark for multi-statement scripts and batch splitting. |
| Row count in batch | 100.2702 μs | N/A | - | - | - | Rowcount tracking across batch statements. |
| **Core** |  |  |  |  |  |  |
| Connection open | 3.4713 μs | N/A | - | - | - | Measures the overhead to create and open a fresh provider connection. |
| Delete by PK | 181.4451 μs | N/A | - | - | - | Measures deleting one row identified by primary key. |
| Insert single row | 81.4124 μs | N/A | - | - | - | Measures a single-row insert path end-to-end. |
| Row count after insert | 51.9567 μs | N/A | - | - | - | ROWCOUNT/ROW_COUNT/CHANGES style post-insert tracking. |
| Row count after select | 95.6161 μs | N/A | - | - | - | FOUND_ROWS()/rowcount-style post-select tracking. |
| Row count after update | 68.6384 μs | N/A | - | - | - | ROWCOUNT/ROW_COUNT/CHANGES style post-update tracking. |
| Select by PK | 86.8473 μs | N/A | - | - | - | Measures point lookup by primary key. |
| Select join | 201.1036 μs | N/A | - | - | - | Measures a representative joined read query across benchmark tables. |
| Sequence next value | 60.0115 μs | N/A | - | - | - | Measures obtaining the next value from a database sequence or equivalent. |
| Update by PK | 100.7762 μs | N/A | - | - | - | Measures updating one row identified by primary key. |
| Upsert | 265.6796 μs | N/A | - | - | - | Measures the provider-specific upsert path. |
| **Diagnostics** |  |  |  |  |  |  |
| Execution plan / LastExecutionPlan | 81.5490 μs | N/A | - | - | - | Mock-only backlog seed for the wiki matrix. |
| **Dialect** |  |  |  |  |  |  |
| Parse string aggregate within group | 0.4986 μs | N/A | - | - | - | Parser benchmark for ordered-set aggregate syntax. |
| String aggregate | 113.9814 μs | N/A | - | - | - | Measures provider string aggregation with default ordering/shape. |
| String aggregate custom separator | 120.1169 μs | N/A | - | - | - | Aggregate concatenation with custom separator benchmark. |
| String aggregate distinct | 139.4964 μs | N/A | - | - | - | DISTINCT aggregate concatenation benchmark. |
| String aggregate large group | 1,205.8558 μs | N/A | - | - | - | Large-group concatenation benchmark to stress aggregation engine. |
| String aggregate ordered | 202.1638 μs | N/A | - | - | - | Ordered STRING_AGG / GROUP_CONCAT / LISTAGG benchmark. |
| **Json** |  |  |  |  |  |  |
| JSON insert cast | 82.6992 μs | N/A | - | - | - | JSON insert/extract flow including type coercion and cast overhead. |
| JSON path read | 62.3319 μs | N/A | - | - | - | Path-oriented JSON extraction with nested traversal. |
| JSON scalar read | 67.7373 μs | N/A | - | - | - | JSON_VALUE / JSON_EXTRACT / operator-based scalar access. |
| Parse JSON extract | 0.4625 μs | N/A | - | - | - | Parser benchmark for JSON path extraction expressions. |
| **Setup** |  |  |  |  |  |  |
| Create schema | 22.0621 μs | N/A | - | - | - | Measures the cost to create the base benchmark schema and required objects. |
| **Temporal** |  |  |  |  |  |  |
| Date scalar | 54.6562 μs | N/A | - | - | - | Measures a representative scalar date/time expression. |
| Temporal current timestamp | 58.3889 μs | N/A | - | - | - | CURRENT_TIMESTAMP / NOW / GETDATE / SYSTIMESTAMP benchmark. |
| Temporal DATEADD | 57.9834 μs | N/A | - | - | - | DATEADD / DATE_ADD / TIMESTAMPADD cross-dialect benchmark. |
| Temporal NOW in ORDER BY | 135.3473 μs | N/A | - | - | - | Sort/order benchmark involving current time expressions. |
| Temporal NOW in WHERE | 124.7479 μs | N/A | - | - | - | Predicate evaluation with current time function. |
| **Transactions** |  |  |  |  |  |  |
| Nested savepoint flow | 447.4840 μs | N/A | - | - | - | Benchmark for nested savepoint orchestration in realistic transactional flows. |
| Release savepoint | 311.0873 μs | N/A | - | - | - | Benchmark for RELEASE SAVEPOINT handling. |
| Rollback to savepoint | 434.7207 μs | N/A | - | - | - | Benchmark for rollback-to-savepoint and snapshot restoration. |
| Savepoint create | 320.4584 μs | N/A | - | - | - | Benchmark for SAVEPOINT creation cost and transaction state tracking. |
| Transaction commit | 127.8621 μs | N/A | - | - | - | Measures transaction commit overhead for a small write workload. |
| Transaction rollback | 81.9181 μs | N/A | - | - | - | Measures transaction rollback overhead for a small write workload. |

Source files:
- ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.SqlAzure_DbSqlLikeMem_Benchmarks-report.html

## Oracle

| Feature | DbSqlLikeMem | Testcontainers | Diff | Percent | Result | Description |
|---|---:|---:|---:|---:|:---:|:---:|
| **AdvancedQuery** |  |  |  |  |  |  |
| Cross apply projection | pending | pending | - | - | - | Complex query benchmark using CROSS APPLY or LATERAL semantics. |
| CTE simple | 73.8335 μs | 135,581.9250 μs | 135.508,091 us | 99,95% | :white_check_mark: | Backlog benchmark for common table expressions. |
| Distinct projection | pending | pending | - | - | - | Complex comparison benchmark for DISTINCT projection and deduplication. |
| Group by HAVING | pending | pending | - | - | - | Complex comparison benchmark for grouped aggregates with HAVING. |
| Merge basic | N/A | N/A | - | - | - | Backlog benchmark for MERGE-based upsert flows. |
| Multi-join aggregate | pending | pending | - | - | - | Complex comparison benchmark for multi-join aggregate workloads. |
| Outer apply projection | pending | pending | - | - | - | Complex query benchmark using OUTER APPLY or LEFT LATERAL semantics. |
| Parse auto-dialect TOP/LIMIT/FETCH | 0.5242 μs | N/A | - | - | - | Parser benchmark for automatic pagination dialect adaptation. |
| Parse complex join | 1.0451 μs | N/A | - | - | - | Parser-focused benchmark for larger join trees and predicates. |
| Parse insert returning | 0.6134 μs | N/A | - | - | - | Parser benchmark for INSERT ... RETURNING flows. |
| Parse on conflict do update | 0.7412 μs | N/A | - | - | - | Parser benchmark for PostgreSQL/SQLite style UPSERT syntax handling. |
| Parse simple select | 0.3221 μs | N/A | - | - | - | Parser-focused benchmark to isolate simple SELECT parsing cost. |
| Partition pruning select | 561.9361 μs | N/A | - | - | - | Backlog benchmark for partition-pruned read paths. |
| Pivot count | N/A | N/A | - | - | - | Backlog benchmark for PIVOT/UNPIVOT style transformation. |
| Returning insert | 59.0690 μs | 146,915.3667 μs | 146.856,298 us | 99,96% | :white_check_mark: | INSERT ... RETURNING / OUTPUT benchmark. |
| Returning update | 196.5450 μs | 166,821.5250 μs | 166.624,980 us | 99,88% | :white_check_mark: | UPDATE ... RETURNING / OUTPUT benchmark. |
| Select correlated count | pending | pending | - | - | - | Complex comparison benchmark for correlated subquery aggregation. |
| Select EXISTS predicate | pending | pending | - | - | - | Complex comparison benchmark for EXISTS subqueries over users/orders datasets. |
| Select IN subquery | pending | pending | - | - | - | Complex query benchmark using an IN sub-select predicate. |
| Select scalar subquery | pending | pending | - | - | - | Complex query benchmark using a scalar sub-select. |
| UNION ALL projection | pending | pending | - | - | - | Complex comparison benchmark for UNION ALL projections. |
| Window LAG | 274.2429 μs | 186,553.2333 μs | 186.278,990 us | 99,85% | :white_check_mark: | Backlog benchmark for LAG/analytic window processing. |
| Window ROW_NUMBER | 132.2263 μs | 144,668.4167 μs | 144.536,190 us | 99,91% | :white_check_mark: | Backlog benchmark for ROW_NUMBER window function. |
| **Batch** |  |  |  |  |  |  |
| Batch insert 10 | 175.1704 μs | 180,182.6667 μs | 180.007,496 us | 99,9% | :white_check_mark: | Multi-statement / runner-oriented batch insert scenario. |
| Batch insert 100 | 1,047.8716 μs | 175,073.7667 μs | 174.025,895 us | 99,4% | :white_check_mark: | Multi-statement / runner-oriented batch insert 100 scenario. |
| Batch mixed read/write | 296.3749 μs | 156,188.3917 μs | 155.892,017 us | 99,81% | :white_check_mark: | Mixed DML and query batch flow closer to real application scripts. |
| Batch non-query | 154.9973 μs | 147,740.9333 μs | 147.585,936 us | 99,9% | :white_check_mark: | Benchmark for pure non-query batch execution. |
| Batch reader multi-result | 97.8318 μs | 163,177.7667 μs | 163.079,935 us | 99,94% | :white_check_mark: | ExecuteReader and multi-result batch flow. |
| Batch scalar | 86.3826 μs | 163,944.8556 μs | 163.858,473 us | 99,95% | :white_check_mark: | Multi-statement scalar pipeline benchmark. |
| Batch transaction control | 94.6046 μs | 164,542.0750 μs | 164.447,470 us | 99,94% | :white_check_mark: | Batch flow with BEGIN/COMMIT/ROLLBACK or equivalent transaction control. |
| Insert batch 10 | 249.9664 μs | 193,469.2667 μs | 193.219,300 us | 99,87% | :white_check_mark: | New benchmark for smaller batch size to complement InsertBatch100. |
| Insert batch 100 | 1,983.6502 μs | 676,504.9000 μs | 674.521,250 us | 99,71% | :white_check_mark: | Measures the insertion of one hundred rows in a sequential batch workload. |
| Insert batch 100 parallel | 5,039.9182 μs | 9,966,217.9000 μs | 9.961.177,982 us | 99,95% | :white_check_mark: | Priority benchmark to measure concurrent batch insert throughput. |
| Parse multi-statement batch | 0.8492 μs | N/A | - | - | - | Parser benchmark for multi-statement scripts and batch splitting. |
| Row count in batch | 72.8352 μs | 144,147.0167 μs | 144.074,182 us | 99,95% | :white_check_mark: | Rowcount tracking across batch statements. |
| **Core** |  |  |  |  |  |  |
| Connection open | 3.7304 μs | 45,578.2611 μs | 45.574,531 us | 99,99% | :white_check_mark: | Measures the overhead to create and open a fresh provider connection. |
| Delete by PK | 119.8568 μs | 147,929.0333 μs | 147.809,177 us | 99,92% | :white_check_mark: | Measures deleting one row identified by primary key. |
| Insert single row | 61.3747 μs | 261,364.1833 μs | 261.302,809 us | 99,98% | :white_check_mark: | Measures a single-row insert path end-to-end. |
| Row count after insert | 29.3122 μs | 124,154.4400 μs | 124.125,128 us | 99,98% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-insert tracking. |
| Row count after select | 90.1896 μs | 152,593.8750 μs | 152.503,685 us | 99,94% | :white_check_mark: | FOUND_ROWS()/rowcount-style post-select tracking. |
| Row count after update | 70.5263 μs | 154,992.8333 μs | 154.922,307 us | 99,95% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-update tracking. |
| Select by PK | 66.8241 μs | 150,473.0917 μs | 150.406,268 us | 99,96% | :white_check_mark: | Measures point lookup by primary key. |
| Select join | 224.5156 μs | 433,732.2000 μs | 433.507,684 us | 99,95% | :white_check_mark: | Measures a representative joined read query across benchmark tables. |
| Sequence next value | 34.5868 μs | 112,975.7333 μs | 112.941,147 us | 99,97% | :white_check_mark: | Measures obtaining the next value from a database sequence or equivalent. |
| Update by PK | 143.2151 μs | 157,872.3444 μs | 157.729,129 us | 99,91% | :white_check_mark: | Measures updating one row identified by primary key. |
| Upsert | 160.1199 μs | 188,545.3667 μs | 188.385,247 us | 99,92% | :white_check_mark: | Measures the provider-specific upsert path. |
| **Diagnostics** |  |  |  |  |  |  |
| Execution plan / LastExecutionPlan | 57.8031 μs | N/A | - | - | - | Mock-only backlog seed for the wiki matrix. |
| **Dialect** |  |  |  |  |  |  |
| Parse string aggregate within group | 0.3436 μs | N/A | - | - | - | Parser benchmark for ordered-set aggregate syntax. |
| String aggregate | 143.5285 μs | 194,791.1583 μs | 194.647,630 us | 99,93% | :white_check_mark: | Measures provider string aggregation with default ordering/shape. |
| String aggregate custom separator | 105.7859 μs | 332,238.4083 μs | 332.132,622 us | 99,97% | :white_check_mark: | Aggregate concatenation with custom separator benchmark. |
| String aggregate distinct | 127.5909 μs | 158,465.1000 μs | 158.337,509 us | 99,92% | :white_check_mark: | DISTINCT aggregate concatenation benchmark. |
| String aggregate large group | 2,597.3665 μs | 422,544.0000 μs | 419.946,634 us | 99,39% | :white_check_mark: | Large-group concatenation benchmark to stress aggregation engine. |
| String aggregate ordered | 116.1747 μs | 258,385.1889 μs | 258.269,014 us | 99,96% | :white_check_mark: | Ordered STRING_AGG / GROUP_CONCAT / LISTAGG benchmark. |
| **Json** |  |  |  |  |  |  |
| JSON insert cast | 36.9131 μs | 43,166.0750 μs | 43.129,162 us | 99,91% | :white_check_mark: | JSON insert/extract flow including type coercion and cast overhead. |
| JSON path read | 37.7463 μs | 58,318.7333 μs | 58.280,987 us | 99,94% | :white_check_mark: | Path-oriented JSON extraction with nested traversal. |
| JSON scalar read | 48.7728 μs | 50,587.1967 μs | 50.538,424 us | 99,9% | :white_check_mark: | JSON_VALUE / JSON_EXTRACT / operator-based scalar access. |
| Parse JSON extract | 0.2587 μs | N/A | - | - | - | Parser benchmark for JSON path extraction expressions. |
| **Setup** |  |  |  |  |  |  |
| Create schema | 30.7893 μs | 121,220.7067 μs | 121.189,917 us | 99,97% | :white_check_mark: | Measures the cost to create the base benchmark schema and required objects. |
| **Temporal** |  |  |  |  |  |  |
| Date scalar | 16.2032 μs | 83,671.2528 μs | 83.655,050 us | 99,98% | :white_check_mark: | Measures a representative scalar date/time expression. |
| Temporal current timestamp | 22.1674 μs | 58,794.7600 μs | 58.772,593 us | 99,96% | :white_check_mark: | CURRENT_TIMESTAMP / NOW / GETDATE / SYSTIMESTAMP benchmark. |
| Temporal DATEADD | 26.4419 μs | 60,690.0625 μs | 60.663,621 us | 99,96% | :white_check_mark: | DATEADD / DATE_ADD / TIMESTAMPADD cross-dialect benchmark. |
| Temporal NOW in ORDER BY | 94.8937 μs | 176,692.3667 μs | 176.597,473 us | 99,95% | :white_check_mark: | Sort/order benchmark involving current time expressions. |
| Temporal NOW in WHERE | 87.4595 μs | 171,540.7556 μs | 171.453,296 us | 99,95% | :white_check_mark: | Predicate evaluation with current time function. |
| **Transactions** |  |  |  |  |  |  |
| Nested savepoint flow | 126.6602 μs | 187,713.1222 μs | 187.586,462 us | 99,93% | :white_check_mark: | Benchmark for nested savepoint orchestration in realistic transactional flows. |
| Release savepoint | 7.8659 μs | 59,866.4037 μs | 59.858,538 us | 99,99% | :white_check_mark: | Benchmark for RELEASE SAVEPOINT handling. |
| Rollback to savepoint | 74.2304 μs | 177,765.1000 μs | 177.690,870 us | 99,96% | :white_check_mark: | Benchmark for rollback-to-savepoint and snapshot restoration. |
| Savepoint create | 8.8964 μs | 55,127.7481 μs | 55.118,852 us | 99,98% | :white_check_mark: | Benchmark for SAVEPOINT creation cost and transaction state tracking. |
| Transaction commit | 56.5537 μs | 181,021.3444 μs | 180.964,791 us | 99,97% | :white_check_mark: | Measures transaction commit overhead for a small write workload. |
| Transaction rollback | 75.3595 μs | 190,742.5556 μs | 190.667,196 us | 99,96% | :white_check_mark: | Measures transaction rollback overhead for a small write workload. |

Source files:
- ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Oracle_DbSqlLikeMem_Benchmarks-report.html
- ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Oracle_Testcontainers_Benchmarks-report.html

## PostgreSQL / Npgsql

| Feature | DbSqlLikeMem | Testcontainers | Diff | Percent | Result | Description |
|---|---:|---:|---:|---:|:---:|:---:|
| **AdvancedQuery** |  |  |  |  |  |  |
| Cross apply projection | pending | pending | - | - | - | Complex query benchmark using CROSS APPLY or LATERAL semantics. |
| CTE simple | 89.5519 μs | 34,026.6244 μs | 33.937,073 us | 99,74% | :white_check_mark: | Backlog benchmark for common table expressions. |
| Distinct projection | pending | pending | - | - | - | Complex comparison benchmark for DISTINCT projection and deduplication. |
| Group by HAVING | pending | pending | - | - | - | Complex comparison benchmark for grouped aggregates with HAVING. |
| Merge basic | 108.3505 μs | 38,232.6738 μs | 38.124,323 us | 99,72% | :white_check_mark: | Backlog benchmark for MERGE-based upsert flows. |
| Multi-join aggregate | pending | pending | - | - | - | Complex comparison benchmark for multi-join aggregate workloads. |
| Outer apply projection | pending | pending | - | - | - | Complex query benchmark using OUTER APPLY or LEFT LATERAL semantics. |
| Parse auto-dialect TOP/LIMIT/FETCH | 0.5052 μs | N/A | - | - | - | Parser benchmark for automatic pagination dialect adaptation. |
| Parse complex join | 0.6762 μs | N/A | - | - | - | Parser-focused benchmark for larger join trees and predicates. |
| Parse insert returning | 0.5523 μs | N/A | - | - | - | Parser benchmark for INSERT ... RETURNING flows. |
| Parse on conflict do update | 0.5109 μs | N/A | - | - | - | Parser benchmark for PostgreSQL/SQLite style UPSERT syntax handling. |
| Parse simple select | 0.3306 μs | N/A | - | - | - | Parser-focused benchmark to isolate simple SELECT parsing cost. |
| Partition pruning select | 486.8492 μs | N/A | - | - | - | Backlog benchmark for partition-pruned read paths. |
| Pivot count | N/A | N/A | - | - | - | Backlog benchmark for PIVOT/UNPIVOT style transformation. |
| Returning insert | 48.5947 μs | 63,778.8933 μs | 63.730,299 us | 99,92% | :white_check_mark: | INSERT ... RETURNING / OUTPUT benchmark. |
| Returning update | 85.5488 μs | 41,790.1312 μs | 41.704,582 us | 99,8% | :white_check_mark: | UPDATE ... RETURNING / OUTPUT benchmark. |
| Select correlated count | pending | pending | - | - | - | Complex comparison benchmark for correlated subquery aggregation. |
| Select EXISTS predicate | pending | pending | - | - | - | Complex comparison benchmark for EXISTS subqueries over users/orders datasets. |
| Select IN subquery | pending | pending | - | - | - | Complex query benchmark using an IN sub-select predicate. |
| Select scalar subquery | pending | pending | - | - | - | Complex query benchmark using a scalar sub-select. |
| UNION ALL projection | pending | pending | - | - | - | Complex comparison benchmark for UNION ALL projections. |
| Window LAG | 115.2928 μs | 47,007.9111 μs | 46.892,618 us | 99,75% | :white_check_mark: | Backlog benchmark for LAG/analytic window processing. |
| Window ROW_NUMBER | 121.2068 μs | 44,410.0833 μs | 44.288,877 us | 99,73% | :white_check_mark: | Backlog benchmark for ROW_NUMBER window function. |
| **Batch** |  |  |  |  |  |  |
| Batch insert 10 | 220.9198 μs | 41,803.5167 μs | 41.582,597 us | 99,47% | :white_check_mark: | Multi-statement / runner-oriented batch insert scenario. |
| Batch insert 100 | 961.9998 μs | 36,480.5000 μs | 35.518,500 us | 97,36% | :white_check_mark: | Multi-statement / runner-oriented batch insert 100 scenario. |
| Batch mixed read/write | 165.1247 μs | 38,894.4952 μs | 38.729,371 us | 99,58% | :white_check_mark: | Mixed DML and query batch flow closer to real application scripts. |
| Batch non-query | 170.9941 μs | 38,108.2795 μs | 37.937,285 us | 99,55% | :white_check_mark: | Benchmark for pure non-query batch execution. |
| Batch reader multi-result | 88.0920 μs | 46,574.5333 μs | 46.486,441 us | 99,81% | :white_check_mark: | ExecuteReader and multi-result batch flow. |
| Batch scalar | 87.0718 μs | 36,679.5205 μs | 36.592,449 us | 99,76% | :white_check_mark: | Multi-statement scalar pipeline benchmark. |
| Batch transaction control | 67.8869 μs | 36,678.5333 μs | 36.610,646 us | 99,81% | :white_check_mark: | Batch flow with BEGIN/COMMIT/ROLLBACK or equivalent transaction control. |
| Insert batch 10 | 215.0577 μs | 60,346.9190 μs | 60.131,861 us | 99,64% | :white_check_mark: | New benchmark for smaller batch size to complement InsertBatch100. |
| Insert batch 100 | 2,137.6042 μs | 505,522.3000 μs | 503.384,696 us | 99,58% | :white_check_mark: | Measures the insertion of one hundred rows in a sequential batch workload. |
| Insert batch 100 parallel | 4,868.9051 μs | 1,587,890.0333 μs | 1.583.021,128 us | 99,69% | :white_check_mark: | Priority benchmark to measure concurrent batch insert throughput. |
| Parse multi-statement batch | 1.0235 μs | N/A | - | - | - | Parser benchmark for multi-statement scripts and batch splitting. |
| Row count in batch | 75.4881 μs | 90,821.2792 μs | 90.745,791 us | 99,92% | :white_check_mark: | Rowcount tracking across batch statements. |
| **Core** |  |  |  |  |  |  |
| Connection open | 3.5636 μs | 29,782.3948 μs | 29.778,831 us | 99,99% | :white_check_mark: | Measures the overhead to create and open a fresh provider connection. |
| Delete by PK | 119.7977 μs | 75,461.0625 μs | 75.341,265 us | 99,84% | :white_check_mark: | Measures deleting one row identified by primary key. |
| Insert single row | 93.6149 μs | 68,500.4128 μs | 68.406,798 us | 99,86% | :white_check_mark: | Measures a single-row insert path end-to-end. |
| Row count after insert | 43.2504 μs | 54,049.7212 μs | 54.006,471 us | 99,92% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-insert tracking. |
| Row count after select | 106.9771 μs | 70,095.0917 μs | 69.988,115 us | 99,85% | :white_check_mark: | FOUND_ROWS()/rowcount-style post-select tracking. |
| Row count after update | 67.3764 μs | 60,682.3167 μs | 60.614,940 us | 99,89% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-update tracking. |
| Select by PK | 63.9309 μs | 46,208.3639 μs | 46.144,433 us | 99,86% | :white_check_mark: | Measures point lookup by primary key. |
| Select join | 155.0991 μs | 76,041.4286 μs | 75.886,330 us | 99,8% | :white_check_mark: | Measures a representative joined read query across benchmark tables. |
| Sequence next value | 28.1308 μs | 31,376.1771 μs | 31.348,046 us | 99,91% | :white_check_mark: | Measures obtaining the next value from a database sequence or equivalent. |
| Update by PK | 171.5646 μs | 59,581.2333 μs | 59.409,669 us | 99,71% | :white_check_mark: | Measures updating one row identified by primary key. |
| Upsert | 130.5727 μs | 40,054.1361 μs | 39.923,563 us | 99,67% | :white_check_mark: | Measures the provider-specific upsert path. |
| **Diagnostics** |  |  |  |  |  |  |
| Execution plan / LastExecutionPlan | 54.4507 μs | N/A | - | - | - | Mock-only backlog seed for the wiki matrix. |
| **Dialect** |  |  |  |  |  |  |
| Parse string aggregate within group | 0.4789 μs | N/A | - | - | - | Parser benchmark for ordered-set aggregate syntax. |
| String aggregate | 97.2053 μs | 47,848.9500 μs | 47.751,745 us | 99,8% | :white_check_mark: | Measures provider string aggregation with default ordering/shape. |
| String aggregate custom separator | 517.2600 μs | 70,405.3833 μs | 69.888,123 us | 99,27% | :white_check_mark: | Aggregate concatenation with custom separator benchmark. |
| String aggregate distinct | 415.1326 μs | 89,426.0611 μs | 89.010,929 us | 99,54% | :white_check_mark: | DISTINCT aggregate concatenation benchmark. |
| String aggregate large group | 1,974.3143 μs | 424,363.5667 μs | 422.389,252 us | 99,53% | :white_check_mark: | Large-group concatenation benchmark to stress aggregation engine. |
| String aggregate ordered | 651.9045 μs | 64,077.8067 μs | 63.425,902 us | 98,98% | :white_check_mark: | Ordered STRING_AGG / GROUP_CONCAT / LISTAGG benchmark. |
| **Json** |  |  |  |  |  |  |
| JSON insert cast | 40.9255 μs | 27,665.0047 μs | 27.624,079 us | 99,85% | :white_check_mark: | JSON insert/extract flow including type coercion and cast overhead. |
| JSON path read | 38.8020 μs | 19,396.2177 μs | 19.357,416 us | 99,8% | :white_check_mark: | Path-oriented JSON extraction with nested traversal. |
| JSON scalar read | 22.8154 μs | 18,164.5646 μs | 18.141,749 us | 99,87% | :white_check_mark: | JSON_VALUE / JSON_EXTRACT / operator-based scalar access. |
| Parse JSON extract | 0.2884 μs | N/A | - | - | - | Parser benchmark for JSON path extraction expressions. |
| **Setup** |  |  |  |  |  |  |
| Create schema | 18.4224 μs | 85,934.4800 μs | 85.916,058 us | 99,98% | :white_check_mark: | Measures the cost to create the base benchmark schema and required objects. |
| **Temporal** |  |  |  |  |  |  |
| Date scalar | 17.3866 μs | 19,910.0573 μs | 19.892,671 us | 99,91% | :white_check_mark: | Measures a representative scalar date/time expression. |
| Temporal current timestamp | 14.7421 μs | 21,124.7799 μs | 21.110,038 us | 99,93% | :white_check_mark: | CURRENT_TIMESTAMP / NOW / GETDATE / SYSTIMESTAMP benchmark. |
| Temporal DATEADD | 365.8822 μs | 18,441.8156 μs | 18.075,933 us | 98,02% | :white_check_mark: | DATEADD / DATE_ADD / TIMESTAMPADD cross-dialect benchmark. |
| Temporal NOW in ORDER BY | 86.6540 μs | 50,005.0833 μs | 49.918,429 us | 99,83% | :white_check_mark: | Sort/order benchmark involving current time expressions. |
| Temporal NOW in WHERE | 69.3819 μs | 66,113.5000 μs | 66.044,118 us | 99,9% | :white_check_mark: | Predicate evaluation with current time function. |
| **Transactions** |  |  |  |  |  |  |
| Nested savepoint flow | 89.3657 μs | 56,668.7604 μs | 56.579,395 us | 99,84% | :white_check_mark: | Benchmark for nested savepoint orchestration in realistic transactional flows. |
| Release savepoint | 10.0761 μs | 31,153.3224 μs | 31.143,246 us | 99,97% | :white_check_mark: | Benchmark for RELEASE SAVEPOINT handling. |
| Rollback to savepoint | 70.3348 μs | 61,387.5375 μs | 61.317,203 us | 99,89% | :white_check_mark: | Benchmark for rollback-to-savepoint and snapshot restoration. |
| Savepoint create | 8.2461 μs | 18,266.9828 μs | 18.258,737 us | 99,95% | :white_check_mark: | Benchmark for SAVEPOINT creation cost and transaction state tracking. |
| Transaction commit | 76.4235 μs | 54,177.4933 μs | 54.101,070 us | 99,86% | :white_check_mark: | Measures transaction commit overhead for a small write workload. |
| Transaction rollback | 47.9144 μs | 39,296.4802 μs | 39.248,566 us | 99,88% | :white_check_mark: | Measures transaction rollback overhead for a small write workload. |

Source files:
- ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Npgsql_DbSqlLikeMem_Benchmarks-report.html
- ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Npgsql_Testcontainers_Benchmarks-report.html

## SQLite

| Feature | DbSqlLikeMem | Native | Diff | Percent | Result | Description |
|---|---:|---:|---:|---:|:---:|:---:|
| **AdvancedQuery** |  |  |  |  |  |  |
| Cross apply projection | N/A | N/A | - | - | - | Complex query benchmark using CROSS APPLY or LATERAL semantics. |
| CTE simple | 70.3015 μs | 49.3571 μs | -20,944 us | -42,43% | :x: | Backlog benchmark for common table expressions. |
| Distinct projection | pending | pending | - | - | - | Complex comparison benchmark for DISTINCT projection and deduplication. |
| Group by HAVING | pending | pending | - | - | - | Complex comparison benchmark for grouped aggregates with HAVING. |
| Merge basic | N/A | N/A | - | - | - | Backlog benchmark for MERGE-based upsert flows. |
| Multi-join aggregate | pending | pending | - | - | - | Complex comparison benchmark for multi-join aggregate workloads. |
| Outer apply projection | N/A | N/A | - | - | - | Complex query benchmark using OUTER APPLY or LEFT LATERAL semantics. |
| Parse auto-dialect TOP/LIMIT/FETCH | 0.3288 μs | N/A | - | - | - | Parser benchmark for automatic pagination dialect adaptation. |
| Parse complex join | 0.6765 μs | N/A | - | - | - | Parser-focused benchmark for larger join trees and predicates. |
| Parse insert returning | 0.4953 μs | N/A | - | - | - | Parser benchmark for INSERT ... RETURNING flows. |
| Parse on conflict do update | 0.8828 μs | N/A | - | - | - | Parser benchmark for PostgreSQL/SQLite style UPSERT syntax handling. |
| Parse simple select | 0.2131 μs | N/A | - | - | - | Parser-focused benchmark to isolate simple SELECT parsing cost. |
| Partition pruning select | 610.8297 μs | N/A | - | - | - | Backlog benchmark for partition-pruned read paths. |
| Pivot count | N/A | N/A | - | - | - | Backlog benchmark for PIVOT/UNPIVOT style transformation. |
| Returning insert | 63.5885 μs | 47.3438 μs | -16,245 us | -34,31% | :x: | INSERT ... RETURNING / OUTPUT benchmark. |
| Returning update | 79.7265 μs | 51.4131 μs | -28,313 us | -55,07% | :x: | UPDATE ... RETURNING / OUTPUT benchmark. |
| Select correlated count | pending | pending | - | - | - | Complex comparison benchmark for correlated subquery aggregation. |
| Select EXISTS predicate | pending | pending | - | - | - | Complex comparison benchmark for EXISTS subqueries over users/orders datasets. |
| Select IN subquery | pending | pending | - | - | - | Complex query benchmark using an IN sub-select predicate. |
| Select scalar subquery | pending | pending | - | - | - | Complex query benchmark using a scalar sub-select. |
| UNION ALL projection | pending | pending | - | - | - | Complex comparison benchmark for UNION ALL projections. |
| Window LAG | 207.1115 μs | 60.5888 μs | -146,523 us | -241,83% | :x: | Backlog benchmark for LAG/analytic window processing. |
| Window ROW_NUMBER | 118.5487 μs | 64.0510 μs | -54,498 us | -85,08% | :x: | Backlog benchmark for ROW_NUMBER window function. |
| **Batch** |  |  |  |  |  |  |
| Batch insert 10 | 108.0590 μs | 57.1430 μs | -50,916 us | -89,1% | :x: | Multi-statement / runner-oriented batch insert scenario. |
| Batch insert 100 | 714.2419 μs | 119.3705 μs | -594,871 us | -498,34% | :x: | Multi-statement / runner-oriented batch insert 100 scenario. |
| Batch mixed read/write | 72.5694 μs | 57.4259 μs | -15,144 us | -26,37% | :x: | Mixed DML and query batch flow closer to real application scripts. |
| Batch non-query | 89.3192 μs | 70.4078 μs | -18,911 us | -26,86% | :x: | Benchmark for pure non-query batch execution. |
| Batch reader multi-result | 61.0995 μs | 54.5488 μs | -6,551 us | -12,01% | :x: | ExecuteReader and multi-result batch flow. |
| Batch scalar | 56.9789 μs | 61.2482 μs | 4,269 us | 6,97% | :white_check_mark: | Multi-statement scalar pipeline benchmark. |
| Batch transaction control | 29.6355 μs | 51.1841 μs | 21,549 us | 42,1% | :white_check_mark: | Batch flow with BEGIN/COMMIT/ROLLBACK or equivalent transaction control. |
| Insert batch 10 | 256.8201 μs | 70.7997 μs | -186,020 us | -262,74% | :x: | New benchmark for smaller batch size to complement InsertBatch100. |
| Insert batch 100 | 1,418.2189 μs | 264.6360 μs | -1.153,583 us | -435,91% | :x: | Measures the insertion of one hundred rows in a sequential batch workload. |
| Insert batch 100 parallel | 1,562.8775 μs | 19,288.8542 μs | 17.725,977 us | 91,9% | :white_check_mark: | Priority benchmark to measure concurrent batch insert throughput. |
| Parse multi-statement batch | 0.4233 μs | N/A | - | - | - | Parser benchmark for multi-statement scripts and batch splitting. |
| Row count in batch | 43.3890 μs | 56.7467 μs | 13,358 us | 23,54% | :white_check_mark: | Rowcount tracking across batch statements. |
| **Core** |  |  |  |  |  |  |
| Connection open | 2.1979 μs | 8.8877 μs | 6,690 us | 75,27% | :white_check_mark: | Measures the overhead to create and open a fresh provider connection. |
| Delete by PK | 74.0147 μs | 53.1860 μs | -20,829 us | -39,16% | :x: | Measures deleting one row identified by primary key. |
| Insert single row | 35.9028 μs | 48.8158 μs | 12,913 us | 26,45% | :white_check_mark: | Measures a single-row insert path end-to-end. |
| Row count after insert | 20.1679 μs | 46.8291 μs | 26,661 us | 56,93% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-insert tracking. |
| Row count after select | 44.5490 μs | 53.1110 μs | 8,562 us | 16,12% | :white_check_mark: | FOUND_ROWS()/rowcount-style post-select tracking. |
| Row count after update | 47.0829 μs | 48.3842 μs | 1,301 us | 2,69% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-update tracking. |
| Select by PK | 36.7464 μs | 48.7972 μs | 12,051 us | 24,7% | :white_check_mark: | Measures point lookup by primary key. |
| Select join | 98.7403 μs | 80.1259 μs | -18,614 us | -23,23% | :x: | Measures a representative joined read query across benchmark tables. |
| Sequence next value | N/A | N/A | - | - | - | Measures obtaining the next value from a database sequence or equivalent. |
| Update by PK | 67.9542 μs | 55.3573 μs | -12,597 us | -22,76% | :x: | Measures updating one row identified by primary key. |
| Upsert | 48.4826 μs | 53.3882 μs | 4,906 us | 9,19% | :white_check_mark: | Measures the provider-specific upsert path. |
| **Diagnostics** |  |  |  |  |  |  |
| Execution plan / LastExecutionPlan | 36.8052 μs | N/A | - | - | - | Mock-only backlog seed for the wiki matrix. |
| **Dialect** |  |  |  |  |  |  |
| Parse string aggregate within group | 0.2580 μs | N/A | - | - | - | Parser benchmark for ordered-set aggregate syntax. |
| String aggregate | 65.9362 μs | 55.5800 μs | -10,356 us | -18,63% | :x: | Measures provider string aggregation with default ordering/shape. |
| String aggregate custom separator | 59.1175 μs | 55.6911 μs | -3,426 us | -6,15% | :x: | Aggregate concatenation with custom separator benchmark. |
| String aggregate distinct | 69.4699 μs | 57.9202 μs | -11,550 us | -19,94% | :x: | DISTINCT aggregate concatenation benchmark. |
| String aggregate large group | 635.1674 μs | 164.4496 μs | -470,718 us | -286,24% | :x: | Large-group concatenation benchmark to stress aggregation engine. |
| String aggregate ordered | 78.7971 μs | 59.1690 μs | -19,628 us | -33,17% | :x: | Ordered STRING_AGG / GROUP_CONCAT / LISTAGG benchmark. |
| **Json** |  |  |  |  |  |  |
| JSON insert cast | 16.0518 μs | 11.1269 μs | -4,925 us | -44,26% | :x: | JSON insert/extract flow including type coercion and cast overhead. |
| JSON path read | 16.2349 μs | 10.7329 μs | -5,502 us | -51,26% | :x: | Path-oriented JSON extraction with nested traversal. |
| JSON scalar read | 15.8375 μs | 11.0498 μs | -4,788 us | -43,33% | :x: | JSON_VALUE / JSON_EXTRACT / operator-based scalar access. |
| Parse JSON extract | 0.1747 μs | N/A | - | - | - | Parser benchmark for JSON path extraction expressions. |
| **Setup** |  |  |  |  |  |  |
| Create schema | 14.4271 μs | 64.4608 μs | 50,034 us | 77,62% | :white_check_mark: | Measures the cost to create the base benchmark schema and required objects. |
| **Temporal** |  |  |  |  |  |  |
| Date scalar | 10.5352 μs | 10.0601 μs | -0,475 us | -4,72% | :x: | Measures a representative scalar date/time expression. |
| Temporal current timestamp | 11.0310 μs | 10.7212 μs | -0,310 us | -2,89% | :x: | CURRENT_TIMESTAMP / NOW / GETDATE / SYSTIMESTAMP benchmark. |
| Temporal DATEADD | 15.6843 μs | 10.8165 μs | -4,868 us | -45% | :x: | DATEADD / DATE_ADD / TIMESTAMPADD cross-dialect benchmark. |
| Temporal NOW in ORDER BY | 47.6487 μs | 56.4921 μs | 8,843 us | 15,65% | :white_check_mark: | Sort/order benchmark involving current time expressions. |
| Temporal NOW in WHERE | 35.3941 μs | 51.3167 μs | 15,923 us | 31,03% | :white_check_mark: | Predicate evaluation with current time function. |
| **Transactions** |  |  |  |  |  |  |
| Nested savepoint flow | 60.5749 μs | 64.1478 μs | 3,573 us | 5,57% | :white_check_mark: | Benchmark for nested savepoint orchestration in realistic transactional flows. |
| Release savepoint | 3.6157 μs | 14.0635 μs | 10,448 us | 74,29% | :white_check_mark: | Benchmark for RELEASE SAVEPOINT handling. |
| Rollback to savepoint | 45.6820 μs | 59.1490 μs | 13,467 us | 22,77% | :white_check_mark: | Benchmark for rollback-to-savepoint and snapshot restoration. |
| Savepoint create | 3.0866 μs | 12.6226 μs | 9,536 us | 75,55% | :white_check_mark: | Benchmark for SAVEPOINT creation cost and transaction state tracking. |
| Transaction commit | 34.2142 μs | 52.0355 μs | 17,821 us | 34,25% | :white_check_mark: | Measures transaction commit overhead for a small write workload. |
| Transaction rollback | 34.5359 μs | 54.1832 μs | 19,647 us | 36,26% | :white_check_mark: | Measures transaction rollback overhead for a small write workload. |

Source files:
- ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Sqlite_DbSqlLikeMem_Benchmarks-report.html
- ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Sqlite_Native_Benchmarks-report.html

## DB2

| Feature | DbSqlLikeMem | Testcontainers | Diff | Percent | Result | Description |
|---|---:|---:|---:|---:|:---:|:---:|
| **AdvancedQuery** |  |  |  |  |  |  |
| Cross apply projection | pending | pending | - | - | - | Complex query benchmark using CROSS APPLY or LATERAL semantics. |
| CTE simple | 148.9513 μs | 367,728.3000 μs | 367.579,349 us | 99,96% | :white_check_mark: | Backlog benchmark for common table expressions. |
| Distinct projection | pending | pending | - | - | - | Complex comparison benchmark for DISTINCT projection and deduplication. |
| Group by HAVING | pending | pending | - | - | - | Complex comparison benchmark for grouped aggregates with HAVING. |
| Merge basic | 244.4633 μs | 336,096.5667 μs | 335.852,103 us | 99,93% | :white_check_mark: | Backlog benchmark for MERGE-based upsert flows. |
| Multi-join aggregate | pending | pending | - | - | - | Complex comparison benchmark for multi-join aggregate workloads. |
| Outer apply projection | pending | pending | - | - | - | Complex query benchmark using OUTER APPLY or LEFT LATERAL semantics. |
| Parse auto-dialect TOP/LIMIT/FETCH | 0.2083 μs | N/A | - | - | - | Parser benchmark for automatic pagination dialect adaptation. |
| Parse complex join | 0.4293 μs | N/A | - | - | - | Parser-focused benchmark for larger join trees and predicates. |
| Parse insert returning | 0.2257 μs | N/A | - | - | - | Parser benchmark for INSERT ... RETURNING flows. |
| Parse on conflict do update | 0.3279 μs | N/A | - | - | - | Parser benchmark for PostgreSQL/SQLite style UPSERT syntax handling. |
| Parse simple select | 0.1248 μs | N/A | - | - | - | Parser-focused benchmark to isolate simple SELECT parsing cost. |
| Partition pruning select | 283.0799 μs | N/A | - | - | - | Backlog benchmark for partition-pruned read paths. |
| Pivot count | N/A | N/A | - | - | - | Backlog benchmark for PIVOT/UNPIVOT style transformation. |
| Returning insert | 33.9167 μs | 411,276.3833 μs | 411.242,467 us | 99,99% | :white_check_mark: | INSERT ... RETURNING / OUTPUT benchmark. |
| Returning update | 56.6980 μs | 330,030.6500 μs | 329.973,952 us | 99,98% | :white_check_mark: | UPDATE ... RETURNING / OUTPUT benchmark. |
| Select correlated count | pending | pending | - | - | - | Complex comparison benchmark for correlated subquery aggregation. |
| Select EXISTS predicate | pending | pending | - | - | - | Complex comparison benchmark for EXISTS subqueries over users/orders datasets. |
| Select IN subquery | pending | pending | - | - | - | Complex query benchmark using an IN sub-select predicate. |
| Select scalar subquery | pending | pending | - | - | - | Complex query benchmark using a scalar sub-select. |
| UNION ALL projection | pending | pending | - | - | - | Complex comparison benchmark for UNION ALL projections. |
| Window LAG | 75.6915 μs | 384,649.2667 μs | 384.573,575 us | 99,98% | :white_check_mark: | Backlog benchmark for LAG/analytic window processing. |
| Window ROW_NUMBER | 78.4336 μs | 349,280.1000 μs | 349.201,666 us | 99,98% | :white_check_mark: | Backlog benchmark for ROW_NUMBER window function. |
| **Batch** |  |  |  |  |  |  |
| Batch insert 10 | 90.7486 μs | 362,500.8333 μs | 362.410,085 us | 99,97% | :white_check_mark: | Multi-statement / runner-oriented batch insert scenario. |
| Batch insert 100 | 761.4554 μs | 600,656.1333 μs | 599.894,678 us | 99,87% | :white_check_mark: | Multi-statement / runner-oriented batch insert 100 scenario. |
| Batch mixed read/write | 69.4601 μs | 358,407.1000 μs | 358.337,640 us | 99,98% | :white_check_mark: | Mixed DML and query batch flow closer to real application scripts. |
| Batch non-query | 92.7571 μs | 368,937.1000 μs | 368.844,343 us | 99,97% | :white_check_mark: | Benchmark for pure non-query batch execution. |
| Batch reader multi-result | 57.9210 μs | 557,333.3333 μs | 557.275,412 us | 99,99% | :white_check_mark: | ExecuteReader and multi-result batch flow. |
| Batch scalar | 56.7561 μs | 394,464.9333 μs | 394.408,177 us | 99,99% | :white_check_mark: | Multi-statement scalar pipeline benchmark. |
| Batch transaction control | 27.6485 μs | 380,590.0000 μs | 380.562,352 us | 99,99% | :white_check_mark: | Batch flow with BEGIN/COMMIT/ROLLBACK or equivalent transaction control. |
| Insert batch 10 | 126.3739 μs | 366,988.2667 μs | 366.861,893 us | 99,97% | :white_check_mark: | New benchmark for smaller batch size to complement InsertBatch100. |
| Insert batch 100 | 1,168.8420 μs | 1,079,836.4667 μs | 1.078.667,625 us | 99,89% | :white_check_mark: | Measures the insertion of one hundred rows in a sequential batch workload. |
| Insert batch 100 parallel | 1,462.1504 μs | 843,687.2000 μs | 842.225,050 us | 99,83% | :white_check_mark: | Priority benchmark to measure concurrent batch insert throughput. |
| Parse multi-statement batch | 0.4380 μs | N/A | - | - | - | Parser benchmark for multi-statement scripts and batch splitting. |
| Row count in batch | 42.4458 μs | 396,202.6000 μs | 396.160,154 us | 99,99% | :white_check_mark: | Rowcount tracking across batch statements. |
| **Core** |  |  |  |  |  |  |
| Connection open | 2.0250 μs | 5,668.3674 μs | 5.666,342 us | 99,96% | :white_check_mark: | Measures the overhead to create and open a fresh provider connection. |
| Delete by PK | 60.1059 μs | 438,365.4000 μs | 438.305,294 us | 99,99% | :white_check_mark: | Measures deleting one row identified by primary key. |
| Insert single row | 34.2750 μs | 371,933.0667 μs | 371.898,792 us | 99,99% | :white_check_mark: | Measures a single-row insert path end-to-end. |
| Row count after insert | 18.3759 μs | 384,462.9333 μs | 384.444,557 us | 100% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-insert tracking. |
| Row count after select | 38.2571 μs | 377,658.6333 μs | 377.620,376 us | 99,99% | :white_check_mark: | FOUND_ROWS()/rowcount-style post-select tracking. |
| Row count after update | 39.4576 μs | 385,905.5333 μs | 385.866,076 us | 99,99% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-update tracking. |
| Select by PK | 32.3014 μs | 400,585.6667 μs | 400.553,365 us | 99,99% | :white_check_mark: | Measures point lookup by primary key. |
| Select join | 90.9704 μs | 1,037,723.3000 μs | 1.037.632,330 us | 99,99% | :white_check_mark: | Measures a representative joined read query across benchmark tables. |
| Sequence next value | 6.4416 μs | 33,705.2178 μs | 33.698,776 us | 99,98% | :white_check_mark: | Measures obtaining the next value from a database sequence or equivalent. |
| Update by PK | 62.2565 μs | 440,221.9333 μs | 440.159,677 us | 99,99% | :white_check_mark: | Measures updating one row identified by primary key. |
| Upsert | 146.9093 μs | 362,464.6000 μs | 362.317,691 us | 99,96% | :white_check_mark: | Measures the provider-specific upsert path. |
| **Diagnostics** |  |  |  |  |  |  |
| Execution plan / LastExecutionPlan | 35.4949 μs | N/A | - | - | - | Mock-only backlog seed for the wiki matrix. |
| **Dialect** |  |  |  |  |  |  |
| Parse string aggregate within group | 0.2595 μs | N/A | - | - | - | Parser benchmark for ordered-set aggregate syntax. |
| String aggregate | 87.2883 μs | 359,846.8667 μs | 359.759,578 us | 99,98% | :white_check_mark: | Measures provider string aggregation with default ordering/shape. |
| String aggregate custom separator | 75.7746 μs | 343,488.8167 μs | 343.413,042 us | 99,98% | :white_check_mark: | Aggregate concatenation with custom separator benchmark. |
| String aggregate distinct | 92.5871 μs | 347,626.4667 μs | 347.533,880 us | 99,97% | :white_check_mark: | DISTINCT aggregate concatenation benchmark. |
| String aggregate large group | 645.4036 μs | 555,893.4333 μs | 555.248,030 us | 99,88% | :white_check_mark: | Large-group concatenation benchmark to stress aggregation engine. |
| String aggregate ordered | 98.8499 μs | 398,665.6667 μs | 398.566,817 us | 99,98% | :white_check_mark: | Ordered STRING_AGG / GROUP_CONCAT / LISTAGG benchmark. |
| **Json** |  |  |  |  |  |  |
| JSON insert cast | 68.4774 μs | 7,125.0336 μs | 7.056,556 us | 99,04% | :white_check_mark: | JSON insert/extract flow including type coercion and cast overhead. |
| JSON path read | 66.9157 μs | 8,961.6365 μs | 8.894,721 us | 99,25% | :white_check_mark: | Path-oriented JSON extraction with nested traversal. |
| JSON scalar read | 67.3407 μs | 7,349.9333 μs | 7.282,593 us | 99,08% | :white_check_mark: | JSON_VALUE / JSON_EXTRACT / operator-based scalar access. |
| Parse JSON extract | 0.1823 μs | N/A | - | - | - | Parser benchmark for JSON path extraction expressions. |
| **Setup** |  |  |  |  |  |  |
| Create schema | 13.2378 μs | 703,074.5667 μs | 703.061,329 us | 100% | :white_check_mark: | Measures the cost to create the base benchmark schema and required objects. |
| **Temporal** |  |  |  |  |  |  |
| Date scalar | 62.1302 μs | 7,459.2430 μs | 7.397,113 us | 99,17% | :white_check_mark: | Measures a representative scalar date/time expression. |
| Temporal current timestamp | 61.1590 μs | 6,173.3482 μs | 6.112,189 us | 99,01% | :white_check_mark: | CURRENT_TIMESTAMP / NOW / GETDATE / SYSTIMESTAMP benchmark. |
| Temporal DATEADD | 71.9341 μs | 5,888.6335 μs | 5.816,699 us | 98,78% | :white_check_mark: | DATEADD / DATE_ADD / TIMESTAMPADD cross-dialect benchmark. |
| Temporal NOW in ORDER BY | 140.4972 μs | 342,079.0167 μs | 341.938,520 us | 99,96% | :white_check_mark: | Sort/order benchmark involving current time expressions. |
| Temporal NOW in WHERE | 109.3137 μs | 320,597.3000 μs | 320.487,986 us | 99,97% | :white_check_mark: | Predicate evaluation with current time function. |
| **Transactions** |  |  |  |  |  |  |
| Nested savepoint flow | 120.2295 μs | 305,696.8000 μs | 305.576,571 us | 99,96% | :white_check_mark: | Benchmark for nested savepoint orchestration in realistic transactional flows. |
| Release savepoint | 71.0806 μs | 7,047.2281 μs | 6.976,148 us | 98,99% | :white_check_mark: | Benchmark for RELEASE SAVEPOINT handling. |
| Rollback to savepoint | 133.1926 μs | 293,015.8333 μs | 292.882,641 us | 99,95% | :white_check_mark: | Benchmark for rollback-to-savepoint and snapshot restoration. |
| Savepoint create | 3.0200 μs | 6,295.9387 μs | 6.292,919 us | 99,95% | :white_check_mark: | Benchmark for SAVEPOINT creation cost and transaction state tracking. |
| Transaction commit | 36.3788 μs | 306,936.0000 μs | 306.899,621 us | 99,99% | :white_check_mark: | Measures transaction commit overhead for a small write workload. |
| Transaction rollback | 32.7075 μs | 273,592.4500 μs | 273.559,743 us | 99,99% | :white_check_mark: | Measures transaction rollback overhead for a small write workload. |

Source files:
- ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Db2_DbSqlLikeMem_Benchmarks-report.html
- ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Db2_Testcontainers_Benchmarks-report.html

