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
| Parse auto-dialect TOP/LIMIT/FETCH | 0.2147 μs | N/A | - | - | - | Parser benchmark for automatic pagination dialect adaptation. |
| Parse complex join | 0.4254 μs | N/A | - | - | - | Parser-focused benchmark for larger join trees and predicates. |
| Parse insert returning | 0.2411 μs | N/A | - | - | - | Parser benchmark for INSERT ... RETURNING flows. |
| Parse on conflict do update | 0.3352 μs | N/A | - | - | - | Parser benchmark for PostgreSQL/SQLite style UPSERT syntax handling. |
| Parse simple select | 0.1180 μs | N/A | - | - | - | Parser-focused benchmark to isolate simple SELECT parsing cost. |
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
| Batch insert 10 | 103.0735 μs | 383,479.8000 μs | 383.376,727 μs | 99,97% | :white_check_mark: | Multi-statement / runner-oriented batch insert scenario. |
| Batch insert 100 | 772.4130 μs | 363,325.1667 μs | 362.552,754 μs | 99,79% | :white_check_mark: | Multi-statement / runner-oriented batch insert 100 scenario. |
| Batch mixed read/write | 79.8105 μs | 454,421.5667 μs | 454.341,756 μs | 99,98% | :white_check_mark: | Mixed DML and query batch flow closer to real application scripts. |
| Batch non-query | 99.5632 μs | 394,907.3111 μs | 394.807,748 μs | 99,97% | :white_check_mark: | Benchmark for pure non-query batch execution. |
| Batch reader multi-result | 66.0395 μs | 469,919.8167 μs | 469.853,777 μs | 99,99% | :white_check_mark: | ExecuteReader and multi-result batch flow. |
| Batch scalar | 66.6555 μs | 457,954.3667 μs | 457.887,711 μs | 99,99% | :white_check_mark: | Multi-statement scalar pipeline benchmark. |
| Batch transaction control | 30.4665 μs | 406,829.3667 μs | 406.798,900 μs | 99,99% | :white_check_mark: | Batch flow with BEGIN/COMMIT/ROLLBACK or equivalent transaction control. |
| Insert batch 10 | 141.4057 μs | 827,804.0000 μs | 827.662,594 μs | 99,98% | :white_check_mark: | New benchmark for smaller batch size to complement InsertBatch100. |
| Insert batch 100 | 1,263.5618 μs | 3,999,124.0667 μs | 3.997.860,505 μs | 99,97% | :white_check_mark: | Measures the insertion of one hundred rows in a sequential batch workload. |
| Insert batch 100 parallel | 2,295.7939 μs | 464,493.6333 μs | 462.197,839 μs | 99,51% | :white_check_mark: | Priority benchmark to measure concurrent batch insert throughput. |
| Parse multi-statement batch | 0.4348 μs | N/A | - | - | - | Parser benchmark for multi-statement scripts and batch splitting. |
| Row count in batch | 50.6831 μs | 422,968.4667 μs | 422.917,784 μs | 99,99% | :white_check_mark: | Rowcount tracking across batch statements. |
| **Core** |  |  |  |  |  |  |
| Connection open | 2.1857 μs | 9,996.4482 μs | 9.994,263 μs | 99,98% | :white_check_mark: | Measures the overhead to create and open a fresh provider connection. |
| Delete by PK | 112.1365 μs | 365,208.2000 μs | 365.096,064 μs | 99,97% | :white_check_mark: | Measures deleting one row identified by primary key. |
| Insert single row | 39.5119 μs | 312,780.4222 μs | 312.740,910 μs | 99,99% | :white_check_mark: | Measures a single-row insert path end-to-end. |
| Row count after insert | 17.9113 μs | 402,117.7833 μs | 402.099,872 μs | 100% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-insert tracking. |
| Row count after select | 41.6571 μs | 375,664.7000 μs | 375.623,043 μs | 99,99% | :white_check_mark: | FOUND_ROWS()/rowcount-style post-select tracking. |
| Row count after update | 44.2020 μs | 392,328.0000 μs | 392.283,798 μs | 99,99% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-update tracking. |
| Select by PK | 35.0869 μs | 286,626.6667 μs | 286.591,580 μs | 99,99% | :white_check_mark: | Measures point lookup by primary key. |
| Select join | 91.2027 μs | 812,098.4333 μs | 812.007,231 μs | 99,99% | :white_check_mark: | Measures a representative joined read query across benchmark tables. |
| Sequence next value | N/A | N/A | - | - | - | Measures obtaining the next value from a database sequence or equivalent. |
| Update by PK | 61.5944 μs | 436,624.1667 μs | 436.562,572 μs | 99,99% | :white_check_mark: | Measures updating one row identified by primary key. |
| Upsert | 72.9521 μs | 404,670.7833 μs | 404.597,831 μs | 99,98% | :white_check_mark: | Measures the provider-specific upsert path. |
| **Dialect** |  |  |  |  |  |  |
| Parse string aggregate within group | 0.2939 μs | N/A | - | - | - | Parser benchmark for ordered-set aggregate syntax. |
| String aggregate | 108.6242 μs | 399,042.0333 μs | 398.933,409 μs | 99,97% | :white_check_mark: | Measures provider string aggregation with default ordering/shape. |
| String aggregate custom separator | 74.5855 μs | 458,927.3000 μs | 458.852,715 μs | 99,98% | :white_check_mark: | Aggregate concatenation with custom separator benchmark. |
| String aggregate distinct | 134.9725 μs | 503,791.0167 μs | 503.656,044 μs | 99,97% | :white_check_mark: | DISTINCT aggregate concatenation benchmark. |
| String aggregate large group | 1,140.0172 μs | 1,827,927.6333 μs | 1.826.787,616 μs | 99,94% | :white_check_mark: | Large-group concatenation benchmark to stress aggregation engine. |
| String aggregate ordered | 100.2394 μs | 319,176.7333 μs | 319.076,494 μs | 99,97% | :white_check_mark: | Ordered STRING_AGG / GROUP_CONCAT / LISTAGG benchmark. |
| **Json** |  |  |  |  |  |  |
| JSON insert cast | 52.3639 μs | 19,241.6281 μs | 19.189,264 μs | 99,73% | :white_check_mark: | JSON insert/extract flow including type coercion and cast overhead. |
| JSON path read | 60.2514 μs | 21,081.5823 μs | 21.021,331 μs | 99,71% | :white_check_mark: | Path-oriented JSON extraction with nested traversal. |
| JSON scalar read | 47.1621 μs | 15,415.7536 μs | 15.368,592 μs | 99,69% | :white_check_mark: | JSON_VALUE / JSON_EXTRACT / operator-based scalar access. |
| Parse JSON extract | 0.2389 μs | N/A | - | - | - | Parser benchmark for JSON path extraction expressions. |
| **Setup** |  |  |  |  |  |  |
| Create schema | 13.6469 μs | 687,786.1333 μs | 687.772,486 μs | 100% | :white_check_mark: | Measures the cost to create the base benchmark schema and required objects. |
| **Temporal** |  |  |  |  |  |  |
| Date scalar | 22.6176 μs | 21,621.2536 μs | 21.598,636 μs | 99,9% | :white_check_mark: | Measures a representative scalar date/time expression. |
| Temporal current timestamp | 28.5320 μs | 13,848.7208 μs | 13.820,189 μs | 99,79% | :white_check_mark: | CURRENT_TIMESTAMP / NOW / GETDATE / SYSTIMESTAMP benchmark. |
| Temporal DATEADD | 35.3451 μs | 16,826.9578 μs | 16.791,613 μs | 99,79% | :white_check_mark: | DATEADD / DATE_ADD / TIMESTAMPADD cross-dialect benchmark. |
| Temporal NOW in ORDER BY | 109.1613 μs | 496,342.3500 μs | 496.233,189 μs | 99,98% | :white_check_mark: | Sort/order benchmark involving current time expressions. |
| Temporal NOW in WHERE | 174.5870 μs | 320,856.0500 μs | 320.681,463 μs | 99,95% | :white_check_mark: | Predicate evaluation with current time function. |
| **Transactions** |  |  |  |  |  |  |
| Nested savepoint flow | 166.1029 μs | 493,384.7833 μs | 493.218,680 μs | 99,97% | :white_check_mark: | Benchmark for nested savepoint orchestration in realistic transactional flows. |
| Release savepoint | 7.6828 μs | 20,356.6172 μs | 20.348,934 μs | 99,96% | :white_check_mark: | Benchmark for RELEASE SAVEPOINT handling. |
| Rollback to savepoint | 83.5192 μs | 441,053.4500 μs | 440.969,931 μs | 99,98% | :white_check_mark: | Benchmark for rollback-to-savepoint and snapshot restoration. |
| Savepoint create | 7.4456 μs | 12,415.2156 μs | 12.407,770 μs | 99,94% | :white_check_mark: | Benchmark for SAVEPOINT creation cost and transaction state tracking. |
| Transaction commit | 89.4051 μs | 248,183.9667 μs | 248.094,562 μs | 99,96% | :white_check_mark: | Measures transaction commit overhead for a small write workload. |
| Transaction rollback | 73.7167 μs | 397,387.4333 μs | 397.313,717 μs | 99,98% | :white_check_mark: | Measures transaction rollback overhead for a small write workload. |

Source files:
- ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.MySql_DbSqlLikeMem_Benchmarks-report.html
- ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.MySql_Testcontainers_Benchmarks-report.html

## SQL Server

