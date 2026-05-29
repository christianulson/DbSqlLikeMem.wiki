# Performance matrix

> Gerado automaticamente a partir dos relatórios `*-report-github.md` do BenchmarkDotNet e do catálogo `benchmark-feature-map.json`.
> Percentual: valor positivo = app mais rápida; valor negativo = banco mais rápido.
> Ambiente: profile=full; runId=full-20260529015828031; jobId=Full; os=Microsoft Windows 10.0.26200; framework=net8.0; runtime=.NET 8.0.27; timestampUtc=2026-05-29T01:58:28.0881605+00:00

## MySQL

| Feature | Status | DbSqlLikeMem | Testcontainers | Diff | Percent | Result | Description |
|---|:---:|---:|---:|---:|---:|:---:|:---:|
| **AdvancedQuery** |  |  |  |  |  |  |  |
| Apply temporal composite | Active | 5.698,82 μs | N/A | - | - | - | Composite benchmark that combines CROSS APPLY, OUTER APPLY, and temporal joins. |
| Apply window temporal composite | Active | 8.218,53 μs | N/A | - | - | - | Composite benchmark that combines CROSS APPLY, OUTER APPLY, and window-temporal joins. |
| Batch returning insert | Deprecated | 2.349,23 μs | N/A | - | - | - | Alias benchmark for the batch insert returning flow. |
| BETWEEN predicate | Active | 677,55 μs | N/A | - | - | - | BETWEEN predicate benchmark over the seeded users table. |
| Cross apply projection | Active | 1.681,93 μs | 2.239,15 μs | 557,22 μs | 24,89% | :white_check_mark: | Complex query benchmark using CROSS APPLY or LATERAL semantics. |
| CTE materialized hint | Active | 8,72 μs | N/A | - | - | - | CTE query that uses a MATERIALIZED hint when the provider supports it. |
| CTE simple | Active | 591,64 μs | 3.552,98 μs | 2.961,34 μs | 83,35% | :white_check_mark: | Backlog benchmark for common table expressions. |
| Distinct LIKE order by ordinal matrix | Active | 857,67 μs | N/A | - | - | - | DISTINCT projection with a text filter ordered by ordinal position. |
| Distinct ON projection | Active | 5,02 μs | N/A | - | - | - | DISTINCT ON projection over users and orders. |
| Distinct order by ordinal matrix | Active | 600,12 μs | N/A | - | - | - | DISTINCT projection ordered by ordinal position. |
| Distinct projection | Active | 524,34 μs | 2.162,66 μs | 1.638,32 μs | 75,75% | :white_check_mark: | Complex query benchmark for DISTINCT projection paths. |
| Equal predicate | Active | 697,24 μs | N/A | - | - | - | Equality predicate benchmark over the seeded users table. |
| FOR JSON PATH projection | Active | 1,88 μs | N/A | - | - | - | Projection benchmark for FOR JSON PATH over the users table. |
| Greater-than-or-equal predicate | Active | 972,58 μs | N/A | - | - | - | Greater-than-or-equal predicate benchmark over the seeded users table. |
| Greater-than predicate | Active | 665,63 μs | N/A | - | - | - | Greater-than predicate benchmark over the seeded users table. |
| Group by HAVING | Active | 1.445,96 μs | 2.342,22 μs | 896,26 μs | 38,27% | :white_check_mark: | Complex query benchmark for GROUP BY ... HAVING. |
| Group by name having matrix | Active | 944,75 μs | N/A | - | - | - | Group users by Name with HAVING filtering. |
| Group by name initial matrix | Active | 3.220,15 μs | N/A | - | - | - | Group users by their initial letter and aggregate the counts. |
| Group by ordinal matrix | Active | 1.190,93 μs | N/A | - | - | - | Group users by ordinal position. |
| IN-list predicate | Active | 844,80 μs | N/A | - | - | - | IN-list predicate benchmark over the seeded users table. |
| Join cast null matrix | Active | 2.824,20 μs | N/A | - | - | - | Joined users-and-orders projection with casts and null handling. |
| Join cast text comparison matrix | Active | 3.343,48 μs | N/A | - | - | - | Joined users-and-orders projection with text casts and comparisons. |
| Join distinct case matrix | Active | 2.127,84 μs | N/A | - | - | - | Joined users-and-orders projection with DISTINCT counts and CASE expressions. |
| Join distinct HAVING matrix | Active | 2.882,78 μs | N/A | - | - | - | Joined users-and-orders projection with DISTINCT counts and HAVING filtering. |
| Join HAVING cast matrix | Active | 4.180,74 μs | N/A | - | - | - | Joined users-and-orders projection with HAVING filters and casts. |
| Join length numeric matrix | Active | 2.845,40 μs | N/A | - | - | - | Joined users-and-orders projection with text-length and numeric comparisons. |
| Join null aggregate matrix | Active | 3.682,70 μs | N/A | - | - | - | Joined users-and-orders projection with null-handling aggregates. |
| Join temporal matrix | Active | 2.415,80 μs | N/A | - | - | - | Joined temporal comparison matrix. |
| Join text case length matrix | Active | 3.208,88 μs | N/A | - | - | - | Joined users-and-orders projection with text-case, length, and aggregate comparisons. |
| Join typed expression matrix | Active | 3.366,45 μs | N/A | - | - | - | Joined users-and-orders projection with typed expressions and aggregates. |
| Join window aggregate temporal matrix | Active | 4.479,40 μs | N/A | - | - | - | Joined window, aggregate, and temporal matrix. |
| Join window matrix | Active | 1.827,35 μs | N/A | - | - | - | Joined window-function matrix. |
| Join window temporal matrix | Active | 2.315,20 μs | N/A | - | - | - | Joined window-function matrix with temporal comparisons. |
| Less-than-or-equal predicate | Active | 646,34 μs | N/A | - | - | - | Less-than-or-equal predicate benchmark over the seeded users table. |
| Less-than predicate | Active | 856,43 μs | N/A | - | - | - | Less-than predicate benchmark over the seeded users table. |
| LIKE predicate | Active | 908,55 μs | N/A | - | - | - | LIKE predicate benchmark over the seeded users table. |
| Merge basic | Deprecated | 2.115,53 μs | 172.786,44 μs | 170.670,92 μs | 98,78% | :white_check_mark: | Provider-specific alias for the upsert path. |
| Merge insert then update | Active | 5,45 μs | N/A | - | - | - | Insert a row with merge and then update the same row with a second merge. |
| Multi-join aggregate | Active | 1.355,94 μs | 1.766,72 μs | 410,78 μs | 23,25% | :white_check_mark: | Complex query benchmark for repeated joins with aggregate cardinality. |
| Name pagination matrix | Active | 1.188,90 μs | N/A | - | - | - | Paginate a seeded users table ordered by Name. |
| Not equal predicate | Active | 978,56 μs | N/A | - | - | - | Not-equal predicate benchmark over the seeded users table. |
| NOT IN subquery NULL | Active | 1.767,53 μs | N/A | - | - | - | NOT IN subquery benchmark with a NULL branch. |
| NOT LIKE predicate | Active | 745,65 μs | N/A | - | - | - | NOT LIKE predicate benchmark over the seeded users table. |
| Order by Name descending matrix | Active | 566,19 μs | N/A | - | - | - | Order the seeded users table by Name in descending order. |
| Order by Name matrix | Active | 559,15 μs | N/A | - | - | - | Order the seeded users table by Name. |
| Order by ordinal matrix | Active | 667,78 μs | N/A | - | - | - | Order the seeded users table by ordinal position. |
| Outer apply projection | Active | 1.584,10 μs | 2.195,78 μs | 611,68 μs | 27,86% | :white_check_mark: | Complex query benchmark using OUTER APPLY or LEFT LATERAL semantics. |
| Paged name projection | Active | 561,18 μs | 1.702,04 μs | 1.140,86 μs | 67,03% | :white_check_mark: | Complex query benchmark for ordered pagination across dialects. |
| Parse auto-dialect TOP/LIMIT/FETCH | Active | 11,41 μs | 12,40 μs | 0,99 μs | 7,98% | :white_check_mark: | Parser benchmark for automatic pagination dialect adaptation. |
| Parse complex join | Active | 12,76 μs | 17,08 μs | 4,32 μs | 25,29% | :white_check_mark: | Parser-focused benchmark for larger join trees and predicates. |
| Parse insert returning | Active | 20,30 μs | 13,74 μs | -6,56 μs | -47,74% | :x: | Parser benchmark for INSERT ... RETURNING flows. |
| Parse on conflict do update | Active | 14,10 μs | 15,30 μs | 1,20 μs | 7,84% | :white_check_mark: | Parser benchmark for PostgreSQL/SQLite style UPSERT syntax handling. |
| Parse simple select | Active | 11,00 μs | 13,15 μs | 2,15 μs | 16,35% | :white_check_mark: | Parser-focused benchmark to isolate simple SELECT parsing cost. |
| Partition pruning select | Active | 661,30 μs | 2.216,50 μs | 1.555,20 μs | 70,16% | :white_check_mark: | Backlog benchmark for partition-pruned read paths. |
| Pivot count | Active | 735,38 μs | 3.303,85 μs | 2.568,47 μs | 77,74% | :white_check_mark: | Backlog benchmark for PIVOT/UNPIVOT style transformation. |
| Relational composite | Active | 17.353,63 μs | N/A | - | - | - | Composite benchmark that chains the core relational query flows. |
| Returning insert | Active | 1.840,55 μs | 146.753,94 μs | 144.913,39 μs | 98,75% | :white_check_mark: | MariaDB-specific INSERT RETURNING benchmark; other providers fall back to a plain insert path. |
| Returning update | Deprecated | 3.557,99 μs | 170.224,24 μs | 166.666,25 μs | 97,91% | :white_check_mark: | Provider-specific alias for a plain update/readback path when RETURNING or OUTPUT is unavailable. |
| Apply projection | Active | 2.626,75 μs | N/A | - | - | - | Combined CROSS APPLY and OUTER APPLY projection benchmark. |
| Select BETWEEN LIKE ORDER BY | Active | 948,63 μs | 1.871,18 μs | 922,55 μs | 49,3% | :white_check_mark: | Combined predicate and ordering benchmark using BETWEEN, LIKE, and ORDER BY. |
| Select correlated count | Active | 2.032,28 μs | 2.824,80 μs | 792,53 μs | 28,06% | :white_check_mark: | Complex query benchmark using a correlated COUNT subquery in a predicate. |
| Select EXISTS predicate | Active | 1.134,59 μs | 1.905,41 μs | 770,82 μs | 40,45% | :white_check_mark: | Complex query benchmark using EXISTS with a correlated subquery. |
| Select IN subquery | Active | 1.093,12 μs | 1.757,93 μs | 664,81 μs | 37,82% | :white_check_mark: | Complex query benchmark using an IN sub-select predicate. |
| Select LEFT JOIN anti-join | Active | 1.038,24 μs | 2.461,88 μs | 1.423,64 μs | 57,83% | :white_check_mark: | Complex query benchmark using LEFT JOIN ... IS NULL anti-join semantics. |
| Select NOT EXISTS predicate | Active | 1.198,45 μs | 1.849,55 μs | 651,10 μs | 35,2% | :white_check_mark: | Complex query benchmark using NOT EXISTS with a correlated subquery. |
| Select NOT IN subquery | Active | 1.068,60 μs | 2.461,92 μs | 1.393,32 μs | 56,59% | :white_check_mark: | Complex query benchmark using a NOT IN sub-select predicate. |
| Range and pivot | Active | 3.653,45 μs | N/A | - | - | - | Combined range filtering and pivot-style aggregation benchmark. |
| Select scalar CASE matrix | Active | 2.639,28 μs | 2.712,20 μs | 72,92 μs | 2,69% | :white_check_mark: | Complex query benchmark combining scalar subqueries and CASE expressions. |
| Select scalar subquery | Active | 1.104,22 μs | 1.686,93 μs | 582,70 μs | 34,54% | :white_check_mark: | Complex query benchmark using a scalar sub-select. |
| Scalar subquery CASE matrix | Active | 2.796,08 μs | N/A | - | - | - | Scalar subquery CASE matrix benchmark. |
| Window functions | Active | 1.923,90 μs | N/A | - | - | - | Combined row-number, lag, and lead benchmark. |
| STRING_SPLIT projection | Active | 6,17 μs | N/A | - | - | - | Projection benchmark for STRING_SPLIT over a user email column. |
| UNION ALL projection | Active | 1.024,47 μs | 2.213,10 μs | 1.188,63 μs | 53,71% | :white_check_mark: | Complex query benchmark for UNION ALL over compatible projections. |
| UNION projection | Active | 1.174,46 μs | 1.875,08 μs | 700,62 μs | 37,36% | :white_check_mark: | Complex query benchmark for UNION over compatible projections. |
| Upsert insert then update | Active | 5.314,84 μs | N/A | - | - | - | Insert a row with upsert and then update the same row with a second upsert. |
| Window FIRST_VALUE and LAST_VALUE | Active | 1.264,05 μs | 273,08 μs | -990,97 μs | -362,89% | :x: | Backlog benchmark for first/last value window functions. |
| Window LAG | Active | 849,11 μs | 2.587,56 μs | 1.738,45 μs | 67,18% | :white_check_mark: | Backlog benchmark for LAG/analytic window processing. |
| Window LEAD | Active | 1.277,65 μs | 1.877,05 μs | 599,40 μs | 31,93% | :white_check_mark: | Backlog benchmark for LEAD/analytic window processing. |
| Window NTH_VALUE | Active | 1.351,11 μs | 182,25 μs | -1.168,86 μs | -641,35% | :x: | Backlog benchmark for NTH_VALUE window function. |
| Window NTILE | Active | 929,27 μs | 193,86 μs | -735,41 μs | -379,35% | :x: | Backlog benchmark for NTILE distribution windows. |
| Window PERCENT_RANK and CUME_DIST | Active | 1.791,45 μs | 245,34 μs | -1.546,11 μs | -630,19% | :x: | Backlog benchmark for percentile distribution windows. |
| Window RANK and DENSE_RANK | Active | 1.949,80 μs | 233,75 μs | -1.716,05 μs | -734,14% | :x: | Backlog benchmark for ranking window functions. |
| Window ROW_NUMBER | Active | 740,38 μs | 1.861,95 μs | 1.121,58 μs | 60,24% | :white_check_mark: | Backlog benchmark for ROW_NUMBER window function. |
| **Batch** |  |  |  |  |  |  |  |
| Batch insert 10 | Active | 2.211,03 μs | 135.434,98 μs | 133.223,96 μs | 98,37% | :white_check_mark: | Multi-statement / runner-oriented batch insert scenario. |
| Batch insert 100 | Active | 11.682,25 μs | 162.793,26 μs | 151.111,01 μs | 92,82% | :white_check_mark: | Multi-statement / runner-oriented batch insert 100 scenario. |
| Batch mixed read/write | Active | 2.708,38 μs | 146.210,45 μs | 143.502,07 μs | 98,15% | :white_check_mark: | Mixed DML and query batch flow closer to real application scripts. |
| Batch non-query | Active | 2.262,16 μs | 163.141,54 μs | 160.879,38 μs | 98,61% | :white_check_mark: | Benchmark for pure non-query batch execution. |
| Batch reader multi-result | Active | 2.149,43 μs | 151.922,70 μs | 149.773,28 μs | 98,59% | :white_check_mark: | ExecuteReader and multi-result batch flow. |
| Batch row count in batch | Deprecated | 2.065,23 μs | N/A | - | - | - | Alias benchmark for the batched row-count flow. |
| Batch scalar | Active | 3.619,66 μs | 150.777,62 μs | 147.157,96 μs | 97,6% | :white_check_mark: | Multi-statement scalar pipeline benchmark. |
| Batch transaction control | Active | 1.599,50 μs | 133.732,70 μs | 132.133,20 μs | 98,8% | :white_check_mark: | Batch flow with BEGIN/COMMIT/ROLLBACK or equivalent transaction control. |
| Insert batch 10 | Active | 3.427,30 μs | 242.030,24 μs | 238.602,94 μs | 98,58% | :white_check_mark: | New benchmark for smaller batch size to complement InsertBatch100. |
| Insert batch 100 | Active | 20.021,28 μs | 1.487.936,93 μs | 1.467.915,65 μs | 98,65% | :white_check_mark: |  |
| Insert batch 100 parallel | Active | 23.397,28 μs | 466.195,12 μs | 442.797,85 μs | 94,98% | :white_check_mark: | Priority benchmark to measure concurrent batch insert throughput. |
| Parse multi-statement batch | Active | 15,02 μs | 10,65 μs | -4,37 μs | -41,03% | :x: | Parser benchmark for multi-statement scripts and batch splitting. |
| Row count in batch | Active | 1.802,18 μs | 157.209,80 μs | 155.407,63 μs | 98,85% | :white_check_mark: | Rowcount tracking across batch statements. |
| **Core** |  |  |  |  |  |  |  |
| All rows count | Active | 756,58 μs | N/A | - | - | - | Count the rows returned by a select over the seeded users table. |
| All rows snapshot | Active | 701,06 μs | N/A | - | - | - | Capture the ordered Name snapshot returned by a select over the seeded users table. |
| Check constraints invalid insert | Active | 1.685,80 μs | N/A | - | - | - | Attempt an insert that violates a CHECK constraint. |
| Check constraints invalid update | Active | 3.094,00 μs | N/A | - | - | - | Attempt an update that violates a CHECK constraint. |
| Check constraints valid insert | Active | 3.080,28 μs | N/A | - | - | - | Insert a row that satisfies the configured CHECK constraints. |
| Connection open | Active | 71,68 μs | 18.660,56 μs | 18.588,88 μs | 99,62% | :white_check_mark: |  |
| Delete by PK | Active | 2.099,00 μs | 206.646,10 μs | 204.547,10 μs | 98,98% | :white_check_mark: |  |
| Insert custom start id | Active | 3.305,10 μs | 158.645,34 μs | 155.340,24 μs | 97,92% | :white_check_mark: | Insert rows starting from a custom id. |
| Insert default columns | Active | 2.437,64 μs | N/A | - | - | - | Insert a row while omitting the default-backed columns. |
| Insert NOT NULL without default | Active | 799,13 μs | N/A | - | - | - | Attempt an insert that omits a required NOT NULL column. |
| Insert nullable columns | Active | 1.698,89 μs | N/A | - | - | - | Insert a row while omitting nullable columns. |
| Insert single row | Active | 2.031,52 μs | 138.312,22 μs | 136.280,70 μs | 98,53% | :white_check_mark: |  |
| Parameter date and currency matrix | Active | 2.682,10 μs | 114.168,48 μs | 111.486,38 μs | 97,65% | :white_check_mark: | Benchmark for typed parameter projection across date and currency values. |
| Parameter insert null round trip | Active | 3.299,00 μs | N/A | - | - | - | Benchmark for inserting nullable typed parameters and reading them back. |
| Parameter insert round trip | Active | 5.282,70 μs | N/A | - | - | - | Benchmark for inserting rows with typed parameters and reading them back. |
| Parameter insert single | Active | 2.468,15 μs | 171.920,15 μs | 169.452,00 μs | 98,56% | :white_check_mark: | Benchmark for binding parameters in a single-row INSERT. |
| Parameter projection | Active | 2.432,41 μs | 149.702,83 μs | 147.270,42 μs | 98,38% | :white_check_mark: | Benchmark for binding a broad set of parameter types in a scalar projection. |
| Parameter round trip matrix | Active | 3.937,19 μs | 141.405,55 μs | 137.468,36 μs | 97,22% | :white_check_mark: | Benchmark for a typed insert/select round trip over user columns. |
| Parameter select by id | Active | 668,09 μs | 976,80 μs | 308,71 μs | 31,6% | :white_check_mark: | Benchmark for a parameterized lookup by id over a seeded users table. |
| Parameter select by name | Active | 747,17 μs | 2.744,70 μs | 1.997,53 μs | 72,78% | :white_check_mark: | Benchmark for a parameterized lookup by name over a seeded users table. |
| Parameter type matrix | Active | 2.491,34 μs | 133.766,08 μs | 131.274,74 μs | 98,14% | :white_check_mark: | Benchmark for typed parameter projection across text, numeric, temporal, GUID, and binary values. |
| Parameter update/delete round trip | Active | 2.949,56 μs | N/A | - | - | - | Parameterized update and delete round trip over the users table. |
| Row count after insert | Active | 1.618,52 μs | 141.343,86 μs | 139.725,34 μs | 98,85% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-insert tracking. |
| Row count after select | Active | 313,60 μs | 2.460,20 μs | 2.146,60 μs | 87,25% | :white_check_mark: | FOUND_ROWS()/rowcount-style post-select tracking. |
| Row count after update | Active | 2.245,98 μs | 172.932,44 μs | 170.686,46 μs | 98,7% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-update tracking. |
| Select by PK | Active | 480,66 μs | 2.636,28 μs | 2.155,62 μs | 81,77% | :white_check_mark: |  |
| Select join | Active | 873,16 μs | 2.216,20 μs | 1.343,04 μs | 60,6% | :white_check_mark: |  |
| Join count | Active | 939,90 μs | N/A | - | - | - | Count the joined rows returned by the users and orders join. |
| Sequence CASE/WHERE matrix | Active | pending | N/A | - | - | - | Evaluate sequence values inside CASE and WHERE predicates. |
| Sequence current value | Active | pending | N/A | - | - | - | Read the current value from a database sequence after consumption. |
| Sequence expression filter | Active | pending | N/A | - | - | - | Use a sequence expression inside a filtered query. |
| Sequence insert expression | Active | pending | N/A | - | - | - | Insert rows using a sequence expression inside VALUES. |
| Sequence insert round-trip | Active | pending | N/A | - | - | - | Insert rows using sequence-generated keys and read them back. |
| Sequence join aggregate | Active | pending | N/A | - | - | - | Join sequence-driven rows and aggregate the results. |
| Sequence next value | Active | pending | N/A | - | - | - |  |
| Sequence select projection | Active | pending | N/A | - | - | - | Project the next sequence value in a SELECT query. |
| Sequence temporal matrix | Active | pending | N/A | - | - | - | Combine sequence values with temporal expressions. |
| Stored procedure call | Active | 386,06 μs | 6,78 μs | -379,28 μs | -5594,1% | :x: | Benchmark for calling a registered stored procedure in the mock runtime. |
| Typed field and function blend | Active | 7.889,53 μs | 186.546,19 μs | 178.656,67 μs | 95,77% | :white_check_mark: | Typed inserts followed by common scalar functions over numeric, text, and temporal columns. |
| Typed field calculation matrix | Active | 6.779,80 μs | 169.880,00 μs | 163.100,20 μs | 96,01% | :white_check_mark: | Large projection query over typed columns with casts, arithmetic, and predicates. |
| Typed field cast calculation matrix | Active | 7.576,06 μs | 161.982,12 μs | 154.406,06 μs | 95,32% | :white_check_mark: | Typed inserts followed by casts, arithmetic, and boolean-style calculations. |
| Typed field compound predicate matrix | Active | 3.077,58 μs | 157.097,92 μs | 154.020,35 μs | 98,04% | :white_check_mark: | Typed inserts followed by a compound predicate count over text and null checks. |
| Typed field function matrix | Active | 5.813,95 μs | 177.815,56 μs | 172.001,61 μs | 96,73% | :white_check_mark: | Large projection query over typed columns with common SQL functions. |
| Typed field null comparison matrix | Active | 6.745,11 μs | 173.181,00 μs | 166.435,89 μs | 96,11% | :white_check_mark: | Typed inserts followed by null-handling and comparison predicates. |
| Typed field predicate matrix | Active | 5.786,24 μs | 162.910,67 μs | 157.124,43 μs | 96,45% | :white_check_mark: | Typed inserts followed by LIKE, BETWEEN, and null predicates. |
| Typed field storage matrix | Active | 5.802,25 μs | 190.363,83 μs | 184.561,58 μs | 96,95% | :white_check_mark: | Insert and read back a wide typed column matrix with boundary values. |
| Typed field text case matrix | Active | 6.092,88 μs | 175.152,51 μs | 169.059,63 μs | 96,52% | :white_check_mark: | Typed inserts followed by case conversion, trimming, and text predicates. |
| Typed field text length matrix | Active | 6.423,90 μs | 167.428,83 μs | 161.004,93 μs | 96,16% | :white_check_mark: | Typed inserts followed by text length, trim, and comparison projections. |
| Update by PK | Active | 2.524,80 μs | 168.802,13 μs | 166.277,33 μs | 98,5% | :white_check_mark: |  |
| Update/delete round trip | Active | 2.986,22 μs | 201.352,70 μs | 198.366,48 μs | 98,52% | :white_check_mark: | Update one row and delete another row in a single benchmark flow. |
| Upsert | Active | 2.869,94 μs | 156.907,40 μs | 154.037,46 μs | 98,17% | :white_check_mark: |  |
| **Dialect** |  |  |  |  |  |  |  |
| APPROX_COUNT_DISTINCT | Active | 357,02 μs | N/A | - | - | - | Benchmark for APPROX_COUNT_DISTINCT. |
| Compression | Active | 357,60 μs | N/A | - | - | - | Benchmark for COMPRESS and DECOMPRESS. |
| DB2 alias math | Active | 4,93 μs | N/A | - | - | - | Benchmark for ABSVAL, MOD, TRUNC, and TRUNCATE. |
| Execute block SQLSTATE 23000 | Active | N/A | N/A | - | - | - | Firebird EXECUTE BLOCK benchmark that traps SQLSTATE 23000. |
| Firebird alias math | Active | 6,84 μs | N/A | - | - | - | Benchmark for ABSVAL, BIN, COSH, SINH, TANH, and TRUNC. |
| FORMAT | Active | 6,78 μs | N/A | - | - | - | Benchmark for FORMAT. |
| FORMATMESSAGE | Active | 9,29 μs | N/A | - | - | - | Benchmark for FORMATMESSAGE. |
| Greatest/least/mod | Active | 4,31 μs | N/A | - | - | - | Benchmark for GREATEST, LEAST, and MOD. |
| ISJSON | Active | 5,57 μs | N/A | - | - | - | Benchmark for ISJSON. |
| Math COT | Active | 354,80 μs | N/A | - | - | - | Benchmark for COT and related inverse-trigonometric math. |
| Math functions | Active | 2.293,83 μs | N/A | - | - | - | Benchmark for ABS, CEIL/CEILING, DEGREES, FLOOR, LN/LOG10, POWER, RADIANS, ROUND, SIGN, SQRT, and SQUARE. |
| Math LOG2 | Active | 389,22 μs | N/A | - | - | - | Benchmark for LOG2. |
| Math LOG base | Active | 393,28 μs | N/A | - | - | - | Benchmark for an explicit-base LOG function. |
| Math PI | Active | 503,69 μs | N/A | - | - | - | Benchmark for PI. |
| Math RAND | Active | 394,85 μs | N/A | - | - | - | Benchmark for RAND. |
| Math remainder | Active | 5,41 μs | N/A | - | - | - | Benchmark for REMAINDER or MOD-style math operations. |
| Math transcendental functions | Active | 1.221,25 μs | N/A | - | - | - | Benchmark for ACOS, ASIN, ATAN, ATAN2, COS, EXP, SIN, and TAN. |
| Math TRUNC | Active | 4,52 μs | N/A | - | - | - | Benchmark for TRUNC and optional scale variants. |
| MySQL utility math | Active | 1.765,46 μs | N/A | - | - | - | Benchmark for BIN, GREATEST, LEAST, LOG2, MOD, POW, and TRUNCATE. |
| Parse family | Active | 295,94 μs | N/A | - | - | - | Benchmark for PARSE, TRY_CONVERT, and TRY_PARSE. |
| Parse string aggregate within group | Active | 12,19 μs | 15,15 μs | 2,96 μs | 19,54% | :white_check_mark: | Parser benchmark for ordered-set aggregate syntax. |
| Percentile aggregate functions | Active | 6,50 μs | N/A | - | - | - | Benchmark for PERCENTILE_CONT and PERCENTILE_DISC. |
| SCOPE_IDENTITY | Active | 291,93 μs | N/A | - | - | - | Benchmark for SCOPE_IDENTITY. |
| SOUNDEX | Active | 291,04 μs | N/A | - | - | - | Benchmark for SOUNDEX and DIFFERENCE. |
| SQL Server aggregate functions | Active | 323,43 μs | N/A | - | - | - | Benchmark for SQL Server aggregate scalar functions. |
| SQL Server context functions | Active | 319,12 μs | N/A | - | - | - | Benchmark for SQL Server context scalar functions. |
| SQL Server metadata functions | Active | 249,80 μs | N/A | - | - | - | Benchmark for SQL Server metadata scalar functions. |
| SQL Server session functions | Active | 551,13 μs | N/A | - | - | - | Benchmark for SQL Server session scalar functions. |
| SQL Server special functions | Active | 292,63 μs | N/A | - | - | - | Benchmark for SQL Server special scalar functions. |
| SQL Server system functions | Active | 425,24 μs | N/A | - | - | - | Benchmark for SQL Server system scalar functions. |
| SQL Server transaction state functions | Active | 319,05 μs | N/A | - | - | - | Benchmark for SQL Server transaction-state scalar functions. |
| String aggregate | Active | 718,34 μs | 2.218,89 μs | 1.500,55 μs | 67,63% | :white_check_mark: |  |
| String aggregate custom separator | Active | 648,36 μs | 1.406,94 μs | 758,58 μs | 53,92% | :white_check_mark: | Aggregate concatenation with custom separator benchmark. |
| String aggregate distinct | Active | 932,12 μs | 2.120,00 μs | 1.187,88 μs | 56,03% | :white_check_mark: | DISTINCT aggregate concatenation benchmark. |
| String aggregate group case matrix | Active | 2.829,38 μs | N/A | - | - | - | Grouped string aggregation matrix with CASE and COALESCE. |
| String aggregate large group | Active | 606,33 μs | 1.310,47 μs | 704,15 μs | 53,73% | :white_check_mark: | Large-group concatenation benchmark to stress aggregation engine. |
| String aggregate ordered | Active | 1.025,43 μs | 1.631,46 μs | 606,03 μs | 37,15% | :white_check_mark: | Ordered STRING_AGG / GROUP_CONCAT / LISTAGG benchmark. |
| String aggregate summary matrix | Active | 1.562,03 μs | N/A | - | - | - | Summary matrix combining ordered concatenation and row-count checks. |
| String aggregation group case matrix | Active | 4.211,92 μs | N/A | - | - | - | Alias benchmark for the grouped string aggregation matrix. |
| String aggregation summary matrix | Deprecated | 1.540,35 μs | N/A | - | - | - | Alias benchmark for the string aggregation summary matrix. |
| String aggregation variants | Active | 4.487,22 μs | N/A | - | - | - | Composite benchmark for the plain, ordered, distinct, custom-separator, and large-group string aggregation flows. |
| String basic functions | Active | 305,20 μs | N/A | - | - | - | Benchmark for LEN, LTRIM, RTRIM, and UNICODE. |
| STRING_ESCAPE | Active | 8,63 μs | N/A | - | - | - | Benchmark for STRING_ESCAPE. |
| SQL Server string metadata functions | Active | 433,20 μs | N/A | - | - | - | Benchmark for PARSENAME, QUOTENAME, and STR. |
| SQL Server string utility functions | Active | 304,11 μs | N/A | - | - | - | Benchmark for ASCII, CHARINDEX, BINARY_CHECKSUM, CHECKSUM, REPLICATE, REVERSE, SPACE, and STUFF. |
| TRANSLATE | Active | 9,38 μs | N/A | - | - | - | Benchmark for TRANSLATE. |
| **Json** |  |  |  |  |  |  |  |
| JSON each from array | Active | 5,90 μs | N/A | - | - | - | Read rows from json_each over a JSON array. |
| JSON each from object | Active | 6,58 μs | N/A | - | - | - | Read rows from json_each over a JSON object. |
| JSON insert cast | Active | 520,52 μs | 1.117,90 μs | 597,38 μs | 53,44% | :white_check_mark: | JSON insert/extract flow including type coercion and cast overhead. |
| JSON insert cast returns null | Active | 354,42 μs | N/A | - | - | - | Alias benchmark for the JSON insert/cast flow when the provider returns null. |
| JSON missing path read | Active | 532,22 μs | N/A | - | - | - | Path-oriented JSON extraction when the target path is absent. |
| JSON missing path returns null | Deprecated | 681,46 μs | N/A | - | - | - | Alias benchmark for a missing JSON path that returns null. |
| JSON_MODIFY replace | Active | 6,35 μs | N/A | - | - | - | Replace a nested JSON value with JSON_MODIFY. |
| JSON path read | Active | 290,20 μs | 1.243,18 μs | 952,97 μs | 76,66% | :white_check_mark: | Path-oriented JSON extraction with nested traversal. |
| JSON_QUERY root fragment | Active | 6,11 μs | N/A | - | - | - | Read a raw root fragment with JSON_QUERY. |
| JSON scalar read | Active | 324,95 μs | 1.184,83 μs | 859,88 μs | 72,57% | :white_check_mark: | JSON_VALUE / JSON_EXTRACT / operator-based scalar access. |
| JSON tree structure | Active | 4,63 μs | N/A | - | - | - | Read rows from json_tree over JSON. |
| JSON typed field matrix | Active | 6.924,39 μs | 153.046,30 μs | 146.121,91 μs | 95,48% | :white_check_mark: | Large projection query over JSON profile columns and typed fields. |
| OPENJSON array | Active | 4,53 μs | N/A | - | - | - | Read rows from OPENJSON over a JSON array. |
| Parse JSON extract | Active | 13,30 μs | 13,67 μs | 0,37 μs | 2,71% | :white_check_mark: | Parser benchmark for JSON path extraction expressions. |
| **Setup** |  |  |  |  |  |  |  |
| Create schema | Active | 1.035,05 μs | 129.411,25 μs | 128.376,20 μs | 99,2% | :white_check_mark: |  |
| Create table | Active | N/A | N/A | - | - | - | Create the benchmark users table. |
| Create table with FK | Active | 1.840,46 μs | 270.250,91 μs | 268.410,45 μs | 99,32% | :white_check_mark: | Create the benchmark users and orders tables with a foreign-key relationship. |
| Create table with FK insert | Active | 1.574,06 μs | 279.096,05 μs | 277.521,99 μs | 99,44% | :white_check_mark: | Create the foreign-key tables and insert a referenced row. |
| Drop table | Active | 1.141,71 μs | 130.589,92 μs | 129.448,21 μs | 99,13% | :white_check_mark: | Drop the benchmark users table created by the DDL workflow. |
| Insert in table with FK | Deprecated | 1.637,28 μs | N/A | - | - | - | Alias benchmark for the foreign-key table insert flow. |
| **Temporal** |  |  |  |  |  |  |  |
| Date scalar | Active | 172,68 μs | 1.200,05 μs | 1.027,37 μs | 85,61% | :white_check_mark: |  |
| Scalar temporal matrix | Active | 924,04 μs | N/A | - | - | - | Composite benchmark for date scalar, current timestamp, DATEADD, and current-time predicate/order flows. |
| Temporal arithmetic matrix | Active | 4.474,50 μs | 168.686,03 μs | 164.211,53 μs | 97,35% | :white_check_mark: | Large projection query over temporal arithmetic and fallback logic. |
| Temporal comparison matrix | Active | 5.316,88 μs | 160.925,27 μs | 155.608,39 μs | 96,7% | :white_check_mark: | Large projection query over temporal comparisons and fallback logic. |
| Temporal current timestamp | Active | 188,99 μs | 1.832,18 μs | 1.643,19 μs | 89,68% | :white_check_mark: | CURRENT_TIMESTAMP / NOW / GETDATE / SYSTIMESTAMP benchmark. |
| Temporal DATEADD | Active | 543,92 μs | 2.196,08 μs | 1.652,16 μs | 75,23% | :white_check_mark: | DATEADD / DATE_ADD / TIMESTAMPADD cross-dialect benchmark. |
| Temporal DATEDIFF_BIG | Active | 4,32 μs | N/A | - | - | - | DATEDIFF_BIG benchmark for large-span differences. |
| Temporal DATETRUNC | Active | 3,30 μs | N/A | - | - | - | DATETRUNC benchmark for SQL Server-compatible providers. |
| Temporal EOMONTH | Active | 5,26 μs | N/A | - | - | - | EOMONTH benchmark for month-end calculation. |
| Temporal field matrix | Active | 5.833,93 μs | 168.889,44 μs | 163.055,52 μs | 96,55% | :white_check_mark: | Large projection query over temporal columns and typed fields. |
| Temporal FROMPARTS | Active | 4,99 μs | N/A | - | - | - | DATEFROMPARTS, DATETIMEFROMPARTS, and related constructor benchmark. |
| Temporal NOW in ORDER BY | Active | 547,45 μs | 1.848,78 μs | 1.301,33 μs | 70,39% | :white_check_mark: | Sort/order benchmark involving current time expressions. |
| Temporal NOW in WHERE | Active | 243,10 μs | 2.499,63 μs | 2.256,53 μs | 90,27% | :white_check_mark: | Predicate evaluation with current time function. |
| Temporal time zone offset | Active | 5,35 μs | N/A | - | - | - | DATEPART, DATENAME, TODATETIMEOFFSET, and SWITCHOFFSET benchmark. |
| **Transactions** |  |  |  |  |  |  |  |
| Nested savepoint flow | Active | 2.788,49 μs | 154.372,40 μs | 151.583,91 μs | 98,19% | :white_check_mark: | Benchmark for nested savepoint orchestration in realistic transactional flows. |
| Parameter transaction commit | Active | 4.922,96 μs | 158.997,54 μs | 154.074,58 μs | 96,9% | :white_check_mark: | Commit typed parameter inserts inside a transaction. |
| Parameter transaction rollback | Active | 3.035,92 μs | 138.482,53 μs | 135.446,61 μs | 97,81% | :white_check_mark: | Roll back typed parameter inserts inside a transaction. |
| Release savepoint | Active | 96,68 μs | 6.079,62 μs | 5.982,95 μs | 98,41% | :white_check_mark: | Benchmark for RELEASE SAVEPOINT handling. |
| Rollback to savepoint | Active | 2.402,11 μs | 188.844,36 μs | 186.442,25 μs | 98,73% | :white_check_mark: | Benchmark for rollback-to-savepoint and snapshot restoration. |
| Savepoint create | Active | 76,62 μs | 4.383,54 μs | 4.306,92 μs | 98,25% | :white_check_mark: | Benchmark for SAVEPOINT creation cost and transaction state tracking. |
| Transactional update/delete commit | Active | 2.835,46 μs | 178.673,23 μs | 175.837,77 μs | 98,41% | :white_check_mark: | Commit an update/delete workflow inside one transaction. |
| Transaction commit | Active | 2.370,22 μs | 133.024,90 μs | 130.654,68 μs | 98,22% | :white_check_mark: |  |
| Transaction rollback | Active | 1.868,64 μs | 136.210,97 μs | 134.342,33 μs | 98,63% | :white_check_mark: |  |

Source files:
- ./../../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.MySql_DbSqlLikeMem_Benchmarks-report.html
- ./../../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.MySql_Testcontainers_Benchmarks-report.html

## MariaDB

| Feature | Status | DbSqlLikeMem | Testcontainers | Diff | Percent | Result | Description |
|---|:---:|---:|---:|---:|---:|:---:|:---:|
| **AdvancedQuery** |  |  |  |  |  |  |  |
| Apply temporal composite | Active | 4.493,80 μs | N/A | - | - | - | Composite benchmark that combines CROSS APPLY, OUTER APPLY, and temporal joins. |
| Apply window temporal composite | Active | 6.866,82 μs | N/A | - | - | - | Composite benchmark that combines CROSS APPLY, OUTER APPLY, and window-temporal joins. |
| Batch returning insert | Deprecated | 1.577,42 μs | N/A | - | - | - | Alias benchmark for the batch insert returning flow. |
| BETWEEN predicate | Active | 660,97 μs | N/A | - | - | - | BETWEEN predicate benchmark over the seeded users table. |
| Cross apply projection | Active | 1.621,26 μs | 2.193,72 μs | 572,46 μs | 26,1% | :white_check_mark: | Complex query benchmark using CROSS APPLY or LATERAL semantics. |
| CTE materialized hint | Active | 5,45 μs | N/A | - | - | - | CTE query that uses a MATERIALIZED hint when the provider supports it. |
| CTE simple | Active | 654,73 μs | 1.493,84 μs | 839,11 μs | 56,17% | :white_check_mark: | Backlog benchmark for common table expressions. |
| Distinct LIKE order by ordinal matrix | Active | 955,60 μs | N/A | - | - | - | DISTINCT projection with a text filter ordered by ordinal position. |
| Distinct ON projection | Active | 4,58 μs | N/A | - | - | - | DISTINCT ON projection over users and orders. |
| Distinct order by ordinal matrix | Active | 637,70 μs | N/A | - | - | - | DISTINCT projection ordered by ordinal position. |
| Distinct projection | Active | 587,24 μs | 2.270,32 μs | 1.683,08 μs | 74,13% | :white_check_mark: | Complex query benchmark for DISTINCT projection paths. |
| Equal predicate | Active | 803,93 μs | N/A | - | - | - | Equality predicate benchmark over the seeded users table. |
| FOR JSON PATH projection | Active | 3,96 μs | N/A | - | - | - | Projection benchmark for FOR JSON PATH over the users table. |
| Greater-than-or-equal predicate | Active | 796,88 μs | N/A | - | - | - | Greater-than-or-equal predicate benchmark over the seeded users table. |
| Greater-than predicate | Active | 830,76 μs | N/A | - | - | - | Greater-than predicate benchmark over the seeded users table. |
| Group by HAVING | Active | 982,50 μs | 2.304,73 μs | 1.322,23 μs | 57,37% | :white_check_mark: | Complex query benchmark for GROUP BY ... HAVING. |
| Group by name having matrix | Active | 783,65 μs | N/A | - | - | - | Group users by Name with HAVING filtering. |
| Group by name initial matrix | Active | 3.098,30 μs | N/A | - | - | - | Group users by their initial letter and aggregate the counts. |
| Group by ordinal matrix | Active | 1.261,53 μs | N/A | - | - | - | Group users by ordinal position. |
| IN-list predicate | Active | 750,23 μs | N/A | - | - | - | IN-list predicate benchmark over the seeded users table. |
| Join cast null matrix | Active | 4.259,28 μs | N/A | - | - | - | Joined users-and-orders projection with casts and null handling. |
| Join cast text comparison matrix | Active | 3.047,33 μs | N/A | - | - | - | Joined users-and-orders projection with text casts and comparisons. |
| Join distinct case matrix | Active | 2.286,18 μs | N/A | - | - | - | Joined users-and-orders projection with DISTINCT counts and CASE expressions. |
| Join distinct HAVING matrix | Active | 2.711,65 μs | N/A | - | - | - | Joined users-and-orders projection with DISTINCT counts and HAVING filtering. |
| Join HAVING cast matrix | Active | 4.911,77 μs | N/A | - | - | - | Joined users-and-orders projection with HAVING filters and casts. |
| Join length numeric matrix | Active | 3.096,78 μs | N/A | - | - | - | Joined users-and-orders projection with text-length and numeric comparisons. |
| Join null aggregate matrix | Active | 3.366,08 μs | N/A | - | - | - | Joined users-and-orders projection with null-handling aggregates. |
| Join temporal matrix | Active | 2.810,28 μs | N/A | - | - | - | Joined temporal comparison matrix. |
| Join text case length matrix | Active | 2.961,20 μs | N/A | - | - | - | Joined users-and-orders projection with text-case, length, and aggregate comparisons. |
| Join typed expression matrix | Active | 2.882,02 μs | N/A | - | - | - | Joined users-and-orders projection with typed expressions and aggregates. |
| Join window aggregate temporal matrix | Active | 5.674,43 μs | N/A | - | - | - | Joined window, aggregate, and temporal matrix. |
| Join window matrix | Active | 1.923,73 μs | N/A | - | - | - | Joined window-function matrix. |
| Join window temporal matrix | Active | 2.847,08 μs | N/A | - | - | - | Joined window-function matrix with temporal comparisons. |
| Less-than-or-equal predicate | Active | 638,40 μs | N/A | - | - | - | Less-than-or-equal predicate benchmark over the seeded users table. |
| Less-than predicate | Active | 790,88 μs | N/A | - | - | - | Less-than predicate benchmark over the seeded users table. |
| LIKE predicate | Active | 720,78 μs | N/A | - | - | - | LIKE predicate benchmark over the seeded users table. |
| Merge basic | Deprecated | 2.524,20 μs | 67.131,04 μs | 64.606,84 μs | 96,24% | :white_check_mark: | Provider-specific alias for the upsert path. |
| Merge insert then update | Active | 5,74 μs | N/A | - | - | - | Insert a row with merge and then update the same row with a second merge. |
| Multi-join aggregate | Active | 1.526,68 μs | 1.478,30 μs | -48,38 μs | -3,27% | :x: | Complex query benchmark for repeated joins with aggregate cardinality. |
| Name pagination matrix | Active | 1.080,22 μs | N/A | - | - | - | Paginate a seeded users table ordered by Name. |
| Not equal predicate | Active | 738,88 μs | N/A | - | - | - | Not-equal predicate benchmark over the seeded users table. |
| NOT IN subquery NULL | Active | 1.646,40 μs | N/A | - | - | - | NOT IN subquery benchmark with a NULL branch. |
| NOT LIKE predicate | Active | 846,47 μs | N/A | - | - | - | NOT LIKE predicate benchmark over the seeded users table. |
| Order by Name descending matrix | Active | 595,32 μs | N/A | - | - | - | Order the seeded users table by Name in descending order. |
| Order by Name matrix | Active | 630,53 μs | N/A | - | - | - | Order the seeded users table by Name. |
| Order by ordinal matrix | Active | 660,46 μs | N/A | - | - | - | Order the seeded users table by ordinal position. |
| Outer apply projection | Active | 1.675,46 μs | 2.017,98 μs | 342,52 μs | 16,97% | :white_check_mark: | Complex query benchmark using OUTER APPLY or LEFT LATERAL semantics. |
| Paged name projection | Active | 624,61 μs | 2.306,23 μs | 1.681,62 μs | 72,92% | :white_check_mark: | Complex query benchmark for ordered pagination across dialects. |
| Parse auto-dialect TOP/LIMIT/FETCH | Active | 11,62 μs | 9,80 μs | -1,82 μs | -18,57% | :x: | Parser benchmark for automatic pagination dialect adaptation. |
| Parse complex join | Active | 15,64 μs | 16,44 μs | 0,80 μs | 4,87% | :white_check_mark: | Parser-focused benchmark for larger join trees and predicates. |
| Parse insert returning | Active | 10,28 μs | 11,02 μs | 0,74 μs | 6,72% | :white_check_mark: | Parser benchmark for INSERT ... RETURNING flows. |
| Parse on conflict do update | Active | 11,13 μs | 11,20 μs | 0,07 μs | 0,62% | :white_check_mark: | Parser benchmark for PostgreSQL/SQLite style UPSERT syntax handling. |
| Parse simple select | Active | 13,00 μs | 13,65 μs | 0,65 μs | 4,76% | :white_check_mark: | Parser-focused benchmark to isolate simple SELECT parsing cost. |
| Partition pruning select | Active | 796,73 μs | 1.949,98 μs | 1.153,26 μs | 59,14% | :white_check_mark: | Backlog benchmark for partition-pruned read paths. |
| Pivot count | Active | 1.035,22 μs | 2.241,76 μs | 1.206,54 μs | 53,82% | :white_check_mark: | Backlog benchmark for PIVOT/UNPIVOT style transformation. |
| Relational composite | Active | 16.966,58 μs | N/A | - | - | - | Composite benchmark that chains the core relational query flows. |
| Returning insert | Active | 1.685,39 μs | 62.280,79 μs | 60.595,40 μs | 97,29% | :white_check_mark: | MariaDB-specific INSERT RETURNING benchmark; other providers fall back to a plain insert path. |
| Returning update | Deprecated | 3.023,25 μs | 61.868,50 μs | 58.845,25 μs | 95,11% | :white_check_mark: | Provider-specific alias for a plain update/readback path when RETURNING or OUTPUT is unavailable. |
| Apply projection | Active | 2.423,88 μs | N/A | - | - | - | Combined CROSS APPLY and OUTER APPLY projection benchmark. |
| Select BETWEEN LIKE ORDER BY | Active | 787,05 μs | 1.758,35 μs | 971,30 μs | 55,24% | :white_check_mark: | Combined predicate and ordering benchmark using BETWEEN, LIKE, and ORDER BY. |
| Select correlated count | Active | 1.847,83 μs | 1.690,76 μs | -157,07 μs | -9,29% | :x: | Complex query benchmark using a correlated COUNT subquery in a predicate. |
| Select EXISTS predicate | Active | 1.131,85 μs | 2.418,26 μs | 1.286,41 μs | 53,2% | :white_check_mark: | Complex query benchmark using EXISTS with a correlated subquery. |
| Select IN subquery | Active | 1.021,13 μs | 1.744,00 μs | 722,88 μs | 41,45% | :white_check_mark: | Complex query benchmark using an IN sub-select predicate. |
| Select LEFT JOIN anti-join | Active | 1.083,25 μs | 2.249,80 μs | 1.166,55 μs | 51,85% | :white_check_mark: | Complex query benchmark using LEFT JOIN ... IS NULL anti-join semantics. |
| Select NOT EXISTS predicate | Active | 1.195,88 μs | 1.396,33 μs | 200,44 μs | 14,36% | :white_check_mark: | Complex query benchmark using NOT EXISTS with a correlated subquery. |
| Select NOT IN subquery | Active | 1.105,28 μs | 1.978,63 μs | 873,35 μs | 44,14% | :white_check_mark: | Complex query benchmark using a NOT IN sub-select predicate. |
| Range and pivot | Active | 3.690,80 μs | N/A | - | - | - | Combined range filtering and pivot-style aggregation benchmark. |
| Select scalar CASE matrix | Active | 2.702,98 μs | 2.729,99 μs | 27,01 μs | 0,99% | :white_check_mark: | Complex query benchmark combining scalar subqueries and CASE expressions. |
| Select scalar subquery | Active | 918,66 μs | 2.094,94 μs | 1.176,28 μs | 56,15% | :white_check_mark: | Complex query benchmark using a scalar sub-select. |
| Scalar subquery CASE matrix | Active | 2.330,60 μs | N/A | - | - | - | Scalar subquery CASE matrix benchmark. |
| Window functions | Active | 1.665,72 μs | N/A | - | - | - | Combined row-number, lag, and lead benchmark. |
| STRING_SPLIT projection | Active | 4,58 μs | N/A | - | - | - | Projection benchmark for STRING_SPLIT over a user email column. |
| UNION ALL projection | Active | 1.148,78 μs | 1.837,37 μs | 688,59 μs | 37,48% | :white_check_mark: | Complex query benchmark for UNION ALL over compatible projections. |
| UNION projection | Active | 1.230,14 μs | 2.147,98 μs | 917,84 μs | 42,73% | :white_check_mark: | Complex query benchmark for UNION over compatible projections. |
| Upsert insert then update | Active | 2.828,24 μs | N/A | - | - | - | Insert a row with upsert and then update the same row with a second upsert. |
| Window FIRST_VALUE and LAST_VALUE | Active | 1.340,67 μs | 316,86 μs | -1.023,81 μs | -323,11% | :x: | Backlog benchmark for first/last value window functions. |
| Window LAG | Active | 663,25 μs | 1.600,90 μs | 937,65 μs | 58,57% | :white_check_mark: | Backlog benchmark for LAG/analytic window processing. |
| Window LEAD | Active | 783,79 μs | 1.698,00 μs | 914,21 μs | 53,84% | :white_check_mark: | Backlog benchmark for LEAD/analytic window processing. |
| Window NTH_VALUE | Active | 948,73 μs | 177,50 μs | -771,23 μs | -434,5% | :x: | Backlog benchmark for NTH_VALUE window function. |
| Window NTILE | Active | 983,30 μs | 198,58 μs | -784,72 μs | -395,17% | :x: | Backlog benchmark for NTILE distribution windows. |
| Window PERCENT_RANK and CUME_DIST | Active | 2.081,88 μs | 250,08 μs | -1.831,80 μs | -732,49% | :x: | Backlog benchmark for percentile distribution windows. |
| Window RANK and DENSE_RANK | Active | 2.398,45 μs | 194,00 μs | -2.204,45 μs | -1136,31% | :x: | Backlog benchmark for ranking window functions. |
| Window ROW_NUMBER | Active | 543,46 μs | 1.765,06 μs | 1.221,60 μs | 69,21% | :white_check_mark: | Backlog benchmark for ROW_NUMBER window function. |
| **Batch** |  |  |  |  |  |  |  |
| Batch insert 10 | Active | 2.276,01 μs | 66.135,65 μs | 63.859,64 μs | 96,56% | :white_check_mark: | Multi-statement / runner-oriented batch insert scenario. |
| Batch insert 100 | Active | 8.374,05 μs | 72.933,70 μs | 64.559,65 μs | 88,52% | :white_check_mark: | Multi-statement / runner-oriented batch insert 100 scenario. |
| Batch mixed read/write | Active | 2.650,40 μs | 66.139,60 μs | 63.489,20 μs | 95,99% | :white_check_mark: | Mixed DML and query batch flow closer to real application scripts. |
| Batch non-query | Active | 2.517,70 μs | 69.148,15 μs | 66.630,45 μs | 96,36% | :white_check_mark: | Benchmark for pure non-query batch execution. |
| Batch reader multi-result | Active | 2.459,00 μs | 72.634,91 μs | 70.175,91 μs | 96,61% | :white_check_mark: | ExecuteReader and multi-result batch flow. |
| Batch row count in batch | Deprecated | 1.862,30 μs | N/A | - | - | - | Alias benchmark for the batched row-count flow. |
| Batch scalar | Active | 2.771,98 μs | 72.764,54 μs | 69.992,56 μs | 96,19% | :white_check_mark: | Multi-statement scalar pipeline benchmark. |
| Batch transaction control | Active | 2.046,40 μs | 68.940,72 μs | 66.894,32 μs | 97,03% | :white_check_mark: | Batch flow with BEGIN/COMMIT/ROLLBACK or equivalent transaction control. |
| Insert batch 10 | Active | 3.458,48 μs | 106.669,27 μs | 103.210,80 μs | 96,76% | :white_check_mark: | New benchmark for smaller batch size to complement InsertBatch100. |
| Insert batch 100 | Active | 19.615,53 μs | 521.415,22 μs | 501.799,69 μs | 96,24% | :white_check_mark: |  |
| Insert batch 100 parallel | Active | 29.553,73 μs | 236.507,66 μs | 206.953,93 μs | 87,5% | :white_check_mark: | Priority benchmark to measure concurrent batch insert throughput. |
| Parse multi-statement batch | Active | 15,21 μs | 12,28 μs | -2,93 μs | -23,86% | :x: | Parser benchmark for multi-statement scripts and batch splitting. |
| Row count in batch | Active | 1.591,63 μs | 64.249,32 μs | 62.657,70 μs | 97,52% | :white_check_mark: | Rowcount tracking across batch statements. |
| **Core** |  |  |  |  |  |  |  |
| All rows count | Active | 674,94 μs | N/A | - | - | - | Count the rows returned by a select over the seeded users table. |
| All rows snapshot | Active | 1.000,14 μs | N/A | - | - | - | Capture the ordered Name snapshot returned by a select over the seeded users table. |
| Check constraints invalid insert | Active | 2.054,99 μs | N/A | - | - | - | Attempt an insert that violates a CHECK constraint. |
| Check constraints invalid update | Active | 2.891,85 μs | N/A | - | - | - | Attempt an update that violates a CHECK constraint. |
| Check constraints valid insert | Active | 2.732,64 μs | N/A | - | - | - | Insert a row that satisfies the configured CHECK constraints. |
| Connection open | Active | 68,30 μs | 5.773,00 μs | 5.704,70 μs | 98,82% | :white_check_mark: |  |
| Delete by PK | Active | 2.537,07 μs | 79.918,16 μs | 77.381,09 μs | 96,83% | :white_check_mark: |  |
| Insert custom start id | Active | 2.971,92 μs | 72.295,73 μs | 69.323,81 μs | 95,89% | :white_check_mark: | Insert rows starting from a custom id. |
| Insert default columns | Active | 2.701,22 μs | N/A | - | - | - | Insert a row while omitting the default-backed columns. |
| Insert NOT NULL without default | Active | 934,74 μs | N/A | - | - | - | Attempt an insert that omits a required NOT NULL column. |
| Insert nullable columns | Active | 1.976,08 μs | N/A | - | - | - | Insert a row while omitting nullable columns. |
| Insert single row | Active | 2.066,32 μs | 63.607,64 μs | 61.541,32 μs | 96,75% | :white_check_mark: |  |
| Parameter date and currency matrix | Active | 2.622,10 μs | 57.557,34 μs | 54.935,24 μs | 95,44% | :white_check_mark: | Benchmark for typed parameter projection across date and currency values. |
| Parameter insert null round trip | Active | 3.774,87 μs | N/A | - | - | - | Benchmark for inserting nullable typed parameters and reading them back. |
| Parameter insert round trip | Active | 5.510,15 μs | N/A | - | - | - | Benchmark for inserting rows with typed parameters and reading them back. |
| Parameter insert single | Active | 2.303,25 μs | 64.864,88 μs | 62.561,63 μs | 96,45% | :white_check_mark: | Benchmark for binding parameters in a single-row INSERT. |
| Parameter projection | Active | 2.674,04 μs | 58.241,43 μs | 55.567,39 μs | 95,41% | :white_check_mark: | Benchmark for binding a broad set of parameter types in a scalar projection. |
| Parameter round trip matrix | Active | 3.527,60 μs | 62.641,75 μs | 59.114,15 μs | 94,37% | :white_check_mark: | Benchmark for a typed insert/select round trip over user columns. |
| Parameter select by id | Active | 735,16 μs | 2.078,96 μs | 1.343,80 μs | 64,64% | :white_check_mark: | Benchmark for a parameterized lookup by id over a seeded users table. |
| Parameter select by name | Active | 690,43 μs | 1.853,05 μs | 1.162,63 μs | 62,74% | :white_check_mark: | Benchmark for a parameterized lookup by name over a seeded users table. |
| Parameter type matrix | Active | 2.199,94 μs | 62.056,62 μs | 59.856,68 μs | 96,45% | :white_check_mark: | Benchmark for typed parameter projection across text, numeric, temporal, GUID, and binary values. |
| Parameter update/delete round trip | Active | 2.485,22 μs | N/A | - | - | - | Parameterized update and delete round trip over the users table. |
| Row count after insert | Active | 1.668,48 μs | 58.806,06 μs | 57.137,59 μs | 97,16% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-insert tracking. |
| Row count after select | Active | 394,66 μs | 1.347,53 μs | 952,87 μs | 70,71% | :white_check_mark: | FOUND_ROWS()/rowcount-style post-select tracking. |
| Row count after update | Active | 1.961,63 μs | 74.121,80 μs | 72.160,18 μs | 97,35% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-update tracking. |
| Select by PK | Active | 552,25 μs | 2.921,74 μs | 2.369,49 μs | 81,1% | :white_check_mark: |  |
| Select join | Active | 927,55 μs | 1.699,24 μs | 771,69 μs | 45,41% | :white_check_mark: |  |
| Join count | Active | 894,10 μs | N/A | - | - | - | Count the joined rows returned by the users and orders join. |
| Sequence CASE/WHERE matrix | Active | 2.447,70 μs | N/A | - | - | - | Evaluate sequence values inside CASE and WHERE predicates. |
| Sequence current value | Active | 829,08 μs | N/A | - | - | - | Read the current value from a database sequence after consumption. |
| Sequence expression filter | Active | 2.793,86 μs | N/A | - | - | - | Use a sequence expression inside a filtered query. |
| Sequence insert expression | Active | 2.825,88 μs | N/A | - | - | - | Insert rows using a sequence expression inside VALUES. |
| Sequence insert round-trip | Active | 3.810,75 μs | N/A | - | - | - | Insert rows using sequence-generated keys and read them back. |
| Sequence join aggregate | Active | 8.406,60 μs | N/A | - | - | - | Join sequence-driven rows and aggregate the results. |
| Sequence next value | Active | 475,96 μs | 58.508,22 μs | 58.032,26 μs | 99,19% | :white_check_mark: |  |
| Sequence select projection | Active | 498,60 μs | N/A | - | - | - | Project the next sequence value in a SELECT query. |
| Sequence temporal matrix | Active | 1.483,46 μs | N/A | - | - | - | Combine sequence values with temporal expressions. |
| Stored procedure call | Active | 453,60 μs | 6,16 μs | -447,44 μs | -7263,64% | :x: | Benchmark for calling a registered stored procedure in the mock runtime. |
| Typed field and function blend | Active | 8.454,25 μs | 100.165,88 μs | 91.711,63 μs | 91,56% | :white_check_mark: | Typed inserts followed by common scalar functions over numeric, text, and temporal columns. |
| Typed field calculation matrix | Active | 6.729,95 μs | 90.619,07 μs | 83.889,12 μs | 92,57% | :white_check_mark: | Large projection query over typed columns with casts, arithmetic, and predicates. |
| Typed field cast calculation matrix | Active | 6.925,65 μs | 85.168,28 μs | 78.242,63 μs | 91,87% | :white_check_mark: | Typed inserts followed by casts, arithmetic, and boolean-style calculations. |
| Typed field compound predicate matrix | Active | 3.074,88 μs | 84.027,62 μs | 80.952,74 μs | 96,34% | :white_check_mark: | Typed inserts followed by a compound predicate count over text and null checks. |
| Typed field function matrix | Active | 5.917,78 μs | 68.495,98 μs | 62.578,20 μs | 91,36% | :white_check_mark: | Large projection query over typed columns with common SQL functions. |
| Typed field null comparison matrix | Active | 5.798,03 μs | 88.459,01 μs | 82.660,99 μs | 93,45% | :white_check_mark: | Typed inserts followed by null-handling and comparison predicates. |
| Typed field predicate matrix | Active | 4.484,15 μs | 68.095,02 μs | 63.610,87 μs | 93,41% | :white_check_mark: | Typed inserts followed by LIKE, BETWEEN, and null predicates. |
| Typed field storage matrix | Active | 6.214,13 μs | 91.526,45 μs | 85.312,33 μs | 93,21% | :white_check_mark: | Insert and read back a wide typed column matrix with boundary values. |
| Typed field text case matrix | Active | 6.338,55 μs | 83.538,16 μs | 77.199,61 μs | 92,41% | :white_check_mark: | Typed inserts followed by case conversion, trimming, and text predicates. |
| Typed field text length matrix | Active | 6.676,45 μs | 84.253,34 μs | 77.576,89 μs | 92,08% | :white_check_mark: | Typed inserts followed by text length, trim, and comparison projections. |
| Update by PK | Active | 2.573,18 μs | 71.928,00 μs | 69.354,82 μs | 96,42% | :white_check_mark: |  |
| Update/delete round trip | Active | 2.947,20 μs | 79.632,18 μs | 76.684,98 μs | 96,3% | :white_check_mark: | Update one row and delete another row in a single benchmark flow. |
| Upsert | Active | 2.867,83 μs | 67.084,10 μs | 64.216,28 μs | 95,73% | :white_check_mark: |  |
| **Dialect** |  |  |  |  |  |  |  |
| APPROX_COUNT_DISTINCT | Active | 240,26 μs | N/A | - | - | - | Benchmark for APPROX_COUNT_DISTINCT. |
| Compression | Active | 468,33 μs | N/A | - | - | - | Benchmark for COMPRESS and DECOMPRESS. |
| DB2 alias math | Active | 6,88 μs | N/A | - | - | - | Benchmark for ABSVAL, MOD, TRUNC, and TRUNCATE. |
| Execute block SQLSTATE 23000 | Active | N/A | N/A | - | - | - | Firebird EXECUTE BLOCK benchmark that traps SQLSTATE 23000. |
| Firebird alias math | Active | 5,73 μs | N/A | - | - | - | Benchmark for ABSVAL, BIN, COSH, SINH, TANH, and TRUNC. |
| FORMAT | Active | 4,70 μs | N/A | - | - | - | Benchmark for FORMAT. |
| FORMATMESSAGE | Active | 12,70 μs | N/A | - | - | - | Benchmark for FORMATMESSAGE. |
| Greatest/least/mod | Active | 5,75 μs | N/A | - | - | - | Benchmark for GREATEST, LEAST, and MOD. |
| ISJSON | Active | 12,74 μs | N/A | - | - | - | Benchmark for ISJSON. |
| Math COT | Active | 345,08 μs | N/A | - | - | - | Benchmark for COT and related inverse-trigonometric math. |
| Math functions | Active | 2.442,90 μs | N/A | - | - | - | Benchmark for ABS, CEIL/CEILING, DEGREES, FLOOR, LN/LOG10, POWER, RADIANS, ROUND, SIGN, SQRT, and SQUARE. |
| Math LOG2 | Active | 483,24 μs | N/A | - | - | - | Benchmark for LOG2. |
| Math LOG base | Active | 491,22 μs | N/A | - | - | - | Benchmark for an explicit-base LOG function. |
| Math PI | Active | 496,90 μs | N/A | - | - | - | Benchmark for PI. |
| Math RAND | Active | 433,30 μs | N/A | - | - | - | Benchmark for RAND. |
| Math remainder | Active | 6,02 μs | N/A | - | - | - | Benchmark for REMAINDER or MOD-style math operations. |
| Math transcendental functions | Active | 1.633,22 μs | N/A | - | - | - | Benchmark for ACOS, ASIN, ATAN, ATAN2, COS, EXP, SIN, and TAN. |
| Math TRUNC | Active | 6,16 μs | N/A | - | - | - | Benchmark for TRUNC and optional scale variants. |
| MySQL utility math | Active | 1.461,02 μs | N/A | - | - | - | Benchmark for BIN, GREATEST, LEAST, LOG2, MOD, POW, and TRUNCATE. |
| Parse family | Active | 499,16 μs | N/A | - | - | - | Benchmark for PARSE, TRY_CONVERT, and TRY_PARSE. |
| Parse string aggregate within group | Active | 16,22 μs | 17,06 μs | 0,84 μs | 4,92% | :white_check_mark: | Parser benchmark for ordered-set aggregate syntax. |
| Percentile aggregate functions | Active | 1,93 μs | N/A | - | - | - | Benchmark for PERCENTILE_CONT and PERCENTILE_DISC. |
| SCOPE_IDENTITY | Active | 523,65 μs | N/A | - | - | - | Benchmark for SCOPE_IDENTITY. |
| SOUNDEX | Active | 345,06 μs | N/A | - | - | - | Benchmark for SOUNDEX and DIFFERENCE. |
| SQL Server aggregate functions | Active | 412,28 μs | N/A | - | - | - | Benchmark for SQL Server aggregate scalar functions. |
| SQL Server context functions | Active | 514,75 μs | N/A | - | - | - | Benchmark for SQL Server context scalar functions. |
| SQL Server metadata functions | Active | 296,27 μs | N/A | - | - | - | Benchmark for SQL Server metadata scalar functions. |
| SQL Server session functions | Active | 528,88 μs | N/A | - | - | - | Benchmark for SQL Server session scalar functions. |
| SQL Server special functions | Active | 567,90 μs | N/A | - | - | - | Benchmark for SQL Server special scalar functions. |
| SQL Server system functions | Active | 326,20 μs | N/A | - | - | - | Benchmark for SQL Server system scalar functions. |
| SQL Server transaction state functions | Active | 412,45 μs | N/A | - | - | - | Benchmark for SQL Server transaction-state scalar functions. |
| String aggregate | Active | 696,86 μs | 1.359,40 μs | 662,54 μs | 48,74% | :white_check_mark: |  |
| String aggregate custom separator | Active | 1.048,66 μs | 1.567,87 μs | 519,21 μs | 33,12% | :white_check_mark: | Aggregate concatenation with custom separator benchmark. |
| String aggregate distinct | Active | 1.589,71 μs | 1.632,50 μs | 42,79 μs | 2,62% | :white_check_mark: | DISTINCT aggregate concatenation benchmark. |
| String aggregate group case matrix | Active | 3.624,08 μs | N/A | - | - | - | Grouped string aggregation matrix with CASE and COALESCE. |
| String aggregate large group | Active | 762,65 μs | 1.535,98 μs | 773,33 μs | 50,35% | :white_check_mark: | Large-group concatenation benchmark to stress aggregation engine. |
| String aggregate ordered | Active | 834,28 μs | 1.772,55 μs | 938,28 μs | 52,93% | :white_check_mark: | Ordered STRING_AGG / GROUP_CONCAT / LISTAGG benchmark. |
| String aggregate summary matrix | Active | 1.669,46 μs | N/A | - | - | - | Summary matrix combining ordered concatenation and row-count checks. |
| String aggregation group case matrix | Active | 6.806,28 μs | N/A | - | - | - | Alias benchmark for the grouped string aggregation matrix. |
| String aggregation summary matrix | Deprecated | 2.489,74 μs | N/A | - | - | - | Alias benchmark for the string aggregation summary matrix. |
| String aggregation variants | Active | 4.159,43 μs | N/A | - | - | - | Composite benchmark for the plain, ordered, distinct, custom-separator, and large-group string aggregation flows. |
| String basic functions | Active | 418,85 μs | N/A | - | - | - | Benchmark for LEN, LTRIM, RTRIM, and UNICODE. |
| STRING_ESCAPE | Active | 9,15 μs | N/A | - | - | - | Benchmark for STRING_ESCAPE. |
| SQL Server string metadata functions | Active | 649,90 μs | N/A | - | - | - | Benchmark for PARSENAME, QUOTENAME, and STR. |
| SQL Server string utility functions | Active | 417,85 μs | N/A | - | - | - | Benchmark for ASCII, CHARINDEX, BINARY_CHECKSUM, CHECKSUM, REPLICATE, REVERSE, SPACE, and STUFF. |
| TRANSLATE | Active | 2,20 μs | N/A | - | - | - | Benchmark for TRANSLATE. |
| **Json** |  |  |  |  |  |  |  |
| JSON each from array | Active | 6,93 μs | N/A | - | - | - | Read rows from json_each over a JSON array. |
| JSON each from object | Active | 4,72 μs | N/A | - | - | - | Read rows from json_each over a JSON object. |
| JSON insert cast | Active | 464,16 μs | 1.092,85 μs | 628,69 μs | 57,53% | :white_check_mark: | JSON insert/extract flow including type coercion and cast overhead. |
| JSON insert cast returns null | Active | 419,12 μs | N/A | - | - | - | Alias benchmark for the JSON insert/cast flow when the provider returns null. |
| JSON missing path read | Active | 725,45 μs | N/A | - | - | - | Path-oriented JSON extraction when the target path is absent. |
| JSON missing path returns null | Deprecated | 501,20 μs | N/A | - | - | - | Alias benchmark for a missing JSON path that returns null. |
| JSON_MODIFY replace | Active | 1,98 μs | N/A | - | - | - | Replace a nested JSON value with JSON_MODIFY. |
| JSON path read | Active | 560,92 μs | 1.189,78 μs | 628,86 μs | 52,85% | :white_check_mark: | Path-oriented JSON extraction with nested traversal. |
| JSON_QUERY root fragment | Active | 4,00 μs | N/A | - | - | - | Read a raw root fragment with JSON_QUERY. |
| JSON scalar read | Active | 626,78 μs | 1.567,58 μs | 940,80 μs | 60,02% | :white_check_mark: | JSON_VALUE / JSON_EXTRACT / operator-based scalar access. |
| JSON tree structure | Active | 5,73 μs | N/A | - | - | - | Read rows from json_tree over JSON. |
| JSON typed field matrix | Active | 7.116,92 μs | 92.489,36 μs | 85.372,44 μs | 92,31% | :white_check_mark: | Large projection query over JSON profile columns and typed fields. |
| OPENJSON array | Active | 4,46 μs | N/A | - | - | - | Read rows from OPENJSON over a JSON array. |
| Parse JSON extract | Active | 11,25 μs | 5,58 μs | -5,68 μs | -101,79% | :x: | Parser benchmark for JSON path extraction expressions. |
| **Setup** |  |  |  |  |  |  |  |
| Create schema | Active | 1.012,15 μs | 53.555,53 μs | 52.543,38 μs | 98,11% | :white_check_mark: |  |
| Create table | Active | N/A | N/A | - | - | - | Create the benchmark users table. |
| Create table with FK | Active | 1.831,14 μs | 117.732,44 μs | 115.901,30 μs | 98,44% | :white_check_mark: | Create the benchmark users and orders tables with a foreign-key relationship. |
| Create table with FK insert | Active | 2.085,28 μs | 142.393,02 μs | 140.307,75 μs | 98,54% | :white_check_mark: | Create the foreign-key tables and insert a referenced row. |
| Drop table | Active | 1.288,00 μs | 54.037,74 μs | 52.749,74 μs | 97,62% | :white_check_mark: | Drop the benchmark users table created by the DDL workflow. |
| Insert in table with FK | Deprecated | 1.995,58 μs | N/A | - | - | - | Alias benchmark for the foreign-key table insert flow. |
| **Temporal** |  |  |  |  |  |  |  |
| Date scalar | Active | 141,75 μs | 1.939,44 μs | 1.797,69 μs | 92,69% | :white_check_mark: |  |
| Scalar temporal matrix | Active | 1.252,65 μs | N/A | - | - | - | Composite benchmark for date scalar, current timestamp, DATEADD, and current-time predicate/order flows. |
| Temporal arithmetic matrix | Active | 8.856,05 μs | 82.054,68 μs | 73.198,63 μs | 89,21% | :white_check_mark: | Large projection query over temporal arithmetic and fallback logic. |
| Temporal comparison matrix | Active | 6.706,90 μs | 73.281,66 μs | 66.574,76 μs | 90,85% | :white_check_mark: | Large projection query over temporal comparisons and fallback logic. |
| Temporal current timestamp | Active | 161,49 μs | 1.970,59 μs | 1.809,10 μs | 91,8% | :white_check_mark: | CURRENT_TIMESTAMP / NOW / GETDATE / SYSTIMESTAMP benchmark. |
| Temporal DATEADD | Active | 398,08 μs | 1.930,70 μs | 1.532,63 μs | 79,38% | :white_check_mark: | DATEADD / DATE_ADD / TIMESTAMPADD cross-dialect benchmark. |
| Temporal DATEDIFF_BIG | Active | 4,64 μs | N/A | - | - | - | DATEDIFF_BIG benchmark for large-span differences. |
| Temporal DATETRUNC | Active | 9,46 μs | N/A | - | - | - | DATETRUNC benchmark for SQL Server-compatible providers. |
| Temporal EOMONTH | Active | 5,14 μs | N/A | - | - | - | EOMONTH benchmark for month-end calculation. |
| Temporal field matrix | Active | 5.719,35 μs | 72.496,46 μs | 66.777,11 μs | 92,11% | :white_check_mark: | Large projection query over temporal columns and typed fields. |
| Temporal FROMPARTS | Active | 8,30 μs | N/A | - | - | - | DATEFROMPARTS, DATETIMEFROMPARTS, and related constructor benchmark. |
| Temporal NOW in ORDER BY | Active | 574,24 μs | 1.595,30 μs | 1.021,06 μs | 64% | :white_check_mark: | Sort/order benchmark involving current time expressions. |
| Temporal NOW in WHERE | Active | 247,48 μs | 1.538,70 μs | 1.291,22 μs | 83,92% | :white_check_mark: | Predicate evaluation with current time function. |
| Temporal time zone offset | Active | 14,74 μs | N/A | - | - | - | DATEPART, DATENAME, TODATETIMEOFFSET, and SWITCHOFFSET benchmark. |
| **Transactions** |  |  |  |  |  |  |  |
| Nested savepoint flow | Active | 2.168,06 μs | 70.141,27 μs | 67.973,22 μs | 96,91% | :white_check_mark: | Benchmark for nested savepoint orchestration in realistic transactional flows. |
| Parameter transaction commit | Active | 4.804,74 μs | 68.395,78 μs | 63.591,04 μs | 92,98% | :white_check_mark: | Commit typed parameter inserts inside a transaction. |
| Parameter transaction rollback | Active | 2.422,42 μs | 68.708,34 μs | 66.285,92 μs | 96,47% | :white_check_mark: | Roll back typed parameter inserts inside a transaction. |
| Release savepoint | Active | 80,76 μs | 3.711,86 μs | 3.631,10 μs | 97,82% | :white_check_mark: | Benchmark for RELEASE SAVEPOINT handling. |
| Rollback to savepoint | Active | 1.837,80 μs | 75.188,25 μs | 73.350,45 μs | 97,56% | :white_check_mark: | Benchmark for rollback-to-savepoint and snapshot restoration. |
| Savepoint create | Active | 70,51 μs | 4.233,30 μs | 4.162,79 μs | 98,33% | :white_check_mark: | Benchmark for SAVEPOINT creation cost and transaction state tracking. |
| Transactional update/delete commit | Active | 3.049,27 μs | 69.780,33 μs | 66.731,05 μs | 95,63% | :white_check_mark: | Commit an update/delete workflow inside one transaction. |
| Transaction commit | Active | 1.996,08 μs | 81.496,82 μs | 79.500,75 μs | 97,55% | :white_check_mark: |  |
| Transaction rollback | Active | 2.104,32 μs | 63.763,30 μs | 61.658,98 μs | 96,7% | :white_check_mark: |  |

Source files:
- ./../../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.MariaDb_DbSqlLikeMem_Benchmarks-report.html
- ./../../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.MariaDb_Testcontainers_Benchmarks-report.html

## SQL Server

| Feature | Status | DbSqlLikeMem | Testcontainers | Diff | Percent | Result | Description |
|---|:---:|---:|---:|---:|---:|:---:|:---:|
| **AdvancedQuery** |  |  |  |  |  |  |  |
| Apply temporal composite | Active | 3.377,15 μs | N/A | - | - | - | Composite benchmark that combines CROSS APPLY, OUTER APPLY, and temporal joins. |
| Apply window temporal composite | Active | 4.949,63 μs | N/A | - | - | - | Composite benchmark that combines CROSS APPLY, OUTER APPLY, and window-temporal joins. |
| Batch returning insert | Deprecated | 2.695,20 μs | N/A | - | - | - | Alias benchmark for the batch insert returning flow. |
| BETWEEN predicate | Active | 441,22 μs | N/A | - | - | - | BETWEEN predicate benchmark over the seeded users table. |
| Cross apply projection | Active | 1.268,64 μs | 2.233,65 μs | 965,01 μs | 43,2% | :white_check_mark: | Complex query benchmark using CROSS APPLY or LATERAL semantics. |
| CTE materialized hint | Active | 4,64 μs | N/A | - | - | - | CTE query that uses a MATERIALIZED hint when the provider supports it. |
| CTE simple | Active | 426,60 μs | 1.735,70 μs | 1.309,10 μs | 75,42% | :white_check_mark: | Backlog benchmark for common table expressions. |
| Distinct LIKE order by ordinal matrix | Active | 484,98 μs | N/A | - | - | - | DISTINCT projection with a text filter ordered by ordinal position. |
| Distinct ON projection | Active | 5,96 μs | N/A | - | - | - | DISTINCT ON projection over users and orders. |
| Distinct order by ordinal matrix | Active | 500,13 μs | N/A | - | - | - | DISTINCT projection ordered by ordinal position. |
| Distinct projection | Active | 407,29 μs | 2.247,12 μs | 1.839,83 μs | 81,88% | :white_check_mark: | Complex query benchmark for DISTINCT projection paths. |
| Equal predicate | Active | 627,04 μs | N/A | - | - | - | Equality predicate benchmark over the seeded users table. |
| FOR JSON PATH projection | Active | 1.313,83 μs | N/A | - | - | - | Projection benchmark for FOR JSON PATH over the users table. |
| Greater-than-or-equal predicate | Active | 564,02 μs | N/A | - | - | - | Greater-than-or-equal predicate benchmark over the seeded users table. |
| Greater-than predicate | Active | 656,60 μs | N/A | - | - | - | Greater-than predicate benchmark over the seeded users table. |
| Group by HAVING | Active | 782,63 μs | 1.528,93 μs | 746,30 μs | 48,81% | :white_check_mark: | Complex query benchmark for GROUP BY ... HAVING. |
| Group by name having matrix | Active | 797,33 μs | N/A | - | - | - | Group users by Name with HAVING filtering. |
| Group by name initial matrix | Active | 2.440,10 μs | N/A | - | - | - | Group users by their initial letter and aggregate the counts. |
| Group by ordinal matrix | Active | 4,76 μs | N/A | - | - | - | Group users by ordinal position. |
| IN-list predicate | Active | 671,26 μs | N/A | - | - | - | IN-list predicate benchmark over the seeded users table. |
| Join cast null matrix | Active | 1.770,83 μs | N/A | - | - | - | Joined users-and-orders projection with casts and null handling. |
| Join cast text comparison matrix | Active | 1.470,35 μs | N/A | - | - | - | Joined users-and-orders projection with text casts and comparisons. |
| Join distinct case matrix | Active | 1.182,80 μs | N/A | - | - | - | Joined users-and-orders projection with DISTINCT counts and CASE expressions. |
| Join distinct HAVING matrix | Active | 1.633,85 μs | N/A | - | - | - | Joined users-and-orders projection with DISTINCT counts and HAVING filtering. |
| Join HAVING cast matrix | Active | 2.458,70 μs | N/A | - | - | - | Joined users-and-orders projection with HAVING filters and casts. |
| Join length numeric matrix | Active | 1.459,90 μs | N/A | - | - | - | Joined users-and-orders projection with text-length and numeric comparisons. |
| Join null aggregate matrix | Active | 1.676,83 μs | N/A | - | - | - | Joined users-and-orders projection with null-handling aggregates. |
| Join temporal matrix | Active | 1.412,40 μs | N/A | - | - | - | Joined temporal comparison matrix. |
| Join text case length matrix | Active | 1.345,18 μs | N/A | - | - | - | Joined users-and-orders projection with text-case, length, and aggregate comparisons. |
| Join typed expression matrix | Active | 1.608,73 μs | N/A | - | - | - | Joined users-and-orders projection with typed expressions and aggregates. |
| Join window aggregate temporal matrix | Active | 2.848,88 μs | N/A | - | - | - | Joined window, aggregate, and temporal matrix. |
| Join window matrix | Active | 1.065,80 μs | N/A | - | - | - | Joined window-function matrix. |
| Join window temporal matrix | Active | 1.851,63 μs | N/A | - | - | - | Joined window-function matrix with temporal comparisons. |
| Less-than-or-equal predicate | Active | 460,03 μs | N/A | - | - | - | Less-than-or-equal predicate benchmark over the seeded users table. |
| Less-than predicate | Active | 559,57 μs | N/A | - | - | - | Less-than predicate benchmark over the seeded users table. |
| LIKE predicate | Active | 615,30 μs | N/A | - | - | - | LIKE predicate benchmark over the seeded users table. |
| Merge basic | Deprecated | 3.380,03 μs | 73.478,24 μs | 70.098,22 μs | 95,4% | :white_check_mark: | Provider-specific alias for the upsert path. |
| Merge insert then update | Active | 5,38 μs | N/A | - | - | - | Insert a row with merge and then update the same row with a second merge. |
| Multi-join aggregate | Active | 788,83 μs | 2.344,76 μs | 1.555,94 μs | 66,36% | :white_check_mark: | Complex query benchmark for repeated joins with aggregate cardinality. |
| Name pagination matrix | Active | 606,17 μs | N/A | - | - | - | Paginate a seeded users table ordered by Name. |
| Not equal predicate | Active | 479,08 μs | N/A | - | - | - | Not-equal predicate benchmark over the seeded users table. |
| NOT IN subquery NULL | Active | 1.705,21 μs | N/A | - | - | - | NOT IN subquery benchmark with a NULL branch. |
| NOT LIKE predicate | Active | 590,63 μs | N/A | - | - | - | NOT LIKE predicate benchmark over the seeded users table. |
| Order by Name descending matrix | Active | 479,50 μs | N/A | - | - | - | Order the seeded users table by Name in descending order. |
| Order by Name matrix | Active | 619,53 μs | N/A | - | - | - | Order the seeded users table by Name. |
| Order by ordinal matrix | Active | 507,60 μs | N/A | - | - | - | Order the seeded users table by ordinal position. |
| Outer apply projection | Active | 1.239,62 μs | 2.494,68 μs | 1.255,06 μs | 50,31% | :white_check_mark: | Complex query benchmark using OUTER APPLY or LEFT LATERAL semantics. |
| Paged name projection | Active | 698,09 μs | 2.519,04 μs | 1.820,95 μs | 72,29% | :white_check_mark: | Complex query benchmark for ordered pagination across dialects. |
| Parse auto-dialect TOP/LIMIT/FETCH | Active | 9,63 μs | 15,28 μs | 5,65 μs | 37,01% | :white_check_mark: | Parser benchmark for automatic pagination dialect adaptation. |
| Parse complex join | Active | 18,70 μs | 13,84 μs | -4,86 μs | -35,12% | :x: | Parser-focused benchmark for larger join trees and predicates. |
| Parse insert returning | Active | 15,44 μs | 14,48 μs | -0,96 μs | -6,63% | :x: | Parser benchmark for INSERT ... RETURNING flows. |
| Parse on conflict do update | Active | 12,61 μs | 13,40 μs | 0,79 μs | 5,9% | :white_check_mark: | Parser benchmark for PostgreSQL/SQLite style UPSERT syntax handling. |
| Parse simple select | Active | 12,62 μs | 10,50 μs | -2,12 μs | -20,19% | :x: | Parser-focused benchmark to isolate simple SELECT parsing cost. |
| Partition pruning select | Active | 885,62 μs | 2.882,48 μs | 1.996,86 μs | 69,28% | :white_check_mark: | Backlog benchmark for partition-pruned read paths. |
| Pivot count | Active | 873,35 μs | 1.497,55 μs | 624,20 μs | 41,68% | :white_check_mark: | Backlog benchmark for PIVOT/UNPIVOT style transformation. |
| Relational composite | Active | 11.062,15 μs | N/A | - | - | - | Composite benchmark that chains the core relational query flows. |
| Returning insert | Active | 2.801,05 μs | 46.622,38 μs | 43.821,33 μs | 93,99% | :white_check_mark: | MariaDB-specific INSERT RETURNING benchmark; other providers fall back to a plain insert path. |
| Returning update | Deprecated | 3.704,05 μs | 74.375,58 μs | 70.671,53 μs | 95,02% | :white_check_mark: | Provider-specific alias for a plain update/readback path when RETURNING or OUTPUT is unavailable. |
| Apply projection | Active | 2.330,57 μs | N/A | - | - | - | Combined CROSS APPLY and OUTER APPLY projection benchmark. |
| Select BETWEEN LIKE ORDER BY | Active | 532,88 μs | 1.953,38 μs | 1.420,50 μs | 72,72% | :white_check_mark: | Combined predicate and ordering benchmark using BETWEEN, LIKE, and ORDER BY. |
| Select correlated count | Active | 1.132,08 μs | 1.974,80 μs | 842,72 μs | 42,67% | :white_check_mark: | Complex query benchmark using a correlated COUNT subquery in a predicate. |
| Select EXISTS predicate | Active | 708,68 μs | 2.512,72 μs | 1.804,04 μs | 71,8% | :white_check_mark: | Complex query benchmark using EXISTS with a correlated subquery. |
| Select IN subquery | Active | 690,70 μs | 2.714,05 μs | 2.023,35 μs | 74,55% | :white_check_mark: | Complex query benchmark using an IN sub-select predicate. |
| Select LEFT JOIN anti-join | Active | 673,68 μs | 1.732,94 μs | 1.059,27 μs | 61,13% | :white_check_mark: | Complex query benchmark using LEFT JOIN ... IS NULL anti-join semantics. |
| Select NOT EXISTS predicate | Active | 690,30 μs | 2.339,92 μs | 1.649,62 μs | 70,5% | :white_check_mark: | Complex query benchmark using NOT EXISTS with a correlated subquery. |
| Select NOT IN subquery | Active | 680,15 μs | 1.763,60 μs | 1.083,45 μs | 61,43% | :white_check_mark: | Complex query benchmark using a NOT IN sub-select predicate. |
| Range and pivot | Active | 3.961,75 μs | N/A | - | - | - | Combined range filtering and pivot-style aggregation benchmark. |
| Select scalar CASE matrix | Active | 2.086,12 μs | 2.368,48 μs | 282,36 μs | 11,92% | :white_check_mark: | Complex query benchmark combining scalar subqueries and CASE expressions. |
| Select scalar subquery | Active | 813,76 μs | 2.073,18 μs | 1.259,42 μs | 60,75% | :white_check_mark: | Complex query benchmark using a scalar sub-select. |
| Scalar subquery CASE matrix | Active | 1.796,79 μs | N/A | - | - | - | Scalar subquery CASE matrix benchmark. |
| Window functions | Active | 1.370,63 μs | N/A | - | - | - | Combined row-number, lag, and lead benchmark. |
| STRING_SPLIT projection | Active | 805,35 μs | N/A | - | - | - | Projection benchmark for STRING_SPLIT over a user email column. |
| UNION ALL projection | Active | 742,33 μs | 1.773,90 μs | 1.031,58 μs | 58,15% | :white_check_mark: | Complex query benchmark for UNION ALL over compatible projections. |
| UNION projection | Active | 611,73 μs | 2.310,78 μs | 1.699,05 μs | 73,53% | :white_check_mark: | Complex query benchmark for UNION over compatible projections. |
| Upsert insert then update | Active | 4.368,40 μs | N/A | - | - | - | Insert a row with upsert and then update the same row with a second upsert. |
| Window FIRST_VALUE and LAST_VALUE | Active | 882,53 μs | 301,55 μs | -580,97 μs | -192,66% | :x: | Backlog benchmark for first/last value window functions. |
| Window LAG | Active | 538,10 μs | 1.608,68 μs | 1.070,58 μs | 66,55% | :white_check_mark: | Backlog benchmark for LAG/analytic window processing. |
| Window LEAD | Active | 665,01 μs | 2.203,57 μs | 1.538,56 μs | 69,82% | :white_check_mark: | Backlog benchmark for LEAD/analytic window processing. |
| Window NTH_VALUE | Active | 0,33 μs | 56,99 μs | 56,66 μs | 99,42% | :white_check_mark: | Backlog benchmark for NTH_VALUE window function. |
| Window NTILE | Active | 624,37 μs | 243,95 μs | -380,42 μs | -155,94% | :x: | Backlog benchmark for NTILE distribution windows. |
| Window PERCENT_RANK and CUME_DIST | Active | 1.268,02 μs | 233,15 μs | -1.034,87 μs | -443,86% | :x: | Backlog benchmark for percentile distribution windows. |
| Window RANK and DENSE_RANK | Active | 1.624,95 μs | 199,95 μs | -1.425,00 μs | -712,68% | :x: | Backlog benchmark for ranking window functions. |
| Window ROW_NUMBER | Active | 776,34 μs | 2.445,65 μs | 1.669,31 μs | 68,26% | :white_check_mark: | Backlog benchmark for ROW_NUMBER window function. |
| **Batch** |  |  |  |  |  |  |  |
| Batch insert 10 | Active | 3.432,70 μs | 63.677,93 μs | 60.245,23 μs | 94,61% | :white_check_mark: | Multi-statement / runner-oriented batch insert scenario. |
| Batch insert 100 | Active | 11.914,68 μs | 102.718,78 μs | 90.804,10 μs | 88,4% | :white_check_mark: | Multi-statement / runner-oriented batch insert 100 scenario. |
| Batch mixed read/write | Active | 3.905,22 μs | 66.298,82 μs | 62.393,60 μs | 94,11% | :white_check_mark: | Mixed DML and query batch flow closer to real application scripts. |
| Batch non-query | Active | 3.046,37 μs | 61.195,10 μs | 58.148,73 μs | 95,02% | :white_check_mark: | Benchmark for pure non-query batch execution. |
| Batch reader multi-result | Active | 3.291,38 μs | 67.508,60 μs | 64.217,23 μs | 95,12% | :white_check_mark: | ExecuteReader and multi-result batch flow. |
| Batch row count in batch | Deprecated | 2.764,95 μs | N/A | - | - | - | Alias benchmark for the batched row-count flow. |
| Batch scalar | Active | 2.801,63 μs | 61.136,56 μs | 58.334,93 μs | 95,42% | :white_check_mark: | Multi-statement scalar pipeline benchmark. |
| Batch transaction control | Active | 2.661,42 μs | 56.780,44 μs | 54.119,02 μs | 95,31% | :white_check_mark: | Batch flow with BEGIN/COMMIT/ROLLBACK or equivalent transaction control. |
| Insert batch 10 | Active | 5.403,34 μs | 156.616,96 μs | 151.213,62 μs | 96,55% | :white_check_mark: | New benchmark for smaller batch size to complement InsertBatch100. |
| Insert batch 100 | Active | 26.211,41 μs | 1.087.534,12 μs | 1.061.322,71 μs | 97,59% | :white_check_mark: |  |
| Insert batch 100 parallel | Active | 25.520,08 μs | 461.983,82 μs | 436.463,74 μs | 94,48% | :white_check_mark: | Priority benchmark to measure concurrent batch insert throughput. |
| Parse multi-statement batch | Active | 14,25 μs | 21,73 μs | 7,48 μs | 34,42% | :white_check_mark: | Parser benchmark for multi-statement scripts and batch splitting. |
| Row count in batch | Active | 2.383,96 μs | 72.900,95 μs | 70.516,99 μs | 96,73% | :white_check_mark: | Rowcount tracking across batch statements. |
| **Core** |  |  |  |  |  |  |  |
| All rows count | Active | 1.019,22 μs | N/A | - | - | - | Count the rows returned by a select over the seeded users table. |
| All rows snapshot | Active | 858,85 μs | N/A | - | - | - | Capture the ordered Name snapshot returned by a select over the seeded users table. |
| Check constraints invalid insert | Active | 2.254,02 μs | N/A | - | - | - | Attempt an insert that violates a CHECK constraint. |
| Check constraints invalid update | Active | 2.874,25 μs | N/A | - | - | - | Attempt an update that violates a CHECK constraint. |
| Check constraints valid insert | Active | 2.696,28 μs | N/A | - | - | - | Insert a row that satisfies the configured CHECK constraints. |
| Connection open | Active | 67,30 μs | 33.203,57 μs | 33.136,27 μs | 99,8% | :white_check_mark: |  |
| Delete by PK | Active | 2.858,63 μs | 63.044,46 μs | 60.185,84 μs | 95,47% | :white_check_mark: |  |
| Insert custom start id | Active | 3.653,86 μs | 65.554,92 μs | 61.901,06 μs | 94,43% | :white_check_mark: | Insert rows starting from a custom id. |
| Insert default columns | Active | 3.159,65 μs | N/A | - | - | - | Insert a row while omitting the default-backed columns. |
| Insert NOT NULL without default | Active | 963,18 μs | N/A | - | - | - | Attempt an insert that omits a required NOT NULL column. |
| Insert nullable columns | Active | 1.934,52 μs | N/A | - | - | - | Insert a row while omitting nullable columns. |
| Insert single row | Active | 3.067,14 μs | 40.820,50 μs | 37.753,36 μs | 92,49% | :white_check_mark: |  |
| Parameter date and currency matrix | Active | 2.284,09 μs | 39.318,01 μs | 37.033,92 μs | 94,19% | :white_check_mark: | Benchmark for typed parameter projection across date and currency values. |
| Parameter insert null round trip | Active | 3.746,82 μs | N/A | - | - | - | Benchmark for inserting nullable typed parameters and reading them back. |
| Parameter insert round trip | Active | 6.290,03 μs | N/A | - | - | - | Benchmark for inserting rows with typed parameters and reading them back. |
| Parameter insert single | Active | 3.021,96 μs | 47.949,08 μs | 44.927,12 μs | 93,7% | :white_check_mark: | Benchmark for binding parameters in a single-row INSERT. |
| Parameter projection | Active | 2.715,66 μs | 29.631,72 μs | 26.916,06 μs | 90,84% | :white_check_mark: | Benchmark for binding a broad set of parameter types in a scalar projection. |
| Parameter round trip matrix | Active | 3.968,18 μs | 53.397,72 μs | 49.429,54 μs | 92,57% | :white_check_mark: | Benchmark for a typed insert/select round trip over user columns. |
| Parameter select by id | Active | 609,74 μs | 2.465,20 μs | 1.855,46 μs | 75,27% | :white_check_mark: | Benchmark for a parameterized lookup by id over a seeded users table. |
| Parameter select by name | Active | 701,54 μs | 2.031,92 μs | 1.330,38 μs | 65,47% | :white_check_mark: | Benchmark for a parameterized lookup by name over a seeded users table. |
| Parameter type matrix | Active | 2.598,16 μs | 25.694,40 μs | 23.096,24 μs | 89,89% | :white_check_mark: | Benchmark for typed parameter projection across text, numeric, temporal, GUID, and binary values. |
| Parameter update/delete round trip | Active | 4.029,78 μs | N/A | - | - | - | Parameterized update and delete round trip over the users table. |
| Row count after insert | Active | 2.396,39 μs | 41.093,05 μs | 38.696,66 μs | 94,17% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-insert tracking. |
| Row count after select | Active | 460,50 μs | 2.671,19 μs | 2.210,69 μs | 82,76% | :white_check_mark: | FOUND_ROWS()/rowcount-style post-select tracking. |
| Row count after update | Active | 2.552,21 μs | 82.595,04 μs | 80.042,83 μs | 96,91% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-update tracking. |
| Select by PK | Active | 408,62 μs | 1.993,36 μs | 1.584,74 μs | 79,5% | :white_check_mark: |  |
| Select join | Active | 1.060,68 μs | 2.193,24 μs | 1.132,56 μs | 51,64% | :white_check_mark: |  |
| Join count | Active | 966,84 μs | N/A | - | - | - | Count the joined rows returned by the users and orders join. |
| Sequence CASE/WHERE matrix | Active | 565,76 μs | N/A | - | - | - | Evaluate sequence values inside CASE and WHERE predicates. |
| Sequence current value | Active | 661,16 μs | N/A | - | - | - | Read the current value from a database sequence after consumption. |
| Sequence expression filter | Active | 3.686,83 μs | N/A | - | - | - | Use a sequence expression inside a filtered query. |
| Sequence insert expression | Active | 4.659,83 μs | N/A | - | - | - | Insert rows using a sequence expression inside VALUES. |
| Sequence insert round-trip | Active | 4.371,53 μs | N/A | - | - | - | Insert rows using sequence-generated keys and read them back. |
| Sequence join aggregate | Active | 12.795,07 μs | N/A | - | - | - | Join sequence-driven rows and aggregate the results. |
| Sequence next value | Active | 505,53 μs | 31.851,68 μs | 31.346,16 μs | 98,41% | :white_check_mark: |  |
| Sequence select projection | Active | 510,59 μs | N/A | - | - | - | Project the next sequence value in a SELECT query. |
| Sequence temporal matrix | Active | 2.526,18 μs | N/A | - | - | - | Combine sequence values with temporal expressions. |
| Stored procedure call | Active | 364,40 μs | 6,68 μs | -357,72 μs | -5355,09% | :x: | Benchmark for calling a registered stored procedure in the mock runtime. |
| Typed field and function blend | Active | 7.606,91 μs | 124.487,50 μs | 116.880,59 μs | 93,89% | :white_check_mark: | Typed inserts followed by common scalar functions over numeric, text, and temporal columns. |
| Typed field calculation matrix | Active | 7.011,18 μs | 57.566,45 μs | 50.555,27 μs | 87,82% | :white_check_mark: | Large projection query over typed columns with casts, arithmetic, and predicates. |
| Typed field cast calculation matrix | Active | 8.029,09 μs | 64.012,58 μs | 55.983,49 μs | 87,46% | :white_check_mark: | Typed inserts followed by casts, arithmetic, and boolean-style calculations. |
| Typed field compound predicate matrix | Active | 4.016,26 μs | 82.396,40 μs | 78.380,14 μs | 95,13% | :white_check_mark: | Typed inserts followed by a compound predicate count over text and null checks. |
| Typed field function matrix | Active | 6.355,83 μs | 74.654,10 μs | 68.298,28 μs | 91,49% | :white_check_mark: | Large projection query over typed columns with common SQL functions. |
| Typed field null comparison matrix | Active | 7.498,33 μs | 72.957,43 μs | 65.459,10 μs | 89,72% | :white_check_mark: | Typed inserts followed by null-handling and comparison predicates. |
| Typed field predicate matrix | Active | 4.435,55 μs | 58.564,14 μs | 54.128,59 μs | 92,43% | :white_check_mark: | Typed inserts followed by LIKE, BETWEEN, and null predicates. |
| Typed field storage matrix | Active | 6.294,94 μs | 83.054,20 μs | 76.759,26 μs | 92,42% | :white_check_mark: | Insert and read back a wide typed column matrix with boundary values. |
| Typed field text case matrix | Active | 7.013,48 μs | 66.736,83 μs | 59.723,36 μs | 89,49% | :white_check_mark: | Typed inserts followed by case conversion, trimming, and text predicates. |
| Typed field text length matrix | Active | 7.575,63 μs | 71.323,22 μs | 63.747,60 μs | 89,38% | :white_check_mark: | Typed inserts followed by text length, trim, and comparison projections. |
| Update by PK | Active | 2.982,85 μs | 81.915,90 μs | 78.933,05 μs | 96,36% | :white_check_mark: |  |
| Update/delete round trip | Active | 3.428,18 μs | 75.912,44 μs | 72.484,27 μs | 95,48% | :white_check_mark: | Update one row and delete another row in a single benchmark flow. |
| Upsert | Active | 2.480,22 μs | 84.177,63 μs | 81.697,41 μs | 97,05% | :white_check_mark: |  |
| **Dialect** |  |  |  |  |  |  |  |
| APPROX_COUNT_DISTINCT | Active | 733,26 μs | N/A | - | - | - | Benchmark for APPROX_COUNT_DISTINCT. |
| Compression | Active | 997,76 μs | N/A | - | - | - | Benchmark for COMPRESS and DECOMPRESS. |
| DB2 alias math | Active | 6,71 μs | N/A | - | - | - | Benchmark for ABSVAL, MOD, TRUNC, and TRUNCATE. |
| Execute block SQLSTATE 23000 | Active | N/A | N/A | - | - | - | Firebird EXECUTE BLOCK benchmark that traps SQLSTATE 23000. |
| Firebird alias math | Active | 7,50 μs | N/A | - | - | - | Benchmark for ABSVAL, BIN, COSH, SINH, TANH, and TRUNC. |
| FORMAT | Active | 360,35 μs | N/A | - | - | - | Benchmark for FORMAT. |
| FORMATMESSAGE | Active | 477,08 μs | N/A | - | - | - | Benchmark for FORMATMESSAGE. |
| Greatest/least/mod | Active | 5,28 μs | N/A | - | - | - | Benchmark for GREATEST, LEAST, and MOD. |
| ISJSON | Active | 391,66 μs | N/A | - | - | - | Benchmark for ISJSON. |
| Math COT | Active | 353,32 μs | N/A | - | - | - | Benchmark for COT and related inverse-trigonometric math. |
| Math functions | Active | 2.347,00 μs | N/A | - | - | - | Benchmark for ABS, CEIL/CEILING, DEGREES, FLOOR, LN/LOG10, POWER, RADIANS, ROUND, SIGN, SQRT, and SQUARE. |
| Math LOG2 | Active | 4,94 μs | N/A | - | - | - | Benchmark for LOG2. |
| Math LOG base | Active | 439,29 μs | N/A | - | - | - | Benchmark for an explicit-base LOG function. |
| Math PI | Active | 372,72 μs | N/A | - | - | - | Benchmark for PI. |
| Math RAND | Active | 345,98 μs | N/A | - | - | - | Benchmark for RAND. |
| Math remainder | Active | 5,90 μs | N/A | - | - | - | Benchmark for REMAINDER or MOD-style math operations. |
| Math transcendental functions | Active | 1.605,50 μs | N/A | - | - | - | Benchmark for ACOS, ASIN, ATAN, ATAN2, COS, EXP, SIN, and TAN. |
| Math TRUNC | Active | 6,72 μs | N/A | - | - | - | Benchmark for TRUNC and optional scale variants. |
| MySQL utility math | Active | 6,71 μs | N/A | - | - | - | Benchmark for BIN, GREATEST, LEAST, LOG2, MOD, POW, and TRUNCATE. |
| Parse family | Active | 1.102,46 μs | N/A | - | - | - | Benchmark for PARSE, TRY_CONVERT, and TRY_PARSE. |
| Parse string aggregate within group | Active | 9,82 μs | 12,44 μs | 2,62 μs | 21,06% | :white_check_mark: | Parser benchmark for ordered-set aggregate syntax. |
| Percentile aggregate functions | Active | 1.174,65 μs | N/A | - | - | - | Benchmark for PERCENTILE_CONT and PERCENTILE_DISC. |
| SCOPE_IDENTITY | Active | 1.404,28 μs | N/A | - | - | - | Benchmark for SCOPE_IDENTITY. |
| SOUNDEX | Active | 592,48 μs | N/A | - | - | - | Benchmark for SOUNDEX and DIFFERENCE. |
| SQL Server aggregate functions | Active | 1.125,87 μs | N/A | - | - | - | Benchmark for SQL Server aggregate scalar functions. |
| SQL Server context functions | Active | 1.153,54 μs | N/A | - | - | - | Benchmark for SQL Server context scalar functions. |
| SQL Server metadata functions | Active | 404,40 μs | N/A | - | - | - | Benchmark for SQL Server metadata scalar functions. |
| SQL Server session functions | Active | 2.060,48 μs | N/A | - | - | - | Benchmark for SQL Server session scalar functions. |
| SQL Server special functions | Active | 1.725,12 μs | N/A | - | - | - | Benchmark for SQL Server special scalar functions. |
| SQL Server system functions | Active | 509,78 μs | N/A | - | - | - | Benchmark for SQL Server system scalar functions. |
| SQL Server transaction state functions | Active | 559,55 μs | N/A | - | - | - | Benchmark for SQL Server transaction-state scalar functions. |
| String aggregate | Active | 666,86 μs | 1.629,18 μs | 962,32 μs | 59,07% | :white_check_mark: |  |
| String aggregate custom separator | Active | 900,25 μs | 1.306,40 μs | 406,15 μs | 31,09% | :white_check_mark: | Aggregate concatenation with custom separator benchmark. |
| String aggregate distinct | Active | 1.125,40 μs | 2.072,09 μs | 946,69 μs | 45,69% | :white_check_mark: | DISTINCT aggregate concatenation benchmark. |
| String aggregate group case matrix | Active | 2.254,14 μs | N/A | - | - | - | Grouped string aggregation matrix with CASE and COALESCE. |
| String aggregate large group | Active | 746,20 μs | 1.893,62 μs | 1.147,42 μs | 60,59% | :white_check_mark: | Large-group concatenation benchmark to stress aggregation engine. |
| String aggregate ordered | Active | 1.200,78 μs | 3.083,53 μs | 1.882,75 μs | 61,06% | :white_check_mark: | Ordered STRING_AGG / GROUP_CONCAT / LISTAGG benchmark. |
| String aggregate summary matrix | Active | 1.329,64 μs | N/A | - | - | - | Summary matrix combining ordered concatenation and row-count checks. |
| String aggregation group case matrix | Active | 3.185,26 μs | N/A | - | - | - | Alias benchmark for the grouped string aggregation matrix. |
| String aggregation summary matrix | Deprecated | 1.591,58 μs | N/A | - | - | - | Alias benchmark for the string aggregation summary matrix. |
| String aggregation variants | Active | 4.385,12 μs | N/A | - | - | - | Composite benchmark for the plain, ordered, distinct, custom-separator, and large-group string aggregation flows. |
| String basic functions | Active | 768,86 μs | N/A | - | - | - | Benchmark for LEN, LTRIM, RTRIM, and UNICODE. |
| STRING_ESCAPE | Active | 517,17 μs | N/A | - | - | - | Benchmark for STRING_ESCAPE. |
| SQL Server string metadata functions | Active | 766,55 μs | N/A | - | - | - | Benchmark for PARSENAME, QUOTENAME, and STR. |
| SQL Server string utility functions | Active | 1.588,72 μs | N/A | - | - | - | Benchmark for ASCII, CHARINDEX, BINARY_CHECKSUM, CHECKSUM, REPLICATE, REVERSE, SPACE, and STUFF. |
| TRANSLATE | Active | 439,24 μs | N/A | - | - | - | Benchmark for TRANSLATE. |
| **Json** |  |  |  |  |  |  |  |
| JSON each from array | Active | 1,75 μs | N/A | - | - | - | Read rows from json_each over a JSON array. |
| JSON each from object | Active | 6,45 μs | N/A | - | - | - | Read rows from json_each over a JSON object. |
| JSON insert cast | Active | 197,00 μs | 1.574,08 μs | 1.377,08 μs | 87,48% | :white_check_mark: | JSON insert/extract flow including type coercion and cast overhead. |
| JSON insert cast returns null | Active | 186,69 μs | N/A | - | - | - | Alias benchmark for the JSON insert/cast flow when the provider returns null. |
| JSON missing path read | Active | 230,75 μs | N/A | - | - | - | Path-oriented JSON extraction when the target path is absent. |
| JSON missing path returns null | Deprecated | 231,58 μs | N/A | - | - | - | Alias benchmark for a missing JSON path that returns null. |
| JSON_MODIFY replace | Active | 568,67 μs | N/A | - | - | - | Replace a nested JSON value with JSON_MODIFY. |
| JSON path read | Active | 173,74 μs | 1.938,36 μs | 1.764,62 μs | 91,04% | :white_check_mark: | Path-oriented JSON extraction with nested traversal. |
| JSON_QUERY root fragment | Active | 226,62 μs | N/A | - | - | - | Read a raw root fragment with JSON_QUERY. |
| JSON scalar read | Active | 172,08 μs | 1.556,18 μs | 1.384,10 μs | 88,94% | :white_check_mark: | JSON_VALUE / JSON_EXTRACT / operator-based scalar access. |
| JSON tree structure | Active | 5,61 μs | N/A | - | - | - | Read rows from json_tree over JSON. |
| JSON typed field matrix | Active | 8.817,88 μs | 82.198,42 μs | 73.380,55 μs | 89,27% | :white_check_mark: | Large projection query over JSON profile columns and typed fields. |
| OPENJSON array | Active | 479,10 μs | N/A | - | - | - | Read rows from OPENJSON over a JSON array. |
| Parse JSON extract | Active | 9,25 μs | 8,55 μs | -0,70 μs | -8,19% | :x: | Parser benchmark for JSON path extraction expressions. |
| **Setup** |  |  |  |  |  |  |  |
| Create schema | Active | 1.315,63 μs | 33.979,42 μs | 32.663,80 μs | 96,13% | :white_check_mark: |  |
| Create table | Active | N/A | N/A | - | - | - | Create the benchmark users table. |
| Create table with FK | Active | 2.525,03 μs | 82.533,10 μs | 80.008,08 μs | 96,94% | :white_check_mark: | Create the benchmark users and orders tables with a foreign-key relationship. |
| Create table with FK insert | Active | 2.373,54 μs | 74.122,56 μs | 71.749,02 μs | 96,8% | :white_check_mark: | Create the foreign-key tables and insert a referenced row. |
| Drop table | Active | 1.631,72 μs | 26.301,25 μs | 24.669,53 μs | 93,8% | :white_check_mark: | Drop the benchmark users table created by the DDL workflow. |
| Insert in table with FK | Deprecated | 2.586,93 μs | N/A | - | - | - | Alias benchmark for the foreign-key table insert flow. |
| **Temporal** |  |  |  |  |  |  |  |
| Date scalar | Active | 139,20 μs | 2.177,52 μs | 2.038,32 μs | 93,61% | :white_check_mark: |  |
| Scalar temporal matrix | Active | 933,40 μs | N/A | - | - | - | Composite benchmark for date scalar, current timestamp, DATEADD, and current-time predicate/order flows. |
| Temporal arithmetic matrix | Active | 7.571,07 μs | 84.099,64 μs | 76.528,57 μs | 91% | :white_check_mark: | Large projection query over temporal arithmetic and fallback logic. |
| Temporal comparison matrix | Active | 6.588,51 μs | 67.641,16 μs | 61.052,65 μs | 90,26% | :white_check_mark: | Large projection query over temporal comparisons and fallback logic. |
| Temporal current timestamp | Active | 142,66 μs | 1.798,30 μs | 1.655,64 μs | 92,07% | :white_check_mark: | CURRENT_TIMESTAMP / NOW / GETDATE / SYSTIMESTAMP benchmark. |
| Temporal DATEADD | Active | 437,14 μs | 1.801,08 μs | 1.363,94 μs | 75,73% | :white_check_mark: | DATEADD / DATE_ADD / TIMESTAMPADD cross-dialect benchmark. |
| Temporal DATEDIFF_BIG | Active | 1.228,12 μs | N/A | - | - | - | DATEDIFF_BIG benchmark for large-span differences. |
| Temporal DATETRUNC | Active | 2.060,85 μs | N/A | - | - | - | DATETRUNC benchmark for SQL Server-compatible providers. |
| Temporal EOMONTH | Active | 456,83 μs | N/A | - | - | - | EOMONTH benchmark for month-end calculation. |
| Temporal field matrix | Active | 5.913,10 μs | 68.205,60 μs | 62.292,50 μs | 91,33% | :white_check_mark: | Large projection query over temporal columns and typed fields. |
| Temporal FROMPARTS | Active | 1.819,62 μs | N/A | - | - | - | DATEFROMPARTS, DATETIMEFROMPARTS, and related constructor benchmark. |
| Temporal NOW in ORDER BY | Active | 551,28 μs | 2.524,03 μs | 1.972,75 μs | 78,16% | :white_check_mark: | Sort/order benchmark involving current time expressions. |
| Temporal NOW in WHERE | Active | 187,25 μs | 1.884,43 μs | 1.697,18 μs | 90,06% | :white_check_mark: | Predicate evaluation with current time function. |
| Temporal time zone offset | Active | 2.949,95 μs | N/A | - | - | - | DATEPART, DATENAME, TODATETIMEOFFSET, and SWITCHOFFSET benchmark. |
| **Transactions** |  |  |  |  |  |  |  |
| Nested savepoint flow | Active | 3.559,98 μs | 75.675,42 μs | 72.115,44 μs | 95,3% | :white_check_mark: | Benchmark for nested savepoint orchestration in realistic transactional flows. |
| Parameter transaction commit | Active | 5.152,02 μs | 64.331,53 μs | 59.179,51 μs | 91,99% | :white_check_mark: | Commit typed parameter inserts inside a transaction. |
| Parameter transaction rollback | Active | 2.643,16 μs | 47.570,25 μs | 44.927,09 μs | 94,44% | :white_check_mark: | Roll back typed parameter inserts inside a transaction. |
| Release savepoint | Active | 5,10 μs | 8,23 μs | 3,13 μs | 37,99% | :white_check_mark: | Benchmark for RELEASE SAVEPOINT handling. |
| Rollback to savepoint | Active | 2.659,19 μs | 40.902,68 μs | 38.243,49 μs | 93,5% | :white_check_mark: | Benchmark for rollback-to-savepoint and snapshot restoration. |
| Savepoint create | Active | 28,08 μs | 3.626,36 μs | 3.598,29 μs | 99,23% | :white_check_mark: | Benchmark for SAVEPOINT creation cost and transaction state tracking. |
| Transactional update/delete commit | Active | 4.210,63 μs | 113.731,87 μs | 109.521,25 μs | 96,3% | :white_check_mark: | Commit an update/delete workflow inside one transaction. |
| Transaction commit | Active | 2.975,18 μs | 49.858,70 μs | 46.883,52 μs | 94,03% | :white_check_mark: |  |
| Transaction rollback | Active | 2.663,38 μs | 33.038,80 μs | 30.375,43 μs | 91,94% | :white_check_mark: |  |

Source files:
- ./../../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.SqlServer_DbSqlLikeMem_Benchmarks-report.html
- ./../../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.SqlServer_Testcontainers_Benchmarks-report.html

## SQL Azure

| Feature | Status | DbSqlLikeMem | External | Diff | Percent | Result | Description |
|---|:---:|---:|---:|---:|---:|:---:|:---:|
| **AdvancedQuery** |  |  |  |  |  |  |  |
| Apply temporal composite | Active | 3.238,75 μs | N/A | - | - | - | Composite benchmark that combines CROSS APPLY, OUTER APPLY, and temporal joins. |
| Apply window temporal composite | Active | 4.125,65 μs | N/A | - | - | - | Composite benchmark that combines CROSS APPLY, OUTER APPLY, and window-temporal joins. |
| Batch returning insert | Deprecated | 3.399,76 μs | N/A | - | - | - | Alias benchmark for the batch insert returning flow. |
| BETWEEN predicate | Active | 428,24 μs | N/A | - | - | - | BETWEEN predicate benchmark over the seeded users table. |
| Cross apply projection | Active | 1.011,73 μs | N/A | - | - | - | Complex query benchmark using CROSS APPLY or LATERAL semantics. |
| CTE materialized hint | Active | 6,03 μs | N/A | - | - | - | CTE query that uses a MATERIALIZED hint when the provider supports it. |
| CTE simple | Active | 557,40 μs | N/A | - | - | - | Backlog benchmark for common table expressions. |
| Distinct LIKE order by ordinal matrix | Active | 602,74 μs | N/A | - | - | - | DISTINCT projection with a text filter ordered by ordinal position. |
| Distinct ON projection | Active | 6,02 μs | N/A | - | - | - | DISTINCT ON projection over users and orders. |
| Distinct order by ordinal matrix | Active | 649,48 μs | N/A | - | - | - | DISTINCT projection ordered by ordinal position. |
| Distinct projection | Active | 658,42 μs | N/A | - | - | - | Complex query benchmark for DISTINCT projection paths. |
| Equal predicate | Active | 542,10 μs | N/A | - | - | - | Equality predicate benchmark over the seeded users table. |
| FOR JSON PATH projection | Active | 1.197,93 μs | N/A | - | - | - | Projection benchmark for FOR JSON PATH over the users table. |
| Greater-than-or-equal predicate | Active | 481,72 μs | N/A | - | - | - | Greater-than-or-equal predicate benchmark over the seeded users table. |
| Greater-than predicate | Active | 408,99 μs | N/A | - | - | - | Greater-than predicate benchmark over the seeded users table. |
| Group by HAVING | Active | 821,60 μs | N/A | - | - | - | Complex query benchmark for GROUP BY ... HAVING. |
| Group by name having matrix | Active | 590,80 μs | N/A | - | - | - | Group users by Name with HAVING filtering. |
| Group by name initial matrix | Active | 2.968,42 μs | N/A | - | - | - | Group users by their initial letter and aggregate the counts. |
| Group by ordinal matrix | Active | 4,58 μs | N/A | - | - | - | Group users by ordinal position. |
| IN-list predicate | Active | 590,81 μs | N/A | - | - | - | IN-list predicate benchmark over the seeded users table. |
| Join cast null matrix | Active | 1.558,05 μs | N/A | - | - | - | Joined users-and-orders projection with casts and null handling. |
| Join cast text comparison matrix | Active | 1.669,15 μs | N/A | - | - | - | Joined users-and-orders projection with text casts and comparisons. |
| Join distinct case matrix | Active | 1.078,43 μs | N/A | - | - | - | Joined users-and-orders projection with DISTINCT counts and CASE expressions. |
| Join distinct HAVING matrix | Active | 2.137,52 μs | N/A | - | - | - | Joined users-and-orders projection with DISTINCT counts and HAVING filtering. |
| Join HAVING cast matrix | Active | 2.600,36 μs | N/A | - | - | - | Joined users-and-orders projection with HAVING filters and casts. |
| Join length numeric matrix | Active | 1.815,56 μs | N/A | - | - | - | Joined users-and-orders projection with text-length and numeric comparisons. |
| Join null aggregate matrix | Active | 1.826,74 μs | N/A | - | - | - | Joined users-and-orders projection with null-handling aggregates. |
| Join temporal matrix | Active | 1.517,90 μs | N/A | - | - | - | Joined temporal comparison matrix. |
| Join text case length matrix | Active | 1.365,55 μs | N/A | - | - | - | Joined users-and-orders projection with text-case, length, and aggregate comparisons. |
| Join typed expression matrix | Active | 1.503,45 μs | N/A | - | - | - | Joined users-and-orders projection with typed expressions and aggregates. |
| Join window aggregate temporal matrix | Active | 3.597,03 μs | N/A | - | - | - | Joined window, aggregate, and temporal matrix. |
| Join window matrix | Active | 1.155,70 μs | N/A | - | - | - | Joined window-function matrix. |
| Join window temporal matrix | Active | 1.837,23 μs | N/A | - | - | - | Joined window-function matrix with temporal comparisons. |
| Less-than-or-equal predicate | Active | 572,04 μs | N/A | - | - | - | Less-than-or-equal predicate benchmark over the seeded users table. |
| Less-than predicate | Active | 485,08 μs | N/A | - | - | - | Less-than predicate benchmark over the seeded users table. |
| LIKE predicate | Active | 734,60 μs | N/A | - | - | - | LIKE predicate benchmark over the seeded users table. |
| Merge basic | Deprecated | 3.473,38 μs | N/A | - | - | - | Provider-specific alias for the upsert path. |
| Merge insert then update | Active | 6,05 μs | N/A | - | - | - | Insert a row with merge and then update the same row with a second merge. |
| Multi-join aggregate | Active | 885,73 μs | N/A | - | - | - | Complex query benchmark for repeated joins with aggregate cardinality. |
| Name pagination matrix | Active | 615,56 μs | N/A | - | - | - | Paginate a seeded users table ordered by Name. |
| Not equal predicate | Active | 549,04 μs | N/A | - | - | - | Not-equal predicate benchmark over the seeded users table. |
| NOT IN subquery NULL | Active | 1.223,60 μs | N/A | - | - | - | NOT IN subquery benchmark with a NULL branch. |
| NOT LIKE predicate | Active | 456,72 μs | N/A | - | - | - | NOT LIKE predicate benchmark over the seeded users table. |
| Order by Name descending matrix | Active | 423,48 μs | N/A | - | - | - | Order the seeded users table by Name in descending order. |
| Order by Name matrix | Active | 483,31 μs | N/A | - | - | - | Order the seeded users table by Name. |
| Order by ordinal matrix | Active | 706,21 μs | N/A | - | - | - | Order the seeded users table by ordinal position. |
| Outer apply projection | Active | 1.110,30 μs | N/A | - | - | - | Complex query benchmark using OUTER APPLY or LEFT LATERAL semantics. |
| Paged name projection | Active | 579,02 μs | pending | - | - | - | Complex query benchmark for ordered pagination across dialects. |
| Parse auto-dialect TOP/LIMIT/FETCH | Active | 12,32 μs | N/A | - | - | - | Parser benchmark for automatic pagination dialect adaptation. |
| Parse complex join | Active | 12,42 μs | N/A | - | - | - | Parser-focused benchmark for larger join trees and predicates. |
| Parse insert returning | Active | 15,24 μs | N/A | - | - | - | Parser benchmark for INSERT ... RETURNING flows. |
| Parse on conflict do update | Active | 13,80 μs | N/A | - | - | - | Parser benchmark for PostgreSQL/SQLite style UPSERT syntax handling. |
| Parse simple select | Active | 11,77 μs | N/A | - | - | - | Parser-focused benchmark to isolate simple SELECT parsing cost. |
| Partition pruning select | Active | 792,83 μs | N/A | - | - | - | Backlog benchmark for partition-pruned read paths. |
| Pivot count | Active | 663,12 μs | N/A | - | - | - | Backlog benchmark for PIVOT/UNPIVOT style transformation. |
| Relational composite | Active | 10.581,70 μs | N/A | - | - | - | Composite benchmark that chains the core relational query flows. |
| Returning insert | Active | 2.980,98 μs | N/A | - | - | - | MariaDB-specific INSERT RETURNING benchmark; other providers fall back to a plain insert path. |
| Returning update | Deprecated | 3.269,30 μs | N/A | - | - | - | Provider-specific alias for a plain update/readback path when RETURNING or OUTPUT is unavailable. |
| Apply projection | Active | 2.036,63 μs | N/A | - | - | - | Combined CROSS APPLY and OUTER APPLY projection benchmark. |
| Select BETWEEN LIKE ORDER BY | Active | 492,49 μs | pending | - | - | - | Combined predicate and ordering benchmark using BETWEEN, LIKE, and ORDER BY. |
| Select correlated count | Active | 1.138,40 μs | N/A | - | - | - | Complex query benchmark using a correlated COUNT subquery in a predicate. |
| Select EXISTS predicate | Active | 629,88 μs | N/A | - | - | - | Complex query benchmark using EXISTS with a correlated subquery. |
| Select IN subquery | Active | 899,76 μs | N/A | - | - | - | Complex query benchmark using an IN sub-select predicate. |
| Select LEFT JOIN anti-join | Active | 806,62 μs | pending | - | - | - | Complex query benchmark using LEFT JOIN ... IS NULL anti-join semantics. |
| Select NOT EXISTS predicate | Active | 637,02 μs | pending | - | - | - | Complex query benchmark using NOT EXISTS with a correlated subquery. |
| Select NOT IN subquery | Active | 996,38 μs | pending | - | - | - | Complex query benchmark using a NOT IN sub-select predicate. |
| Range and pivot | Active | 4.127,75 μs | N/A | - | - | - | Combined range filtering and pivot-style aggregation benchmark. |
| Select scalar CASE matrix | Active | 1.273,88 μs | pending | - | - | - | Complex query benchmark combining scalar subqueries and CASE expressions. |
| Select scalar subquery | Active | 725,50 μs | N/A | - | - | - | Complex query benchmark using a scalar sub-select. |
| Scalar subquery CASE matrix | Active | 1.757,50 μs | N/A | - | - | - | Scalar subquery CASE matrix benchmark. |
| Window functions | Active | 1.477,60 μs | N/A | - | - | - | Combined row-number, lag, and lead benchmark. |
| STRING_SPLIT projection | Active | 860,90 μs | N/A | - | - | - | Projection benchmark for STRING_SPLIT over a user email column. |
| UNION ALL projection | Active | 589,20 μs | N/A | - | - | - | Complex query benchmark for UNION ALL over compatible projections. |
| UNION projection | Active | 772,75 μs | pending | - | - | - | Complex query benchmark for UNION over compatible projections. |
| Upsert insert then update | Active | 5.148,90 μs | N/A | - | - | - | Insert a row with upsert and then update the same row with a second upsert. |
| Window FIRST_VALUE and LAST_VALUE | Active | 699,60 μs | pending | - | - | - | Backlog benchmark for first/last value window functions. |
| Window LAG | Active | 696,44 μs | N/A | - | - | - | Backlog benchmark for LAG/analytic window processing. |
| Window LEAD | Active | 667,86 μs | pending | - | - | - | Backlog benchmark for LEAD/analytic window processing. |
| Window NTH_VALUE | Active | 0,32 μs | pending | - | - | - | Backlog benchmark for NTH_VALUE window function. |
| Window NTILE | Active | 727,61 μs | pending | - | - | - | Backlog benchmark for NTILE distribution windows. |
| Window PERCENT_RANK and CUME_DIST | Active | 1.108,47 μs | pending | - | - | - | Backlog benchmark for percentile distribution windows. |
| Window RANK and DENSE_RANK | Active | 1.543,60 μs | pending | - | - | - | Backlog benchmark for ranking window functions. |
| Window ROW_NUMBER | Active | 580,60 μs | N/A | - | - | - | Backlog benchmark for ROW_NUMBER window function. |
| **Batch** |  |  |  |  |  |  |  |
| Batch insert 10 | Active | 3.369,32 μs | N/A | - | - | - | Multi-statement / runner-oriented batch insert scenario. |
| Batch insert 100 | Active | 12.955,36 μs | N/A | - | - | - | Multi-statement / runner-oriented batch insert 100 scenario. |
| Batch mixed read/write | Active | 3.807,56 μs | N/A | - | - | - | Mixed DML and query batch flow closer to real application scripts. |
| Batch non-query | Active | 3.066,19 μs | N/A | - | - | - | Benchmark for pure non-query batch execution. |
| Batch reader multi-result | Active | 3.099,08 μs | N/A | - | - | - | ExecuteReader and multi-result batch flow. |
| Batch row count in batch | Deprecated | 1.990,33 μs | N/A | - | - | - | Alias benchmark for the batched row-count flow. |
| Batch scalar | Active | 3.064,31 μs | N/A | - | - | - | Multi-statement scalar pipeline benchmark. |
| Batch transaction control | Active | 2.438,73 μs | N/A | - | - | - | Batch flow with BEGIN/COMMIT/ROLLBACK or equivalent transaction control. |
| Insert batch 10 | Active | 4.685,00 μs | N/A | - | - | - | New benchmark for smaller batch size to complement InsertBatch100. |
| Insert batch 100 | Active | 22.758,85 μs | N/A | - | - | - |  |
| Insert batch 100 parallel | Active | 34.801,82 μs | N/A | - | - | - | Priority benchmark to measure concurrent batch insert throughput. |
| Parse multi-statement batch | Active | 14,00 μs | N/A | - | - | - | Parser benchmark for multi-statement scripts and batch splitting. |
| Row count in batch | Active | 2.912,63 μs | N/A | - | - | - | Rowcount tracking across batch statements. |
| **Core** |  |  |  |  |  |  |  |
| All rows count | Active | 1.565,92 μs | N/A | - | - | - | Count the rows returned by a select over the seeded users table. |
| All rows snapshot | Active | 1.727,94 μs | N/A | - | - | - | Capture the ordered Name snapshot returned by a select over the seeded users table. |
| Check constraints invalid insert | Active | 1.709,66 μs | N/A | - | - | - | Attempt an insert that violates a CHECK constraint. |
| Check constraints invalid update | Active | 2.854,78 μs | N/A | - | - | - | Attempt an update that violates a CHECK constraint. |
| Check constraints valid insert | Active | 2.988,05 μs | N/A | - | - | - | Insert a row that satisfies the configured CHECK constraints. |
| Connection open | Active | 64,88 μs | N/A | - | - | - |  |
| Delete by PK | Active | 2.920,76 μs | N/A | - | - | - |  |
| Insert custom start id | Active | 3.239,80 μs | N/A | - | - | - | Insert rows starting from a custom id. |
| Insert default columns | Active | 4.126,99 μs | N/A | - | - | - | Insert a row while omitting the default-backed columns. |
| Insert NOT NULL without default | Active | 803,85 μs | N/A | - | - | - | Attempt an insert that omits a required NOT NULL column. |
| Insert nullable columns | Active | 1.765,15 μs | N/A | - | - | - | Insert a row while omitting nullable columns. |
| Insert single row | Active | 2.975,46 μs | N/A | - | - | - |  |
| Parameter date and currency matrix | Active | 2.636,00 μs | N/A | - | - | - | Benchmark for typed parameter projection across date and currency values. |
| Parameter insert null round trip | Active | 4.888,32 μs | N/A | - | - | - | Benchmark for inserting nullable typed parameters and reading them back. |
| Parameter insert round trip | Active | 6.178,02 μs | N/A | - | - | - | Benchmark for inserting rows with typed parameters and reading them back. |
| Parameter insert single | Active | 2.694,29 μs | pending | - | - | - | Benchmark for binding parameters in a single-row INSERT. |
| Parameter projection | Active | 3.558,85 μs | pending | - | - | - | Benchmark for binding a broad set of parameter types in a scalar projection. |
| Parameter round trip matrix | Active | 3.756,64 μs | N/A | - | - | - | Benchmark for a typed insert/select round trip over user columns. |
| Parameter select by id | Active | 571,35 μs | N/A | - | - | - | Benchmark for a parameterized lookup by id over a seeded users table. |
| Parameter select by name | Active | 641,98 μs | N/A | - | - | - | Benchmark for a parameterized lookup by name over a seeded users table. |
| Parameter type matrix | Active | 2.647,52 μs | N/A | - | - | - | Benchmark for typed parameter projection across text, numeric, temporal, GUID, and binary values. |
| Parameter update/delete round trip | Active | 2.739,24 μs | N/A | - | - | - | Parameterized update and delete round trip over the users table. |
| Row count after insert | Active | 2.668,18 μs | N/A | - | - | - | ROWCOUNT/ROW_COUNT/CHANGES style post-insert tracking. |
| Row count after select | Active | 283,65 μs | N/A | - | - | - | FOUND_ROWS()/rowcount-style post-select tracking. |
| Row count after update | Active | 3.492,80 μs | N/A | - | - | - | ROWCOUNT/ROW_COUNT/CHANGES style post-update tracking. |
| Select by PK | Active | 389,77 μs | N/A | - | - | - |  |
| Select join | Active | 922,64 μs | N/A | - | - | - |  |
| Join count | Active | 885,94 μs | N/A | - | - | - | Count the joined rows returned by the users and orders join. |
| Sequence CASE/WHERE matrix | Active | 674,30 μs | N/A | - | - | - | Evaluate sequence values inside CASE and WHERE predicates. |
| Sequence current value | Active | 653,63 μs | N/A | - | - | - | Read the current value from a database sequence after consumption. |
| Sequence expression filter | Active | 3.469,63 μs | N/A | - | - | - | Use a sequence expression inside a filtered query. |
| Sequence insert expression | Active | 3.497,60 μs | N/A | - | - | - | Insert rows using a sequence expression inside VALUES. |
| Sequence insert round-trip | Active | 4.589,40 μs | N/A | - | - | - | Insert rows using sequence-generated keys and read them back. |
| Sequence join aggregate | Active | 13.085,40 μs | N/A | - | - | - | Join sequence-driven rows and aggregate the results. |
| Sequence next value | Active | 597,82 μs | N/A | - | - | - |  |
| Sequence select projection | Active | 453,06 μs | N/A | - | - | - | Project the next sequence value in a SELECT query. |
| Sequence temporal matrix | Active | 2.269,74 μs | N/A | - | - | - | Combine sequence values with temporal expressions. |
| Stored procedure call | Active | 352,06 μs | N/A | - | - | - | Benchmark for calling a registered stored procedure in the mock runtime. |
| Typed field and function blend | Active | 11.640,10 μs | N/A | - | - | - | Typed inserts followed by common scalar functions over numeric, text, and temporal columns. |
| Typed field calculation matrix | Active | 6.463,78 μs | N/A | - | - | - | Large projection query over typed columns with casts, arithmetic, and predicates. |
| Typed field cast calculation matrix | Active | 6.443,63 μs | N/A | - | - | - | Typed inserts followed by casts, arithmetic, and boolean-style calculations. |
| Typed field compound predicate matrix | Active | 3.650,54 μs | N/A | - | - | - | Typed inserts followed by a compound predicate count over text and null checks. |
| Typed field function matrix | Active | 5.341,48 μs | N/A | - | - | - | Large projection query over typed columns with common SQL functions. |
| Typed field null comparison matrix | Active | 8.114,82 μs | N/A | - | - | - | Typed inserts followed by null-handling and comparison predicates. |
| Typed field predicate matrix | Active | 6.156,90 μs | N/A | - | - | - | Typed inserts followed by LIKE, BETWEEN, and null predicates. |
| Typed field storage matrix | Active | 6.238,85 μs | N/A | - | - | - | Insert and read back a wide typed column matrix with boundary values. |
| Typed field text case matrix | Active | 7.344,34 μs | N/A | - | - | - | Typed inserts followed by case conversion, trimming, and text predicates. |
| Typed field text length matrix | Active | 7.380,82 μs | N/A | - | - | - | Typed inserts followed by text length, trim, and comparison projections. |
| Update by PK | Active | 2.244,08 μs | N/A | - | - | - |  |
| Update/delete round trip | Active | 3.129,92 μs | N/A | - | - | - | Update one row and delete another row in a single benchmark flow. |
| Upsert | Active | 5.422,02 μs | N/A | - | - | - |  |
| **Dialect** |  |  |  |  |  |  |  |
| APPROX_COUNT_DISTINCT | Active | 998,76 μs | N/A | - | - | - | Benchmark for APPROX_COUNT_DISTINCT. |
| Compression | Active | 1.051,10 μs | N/A | - | - | - | Benchmark for COMPRESS and DECOMPRESS. |
| DB2 alias math | Active | 4,45 μs | N/A | - | - | - | Benchmark for ABSVAL, MOD, TRUNC, and TRUNCATE. |
| Execute block SQLSTATE 23000 | Active | N/A | N/A | - | - | - | Firebird EXECUTE BLOCK benchmark that traps SQLSTATE 23000. |
| Firebird alias math | Active | 5,00 μs | N/A | - | - | - | Benchmark for ABSVAL, BIN, COSH, SINH, TANH, and TRUNC. |
| FORMAT | Active | 408,95 μs | N/A | - | - | - | Benchmark for FORMAT. |
| FORMATMESSAGE | Active | 421,22 μs | N/A | - | - | - | Benchmark for FORMATMESSAGE. |
| Greatest/least/mod | Active | 4,36 μs | N/A | - | - | - | Benchmark for GREATEST, LEAST, and MOD. |
| ISJSON | Active | 348,36 μs | N/A | - | - | - | Benchmark for ISJSON. |
| Math COT | Active | 549,43 μs | N/A | - | - | - | Benchmark for COT and related inverse-trigonometric math. |
| Math functions | Active | 3.966,35 μs | N/A | - | - | - | Benchmark for ABS, CEIL/CEILING, DEGREES, FLOOR, LN/LOG10, POWER, RADIANS, ROUND, SIGN, SQRT, and SQUARE. |
| Math LOG2 | Active | 9,48 μs | N/A | - | - | - | Benchmark for LOG2. |
| Math LOG base | Active | 569,48 μs | N/A | - | - | - | Benchmark for an explicit-base LOG function. |
| Math PI | Active | 477,34 μs | N/A | - | - | - | Benchmark for PI. |
| Math RAND | Active | 615,78 μs | N/A | - | - | - | Benchmark for RAND. |
| Math remainder | Active | 13,88 μs | N/A | - | - | - | Benchmark for REMAINDER or MOD-style math operations. |
| Math transcendental functions | Active | 1.053,97 μs | N/A | - | - | - | Benchmark for ACOS, ASIN, ATAN, ATAN2, COS, EXP, SIN, and TAN. |
| Math TRUNC | Active | 14,14 μs | N/A | - | - | - | Benchmark for TRUNC and optional scale variants. |
| MySQL utility math | Active | 4,93 μs | N/A | - | - | - | Benchmark for BIN, GREATEST, LEAST, LOG2, MOD, POW, and TRUNCATE. |
| Parse family | Active | 1.538,72 μs | N/A | - | - | - | Benchmark for PARSE, TRY_CONVERT, and TRY_PARSE. |
| Parse string aggregate within group | Active | 18,44 μs | N/A | - | - | - | Parser benchmark for ordered-set aggregate syntax. |
| Percentile aggregate functions | Active | 1.149,30 μs | N/A | - | - | - | Benchmark for PERCENTILE_CONT and PERCENTILE_DISC. |
| SCOPE_IDENTITY | Active | 642,02 μs | N/A | - | - | - | Benchmark for SCOPE_IDENTITY. |
| SOUNDEX | Active | 586,06 μs | N/A | - | - | - | Benchmark for SOUNDEX and DIFFERENCE. |
| SQL Server aggregate functions | Active | 942,40 μs | N/A | - | - | - | Benchmark for SQL Server aggregate scalar functions. |
| SQL Server context functions | Active | 1.045,85 μs | N/A | - | - | - | Benchmark for SQL Server context scalar functions. |
| SQL Server metadata functions | Active | 426,66 μs | N/A | - | - | - | Benchmark for SQL Server metadata scalar functions. |
| SQL Server session functions | Active | 2.081,44 μs | N/A | - | - | - | Benchmark for SQL Server session scalar functions. |
| SQL Server special functions | Active | 1.541,73 μs | N/A | - | - | - | Benchmark for SQL Server special scalar functions. |
| SQL Server system functions | Active | 297,00 μs | N/A | - | - | - | Benchmark for SQL Server system scalar functions. |
| SQL Server transaction state functions | Active | 578,23 μs | N/A | - | - | - | Benchmark for SQL Server transaction-state scalar functions. |
| String aggregate | Active | 669,04 μs | N/A | - | - | - |  |
| String aggregate custom separator | Active | 707,53 μs | N/A | - | - | - | Aggregate concatenation with custom separator benchmark. |
| String aggregate distinct | Active | 1.027,37 μs | N/A | - | - | - | DISTINCT aggregate concatenation benchmark. |
| String aggregate group case matrix | Active | 3.139,24 μs | N/A | - | - | - | Grouped string aggregation matrix with CASE and COALESCE. |
| String aggregate large group | Active | 670,82 μs | N/A | - | - | - | Large-group concatenation benchmark to stress aggregation engine. |
| String aggregate ordered | Active | 1.415,02 μs | N/A | - | - | - | Ordered STRING_AGG / GROUP_CONCAT / LISTAGG benchmark. |
| String aggregate summary matrix | Active | 1.315,63 μs | N/A | - | - | - | Summary matrix combining ordered concatenation and row-count checks. |
| String aggregation group case matrix | Active | 3.668,24 μs | N/A | - | - | - | Alias benchmark for the grouped string aggregation matrix. |
| String aggregation summary matrix | Deprecated | 1.917,98 μs | N/A | - | - | - | Alias benchmark for the string aggregation summary matrix. |
| String aggregation variants | Active | 4.063,86 μs | N/A | - | - | - | Composite benchmark for the plain, ordered, distinct, custom-separator, and large-group string aggregation flows. |
| String basic functions | Active | 643,65 μs | N/A | - | - | - | Benchmark for LEN, LTRIM, RTRIM, and UNICODE. |
| STRING_ESCAPE | Active | 503,80 μs | N/A | - | - | - | Benchmark for STRING_ESCAPE. |
| SQL Server string metadata functions | Active | 998,62 μs | N/A | - | - | - | Benchmark for PARSENAME, QUOTENAME, and STR. |
| SQL Server string utility functions | Active | 1.506,98 μs | N/A | - | - | - | Benchmark for ASCII, CHARINDEX, BINARY_CHECKSUM, CHECKSUM, REPLICATE, REVERSE, SPACE, and STUFF. |
| TRANSLATE | Active | 653,12 μs | N/A | - | - | - | Benchmark for TRANSLATE. |
| **Json** |  |  |  |  |  |  |  |
| JSON each from array | Active | 8,36 μs | N/A | - | - | - | Read rows from json_each over a JSON array. |
| JSON each from object | Active | 8,10 μs | N/A | - | - | - | Read rows from json_each over a JSON object. |
| JSON insert cast | Active | 215,92 μs | N/A | - | - | - | JSON insert/extract flow including type coercion and cast overhead. |
| JSON insert cast returns null | Active | 172,67 μs | N/A | - | - | - | Alias benchmark for the JSON insert/cast flow when the provider returns null. |
| JSON missing path read | Active | 203,86 μs | N/A | - | - | - | Path-oriented JSON extraction when the target path is absent. |
| JSON missing path returns null | Deprecated | 269,58 μs | N/A | - | - | - | Alias benchmark for a missing JSON path that returns null. |
| JSON_MODIFY replace | Active | 546,90 μs | N/A | - | - | - | Replace a nested JSON value with JSON_MODIFY. |
| JSON path read | Active | 196,90 μs | N/A | - | - | - | Path-oriented JSON extraction with nested traversal. |
| JSON_QUERY root fragment | Active | 257,74 μs | N/A | - | - | - | Read a raw root fragment with JSON_QUERY. |
| JSON scalar read | Active | 242,40 μs | N/A | - | - | - | JSON_VALUE / JSON_EXTRACT / operator-based scalar access. |
| JSON tree structure | Active | 11,36 μs | N/A | - | - | - | Read rows from json_tree over JSON. |
| JSON typed field matrix | Active | 8.845,58 μs | N/A | - | - | - | Large projection query over JSON profile columns and typed fields. |
| OPENJSON array | Active | 300,32 μs | N/A | - | - | - | Read rows from OPENJSON over a JSON array. |
| Parse JSON extract | Active | 4,55 μs | N/A | - | - | - | Parser benchmark for JSON path extraction expressions. |
| **Setup** |  |  |  |  |  |  |  |
| Create schema | Active | 1.328,95 μs | N/A | - | - | - |  |
| Create table | Active | N/A | N/A | - | - | - | Create the benchmark users table. |
| Create table with FK | Active | 1.897,83 μs | N/A | - | - | - | Create the benchmark users and orders tables with a foreign-key relationship. |
| Create table with FK insert | Active | 2.003,80 μs | N/A | - | - | - | Create the foreign-key tables and insert a referenced row. |
| Drop table | Active | 1.228,32 μs | N/A | - | - | - | Drop the benchmark users table created by the DDL workflow. |
| Insert in table with FK | Deprecated | 2.056,38 μs | N/A | - | - | - | Alias benchmark for the foreign-key table insert flow. |
| **Temporal** |  |  |  |  |  |  |  |
| Date scalar | Active | 179,05 μs | N/A | - | - | - |  |
| Scalar temporal matrix | Active | 1.091,72 μs | N/A | - | - | - | Composite benchmark for date scalar, current timestamp, DATEADD, and current-time predicate/order flows. |
| Temporal arithmetic matrix | Active | 7.591,45 μs | N/A | - | - | - | Large projection query over temporal arithmetic and fallback logic. |
| Temporal comparison matrix | Active | 8.196,24 μs | N/A | - | - | - | Large projection query over temporal comparisons and fallback logic. |
| Temporal current timestamp | Active | 207,08 μs | N/A | - | - | - | CURRENT_TIMESTAMP / NOW / GETDATE / SYSTIMESTAMP benchmark. |
| Temporal DATEADD | Active | 489,80 μs | N/A | - | - | - | DATEADD / DATE_ADD / TIMESTAMPADD cross-dialect benchmark. |
| Temporal DATEDIFF_BIG | Active | 1.340,15 μs | N/A | - | - | - | DATEDIFF_BIG benchmark for large-span differences. |
| Temporal DATETRUNC | Active | 2.019,32 μs | N/A | - | - | - | DATETRUNC benchmark for SQL Server-compatible providers. |
| Temporal EOMONTH | Active | 434,30 μs | N/A | - | - | - | EOMONTH benchmark for month-end calculation. |
| Temporal field matrix | Active | 5.534,42 μs | N/A | - | - | - | Large projection query over temporal columns and typed fields. |
| Temporal FROMPARTS | Active | 1.611,20 μs | N/A | - | - | - | DATEFROMPARTS, DATETIMEFROMPARTS, and related constructor benchmark. |
| Temporal NOW in ORDER BY | Active | 518,86 μs | N/A | - | - | - | Sort/order benchmark involving current time expressions. |
| Temporal NOW in WHERE | Active | 262,46 μs | N/A | - | - | - | Predicate evaluation with current time function. |
| Temporal time zone offset | Active | 2.710,10 μs | N/A | - | - | - | DATEPART, DATENAME, TODATETIMEOFFSET, and SWITCHOFFSET benchmark. |
| **Transactions** |  |  |  |  |  |  |  |
| Nested savepoint flow | Active | 4.790,02 μs | N/A | - | - | - | Benchmark for nested savepoint orchestration in realistic transactional flows. |
| Parameter transaction commit | Active | 3.674,63 μs | N/A | - | - | - | Commit typed parameter inserts inside a transaction. |
| Parameter transaction rollback | Active | 3.012,62 μs | N/A | - | - | - | Roll back typed parameter inserts inside a transaction. |
| Release savepoint | Active | 5,26 μs | N/A | - | - | - | Benchmark for RELEASE SAVEPOINT handling. |
| Rollback to savepoint | Active | 2.904,29 μs | N/A | - | - | - | Benchmark for rollback-to-savepoint and snapshot restoration. |
| Savepoint create | Active | 72,42 μs | N/A | - | - | - | Benchmark for SAVEPOINT creation cost and transaction state tracking. |
| Transactional update/delete commit | Active | 3.957,33 μs | N/A | - | - | - | Commit an update/delete workflow inside one transaction. |
| Transaction commit | Active | 3.367,50 μs | N/A | - | - | - |  |
| Transaction rollback | Active | 3.003,88 μs | N/A | - | - | - |  |

Source files:
- ./../../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.SqlAzure_DbSqlLikeMem_Benchmarks-report.html

## Oracle

| Feature | Status | DbSqlLikeMem | Testcontainers | Diff | Percent | Result | Description |
|---|:---:|---:|---:|---:|---:|:---:|:---:|
| **AdvancedQuery** |  |  |  |  |  |  |  |
| Apply temporal composite | Active | 6.978,85 μs | N/A | - | - | - | Composite benchmark that combines CROSS APPLY, OUTER APPLY, and temporal joins. |
| Apply window temporal composite | Active | 6.615,33 μs | N/A | - | - | - | Composite benchmark that combines CROSS APPLY, OUTER APPLY, and window-temporal joins. |
| Batch returning insert | Deprecated | 2.767,34 μs | N/A | - | - | - | Alias benchmark for the batch insert returning flow. |
| BETWEEN predicate | Active | 774,15 μs | N/A | - | - | - | BETWEEN predicate benchmark over the seeded users table. |
| Cross apply projection | Active | 1.349,65 μs | 1.923,44 μs | 573,79 μs | 29,83% | :white_check_mark: | Complex query benchmark using CROSS APPLY or LATERAL semantics. |
| CTE materialized hint | Active | 3,80 μs | N/A | - | - | - | CTE query that uses a MATERIALIZED hint when the provider supports it. |
| CTE simple | Active | 519,88 μs | 2.001,73 μs | 1.481,85 μs | 74,03% | :white_check_mark: | Backlog benchmark for common table expressions. |
| Distinct LIKE order by ordinal matrix | Active | 809,93 μs | N/A | - | - | - | DISTINCT projection with a text filter ordered by ordinal position. |
| Distinct ON projection | Active | 6,26 μs | N/A | - | - | - | DISTINCT ON projection over users and orders. |
| Distinct order by ordinal matrix | Active | 516,96 μs | N/A | - | - | - | DISTINCT projection ordered by ordinal position. |
| Distinct projection | Active | 551,20 μs | 2.618,02 μs | 2.066,82 μs | 78,95% | :white_check_mark: | Complex query benchmark for DISTINCT projection paths. |
| Equal predicate | Active | 665,42 μs | N/A | - | - | - | Equality predicate benchmark over the seeded users table. |
| FOR JSON PATH projection | Active | 7,28 μs | N/A | - | - | - | Projection benchmark for FOR JSON PATH over the users table. |
| Greater-than-or-equal predicate | Active | 737,56 μs | N/A | - | - | - | Greater-than-or-equal predicate benchmark over the seeded users table. |
| Greater-than predicate | Active | 720,03 μs | N/A | - | - | - | Greater-than predicate benchmark over the seeded users table. |
| Group by HAVING | Active | 1.129,45 μs | 5.833,70 μs | 4.704,25 μs | 80,64% | :white_check_mark: | Complex query benchmark for GROUP BY ... HAVING. |
| Group by name having matrix | Active | 754,30 μs | N/A | - | - | - | Group users by Name with HAVING filtering. |
| Group by name initial matrix | Active | 3.588,88 μs | N/A | - | - | - | Group users by their initial letter and aggregate the counts. |
| Group by ordinal matrix | Active | 4,92 μs | N/A | - | - | - | Group users by ordinal position. |
| IN-list predicate | Active | 693,13 μs | N/A | - | - | - | IN-list predicate benchmark over the seeded users table. |
| Join cast null matrix | Active | 4.983,95 μs | N/A | - | - | - | Joined users-and-orders projection with casts and null handling. |
| Join cast text comparison matrix | Active | 3.510,75 μs | N/A | - | - | - | Joined users-and-orders projection with text casts and comparisons. |
| Join distinct case matrix | Active | 2.520,40 μs | N/A | - | - | - | Joined users-and-orders projection with DISTINCT counts and CASE expressions. |
| Join distinct HAVING matrix | Active | 4.386,02 μs | N/A | - | - | - | Joined users-and-orders projection with DISTINCT counts and HAVING filtering. |
| Join HAVING cast matrix | Active | 6.869,20 μs | N/A | - | - | - | Joined users-and-orders projection with HAVING filters and casts. |
| Join length numeric matrix | Active | 3.141,02 μs | N/A | - | - | - | Joined users-and-orders projection with text-length and numeric comparisons. |
| Join null aggregate matrix | Active | 3.269,23 μs | N/A | - | - | - | Joined users-and-orders projection with null-handling aggregates. |
| Join temporal matrix | Active | 3.250,15 μs | N/A | - | - | - | Joined temporal comparison matrix. |
| Join text case length matrix | Active | 3.300,95 μs | N/A | - | - | - | Joined users-and-orders projection with text-case, length, and aggregate comparisons. |
| Join typed expression matrix | Active | 3.679,58 μs | N/A | - | - | - | Joined users-and-orders projection with typed expressions and aggregates. |
| Join window aggregate temporal matrix | Active | 4.790,40 μs | N/A | - | - | - | Joined window, aggregate, and temporal matrix. |
| Join window matrix | Active | 2.135,48 μs | N/A | - | - | - | Joined window-function matrix. |
| Join window temporal matrix | Active | 2.739,83 μs | N/A | - | - | - | Joined window-function matrix with temporal comparisons. |
| Less-than-or-equal predicate | Active | 572,67 μs | N/A | - | - | - | Less-than-or-equal predicate benchmark over the seeded users table. |
| Less-than predicate | Active | 844,88 μs | N/A | - | - | - | Less-than predicate benchmark over the seeded users table. |
| LIKE predicate | Active | 874,98 μs | N/A | - | - | - | LIKE predicate benchmark over the seeded users table. |
| Merge basic | Deprecated | 3.439,68 μs | 271.523,92 μs | 268.084,25 μs | 98,73% | :white_check_mark: | Provider-specific alias for the upsert path. |
| Merge insert then update | Active | 8,62 μs | N/A | - | - | - | Insert a row with merge and then update the same row with a second merge. |
| Multi-join aggregate | Active | 1.537,80 μs | 4.405,91 μs | 2.868,11 μs | 65,1% | :white_check_mark: | Complex query benchmark for repeated joins with aggregate cardinality. |
| Name pagination matrix | Active | 1.051,84 μs | N/A | - | - | - | Paginate a seeded users table ordered by Name. |
| Not equal predicate | Active | 730,60 μs | N/A | - | - | - | Not-equal predicate benchmark over the seeded users table. |
| NOT IN subquery NULL | Active | 2.111,03 μs | N/A | - | - | - | NOT IN subquery benchmark with a NULL branch. |
| NOT LIKE predicate | Active | 889,01 μs | N/A | - | - | - | NOT LIKE predicate benchmark over the seeded users table. |
| Order by Name descending matrix | Active | 539,53 μs | N/A | - | - | - | Order the seeded users table by Name in descending order. |
| Order by Name matrix | Active | 658,64 μs | N/A | - | - | - | Order the seeded users table by Name. |
| Order by ordinal matrix | Active | 637,04 μs | N/A | - | - | - | Order the seeded users table by ordinal position. |
| Outer apply projection | Active | 2.037,28 μs | 2.371,68 μs | 334,40 μs | 14,1% | :white_check_mark: | Complex query benchmark using OUTER APPLY or LEFT LATERAL semantics. |
| Paged name projection | Active | 593,84 μs | 1.914,05 μs | 1.320,21 μs | 68,97% | :white_check_mark: | Complex query benchmark for ordered pagination across dialects. |
| Parse auto-dialect TOP/LIMIT/FETCH | Active | 9,14 μs | 3,83 μs | -5,32 μs | -138,95% | :x: | Parser benchmark for automatic pagination dialect adaptation. |
| Parse complex join | Active | 12,16 μs | 20,01 μs | 7,85 μs | 39,23% | :white_check_mark: | Parser-focused benchmark for larger join trees and predicates. |
| Parse insert returning | Active | 15,60 μs | 12,60 μs | -3,00 μs | -23,81% | :x: | Parser benchmark for INSERT ... RETURNING flows. |
| Parse on conflict do update | Active | 13,10 μs | 11,03 μs | -2,07 μs | -18,77% | :x: | Parser benchmark for PostgreSQL/SQLite style UPSERT syntax handling. |
| Parse simple select | Active | 10,63 μs | 11,45 μs | 0,82 μs | 7,21% | :white_check_mark: | Parser-focused benchmark to isolate simple SELECT parsing cost. |
| Partition pruning select | Active | 809,88 μs | 1.422,54 μs | 612,67 μs | 43,07% | :white_check_mark: | Backlog benchmark for partition-pruned read paths. |
| Pivot count | Active | 690,18 μs | 2.391,07 μs | 1.700,90 μs | 71,14% | :white_check_mark: | Backlog benchmark for PIVOT/UNPIVOT style transformation. |
| Relational composite | Active | 15.179,65 μs | N/A | - | - | - | Composite benchmark that chains the core relational query flows. |
| Returning insert | Active | 2.860,95 μs | 213.825,85 μs | 210.964,90 μs | 98,66% | :white_check_mark: | MariaDB-specific INSERT RETURNING benchmark; other providers fall back to a plain insert path. |
| Returning update | Deprecated | 3.076,84 μs | 208.415,06 μs | 205.338,22 μs | 98,52% | :white_check_mark: | Provider-specific alias for a plain update/readback path when RETURNING or OUTPUT is unavailable. |
| Apply projection | Active | 3.306,26 μs | N/A | - | - | - | Combined CROSS APPLY and OUTER APPLY projection benchmark. |
| Select BETWEEN LIKE ORDER BY | Active | 750,75 μs | 4.663,00 μs | 3.912,25 μs | 83,9% | :white_check_mark: | Combined predicate and ordering benchmark using BETWEEN, LIKE, and ORDER BY. |
| Select correlated count | Active | 1.743,28 μs | 2.665,44 μs | 922,16 μs | 34,6% | :white_check_mark: | Complex query benchmark using a correlated COUNT subquery in a predicate. |
| Select EXISTS predicate | Active | 1.029,99 μs | 2.166,42 μs | 1.136,43 μs | 52,46% | :white_check_mark: | Complex query benchmark using EXISTS with a correlated subquery. |
| Select IN subquery | Active | 1.319,00 μs | 1.733,18 μs | 414,17 μs | 23,9% | :white_check_mark: | Complex query benchmark using an IN sub-select predicate. |
| Select LEFT JOIN anti-join | Active | 1.508,02 μs | 2.234,86 μs | 726,84 μs | 32,52% | :white_check_mark: | Complex query benchmark using LEFT JOIN ... IS NULL anti-join semantics. |
| Select NOT EXISTS predicate | Active | 1.321,22 μs | 3.341,42 μs | 2.020,20 μs | 60,46% | :white_check_mark: | Complex query benchmark using NOT EXISTS with a correlated subquery. |
| Select NOT IN subquery | Active | 1.056,28 μs | 2.133,80 μs | 1.077,52 μs | 50,5% | :white_check_mark: | Complex query benchmark using a NOT IN sub-select predicate. |
| Range and pivot | Active | 3.642,69 μs | N/A | - | - | - | Combined range filtering and pivot-style aggregation benchmark. |
| Select scalar CASE matrix | Active | 2.494,70 μs | 2.131,28 μs | -363,42 μs | -17,05% | :x: | Complex query benchmark combining scalar subqueries and CASE expressions. |
| Select scalar subquery | Active | 491,43 μs | 1.764,17 μs | 1.272,75 μs | 72,14% | :white_check_mark: | Complex query benchmark using a scalar sub-select. |
| Scalar subquery CASE matrix | Active | 2.303,78 μs | N/A | - | - | - | Scalar subquery CASE matrix benchmark. |
| Window functions | Active | 1.873,10 μs | N/A | - | - | - | Combined row-number, lag, and lead benchmark. |
| STRING_SPLIT projection | Active | 4,50 μs | N/A | - | - | - | Projection benchmark for STRING_SPLIT over a user email column. |
| UNION ALL projection | Active | 1.017,45 μs | 1.786,84 μs | 769,39 μs | 43,06% | :white_check_mark: | Complex query benchmark for UNION ALL over compatible projections. |
| UNION projection | Active | 1.183,59 μs | 3.065,28 μs | 1.881,69 μs | 61,39% | :white_check_mark: | Complex query benchmark for UNION over compatible projections. |
| Upsert insert then update | Active | 4.997,25 μs | N/A | - | - | - | Insert a row with upsert and then update the same row with a second upsert. |
| Window FIRST_VALUE and LAST_VALUE | Active | 1.643,06 μs | 98,73 μs | -1.544,34 μs | -1564,28% | :x: | Backlog benchmark for first/last value window functions. |
| Window LAG | Active | 899,67 μs | 2.136,51 μs | 1.236,84 μs | 57,89% | :white_check_mark: | Backlog benchmark for LAG/analytic window processing. |
| Window LEAD | Active | 825,48 μs | 2.063,57 μs | 1.238,10 μs | 60% | :white_check_mark: | Backlog benchmark for LEAD/analytic window processing. |
| Window NTH_VALUE | Active | 1.082,26 μs | 164,30 μs | -917,96 μs | -558,71% | :x: | Backlog benchmark for NTH_VALUE window function. |
| Window NTILE | Active | 920,48 μs | 150,18 μs | -770,31 μs | -512,94% | :x: | Backlog benchmark for NTILE distribution windows. |
| Window PERCENT_RANK and CUME_DIST | Active | 1.674,03 μs | 69,45 μs | -1.604,58 μs | -2310,4% | :x: | Backlog benchmark for percentile distribution windows. |
| Window RANK and DENSE_RANK | Active | 1.703,78 μs | 185,88 μs | -1.517,90 μs | -816,6% | :x: | Backlog benchmark for ranking window functions. |
| Window ROW_NUMBER | Active | 684,15 μs | 1.938,54 μs | 1.254,39 μs | 64,71% | :white_check_mark: | Backlog benchmark for ROW_NUMBER window function. |
| **Batch** |  |  |  |  |  |  |  |
| Batch insert 10 | Active | 2.711,64 μs | 271.269,51 μs | 268.557,87 μs | 99% | :white_check_mark: | Multi-statement / runner-oriented batch insert scenario. |
| Batch insert 100 | Active | 5.227,44 μs | 362.775,52 μs | 357.548,08 μs | 98,56% | :white_check_mark: | Multi-statement / runner-oriented batch insert 100 scenario. |
| Batch mixed read/write | Active | 3.040,23 μs | 320.119,58 μs | 317.079,36 μs | 99,05% | :white_check_mark: | Mixed DML and query batch flow closer to real application scripts. |
| Batch non-query | Active | 2.410,75 μs | 291.208,92 μs | 288.798,17 μs | 99,17% | :white_check_mark: | Benchmark for pure non-query batch execution. |
| Batch reader multi-result | Active | 2.670,46 μs | 264.456,79 μs | 261.786,33 μs | 98,99% | :white_check_mark: | ExecuteReader and multi-result batch flow. |
| Batch row count in batch | Deprecated | 2.181,03 μs | N/A | - | - | - | Alias benchmark for the batched row-count flow. |
| Batch scalar | Active | 3.790,16 μs | 326.539,19 μs | 322.749,03 μs | 98,84% | :white_check_mark: | Multi-statement scalar pipeline benchmark. |
| Batch transaction control | Active | 2.194,74 μs | 255.592,86 μs | 253.398,12 μs | 99,14% | :white_check_mark: | Batch flow with BEGIN/COMMIT/ROLLBACK or equivalent transaction control. |
| Insert batch 10 | Active | 3.571,75 μs | 306.845,24 μs | 303.273,49 μs | 98,84% | :white_check_mark: | New benchmark for smaller batch size to complement InsertBatch100. |
| Insert batch 100 | Active | 14.813,92 μs | 1.211.014,20 μs | 1.196.200,28 μs | 98,78% | :white_check_mark: |  |
| Insert batch 100 parallel | Active | 19.818,47 μs | 1.762.220,40 μs | 1.742.401,93 μs | 98,88% | :white_check_mark: | Priority benchmark to measure concurrent batch insert throughput. |
| Parse multi-statement batch | Active | 15,90 μs | 19,25 μs | 3,35 μs | 17,4% | :white_check_mark: | Parser benchmark for multi-statement scripts and batch splitting. |
| Row count in batch | Active | 2.565,16 μs | 258.494,59 μs | 255.929,43 μs | 99,01% | :white_check_mark: | Rowcount tracking across batch statements. |
| **Core** |  |  |  |  |  |  |  |
| All rows count | Active | 852,02 μs | N/A | - | - | - | Count the rows returned by a select over the seeded users table. |
| All rows snapshot | Active | 894,95 μs | N/A | - | - | - | Capture the ordered Name snapshot returned by a select over the seeded users table. |
| Check constraints invalid insert | Active | 2.224,00 μs | N/A | - | - | - | Attempt an insert that violates a CHECK constraint. |
| Check constraints invalid update | Active | 2.702,57 μs | N/A | - | - | - | Attempt an update that violates a CHECK constraint. |
| Check constraints valid insert | Active | 2.946,76 μs | N/A | - | - | - | Insert a row that satisfies the configured CHECK constraints. |
| Connection open | Active | 88,24 μs | 55.956,75 μs | 55.868,51 μs | 99,84% | :white_check_mark: |  |
| Delete by PK | Active | 3.221,84 μs | 240.490,00 μs | 237.268,16 μs | 98,66% | :white_check_mark: |  |
| Insert custom start id | Active | 3.043,80 μs | 241.362,58 μs | 238.318,78 μs | 98,74% | :white_check_mark: | Insert rows starting from a custom id. |
| Insert default columns | Active | 3.515,62 μs | N/A | - | - | - | Insert a row while omitting the default-backed columns. |
| Insert NOT NULL without default | Active | 1.182,73 μs | N/A | - | - | - | Attempt an insert that omits a required NOT NULL column. |
| Insert nullable columns | Active | 2.679,94 μs | N/A | - | - | - | Insert a row while omitting nullable columns. |
| Insert single row | Active | 2.819,15 μs | 221.706,06 μs | 218.886,91 μs | 98,73% | :white_check_mark: |  |
| Parameter date and currency matrix | Active | 2.349,05 μs | 54.527,04 μs | 52.177,99 μs | 95,69% | :white_check_mark: | Benchmark for typed parameter projection across date and currency values. |
| Parameter insert null round trip | Active | 4.179,25 μs | N/A | - | - | - | Benchmark for inserting nullable typed parameters and reading them back. |
| Parameter insert round trip | Active | 4.941,25 μs | N/A | - | - | - | Benchmark for inserting rows with typed parameters and reading them back. |
| Parameter insert single | Active | 3.244,44 μs | 214.179,16 μs | 210.934,72 μs | 98,49% | :white_check_mark: | Benchmark for binding parameters in a single-row INSERT. |
| Parameter projection | Active | 2.612,53 μs | 59.781,74 μs | 57.169,22 μs | 95,63% | :white_check_mark: | Benchmark for binding a broad set of parameter types in a scalar projection. |
| Parameter round trip matrix | Active | 4.447,20 μs | 190.717,70 μs | 186.270,50 μs | 97,67% | :white_check_mark: | Benchmark for a typed insert/select round trip over user columns. |
| Parameter select by id | Active | 592,20 μs | 3.229,58 μs | 2.637,38 μs | 81,66% | :white_check_mark: | Benchmark for a parameterized lookup by id over a seeded users table. |
| Parameter select by name | Active | 973,98 μs | 3.104,14 μs | 2.130,16 μs | 68,62% | :white_check_mark: | Benchmark for a parameterized lookup by name over a seeded users table. |
| Parameter type matrix | Active | 2.894,64 μs | 59.775,56 μs | 56.880,92 μs | 95,16% | :white_check_mark: | Benchmark for typed parameter projection across text, numeric, temporal, GUID, and binary values. |
| Parameter update/delete round trip | Active | 3.281,00 μs | N/A | - | - | - | Parameterized update and delete round trip over the users table. |
| Row count after insert | Active | 2.129,45 μs | 239.401,76 μs | 237.272,31 μs | 99,11% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-insert tracking. |
| Row count after select | Active | 328,00 μs | 4.461,76 μs | 4.133,76 μs | 92,65% | :white_check_mark: | FOUND_ROWS()/rowcount-style post-select tracking. |
| Row count after update | Active | 2.679,01 μs | 211.885,51 μs | 209.206,50 μs | 98,74% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-update tracking. |
| Select by PK | Active | 474,13 μs | 1.581,65 μs | 1.107,52 μs | 70,02% | :white_check_mark: |  |
| Select join | Active | 1.500,58 μs | 1.769,60 μs | 269,02 μs | 15,2% | :white_check_mark: |  |
| Join count | Active | 989,50 μs | N/A | - | - | - | Count the joined rows returned by the users and orders join. |
| Sequence CASE/WHERE matrix | Active | 2.433,74 μs | N/A | - | - | - | Evaluate sequence values inside CASE and WHERE predicates. |
| Sequence current value | Active | 1.049,50 μs | N/A | - | - | - | Read the current value from a database sequence after consumption. |
| Sequence expression filter | Active | 3.110,90 μs | N/A | - | - | - | Use a sequence expression inside a filtered query. |
| Sequence insert expression | Active | 3.485,22 μs | N/A | - | - | - | Insert rows using a sequence expression inside VALUES. |
| Sequence insert round-trip | Active | 4.263,72 μs | N/A | - | - | - | Insert rows using sequence-generated keys and read them back. |
| Sequence join aggregate | Active | 6.891,03 μs | N/A | - | - | - | Join sequence-driven rows and aggregate the results. |
| Sequence next value | Active | 620,55 μs | 24.274,70 μs | 23.654,15 μs | 97,44% | :white_check_mark: |  |
| Sequence select projection | Active | 543,16 μs | N/A | - | - | - | Project the next sequence value in a SELECT query. |
| Sequence temporal matrix | Active | 2.482,92 μs | N/A | - | - | - | Combine sequence values with temporal expressions. |
| Stored procedure call | Active | 409,93 μs | 7,98 μs | -401,96 μs | -5040,19% | :x: | Benchmark for calling a registered stored procedure in the mock runtime. |
| Typed field and function blend | Active | 13.402,14 μs | 341.078,91 μs | 327.676,77 μs | 96,07% | :white_check_mark: | Typed inserts followed by common scalar functions over numeric, text, and temporal columns. |
| Typed field calculation matrix | Active | 7.813,85 μs | 228.686,98 μs | 220.873,13 μs | 96,58% | :white_check_mark: | Large projection query over typed columns with casts, arithmetic, and predicates. |
| Typed field cast calculation matrix | Active | 10.013,74 μs | 237.338,46 μs | 227.324,72 μs | 95,78% | :white_check_mark: | Typed inserts followed by casts, arithmetic, and boolean-style calculations. |
| Typed field compound predicate matrix | Active | 3.343,78 μs | 220.115,62 μs | 216.771,85 μs | 98,48% | :white_check_mark: | Typed inserts followed by a compound predicate count over text and null checks. |
| Typed field function matrix | Active | 6.931,88 μs | 233.631,40 μs | 226.699,53 μs | 97,03% | :white_check_mark: | Large projection query over typed columns with common SQL functions. |
| Typed field null comparison matrix | Active | 6.672,33 μs | 205.785,96 μs | 199.113,63 μs | 96,76% | :white_check_mark: | Typed inserts followed by null-handling and comparison predicates. |
| Typed field predicate matrix | Active | 5.232,38 μs | 240.508,39 μs | 235.276,01 μs | 97,82% | :white_check_mark: | Typed inserts followed by LIKE, BETWEEN, and null predicates. |
| Typed field storage matrix | Active | 6.645,20 μs | 256.626,66 μs | 249.981,46 μs | 97,41% | :white_check_mark: | Insert and read back a wide typed column matrix with boundary values. |
| Typed field text case matrix | Active | 7.281,24 μs | 251.225,50 μs | 243.944,26 μs | 97,1% | :white_check_mark: | Typed inserts followed by case conversion, trimming, and text predicates. |
| Typed field text length matrix | Active | 7.952,13 μs | 209.224,87 μs | 201.272,75 μs | 96,2% | :white_check_mark: | Typed inserts followed by text length, trim, and comparison projections. |
| Update by PK | Active | 3.508,68 μs | 250.203,04 μs | 246.694,36 μs | 98,6% | :white_check_mark: |  |
| Update/delete round trip | Active | 2.890,23 μs | 314.904,72 μs | 312.014,50 μs | 99,08% | :white_check_mark: | Update one row and delete another row in a single benchmark flow. |
| Upsert | Active | 3.270,60 μs | 250.452,29 μs | 247.181,69 μs | 98,69% | :white_check_mark: |  |
| **Dialect** |  |  |  |  |  |  |  |
| APPROX_COUNT_DISTINCT | Active | 389,50 μs | N/A | - | - | - | Benchmark for APPROX_COUNT_DISTINCT. |
| Compression | Active | 215,88 μs | N/A | - | - | - | Benchmark for COMPRESS and DECOMPRESS. |
| DB2 alias math | Active | 6,90 μs | N/A | - | - | - | Benchmark for ABSVAL, MOD, TRUNC, and TRUNCATE. |
| Execute block SQLSTATE 23000 | Active | N/A | N/A | - | - | - | Firebird EXECUTE BLOCK benchmark that traps SQLSTATE 23000. |
| Firebird alias math | Active | 4,91 μs | N/A | - | - | - | Benchmark for ABSVAL, BIN, COSH, SINH, TANH, and TRUNC. |
| FORMAT | Active | 3,48 μs | N/A | - | - | - | Benchmark for FORMAT. |
| FORMATMESSAGE | Active | 3,98 μs | N/A | - | - | - | Benchmark for FORMATMESSAGE. |
| Greatest/least/mod | Active | 4,74 μs | N/A | - | - | - | Benchmark for GREATEST, LEAST, and MOD. |
| ISJSON | Active | 2,98 μs | N/A | - | - | - | Benchmark for ISJSON. |
| Math COT | Active | 2,79 μs | N/A | - | - | - | Benchmark for COT and related inverse-trigonometric math. |
| Math functions | Active | 2.462,18 μs | N/A | - | - | - | Benchmark for ABS, CEIL/CEILING, DEGREES, FLOOR, LN/LOG10, POWER, RADIANS, ROUND, SIGN, SQRT, and SQUARE. |
| Math LOG2 | Active | 5,36 μs | N/A | - | - | - | Benchmark for LOG2. |
| Math LOG base | Active | 315,88 μs | N/A | - | - | - | Benchmark for an explicit-base LOG function. |
| Math PI | Active | 6,04 μs | N/A | - | - | - | Benchmark for PI. |
| Math RAND | Active | 6,03 μs | N/A | - | - | - | Benchmark for RAND. |
| Math remainder | Active | 368,30 μs | N/A | - | - | - | Benchmark for REMAINDER or MOD-style math operations. |
| Math transcendental functions | Active | 1.306,14 μs | N/A | - | - | - | Benchmark for ACOS, ASIN, ATAN, ATAN2, COS, EXP, SIN, and TAN. |
| Math TRUNC | Active | 400,52 μs | N/A | - | - | - | Benchmark for TRUNC and optional scale variants. |
| MySQL utility math | Active | 6,16 μs | N/A | - | - | - | Benchmark for BIN, GREATEST, LEAST, LOG2, MOD, POW, and TRUNCATE. |
| Parse family | Active | 197,48 μs | N/A | - | - | - | Benchmark for PARSE, TRY_CONVERT, and TRY_PARSE. |
| Parse string aggregate within group | Active | 11,26 μs | 27,78 μs | 16,52 μs | 59,46% | :white_check_mark: | Parser benchmark for ordered-set aggregate syntax. |
| Percentile aggregate functions | Active | 5,00 μs | N/A | - | - | - | Benchmark for PERCENTILE_CONT and PERCENTILE_DISC. |
| SCOPE_IDENTITY | Active | 686,98 μs | N/A | - | - | - | Benchmark for SCOPE_IDENTITY. |
| SOUNDEX | Active | 235,88 μs | N/A | - | - | - | Benchmark for SOUNDEX and DIFFERENCE. |
| SQL Server aggregate functions | Active | 218,12 μs | N/A | - | - | - | Benchmark for SQL Server aggregate scalar functions. |
| SQL Server context functions | Active | 697,73 μs | N/A | - | - | - | Benchmark for SQL Server context scalar functions. |
| SQL Server metadata functions | Active | 332,78 μs | N/A | - | - | - | Benchmark for SQL Server metadata scalar functions. |
| SQL Server session functions | Active | 225,78 μs | N/A | - | - | - | Benchmark for SQL Server session scalar functions. |
| SQL Server special functions | Active | 198,23 μs | N/A | - | - | - | Benchmark for SQL Server special scalar functions. |
| SQL Server system functions | Active | 522,98 μs | N/A | - | - | - | Benchmark for SQL Server system scalar functions. |
| SQL Server transaction state functions | Active | 293,23 μs | N/A | - | - | - | Benchmark for SQL Server transaction-state scalar functions. |
| String aggregate | Active | 901,14 μs | 1.717,65 μs | 816,51 μs | 47,54% | :white_check_mark: |  |
| String aggregate custom separator | Active | 1.036,70 μs | 1.763,03 μs | 726,33 μs | 41,2% | :white_check_mark: | Aggregate concatenation with custom separator benchmark. |
| String aggregate distinct | Active | 1.321,44 μs | 1.422,52 μs | 101,08 μs | 7,11% | :white_check_mark: | DISTINCT aggregate concatenation benchmark. |
| String aggregate group case matrix | Active | 5.648,65 μs | N/A | - | - | - | Grouped string aggregation matrix with CASE and COALESCE. |
| String aggregate large group | Active | 844,60 μs | 1.744,85 μs | 900,25 μs | 51,59% | :white_check_mark: | Large-group concatenation benchmark to stress aggregation engine. |
| String aggregate ordered | Active | 868,05 μs | 2.412,05 μs | 1.544,00 μs | 64,01% | :white_check_mark: | Ordered STRING_AGG / GROUP_CONCAT / LISTAGG benchmark. |
| String aggregate summary matrix | Active | 1.571,40 μs | N/A | - | - | - | Summary matrix combining ordered concatenation and row-count checks. |
| String aggregation group case matrix | Active | 5.779,36 μs | N/A | - | - | - | Alias benchmark for the grouped string aggregation matrix. |
| String aggregation summary matrix | Deprecated | 4.222,20 μs | N/A | - | - | - | Alias benchmark for the string aggregation summary matrix. |
| String aggregation variants | Active | 3.388,96 μs | N/A | - | - | - | Composite benchmark for the plain, ordered, distinct, custom-separator, and large-group string aggregation flows. |
| String basic functions | Active | 431,58 μs | N/A | - | - | - | Benchmark for LEN, LTRIM, RTRIM, and UNICODE. |
| STRING_ESCAPE | Active | 4,33 μs | N/A | - | - | - | Benchmark for STRING_ESCAPE. |
| SQL Server string metadata functions | Active | 325,66 μs | N/A | - | - | - | Benchmark for PARSENAME, QUOTENAME, and STR. |
| SQL Server string utility functions | Active | 536,50 μs | N/A | - | - | - | Benchmark for ASCII, CHARINDEX, BINARY_CHECKSUM, CHECKSUM, REPLICATE, REVERSE, SPACE, and STUFF. |
| TRANSLATE | Active | 5,98 μs | N/A | - | - | - | Benchmark for TRANSLATE. |
| **Json** |  |  |  |  |  |  |  |
| JSON each from array | Active | 4,02 μs | N/A | - | - | - | Read rows from json_each over a JSON array. |
| JSON each from object | Active | 4,13 μs | N/A | - | - | - | Read rows from json_each over a JSON object. |
| JSON insert cast | Active | 209,18 μs | 1.498,15 μs | 1.288,98 μs | 86,04% | :white_check_mark: | JSON insert/extract flow including type coercion and cast overhead. |
| JSON insert cast returns null | Active | 190,03 μs | N/A | - | - | - | Alias benchmark for the JSON insert/cast flow when the provider returns null. |
| JSON missing path read | Active | 136,82 μs | N/A | - | - | - | Path-oriented JSON extraction when the target path is absent. |
| JSON missing path returns null | Deprecated | 216,07 μs | N/A | - | - | - | Alias benchmark for a missing JSON path that returns null. |
| JSON_MODIFY replace | Active | 4,90 μs | N/A | - | - | - | Replace a nested JSON value with JSON_MODIFY. |
| JSON path read | Active | 187,48 μs | 1.911,65 μs | 1.724,17 μs | 90,19% | :white_check_mark: | Path-oriented JSON extraction with nested traversal. |
| JSON_QUERY root fragment | Active | 231,94 μs | N/A | - | - | - | Read a raw root fragment with JSON_QUERY. |
| JSON scalar read | Active | 183,48 μs | 2.194,85 μs | 2.011,37 μs | 91,64% | :white_check_mark: | JSON_VALUE / JSON_EXTRACT / operator-based scalar access. |
| JSON tree structure | Active | 4,29 μs | N/A | - | - | - | Read rows from json_tree over JSON. |
| JSON typed field matrix | Active | 7.263,02 μs | 259.142,72 μs | 251.879,70 μs | 97,2% | :white_check_mark: | Large projection query over JSON profile columns and typed fields. |
| OPENJSON array | Active | 8,07 μs | N/A | - | - | - | Read rows from OPENJSON over a JSON array. |
| Parse JSON extract | Active | 20,80 μs | 9,90 μs | -10,90 μs | -110,1% | :x: | Parser benchmark for JSON path extraction expressions. |
| **Setup** |  |  |  |  |  |  |  |
| Create schema | Active | 1.395,70 μs | 56.984,85 μs | 55.589,15 μs | 97,55% | :white_check_mark: |  |
| Create table | Active | N/A | N/A | - | - | - | Create the benchmark users table. |
| Create table with FK | Active | 2.365,90 μs | 115.616,58 μs | 113.250,68 μs | 97,95% | :white_check_mark: | Create the benchmark users and orders tables with a foreign-key relationship. |
| Create table with FK insert | Active | 1.860,98 μs | 119.832,58 μs | 117.971,60 μs | 98,45% | :white_check_mark: | Create the foreign-key tables and insert a referenced row. |
| Drop table | Active | 1.408,82 μs | 59.432,85 μs | 58.024,03 μs | 97,63% | :white_check_mark: | Drop the benchmark users table created by the DDL workflow. |
| Insert in table with FK | Deprecated | 2.414,93 μs | N/A | - | - | - | Alias benchmark for the foreign-key table insert flow. |
| **Temporal** |  |  |  |  |  |  |  |
| Date scalar | Active | 179,60 μs | 1.968,90 μs | 1.789,30 μs | 90,88% | :white_check_mark: |  |
| Scalar temporal matrix | Active | 1.276,70 μs | N/A | - | - | - | Composite benchmark for date scalar, current timestamp, DATEADD, and current-time predicate/order flows. |
| Temporal arithmetic matrix | Active | 7.262,75 μs | 416.083,40 μs | 408.820,65 μs | 98,25% | :white_check_mark: | Large projection query over temporal arithmetic and fallback logic. |
| Temporal comparison matrix | Active | 5.422,28 μs | 239.369,51 μs | 233.947,23 μs | 97,73% | :white_check_mark: | Large projection query over temporal comparisons and fallback logic. |
| Temporal current timestamp | Active | 174,40 μs | 1.805,25 μs | 1.630,85 μs | 90,34% | :white_check_mark: | CURRENT_TIMESTAMP / NOW / GETDATE / SYSTIMESTAMP benchmark. |
| Temporal DATEADD | Active | 690,95 μs | 1.797,24 μs | 1.106,29 μs | 61,55% | :white_check_mark: | DATEADD / DATE_ADD / TIMESTAMPADD cross-dialect benchmark. |
| Temporal DATEDIFF_BIG | Active | 6,32 μs | N/A | - | - | - | DATEDIFF_BIG benchmark for large-span differences. |
| Temporal DATETRUNC | Active | 7,36 μs | N/A | - | - | - | DATETRUNC benchmark for SQL Server-compatible providers. |
| Temporal EOMONTH | Active | 5,10 μs | N/A | - | - | - | EOMONTH benchmark for month-end calculation. |
| Temporal field matrix | Active | 4.816,63 μs | 278.130,02 μs | 273.313,40 μs | 98,27% | :white_check_mark: | Large projection query over temporal columns and typed fields. |
| Temporal FROMPARTS | Active | 5,45 μs | N/A | - | - | - | DATEFROMPARTS, DATETIMEFROMPARTS, and related constructor benchmark. |
| Temporal NOW in ORDER BY | Active | 433,60 μs | 3.382,98 μs | 2.949,38 μs | 87,18% | :white_check_mark: | Sort/order benchmark involving current time expressions. |
| Temporal NOW in WHERE | Active | 251,82 μs | 2.361,15 μs | 2.109,33 μs | 89,33% | :white_check_mark: | Predicate evaluation with current time function. |
| Temporal time zone offset | Active | 5,66 μs | N/A | - | - | - | DATEPART, DATENAME, TODATETIMEOFFSET, and SWITCHOFFSET benchmark. |
| **Transactions** |  |  |  |  |  |  |  |
| Nested savepoint flow | Active | 3.806,20 μs | 241.719,84 μs | 237.913,64 μs | 98,43% | :white_check_mark: | Benchmark for nested savepoint orchestration in realistic transactional flows. |
| Parameter transaction commit | Active | 4.328,03 μs | 275.800,54 μs | 271.472,51 μs | 98,43% | :white_check_mark: | Commit typed parameter inserts inside a transaction. |
| Parameter transaction rollback | Active | 3.014,35 μs | 219.995,11 μs | 216.980,76 μs | 98,63% | :white_check_mark: | Roll back typed parameter inserts inside a transaction. |
| Release savepoint | Active | 5,76 μs | 8,20 μs | 2,44 μs | 29,76% | :white_check_mark: | Benchmark for RELEASE SAVEPOINT handling. |
| Rollback to savepoint | Active | 2.745,58 μs | 228.905,78 μs | 226.160,20 μs | 98,8% | :white_check_mark: | Benchmark for rollback-to-savepoint and snapshot restoration. |
| Savepoint create | Active | 97,32 μs | 2.367,34 μs | 2.270,02 μs | 95,89% | :white_check_mark: | Benchmark for SAVEPOINT creation cost and transaction state tracking. |
| Transactional update/delete commit | Active | 3.372,75 μs | 223.080,56 μs | 219.707,81 μs | 98,49% | :white_check_mark: | Commit an update/delete workflow inside one transaction. |
| Transaction commit | Active | 2.989,45 μs | 243.540,32 μs | 240.550,87 μs | 98,77% | :white_check_mark: |  |
| Transaction rollback | Active | 2.905,65 μs | 220.514,50 μs | 217.608,85 μs | 98,68% | :white_check_mark: |  |

Source files:
- ./../../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Oracle_DbSqlLikeMem_Benchmarks-report.html
- ./../../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Oracle_Testcontainers_Benchmarks-report.html

## PostgreSQL / Npgsql

| Feature | Status | DbSqlLikeMem | Testcontainers | Diff | Percent | Result | Description |
|---|:---:|---:|---:|---:|---:|:---:|:---:|
| **AdvancedQuery** |  |  |  |  |  |  |  |
| Apply temporal composite | Active | 6.220,02 μs | N/A | - | - | - | Composite benchmark that combines CROSS APPLY, OUTER APPLY, and temporal joins. |
| Apply window temporal composite | Active | 6.703,63 μs | N/A | - | - | - | Composite benchmark that combines CROSS APPLY, OUTER APPLY, and window-temporal joins. |
| Batch returning insert | Deprecated | 1.877,28 μs | N/A | - | - | - | Alias benchmark for the batch insert returning flow. |
| BETWEEN predicate | Active | 563,71 μs | N/A | - | - | - | BETWEEN predicate benchmark over the seeded users table. |
| Cross apply projection | Active | 1.285,88 μs | 2.555,16 μs | 1.269,28 μs | 49,68% | :white_check_mark: | Complex query benchmark using CROSS APPLY or LATERAL semantics. |
| CTE materialized hint | Active | 699,26 μs | N/A | - | - | - | CTE query that uses a MATERIALIZED hint when the provider supports it. |
| CTE simple | Active | 523,06 μs | 3.015,14 μs | 2.492,08 μs | 82,65% | :white_check_mark: | Backlog benchmark for common table expressions. |
| Distinct LIKE order by ordinal matrix | Active | 491,55 μs | N/A | - | - | - | DISTINCT projection with a text filter ordered by ordinal position. |
| Distinct ON projection | Active | 1.707,15 μs | N/A | - | - | - | DISTINCT ON projection over users and orders. |
| Distinct order by ordinal matrix | Active | 556,96 μs | N/A | - | - | - | DISTINCT projection ordered by ordinal position. |
| Distinct projection | Active | 492,13 μs | 2.470,68 μs | 1.978,55 μs | 80,08% | :white_check_mark: | Complex query benchmark for DISTINCT projection paths. |
| Equal predicate | Active | 619,63 μs | N/A | - | - | - | Equality predicate benchmark over the seeded users table. |
| FOR JSON PATH projection | Active | 4,32 μs | N/A | - | - | - | Projection benchmark for FOR JSON PATH over the users table. |
| Greater-than-or-equal predicate | Active | 672,25 μs | N/A | - | - | - | Greater-than-or-equal predicate benchmark over the seeded users table. |
| Greater-than predicate | Active | 616,88 μs | N/A | - | - | - | Greater-than predicate benchmark over the seeded users table. |
| Group by HAVING | Active | 927,28 μs | 11.359,16 μs | 10.431,89 μs | 91,84% | :white_check_mark: | Complex query benchmark for GROUP BY ... HAVING. |
| Group by name having matrix | Active | 1.387,00 μs | N/A | - | - | - | Group users by Name with HAVING filtering. |
| Group by name initial matrix | Active | 3.746,45 μs | N/A | - | - | - | Group users by their initial letter and aggregate the counts. |
| Group by ordinal matrix | Active | 1.198,33 μs | N/A | - | - | - | Group users by ordinal position. |
| IN-list predicate | Active | 643,17 μs | N/A | - | - | - | IN-list predicate benchmark over the seeded users table. |
| Join cast null matrix | Active | 3.321,08 μs | N/A | - | - | - | Joined users-and-orders projection with casts and null handling. |
| Join cast text comparison matrix | Active | 3.273,53 μs | N/A | - | - | - | Joined users-and-orders projection with text casts and comparisons. |
| Join distinct case matrix | Active | 2.376,68 μs | N/A | - | - | - | Joined users-and-orders projection with DISTINCT counts and CASE expressions. |
| Join distinct HAVING matrix | Active | 2.889,62 μs | N/A | - | - | - | Joined users-and-orders projection with DISTINCT counts and HAVING filtering. |
| Join HAVING cast matrix | Active | 4.581,26 μs | N/A | - | - | - | Joined users-and-orders projection with HAVING filters and casts. |
| Join length numeric matrix | Active | 3.939,99 μs | N/A | - | - | - | Joined users-and-orders projection with text-length and numeric comparisons. |
| Join null aggregate matrix | Active | 3.037,10 μs | N/A | - | - | - | Joined users-and-orders projection with null-handling aggregates. |
| Join temporal matrix | Active | 2.393,88 μs | N/A | - | - | - | Joined temporal comparison matrix. |
| Join text case length matrix | Active | 2.812,53 μs | N/A | - | - | - | Joined users-and-orders projection with text-case, length, and aggregate comparisons. |
| Join typed expression matrix | Active | 3.399,30 μs | N/A | - | - | - | Joined users-and-orders projection with typed expressions and aggregates. |
| Join window aggregate temporal matrix | Active | 4.564,68 μs | N/A | - | - | - | Joined window, aggregate, and temporal matrix. |
| Join window matrix | Active | 1.933,25 μs | N/A | - | - | - | Joined window-function matrix. |
| Join window temporal matrix | Active | 2.812,00 μs | N/A | - | - | - | Joined window-function matrix with temporal comparisons. |
| Less-than-or-equal predicate | Active | 858,68 μs | N/A | - | - | - | Less-than-or-equal predicate benchmark over the seeded users table. |
| Less-than predicate | Active | 718,17 μs | N/A | - | - | - | Less-than predicate benchmark over the seeded users table. |
| LIKE predicate | Active | 684,34 μs | N/A | - | - | - | LIKE predicate benchmark over the seeded users table. |
| Merge basic | Deprecated | 2.451,96 μs | 33.844,24 μs | 31.392,28 μs | 92,76% | :white_check_mark: | Provider-specific alias for the upsert path. |
| Merge insert then update | Active | 3.125,30 μs | N/A | - | - | - | Insert a row with merge and then update the same row with a second merge. |
| Multi-join aggregate | Active | 1.469,50 μs | 2.397,28 μs | 927,78 μs | 38,7% | :white_check_mark: | Complex query benchmark for repeated joins with aggregate cardinality. |
| Name pagination matrix | Active | 1.361,40 μs | N/A | - | - | - | Paginate a seeded users table ordered by Name. |
| Not equal predicate | Active | 690,68 μs | N/A | - | - | - | Not-equal predicate benchmark over the seeded users table. |
| NOT IN subquery NULL | Active | 1.770,51 μs | N/A | - | - | - | NOT IN subquery benchmark with a NULL branch. |
| NOT LIKE predicate | Active | 701,86 μs | N/A | - | - | - | NOT LIKE predicate benchmark over the seeded users table. |
| Order by Name descending matrix | Active | 553,94 μs | N/A | - | - | - | Order the seeded users table by Name in descending order. |
| Order by Name matrix | Active | 647,30 μs | N/A | - | - | - | Order the seeded users table by Name. |
| Order by ordinal matrix | Active | 633,94 μs | N/A | - | - | - | Order the seeded users table by ordinal position. |
| Outer apply projection | Active | 1.841,50 μs | 3.730,46 μs | 1.888,96 μs | 50,64% | :white_check_mark: | Complex query benchmark using OUTER APPLY or LEFT LATERAL semantics. |
| Paged name projection | Active | 586,98 μs | 2.560,00 μs | 1.973,02 μs | 77,07% | :white_check_mark: | Complex query benchmark for ordered pagination across dialects. |
| Parse auto-dialect TOP/LIMIT/FETCH | Active | 7,36 μs | 15,86 μs | 8,50 μs | 53,59% | :white_check_mark: | Parser benchmark for automatic pagination dialect adaptation. |
| Parse complex join | Active | 19,68 μs | 20,23 μs | 0,55 μs | 2,72% | :white_check_mark: | Parser-focused benchmark for larger join trees and predicates. |
| Parse insert returning | Active | 11,63 μs | 16,66 μs | 5,04 μs | 30,22% | :white_check_mark: | Parser benchmark for INSERT ... RETURNING flows. |
| Parse on conflict do update | Active | 14,98 μs | 16,87 μs | 1,89 μs | 11,2% | :white_check_mark: | Parser benchmark for PostgreSQL/SQLite style UPSERT syntax handling. |
| Parse simple select | Active | 10,98 μs | 18,50 μs | 7,52 μs | 40,65% | :white_check_mark: | Parser-focused benchmark to isolate simple SELECT parsing cost. |
| Partition pruning select | Active | 757,78 μs | 1.653,40 μs | 895,63 μs | 54,17% | :white_check_mark: | Backlog benchmark for partition-pruned read paths. |
| Pivot count | Active | 643,68 μs | 1.895,69 μs | 1.252,01 μs | 66,05% | :white_check_mark: | Backlog benchmark for PIVOT/UNPIVOT style transformation. |
| Relational composite | Active | 17.902,50 μs | N/A | - | - | - | Composite benchmark that chains the core relational query flows. |
| Returning insert | Active | 2.363,90 μs | 27.100,78 μs | 24.736,88 μs | 91,28% | :white_check_mark: | MariaDB-specific INSERT RETURNING benchmark; other providers fall back to a plain insert path. |
| Returning update | Deprecated | 2.704,36 μs | 33.155,74 μs | 30.451,38 μs | 91,84% | :white_check_mark: | Provider-specific alias for a plain update/readback path when RETURNING or OUTPUT is unavailable. |
| Apply projection | Active | 2.952,73 μs | N/A | - | - | - | Combined CROSS APPLY and OUTER APPLY projection benchmark. |
| Select BETWEEN LIKE ORDER BY | Active | 877,98 μs | 2.280,20 μs | 1.402,22 μs | 61,5% | :white_check_mark: | Combined predicate and ordering benchmark using BETWEEN, LIKE, and ORDER BY. |
| Select correlated count | Active | 1.710,70 μs | 3.078,30 μs | 1.367,60 μs | 44,43% | :white_check_mark: | Complex query benchmark using a correlated COUNT subquery in a predicate. |
| Select EXISTS predicate | Active | 1.108,16 μs | 1.772,73 μs | 664,56 μs | 37,49% | :white_check_mark: | Complex query benchmark using EXISTS with a correlated subquery. |
| Select IN subquery | Active | 1.219,55 μs | 2.200,14 μs | 980,59 μs | 44,57% | :white_check_mark: | Complex query benchmark using an IN sub-select predicate. |
| Select LEFT JOIN anti-join | Active | 814,43 μs | 1.942,07 μs | 1.127,65 μs | 58,06% | :white_check_mark: | Complex query benchmark using LEFT JOIN ... IS NULL anti-join semantics. |
| Select NOT EXISTS predicate | Active | 924,90 μs | 2.278,20 μs | 1.353,30 μs | 59,4% | :white_check_mark: | Complex query benchmark using NOT EXISTS with a correlated subquery. |
| Select NOT IN subquery | Active | 1.358,64 μs | 3.305,32 μs | 1.946,68 μs | 58,9% | :white_check_mark: | Complex query benchmark using a NOT IN sub-select predicate. |
| Range and pivot | Active | 3.634,73 μs | N/A | - | - | - | Combined range filtering and pivot-style aggregation benchmark. |
| Select scalar CASE matrix | Active | 2.910,96 μs | 3.094,90 μs | 183,94 μs | 5,94% | :white_check_mark: | Complex query benchmark combining scalar subqueries and CASE expressions. |
| Select scalar subquery | Active | 778,08 μs | 2.919,91 μs | 2.141,83 μs | 73,35% | :white_check_mark: | Complex query benchmark using a scalar sub-select. |
| Scalar subquery CASE matrix | Active | 2.917,28 μs | N/A | - | - | - | Scalar subquery CASE matrix benchmark. |
| Window functions | Active | 2.644,48 μs | N/A | - | - | - | Combined row-number, lag, and lead benchmark. |
| STRING_SPLIT projection | Active | 1,75 μs | N/A | - | - | - | Projection benchmark for STRING_SPLIT over a user email column. |
| UNION ALL projection | Active | 1.013,13 μs | 1.918,18 μs | 905,06 μs | 47,18% | :white_check_mark: | Complex query benchmark for UNION ALL over compatible projections. |
| UNION projection | Active | 1.097,83 μs | 2.598,68 μs | 1.500,85 μs | 57,75% | :white_check_mark: | Complex query benchmark for UNION over compatible projections. |
| Upsert insert then update | Active | 3.913,22 μs | N/A | - | - | - | Insert a row with upsert and then update the same row with a second upsert. |
| Window FIRST_VALUE and LAST_VALUE | Active | 996,19 μs | 176,85 μs | -819,34 μs | -463,3% | :x: | Backlog benchmark for first/last value window functions. |
| Window LAG | Active | 840,75 μs | 2.030,36 μs | 1.189,61 μs | 58,59% | :white_check_mark: | Backlog benchmark for LAG/analytic window processing. |
| Window LEAD | Active | 723,73 μs | 1.544,35 μs | 820,62 μs | 53,14% | :white_check_mark: | Backlog benchmark for LEAD/analytic window processing. |
| Window NTH_VALUE | Active | 768,05 μs | 173,46 μs | -594,59 μs | -342,78% | :x: | Backlog benchmark for NTH_VALUE window function. |
| Window NTILE | Active | 841,43 μs | 189,66 μs | -651,77 μs | -343,65% | :x: | Backlog benchmark for NTILE distribution windows. |
| Window PERCENT_RANK and CUME_DIST | Active | 1.808,13 μs | 198,33 μs | -1.609,80 μs | -811,7% | :x: | Backlog benchmark for percentile distribution windows. |
| Window RANK and DENSE_RANK | Active | 2.174,30 μs | 224,08 μs | -1.950,22 μs | -870,32% | :x: | Backlog benchmark for ranking window functions. |
| Window ROW_NUMBER | Active | 877,32 μs | 1.629,88 μs | 752,56 μs | 46,17% | :white_check_mark: | Backlog benchmark for ROW_NUMBER window function. |
| **Batch** |  |  |  |  |  |  |  |
| Batch insert 10 | Active | 2.294,44 μs | 24.972,88 μs | 22.678,44 μs | 90,81% | :white_check_mark: | Multi-statement / runner-oriented batch insert scenario. |
| Batch insert 100 | Active | 10.247,40 μs | 25.235,08 μs | 14.987,68 μs | 59,39% | :white_check_mark: | Multi-statement / runner-oriented batch insert 100 scenario. |
| Batch mixed read/write | Active | 2.142,65 μs | 25.527,92 μs | 23.385,27 μs | 91,61% | :white_check_mark: | Mixed DML and query batch flow closer to real application scripts. |
| Batch non-query | Active | 2.446,64 μs | 27.238,56 μs | 24.791,92 μs | 91,02% | :white_check_mark: | Benchmark for pure non-query batch execution. |
| Batch reader multi-result | Active | 2.048,45 μs | 26.794,72 μs | 24.746,27 μs | 92,36% | :white_check_mark: | ExecuteReader and multi-result batch flow. |
| Batch row count in batch | Deprecated | 1.606,30 μs | N/A | - | - | - | Alias benchmark for the batched row-count flow. |
| Batch scalar | Active | 2.164,82 μs | 24.063,62 μs | 21.898,80 μs | 91% | :white_check_mark: | Multi-statement scalar pipeline benchmark. |
| Batch transaction control | Active | 1.710,64 μs | 27.683,98 μs | 25.973,34 μs | 93,82% | :white_check_mark: | Batch flow with BEGIN/COMMIT/ROLLBACK or equivalent transaction control. |
| Insert batch 10 | Active | 3.567,75 μs | 76.149,68 μs | 72.581,93 μs | 95,31% | :white_check_mark: | New benchmark for smaller batch size to complement InsertBatch100. |
| Insert batch 100 | Active | 17.223,88 μs | 468.938,18 μs | 451.714,31 μs | 96,33% | :white_check_mark: |  |
| Insert batch 100 parallel | Active | 24.355,40 μs | 1.116.952,93 μs | 1.092.597,53 μs | 97,82% | :white_check_mark: | Priority benchmark to measure concurrent batch insert throughput. |
| Parse multi-statement batch | Active | 11,16 μs | 11,73 μs | 0,56 μs | 4,82% | :white_check_mark: | Parser benchmark for multi-statement scripts and batch splitting. |
| Row count in batch | Active | 1.935,46 μs | 24.198,10 μs | 22.262,64 μs | 92% | :white_check_mark: | Rowcount tracking across batch statements. |
| **Core** |  |  |  |  |  |  |  |
| All rows count | Active | 899,84 μs | N/A | - | - | - | Count the rows returned by a select over the seeded users table. |
| All rows snapshot | Active | 891,26 μs | N/A | - | - | - | Capture the ordered Name snapshot returned by a select over the seeded users table. |
| Check constraints invalid insert | Active | 1.830,40 μs | N/A | - | - | - | Attempt an insert that violates a CHECK constraint. |
| Check constraints invalid update | Active | 2.392,16 μs | N/A | - | - | - | Attempt an update that violates a CHECK constraint. |
| Check constraints valid insert | Active | 2.844,38 μs | N/A | - | - | - | Insert a row that satisfies the configured CHECK constraints. |
| Connection open | Active | 63,80 μs | 16.454,92 μs | 16.391,12 μs | 99,61% | :white_check_mark: |  |
| Delete by PK | Active | 2.344,90 μs | 25.610,03 μs | 23.265,13 μs | 90,84% | :white_check_mark: |  |
| Insert custom start id | Active | 3.131,85 μs | 35.862,26 μs | 32.730,41 μs | 91,27% | :white_check_mark: | Insert rows starting from a custom id. |
| Insert default columns | Active | 2.491,42 μs | N/A | - | - | - | Insert a row while omitting the default-backed columns. |
| Insert NOT NULL without default | Active | 885,76 μs | N/A | - | - | - | Attempt an insert that omits a required NOT NULL column. |
| Insert nullable columns | Active | 1.845,03 μs | N/A | - | - | - | Insert a row while omitting nullable columns. |
| Insert single row | Active | 2.195,44 μs | 18.027,75 μs | 15.832,31 μs | 87,82% | :white_check_mark: |  |
| Parameter date and currency matrix | Active | 1.965,86 μs | 18.209,80 μs | 16.243,94 μs | 89,2% | :white_check_mark: | Benchmark for typed parameter projection across date and currency values. |
| Parameter insert null round trip | Active | 3.642,40 μs | N/A | - | - | - | Benchmark for inserting nullable typed parameters and reading them back. |
| Parameter insert round trip | Active | 4.802,46 μs | N/A | - | - | - | Benchmark for inserting rows with typed parameters and reading them back. |
| Parameter insert single | Active | 2.393,27 μs | 22.003,35 μs | 19.610,08 μs | 89,12% | :white_check_mark: | Benchmark for binding parameters in a single-row INSERT. |
| Parameter projection | Active | 2.788,08 μs | 16.473,72 μs | 13.685,64 μs | 83,08% | :white_check_mark: | Benchmark for binding a broad set of parameter types in a scalar projection. |
| Parameter round trip matrix | Active | 3.258,24 μs | 24.650,86 μs | 21.392,62 μs | 86,78% | :white_check_mark: | Benchmark for a typed insert/select round trip over user columns. |
| Parameter select by id | Active | 614,12 μs | 2.158,66 μs | 1.544,54 μs | 71,55% | :white_check_mark: | Benchmark for a parameterized lookup by id over a seeded users table. |
| Parameter select by name | Active | 655,08 μs | 1.717,80 μs | 1.062,72 μs | 61,87% | :white_check_mark: | Benchmark for a parameterized lookup by name over a seeded users table. |
| Parameter type matrix | Active | 3.159,53 μs | 15.606,18 μs | 12.446,65 μs | 79,75% | :white_check_mark: | Benchmark for typed parameter projection across text, numeric, temporal, GUID, and binary values. |
| Parameter update/delete round trip | Active | 3.140,40 μs | N/A | - | - | - | Parameterized update and delete round trip over the users table. |
| Row count after insert | Active | 1.446,03 μs | 16.520,21 μs | 15.074,19 μs | 91,25% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-insert tracking. |
| Row count after select | Active | 319,60 μs | 1.833,54 μs | 1.513,94 μs | 82,57% | :white_check_mark: | FOUND_ROWS()/rowcount-style post-select tracking. |
| Row count after update | Active | 1.767,60 μs | 29.592,34 μs | 27.824,74 μs | 94,03% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-update tracking. |
| Select by PK | Active | 511,60 μs | 1.021,10 μs | 509,50 μs | 49,9% | :white_check_mark: |  |
| Select join | Active | 793,04 μs | 1.455,73 μs | 662,69 μs | 45,52% | :white_check_mark: |  |
| Join count | Active | 949,43 μs | N/A | - | - | - | Count the joined rows returned by the users and orders join. |
| Sequence CASE/WHERE matrix | Active | 1.962,13 μs | N/A | - | - | - | Evaluate sequence values inside CASE and WHERE predicates. |
| Sequence current value | Active | 804,00 μs | N/A | - | - | - | Read the current value from a database sequence after consumption. |
| Sequence expression filter | Active | 2.378,63 μs | N/A | - | - | - | Use a sequence expression inside a filtered query. |
| Sequence insert expression | Active | 3.680,65 μs | N/A | - | - | - | Insert rows using a sequence expression inside VALUES. |
| Sequence insert round-trip | Active | 4.151,02 μs | N/A | - | - | - | Insert rows using sequence-generated keys and read them back. |
| Sequence join aggregate | Active | 9.601,15 μs | N/A | - | - | - | Join sequence-driven rows and aggregate the results. |
| Sequence next value | Active | 570,13 μs | 16.482,36 μs | 15.912,24 μs | 96,54% | :white_check_mark: |  |
| Sequence select projection | Active | 478,54 μs | N/A | - | - | - | Project the next sequence value in a SELECT query. |
| Sequence temporal matrix | Active | 1.664,13 μs | N/A | - | - | - | Combine sequence values with temporal expressions. |
| Stored procedure call | Active | 421,13 μs | 3,98 μs | -417,15 μs | -10481,16% | :x: | Benchmark for calling a registered stored procedure in the mock runtime. |
| Typed field and function blend | Active | 10.176,32 μs | 45.607,98 μs | 35.431,66 μs | 77,69% | :white_check_mark: | Typed inserts followed by common scalar functions over numeric, text, and temporal columns. |
| Typed field calculation matrix | Active | 6.235,68 μs | 30.372,20 μs | 24.136,52 μs | 79,47% | :white_check_mark: | Large projection query over typed columns with casts, arithmetic, and predicates. |
| Typed field cast calculation matrix | Active | 6.935,53 μs | 30.153,60 μs | 23.218,07 μs | 77% | :white_check_mark: | Typed inserts followed by casts, arithmetic, and boolean-style calculations. |
| Typed field compound predicate matrix | Active | 3.266,22 μs | 25.491,24 μs | 22.225,02 μs | 87,19% | :white_check_mark: | Typed inserts followed by a compound predicate count over text and null checks. |
| Typed field function matrix | Active | 4.693,75 μs | 32.730,22 μs | 28.036,47 μs | 85,66% | :white_check_mark: | Large projection query over typed columns with common SQL functions. |
| Typed field null comparison matrix | Active | 6.134,39 μs | 29.284,80 μs | 23.150,41 μs | 79,05% | :white_check_mark: | Typed inserts followed by null-handling and comparison predicates. |
| Typed field predicate matrix | Active | 4.072,73 μs | 31.067,80 μs | 26.995,08 μs | 86,89% | :white_check_mark: | Typed inserts followed by LIKE, BETWEEN, and null predicates. |
| Typed field storage matrix | Active | 6.825,44 μs | 36.822,74 μs | 29.997,30 μs | 81,46% | :white_check_mark: | Insert and read back a wide typed column matrix with boundary values. |
| Typed field text case matrix | Active | 6.435,86 μs | 29.302,54 μs | 22.866,68 μs | 78,04% | :white_check_mark: | Typed inserts followed by case conversion, trimming, and text predicates. |
| Typed field text length matrix | Active | 6.233,50 μs | 42.539,40 μs | 36.305,90 μs | 85,35% | :white_check_mark: | Typed inserts followed by text length, trim, and comparison projections. |
| Update by PK | Active | 2.058,20 μs | 32.574,00 μs | 30.515,80 μs | 93,68% | :white_check_mark: |  |
| Update/delete round trip | Active | 2.677,78 μs | 40.919,48 μs | 38.241,71 μs | 93,46% | :white_check_mark: | Update one row and delete another row in a single benchmark flow. |
| Upsert | Active | 2.516,94 μs | 28.811,40 μs | 26.294,46 μs | 91,26% | :white_check_mark: |  |
| **Dialect** |  |  |  |  |  |  |  |
| APPROX_COUNT_DISTINCT | Active | 569,46 μs | N/A | - | - | - | Benchmark for APPROX_COUNT_DISTINCT. |
| Compression | Active | 141,00 μs | N/A | - | - | - | Benchmark for COMPRESS and DECOMPRESS. |
| DB2 alias math | Active | 7,29 μs | N/A | - | - | - | Benchmark for ABSVAL, MOD, TRUNC, and TRUNCATE. |
| Execute block SQLSTATE 23000 | Active | N/A | N/A | - | - | - | Firebird EXECUTE BLOCK benchmark that traps SQLSTATE 23000. |
| Firebird alias math | Active | 5,74 μs | N/A | - | - | - | Benchmark for ABSVAL, BIN, COSH, SINH, TANH, and TRUNC. |
| FORMAT | Active | 5,60 μs | N/A | - | - | - | Benchmark for FORMAT. |
| FORMATMESSAGE | Active | 1,25 μs | N/A | - | - | - | Benchmark for FORMATMESSAGE. |
| Greatest/least/mod | Active | 964,24 μs | N/A | - | - | - | Benchmark for GREATEST, LEAST, and MOD. |
| ISJSON | Active | 5,96 μs | N/A | - | - | - | Benchmark for ISJSON. |
| Math COT | Active | 434,36 μs | N/A | - | - | - | Benchmark for COT and related inverse-trigonometric math. |
| Math functions | Active | 2.106,08 μs | N/A | - | - | - | Benchmark for ABS, CEIL/CEILING, DEGREES, FLOOR, LN/LOG10, POWER, RADIANS, ROUND, SIGN, SQRT, and SQUARE. |
| Math LOG2 | Active | 4,84 μs | N/A | - | - | - | Benchmark for LOG2. |
| Math LOG base | Active | 297,70 μs | N/A | - | - | - | Benchmark for an explicit-base LOG function. |
| Math PI | Active | 347,30 μs | N/A | - | - | - | Benchmark for PI. |
| Math RAND | Active | 5,70 μs | N/A | - | - | - | Benchmark for RAND. |
| Math remainder | Active | 7,88 μs | N/A | - | - | - | Benchmark for REMAINDER or MOD-style math operations. |
| Math transcendental functions | Active | 1.457,95 μs | N/A | - | - | - | Benchmark for ACOS, ASIN, ATAN, ATAN2, COS, EXP, SIN, and TAN. |
| Math TRUNC | Active | 4,90 μs | N/A | - | - | - | Benchmark for TRUNC and optional scale variants. |
| MySQL utility math | Active | 14,98 μs | N/A | - | - | - | Benchmark for BIN, GREATEST, LEAST, LOG2, MOD, POW, and TRUNCATE. |
| Parse family | Active | 175,83 μs | N/A | - | - | - | Benchmark for PARSE, TRY_CONVERT, and TRY_PARSE. |
| Parse string aggregate within group | Active | 12,33 μs | 13,62 μs | 1,30 μs | 9,51% | :white_check_mark: | Parser benchmark for ordered-set aggregate syntax. |
| Percentile aggregate functions | Active | 5,50 μs | N/A | - | - | - | Benchmark for PERCENTILE_CONT and PERCENTILE_DISC. |
| SCOPE_IDENTITY | Active | 503,66 μs | N/A | - | - | - | Benchmark for SCOPE_IDENTITY. |
| SOUNDEX | Active | 193,07 μs | N/A | - | - | - | Benchmark for SOUNDEX and DIFFERENCE. |
| SQL Server aggregate functions | Active | 231,66 μs | N/A | - | - | - | Benchmark for SQL Server aggregate scalar functions. |
| SQL Server context functions | Active | 253,00 μs | N/A | - | - | - | Benchmark for SQL Server context scalar functions. |
| SQL Server metadata functions | Active | 245,05 μs | N/A | - | - | - | Benchmark for SQL Server metadata scalar functions. |
| SQL Server session functions | Active | 368,60 μs | N/A | - | - | - | Benchmark for SQL Server session scalar functions. |
| SQL Server special functions | Active | 371,33 μs | N/A | - | - | - | Benchmark for SQL Server special scalar functions. |
| SQL Server system functions | Active | 558,42 μs | N/A | - | - | - | Benchmark for SQL Server system scalar functions. |
| SQL Server transaction state functions | Active | 234,63 μs | N/A | - | - | - | Benchmark for SQL Server transaction-state scalar functions. |
| String aggregate | Active | 546,35 μs | 1.760,70 μs | 1.214,35 μs | 68,97% | :white_check_mark: |  |
| String aggregate custom separator | Active | 1.015,10 μs | 1.607,16 μs | 592,06 μs | 36,84% | :white_check_mark: | Aggregate concatenation with custom separator benchmark. |
| String aggregate distinct | Active | 2.093,03 μs | 1.988,65 μs | -104,38 μs | -5,25% | :x: | DISTINCT aggregate concatenation benchmark. |
| String aggregate group case matrix | Active | 3.396,40 μs | N/A | - | - | - | Grouped string aggregation matrix with CASE and COALESCE. |
| String aggregate large group | Active | 1.625,85 μs | 1.521,51 μs | -104,34 μs | -6,86% | :x: | Large-group concatenation benchmark to stress aggregation engine. |
| String aggregate ordered | Active | 853,52 μs | 1.559,12 μs | 705,60 μs | 45,26% | :white_check_mark: | Ordered STRING_AGG / GROUP_CONCAT / LISTAGG benchmark. |
| String aggregate summary matrix | Active | 3.409,12 μs | N/A | - | - | - | Summary matrix combining ordered concatenation and row-count checks. |
| String aggregation group case matrix | Active | 4.080,09 μs | N/A | - | - | - | Alias benchmark for the grouped string aggregation matrix. |
| String aggregation summary matrix | Deprecated | 1.407,73 μs | N/A | - | - | - | Alias benchmark for the string aggregation summary matrix. |
| String aggregation variants | Active | 2.930,23 μs | N/A | - | - | - | Composite benchmark for the plain, ordered, distinct, custom-separator, and large-group string aggregation flows. |
| String basic functions | Active | 239,10 μs | N/A | - | - | - | Benchmark for LEN, LTRIM, RTRIM, and UNICODE. |
| STRING_ESCAPE | Active | 4,51 μs | N/A | - | - | - | Benchmark for STRING_ESCAPE. |
| SQL Server string metadata functions | Active | 221,59 μs | N/A | - | - | - | Benchmark for PARSENAME, QUOTENAME, and STR. |
| SQL Server string utility functions | Active | 274,66 μs | N/A | - | - | - | Benchmark for ASCII, CHARINDEX, BINARY_CHECKSUM, CHECKSUM, REPLICATE, REVERSE, SPACE, and STUFF. |
| TRANSLATE | Active | 8,38 μs | N/A | - | - | - | Benchmark for TRANSLATE. |
| **Json** |  |  |  |  |  |  |  |
| JSON each from array | Active | 453,22 μs | N/A | - | - | - | Read rows from json_each over a JSON array. |
| JSON each from object | Active | 533,70 μs | N/A | - | - | - | Read rows from json_each over a JSON object. |
| JSON insert cast | Active | 389,34 μs | 1.300,84 μs | 911,50 μs | 70,07% | :white_check_mark: | JSON insert/extract flow including type coercion and cast overhead. |
| JSON insert cast returns null | Active | 363,18 μs | N/A | - | - | - | Alias benchmark for the JSON insert/cast flow when the provider returns null. |
| JSON missing path read | Active | 582,51 μs | N/A | - | - | - | Path-oriented JSON extraction when the target path is absent. |
| JSON missing path returns null | Deprecated | 583,70 μs | N/A | - | - | - | Alias benchmark for a missing JSON path that returns null. |
| JSON_MODIFY replace | Active | 4,34 μs | N/A | - | - | - | Replace a nested JSON value with JSON_MODIFY. |
| JSON path read | Active | 524,92 μs | 1.528,50 μs | 1.003,58 μs | 65,66% | :white_check_mark: | Path-oriented JSON extraction with nested traversal. |
| JSON_QUERY root fragment | Active | 5,36 μs | N/A | - | - | - | Read a raw root fragment with JSON_QUERY. |
| JSON scalar read | Active | 442,92 μs | 1.468,26 μs | 1.025,34 μs | 69,83% | :white_check_mark: | JSON_VALUE / JSON_EXTRACT / operator-based scalar access. |
| JSON tree structure | Active | 7,65 μs | N/A | - | - | - | Read rows from json_tree over JSON. |
| JSON typed field matrix | Active | 6.398,22 μs | 36.116,78 μs | 29.718,56 μs | 82,28% | :white_check_mark: | Large projection query over JSON profile columns and typed fields. |
| OPENJSON array | Active | 5,62 μs | N/A | - | - | - | Read rows from OPENJSON over a JSON array. |
| Parse JSON extract | Active | 15,02 μs | 12,84 μs | -2,18 μs | -16,98% | :x: | Parser benchmark for JSON path extraction expressions. |
| **Setup** |  |  |  |  |  |  |  |
| Create schema | Active | 812,50 μs | 16.097,62 μs | 15.285,12 μs | 94,95% | :white_check_mark: |  |
| Create table | Active | N/A | N/A | - | - | - | Create the benchmark users table. |
| Create table with FK | Active | 3.021,86 μs | 39.259,00 μs | 36.237,14 μs | 92,3% | :white_check_mark: | Create the benchmark users and orders tables with a foreign-key relationship. |
| Create table with FK insert | Active | 2.294,47 μs | 49.898,28 μs | 47.603,81 μs | 95,4% | :white_check_mark: | Create the foreign-key tables and insert a referenced row. |
| Drop table | Active | 1.024,47 μs | 16.033,63 μs | 15.009,16 μs | 93,61% | :white_check_mark: | Drop the benchmark users table created by the DDL workflow. |
| Insert in table with FK | Deprecated | 2.153,80 μs | N/A | - | - | - | Alias benchmark for the foreign-key table insert flow. |
| **Temporal** |  |  |  |  |  |  |  |
| Date scalar | Active | 142,66 μs | 1.965,49 μs | 1.822,83 μs | 92,74% | :white_check_mark: |  |
| Scalar temporal matrix | Active | 1.078,24 μs | N/A | - | - | - | Composite benchmark for date scalar, current timestamp, DATEADD, and current-time predicate/order flows. |
| Temporal arithmetic matrix | Active | 6.648,87 μs | 28.864,72 μs | 22.215,85 μs | 76,97% | :white_check_mark: | Large projection query over temporal arithmetic and fallback logic. |
| Temporal comparison matrix | Active | 6.100,80 μs | 28.162,46 μs | 22.061,66 μs | 78,34% | :white_check_mark: | Large projection query over temporal comparisons and fallback logic. |
| Temporal current timestamp | Active | 151,08 μs | 2.009,86 μs | 1.858,78 μs | 92,48% | :white_check_mark: | CURRENT_TIMESTAMP / NOW / GETDATE / SYSTIMESTAMP benchmark. |
| Temporal DATEADD | Active | 341,80 μs | 1.821,36 μs | 1.479,56 μs | 81,23% | :white_check_mark: | DATEADD / DATE_ADD / TIMESTAMPADD cross-dialect benchmark. |
| Temporal DATEDIFF_BIG | Active | 5,70 μs | N/A | - | - | - | DATEDIFF_BIG benchmark for large-span differences. |
| Temporal DATETRUNC | Active | 6,45 μs | N/A | - | - | - | DATETRUNC benchmark for SQL Server-compatible providers. |
| Temporal EOMONTH | Active | 6,00 μs | N/A | - | - | - | EOMONTH benchmark for month-end calculation. |
| Temporal field matrix | Active | 6.566,43 μs | 29.645,00 μs | 23.078,58 μs | 77,85% | :white_check_mark: | Large projection query over temporal columns and typed fields. |
| Temporal FROMPARTS | Active | 7,33 μs | N/A | - | - | - | DATEFROMPARTS, DATETIMEFROMPARTS, and related constructor benchmark. |
| Temporal NOW in ORDER BY | Active | 457,63 μs | 1.492,93 μs | 1.035,31 μs | 69,35% | :white_check_mark: | Sort/order benchmark involving current time expressions. |
| Temporal NOW in WHERE | Active | 300,90 μs | 1.880,25 μs | 1.579,35 μs | 84% | :white_check_mark: | Predicate evaluation with current time function. |
| Temporal time zone offset | Active | 5,12 μs | N/A | - | - | - | DATEPART, DATENAME, TODATETIMEOFFSET, and SWITCHOFFSET benchmark. |
| **Transactions** |  |  |  |  |  |  |  |
| Nested savepoint flow | Active | 2.877,12 μs | 26.909,84 μs | 24.032,72 μs | 89,31% | :white_check_mark: | Benchmark for nested savepoint orchestration in realistic transactional flows. |
| Parameter transaction commit | Active | 5.136,24 μs | 28.108,92 μs | 22.972,68 μs | 81,73% | :white_check_mark: | Commit typed parameter inserts inside a transaction. |
| Parameter transaction rollback | Active | 2.920,60 μs | 24.075,80 μs | 21.155,20 μs | 87,87% | :white_check_mark: | Roll back typed parameter inserts inside a transaction. |
| Release savepoint | Active | 138,50 μs | 3.654,06 μs | 3.515,56 μs | 96,21% | :white_check_mark: | Benchmark for RELEASE SAVEPOINT handling. |
| Rollback to savepoint | Active | 2.964,90 μs | 23.616,90 μs | 20.652,00 μs | 87,45% | :white_check_mark: | Benchmark for rollback-to-savepoint and snapshot restoration. |
| Savepoint create | Active | 110,86 μs | 2.753,56 μs | 2.642,70 μs | 95,97% | :white_check_mark: | Benchmark for SAVEPOINT creation cost and transaction state tracking. |
| Transactional update/delete commit | Active | 3.014,98 μs | 35.527,28 μs | 32.512,30 μs | 91,51% | :white_check_mark: | Commit an update/delete workflow inside one transaction. |
| Transaction commit | Active | 2.437,85 μs | 23.067,90 μs | 20.630,05 μs | 89,43% | :white_check_mark: |  |
| Transaction rollback | Active | 2.924,28 μs | 15.711,83 μs | 12.787,55 μs | 81,39% | :white_check_mark: |  |

Source files:
- ./../../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Npgsql_DbSqlLikeMem_Benchmarks-report.html
- ./../../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Npgsql_Testcontainers_Benchmarks-report.html

## SQLite

| Feature | Status | DbSqlLikeMem | Native | Diff | Percent | Result | Description |
|---|:---:|---:|---:|---:|---:|:---:|:---:|
| **AdvancedQuery** |  |  |  |  |  |  |  |
| Apply temporal composite | Active | 1.662,32 μs | 399,85 μs | -1.262,47 μs | -315,74% | :x: | Composite benchmark that combines CROSS APPLY, OUTER APPLY, and temporal joins. |
| Apply window temporal composite | Active | 4.149,21 μs | 497,00 μs | -3.652,21 μs | -734,85% | :x: | Composite benchmark that combines CROSS APPLY, OUTER APPLY, and window-temporal joins. |
| Batch returning insert | Deprecated | 2.068,00 μs | 626,42 μs | -1.441,58 μs | -230,13% | :x: | Alias benchmark for the batch insert returning flow. |
| BETWEEN predicate | Active | 540,20 μs | 111,38 μs | -428,82 μs | -385,01% | :x: | BETWEEN predicate benchmark over the seeded users table. |
| Cross apply projection | Active | 1.490,70 μs | 203,28 μs | -1.287,42 μs | -633,32% | :x: | Complex query benchmark using CROSS APPLY or LATERAL semantics. |
| CTE materialized hint | Active | 453,28 μs | 98,42 μs | -354,86 μs | -360,56% | :x: | CTE query that uses a MATERIALIZED hint when the provider supports it. |
| CTE simple | Active | 557,97 μs | 178,78 μs | -379,19 μs | -212,1% | :x: | Backlog benchmark for common table expressions. |
| Distinct LIKE order by ordinal matrix | Active | 569,13 μs | 150,78 μs | -418,35 μs | -277,47% | :x: | DISTINCT projection with a text filter ordered by ordinal position. |
| Distinct ON projection | Active | 5,81 μs | 3,14 μs | -2,67 μs | -85,03% | :x: | DISTINCT ON projection over users and orders. |
| Distinct order by ordinal matrix | Active | 510,56 μs | 127,88 μs | -382,69 μs | -299,26% | :x: | DISTINCT projection ordered by ordinal position. |
| Distinct projection | Active | 448,75 μs | 112,62 μs | -336,13 μs | -298,46% | :x: | Complex query benchmark for DISTINCT projection paths. |
| Equal predicate | Active | 641,67 μs | 49,63 μs | -592,05 μs | -1193,05% | :x: | Equality predicate benchmark over the seeded users table. |
| FOR JSON PATH projection | Active | 5,91 μs | 5,73 μs | -0,18 μs | -3,14% | :x: | Projection benchmark for FOR JSON PATH over the users table. |
| Greater-than-or-equal predicate | Active | 536,35 μs | 159,40 μs | -376,95 μs | -236,48% | :x: | Greater-than-or-equal predicate benchmark over the seeded users table. |
| Greater-than predicate | Active | 464,35 μs | 108,19 μs | -356,16 μs | -329,2% | :x: | Greater-than predicate benchmark over the seeded users table. |
| Group by HAVING | Active | 869,85 μs | 159,38 μs | -710,47 μs | -445,77% | :x: | Complex query benchmark for GROUP BY ... HAVING. |
| Group by name having matrix | Active | 638,90 μs | 229,20 μs | -409,70 μs | -178,75% | :x: | Group users by Name with HAVING filtering. |
| Group by name initial matrix | Active | 2.832,93 μs | 317,20 μs | -2.515,73 μs | -793,1% | :x: | Group users by their initial letter and aggregate the counts. |
| Group by ordinal matrix | Active | 1.148,96 μs | 213,03 μs | -935,94 μs | -439,35% | :x: | Group users by ordinal position. |
| IN-list predicate | Active | 409,82 μs | 85,78 μs | -324,04 μs | -377,76% | :x: | IN-list predicate benchmark over the seeded users table. |
| Join cast null matrix | Active | 2.624,66 μs | 397,80 μs | -2.226,86 μs | -559,79% | :x: | Joined users-and-orders projection with casts and null handling. |
| Join cast text comparison matrix | Active | 3.015,30 μs | 480,74 μs | -2.534,56 μs | -527,22% | :x: | Joined users-and-orders projection with text casts and comparisons. |
| Join distinct case matrix | Active | 1.804,52 μs | 281,92 μs | -1.522,60 μs | -540,08% | :x: | Joined users-and-orders projection with DISTINCT counts and CASE expressions. |
| Join distinct HAVING matrix | Active | 2.682,05 μs | 272,30 μs | -2.409,75 μs | -884,96% | :x: | Joined users-and-orders projection with DISTINCT counts and HAVING filtering. |
| Join HAVING cast matrix | Active | 2.980,35 μs | 296,98 μs | -2.683,37 μs | -903,55% | :x: | Joined users-and-orders projection with HAVING filters and casts. |
| Join length numeric matrix | Active | 2.585,18 μs | 406,32 μs | -2.178,86 μs | -536,24% | :x: | Joined users-and-orders projection with text-length and numeric comparisons. |
| Join null aggregate matrix | Active | 2.143,05 μs | 377,11 μs | -1.765,94 μs | -468,28% | :x: | Joined users-and-orders projection with null-handling aggregates. |
| Join temporal matrix | Active | 2.445,55 μs | 309,48 μs | -2.136,07 μs | -690,21% | :x: | Joined temporal comparison matrix. |
| Join text case length matrix | Active | 2.363,85 μs | 376,80 μs | -1.987,05 μs | -527,35% | :x: | Joined users-and-orders projection with text-case, length, and aggregate comparisons. |
| Join typed expression matrix | Active | 3.339,30 μs | 453,70 μs | -2.885,60 μs | -636,01% | :x: | Joined users-and-orders projection with typed expressions and aggregates. |
| Join window aggregate temporal matrix | Active | 5.745,98 μs | 439,95 μs | -5.306,03 μs | -1206,05% | :x: | Joined window, aggregate, and temporal matrix. |
| Join window matrix | Active | 1.440,83 μs | 339,15 μs | -1.101,68 μs | -324,83% | :x: | Joined window-function matrix. |
| Join window temporal matrix | Active | 2.434,34 μs | 366,62 μs | -2.067,72 μs | -564% | :x: | Joined window-function matrix with temporal comparisons. |
| Less-than-or-equal predicate | Active | 426,38 μs | 115,34 μs | -311,03 μs | -269,67% | :x: | Less-than-or-equal predicate benchmark over the seeded users table. |
| Less-than predicate | Active | 557,25 μs | 118,44 μs | -438,81 μs | -370,49% | :x: | Less-than predicate benchmark over the seeded users table. |
| LIKE predicate | Active | 606,48 μs | 92,76 μs | -513,72 μs | -553,81% | :x: | LIKE predicate benchmark over the seeded users table. |
| Merge basic | Deprecated | 2.126,98 μs | 644,82 μs | -1.482,16 μs | -229,86% | :x: | Provider-specific alias for the upsert path. |
| Merge insert then update | Active | 5,92 μs | 5,60 μs | -0,32 μs | -5,71% | :x: | Insert a row with merge and then update the same row with a second merge. |
| Multi-join aggregate | Active | 1.576,25 μs | 210,48 μs | -1.365,77 μs | -648,88% | :x: | Complex query benchmark for repeated joins with aggregate cardinality. |
| Name pagination matrix | Active | 776,30 μs | 228,20 μs | -548,10 μs | -240,18% | :x: | Paginate a seeded users table ordered by Name. |
| Not equal predicate | Active | 620,88 μs | 120,78 μs | -500,10 μs | -414,06% | :x: | Not-equal predicate benchmark over the seeded users table. |
| NOT IN subquery NULL | Active | 1.524,05 μs | 149,72 μs | -1.374,33 μs | -917,93% | :x: | NOT IN subquery benchmark with a NULL branch. |
| NOT LIKE predicate | Active | 607,92 μs | 94,47 μs | -513,45 μs | -543,51% | :x: | NOT LIKE predicate benchmark over the seeded users table. |
| Order by Name descending matrix | Active | 321,08 μs | 157,24 μs | -163,83 μs | -104,19% | :x: | Order the seeded users table by Name in descending order. |
| Order by Name matrix | Active | 625,73 μs | 93,08 μs | -532,65 μs | -572,24% | :x: | Order the seeded users table by Name. |
| Order by ordinal matrix | Active | 292,48 μs | 160,55 μs | -131,93 μs | -82,17% | :x: | Order the seeded users table by ordinal position. |
| Outer apply projection | Active | 402,82 μs | 241,26 μs | -161,56 μs | -66,97% | :x: | Complex query benchmark using OUTER APPLY or LEFT LATERAL semantics. |
| Paged name projection | Active | 524,30 μs | 186,06 μs | -338,24 μs | -181,79% | :x: | Complex query benchmark for ordered pagination across dialects. |
| Parse auto-dialect TOP/LIMIT/FETCH | Active | 12,38 μs | 10,83 μs | -1,56 μs | -14,36% | :x: | Parser benchmark for automatic pagination dialect adaptation. |
| Parse complex join | Active | 12,70 μs | 28,88 μs | 16,18 μs | 56,02% | :white_check_mark: | Parser-focused benchmark for larger join trees and predicates. |
| Parse insert returning | Active | 17,66 μs | 15,66 μs | -2,00 μs | -12,77% | :x: | Parser benchmark for INSERT ... RETURNING flows. |
| Parse on conflict do update | Active | 6,55 μs | 10,29 μs | 3,74 μs | 36,35% | :white_check_mark: | Parser benchmark for PostgreSQL/SQLite style UPSERT syntax handling. |
| Parse simple select | Active | 26,00 μs | 11,44 μs | -14,56 μs | -127,27% | :x: | Parser-focused benchmark to isolate simple SELECT parsing cost. |
| Partition pruning select | Active | 498,24 μs | 208,22 μs | -290,02 μs | -139,29% | :x: | Backlog benchmark for partition-pruned read paths. |
| Pivot count | Active | 828,45 μs | 90,00 μs | -738,45 μs | -820,5% | :x: | Backlog benchmark for PIVOT/UNPIVOT style transformation. |
| Relational composite | Active | 15.030,00 μs | 989,53 μs | -14.040,47 μs | -1418,9% | :x: | Composite benchmark that chains the core relational query flows. |
| Returning insert | Active | 1.895,35 μs | 437,68 μs | -1.457,68 μs | -333,05% | :x: | MariaDB-specific INSERT RETURNING benchmark; other providers fall back to a plain insert path. |
| Returning update | Deprecated | 1.982,05 μs | 925,94 μs | -1.056,11 μs | -114,06% | :x: | Provider-specific alias for a plain update/readback path when RETURNING or OUTPUT is unavailable. |
| Apply projection | Active | 2.412,72 μs | 224,70 μs | -2.188,02 μs | -973,75% | :x: | Combined CROSS APPLY and OUTER APPLY projection benchmark. |
| Select BETWEEN LIKE ORDER BY | Active | 520,46 μs | 157,38 μs | -363,08 μs | -230,7% | :x: | Combined predicate and ordering benchmark using BETWEEN, LIKE, and ORDER BY. |
| Select correlated count | Active | 1.770,56 μs | 138,52 μs | -1.632,04 μs | -1178,2% | :x: | Complex query benchmark using a correlated COUNT subquery in a predicate. |
| Select EXISTS predicate | Active | 902,18 μs | 156,80 μs | -745,38 μs | -475,37% | :x: | Complex query benchmark using EXISTS with a correlated subquery. |
| Select IN subquery | Active | 790,24 μs | 155,94 μs | -634,30 μs | -406,76% | :x: | Complex query benchmark using an IN sub-select predicate. |
| Select LEFT JOIN anti-join | Active | 741,71 μs | 200,65 μs | -541,06 μs | -269,65% | :x: | Complex query benchmark using LEFT JOIN ... IS NULL anti-join semantics. |
| Select NOT EXISTS predicate | Active | 955,65 μs | 170,98 μs | -784,67 μs | -458,93% | :x: | Complex query benchmark using NOT EXISTS with a correlated subquery. |
| Select NOT IN subquery | Active | 871,70 μs | 152,12 μs | -719,58 μs | -473,03% | :x: | Complex query benchmark using a NOT IN sub-select predicate. |
| Range and pivot | Active | 2.528,13 μs | 473,04 μs | -2.055,09 μs | -434,44% | :x: | Combined range filtering and pivot-style aggregation benchmark. |
| Select scalar CASE matrix | Active | 2.448,65 μs | 241,02 μs | -2.207,63 μs | -915,95% | :x: | Complex query benchmark combining scalar subqueries and CASE expressions. |
| Select scalar subquery | Active | 631,20 μs | 151,90 μs | -479,30 μs | -315,54% | :x: | Complex query benchmark using a scalar sub-select. |
| Scalar subquery CASE matrix | Active | 2.323,78 μs | 216,72 μs | -2.107,06 μs | -972,25% | :x: | Scalar subquery CASE matrix benchmark. |
| Window functions | Active | 1.873,33 μs | 306,72 μs | -1.566,61 μs | -510,76% | :x: | Combined row-number, lag, and lead benchmark. |
| STRING_SPLIT projection | Active | 5,04 μs | 4,72 μs | -0,32 μs | -6,78% | :x: | Projection benchmark for STRING_SPLIT over a user email column. |
| UNION ALL projection | Active | 677,84 μs | 149,82 μs | -528,02 μs | -352,44% | :x: | Complex query benchmark for UNION ALL over compatible projections. |
| UNION projection | Active | 839,33 μs | 153,43 μs | -685,90 μs | -447,04% | :x: | Complex query benchmark for UNION over compatible projections. |
| Upsert insert then update | Active | 3.080,30 μs | 964,98 μs | -2.115,33 μs | -219,21% | :x: | Insert a row with upsert and then update the same row with a second upsert. |
| Window FIRST_VALUE and LAST_VALUE | Active | 641,53 μs | 162,72 μs | -478,80 μs | -294,25% | :x: | Backlog benchmark for first/last value window functions. |
| Window LAG | Active | 676,22 μs | 162,81 μs | -513,41 μs | -315,34% | :x: | Backlog benchmark for LAG/analytic window processing. |
| Window LEAD | Active | 585,01 μs | 148,34 μs | -436,67 μs | -294,37% | :x: | Backlog benchmark for LEAD/analytic window processing. |
| Window NTH_VALUE | Active | 523,78 μs | 198,93 μs | -324,84 μs | -163,3% | :x: | Backlog benchmark for NTH_VALUE window function. |
| Window NTILE | Active | 470,65 μs | 153,00 μs | -317,65 μs | -207,61% | :x: | Backlog benchmark for NTILE distribution windows. |
| Window PERCENT_RANK and CUME_DIST | Active | 928,82 μs | 248,78 μs | -680,04 μs | -273,35% | :x: | Backlog benchmark for percentile distribution windows. |
| Window RANK and DENSE_RANK | Active | 1.605,06 μs | 674,18 μs | -930,88 μs | -138,08% | :x: | Backlog benchmark for ranking window functions. |
| Window ROW_NUMBER | Active | 613,05 μs | 195,78 μs | -417,27 μs | -213,13% | :x: | Backlog benchmark for ROW_NUMBER window function. |
| **Batch** |  |  |  |  |  |  |  |
| Batch insert 10 | Active | 2.092,06 μs | 454,34 μs | -1.637,72 μs | -360,46% | :x: | Multi-statement / runner-oriented batch insert scenario. |
| Batch insert 100 | Active | 9.379,62 μs | 923,45 μs | -8.456,17 μs | -915,71% | :x: | Multi-statement / runner-oriented batch insert 100 scenario. |
| Batch mixed read/write | Active | 2.243,00 μs | 528,70 μs | -1.714,30 μs | -324,25% | :x: | Mixed DML and query batch flow closer to real application scripts. |
| Batch non-query | Active | 1.730,18 μs | 519,64 μs | -1.210,53 μs | -232,96% | :x: | Benchmark for pure non-query batch execution. |
| Batch reader multi-result | Active | 1.978,48 μs | 615,63 μs | -1.362,86 μs | -221,38% | :x: | ExecuteReader and multi-result batch flow. |
| Batch row count in batch | Deprecated | 1.876,62 μs | 404,54 μs | -1.472,08 μs | -363,89% | :x: | Alias benchmark for the batched row-count flow. |
| Batch scalar | Active | 2.262,80 μs | 478,23 μs | -1.784,58 μs | -373,17% | :x: | Multi-statement scalar pipeline benchmark. |
| Batch transaction control | Active | 1.638,05 μs | 463,73 μs | -1.174,32 μs | -253,24% | :x: | Batch flow with BEGIN/COMMIT/ROLLBACK or equivalent transaction control. |
| Insert batch 10 | Active | 3.957,43 μs | 568,35 μs | -3.389,08 μs | -596,3% | :x: | New benchmark for smaller batch size to complement InsertBatch100. |
| Insert batch 100 | Active | 17.926,76 μs | 3.192,42 μs | -14.734,34 μs | -461,54% | :x: |  |
| Insert batch 100 parallel | Active | 19.842,70 μs | 5.651,60 μs | -14.191,10 μs | -251,1% | :x: | Priority benchmark to measure concurrent batch insert throughput. |
| Parse multi-statement batch | Active | 16,50 μs | 14,06 μs | -2,44 μs | -17,35% | :x: | Parser benchmark for multi-statement scripts and batch splitting. |
| Row count in batch | Active | 1.921,23 μs | 385,53 μs | -1.535,70 μs | -398,33% | :x: | Rowcount tracking across batch statements. |
| **Core** |  |  |  |  |  |  |  |
| All rows count | Active | 626,58 μs | 193,30 μs | -433,28 μs | -224,15% | :x: | Count the rows returned by a select over the seeded users table. |
| All rows snapshot | Active | 732,65 μs | 189,72 μs | -542,93 μs | -286,17% | :x: | Capture the ordered Name snapshot returned by a select over the seeded users table. |
| Check constraints invalid insert | Active | 2.063,90 μs | 959,70 μs | -1.104,20 μs | -115,06% | :x: | Attempt an insert that violates a CHECK constraint. |
| Check constraints invalid update | Active | 2.211,24 μs | 1.026,90 μs | -1.184,34 μs | -115,33% | :x: | Attempt an update that violates a CHECK constraint. |
| Check constraints valid insert | Active | 2.457,73 μs | 630,64 μs | -1.827,09 μs | -289,72% | :x: | Insert a row that satisfies the configured CHECK constraints. |
| Connection open | Active | 78,20 μs | 75,52 μs | -2,68 μs | -3,55% | :x: |  |
| Delete by PK | Active | 1.801,71 μs | 443,96 μs | -1.357,75 μs | -305,83% | :x: |  |
| Insert custom start id | Active | 2.262,43 μs | 467,14 μs | -1.795,29 μs | -384,31% | :x: | Insert rows starting from a custom id. |
| Insert default columns | Active | 2.562,74 μs | 764,73 μs | -1.798,01 μs | -235,12% | :x: | Insert a row while omitting the default-backed columns. |
| Insert NOT NULL without default | Active | 749,18 μs | 634,73 μs | -114,45 μs | -18,03% | :x: | Attempt an insert that omits a required NOT NULL column. |
| Insert nullable columns | Active | 1.649,15 μs | 760,18 μs | -888,98 μs | -116,94% | :x: | Insert a row while omitting nullable columns. |
| Insert single row | Active | 1.933,08 μs | 490,88 μs | -1.442,20 μs | -293,8% | :x: |  |
| Parameter date and currency matrix | Active | 1.415,50 μs | 668,84 μs | -746,66 μs | -111,64% | :x: | Benchmark for typed parameter projection across date and currency values. |
| Parameter insert null round trip | Active | 2.643,59 μs | 849,33 μs | -1.794,27 μs | -211,26% | :x: | Benchmark for inserting nullable typed parameters and reading them back. |
| Parameter insert round trip | Active | 3.273,90 μs | 1.442,72 μs | -1.831,18 μs | -126,93% | :x: | Benchmark for inserting rows with typed parameters and reading them back. |
| Parameter insert single | Active | 2.073,32 μs | 982,29 μs | -1.091,03 μs | -111,07% | :x: | Benchmark for binding parameters in a single-row INSERT. |
| Parameter projection | Active | 2.400,78 μs | 1.017,80 μs | -1.382,98 μs | -135,88% | :x: | Benchmark for binding a broad set of parameter types in a scalar projection. |
| Parameter round trip matrix | Active | 2.941,10 μs | 888,96 μs | -2.052,14 μs | -230,85% | :x: | Benchmark for a typed insert/select round trip over user columns. |
| Parameter select by id | Active | 473,54 μs | 176,98 μs | -296,57 μs | -167,57% | :x: | Benchmark for a parameterized lookup by id over a seeded users table. |
| Parameter select by name | Active | 490,07 μs | 185,56 μs | -304,51 μs | -164,1% | :x: | Benchmark for a parameterized lookup by name over a seeded users table. |
| Parameter type matrix | Active | 2.368,70 μs | 977,20 μs | -1.391,50 μs | -142,4% | :x: | Benchmark for typed parameter projection across text, numeric, temporal, GUID, and binary values. |
| Parameter update/delete round trip | Active | 2.584,76 μs | 442,48 μs | -2.142,29 μs | -484,16% | :x: | Parameterized update and delete round trip over the users table. |
| Row count after insert | Active | 1.369,02 μs | 391,08 μs | -977,95 μs | -250,07% | :x: | ROWCOUNT/ROW_COUNT/CHANGES style post-insert tracking. |
| Row count after select | Active | 172,90 μs | 126,97 μs | -45,93 μs | -36,17% | :x: | FOUND_ROWS()/rowcount-style post-select tracking. |
| Row count after update | Active | 1.872,96 μs | 555,44 μs | -1.317,52 μs | -237,2% | :x: | ROWCOUNT/ROW_COUNT/CHANGES style post-update tracking. |
| Select by PK | Active | 315,80 μs | 111,80 μs | -204,00 μs | -182,47% | :x: |  |
| Select join | Active | 762,01 μs | 119,30 μs | -642,71 μs | -538,73% | :x: |  |
| Join count | Active | 687,28 μs | 126,33 μs | -560,95 μs | -444,05% | :x: | Count the joined rows returned by the users and orders join. |
| Sequence CASE/WHERE matrix | Active | pending | pending | - | - | - | Evaluate sequence values inside CASE and WHERE predicates. |
| Sequence current value | Active | pending | pending | - | - | - | Read the current value from a database sequence after consumption. |
| Sequence expression filter | Active | pending | pending | - | - | - | Use a sequence expression inside a filtered query. |
| Sequence insert expression | Active | pending | pending | - | - | - | Insert rows using a sequence expression inside VALUES. |
| Sequence insert round-trip | Active | pending | pending | - | - | - | Insert rows using sequence-generated keys and read them back. |
| Sequence join aggregate | Active | pending | pending | - | - | - | Join sequence-driven rows and aggregate the results. |
| Sequence next value | Active | pending | pending | - | - | - |  |
| Sequence select projection | Active | pending | pending | - | - | - | Project the next sequence value in a SELECT query. |
| Sequence temporal matrix | Active | pending | pending | - | - | - | Combine sequence values with temporal expressions. |
| Stored procedure call | Active | 478,32 μs | 3,60 μs | -474,72 μs | -13186,67% | :x: | Benchmark for calling a registered stored procedure in the mock runtime. |
| Typed field and function blend | Active | 6.762,44 μs | 537,78 μs | -6.224,67 μs | -1157,49% | :x: | Typed inserts followed by common scalar functions over numeric, text, and temporal columns. |
| Typed field calculation matrix | Active | 5.216,34 μs | 691,33 μs | -4.525,02 μs | -654,54% | :x: | Large projection query over typed columns with casts, arithmetic, and predicates. |
| Typed field cast calculation matrix | Active | 6.042,30 μs | 670,56 μs | -5.371,74 μs | -801,08% | :x: | Typed inserts followed by casts, arithmetic, and boolean-style calculations. |
| Typed field compound predicate matrix | Active | 3.020,18 μs | 427,93 μs | -2.592,25 μs | -605,77% | :x: | Typed inserts followed by a compound predicate count over text and null checks. |
| Typed field function matrix | Active | 4.365,83 μs | 685,80 μs | -3.680,02 μs | -536,6% | :x: | Large projection query over typed columns with common SQL functions. |
| Typed field null comparison matrix | Active | 5.179,18 μs | 628,45 μs | -4.550,73 μs | -724,12% | :x: | Typed inserts followed by null-handling and comparison predicates. |
| Typed field predicate matrix | Active | 3.349,10 μs | 621,17 μs | -2.727,93 μs | -439,16% | :x: | Typed inserts followed by LIKE, BETWEEN, and null predicates. |
| Typed field storage matrix | Active | 5.402,78 μs | 1.302,48 μs | -4.100,30 μs | -314,81% | :x: | Insert and read back a wide typed column matrix with boundary values. |
| Typed field text case matrix | Active | 6.065,88 μs | 596,40 μs | -5.469,48 μs | -917,08% | :x: | Typed inserts followed by case conversion, trimming, and text predicates. |
| Typed field text length matrix | Active | 6.589,76 μs | 673,80 μs | -5.915,96 μs | -878% | :x: | Typed inserts followed by text length, trim, and comparison projections. |
| Update by PK | Active | 2.038,96 μs | 508,10 μs | -1.530,86 μs | -301,29% | :x: |  |
| Update/delete round trip | Active | 2.227,92 μs | 454,85 μs | -1.773,07 μs | -389,81% | :x: | Update one row and delete another row in a single benchmark flow. |
| Upsert | Active | 2.164,88 μs | 478,80 μs | -1.686,08 μs | -352,15% | :x: |  |
| **Dialect** |  |  |  |  |  |  |  |
| APPROX_COUNT_DISTINCT | Active | 515,32 μs | 451,48 μs | -63,84 μs | -14,14% | :x: | Benchmark for APPROX_COUNT_DISTINCT. |
| Compression | Active | 234,93 μs | 228,53 μs | -6,41 μs | -2,8% | :x: | Benchmark for COMPRESS and DECOMPRESS. |
| DB2 alias math | Active | 5,20 μs | 4,02 μs | -1,18 μs | -29,35% | :x: | Benchmark for ABSVAL, MOD, TRUNC, and TRUNCATE. |
| Execute block SQLSTATE 23000 | Active | N/A | N/A | - | - | - | Firebird EXECUTE BLOCK benchmark that traps SQLSTATE 23000. |
| Firebird alias math | Active | 4,50 μs | 5,46 μs | 0,96 μs | 17,58% | :white_check_mark: | Benchmark for ABSVAL, BIN, COSH, SINH, TANH, and TRUNC. |
| FORMAT | Active | 3,64 μs | 3,45 μs | -0,19 μs | -5,51% | :x: | Benchmark for FORMAT. |
| FORMATMESSAGE | Active | 3,75 μs | 4,16 μs | 0,41 μs | 9,86% | :white_check_mark: | Benchmark for FORMATMESSAGE. |
| Greatest/least/mod | Active | 5,13 μs | 6,23 μs | 1,09 μs | 17,59% | :white_check_mark: | Benchmark for GREATEST, LEAST, and MOD. |
| ISJSON | Active | 4,65 μs | 2,98 μs | -1,67 μs | -56,04% | :x: | Benchmark for ISJSON. |
| Math COT | Active | 5,38 μs | 3,37 μs | -2,01 μs | -59,5% | :x: | Benchmark for COT and related inverse-trigonometric math. |
| Math functions | Active | 1.900,68 μs | 211,46 μs | -1.689,22 μs | -798,83% | :x: | Benchmark for ABS, CEIL/CEILING, DEGREES, FLOOR, LN/LOG10, POWER, RADIANS, ROUND, SIGN, SQRT, and SQUARE. |
| Math LOG2 | Active | 7,14 μs | 4,44 μs | -2,70 μs | -60,81% | :x: | Benchmark for LOG2. |
| Math LOG base | Active | 4,63 μs | 1,55 μs | -3,08 μs | -198,39% | :x: | Benchmark for an explicit-base LOG function. |
| Math PI | Active | 5,65 μs | 4,88 μs | -0,77 μs | -15,78% | :x: | Benchmark for PI. |
| Math RAND | Active | 6,69 μs | 5,24 μs | -1,45 μs | -27,67% | :x: | Benchmark for RAND. |
| Math remainder | Active | 3,28 μs | 3,98 μs | 0,71 μs | 17,71% | :white_check_mark: | Benchmark for REMAINDER or MOD-style math operations. |
| Math transcendental functions | Active | 5,40 μs | 5,03 μs | -0,38 μs | -7,46% | :x: | Benchmark for ACOS, ASIN, ATAN, ATAN2, COS, EXP, SIN, and TAN. |
| Math TRUNC | Active | 5,73 μs | 7,26 μs | 1,53 μs | 21,07% | :white_check_mark: | Benchmark for TRUNC and optional scale variants. |
| MySQL utility math | Active | 5,40 μs | 6,37 μs | 0,97 μs | 15,23% | :white_check_mark: | Benchmark for BIN, GREATEST, LEAST, LOG2, MOD, POW, and TRUNCATE. |
| Parse family | Active | 187,16 μs | 209,23 μs | 22,07 μs | 10,55% | :white_check_mark: | Benchmark for PARSE, TRY_CONVERT, and TRY_PARSE. |
| Parse string aggregate within group | Active | 20,48 μs | 18,82 μs | -1,66 μs | -8,82% | :x: | Parser benchmark for ordered-set aggregate syntax. |
| Percentile aggregate functions | Active | 10,18 μs | 8,82 μs | -1,36 μs | -15,35% | :x: | Benchmark for PERCENTILE_CONT and PERCENTILE_DISC. |
| SCOPE_IDENTITY | Active | 237,42 μs | 285,03 μs | 47,61 μs | 16,7% | :white_check_mark: | Benchmark for SCOPE_IDENTITY. |
| SOUNDEX | Active | 216,64 μs | 186,60 μs | -30,04 μs | -16,1% | :x: | Benchmark for SOUNDEX and DIFFERENCE. |
| SQL Server aggregate functions | Active | 267,12 μs | 317,50 μs | 50,38 μs | 15,87% | :white_check_mark: | Benchmark for SQL Server aggregate scalar functions. |
| SQL Server context functions | Active | 235,48 μs | 291,38 μs | 55,90 μs | 19,18% | :white_check_mark: | Benchmark for SQL Server context scalar functions. |
| SQL Server metadata functions | Active | 314,82 μs | 379,72 μs | 64,90 μs | 17,09% | :white_check_mark: | Benchmark for SQL Server metadata scalar functions. |
| SQL Server session functions | Active | 270,80 μs | 230,82 μs | -39,98 μs | -17,32% | :x: | Benchmark for SQL Server session scalar functions. |
| SQL Server special functions | Active | 565,84 μs | 472,48 μs | -93,36 μs | -19,76% | :x: | Benchmark for SQL Server special scalar functions. |
| SQL Server system functions | Active | 252,32 μs | 184,93 μs | -67,39 μs | -36,44% | :x: | Benchmark for SQL Server system scalar functions. |
| SQL Server transaction state functions | Active | 195,42 μs | 292,22 μs | 96,80 μs | 33,13% | :white_check_mark: | Benchmark for SQL Server transaction-state scalar functions. |
| String aggregate | Active | 552,10 μs | 115,45 μs | -436,65 μs | -378,22% | :x: |  |
| String aggregate custom separator | Active | 610,86 μs | 145,54 μs | -465,32 μs | -319,72% | :x: | Aggregate concatenation with custom separator benchmark. |
| String aggregate distinct | Active | 452,40 μs | 77,88 μs | -374,52 μs | -480,89% | :x: | DISTINCT aggregate concatenation benchmark. |
| String aggregate group case matrix | Active | 3.386,89 μs | 1.413,01 μs | -1.973,88 μs | -139,69% | :x: | Grouped string aggregation matrix with CASE and COALESCE. |
| String aggregate large group | Active | 543,93 μs | 99,93 μs | -444,00 μs | -444,31% | :x: | Large-group concatenation benchmark to stress aggregation engine. |
| String aggregate ordered | Active | 480,87 μs | 116,71 μs | -364,16 μs | -312,02% | :x: | Ordered STRING_AGG / GROUP_CONCAT / LISTAGG benchmark. |
| String aggregate summary matrix | Active | 1.177,12 μs | 121,70 μs | -1.055,42 μs | -867,23% | :x: | Summary matrix combining ordered concatenation and row-count checks. |
| String aggregation group case matrix | Active | 4.274,12 μs | 2.835,41 μs | -1.438,71 μs | -50,74% | :x: | Alias benchmark for the grouped string aggregation matrix. |
| String aggregation summary matrix | Deprecated | 1.592,08 μs | 120,36 μs | -1.471,72 μs | -1222,77% | :x: | Alias benchmark for the string aggregation summary matrix. |
| String aggregation variants | Active | 3.298,05 μs | 184,38 μs | -3.113,68 μs | -1688,77% | :x: | Composite benchmark for the plain, ordered, distinct, custom-separator, and large-group string aggregation flows. |
| String basic functions | Active | 168,68 μs | 286,20 μs | 117,52 μs | 41,06% | :white_check_mark: | Benchmark for LEN, LTRIM, RTRIM, and UNICODE. |
| STRING_ESCAPE | Active | 6,02 μs | 4,64 μs | -1,38 μs | -29,74% | :x: | Benchmark for STRING_ESCAPE. |
| SQL Server string metadata functions | Active | 313,76 μs | 229,58 μs | -84,19 μs | -36,67% | :x: | Benchmark for PARSENAME, QUOTENAME, and STR. |
| SQL Server string utility functions | Active | 252,63 μs | 213,15 μs | -39,47 μs | -18,52% | :x: | Benchmark for ASCII, CHARINDEX, BINARY_CHECKSUM, CHECKSUM, REPLICATE, REVERSE, SPACE, and STUFF. |
| TRANSLATE | Active | 4,56 μs | 6,90 μs | 2,34 μs | 33,91% | :white_check_mark: | Benchmark for TRANSLATE. |
| **Json** |  |  |  |  |  |  |  |
| JSON each from array | Active | 516,62 μs | 159,48 μs | -357,15 μs | -223,95% | :x: | Read rows from json_each over a JSON array. |
| JSON each from object | Active | 474,84 μs | 137,94 μs | -336,90 μs | -244,24% | :x: | Read rows from json_each over a JSON object. |
| JSON insert cast | Active | 165,80 μs | 72,37 μs | -93,43 μs | -129,1% | :x: | JSON insert/extract flow including type coercion and cast overhead. |
| JSON insert cast returns null | Active | 192,74 μs | 28,18 μs | -164,57 μs | -584,08% | :x: | Alias benchmark for the JSON insert/cast flow when the provider returns null. |
| JSON missing path read | Active | 146,09 μs | 60,63 μs | -85,46 μs | -140,95% | :x: | Path-oriented JSON extraction when the target path is absent. |
| JSON missing path returns null | Deprecated | 152,60 μs | 70,62 μs | -81,98 μs | -116,09% | :x: | Alias benchmark for a missing JSON path that returns null. |
| JSON_MODIFY replace | Active | 6,70 μs | 6,85 μs | 0,15 μs | 2,19% | :white_check_mark: | Replace a nested JSON value with JSON_MODIFY. |
| JSON path read | Active | 153,82 μs | 68,66 μs | -85,17 μs | -124,04% | :x: | Path-oriented JSON extraction with nested traversal. |
| JSON_QUERY root fragment | Active | 4,78 μs | 5,12 μs | 0,34 μs | 6,64% | :white_check_mark: | Read a raw root fragment with JSON_QUERY. |
| JSON scalar read | Active | 154,23 μs | 69,56 μs | -84,67 μs | -121,72% | :x: | JSON_VALUE / JSON_EXTRACT / operator-based scalar access. |
| JSON tree structure | Active | 613,46 μs | 152,98 μs | -460,48 μs | -301,01% | :x: | Read rows from json_tree over JSON. |
| JSON typed field matrix | Active | 6.685,58 μs | 1.630,10 μs | -5.055,48 μs | -310,13% | :x: | Large projection query over JSON profile columns and typed fields. |
| OPENJSON array | Active | 5,44 μs | 5,38 μs | -0,06 μs | -1,12% | :x: | Read rows from OPENJSON over a JSON array. |
| Parse JSON extract | Active | 10,05 μs | 14,76 μs | 4,71 μs | 31,91% | :white_check_mark: | Parser benchmark for JSON path extraction expressions. |
| **Setup** |  |  |  |  |  |  |  |
| Create schema | Active | 837,98 μs | 261,55 μs | -576,42 μs | -220,39% | :x: |  |
| Create table | Active | N/A | N/A | - | - | - | Create the benchmark users table. |
| Create table with FK | Active | 1.329,20 μs | 495,74 μs | -833,46 μs | -168,12% | :x: | Create the benchmark users and orders tables with a foreign-key relationship. |
| Create table with FK insert | Active | 1.307,08 μs | 519,61 μs | -787,47 μs | -151,55% | :x: | Create the foreign-key tables and insert a referenced row. |
| Drop table | Active | 905,46 μs | 270,08 μs | -635,38 μs | -235,26% | :x: | Drop the benchmark users table created by the DDL workflow. |
| Insert in table with FK | Deprecated | 1.460,60 μs | 498,10 μs | -962,50 μs | -193,23% | :x: | Alias benchmark for the foreign-key table insert flow. |
| **Temporal** |  |  |  |  |  |  |  |
| Date scalar | Active | 144,13 μs | 34,38 μs | -109,75 μs | -319,27% | :x: |  |
| Scalar temporal matrix | Active | 666,52 μs | 226,82 μs | -439,70 μs | -193,85% | :x: | Composite benchmark for date scalar, current timestamp, DATEADD, and current-time predicate/order flows. |
| Temporal arithmetic matrix | Active | 6.053,88 μs | 930,48 μs | -5.123,40 μs | -550,62% | :x: | Large projection query over temporal arithmetic and fallback logic. |
| Temporal comparison matrix | Active | 4.689,72 μs | 928,32 μs | -3.761,40 μs | -405,18% | :x: | Large projection query over temporal comparisons and fallback logic. |
| Temporal current timestamp | Active | 150,66 μs | 116,11 μs | -34,55 μs | -29,76% | :x: | CURRENT_TIMESTAMP / NOW / GETDATE / SYSTIMESTAMP benchmark. |
| Temporal DATEADD | Active | 239,80 μs | 111,05 μs | -128,75 μs | -115,94% | :x: | DATEADD / DATE_ADD / TIMESTAMPADD cross-dialect benchmark. |
| Temporal DATEDIFF_BIG | Active | 6,98 μs | 4,70 μs | -2,27 μs | -48,4% | :x: | DATEDIFF_BIG benchmark for large-span differences. |
| Temporal DATETRUNC | Active | 6,32 μs | 5,60 μs | -0,72 μs | -12,86% | :x: | DATETRUNC benchmark for SQL Server-compatible providers. |
| Temporal EOMONTH | Active | 6,16 μs | 4,24 μs | -1,92 μs | -45,28% | :x: | EOMONTH benchmark for month-end calculation. |
| Temporal field matrix | Active | 4.873,20 μs | 719,82 μs | -4.153,38 μs | -577% | :x: | Large projection query over temporal columns and typed fields. |
| Temporal FROMPARTS | Active | 4,69 μs | 5,52 μs | 0,83 μs | 15,04% | :white_check_mark: | DATEFROMPARTS, DATETIMEFROMPARTS, and related constructor benchmark. |
| Temporal NOW in ORDER BY | Active | 308,92 μs | 186,75 μs | -122,17 μs | -65,42% | :x: | Sort/order benchmark involving current time expressions. |
| Temporal NOW in WHERE | Active | 250,36 μs | 172,12 μs | -78,24 μs | -45,46% | :x: | Predicate evaluation with current time function. |
| Temporal time zone offset | Active | 3,85 μs | 5,14 μs | 1,29 μs | 25,1% | :white_check_mark: | DATEPART, DATENAME, TODATETIMEOFFSET, and SWITCHOFFSET benchmark. |
| **Transactions** |  |  |  |  |  |  |  |
| Nested savepoint flow | Active | 2.207,84 μs | 937,14 μs | -1.270,70 μs | -135,59% | :x: | Benchmark for nested savepoint orchestration in realistic transactional flows. |
| Parameter transaction commit | Active | 4.431,38 μs | 960,08 μs | -3.471,31 μs | -361,57% | :x: | Commit typed parameter inserts inside a transaction. |
| Parameter transaction rollback | Active | 2.630,50 μs | 835,80 μs | -1.794,70 μs | -214,73% | :x: | Roll back typed parameter inserts inside a transaction. |
| Release savepoint | Active | 124,92 μs | 102,40 μs | -22,52 μs | -21,99% | :x: | Benchmark for RELEASE SAVEPOINT handling. |
| Rollback to savepoint | Active | 2.343,65 μs | 989,90 μs | -1.353,75 μs | -136,76% | :x: | Benchmark for rollback-to-savepoint and snapshot restoration. |
| Savepoint create | Active | 64,90 μs | 93,76 μs | 28,86 μs | 30,78% | :white_check_mark: | Benchmark for SAVEPOINT creation cost and transaction state tracking. |
| Transactional update/delete commit | Active | 2.411,43 μs | 580,62 μs | -1.830,81 μs | -315,32% | :x: | Commit an update/delete workflow inside one transaction. |
| Transaction commit | Active | 2.217,36 μs | 944,85 μs | -1.272,51 μs | -134,68% | :x: |  |
| Transaction rollback | Active | 1.632,84 μs | 907,80 μs | -725,04 μs | -79,87% | :x: |  |

Source files:
- ./../../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Sqlite_DbSqlLikeMem_Benchmarks-report.html
- ./../../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Sqlite_Native_Benchmarks-report.html

## Firebird

| Feature | Status | DbSqlLikeMem | Testcontainers | Diff | Percent | Result | Description |
|---|:---:|---:|---:|---:|---:|:---:|:---:|
| **AdvancedQuery** |  |  |  |  |  |  |  |
| Apply temporal composite | Active | 5.170,70 μs | N/A | - | - | - | Composite benchmark that combines CROSS APPLY, OUTER APPLY, and temporal joins. |
| Apply window temporal composite | Active | 5.759,18 μs | N/A | - | - | - | Composite benchmark that combines CROSS APPLY, OUTER APPLY, and window-temporal joins. |
| Batch returning insert | Deprecated | 2.247,46 μs | N/A | - | - | - | Alias benchmark for the batch insert returning flow. |
| BETWEEN predicate | Active | 791,14 μs | N/A | - | - | - | BETWEEN predicate benchmark over the seeded users table. |
| Cross apply projection | Active | 1.891,80 μs | 10.152,42 μs | 8.260,62 μs | 81,37% | :white_check_mark: | Complex query benchmark using CROSS APPLY or LATERAL semantics. |
| CTE materialized hint | Active | 6,06 μs | N/A | - | - | - | CTE query that uses a MATERIALIZED hint when the provider supports it. |
| CTE simple | Active | 637,13 μs | 9.965,36 μs | 9.328,23 μs | 93,61% | :white_check_mark: | Backlog benchmark for common table expressions. |
| Distinct LIKE order by ordinal matrix | Active | 967,01 μs | N/A | - | - | - | DISTINCT projection with a text filter ordered by ordinal position. |
| Distinct ON projection | Active | 7,03 μs | N/A | - | - | - | DISTINCT ON projection over users and orders. |
| Distinct order by ordinal matrix | Active | 775,55 μs | N/A | - | - | - | DISTINCT projection ordered by ordinal position. |
| Distinct projection | Active | 438,40 μs | 11.955,41 μs | 11.517,01 μs | 96,33% | :white_check_mark: | Complex query benchmark for DISTINCT projection paths. |
| Equal predicate | Active | 764,98 μs | N/A | - | - | - | Equality predicate benchmark over the seeded users table. |
| FOR JSON PATH projection | Active | 5,30 μs | N/A | - | - | - | Projection benchmark for FOR JSON PATH over the users table. |
| Greater-than-or-equal predicate | Active | 719,66 μs | N/A | - | - | - | Greater-than-or-equal predicate benchmark over the seeded users table. |
| Greater-than predicate | Active | 688,42 μs | N/A | - | - | - | Greater-than predicate benchmark over the seeded users table. |
| Group by HAVING | Active | 1.424,55 μs | 8.249,11 μs | 6.824,56 μs | 82,73% | :white_check_mark: | Complex query benchmark for GROUP BY ... HAVING. |
| Group by name having matrix | Active | 769,33 μs | N/A | - | - | - | Group users by Name with HAVING filtering. |
| Group by name initial matrix | Active | 4.343,20 μs | N/A | - | - | - | Group users by their initial letter and aggregate the counts. |
| Group by ordinal matrix | Active | 1.345,82 μs | N/A | - | - | - | Group users by ordinal position. |
| IN-list predicate | Active | 800,05 μs | N/A | - | - | - | IN-list predicate benchmark over the seeded users table. |
| Join cast null matrix | Active | 3.130,13 μs | N/A | - | - | - | Joined users-and-orders projection with casts and null handling. |
| Join cast text comparison matrix | Active | 3.316,34 μs | N/A | - | - | - | Joined users-and-orders projection with text casts and comparisons. |
| Join distinct case matrix | Active | 2.397,06 μs | N/A | - | - | - | Joined users-and-orders projection with DISTINCT counts and CASE expressions. |
| Join distinct HAVING matrix | Active | 3.418,05 μs | N/A | - | - | - | Joined users-and-orders projection with DISTINCT counts and HAVING filtering. |
| Join HAVING cast matrix | Active | 3.967,88 μs | N/A | - | - | - | Joined users-and-orders projection with HAVING filters and casts. |
| Join length numeric matrix | Active | 4.032,83 μs | N/A | - | - | - | Joined users-and-orders projection with text-length and numeric comparisons. |
| Join null aggregate matrix | Active | 2.922,30 μs | N/A | - | - | - | Joined users-and-orders projection with null-handling aggregates. |
| Join temporal matrix | Active | 2.101,78 μs | N/A | - | - | - | Joined temporal comparison matrix. |
| Join text case length matrix | Active | 3.655,48 μs | N/A | - | - | - | Joined users-and-orders projection with text-case, length, and aggregate comparisons. |
| Join typed expression matrix | Active | 3.055,18 μs | N/A | - | - | - | Joined users-and-orders projection with typed expressions and aggregates. |
| Join window aggregate temporal matrix | Active | 3.476,73 μs | N/A | - | - | - | Joined window, aggregate, and temporal matrix. |
| Join window matrix | Active | 1.728,07 μs | N/A | - | - | - | Joined window-function matrix. |
| Join window temporal matrix | Active | 2.157,03 μs | N/A | - | - | - | Joined window-function matrix with temporal comparisons. |
| Less-than-or-equal predicate | Active | 737,78 μs | N/A | - | - | - | Less-than-or-equal predicate benchmark over the seeded users table. |
| Less-than predicate | Active | 656,88 μs | N/A | - | - | - | Less-than predicate benchmark over the seeded users table. |
| LIKE predicate | Active | 712,83 μs | N/A | - | - | - | LIKE predicate benchmark over the seeded users table. |
| Merge basic | Deprecated | 3.149,76 μs | 956.713,28 μs | 953.563,52 μs | 99,67% | :white_check_mark: | Provider-specific alias for the upsert path. |
| Merge insert then update | Active | 5,45 μs | N/A | - | - | - | Insert a row with merge and then update the same row with a second merge. |
| Multi-join aggregate | Active | 1.394,90 μs | 15.650,90 μs | 14.256,00 μs | 91,09% | :white_check_mark: | Complex query benchmark for repeated joins with aggregate cardinality. |
| Name pagination matrix | Active | 903,16 μs | N/A | - | - | - | Paginate a seeded users table ordered by Name. |
| Not equal predicate | Active | 671,68 μs | N/A | - | - | - | Not-equal predicate benchmark over the seeded users table. |
| NOT IN subquery NULL | Active | 1.852,78 μs | N/A | - | - | - | NOT IN subquery benchmark with a NULL branch. |
| NOT LIKE predicate | Active | 701,50 μs | N/A | - | - | - | NOT LIKE predicate benchmark over the seeded users table. |
| Order by Name descending matrix | Active | 595,38 μs | N/A | - | - | - | Order the seeded users table by Name in descending order. |
| Order by Name matrix | Active | 631,30 μs | N/A | - | - | - | Order the seeded users table by Name. |
| Order by ordinal matrix | Active | 543,98 μs | N/A | - | - | - | Order the seeded users table by ordinal position. |
| Outer apply projection | Active | 1.813,13 μs | 9.378,62 μs | 7.565,49 μs | 80,67% | :white_check_mark: | Complex query benchmark using OUTER APPLY or LEFT LATERAL semantics. |
| Paged name projection | Active | 720,65 μs | 8.288,22 μs | 7.567,57 μs | 91,31% | :white_check_mark: | Complex query benchmark for ordered pagination across dialects. |
| Parse auto-dialect TOP/LIMIT/FETCH | Active | 14,88 μs | 7,74 μs | -7,14 μs | -92,25% | :x: | Parser benchmark for automatic pagination dialect adaptation. |
| Parse complex join | Active | 18,24 μs | 12,70 μs | -5,54 μs | -43,62% | :x: | Parser-focused benchmark for larger join trees and predicates. |
| Parse insert returning | Active | 11,45 μs | 17,88 μs | 6,43 μs | 35,94% | :white_check_mark: | Parser benchmark for INSERT ... RETURNING flows. |
| Parse on conflict do update | Active | 16,04 μs | 28,28 μs | 12,24 μs | 43,28% | :white_check_mark: | Parser benchmark for PostgreSQL/SQLite style UPSERT syntax handling. |
| Parse simple select | Active | 14,93 μs | 7,92 μs | -7,01 μs | -88,51% | :x: | Parser-focused benchmark to isolate simple SELECT parsing cost. |
| Partition pruning select | Active | 868,90 μs | 11.075,85 μs | 10.206,95 μs | 92,16% | :white_check_mark: | Backlog benchmark for partition-pruned read paths. |
| Pivot count | Active | 679,26 μs | 13.484,89 μs | 12.805,63 μs | 94,96% | :white_check_mark: | Backlog benchmark for PIVOT/UNPIVOT style transformation. |
| Relational composite | Active | 21.523,68 μs | N/A | - | - | - | Composite benchmark that chains the core relational query flows. |
| Returning insert | Active | 2.577,97 μs | 721.331,36 μs | 718.753,39 μs | 99,64% | :white_check_mark: | MariaDB-specific INSERT RETURNING benchmark; other providers fall back to a plain insert path. |
| Returning update | Deprecated | 3.209,58 μs | 644.173,30 μs | 640.963,72 μs | 99,5% | :white_check_mark: | Provider-specific alias for a plain update/readback path when RETURNING or OUTPUT is unavailable. |
| Apply projection | Active | 2.601,20 μs | N/A | - | - | - | Combined CROSS APPLY and OUTER APPLY projection benchmark. |
| Select BETWEEN LIKE ORDER BY | Active | 1.078,75 μs | 36.110,20 μs | 35.031,45 μs | 97,01% | :white_check_mark: | Combined predicate and ordering benchmark using BETWEEN, LIKE, and ORDER BY. |
| Select correlated count | Active | 1.633,68 μs | 22.189,94 μs | 20.556,26 μs | 92,64% | :white_check_mark: | Complex query benchmark using a correlated COUNT subquery in a predicate. |
| Select EXISTS predicate | Active | 1.097,93 μs | 9.861,00 μs | 8.763,08 μs | 88,87% | :white_check_mark: | Complex query benchmark using EXISTS with a correlated subquery. |
| Select IN subquery | Active | 1.307,53 μs | 12.023,63 μs | 10.716,10 μs | 89,13% | :white_check_mark: | Complex query benchmark using an IN sub-select predicate. |
| Select LEFT JOIN anti-join | Active | 1.120,40 μs | 7.962,44 μs | 6.842,04 μs | 85,93% | :white_check_mark: | Complex query benchmark using LEFT JOIN ... IS NULL anti-join semantics. |
| Select NOT EXISTS predicate | Active | 1.241,30 μs | 16.984,53 μs | 15.743,23 μs | 92,69% | :white_check_mark: | Complex query benchmark using NOT EXISTS with a correlated subquery. |
| Select NOT IN subquery | Active | 1.192,67 μs | 12.177,86 μs | 10.985,19 μs | 90,21% | :white_check_mark: | Complex query benchmark using a NOT IN sub-select predicate. |
| Range and pivot | Active | 4.104,33 μs | N/A | - | - | - | Combined range filtering and pivot-style aggregation benchmark. |
| Select scalar CASE matrix | Active | 2.608,28 μs | 14.703,10 μs | 12.094,83 μs | 82,26% | :white_check_mark: | Complex query benchmark combining scalar subqueries and CASE expressions. |
| Select scalar subquery | Active | 561,24 μs | 10.639,07 μs | 10.077,83 μs | 94,72% | :white_check_mark: | Complex query benchmark using a scalar sub-select. |
| Scalar subquery CASE matrix | Active | 2.536,38 μs | N/A | - | - | - | Scalar subquery CASE matrix benchmark. |
| Window functions | Active | 2.044,24 μs | N/A | - | - | - | Combined row-number, lag, and lead benchmark. |
| STRING_SPLIT projection | Active | 3,74 μs | N/A | - | - | - | Projection benchmark for STRING_SPLIT over a user email column. |
| UNION ALL projection | Active | 1.041,14 μs | 33.224,68 μs | 32.183,54 μs | 96,87% | :white_check_mark: | Complex query benchmark for UNION ALL over compatible projections. |
| UNION projection | Active | 1.269,42 μs | 9.310,08 μs | 8.040,66 μs | 86,37% | :white_check_mark: | Complex query benchmark for UNION over compatible projections. |
| Upsert insert then update | Active | 3.241,38 μs | N/A | - | - | - | Insert a row with upsert and then update the same row with a second upsert. |
| Window FIRST_VALUE and LAST_VALUE | Active | 1.178,33 μs | 264,00 μs | -914,33 μs | -346,34% | :x: | Backlog benchmark for first/last value window functions. |
| Window LAG | Active | 557,30 μs | 12.395,28 μs | 11.837,98 μs | 95,5% | :white_check_mark: | Backlog benchmark for LAG/analytic window processing. |
| Window LEAD | Active | 829,28 μs | 10.514,78 μs | 9.685,50 μs | 92,11% | :white_check_mark: | Backlog benchmark for LEAD/analytic window processing. |
| Window NTH_VALUE | Active | 850,48 μs | 268,95 μs | -581,53 μs | -216,22% | :x: | Backlog benchmark for NTH_VALUE window function. |
| Window NTILE | Active | 720,43 μs | 375,28 μs | -345,15 μs | -91,97% | :x: | Backlog benchmark for NTILE distribution windows. |
| Window PERCENT_RANK and CUME_DIST | Active | 3.380,12 μs | 274,60 μs | -3.105,52 μs | -1130,92% | :x: | Backlog benchmark for percentile distribution windows. |
| Window RANK and DENSE_RANK | Active | 1.862,60 μs | 359,63 μs | -1.502,98 μs | -417,93% | :x: | Backlog benchmark for ranking window functions. |
| Window ROW_NUMBER | Active | 899,58 μs | 12.417,19 μs | 11.517,61 μs | 92,76% | :white_check_mark: | Backlog benchmark for ROW_NUMBER window function. |
| **Batch** |  |  |  |  |  |  |  |
| Batch insert 10 | Active | 3.467,88 μs | 552.833,92 μs | 549.366,05 μs | 99,37% | :white_check_mark: | Multi-statement / runner-oriented batch insert scenario. |
| Batch insert 100 | Active | 9.031,13 μs | 603.259,82 μs | 594.228,69 μs | 98,5% | :white_check_mark: | Multi-statement / runner-oriented batch insert 100 scenario. |
| Batch mixed read/write | Active | 2.200,20 μs | 727.582,80 μs | 725.382,60 μs | 99,7% | :white_check_mark: | Mixed DML and query batch flow closer to real application scripts. |
| Batch non-query | Active | 2.663,18 μs | 598.114,45 μs | 595.451,27 μs | 99,55% | :white_check_mark: | Benchmark for pure non-query batch execution. |
| Batch reader multi-result | Active | 2.107,68 μs | 717.130,78 μs | 715.023,10 μs | 99,71% | :white_check_mark: | ExecuteReader and multi-result batch flow. |
| Batch row count in batch | Deprecated | 1.763,26 μs | N/A | - | - | - | Alias benchmark for the batched row-count flow. |
| Batch scalar | Active | 2.446,60 μs | 686.285,75 μs | 683.839,15 μs | 99,64% | :white_check_mark: | Multi-statement scalar pipeline benchmark. |
| Batch transaction control | Active | 1.956,80 μs | 557.396,89 μs | 555.440,09 μs | 99,65% | :white_check_mark: | Batch flow with BEGIN/COMMIT/ROLLBACK or equivalent transaction control. |
| Insert batch 10 | Active | 3.724,20 μs | 1.292.339,67 μs | 1.288.615,47 μs | 99,71% | :white_check_mark: | New benchmark for smaller batch size to complement InsertBatch100. |
| Insert batch 100 | Active | 18.015,60 μs | 2.679.836,20 μs | 2.661.820,60 μs | 99,33% | :white_check_mark: |  |
| Insert batch 100 parallel | Active | 22.942,52 μs | 25.236.620,06 μs | 25.213.677,54 μs | 99,91% | :white_check_mark: | Priority benchmark to measure concurrent batch insert throughput. |
| Parse multi-statement batch | Active | 16,58 μs | 12,24 μs | -4,34 μs | -35,46% | :x: | Parser benchmark for multi-statement scripts and batch splitting. |
| Row count in batch | Active | 1.962,40 μs | 748.450,86 μs | 746.488,46 μs | 99,74% | :white_check_mark: | Rowcount tracking across batch statements. |
| **Core** |  |  |  |  |  |  |  |
| All rows count | Active | 602,95 μs | N/A | - | - | - | Count the rows returned by a select over the seeded users table. |
| All rows snapshot | Active | 880,00 μs | N/A | - | - | - | Capture the ordered Name snapshot returned by a select over the seeded users table. |
| Check constraints invalid insert | Active | 1.811,30 μs | N/A | - | - | - | Attempt an insert that violates a CHECK constraint. |
| Check constraints invalid update | Active | 2.456,35 μs | N/A | - | - | - | Attempt an update that violates a CHECK constraint. |
| Check constraints valid insert | Active | 2.107,64 μs | N/A | - | - | - | Insert a row that satisfies the configured CHECK constraints. |
| Connection open | Active | 85,66 μs | 224.448,13 μs | 224.362,47 μs | 99,96% | :white_check_mark: |  |
| Delete by PK | Active | 2.170,70 μs | 958.377,74 μs | 956.207,04 μs | 99,77% | :white_check_mark: |  |
| Insert custom start id | Active | 2.975,13 μs | 655.314,23 μs | 652.339,10 μs | 99,55% | :white_check_mark: | Insert rows starting from a custom id. |
| Insert default columns | Active | 2.757,74 μs | N/A | - | - | - | Insert a row while omitting the default-backed columns. |
| Insert NOT NULL without default | Active | 875,59 μs | N/A | - | - | - | Attempt an insert that omits a required NOT NULL column. |
| Insert nullable columns | Active | 2.223,74 μs | N/A | - | - | - | Insert a row while omitting nullable columns. |
| Insert single row | Active | 2.100,54 μs | 734.146,46 μs | 732.045,92 μs | 99,71% | :white_check_mark: |  |
| Parameter date and currency matrix | Active | 2.534,90 μs | 664.881,68 μs | 662.346,78 μs | 99,62% | :white_check_mark: | Benchmark for typed parameter projection across date and currency values. |
| Parameter insert null round trip | Active | 3.126,31 μs | N/A | - | - | - | Benchmark for inserting nullable typed parameters and reading them back. |
| Parameter insert round trip | Active | 3.645,27 μs | N/A | - | - | - | Benchmark for inserting rows with typed parameters and reading them back. |
| Parameter insert single | Active | 2.972,48 μs | 770.272,48 μs | 767.300,01 μs | 99,61% | :white_check_mark: | Benchmark for binding parameters in a single-row INSERT. |
| Parameter projection | Active | 0,33 μs | 0,34 μs | 0,02 μs | 4,41% | :white_check_mark: | Benchmark for binding a broad set of parameter types in a scalar projection. |
| Parameter round trip matrix | Active | 3.268,25 μs | 889.429,98 μs | 886.161,73 μs | 99,63% | :white_check_mark: | Benchmark for a typed insert/select round trip over user columns. |
| Parameter select by id | Active | 518,84 μs | 12.115,16 μs | 11.596,32 μs | 95,72% | :white_check_mark: | Benchmark for a parameterized lookup by id over a seeded users table. |
| Parameter select by name | Active | 795,34 μs | 35.299,88 μs | 34.504,54 μs | 97,75% | :white_check_mark: | Benchmark for a parameterized lookup by name over a seeded users table. |
| Parameter type matrix | Active | 0,26 μs | 0,52 μs | 0,26 μs | 50% | :white_check_mark: | Benchmark for typed parameter projection across text, numeric, temporal, GUID, and binary values. |
| Parameter update/delete round trip | Active | 2.932,45 μs | N/A | - | - | - | Parameterized update and delete round trip over the users table. |
| Row count after insert | Active | 1.649,94 μs | 689.743,55 μs | 688.093,61 μs | 99,76% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-insert tracking. |
| Row count after select | Active | 230,83 μs | 13.678,38 μs | 13.447,55 μs | 98,31% | :white_check_mark: | FOUND_ROWS()/rowcount-style post-select tracking. |
| Row count after update | Active | 2.410,84 μs | 645.383,64 μs | 642.972,80 μs | 99,63% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-update tracking. |
| Select by PK | Active | 481,08 μs | 9.430,41 μs | 8.949,33 μs | 94,9% | :white_check_mark: |  |
| Select join | Active | 890,23 μs | 19.881,28 μs | 18.991,05 μs | 95,52% | :white_check_mark: |  |
| Join count | Active | 799,32 μs | N/A | - | - | - | Count the joined rows returned by the users and orders join. |
| Sequence CASE/WHERE matrix | Active | 1.926,66 μs | N/A | - | - | - | Evaluate sequence values inside CASE and WHERE predicates. |
| Sequence current value | Active | 1.594,42 μs | N/A | - | - | - | Read the current value from a database sequence after consumption. |
| Sequence expression filter | Active | 3.173,60 μs | N/A | - | - | - | Use a sequence expression inside a filtered query. |
| Sequence insert expression | Active | 3.065,23 μs | N/A | - | - | - | Insert rows using a sequence expression inside VALUES. |
| Sequence insert round-trip | Active | 3.625,52 μs | N/A | - | - | - | Insert rows using sequence-generated keys and read them back. |
| Sequence join aggregate | Active | 7.146,86 μs | N/A | - | - | - | Join sequence-driven rows and aggregate the results. |
| Sequence next value | Active | 854,06 μs | 97.357,63 μs | 96.503,57 μs | 99,12% | :white_check_mark: |  |
| Sequence select projection | Active | 734,70 μs | N/A | - | - | - | Project the next sequence value in a SELECT query. |
| Sequence temporal matrix | Active | 2.063,30 μs | N/A | - | - | - | Combine sequence values with temporal expressions. |
| Stored procedure call | Active | 399,72 μs | 4,15 μs | -395,57 μs | -9531,81% | :x: | Benchmark for calling a registered stored procedure in the mock runtime. |
| Typed field and function blend | Active | 12.093,33 μs | 823.788,66 μs | 811.695,33 μs | 98,53% | :white_check_mark: | Typed inserts followed by common scalar functions over numeric, text, and temporal columns. |
| Typed field calculation matrix | Active | 5.501,23 μs | 1.025.985,95 μs | 1.020.484,73 μs | 99,46% | :white_check_mark: | Large projection query over typed columns with casts, arithmetic, and predicates. |
| Typed field cast calculation matrix | Active | 5.879,26 μs | 759.617,98 μs | 753.738,72 μs | 99,23% | :white_check_mark: | Typed inserts followed by casts, arithmetic, and boolean-style calculations. |
| Typed field compound predicate matrix | Active | 3.621,66 μs | 684.479,10 μs | 680.857,44 μs | 99,47% | :white_check_mark: | Typed inserts followed by a compound predicate count over text and null checks. |
| Typed field function matrix | Active | 5.481,73 μs | 617.122,92 μs | 611.641,20 μs | 99,11% | :white_check_mark: | Large projection query over typed columns with common SQL functions. |
| Typed field null comparison matrix | Active | 5.459,37 μs | 610.442,66 μs | 604.983,29 μs | 99,11% | :white_check_mark: | Typed inserts followed by null-handling and comparison predicates. |
| Typed field predicate matrix | Active | 4.807,30 μs | 667.957,25 μs | 663.149,95 μs | 99,28% | :white_check_mark: | Typed inserts followed by LIKE, BETWEEN, and null predicates. |
| Typed field storage matrix | Active | 0,32 μs | 0,58 μs | 0,26 μs | 44,83% | :white_check_mark: | Insert and read back a wide typed column matrix with boundary values. |
| Typed field text case matrix | Active | 6.831,06 μs | 769.051,90 μs | 762.220,84 μs | 99,11% | :white_check_mark: | Typed inserts followed by case conversion, trimming, and text predicates. |
| Typed field text length matrix | Active | 5.529,80 μs | 855.271,24 μs | 849.741,44 μs | 99,35% | :white_check_mark: | Typed inserts followed by text length, trim, and comparison projections. |
| Update by PK | Active | 2.492,50 μs | 943.683,36 μs | 941.190,86 μs | 99,74% | :white_check_mark: |  |
| Update/delete round trip | Active | 2.317,95 μs | 768.575,77 μs | 766.257,82 μs | 99,7% | :white_check_mark: | Update one row and delete another row in a single benchmark flow. |
| Upsert | Active | 2.841,35 μs | 756.495,52 μs | 753.654,17 μs | 99,62% | :white_check_mark: |  |
| **Dialect** |  |  |  |  |  |  |  |
| APPROX_COUNT_DISTINCT | Active | 408,95 μs | N/A | - | - | - | Benchmark for APPROX_COUNT_DISTINCT. |
| Compression | Active | 219,90 μs | N/A | - | - | - | Benchmark for COMPRESS and DECOMPRESS. |
| DB2 alias math | Active | 5,92 μs | N/A | - | - | - | Benchmark for ABSVAL, MOD, TRUNC, and TRUNCATE. |
| Execute block SQLSTATE 23000 | Active | 1.628,82 μs | 575.123,73 μs | 573.494,91 μs | 99,72% | :white_check_mark: | Firebird EXECUTE BLOCK benchmark that traps SQLSTATE 23000. |
| Firebird alias math | Active | 1.199,64 μs | N/A | - | - | - | Benchmark for ABSVAL, BIN, COSH, SINH, TANH, and TRUNC. |
| FORMAT | Active | 4,26 μs | N/A | - | - | - | Benchmark for FORMAT. |
| FORMATMESSAGE | Active | 6,66 μs | N/A | - | - | - | Benchmark for FORMATMESSAGE. |
| Greatest/least/mod | Active | 654,12 μs | N/A | - | - | - | Benchmark for GREATEST, LEAST, and MOD. |
| ISJSON | Active | 5,35 μs | N/A | - | - | - | Benchmark for ISJSON. |
| Math COT | Active | 383,84 μs | N/A | - | - | - | Benchmark for COT and related inverse-trigonometric math. |
| Math functions | Active | 2.167,20 μs | N/A | - | - | - | Benchmark for ABS, CEIL/CEILING, DEGREES, FLOOR, LN/LOG10, POWER, RADIANS, ROUND, SIGN, SQRT, and SQUARE. |
| Math LOG2 | Active | 5,44 μs | N/A | - | - | - | Benchmark for LOG2. |
| Math LOG base | Active | 369,84 μs | N/A | - | - | - | Benchmark for an explicit-base LOG function. |
| Math PI | Active | 322,09 μs | N/A | - | - | - | Benchmark for PI. |
| Math RAND | Active | 433,56 μs | N/A | - | - | - | Benchmark for RAND. |
| Math remainder | Active | 5,65 μs | N/A | - | - | - | Benchmark for REMAINDER or MOD-style math operations. |
| Math transcendental functions | Active | 1.184,89 μs | N/A | - | - | - | Benchmark for ACOS, ASIN, ATAN, ATAN2, COS, EXP, SIN, and TAN. |
| Math TRUNC | Active | 4,83 μs | N/A | - | - | - | Benchmark for TRUNC and optional scale variants. |
| MySQL utility math | Active | 5,58 μs | N/A | - | - | - | Benchmark for BIN, GREATEST, LEAST, LOG2, MOD, POW, and TRUNCATE. |
| Parse family | Active | 246,14 μs | N/A | - | - | - | Benchmark for PARSE, TRY_CONVERT, and TRY_PARSE. |
| Parse string aggregate within group | Active | 11,72 μs | 12,35 μs | 0,63 μs | 5,1% | :white_check_mark: | Parser benchmark for ordered-set aggregate syntax. |
| Percentile aggregate functions | Active | 9,54 μs | N/A | - | - | - | Benchmark for PERCENTILE_CONT and PERCENTILE_DISC. |
| SCOPE_IDENTITY | Active | 360,00 μs | N/A | - | - | - | Benchmark for SCOPE_IDENTITY. |
| SOUNDEX | Active | 265,51 μs | N/A | - | - | - | Benchmark for SOUNDEX and DIFFERENCE. |
| SQL Server aggregate functions | Active | 268,30 μs | N/A | - | - | - | Benchmark for SQL Server aggregate scalar functions. |
| SQL Server context functions | Active | 440,28 μs | N/A | - | - | - | Benchmark for SQL Server context scalar functions. |
| SQL Server metadata functions | Active | 273,97 μs | N/A | - | - | - | Benchmark for SQL Server metadata scalar functions. |
| SQL Server session functions | Active | 293,40 μs | N/A | - | - | - | Benchmark for SQL Server session scalar functions. |
| SQL Server special functions | Active | 752,35 μs | N/A | - | - | - | Benchmark for SQL Server special scalar functions. |
| SQL Server system functions | Active | 731,79 μs | N/A | - | - | - | Benchmark for SQL Server system scalar functions. |
| SQL Server transaction state functions | Active | 410,53 μs | N/A | - | - | - | Benchmark for SQL Server transaction-state scalar functions. |
| String aggregate | Active | 565,74 μs | 21.227,34 μs | 20.661,60 μs | 97,33% | :white_check_mark: |  |
| String aggregate custom separator | Active | 410,42 μs | 14.786,10 μs | 14.375,68 μs | 97,22% | :white_check_mark: | Aggregate concatenation with custom separator benchmark. |
| String aggregate distinct | Active | 611,70 μs | 10.233,83 μs | 9.622,13 μs | 94,02% | :white_check_mark: | DISTINCT aggregate concatenation benchmark. |
| String aggregate group case matrix | Active | 2.995,07 μs | N/A | - | - | - | Grouped string aggregation matrix with CASE and COALESCE. |
| String aggregate large group | Active | 451,23 μs | 11.391,80 μs | 10.940,57 μs | 96,04% | :white_check_mark: | Large-group concatenation benchmark to stress aggregation engine. |
| String aggregate ordered | Active | 802,38 μs | 12.862,28 μs | 12.059,90 μs | 93,76% | :white_check_mark: | Ordered STRING_AGG / GROUP_CONCAT / LISTAGG benchmark. |
| String aggregate summary matrix | Active | 1.397,48 μs | N/A | - | - | - | Summary matrix combining ordered concatenation and row-count checks. |
| String aggregation group case matrix | Active | 3.563,58 μs | N/A | - | - | - | Alias benchmark for the grouped string aggregation matrix. |
| String aggregation summary matrix | Deprecated | 1.300,97 μs | N/A | - | - | - | Alias benchmark for the string aggregation summary matrix. |
| String aggregation variants | Active | 2.643,73 μs | N/A | - | - | - | Composite benchmark for the plain, ordered, distinct, custom-separator, and large-group string aggregation flows. |
| String basic functions | Active | 166,23 μs | N/A | - | - | - | Benchmark for LEN, LTRIM, RTRIM, and UNICODE. |
| STRING_ESCAPE | Active | 4,70 μs | N/A | - | - | - | Benchmark for STRING_ESCAPE. |
| SQL Server string metadata functions | Active | 248,30 μs | N/A | - | - | - | Benchmark for PARSENAME, QUOTENAME, and STR. |
| SQL Server string utility functions | Active | 260,68 μs | N/A | - | - | - | Benchmark for ASCII, CHARINDEX, BINARY_CHECKSUM, CHECKSUM, REPLICATE, REVERSE, SPACE, and STUFF. |
| TRANSLATE | Active | 3,01 μs | N/A | - | - | - | Benchmark for TRANSLATE. |
| **Json** |  |  |  |  |  |  |  |
| JSON each from array | Active | 4,65 μs | N/A | - | - | - | Read rows from json_each over a JSON array. |
| JSON each from object | Active | 6,20 μs | N/A | - | - | - | Read rows from json_each over a JSON object. |
| JSON insert cast | Active | 0,32 μs | 0,70 μs | 0,38 μs | 54,29% | :white_check_mark: | JSON insert/extract flow including type coercion and cast overhead. |
| JSON insert cast returns null | Active | 236,00 μs | N/A | - | - | - | Alias benchmark for the JSON insert/cast flow when the provider returns null. |
| JSON missing path read | Active | 15,08 μs | N/A | - | - | - | Path-oriented JSON extraction when the target path is absent. |
| JSON missing path returns null | Deprecated | 6,02 μs | N/A | - | - | - | Alias benchmark for a missing JSON path that returns null. |
| JSON_MODIFY replace | Active | 5,02 μs | N/A | - | - | - | Replace a nested JSON value with JSON_MODIFY. |
| JSON path read | Active | 0,36 μs | 1,25 μs | 0,89 μs | 71,2% | :white_check_mark: | Path-oriented JSON extraction with nested traversal. |
| JSON_QUERY root fragment | Active | 5,08 μs | N/A | - | - | - | Read a raw root fragment with JSON_QUERY. |
| JSON scalar read | Active | 0,20 μs | 0,77 μs | 0,57 μs | 74,03% | :white_check_mark: | JSON_VALUE / JSON_EXTRACT / operator-based scalar access. |
| JSON tree structure | Active | 5,95 μs | N/A | - | - | - | Read rows from json_tree over JSON. |
| JSON typed field matrix | Active | 4,28 μs | 5,25 μs | 0,97 μs | 18,48% | :white_check_mark: | Large projection query over JSON profile columns and typed fields. |
| OPENJSON array | Active | 5,17 μs | N/A | - | - | - | Read rows from OPENJSON over a JSON array. |
| Parse JSON extract | Active | 9,64 μs | 11,20 μs | 1,56 μs | 13,93% | :white_check_mark: | Parser benchmark for JSON path extraction expressions. |
| **Setup** |  |  |  |  |  |  |  |
| Create schema | Active | 1.126,20 μs | 717.753,54 μs | 716.627,34 μs | 99,84% | :white_check_mark: |  |
| Create table | Active | N/A | N/A | - | - | - | Create the benchmark users table. |
| Create table with FK | Active | 1.925,51 μs | 1.270.638,90 μs | 1.268.713,39 μs | 99,85% | :white_check_mark: | Create the benchmark users and orders tables with a foreign-key relationship. |
| Create table with FK insert | Active | 1.940,75 μs | 1.317.462,07 μs | 1.315.521,32 μs | 99,85% | :white_check_mark: | Create the foreign-key tables and insert a referenced row. |
| Drop table | Active | 1.483,98 μs | 571.147,54 μs | 569.663,57 μs | 99,74% | :white_check_mark: | Drop the benchmark users table created by the DDL workflow. |
| Insert in table with FK | Deprecated | 1.988,63 μs | N/A | - | - | - | Alias benchmark for the foreign-key table insert flow. |
| **Temporal** |  |  |  |  |  |  |  |
| Date scalar | Active | 288,66 μs | 9.092,39 μs | 8.803,73 μs | 96,83% | :white_check_mark: |  |
| Scalar temporal matrix | Active | 1.060,90 μs | N/A | - | - | - | Composite benchmark for date scalar, current timestamp, DATEADD, and current-time predicate/order flows. |
| Temporal arithmetic matrix | Active | 6.097,87 μs | 693.443,63 μs | 687.345,76 μs | 99,12% | :white_check_mark: | Large projection query over temporal arithmetic and fallback logic. |
| Temporal comparison matrix | Active | 5.572,20 μs | 945.927,93 μs | 940.355,73 μs | 99,41% | :white_check_mark: | Large projection query over temporal comparisons and fallback logic. |
| Temporal current timestamp | Active | 521,23 μs | 9.003,63 μs | 8.482,40 μs | 94,21% | :white_check_mark: | CURRENT_TIMESTAMP / NOW / GETDATE / SYSTIMESTAMP benchmark. |
| Temporal DATEADD | Active | 454,54 μs | 9.235,09 μs | 8.780,55 μs | 95,08% | :white_check_mark: | DATEADD / DATE_ADD / TIMESTAMPADD cross-dialect benchmark. |
| Temporal DATEDIFF_BIG | Active | 5,76 μs | N/A | - | - | - | DATEDIFF_BIG benchmark for large-span differences. |
| Temporal DATETRUNC | Active | 5,30 μs | N/A | - | - | - | DATETRUNC benchmark for SQL Server-compatible providers. |
| Temporal EOMONTH | Active | 5,05 μs | N/A | - | - | - | EOMONTH benchmark for month-end calculation. |
| Temporal field matrix | Active | 5.384,73 μs | 607.194,62 μs | 601.809,90 μs | 99,11% | :white_check_mark: | Large projection query over temporal columns and typed fields. |
| Temporal FROMPARTS | Active | 5,92 μs | N/A | - | - | - | DATEFROMPARTS, DATETIMEFROMPARTS, and related constructor benchmark. |
| Temporal NOW in ORDER BY | Active | 442,28 μs | 8.015,63 μs | 7.573,35 μs | 94,48% | :white_check_mark: | Sort/order benchmark involving current time expressions. |
| Temporal NOW in WHERE | Active | 263,12 μs | 11.277,14 μs | 11.014,02 μs | 97,67% | :white_check_mark: | Predicate evaluation with current time function. |
| Temporal time zone offset | Active | 5,72 μs | N/A | - | - | - | DATEPART, DATENAME, TODATETIMEOFFSET, and SWITCHOFFSET benchmark. |
| **Transactions** |  |  |  |  |  |  |  |
| Nested savepoint flow | Active | 2.426,07 μs | 658.927,96 μs | 656.501,89 μs | 99,63% | :white_check_mark: | Benchmark for nested savepoint orchestration in realistic transactional flows. |
| Parameter transaction commit | Active | 4.559,82 μs | 769.875,85 μs | 765.316,03 μs | 99,41% | :white_check_mark: | Commit typed parameter inserts inside a transaction. |
| Parameter transaction rollback | Active | 2.558,13 μs | 910.208,15 μs | 907.650,02 μs | 99,72% | :white_check_mark: | Roll back typed parameter inserts inside a transaction. |
| Release savepoint | Active | 132,84 μs | 9.056,28 μs | 8.923,44 μs | 98,53% | :white_check_mark: | Benchmark for RELEASE SAVEPOINT handling. |
| Rollback to savepoint | Active | 2.655,28 μs | 928.524,56 μs | 925.869,28 μs | 99,71% | :white_check_mark: | Benchmark for rollback-to-savepoint and snapshot restoration. |
| Savepoint create | Active | 92,25 μs | 7.465,80 μs | 7.373,55 μs | 98,76% | :white_check_mark: | Benchmark for SAVEPOINT creation cost and transaction state tracking. |
| Transactional update/delete commit | Active | 2.519,13 μs | 887.834,42 μs | 885.315,29 μs | 99,72% | :white_check_mark: | Commit an update/delete workflow inside one transaction. |
| Transaction commit | Active | 2.245,22 μs | 840.740,07 μs | 838.494,85 μs | 99,73% | :white_check_mark: |  |
| Transaction rollback | Active | 2.175,20 μs | 685.335,38 μs | 683.160,18 μs | 99,68% | :white_check_mark: |  |

Source files:
- ./../../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Firebird_DbSqlLikeMem_Benchmarks-report.html
- ./../../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Firebird_Testcontainers_Benchmarks-report.html

## DB2

| Feature | Status | DbSqlLikeMem | Testcontainers | Diff | Percent | Result | Description |
|---|:---:|---:|---:|---:|---:|:---:|:---:|
| **AdvancedQuery** |  |  |  |  |  |  |  |
| Apply temporal composite | Active | 2.371,50 μs | N/A | - | - | - | Composite benchmark that combines CROSS APPLY, OUTER APPLY, and temporal joins. |
| Apply window temporal composite | Active | 2.921,63 μs | N/A | - | - | - | Composite benchmark that combines CROSS APPLY, OUTER APPLY, and window-temporal joins. |
| Batch returning insert | Deprecated | 918,67 μs | N/A | - | - | - | Alias benchmark for the batch insert returning flow. |
| BETWEEN predicate | Active | 343,80 μs | N/A | - | - | - | BETWEEN predicate benchmark over the seeded users table. |
| Cross apply projection | Active | 750,93 μs | 2.431,86 μs | 1.680,94 μs | 69,12% | :white_check_mark: | Complex query benchmark using CROSS APPLY or LATERAL semantics. |
| CTE materialized hint | Active | 2,70 μs | N/A | - | - | - | CTE query that uses a MATERIALIZED hint when the provider supports it. |
| CTE simple | Active | 556,68 μs | 1.251,22 μs | 694,55 μs | 55,51% | :white_check_mark: | Backlog benchmark for common table expressions. |
| Distinct LIKE order by ordinal matrix | Active | 496,56 μs | N/A | - | - | - | DISTINCT projection with a text filter ordered by ordinal position. |
| Distinct ON projection | Active | 2,70 μs | N/A | - | - | - | DISTINCT ON projection over users and orders. |
| Distinct order by ordinal matrix | Active | 349,68 μs | N/A | - | - | - | DISTINCT projection ordered by ordinal position. |
| Distinct projection | Active | 249,76 μs | 2.145,34 μs | 1.895,58 μs | 88,36% | :white_check_mark: | Complex query benchmark for DISTINCT projection paths. |
| Equal predicate | Active | 351,78 μs | N/A | - | - | - | Equality predicate benchmark over the seeded users table. |
| FOR JSON PATH projection | Active | 2,80 μs | N/A | - | - | - | Projection benchmark for FOR JSON PATH over the users table. |
| Greater-than-or-equal predicate | Active | 351,03 μs | N/A | - | - | - | Greater-than-or-equal predicate benchmark over the seeded users table. |
| Greater-than predicate | Active | 354,80 μs | N/A | - | - | - | Greater-than predicate benchmark over the seeded users table. |
| Group by HAVING | Active | 513,65 μs | 1.462,00 μs | 948,35 μs | 64,87% | :white_check_mark: | Complex query benchmark for GROUP BY ... HAVING. |
| Group by name having matrix | Active | 579,08 μs | N/A | - | - | - | Group users by Name with HAVING filtering. |
| Group by name initial matrix | Active | 1.751,42 μs | N/A | - | - | - | Group users by their initial letter and aggregate the counts. |
| Group by ordinal matrix | Active | 4,08 μs | N/A | - | - | - | Group users by ordinal position. |
| IN-list predicate | Active | 402,50 μs | N/A | - | - | - | IN-list predicate benchmark over the seeded users table. |
| Join cast null matrix | Active | 1.746,96 μs | N/A | - | - | - | Joined users-and-orders projection with casts and null handling. |
| Join cast text comparison matrix | Active | 1.590,05 μs | N/A | - | - | - | Joined users-and-orders projection with text casts and comparisons. |
| Join distinct case matrix | Active | 978,68 μs | N/A | - | - | - | Joined users-and-orders projection with DISTINCT counts and CASE expressions. |
| Join distinct HAVING matrix | Active | 1.350,28 μs | N/A | - | - | - | Joined users-and-orders projection with DISTINCT counts and HAVING filtering. |
| Join HAVING cast matrix | Active | 1.700,48 μs | N/A | - | - | - | Joined users-and-orders projection with HAVING filters and casts. |
| Join length numeric matrix | Active | 1.538,44 μs | N/A | - | - | - | Joined users-and-orders projection with text-length and numeric comparisons. |
| Join null aggregate matrix | Active | 1.700,68 μs | N/A | - | - | - | Joined users-and-orders projection with null-handling aggregates. |
| Join temporal matrix | Active | 1.491,00 μs | N/A | - | - | - | Joined temporal comparison matrix. |
| Join text case length matrix | Active | 1.434,45 μs | N/A | - | - | - | Joined users-and-orders projection with text-case, length, and aggregate comparisons. |
| Join typed expression matrix | Active | 1.584,48 μs | N/A | - | - | - | Joined users-and-orders projection with typed expressions and aggregates. |
| Join window aggregate temporal matrix | Active | 1.996,88 μs | N/A | - | - | - | Joined window, aggregate, and temporal matrix. |
| Join window matrix | Active | 803,98 μs | N/A | - | - | - | Joined window-function matrix. |
| Join window temporal matrix | Active | 1.272,90 μs | N/A | - | - | - | Joined window-function matrix with temporal comparisons. |
| Less-than-or-equal predicate | Active | 366,73 μs | N/A | - | - | - | Less-than-or-equal predicate benchmark over the seeded users table. |
| Less-than predicate | Active | 278,73 μs | N/A | - | - | - | Less-than predicate benchmark over the seeded users table. |
| LIKE predicate | Active | 442,44 μs | N/A | - | - | - | LIKE predicate benchmark over the seeded users table. |
| Merge basic | Deprecated | 1.148,95 μs | 810.404,03 μs | 809.255,08 μs | 99,86% | :white_check_mark: | Provider-specific alias for the upsert path. |
| Merge insert then update | Active | 3,06 μs | N/A | - | - | - | Insert a row with merge and then update the same row with a second merge. |
| Multi-join aggregate | Active | 670,70 μs | 7.201,98 μs | 6.531,28 μs | 90,69% | :white_check_mark: | Complex query benchmark for repeated joins with aggregate cardinality. |
| Name pagination matrix | Active | 495,00 μs | N/A | - | - | - | Paginate a seeded users table ordered by Name. |
| Not equal predicate | Active | 310,33 μs | N/A | - | - | - | Not-equal predicate benchmark over the seeded users table. |
| NOT IN subquery NULL | Active | 828,96 μs | N/A | - | - | - | NOT IN subquery benchmark with a NULL branch. |
| NOT LIKE predicate | Active | 319,05 μs | N/A | - | - | - | NOT LIKE predicate benchmark over the seeded users table. |
| Order by Name descending matrix | Active | 383,80 μs | N/A | - | - | - | Order the seeded users table by Name in descending order. |
| Order by Name matrix | Active | 297,60 μs | N/A | - | - | - | Order the seeded users table by Name. |
| Order by ordinal matrix | Active | 315,25 μs | N/A | - | - | - | Order the seeded users table by ordinal position. |
| Outer apply projection | Active | 843,93 μs | 2.121,93 μs | 1.278,00 μs | 60,23% | :white_check_mark: | Complex query benchmark using OUTER APPLY or LEFT LATERAL semantics. |
| Paged name projection | Active | 300,30 μs | 1.716,73 μs | 1.416,43 μs | 82,51% | :white_check_mark: | Complex query benchmark for ordered pagination across dialects. |
| Parse auto-dialect TOP/LIMIT/FETCH | Active | 4,58 μs | N/A | - | - | - | Parser benchmark for automatic pagination dialect adaptation. |
| Parse complex join | Active | 8,93 μs | N/A | - | - | - | Parser-focused benchmark for larger join trees and predicates. |
| Parse insert returning | Active | 7,68 μs | N/A | - | - | - | Parser benchmark for INSERT ... RETURNING flows. |
| Parse on conflict do update | Active | 8,13 μs | N/A | - | - | - | Parser benchmark for PostgreSQL/SQLite style UPSERT syntax handling. |
| Parse simple select | Active | 5,85 μs | N/A | - | - | - | Parser-focused benchmark to isolate simple SELECT parsing cost. |
| Partition pruning select | Active | 437,78 μs | N/A | - | - | - | Backlog benchmark for partition-pruned read paths. |
| Pivot count | Active | 333,15 μs | N/A | - | - | - | Backlog benchmark for PIVOT/UNPIVOT style transformation. |
| Relational composite | Active | 7.583,86 μs | N/A | - | - | - | Composite benchmark that chains the core relational query flows. |
| Returning insert | Active | 924,20 μs | 605.917,85 μs | 604.993,65 μs | 99,85% | :white_check_mark: | MariaDB-specific INSERT RETURNING benchmark; other providers fall back to a plain insert path. |
| Returning update | Deprecated | 1.155,78 μs | 546.889,80 μs | 545.734,02 μs | 99,79% | :white_check_mark: | Provider-specific alias for a plain update/readback path when RETURNING or OUTPUT is unavailable. |
| Apply projection | Active | 1.440,98 μs | N/A | - | - | - | Combined CROSS APPLY and OUTER APPLY projection benchmark. |
| Select BETWEEN LIKE ORDER BY | Active | 420,88 μs | 2.926,44 μs | 2.505,57 μs | 85,62% | :white_check_mark: | Combined predicate and ordering benchmark using BETWEEN, LIKE, and ORDER BY. |
| Select correlated count | Active | 1.175,96 μs | 1.832,45 μs | 656,49 μs | 35,83% | :white_check_mark: | Complex query benchmark using a correlated COUNT subquery in a predicate. |
| Select EXISTS predicate | Active | 673,98 μs | 1.273,00 μs | 599,02 μs | 47,06% | :white_check_mark: | Complex query benchmark using EXISTS with a correlated subquery. |
| Select IN subquery | Active | 567,88 μs | 2.571,17 μs | 2.003,30 μs | 77,91% | :white_check_mark: | Complex query benchmark using an IN sub-select predicate. |
| Select LEFT JOIN anti-join | Active | 739,06 μs | 1.242,27 μs | 503,21 μs | 40,51% | :white_check_mark: | Complex query benchmark using LEFT JOIN ... IS NULL anti-join semantics. |
| Select NOT EXISTS predicate | Active | 701,93 μs | 989,48 μs | 287,55 μs | 29,06% | :white_check_mark: | Complex query benchmark using NOT EXISTS with a correlated subquery. |
| Select NOT IN subquery | Active | 698,25 μs | 3.030,68 μs | 2.332,43 μs | 76,96% | :white_check_mark: | Complex query benchmark using a NOT IN sub-select predicate. |
| Range and pivot | Active | 2.082,85 μs | N/A | - | - | - | Combined range filtering and pivot-style aggregation benchmark. |
| Select scalar CASE matrix | Active | 1.504,28 μs | 1.134,83 μs | -369,45 μs | -32,56% | :x: | Complex query benchmark combining scalar subqueries and CASE expressions. |
| Select scalar subquery | Active | 402,16 μs | 1.783,52 μs | 1.381,36 μs | 77,45% | :white_check_mark: | Complex query benchmark using a scalar sub-select. |
| Scalar subquery CASE matrix | Active | 1.227,58 μs | N/A | - | - | - | Scalar subquery CASE matrix benchmark. |
| Window functions | Active | 949,68 μs | N/A | - | - | - | Combined row-number, lag, and lead benchmark. |
| STRING_SPLIT projection | Active | 2,42 μs | N/A | - | - | - | Projection benchmark for STRING_SPLIT over a user email column. |
| UNION ALL projection | Active | 475,96 μs | 1.957,84 μs | 1.481,88 μs | 75,69% | :white_check_mark: | Complex query benchmark for UNION ALL over compatible projections. |
| UNION projection | Active | 599,30 μs | 1.731,82 μs | 1.132,52 μs | 65,39% | :white_check_mark: | Complex query benchmark for UNION over compatible projections. |
| Upsert insert then update | Active | 1.377,38 μs | N/A | - | - | - | Insert a row with upsert and then update the same row with a second upsert. |
| Window FIRST_VALUE and LAST_VALUE | Active | 614,48 μs | 3.808,56 μs | 3.194,08 μs | 83,87% | :white_check_mark: | Backlog benchmark for first/last value window functions. |
| Window LAG | Active | 514,26 μs | 2.100,44 μs | 1.586,18 μs | 75,52% | :white_check_mark: | Backlog benchmark for LAG/analytic window processing. |
| Window LEAD | Active | 375,33 μs | 3.756,42 μs | 3.381,10 μs | 90,01% | :white_check_mark: | Backlog benchmark for LEAD/analytic window processing. |
| Window NTH_VALUE | Active | 393,33 μs | 4.510,78 μs | 4.117,46 μs | 91,28% | :white_check_mark: | Backlog benchmark for NTH_VALUE window function. |
| Window NTILE | Active | 397,78 μs | 6.138,98 μs | 5.741,20 μs | 93,52% | :white_check_mark: | Backlog benchmark for NTILE distribution windows. |
| Window PERCENT_RANK and CUME_DIST | Active | 752,25 μs | 3.377,13 μs | 2.624,88 μs | 77,73% | :white_check_mark: | Backlog benchmark for percentile distribution windows. |
| Window RANK and DENSE_RANK | Active | 835,50 μs | 3.956,63 μs | 3.121,13 μs | 78,88% | :white_check_mark: | Backlog benchmark for ranking window functions. |
| Window ROW_NUMBER | Active | 400,53 μs | 1.070,55 μs | 670,03 μs | 62,59% | :white_check_mark: | Backlog benchmark for ROW_NUMBER window function. |
| **Batch** |  |  |  |  |  |  |  |
| Batch insert 10 | Active | 1.210,78 μs | 571.418,18 μs | 570.207,40 μs | 99,79% | :white_check_mark: | Multi-statement / runner-oriented batch insert scenario. |
| Batch insert 100 | Active | 5.538,00 μs | 606.439,32 μs | 600.901,32 μs | 99,09% | :white_check_mark: | Multi-statement / runner-oriented batch insert 100 scenario. |
| Batch mixed read/write | Active | 1.165,12 μs | 560.542,05 μs | 559.376,93 μs | 99,79% | :white_check_mark: | Mixed DML and query batch flow closer to real application scripts. |
| Batch non-query | Active | 964,53 μs | 528.610,75 μs | 527.646,23 μs | 99,82% | :white_check_mark: | Benchmark for pure non-query batch execution. |
| Batch reader multi-result | Active | 1.239,14 μs | 655.274,44 μs | 654.035,30 μs | 99,81% | :white_check_mark: | ExecuteReader and multi-result batch flow. |
| Batch row count in batch | Deprecated | 894,68 μs | N/A | - | - | - | Alias benchmark for the batched row-count flow. |
| Batch scalar | Active | 1.278,66 μs | 600.425,70 μs | 599.147,04 μs | 99,79% | :white_check_mark: | Multi-statement scalar pipeline benchmark. |
| Batch transaction control | Active | 967,66 μs | 1.036.978,73 μs | 1.036.011,07 μs | 99,91% | :white_check_mark: | Batch flow with BEGIN/COMMIT/ROLLBACK or equivalent transaction control. |
| Insert batch 10 | Active | 1.712,05 μs | 958.141,99 μs | 956.429,94 μs | 99,82% | :white_check_mark: | New benchmark for smaller batch size to complement InsertBatch100. |
| Insert batch 100 | Active | 8.910,50 μs | 1.267.229,63 μs | 1.258.319,13 μs | 99,3% | :white_check_mark: |  |
| Insert batch 100 parallel | Active | 10.752,88 μs | 2.528.292,78 μs | 2.517.539,90 μs | 99,57% | :white_check_mark: | Priority benchmark to measure concurrent batch insert throughput. |
| Parse multi-statement batch | Active | 7,20 μs | N/A | - | - | - | Parser benchmark for multi-statement scripts and batch splitting. |
| Row count in batch | Active | 850,30 μs | 994.136,12 μs | 993.285,82 μs | 99,91% | :white_check_mark: | Rowcount tracking across batch statements. |
| **Core** |  |  |  |  |  |  |  |
| All rows count | Active | 372,66 μs | N/A | - | - | - | Count the rows returned by a select over the seeded users table. |
| All rows snapshot | Active | 412,05 μs | N/A | - | - | - | Capture the ordered Name snapshot returned by a select over the seeded users table. |
| Check constraints invalid insert | Active | 725,14 μs | N/A | - | - | - | Attempt an insert that violates a CHECK constraint. |
| Check constraints invalid update | Active | 1.383,49 μs | N/A | - | - | - | Attempt an update that violates a CHECK constraint. |
| Check constraints valid insert | Active | 1.163,74 μs | N/A | - | - | - | Insert a row that satisfies the configured CHECK constraints. |
| Connection open | Active | 42,33 μs | 10.140,12 μs | 10.097,80 μs | 99,58% | :white_check_mark: |  |
| Delete by PK | Active | 1.006,80 μs | 581.926,55 μs | 580.919,75 μs | 99,83% | :white_check_mark: |  |
| Insert custom start id | Active | 1.259,02 μs | 504.090,08 μs | 502.831,06 μs | 99,75% | :white_check_mark: | Insert rows starting from a custom id. |
| Insert default columns | Active | 1.235,30 μs | N/A | - | - | - | Insert a row while omitting the default-backed columns. |
| Insert NOT NULL without default | Active | 371,78 μs | N/A | - | - | - | Attempt an insert that omits a required NOT NULL column. |
| Insert nullable columns | Active | 860,17 μs | N/A | - | - | - | Insert a row while omitting nullable columns. |
| Insert single row | Active | 1.078,80 μs | 492.469,90 μs | 491.391,10 μs | 99,78% | :white_check_mark: |  |
| Parameter date and currency matrix | Active | 1.723,47 μs | N/A | - | - | - | Benchmark for typed parameter projection across date and currency values. |
| Parameter insert null round trip | Active | 2.549,36 μs | N/A | - | - | - | Benchmark for inserting nullable typed parameters and reading them back. |
| Parameter insert round trip | Active | 2.409,90 μs | N/A | - | - | - | Benchmark for inserting rows with typed parameters and reading them back. |
| Parameter insert single | Active | 1.112,99 μs | 676.739,93 μs | 675.626,94 μs | 99,84% | :white_check_mark: | Benchmark for binding parameters in a single-row INSERT. |
| Parameter projection | Active | 1.944,22 μs | 640.249,28 μs | 638.305,06 μs | 99,7% | :white_check_mark: | Benchmark for binding a broad set of parameter types in a scalar projection. |
| Parameter round trip matrix | Active | 1.535,85 μs | N/A | - | - | - | Benchmark for a typed insert/select round trip over user columns. |
| Parameter select by id | Active | 335,66 μs | N/A | - | - | - | Benchmark for a parameterized lookup by id over a seeded users table. |
| Parameter select by name | Active | 393,28 μs | N/A | - | - | - | Benchmark for a parameterized lookup by name over a seeded users table. |
| Parameter type matrix | Active | 1.808,42 μs | N/A | - | - | - | Benchmark for typed parameter projection across text, numeric, temporal, GUID, and binary values. |
| Parameter update/delete round trip | Active | 1.575,94 μs | N/A | - | - | - | Parameterized update and delete round trip over the users table. |
| Row count after insert | Active | 665,06 μs | 761.311,00 μs | 760.645,94 μs | 99,91% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-insert tracking. |
| Row count after select | Active | 282,56 μs | 7.465,13 μs | 7.182,57 μs | 96,21% | :white_check_mark: | FOUND_ROWS()/rowcount-style post-select tracking. |
| Row count after update | Active | 956,58 μs | 555.865,10 μs | 554.908,52 μs | 99,83% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-update tracking. |
| Select by PK | Active | 177,45 μs | 2.959,85 μs | 2.782,40 μs | 94% | :white_check_mark: |  |
| Select join | Active | 426,10 μs | 2.800,67 μs | 2.374,57 μs | 84,79% | :white_check_mark: |  |
| Join count | Active | 331,20 μs | N/A | - | - | - | Count the joined rows returned by the users and orders join. |
| Sequence CASE/WHERE matrix | Active | 959,45 μs | N/A | - | - | - | Evaluate sequence values inside CASE and WHERE predicates. |
| Sequence current value | Active | 191,60 μs | N/A | - | - | - | Read the current value from a database sequence after consumption. |
| Sequence expression filter | Active | 1.533,14 μs | N/A | - | - | - | Use a sequence expression inside a filtered query. |
| Sequence insert expression | Active | 1.400,78 μs | N/A | - | - | - | Insert rows using a sequence expression inside VALUES. |
| Sequence insert round-trip | Active | 2.137,88 μs | N/A | - | - | - | Insert rows using sequence-generated keys and read them back. |
| Sequence join aggregate | Active | 3.322,52 μs | N/A | - | - | - | Join sequence-driven rows and aggregate the results. |
| Sequence next value | Active | 148,80 μs | 34.202,28 μs | 34.053,48 μs | 99,56% | :white_check_mark: |  |
| Sequence select projection | Active | 360,44 μs | N/A | - | - | - | Project the next sequence value in a SELECT query. |
| Sequence temporal matrix | Active | 566,92 μs | N/A | - | - | - | Combine sequence values with temporal expressions. |
| Stored procedure call | Active | 305,32 μs | N/A | - | - | - | Benchmark for calling a registered stored procedure in the mock runtime. |
| Typed field and function blend | Active | 4.187,88 μs | N/A | - | - | - | Typed inserts followed by common scalar functions over numeric, text, and temporal columns. |
| Typed field calculation matrix | Active | 3.462,84 μs | N/A | - | - | - | Large projection query over typed columns with casts, arithmetic, and predicates. |
| Typed field cast calculation matrix | Active | 2.760,68 μs | N/A | - | - | - | Typed inserts followed by casts, arithmetic, and boolean-style calculations. |
| Typed field compound predicate matrix | Active | 1.726,02 μs | N/A | - | - | - | Typed inserts followed by a compound predicate count over text and null checks. |
| Typed field function matrix | Active | 2.831,90 μs | N/A | - | - | - | Large projection query over typed columns with common SQL functions. |
| Typed field null comparison matrix | Active | 2.655,88 μs | N/A | - | - | - | Typed inserts followed by null-handling and comparison predicates. |
| Typed field predicate matrix | Active | 2.275,36 μs | N/A | - | - | - | Typed inserts followed by LIKE, BETWEEN, and null predicates. |
| Typed field storage matrix | Active | 4.052,22 μs | N/A | - | - | - | Insert and read back a wide typed column matrix with boundary values. |
| Typed field text case matrix | Active | 3.386,25 μs | N/A | - | - | - | Typed inserts followed by case conversion, trimming, and text predicates. |
| Typed field text length matrix | Active | 3.830,25 μs | N/A | - | - | - | Typed inserts followed by text length, trim, and comparison projections. |
| Update by PK | Active | 1.039,15 μs | 569.385,77 μs | 568.346,62 μs | 99,82% | :white_check_mark: |  |
| Update/delete round trip | Active | 1.352,43 μs | N/A | - | - | - | Update one row and delete another row in a single benchmark flow. |
| Upsert | Active | 1.236,28 μs | 626.339,15 μs | 625.102,87 μs | 99,8% | :white_check_mark: |  |
| **Dialect** |  |  |  |  |  |  |  |
| APPROX_COUNT_DISTINCT | Active | 139,45 μs | N/A | - | - | - | Benchmark for APPROX_COUNT_DISTINCT. |
| Compression | Active | 117,28 μs | N/A | - | - | - | Benchmark for COMPRESS and DECOMPRESS. |
| DB2 alias math | Active | 404,38 μs | N/A | - | - | - | Benchmark for ABSVAL, MOD, TRUNC, and TRUNCATE. |
| Execute block SQLSTATE 23000 | Active | N/A | N/A | - | - | - | Firebird EXECUTE BLOCK benchmark that traps SQLSTATE 23000. |
| Firebird alias math | Active | 2,78 μs | N/A | - | - | - | Benchmark for ABSVAL, BIN, COSH, SINH, TANH, and TRUNC. |
| FORMAT | Active | 3,25 μs | N/A | - | - | - | Benchmark for FORMAT. |
| FORMATMESSAGE | Active | 3,32 μs | N/A | - | - | - | Benchmark for FORMATMESSAGE. |
| Greatest/least/mod | Active | 3,20 μs | N/A | - | - | - | Benchmark for GREATEST, LEAST, and MOD. |
| ISJSON | Active | 3,28 μs | N/A | - | - | - | Benchmark for ISJSON. |
| Math COT | Active | 197,96 μs | N/A | - | - | - | Benchmark for COT and related inverse-trigonometric math. |
| Math functions | Active | 887,88 μs | N/A | - | - | - | Benchmark for ABS, CEIL/CEILING, DEGREES, FLOOR, LN/LOG10, POWER, RADIANS, ROUND, SIGN, SQRT, and SQUARE. |
| Math LOG2 | Active | 2,00 μs | N/A | - | - | - | Benchmark for LOG2. |
| Math LOG base | Active | 2,36 μs | N/A | - | - | - | Benchmark for an explicit-base LOG function. |
| Math PI | Active | 2,86 μs | N/A | - | - | - | Benchmark for PI. |
| Math RAND | Active | 232,18 μs | N/A | - | - | - | Benchmark for RAND. |
| Math remainder | Active | 2,55 μs | N/A | - | - | - | Benchmark for REMAINDER or MOD-style math operations. |
| Math transcendental functions | Active | 549,17 μs | N/A | - | - | - | Benchmark for ACOS, ASIN, ATAN, ATAN2, COS, EXP, SIN, and TAN. |
| Math TRUNC | Active | 2,68 μs | N/A | - | - | - | Benchmark for TRUNC and optional scale variants. |
| MySQL utility math | Active | 2,25 μs | N/A | - | - | - | Benchmark for BIN, GREATEST, LEAST, LOG2, MOD, POW, and TRUNCATE. |
| Parse family | Active | 131,68 μs | N/A | - | - | - | Benchmark for PARSE, TRY_CONVERT, and TRY_PARSE. |
| Parse string aggregate within group | Active | 5,09 μs | N/A | - | - | - | Parser benchmark for ordered-set aggregate syntax. |
| Percentile aggregate functions | Active | 3,55 μs | N/A | - | - | - | Benchmark for PERCENTILE_CONT and PERCENTILE_DISC. |
| SCOPE_IDENTITY | Active | 144,63 μs | N/A | - | - | - | Benchmark for SCOPE_IDENTITY. |
| SOUNDEX | Active | 147,62 μs | N/A | - | - | - | Benchmark for SOUNDEX and DIFFERENCE. |
| SQL Server aggregate functions | Active | 115,32 μs | N/A | - | - | - | Benchmark for SQL Server aggregate scalar functions. |
| SQL Server context functions | Active | 181,95 μs | N/A | - | - | - | Benchmark for SQL Server context scalar functions. |
| SQL Server metadata functions | Active | 165,52 μs | N/A | - | - | - | Benchmark for SQL Server metadata scalar functions. |
| SQL Server session functions | Active | 166,90 μs | N/A | - | - | - | Benchmark for SQL Server session scalar functions. |
| SQL Server special functions | Active | 197,70 μs | N/A | - | - | - | Benchmark for SQL Server special scalar functions. |
| SQL Server system functions | Active | 187,32 μs | N/A | - | - | - | Benchmark for SQL Server system scalar functions. |
| SQL Server transaction state functions | Active | 169,93 μs | N/A | - | - | - | Benchmark for SQL Server transaction-state scalar functions. |
| String aggregate | Active | 465,88 μs | 2.857,80 μs | 2.391,93 μs | 83,7% | :white_check_mark: |  |
| String aggregate custom separator | Active | 563,54 μs | 4.171,57 μs | 3.608,03 μs | 86,49% | :white_check_mark: | Aggregate concatenation with custom separator benchmark. |
| String aggregate distinct | Active | 493,86 μs | 3.842,10 μs | 3.348,24 μs | 87,15% | :white_check_mark: | DISTINCT aggregate concatenation benchmark. |
| String aggregate group case matrix | Active | 2.153,99 μs | N/A | - | - | - | Grouped string aggregation matrix with CASE and COALESCE. |
| String aggregate large group | Active | 458,25 μs | 3.881,11 μs | 3.422,86 μs | 88,19% | :white_check_mark: | Large-group concatenation benchmark to stress aggregation engine. |
| String aggregate ordered | Active | 473,76 μs | 3.377,13 μs | 2.903,37 μs | 85,97% | :white_check_mark: | Ordered STRING_AGG / GROUP_CONCAT / LISTAGG benchmark. |
| String aggregate summary matrix | Active | 886,72 μs | N/A | - | - | - | Summary matrix combining ordered concatenation and row-count checks. |
| String aggregation group case matrix | Active | 2.654,18 μs | N/A | - | - | - | Alias benchmark for the grouped string aggregation matrix. |
| String aggregation summary matrix | Deprecated | 922,28 μs | N/A | - | - | - | Alias benchmark for the string aggregation summary matrix. |
| String aggregation variants | Active | 1.868,83 μs | N/A | - | - | - | Composite benchmark for the plain, ordered, distinct, custom-separator, and large-group string aggregation flows. |
| String basic functions | Active | 169,50 μs | N/A | - | - | - | Benchmark for LEN, LTRIM, RTRIM, and UNICODE. |
| STRING_ESCAPE | Active | 3,55 μs | N/A | - | - | - | Benchmark for STRING_ESCAPE. |
| SQL Server string metadata functions | Active | 158,64 μs | N/A | - | - | - | Benchmark for PARSENAME, QUOTENAME, and STR. |
| SQL Server string utility functions | Active | 185,00 μs | N/A | - | - | - | Benchmark for ASCII, CHARINDEX, BINARY_CHECKSUM, CHECKSUM, REPLICATE, REVERSE, SPACE, and STUFF. |
| TRANSLATE | Active | 3,62 μs | N/A | - | - | - | Benchmark for TRANSLATE. |
| **Json** |  |  |  |  |  |  |  |
| JSON each from array | Active | 2,22 μs | N/A | - | - | - | Read rows from json_each over a JSON array. |
| JSON each from object | Active | 2,67 μs | N/A | - | - | - | Read rows from json_each over a JSON object. |
| JSON insert cast | Active | 221,90 μs | 4.075,68 μs | 3.853,78 μs | 94,56% | :white_check_mark: | JSON insert/extract flow including type coercion and cast overhead. |
| JSON insert cast returns null | Active | 186,30 μs | N/A | - | - | - | Alias benchmark for the JSON insert/cast flow when the provider returns null. |
| JSON missing path read | Active | 221,83 μs | N/A | - | - | - | Path-oriented JSON extraction when the target path is absent. |
| JSON missing path returns null | Deprecated | 208,14 μs | N/A | - | - | - | Alias benchmark for a missing JSON path that returns null. |
| JSON_MODIFY replace | Active | 2,28 μs | N/A | - | - | - | Replace a nested JSON value with JSON_MODIFY. |
| JSON path read | Active | 237,28 μs | 3.685,22 μs | 3.447,94 μs | 93,56% | :white_check_mark: | Path-oriented JSON extraction with nested traversal. |
| JSON_QUERY root fragment | Active | 199,65 μs | N/A | - | - | - | Read a raw root fragment with JSON_QUERY. |
| JSON scalar read | Active | 240,30 μs | 3.548,44 μs | 3.308,14 μs | 93,23% | :white_check_mark: | JSON_VALUE / JSON_EXTRACT / operator-based scalar access. |
| JSON tree structure | Active | 2,68 μs | N/A | - | - | - | Read rows from json_tree over JSON. |
| JSON typed field matrix | Active | 2.946,19 μs | N/A | - | - | - | Large projection query over JSON profile columns and typed fields. |
| OPENJSON array | Active | 3,20 μs | N/A | - | - | - | Read rows from OPENJSON over a JSON array. |
| Parse JSON extract | Active | 6,40 μs | N/A | - | - | - | Parser benchmark for JSON path extraction expressions. |
| **Setup** |  |  |  |  |  |  |  |
| Create schema | Active | 578,28 μs | 420.126,78 μs | 419.548,50 μs | 99,86% | :white_check_mark: |  |
| Create table | Active | N/A | N/A | - | - | - | Create the benchmark users table. |
| Create table with FK | Active | 768,00 μs | 1.257.394,95 μs | 1.256.626,95 μs | 99,94% | :white_check_mark: | Create the benchmark users and orders tables with a foreign-key relationship. |
| Create table with FK insert | Active | 880,23 μs | 1.256.019,40 μs | 1.255.139,17 μs | 99,93% | :white_check_mark: | Create the foreign-key tables and insert a referenced row. |
| Drop table | Active | 475,76 μs | 571.122,63 μs | 570.646,87 μs | 99,92% | :white_check_mark: | Drop the benchmark users table created by the DDL workflow. |
| Insert in table with FK | Deprecated | 714,48 μs | N/A | - | - | - | Alias benchmark for the foreign-key table insert flow. |
| **Temporal** |  |  |  |  |  |  |  |
| Date scalar | Active | 149,82 μs | 2.510,05 μs | 2.360,23 μs | 94,03% | :white_check_mark: |  |
| Scalar temporal matrix | Active | 655,30 μs | N/A | - | - | - | Composite benchmark for date scalar, current timestamp, DATEADD, and current-time predicate/order flows. |
| Temporal arithmetic matrix | Active | 2.476,53 μs | N/A | - | - | - | Large projection query over temporal arithmetic and fallback logic. |
| Temporal comparison matrix | Active | 2.919,44 μs | N/A | - | - | - | Large projection query over temporal comparisons and fallback logic. |
| Temporal current timestamp | Active | 191,18 μs | 6.870,63 μs | 6.679,46 μs | 97,22% | :white_check_mark: | CURRENT_TIMESTAMP / NOW / GETDATE / SYSTIMESTAMP benchmark. |
| Temporal DATEADD | Active | 194,40 μs | 3.128,20 μs | 2.933,80 μs | 93,79% | :white_check_mark: | DATEADD / DATE_ADD / TIMESTAMPADD cross-dialect benchmark. |
| Temporal DATEDIFF_BIG | Active | 3,30 μs | N/A | - | - | - | DATEDIFF_BIG benchmark for large-span differences. |
| Temporal DATETRUNC | Active | 2,84 μs | N/A | - | - | - | DATETRUNC benchmark for SQL Server-compatible providers. |
| Temporal EOMONTH | Active | 2,28 μs | N/A | - | - | - | EOMONTH benchmark for month-end calculation. |
| Temporal field matrix | Active | 2.352,65 μs | N/A | - | - | - | Large projection query over temporal columns and typed fields. |
| Temporal FROMPARTS | Active | 3,18 μs | N/A | - | - | - | DATEFROMPARTS, DATETIMEFROMPARTS, and related constructor benchmark. |
| Temporal NOW in ORDER BY | Active | 160,55 μs | 3.650,86 μs | 3.490,31 μs | 95,6% | :white_check_mark: | Sort/order benchmark involving current time expressions. |
| Temporal NOW in WHERE | Active | 105,50 μs | 3.501,70 μs | 3.396,20 μs | 96,99% | :white_check_mark: | Predicate evaluation with current time function. |
| Temporal time zone offset | Active | 3,38 μs | N/A | - | - | - | DATEPART, DATENAME, TODATETIMEOFFSET, and SWITCHOFFSET benchmark. |
| **Transactions** |  |  |  |  |  |  |  |
| Nested savepoint flow | Active | 1.298,13 μs | 545.666,07 μs | 544.367,94 μs | 99,76% | :white_check_mark: | Benchmark for nested savepoint orchestration in realistic transactional flows. |
| Parameter transaction commit | Active | 4.528,74 μs | N/A | - | - | - | Commit typed parameter inserts inside a transaction. |
| Parameter transaction rollback | Active | 1.603,27 μs | N/A | - | - | - | Roll back typed parameter inserts inside a transaction. |
| Release savepoint | Active | 70,52 μs | 9.973,49 μs | 9.902,97 μs | 99,29% | :white_check_mark: | Benchmark for RELEASE SAVEPOINT handling. |
| Rollback to savepoint | Active | 1.161,21 μs | 535.638,16 μs | 534.476,95 μs | 99,78% | :white_check_mark: | Benchmark for rollback-to-savepoint and snapshot restoration. |
| Savepoint create | Active | 40,10 μs | 3.966,38 μs | 3.926,28 μs | 98,99% | :white_check_mark: | Benchmark for SAVEPOINT creation cost and transaction state tracking. |
| Transactional update/delete commit | Active | 2.375,28 μs | N/A | - | - | - | Commit an update/delete workflow inside one transaction. |
| Transaction commit | Active | 1.888,28 μs | 592.464,32 μs | 590.576,04 μs | 99,68% | :white_check_mark: |  |
| Transaction rollback | Active | 1.941,10 μs | 525.683,98 μs | 523.742,88 μs | 99,63% | :white_check_mark: |  |

Source files:
- ./../../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Db2_DbSqlLikeMem_Benchmarks-report.html
- ./../../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Db2_Testcontainers_Benchmarks-report.html

