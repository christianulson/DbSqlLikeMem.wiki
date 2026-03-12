# Performance matrix

> Gerado automaticamente a partir dos relatórios `*-report-github.md` do BenchmarkDotNet e do catálogo `benchmark-feature-map.json`.
> Percentual: valor positivo = app mais rápida; valor negativo = banco mais rápido.

## MySQL

| Feature | DbSqlLikeMem | Testcontainers | Diff | Percent | Result | Description |
|---|---:|---:|---:|---:|:---:|:---:|
| **AdvancedQuery** |  |  |  |  |  |  |
| CTE simple | N/A | N/A | - | - | - | Backlog benchmark for common table expressions. |
| Distinct projection | pending | pending | - | - | - | Complex comparison benchmark for DISTINCT projection and deduplication. |
| Group by HAVING | pending | pending | - | - | - | Complex comparison benchmark for grouped aggregates with HAVING. |
| Merge basic | N/A | N/A | - | - | - | Backlog benchmark for MERGE-based upsert flows. |
| Multi-join aggregate | pending | pending | - | - | - | Complex comparison benchmark for multi-join aggregate workloads. |
| Parse auto-dialect TOP/LIMIT/FETCH | pending | N/A | - | - | - | Parser benchmark for automatic pagination dialect adaptation. |
| Parse complex join | pending | N/A | - | - | - | Parser-focused benchmark for larger join trees and predicates. |
| Parse insert returning | pending | N/A | - | - | - | Parser benchmark for INSERT ... RETURNING flows. |
| Parse on conflict do update | pending | N/A | - | - | - | Parser benchmark for PostgreSQL/SQLite style UPSERT syntax handling. |
| Parse simple select | pending | N/A | - | - | - | Parser-focused benchmark to isolate simple SELECT parsing cost. |
| Partition pruning select | N/A | N/A | - | - | - | Backlog benchmark for partition-pruned read paths. |
| Pivot count | N/A | N/A | - | - | - | Backlog benchmark for PIVOT/UNPIVOT style transformation. |
| Returning insert | N/A | N/A | - | - | - | INSERT ... RETURNING / OUTPUT benchmark. |
| Returning update | N/A | N/A | - | - | - | UPDATE ... RETURNING / OUTPUT benchmark. |
| Select correlated count | pending | pending | - | - | - | Complex comparison benchmark for correlated subquery aggregation. |
| Select EXISTS predicate | pending | pending | - | - | - | Complex comparison benchmark for EXISTS subqueries over users/orders datasets. |
| UNION ALL projection | pending | pending | - | - | - | Complex comparison benchmark for UNION ALL projections. |
| Window LAG | N/A | N/A | - | - | - | Backlog benchmark for LAG/analytic window processing. |
| Window ROW_NUMBER | N/A | N/A | - | - | - | Backlog benchmark for ROW_NUMBER window function. |
| **Batch** |  |  |  |  |  |  |
| Batch insert 10 | 192.706 μs | 101,953.3 μs | 101.760,594 us | 99,81% | :white_check_mark: | Multi-statement / runner-oriented batch insert scenario. |
| Batch insert 100 | 1,088.686 μs | 160,486.0 μs | 159.397,314 us | 99,32% | :white_check_mark: | Multi-statement / runner-oriented batch insert 100 scenario. |
| Batch mixed read/write | 61.033 μs | 117,837.5 μs | 117.776,467 us | 99,95% | :white_check_mark: | Mixed DML and query batch flow closer to real application scripts. |
| Batch non-query | 107.065 μs | 117,168.0 μs | 117.060,935 us | 99,91% | :white_check_mark: | Benchmark for pure non-query batch execution. |
| Batch reader multi-result | pending | pending | - | - | - | ExecuteReader and multi-result batch flow. |
| Batch scalar | 113.153 μs | 118,225.6 μs | 118.112,447 us | 99,9% | :white_check_mark: | Multi-statement scalar pipeline benchmark. |
| Batch transaction control | pending | pending | - | - | - | Batch flow with BEGIN/COMMIT/ROLLBACK or equivalent transaction control. |
| Insert batch 10 | 185.251 μs | 185,048.9 μs | 184.863,649 us | 99,9% | :white_check_mark: | New benchmark for smaller batch size to complement InsertBatch100. |
| Insert batch 100 | 1,085.989 μs | 1,156,817.7 μs | 1.155.731,711 us | 99,91% | :white_check_mark: |  |
| Insert batch 100 parallel | NA | NA | - | - | - | Priority benchmark to measure concurrent batch insert throughput. |
| Parse multi-statement batch | pending | N/A | - | - | - | Parser benchmark for multi-statement scripts and batch splitting. |
| Row count in batch | pending | pending | - | - | - | Rowcount tracking across batch statements. |
| **Core** |  |  |  |  |  |  |
| Connection open | 3.304 μs | 436.1 μs | 432,796 us | 99,24% | :white_check_mark: |  |
| Delete by PK | 108.290 μs | 114,833.3 μs | 114.725,010 us | 99,91% | :white_check_mark: |  |
| Insert single row | 64.207 μs | 79,737.1 μs | 79.672,893 us | 99,92% | :white_check_mark: |  |
| Row count after insert | 21.148 μs | 110,437.2 μs | 110.416,052 us | 99,98% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-insert tracking. |
| Row count after select | 43.903 μs | 117,307.9 μs | 117.263,997 us | 99,96% | :white_check_mark: | FOUND_ROWS()/rowcount-style post-select tracking. |
| Row count after update | 46.465 μs | 99,483.9 μs | 99.437,435 us | 99,95% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-update tracking. |
| Select by PK | 54.150 μs | 118,595.0 μs | 118.540,850 us | 99,95% | :white_check_mark: |  |
| Select join | 110.250 μs | 228,537.0 μs | 228.426,750 us | 99,95% | :white_check_mark: |  |
| Sequence next value | N/A | N/A | - | - | - |  |
| Update by PK | 52.372 μs | 116,845.8 μs | 116.793,428 us | 99,96% | :white_check_mark: |  |
| Upsert | 52.839 μs | 119,007.7 μs | 118.954,861 us | 99,96% | :white_check_mark: |  |
| **Diagnostics** |  |  |  |  |  |  |
| Execution plan / LastExecutionPlan | pending | N/A | - | - | - | Mock-only backlog seed for the wiki matrix. |
| **Dialect** |  |  |  |  |  |  |
| Parse string aggregate within group | pending | N/A | - | - | - | Parser benchmark for ordered-set aggregate syntax. |
| String aggregate | 96.987 μs | 119,577.8 μs | 119.480,813 us | 99,92% | :white_check_mark: |  |
| String aggregate custom separator | 115.661 μs | 113,930.5 μs | 113.814,839 us | 99,9% | :white_check_mark: | Aggregate concatenation with custom separator benchmark. |
| String aggregate distinct | 112.597 μs | 131,057.8 μs | 130.945,203 us | 99,91% | :white_check_mark: | DISTINCT aggregate concatenation benchmark. |
| String aggregate large group | 561.314 μs | 574,118.2 μs | 573.556,886 us | 99,9% | :white_check_mark: | Large-group concatenation benchmark to stress aggregation engine. |
| String aggregate ordered | 101.220 μs | 130,188.9 μs | 130.087,680 us | 99,92% | :white_check_mark: | Ordered STRING_AGG / GROUP_CONCAT / LISTAGG benchmark. |
| **Json** |  |  |  |  |  |  |
| JSON insert cast | pending | pending | - | - | - | JSON insert/extract flow including type coercion and cast overhead. |
| JSON path read | 23.283 μs | 825.9 μs | 802,617 us | 97,18% | :white_check_mark: | Path-oriented JSON extraction with nested traversal. |
| JSON scalar read | 23.523 μs | 938.1 μs | 914,577 us | 97,49% | :white_check_mark: | JSON_VALUE / JSON_EXTRACT / operator-based scalar access. |
| Parse JSON extract | pending | N/A | - | - | - | Parser benchmark for JSON path extraction expressions. |
| **Setup** |  |  |  |  |  |  |
| Create schema | 13.352 μs | 140,123.9 μs | 140.110,548 us | 99,99% | :white_check_mark: |  |
| **Temporal** |  |  |  |  |  |  |
| Date scalar | 12.765 μs | 735.7 μs | 722,935 us | 98,26% | :white_check_mark: |  |
| Temporal current timestamp | 12.216 μs | 783.5 μs | 771,284 us | 98,44% | :white_check_mark: | CURRENT_TIMESTAMP / NOW / GETDATE / SYSTIMESTAMP benchmark. |
| Temporal DATEADD | 23.116 μs | 738.2 μs | 715,084 us | 96,87% | :white_check_mark: | DATEADD / DATE_ADD / TIMESTAMPADD cross-dialect benchmark. |
| Temporal NOW in ORDER BY | 56.391 μs | 130,603.0 μs | 130.546,609 us | 99,96% | :white_check_mark: | Sort/order benchmark involving current time expressions. |
| Temporal NOW in WHERE | 53.709 μs | 103,364.5 μs | 103.310,791 us | 99,95% | :white_check_mark: | Predicate evaluation with current time function. |
| **Transactions** |  |  |  |  |  |  |
| Nested savepoint flow | 104.602 μs | 115,736.3 μs | 115.631,698 us | 99,91% | :white_check_mark: | Benchmark for nested savepoint orchestration in realistic transactional flows. |
| Release savepoint | 4.282 μs | 1,884.6 μs | 1.880,318 us | 99,77% | :white_check_mark: | Benchmark for RELEASE SAVEPOINT handling. |
| Rollback to savepoint | 48.691 μs | 99,169.5 μs | 99.120,809 us | 99,95% | :white_check_mark: | Benchmark for rollback-to-savepoint and snapshot restoration. |
| Savepoint create | 3.950 μs | 1,412.9 μs | 1.408,950 us | 99,72% | :white_check_mark: | Benchmark for SAVEPOINT creation cost and transaction state tracking. |
| Transaction commit | 48.662 μs | 101,750.5 μs | 101.701,838 us | 99,95% | :white_check_mark: |  |
| Transaction rollback | 43.534 μs | 99,089.9 μs | 99.046,366 us | 99,96% | :white_check_mark: |  |