| Feature | DbSqlLikeMem | Testcontainers | Diff | Percent | Result | Description |
|---|---:|---:|---:|---:|:---:|:---:|
| **AdvancedQuery** |  |  |  |  |  |  |
| Cross apply projection | pending | pending | - | - | - | Complex query benchmark using CROSS APPLY or LATERAL semantics. |
| CTE simple | 230.3511 μs | 154,786.7222 μs | 154.556,371 μs | 99,85% | :white_check_mark: | Backlog benchmark for common table expressions. |
| Distinct projection | pending | pending | - | - | - | Complex comparison benchmark for DISTINCT projection and deduplication. |
| Group by HAVING | pending | pending | - | - | - | Complex comparison benchmark for grouped aggregates with HAVING. |
| Merge basic | 276.4468 μs | 85,247.9889 μs | 84.971,542 μs | 99,68% | :white_check_mark: | Backlog benchmark for MERGE-based upsert flows. |
| Multi-join aggregate | pending | pending | - | - | - | Complex comparison benchmark for multi-join aggregate workloads. |
| Outer apply projection | pending | pending | - | - | - | Complex query benchmark using OUTER APPLY or LEFT LATERAL semantics. |
| Parse auto-dialect TOP/LIMIT/FETCH | 0.3923 μs | N/A | - | - | - | Parser benchmark for automatic pagination dialect adaptation. |
| Parse complex join | 1.1100 μs | N/A | - | - | - | Parser-focused benchmark for larger join trees and predicates. |
| Parse insert returning | 0.5326 μs | N/A | - | - | - | Parser benchmark for INSERT ... RETURNING flows. |
| Parse on conflict do update | 0.7397 μs | N/A | - | - | - | Parser benchmark for PostgreSQL/SQLite style UPSERT syntax handling. |
| Parse simple select | 0.2414 μs | N/A | - | - | - | Parser-focused benchmark to isolate simple SELECT parsing cost. |
| Partition pruning select | 641.2739 μs | N/A | - | - | - | Backlog benchmark for partition-pruned read paths. |
| Pivot count | 202.0469 μs | 65,733.6259 μs | 65.531,579 μs | 99,69% | :white_check_mark: | Backlog benchmark for PIVOT/UNPIVOT style transformation. |
| Returning insert | 150.6115 μs | 54,287.5467 μs | 54.136,935 μs | 99,72% | :white_check_mark: | INSERT ... RETURNING / OUTPUT benchmark. |
| Returning update | 163.7319 μs | 74,982.2722 μs | 74.818,540 μs | 99,78% | :white_check_mark: | UPDATE ... RETURNING / OUTPUT benchmark. |
| Select correlated count | pending | pending | - | - | - | Complex comparison benchmark for correlated subquery aggregation. |
| Select EXISTS predicate | pending | pending | - | - | - | Complex comparison benchmark for EXISTS subqueries over users/orders datasets. |
| Select IN subquery | pending | pending | - | - | - | Complex query benchmark using an IN sub-select predicate. |
| Select scalar subquery | pending | pending | - | - | - | Complex query benchmark using a scalar sub-select. |
| UNION ALL projection | pending | pending | - | - | - | Complex comparison benchmark for UNION ALL projections. |
| Window LAG | 371.8376 μs | 70,501.7458 μs | 70.129,908 μs | 99,47% | :white_check_mark: | Backlog benchmark for LAG/analytic window processing. |
| Window ROW_NUMBER | 176.0385 μs | 63,749.7708 μs | 63.573,732 μs | 99,72% | :white_check_mark: | Backlog benchmark for ROW_NUMBER window function. |
| **Batch** |  |  |  |  |  |  |
| Batch insert 10 | 241.6063 μs | 58,855.8667 μs | 58.614,260 μs | 99,59% | :white_check_mark: | Multi-statement / runner-oriented batch insert scenario. |
| Batch insert 100 | 1,447.7212 μs | 63,466.9111 μs | 62.019,190 μs | 97,72% | :white_check_mark: | Multi-statement / runner-oriented batch insert 100 scenario. |
| Batch mixed read/write | 224.2026 μs | 80,118.7389 μs | 79.894,536 μs | 99,72% | :white_check_mark: | Mixed DML and query batch flow closer to real application scripts. |
| Batch non-query | 291.2419 μs | 78,888.3952 μs | 78.597,153 μs | 99,63% | :white_check_mark: | Benchmark for pure non-query batch execution. |
| Batch reader multi-result | 354.1071 μs | 88,288.5111 μs | 87.934,404 μs | 99,6% | :white_check_mark: | ExecuteReader and multi-result batch flow. |
| Batch scalar | 241.1673 μs | 75,842.8083 μs | 75.601,641 μs | 99,68% | :white_check_mark: | Multi-statement scalar pipeline benchmark. |
| Batch transaction control | 52.1964 μs | 54,376.6000 μs | 54.324,404 μs | 99,9% | :white_check_mark: | Batch flow with BEGIN/COMMIT/ROLLBACK or equivalent transaction control. |
| Insert batch 10 | 325.6324 μs | 141,498.0750 μs | 141.172,443 μs | 99,77% | :white_check_mark: | New benchmark for smaller batch size to complement InsertBatch100. |
| Insert batch 100 | 2,916.6911 μs | 1,099,243.8667 μs | 1.096.327,176 μs | 99,73% | :white_check_mark: | Measures the insertion of one hundred rows in a sequential batch workload. |
| Insert batch 100 parallel | 4,122.2855 μs | 848,235.3667 μs | 844.113,081 μs | 99,51% | :white_check_mark: | Priority benchmark to measure concurrent batch insert throughput. |
| Parse multi-statement batch | 0.9842 μs | N/A | - | - | - | Parser benchmark for multi-statement scripts and batch splitting. |
| Row count in batch | 168.2291 μs | 68,396.4000 μs | 68.228,171 μs | 99,75% | :white_check_mark: | Rowcount tracking across batch statements. |
| **Core** |  |  |  |  |  |  |
| Connection open | 5.2530 μs | 24,222.9635 μs | 24.217,711 μs | 99,98% | :white_check_mark: | Measures the overhead to create and open a fresh provider connection. |
| Delete by PK | 210.1461 μs | 104,595.0500 μs | 104.384,904 μs | 99,8% | :white_check_mark: | Measures deleting one row identified by primary key. |
| Insert single row | 142.1314 μs | 59,068.6148 μs | 58.926,483 μs | 99,76% | :white_check_mark: | Measures a single-row insert path end-to-end. |
| Row count after insert | 41.0536 μs | 56,946.1033 μs | 56.905,050 μs | 99,93% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-insert tracking. |
| Row count after select | 99.3367 μs | 66,671.6958 μs | 66.572,359 μs | 99,85% | :white_check_mark: | FOUND_ROWS()/rowcount-style post-select tracking. |
| Row count after update | 100.6950 μs | 81,034.6905 μs | 80.933,995 μs | 99,88% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-update tracking. |
| Select by PK | 121.0232 μs | 68,838.1750 μs | 68.717,152 μs | 99,82% | :white_check_mark: | Measures point lookup by primary key. |
| Select join | 265.4827 μs | 123,207.7400 μs | 122.942,257 μs | 99,78% | :white_check_mark: | Measures a representative joined read query across benchmark tables. |
| Sequence next value | 92.2138 μs | 51,732.6067 μs | 51.640,393 μs | 99,82% | :white_check_mark: | Measures obtaining the next value from a database sequence or equivalent. |
| Update by PK | 179.6926 μs | 77,123.9143 μs | 76.944,222 μs | 99,77% | :white_check_mark: | Measures updating one row identified by primary key. |
| Upsert | 281.9884 μs | 69,718.7917 μs | 69.436,803 μs | 99,6% | :white_check_mark: | Measures the provider-specific upsert path. |
| **Dialect** |  |  |  |  |  |  |
| Parse string aggregate within group | 0.6394 μs | N/A | - | - | - | Parser benchmark for ordered-set aggregate syntax. |
| String aggregate | 213.0790 μs | 107,252.2917 μs | 107.039,213 μs | 99,8% | :white_check_mark: | Measures provider string aggregation with default ordering/shape. |
| String aggregate custom separator | 194.3497 μs | 59,612.1963 μs | 59.417,847 μs | 99,67% | :white_check_mark: | Aggregate concatenation with custom separator benchmark. |
| String aggregate distinct | 242.8251 μs | 77,884.3905 μs | 77.641,565 μs | 99,69% | :white_check_mark: | DISTINCT aggregate concatenation benchmark. |
| String aggregate large group | 1,515.1444 μs | 495,311.0667 μs | 493.795,922 μs | 99,69% | :white_check_mark: | Large-group concatenation benchmark to stress aggregation engine. |
| String aggregate ordered | 255.3555 μs | 67,242.6458 μs | 66.987,290 μs | 99,62% | :white_check_mark: | Ordered STRING_AGG / GROUP_CONCAT / LISTAGG benchmark. |
| **Json** |  |  |  |  |  |  |
| JSON insert cast | 88.6031 μs | 23,369.0531 μs | 23.280,450 μs | 99,62% | :white_check_mark: | JSON insert/extract flow including type coercion and cast overhead. |
| JSON path read | 84.8932 μs | 22,525.9839 μs | 22.441,091 μs | 99,62% | :white_check_mark: | Path-oriented JSON extraction with nested traversal. |
| JSON scalar read | 86.0923 μs | 19,082.8927 μs | 18.996,800 μs | 99,55% | :white_check_mark: | JSON_VALUE / JSON_EXTRACT / operator-based scalar access. |
| Parse JSON extract | 0.4314 μs | N/A | - | - | - | Parser benchmark for JSON path extraction expressions. |
| **Setup** |  |  |  |  |  |  |
| Create schema | 31.7994 μs | 66,120.5000 μs | 66.088,701 μs | 99,95% | :white_check_mark: | Measures the cost to create the base benchmark schema and required objects. |
| **Temporal** |  |  |  |  |  |  |
| Date scalar | 59.5651 μs | 16,143.5023 μs | 16.083,937 μs | 99,63% | :white_check_mark: | Measures a representative scalar date/time expression. |
| Temporal current timestamp | 59.7593 μs | 19,309.1161 μs | 19.249,357 μs | 99,69% | :white_check_mark: | CURRENT_TIMESTAMP / NOW / GETDATE / SYSTIMESTAMP benchmark. |
| Temporal DATEADD | 105.2048 μs | 19,211.1760 μs | 19.105,971 μs | 99,45% | :white_check_mark: | DATEADD / DATE_ADD / TIMESTAMPADD cross-dialect benchmark. |
| Temporal NOW in ORDER BY | 149.9445 μs | 59,334.1500 μs | 59.184,206 μs | 99,75% | :white_check_mark: | Sort/order benchmark involving current time expressions. |
| Temporal NOW in WHERE | 139.0960 μs | 49,801.3900 μs | 49.662,294 μs | 99,72% | :white_check_mark: | Predicate evaluation with current time function. |
| **Transactions** |  |  |  |  |  |  |
| Nested savepoint flow | 392.3425 μs | 61,158.3259 μs | 60.765,983 μs | 99,36% | :white_check_mark: | Benchmark for nested savepoint orchestration in realistic transactional flows. |
| Release savepoint | 221.5319 μs | 21,555.6708 μs | 21.334,139 μs | 98,97% | :white_check_mark: | Benchmark for RELEASE SAVEPOINT handling. |
| Rollback to savepoint | 417.1648 μs | 56,310.0600 μs | 55.892,895 μs | 99,26% | :white_check_mark: | Benchmark for rollback-to-savepoint and snapshot restoration. |
| Savepoint create | 253.3220 μs | 21,170.1667 μs | 20.916,845 μs | 98,8% | :white_check_mark: | Benchmark for SAVEPOINT creation cost and transaction state tracking. |
| Transaction commit | 115.6151 μs | 53,079.0100 μs | 52.963,395 μs | 99,78% | :white_check_mark: | Measures transaction commit overhead for a small write workload. |
| Transaction rollback | 102.3683 μs | 49,673.7788 μs | 49.571,411 μs | 99,79% | :white_check_mark: | Measures transaction rollback overhead for a small write workload. |

Source files:
- ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.SqlServer_DbSqlLikeMem_Benchmarks-report.html
- ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.SqlServer_Testcontainers_Benchmarks-report.html

## SQL Azure

| Feature | DbSqlLikeMem | External | Diff | Percent | Result | Description |
|---|---:|---:|---:|---:|:---:|:---:|
| **AdvancedQuery** |  |  |  |  |  |  |
| Cross apply projection | pending | N/A | - | - | - | Complex query benchmark using CROSS APPLY or LATERAL semantics. |
| CTE simple | 178.0470 μs | N/A | - | - | - | Backlog benchmark for common table expressions. |
| Distinct projection | pending | N/A | - | - | - | Complex comparison benchmark for DISTINCT projection and deduplication. |
| Group by HAVING | pending | N/A | - | - | - | Complex comparison benchmark for grouped aggregates with HAVING. |
| Merge basic | 284.6672 μs | N/A | - | - | - | Backlog benchmark for MERGE-based upsert flows. |
| Multi-join aggregate | pending | N/A | - | - | - | Complex comparison benchmark for multi-join aggregate workloads. |
| Outer apply projection | pending | N/A | - | - | - | Complex query benchmark using OUTER APPLY or LEFT LATERAL semantics. |
| Parse auto-dialect TOP/LIMIT/FETCH | 0.4773 μs | N/A | - | - | - | Parser benchmark for automatic pagination dialect adaptation. |
| Parse complex join | 0.9991 μs | N/A | - | - | - | Parser-focused benchmark for larger join trees and predicates. |
| Parse insert returning | 0.5081 μs | N/A | - | - | - | Parser benchmark for INSERT ... RETURNING flows. |
| Parse on conflict do update | 0.7419 μs | N/A | - | - | - | Parser benchmark for PostgreSQL/SQLite style UPSERT syntax handling. |
| Parse simple select | 0.2362 μs | N/A | - | - | - | Parser-focused benchmark to isolate simple SELECT parsing cost. |
| Partition pruning select | 574.7622 μs | N/A | - | - | - | Backlog benchmark for partition-pruned read paths. |
| Pivot count | 234.1346 μs | N/A | - | - | - | Backlog benchmark for PIVOT/UNPIVOT style transformation. |
| Returning insert | 118.9979 μs | N/A | - | - | - | INSERT ... RETURNING / OUTPUT benchmark. |
| Returning update | 178.3007 μs | N/A | - | - | - | UPDATE ... RETURNING / OUTPUT benchmark. |
| Select correlated count | pending | N/A | - | - | - | Complex comparison benchmark for correlated subquery aggregation. |
| Select EXISTS predicate | pending | N/A | - | - | - | Complex comparison benchmark for EXISTS subqueries over users/orders datasets. |
| Select IN subquery | pending | N/A | - | - | - | Complex query benchmark using an IN sub-select predicate. |
| Select scalar subquery | pending | N/A | - | - | - | Complex query benchmark using a scalar sub-select. |
| UNION ALL projection | pending | N/A | - | - | - | Complex comparison benchmark for UNION ALL projections. |
| Window LAG | 243.5783 μs | N/A | - | - | - | Backlog benchmark for LAG/analytic window processing. |
| Window ROW_NUMBER | 234.9941 μs | N/A | - | - | - | Backlog benchmark for ROW_NUMBER window function. |
| **Batch** |  |  |  |  |  |  |
| Batch insert 10 | 334.6181 μs | N/A | - | - | - | Multi-statement / runner-oriented batch insert scenario. |
| Batch insert 100 | 1,751.0419 μs | N/A | - | - | - | Multi-statement / runner-oriented batch insert 100 scenario. |
| Batch mixed read/write | 294.5603 μs | N/A | - | - | - | Mixed DML and query batch flow closer to real application scripts. |
| Batch non-query | 312.4052 μs | N/A | - | - | - | Benchmark for pure non-query batch execution. |
| Batch reader multi-result | 236.1290 μs | N/A | - | - | - | ExecuteReader and multi-result batch flow. |
| Batch scalar | 195.4235 μs | N/A | - | - | - | Multi-statement scalar pipeline benchmark. |
| Batch transaction control | 72.0847 μs | N/A | - | - | - | Batch flow with BEGIN/COMMIT/ROLLBACK or equivalent transaction control. |
| Insert batch 10 | 373.4541 μs | N/A | - | - | - | New benchmark for smaller batch size to complement InsertBatch100. |
| Insert batch 100 | 2,321.5999 μs | N/A | - | - | - | Measures the insertion of one hundred rows in a sequential batch workload. |
| Insert batch 100 parallel | 4,924.1842 μs | N/A | - | - | - | Priority benchmark to measure concurrent batch insert throughput. |
| Parse multi-statement batch | 0.9924 μs | N/A | - | - | - | Parser benchmark for multi-statement scripts and batch splitting. |
| Row count in batch | 171.9777 μs | N/A | - | - | - | Rowcount tracking across batch statements. |
| **Core** |  |  |  |  |  |  |
| Connection open | 5.8565 μs | N/A | - | - | - | Measures the overhead to create and open a fresh provider connection. |
| Delete by PK | 199.7698 μs | N/A | - | - | - | Measures deleting one row identified by primary key. |
| Insert single row | 157.3846 μs | N/A | - | - | - | Measures a single-row insert path end-to-end. |
| Row count after insert | 45.0773 μs | N/A | - | - | - | ROWCOUNT/ROW_COUNT/CHANGES style post-insert tracking. |
| Row count after select | 142.6352 μs | N/A | - | - | - | FOUND_ROWS()/rowcount-style post-select tracking. |
| Row count after update | 102.5245 μs | N/A | - | - | - | ROWCOUNT/ROW_COUNT/CHANGES style post-update tracking. |
| Select by PK | 116.4642 μs | N/A | - | - | - | Measures point lookup by primary key. |
| Select join | 298.5604 μs | N/A | - | - | - | Measures a representative joined read query across benchmark tables. |
| Sequence next value | 85.7440 μs | N/A | - | - | - | Measures obtaining the next value from a database sequence or equivalent. |
| Update by PK | 178.7347 μs | N/A | - | - | - | Measures updating one row identified by primary key. |
| Upsert | 265.9732 μs | N/A | - | - | - | Measures the provider-specific upsert path. |
| **Dialect** |  |  |  |  |  |  |
| Parse string aggregate within group | 0.5030 μs | N/A | - | - | - | Parser benchmark for ordered-set aggregate syntax. |
| String aggregate | 169.9304 μs | N/A | - | - | - | Measures provider string aggregation with default ordering/shape. |
| String aggregate custom separator | 217.5426 μs | N/A | - | - | - | Aggregate concatenation with custom separator benchmark. |
| String aggregate distinct | 304.9061 μs | N/A | - | - | - | DISTINCT aggregate concatenation benchmark. |
| String aggregate large group | 1,550.0775 μs | N/A | - | - | - | Large-group concatenation benchmark to stress aggregation engine. |
| String aggregate ordered | 162.6621 μs | N/A | - | - | - | Ordered STRING_AGG / GROUP_CONCAT / LISTAGG benchmark. |
| **Json** |  |  |  |  |  |  |
| JSON insert cast | 68.6531 μs | N/A | - | - | - | JSON insert/extract flow including type coercion and cast overhead. |
| JSON path read | 87.5367 μs | N/A | - | - | - | Path-oriented JSON extraction with nested traversal. |
| JSON scalar read | 78.8889 μs | N/A | - | - | - | JSON_VALUE / JSON_EXTRACT / operator-based scalar access. |
| Parse JSON extract | 0.4348 μs | N/A | - | - | - | Parser benchmark for JSON path extraction expressions. |
| **Setup** |  |  |  |  |  |  |
| Create schema | 31.4456 μs | N/A | - | - | - | Measures the cost to create the base benchmark schema and required objects. |
| **Temporal** |  |  |  |  |  |  |
| Date scalar | 92.4601 μs | N/A | - | - | - | Measures a representative scalar date/time expression. |
| Temporal current timestamp | 65.7557 μs | N/A | - | - | - | CURRENT_TIMESTAMP / NOW / GETDATE / SYSTIMESTAMP benchmark. |
| Temporal DATEADD | 110.5669 μs | N/A | - | - | - | DATEADD / DATE_ADD / TIMESTAMPADD cross-dialect benchmark. |
| Temporal NOW in ORDER BY | 154.6001 μs | N/A | - | - | - | Sort/order benchmark involving current time expressions. |
| Temporal NOW in WHERE | 149.5936 μs | N/A | - | - | - | Predicate evaluation with current time function. |
| **Transactions** |  |  |  |  |  |  |
| Nested savepoint flow | 638.4367 μs | N/A | - | - | - | Benchmark for nested savepoint orchestration in realistic transactional flows. |
| Release savepoint | 280.3634 μs | N/A | - | - | - | Benchmark for RELEASE SAVEPOINT handling. |
| Rollback to savepoint | 422.8857 μs | N/A | - | - | - | Benchmark for rollback-to-savepoint and snapshot restoration. |
| Savepoint create | 238.8259 μs | N/A | - | - | - | Benchmark for SAVEPOINT creation cost and transaction state tracking. |
| Transaction commit | 139.1072 μs | N/A | - | - | - | Measures transaction commit overhead for a small write workload. |
| Transaction rollback | 116.0853 μs | N/A | - | - | - | Measures transaction rollback overhead for a small write workload. |