Source files:
- ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.MySql_DbSqlLikeMem_Benchmarks-report.html
- ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.MySql_Testcontainers_Benchmarks-report.html

## SQL Server

| Feature | DbSqlLikeMem | Testcontainers | Diff | Percent | Result | Description |
|---|---:|---:|---:|---:|:---:|:---:|
| **AdvancedQuery** |  |  |  |  |  |  |
| CTE simple | 56.757 μs | 17,984.4219 μs | 17.927,665 us | 99,68% | :white_check_mark: | Backlog benchmark for common table expressions. |
| Distinct projection | pending | pending | - | - | - | Complex comparison benchmark for DISTINCT projection and deduplication. |
| Group by HAVING | pending | pending | - | - | - | Complex comparison benchmark for grouped aggregates with HAVING. |
| Merge basic | pending | pending | - | - | - | Backlog benchmark for MERGE-based upsert flows. |
| Multi-join aggregate | pending | pending | - | - | - | Complex comparison benchmark for multi-join aggregate workloads. |
| Parse auto-dialect TOP/LIMIT/FETCH | pending | N/A | - | - | - | Parser benchmark for automatic pagination dialect adaptation. |
| Parse complex join | pending | N/A | - | - | - | Parser-focused benchmark for larger join trees and predicates. |
| Parse insert returning | pending | N/A | - | - | - | Parser benchmark for INSERT ... RETURNING flows. |
| Parse on conflict do update | pending | N/A | - | - | - | Parser benchmark for PostgreSQL/SQLite style UPSERT syntax handling. |
| Parse simple select | pending | N/A | - | - | - | Parser-focused benchmark to isolate simple SELECT parsing cost. |
| Partition pruning select | pending | N/A | - | - | - | Backlog benchmark for partition-pruned read paths. |
| Pivot count | pending | pending | - | - | - | Backlog benchmark for PIVOT/UNPIVOT style transformation. |
| Returning insert | pending | pending | - | - | - | INSERT ... RETURNING / OUTPUT benchmark. |
| Returning update | pending | pending | - | - | - | UPDATE ... RETURNING / OUTPUT benchmark. |
| Select correlated count | pending | pending | - | - | - | Complex comparison benchmark for correlated subquery aggregation. |
| Select EXISTS predicate | pending | pending | - | - | - | Complex comparison benchmark for EXISTS subqueries over users/orders datasets. |
| UNION ALL projection | pending | pending | - | - | - | Complex comparison benchmark for UNION ALL projections. |
| Window LAG | 99.184 μs | 30,876.7396 μs | 30.777,556 us | 99,68% | :white_check_mark: | Backlog benchmark for LAG/analytic window processing. |
| Window ROW_NUMBER | 100.919 μs | 32,666.3222 μs | 32.565,403 us | 99,69% | :white_check_mark: | Backlog benchmark for ROW_NUMBER window function. |
| **Batch** |  |  |  |  |  |  |
| Batch insert 10 | 175.731 μs | 26,843.8323 μs | 26.668,101 us | 99,35% | :white_check_mark: | Multi-statement / runner-oriented batch insert scenario. |
| Batch insert 100 | 1,133.019 μs | 76,425.8867 μs | 75.292,868 us | 98,52% | :white_check_mark: | Multi-statement / runner-oriented batch insert 100 scenario. |
| Batch mixed read/write | 170.964 μs | 23,290.8250 μs | 23.119,861 us | 99,27% | :white_check_mark: | Mixed DML and query batch flow closer to real application scripts. |
| Batch non-query | 155.302 μs | 37,991.9795 μs | 37.836,678 us | 99,59% | :white_check_mark: | Benchmark for pure non-query batch execution. |
| Batch reader multi-result | pending | pending | - | - | - | ExecuteReader and multi-result batch flow. |
| Batch scalar | 97.449 μs | 36,170.7622 μs | 36.073,313 us | 99,73% | :white_check_mark: | Multi-statement scalar pipeline benchmark. |
| Batch transaction control | pending | pending | - | - | - | Batch flow with BEGIN/COMMIT/ROLLBACK or equivalent transaction control. |
| Insert batch 10 | 191.648 μs | 75,481.3467 μs | 75.289,699 us | 99,75% | :white_check_mark: | New benchmark for smaller batch size to complement InsertBatch100. |
| Insert batch 100 | 1,197.866 μs | 719,054.6333 μs | 717.856,767 us | 99,83% | :white_check_mark: |  |
| Insert batch 100 parallel | NA | NA | - | - | - | Priority benchmark to measure concurrent batch insert throughput. |
| Parse multi-statement batch | pending | N/A | - | - | - | Parser benchmark for multi-statement scripts and batch splitting. |
| Row count in batch | pending | pending | - | - | - | Rowcount tracking across batch statements. |
| **Core** |  |  |  |  |  |  |
| Connection open | 2.875 μs | 0.8333 μs | -2,042 us | -245,01% | :x: |  |
| Delete by PK | 174.086 μs | 52,346.8394 μs | 52.172,753 us | 99,67% | :white_check_mark: |  |
| Insert single row | 45.201 μs | 23,390.3969 μs | 23.345,196 us | 99,81% | :white_check_mark: |  |
| Row count after insert | 24.280 μs | 24,769.5021 μs | 24.745,222 us | 99,9% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-insert tracking. |
| Row count after select | 46.415 μs | 30,927.2911 μs | 30.880,876 us | 99,85% | :white_check_mark: | FOUND_ROWS()/rowcount-style post-select tracking. |
| Row count after update | 30.767 μs | 41,203.1583 μs | 41.172,391 us | 99,93% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-update tracking. |
| Select by PK | 53.310 μs | 29,471.2490 μs | 29.417,939 us | 99,82% | :white_check_mark: |  |
| Select join | 110.572 μs | 57,509.4963 μs | 57.398,924 us | 99,81% | :white_check_mark: |  |
| Sequence next value | 21.727 μs | 24,125.9990 μs | 24.104,272 us | 99,91% | :white_check_mark: |  |
| Update by PK | 187.877 μs | 40,935.4000 μs | 40.747,523 us | 99,54% | :white_check_mark: |  |
| Upsert | 183.310 μs | 38,697.6667 μs | 38.514,357 us | 99,53% | :white_check_mark: |  |
| **Diagnostics** |  |  |  |  |  |  |
| Execution plan / LastExecutionPlan | pending | N/A | - | - | - | Mock-only backlog seed for the wiki matrix. |
| **Dialect** |  |  |  |  |  |  |
| Parse string aggregate within group | pending | N/A | - | - | - | Parser benchmark for ordered-set aggregate syntax. |
| String aggregate | 106.384 μs | 36,952.2833 μs | 36.845,899 us | 99,71% | :white_check_mark: |  |
| String aggregate custom separator | 163.245 μs | 31,806.1958 μs | 31.642,951 us | 99,49% | :white_check_mark: | Aggregate concatenation with custom separator benchmark. |
| String aggregate distinct | 144.053 μs | 48,982.9848 μs | 48.838,932 us | 99,71% | :white_check_mark: | DISTINCT aggregate concatenation benchmark. |
| String aggregate large group | 1,008.068 μs | 354,232.8667 μs | 353.224,799 us | 99,72% | :white_check_mark: | Large-group concatenation benchmark to stress aggregation engine. |
| String aggregate ordered | 154.829 μs | 46,714.3806 μs | 46.559,552 us | 99,67% | :white_check_mark: | Ordered STRING_AGG / GROUP_CONCAT / LISTAGG benchmark. |
| **Json** |  |  |  |  |  |  |
| JSON insert cast | pending | pending | - | - | - | JSON insert/extract flow including type coercion and cast overhead. |
| JSON path read | 20.378 μs | 654.8914 μs | 634,513 us | 96,89% | :white_check_mark: | Path-oriented JSON extraction with nested traversal. |
| JSON scalar read | 19.601 μs | 599.2258 μs | 579,625 us | 96,73% | :white_check_mark: | JSON_VALUE / JSON_EXTRACT / operator-based scalar access. |
| Parse JSON extract | pending | N/A | - | - | - | Parser benchmark for JSON path extraction expressions. |
| **Setup** |  |  |  |  |  |  |
| Create schema | 13.289 μs | 30,408.6800 μs | 30.395,391 us | 99,96% | :white_check_mark: |  |
| **Temporal** |  |  |  |  |  |  |
| Date scalar | 11.643 μs | 564.9288 μs | 553,286 us | 97,94% | :white_check_mark: |  |
| Temporal current timestamp | 12.707 μs | 524.3409 μs | 511,634 us | 97,58% | :white_check_mark: | CURRENT_TIMESTAMP / NOW / GETDATE / SYSTIMESTAMP benchmark. |
| Temporal DATEADD | 19.180 μs | 611.3628 μs | 592,183 us | 96,86% | :white_check_mark: | DATEADD / DATE_ADD / TIMESTAMPADD cross-dialect benchmark. |
| Temporal NOW in ORDER BY | 51.984 μs | 33,756.8133 μs | 33.704,829 us | 99,85% | :white_check_mark: | Sort/order benchmark involving current time expressions. |
| Temporal NOW in WHERE | 47.958 μs | 24,342.5938 μs | 24.294,636 us | 99,8% | :white_check_mark: | Predicate evaluation with current time function. |
| **Transactions** |  |  |  |  |  |  |
| Nested savepoint flow | NA | 27,510.8604 μs | - | - | - | Benchmark for nested savepoint orchestration in realistic transactional flows. |
| Release savepoint | NA | 2,161.3933 μs | - | - | - | Benchmark for RELEASE SAVEPOINT handling. |
| Rollback to savepoint | NA | 27,525.1708 μs | - | - | - | Benchmark for rollback-to-savepoint and snapshot restoration. |
| Savepoint create | NA | 1,694.7946 μs | - | - | - | Benchmark for SAVEPOINT creation cost and transaction state tracking. |
| Transaction commit | 43.134 μs | 25,265.9479 μs | 25.222,814 us | 99,83% | :white_check_mark: |  |
| Transaction rollback | 43.588 μs | 19,352.9844 μs | 19.309,396 us | 99,77% | :white_check_mark: |  |