Source files:
- ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.SqlAzure_DbSqlLikeMem_Benchmarks-report.html

## Oracle

| Feature | DbSqlLikeMem | Testcontainers | Diff | Percent | Result | Description |
|---|---:|---:|---:|---:|:---:|:---:|
| **AdvancedQuery** |  |  |  |  |  |  |
| Cross apply projection | pending | pending | - | - | - | Complex query benchmark using CROSS APPLY or LATERAL semantics. |
| CTE simple | 52.9708 μs | 179,379.4333 μs | 179.326,463 μs | 99,97% | :white_check_mark: | Backlog benchmark for common table expressions. |
| Distinct projection | pending | pending | - | - | - | Complex comparison benchmark for DISTINCT projection and deduplication. |
| Group by HAVING | pending | pending | - | - | - | Complex comparison benchmark for grouped aggregates with HAVING. |
| Merge basic | N/A | N/A | - | - | - | Backlog benchmark for MERGE-based upsert flows. |
| Multi-join aggregate | pending | pending | - | - | - | Complex comparison benchmark for multi-join aggregate workloads. |
| Outer apply projection | pending | pending | - | - | - | Complex query benchmark using OUTER APPLY or LEFT LATERAL semantics. |
| Parse auto-dialect TOP/LIMIT/FETCH | 0.2180 μs | N/A | - | - | - | Parser benchmark for automatic pagination dialect adaptation. |
| Parse complex join | 0.4762 μs | N/A | - | - | - | Parser-focused benchmark for larger join trees and predicates. |
| Parse insert returning | 0.2575 μs | N/A | - | - | - | Parser benchmark for INSERT ... RETURNING flows. |
| Parse on conflict do update | 0.3817 μs | N/A | - | - | - | Parser benchmark for PostgreSQL/SQLite style UPSERT syntax handling. |
| Parse simple select | 0.1318 μs | N/A | - | - | - | Parser-focused benchmark to isolate simple SELECT parsing cost. |
| Partition pruning select | 314.7893 μs | N/A | - | - | - | Backlog benchmark for partition-pruned read paths. |
| Pivot count | N/A | N/A | - | - | - | Backlog benchmark for PIVOT/UNPIVOT style transformation. |
| Returning insert | 39.9976 μs | 402,380.7889 μs | 402.340,791 μs | 99,99% | :white_check_mark: | INSERT ... RETURNING / OUTPUT benchmark. |
| Returning update | 70.2373 μs | 512,071.8000 μs | 512.001,563 μs | 99,99% | :white_check_mark: | UPDATE ... RETURNING / OUTPUT benchmark. |
| Select correlated count | pending | pending | - | - | - | Complex comparison benchmark for correlated subquery aggregation. |
| Select EXISTS predicate | pending | pending | - | - | - | Complex comparison benchmark for EXISTS subqueries over users/orders datasets. |
| Select IN subquery | pending | pending | - | - | - | Complex query benchmark using an IN sub-select predicate. |
| Select scalar subquery | pending | pending | - | - | - | Complex query benchmark using a scalar sub-select. |
| UNION ALL projection | pending | pending | - | - | - | Complex comparison benchmark for UNION ALL projections. |
| Window LAG | 104.7728 μs | 431,336.8000 μs | 431.232,027 μs | 99,98% | :white_check_mark: | Backlog benchmark for LAG/analytic window processing. |
| Window ROW_NUMBER | 94.8901 μs | 437,995.1000 μs | 437.900,210 μs | 99,98% | :white_check_mark: | Backlog benchmark for ROW_NUMBER window function. |
| **Batch** |  |  |  |  |  |  |
| Batch insert 10 | 116.7898 μs | 516,407.8222 μs | 516.291,032 μs | 99,98% | :white_check_mark: | Multi-statement / runner-oriented batch insert scenario. |
| Batch insert 100 | 852.1080 μs | 553,687.3000 μs | 552.835,192 μs | 99,85% | :white_check_mark: | Multi-statement / runner-oriented batch insert 100 scenario. |
| Batch mixed read/write | 80.4792 μs | 326,713.2500 μs | 326.632,771 μs | 99,98% | :white_check_mark: | Mixed DML and query batch flow closer to real application scripts. |
| Batch non-query | 109.4750 μs | 531,367.2000 μs | 531.257,725 μs | 99,98% | :white_check_mark: | Benchmark for pure non-query batch execution. |
| Batch reader multi-result | 134.6362 μs | 816,811.7333 μs | 816.677,097 μs | 99,98% | :white_check_mark: | ExecuteReader and multi-result batch flow. |
| Batch scalar | 73.5905 μs | 459,665.4111 μs | 459.591,821 μs | 99,98% | :white_check_mark: | Multi-statement scalar pipeline benchmark. |
| Batch transaction control | 46.2284 μs | 355,887.4667 μs | 355.841,238 μs | 99,99% | :white_check_mark: | Batch flow with BEGIN/COMMIT/ROLLBACK or equivalent transaction control. |
| Insert batch 10 | 156.5881 μs | 408,428.5333 μs | 408.271,945 μs | 99,96% | :white_check_mark: | New benchmark for smaller batch size to complement InsertBatch100. |
| Insert batch 100 | 2,754.7735 μs | 1,505,243.3333 μs | 1.502.488,560 μs | 99,82% | :white_check_mark: | Measures the insertion of one hundred rows in a sequential batch workload. |
| Insert batch 100 parallel | 4,685.2732 μs | 10,472,751.3667 μs | 10.468.066,094 μs | 99,96% | :white_check_mark: | Priority benchmark to measure concurrent batch insert throughput. |
| Parse multi-statement batch | 0.8232 μs | N/A | - | - | - | Parser benchmark for multi-statement scripts and batch splitting. |
| Row count in batch | 63.2150 μs | 423,468.4333 μs | 423.405,218 μs | 99,99% | :white_check_mark: | Rowcount tracking across batch statements. |
| **Core** |  |  |  |  |  |  |
| Connection open | 3.5787 μs | 93,823.8667 μs | 93.820,288 μs | 100% | :white_check_mark: | Measures the overhead to create and open a fresh provider connection. |
| Delete by PK | 90.6063 μs | 319,629.9000 μs | 319.539,294 μs | 99,97% | :white_check_mark: | Measures deleting one row identified by primary key. |
| Insert single row | 55.8217 μs | 228,203.9667 μs | 228.148,145 μs | 99,98% | :white_check_mark: | Measures a single-row insert path end-to-end. |
| Row count after insert | 54.3306 μs | 335,939.4000 μs | 335.885,069 μs | 99,98% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-insert tracking. |
| Row count after select | 96.5772 μs | 340,035.6333 μs | 339.939,056 μs | 99,97% | :white_check_mark: | FOUND_ROWS()/rowcount-style post-select tracking. |
| Row count after update | 90.4144 μs | 390,604.0667 μs | 390.513,652 μs | 99,98% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-update tracking. |
| Select by PK | 58.0553 μs | 348,275.6333 μs | 348.217,578 μs | 99,98% | :white_check_mark: | Measures point lookup by primary key. |
| Select join | 162.9515 μs | 494,064.5333 μs | 493.901,582 μs | 99,97% | :white_check_mark: | Measures a representative joined read query across benchmark tables. |
| Sequence next value | 37.2168 μs | 132,441.5867 μs | 132.404,370 μs | 99,97% | :white_check_mark: | Measures obtaining the next value from a database sequence or equivalent. |
| Update by PK | 84.6747 μs | 436,495.0333 μs | 436.410,359 μs | 99,98% | :white_check_mark: | Measures updating one row identified by primary key. |
| Upsert | 203.9900 μs | 350,058.0500 μs | 349.854,060 μs | 99,94% | :white_check_mark: | Measures the provider-specific upsert path. |
| **Dialect** |  |  |  |  |  |  |
| Parse string aggregate within group | 0.4644 μs | N/A | - | - | - | Parser benchmark for ordered-set aggregate syntax. |
| String aggregate | 133.9502 μs | 334,188.6333 μs | 334.054,683 μs | 99,96% | :white_check_mark: | Measures provider string aggregation with default ordering/shape. |
| String aggregate custom separator | 116.6445 μs | 250,138.0167 μs | 250.021,372 μs | 99,95% | :white_check_mark: | Aggregate concatenation with custom separator benchmark. |
| String aggregate distinct | 165.2011 μs | 306,420.2667 μs | 306.255,066 μs | 99,95% | :white_check_mark: | DISTINCT aggregate concatenation benchmark. |
| String aggregate large group | 1,238.5250 μs | 1,159,975.3000 μs | 1.158.736,775 μs | 99,89% | :white_check_mark: | Large-group concatenation benchmark to stress aggregation engine. |
| String aggregate ordered | 136.2506 μs | 293,618.6000 μs | 293.482,349 μs | 99,95% | :white_check_mark: | Ordered STRING_AGG / GROUP_CONCAT / LISTAGG benchmark. |
| **Json** |  |  |  |  |  |  |
| JSON insert cast | 37.9075 μs | 81,184.8762 μs | 81.146,969 μs | 99,95% | :white_check_mark: | JSON insert/extract flow including type coercion and cast overhead. |
| JSON path read | 44.2889 μs | 65,900.8267 μs | 65.856,538 μs | 99,93% | :white_check_mark: | Path-oriented JSON extraction with nested traversal. |
| JSON scalar read | 39.3359 μs | 99,279.9556 μs | 99.240,620 μs | 99,96% | :white_check_mark: | JSON_VALUE / JSON_EXTRACT / operator-based scalar access. |
| Parse JSON extract | 0.4858 μs | N/A | - | - | - | Parser benchmark for JSON path extraction expressions. |
| **Setup** |  |  |  |  |  |  |
| Create schema | 21.6258 μs | 180,584.3444 μs | 180.562,719 μs | 99,99% | :white_check_mark: | Measures the cost to create the base benchmark schema and required objects. |
| **Temporal** |  |  |  |  |  |  |
| Date scalar | 24.2844 μs | 77,656.9000 μs | 77.632,616 μs | 99,97% | :white_check_mark: | Measures a representative scalar date/time expression. |
| Temporal current timestamp | 29.6739 μs | 64,054.2056 μs | 64.024,532 μs | 99,95% | :white_check_mark: | CURRENT_TIMESTAMP / NOW / GETDATE / SYSTIMESTAMP benchmark. |
| Temporal DATEADD | 55.4818 μs | 66,680.6143 μs | 66.625,133 μs | 99,92% | :white_check_mark: | DATEADD / DATE_ADD / TIMESTAMPADD cross-dialect benchmark. |
| Temporal NOW in ORDER BY | 146.0791 μs | 228,046.4000 μs | 227.900,321 μs | 99,94% | :white_check_mark: | Sort/order benchmark involving current time expressions. |
| Temporal NOW in WHERE | 71.9773 μs | 308,097.5667 μs | 308.025,589 μs | 99,98% | :white_check_mark: | Predicate evaluation with current time function. |
| **Transactions** |  |  |  |  |  |  |
| Nested savepoint flow | 145.0375 μs | 296,259.6667 μs | 296.114,629 μs | 99,95% | :white_check_mark: | Benchmark for nested savepoint orchestration in realistic transactional flows. |
| Release savepoint | 7.8363 μs | 75,805.9000 μs | 75.798,064 μs | 99,99% | :white_check_mark: | Benchmark for RELEASE SAVEPOINT handling. |
| Rollback to savepoint | 116.4119 μs | 299,969.4667 μs | 299.853,055 μs | 99,96% | :white_check_mark: | Benchmark for rollback-to-savepoint and snapshot restoration. |
| Savepoint create | 7.3775 μs | 64,123.3056 μs | 64.115,928 μs | 99,99% | :white_check_mark: | Benchmark for SAVEPOINT creation cost and transaction state tracking. |
| Transaction commit | 90.8024 μs | 285,171.5167 μs | 285.080,714 μs | 99,97% | :white_check_mark: | Measures transaction commit overhead for a small write workload. |
| Transaction rollback | 75.7608 μs | 277,402.3000 μs | 277.326,539 μs | 99,97% | :white_check_mark: | Measures transaction rollback overhead for a small write workload. |

Source files:
- ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Oracle_DbSqlLikeMem_Benchmarks-report.html
- ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Oracle_Testcontainers_Benchmarks-report.html

## PostgreSQL / Npgsql

| Feature | DbSqlLikeMem | Testcontainers | Diff | Percent | Result | Description |
|---|---:|---:|---:|---:|:---:|:---:|
| **AdvancedQuery** |  |  |  |  |  |  |
| Cross apply projection | pending | pending | - | - | - | Complex query benchmark using CROSS APPLY or LATERAL semantics. |
| CTE simple | 68.0813 μs | 27,866.6750 μs | 27.798,594 μs | 99,76% | :white_check_mark: | Backlog benchmark for common table expressions. |
| Distinct projection | pending | pending | - | - | - | Complex comparison benchmark for DISTINCT projection and deduplication. |
| Group by HAVING | pending | pending | - | - | - | Complex comparison benchmark for grouped aggregates with HAVING. |
| Merge basic | 56.2824 μs | 23,741.9922 μs | 23.685,710 μs | 99,76% | :white_check_mark: | Backlog benchmark for MERGE-based upsert flows. |
| Multi-join aggregate | pending | pending | - | - | - | Complex comparison benchmark for multi-join aggregate workloads. |
| Outer apply projection | pending | pending | - | - | - | Complex query benchmark using OUTER APPLY or LEFT LATERAL semantics. |
| Parse auto-dialect TOP/LIMIT/FETCH | 0.4024 μs | N/A | - | - | - | Parser benchmark for automatic pagination dialect adaptation. |
| Parse complex join | 1.2344 μs | N/A | - | - | - | Parser-focused benchmark for larger join trees and predicates. |
| Parse insert returning | 0.6835 μs | N/A | - | - | - | Parser benchmark for INSERT ... RETURNING flows. |
| Parse on conflict do update | 0.5155 μs | N/A | - | - | - | Parser benchmark for PostgreSQL/SQLite style UPSERT syntax handling. |
| Parse simple select | 0.3932 μs | N/A | - | - | - | Parser-focused benchmark to isolate simple SELECT parsing cost. |
| Partition pruning select | 279.1297 μs | N/A | - | - | - | Backlog benchmark for partition-pruned read paths. |
| Pivot count | N/A | N/A | - | - | - | Backlog benchmark for PIVOT/UNPIVOT style transformation. |
| Returning insert | 88.2856 μs | 21,332.7687 μs | 21.244,483 μs | 99,59% | :white_check_mark: | INSERT ... RETURNING / OUTPUT benchmark. |
| Returning update | 69.0289 μs | 24,626.9396 μs | 24.557,911 μs | 99,72% | :white_check_mark: | UPDATE ... RETURNING / OUTPUT benchmark. |
| Select correlated count | pending | pending | - | - | - | Complex comparison benchmark for correlated subquery aggregation. |
| Select EXISTS predicate | pending | pending | - | - | - | Complex comparison benchmark for EXISTS subqueries over users/orders datasets. |
| Select IN subquery | pending | pending | - | - | - | Complex query benchmark using an IN sub-select predicate. |
| Select scalar subquery | pending | pending | - | - | - | Complex query benchmark using a scalar sub-select. |
| UNION ALL projection | pending | pending | - | - | - | Complex comparison benchmark for UNION ALL projections. |
| Window LAG | 138.9564 μs | 33,236.7271 μs | 33.097,771 μs | 99,58% | :white_check_mark: | Backlog benchmark for LAG/analytic window processing. |
| Window ROW_NUMBER | 271.0543 μs | 32,206.9906 μs | 31.935,936 μs | 99,16% | :white_check_mark: | Backlog benchmark for ROW_NUMBER window function. |
| **Batch** |  |  |  |  |  |  |
| Batch insert 10 | 105.4374 μs | 22,978.5219 μs | 22.873,085 μs | 99,54% | :white_check_mark: | Multi-statement / runner-oriented batch insert scenario. |
| Batch insert 100 | 819.8473 μs | 24,051.6594 μs | 23.231,812 μs | 96,59% | :white_check_mark: | Multi-statement / runner-oriented batch insert 100 scenario. |
| Batch mixed read/write | 141.6226 μs | 26,372.4802 μs | 26.230,858 μs | 99,46% | :white_check_mark: | Mixed DML and query batch flow closer to real application scripts. |
| Batch non-query | 123.4528 μs | 26,729.3781 μs | 26.605,925 μs | 99,54% | :white_check_mark: | Benchmark for pure non-query batch execution. |
| Batch reader multi-result | 76.5870 μs | 37,364.0083 μs | 37.287,421 μs | 99,8% | :white_check_mark: | ExecuteReader and multi-result batch flow. |
| Batch scalar | 119.8665 μs | 118,221.2146 μs | 118.101,348 μs | 99,9% | :white_check_mark: | Multi-statement scalar pipeline benchmark. |
| Batch transaction control | 33.8227 μs | 23,076.1813 μs | 23.042,359 μs | 99,85% | :white_check_mark: | Batch flow with BEGIN/COMMIT/ROLLBACK or equivalent transaction control. |
| Insert batch 10 | 143.6401 μs | 50,582.4212 μs | 50.438,781 μs | 99,72% | :white_check_mark: | New benchmark for smaller batch size to complement InsertBatch100. |
| Insert batch 100 | 1,271.2642 μs | 371,184.8667 μs | 369.913,603 μs | 99,66% | :white_check_mark: | Measures the insertion of one hundred rows in a sequential batch workload. |
| Insert batch 100 parallel | 1,551.1921 μs | 173,608.1778 μs | 172.056,986 μs | 99,11% | :white_check_mark: | Priority benchmark to measure concurrent batch insert throughput. |
| Parse multi-statement batch | 0.4722 μs | N/A | - | - | - | Parser benchmark for multi-statement scripts and batch splitting. |
| Row count in batch | 52.2327 μs | 31,394.1333 μs | 31.341,901 μs | 99,83% | :white_check_mark: | Rowcount tracking across batch statements. |
| **Core** |  |  |  |  |  |  |
| Connection open | 2.1548 μs | 8,452.5534 μs | 8.450,399 μs | 99,97% | :white_check_mark: | Measures the overhead to create and open a fresh provider connection. |
| Delete by PK | 70.2747 μs | 33,660.8128 μs | 33.590,538 μs | 99,79% | :white_check_mark: | Measures deleting one row identified by primary key. |
| Insert single row | 39.1993 μs | 31,120.6354 μs | 31.081,436 μs | 99,87% | :white_check_mark: | Measures a single-row insert path end-to-end. |
| Row count after insert | 21.4925 μs | 28,997.5238 μs | 28.976,031 μs | 99,93% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-insert tracking. |
| Row count after select | 41.9449 μs | 613,845.3333 μs | 613.803,388 μs | 99,99% | :white_check_mark: | FOUND_ROWS()/rowcount-style post-select tracking. |
| Row count after update | 43.2006 μs | 837,437.0000 μs | 837.393,799 μs | 99,99% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-update tracking. |
| Select by PK | 34.8355 μs | 25,703.0865 μs | 25.668,251 μs | 99,86% | :white_check_mark: | Measures point lookup by primary key. |
| Select join | 96.2051 μs | 39,447.0111 μs | 39.350,806 μs | 99,76% | :white_check_mark: | Measures a representative joined read query across benchmark tables. |
| Sequence next value | 18.8053 μs | 23,233.8719 μs | 23.215,067 μs | 99,92% | :white_check_mark: | Measures obtaining the next value from a database sequence or equivalent. |
| Update by PK | 61.4365 μs | 31,664.3583 μs | 31.602,922 μs | 99,81% | :white_check_mark: | Measures updating one row identified by primary key. |
| Upsert | 50.1342 μs | 26,870.6771 μs | 26.820,543 μs | 99,81% | :white_check_mark: | Measures the provider-specific upsert path. |
| **Dialect** |  |  |  |  |  |  |
| Parse string aggregate within group | 0.2540 μs | N/A | - | - | - | Parser benchmark for ordered-set aggregate syntax. |
| String aggregate | 68.6783 μs | 36,297.2958 μs | 36.228,618 μs | 99,81% | :white_check_mark: | Measures provider string aggregation with default ordering/shape. |
| String aggregate custom separator | 58.9589 μs | 29,444.8521 μs | 29.385,893 μs | 99,8% | :white_check_mark: | Aggregate concatenation with custom separator benchmark. |
| String aggregate distinct | 78.9203 μs | 37,767.5000 μs | 37.688,580 μs | 99,79% | :white_check_mark: | DISTINCT aggregate concatenation benchmark. |
| String aggregate large group | 617.2281 μs | 205,792.9111 μs | 205.175,683 μs | 99,7% | :white_check_mark: | Large-group concatenation benchmark to stress aggregation engine. |
| String aggregate ordered | 71.8540 μs | 34,785.0476 μs | 34.713,194 μs | 99,79% | :white_check_mark: | Ordered STRING_AGG / GROUP_CONCAT / LISTAGG benchmark. |
| **Json** |  |  |  |  |  |  |
| JSON insert cast | 33.1863 μs | 11,892.5234 μs | 11.859,337 μs | 99,72% | :white_check_mark: | JSON insert/extract flow including type coercion and cast overhead. |
| JSON path read | 45.3105 μs | 10,097.0492 μs | 10.051,739 μs | 99,55% | :white_check_mark: | Path-oriented JSON extraction with nested traversal. |
| JSON scalar read | 31.2008 μs | 11,610.7648 μs | 11.579,564 μs | 99,73% | :white_check_mark: | JSON_VALUE / JSON_EXTRACT / operator-based scalar access. |
| Parse JSON extract | 0.1781 μs | N/A | - | - | - | Parser benchmark for JSON path extraction expressions. |
| **Setup** |  |  |  |  |  |  |
| Create schema | 13.6669 μs | 37,944.7103 μs | 37.931,043 μs | 99,96% | :white_check_mark: | Measures the cost to create the base benchmark schema and required objects. |
| **Temporal** |  |  |  |  |  |  |
| Date scalar | 12.0313 μs | 8,938.0104 μs | 8.925,979 μs | 99,87% | :white_check_mark: | Measures a representative scalar date/time expression. |
| Temporal current timestamp | 18.3910 μs | 10,420.2344 μs | 10.401,843 μs | 99,82% | :white_check_mark: | CURRENT_TIMESTAMP / NOW / GETDATE / SYSTIMESTAMP benchmark. |
| Temporal DATEADD | 105.1630 μs | 11,393.5844 μs | 11.288,421 μs | 99,08% | :white_check_mark: | DATEADD / DATE_ADD / TIMESTAMPADD cross-dialect benchmark. |
| Temporal NOW in ORDER BY | 72.9102 μs | 62,674.2762 μs | 62.601,366 μs | 99,88% | :white_check_mark: | Sort/order benchmark involving current time expressions. |
| Temporal NOW in WHERE | 67.8873 μs | 49,964.6000 μs | 49.896,713 μs | 99,86% | :white_check_mark: | Predicate evaluation with current time function. |
| **Transactions** |  |  |  |  |  |  |
| Nested savepoint flow | 105.4715 μs | 92,726.8333 μs | 92.621,362 μs | 99,89% | :white_check_mark: | Benchmark for nested savepoint orchestration in realistic transactional flows. |
| Release savepoint | 4.4823 μs | 13,518.2625 μs | 13.513,780 μs | 99,97% | :white_check_mark: | Benchmark for RELEASE SAVEPOINT handling. |
| Rollback to savepoint | 88.4362 μs | 63,970.3857 μs | 63.881,950 μs | 99,86% | :white_check_mark: | Benchmark for rollback-to-savepoint and snapshot restoration. |
| Savepoint create | 3.7487 μs | 12,074.8359 μs | 12.071,087 μs | 99,97% | :white_check_mark: | Benchmark for SAVEPOINT creation cost and transaction state tracking. |
| Transaction commit | 66.7236 μs | 44,097.8367 μs | 44.031,113 μs | 99,85% | :white_check_mark: | Measures transaction commit overhead for a small write workload. |
| Transaction rollback | 51.2942 μs | 36,307.5974 μs | 36.256,303 μs | 99,86% | :white_check_mark: | Measures transaction rollback overhead for a small write workload. |