Source files:
- ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.SqlServer_DbSqlLikeMem_Benchmarks-report.html
- ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.SqlServer_Testcontainers_Benchmarks-report.html

## SQL Azure

| Feature | DbSqlLikeMem | External | Diff | Percent | Result | Description |
|---|---:|---:|---:|---:|:---:|:---:|
| **AdvancedQuery** |  |  |  |  |  |  |
| CTE simple | 50.258 μs | N/A | - | - | - | Backlog benchmark for common table expressions. |
| Distinct projection | pending | N/A | - | - | - | Complex comparison benchmark for DISTINCT projection and deduplication. |
| Group by HAVING | pending | N/A | - | - | - | Complex comparison benchmark for grouped aggregates with HAVING. |
| Merge basic | pending | N/A | - | - | - | Backlog benchmark for MERGE-based upsert flows. |
| Multi-join aggregate | pending | N/A | - | - | - | Complex comparison benchmark for multi-join aggregate workloads. |
| Parse auto-dialect TOP/LIMIT/FETCH | pending | N/A | - | - | - | Parser benchmark for automatic pagination dialect adaptation. |
| Parse complex join | pending | N/A | - | - | - | Parser-focused benchmark for larger join trees and predicates. |
| Parse insert returning | pending | N/A | - | - | - | Parser benchmark for INSERT ... RETURNING flows. |
| Parse on conflict do update | pending | N/A | - | - | - | Parser benchmark for PostgreSQL/SQLite style UPSERT syntax handling. |
| Parse simple select | pending | N/A | - | - | - | Parser-focused benchmark to isolate simple SELECT parsing cost. |
| Partition pruning select | pending | N/A | - | - | - | Backlog benchmark for partition-pruned read paths. |
| Pivot count | pending | N/A | - | - | - | Backlog benchmark for PIVOT/UNPIVOT style transformation. |
| Returning insert | pending | N/A | - | - | - | INSERT ... RETURNING / OUTPUT benchmark. |
| Returning update | pending | N/A | - | - | - | UPDATE ... RETURNING / OUTPUT benchmark. |
| Select correlated count | pending | N/A | - | - | - | Complex comparison benchmark for correlated subquery aggregation. |
| Select EXISTS predicate | pending | N/A | - | - | - | Complex comparison benchmark for EXISTS subqueries over users/orders datasets. |
| UNION ALL projection | pending | N/A | - | - | - | Complex comparison benchmark for UNION ALL projections. |
| Window LAG | 96.841 μs | N/A | - | - | - | Backlog benchmark for LAG/analytic window processing. |
| Window ROW_NUMBER | 100.643 μs | N/A | - | - | - | Backlog benchmark for ROW_NUMBER window function. |
| **Batch** |  |  |  |  |  |  |
| Batch insert 10 | 214.487 μs | N/A | - | - | - | Multi-statement / runner-oriented batch insert scenario. |
| Batch insert 100 | 1,167.847 μs | N/A | - | - | - | Multi-statement / runner-oriented batch insert 100 scenario. |
| Batch mixed read/write | 169.772 μs | N/A | - | - | - | Mixed DML and query batch flow closer to real application scripts. |
| Batch non-query | 148.801 μs | N/A | - | - | - | Benchmark for pure non-query batch execution. |
| Batch reader multi-result | pending | N/A | - | - | - | ExecuteReader and multi-result batch flow. |
| Batch scalar | 97.904 μs | N/A | - | - | - | Multi-statement scalar pipeline benchmark. |
| Batch transaction control | pending | N/A | - | - | - | Batch flow with BEGIN/COMMIT/ROLLBACK or equivalent transaction control. |
| Insert batch 10 | 158.811 μs | N/A | - | - | - | New benchmark for smaller batch size to complement InsertBatch100. |
| Insert batch 100 | 1,232.921 μs | N/A | - | - | - |  |
| Insert batch 100 parallel | NA | N/A | - | - | - | Priority benchmark to measure concurrent batch insert throughput. |
| Parse multi-statement batch | pending | N/A | - | - | - | Parser benchmark for multi-statement scripts and batch splitting. |
| Row count in batch | pending | N/A | - | - | - | Rowcount tracking across batch statements. |
| **Core** |  |  |  |  |  |  |
| Connection open | 3.841 μs | N/A | - | - | - |  |
| Delete by PK | 172.174 μs | N/A | - | - | - |  |
| Insert single row | 43.641 μs | N/A | - | - | - |  |
| Row count after insert | 24.267 μs | N/A | - | - | - | ROWCOUNT/ROW_COUNT/CHANGES style post-insert tracking. |
| Row count after select | 48.175 μs | N/A | - | - | - | FOUND_ROWS()/rowcount-style post-select tracking. |
| Row count after update | 42.623 μs | N/A | - | - | - | ROWCOUNT/ROW_COUNT/CHANGES style post-update tracking. |
| Select by PK | 47.697 μs | N/A | - | - | - |  |
| Select join | 111.886 μs | N/A | - | - | - |  |
| Sequence next value | 17.758 μs | N/A | - | - | - |  |
| Update by PK | 220.973 μs | N/A | - | - | - |  |
| Upsert | 177.315 μs | N/A | - | - | - |  |
| **Diagnostics** |  |  |  |  |  |  |
| Execution plan / LastExecutionPlan | pending | N/A | - | - | - | Mock-only backlog seed for the wiki matrix. |
| **Dialect** |  |  |  |  |  |  |
| Parse string aggregate within group | pending | N/A | - | - | - | Parser benchmark for ordered-set aggregate syntax. |
| String aggregate | 105.008 μs | N/A | - | - | - |  |
| String aggregate custom separator | 188.996 μs | N/A | - | - | - | Aggregate concatenation with custom separator benchmark. |
| String aggregate distinct | 152.201 μs | N/A | - | - | - | DISTINCT aggregate concatenation benchmark. |
| String aggregate large group | 965.625 μs | N/A | - | - | - | Large-group concatenation benchmark to stress aggregation engine. |
| String aggregate ordered | 153.879 μs | N/A | - | - | - | Ordered STRING_AGG / GROUP_CONCAT / LISTAGG benchmark. |
| **Json** |  |  |  |  |  |  |
| JSON insert cast | pending | N/A | - | - | - | JSON insert/extract flow including type coercion and cast overhead. |
| JSON path read | 23.953 μs | N/A | - | - | - | Path-oriented JSON extraction with nested traversal. |
| JSON scalar read | 22.691 μs | N/A | - | - | - | JSON_VALUE / JSON_EXTRACT / operator-based scalar access. |
| Parse JSON extract | pending | N/A | - | - | - | Parser benchmark for JSON path extraction expressions. |
| **Setup** |  |  |  |  |  |  |
| Create schema | 14.159 μs | N/A | - | - | - |  |
| **Temporal** |  |  |  |  |  |  |
| Date scalar | 13.175 μs | N/A | - | - | - |  |
| Temporal current timestamp | 11.957 μs | N/A | - | - | - | CURRENT_TIMESTAMP / NOW / GETDATE / SYSTIMESTAMP benchmark. |
| Temporal DATEADD | 20.958 μs | N/A | - | - | - | DATEADD / DATE_ADD / TIMESTAMPADD cross-dialect benchmark. |
| Temporal NOW in ORDER BY | 51.234 μs | N/A | - | - | - | Sort/order benchmark involving current time expressions. |
| Temporal NOW in WHERE | 50.834 μs | N/A | - | - | - | Predicate evaluation with current time function. |
| **Transactions** |  |  |  |  |  |  |
| Nested savepoint flow | NA | N/A | - | - | - | Benchmark for nested savepoint orchestration in realistic transactional flows. |
| Release savepoint | NA | N/A | - | - | - | Benchmark for RELEASE SAVEPOINT handling. |
| Rollback to savepoint | NA | N/A | - | - | - | Benchmark for rollback-to-savepoint and snapshot restoration. |
| Savepoint create | NA | N/A | - | - | - | Benchmark for SAVEPOINT creation cost and transaction state tracking. |
| Transaction commit | 41.846 μs | N/A | - | - | - |  |
| Transaction rollback | 43.940 μs | N/A | - | - | - |  |