Source files:
- ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Npgsql_DbSqlLikeMem_Benchmarks-report.html
- ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Npgsql_Testcontainers_Benchmarks-report.html

## SQLite

| Feature | DbSqlLikeMem | Native | Diff | Percent | Result | Description |
|---|---:|---:|---:|---:|:---:|:---:|
| **AdvancedQuery** |  |  |  |  |  |  |
| Cross apply projection | N/A | N/A | - | - | - | Complex query benchmark using CROSS APPLY or LATERAL semantics. |
| CTE simple | 115.7568 μs | 110.8384 μs | -4,918 μs | -4,44% | :x: | Backlog benchmark for common table expressions. |
| Distinct projection | pending | pending | - | - | - | Complex comparison benchmark for DISTINCT projection and deduplication. |
| Group by HAVING | pending | pending | - | - | - | Complex comparison benchmark for grouped aggregates with HAVING. |
| Merge basic | N/A | N/A | - | - | - | Backlog benchmark for MERGE-based upsert flows. |
| Multi-join aggregate | pending | pending | - | - | - | Complex comparison benchmark for multi-join aggregate workloads. |
| Outer apply projection | N/A | N/A | - | - | - | Complex query benchmark using OUTER APPLY or LEFT LATERAL semantics. |
| Parse auto-dialect TOP/LIMIT/FETCH | 0.5128 μs | N/A | - | - | - | Parser benchmark for automatic pagination dialect adaptation. |
| Parse complex join | 1.1457 μs | N/A | - | - | - | Parser-focused benchmark for larger join trees and predicates. |
| Parse insert returning | 0.5438 μs | N/A | - | - | - | Parser benchmark for INSERT ... RETURNING flows. |
| Parse on conflict do update | 0.7364 μs | N/A | - | - | - | Parser benchmark for PostgreSQL/SQLite style UPSERT syntax handling. |
| Parse simple select | 0.2375 μs | N/A | - | - | - | Parser-focused benchmark to isolate simple SELECT parsing cost. |
| Partition pruning select | 465.7249 μs | N/A | - | - | - | Backlog benchmark for partition-pruned read paths. |
| Pivot count | N/A | N/A | - | - | - | Backlog benchmark for PIVOT/UNPIVOT style transformation. |
| Returning insert | 66.0634 μs | 92.2722 μs | 26,209 μs | 28,4% | :white_check_mark: | INSERT ... RETURNING / OUTPUT benchmark. |
| Returning update | 197.3918 μs | 102.7148 μs | -94,677 μs | -92,17% | :x: | UPDATE ... RETURNING / OUTPUT benchmark. |
| Select correlated count | pending | pending | - | - | - | Complex comparison benchmark for correlated subquery aggregation. |
| Select EXISTS predicate | pending | pending | - | - | - | Complex comparison benchmark for EXISTS subqueries over users/orders datasets. |
| Select IN subquery | pending | pending | - | - | - | Complex query benchmark using an IN sub-select predicate. |
| Select scalar subquery | pending | pending | - | - | - | Complex query benchmark using a scalar sub-select. |
| UNION ALL projection | pending | pending | - | - | - | Complex comparison benchmark for UNION ALL projections. |
| Window LAG | 192.3001 μs | 129.0771 μs | -63,223 μs | -48,98% | :x: | Backlog benchmark for LAG/analytic window processing. |
| Window ROW_NUMBER | 184.6442 μs | 122.1889 μs | -62,455 μs | -51,11% | :x: | Backlog benchmark for ROW_NUMBER window function. |
| **Batch** |  |  |  |  |  |  |
| Batch insert 10 | 219.1633 μs | 118.7513 μs | -100,412 μs | -84,56% | :x: | Multi-statement / runner-oriented batch insert scenario. |
| Batch insert 100 | 1,494.5255 μs | 225.6161 μs | -1.268,909 μs | -562,42% | :x: | Multi-statement / runner-oriented batch insert 100 scenario. |
| Batch mixed read/write | 167.8551 μs | 115.5034 μs | -52,352 μs | -45,32% | :x: | Mixed DML and query batch flow closer to real application scripts. |
| Batch non-query | 281.0911 μs | 123.7639 μs | -157,327 μs | -127,12% | :x: | Benchmark for pure non-query batch execution. |
| Batch reader multi-result | 141.9742 μs | 124.4743 μs | -17,500 μs | -14,06% | :x: | ExecuteReader and multi-result batch flow. |
| Batch scalar | 166.7553 μs | 117.5717 μs | -49,184 μs | -41,83% | :x: | Multi-statement scalar pipeline benchmark. |
| Batch transaction control | 67.0359 μs | 122.3751 μs | 55,339 μs | 45,22% | :white_check_mark: | Batch flow with BEGIN/COMMIT/ROLLBACK or equivalent transaction control. |
| Insert batch 10 | 323.4239 μs | 148.8798 μs | -174,544 μs | -117,24% | :x: | New benchmark for smaller batch size to complement InsertBatch100. |
| Insert batch 100 | 2,975.3076 μs | 677.8277 μs | -2.297,480 μs | -338,95% | :x: | Measures the insertion of one hundred rows in a sequential batch workload. |
| Insert batch 100 parallel | 4,447.5593 μs | 37,632.1357 μs | 33.184,576 μs | 88,18% | :white_check_mark: | Priority benchmark to measure concurrent batch insert throughput. |
| Parse multi-statement batch | 1.1508 μs | N/A | - | - | - | Parser benchmark for multi-statement scripts and batch splitting. |
| Row count in batch | 81.9844 μs | 148.1487 μs | 66,164 μs | 44,66% | :white_check_mark: | Rowcount tracking across batch statements. |
| **Core** |  |  |  |  |  |  |
| Connection open | 5.2892 μs | 15.1138 μs | 9,825 μs | 65% | :white_check_mark: | Measures the overhead to create and open a fresh provider connection. |
| Delete by PK | 157.6376 μs | 121.6056 μs | -36,032 μs | -29,63% | :x: | Measures deleting one row identified by primary key. |
| Insert single row | 106.1352 μs | 95.0463 μs | -11,089 μs | -11,67% | :x: | Measures a single-row insert path end-to-end. |
| Row count after insert | 64.1085 μs | 108.5233 μs | 44,415 μs | 40,93% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-insert tracking. |
| Row count after select | 97.5210 μs | 104.9138 μs | 7,393 μs | 7,05% | :white_check_mark: | FOUND_ROWS()/rowcount-style post-select tracking. |
| Row count after update | 95.2119 μs | 110.2575 μs | 15,046 μs | 13,65% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-update tracking. |
| Select by PK | 79.8468 μs | 97.9713 μs | 18,124 μs | 18,5% | :white_check_mark: | Measures point lookup by primary key. |
| Select join | 220.8225 μs | 209.0028 μs | -11,820 μs | -5,66% | :x: | Measures a representative joined read query across benchmark tables. |
| Sequence next value | N/A | N/A | - | - | - | Measures obtaining the next value from a database sequence or equivalent. |
| Update by PK | 143.4780 μs | 109.7953 μs | -33,683 μs | -30,68% | :x: | Measures updating one row identified by primary key. |
| Upsert | 124.7363 μs | 126.2270 μs | 1,491 μs | 1,18% | :white_check_mark: | Measures the provider-specific upsert path. |
| **Dialect** |  |  |  |  |  |  |
| Parse string aggregate within group | 0.5472 μs | N/A | - | - | - | Parser benchmark for ordered-set aggregate syntax. |
| String aggregate | 135.4918 μs | 101.9862 μs | -33,506 μs | -32,85% | :x: | Measures provider string aggregation with default ordering/shape. |
| String aggregate custom separator | 147.2537 μs | 133.5699 μs | -13,684 μs | -10,24% | :x: | Aggregate concatenation with custom separator benchmark. |
| String aggregate distinct | 168.2051 μs | 130.6911 μs | -37,514 μs | -28,7% | :x: | DISTINCT aggregate concatenation benchmark. |
| String aggregate large group | 1,489.1318 μs | 272.2374 μs | -1.216,894 μs | -447% | :x: | Large-group concatenation benchmark to stress aggregation engine. |
| String aggregate ordered | 129.4628 μs | 146.9936 μs | 17,531 μs | 11,93% | :white_check_mark: | Ordered STRING_AGG / GROUP_CONCAT / LISTAGG benchmark. |
| **Json** |  |  |  |  |  |  |
| JSON insert cast | 35.6219 μs | 22.3086 μs | -13,313 μs | -59,68% | :x: | JSON insert/extract flow including type coercion and cast overhead. |
| JSON path read | 48.0699 μs | 21.9416 μs | -26,128 μs | -119,08% | :x: | Path-oriented JSON extraction with nested traversal. |
| JSON scalar read | 36.2091 μs | 18.3000 μs | -17,909 μs | -97,86% | :x: | JSON_VALUE / JSON_EXTRACT / operator-based scalar access. |
| Parse JSON extract | 0.3891 μs | N/A | - | - | - | Parser benchmark for JSON path extraction expressions. |
| **Setup** |  |  |  |  |  |  |
| Create schema | 35.9358 μs | 139.9813 μs | 104,046 μs | 74,33% | :white_check_mark: | Measures the cost to create the base benchmark schema and required objects. |
| **Temporal** |  |  |  |  |  |  |
| Date scalar | 29.0485 μs | 19.0622 μs | -9,986 μs | -52,39% | :x: | Measures a representative scalar date/time expression. |
| Temporal current timestamp | 23.0070 μs | 20.1947 μs | -2,812 μs | -13,93% | :x: | CURRENT_TIMESTAMP / NOW / GETDATE / SYSTIMESTAMP benchmark. |
| Temporal DATEADD | 48.4240 μs | 21.7569 μs | -26,667 μs | -122,57% | :x: | DATEADD / DATE_ADD / TIMESTAMPADD cross-dialect benchmark. |
| Temporal NOW in ORDER BY | 116.1418 μs | 114.0636 μs | -2,078 μs | -1,82% | :x: | Sort/order benchmark involving current time expressions. |
| Temporal NOW in WHERE | 70.4613 μs | 110.3970 μs | 39,936 μs | 36,17% | :white_check_mark: | Predicate evaluation with current time function. |
| **Transactions** |  |  |  |  |  |  |
| Nested savepoint flow | 129.6346 μs | 129.4344 μs | -0,200 μs | -0,15% | :x: | Benchmark for nested savepoint orchestration in realistic transactional flows. |
| Release savepoint | 7.4962 μs | 30.0343 μs | 22,538 μs | 75,04% | :white_check_mark: | Benchmark for RELEASE SAVEPOINT handling. |
| Rollback to savepoint | 110.3203 μs | 132.1472 μs | 21,827 μs | 16,52% | :white_check_mark: | Benchmark for rollback-to-savepoint and snapshot restoration. |
| Savepoint create | 6.2344 μs | 27.5395 μs | 21,305 μs | 77,36% | :white_check_mark: | Benchmark for SAVEPOINT creation cost and transaction state tracking. |
| Transaction commit | 71.6532 μs | 90.9296 μs | 19,276 μs | 21,2% | :white_check_mark: | Measures transaction commit overhead for a small write workload. |
| Transaction rollback | 69.9534 μs | 147.0909 μs | 77,138 μs | 52,44% | :white_check_mark: | Measures transaction rollback overhead for a small write workload. |