Source files:
- ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.SqlAzure_DbSqlLikeMem_Benchmarks-report.html

## Oracle

| Feature | DbSqlLikeMem | Testcontainers | Diff | Percent | Result | Description |
|---|---:|---:|---:|---:|:---:|:---:|
| **AdvancedQuery** |  |  |  |  |  |  |
| CTE simple | 114.557 μs | 205,049.000 μs | 204.934,443 us | 99,94% | :white_check_mark: | Backlog benchmark for common table expressions. |
| Distinct projection | pending | pending | - | - | - | Complex comparison benchmark for DISTINCT projection and deduplication. |
| Group by HAVING | pending | pending | - | - | - | Complex comparison benchmark for grouped aggregates with HAVING. |
| Merge basic | N/A | N/A | - | - | - | Backlog benchmark for MERGE-based upsert flows. |
| Multi-join aggregate | pending | pending | - | - | - | Complex comparison benchmark for multi-join aggregate workloads. |
| Parse auto-dialect TOP/LIMIT/FETCH | pending | N/A | - | - | - | Parser benchmark for automatic pagination dialect adaptation. |
| Parse complex join | pending | N/A | - | - | - | Parser-focused benchmark for larger join trees and predicates. |
| Parse insert returning | pending | N/A | - | - | - | Parser benchmark for INSERT ... RETURNING flows. |
| Parse on conflict do update | pending | N/A | - | - | - | Parser benchmark for PostgreSQL/SQLite style UPSERT syntax handling. |
| Parse simple select | pending | N/A | - | - | - | Parser-focused benchmark to isolate simple SELECT parsing cost. |
| Partition pruning select | pending | N/A | - | - | - | Backlog benchmark for partition-pruned read paths. |
| Pivot count | N/A | N/A | - | - | - | Backlog benchmark for PIVOT/UNPIVOT style transformation. |
| Returning insert | pending | pending | - | - | - | INSERT ... RETURNING / OUTPUT benchmark. |
| Returning update | pending | pending | - | - | - | UPDATE ... RETURNING / OUTPUT benchmark. |
| Select correlated count | pending | pending | - | - | - | Complex comparison benchmark for correlated subquery aggregation. |
| Select EXISTS predicate | pending | pending | - | - | - | Complex comparison benchmark for EXISTS subqueries over users/orders datasets. |
| UNION ALL projection | pending | pending | - | - | - | Complex comparison benchmark for UNION ALL projections. |
| Window LAG | 113.896 μs | 83,160.648 μs | 83.046,752 us | 99,86% | :white_check_mark: | Backlog benchmark for LAG/analytic window processing. |
| Window ROW_NUMBER | 106.986 μs | 84,605.106 μs | 84.498,120 us | 99,87% | :white_check_mark: | Backlog benchmark for ROW_NUMBER window function. |
| **Batch** |  |  |  |  |  |  |
| Batch insert 10 | 163.584 μs | 87,546.650 μs | 87.383,066 us | 99,81% | :white_check_mark: | Multi-statement / runner-oriented batch insert scenario. |
| Batch insert 100 | 1,452.752 μs | 176,856.700 μs | 175.403,948 us | 99,18% | :white_check_mark: | Multi-statement / runner-oriented batch insert 100 scenario. |
| Batch mixed read/write | 94.774 μs | 69,422.944 μs | 69.328,170 us | 99,86% | :white_check_mark: | Mixed DML and query batch flow closer to real application scripts. |
| Batch non-query | 102.632 μs | 90,521.390 μs | 90.418,758 us | 99,89% | :white_check_mark: | Benchmark for pure non-query batch execution. |
| Batch reader multi-result | pending | pending | - | - | - | ExecuteReader and multi-result batch flow. |
| Batch scalar | 95.391 μs | 90,496.643 μs | 90.401,252 us | 99,89% | :white_check_mark: | Multi-statement scalar pipeline benchmark. |
| Batch transaction control | pending | pending | - | - | - | Batch flow with BEGIN/COMMIT/ROLLBACK or equivalent transaction control. |
| Insert batch 10 | 190.189 μs | 102,946.858 μs | 102.756,669 us | 99,82% | :white_check_mark: | New benchmark for smaller batch size to complement InsertBatch100. |
| Insert batch 100 | 1,557.544 μs | 511,380.400 μs | 509.822,856 us | 99,7% | :white_check_mark: |  |
| Insert batch 100 parallel | NA | 528,587.167 μs | - | - | - | Priority benchmark to measure concurrent batch insert throughput. |
| Parse multi-statement batch | pending | N/A | - | - | - | Parser benchmark for multi-statement scripts and batch splitting. |
| Row count in batch | pending | pending | - | - | - | Rowcount tracking across batch statements. |
| **Core** |  |  |  |  |  |  |
| Connection open | 3.642 μs | 5.958 μs | 2,316 us | 38,87% | :white_check_mark: |  |
| Delete by PK | 92.582 μs | 90,362.508 μs | 90.269,926 us | 99,9% | :white_check_mark: |  |
| Insert single row | 50.826 μs | 86,993.000 μs | 86.942,174 us | 99,94% | :white_check_mark: |  |
| Row count after insert | 23.318 μs | 80,117.633 μs | 80.094,315 us | 99,97% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-insert tracking. |
| Row count after select | 46.218 μs | 88,186.675 μs | 88.140,457 us | 99,95% | :white_check_mark: | FOUND_ROWS()/rowcount-style post-select tracking. |
| Row count after update | 42.671 μs | 83,657.850 μs | 83.615,179 us | 99,95% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-update tracking. |
| Select by PK | 50.564 μs | 104,105.838 μs | 104.055,274 us | 99,95% | :white_check_mark: |  |
| Select join | 111.744 μs | 222,062.167 μs | 221.950,423 us | 99,95% | :white_check_mark: |  |
| Sequence next value | 20.560 μs | 19,610.143 μs | 19.589,583 us | 99,9% | :white_check_mark: |  |
| Update by PK | 55.921 μs | 101,149.150 μs | 101.093,229 us | 99,94% | :white_check_mark: |  |
| Upsert | 200.514 μs | 101,412.710 μs | 101.212,196 us | 99,8% | :white_check_mark: |  |
| **Diagnostics** |  |  |  |  |  |  |
| Execution plan / LastExecutionPlan | pending | N/A | - | - | - | Mock-only backlog seed for the wiki matrix. |
| **Dialect** |  |  |  |  |  |  |
| Parse string aggregate within group | pending | N/A | - | - | - | Parser benchmark for ordered-set aggregate syntax. |
| String aggregate | 98.252 μs | 92,402.810 μs | 92.304,558 us | 99,89% | :white_check_mark: |  |
| String aggregate custom separator | 100.955 μs | 91,618.581 μs | 91.517,626 us | 99,89% | :white_check_mark: | Aggregate concatenation with custom separator benchmark. |
| String aggregate distinct | 96.994 μs | 116,450.278 μs | 116.353,284 us | 99,92% | :white_check_mark: | DISTINCT aggregate concatenation benchmark. |
| String aggregate large group | 811.305 μs | 381,244.000 μs | 380.432,695 us | 99,79% | :white_check_mark: | Large-group concatenation benchmark to stress aggregation engine. |
| String aggregate ordered | 99.894 μs | 88,429.083 μs | 88.329,189 us | 99,89% | :white_check_mark: | Ordered STRING_AGG / GROUP_CONCAT / LISTAGG benchmark. |
| **Json** |  |  |  |  |  |  |
| JSON insert cast | pending | pending | - | - | - | JSON insert/extract flow including type coercion and cast overhead. |
| JSON path read | 23.190 μs | 463.245 μs | 440,055 us | 94,99% | :white_check_mark: | Path-oriented JSON extraction with nested traversal. |
| JSON scalar read | 21.474 μs | 428.246 μs | 406,772 us | 94,99% | :white_check_mark: | JSON_VALUE / JSON_EXTRACT / operator-based scalar access. |
| Parse JSON extract | pending | N/A | - | - | - | Parser benchmark for JSON path extraction expressions. |
| **Setup** |  |  |  |  |  |  |
| Create schema | 18.306 μs | 38,933.000 μs | 38.914,694 us | 99,95% | :white_check_mark: |  |
| **Temporal** |  |  |  |  |  |  |
| Date scalar | 12.921 μs | 432.121 μs | 419,200 us | 97,01% | :white_check_mark: |  |
| Temporal current timestamp | 13.168 μs | 459.408 μs | 446,240 us | 97,13% | :white_check_mark: | CURRENT_TIMESTAMP / NOW / GETDATE / SYSTIMESTAMP benchmark. |
| Temporal DATEADD | 25.333 μs | 481.108 μs | 455,775 us | 94,73% | :white_check_mark: | DATEADD / DATE_ADD / TIMESTAMPADD cross-dialect benchmark. |
| Temporal NOW in ORDER BY | 101.804 μs | 79,030.200 μs | 78.928,396 us | 99,87% | :white_check_mark: | Sort/order benchmark involving current time expressions. |
| Temporal NOW in WHERE | 51.349 μs | 104,268.667 μs | 104.217,318 us | 99,95% | :white_check_mark: | Predicate evaluation with current time function. |
| **Transactions** |  |  |  |  |  |  |
| Nested savepoint flow | 104.977 μs | NA | - | - | - | Benchmark for nested savepoint orchestration in realistic transactional flows. |
| Release savepoint | 5.685 μs | NA | - | - | - | Benchmark for RELEASE SAVEPOINT handling. |
| Rollback to savepoint | 51.816 μs | 82,797.343 μs | 82.745,527 us | 99,94% | :white_check_mark: | Benchmark for rollback-to-savepoint and snapshot restoration. |
| Savepoint create | 4.126 μs | 902.978 μs | 898,852 us | 99,54% | :white_check_mark: | Benchmark for SAVEPOINT creation cost and transaction state tracking. |
| Transaction commit | 47.767 μs | 96,844.419 μs | 96.796,652 us | 99,95% | :white_check_mark: |  |
| Transaction rollback | 42.727 μs | 81,467.700 μs | 81.424,973 us | 99,95% | :white_check_mark: |  |

Source files:
- ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Oracle_DbSqlLikeMem_Benchmarks-report.html
- ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Oracle_Testcontainers_Benchmarks-report.html

## PostgreSQL / Npgsql

| Feature | DbSqlLikeMem | Testcontainers | Diff | Percent | Result | Description |
|---|---:|---:|---:|---:|:---:|:---:|
| **AdvancedQuery** |  |  |  |  |  |  |
| CTE simple | 106.943 μs | 2,413.8751 μs | 2.306,932 us | 95,57% | :white_check_mark: | Backlog benchmark for common table expressions. |
| Distinct projection | pending | pending | - | - | - | Complex comparison benchmark for DISTINCT projection and deduplication. |
| Group by HAVING | pending | pending | - | - | - | Complex comparison benchmark for grouped aggregates with HAVING. |
| Merge basic | pending | pending | - | - | - | Backlog benchmark for MERGE-based upsert flows. |
| Multi-join aggregate | pending | pending | - | - | - | Complex comparison benchmark for multi-join aggregate workloads. |
| Parse auto-dialect TOP/LIMIT/FETCH | pending | N/A | - | - | - | Parser benchmark for automatic pagination dialect adaptation. |
| Parse complex join | pending | N/A | - | - | - | Parser-focused benchmark for larger join trees and predicates. |
| Parse insert returning | pending | N/A | - | - | - | Parser benchmark for INSERT ... RETURNING flows. |
| Parse on conflict do update | pending | N/A | - | - | - | Parser benchmark for PostgreSQL/SQLite style UPSERT syntax handling. |
| Parse simple select | pending | N/A | - | - | - | Parser-focused benchmark to isolate simple SELECT parsing cost. |
| Partition pruning select | pending | N/A | - | - | - | Backlog benchmark for partition-pruned read paths. |
| Pivot count | N/A | N/A | - | - | - | Backlog benchmark for PIVOT/UNPIVOT style transformation. |
| Returning insert | pending | pending | - | - | - | INSERT ... RETURNING / OUTPUT benchmark. |
| Returning update | pending | pending | - | - | - | UPDATE ... RETURNING / OUTPUT benchmark. |
| Select correlated count | pending | pending | - | - | - | Complex comparison benchmark for correlated subquery aggregation. |
| Select EXISTS predicate | pending | pending | - | - | - | Complex comparison benchmark for EXISTS subqueries over users/orders datasets. |
| UNION ALL projection | pending | pending | - | - | - | Complex comparison benchmark for UNION ALL projections. |
| Window LAG | 93.844 μs | 3,699.5957 μs | 3.605,752 us | 97,46% | :white_check_mark: | Backlog benchmark for LAG/analytic window processing. |
| Window ROW_NUMBER | 90.507 μs | 3,168.2108 μs | 3.077,704 us | 97,14% | :white_check_mark: | Backlog benchmark for ROW_NUMBER window function. |
| **Batch** |  |  |  |  |  |  |
| Batch insert 10 | 206.577 μs | 6,999.1148 μs | 6.792,538 us | 97,05% | :white_check_mark: | Multi-statement / runner-oriented batch insert scenario. |
| Batch insert 100 | 1,418.826 μs | 45,972.2067 μs | 44.553,381 us | 96,91% | :white_check_mark: | Multi-statement / runner-oriented batch insert 100 scenario. |
| Batch mixed read/write | 90.210 μs | 3,585.8839 μs | 3.495,674 us | 97,48% | :white_check_mark: | Mixed DML and query batch flow closer to real application scripts. |
| Batch non-query | 99.092 μs | 4,456.4141 μs | 4.357,322 us | 97,78% | :white_check_mark: | Benchmark for pure non-query batch execution. |
| Batch reader multi-result | pending | pending | - | - | - | ExecuteReader and multi-result batch flow. |
| Batch scalar | 94.166 μs | 4,225.2763 μs | 4.131,110 us | 97,77% | :white_check_mark: | Multi-statement scalar pipeline benchmark. |
| Batch transaction control | pending | pending | - | - | - | Batch flow with BEGIN/COMMIT/ROLLBACK or equivalent transaction control. |
| Insert batch 10 | 198.474 μs | 7,076.1427 μs | 6.877,669 us | 97,2% | :white_check_mark: | New benchmark for smaller batch size to complement InsertBatch100. |
| Insert batch 100 | 1,546.963 μs | 42,219.6528 μs | 40.672,690 us | 96,34% | :white_check_mark: |  |
| Insert batch 100 parallel | NA | NA | - | - | - | Priority benchmark to measure concurrent batch insert throughput. |
| Parse multi-statement batch | pending | N/A | - | - | - | Parser benchmark for multi-statement scripts and batch splitting. |
| Row count in batch | pending | pending | - | - | - | Rowcount tracking across batch statements. |
| **Core** |  |  |  |  |  |  |
| Connection open | 3.616 μs | 0.1919 μs | -3,424 us | -1784,31% | :x: |  |
| Delete by PK | 91.716 μs | 4,728.9906 μs | 4.637,275 us | 98,06% | :white_check_mark: |  |
| Insert single row | 45.138 μs | 2,363.2522 μs | 2.318,114 us | 98,09% | :white_check_mark: |  |
| Row count after insert | 21.506 μs | 2,048.7254 μs | 2.027,219 us | 98,95% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-insert tracking. |
| Row count after select | 44.520 μs | 2,750.9163 μs | 2.706,396 us | 98,38% | :white_check_mark: | FOUND_ROWS()/rowcount-style post-select tracking. |
| Row count after update | 47.270 μs | 2,491.5862 μs | 2.444,316 us | 98,1% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-update tracking. |
| Select by PK | 56.533 μs | 2,271.1172 μs | 2.214,584 us | 97,51% | :white_check_mark: |  |
| Select join | 108.927 μs | 4,991.8570 μs | 4.882,930 us | 97,82% | :white_check_mark: |  |
| Sequence next value | 22.161 μs | 1,763.0993 μs | 1.740,938 us | 98,74% | :white_check_mark: |  |
| Update by PK | 52.560 μs | 3,230.3746 μs | 3.177,815 us | 98,37% | :white_check_mark: |  |
| Upsert | 51.719 μs | 3,138.6786 μs | 3.086,960 us | 98,35% | :white_check_mark: |  |
| **Diagnostics** |  |  |  |  |  |  |
| Execution plan / LastExecutionPlan | pending | N/A | - | - | - | Mock-only backlog seed for the wiki matrix. |
| **Dialect** |  |  |  |  |  |  |
| Parse string aggregate within group | pending | N/A | - | - | - | Parser benchmark for ordered-set aggregate syntax. |
| String aggregate | 101.994 μs | 4,048.3995 μs | 3.946,406 us | 97,48% | :white_check_mark: |  |
| String aggregate custom separator | NA | 3,123.2238 μs | - | - | - | Aggregate concatenation with custom separator benchmark. |
| String aggregate distinct | NA | 3,305.9517 μs | - | - | - | DISTINCT aggregate concatenation benchmark. |
| String aggregate large group | NA | 22,380.1000 μs | - | - | - | Large-group concatenation benchmark to stress aggregation engine. |
| String aggregate ordered | NA | 4,229.6448 μs | - | - | - | Ordered STRING_AGG / GROUP_CONCAT / LISTAGG benchmark. |
| **Json** |  |  |  |  |  |  |
| JSON insert cast | pending | pending | - | - | - | JSON insert/extract flow including type coercion and cast overhead. |
| JSON path read | 20.562 μs | 465.3222 μs | 444,760 us | 95,58% | :white_check_mark: | Path-oriented JSON extraction with nested traversal. |
| JSON scalar read | 24.255 μs | 439.8495 μs | 415,595 us | 94,49% | :white_check_mark: | JSON_VALUE / JSON_EXTRACT / operator-based scalar access. |
| Parse JSON extract | pending | N/A | - | - | - | Parser benchmark for JSON path extraction expressions. |
| **Setup** |  |  |  |  |  |  |
| Create schema | 17.425 μs | 2,755.5270 μs | 2.738,102 us | 99,37% | :white_check_mark: |  |
| **Temporal** |  |  |  |  |  |  |
| Date scalar | 13.133 μs | 474.2805 μs | 461,148 us | 97,23% | :white_check_mark: |  |
| Temporal current timestamp | 13.495 μs | 497.3158 μs | 483,821 us | 97,29% | :white_check_mark: | CURRENT_TIMESTAMP / NOW / GETDATE / SYSTIMESTAMP benchmark. |
| Temporal DATEADD | NA | 474.9215 μs | - | - | - | DATEADD / DATE_ADD / TIMESTAMPADD cross-dialect benchmark. |
| Temporal NOW in ORDER BY | 49.372 μs | 3,829.9242 μs | 3.780,552 us | 98,71% | :white_check_mark: | Sort/order benchmark involving current time expressions. |
| Temporal NOW in WHERE | 52.396 μs | 3,633.7068 μs | 3.581,311 us | 98,56% | :white_check_mark: | Predicate evaluation with current time function. |
| **Transactions** |  |  |  |  |  |  |
| Nested savepoint flow | 110.219 μs | 6,637.7099 μs | 6.527,491 us | 98,34% | :white_check_mark: | Benchmark for nested savepoint orchestration in realistic transactional flows. |
| Release savepoint | 4.494 μs | 1,101.4965 μs | 1.097,003 us | 99,59% | :white_check_mark: | Benchmark for RELEASE SAVEPOINT handling. |
| Rollback to savepoint | 49.126 μs | 4,164.1299 μs | 4.115,004 us | 98,82% | :white_check_mark: | Benchmark for rollback-to-savepoint and snapshot restoration. |
| Savepoint create | 4.056 μs | 866.5399 μs | 862,484 us | 99,53% | :white_check_mark: | Benchmark for SAVEPOINT creation cost and transaction state tracking. |
| Transaction commit | 50.875 μs | 3,111.6467 μs | 3.060,772 us | 98,37% | :white_check_mark: |  |
| Transaction rollback | 45.961 μs | 3,428.9048 μs | 3.382,944 us | 98,66% | :white_check_mark: |  |