Source files:
- ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Sqlite_DbSqlLikeMem_Benchmarks-report.html
- ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Sqlite_Native_Benchmarks-report.html

## DB2

| Feature | DbSqlLikeMem | Testcontainers | Diff | Percent | Result | Description |
|---|---:|---:|---:|---:|:---:|:---:|
| **AdvancedQuery** |  |  |  |  |  |  |
| Cross apply projection | pending | pending | - | - | - | Complex query benchmark using CROSS APPLY or LATERAL semantics. |
| CTE simple | 150.0041 μs | 640,185.1667 μs | 640.035,163 μs | 99,98% | :white_check_mark: | Backlog benchmark for common table expressions. |
| Distinct projection | pending | pending | - | - | - | Complex comparison benchmark for DISTINCT projection and deduplication. |
| Group by HAVING | pending | pending | - | - | - | Complex comparison benchmark for grouped aggregates with HAVING. |
| Merge basic | 142.0103 μs | 466,082.5667 μs | 465.940,556 μs | 99,97% | :white_check_mark: | Backlog benchmark for MERGE-based upsert flows. |
| Multi-join aggregate | pending | pending | - | - | - | Complex comparison benchmark for multi-join aggregate workloads. |
| Outer apply projection | pending | pending | - | - | - | Complex query benchmark using OUTER APPLY or LEFT LATERAL semantics. |
| Parse auto-dialect TOP/LIMIT/FETCH | 0.2039 μs | N/A | - | - | - | Parser benchmark for automatic pagination dialect adaptation. |
| Parse complex join | 0.3960 μs | N/A | - | - | - | Parser-focused benchmark for larger join trees and predicates. |
| Parse insert returning | 0.2335 μs | N/A | - | - | - | Parser benchmark for INSERT ... RETURNING flows. |
| Parse on conflict do update | 0.3765 μs | N/A | - | - | - | Parser benchmark for PostgreSQL/SQLite style UPSERT syntax handling. |
| Parse simple select | 0.1173 μs | N/A | - | - | - | Parser-focused benchmark to isolate simple SELECT parsing cost. |
| Partition pruning select | 265.5459 μs | N/A | - | - | - | Backlog benchmark for partition-pruned read paths. |
| Pivot count | N/A | N/A | - | - | - | Backlog benchmark for PIVOT/UNPIVOT style transformation. |
| Returning insert | 34.9839 μs | 440,228.6667 μs | 440.193,683 μs | 99,99% | :white_check_mark: | INSERT ... RETURNING / OUTPUT benchmark. |
| Returning update | 57.5645 μs | 406,440.6333 μs | 406.383,069 μs | 99,99% | :white_check_mark: | UPDATE ... RETURNING / OUTPUT benchmark. |
| Select correlated count | pending | pending | - | - | - | Complex comparison benchmark for correlated subquery aggregation. |
| Select EXISTS predicate | pending | pending | - | - | - | Complex comparison benchmark for EXISTS subqueries over users/orders datasets. |
| Select IN subquery | pending | pending | - | - | - | Complex query benchmark using an IN sub-select predicate. |
| Select scalar subquery | pending | pending | - | - | - | Complex query benchmark using a scalar sub-select. |
| UNION ALL projection | pending | pending | - | - | - | Complex comparison benchmark for UNION ALL projections. |
| Window LAG | 84.9633 μs | 754,787.6667 μs | 754.702,703 μs | 99,99% | :white_check_mark: | Backlog benchmark for LAG/analytic window processing. |
| Window ROW_NUMBER | 78.9677 μs | 668,880.9667 μs | 668.801,999 μs | 99,99% | :white_check_mark: | Backlog benchmark for ROW_NUMBER window function. |
| **Batch** |  |  |  |  |  |  |
| Batch insert 10 | 97.0355 μs | 513,951.0000 μs | 513.853,965 μs | 99,98% | :white_check_mark: | Multi-statement / runner-oriented batch insert scenario. |
| Batch insert 100 | 767.8137 μs | 547,370.8333 μs | 546.603,020 μs | 99,86% | :white_check_mark: | Multi-statement / runner-oriented batch insert 100 scenario. |
| Batch mixed read/write | 72.5663 μs | 570,718.1667 μs | 570.645,600 μs | 99,99% | :white_check_mark: | Mixed DML and query batch flow closer to real application scripts. |
| Batch non-query | 95.1294 μs | 505,140.4667 μs | 505.045,337 μs | 99,98% | :white_check_mark: | Benchmark for pure non-query batch execution. |
| Batch reader multi-result | 61.2605 μs | 523,020.4333 μs | 522.959,173 μs | 99,99% | :white_check_mark: | ExecuteReader and multi-result batch flow. |
| Batch scalar | 62.2416 μs | 491,315.6667 μs | 491.253,425 μs | 99,99% | :white_check_mark: | Multi-statement scalar pipeline benchmark. |
| Batch transaction control | 28.8063 μs | 355,916.5333 μs | 355.887,727 μs | 99,99% | :white_check_mark: | Batch flow with BEGIN/COMMIT/ROLLBACK or equivalent transaction control. |
| Insert batch 10 | 139.8479 μs | 535,663.2000 μs | 535.523,352 μs | 99,97% | :white_check_mark: | New benchmark for smaller batch size to complement InsertBatch100. |
| Insert batch 100 | 1,194.8340 μs | 835,382.4667 μs | 834.187,633 μs | 99,86% | :white_check_mark: | Measures the insertion of one hundred rows in a sequential batch workload. |
| Insert batch 100 parallel | 1,470.9454 μs | 641,188.6000 μs | 639.717,655 μs | 99,77% | :white_check_mark: | Priority benchmark to measure concurrent batch insert throughput. |
| Parse multi-statement batch | 0.4164 μs | N/A | - | - | - | Parser benchmark for multi-statement scripts and batch splitting. |
| Row count in batch | 48.6978 μs | 530,517.3333 μs | 530.468,636 μs | 99,99% | :white_check_mark: | Rowcount tracking across batch statements. |
| **Core** |  |  |  |  |  |  |
| Connection open | 2.0331 μs | 5,211.7385 μs | 5.209,705 μs | 99,96% | :white_check_mark: | Measures the overhead to create and open a fresh provider connection. |
| Delete by PK | 68.2998 μs | 707,416.5167 μs | 707.348,217 μs | 99,99% | :white_check_mark: | Measures deleting one row identified by primary key. |
| Insert single row | 38.7489 μs | 332,444.9000 μs | 332.406,151 μs | 99,99% | :white_check_mark: | Measures a single-row insert path end-to-end. |
| Row count after insert | 18.3347 μs | 499,660.2000 μs | 499.641,865 μs | 100% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-insert tracking. |
| Row count after select | 39.8699 μs | 420,891.1333 μs | 420.851,263 μs | 99,99% | :white_check_mark: | FOUND_ROWS()/rowcount-style post-select tracking. |
| Row count after update | 41.4332 μs | 666,563.4000 μs | 666.521,967 μs | 99,99% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-update tracking. |
| Select by PK | 33.8184 μs | 344,591.6333 μs | 344.557,815 μs | 99,99% | :white_check_mark: | Measures point lookup by primary key. |
| Select join | 87.3009 μs | 700,301.9333 μs | 700.214,632 μs | 99,99% | :white_check_mark: | Measures a representative joined read query across benchmark tables. |
| Sequence next value | 6.1178 μs | 47,475.0222 μs | 47.468,904 μs | 99,99% | :white_check_mark: | Measures obtaining the next value from a database sequence or equivalent. |
| Update by PK | 59.0426 μs | 332,390.9333 μs | 332.331,891 μs | 99,98% | :white_check_mark: | Measures updating one row identified by primary key. |
| Upsert | 157.0074 μs | 579,699.4667 μs | 579.542,459 μs | 99,97% | :white_check_mark: | Measures the provider-specific upsert path. |
| **Dialect** |  |  |  |  |  |  |
| Parse string aggregate within group | 0.2803 μs | N/A | - | - | - | Parser benchmark for ordered-set aggregate syntax. |
| String aggregate | 108.3029 μs | 488,622.2333 μs | 488.513,930 μs | 99,98% | :white_check_mark: | Measures provider string aggregation with default ordering/shape. |
| String aggregate custom separator | 93.3558 μs | 542,506.9000 μs | 542.413,544 μs | 99,98% | :white_check_mark: | Aggregate concatenation with custom separator benchmark. |
| String aggregate distinct | 117.8618 μs | 705,921.7667 μs | 705.803,905 μs | 99,98% | :white_check_mark: | DISTINCT aggregate concatenation benchmark. |
| String aggregate large group | 727.8031 μs | 787,607.8333 μs | 786.880,030 μs | 99,91% | :white_check_mark: | Large-group concatenation benchmark to stress aggregation engine. |
| String aggregate ordered | 108.4759 μs | 665,251.3000 μs | 665.142,824 μs | 99,98% | :white_check_mark: | Ordered STRING_AGG / GROUP_CONCAT / LISTAGG benchmark. |
| **Json** |  |  |  |  |  |  |
| JSON insert cast | 80.3473 μs | 7,027.5431 μs | 6.947,196 μs | 98,86% | :white_check_mark: | JSON insert/extract flow including type coercion and cast overhead. |
| JSON path read | 83.1529 μs | 7,805.8932 μs | 7.722,740 μs | 98,93% | :white_check_mark: | Path-oriented JSON extraction with nested traversal. |
| JSON scalar read | 77.0482 μs | 8,761.6667 μs | 8.684,619 μs | 99,12% | :white_check_mark: | JSON_VALUE / JSON_EXTRACT / operator-based scalar access. |
| Parse JSON extract | 0.2024 μs | N/A | - | - | - | Parser benchmark for JSON path extraction expressions. |
| **Setup** |  |  |  |  |  |  |
| Create schema | 12.8857 μs | 676,004.2333 μs | 675.991,348 μs | 100% | :white_check_mark: | Measures the cost to create the base benchmark schema and required objects. |
| **Temporal** |  |  |  |  |  |  |
| Date scalar | 86.0062 μs | 7,331.0203 μs | 7.245,014 μs | 98,83% | :white_check_mark: | Measures a representative scalar date/time expression. |
| Temporal current timestamp | 73.2166 μs | 6,299.0245 μs | 6.225,808 μs | 98,84% | :white_check_mark: | CURRENT_TIMESTAMP / NOW / GETDATE / SYSTIMESTAMP benchmark. |
| Temporal DATEADD | 76.1966 μs | 6,857.7427 μs | 6.781,546 μs | 98,89% | :white_check_mark: | DATEADD / DATE_ADD / TIMESTAMPADD cross-dialect benchmark. |
| Temporal NOW in ORDER BY | 50.5391 μs | 362,751.7333 μs | 362.701,194 μs | 99,99% | :white_check_mark: | Sort/order benchmark involving current time expressions. |
| Temporal NOW in WHERE | 38.4177 μs | 354,007.7667 μs | 353.969,349 μs | 99,99% | :white_check_mark: | Predicate evaluation with current time function. |
| **Transactions** |  |  |  |  |  |  |
| Nested savepoint flow | 138.8589 μs | 363,894.3667 μs | 363.755,508 μs | 99,96% | :white_check_mark: | Benchmark for nested savepoint orchestration in realistic transactional flows. |
| Release savepoint | 76.0438 μs | 8,110.9995 μs | 8.034,956 μs | 99,06% | :white_check_mark: | Benchmark for RELEASE SAVEPOINT handling. |
| Rollback to savepoint | 127.2221 μs | 374,353.7333 μs | 374.226,511 μs | 99,97% | :white_check_mark: | Benchmark for rollback-to-savepoint and snapshot restoration. |
| Savepoint create | 3.3014 μs | 6,754.0223 μs | 6.750,721 μs | 99,95% | :white_check_mark: | Benchmark for SAVEPOINT creation cost and transaction state tracking. |
| Transaction commit | 38.1913 μs | 364,172.2667 μs | 364.134,075 μs | 99,99% | :white_check_mark: | Measures transaction commit overhead for a small write workload. |
| Transaction rollback | 35.7428 μs | 353,205.1500 μs | 353.169,407 μs | 99,99% | :white_check_mark: | Measures transaction rollback overhead for a small write workload. |

Source files:
- ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Db2_DbSqlLikeMem_Benchmarks-report.html
- ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Db2_Testcontainers_Benchmarks-report.html