Source files:
- ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Npgsql_DbSqlLikeMem_Benchmarks-report.html
- ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Npgsql_Testcontainers_Benchmarks-report.html

## SQLite

| Feature | DbSqlLikeMem | Native | Diff | Percent | Result | Description |
|---|---:|---:|---:|---:|:---:|:---:|
| **AdvancedQuery** |  |  |  |  |  |  |
| CTE simple | 46.146 μs | 39.259 μs | -6,887 us | -17,54% | :x: | Backlog benchmark for common table expressions. |
| Distinct projection | pending | pending | - | - | - | Complex comparison benchmark for DISTINCT projection and deduplication. |
| Group by HAVING | pending | pending | - | - | - | Complex comparison benchmark for grouped aggregates with HAVING. |
| Merge basic | N/A | N/A | - | - | - | Backlog benchmark for MERGE-based upsert flows. |
| Multi-join aggregate | pending | pending | - | - | - | Complex comparison benchmark for multi-join aggregate workloads. |
| Parse auto-dialect TOP/LIMIT/FETCH | pending | N/A | - | - | - | Parser benchmark for automatic pagination dialect adaptation. |
| Parse complex join | pending | N/A | - | - | - | Parser-focused benchmark for larger join trees and predicates. |
| Parse insert returning | pending | N/A | - | - | - | Parser benchmark for INSERT ... RETURNING flows. |
| Parse on conflict do update | pending | N/A | - | - | - | Parser benchmark for PostgreSQL/SQLite style UPSERT syntax handling. |
| Parse simple select | pending | N/A | - | - | - | Parser-focused benchmark to isolate simple SELECT parsing cost. |
| Partition pruning select | pending | N/A | - | - | - | Backlog benchmark for partition-pruned read paths. |
| Pivot count | N/A | N/A | - | - | - | Backlog benchmark for PIVOT/UNPIVOT style transformation. |
| Returning insert | pending | pending | - | - | - | INSERT ... RETURNING / OUTPUT benchmark. |
| Returning update | pending | pending | - | - | - | UPDATE ... RETURNING / OUTPUT benchmark. |
| Select correlated count | pending | pending | - | - | - | Complex comparison benchmark for correlated subquery aggregation. |
| Select EXISTS predicate | pending | pending | - | - | - | Complex comparison benchmark for EXISTS subqueries over users/orders datasets. |
| UNION ALL projection | pending | pending | - | - | - | Complex comparison benchmark for UNION ALL projections. |
| Window LAG | 108.898 μs | 49.551 μs | -59,347 us | -119,77% | :x: | Backlog benchmark for LAG/analytic window processing. |
| Window ROW_NUMBER | 93.480 μs | 50.768 μs | -42,712 us | -84,13% | :x: | Backlog benchmark for ROW_NUMBER window function. |
| **Batch** |  |  |  |  |  |  |
| Batch insert 10 | 201.830 μs | 59.515 μs | -142,315 us | -239,12% | :x: | Multi-statement / runner-oriented batch insert scenario. |
| Batch insert 100 | 1,163.535 μs | 178.877 μs | -984,658 us | -550,47% | :x: | Multi-statement / runner-oriented batch insert 100 scenario. |
| Batch mixed read/write | 96.815 μs | 42.628 μs | -54,187 us | -127,12% | :x: | Mixed DML and query batch flow closer to real application scripts. |
| Batch non-query | 105.558 μs | 46.321 μs | -59,237 us | -127,88% | :x: | Benchmark for pure non-query batch execution. |
| Batch reader multi-result | pending | pending | - | - | - | ExecuteReader and multi-result batch flow. |
| Batch scalar | 92.845 μs | 44.733 μs | -48,112 us | -107,55% | :x: | Multi-statement scalar pipeline benchmark. |
| Batch transaction control | pending | pending | - | - | - | Batch flow with BEGIN/COMMIT/ROLLBACK or equivalent transaction control. |
| Insert batch 10 | 195.041 μs | 62.029 μs | -133,012 us | -214,44% | :x: | New benchmark for smaller batch size to complement InsertBatch100. |
| Insert batch 100 | 1,101.053 μs | 227.767 μs | -873,286 us | -383,41% | :x: |  |
| Insert batch 100 parallel | NA | NA | - | - | - | Priority benchmark to measure concurrent batch insert throughput. |
| Parse multi-statement batch | pending | N/A | - | - | - | Parser benchmark for multi-statement scripts and batch splitting. |
| Row count in batch | pending | pending | - | - | - | Rowcount tracking across batch statements. |
| **Core** |  |  |  |  |  |  |
| Connection open | 3.119 μs | 9.217 μs | 6,098 us | 66,16% | :white_check_mark: |  |
| Delete by PK | 98.982 μs | 40.804 μs | -58,178 us | -142,58% | :x: |  |
| Insert single row | 49.107 μs | 38.914 μs | -10,193 us | -26,19% | :x: |  |
| Row count after insert | 21.011 μs | 35.288 μs | 14,277 us | 40,46% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-insert tracking. |
| Row count after select | 45.952 μs | 37.591 μs | -8,361 us | -22,24% | :x: | FOUND_ROWS()/rowcount-style post-select tracking. |
| Row count after update | 56.835 μs | 39.085 μs | -17,750 us | -45,41% | :x: | ROWCOUNT/ROW_COUNT/CHANGES style post-update tracking. |
| Select by PK | 51.714 μs | 39.903 μs | -11,811 us | -29,6% | :x: |  |
| Select join | 108.201 μs | 63.485 μs | -44,716 us | -70,44% | :x: |  |
| Sequence next value | N/A | N/A | - | - | - |  |
| Update by PK | 48.274 μs | 39.706 μs | -8,568 us | -21,58% | :x: |  |
| Upsert | 119.918 μs | 39.333 μs | -80,585 us | -204,88% | :x: |  |
| **Diagnostics** |  |  |  |  |  |  |
| Execution plan / LastExecutionPlan | pending | N/A | - | - | - | Mock-only backlog seed for the wiki matrix. |
| **Dialect** |  |  |  |  |  |  |
| Parse string aggregate within group | pending | N/A | - | - | - | Parser benchmark for ordered-set aggregate syntax. |
| String aggregate | 100.278 μs | 43.468 μs | -56,810 us | -130,69% | :x: |  |
| String aggregate custom separator | 107.649 μs | 42.813 μs | -64,836 us | -151,44% | :x: | Aggregate concatenation with custom separator benchmark. |
| String aggregate distinct | 93.998 μs | 45.107 μs | -48,891 us | -108,39% | :x: | DISTINCT aggregate concatenation benchmark. |
| String aggregate large group | 618.420 μs | 143.492 μs | -474,928 us | -330,98% | :x: | Large-group concatenation benchmark to stress aggregation engine. |
| String aggregate ordered | 96.051 μs | 47.272 μs | -48,779 us | -103,19% | :x: | Ordered STRING_AGG / GROUP_CONCAT / LISTAGG benchmark. |
| **Json** |  |  |  |  |  |  |
| JSON insert cast | pending | pending | - | - | - | JSON insert/extract flow including type coercion and cast overhead. |
| JSON path read | 22.636 μs | 10.066 μs | -12,570 us | -124,88% | :x: | Path-oriented JSON extraction with nested traversal. |
| JSON scalar read | 22.816 μs | 10.695 μs | -12,121 us | -113,33% | :x: | JSON_VALUE / JSON_EXTRACT / operator-based scalar access. |
| Parse JSON extract | pending | N/A | - | - | - | Parser benchmark for JSON path extraction expressions. |
| **Setup** |  |  |  |  |  |  |
| Create schema | 13.252 μs | 51.145 μs | 37,893 us | 74,09% | :white_check_mark: |  |
| **Temporal** |  |  |  |  |  |  |
| Date scalar | 12.689 μs | 10.628 μs | -2,061 us | -19,39% | :x: |  |
| Temporal current timestamp | 11.780 μs | 9.391 μs | -2,389 us | -25,44% | :x: | CURRENT_TIMESTAMP / NOW / GETDATE / SYSTIMESTAMP benchmark. |
| Temporal DATEADD | 21.087 μs | 10.417 μs | -10,670 us | -102,43% | :x: | DATEADD / DATE_ADD / TIMESTAMPADD cross-dialect benchmark. |
| Temporal NOW in ORDER BY | 56.598 μs | 44.172 μs | -12,426 us | -28,13% | :x: | Sort/order benchmark involving current time expressions. |
| Temporal NOW in WHERE | 55.019 μs | 38.077 μs | -16,942 us | -44,49% | :x: | Predicate evaluation with current time function. |
| **Transactions** |  |  |  |  |  |  |
| Nested savepoint flow | 99.580 μs | 49.363 μs | -50,217 us | -101,73% | :x: | Benchmark for nested savepoint orchestration in realistic transactional flows. |
| Release savepoint | 4.746 μs | 13.203 μs | 8,457 us | 64,05% | :white_check_mark: | Benchmark for RELEASE SAVEPOINT handling. |
| Rollback to savepoint | 53.354 μs | 43.831 μs | -9,523 us | -21,73% | :x: | Benchmark for rollback-to-savepoint and snapshot restoration. |
| Savepoint create | 3.935 μs | 12.481 μs | 8,546 us | 68,47% | :white_check_mark: | Benchmark for SAVEPOINT creation cost and transaction state tracking. |
| Transaction commit | 44.591 μs | 38.811 μs | -5,780 us | -14,89% | :x: |  |
| Transaction rollback | 41.261 μs | 42.767 μs | 1,506 us | 3,52% | :white_check_mark: |  |

Source files:
- ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Sqlite_DbSqlLikeMem_Benchmarks-report.html
- ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Sqlite_Native_Benchmarks-report.html

## DB2

| Feature | DbSqlLikeMem | Testcontainers | Diff | Percent | Result | Description |
|---|---:|---:|---:|---:|:---:|:---:|
| **AdvancedQuery** |  |  |  |  |  |  |
| CTE simple | 118.292 μs | 2,163,278.0 μs | 2.163.159,708 us | 99,99% | :white_check_mark: | Backlog benchmark for common table expressions. |
| Distinct projection | pending | pending | - | - | - | Complex comparison benchmark for DISTINCT projection and deduplication. |
| Group by HAVING | pending | pending | - | - | - | Complex comparison benchmark for grouped aggregates with HAVING. |
| Merge basic | pending | pending | - | - | - | Backlog benchmark for MERGE-based upsert flows. |
| Multi-join aggregate | pending | pending | - | - | - | Complex comparison benchmark for multi-join aggregate workloads. |
| Parse auto-dialect TOP/LIMIT/FETCH | pending | N/A | - | - | - | Parser benchmark for automatic pagination dialect adaptation. |
| Parse complex join | pending | N/A | - | - | - | Parser-focused benchmark for larger join trees and predicates. |
| Parse insert returning | pending | N/A | - | - | - | Parser benchmark for INSERT ... RETURNING flows. |
| Parse on conflict do update | pending | N/A | - | - | - | Parser benchmark for PostgreSQL/SQLite style UPSERT syntax handling. |
| Parse simple select | pending | N/A | - | - | - | Parser-focused benchmark to isolate simple SELECT parsing cost. |
| Partition pruning select | pending | N/A | - | - | - | Backlog benchmark for partition-pruned read paths. |
| Pivot count | N/A | N/A | - | - | - | Backlog benchmark for PIVOT/UNPIVOT style transformation. |
| Returning insert | pending | pending | - | - | - | INSERT ... RETURNING / OUTPUT benchmark. |
| Returning update | pending | pending | - | - | - | UPDATE ... RETURNING / OUTPUT benchmark. |
| Select correlated count | pending | pending | - | - | - | Complex comparison benchmark for correlated subquery aggregation. |
| Select EXISTS predicate | pending | pending | - | - | - | Complex comparison benchmark for EXISTS subqueries over users/orders datasets. |
| UNION ALL projection | pending | pending | - | - | - | Complex comparison benchmark for UNION ALL projections. |
| Window LAG | 121.455 μs | 2,164,064.0 μs | 2.163.942,545 us | 99,99% | :white_check_mark: | Backlog benchmark for LAG/analytic window processing. |
| Window ROW_NUMBER | 114.632 μs | 1,547,324.5 μs | 1.547.209,868 us | 99,99% | :white_check_mark: | Backlog benchmark for ROW_NUMBER window function. |
| **Batch** |  |  |  |  |  |  |
| Batch insert 10 | 180.264 μs | 2,150,443.1 μs | 2.150.262,836 us | 99,99% | :white_check_mark: | Multi-statement / runner-oriented batch insert scenario. |
| Batch insert 100 | 1,735.279 μs | 2,171,673.7 μs | 2.169.938,421 us | 99,92% | :white_check_mark: | Multi-statement / runner-oriented batch insert 100 scenario. |
| Batch mixed read/write | 112.159 μs | 1,546,611.1 μs | 1.546.498,941 us | 99,99% | :white_check_mark: | Mixed DML and query batch flow closer to real application scripts. |
| Batch non-query | 205.554 μs | 1,853,652.7 μs | 1.853.447,146 us | 99,99% | :white_check_mark: | Benchmark for pure non-query batch execution. |
| Batch reader multi-result | pending | pending | - | - | - | ExecuteReader and multi-result batch flow. |
| Batch scalar | 101.593 μs | 1,264,546.7 μs | 1.264.445,107 us | 99,99% | :white_check_mark: | Multi-statement scalar pipeline benchmark. |
| Batch transaction control | pending | pending | - | - | - | Batch flow with BEGIN/COMMIT/ROLLBACK or equivalent transaction control. |
| Insert batch 10 | 190.875 μs | 1,559,217.1 μs | 1.559.026,225 us | 99,99% | :white_check_mark: | New benchmark for smaller batch size to complement InsertBatch100. |
| Insert batch 100 | 1,764.562 μs | 2,150,874.8 μs | 2.149.110,238 us | 99,92% | :white_check_mark: |  |
| Insert batch 100 parallel | NA | 2,170,084.1 μs | - | - | - | Priority benchmark to measure concurrent batch insert throughput. |
| Parse multi-statement batch | pending | N/A | - | - | - | Parser benchmark for multi-statement scripts and batch splitting. |
| Row count in batch | pending | pending | - | - | - | Rowcount tracking across batch statements. |
| **Core** |  |  |  |  |  |  |
| Connection open | 3.972 μs | 1,155,840.8 μs | 1.155.836,828 us | 100% | :white_check_mark: |  |
| Delete by PK | 98.527 μs | 1,176,483.9 μs | 1.176.385,373 us | 99,99% | :white_check_mark: |  |
| Insert single row | 51.530 μs | 1,874,142.9 μs | 1.874.091,370 us | 100% | :white_check_mark: |  |
| Row count after insert | 33.128 μs | 1,531,967.1 μs | 1.531.933,972 us | 100% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-insert tracking. |
| Row count after select | 49.912 μs | 1,247,845.5 μs | 1.247.795,588 us | 100% | :white_check_mark: | FOUND_ROWS()/rowcount-style post-select tracking. |
| Row count after update | 48.723 μs | 2,174,873.5 μs | 2.174.824,777 us | 100% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-update tracking. |
| Select by PK | 56.104 μs | 1,541,369.7 μs | 1.541.313,596 us | 100% | :white_check_mark: |  |
| Select join | 125.197 μs | 2,165,886.0 μs | 2.165.760,803 us | 99,99% | :white_check_mark: |  |
| Sequence next value | 7.130 μs | 1,149,881.2 μs | 1.149.874,070 us | 100% | :white_check_mark: |  |
| Update by PK | 56.780 μs | 1,546,838.4 μs | 1.546.781,620 us | 100% | :white_check_mark: |  |
| Upsert | NA | 1,254,077.3 μs | - | - | - |  |
| **Diagnostics** |  |  |  |  |  |  |
| Execution plan / LastExecutionPlan | pending | N/A | - | - | - | Mock-only backlog seed for the wiki matrix. |
| **Dialect** |  |  |  |  |  |  |
| Parse string aggregate within group | pending | N/A | - | - | - | Parser benchmark for ordered-set aggregate syntax. |
| String aggregate | 101.540 μs | 1,537,295.9 μs | 1.537.194,360 us | 99,99% | :white_check_mark: |  |
| String aggregate custom separator | 93.419 μs | 1,224,387.6 μs | 1.224.294,181 us | 99,99% | :white_check_mark: | Aggregate concatenation with custom separator benchmark. |
| String aggregate distinct | 94.092 μs | 1,225,249.7 μs | 1.225.155,608 us | 99,99% | :white_check_mark: | DISTINCT aggregate concatenation benchmark. |
| String aggregate large group | 753.894 μs | 2,158,617.2 μs | 2.157.863,306 us | 99,97% | :white_check_mark: | Large-group concatenation benchmark to stress aggregation engine. |
| String aggregate ordered | 97.242 μs | 1,882,825.4 μs | 1.882.728,158 us | 99,99% | :white_check_mark: | Ordered STRING_AGG / GROUP_CONCAT / LISTAGG benchmark. |
| **Json** |  |  |  |  |  |  |
| JSON insert cast | pending | pending | - | - | - | JSON insert/extract flow including type coercion and cast overhead. |
| JSON path read | NA | 1,144,700.5 μs | - | - | - | Path-oriented JSON extraction with nested traversal. |
| JSON scalar read | NA | 1,156,935.6 μs | - | - | - | JSON_VALUE / JSON_EXTRACT / operator-based scalar access. |
| Parse JSON extract | pending | N/A | - | - | - | Parser benchmark for JSON path extraction expressions. |
| **Setup** |  |  |  |  |  |  |
| Create schema | 22.489 μs | 2,145,749.7 μs | 2.145.727,211 us | 100% | :white_check_mark: |  |
| **Temporal** |  |  |  |  |  |  |
| Date scalar | NA | 1,162,724.6 μs | - | - | - |  |
| Temporal current timestamp | NA | 1,162,239.7 μs | - | - | - | CURRENT_TIMESTAMP / NOW / GETDATE / SYSTIMESTAMP benchmark. |
| Temporal DATEADD | NA | 1,144,218.7 μs | - | - | - | DATEADD / DATE_ADD / TIMESTAMPADD cross-dialect benchmark. |
| Temporal NOW in ORDER BY | NA | 1,609,604.2 μs | - | - | - | Sort/order benchmark involving current time expressions. |
| Temporal NOW in WHERE | NA | 1,218,156.6 μs | - | - | - | Predicate evaluation with current time function. |
| **Transactions** |  |  |  |  |  |  |
| Nested savepoint flow | 100.304 μs | NA | - | - | - | Benchmark for nested savepoint orchestration in realistic transactional flows. |
| Release savepoint | 4.785 μs | NA | - | - | - | Benchmark for RELEASE SAVEPOINT handling. |
| Rollback to savepoint | 89.866 μs | NA | - | - | - | Benchmark for rollback-to-savepoint and snapshot restoration. |
| Savepoint create | 4.648 μs | NA | - | - | - | Benchmark for SAVEPOINT creation cost and transaction state tracking. |
| Transaction commit | 50.515 μs | 1,537,988.7 μs | 1.537.938,185 us | 100% | :white_check_mark: |  |
| Transaction rollback | 44.780 μs | 1,547,038.8 μs | 1.546.994,020 us | 100% | :white_check_mark: |  |

Source files:
- ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Db2_DbSqlLikeMem_Benchmarks-report.html
- ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Db2_Testcontainers_Benchmarks-report.html

