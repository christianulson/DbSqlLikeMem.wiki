# Performance matrix

> Gerado automaticamente a partir dos relatórios `*-report-github.md` do BenchmarkDotNet e do catálogo `benchmark-feature-map.json`.
> Percentual: valor positivo = app mais rápida; valor negativo = banco mais rápido.
> Ambiente: profile=full; runId=full-20260915020023744; jobId=Full; os=Microsoft Windows 10.0.26200; framework=net8.0; runtime=.NET 8.0.31; timestampUtc=2026-09-15T02:00:23.7860424+00:00

## MySQL

| Feature | Status | DbSqlLikeMem | Testcontainers | Diff | Percent | Result | Description |
|---|:---:|---:|---:|---:|---:|:---:|:---:|
| **AdvancedQuery** |  |  |  |  |  |  |  |
| Apply temporal composite | Active | 1.134,50 μs | N/A | - | - | - | Composite benchmark that combines CROSS APPLY, OUTER APPLY, and temporal joins. |
| Apply window temporal composite | Active | 1.298,68 μs | N/A | - | - | - | Composite benchmark that combines CROSS APPLY, OUTER APPLY, and window-temporal joins. |
| Batch returning insert | Deprecated | N/A | N/A | - | - | - | Alias benchmark for the batch insert returning flow. |
| BETWEEN predicate | Active | 341,08 μs | N/A | - | - | - | BETWEEN predicate benchmark over the seeded users table. |
| Cross apply projection | Active | 525,42 μs | 1.860,90 μs | 1.335,48 μs | 71,77% | :white_check_mark: | Complex query benchmark using CROSS APPLY or LATERAL semantics. |
| CTE materialized hint | Active | 8,65 μs | N/A | - | - | - | CTE query that uses a MATERIALIZED hint when the provider supports it. |
| CTE simple | Active | 287,52 μs | 1.336,05 μs | 1.048,53 μs | 78,48% | :white_check_mark: | Backlog benchmark for common table expressions. |
| Distinct LIKE order by ordinal matrix | Active | 347,93 μs | N/A | - | - | - | DISTINCT projection with a text filter ordered by ordinal position. |
| Distinct ON projection | Active | 7,14 μs | N/A | - | - | - | DISTINCT ON projection over users and orders. |
| Distinct order by ordinal matrix | Active | 343,84 μs | N/A | - | - | - | DISTINCT projection ordered by ordinal position. |
| Distinct projection | Active | 256,35 μs | 1.849,42 μs | 1.593,07 μs | 86,14% | :white_check_mark: | Complex query benchmark for DISTINCT projection paths. |
| Equal predicate | Active | 345,46 μs | N/A | - | - | - | Equality predicate benchmark over the seeded users table. |
| FOR JSON PATH projection | Active | 6,33 μs | N/A | - | - | - | Projection benchmark for FOR JSON PATH over the users table. |
| Greater-than-or-equal predicate | Active | 329,83 μs | N/A | - | - | - | Greater-than-or-equal predicate benchmark over the seeded users table. |
| Greater-than predicate | Active | 294,26 μs | N/A | - | - | - | Greater-than predicate benchmark over the seeded users table. |
| Group by HAVING | Active | 429,94 μs | 1.768,28 μs | 1.338,34 μs | 75,69% | :white_check_mark: | Complex query benchmark for GROUP BY ... HAVING. |
| Group by name having matrix | Active | 367,25 μs | N/A | - | - | - | Group users by Name with HAVING filtering. |
| Group by name initial matrix | Active | 839,15 μs | N/A | - | - | - | Group users by their initial letter and aggregate the counts. |
| Group by ordinal matrix | Active | 396,40 μs | N/A | - | - | - | Group users by ordinal position. |
| IN-list predicate | Active | 304,75 μs | N/A | - | - | - | IN-list predicate benchmark over the seeded users table. |
| Join cast null matrix | Active | 877,80 μs | N/A | - | - | - | Joined users-and-orders projection with casts and null handling. |
| Join cast text comparison matrix | Active | 779,30 μs | N/A | - | - | - | Joined users-and-orders projection with text casts and comparisons. |
| Join distinct case matrix | Active | 569,76 μs | N/A | - | - | - | Joined users-and-orders projection with DISTINCT counts and CASE expressions. |
| Join distinct HAVING matrix | Active | 692,03 μs | N/A | - | - | - | Joined users-and-orders projection with DISTINCT counts and HAVING filtering. |
| Join HAVING cast matrix | Active | 862,03 μs | N/A | - | - | - | Joined users-and-orders projection with HAVING filters and casts. |
| Join length numeric matrix | Active | 784,28 μs | N/A | - | - | - | Joined users-and-orders projection with text-length and numeric comparisons. |
| Join null aggregate matrix | Active | 836,42 μs | N/A | - | - | - | Joined users-and-orders projection with null-handling aggregates. |
| Join temporal matrix | Active | 758,68 μs | N/A | - | - | - | Joined temporal comparison matrix. |
| Join text case length matrix | Active | 691,13 μs | N/A | - | - | - | Joined users-and-orders projection with text-case, length, and aggregate comparisons. |
| Join typed expression matrix | Active | 922,73 μs | N/A | - | - | - | Joined users-and-orders projection with typed expressions and aggregates. |
| Join window aggregate temporal matrix | Active | 926,48 μs | N/A | - | - | - | Joined window, aggregate, and temporal matrix. |
| Join window matrix | Active | 630,43 μs | N/A | - | - | - | Joined window-function matrix. |
| Join window temporal matrix | Active | 741,14 μs | N/A | - | - | - | Joined window-function matrix with temporal comparisons. |
| Less-than-or-equal predicate | Active | 368,28 μs | N/A | - | - | - | Less-than-or-equal predicate benchmark over the seeded users table. |
| Less-than predicate | Active | 316,58 μs | N/A | - | - | - | Less-than predicate benchmark over the seeded users table. |
| LIKE predicate | Active | 1.344,40 μs | N/A | - | - | - | LIKE predicate benchmark over the seeded users table. |
| Merge basic | Deprecated | N/A | 153.774,99 μs | - | - | - | Provider-specific alias for the upsert path. |
| Merge insert then update | Active | N/A | N/A | - | - | - | Insert a row with merge and then update the same row with a second merge. |
| Multi-join aggregate | Active | 634,30 μs | 1.413,81 μs | 779,51 μs | 55,14% | :white_check_mark: | Complex query benchmark for repeated joins with aggregate cardinality. |
| Name pagination matrix | Active | 474,48 μs | N/A | - | - | - | Paginate a seeded users table ordered by Name. |
| Not equal predicate | Active | 368,20 μs | N/A | - | - | - | Not-equal predicate benchmark over the seeded users table. |
| NOT IN subquery NULL | Active | 456,60 μs | N/A | - | - | - | NOT IN subquery benchmark with a NULL branch. |
| NOT LIKE predicate | Active | 1.305,45 μs | N/A | - | - | - | NOT LIKE predicate benchmark over the seeded users table. |
| Order by Name descending matrix | Active | 288,98 μs | N/A | - | - | - | Order the seeded users table by Name in descending order. |
| Order by Name matrix | Active | 296,14 μs | N/A | - | - | - | Order the seeded users table by Name. |
| Order by ordinal matrix | Active | 285,33 μs | N/A | - | - | - | Order the seeded users table by ordinal position. |
| Outer apply projection | Active | 447,33 μs | 1.630,59 μs | 1.183,26 μs | 72,57% | :white_check_mark: | Complex query benchmark using OUTER APPLY or LEFT LATERAL semantics. |
| Paged name projection | Active | 291,38 μs | 1.837,22 μs | 1.545,84 μs | 84,14% | :white_check_mark: | Complex query benchmark for ordered pagination across dialects. |
| Parse auto-dialect TOP/LIMIT/FETCH | Active | N/A | N/A | - | - | - | Parser benchmark for automatic pagination dialect adaptation. |
| Parse complex join | Active | N/A | N/A | - | - | - | Parser-focused benchmark for larger join trees and predicates. |
| Parse insert returning | Active | N/A | N/A | - | - | - | Parser benchmark for INSERT ... RETURNING flows. |
| Parse on conflict do update | Active | N/A | N/A | - | - | - | Parser benchmark for PostgreSQL/SQLite style UPSERT syntax handling. |
| Parse simple select | Active | N/A | N/A | - | - | - | Parser-focused benchmark to isolate simple SELECT parsing cost. |
| Partition pruning select | Active | 328,53 μs | 1.533,34 μs | 1.204,82 μs | 78,57% | :white_check_mark: | Backlog benchmark for partition-pruned read paths. |
| Pivot count | Active | 1.964,31 μs | 1.849,99 μs | -114,32 μs | -6,18% | :x: | Backlog benchmark for PIVOT/UNPIVOT style transformation. |
| Relational composite | Active | 5.413,28 μs | N/A | - | - | - | Composite benchmark that chains the core relational query flows. |
| Returning insert | Active | N/A | 140.151,43 μs | - | - | - | MariaDB-specific INSERT RETURNING benchmark; other providers fall back to a plain insert path. |
| Returning update | Deprecated | N/A | 162.507,94 μs | - | - | - | Provider-specific alias for a plain update/readback path when RETURNING or OUTPUT is unavailable. |
| Apply projection | Active | 705,80 μs | N/A | - | - | - | Combined CROSS APPLY and OUTER APPLY projection benchmark. |
| Select BETWEEN LIKE ORDER BY | Active | 1.375,50 μs | 1.696,18 μs | 320,68 μs | 18,91% | :white_check_mark: | Combined predicate and ordering benchmark using BETWEEN, LIKE, and ORDER BY. |
| Select correlated count | Active | 541,48 μs | 1.420,22 μs | 878,75 μs | 61,87% | :white_check_mark: | Complex query benchmark using a correlated COUNT subquery in a predicate. |
| Select EXISTS predicate | Active | 446,84 μs | 1.590,90 μs | 1.144,06 μs | 71,91% | :white_check_mark: | Complex query benchmark using EXISTS with a correlated subquery. |
| Select IN subquery | Active | 438,83 μs | 1.352,94 μs | 914,12 μs | 67,57% | :white_check_mark: | Complex query benchmark using an IN sub-select predicate. |
| Select LEFT JOIN anti-join | Active | 383,10 μs | 1.859,28 μs | 1.476,18 μs | 79,4% | :white_check_mark: | Complex query benchmark using LEFT JOIN ... IS NULL anti-join semantics. |
| Select NOT EXISTS predicate | Active | 390,90 μs | 1.267,20 μs | 876,30 μs | 69,15% | :white_check_mark: | Complex query benchmark using NOT EXISTS with a correlated subquery. |
| Select NOT IN subquery | Active | 416,15 μs | 1.227,16 μs | 811,01 μs | 66,09% | :white_check_mark: | Complex query benchmark using a NOT IN sub-select predicate. |
| Range and pivot | Active | 2.646,62 μs | N/A | - | - | - | Combined range filtering and pivot-style aggregation benchmark. |
| Select scalar CASE matrix | Active | 660,50 μs | 1.410,78 μs | 750,28 μs | 53,18% | :white_check_mark: | Complex query benchmark combining scalar subqueries and CASE expressions. |
| Select scalar subquery | Active | 356,82 μs | 1.223,60 μs | 866,78 μs | 70,84% | :white_check_mark: | Complex query benchmark using a scalar sub-select. |
| Scalar subquery CASE matrix | Active | 625,03 μs | N/A | - | - | - | Scalar subquery CASE matrix benchmark. |
| Window functions | Active | 538,36 μs | N/A | - | - | - | Combined row-number, lag, and lead benchmark. |
| STRING_SPLIT projection | Active | 7,52 μs | N/A | - | - | - | Projection benchmark for STRING_SPLIT over a user email column. |
| UNION ALL projection | Active | 381,30 μs | 1.490,62 μs | 1.109,32 μs | 74,42% | :white_check_mark: | Complex query benchmark for UNION ALL over compatible projections. |
| UNION projection | Active | 410,93 μs | 1.675,00 μs | 1.264,08 μs | 75,47% | :white_check_mark: | Complex query benchmark for UNION over compatible projections. |
| Upsert insert then update | Active | N/A | N/A | - | - | - | Insert a row with upsert and then update the same row with a second upsert. |
| Window FIRST_VALUE and LAST_VALUE | Active | 434,90 μs | 2.533,45 μs | 2.098,55 μs | 82,83% | :white_check_mark: | Backlog benchmark for first/last value window functions. |
| Window LAG | Active | 327,30 μs | 1.415,53 μs | 1.088,23 μs | 76,88% | :white_check_mark: | Backlog benchmark for LAG/analytic window processing. |
| Window LEAD | Active | 372,48 μs | 1.312,33 μs | 939,85 μs | 71,62% | :white_check_mark: | Backlog benchmark for LEAD/analytic window processing. |
| Window NTH_VALUE | Active | 441,63 μs | 2.079,17 μs | 1.637,55 μs | 78,76% | :white_check_mark: | Backlog benchmark for NTH_VALUE window function. |
| Window NTILE | Active | 401,58 μs | 1.593,93 μs | 1.192,35 μs | 74,81% | :white_check_mark: | Backlog benchmark for NTILE distribution windows. |
| Window PERCENT_RANK and CUME_DIST | Active | 518,65 μs | 1.866,14 μs | 1.347,49 μs | 72,21% | :white_check_mark: | Backlog benchmark for percentile distribution windows. |
| Window RANK and DENSE_RANK | Active | 449,34 μs | 1.422,40 μs | 973,06 μs | 68,41% | :white_check_mark: | Backlog benchmark for ranking window functions. |
| Window ROW_NUMBER | Active | 342,15 μs | 1.488,80 μs | 1.146,65 μs | 77,02% | :white_check_mark: | Backlog benchmark for ROW_NUMBER window function. |
| **Batch** |  |  |  |  |  |  |  |
| Batch insert 10 | Active | 559,49 μs | 111.536,30 μs | 110.976,81 μs | 99,5% | :white_check_mark: | Multi-statement / runner-oriented batch insert scenario. |
| Batch insert 100 | Active | 962,24 μs | 123.498,80 μs | 122.536,56 μs | 99,22% | :white_check_mark: | Multi-statement / runner-oriented batch insert 100 scenario. |
| Batch mixed read/write | Active | 1.026,55 μs | 127.905,70 μs | 126.879,15 μs | 99,2% | :white_check_mark: | Mixed DML and query batch flow closer to real application scripts. |
| Batch non-query | Active | 762,66 μs | 116.698,10 μs | 115.935,44 μs | 99,35% | :white_check_mark: | Benchmark for pure non-query batch execution. |
| Batch reader multi-result | Active | 1.032,55 μs | 128.589,09 μs | 127.556,54 μs | 99,2% | :white_check_mark: | ExecuteReader and multi-result batch flow. |
| Batch row count in batch | Deprecated | 447,33 μs | N/A | - | - | - | Alias benchmark for the batched row-count flow. |
| Batch scalar | Active | 861,72 μs | 119.539,13 μs | 118.677,41 μs | 99,28% | :white_check_mark: | Multi-statement scalar pipeline benchmark. |
| Batch transaction control | Active | 476,53 μs | 122.072,34 μs | 121.595,82 μs | 99,61% | :white_check_mark: | Batch flow with BEGIN/COMMIT/ROLLBACK or equivalent transaction control. |
| Insert batch 10 | Active | 1.165,50 μs | 208.598,65 μs | 207.433,15 μs | 99,44% | :white_check_mark: | New benchmark for smaller batch size to complement InsertBatch100. |
| Insert batch 100 | Active | 3.933,68 μs | 1.446.953,83 μs | 1.443.020,15 μs | 99,73% | :white_check_mark: |  |
| Insert batch 100 parallel | Active | 5.067,07 μs | 314.218,84 μs | 309.151,77 μs | 98,39% | :white_check_mark: | Priority benchmark to measure concurrent batch insert throughput. |
| Parse multi-statement batch | Active | N/A | N/A | - | - | - | Parser benchmark for multi-statement scripts and batch splitting. |
| Row count in batch | Active | 547,44 μs | 144.624,12 μs | 144.076,68 μs | 99,62% | :white_check_mark: | Rowcount tracking across batch statements. |
| **Core** |  |  |  |  |  |  |  |
| All rows count | Active | 338,96 μs | N/A | - | - | - | Count the rows returned by a select over the seeded users table. |
| All rows snapshot | Active | 384,50 μs | N/A | - | - | - | Capture the ordered Name snapshot returned by a select over the seeded users table. |
| Check constraints invalid insert | Active | 695,40 μs | N/A | - | - | - | Attempt an insert that violates a CHECK constraint. |
| Check constraints invalid update | Active | 1.584,06 μs | N/A | - | - | - | Attempt an update that violates a CHECK constraint. |
| Check constraints valid insert | Active | 1.300,58 μs | N/A | - | - | - | Insert a row that satisfies the configured CHECK constraints. |
| Connection open | Active | 45,68 μs | 11.818,50 μs | 11.772,83 μs | 99,61% | :white_check_mark: |  |
| Delete by PK | Active | 1.068,44 μs | 138.023,05 μs | 136.954,61 μs | 99,23% | :white_check_mark: |  |
| Insert custom start id | Active | 1.363,14 μs | 149.497,62 μs | 148.134,48 μs | 99,09% | :white_check_mark: | Insert rows starting from a custom id. |
| Insert default columns | Active | 1.242,96 μs | N/A | - | - | - | Insert a row while omitting the default-backed columns. |
| Insert NOT NULL without default | Active | 495,50 μs | N/A | - | - | - | Attempt an insert that omits a required NOT NULL column. |
| Insert nullable columns | Active | 1.341,28 μs | N/A | - | - | - | Insert a row while omitting nullable columns. |
| Insert single row | Active | 991,24 μs | 110.662,78 μs | 109.671,53 μs | 99,1% | :white_check_mark: |  |
| Parameter date and currency matrix | Active | 940,06 μs | 100.352,15 μs | 99.412,09 μs | 99,06% | :white_check_mark: | Benchmark for typed parameter projection across date and currency values. |
| Parameter insert null round trip | Active | 1.376,62 μs | N/A | - | - | - | Benchmark for inserting nullable typed parameters and reading them back. |
| Parameter insert round trip | Active | 2.097,78 μs | N/A | - | - | - | Benchmark for inserting rows with typed parameters and reading them back. |
| Parameter insert single | Active | 1.086,42 μs | 121.855,52 μs | 120.769,10 μs | 99,11% | :white_check_mark: | Benchmark for binding parameters in a single-row INSERT. |
| Parameter projection | Active | 1.029,52 μs | 102.587,84 μs | 101.558,32 μs | 99% | :white_check_mark: | Benchmark for binding a broad set of parameter types in a scalar projection. |
| Parameter round trip matrix | Active | 1.311,45 μs | 117.541,68 μs | 116.230,23 μs | 98,88% | :white_check_mark: | Benchmark for a typed insert/select round trip over user columns. |
| Parameter select by id | Active | 364,75 μs | 1.365,80 μs | 1.001,05 μs | 73,29% | :white_check_mark: | Benchmark for a parameterized lookup by id over a seeded users table. |
| Parameter select by name | Active | 360,38 μs | 1.190,05 μs | 829,67 μs | 69,72% | :white_check_mark: | Benchmark for a parameterized lookup by name over a seeded users table. |
| Parameter type matrix | Active | 1.079,90 μs | 102.049,01 μs | 100.969,11 μs | 98,94% | :white_check_mark: | Benchmark for typed parameter projection across text, numeric, temporal, GUID, and binary values. |
| Parameter update/delete round trip | Active | 1.355,78 μs | N/A | - | - | - | Parameterized update and delete round trip over the users table. |
| Row count after insert | Active | 435,68 μs | 107.754,25 μs | 107.318,57 μs | 99,6% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-insert tracking. |
| Row count after select | Active | 218,10 μs | 1.911,46 μs | 1.693,36 μs | 88,59% | :white_check_mark: | FOUND_ROWS()/rowcount-style post-select tracking. |
| Row count after update | Active | 555,28 μs | 143.361,61 μs | 142.806,34 μs | 99,61% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-update tracking. |
| Select by PK | Active | 245,50 μs | 1.331,15 μs | 1.085,65 μs | 81,56% | :white_check_mark: |  |
| Select join | Active | 395,68 μs | 1.669,14 μs | 1.273,47 μs | 76,29% | :white_check_mark: |  |
| Join count | Active | 406,74 μs | N/A | - | - | - | Count the joined rows returned by the users and orders join. |
| Sequence CASE/WHERE matrix | Active | pending | N/A | - | - | - | Evaluate sequence values inside CASE and WHERE predicates. |
| Sequence current value | Active | pending | N/A | - | - | - | Read the current value from a database sequence after consumption. |
| Sequence expression filter | Active | pending | N/A | - | - | - | Use a sequence expression inside a filtered query. |
| Sequence insert expression | Active | pending | N/A | - | - | - | Insert rows using a sequence expression inside VALUES. |
| Sequence insert round-trip | Active | pending | N/A | - | - | - | Insert rows using sequence-generated keys and read them back. |
| Sequence join aggregate | Active | pending | N/A | - | - | - | Join sequence-driven rows and aggregate the results. |
| Sequence next value | Active | pending | N/A | - | - | - |  |
| Sequence select projection | Active | pending | N/A | - | - | - | Project the next sequence value in a SELECT query. |
| Sequence temporal matrix | Active | pending | N/A | - | - | - | Combine sequence values with temporal expressions. |
| Stored procedure call | Active | 360,50 μs | 5,78 μs | -354,72 μs | -6137,02% | :x: | Benchmark for calling a registered stored procedure in the mock runtime. |
| Typed field and function blend | Active | 3.329,50 μs | 161.567,06 μs | 158.237,56 μs | 97,94% | :white_check_mark: | Typed inserts followed by common scalar functions over numeric, text, and temporal columns. |
| Typed field calculation matrix | Active | 1.661,27 μs | 144.558,11 μs | 142.896,84 μs | 98,85% | :white_check_mark: | Large projection query over typed columns with casts, arithmetic, and predicates. |
| Typed field cast calculation matrix | Active | 1.753,98 μs | 149.266,20 μs | 147.512,23 μs | 98,82% | :white_check_mark: | Typed inserts followed by casts, arithmetic, and boolean-style calculations. |
| Typed field compound predicate matrix | Active | 1.384,66 μs | 153.621,20 μs | 152.236,54 μs | 99,1% | :white_check_mark: | Typed inserts followed by a compound predicate count over text and null checks. |
| Typed field function matrix | Active | 1.637,35 μs | 133.945,30 μs | 132.307,95 μs | 98,78% | :white_check_mark: | Large projection query over typed columns with common SQL functions. |
| Typed field null comparison matrix | Active | 1.546,83 μs | 145.688,90 μs | 144.142,07 μs | 98,94% | :white_check_mark: | Typed inserts followed by null-handling and comparison predicates. |
| Typed field predicate matrix | Active | 1.507,95 μs | 149.420,70 μs | 147.912,75 μs | 98,99% | :white_check_mark: | Typed inserts followed by LIKE, BETWEEN, and null predicates. |
| Typed field storage matrix | Active | 1.981,38 μs | 156.268,30 μs | 154.286,92 μs | 98,73% | :white_check_mark: | Insert and read back a wide typed column matrix with boundary values. |
| Typed field text case matrix | Active | 1.746,98 μs | 144.901,54 μs | 143.154,56 μs | 98,79% | :white_check_mark: | Typed inserts followed by case conversion, trimming, and text predicates. |
| Typed field text length matrix | Active | 1.842,75 μs | 154.341,40 μs | 152.498,65 μs | 98,81% | :white_check_mark: | Typed inserts followed by text length, trim, and comparison projections. |
| Update by PK | Active | 931,46 μs | 145.060,98 μs | 144.129,52 μs | 99,36% | :white_check_mark: |  |
| Update/delete round trip | Active | 1.144,11 μs | 147.022,38 μs | 145.878,27 μs | 99,22% | :white_check_mark: | Update one row and delete another row in a single benchmark flow. |
| Upsert | Active | 949,76 μs | 140.117,37 μs | 139.167,61 μs | 99,32% | :white_check_mark: |  |
| **Dialect** |  |  |  |  |  |  |  |
| APPROX_COUNT_DISTINCT | Active | 293,38 μs | N/A | - | - | - | Benchmark for APPROX_COUNT_DISTINCT. |
| Compression | Active | 266,08 μs | N/A | - | - | - | Benchmark for COMPRESS and DECOMPRESS. |
| DB2 alias math | Active | 7,78 μs | N/A | - | - | - | Benchmark for ABSVAL, MOD, TRUNC, and TRUNCATE. |
| Execute block SQLSTATE 23000 | Active | N/A | N/A | - | - | - | Firebird EXECUTE BLOCK benchmark that traps SQLSTATE 23000. |
| Firebird alias math | Active | 7,08 μs | N/A | - | - | - | Benchmark for ABSVAL, BIN, COSH, SINH, TANH, and TRUNC. |
| FORMAT | Active | 5,48 μs | N/A | - | - | - | Benchmark for FORMAT. |
| FORMATMESSAGE | Active | 5,15 μs | N/A | - | - | - | Benchmark for FORMATMESSAGE. |
| Greatest/least/mod | Active | 5,48 μs | N/A | - | - | - | Benchmark for GREATEST, LEAST, and MOD. |
| ISJSON | Active | 6,53 μs | N/A | - | - | - | Benchmark for ISJSON. |
| Math COT | Active | 253,86 μs | N/A | - | - | - | Benchmark for COT and related inverse-trigonometric math. |
| Math functions | Active | 808,72 μs | N/A | - | - | - | Benchmark for ABS, CEIL/CEILING, DEGREES, FLOOR, LN/LOG10, POWER, RADIANS, ROUND, SIGN, SQRT, and SQUARE. |
| Math LOG2 | Active | 232,25 μs | N/A | - | - | - | Benchmark for LOG2. |
| Math LOG base | Active | 243,46 μs | N/A | - | - | - | Benchmark for an explicit-base LOG function. |
| Math PI | Active | 277,58 μs | N/A | - | - | - | Benchmark for PI. |
| Math RAND | Active | 234,98 μs | N/A | - | - | - | Benchmark for RAND. |
| Math remainder | Active | 4,20 μs | N/A | - | - | - | Benchmark for REMAINDER or MOD-style math operations. |
| Math transcendental functions | Active | 588,22 μs | N/A | - | - | - | Benchmark for ACOS, ASIN, ATAN, ATAN2, COS, EXP, SIN, and TAN. |
| Math TRUNC | Active | 5,65 μs | N/A | - | - | - | Benchmark for TRUNC and optional scale variants. |
| MySQL utility math | Active | 586,18 μs | N/A | - | - | - | Benchmark for BIN, GREATEST, LEAST, LOG2, MOD, POW, and TRUNCATE. |
| Parse family | Active | 282,30 μs | N/A | - | - | - | Benchmark for PARSE, TRY_CONVERT, and TRY_PARSE. |
| Parse string aggregate within group | Active | N/A | N/A | - | - | - | Parser benchmark for ordered-set aggregate syntax. |
| Percentile aggregate functions | Active | 3,88 μs | N/A | - | - | - | Benchmark for PERCENTILE_CONT and PERCENTILE_DISC. |
| SCOPE_IDENTITY | Active | 269,45 μs | N/A | - | - | - | Benchmark for SCOPE_IDENTITY. |
| SOUNDEX | Active | 262,05 μs | N/A | - | - | - | Benchmark for SOUNDEX and DIFFERENCE. |
| SQL Server aggregate functions | Active | 266,56 μs | N/A | - | - | - | Benchmark for SQL Server aggregate scalar functions. |
| SQL Server context functions | Active | 255,10 μs | N/A | - | - | - | Benchmark for SQL Server context scalar functions. |
| SQL Server metadata functions | Active | 2.401,28 μs | N/A | - | - | - | Benchmark for SQL Server metadata scalar functions. |
| SQL Server session functions | Active | 244,92 μs | N/A | - | - | - | Benchmark for SQL Server session scalar functions. |
| SQL Server special functions | Active | 289,82 μs | N/A | - | - | - | Benchmark for SQL Server special scalar functions. |
| SQL Server system functions | Active | 283,20 μs | N/A | - | - | - | Benchmark for SQL Server system scalar functions. |
| SQL Server transaction state functions | Active | 260,43 μs | N/A | - | - | - | Benchmark for SQL Server transaction-state scalar functions. |
| String aggregate | Active | 277,44 μs | 890,55 μs | 613,11 μs | 68,85% | :white_check_mark: |  |
| String aggregate custom separator | Active | 325,12 μs | 1.345,66 μs | 1.020,54 μs | 75,84% | :white_check_mark: | Aggregate concatenation with custom separator benchmark. |
| String aggregate distinct | Active | 383,15 μs | 1.590,20 μs | 1.207,05 μs | 75,91% | :white_check_mark: | DISTINCT aggregate concatenation benchmark. |
| String aggregate group case matrix | Active | 491,40 μs | N/A | - | - | - | Grouped string aggregation matrix with CASE and COALESCE. |
| String aggregate large group | Active | 347,80 μs | 1.153,25 μs | 805,45 μs | 69,84% | :white_check_mark: | Large-group concatenation benchmark to stress aggregation engine. |
| String aggregate ordered | Active | 367,00 μs | 1.277,40 μs | 910,40 μs | 71,27% | :white_check_mark: | Ordered STRING_AGG / GROUP_CONCAT / LISTAGG benchmark. |
| String aggregate summary matrix | Active | 592,00 μs | N/A | - | - | - | Summary matrix combining ordered concatenation and row-count checks. |
| String aggregation group case matrix | Active | 516,34 μs | N/A | - | - | - | Alias benchmark for the grouped string aggregation matrix. |
| String aggregation summary matrix | Deprecated | 590,69 μs | N/A | - | - | - | Alias benchmark for the string aggregation summary matrix. |
| String aggregation variants | Active | 803,16 μs | N/A | - | - | - | Composite benchmark for the plain, ordered, distinct, custom-separator, and large-group string aggregation flows. |
| String basic functions | Active | 244,72 μs | N/A | - | - | - | Benchmark for LEN, LTRIM, RTRIM, and UNICODE. |
| STRING_ESCAPE | Active | 5,88 μs | N/A | - | - | - | Benchmark for STRING_ESCAPE. |
| SQL Server string metadata functions | Active | 301,44 μs | N/A | - | - | - | Benchmark for PARSENAME, QUOTENAME, and STR. |
| SQL Server string utility functions | Active | 223,35 μs | N/A | - | - | - | Benchmark for ASCII, CHARINDEX, BINARY_CHECKSUM, CHECKSUM, REPLICATE, REVERSE, SPACE, and STUFF. |
| TRANSLATE | Active | 4,90 μs | N/A | - | - | - | Benchmark for TRANSLATE. |
| **Json** |  |  |  |  |  |  |  |
| JSON each from array | Active | 6,38 μs | N/A | - | - | - | Read rows from json_each over a JSON array. |
| JSON each from object | Active | 7,88 μs | N/A | - | - | - | Read rows from json_each over a JSON object. |
| JSON insert cast | Active | 268,99 μs | 1.977,00 μs | 1.708,01 μs | 86,39% | :white_check_mark: | JSON insert/extract flow including type coercion and cast overhead. |
| JSON insert cast returns null | Active | 265,55 μs | N/A | - | - | - | Alias benchmark for the JSON insert/cast flow when the provider returns null. |
| JSON missing path read | Active | 252,25 μs | N/A | - | - | - | Path-oriented JSON extraction when the target path is absent. |
| JSON missing path returns null | Deprecated | 278,63 μs | N/A | - | - | - | Alias benchmark for a missing JSON path that returns null. |
| JSON_MODIFY replace | Active | 6,08 μs | N/A | - | - | - | Replace a nested JSON value with JSON_MODIFY. |
| JSON path read | Active | 205,72 μs | 1.303,25 μs | 1.097,53 μs | 84,21% | :white_check_mark: | Path-oriented JSON extraction with nested traversal. |
| JSON_QUERY root fragment | Active | 5,98 μs | N/A | - | - | - | Read a raw root fragment with JSON_QUERY. |
| JSON scalar read | Active | 260,43 μs | 1.387,18 μs | 1.126,74 μs | 81,23% | :white_check_mark: | JSON_VALUE / JSON_EXTRACT / operator-based scalar access. |
| JSON tree structure | Active | 7,32 μs | N/A | - | - | - | Read rows from json_tree over JSON. |
| JSON typed field matrix | Active | 2.004,52 μs | 130.123,84 μs | 128.119,32 μs | 98,46% | :white_check_mark: | Large projection query over JSON profile columns and typed fields. |
| OPENJSON array | Active | 5,70 μs | N/A | - | - | - | Read rows from OPENJSON over a JSON array. |
| Parse JSON extract | Active | N/A | N/A | - | - | - | Parser benchmark for JSON path extraction expressions. |
| **Setup** |  |  |  |  |  |  |  |
| Create schema | Active | 306,88 μs | 116.345,60 μs | 116.038,73 μs | 99,74% | :white_check_mark: |  |
| Create table | Active | 270,96 μs | 104.894,66 μs | 104.623,70 μs | 99,74% | :white_check_mark: | Create the benchmark users table. |
| Create table with FK | Active | 365,33 μs | 208.008,48 μs | 207.643,16 μs | 99,82% | :white_check_mark: | Create the benchmark users and orders tables with a foreign-key relationship. |
| Create table with FK insert | Active | 388,98 μs | 201.284,73 μs | 200.895,75 μs | 99,81% | :white_check_mark: | Create the foreign-key tables and insert a referenced row. |
| Drop table | Active | 283,86 μs | 88.856,82 μs | 88.572,96 μs | 99,68% | :white_check_mark: | Drop the benchmark users table created by the DDL workflow. |
| Insert in table with FK | Deprecated | 370,12 μs | N/A | - | - | - | Alias benchmark for the foreign-key table insert flow. |
| **Temporal** |  |  |  |  |  |  |  |
| Date scalar | Active | 120,22 μs | 1.216,58 μs | 1.096,36 μs | 90,12% | :white_check_mark: |  |
| Scalar temporal matrix | Active | 492,26 μs | N/A | - | - | - | Composite benchmark for date scalar, current timestamp, DATEADD, and current-time predicate/order flows. |
| Temporal arithmetic matrix | Active | 2.010,00 μs | 136.553,08 μs | 134.543,08 μs | 98,53% | :white_check_mark: | Large projection query over temporal arithmetic and fallback logic. |
| Temporal comparison matrix | Active | 1.652,25 μs | 129.190,20 μs | 127.537,95 μs | 98,72% | :white_check_mark: | Large projection query over temporal comparisons and fallback logic. |
| Temporal current timestamp | Active | 124,00 μs | 1.104,55 μs | 980,55 μs | 88,77% | :white_check_mark: | CURRENT_TIMESTAMP / NOW / GETDATE / SYSTIMESTAMP benchmark. |
| Temporal DATEADD | Active | 262,46 μs | 1.695,80 μs | 1.433,34 μs | 84,52% | :white_check_mark: | DATEADD / DATE_ADD / TIMESTAMPADD cross-dialect benchmark. |
| Temporal DATEDIFF_BIG | Active | 7,74 μs | N/A | - | - | - | DATEDIFF_BIG benchmark for large-span differences. |
| Temporal DATETRUNC | Active | 6,38 μs | N/A | - | - | - | DATETRUNC benchmark for SQL Server-compatible providers. |
| Temporal EOMONTH | Active | 4,84 μs | N/A | - | - | - | EOMONTH benchmark for month-end calculation. |
| Temporal field matrix | Active | 1.684,15 μs | 126.834,16 μs | 125.150,01 μs | 98,67% | :white_check_mark: | Large projection query over temporal columns and typed fields. |
| Temporal FROMPARTS | Active | 5,68 μs | N/A | - | - | - | DATEFROMPARTS, DATETIMEFROMPARTS, and related constructor benchmark. |
| Temporal NOW in ORDER BY | Active | 282,78 μs | 1.545,22 μs | 1.262,44 μs | 81,7% | :white_check_mark: | Sort/order benchmark involving current time expressions. |
| Temporal NOW in WHERE | Active | 154,78 μs | 3.008,10 μs | 2.853,32 μs | 94,85% | :white_check_mark: | Predicate evaluation with current time function. |
| Temporal time zone offset | Active | 4,26 μs | N/A | - | - | - | DATEPART, DATENAME, TODATETIMEOFFSET, and SWITCHOFFSET benchmark. |
| **Transactions** |  |  |  |  |  |  |  |
| Nested savepoint flow | Active | 867,30 μs | 109.898,15 μs | 109.030,85 μs | 99,21% | :white_check_mark: | Benchmark for nested savepoint orchestration in realistic transactional flows. |
| Parameter transaction commit | Active | 1.683,54 μs | 117.923,94 μs | 116.240,40 μs | 98,57% | :white_check_mark: | Commit typed parameter inserts inside a transaction. |
| Parameter transaction rollback | Active | 867,00 μs | 115.248,72 μs | 114.381,72 μs | 99,25% | :white_check_mark: | Roll back typed parameter inserts inside a transaction. |
| Release savepoint | Active | 72,63 μs | 3.094,18 μs | 3.021,55 μs | 97,65% | :white_check_mark: | Benchmark for RELEASE SAVEPOINT handling. |
| Rollback to savepoint | Active | 817,98 μs | 107.861,21 μs | 107.043,24 μs | 99,24% | :white_check_mark: | Benchmark for rollback-to-savepoint and snapshot restoration. |
| Savepoint create | Active | 57,00 μs | 2.061,90 μs | 2.004,90 μs | 97,24% | :white_check_mark: | Benchmark for SAVEPOINT creation cost and transaction state tracking. |
| Transactional update/delete commit | Active | 1.247,76 μs | 133.740,06 μs | 132.492,30 μs | 99,07% | :white_check_mark: | Commit an update/delete workflow inside one transaction. |
| Transaction commit | Active | 782,51 μs | 116.733,78 μs | 115.951,27 μs | 99,33% | :white_check_mark: |  |
| Transaction rollback | Active | 802,11 μs | 105.079,73 μs | 104.277,62 μs | 99,24% | :white_check_mark: |  |

Source files:
- ./../../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.MySql_DbSqlLikeMem_Benchmarks-report.html
- ./../../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.MySql_Testcontainers_Benchmarks-report.html

## MariaDB

| Feature | Status | DbSqlLikeMem | Testcontainers | Diff | Percent | Result | Description |
|---|:---:|---:|---:|---:|---:|:---:|:---:|
| **AdvancedQuery** |  |  |  |  |  |  |  |
| Apply temporal composite | Active | 1.247,60 μs | N/A | - | - | - | Composite benchmark that combines CROSS APPLY, OUTER APPLY, and temporal joins. |
| Apply window temporal composite | Active | 1.535,40 μs | N/A | - | - | - | Composite benchmark that combines CROSS APPLY, OUTER APPLY, and window-temporal joins. |
| Batch returning insert | Deprecated | N/A | N/A | - | - | - | Alias benchmark for the batch insert returning flow. |
| BETWEEN predicate | Active | 289,27 μs | N/A | - | - | - | BETWEEN predicate benchmark over the seeded users table. |
| Cross apply projection | Active | 550,73 μs | 1.562,00 μs | 1.011,28 μs | 64,74% | :white_check_mark: | Complex query benchmark using CROSS APPLY or LATERAL semantics. |
| CTE materialized hint | Active | 9,00 μs | N/A | - | - | - | CTE query that uses a MATERIALIZED hint when the provider supports it. |
| CTE simple | Active | 316,56 μs | 1.496,36 μs | 1.179,80 μs | 78,84% | :white_check_mark: | Backlog benchmark for common table expressions. |
| Distinct LIKE order by ordinal matrix | Active | 380,81 μs | N/A | - | - | - | DISTINCT projection with a text filter ordered by ordinal position. |
| Distinct ON projection | Active | 5,90 μs | N/A | - | - | - | DISTINCT ON projection over users and orders. |
| Distinct order by ordinal matrix | Active | 306,79 μs | N/A | - | - | - | DISTINCT projection ordered by ordinal position. |
| Distinct projection | Active | 308,60 μs | 1.902,58 μs | 1.593,98 μs | 83,78% | :white_check_mark: | Complex query benchmark for DISTINCT projection paths. |
| Equal predicate | Active | 316,73 μs | N/A | - | - | - | Equality predicate benchmark over the seeded users table. |
| FOR JSON PATH projection | Active | 5,94 μs | N/A | - | - | - | Projection benchmark for FOR JSON PATH over the users table. |
| Greater-than-or-equal predicate | Active | 304,02 μs | N/A | - | - | - | Greater-than-or-equal predicate benchmark over the seeded users table. |
| Greater-than predicate | Active | 338,16 μs | N/A | - | - | - | Greater-than predicate benchmark over the seeded users table. |
| Group by HAVING | Active | 364,22 μs | 1.448,17 μs | 1.083,95 μs | 74,85% | :white_check_mark: | Complex query benchmark for GROUP BY ... HAVING. |
| Group by name having matrix | Active | 387,44 μs | N/A | - | - | - | Group users by Name with HAVING filtering. |
| Group by name initial matrix | Active | 995,82 μs | N/A | - | - | - | Group users by their initial letter and aggregate the counts. |
| Group by ordinal matrix | Active | 443,50 μs | N/A | - | - | - | Group users by ordinal position. |
| IN-list predicate | Active | 339,05 μs | N/A | - | - | - | IN-list predicate benchmark over the seeded users table. |
| Join cast null matrix | Active | 688,33 μs | N/A | - | - | - | Joined users-and-orders projection with casts and null handling. |
| Join cast text comparison matrix | Active | 741,43 μs | N/A | - | - | - | Joined users-and-orders projection with text casts and comparisons. |
| Join distinct case matrix | Active | 588,38 μs | N/A | - | - | - | Joined users-and-orders projection with DISTINCT counts and CASE expressions. |
| Join distinct HAVING matrix | Active | 632,38 μs | N/A | - | - | - | Joined users-and-orders projection with DISTINCT counts and HAVING filtering. |
| Join HAVING cast matrix | Active | 857,50 μs | N/A | - | - | - | Joined users-and-orders projection with HAVING filters and casts. |
| Join length numeric matrix | Active | 813,28 μs | N/A | - | - | - | Joined users-and-orders projection with text-length and numeric comparisons. |
| Join null aggregate matrix | Active | 799,50 μs | N/A | - | - | - | Joined users-and-orders projection with null-handling aggregates. |
| Join temporal matrix | Active | 723,58 μs | N/A | - | - | - | Joined temporal comparison matrix. |
| Join text case length matrix | Active | 742,68 μs | N/A | - | - | - | Joined users-and-orders projection with text-case, length, and aggregate comparisons. |
| Join typed expression matrix | Active | 926,75 μs | N/A | - | - | - | Joined users-and-orders projection with typed expressions and aggregates. |
| Join window aggregate temporal matrix | Active | 859,75 μs | N/A | - | - | - | Joined window, aggregate, and temporal matrix. |
| Join window matrix | Active | 567,96 μs | N/A | - | - | - | Joined window-function matrix. |
| Join window temporal matrix | Active | 685,46 μs | N/A | - | - | - | Joined window-function matrix with temporal comparisons. |
| Less-than-or-equal predicate | Active | 284,80 μs | N/A | - | - | - | Less-than-or-equal predicate benchmark over the seeded users table. |
| Less-than predicate | Active | 339,00 μs | N/A | - | - | - | Less-than predicate benchmark over the seeded users table. |
| LIKE predicate | Active | 1.663,06 μs | N/A | - | - | - | LIKE predicate benchmark over the seeded users table. |
| Merge basic | Deprecated | N/A | 66.802,05 μs | - | - | - | Provider-specific alias for the upsert path. |
| Merge insert then update | Active | N/A | N/A | - | - | - | Insert a row with merge and then update the same row with a second merge. |
| Multi-join aggregate | Active | 484,10 μs | 1.446,08 μs | 961,98 μs | 66,52% | :white_check_mark: | Complex query benchmark for repeated joins with aggregate cardinality. |
| Name pagination matrix | Active | 505,06 μs | N/A | - | - | - | Paginate a seeded users table ordered by Name. |
| Not equal predicate | Active | 334,02 μs | N/A | - | - | - | Not-equal predicate benchmark over the seeded users table. |
| NOT IN subquery NULL | Active | 425,83 μs | N/A | - | - | - | NOT IN subquery benchmark with a NULL branch. |
| NOT LIKE predicate | Active | 1.413,30 μs | N/A | - | - | - | NOT LIKE predicate benchmark over the seeded users table. |
| Order by Name descending matrix | Active | 341,64 μs | N/A | - | - | - | Order the seeded users table by Name in descending order. |
| Order by Name matrix | Active | 270,42 μs | N/A | - | - | - | Order the seeded users table by Name. |
| Order by ordinal matrix | Active | 312,36 μs | N/A | - | - | - | Order the seeded users table by ordinal position. |
| Outer apply projection | Active | 453,00 μs | 1.373,25 μs | 920,25 μs | 67,01% | :white_check_mark: | Complex query benchmark using OUTER APPLY or LEFT LATERAL semantics. |
| Paged name projection | Active | 298,10 μs | 1.135,10 μs | 837,00 μs | 73,74% | :white_check_mark: | Complex query benchmark for ordered pagination across dialects. |
| Parse auto-dialect TOP/LIMIT/FETCH | Active | N/A | N/A | - | - | - | Parser benchmark for automatic pagination dialect adaptation. |
| Parse complex join | Active | N/A | N/A | - | - | - | Parser-focused benchmark for larger join trees and predicates. |
| Parse insert returning | Active | N/A | N/A | - | - | - | Parser benchmark for INSERT ... RETURNING flows. |
| Parse on conflict do update | Active | N/A | N/A | - | - | - | Parser benchmark for PostgreSQL/SQLite style UPSERT syntax handling. |
| Parse simple select | Active | N/A | N/A | - | - | - | Parser-focused benchmark to isolate simple SELECT parsing cost. |
| Partition pruning select | Active | 350,34 μs | 1.317,58 μs | 967,24 μs | 73,41% | :white_check_mark: | Backlog benchmark for partition-pruned read paths. |
| Pivot count | Active | 1.877,72 μs | 916,50 μs | -961,22 μs | -104,88% | :x: | Backlog benchmark for PIVOT/UNPIVOT style transformation. |
| Relational composite | Active | 5.957,50 μs | N/A | - | - | - | Composite benchmark that chains the core relational query flows. |
| Returning insert | Active | N/A | 55.976,32 μs | - | - | - | MariaDB-specific INSERT RETURNING benchmark; other providers fall back to a plain insert path. |
| Returning update | Deprecated | N/A | 66.284,33 μs | - | - | - | Provider-specific alias for a plain update/readback path when RETURNING or OUTPUT is unavailable. |
| Apply projection | Active | 838,06 μs | N/A | - | - | - | Combined CROSS APPLY and OUTER APPLY projection benchmark. |
| Select BETWEEN LIKE ORDER BY | Active | 1.280,64 μs | 1.323,74 μs | 43,10 μs | 3,26% | :white_check_mark: | Combined predicate and ordering benchmark using BETWEEN, LIKE, and ORDER BY. |
| Select correlated count | Active | 527,50 μs | 1.794,03 μs | 1.266,53 μs | 70,6% | :white_check_mark: | Complex query benchmark using a correlated COUNT subquery in a predicate. |
| Select EXISTS predicate | Active | 355,63 μs | 1.267,86 μs | 912,23 μs | 71,95% | :white_check_mark: | Complex query benchmark using EXISTS with a correlated subquery. |
| Select IN subquery | Active | 402,96 μs | 1.277,48 μs | 874,52 μs | 68,46% | :white_check_mark: | Complex query benchmark using an IN sub-select predicate. |
| Select LEFT JOIN anti-join | Active | 441,88 μs | 1.057,44 μs | 615,56 μs | 58,21% | :white_check_mark: | Complex query benchmark using LEFT JOIN ... IS NULL anti-join semantics. |
| Select NOT EXISTS predicate | Active | 416,24 μs | 1.325,44 μs | 909,20 μs | 68,6% | :white_check_mark: | Complex query benchmark using NOT EXISTS with a correlated subquery. |
| Select NOT IN subquery | Active | 420,48 μs | 1.444,12 μs | 1.023,64 μs | 70,88% | :white_check_mark: | Complex query benchmark using a NOT IN sub-select predicate. |
| Range and pivot | Active | 2.565,00 μs | N/A | - | - | - | Combined range filtering and pivot-style aggregation benchmark. |
| Select scalar CASE matrix | Active | 686,40 μs | 1.177,00 μs | 490,60 μs | 41,68% | :white_check_mark: | Complex query benchmark combining scalar subqueries and CASE expressions. |
| Select scalar subquery | Active | 342,54 μs | 1.024,18 μs | 681,64 μs | 66,55% | :white_check_mark: | Complex query benchmark using a scalar sub-select. |
| Scalar subquery CASE matrix | Active | 654,35 μs | N/A | - | - | - | Scalar subquery CASE matrix benchmark. |
| Window functions | Active | 597,64 μs | N/A | - | - | - | Combined row-number, lag, and lead benchmark. |
| STRING_SPLIT projection | Active | 7,68 μs | N/A | - | - | - | Projection benchmark for STRING_SPLIT over a user email column. |
| UNION ALL projection | Active | 396,41 μs | 1.362,66 μs | 966,25 μs | 70,91% | :white_check_mark: | Complex query benchmark for UNION ALL over compatible projections. |
| UNION projection | Active | 456,18 μs | 1.329,57 μs | 873,39 μs | 65,69% | :white_check_mark: | Complex query benchmark for UNION over compatible projections. |
| Upsert insert then update | Active | N/A | N/A | - | - | - | Insert a row with upsert and then update the same row with a second upsert. |
| Window FIRST_VALUE and LAST_VALUE | Active | 419,68 μs | 1.231,38 μs | 811,70 μs | 65,92% | :white_check_mark: | Backlog benchmark for first/last value window functions. |
| Window LAG | Active | 388,85 μs | 1.295,32 μs | 906,47 μs | 69,98% | :white_check_mark: | Backlog benchmark for LAG/analytic window processing. |
| Window LEAD | Active | 291,06 μs | 1.051,08 μs | 760,02 μs | 72,31% | :white_check_mark: | Backlog benchmark for LEAD/analytic window processing. |
| Window NTH_VALUE | Active | 341,15 μs | 1.695,90 μs | 1.354,75 μs | 79,88% | :white_check_mark: | Backlog benchmark for NTH_VALUE window function. |
| Window NTILE | Active | 381,20 μs | 1.466,94 μs | 1.085,74 μs | 74,01% | :white_check_mark: | Backlog benchmark for NTILE distribution windows. |
| Window PERCENT_RANK and CUME_DIST | Active | 518,14 μs | 1.031,35 μs | 513,21 μs | 49,76% | :white_check_mark: | Backlog benchmark for percentile distribution windows. |
| Window RANK and DENSE_RANK | Active | 521,78 μs | 1.603,84 μs | 1.082,06 μs | 67,47% | :white_check_mark: | Backlog benchmark for ranking window functions. |
| Window ROW_NUMBER | Active | 429,70 μs | 2.090,45 μs | 1.660,75 μs | 79,44% | :white_check_mark: | Backlog benchmark for ROW_NUMBER window function. |
| **Batch** |  |  |  |  |  |  |  |
| Batch insert 10 | Active | 596,66 μs | 61.654,32 μs | 61.057,66 μs | 99,03% | :white_check_mark: | Multi-statement / runner-oriented batch insert scenario. |
| Batch insert 100 | Active | 936,38 μs | 63.133,06 μs | 62.196,68 μs | 98,52% | :white_check_mark: | Multi-statement / runner-oriented batch insert 100 scenario. |
| Batch mixed read/write | Active | 977,18 μs | 57.627,48 μs | 56.650,30 μs | 98,3% | :white_check_mark: | Mixed DML and query batch flow closer to real application scripts. |
| Batch non-query | Active | 711,23 μs | 63.860,06 μs | 63.148,83 μs | 98,89% | :white_check_mark: | Benchmark for pure non-query batch execution. |
| Batch reader multi-result | Active | 950,10 μs | 66.851,40 μs | 65.901,30 μs | 98,58% | :white_check_mark: | ExecuteReader and multi-result batch flow. |
| Batch row count in batch | Deprecated | 522,85 μs | N/A | - | - | - | Alias benchmark for the batched row-count flow. |
| Batch scalar | Active | 1.083,60 μs | 60.770,88 μs | 59.687,28 μs | 98,22% | :white_check_mark: | Multi-statement scalar pipeline benchmark. |
| Batch transaction control | Active | 546,30 μs | 62.059,28 μs | 61.512,98 μs | 99,12% | :white_check_mark: | Batch flow with BEGIN/COMMIT/ROLLBACK or equivalent transaction control. |
| Insert batch 10 | Active | 1.139,92 μs | 92.787,00 μs | 91.647,08 μs | 98,77% | :white_check_mark: | New benchmark for smaller batch size to complement InsertBatch100. |
| Insert batch 100 | Active | 3.634,03 μs | 424.580,61 μs | 420.946,59 μs | 99,14% | :white_check_mark: |  |
| Insert batch 100 parallel | Active | 5.102,88 μs | 134.061,80 μs | 128.958,92 μs | 96,19% | :white_check_mark: | Priority benchmark to measure concurrent batch insert throughput. |
| Parse multi-statement batch | Active | N/A | N/A | - | - | - | Parser benchmark for multi-statement scripts and batch splitting. |
| Row count in batch | Active | 518,30 μs | 61.298,96 μs | 60.780,66 μs | 99,15% | :white_check_mark: | Rowcount tracking across batch statements. |
| **Core** |  |  |  |  |  |  |  |
| All rows count | Active | 384,60 μs | N/A | - | - | - | Count the rows returned by a select over the seeded users table. |
| All rows snapshot | Active | 417,68 μs | N/A | - | - | - | Capture the ordered Name snapshot returned by a select over the seeded users table. |
| Check constraints invalid insert | Active | 697,05 μs | N/A | - | - | - | Attempt an insert that violates a CHECK constraint. |
| Check constraints invalid update | Active | 1.334,70 μs | N/A | - | - | - | Attempt an update that violates a CHECK constraint. |
| Check constraints valid insert | Active | 1.321,50 μs | N/A | - | - | - | Insert a row that satisfies the configured CHECK constraints. |
| Connection open | Active | 49,08 μs | 3.421,84 μs | 3.372,77 μs | 98,57% | :white_check_mark: |  |
| Delete by PK | Active | 959,60 μs | 64.011,08 μs | 63.051,48 μs | 98,5% | :white_check_mark: |  |
| Insert custom start id | Active | 1.235,89 μs | 68.833,26 μs | 67.597,37 μs | 98,2% | :white_check_mark: | Insert rows starting from a custom id. |
| Insert default columns | Active | 1.279,14 μs | N/A | - | - | - | Insert a row while omitting the default-backed columns. |
| Insert NOT NULL without default | Active | 449,61 μs | N/A | - | - | - | Attempt an insert that omits a required NOT NULL column. |
| Insert nullable columns | Active | 1.164,92 μs | N/A | - | - | - | Insert a row while omitting nullable columns. |
| Insert single row | Active | 680,45 μs | 54.922,13 μs | 54.241,68 μs | 98,76% | :white_check_mark: |  |
| Parameter date and currency matrix | Active | 883,33 μs | 50.578,38 μs | 49.695,06 μs | 98,25% | :white_check_mark: | Benchmark for typed parameter projection across date and currency values. |
| Parameter insert null round trip | Active | 1.610,95 μs | N/A | - | - | - | Benchmark for inserting nullable typed parameters and reading them back. |
| Parameter insert round trip | Active | 1.871,02 μs | N/A | - | - | - | Benchmark for inserting rows with typed parameters and reading them back. |
| Parameter insert single | Active | 1.257,62 μs | 54.464,18 μs | 53.206,56 μs | 97,69% | :white_check_mark: | Benchmark for binding parameters in a single-row INSERT. |
| Parameter projection | Active | 996,53 μs | 46.663,65 μs | 45.667,13 μs | 97,86% | :white_check_mark: | Benchmark for binding a broad set of parameter types in a scalar projection. |
| Parameter round trip matrix | Active | 1.502,60 μs | 51.446,54 μs | 49.943,94 μs | 97,08% | :white_check_mark: | Benchmark for a typed insert/select round trip over user columns. |
| Parameter select by id | Active | 295,32 μs | 1.551,58 μs | 1.256,26 μs | 80,97% | :white_check_mark: | Benchmark for a parameterized lookup by id over a seeded users table. |
| Parameter select by name | Active | 415,96 μs | 1.435,56 μs | 1.019,60 μs | 71,02% | :white_check_mark: | Benchmark for a parameterized lookup by name over a seeded users table. |
| Parameter type matrix | Active | 1.030,17 μs | 48.102,62 μs | 47.072,45 μs | 97,86% | :white_check_mark: | Benchmark for typed parameter projection across text, numeric, temporal, GUID, and binary values. |
| Parameter update/delete round trip | Active | 1.165,88 μs | N/A | - | - | - | Parameterized update and delete round trip over the users table. |
| Row count after insert | Active | 378,26 μs | 56.286,08 μs | 55.907,81 μs | 99,33% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-insert tracking. |
| Row count after select | Active | 209,63 μs | 1.276,65 μs | 1.067,03 μs | 83,58% | :white_check_mark: | FOUND_ROWS()/rowcount-style post-select tracking. |
| Row count after update | Active | 582,33 μs | 68.717,77 μs | 68.135,45 μs | 99,15% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-update tracking. |
| Select by PK | Active | 248,84 μs | 1.537,22 μs | 1.288,38 μs | 83,81% | :white_check_mark: |  |
| Select join | Active | 419,78 μs | 1.179,52 μs | 759,74 μs | 64,41% | :white_check_mark: |  |
| Join count | Active | 401,26 μs | N/A | - | - | - | Count the joined rows returned by the users and orders join. |
| Sequence CASE/WHERE matrix | Active | 959,18 μs | N/A | - | - | - | Evaluate sequence values inside CASE and WHERE predicates. |
| Sequence current value | Active | 332,70 μs | N/A | - | - | - | Read the current value from a database sequence after consumption. |
| Sequence expression filter | Active | 1.420,68 μs | N/A | - | - | - | Use a sequence expression inside a filtered query. |
| Sequence insert expression | Active | 1.526,00 μs | N/A | - | - | - | Insert rows using a sequence expression inside VALUES. |
| Sequence insert round-trip | Active | 1.577,35 μs | N/A | - | - | - | Insert rows using sequence-generated keys and read them back. |
| Sequence join aggregate | Active | 2.486,18 μs | N/A | - | - | - | Join sequence-driven rows and aggregate the results. |
| Sequence next value | Active | 289,65 μs | 53.259,74 μs | 52.970,09 μs | 99,46% | :white_check_mark: |  |
| Sequence select projection | Active | 222,53 μs | N/A | - | - | - | Project the next sequence value in a SELECT query. |
| Sequence temporal matrix | Active | 596,02 μs | N/A | - | - | - | Combine sequence values with temporal expressions. |
| Stored procedure call | Active | 405,40 μs | 2,40 μs | -403,00 μs | -16791,67% | :x: | Benchmark for calling a registered stored procedure in the mock runtime. |
| Typed field and function blend | Active | 4.165,28 μs | 72.655,14 μs | 68.489,86 μs | 94,27% | :white_check_mark: | Typed inserts followed by common scalar functions over numeric, text, and temporal columns. |
| Typed field calculation matrix | Active | 1.721,77 μs | 63.218,90 μs | 61.497,13 μs | 97,28% | :white_check_mark: | Large projection query over typed columns with casts, arithmetic, and predicates. |
| Typed field cast calculation matrix | Active | 1.974,56 μs | 64.066,80 μs | 62.092,24 μs | 96,92% | :white_check_mark: | Typed inserts followed by casts, arithmetic, and boolean-style calculations. |
| Typed field compound predicate matrix | Active | 1.499,48 μs | 65.908,30 μs | 64.408,82 μs | 97,72% | :white_check_mark: | Typed inserts followed by a compound predicate count over text and null checks. |
| Typed field function matrix | Active | 1.611,18 μs | 64.035,30 μs | 62.424,13 μs | 97,48% | :white_check_mark: | Large projection query over typed columns with common SQL functions. |
| Typed field null comparison matrix | Active | 1.523,04 μs | 61.682,72 μs | 60.159,68 μs | 97,53% | :white_check_mark: | Typed inserts followed by null-handling and comparison predicates. |
| Typed field predicate matrix | Active | 1.551,10 μs | 61.298,04 μs | 59.746,94 μs | 97,47% | :white_check_mark: | Typed inserts followed by LIKE, BETWEEN, and null predicates. |
| Typed field storage matrix | Active | 2.027,25 μs | 69.645,22 μs | 67.617,97 μs | 97,09% | :white_check_mark: | Insert and read back a wide typed column matrix with boundary values. |
| Typed field text case matrix | Active | 1.822,70 μs | 65.897,74 μs | 64.075,04 μs | 97,23% | :white_check_mark: | Typed inserts followed by case conversion, trimming, and text predicates. |
| Typed field text length matrix | Active | 1.654,43 μs | 64.634,85 μs | 62.980,42 μs | 97,44% | :white_check_mark: | Typed inserts followed by text length, trim, and comparison projections. |
| Update by PK | Active | 961,18 μs | 65.471,25 μs | 64.510,07 μs | 98,53% | :white_check_mark: |  |
| Update/delete round trip | Active | 1.189,84 μs | 68.915,13 μs | 67.725,29 μs | 98,27% | :white_check_mark: | Update one row and delete another row in a single benchmark flow. |
| Upsert | Active | 1.055,98 μs | 59.611,47 μs | 58.555,49 μs | 98,23% | :white_check_mark: |  |
| **Dialect** |  |  |  |  |  |  |  |
| APPROX_COUNT_DISTINCT | Active | 285,92 μs | N/A | - | - | - | Benchmark for APPROX_COUNT_DISTINCT. |
| Compression | Active | 249,18 μs | N/A | - | - | - | Benchmark for COMPRESS and DECOMPRESS. |
| DB2 alias math | Active | 6,68 μs | N/A | - | - | - | Benchmark for ABSVAL, MOD, TRUNC, and TRUNCATE. |
| Execute block SQLSTATE 23000 | Active | N/A | N/A | - | - | - | Firebird EXECUTE BLOCK benchmark that traps SQLSTATE 23000. |
| Firebird alias math | Active | 5,64 μs | N/A | - | - | - | Benchmark for ABSVAL, BIN, COSH, SINH, TANH, and TRUNC. |
| FORMAT | Active | 6,53 μs | N/A | - | - | - | Benchmark for FORMAT. |
| FORMATMESSAGE | Active | 6,39 μs | N/A | - | - | - | Benchmark for FORMATMESSAGE. |
| Greatest/least/mod | Active | 5,60 μs | N/A | - | - | - | Benchmark for GREATEST, LEAST, and MOD. |
| ISJSON | Active | 2,90 μs | N/A | - | - | - | Benchmark for ISJSON. |
| Math COT | Active | 270,32 μs | N/A | - | - | - | Benchmark for COT and related inverse-trigonometric math. |
| Math functions | Active | 761,68 μs | N/A | - | - | - | Benchmark for ABS, CEIL/CEILING, DEGREES, FLOOR, LN/LOG10, POWER, RADIANS, ROUND, SIGN, SQRT, and SQUARE. |
| Math LOG2 | Active | 249,75 μs | N/A | - | - | - | Benchmark for LOG2. |
| Math LOG base | Active | 224,80 μs | N/A | - | - | - | Benchmark for an explicit-base LOG function. |
| Math PI | Active | 251,31 μs | N/A | - | - | - | Benchmark for PI. |
| Math RAND | Active | 252,80 μs | N/A | - | - | - | Benchmark for RAND. |
| Math remainder | Active | 4,64 μs | N/A | - | - | - | Benchmark for REMAINDER or MOD-style math operations. |
| Math transcendental functions | Active | 617,80 μs | N/A | - | - | - | Benchmark for ACOS, ASIN, ATAN, ATAN2, COS, EXP, SIN, and TAN. |
| Math TRUNC | Active | 5,66 μs | N/A | - | - | - | Benchmark for TRUNC and optional scale variants. |
| MySQL utility math | Active | 670,76 μs | N/A | - | - | - | Benchmark for BIN, GREATEST, LEAST, LOG2, MOD, POW, and TRUNCATE. |
| Parse family | Active | 264,64 μs | N/A | - | - | - | Benchmark for PARSE, TRY_CONVERT, and TRY_PARSE. |
| Parse string aggregate within group | Active | N/A | N/A | - | - | - | Parser benchmark for ordered-set aggregate syntax. |
| Percentile aggregate functions | Active | 5,42 μs | N/A | - | - | - | Benchmark for PERCENTILE_CONT and PERCENTILE_DISC. |
| SCOPE_IDENTITY | Active | 281,22 μs | N/A | - | - | - | Benchmark for SCOPE_IDENTITY. |
| SOUNDEX | Active | 236,22 μs | N/A | - | - | - | Benchmark for SOUNDEX and DIFFERENCE. |
| SQL Server aggregate functions | Active | 284,38 μs | N/A | - | - | - | Benchmark for SQL Server aggregate scalar functions. |
| SQL Server context functions | Active | 242,86 μs | N/A | - | - | - | Benchmark for SQL Server context scalar functions. |
| SQL Server metadata functions | Active | 974,78 μs | N/A | - | - | - | Benchmark for SQL Server metadata scalar functions. |
| SQL Server session functions | Active | 203,53 μs | N/A | - | - | - | Benchmark for SQL Server session scalar functions. |
| SQL Server special functions | Active | 238,28 μs | N/A | - | - | - | Benchmark for SQL Server special scalar functions. |
| SQL Server system functions | Active | 253,50 μs | N/A | - | - | - | Benchmark for SQL Server system scalar functions. |
| SQL Server transaction state functions | Active | 245,19 μs | N/A | - | - | - | Benchmark for SQL Server transaction-state scalar functions. |
| String aggregate | Active | 284,78 μs | 1.681,84 μs | 1.397,06 μs | 83,07% | :white_check_mark: |  |
| String aggregate custom separator | Active | 345,18 μs | 1.288,80 μs | 943,62 μs | 73,22% | :white_check_mark: | Aggregate concatenation with custom separator benchmark. |
| String aggregate distinct | Active | 392,72 μs | 1.111,12 μs | 718,40 μs | 64,66% | :white_check_mark: | DISTINCT aggregate concatenation benchmark. |
| String aggregate group case matrix | Active | 452,00 μs | N/A | - | - | - | Grouped string aggregation matrix with CASE and COALESCE. |
| String aggregate large group | Active | 372,88 μs | 1.346,30 μs | 973,42 μs | 72,3% | :white_check_mark: | Large-group concatenation benchmark to stress aggregation engine. |
| String aggregate ordered | Active | 333,12 μs | 1.484,98 μs | 1.151,86 μs | 77,57% | :white_check_mark: | Ordered STRING_AGG / GROUP_CONCAT / LISTAGG benchmark. |
| String aggregate summary matrix | Active | 627,34 μs | N/A | - | - | - | Summary matrix combining ordered concatenation and row-count checks. |
| String aggregation group case matrix | Active | 535,70 μs | N/A | - | - | - | Alias benchmark for the grouped string aggregation matrix. |
| String aggregation summary matrix | Deprecated | 620,71 μs | N/A | - | - | - | Alias benchmark for the string aggregation summary matrix. |
| String aggregation variants | Active | 703,67 μs | N/A | - | - | - | Composite benchmark for the plain, ordered, distinct, custom-separator, and large-group string aggregation flows. |
| String basic functions | Active | 249,08 μs | N/A | - | - | - | Benchmark for LEN, LTRIM, RTRIM, and UNICODE. |
| STRING_ESCAPE | Active | 5,16 μs | N/A | - | - | - | Benchmark for STRING_ESCAPE. |
| SQL Server string metadata functions | Active | 261,38 μs | N/A | - | - | - | Benchmark for PARSENAME, QUOTENAME, and STR. |
| SQL Server string utility functions | Active | 224,36 μs | N/A | - | - | - | Benchmark for ASCII, CHARINDEX, BINARY_CHECKSUM, CHECKSUM, REPLICATE, REVERSE, SPACE, and STUFF. |
| TRANSLATE | Active | 7,00 μs | N/A | - | - | - | Benchmark for TRANSLATE. |
| **Json** |  |  |  |  |  |  |  |
| JSON each from array | Active | 6,10 μs | N/A | - | - | - | Read rows from json_each over a JSON array. |
| JSON each from object | Active | 5,80 μs | N/A | - | - | - | Read rows from json_each over a JSON object. |
| JSON insert cast | Active | 270,07 μs | 1.112,03 μs | 841,96 μs | 75,71% | :white_check_mark: | JSON insert/extract flow including type coercion and cast overhead. |
| JSON insert cast returns null | Active | 280,51 μs | N/A | - | - | - | Alias benchmark for the JSON insert/cast flow when the provider returns null. |
| JSON missing path read | Active | 268,64 μs | N/A | - | - | - | Path-oriented JSON extraction when the target path is absent. |
| JSON missing path returns null | Deprecated | 290,58 μs | N/A | - | - | - | Alias benchmark for a missing JSON path that returns null. |
| JSON_MODIFY replace | Active | 4,05 μs | N/A | - | - | - | Replace a nested JSON value with JSON_MODIFY. |
| JSON path read | Active | 266,18 μs | 848,53 μs | 582,35 μs | 68,63% | :white_check_mark: | Path-oriented JSON extraction with nested traversal. |
| JSON_QUERY root fragment | Active | 5,68 μs | N/A | - | - | - | Read a raw root fragment with JSON_QUERY. |
| JSON scalar read | Active | 267,70 μs | 992,88 μs | 725,18 μs | 73,04% | :white_check_mark: | JSON_VALUE / JSON_EXTRACT / operator-based scalar access. |
| JSON tree structure | Active | 5,18 μs | N/A | - | - | - | Read rows from json_tree over JSON. |
| JSON typed field matrix | Active | 2.004,74 μs | 63.035,50 μs | 61.030,76 μs | 96,82% | :white_check_mark: | Large projection query over JSON profile columns and typed fields. |
| OPENJSON array | Active | 4,98 μs | N/A | - | - | - | Read rows from OPENJSON over a JSON array. |
| Parse JSON extract | Active | N/A | N/A | - | - | - | Parser benchmark for JSON path extraction expressions. |
| **Setup** |  |  |  |  |  |  |  |
| Create schema | Active | 267,33 μs | 52.498,30 μs | 52.230,98 μs | 99,49% | :white_check_mark: |  |
| Create table | Active | 295,55 μs | 47.622,93 μs | 47.327,38 μs | 99,38% | :white_check_mark: | Create the benchmark users table. |
| Create table with FK | Active | 412,73 μs | 106.269,34 μs | 105.856,62 μs | 99,61% | :white_check_mark: | Create the benchmark users and orders tables with a foreign-key relationship. |
| Create table with FK insert | Active | 352,58 μs | 109.592,81 μs | 109.240,24 μs | 99,68% | :white_check_mark: | Create the foreign-key tables and insert a referenced row. |
| Drop table | Active | 302,83 μs | 43.945,42 μs | 43.642,60 μs | 99,31% | :white_check_mark: | Drop the benchmark users table created by the DDL workflow. |
| Insert in table with FK | Deprecated | 473,36 μs | N/A | - | - | - | Alias benchmark for the foreign-key table insert flow. |
| **Temporal** |  |  |  |  |  |  |  |
| Date scalar | Active | 143,94 μs | 1.356,00 μs | 1.212,06 μs | 89,38% | :white_check_mark: |  |
| Scalar temporal matrix | Active | 527,54 μs | N/A | - | - | - | Composite benchmark for date scalar, current timestamp, DATEADD, and current-time predicate/order flows. |
| Temporal arithmetic matrix | Active | 2.117,71 μs | 62.240,61 μs | 60.122,90 μs | 96,6% | :white_check_mark: | Large projection query over temporal arithmetic and fallback logic. |
| Temporal comparison matrix | Active | 1.880,00 μs | 63.271,54 μs | 61.391,54 μs | 97,03% | :white_check_mark: | Large projection query over temporal comparisons and fallback logic. |
| Temporal current timestamp | Active | 138,78 μs | 983,48 μs | 844,71 μs | 85,89% | :white_check_mark: | CURRENT_TIMESTAMP / NOW / GETDATE / SYSTIMESTAMP benchmark. |
| Temporal DATEADD | Active | 262,06 μs | 889,40 μs | 627,34 μs | 70,54% | :white_check_mark: | DATEADD / DATE_ADD / TIMESTAMPADD cross-dialect benchmark. |
| Temporal DATEDIFF_BIG | Active | 4,54 μs | N/A | - | - | - | DATEDIFF_BIG benchmark for large-span differences. |
| Temporal DATETRUNC | Active | 5,49 μs | N/A | - | - | - | DATETRUNC benchmark for SQL Server-compatible providers. |
| Temporal EOMONTH | Active | 5,28 μs | N/A | - | - | - | EOMONTH benchmark for month-end calculation. |
| Temporal field matrix | Active | 1.405,28 μs | 64.823,68 μs | 63.418,41 μs | 97,83% | :white_check_mark: | Large projection query over temporal columns and typed fields. |
| Temporal FROMPARTS | Active | 5,80 μs | N/A | - | - | - | DATEFROMPARTS, DATETIMEFROMPARTS, and related constructor benchmark. |
| Temporal NOW in ORDER BY | Active | 302,42 μs | 1.265,54 μs | 963,12 μs | 76,1% | :white_check_mark: | Sort/order benchmark involving current time expressions. |
| Temporal NOW in WHERE | Active | 144,94 μs | 1.150,24 μs | 1.005,30 μs | 87,4% | :white_check_mark: | Predicate evaluation with current time function. |
| Temporal time zone offset | Active | 5,43 μs | N/A | - | - | - | DATEPART, DATENAME, TODATETIMEOFFSET, and SWITCHOFFSET benchmark. |
| **Transactions** |  |  |  |  |  |  |  |
| Nested savepoint flow | Active | 929,92 μs | 64.155,80 μs | 63.225,88 μs | 98,55% | :white_check_mark: | Benchmark for nested savepoint orchestration in realistic transactional flows. |
| Parameter transaction commit | Active | 2.237,30 μs | 63.466,33 μs | 61.229,02 μs | 96,47% | :white_check_mark: | Commit typed parameter inserts inside a transaction. |
| Parameter transaction rollback | Active | 912,13 μs | 62.418,62 μs | 61.506,50 μs | 98,54% | :white_check_mark: | Roll back typed parameter inserts inside a transaction. |
| Release savepoint | Active | 72,58 μs | 3.238,98 μs | 3.166,40 μs | 97,76% | :white_check_mark: | Benchmark for RELEASE SAVEPOINT handling. |
| Rollback to savepoint | Active | 892,04 μs | 61.510,70 μs | 60.618,66 μs | 98,55% | :white_check_mark: | Benchmark for rollback-to-savepoint and snapshot restoration. |
| Savepoint create | Active | 57,88 μs | 2.229,42 μs | 2.171,54 μs | 97,4% | :white_check_mark: | Benchmark for SAVEPOINT creation cost and transaction state tracking. |
| Transactional update/delete commit | Active | 1.126,47 μs | 67.936,41 μs | 66.809,94 μs | 98,34% | :white_check_mark: | Commit an update/delete workflow inside one transaction. |
| Transaction commit | Active | 825,68 μs | 60.909,90 μs | 60.084,22 μs | 98,64% | :white_check_mark: |  |
| Transaction rollback | Active | 878,59 μs | 54.884,28 μs | 54.005,69 μs | 98,4% | :white_check_mark: |  |

Source files:
- ./../../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.MariaDb_DbSqlLikeMem_Benchmarks-report.html
- ./../../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.MariaDb_Testcontainers_Benchmarks-report.html

## SQL Server

| Feature | Status | DbSqlLikeMem | Testcontainers | Diff | Percent | Result | Description |
|---|:---:|---:|---:|---:|---:|:---:|:---:|
| **AdvancedQuery** |  |  |  |  |  |  |  |
| Apply temporal composite | Active | 1.243,60 μs | N/A | - | - | - | Composite benchmark that combines CROSS APPLY, OUTER APPLY, and temporal joins. |
| Apply window temporal composite | Active | 1.481,90 μs | N/A | - | - | - | Composite benchmark that combines CROSS APPLY, OUTER APPLY, and window-temporal joins. |
| Batch returning insert | Deprecated | N/A | N/A | - | - | - | Alias benchmark for the batch insert returning flow. |
| BETWEEN predicate | Active | 355,23 μs | N/A | - | - | - | BETWEEN predicate benchmark over the seeded users table. |
| Cross apply projection | Active | 507,93 μs | 1.800,41 μs | 1.292,49 μs | 71,79% | :white_check_mark: | Complex query benchmark using CROSS APPLY or LATERAL semantics. |
| CTE materialized hint | Active | 6,35 μs | N/A | - | - | - | CTE query that uses a MATERIALIZED hint when the provider supports it. |
| CTE simple | Active | 293,96 μs | 1.654,46 μs | 1.360,50 μs | 82,23% | :white_check_mark: | Backlog benchmark for common table expressions. |
| Distinct LIKE order by ordinal matrix | Active | 415,04 μs | N/A | - | - | - | DISTINCT projection with a text filter ordered by ordinal position. |
| Distinct ON projection | Active | 6,20 μs | N/A | - | - | - | DISTINCT ON projection over users and orders. |
| Distinct order by ordinal matrix | Active | 338,25 μs | N/A | - | - | - | DISTINCT projection ordered by ordinal position. |
| Distinct projection | Active | 271,24 μs | 1.590,52 μs | 1.319,28 μs | 82,95% | :white_check_mark: | Complex query benchmark for DISTINCT projection paths. |
| Equal predicate | Active | 377,20 μs | N/A | - | - | - | Equality predicate benchmark over the seeded users table. |
| FOR JSON PATH projection | Active | 531,18 μs | N/A | - | - | - | Projection benchmark for FOR JSON PATH over the users table. |
| Greater-than-or-equal predicate | Active | 380,18 μs | N/A | - | - | - | Greater-than-or-equal predicate benchmark over the seeded users table. |
| Greater-than predicate | Active | 379,32 μs | N/A | - | - | - | Greater-than predicate benchmark over the seeded users table. |
| Group by HAVING | Active | 412,73 μs | 1.289,85 μs | 877,12 μs | 68% | :white_check_mark: | Complex query benchmark for GROUP BY ... HAVING. |
| Group by name having matrix | Active | 385,36 μs | N/A | - | - | - | Group users by Name with HAVING filtering. |
| Group by name initial matrix | Active | 691,08 μs | N/A | - | - | - | Group users by their initial letter and aggregate the counts. |
| Group by ordinal matrix | Active | 7,45 μs | N/A | - | - | - | Group users by ordinal position. |
| IN-list predicate | Active | 352,30 μs | N/A | - | - | - | IN-list predicate benchmark over the seeded users table. |
| Join cast null matrix | Active | 551,66 μs | N/A | - | - | - | Joined users-and-orders projection with casts and null handling. |
| Join cast text comparison matrix | Active | 901,24 μs | N/A | - | - | - | Joined users-and-orders projection with text casts and comparisons. |
| Join distinct case matrix | Active | 454,40 μs | N/A | - | - | - | Joined users-and-orders projection with DISTINCT counts and CASE expressions. |
| Join distinct HAVING matrix | Active | 542,25 μs | N/A | - | - | - | Joined users-and-orders projection with DISTINCT counts and HAVING filtering. |
| Join HAVING cast matrix | Active | 725,13 μs | N/A | - | - | - | Joined users-and-orders projection with HAVING filters and casts. |
| Join length numeric matrix | Active | 780,00 μs | N/A | - | - | - | Joined users-and-orders projection with text-length and numeric comparisons. |
| Join null aggregate matrix | Active | 590,65 μs | N/A | - | - | - | Joined users-and-orders projection with null-handling aggregates. |
| Join temporal matrix | Active | 664,08 μs | N/A | - | - | - | Joined temporal comparison matrix. |
| Join text case length matrix | Active | 502,33 μs | N/A | - | - | - | Joined users-and-orders projection with text-case, length, and aggregate comparisons. |
| Join typed expression matrix | Active | 838,93 μs | N/A | - | - | - | Joined users-and-orders projection with typed expressions and aggregates. |
| Join window aggregate temporal matrix | Active | 940,35 μs | N/A | - | - | - | Joined window, aggregate, and temporal matrix. |
| Join window matrix | Active | 528,34 μs | N/A | - | - | - | Joined window-function matrix. |
| Join window temporal matrix | Active | 817,47 μs | N/A | - | - | - | Joined window-function matrix with temporal comparisons. |
| Less-than-or-equal predicate | Active | 372,74 μs | N/A | - | - | - | Less-than-or-equal predicate benchmark over the seeded users table. |
| Less-than predicate | Active | 365,94 μs | N/A | - | - | - | Less-than predicate benchmark over the seeded users table. |
| LIKE predicate | Active | 1.322,48 μs | N/A | - | - | - | LIKE predicate benchmark over the seeded users table. |
| Merge basic | Deprecated | N/A | 57.719,60 μs | - | - | - | Provider-specific alias for the upsert path. |
| Merge insert then update | Active | N/A | N/A | - | - | - | Insert a row with merge and then update the same row with a second merge. |
| Multi-join aggregate | Active | 620,22 μs | 1.407,76 μs | 787,54 μs | 55,94% | :white_check_mark: | Complex query benchmark for repeated joins with aggregate cardinality. |
| Name pagination matrix | Active | 417,32 μs | N/A | - | - | - | Paginate a seeded users table ordered by Name. |
| Not equal predicate | Active | 392,86 μs | N/A | - | - | - | Not-equal predicate benchmark over the seeded users table. |
| NOT IN subquery NULL | Active | 531,68 μs | N/A | - | - | - | NOT IN subquery benchmark with a NULL branch. |
| NOT LIKE predicate | Active | 1.298,34 μs | N/A | - | - | - | NOT LIKE predicate benchmark over the seeded users table. |
| Order by Name descending matrix | Active | 366,93 μs | N/A | - | - | - | Order the seeded users table by Name in descending order. |
| Order by Name matrix | Active | 292,10 μs | N/A | - | - | - | Order the seeded users table by Name. |
| Order by ordinal matrix | Active | 355,40 μs | N/A | - | - | - | Order the seeded users table by ordinal position. |
| Outer apply projection | Active | 528,96 μs | 1.356,44 μs | 827,48 μs | 61% | :white_check_mark: | Complex query benchmark using OUTER APPLY or LEFT LATERAL semantics. |
| Paged name projection | Active | 355,20 μs | 2.218,06 μs | 1.862,86 μs | 83,99% | :white_check_mark: | Complex query benchmark for ordered pagination across dialects. |
| Parse auto-dialect TOP/LIMIT/FETCH | Active | N/A | N/A | - | - | - | Parser benchmark for automatic pagination dialect adaptation. |
| Parse complex join | Active | N/A | N/A | - | - | - | Parser-focused benchmark for larger join trees and predicates. |
| Parse insert returning | Active | N/A | N/A | - | - | - | Parser benchmark for INSERT ... RETURNING flows. |
| Parse on conflict do update | Active | N/A | N/A | - | - | - | Parser benchmark for PostgreSQL/SQLite style UPSERT syntax handling. |
| Parse simple select | Active | N/A | N/A | - | - | - | Parser-focused benchmark to isolate simple SELECT parsing cost. |
| Partition pruning select | Active | 349,52 μs | 1.415,34 μs | 1.065,82 μs | 75,3% | :white_check_mark: | Backlog benchmark for partition-pruned read paths. |
| Pivot count | Active | 1.924,40 μs | 1.379,75 μs | -544,65 μs | -39,47% | :x: | Backlog benchmark for PIVOT/UNPIVOT style transformation. |
| Relational composite | Active | 5.203,78 μs | N/A | - | - | - | Composite benchmark that chains the core relational query flows. |
| Returning insert | Active | N/A | 34.425,23 μs | - | - | - | MariaDB-specific INSERT RETURNING benchmark; other providers fall back to a plain insert path. |
| Returning update | Deprecated | N/A | 63.385,96 μs | - | - | - | Provider-specific alias for a plain update/readback path when RETURNING or OUTPUT is unavailable. |
| Apply projection | Active | 576,05 μs | N/A | - | - | - | Combined CROSS APPLY and OUTER APPLY projection benchmark. |
| Select BETWEEN LIKE ORDER BY | Active | 1.302,66 μs | 1.380,10 μs | 77,44 μs | 5,61% | :white_check_mark: | Combined predicate and ordering benchmark using BETWEEN, LIKE, and ORDER BY. |
| Select correlated count | Active | 570,03 μs | 1.374,44 μs | 804,42 μs | 58,53% | :white_check_mark: | Complex query benchmark using a correlated COUNT subquery in a predicate. |
| Select EXISTS predicate | Active | 443,35 μs | 1.092,09 μs | 648,74 μs | 59,4% | :white_check_mark: | Complex query benchmark using EXISTS with a correlated subquery. |
| Select IN subquery | Active | 439,90 μs | 1.526,42 μs | 1.086,52 μs | 71,18% | :white_check_mark: | Complex query benchmark using an IN sub-select predicate. |
| Select LEFT JOIN anti-join | Active | 370,54 μs | 1.325,53 μs | 954,99 μs | 72,05% | :white_check_mark: | Complex query benchmark using LEFT JOIN ... IS NULL anti-join semantics. |
| Select NOT EXISTS predicate | Active | 474,70 μs | 1.334,68 μs | 859,97 μs | 64,43% | :white_check_mark: | Complex query benchmark using NOT EXISTS with a correlated subquery. |
| Select NOT IN subquery | Active | 420,23 μs | 1.304,52 μs | 884,30 μs | 67,79% | :white_check_mark: | Complex query benchmark using a NOT IN sub-select predicate. |
| Range and pivot | Active | 2.712,70 μs | N/A | - | - | - | Combined range filtering and pivot-style aggregation benchmark. |
| Select scalar CASE matrix | Active | 469,25 μs | 1.606,20 μs | 1.136,95 μs | 70,79% | :white_check_mark: | Complex query benchmark combining scalar subqueries and CASE expressions. |
| Select scalar subquery | Active | 366,52 μs | 1.324,25 μs | 957,73 μs | 72,32% | :white_check_mark: | Complex query benchmark using a scalar sub-select. |
| Scalar subquery CASE matrix | Active | 447,08 μs | N/A | - | - | - | Scalar subquery CASE matrix benchmark. |
| Window functions | Active | 582,02 μs | N/A | - | - | - | Combined row-number, lag, and lead benchmark. |
| STRING_SPLIT projection | Active | 451,94 μs | N/A | - | - | - | Projection benchmark for STRING_SPLIT over a user email column. |
| UNION ALL projection | Active | 362,64 μs | 1.616,21 μs | 1.253,57 μs | 77,56% | :white_check_mark: | Complex query benchmark for UNION ALL over compatible projections. |
| UNION projection | Active | 356,64 μs | 1.181,70 μs | 825,06 μs | 69,82% | :white_check_mark: | Complex query benchmark for UNION over compatible projections. |
| Upsert insert then update | Active | N/A | N/A | - | - | - | Insert a row with upsert and then update the same row with a second upsert. |
| Window FIRST_VALUE and LAST_VALUE | Active | 540,12 μs | 1.306,30 μs | 766,18 μs | 58,65% | :white_check_mark: | Backlog benchmark for first/last value window functions. |
| Window LAG | Active | 411,15 μs | 1.385,96 μs | 974,81 μs | 70,33% | :white_check_mark: | Backlog benchmark for LAG/analytic window processing. |
| Window LEAD | Active | 316,35 μs | 1.225,20 μs | 908,85 μs | 74,18% | :white_check_mark: | Backlog benchmark for LEAD/analytic window processing. |
| Window NTH_VALUE | Active | 2,94 μs | 219,32 μs | 216,38 μs | 98,66% | :white_check_mark: | Backlog benchmark for NTH_VALUE window function. |
| Window NTILE | Active | 371,85 μs | 1.844,08 μs | 1.472,23 μs | 79,84% | :white_check_mark: | Backlog benchmark for NTILE distribution windows. |
| Window PERCENT_RANK and CUME_DIST | Active | 469,93 μs | 2.038,40 μs | 1.568,48 μs | 76,95% | :white_check_mark: | Backlog benchmark for percentile distribution windows. |
| Window RANK and DENSE_RANK | Active | 502,28 μs | 1.343,25 μs | 840,98 μs | 62,61% | :white_check_mark: | Backlog benchmark for ranking window functions. |
| Window ROW_NUMBER | Active | 332,52 μs | 1.276,34 μs | 943,82 μs | 73,95% | :white_check_mark: | Backlog benchmark for ROW_NUMBER window function. |
| **Batch** |  |  |  |  |  |  |  |
| Batch insert 10 | Active | 788,00 μs | 33.482,78 μs | 32.694,78 μs | 97,65% | :white_check_mark: | Multi-statement / runner-oriented batch insert scenario. |
| Batch insert 100 | Active | 1.836,42 μs | 52.406,39 μs | 50.569,97 μs | 96,5% | :white_check_mark: | Multi-statement / runner-oriented batch insert 100 scenario. |
| Batch mixed read/write | Active | 1.292,54 μs | 48.404,40 μs | 47.111,86 μs | 97,33% | :white_check_mark: | Mixed DML and query batch flow closer to real application scripts. |
| Batch non-query | Active | 818,26 μs | 52.018,50 μs | 51.200,24 μs | 98,43% | :white_check_mark: | Benchmark for pure non-query batch execution. |
| Batch reader multi-result | Active | 1.091,48 μs | 51.138,58 μs | 50.047,10 μs | 97,87% | :white_check_mark: | ExecuteReader and multi-result batch flow. |
| Batch row count in batch | Deprecated | 600,03 μs | N/A | - | - | - | Alias benchmark for the batched row-count flow. |
| Batch scalar | Active | 1.186,83 μs | 47.942,84 μs | 46.756,02 μs | 97,52% | :white_check_mark: | Multi-statement scalar pipeline benchmark. |
| Batch transaction control | Active | 678,24 μs | 32.926,30 μs | 32.248,06 μs | 97,94% | :white_check_mark: | Batch flow with BEGIN/COMMIT/ROLLBACK or equivalent transaction control. |
| Insert batch 10 | Active | 1.430,60 μs | 98.721,06 μs | 97.290,46 μs | 98,55% | :white_check_mark: | New benchmark for smaller batch size to complement InsertBatch100. |
| Insert batch 100 | Active | 5.006,58 μs | 882.177,39 μs | 877.170,81 μs | 99,43% | :white_check_mark: |  |
| Insert batch 100 parallel | Active | 6.396,99 μs | 390.439,47 μs | 384.042,48 μs | 98,36% | :white_check_mark: | Priority benchmark to measure concurrent batch insert throughput. |
| Parse multi-statement batch | Active | N/A | N/A | - | - | - | Parser benchmark for multi-statement scripts and batch splitting. |
| Row count in batch | Active | 654,74 μs | 33.892,63 μs | 33.237,89 μs | 98,07% | :white_check_mark: | Rowcount tracking across batch statements. |
| **Core** |  |  |  |  |  |  |  |
| All rows count | Active | 444,03 μs | N/A | - | - | - | Count the rows returned by a select over the seeded users table. |
| All rows snapshot | Active | 471,10 μs | N/A | - | - | - | Capture the ordered Name snapshot returned by a select over the seeded users table. |
| Check constraints invalid insert | Active | 809,18 μs | N/A | - | - | - | Attempt an insert that violates a CHECK constraint. |
| Check constraints invalid update | Active | 1.519,16 μs | N/A | - | - | - | Attempt an update that violates a CHECK constraint. |
| Check constraints valid insert | Active | 1.285,76 μs | N/A | - | - | - | Insert a row that satisfies the configured CHECK constraints. |
| Connection open | Active | 57,80 μs | 17.239,96 μs | 17.182,16 μs | 99,66% | :white_check_mark: |  |
| Delete by PK | Active | 1.076,80 μs | 62.403,50 μs | 61.326,70 μs | 98,27% | :white_check_mark: |  |
| Insert custom start id | Active | 1.399,26 μs | 57.660,70 μs | 56.261,44 μs | 97,57% | :white_check_mark: | Insert rows starting from a custom id. |
| Insert default columns | Active | 1.354,14 μs | N/A | - | - | - | Insert a row while omitting the default-backed columns. |
| Insert NOT NULL without default | Active | 489,70 μs | N/A | - | - | - | Attempt an insert that omits a required NOT NULL column. |
| Insert nullable columns | Active | 1.212,15 μs | N/A | - | - | - | Insert a row while omitting nullable columns. |
| Insert single row | Active | 991,40 μs | 33.394,25 μs | 32.402,85 μs | 97,03% | :white_check_mark: |  |
| Parameter date and currency matrix | Active | 1.118,58 μs | 24.997,40 μs | 23.878,83 μs | 95,53% | :white_check_mark: | Benchmark for typed parameter projection across date and currency values. |
| Parameter insert null round trip | Active | 1.648,35 μs | N/A | - | - | - | Benchmark for inserting nullable typed parameters and reading them back. |
| Parameter insert round trip | Active | 2.026,98 μs | N/A | - | - | - | Benchmark for inserting rows with typed parameters and reading them back. |
| Parameter insert single | Active | 1.517,97 μs | 50.115,81 μs | 48.597,84 μs | 96,97% | :white_check_mark: | Benchmark for binding parameters in a single-row INSERT. |
| Parameter projection | Active | 1.008,95 μs | 56.799,81 μs | 55.790,86 μs | 98,22% | :white_check_mark: | Benchmark for binding a broad set of parameter types in a scalar projection. |
| Parameter round trip matrix | Active | 1.684,60 μs | 45.182,12 μs | 43.497,52 μs | 96,27% | :white_check_mark: | Benchmark for a typed insert/select round trip over user columns. |
| Parameter select by id | Active | 352,20 μs | 1.802,70 μs | 1.450,50 μs | 80,46% | :white_check_mark: | Benchmark for a parameterized lookup by id over a seeded users table. |
| Parameter select by name | Active | 408,58 μs | 1.440,03 μs | 1.031,45 μs | 71,63% | :white_check_mark: | Benchmark for a parameterized lookup by name over a seeded users table. |
| Parameter type matrix | Active | 1.192,08 μs | 27.223,91 μs | 26.031,83 μs | 95,62% | :white_check_mark: | Benchmark for typed parameter projection across text, numeric, temporal, GUID, and binary values. |
| Parameter update/delete round trip | Active | 1.164,95 μs | N/A | - | - | - | Parameterized update and delete round trip over the users table. |
| Row count after insert | Active | 504,40 μs | 27.198,20 μs | 26.693,80 μs | 98,15% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-insert tracking. |
| Row count after select | Active | 226,18 μs | 1.528,08 μs | 1.301,90 μs | 85,2% | :white_check_mark: | FOUND_ROWS()/rowcount-style post-select tracking. |
| Row count after update | Active | 674,60 μs | 53.416,21 μs | 52.741,61 μs | 98,74% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-update tracking. |
| Select by PK | Active | 311,36 μs | 1.514,54 μs | 1.203,18 μs | 79,44% | :white_check_mark: |  |
| Select join | Active | 402,15 μs | 1.371,28 μs | 969,13 μs | 70,67% | :white_check_mark: |  |
| Join count | Active | 401,70 μs | N/A | - | - | - | Count the joined rows returned by the users and orders join. |
| Sequence CASE/WHERE matrix | Active | 483,56 μs | N/A | - | - | - | Evaluate sequence values inside CASE and WHERE predicates. |
| Sequence current value | Active | 319,15 μs | N/A | - | - | - | Read the current value from a database sequence after consumption. |
| Sequence expression filter | Active | 1.397,13 μs | N/A | - | - | - | Use a sequence expression inside a filtered query. |
| Sequence insert expression | Active | 1.480,06 μs | N/A | - | - | - | Insert rows using a sequence expression inside VALUES. |
| Sequence insert round-trip | Active | 1.717,41 μs | N/A | - | - | - | Insert rows using sequence-generated keys and read them back. |
| Sequence join aggregate | Active | 2.539,98 μs | N/A | - | - | - | Join sequence-driven rows and aggregate the results. |
| Sequence next value | Active | 286,46 μs | 32.477,30 μs | 32.190,84 μs | 99,12% | :white_check_mark: |  |
| Sequence select projection | Active | 288,42 μs | N/A | - | - | - | Project the next sequence value in a SELECT query. |
| Sequence temporal matrix | Active | 809,24 μs | N/A | - | - | - | Combine sequence values with temporal expressions. |
| Stored procedure call | Active | 353,93 μs | 2,60 μs | -351,33 μs | -13512,5% | :x: | Benchmark for calling a registered stored procedure in the mock runtime. |
| Typed field and function blend | Active | 3.438,10 μs | 99.159,53 μs | 95.721,42 μs | 96,53% | :white_check_mark: | Typed inserts followed by common scalar functions over numeric, text, and temporal columns. |
| Typed field calculation matrix | Active | 1.666,93 μs | 53.989,00 μs | 52.322,08 μs | 96,91% | :white_check_mark: | Large projection query over typed columns with casts, arithmetic, and predicates. |
| Typed field cast calculation matrix | Active | 1.719,35 μs | 54.823,02 μs | 53.103,67 μs | 96,86% | :white_check_mark: | Typed inserts followed by casts, arithmetic, and boolean-style calculations. |
| Typed field compound predicate matrix | Active | 1.561,98 μs | 80.741,02 μs | 79.179,04 μs | 98,07% | :white_check_mark: | Typed inserts followed by a compound predicate count over text and null checks. |
| Typed field function matrix | Active | 1.827,72 μs | 52.546,72 μs | 50.719,00 μs | 96,52% | :white_check_mark: | Large projection query over typed columns with common SQL functions. |
| Typed field null comparison matrix | Active | 1.677,48 μs | 52.720,11 μs | 51.042,64 μs | 96,82% | :white_check_mark: | Typed inserts followed by null-handling and comparison predicates. |
| Typed field predicate matrix | Active | 1.514,77 μs | 61.945,88 μs | 60.431,11 μs | 97,55% | :white_check_mark: | Typed inserts followed by LIKE, BETWEEN, and null predicates. |
| Typed field storage matrix | Active | 2.064,48 μs | 60.334,20 μs | 58.269,72 μs | 96,58% | :white_check_mark: | Insert and read back a wide typed column matrix with boundary values. |
| Typed field text case matrix | Active | 1.849,01 μs | 63.893,72 μs | 62.044,71 μs | 97,11% | :white_check_mark: | Typed inserts followed by case conversion, trimming, and text predicates. |
| Typed field text length matrix | Active | 1.892,46 μs | 61.287,62 μs | 59.395,16 μs | 96,91% | :white_check_mark: | Typed inserts followed by text length, trim, and comparison projections. |
| Update by PK | Active | 1.356,91 μs | 64.125,38 μs | 62.768,47 μs | 97,88% | :white_check_mark: |  |
| Update/delete round trip | Active | 1.210,58 μs | 66.993,10 μs | 65.782,52 μs | 98,19% | :white_check_mark: | Update one row and delete another row in a single benchmark flow. |
| Upsert | Active | 1.315,48 μs | 64.327,23 μs | 63.011,75 μs | 97,96% | :white_check_mark: |  |
| **Dialect** |  |  |  |  |  |  |  |
| APPROX_COUNT_DISTINCT | Active | 274,75 μs | N/A | - | - | - | Benchmark for APPROX_COUNT_DISTINCT. |
| Compression | Active | 489,83 μs | N/A | - | - | - | Benchmark for COMPRESS and DECOMPRESS. |
| DB2 alias math | Active | 7,63 μs | N/A | - | - | - | Benchmark for ABSVAL, MOD, TRUNC, and TRUNCATE. |
| Execute block SQLSTATE 23000 | Active | N/A | N/A | - | - | - | Firebird EXECUTE BLOCK benchmark that traps SQLSTATE 23000. |
| Firebird alias math | Active | 7,98 μs | N/A | - | - | - | Benchmark for ABSVAL, BIN, COSH, SINH, TANH, and TRUNC. |
| FORMAT | Active | 283,55 μs | N/A | - | - | - | Benchmark for FORMAT. |
| FORMATMESSAGE | Active | 289,83 μs | N/A | - | - | - | Benchmark for FORMATMESSAGE. |
| Greatest/least/mod | Active | 8,30 μs | N/A | - | - | - | Benchmark for GREATEST, LEAST, and MOD. |
| ISJSON | Active | 295,44 μs | N/A | - | - | - | Benchmark for ISJSON. |
| Math COT | Active | 292,62 μs | N/A | - | - | - | Benchmark for COT and related inverse-trigonometric math. |
| Math functions | Active | 941,72 μs | N/A | - | - | - | Benchmark for ABS, CEIL/CEILING, DEGREES, FLOOR, LN/LOG10, POWER, RADIANS, ROUND, SIGN, SQRT, and SQUARE. |
| Math LOG2 | Active | 7,63 μs | N/A | - | - | - | Benchmark for LOG2. |
| Math LOG base | Active | 328,50 μs | N/A | - | - | - | Benchmark for an explicit-base LOG function. |
| Math PI | Active | 266,38 μs | N/A | - | - | - | Benchmark for PI. |
| Math RAND | Active | 307,48 μs | N/A | - | - | - | Benchmark for RAND. |
| Math remainder | Active | 8,85 μs | N/A | - | - | - | Benchmark for REMAINDER or MOD-style math operations. |
| Math transcendental functions | Active | 643,10 μs | N/A | - | - | - | Benchmark for ACOS, ASIN, ATAN, ATAN2, COS, EXP, SIN, and TAN. |
| Math TRUNC | Active | 8,70 μs | N/A | - | - | - | Benchmark for TRUNC and optional scale variants. |
| MySQL utility math | Active | 7,58 μs | N/A | - | - | - | Benchmark for BIN, GREATEST, LEAST, LOG2, MOD, POW, and TRUNCATE. |
| Parse family | Active | 589,82 μs | N/A | - | - | - | Benchmark for PARSE, TRY_CONVERT, and TRY_PARSE. |
| Parse string aggregate within group | Active | N/A | N/A | - | - | - | Parser benchmark for ordered-set aggregate syntax. |
| Percentile aggregate functions | Active | 424,10 μs | N/A | - | - | - | Benchmark for PERCENTILE_CONT and PERCENTILE_DISC. |
| SCOPE_IDENTITY | Active | 381,43 μs | N/A | - | - | - | Benchmark for SCOPE_IDENTITY. |
| SOUNDEX | Active | 343,51 μs | N/A | - | - | - | Benchmark for SOUNDEX and DIFFERENCE. |
| SQL Server aggregate functions | Active | 784,15 μs | N/A | - | - | - | Benchmark for SQL Server aggregate scalar functions. |
| SQL Server context functions | Active | 371,68 μs | N/A | - | - | - | Benchmark for SQL Server context scalar functions. |
| SQL Server metadata functions | Active | 286,14 μs | N/A | - | - | - | Benchmark for SQL Server metadata scalar functions. |
| SQL Server session functions | Active | 910,53 μs | N/A | - | - | - | Benchmark for SQL Server session scalar functions. |
| SQL Server special functions | Active | 527,30 μs | N/A | - | - | - | Benchmark for SQL Server special scalar functions. |
| SQL Server system functions | Active | 284,84 μs | N/A | - | - | - | Benchmark for SQL Server system scalar functions. |
| SQL Server transaction state functions | Active | 330,30 μs | N/A | - | - | - | Benchmark for SQL Server transaction-state scalar functions. |
| String aggregate | Active | 293,18 μs | 1.232,38 μs | 939,21 μs | 76,21% | :white_check_mark: |  |
| String aggregate custom separator | Active | 407,26 μs | 1.349,62 μs | 942,36 μs | 69,82% | :white_check_mark: | Aggregate concatenation with custom separator benchmark. |
| String aggregate distinct | Active | 432,07 μs | 1.321,24 μs | 889,17 μs | 67,3% | :white_check_mark: | DISTINCT aggregate concatenation benchmark. |
| String aggregate group case matrix | Active | 488,13 μs | N/A | - | - | - | Grouped string aggregation matrix with CASE and COALESCE. |
| String aggregate large group | Active | 398,92 μs | 2.150,12 μs | 1.751,20 μs | 81,45% | :white_check_mark: | Large-group concatenation benchmark to stress aggregation engine. |
| String aggregate ordered | Active | 393,44 μs | 1.267,21 μs | 873,77 μs | 68,95% | :white_check_mark: | Ordered STRING_AGG / GROUP_CONCAT / LISTAGG benchmark. |
| String aggregate summary matrix | Active | 663,54 μs | N/A | - | - | - | Summary matrix combining ordered concatenation and row-count checks. |
| String aggregation group case matrix | Active | 520,95 μs | N/A | - | - | - | Alias benchmark for the grouped string aggregation matrix. |
| String aggregation summary matrix | Deprecated | 613,40 μs | N/A | - | - | - | Alias benchmark for the string aggregation summary matrix. |
| String aggregation variants | Active | 862,48 μs | N/A | - | - | - | Composite benchmark for the plain, ordered, distinct, custom-separator, and large-group string aggregation flows. |
| String basic functions | Active | 405,58 μs | N/A | - | - | - | Benchmark for LEN, LTRIM, RTRIM, and UNICODE. |
| STRING_ESCAPE | Active | 303,78 μs | N/A | - | - | - | Benchmark for STRING_ESCAPE. |
| SQL Server string metadata functions | Active | 439,98 μs | N/A | - | - | - | Benchmark for PARSENAME, QUOTENAME, and STR. |
| SQL Server string utility functions | Active | 761,57 μs | N/A | - | - | - | Benchmark for ASCII, CHARINDEX, BINARY_CHECKSUM, CHECKSUM, REPLICATE, REVERSE, SPACE, and STUFF. |
| TRANSLATE | Active | 301,74 μs | N/A | - | - | - | Benchmark for TRANSLATE. |
| **Json** |  |  |  |  |  |  |  |
| JSON each from array | Active | 7,12 μs | N/A | - | - | - | Read rows from json_each over a JSON array. |
| JSON each from object | Active | 7,88 μs | N/A | - | - | - | Read rows from json_each over a JSON object. |
| JSON insert cast | Active | 175,65 μs | 2.356,07 μs | 2.180,42 μs | 92,54% | :white_check_mark: | JSON insert/extract flow including type coercion and cast overhead. |
| JSON insert cast returns null | Active | 172,12 μs | N/A | - | - | - | Alias benchmark for the JSON insert/cast flow when the provider returns null. |
| JSON missing path read | Active | 194,70 μs | N/A | - | - | - | Path-oriented JSON extraction when the target path is absent. |
| JSON missing path returns null | Deprecated | 178,50 μs | N/A | - | - | - | Alias benchmark for a missing JSON path that returns null. |
| JSON_MODIFY replace | Active | 396,66 μs | N/A | - | - | - | Replace a nested JSON value with JSON_MODIFY. |
| JSON path read | Active | 180,30 μs | 1.753,49 μs | 1.573,19 μs | 89,72% | :white_check_mark: | Path-oriented JSON extraction with nested traversal. |
| JSON_QUERY root fragment | Active | 189,04 μs | N/A | - | - | - | Read a raw root fragment with JSON_QUERY. |
| JSON scalar read | Active | 178,88 μs | 1.571,70 μs | 1.392,83 μs | 88,62% | :white_check_mark: | JSON_VALUE / JSON_EXTRACT / operator-based scalar access. |
| JSON tree structure | Active | 6,88 μs | N/A | - | - | - | Read rows from json_tree over JSON. |
| JSON typed field matrix | Active | 2.102,38 μs | 54.810,78 μs | 52.708,40 μs | 96,16% | :white_check_mark: | Large projection query over JSON profile columns and typed fields. |
| OPENJSON array | Active | 275,60 μs | N/A | - | - | - | Read rows from OPENJSON over a JSON array. |
| Parse JSON extract | Active | N/A | N/A | - | - | - | Parser benchmark for JSON path extraction expressions. |
| **Setup** |  |  |  |  |  |  |  |
| Create schema | Active | 318,30 μs | 21.312,96 μs | 20.994,66 μs | 98,51% | :white_check_mark: |  |
| Create table | Active | 317,23 μs | 22.632,28 μs | 22.315,05 μs | 98,6% | :white_check_mark: | Create the benchmark users table. |
| Create table with FK | Active | 485,85 μs | 63.813,52 μs | 63.327,67 μs | 99,24% | :white_check_mark: | Create the benchmark users and orders tables with a foreign-key relationship. |
| Create table with FK insert | Active | 540,63 μs | 53.691,18 μs | 53.150,55 μs | 98,99% | :white_check_mark: | Create the foreign-key tables and insert a referenced row. |
| Drop table | Active | 280,85 μs | 19.327,35 μs | 19.046,50 μs | 98,55% | :white_check_mark: | Drop the benchmark users table created by the DDL workflow. |
| Insert in table with FK | Deprecated | 545,70 μs | N/A | - | - | - | Alias benchmark for the foreign-key table insert flow. |
| **Temporal** |  |  |  |  |  |  |  |
| Date scalar | Active | 156,06 μs | 1.528,94 μs | 1.372,88 μs | 89,79% | :white_check_mark: |  |
| Scalar temporal matrix | Active | 574,36 μs | N/A | - | - | - | Composite benchmark for date scalar, current timestamp, DATEADD, and current-time predicate/order flows. |
| Temporal arithmetic matrix | Active | 1.969,78 μs | 53.276,78 μs | 51.307,00 μs | 96,3% | :white_check_mark: | Large projection query over temporal arithmetic and fallback logic. |
| Temporal comparison matrix | Active | 1.819,72 μs | 51.619,63 μs | 49.799,91 μs | 96,47% | :white_check_mark: | Large projection query over temporal comparisons and fallback logic. |
| Temporal current timestamp | Active | 138,48 μs | 1.169,78 μs | 1.031,30 μs | 88,16% | :white_check_mark: | CURRENT_TIMESTAMP / NOW / GETDATE / SYSTIMESTAMP benchmark. |
| Temporal DATEADD | Active | 278,50 μs | 1.407,20 μs | 1.128,70 μs | 80,21% | :white_check_mark: | DATEADD / DATE_ADD / TIMESTAMPADD cross-dialect benchmark. |
| Temporal DATEDIFF_BIG | Active | 462,33 μs | N/A | - | - | - | DATEDIFF_BIG benchmark for large-span differences. |
| Temporal DATETRUNC | Active | 611,30 μs | N/A | - | - | - | DATETRUNC benchmark for SQL Server-compatible providers. |
| Temporal EOMONTH | Active | 237,88 μs | N/A | - | - | - | EOMONTH benchmark for month-end calculation. |
| Temporal field matrix | Active | 1.554,08 μs | 51.689,86 μs | 50.135,79 μs | 96,99% | :white_check_mark: | Large projection query over temporal columns and typed fields. |
| Temporal FROMPARTS | Active | 539,14 μs | N/A | - | - | - | DATEFROMPARTS, DATETIMEFROMPARTS, and related constructor benchmark. |
| Temporal NOW in ORDER BY | Active | 281,38 μs | 1.471,18 μs | 1.189,80 μs | 80,87% | :white_check_mark: | Sort/order benchmark involving current time expressions. |
| Temporal NOW in WHERE | Active | 160,03 μs | 1.066,55 μs | 906,53 μs | 85% | :white_check_mark: | Predicate evaluation with current time function. |
| Temporal time zone offset | Active | 806,05 μs | N/A | - | - | - | DATEPART, DATENAME, TODATETIMEOFFSET, and SWITCHOFFSET benchmark. |
| **Transactions** |  |  |  |  |  |  |  |
| Nested savepoint flow | Active | 1.194,12 μs | 39.866,60 μs | 38.672,48 μs | 97% | :white_check_mark: | Benchmark for nested savepoint orchestration in realistic transactional flows. |
| Parameter transaction commit | Active | 1.948,93 μs | 51.658,13 μs | 49.709,20 μs | 96,23% | :white_check_mark: | Commit typed parameter inserts inside a transaction. |
| Parameter transaction rollback | Active | 1.026,00 μs | 42.751,57 μs | 41.725,57 μs | 97,6% | :white_check_mark: | Roll back typed parameter inserts inside a transaction. |
| Release savepoint | Active | 6,24 μs | 2,40 μs | -3,84 μs | -160% | :x: | Benchmark for RELEASE SAVEPOINT handling. |
| Rollback to savepoint | Active | 992,10 μs | 39.612,24 μs | 38.620,14 μs | 97,5% | :white_check_mark: | Benchmark for rollback-to-savepoint and snapshot restoration. |
| Savepoint create | Active | 65,43 μs | 2.944,28 μs | 2.878,86 μs | 97,78% | :white_check_mark: | Benchmark for SAVEPOINT creation cost and transaction state tracking. |
| Transactional update/delete commit | Active | 1.213,26 μs | 67.172,34 μs | 65.959,08 μs | 98,19% | :white_check_mark: | Commit an update/delete workflow inside one transaction. |
| Transaction commit | Active | 943,53 μs | 34.880,93 μs | 33.937,40 μs | 97,3% | :white_check_mark: |  |
| Transaction rollback | Active | 925,26 μs | 27.725,40 μs | 26.800,14 μs | 96,66% | :white_check_mark: |  |

Source files:
- ./../../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.SqlServer_DbSqlLikeMem_Benchmarks-report.html
- ./../../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.SqlServer_Testcontainers_Benchmarks-report.html

## SQL Azure

| Feature | Status | DbSqlLikeMem | External | Diff | Percent | Result | Description |
|---|:---:|---:|---:|---:|---:|:---:|:---:|
| **AdvancedQuery** |  |  |  |  |  |  |  |
| Apply temporal composite | Active | 882,10 μs | N/A | - | - | - | Composite benchmark that combines CROSS APPLY, OUTER APPLY, and temporal joins. |
| Apply window temporal composite | Active | 1.203,68 μs | N/A | - | - | - | Composite benchmark that combines CROSS APPLY, OUTER APPLY, and window-temporal joins. |
| Batch returning insert | Deprecated | N/A | N/A | - | - | - | Alias benchmark for the batch insert returning flow. |
| BETWEEN predicate | Active | 239,30 μs | N/A | - | - | - | BETWEEN predicate benchmark over the seeded users table. |
| Cross apply projection | Active | 392,68 μs | N/A | - | - | - | Complex query benchmark using CROSS APPLY or LATERAL semantics. |
| CTE materialized hint | Active | 4,86 μs | N/A | - | - | - | CTE query that uses a MATERIALIZED hint when the provider supports it. |
| CTE simple | Active | 274,32 μs | N/A | - | - | - | Backlog benchmark for common table expressions. |
| Distinct LIKE order by ordinal matrix | Active | 321,98 μs | N/A | - | - | - | DISTINCT projection with a text filter ordered by ordinal position. |
| Distinct ON projection | Active | 6,06 μs | N/A | - | - | - | DISTINCT ON projection over users and orders. |
| Distinct order by ordinal matrix | Active | 290,22 μs | N/A | - | - | - | DISTINCT projection ordered by ordinal position. |
| Distinct projection | Active | 223,20 μs | N/A | - | - | - | Complex query benchmark for DISTINCT projection paths. |
| Equal predicate | Active | 289,82 μs | N/A | - | - | - | Equality predicate benchmark over the seeded users table. |
| FOR JSON PATH projection | Active | 487,70 μs | N/A | - | - | - | Projection benchmark for FOR JSON PATH over the users table. |
| Greater-than-or-equal predicate | Active | 253,12 μs | N/A | - | - | - | Greater-than-or-equal predicate benchmark over the seeded users table. |
| Greater-than predicate | Active | 269,42 μs | N/A | - | - | - | Greater-than predicate benchmark over the seeded users table. |
| Group by HAVING | Active | 318,45 μs | N/A | - | - | - | Complex query benchmark for GROUP BY ... HAVING. |
| Group by name having matrix | Active | 336,98 μs | N/A | - | - | - | Group users by Name with HAVING filtering. |
| Group by name initial matrix | Active | 731,66 μs | N/A | - | - | - | Group users by their initial letter and aggregate the counts. |
| Group by ordinal matrix | Active | 5,98 μs | N/A | - | - | - | Group users by ordinal position. |
| IN-list predicate | Active | 298,66 μs | N/A | - | - | - | IN-list predicate benchmark over the seeded users table. |
| Join cast null matrix | Active | 465,28 μs | N/A | - | - | - | Joined users-and-orders projection with casts and null handling. |
| Join cast text comparison matrix | Active | 602,48 μs | N/A | - | - | - | Joined users-and-orders projection with text casts and comparisons. |
| Join distinct case matrix | Active | 395,53 μs | N/A | - | - | - | Joined users-and-orders projection with DISTINCT counts and CASE expressions. |
| Join distinct HAVING matrix | Active | 498,95 μs | N/A | - | - | - | Joined users-and-orders projection with DISTINCT counts and HAVING filtering. |
| Join HAVING cast matrix | Active | 772,40 μs | N/A | - | - | - | Joined users-and-orders projection with HAVING filters and casts. |
| Join length numeric matrix | Active | 519,67 μs | N/A | - | - | - | Joined users-and-orders projection with text-length and numeric comparisons. |
| Join null aggregate matrix | Active | 518,03 μs | N/A | - | - | - | Joined users-and-orders projection with null-handling aggregates. |
| Join temporal matrix | Active | 560,50 μs | N/A | - | - | - | Joined temporal comparison matrix. |
| Join text case length matrix | Active | 482,30 μs | N/A | - | - | - | Joined users-and-orders projection with text-case, length, and aggregate comparisons. |
| Join typed expression matrix | Active | 632,84 μs | N/A | - | - | - | Joined users-and-orders projection with typed expressions and aggregates. |
| Join window aggregate temporal matrix | Active | 836,34 μs | N/A | - | - | - | Joined window, aggregate, and temporal matrix. |
| Join window matrix | Active | 540,63 μs | N/A | - | - | - | Joined window-function matrix. |
| Join window temporal matrix | Active | 673,02 μs | N/A | - | - | - | Joined window-function matrix with temporal comparisons. |
| Less-than-or-equal predicate | Active | 220,34 μs | N/A | - | - | - | Less-than-or-equal predicate benchmark over the seeded users table. |
| Less-than predicate | Active | 281,86 μs | N/A | - | - | - | Less-than predicate benchmark over the seeded users table. |
| LIKE predicate | Active | 1.106,10 μs | N/A | - | - | - | LIKE predicate benchmark over the seeded users table. |
| Merge basic | Deprecated | N/A | N/A | - | - | - | Provider-specific alias for the upsert path. |
| Merge insert then update | Active | N/A | N/A | - | - | - | Insert a row with merge and then update the same row with a second merge. |
| Multi-join aggregate | Active | 491,64 μs | N/A | - | - | - | Complex query benchmark for repeated joins with aggregate cardinality. |
| Name pagination matrix | Active | 367,06 μs | N/A | - | - | - | Paginate a seeded users table ordered by Name. |
| Not equal predicate | Active | 302,64 μs | N/A | - | - | - | Not-equal predicate benchmark over the seeded users table. |
| NOT IN subquery NULL | Active | 320,14 μs | N/A | - | - | - | NOT IN subquery benchmark with a NULL branch. |
| NOT LIKE predicate | Active | 1.299,58 μs | N/A | - | - | - | NOT LIKE predicate benchmark over the seeded users table. |
| Order by Name descending matrix | Active | 239,68 μs | N/A | - | - | - | Order the seeded users table by Name in descending order. |
| Order by Name matrix | Active | 241,03 μs | N/A | - | - | - | Order the seeded users table by Name. |
| Order by ordinal matrix | Active | 284,30 μs | N/A | - | - | - | Order the seeded users table by ordinal position. |
| Outer apply projection | Active | 377,03 μs | N/A | - | - | - | Complex query benchmark using OUTER APPLY or LEFT LATERAL semantics. |
| Paged name projection | Active | 275,02 μs | pending | - | - | - | Complex query benchmark for ordered pagination across dialects. |
| Parse auto-dialect TOP/LIMIT/FETCH | Active | N/A | N/A | - | - | - | Parser benchmark for automatic pagination dialect adaptation. |
| Parse complex join | Active | N/A | N/A | - | - | - | Parser-focused benchmark for larger join trees and predicates. |
| Parse insert returning | Active | N/A | N/A | - | - | - | Parser benchmark for INSERT ... RETURNING flows. |
| Parse on conflict do update | Active | N/A | N/A | - | - | - | Parser benchmark for PostgreSQL/SQLite style UPSERT syntax handling. |
| Parse simple select | Active | N/A | N/A | - | - | - | Parser-focused benchmark to isolate simple SELECT parsing cost. |
| Partition pruning select | Active | 325,42 μs | N/A | - | - | - | Backlog benchmark for partition-pruned read paths. |
| Pivot count | Active | 1.724,28 μs | N/A | - | - | - | Backlog benchmark for PIVOT/UNPIVOT style transformation. |
| Relational composite | Active | 4.307,08 μs | N/A | - | - | - | Composite benchmark that chains the core relational query flows. |
| Returning insert | Active | N/A | N/A | - | - | - | MariaDB-specific INSERT RETURNING benchmark; other providers fall back to a plain insert path. |
| Returning update | Deprecated | N/A | N/A | - | - | - | Provider-specific alias for a plain update/readback path when RETURNING or OUTPUT is unavailable. |
| Apply projection | Active | 515,70 μs | N/A | - | - | - | Combined CROSS APPLY and OUTER APPLY projection benchmark. |
| Select BETWEEN LIKE ORDER BY | Active | 1.177,43 μs | pending | - | - | - | Combined predicate and ordering benchmark using BETWEEN, LIKE, and ORDER BY. |
| Select correlated count | Active | 395,78 μs | N/A | - | - | - | Complex query benchmark using a correlated COUNT subquery in a predicate. |
| Select EXISTS predicate | Active | 330,50 μs | N/A | - | - | - | Complex query benchmark using EXISTS with a correlated subquery. |
| Select IN subquery | Active | 362,36 μs | N/A | - | - | - | Complex query benchmark using an IN sub-select predicate. |
| Select LEFT JOIN anti-join | Active | 380,18 μs | pending | - | - | - | Complex query benchmark using LEFT JOIN ... IS NULL anti-join semantics. |
| Select NOT EXISTS predicate | Active | 321,23 μs | pending | - | - | - | Complex query benchmark using NOT EXISTS with a correlated subquery. |
| Select NOT IN subquery | Active | 330,98 μs | pending | - | - | - | Complex query benchmark using a NOT IN sub-select predicate. |
| Range and pivot | Active | 2.664,08 μs | N/A | - | - | - | Combined range filtering and pivot-style aggregation benchmark. |
| Select scalar CASE matrix | Active | 436,58 μs | pending | - | - | - | Complex query benchmark combining scalar subqueries and CASE expressions. |
| Select scalar subquery | Active | 322,76 μs | N/A | - | - | - | Complex query benchmark using a scalar sub-select. |
| Scalar subquery CASE matrix | Active | 468,20 μs | N/A | - | - | - | Scalar subquery CASE matrix benchmark. |
| Window functions | Active | 396,60 μs | N/A | - | - | - | Combined row-number, lag, and lead benchmark. |
| STRING_SPLIT projection | Active | 393,88 μs | N/A | - | - | - | Projection benchmark for STRING_SPLIT over a user email column. |
| UNION ALL projection | Active | 312,13 μs | N/A | - | - | - | Complex query benchmark for UNION ALL over compatible projections. |
| UNION projection | Active | 362,48 μs | pending | - | - | - | Complex query benchmark for UNION over compatible projections. |
| Upsert insert then update | Active | N/A | N/A | - | - | - | Insert a row with upsert and then update the same row with a second upsert. |
| Window FIRST_VALUE and LAST_VALUE | Active | 361,38 μs | pending | - | - | - | Backlog benchmark for first/last value window functions. |
| Window LAG | Active | 285,71 μs | N/A | - | - | - | Backlog benchmark for LAG/analytic window processing. |
| Window LEAD | Active | 298,90 μs | pending | - | - | - | Backlog benchmark for LEAD/analytic window processing. |
| Window NTH_VALUE | Active | 2,52 μs | pending | - | - | - | Backlog benchmark for NTH_VALUE window function. |
| Window NTILE | Active | 313,14 μs | pending | - | - | - | Backlog benchmark for NTILE distribution windows. |
| Window PERCENT_RANK and CUME_DIST | Active | 427,20 μs | pending | - | - | - | Backlog benchmark for percentile distribution windows. |
| Window RANK and DENSE_RANK | Active | 357,28 μs | pending | - | - | - | Backlog benchmark for ranking window functions. |
| Window ROW_NUMBER | Active | 288,98 μs | N/A | - | - | - | Backlog benchmark for ROW_NUMBER window function. |
| **Batch** |  |  |  |  |  |  |  |
| Batch insert 10 | Active | 588,04 μs | N/A | - | - | - | Multi-statement / runner-oriented batch insert scenario. |
| Batch insert 100 | Active | 1.588,38 μs | N/A | - | - | - | Multi-statement / runner-oriented batch insert 100 scenario. |
| Batch mixed read/write | Active | 1.204,33 μs | N/A | - | - | - | Mixed DML and query batch flow closer to real application scripts. |
| Batch non-query | Active | 858,95 μs | N/A | - | - | - | Benchmark for pure non-query batch execution. |
| Batch reader multi-result | Active | 1.013,20 μs | N/A | - | - | - | ExecuteReader and multi-result batch flow. |
| Batch row count in batch | Deprecated | 567,88 μs | N/A | - | - | - | Alias benchmark for the batched row-count flow. |
| Batch scalar | Active | 1.162,12 μs | N/A | - | - | - | Multi-statement scalar pipeline benchmark. |
| Batch transaction control | Active | 585,02 μs | N/A | - | - | - | Batch flow with BEGIN/COMMIT/ROLLBACK or equivalent transaction control. |
| Insert batch 10 | Active | 1.478,84 μs | N/A | - | - | - | New benchmark for smaller batch size to complement InsertBatch100. |
| Insert batch 100 | Active | 4.714,02 μs | N/A | - | - | - |  |
| Insert batch 100 parallel | Active | 4.967,40 μs | N/A | - | - | - | Priority benchmark to measure concurrent batch insert throughput. |
| Parse multi-statement batch | Active | N/A | N/A | - | - | - | Parser benchmark for multi-statement scripts and batch splitting. |
| Row count in batch | Active | 541,48 μs | N/A | - | - | - | Rowcount tracking across batch statements. |
| **Core** |  |  |  |  |  |  |  |
| All rows count | Active | 375,23 μs | N/A | - | - | - | Count the rows returned by a select over the seeded users table. |
| All rows snapshot | Active | 379,33 μs | N/A | - | - | - | Capture the ordered Name snapshot returned by a select over the seeded users table. |
| Check constraints invalid insert | Active | 735,48 μs | N/A | - | - | - | Attempt an insert that violates a CHECK constraint. |
| Check constraints invalid update | Active | 1.353,90 μs | N/A | - | - | - | Attempt an update that violates a CHECK constraint. |
| Check constraints valid insert | Active | 985,93 μs | N/A | - | - | - | Insert a row that satisfies the configured CHECK constraints. |
| Connection open | Active | 32,58 μs | N/A | - | - | - |  |
| Delete by PK | Active | 1.121,01 μs | N/A | - | - | - |  |
| Insert custom start id | Active | 1.377,53 μs | N/A | - | - | - | Insert rows starting from a custom id. |
| Insert default columns | Active | 1.417,30 μs | N/A | - | - | - | Insert a row while omitting the default-backed columns. |
| Insert NOT NULL without default | Active | 428,83 μs | N/A | - | - | - | Attempt an insert that omits a required NOT NULL column. |
| Insert nullable columns | Active | 1.195,65 μs | N/A | - | - | - | Insert a row while omitting nullable columns. |
| Insert single row | Active | 914,30 μs | N/A | - | - | - |  |
| Parameter date and currency matrix | Active | 1.194,26 μs | N/A | - | - | - | Benchmark for typed parameter projection across date and currency values. |
| Parameter insert null round trip | Active | 1.333,58 μs | N/A | - | - | - | Benchmark for inserting nullable typed parameters and reading them back. |
| Parameter insert round trip | Active | 1.924,56 μs | N/A | - | - | - | Benchmark for inserting rows with typed parameters and reading them back. |
| Parameter insert single | Active | 1.370,01 μs | pending | - | - | - | Benchmark for binding parameters in a single-row INSERT. |
| Parameter projection | Active | 1.082,50 μs | pending | - | - | - | Benchmark for binding a broad set of parameter types in a scalar projection. |
| Parameter round trip matrix | Active | 1.539,22 μs | N/A | - | - | - | Benchmark for a typed insert/select round trip over user columns. |
| Parameter select by id | Active | 310,12 μs | N/A | - | - | - | Benchmark for a parameterized lookup by id over a seeded users table. |
| Parameter select by name | Active | 349,16 μs | N/A | - | - | - | Benchmark for a parameterized lookup by name over a seeded users table. |
| Parameter type matrix | Active | 1.259,93 μs | N/A | - | - | - | Benchmark for typed parameter projection across text, numeric, temporal, GUID, and binary values. |
| Parameter update/delete round trip | Active | 1.287,78 μs | N/A | - | - | - | Parameterized update and delete round trip over the users table. |
| Row count after insert | Active | 469,22 μs | N/A | - | - | - | ROWCOUNT/ROW_COUNT/CHANGES style post-insert tracking. |
| Row count after select | Active | 195,64 μs | N/A | - | - | - | FOUND_ROWS()/rowcount-style post-select tracking. |
| Row count after update | Active | 602,10 μs | N/A | - | - | - | ROWCOUNT/ROW_COUNT/CHANGES style post-update tracking. |
| Select by PK | Active | 215,55 μs | N/A | - | - | - |  |
| Select join | Active | 385,64 μs | N/A | - | - | - |  |
| Join count | Active | 382,85 μs | N/A | - | - | - | Count the joined rows returned by the users and orders join. |
| Sequence CASE/WHERE matrix | Active | 485,33 μs | N/A | - | - | - | Evaluate sequence values inside CASE and WHERE predicates. |
| Sequence current value | Active | 302,08 μs | N/A | - | - | - | Read the current value from a database sequence after consumption. |
| Sequence expression filter | Active | 1.200,33 μs | N/A | - | - | - | Use a sequence expression inside a filtered query. |
| Sequence insert expression | Active | 1.578,98 μs | N/A | - | - | - | Insert rows using a sequence expression inside VALUES. |
| Sequence insert round-trip | Active | 1.774,00 μs | N/A | - | - | - | Insert rows using sequence-generated keys and read them back. |
| Sequence join aggregate | Active | 2.386,16 μs | N/A | - | - | - | Join sequence-driven rows and aggregate the results. |
| Sequence next value | Active | 282,20 μs | N/A | - | - | - |  |
| Sequence select projection | Active | 246,92 μs | N/A | - | - | - | Project the next sequence value in a SELECT query. |
| Sequence temporal matrix | Active | 870,03 μs | N/A | - | - | - | Combine sequence values with temporal expressions. |
| Stored procedure call | Active | 327,35 μs | N/A | - | - | - | Benchmark for calling a registered stored procedure in the mock runtime. |
| Typed field and function blend | Active | 3.947,88 μs | N/A | - | - | - | Typed inserts followed by common scalar functions over numeric, text, and temporal columns. |
| Typed field calculation matrix | Active | 1.724,00 μs | N/A | - | - | - | Large projection query over typed columns with casts, arithmetic, and predicates. |
| Typed field cast calculation matrix | Active | 1.754,97 μs | N/A | - | - | - | Typed inserts followed by casts, arithmetic, and boolean-style calculations. |
| Typed field compound predicate matrix | Active | 1.245,68 μs | N/A | - | - | - | Typed inserts followed by a compound predicate count over text and null checks. |
| Typed field function matrix | Active | 1.907,92 μs | N/A | - | - | - | Large projection query over typed columns with common SQL functions. |
| Typed field null comparison matrix | Active | 1.554,82 μs | N/A | - | - | - | Typed inserts followed by null-handling and comparison predicates. |
| Typed field predicate matrix | Active | 1.634,88 μs | N/A | - | - | - | Typed inserts followed by LIKE, BETWEEN, and null predicates. |
| Typed field storage matrix | Active | 1.945,73 μs | N/A | - | - | - | Insert and read back a wide typed column matrix with boundary values. |
| Typed field text case matrix | Active | 1.773,74 μs | N/A | - | - | - | Typed inserts followed by case conversion, trimming, and text predicates. |
| Typed field text length matrix | Active | 1.851,28 μs | N/A | - | - | - | Typed inserts followed by text length, trim, and comparison projections. |
| Update by PK | Active | 984,38 μs | N/A | - | - | - |  |
| Update/delete round trip | Active | 1.272,10 μs | N/A | - | - | - | Update one row and delete another row in a single benchmark flow. |
| Upsert | Active | 1.022,24 μs | N/A | - | - | - |  |
| **Dialect** |  |  |  |  |  |  |  |
| APPROX_COUNT_DISTINCT | Active | 287,84 μs | N/A | - | - | - | Benchmark for APPROX_COUNT_DISTINCT. |
| Compression | Active | 441,32 μs | N/A | - | - | - | Benchmark for COMPRESS and DECOMPRESS. |
| DB2 alias math | Active | 8,28 μs | N/A | - | - | - | Benchmark for ABSVAL, MOD, TRUNC, and TRUNCATE. |
| Execute block SQLSTATE 23000 | Active | N/A | N/A | - | - | - | Firebird EXECUTE BLOCK benchmark that traps SQLSTATE 23000. |
| Firebird alias math | Active | 5,42 μs | N/A | - | - | - | Benchmark for ABSVAL, BIN, COSH, SINH, TANH, and TRUNC. |
| FORMAT | Active | 246,78 μs | N/A | - | - | - | Benchmark for FORMAT. |
| FORMATMESSAGE | Active | 268,38 μs | N/A | - | - | - | Benchmark for FORMATMESSAGE. |
| Greatest/least/mod | Active | 7,82 μs | N/A | - | - | - | Benchmark for GREATEST, LEAST, and MOD. |
| ISJSON | Active | 246,34 μs | N/A | - | - | - | Benchmark for ISJSON. |
| Math COT | Active | 276,36 μs | N/A | - | - | - | Benchmark for COT and related inverse-trigonometric math. |
| Math functions | Active | 824,30 μs | N/A | - | - | - | Benchmark for ABS, CEIL/CEILING, DEGREES, FLOOR, LN/LOG10, POWER, RADIANS, ROUND, SIGN, SQRT, and SQUARE. |
| Math LOG2 | Active | 7,66 μs | N/A | - | - | - | Benchmark for LOG2. |
| Math LOG base | Active | 247,42 μs | N/A | - | - | - | Benchmark for an explicit-base LOG function. |
| Math PI | Active | 245,98 μs | N/A | - | - | - | Benchmark for PI. |
| Math RAND | Active | 220,10 μs | N/A | - | - | - | Benchmark for RAND. |
| Math remainder | Active | 4,03 μs | N/A | - | - | - | Benchmark for REMAINDER or MOD-style math operations. |
| Math transcendental functions | Active | 569,25 μs | N/A | - | - | - | Benchmark for ACOS, ASIN, ATAN, ATAN2, COS, EXP, SIN, and TAN. |
| Math TRUNC | Active | 6,75 μs | N/A | - | - | - | Benchmark for TRUNC and optional scale variants. |
| MySQL utility math | Active | 7,98 μs | N/A | - | - | - | Benchmark for BIN, GREATEST, LEAST, LOG2, MOD, POW, and TRUNCATE. |
| Parse family | Active | 610,78 μs | N/A | - | - | - | Benchmark for PARSE, TRY_CONVERT, and TRY_PARSE. |
| Parse string aggregate within group | Active | N/A | N/A | - | - | - | Parser benchmark for ordered-set aggregate syntax. |
| Percentile aggregate functions | Active | 383,13 μs | N/A | - | - | - | Benchmark for PERCENTILE_CONT and PERCENTILE_DISC. |
| SCOPE_IDENTITY | Active | 339,76 μs | N/A | - | - | - | Benchmark for SCOPE_IDENTITY. |
| SOUNDEX | Active | 297,80 μs | N/A | - | - | - | Benchmark for SOUNDEX and DIFFERENCE. |
| SQL Server aggregate functions | Active | 730,13 μs | N/A | - | - | - | Benchmark for SQL Server aggregate scalar functions. |
| SQL Server context functions | Active | 362,24 μs | N/A | - | - | - | Benchmark for SQL Server context scalar functions. |
| SQL Server metadata functions | Active | 245,14 μs | N/A | - | - | - | Benchmark for SQL Server metadata scalar functions. |
| SQL Server session functions | Active | 810,90 μs | N/A | - | - | - | Benchmark for SQL Server session scalar functions. |
| SQL Server special functions | Active | 502,72 μs | N/A | - | - | - | Benchmark for SQL Server special scalar functions. |
| SQL Server system functions | Active | 289,44 μs | N/A | - | - | - | Benchmark for SQL Server system scalar functions. |
| SQL Server transaction state functions | Active | 325,02 μs | N/A | - | - | - | Benchmark for SQL Server transaction-state scalar functions. |
| String aggregate | Active | 262,10 μs | N/A | - | - | - |  |
| String aggregate custom separator | Active | 336,35 μs | N/A | - | - | - | Aggregate concatenation with custom separator benchmark. |
| String aggregate distinct | Active | 376,46 μs | N/A | - | - | - | DISTINCT aggregate concatenation benchmark. |
| String aggregate group case matrix | Active | 532,20 μs | N/A | - | - | - | Grouped string aggregation matrix with CASE and COALESCE. |
| String aggregate large group | Active | 380,76 μs | N/A | - | - | - | Large-group concatenation benchmark to stress aggregation engine. |
| String aggregate ordered | Active | 335,78 μs | N/A | - | - | - | Ordered STRING_AGG / GROUP_CONCAT / LISTAGG benchmark. |
| String aggregate summary matrix | Active | 543,06 μs | N/A | - | - | - | Summary matrix combining ordered concatenation and row-count checks. |
| String aggregation group case matrix | Active | 421,04 μs | N/A | - | - | - | Alias benchmark for the grouped string aggregation matrix. |
| String aggregation summary matrix | Deprecated | 627,58 μs | N/A | - | - | - | Alias benchmark for the string aggregation summary matrix. |
| String aggregation variants | Active | 871,14 μs | N/A | - | - | - | Composite benchmark for the plain, ordered, distinct, custom-separator, and large-group string aggregation flows. |
| String basic functions | Active | 441,78 μs | N/A | - | - | - | Benchmark for LEN, LTRIM, RTRIM, and UNICODE. |
| STRING_ESCAPE | Active | 246,96 μs | N/A | - | - | - | Benchmark for STRING_ESCAPE. |
| SQL Server string metadata functions | Active | 377,38 μs | N/A | - | - | - | Benchmark for PARSENAME, QUOTENAME, and STR. |
| SQL Server string utility functions | Active | 626,53 μs | N/A | - | - | - | Benchmark for ASCII, CHARINDEX, BINARY_CHECKSUM, CHECKSUM, REPLICATE, REVERSE, SPACE, and STUFF. |
| TRANSLATE | Active | 258,70 μs | N/A | - | - | - | Benchmark for TRANSLATE. |
| **Json** |  |  |  |  |  |  |  |
| JSON each from array | Active | 6,74 μs | N/A | - | - | - | Read rows from json_each over a JSON array. |
| JSON each from object | Active | 7,18 μs | N/A | - | - | - | Read rows from json_each over a JSON object. |
| JSON insert cast | Active | 155,68 μs | N/A | - | - | - | JSON insert/extract flow including type coercion and cast overhead. |
| JSON insert cast returns null | Active | 144,57 μs | N/A | - | - | - | Alias benchmark for the JSON insert/cast flow when the provider returns null. |
| JSON missing path read | Active | 164,96 μs | N/A | - | - | - | Path-oriented JSON extraction when the target path is absent. |
| JSON missing path returns null | Deprecated | 161,52 μs | N/A | - | - | - | Alias benchmark for a missing JSON path that returns null. |
| JSON_MODIFY replace | Active | 332,60 μs | N/A | - | - | - | Replace a nested JSON value with JSON_MODIFY. |
| JSON path read | Active | 155,43 μs | N/A | - | - | - | Path-oriented JSON extraction with nested traversal. |
| JSON_QUERY root fragment | Active | 177,24 μs | N/A | - | - | - | Read a raw root fragment with JSON_QUERY. |
| JSON scalar read | Active | 158,33 μs | N/A | - | - | - | JSON_VALUE / JSON_EXTRACT / operator-based scalar access. |
| JSON tree structure | Active | 4,58 μs | N/A | - | - | - | Read rows from json_tree over JSON. |
| JSON typed field matrix | Active | 1.897,48 μs | N/A | - | - | - | Large projection query over JSON profile columns and typed fields. |
| OPENJSON array | Active | 313,02 μs | N/A | - | - | - | Read rows from OPENJSON over a JSON array. |
| Parse JSON extract | Active | N/A | N/A | - | - | - | Parser benchmark for JSON path extraction expressions. |
| **Setup** |  |  |  |  |  |  |  |
| Create schema | Active | 291,13 μs | N/A | - | - | - |  |
| Create table | Active | 301,64 μs | N/A | - | - | - | Create the benchmark users table. |
| Create table with FK | Active | 502,35 μs | N/A | - | - | - | Create the benchmark users and orders tables with a foreign-key relationship. |
| Create table with FK insert | Active | 531,67 μs | N/A | - | - | - | Create the foreign-key tables and insert a referenced row. |
| Drop table | Active | 298,43 μs | N/A | - | - | - | Drop the benchmark users table created by the DDL workflow. |
| Insert in table with FK | Deprecated | 538,68 μs | N/A | - | - | - | Alias benchmark for the foreign-key table insert flow. |
| **Temporal** |  |  |  |  |  |  |  |
| Date scalar | Active | 98,76 μs | N/A | - | - | - |  |
| Scalar temporal matrix | Active | 474,21 μs | N/A | - | - | - | Composite benchmark for date scalar, current timestamp, DATEADD, and current-time predicate/order flows. |
| Temporal arithmetic matrix | Active | 1.933,20 μs | N/A | - | - | - | Large projection query over temporal arithmetic and fallback logic. |
| Temporal comparison matrix | Active | 2.103,40 μs | N/A | - | - | - | Large projection query over temporal comparisons and fallback logic. |
| Temporal current timestamp | Active | 135,98 μs | N/A | - | - | - | CURRENT_TIMESTAMP / NOW / GETDATE / SYSTIMESTAMP benchmark. |
| Temporal DATEADD | Active | 278,84 μs | N/A | - | - | - | DATEADD / DATE_ADD / TIMESTAMPADD cross-dialect benchmark. |
| Temporal DATEDIFF_BIG | Active | 483,35 μs | N/A | - | - | - | DATEDIFF_BIG benchmark for large-span differences. |
| Temporal DATETRUNC | Active | 640,53 μs | N/A | - | - | - | DATETRUNC benchmark for SQL Server-compatible providers. |
| Temporal EOMONTH | Active | 251,62 μs | N/A | - | - | - | EOMONTH benchmark for month-end calculation. |
| Temporal field matrix | Active | 1.629,36 μs | N/A | - | - | - | Large projection query over temporal columns and typed fields. |
| Temporal FROMPARTS | Active | 564,79 μs | N/A | - | - | - | DATEFROMPARTS, DATETIMEFROMPARTS, and related constructor benchmark. |
| Temporal NOW in ORDER BY | Active | 297,84 μs | N/A | - | - | - | Sort/order benchmark involving current time expressions. |
| Temporal NOW in WHERE | Active | 143,68 μs | N/A | - | - | - | Predicate evaluation with current time function. |
| Temporal time zone offset | Active | 823,42 μs | N/A | - | - | - | DATEPART, DATENAME, TODATETIMEOFFSET, and SWITCHOFFSET benchmark. |
| **Transactions** |  |  |  |  |  |  |  |
| Nested savepoint flow | Active | 1.112,50 μs | N/A | - | - | - | Benchmark for nested savepoint orchestration in realistic transactional flows. |
| Parameter transaction commit | Active | 1.843,03 μs | N/A | - | - | - | Commit typed parameter inserts inside a transaction. |
| Parameter transaction rollback | Active | 981,72 μs | N/A | - | - | - | Roll back typed parameter inserts inside a transaction. |
| Release savepoint | Active | 7,43 μs | N/A | - | - | - | Benchmark for RELEASE SAVEPOINT handling. |
| Rollback to savepoint | Active | 977,20 μs | N/A | - | - | - | Benchmark for rollback-to-savepoint and snapshot restoration. |
| Savepoint create | Active | 73,40 μs | N/A | - | - | - | Benchmark for SAVEPOINT creation cost and transaction state tracking. |
| Transactional update/delete commit | Active | 1.280,43 μs | N/A | - | - | - | Commit an update/delete workflow inside one transaction. |
| Transaction commit | Active | 895,03 μs | N/A | - | - | - |  |
| Transaction rollback | Active | 1.002,30 μs | N/A | - | - | - |  |

Source files:
- ./../../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.SqlAzure_DbSqlLikeMem_Benchmarks-report.html

## Oracle

| Feature | Status | DbSqlLikeMem | Testcontainers | Diff | Percent | Result | Description |
|---|:---:|---:|---:|---:|---:|:---:|:---:|
| **AdvancedQuery** |  |  |  |  |  |  |  |
| Apply temporal composite | Active | 1.388,13 μs | N/A | - | - | - | Composite benchmark that combines CROSS APPLY, OUTER APPLY, and temporal joins. |
| Apply window temporal composite | Active | 1.464,98 μs | N/A | - | - | - | Composite benchmark that combines CROSS APPLY, OUTER APPLY, and window-temporal joins. |
| Batch returning insert | Deprecated | N/A | N/A | - | - | - | Alias benchmark for the batch insert returning flow. |
| BETWEEN predicate | Active | 391,30 μs | N/A | - | - | - | BETWEEN predicate benchmark over the seeded users table. |
| Cross apply projection | Active | 488,75 μs | 2.242,03 μs | 1.753,28 μs | 78,2% | :white_check_mark: | Complex query benchmark using CROSS APPLY or LATERAL semantics. |
| CTE materialized hint | Active | 3,56 μs | N/A | - | - | - | CTE query that uses a MATERIALIZED hint when the provider supports it. |
| CTE simple | Active | 341,95 μs | 1.543,35 μs | 1.201,40 μs | 77,84% | :white_check_mark: | Backlog benchmark for common table expressions. |
| Distinct LIKE order by ordinal matrix | Active | 364,72 μs | N/A | - | - | - | DISTINCT projection with a text filter ordered by ordinal position. |
| Distinct ON projection | Active | 5,63 μs | N/A | - | - | - | DISTINCT ON projection over users and orders. |
| Distinct order by ordinal matrix | Active | 313,88 μs | N/A | - | - | - | DISTINCT projection ordered by ordinal position. |
| Distinct projection | Active | 272,18 μs | 1.325,55 μs | 1.053,37 μs | 79,47% | :white_check_mark: | Complex query benchmark for DISTINCT projection paths. |
| Equal predicate | Active | 312,58 μs | N/A | - | - | - | Equality predicate benchmark over the seeded users table. |
| FOR JSON PATH projection | Active | 5,20 μs | N/A | - | - | - | Projection benchmark for FOR JSON PATH over the users table. |
| Greater-than-or-equal predicate | Active | 394,94 μs | N/A | - | - | - | Greater-than-or-equal predicate benchmark over the seeded users table. |
| Greater-than predicate | Active | 362,65 μs | N/A | - | - | - | Greater-than predicate benchmark over the seeded users table. |
| Group by HAVING | Active | 358,85 μs | 1.171,13 μs | 812,28 μs | 69,36% | :white_check_mark: | Complex query benchmark for GROUP BY ... HAVING. |
| Group by name having matrix | Active | 396,43 μs | N/A | - | - | - | Group users by Name with HAVING filtering. |
| Group by name initial matrix | Active | 791,57 μs | N/A | - | - | - | Group users by their initial letter and aggregate the counts. |
| Group by ordinal matrix | Active | 6,64 μs | N/A | - | - | - | Group users by ordinal position. |
| IN-list predicate | Active | 325,27 μs | N/A | - | - | - | IN-list predicate benchmark over the seeded users table. |
| Join cast null matrix | Active | 918,35 μs | N/A | - | - | - | Joined users-and-orders projection with casts and null handling. |
| Join cast text comparison matrix | Active | 919,38 μs | N/A | - | - | - | Joined users-and-orders projection with text casts and comparisons. |
| Join distinct case matrix | Active | 633,70 μs | N/A | - | - | - | Joined users-and-orders projection with DISTINCT counts and CASE expressions. |
| Join distinct HAVING matrix | Active | 964,65 μs | N/A | - | - | - | Joined users-and-orders projection with DISTINCT counts and HAVING filtering. |
| Join HAVING cast matrix | Active | 1.282,53 μs | N/A | - | - | - | Joined users-and-orders projection with HAVING filters and casts. |
| Join length numeric matrix | Active | 764,58 μs | N/A | - | - | - | Joined users-and-orders projection with text-length and numeric comparisons. |
| Join null aggregate matrix | Active | 869,13 μs | N/A | - | - | - | Joined users-and-orders projection with null-handling aggregates. |
| Join temporal matrix | Active | 898,58 μs | N/A | - | - | - | Joined temporal comparison matrix. |
| Join text case length matrix | Active | 804,38 μs | N/A | - | - | - | Joined users-and-orders projection with text-case, length, and aggregate comparisons. |
| Join typed expression matrix | Active | 951,48 μs | N/A | - | - | - | Joined users-and-orders projection with typed expressions and aggregates. |
| Join window aggregate temporal matrix | Active | 1.002,04 μs | N/A | - | - | - | Joined window, aggregate, and temporal matrix. |
| Join window matrix | Active | 607,10 μs | N/A | - | - | - | Joined window-function matrix. |
| Join window temporal matrix | Active | 786,56 μs | N/A | - | - | - | Joined window-function matrix with temporal comparisons. |
| Less-than-or-equal predicate | Active | 334,00 μs | N/A | - | - | - | Less-than-or-equal predicate benchmark over the seeded users table. |
| Less-than predicate | Active | 351,65 μs | N/A | - | - | - | Less-than predicate benchmark over the seeded users table. |
| LIKE predicate | Active | 1.329,78 μs | N/A | - | - | - | LIKE predicate benchmark over the seeded users table. |
| Merge basic | Deprecated | N/A | 228.561,73 μs | - | - | - | Provider-specific alias for the upsert path. |
| Merge insert then update | Active | N/A | N/A | - | - | - | Insert a row with merge and then update the same row with a second merge. |
| Multi-join aggregate | Active | 530,48 μs | 1.760,12 μs | 1.229,64 μs | 69,86% | :white_check_mark: | Complex query benchmark for repeated joins with aggregate cardinality. |
| Name pagination matrix | Active | 467,46 μs | N/A | - | - | - | Paginate a seeded users table ordered by Name. |
| Not equal predicate | Active | 363,22 μs | N/A | - | - | - | Not-equal predicate benchmark over the seeded users table. |
| NOT IN subquery NULL | Active | 454,70 μs | N/A | - | - | - | NOT IN subquery benchmark with a NULL branch. |
| NOT LIKE predicate | Active | 1.261,10 μs | N/A | - | - | - | NOT LIKE predicate benchmark over the seeded users table. |
| Order by Name descending matrix | Active | 311,08 μs | N/A | - | - | - | Order the seeded users table by Name in descending order. |
| Order by Name matrix | Active | 244,60 μs | N/A | - | - | - | Order the seeded users table by Name. |
| Order by ordinal matrix | Active | 325,72 μs | N/A | - | - | - | Order the seeded users table by ordinal position. |
| Outer apply projection | Active | 488,30 μs | 2.313,15 μs | 1.824,85 μs | 78,89% | :white_check_mark: | Complex query benchmark using OUTER APPLY or LEFT LATERAL semantics. |
| Paged name projection | Active | 268,20 μs | 1.514,85 μs | 1.246,65 μs | 82,3% | :white_check_mark: | Complex query benchmark for ordered pagination across dialects. |
| Parse auto-dialect TOP/LIMIT/FETCH | Active | N/A | N/A | - | - | - | Parser benchmark for automatic pagination dialect adaptation. |
| Parse complex join | Active | N/A | N/A | - | - | - | Parser-focused benchmark for larger join trees and predicates. |
| Parse insert returning | Active | N/A | N/A | - | - | - | Parser benchmark for INSERT ... RETURNING flows. |
| Parse on conflict do update | Active | N/A | N/A | - | - | - | Parser benchmark for PostgreSQL/SQLite style UPSERT syntax handling. |
| Parse simple select | Active | N/A | N/A | - | - | - | Parser-focused benchmark to isolate simple SELECT parsing cost. |
| Partition pruning select | Active | 515,60 μs | 1.216,44 μs | 700,84 μs | 57,61% | :white_check_mark: | Backlog benchmark for partition-pruned read paths. |
| Pivot count | Active | 1.909,82 μs | 1.564,76 μs | -345,06 μs | -22,05% | :x: | Backlog benchmark for PIVOT/UNPIVOT style transformation. |
| Relational composite | Active | 5.582,23 μs | N/A | - | - | - | Composite benchmark that chains the core relational query flows. |
| Returning insert | Active | N/A | 199.108,42 μs | - | - | - | MariaDB-specific INSERT RETURNING benchmark; other providers fall back to a plain insert path. |
| Returning update | Deprecated | N/A | 204.170,46 μs | - | - | - | Provider-specific alias for a plain update/readback path when RETURNING or OUTPUT is unavailable. |
| Apply projection | Active | 706,53 μs | N/A | - | - | - | Combined CROSS APPLY and OUTER APPLY projection benchmark. |
| Select BETWEEN LIKE ORDER BY | Active | 1.363,30 μs | 1.395,13 μs | 31,83 μs | 2,28% | :white_check_mark: | Combined predicate and ordering benchmark using BETWEEN, LIKE, and ORDER BY. |
| Select correlated count | Active | 514,52 μs | 1.684,60 μs | 1.170,08 μs | 69,46% | :white_check_mark: | Complex query benchmark using a correlated COUNT subquery in a predicate. |
| Select EXISTS predicate | Active | 385,05 μs | 1.456,90 μs | 1.071,85 μs | 73,57% | :white_check_mark: | Complex query benchmark using EXISTS with a correlated subquery. |
| Select IN subquery | Active | 398,60 μs | 1.599,65 μs | 1.201,05 μs | 75,08% | :white_check_mark: | Complex query benchmark using an IN sub-select predicate. |
| Select LEFT JOIN anti-join | Active | 437,92 μs | 1.824,64 μs | 1.386,72 μs | 76% | :white_check_mark: | Complex query benchmark using LEFT JOIN ... IS NULL anti-join semantics. |
| Select NOT EXISTS predicate | Active | 361,28 μs | 1.956,16 μs | 1.594,88 μs | 81,53% | :white_check_mark: | Complex query benchmark using NOT EXISTS with a correlated subquery. |
| Select NOT IN subquery | Active | 403,02 μs | 1.291,44 μs | 888,42 μs | 68,79% | :white_check_mark: | Complex query benchmark using a NOT IN sub-select predicate. |
| Range and pivot | Active | 2.848,10 μs | N/A | - | - | - | Combined range filtering and pivot-style aggregation benchmark. |
| Select scalar CASE matrix | Active | 654,92 μs | 2.104,18 μs | 1.449,26 μs | 68,88% | :white_check_mark: | Complex query benchmark combining scalar subqueries and CASE expressions. |
| Select scalar subquery | Active | 311,60 μs | 1.284,30 μs | 972,70 μs | 75,74% | :white_check_mark: | Complex query benchmark using a scalar sub-select. |
| Scalar subquery CASE matrix | Active | 568,33 μs | N/A | - | - | - | Scalar subquery CASE matrix benchmark. |
| Window functions | Active | 526,92 μs | N/A | - | - | - | Combined row-number, lag, and lead benchmark. |
| STRING_SPLIT projection | Active | 5,18 μs | N/A | - | - | - | Projection benchmark for STRING_SPLIT over a user email column. |
| UNION ALL projection | Active | 342,73 μs | 2.310,65 μs | 1.967,93 μs | 85,17% | :white_check_mark: | Complex query benchmark for UNION ALL over compatible projections. |
| UNION projection | Active | 422,44 μs | 1.492,88 μs | 1.070,44 μs | 71,7% | :white_check_mark: | Complex query benchmark for UNION over compatible projections. |
| Upsert insert then update | Active | N/A | N/A | - | - | - | Insert a row with upsert and then update the same row with a second upsert. |
| Window FIRST_VALUE and LAST_VALUE | Active | 409,53 μs | 2.086,35 μs | 1.676,82 μs | 80,37% | :white_check_mark: | Backlog benchmark for first/last value window functions. |
| Window LAG | Active | 344,26 μs | 1.618,58 μs | 1.274,32 μs | 78,73% | :white_check_mark: | Backlog benchmark for LAG/analytic window processing. |
| Window LEAD | Active | 333,70 μs | 1.471,72 μs | 1.138,02 μs | 77,33% | :white_check_mark: | Backlog benchmark for LEAD/analytic window processing. |
| Window NTH_VALUE | Active | 368,60 μs | 1.375,10 μs | 1.006,50 μs | 73,19% | :white_check_mark: | Backlog benchmark for NTH_VALUE window function. |
| Window NTILE | Active | 354,18 μs | 1.348,06 μs | 993,88 μs | 73,73% | :white_check_mark: | Backlog benchmark for NTILE distribution windows. |
| Window PERCENT_RANK and CUME_DIST | Active | 488,53 μs | 1.440,55 μs | 952,03 μs | 66,09% | :white_check_mark: | Backlog benchmark for percentile distribution windows. |
| Window RANK and DENSE_RANK | Active | 434,64 μs | 1.766,84 μs | 1.332,20 μs | 75,4% | :white_check_mark: | Backlog benchmark for ranking window functions. |
| Window ROW_NUMBER | Active | 327,12 μs | 1.712,68 μs | 1.385,56 μs | 80,9% | :white_check_mark: | Backlog benchmark for ROW_NUMBER window function. |
| **Batch** |  |  |  |  |  |  |  |
| Batch insert 10 | Active | 644,90 μs | 163.945,53 μs | 163.300,63 μs | 99,61% | :white_check_mark: | Multi-statement / runner-oriented batch insert scenario. |
| Batch insert 100 | Active | 999,64 μs | 193.972,34 μs | 192.972,70 μs | 99,48% | :white_check_mark: | Multi-statement / runner-oriented batch insert 100 scenario. |
| Batch mixed read/write | Active | 1.208,02 μs | 182.205,31 μs | 180.997,29 μs | 99,34% | :white_check_mark: | Mixed DML and query batch flow closer to real application scripts. |
| Batch non-query | Active | 719,32 μs | 208.345,08 μs | 207.625,76 μs | 99,65% | :white_check_mark: | Benchmark for pure non-query batch execution. |
| Batch reader multi-result | Active | 1.031,08 μs | 205.485,44 μs | 204.454,36 μs | 99,5% | :white_check_mark: | ExecuteReader and multi-result batch flow. |
| Batch row count in batch | Deprecated | 522,14 μs | N/A | - | - | - | Alias benchmark for the batched row-count flow. |
| Batch scalar | Active | 1.086,15 μs | 176.811,62 μs | 175.725,47 μs | 99,39% | :white_check_mark: | Multi-statement scalar pipeline benchmark. |
| Batch transaction control | Active | 522,98 μs | 159.935,76 μs | 159.412,78 μs | 99,67% | :white_check_mark: | Batch flow with BEGIN/COMMIT/ROLLBACK or equivalent transaction control. |
| Insert batch 10 | Active | 1.055,90 μs | 214.612,98 μs | 213.557,08 μs | 99,51% | :white_check_mark: | New benchmark for smaller batch size to complement InsertBatch100. |
| Insert batch 100 | Active | 3.884,40 μs | 721.518,99 μs | 717.634,59 μs | 99,46% | :white_check_mark: |  |
| Insert batch 100 parallel | Active | 4.181,85 μs | 1.781.217,01 μs | 1.777.035,16 μs | 99,77% | :white_check_mark: | Priority benchmark to measure concurrent batch insert throughput. |
| Parse multi-statement batch | Active | N/A | N/A | - | - | - | Parser benchmark for multi-statement scripts and batch splitting. |
| Row count in batch | Active | 520,98 μs | 160.771,74 μs | 160.250,76 μs | 99,68% | :white_check_mark: | Rowcount tracking across batch statements. |
| **Core** |  |  |  |  |  |  |  |
| All rows count | Active | 395,98 μs | N/A | - | - | - | Count the rows returned by a select over the seeded users table. |
| All rows snapshot | Active | 390,48 μs | N/A | - | - | - | Capture the ordered Name snapshot returned by a select over the seeded users table. |
| Check constraints invalid insert | Active | 716,64 μs | N/A | - | - | - | Attempt an insert that violates a CHECK constraint. |
| Check constraints invalid update | Active | 1.355,82 μs | N/A | - | - | - | Attempt an update that violates a CHECK constraint. |
| Check constraints valid insert | Active | 1.067,66 μs | N/A | - | - | - | Insert a row that satisfies the configured CHECK constraints. |
| Connection open | Active | 54,60 μs | 43.770,50 μs | 43.715,90 μs | 99,88% | :white_check_mark: |  |
| Delete by PK | Active | 1.048,66 μs | 222.032,84 μs | 220.984,18 μs | 99,53% | :white_check_mark: |  |
| Insert custom start id | Active | 1.157,30 μs | 173.675,48 μs | 172.518,18 μs | 99,33% | :white_check_mark: | Insert rows starting from a custom id. |
| Insert default columns | Active | 1.157,70 μs | N/A | - | - | - | Insert a row while omitting the default-backed columns. |
| Insert NOT NULL without default | Active | 445,36 μs | N/A | - | - | - | Attempt an insert that omits a required NOT NULL column. |
| Insert nullable columns | Active | 958,75 μs | N/A | - | - | - | Insert a row while omitting nullable columns. |
| Insert single row | Active | 922,08 μs | 191.511,05 μs | 190.588,97 μs | 99,52% | :white_check_mark: |  |
| Parameter date and currency matrix | Active | 904,40 μs | 42.483,18 μs | 41.578,78 μs | 97,87% | :white_check_mark: | Benchmark for typed parameter projection across date and currency values. |
| Parameter insert null round trip | Active | 1.565,02 μs | N/A | - | - | - | Benchmark for inserting nullable typed parameters and reading them back. |
| Parameter insert round trip | Active | 1.892,68 μs | N/A | - | - | - | Benchmark for inserting rows with typed parameters and reading them back. |
| Parameter insert single | Active | 1.235,64 μs | 191.156,48 μs | 189.920,84 μs | 99,35% | :white_check_mark: | Benchmark for binding parameters in a single-row INSERT. |
| Parameter projection | Active | 1.061,76 μs | 42.469,45 μs | 41.407,69 μs | 97,5% | :white_check_mark: | Benchmark for binding a broad set of parameter types in a scalar projection. |
| Parameter round trip matrix | Active | 1.321,14 μs | 192.461,64 μs | 191.140,50 μs | 99,31% | :white_check_mark: | Benchmark for a typed insert/select round trip over user columns. |
| Parameter select by id | Active | 285,33 μs | 1.530,38 μs | 1.245,05 μs | 81,36% | :white_check_mark: | Benchmark for a parameterized lookup by id over a seeded users table. |
| Parameter select by name | Active | 347,72 μs | 1.365,33 μs | 1.017,61 μs | 74,53% | :white_check_mark: | Benchmark for a parameterized lookup by name over a seeded users table. |
| Parameter type matrix | Active | 1.146,72 μs | 39.560,89 μs | 38.414,17 μs | 97,1% | :white_check_mark: | Benchmark for typed parameter projection across text, numeric, temporal, GUID, and binary values. |
| Parameter update/delete round trip | Active | 1.055,54 μs | N/A | - | - | - | Parameterized update and delete round trip over the users table. |
| Row count after insert | Active | 450,32 μs | 194.762,02 μs | 194.311,70 μs | 99,77% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-insert tracking. |
| Row count after select | Active | 207,16 μs | 2.100,88 μs | 1.893,72 μs | 90,14% | :white_check_mark: | FOUND_ROWS()/rowcount-style post-select tracking. |
| Row count after update | Active | 534,25 μs | 207.159,12 μs | 206.624,87 μs | 99,74% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-update tracking. |
| Select by PK | Active | 245,28 μs | 1.399,82 μs | 1.154,54 μs | 82,48% | :white_check_mark: |  |
| Select join | Active | 385,60 μs | 1.412,00 μs | 1.026,40 μs | 72,69% | :white_check_mark: |  |
| Join count | Active | 384,76 μs | N/A | - | - | - | Count the joined rows returned by the users and orders join. |
| Sequence CASE/WHERE matrix | Active | 1.021,84 μs | N/A | - | - | - | Evaluate sequence values inside CASE and WHERE predicates. |
| Sequence current value | Active | 389,55 μs | N/A | - | - | - | Read the current value from a database sequence after consumption. |
| Sequence expression filter | Active | 1.294,46 μs | N/A | - | - | - | Use a sequence expression inside a filtered query. |
| Sequence insert expression | Active | 1.421,60 μs | N/A | - | - | - | Insert rows using a sequence expression inside VALUES. |
| Sequence insert round-trip | Active | 1.484,64 μs | N/A | - | - | - | Insert rows using sequence-generated keys and read them back. |
| Sequence join aggregate | Active | 2.049,60 μs | N/A | - | - | - | Join sequence-driven rows and aggregate the results. |
| Sequence next value | Active | 265,18 μs | 17.153,39 μs | 16.888,22 μs | 98,45% | :white_check_mark: |  |
| Sequence select projection | Active | 241,50 μs | N/A | - | - | - | Project the next sequence value in a SELECT query. |
| Sequence temporal matrix | Active | 954,47 μs | N/A | - | - | - | Combine sequence values with temporal expressions. |
| Stored procedure call | Active | 352,64 μs | 3,52 μs | -349,12 μs | -9918,18% | :x: | Benchmark for calling a registered stored procedure in the mock runtime. |
| Typed field and function blend | Active | 4.733,86 μs | 272.402,66 μs | 267.668,80 μs | 98,26% | :white_check_mark: | Typed inserts followed by common scalar functions over numeric, text, and temporal columns. |
| Typed field calculation matrix | Active | 1.693,89 μs | 212.272,82 μs | 210.578,93 μs | 99,2% | :white_check_mark: | Large projection query over typed columns with casts, arithmetic, and predicates. |
| Typed field cast calculation matrix | Active | 1.797,55 μs | 206.504,67 μs | 204.707,12 μs | 99,13% | :white_check_mark: | Typed inserts followed by casts, arithmetic, and boolean-style calculations. |
| Typed field compound predicate matrix | Active | 1.212,82 μs | 234.546,08 μs | 233.333,26 μs | 99,48% | :white_check_mark: | Typed inserts followed by a compound predicate count over text and null checks. |
| Typed field function matrix | Active | 1.628,24 μs | 182.115,14 μs | 180.486,90 μs | 99,11% | :white_check_mark: | Large projection query over typed columns with common SQL functions. |
| Typed field null comparison matrix | Active | 1.601,35 μs | 198.350,76 μs | 196.749,41 μs | 99,19% | :white_check_mark: | Typed inserts followed by null-handling and comparison predicates. |
| Typed field predicate matrix | Active | 1.510,00 μs | 209.066,75 μs | 207.556,75 μs | 99,28% | :white_check_mark: | Typed inserts followed by LIKE, BETWEEN, and null predicates. |
| Typed field storage matrix | Active | 1.944,00 μs | 214.869,44 μs | 212.925,44 μs | 99,1% | :white_check_mark: | Insert and read back a wide typed column matrix with boundary values. |
| Typed field text case matrix | Active | 1.772,44 μs | 185.300,16 μs | 183.527,72 μs | 99,04% | :white_check_mark: | Typed inserts followed by case conversion, trimming, and text predicates. |
| Typed field text length matrix | Active | 1.844,96 μs | 184.817,14 μs | 182.972,18 μs | 99% | :white_check_mark: | Typed inserts followed by text length, trim, and comparison projections. |
| Update by PK | Active | 1.017,82 μs | 196.428,58 μs | 195.410,76 μs | 99,48% | :white_check_mark: |  |
| Update/delete round trip | Active | 1.053,66 μs | 242.383,12 μs | 241.329,46 μs | 99,57% | :white_check_mark: | Update one row and delete another row in a single benchmark flow. |
| Upsert | Active | 1.138,28 μs | 192.292,74 μs | 191.154,47 μs | 99,41% | :white_check_mark: |  |
| **Dialect** |  |  |  |  |  |  |  |
| APPROX_COUNT_DISTINCT | Active | 271,27 μs | N/A | - | - | - | Benchmark for APPROX_COUNT_DISTINCT. |
| Compression | Active | 236,44 μs | N/A | - | - | - | Benchmark for COMPRESS and DECOMPRESS. |
| DB2 alias math | Active | 7,83 μs | N/A | - | - | - | Benchmark for ABSVAL, MOD, TRUNC, and TRUNCATE. |
| Execute block SQLSTATE 23000 | Active | N/A | N/A | - | - | - | Firebird EXECUTE BLOCK benchmark that traps SQLSTATE 23000. |
| Firebird alias math | Active | 6,00 μs | N/A | - | - | - | Benchmark for ABSVAL, BIN, COSH, SINH, TANH, and TRUNC. |
| FORMAT | Active | 5,86 μs | N/A | - | - | - | Benchmark for FORMAT. |
| FORMATMESSAGE | Active | 7,28 μs | N/A | - | - | - | Benchmark for FORMATMESSAGE. |
| Greatest/least/mod | Active | 7,35 μs | N/A | - | - | - | Benchmark for GREATEST, LEAST, and MOD. |
| ISJSON | Active | 6,53 μs | N/A | - | - | - | Benchmark for ISJSON. |
| Math COT | Active | 5,42 μs | N/A | - | - | - | Benchmark for COT and related inverse-trigonometric math. |
| Math functions | Active | 989,36 μs | N/A | - | - | - | Benchmark for ABS, CEIL/CEILING, DEGREES, FLOOR, LN/LOG10, POWER, RADIANS, ROUND, SIGN, SQRT, and SQUARE. |
| Math LOG2 | Active | 7,38 μs | N/A | - | - | - | Benchmark for LOG2. |
| Math LOG base | Active | 246,76 μs | N/A | - | - | - | Benchmark for an explicit-base LOG function. |
| Math PI | Active | 7,26 μs | N/A | - | - | - | Benchmark for PI. |
| Math RAND | Active | 7,73 μs | N/A | - | - | - | Benchmark for RAND. |
| Math remainder | Active | 260,78 μs | N/A | - | - | - | Benchmark for REMAINDER or MOD-style math operations. |
| Math transcendental functions | Active | 614,52 μs | N/A | - | - | - | Benchmark for ACOS, ASIN, ATAN, ATAN2, COS, EXP, SIN, and TAN. |
| Math TRUNC | Active | 313,54 μs | N/A | - | - | - | Benchmark for TRUNC and optional scale variants. |
| MySQL utility math | Active | 6,93 μs | N/A | - | - | - | Benchmark for BIN, GREATEST, LEAST, LOG2, MOD, POW, and TRUNCATE. |
| Parse family | Active | 258,50 μs | N/A | - | - | - | Benchmark for PARSE, TRY_CONVERT, and TRY_PARSE. |
| Parse string aggregate within group | Active | N/A | N/A | - | - | - | Parser benchmark for ordered-set aggregate syntax. |
| Percentile aggregate functions | Active | 7,08 μs | N/A | - | - | - | Benchmark for PERCENTILE_CONT and PERCENTILE_DISC. |
| SCOPE_IDENTITY | Active | 281,33 μs | N/A | - | - | - | Benchmark for SCOPE_IDENTITY. |
| SOUNDEX | Active | 269,84 μs | N/A | - | - | - | Benchmark for SOUNDEX and DIFFERENCE. |
| SQL Server aggregate functions | Active | 238,76 μs | N/A | - | - | - | Benchmark for SQL Server aggregate scalar functions. |
| SQL Server context functions | Active | 288,48 μs | N/A | - | - | - | Benchmark for SQL Server context scalar functions. |
| SQL Server metadata functions | Active | 304,10 μs | N/A | - | - | - | Benchmark for SQL Server metadata scalar functions. |
| SQL Server session functions | Active | 252,63 μs | N/A | - | - | - | Benchmark for SQL Server session scalar functions. |
| SQL Server special functions | Active | 244,73 μs | N/A | - | - | - | Benchmark for SQL Server special scalar functions. |
| SQL Server system functions | Active | 233,83 μs | N/A | - | - | - | Benchmark for SQL Server system scalar functions. |
| SQL Server transaction state functions | Active | 257,40 μs | N/A | - | - | - | Benchmark for SQL Server transaction-state scalar functions. |
| String aggregate | Active | 328,68 μs | 1.310,30 μs | 981,63 μs | 74,92% | :white_check_mark: |  |
| String aggregate custom separator | Active | 370,38 μs | 1.214,05 μs | 843,68 μs | 69,49% | :white_check_mark: | Aggregate concatenation with custom separator benchmark. |
| String aggregate distinct | Active | 402,90 μs | 1.226,88 μs | 823,98 μs | 67,16% | :white_check_mark: | DISTINCT aggregate concatenation benchmark. |
| String aggregate group case matrix | Active | 543,46 μs | N/A | - | - | - | Grouped string aggregation matrix with CASE and COALESCE. |
| String aggregate large group | Active | 333,00 μs | 2.412,00 μs | 2.079,00 μs | 86,19% | :white_check_mark: | Large-group concatenation benchmark to stress aggregation engine. |
| String aggregate ordered | Active | 320,50 μs | 1.470,13 μs | 1.149,63 μs | 78,2% | :white_check_mark: | Ordered STRING_AGG / GROUP_CONCAT / LISTAGG benchmark. |
| String aggregate summary matrix | Active | 570,28 μs | N/A | - | - | - | Summary matrix combining ordered concatenation and row-count checks. |
| String aggregation group case matrix | Active | 516,75 μs | N/A | - | - | - | Alias benchmark for the grouped string aggregation matrix. |
| String aggregation summary matrix | Deprecated | 638,16 μs | N/A | - | - | - | Alias benchmark for the string aggregation summary matrix. |
| String aggregation variants | Active | 825,48 μs | N/A | - | - | - | Composite benchmark for the plain, ordered, distinct, custom-separator, and large-group string aggregation flows. |
| String basic functions | Active | 247,43 μs | N/A | - | - | - | Benchmark for LEN, LTRIM, RTRIM, and UNICODE. |
| STRING_ESCAPE | Active | 8,03 μs | N/A | - | - | - | Benchmark for STRING_ESCAPE. |
| SQL Server string metadata functions | Active | 257,85 μs | N/A | - | - | - | Benchmark for PARSENAME, QUOTENAME, and STR. |
| SQL Server string utility functions | Active | 267,08 μs | N/A | - | - | - | Benchmark for ASCII, CHARINDEX, BINARY_CHECKSUM, CHECKSUM, REPLICATE, REVERSE, SPACE, and STUFF. |
| TRANSLATE | Active | 6,56 μs | N/A | - | - | - | Benchmark for TRANSLATE. |
| **Json** |  |  |  |  |  |  |  |
| JSON each from array | Active | 6,26 μs | N/A | - | - | - | Read rows from json_each over a JSON array. |
| JSON each from object | Active | 5,84 μs | N/A | - | - | - | Read rows from json_each over a JSON object. |
| JSON insert cast | Active | 155,35 μs | 1.572,70 μs | 1.417,35 μs | 90,12% | :white_check_mark: | JSON insert/extract flow including type coercion and cast overhead. |
| JSON insert cast returns null | Active | 149,48 μs | N/A | - | - | - | Alias benchmark for the JSON insert/cast flow when the provider returns null. |
| JSON missing path read | Active | 174,80 μs | N/A | - | - | - | Path-oriented JSON extraction when the target path is absent. |
| JSON missing path returns null | Deprecated | 148,40 μs | N/A | - | - | - | Alias benchmark for a missing JSON path that returns null. |
| JSON_MODIFY replace | Active | 6,30 μs | N/A | - | - | - | Replace a nested JSON value with JSON_MODIFY. |
| JSON path read | Active | 176,88 μs | 1.641,70 μs | 1.464,83 μs | 89,23% | :white_check_mark: | Path-oriented JSON extraction with nested traversal. |
| JSON_QUERY root fragment | Active | 162,88 μs | N/A | - | - | - | Read a raw root fragment with JSON_QUERY. |
| JSON scalar read | Active | 120,50 μs | 1.134,85 μs | 1.014,35 μs | 89,38% | :white_check_mark: | JSON_VALUE / JSON_EXTRACT / operator-based scalar access. |
| JSON tree structure | Active | 5,78 μs | N/A | - | - | - | Read rows from json_tree over JSON. |
| JSON typed field matrix | Active | 2.156,73 μs | 187.391,64 μs | 185.234,92 μs | 98,85% | :white_check_mark: | Large projection query over JSON profile columns and typed fields. |
| OPENJSON array | Active | 5,42 μs | N/A | - | - | - | Read rows from OPENJSON over a JSON array. |
| Parse JSON extract | Active | N/A | N/A | - | - | - | Parser benchmark for JSON path extraction expressions. |
| **Setup** |  |  |  |  |  |  |  |
| Create schema | Active | 333,94 μs | 47.686,00 μs | 47.352,06 μs | 99,3% | :white_check_mark: |  |
| Create table | Active | 284,82 μs | 44.264,41 μs | 43.979,59 μs | 99,36% | :white_check_mark: | Create the benchmark users table. |
| Create table with FK | Active | 379,15 μs | 88.557,56 μs | 88.178,41 μs | 99,57% | :white_check_mark: | Create the benchmark users and orders tables with a foreign-key relationship. |
| Create table with FK insert | Active | 356,50 μs | 119.311,16 μs | 118.954,66 μs | 99,7% | :white_check_mark: | Create the foreign-key tables and insert a referenced row. |
| Drop table | Active | 281,95 μs | 41.655,85 μs | 41.373,90 μs | 99,32% | :white_check_mark: | Drop the benchmark users table created by the DDL workflow. |
| Insert in table with FK | Deprecated | 425,15 μs | N/A | - | - | - | Alias benchmark for the foreign-key table insert flow. |
| **Temporal** |  |  |  |  |  |  |  |
| Date scalar | Active | 121,60 μs | 1.627,78 μs | 1.506,18 μs | 92,53% | :white_check_mark: |  |
| Scalar temporal matrix | Active | 572,33 μs | N/A | - | - | - | Composite benchmark for date scalar, current timestamp, DATEADD, and current-time predicate/order flows. |
| Temporal arithmetic matrix | Active | 1.938,70 μs | 156.575,20 μs | 154.636,50 μs | 98,76% | :white_check_mark: | Large projection query over temporal arithmetic and fallback logic. |
| Temporal comparison matrix | Active | 1.814,38 μs | 160.119,85 μs | 158.305,48 μs | 98,87% | :white_check_mark: | Large projection query over temporal comparisons and fallback logic. |
| Temporal current timestamp | Active | 126,43 μs | 1.200,13 μs | 1.073,70 μs | 89,47% | :white_check_mark: | CURRENT_TIMESTAMP / NOW / GETDATE / SYSTIMESTAMP benchmark. |
| Temporal DATEADD | Active | 335,20 μs | 1.838,80 μs | 1.503,60 μs | 81,77% | :white_check_mark: | DATEADD / DATE_ADD / TIMESTAMPADD cross-dialect benchmark. |
| Temporal DATEDIFF_BIG | Active | 6,28 μs | N/A | - | - | - | DATEDIFF_BIG benchmark for large-span differences. |
| Temporal DATETRUNC | Active | 5,56 μs | N/A | - | - | - | DATETRUNC benchmark for SQL Server-compatible providers. |
| Temporal EOMONTH | Active | 6,30 μs | N/A | - | - | - | EOMONTH benchmark for month-end calculation. |
| Temporal field matrix | Active | 1.740,30 μs | 192.275,36 μs | 190.535,06 μs | 99,09% | :white_check_mark: | Large projection query over temporal columns and typed fields. |
| Temporal FROMPARTS | Active | 7,02 μs | N/A | - | - | - | DATEFROMPARTS, DATETIMEFROMPARTS, and related constructor benchmark. |
| Temporal NOW in ORDER BY | Active | 272,46 μs | 1.343,93 μs | 1.071,47 μs | 79,73% | :white_check_mark: | Sort/order benchmark involving current time expressions. |
| Temporal NOW in WHERE | Active | 138,60 μs | 1.157,95 μs | 1.019,35 μs | 88,03% | :white_check_mark: | Predicate evaluation with current time function. |
| Temporal time zone offset | Active | 5,72 μs | N/A | - | - | - | DATEPART, DATENAME, TODATETIMEOFFSET, and SWITCHOFFSET benchmark. |
| **Transactions** |  |  |  |  |  |  |  |
| Nested savepoint flow | Active | 972,73 μs | 166.428,28 μs | 165.455,55 μs | 99,42% | :white_check_mark: | Benchmark for nested savepoint orchestration in realistic transactional flows. |
| Parameter transaction commit | Active | 1.808,80 μs | 175.459,62 μs | 173.650,82 μs | 98,97% | :white_check_mark: | Commit typed parameter inserts inside a transaction. |
| Parameter transaction rollback | Active | 959,46 μs | 269.732,76 μs | 268.773,30 μs | 99,64% | :white_check_mark: | Roll back typed parameter inserts inside a transaction. |
| Release savepoint | Active | 7,70 μs | 4,38 μs | -3,32 μs | -75,8% | :x: | Benchmark for RELEASE SAVEPOINT handling. |
| Rollback to savepoint | Active | 976,98 μs | 165.321,80 μs | 164.344,82 μs | 99,41% | :white_check_mark: | Benchmark for rollback-to-savepoint and snapshot restoration. |
| Savepoint create | Active | 55,13 μs | 2.409,14 μs | 2.354,02 μs | 97,71% | :white_check_mark: | Benchmark for SAVEPOINT creation cost and transaction state tracking. |
| Transactional update/delete commit | Active | 1.161,60 μs | 163.028,66 μs | 161.867,06 μs | 99,29% | :white_check_mark: | Commit an update/delete workflow inside one transaction. |
| Transaction commit | Active | 817,23 μs | 153.628,82 μs | 152.811,60 μs | 99,47% | :white_check_mark: |  |
| Transaction rollback | Active | 848,02 μs | 155.928,64 μs | 155.080,62 μs | 99,46% | :white_check_mark: |  |

Source files:
- ./../../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Oracle_DbSqlLikeMem_Benchmarks-report.html
- ./../../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Oracle_Testcontainers_Benchmarks-report.html

## PostgreSQL / Npgsql

| Feature | Status | DbSqlLikeMem | Testcontainers | Diff | Percent | Result | Description |
|---|:---:|---:|---:|---:|---:|:---:|:---:|
| **AdvancedQuery** |  |  |  |  |  |  |  |
| Apply temporal composite | Active | 1.228,97 μs | N/A | - | - | - | Composite benchmark that combines CROSS APPLY, OUTER APPLY, and temporal joins. |
| Apply window temporal composite | Active | 1.444,65 μs | N/A | - | - | - | Composite benchmark that combines CROSS APPLY, OUTER APPLY, and window-temporal joins. |
| Batch returning insert | Deprecated | N/A | N/A | - | - | - | Alias benchmark for the batch insert returning flow. |
| BETWEEN predicate | Active | 290,42 μs | N/A | - | - | - | BETWEEN predicate benchmark over the seeded users table. |
| Cross apply projection | Active | 482,33 μs | 1.666,73 μs | 1.184,40 μs | 71,06% | :white_check_mark: | Complex query benchmark using CROSS APPLY or LATERAL semantics. |
| CTE materialized hint | Active | 278,27 μs | N/A | - | - | - | CTE query that uses a MATERIALIZED hint when the provider supports it. |
| CTE simple | Active | 324,33 μs | 1.510,68 μs | 1.186,36 μs | 78,53% | :white_check_mark: | Backlog benchmark for common table expressions. |
| Distinct LIKE order by ordinal matrix | Active | 344,48 μs | N/A | - | - | - | DISTINCT projection with a text filter ordered by ordinal position. |
| Distinct ON projection | Active | 506,10 μs | N/A | - | - | - | DISTINCT ON projection over users and orders. |
| Distinct order by ordinal matrix | Active | 284,42 μs | N/A | - | - | - | DISTINCT projection ordered by ordinal position. |
| Distinct projection | Active | 264,48 μs | 1.536,99 μs | 1.272,51 μs | 82,79% | :white_check_mark: | Complex query benchmark for DISTINCT projection paths. |
| Equal predicate | Active | 274,68 μs | N/A | - | - | - | Equality predicate benchmark over the seeded users table. |
| FOR JSON PATH projection | Active | 5,22 μs | N/A | - | - | - | Projection benchmark for FOR JSON PATH over the users table. |
| Greater-than-or-equal predicate | Active | 254,10 μs | N/A | - | - | - | Greater-than-or-equal predicate benchmark over the seeded users table. |
| Greater-than predicate | Active | 279,55 μs | N/A | - | - | - | Greater-than predicate benchmark over the seeded users table. |
| Group by HAVING | Active | 376,60 μs | 1.052,08 μs | 675,48 μs | 64,2% | :white_check_mark: | Complex query benchmark for GROUP BY ... HAVING. |
| Group by name having matrix | Active | 345,25 μs | N/A | - | - | - | Group users by Name with HAVING filtering. |
| Group by name initial matrix | Active | 732,75 μs | N/A | - | - | - | Group users by their initial letter and aggregate the counts. |
| Group by ordinal matrix | Active | 391,32 μs | N/A | - | - | - | Group users by ordinal position. |
| IN-list predicate | Active | 305,68 μs | N/A | - | - | - | IN-list predicate benchmark over the seeded users table. |
| Join cast null matrix | Active | 634,80 μs | N/A | - | - | - | Joined users-and-orders projection with casts and null handling. |
| Join cast text comparison matrix | Active | 769,68 μs | N/A | - | - | - | Joined users-and-orders projection with text casts and comparisons. |
| Join distinct case matrix | Active | 484,25 μs | N/A | - | - | - | Joined users-and-orders projection with DISTINCT counts and CASE expressions. |
| Join distinct HAVING matrix | Active | 574,70 μs | N/A | - | - | - | Joined users-and-orders projection with DISTINCT counts and HAVING filtering. |
| Join HAVING cast matrix | Active | 735,80 μs | N/A | - | - | - | Joined users-and-orders projection with HAVING filters and casts. |
| Join length numeric matrix | Active | 696,55 μs | N/A | - | - | - | Joined users-and-orders projection with text-length and numeric comparisons. |
| Join null aggregate matrix | Active | 691,15 μs | N/A | - | - | - | Joined users-and-orders projection with null-handling aggregates. |
| Join temporal matrix | Active | 652,88 μs | N/A | - | - | - | Joined temporal comparison matrix. |
| Join text case length matrix | Active | 667,95 μs | N/A | - | - | - | Joined users-and-orders projection with text-case, length, and aggregate comparisons. |
| Join typed expression matrix | Active | 801,85 μs | N/A | - | - | - | Joined users-and-orders projection with typed expressions and aggregates. |
| Join window aggregate temporal matrix | Active | 1.033,22 μs | N/A | - | - | - | Joined window, aggregate, and temporal matrix. |
| Join window matrix | Active | 542,40 μs | N/A | - | - | - | Joined window-function matrix. |
| Join window temporal matrix | Active | 734,14 μs | N/A | - | - | - | Joined window-function matrix with temporal comparisons. |
| Less-than-or-equal predicate | Active | 275,75 μs | N/A | - | - | - | Less-than-or-equal predicate benchmark over the seeded users table. |
| Less-than predicate | Active | 295,56 μs | N/A | - | - | - | Less-than predicate benchmark over the seeded users table. |
| LIKE predicate | Active | 1.247,59 μs | N/A | - | - | - | LIKE predicate benchmark over the seeded users table. |
| Merge basic | Deprecated | N/A | 28.763,47 μs | - | - | - | Provider-specific alias for the upsert path. |
| Merge insert then update | Active | N/A | N/A | - | - | - | Insert a row with merge and then update the same row with a second merge. |
| Multi-join aggregate | Active | 461,53 μs | 1.604,68 μs | 1.143,16 μs | 71,24% | :white_check_mark: | Complex query benchmark for repeated joins with aggregate cardinality. |
| Name pagination matrix | Active | 426,03 μs | N/A | - | - | - | Paginate a seeded users table ordered by Name. |
| Not equal predicate | Active | 312,38 μs | N/A | - | - | - | Not-equal predicate benchmark over the seeded users table. |
| NOT IN subquery NULL | Active | 441,58 μs | N/A | - | - | - | NOT IN subquery benchmark with a NULL branch. |
| NOT LIKE predicate | Active | 1.223,72 μs | N/A | - | - | - | NOT LIKE predicate benchmark over the seeded users table. |
| Order by Name descending matrix | Active | 267,10 μs | N/A | - | - | - | Order the seeded users table by Name in descending order. |
| Order by Name matrix | Active | 261,87 μs | N/A | - | - | - | Order the seeded users table by Name. |
| Order by ordinal matrix | Active | 279,08 μs | N/A | - | - | - | Order the seeded users table by ordinal position. |
| Outer apply projection | Active | 439,04 μs | 1.773,90 μs | 1.334,86 μs | 75,25% | :white_check_mark: | Complex query benchmark using OUTER APPLY or LEFT LATERAL semantics. |
| Paged name projection | Active | 260,58 μs | 1.441,13 μs | 1.180,55 μs | 81,92% | :white_check_mark: | Complex query benchmark for ordered pagination across dialects. |
| Parse auto-dialect TOP/LIMIT/FETCH | Active | N/A | N/A | - | - | - | Parser benchmark for automatic pagination dialect adaptation. |
| Parse complex join | Active | N/A | N/A | - | - | - | Parser-focused benchmark for larger join trees and predicates. |
| Parse insert returning | Active | N/A | N/A | - | - | - | Parser benchmark for INSERT ... RETURNING flows. |
| Parse on conflict do update | Active | N/A | N/A | - | - | - | Parser benchmark for PostgreSQL/SQLite style UPSERT syntax handling. |
| Parse simple select | Active | N/A | N/A | - | - | - | Parser-focused benchmark to isolate simple SELECT parsing cost. |
| Partition pruning select | Active | 312,12 μs | 1.311,28 μs | 999,16 μs | 76,2% | :white_check_mark: | Backlog benchmark for partition-pruned read paths. |
| Pivot count | Active | 1.719,65 μs | 1.057,50 μs | -662,15 μs | -62,61% | :x: | Backlog benchmark for PIVOT/UNPIVOT style transformation. |
| Relational composite | Active | 5.394,68 μs | N/A | - | - | - | Composite benchmark that chains the core relational query flows. |
| Returning insert | Active | N/A | 15.480,97 μs | - | - | - | MariaDB-specific INSERT RETURNING benchmark; other providers fall back to a plain insert path. |
| Returning update | Deprecated | N/A | 24.397,53 μs | - | - | - | Provider-specific alias for a plain update/readback path when RETURNING or OUTPUT is unavailable. |
| Apply projection | Active | 721,80 μs | N/A | - | - | - | Combined CROSS APPLY and OUTER APPLY projection benchmark. |
| Select BETWEEN LIKE ORDER BY | Active | 1.176,14 μs | 1.574,85 μs | 398,71 μs | 25,32% | :white_check_mark: | Combined predicate and ordering benchmark using BETWEEN, LIKE, and ORDER BY. |
| Select correlated count | Active | 488,42 μs | 1.459,59 μs | 971,17 μs | 66,54% | :white_check_mark: | Complex query benchmark using a correlated COUNT subquery in a predicate. |
| Select EXISTS predicate | Active | 369,02 μs | 1.308,80 μs | 939,78 μs | 71,8% | :white_check_mark: | Complex query benchmark using EXISTS with a correlated subquery. |
| Select IN subquery | Active | 385,95 μs | 1.607,05 μs | 1.221,10 μs | 75,98% | :white_check_mark: | Complex query benchmark using an IN sub-select predicate. |
| Select LEFT JOIN anti-join | Active | 378,78 μs | 1.491,25 μs | 1.112,47 μs | 74,6% | :white_check_mark: | Complex query benchmark using LEFT JOIN ... IS NULL anti-join semantics. |
| Select NOT EXISTS predicate | Active | 352,38 μs | 1.266,93 μs | 914,55 μs | 72,19% | :white_check_mark: | Complex query benchmark using NOT EXISTS with a correlated subquery. |
| Select NOT IN subquery | Active | 377,08 μs | 1.433,00 μs | 1.055,93 μs | 73,69% | :white_check_mark: | Complex query benchmark using a NOT IN sub-select predicate. |
| Range and pivot | Active | 2.475,86 μs | N/A | - | - | - | Combined range filtering and pivot-style aggregation benchmark. |
| Select scalar CASE matrix | Active | 603,42 μs | 1.504,04 μs | 900,62 μs | 59,88% | :white_check_mark: | Complex query benchmark combining scalar subqueries and CASE expressions. |
| Select scalar subquery | Active | 306,40 μs | 1.603,72 μs | 1.297,32 μs | 80,89% | :white_check_mark: | Complex query benchmark using a scalar sub-select. |
| Scalar subquery CASE matrix | Active | 597,42 μs | N/A | - | - | - | Scalar subquery CASE matrix benchmark. |
| Window functions | Active | 488,08 μs | N/A | - | - | - | Combined row-number, lag, and lead benchmark. |
| STRING_SPLIT projection | Active | 5,90 μs | N/A | - | - | - | Projection benchmark for STRING_SPLIT over a user email column. |
| UNION ALL projection | Active | 324,00 μs | 1.259,04 μs | 935,04 μs | 74,27% | :white_check_mark: | Complex query benchmark for UNION ALL over compatible projections. |
| UNION projection | Active | 379,25 μs | 1.448,02 μs | 1.068,77 μs | 73,81% | :white_check_mark: | Complex query benchmark for UNION over compatible projections. |
| Upsert insert then update | Active | N/A | N/A | - | - | - | Insert a row with upsert and then update the same row with a second upsert. |
| Window FIRST_VALUE and LAST_VALUE | Active | 366,22 μs | 1.494,66 μs | 1.128,44 μs | 75,5% | :white_check_mark: | Backlog benchmark for first/last value window functions. |
| Window LAG | Active | 378,04 μs | 1.316,50 μs | 938,46 μs | 71,28% | :white_check_mark: | Backlog benchmark for LAG/analytic window processing. |
| Window LEAD | Active | 322,26 μs | 1.504,98 μs | 1.182,72 μs | 78,59% | :white_check_mark: | Backlog benchmark for LEAD/analytic window processing. |
| Window NTH_VALUE | Active | 356,98 μs | 1.614,16 μs | 1.257,18 μs | 77,88% | :white_check_mark: | Backlog benchmark for NTH_VALUE window function. |
| Window NTILE | Active | 359,94 μs | 1.139,49 μs | 779,55 μs | 68,41% | :white_check_mark: | Backlog benchmark for NTILE distribution windows. |
| Window PERCENT_RANK and CUME_DIST | Active | 513,74 μs | 1.229,60 μs | 715,86 μs | 58,22% | :white_check_mark: | Backlog benchmark for percentile distribution windows. |
| Window RANK and DENSE_RANK | Active | 401,83 μs | 1.503,83 μs | 1.102,00 μs | 73,28% | :white_check_mark: | Backlog benchmark for ranking window functions. |
| Window ROW_NUMBER | Active | 318,97 μs | 1.482,62 μs | 1.163,65 μs | 78,49% | :white_check_mark: | Backlog benchmark for ROW_NUMBER window function. |
| **Batch** |  |  |  |  |  |  |  |
| Batch insert 10 | Active | 587,78 μs | 17.013,83 μs | 16.426,05 μs | 96,55% | :white_check_mark: | Multi-statement / runner-oriented batch insert scenario. |
| Batch insert 100 | Active | 992,74 μs | 18.397,40 μs | 17.404,66 μs | 94,6% | :white_check_mark: | Multi-statement / runner-oriented batch insert 100 scenario. |
| Batch mixed read/write | Active | 890,60 μs | 19.803,02 μs | 18.912,42 μs | 95,5% | :white_check_mark: | Mixed DML and query batch flow closer to real application scripts. |
| Batch non-query | Active | 698,65 μs | 18.158,00 μs | 17.459,35 μs | 96,15% | :white_check_mark: | Benchmark for pure non-query batch execution. |
| Batch reader multi-result | Active | 854,58 μs | 17.743,43 μs | 16.888,84 μs | 95,18% | :white_check_mark: | ExecuteReader and multi-result batch flow. |
| Batch row count in batch | Deprecated | 469,46 μs | N/A | - | - | - | Alias benchmark for the batched row-count flow. |
| Batch scalar | Active | 888,42 μs | 18.441,24 μs | 17.552,82 μs | 95,18% | :white_check_mark: | Multi-statement scalar pipeline benchmark. |
| Batch transaction control | Active | 503,18 μs | 17.336,88 μs | 16.833,70 μs | 97,1% | :white_check_mark: | Batch flow with BEGIN/COMMIT/ROLLBACK or equivalent transaction control. |
| Insert batch 10 | Active | 1.267,00 μs | 49.550,50 μs | 48.283,50 μs | 97,44% | :white_check_mark: | New benchmark for smaller batch size to complement InsertBatch100. |
| Insert batch 100 | Active | 3.338,35 μs | 323.320,00 μs | 319.981,65 μs | 98,97% | :white_check_mark: |  |
| Insert batch 100 parallel | Active | 4.742,63 μs | 615.248,84 μs | 610.506,22 μs | 99,23% | :white_check_mark: | Priority benchmark to measure concurrent batch insert throughput. |
| Parse multi-statement batch | Active | N/A | N/A | - | - | - | Parser benchmark for multi-statement scripts and batch splitting. |
| Row count in batch | Active | 400,48 μs | 21.271,02 μs | 20.870,55 μs | 98,12% | :white_check_mark: | Rowcount tracking across batch statements. |
| **Core** |  |  |  |  |  |  |  |
| All rows count | Active | 373,66 μs | N/A | - | - | - | Count the rows returned by a select over the seeded users table. |
| All rows snapshot | Active | 380,00 μs | N/A | - | - | - | Capture the ordered Name snapshot returned by a select over the seeded users table. |
| Check constraints invalid insert | Active | 785,32 μs | N/A | - | - | - | Attempt an insert that violates a CHECK constraint. |
| Check constraints invalid update | Active | 1.233,62 μs | N/A | - | - | - | Attempt an update that violates a CHECK constraint. |
| Check constraints valid insert | Active | 1.123,15 μs | N/A | - | - | - | Insert a row that satisfies the configured CHECK constraints. |
| Connection open | Active | 43,20 μs | 12.146,34 μs | 12.103,14 μs | 99,64% | :white_check_mark: |  |
| Delete by PK | Active | 801,41 μs | 22.433,14 μs | 21.631,73 μs | 96,43% | :white_check_mark: |  |
| Insert custom start id | Active | 1.525,94 μs | 26.360,34 μs | 24.834,40 μs | 94,21% | :white_check_mark: | Insert rows starting from a custom id. |
| Insert default columns | Active | 1.047,47 μs | N/A | - | - | - | Insert a row while omitting the default-backed columns. |
| Insert NOT NULL without default | Active | 420,94 μs | N/A | - | - | - | Attempt an insert that omits a required NOT NULL column. |
| Insert nullable columns | Active | 1.263,82 μs | N/A | - | - | - | Insert a row while omitting nullable columns. |
| Insert single row | Active | 854,38 μs | 17.450,69 μs | 16.596,31 μs | 95,1% | :white_check_mark: |  |
| Parameter date and currency matrix | Active | 930,55 μs | 12.891,74 μs | 11.961,19 μs | 92,78% | :white_check_mark: | Benchmark for typed parameter projection across date and currency values. |
| Parameter insert null round trip | Active | 1.208,47 μs | N/A | - | - | - | Benchmark for inserting nullable typed parameters and reading them back. |
| Parameter insert round trip | Active | 1.912,04 μs | N/A | - | - | - | Benchmark for inserting rows with typed parameters and reading them back. |
| Parameter insert single | Active | 1.115,14 μs | 17.668,97 μs | 16.553,84 μs | 93,69% | :white_check_mark: | Benchmark for binding parameters in a single-row INSERT. |
| Parameter projection | Active | 921,48 μs | 14.809,90 μs | 13.888,43 μs | 93,78% | :white_check_mark: | Benchmark for binding a broad set of parameter types in a scalar projection. |
| Parameter round trip matrix | Active | 1.452,85 μs | 19.850,02 μs | 18.397,17 μs | 92,68% | :white_check_mark: | Benchmark for a typed insert/select round trip over user columns. |
| Parameter select by id | Active | 311,10 μs | 1.114,72 μs | 803,62 μs | 72,09% | :white_check_mark: | Benchmark for a parameterized lookup by id over a seeded users table. |
| Parameter select by name | Active | 397,66 μs | 1.082,47 μs | 684,81 μs | 63,26% | :white_check_mark: | Benchmark for a parameterized lookup by name over a seeded users table. |
| Parameter type matrix | Active | 1.059,63 μs | 13.706,90 μs | 12.647,28 μs | 92,27% | :white_check_mark: | Benchmark for typed parameter projection across text, numeric, temporal, GUID, and binary values. |
| Parameter update/delete round trip | Active | 1.194,65 μs | N/A | - | - | - | Parameterized update and delete round trip over the users table. |
| Row count after insert | Active | 356,95 μs | 15.350,85 μs | 14.993,90 μs | 97,67% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-insert tracking. |
| Row count after select | Active | 195,19 μs | 1.171,66 μs | 976,47 μs | 83,34% | :white_check_mark: | FOUND_ROWS()/rowcount-style post-select tracking. |
| Row count after update | Active | 488,50 μs | 22.738,38 μs | 22.249,88 μs | 97,85% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-update tracking. |
| Select by PK | Active | 261,04 μs | 1.490,48 μs | 1.229,44 μs | 82,49% | :white_check_mark: |  |
| Select join | Active | 366,24 μs | 1.438,60 μs | 1.072,36 μs | 74,54% | :white_check_mark: |  |
| Join count | Active | 364,35 μs | N/A | - | - | - | Count the joined rows returned by the users and orders join. |
| Sequence CASE/WHERE matrix | Active | 852,03 μs | N/A | - | - | - | Evaluate sequence values inside CASE and WHERE predicates. |
| Sequence current value | Active | 350,28 μs | N/A | - | - | - | Read the current value from a database sequence after consumption. |
| Sequence expression filter | Active | 1.185,26 μs | N/A | - | - | - | Use a sequence expression inside a filtered query. |
| Sequence insert expression | Active | 1.370,58 μs | N/A | - | - | - | Insert rows using a sequence expression inside VALUES. |
| Sequence insert round-trip | Active | 1.538,18 μs | N/A | - | - | - | Insert rows using sequence-generated keys and read them back. |
| Sequence join aggregate | Active | 2.367,56 μs | N/A | - | - | - | Join sequence-driven rows and aggregate the results. |
| Sequence next value | Active | 271,77 μs | 14.024,40 μs | 13.752,63 μs | 98,06% | :white_check_mark: |  |
| Sequence select projection | Active | 240,38 μs | N/A | - | - | - | Project the next sequence value in a SELECT query. |
| Sequence temporal matrix | Active | 769,08 μs | N/A | - | - | - | Combine sequence values with temporal expressions. |
| Stored procedure call | Active | 331,80 μs | 3,50 μs | -328,30 μs | -9380% | :x: | Benchmark for calling a registered stored procedure in the mock runtime. |
| Typed field and function blend | Active | 3.233,98 μs | 39.262,36 μs | 36.028,38 μs | 91,76% | :white_check_mark: | Typed inserts followed by common scalar functions over numeric, text, and temporal columns. |
| Typed field calculation matrix | Active | 1.818,90 μs | 28.864,74 μs | 27.045,84 μs | 93,7% | :white_check_mark: | Large projection query over typed columns with casts, arithmetic, and predicates. |
| Typed field cast calculation matrix | Active | 1.636,88 μs | 25.311,96 μs | 23.675,08 μs | 93,53% | :white_check_mark: | Typed inserts followed by casts, arithmetic, and boolean-style calculations. |
| Typed field compound predicate matrix | Active | 1.045,68 μs | 28.344,20 μs | 27.298,53 μs | 96,31% | :white_check_mark: | Typed inserts followed by a compound predicate count over text and null checks. |
| Typed field function matrix | Active | 1.355,78 μs | 24.377,88 μs | 23.022,10 μs | 94,44% | :white_check_mark: | Large projection query over typed columns with common SQL functions. |
| Typed field null comparison matrix | Active | 1.589,64 μs | 26.512,55 μs | 24.922,91 μs | 94% | :white_check_mark: | Typed inserts followed by null-handling and comparison predicates. |
| Typed field predicate matrix | Active | 1.259,70 μs | 27.484,73 μs | 26.225,03 μs | 95,42% | :white_check_mark: | Typed inserts followed by LIKE, BETWEEN, and null predicates. |
| Typed field storage matrix | Active | 1.787,43 μs | 32.354,78 μs | 30.567,36 μs | 94,48% | :white_check_mark: | Insert and read back a wide typed column matrix with boundary values. |
| Typed field text case matrix | Active | 1.473,04 μs | 25.518,72 μs | 24.045,68 μs | 94,23% | :white_check_mark: | Typed inserts followed by case conversion, trimming, and text predicates. |
| Typed field text length matrix | Active | 1.731,01 μs | 23.017,98 μs | 21.286,97 μs | 92,48% | :white_check_mark: | Typed inserts followed by text length, trim, and comparison projections. |
| Update by PK | Active | 883,58 μs | 21.726,56 μs | 20.842,98 μs | 95,93% | :white_check_mark: |  |
| Update/delete round trip | Active | 1.022,97 μs | 26.174,30 μs | 25.151,33 μs | 96,09% | :white_check_mark: | Update one row and delete another row in a single benchmark flow. |
| Upsert | Active | 940,58 μs | 25.797,08 μs | 24.856,50 μs | 96,35% | :white_check_mark: |  |
| **Dialect** |  |  |  |  |  |  |  |
| APPROX_COUNT_DISTINCT | Active | 250,25 μs | N/A | - | - | - | Benchmark for APPROX_COUNT_DISTINCT. |
| Compression | Active | 231,64 μs | N/A | - | - | - | Benchmark for COMPRESS and DECOMPRESS. |
| DB2 alias math | Active | 6,64 μs | N/A | - | - | - | Benchmark for ABSVAL, MOD, TRUNC, and TRUNCATE. |
| Execute block SQLSTATE 23000 | Active | N/A | N/A | - | - | - | Firebird EXECUTE BLOCK benchmark that traps SQLSTATE 23000. |
| Firebird alias math | Active | 7,36 μs | N/A | - | - | - | Benchmark for ABSVAL, BIN, COSH, SINH, TANH, and TRUNC. |
| FORMAT | Active | 6,63 μs | N/A | - | - | - | Benchmark for FORMAT. |
| FORMATMESSAGE | Active | 5,64 μs | N/A | - | - | - | Benchmark for FORMATMESSAGE. |
| Greatest/least/mod | Active | 357,25 μs | N/A | - | - | - | Benchmark for GREATEST, LEAST, and MOD. |
| ISJSON | Active | 6,48 μs | N/A | - | - | - | Benchmark for ISJSON. |
| Math COT | Active | 252,90 μs | N/A | - | - | - | Benchmark for COT and related inverse-trigonometric math. |
| Math functions | Active | 779,28 μs | N/A | - | - | - | Benchmark for ABS, CEIL/CEILING, DEGREES, FLOOR, LN/LOG10, POWER, RADIANS, ROUND, SIGN, SQRT, and SQUARE. |
| Math LOG2 | Active | 5,68 μs | N/A | - | - | - | Benchmark for LOG2. |
| Math LOG base | Active | 234,63 μs | N/A | - | - | - | Benchmark for an explicit-base LOG function. |
| Math PI | Active | 252,22 μs | N/A | - | - | - | Benchmark for PI. |
| Math RAND | Active | 8,00 μs | N/A | - | - | - | Benchmark for RAND. |
| Math remainder | Active | 6,12 μs | N/A | - | - | - | Benchmark for REMAINDER or MOD-style math operations. |
| Math transcendental functions | Active | 612,98 μs | N/A | - | - | - | Benchmark for ACOS, ASIN, ATAN, ATAN2, COS, EXP, SIN, and TAN. |
| Math TRUNC | Active | 5,66 μs | N/A | - | - | - | Benchmark for TRUNC and optional scale variants. |
| MySQL utility math | Active | 7,43 μs | N/A | - | - | - | Benchmark for BIN, GREATEST, LEAST, LOG2, MOD, POW, and TRUNCATE. |
| Parse family | Active | 240,74 μs | N/A | - | - | - | Benchmark for PARSE, TRY_CONVERT, and TRY_PARSE. |
| Parse string aggregate within group | Active | N/A | N/A | - | - | - | Parser benchmark for ordered-set aggregate syntax. |
| Percentile aggregate functions | Active | 7,90 μs | N/A | - | - | - | Benchmark for PERCENTILE_CONT and PERCENTILE_DISC. |
| SCOPE_IDENTITY | Active | 215,26 μs | N/A | - | - | - | Benchmark for SCOPE_IDENTITY. |
| SOUNDEX | Active | 265,14 μs | N/A | - | - | - | Benchmark for SOUNDEX and DIFFERENCE. |
| SQL Server aggregate functions | Active | 224,80 μs | N/A | - | - | - | Benchmark for SQL Server aggregate scalar functions. |
| SQL Server context functions | Active | 229,86 μs | N/A | - | - | - | Benchmark for SQL Server context scalar functions. |
| SQL Server metadata functions | Active | 1.063,54 μs | N/A | - | - | - | Benchmark for SQL Server metadata scalar functions. |
| SQL Server session functions | Active | 247,98 μs | N/A | - | - | - | Benchmark for SQL Server session scalar functions. |
| SQL Server special functions | Active | 278,28 μs | N/A | - | - | - | Benchmark for SQL Server special scalar functions. |
| SQL Server system functions | Active | 251,12 μs | N/A | - | - | - | Benchmark for SQL Server system scalar functions. |
| SQL Server transaction state functions | Active | 254,00 μs | N/A | - | - | - | Benchmark for SQL Server transaction-state scalar functions. |
| String aggregate | Active | 277,72 μs | 1.246,63 μs | 968,91 μs | 77,72% | :white_check_mark: |  |
| String aggregate custom separator | Active | 331,30 μs | 1.339,25 μs | 1.007,95 μs | 75,26% | :white_check_mark: | Aggregate concatenation with custom separator benchmark. |
| String aggregate distinct | Active | 369,80 μs | 1.437,20 μs | 1.067,40 μs | 74,27% | :white_check_mark: | DISTINCT aggregate concatenation benchmark. |
| String aggregate group case matrix | Active | 525,07 μs | N/A | - | - | - | Grouped string aggregation matrix with CASE and COALESCE. |
| String aggregate large group | Active | 315,85 μs | 1.606,28 μs | 1.290,43 μs | 80,34% | :white_check_mark: | Large-group concatenation benchmark to stress aggregation engine. |
| String aggregate ordered | Active | 321,48 μs | 1.036,59 μs | 715,11 μs | 68,99% | :white_check_mark: | Ordered STRING_AGG / GROUP_CONCAT / LISTAGG benchmark. |
| String aggregate summary matrix | Active | 531,73 μs | N/A | - | - | - | Summary matrix combining ordered concatenation and row-count checks. |
| String aggregation group case matrix | Active | 492,94 μs | N/A | - | - | - | Alias benchmark for the grouped string aggregation matrix. |
| String aggregation summary matrix | Deprecated | 608,74 μs | N/A | - | - | - | Alias benchmark for the string aggregation summary matrix. |
| String aggregation variants | Active | 736,36 μs | N/A | - | - | - | Composite benchmark for the plain, ordered, distinct, custom-separator, and large-group string aggregation flows. |
| String basic functions | Active | 227,18 μs | N/A | - | - | - | Benchmark for LEN, LTRIM, RTRIM, and UNICODE. |
| STRING_ESCAPE | Active | 7,70 μs | N/A | - | - | - | Benchmark for STRING_ESCAPE. |
| SQL Server string metadata functions | Active | 248,93 μs | N/A | - | - | - | Benchmark for PARSENAME, QUOTENAME, and STR. |
| SQL Server string utility functions | Active | 237,94 μs | N/A | - | - | - | Benchmark for ASCII, CHARINDEX, BINARY_CHECKSUM, CHECKSUM, REPLICATE, REVERSE, SPACE, and STUFF. |
| TRANSLATE | Active | 7,40 μs | N/A | - | - | - | Benchmark for TRANSLATE. |
| **Json** |  |  |  |  |  |  |  |
| JSON each from array | Active | 271,00 μs | N/A | - | - | - | Read rows from json_each over a JSON array. |
| JSON each from object | Active | 288,78 μs | N/A | - | - | - | Read rows from json_each over a JSON object. |
| JSON insert cast | Active | 255,10 μs | 1.200,10 μs | 945,00 μs | 78,74% | :white_check_mark: | JSON insert/extract flow including type coercion and cast overhead. |
| JSON insert cast returns null | Active | 236,38 μs | N/A | - | - | - | Alias benchmark for the JSON insert/cast flow when the provider returns null. |
| JSON missing path read | Active | 260,86 μs | N/A | - | - | - | Path-oriented JSON extraction when the target path is absent. |
| JSON missing path returns null | Deprecated | 293,89 μs | N/A | - | - | - | Alias benchmark for a missing JSON path that returns null. |
| JSON_MODIFY replace | Active | 6,33 μs | N/A | - | - | - | Replace a nested JSON value with JSON_MODIFY. |
| JSON path read | Active | 279,01 μs | 1.535,90 μs | 1.256,89 μs | 81,83% | :white_check_mark: | Path-oriented JSON extraction with nested traversal. |
| JSON_QUERY root fragment | Active | 7,00 μs | N/A | - | - | - | Read a raw root fragment with JSON_QUERY. |
| JSON scalar read | Active | 252,58 μs | 1.151,03 μs | 898,45 μs | 78,06% | :white_check_mark: | JSON_VALUE / JSON_EXTRACT / operator-based scalar access. |
| JSON tree structure | Active | 5,83 μs | N/A | - | - | - | Read rows from json_tree over JSON. |
| JSON typed field matrix | Active | 1.824,32 μs | 27.076,23 μs | 25.251,91 μs | 93,26% | :white_check_mark: | Large projection query over JSON profile columns and typed fields. |
| OPENJSON array | Active | 5,60 μs | N/A | - | - | - | Read rows from OPENJSON over a JSON array. |
| Parse JSON extract | Active | N/A | N/A | - | - | - | Parser benchmark for JSON path extraction expressions. |
| **Setup** |  |  |  |  |  |  |  |
| Create schema | Active | 264,43 μs | 14.148,76 μs | 13.884,34 μs | 98,13% | :white_check_mark: |  |
| Create table | Active | 254,14 μs | 13.464,18 μs | 13.210,04 μs | 98,11% | :white_check_mark: | Create the benchmark users table. |
| Create table with FK | Active | 422,45 μs | 25.738,90 μs | 25.316,45 μs | 98,36% | :white_check_mark: | Create the benchmark users and orders tables with a foreign-key relationship. |
| Create table with FK insert | Active | 446,87 μs | 29.735,74 μs | 29.288,87 μs | 98,5% | :white_check_mark: | Create the foreign-key tables and insert a referenced row. |
| Drop table | Active | 246,94 μs | 10.895,23 μs | 10.648,29 μs | 97,73% | :white_check_mark: | Drop the benchmark users table created by the DDL workflow. |
| Insert in table with FK | Deprecated | 387,52 μs | N/A | - | - | - | Alias benchmark for the foreign-key table insert flow. |
| **Temporal** |  |  |  |  |  |  |  |
| Date scalar | Active | 110,36 μs | 2.172,80 μs | 2.062,44 μs | 94,92% | :white_check_mark: |  |
| Scalar temporal matrix | Active | 500,22 μs | N/A | - | - | - | Composite benchmark for date scalar, current timestamp, DATEADD, and current-time predicate/order flows. |
| Temporal arithmetic matrix | Active | 1.896,82 μs | 23.173,38 μs | 21.276,56 μs | 91,81% | :white_check_mark: | Large projection query over temporal arithmetic and fallback logic. |
| Temporal comparison matrix | Active | 1.747,38 μs | 27.280,52 μs | 25.533,14 μs | 93,59% | :white_check_mark: | Large projection query over temporal comparisons and fallback logic. |
| Temporal current timestamp | Active | 117,77 μs | 1.077,10 μs | 959,33 μs | 89,07% | :white_check_mark: | CURRENT_TIMESTAMP / NOW / GETDATE / SYSTIMESTAMP benchmark. |
| Temporal DATEADD | Active | 277,23 μs | 1.268,83 μs | 991,60 μs | 78,15% | :white_check_mark: | DATEADD / DATE_ADD / TIMESTAMPADD cross-dialect benchmark. |
| Temporal DATEDIFF_BIG | Active | 5,24 μs | N/A | - | - | - | DATEDIFF_BIG benchmark for large-span differences. |
| Temporal DATETRUNC | Active | 6,75 μs | N/A | - | - | - | DATETRUNC benchmark for SQL Server-compatible providers. |
| Temporal EOMONTH | Active | 6,74 μs | N/A | - | - | - | EOMONTH benchmark for month-end calculation. |
| Temporal field matrix | Active | 1.468,83 μs | 22.224,70 μs | 20.755,88 μs | 93,39% | :white_check_mark: | Large projection query over temporal columns and typed fields. |
| Temporal FROMPARTS | Active | 7,76 μs | N/A | - | - | - | DATEFROMPARTS, DATETIMEFROMPARTS, and related constructor benchmark. |
| Temporal NOW in ORDER BY | Active | 288,00 μs | 1.222,50 μs | 934,50 μs | 76,44% | :white_check_mark: | Sort/order benchmark involving current time expressions. |
| Temporal NOW in WHERE | Active | 141,42 μs | 1.374,68 μs | 1.233,26 μs | 89,71% | :white_check_mark: | Predicate evaluation with current time function. |
| Temporal time zone offset | Active | 4,42 μs | N/A | - | - | - | DATEPART, DATENAME, TODATETIMEOFFSET, and SWITCHOFFSET benchmark. |
| **Transactions** |  |  |  |  |  |  |  |
| Nested savepoint flow | Active | 946,66 μs | 23.402,96 μs | 22.456,30 μs | 95,95% | :white_check_mark: | Benchmark for nested savepoint orchestration in realistic transactional flows. |
| Parameter transaction commit | Active | 1.789,58 μs | 18.936,16 μs | 17.146,58 μs | 90,55% | :white_check_mark: | Commit typed parameter inserts inside a transaction. |
| Parameter transaction rollback | Active | 895,73 μs | 20.703,26 μs | 19.807,54 μs | 95,67% | :white_check_mark: | Roll back typed parameter inserts inside a transaction. |
| Release savepoint | Active | 65,88 μs | 2.642,82 μs | 2.576,94 μs | 97,51% | :white_check_mark: | Benchmark for RELEASE SAVEPOINT handling. |
| Rollback to savepoint | Active | 868,68 μs | 16.289,59 μs | 15.420,92 μs | 94,67% | :white_check_mark: | Benchmark for rollback-to-savepoint and snapshot restoration. |
| Savepoint create | Active | 68,58 μs | 1.850,66 μs | 1.782,09 μs | 96,29% | :white_check_mark: | Benchmark for SAVEPOINT creation cost and transaction state tracking. |
| Transactional update/delete commit | Active | 1.179,16 μs | 23.528,50 μs | 22.349,34 μs | 94,99% | :white_check_mark: | Commit an update/delete workflow inside one transaction. |
| Transaction commit | Active | 801,20 μs | 16.400,90 μs | 15.599,70 μs | 95,11% | :white_check_mark: |  |
| Transaction rollback | Active | 857,26 μs | 13.394,68 μs | 12.537,42 μs | 93,6% | :white_check_mark: |  |

Source files:
- ./../../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Npgsql_DbSqlLikeMem_Benchmarks-report.html
- ./../../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Npgsql_Testcontainers_Benchmarks-report.html

## SQLite

| Feature | Status | DbSqlLikeMem | Native | Diff | Percent | Result | Description |
|---|:---:|---:|---:|---:|---:|:---:|:---:|
| **AdvancedQuery** |  |  |  |  |  |  |  |
| Apply temporal composite | Active | 690,70 μs | 153,78 μs | -536,93 μs | -349,16% | :x: | Composite benchmark that combines CROSS APPLY, OUTER APPLY, and temporal joins. |
| Apply window temporal composite | Active | 692,76 μs | 275,83 μs | -416,94 μs | -151,16% | :x: | Composite benchmark that combines CROSS APPLY, OUTER APPLY, and window-temporal joins. |
| Batch returning insert | Deprecated | N/A | N/A | - | - | - | Alias benchmark for the batch insert returning flow. |
| BETWEEN predicate | Active | 242,58 μs | 33,12 μs | -209,46 μs | -632,43% | :x: | BETWEEN predicate benchmark over the seeded users table. |
| Cross apply projection | Active | 443,45 μs | 66,32 μs | -377,13 μs | -568,65% | :x: | Complex query benchmark using CROSS APPLY or LATERAL semantics. |
| CTE materialized hint | Active | 249,86 μs | 111,23 μs | -138,64 μs | -124,64% | :x: | CTE query that uses a MATERIALIZED hint when the provider supports it. |
| CTE simple | Active | 277,18 μs | 75,13 μs | -202,05 μs | -268,95% | :x: | Backlog benchmark for common table expressions. |
| Distinct LIKE order by ordinal matrix | Active | 302,62 μs | 46,45 μs | -256,17 μs | -551,5% | :x: | DISTINCT projection with a text filter ordered by ordinal position. |
| Distinct ON projection | Active | 5,84 μs | 0,83 μs | -5,01 μs | -607,88% | :x: | DISTINCT ON projection over users and orders. |
| Distinct order by ordinal matrix | Active | 241,32 μs | 53,75 μs | -187,57 μs | -348,97% | :x: | DISTINCT projection ordered by ordinal position. |
| Distinct projection | Active | 213,60 μs | 78,19 μs | -135,41 μs | -173,18% | :x: | Complex query benchmark for DISTINCT projection paths. |
| Equal predicate | Active | 250,32 μs | 38,02 μs | -212,30 μs | -558,39% | :x: | Equality predicate benchmark over the seeded users table. |
| FOR JSON PATH projection | Active | 3,78 μs | 0,85 μs | -2,93 μs | -344,71% | :x: | Projection benchmark for FOR JSON PATH over the users table. |
| Greater-than-or-equal predicate | Active | 242,44 μs | 35,55 μs | -206,89 μs | -581,97% | :x: | Greater-than-or-equal predicate benchmark over the seeded users table. |
| Greater-than predicate | Active | 240,72 μs | 27,20 μs | -213,52 μs | -785% | :x: | Greater-than predicate benchmark over the seeded users table. |
| Group by HAVING | Active | 344,10 μs | 86,33 μs | -257,77 μs | -298,59% | :x: | Complex query benchmark for GROUP BY ... HAVING. |
| Group by name having matrix | Active | 292,88 μs | 49,03 μs | -243,86 μs | -497,41% | :x: | Group users by Name with HAVING filtering. |
| Group by name initial matrix | Active | 671,92 μs | 178,23 μs | -493,69 μs | -277,01% | :x: | Group users by their initial letter and aggregate the counts. |
| Group by ordinal matrix | Active | 305,30 μs | 59,80 μs | -245,50 μs | -410,54% | :x: | Group users by ordinal position. |
| IN-list predicate | Active | 290,96 μs | 37,83 μs | -253,14 μs | -669,23% | :x: | IN-list predicate benchmark over the seeded users table. |
| Join cast null matrix | Active | 541,85 μs | 122,06 μs | -419,79 μs | -343,92% | :x: | Joined users-and-orders projection with casts and null handling. |
| Join cast text comparison matrix | Active | 611,08 μs | 108,15 μs | -502,93 μs | -465,03% | :x: | Joined users-and-orders projection with text casts and comparisons. |
| Join distinct case matrix | Active | 419,28 μs | 85,73 μs | -333,54 μs | -389,06% | :x: | Joined users-and-orders projection with DISTINCT counts and CASE expressions. |
| Join distinct HAVING matrix | Active | 524,32 μs | 88,23 μs | -436,09 μs | -494,26% | :x: | Joined users-and-orders projection with DISTINCT counts and HAVING filtering. |
| Join HAVING cast matrix | Active | 738,23 μs | 106,73 μs | -631,50 μs | -591,71% | :x: | Joined users-and-orders projection with HAVING filters and casts. |
| Join length numeric matrix | Active | 547,65 μs | 166,58 μs | -381,07 μs | -228,76% | :x: | Joined users-and-orders projection with text-length and numeric comparisons. |
| Join null aggregate matrix | Active | 640,48 μs | 141,80 μs | -498,68 μs | -351,67% | :x: | Joined users-and-orders projection with null-handling aggregates. |
| Join temporal matrix | Active | 649,04 μs | 121,06 μs | -527,98 μs | -436,13% | :x: | Joined temporal comparison matrix. |
| Join text case length matrix | Active | 590,83 μs | 124,52 μs | -466,31 μs | -374,48% | :x: | Joined users-and-orders projection with text-case, length, and aggregate comparisons. |
| Join typed expression matrix | Active | 711,78 μs | 163,46 μs | -548,31 μs | -335,44% | :x: | Joined users-and-orders projection with typed expressions and aggregates. |
| Join window aggregate temporal matrix | Active | 937,38 μs | 146,85 μs | -790,53 μs | -538,32% | :x: | Joined window, aggregate, and temporal matrix. |
| Join window matrix | Active | 507,74 μs | 102,58 μs | -405,17 μs | -394,99% | :x: | Joined window-function matrix. |
| Join window temporal matrix | Active | 786,50 μs | 126,18 μs | -660,33 μs | -523,34% | :x: | Joined window-function matrix with temporal comparisons. |
| Less-than-or-equal predicate | Active | 255,84 μs | 116,86 μs | -138,98 μs | -118,93% | :x: | Less-than-or-equal predicate benchmark over the seeded users table. |
| Less-than predicate | Active | 240,75 μs | 31,01 μs | -209,74 μs | -676,36% | :x: | Less-than predicate benchmark over the seeded users table. |
| LIKE predicate | Active | 1.104,75 μs | 35,98 μs | -1.068,78 μs | -2970,88% | :x: | LIKE predicate benchmark over the seeded users table. |
| Merge basic | Deprecated | N/A | N/A | - | - | - | Provider-specific alias for the upsert path. |
| Merge insert then update | Active | N/A | N/A | - | - | - | Insert a row with merge and then update the same row with a second merge. |
| Multi-join aggregate | Active | 441,34 μs | 114,68 μs | -326,66 μs | -284,84% | :x: | Complex query benchmark for repeated joins with aggregate cardinality. |
| Name pagination matrix | Active | 407,25 μs | 96,75 μs | -310,50 μs | -320,93% | :x: | Paginate a seeded users table ordered by Name. |
| Not equal predicate | Active | 268,02 μs | 35,90 μs | -232,12 μs | -646,59% | :x: | Not-equal predicate benchmark over the seeded users table. |
| NOT IN subquery NULL | Active | 384,43 μs | 56,68 μs | -327,75 μs | -578,24% | :x: | NOT IN subquery benchmark with a NULL branch. |
| NOT LIKE predicate | Active | 1.129,94 μs | 31,48 μs | -1.098,46 μs | -3489,39% | :x: | NOT LIKE predicate benchmark over the seeded users table. |
| Order by Name descending matrix | Active | 218,53 μs | 34,42 μs | -184,11 μs | -534,88% | :x: | Order the seeded users table by Name in descending order. |
| Order by Name matrix | Active | 208,90 μs | 35,88 μs | -173,03 μs | -482,3% | :x: | Order the seeded users table by Name. |
| Order by ordinal matrix | Active | 218,74 μs | 29,05 μs | -189,69 μs | -652,98% | :x: | Order the seeded users table by ordinal position. |
| Outer apply projection | Active | 264,48 μs | 178,83 μs | -85,65 μs | -47,89% | :x: | Complex query benchmark using OUTER APPLY or LEFT LATERAL semantics. |
| Paged name projection | Active | 249,10 μs | 180,92 μs | -68,18 μs | -37,69% | :x: | Complex query benchmark for ordered pagination across dialects. |
| Parse auto-dialect TOP/LIMIT/FETCH | Active | N/A | N/A | - | - | - | Parser benchmark for automatic pagination dialect adaptation. |
| Parse complex join | Active | N/A | N/A | - | - | - | Parser-focused benchmark for larger join trees and predicates. |
| Parse insert returning | Active | N/A | N/A | - | - | - | Parser benchmark for INSERT ... RETURNING flows. |
| Parse on conflict do update | Active | N/A | N/A | - | - | - | Parser benchmark for PostgreSQL/SQLite style UPSERT syntax handling. |
| Parse simple select | Active | N/A | N/A | - | - | - | Parser-focused benchmark to isolate simple SELECT parsing cost. |
| Partition pruning select | Active | 247,96 μs | 37,04 μs | -210,92 μs | -569,44% | :x: | Backlog benchmark for partition-pruned read paths. |
| Pivot count | Active | 1.698,00 μs | 83,09 μs | -1.614,91 μs | -1943,57% | :x: | Backlog benchmark for PIVOT/UNPIVOT style transformation. |
| Relational composite | Active | 4.285,48 μs | 518,92 μs | -3.766,55 μs | -725,84% | :x: | Composite benchmark that chains the core relational query flows. |
| Returning insert | Active | N/A | N/A | - | - | - | MariaDB-specific INSERT RETURNING benchmark; other providers fall back to a plain insert path. |
| Returning update | Deprecated | N/A | N/A | - | - | - | Provider-specific alias for a plain update/readback path when RETURNING or OUTPUT is unavailable. |
| Apply projection | Active | 679,05 μs | 168,74 μs | -510,31 μs | -302,42% | :x: | Combined CROSS APPLY and OUTER APPLY projection benchmark. |
| Select BETWEEN LIKE ORDER BY | Active | 1.130,54 μs | 60,20 μs | -1.070,34 μs | -1777,97% | :x: | Combined predicate and ordering benchmark using BETWEEN, LIKE, and ORDER BY. |
| Select correlated count | Active | 447,88 μs | 109,38 μs | -338,50 μs | -309,47% | :x: | Complex query benchmark using a correlated COUNT subquery in a predicate. |
| Select EXISTS predicate | Active | 326,02 μs | 94,98 μs | -231,04 μs | -243,25% | :x: | Complex query benchmark using EXISTS with a correlated subquery. |
| Select IN subquery | Active | 314,70 μs | 73,35 μs | -241,35 μs | -329,04% | :x: | Complex query benchmark using an IN sub-select predicate. |
| Select LEFT JOIN anti-join | Active | 347,09 μs | 83,43 μs | -263,66 μs | -316,05% | :x: | Complex query benchmark using LEFT JOIN ... IS NULL anti-join semantics. |
| Select NOT EXISTS predicate | Active | 303,08 μs | 84,65 μs | -218,43 μs | -258,04% | :x: | Complex query benchmark using NOT EXISTS with a correlated subquery. |
| Select NOT IN subquery | Active | 325,80 μs | 64,78 μs | -261,02 μs | -402,93% | :x: | Complex query benchmark using a NOT IN sub-select predicate. |
| Range and pivot | Active | 2.413,50 μs | 125,83 μs | -2.287,68 μs | -1818,14% | :x: | Combined range filtering and pivot-style aggregation benchmark. |
| Select scalar CASE matrix | Active | 535,53 μs | 104,83 μs | -430,70 μs | -410,88% | :x: | Complex query benchmark combining scalar subqueries and CASE expressions. |
| Select scalar subquery | Active | 228,44 μs | 42,65 μs | -185,79 μs | -435,62% | :x: | Complex query benchmark using a scalar sub-select. |
| Scalar subquery CASE matrix | Active | 576,74 μs | 114,51 μs | -462,23 μs | -403,66% | :x: | Scalar subquery CASE matrix benchmark. |
| Window functions | Active | 453,40 μs | 118,12 μs | -335,28 μs | -283,85% | :x: | Combined row-number, lag, and lead benchmark. |
| STRING_SPLIT projection | Active | 4,74 μs | 3,80 μs | -0,94 μs | -24,74% | :x: | Projection benchmark for STRING_SPLIT over a user email column. |
| UNION ALL projection | Active | 291,86 μs | 172,92 μs | -118,94 μs | -68,78% | :x: | Complex query benchmark for UNION ALL over compatible projections. |
| UNION projection | Active | 346,22 μs | 75,90 μs | -270,32 μs | -356,15% | :x: | Complex query benchmark for UNION over compatible projections. |
| Upsert insert then update | Active | N/A | N/A | - | - | - | Insert a row with upsert and then update the same row with a second upsert. |
| Window FIRST_VALUE and LAST_VALUE | Active | 368,88 μs | 128,57 μs | -240,30 μs | -186,89% | :x: | Backlog benchmark for first/last value window functions. |
| Window LAG | Active | 310,08 μs | 124,85 μs | -185,23 μs | -148,36% | :x: | Backlog benchmark for LAG/analytic window processing. |
| Window LEAD | Active | 316,20 μs | 92,20 μs | -224,00 μs | -242,95% | :x: | Backlog benchmark for LEAD/analytic window processing. |
| Window NTH_VALUE | Active | 319,56 μs | 77,44 μs | -242,12 μs | -312,65% | :x: | Backlog benchmark for NTH_VALUE window function. |
| Window NTILE | Active | 311,40 μs | 95,97 μs | -215,43 μs | -224,48% | :x: | Backlog benchmark for NTILE distribution windows. |
| Window PERCENT_RANK and CUME_DIST | Active | 380,10 μs | 109,14 μs | -270,96 μs | -248,27% | :x: | Backlog benchmark for percentile distribution windows. |
| Window RANK and DENSE_RANK | Active | 377,20 μs | 222,42 μs | -154,78 μs | -69,59% | :x: | Backlog benchmark for ranking window functions. |
| Window ROW_NUMBER | Active | 295,50 μs | 166,45 μs | -129,05 μs | -77,53% | :x: | Backlog benchmark for ROW_NUMBER window function. |
| **Batch** |  |  |  |  |  |  |  |
| Batch insert 10 | Active | 573,95 μs | 171,04 μs | -402,91 μs | -235,56% | :x: | Multi-statement / runner-oriented batch insert scenario. |
| Batch insert 100 | Active | 828,88 μs | 256,24 μs | -572,64 μs | -223,48% | :x: | Multi-statement / runner-oriented batch insert 100 scenario. |
| Batch mixed read/write | Active | 1.008,00 μs | 259,07 μs | -748,93 μs | -289,08% | :x: | Mixed DML and query batch flow closer to real application scripts. |
| Batch non-query | Active | 629,32 μs | 257,26 μs | -372,06 μs | -144,62% | :x: | Benchmark for pure non-query batch execution. |
| Batch reader multi-result | Active | 932,52 μs | 223,36 μs | -709,16 μs | -317,5% | :x: | ExecuteReader and multi-result batch flow. |
| Batch row count in batch | Deprecated | 403,78 μs | 316,81 μs | -86,96 μs | -27,45% | :x: | Alias benchmark for the batched row-count flow. |
| Batch scalar | Active | 922,98 μs | 231,12 μs | -691,86 μs | -299,35% | :x: | Multi-statement scalar pipeline benchmark. |
| Batch transaction control | Active | 470,78 μs | 256,90 μs | -213,88 μs | -83,25% | :x: | Batch flow with BEGIN/COMMIT/ROLLBACK or equivalent transaction control. |
| Insert batch 10 | Active | 1.238,54 μs | 234,00 μs | -1.004,54 μs | -429,29% | :x: | New benchmark for smaller batch size to complement InsertBatch100. |
| Insert batch 100 | Active | 4.368,34 μs | 528,35 μs | -3.839,99 μs | -726,79% | :x: |  |
| Insert batch 100 parallel | Active | 5.676,56 μs | 2.465,58 μs | -3.210,98 μs | -130,23% | :x: | Priority benchmark to measure concurrent batch insert throughput. |
| Parse multi-statement batch | Active | N/A | N/A | - | - | - | Parser benchmark for multi-statement scripts and batch splitting. |
| Row count in batch | Active | 403,93 μs | 232,71 μs | -171,22 μs | -73,57% | :x: | Rowcount tracking across batch statements. |
| **Core** |  |  |  |  |  |  |  |
| All rows count | Active | 360,84 μs | 55,10 μs | -305,74 μs | -554,88% | :x: | Count the rows returned by a select over the seeded users table. |
| All rows snapshot | Active | 393,60 μs | 171,93 μs | -221,67 μs | -128,93% | :x: | Capture the ordered Name snapshot returned by a select over the seeded users table. |
| Check constraints invalid insert | Active | 939,33 μs | 479,63 μs | -459,70 μs | -95,85% | :x: | Attempt an insert that violates a CHECK constraint. |
| Check constraints invalid update | Active | 1.619,10 μs | 407,75 μs | -1.211,35 μs | -297,08% | :x: | Attempt an update that violates a CHECK constraint. |
| Check constraints valid insert | Active | 2.166,54 μs | 424,24 μs | -1.742,30 μs | -410,69% | :x: | Insert a row that satisfies the configured CHECK constraints. |
| Connection open | Active | 47,83 μs | 70,02 μs | 22,19 μs | 31,7% | :white_check_mark: |  |
| Delete by PK | Active | 1.098,38 μs | 182,63 μs | -915,76 μs | -501,44% | :x: |  |
| Insert custom start id | Active | 1.067,74 μs | 270,62 μs | -797,12 μs | -294,55% | :x: | Insert rows starting from a custom id. |
| Insert default columns | Active | 1.058,54 μs | 305,66 μs | -752,88 μs | -246,31% | :x: | Insert a row while omitting the default-backed columns. |
| Insert NOT NULL without default | Active | 744,65 μs | 244,83 μs | -499,83 μs | -204,16% | :x: | Attempt an insert that omits a required NOT NULL column. |
| Insert nullable columns | Active | 1.029,72 μs | 329,83 μs | -699,90 μs | -212,2% | :x: | Insert a row while omitting nullable columns. |
| Insert single row | Active | 823,48 μs | 184,88 μs | -638,60 μs | -345,42% | :x: |  |
| Parameter date and currency matrix | Active | 1.044,20 μs | 375,48 μs | -668,72 μs | -178,1% | :x: | Benchmark for typed parameter projection across date and currency values. |
| Parameter insert null round trip | Active | 1.297,08 μs | 492,14 μs | -804,94 μs | -163,56% | :x: | Benchmark for inserting nullable typed parameters and reading them back. |
| Parameter insert round trip | Active | 2.137,00 μs | 487,06 μs | -1.649,94 μs | -338,75% | :x: | Benchmark for inserting rows with typed parameters and reading them back. |
| Parameter insert single | Active | 1.297,55 μs | 293,40 μs | -1.004,15 μs | -342,25% | :x: | Benchmark for binding parameters in a single-row INSERT. |
| Parameter projection | Active | 1.077,66 μs | 637,18 μs | -440,48 μs | -69,13% | :x: | Benchmark for binding a broad set of parameter types in a scalar projection. |
| Parameter round trip matrix | Active | 1.476,78 μs | 279,52 μs | -1.197,25 μs | -428,32% | :x: | Benchmark for a typed insert/select round trip over user columns. |
| Parameter select by id | Active | 282,00 μs | 41,23 μs | -240,78 μs | -584,05% | :x: | Benchmark for a parameterized lookup by id over a seeded users table. |
| Parameter select by name | Active | 320,42 μs | 75,10 μs | -245,32 μs | -326,66% | :x: | Benchmark for a parameterized lookup by name over a seeded users table. |
| Parameter type matrix | Active | 1.223,88 μs | 418,82 μs | -805,06 μs | -192,22% | :x: | Benchmark for typed parameter projection across text, numeric, temporal, GUID, and binary values. |
| Parameter update/delete round trip | Active | 1.096,85 μs | 219,70 μs | -877,15 μs | -399,25% | :x: | Parameterized update and delete round trip over the users table. |
| Row count after insert | Active | 378,44 μs | 279,88 μs | -98,56 μs | -35,22% | :x: | ROWCOUNT/ROW_COUNT/CHANGES style post-insert tracking. |
| Row count after select | Active | 153,70 μs | 45,33 μs | -108,37 μs | -239,11% | :x: | FOUND_ROWS()/rowcount-style post-select tracking. |
| Row count after update | Active | 469,12 μs | 198,28 μs | -270,85 μs | -136,6% | :x: | ROWCOUNT/ROW_COUNT/CHANGES style post-update tracking. |
| Select by PK | Active | 258,32 μs | 50,84 μs | -207,48 μs | -408,1% | :x: |  |
| Select join | Active | 317,62 μs | 48,33 μs | -269,30 μs | -557,26% | :x: |  |
| Join count | Active | 372,93 μs | 46,50 μs | -326,43 μs | -701,99% | :x: | Count the joined rows returned by the users and orders join. |
| Sequence CASE/WHERE matrix | Active | pending | pending | - | - | - | Evaluate sequence values inside CASE and WHERE predicates. |
| Sequence current value | Active | pending | pending | - | - | - | Read the current value from a database sequence after consumption. |
| Sequence expression filter | Active | pending | pending | - | - | - | Use a sequence expression inside a filtered query. |
| Sequence insert expression | Active | pending | pending | - | - | - | Insert rows using a sequence expression inside VALUES. |
| Sequence insert round-trip | Active | pending | pending | - | - | - | Insert rows using sequence-generated keys and read them back. |
| Sequence join aggregate | Active | pending | pending | - | - | - | Join sequence-driven rows and aggregate the results. |
| Sequence next value | Active | pending | pending | - | - | - |  |
| Sequence select projection | Active | pending | pending | - | - | - | Project the next sequence value in a SELECT query. |
| Sequence temporal matrix | Active | pending | pending | - | - | - | Combine sequence values with temporal expressions. |
| Stored procedure call | Active | 451,78 μs | 0,88 μs | -450,90 μs | -51531,43% | :x: | Benchmark for calling a registered stored procedure in the mock runtime. |
| Typed field and function blend | Active | 4.073,68 μs | 245,50 μs | -3.828,18 μs | -1559,34% | :x: | Typed inserts followed by common scalar functions over numeric, text, and temporal columns. |
| Typed field calculation matrix | Active | 1.853,80 μs | 247,41 μs | -1.606,39 μs | -649,28% | :x: | Large projection query over typed columns with casts, arithmetic, and predicates. |
| Typed field cast calculation matrix | Active | 1.762,18 μs | 261,40 μs | -1.500,78 μs | -574,13% | :x: | Typed inserts followed by casts, arithmetic, and boolean-style calculations. |
| Typed field compound predicate matrix | Active | 1.254,00 μs | 200,80 μs | -1.053,20 μs | -524,5% | :x: | Typed inserts followed by a compound predicate count over text and null checks. |
| Typed field function matrix | Active | 1.998,70 μs | 242,09 μs | -1.756,61 μs | -725,6% | :x: | Large projection query over typed columns with common SQL functions. |
| Typed field null comparison matrix | Active | 1.821,10 μs | 205,28 μs | -1.615,82 μs | -787,15% | :x: | Typed inserts followed by null-handling and comparison predicates. |
| Typed field predicate matrix | Active | 1.408,24 μs | 232,78 μs | -1.175,46 μs | -504,97% | :x: | Typed inserts followed by LIKE, BETWEEN, and null predicates. |
| Typed field storage matrix | Active | 2.103,30 μs | 535,97 μs | -1.567,33 μs | -292,43% | :x: | Insert and read back a wide typed column matrix with boundary values. |
| Typed field text case matrix | Active | 1.880,02 μs | 257,16 μs | -1.622,86 μs | -631,07% | :x: | Typed inserts followed by case conversion, trimming, and text predicates. |
| Typed field text length matrix | Active | 2.057,54 μs | 333,92 μs | -1.723,62 μs | -516,18% | :x: | Typed inserts followed by text length, trim, and comparison projections. |
| Update by PK | Active | 971,87 μs | 231,72 μs | -740,15 μs | -319,42% | :x: |  |
| Update/delete round trip | Active | 1.244,25 μs | 207,62 μs | -1.036,63 μs | -499,29% | :x: | Update one row and delete another row in a single benchmark flow. |
| Upsert | Active | 1.200,03 μs | 215,67 μs | -984,36 μs | -456,42% | :x: |  |
| **Dialect** |  |  |  |  |  |  |  |
| APPROX_COUNT_DISTINCT | Active | 281,78 μs | 145,53 μs | -136,25 μs | -93,63% | :x: | Benchmark for APPROX_COUNT_DISTINCT. |
| Compression | Active | 274,44 μs | 141,54 μs | -132,90 μs | -93,9% | :x: | Benchmark for COMPRESS and DECOMPRESS. |
| DB2 alias math | Active | 9,32 μs | 1,54 μs | -7,78 μs | -505,52% | :x: | Benchmark for ABSVAL, MOD, TRUNC, and TRUNCATE. |
| Execute block SQLSTATE 23000 | Active | N/A | N/A | - | - | - | Firebird EXECUTE BLOCK benchmark that traps SQLSTATE 23000. |
| Firebird alias math | Active | 9,90 μs | 0,71 μs | -9,19 μs | -1294,37% | :x: | Benchmark for ABSVAL, BIN, COSH, SINH, TANH, and TRUNC. |
| FORMAT | Active | 8,30 μs | 3,24 μs | -5,06 μs | -156,17% | :x: | Benchmark for FORMAT. |
| FORMATMESSAGE | Active | 9,32 μs | 4,48 μs | -4,84 μs | -108,15% | :x: | Benchmark for FORMATMESSAGE. |
| Greatest/least/mod | Active | 10,45 μs | 2,16 μs | -8,29 μs | -383,8% | :x: | Benchmark for GREATEST, LEAST, and MOD. |
| ISJSON | Active | 7,60 μs | 1,33 μs | -6,28 μs | -473,58% | :x: | Benchmark for ISJSON. |
| Math COT | Active | 9,28 μs | 1,91 μs | -7,37 μs | -385,6% | :x: | Benchmark for COT and related inverse-trigonometric math. |
| Math functions | Active | 757,35 μs | 57,93 μs | -699,43 μs | -1207,47% | :x: | Benchmark for ABS, CEIL/CEILING, DEGREES, FLOOR, LN/LOG10, POWER, RADIANS, ROUND, SIGN, SQRT, and SQUARE. |
| Math LOG2 | Active | 12,80 μs | 1,01 μs | -11,79 μs | -1167,33% | :x: | Benchmark for LOG2. |
| Math LOG base | Active | 11,85 μs | 1,02 μs | -10,83 μs | -1056,1% | :x: | Benchmark for an explicit-base LOG function. |
| Math PI | Active | 10,48 μs | 2,10 μs | -8,38 μs | -398,81% | :x: | Benchmark for PI. |
| Math RAND | Active | 9,18 μs | 2,42 μs | -6,75 μs | -278,35% | :x: | Benchmark for RAND. |
| Math remainder | Active | 9,70 μs | 1,20 μs | -8,50 μs | -708,33% | :x: | Benchmark for REMAINDER or MOD-style math operations. |
| Math transcendental functions | Active | 10,20 μs | 1,23 μs | -8,97 μs | -729,27% | :x: | Benchmark for ACOS, ASIN, ATAN, ATAN2, COS, EXP, SIN, and TAN. |
| Math TRUNC | Active | 10,30 μs | 1,40 μs | -8,90 μs | -635,71% | :x: | Benchmark for TRUNC and optional scale variants. |
| MySQL utility math | Active | 8,98 μs | 1,75 μs | -7,23 μs | -412,86% | :x: | Benchmark for BIN, GREATEST, LEAST, LOG2, MOD, POW, and TRUNCATE. |
| Parse family | Active | 266,88 μs | 187,48 μs | -79,41 μs | -42,35% | :x: | Benchmark for PARSE, TRY_CONVERT, and TRY_PARSE. |
| Parse string aggregate within group | Active | N/A | N/A | - | - | - | Parser benchmark for ordered-set aggregate syntax. |
| Percentile aggregate functions | Active | 6,58 μs | 3,25 μs | -3,33 μs | -102,31% | :x: | Benchmark for PERCENTILE_CONT and PERCENTILE_DISC. |
| SCOPE_IDENTITY | Active | 314,10 μs | 129,62 μs | -184,48 μs | -142,32% | :x: | Benchmark for SCOPE_IDENTITY. |
| SOUNDEX | Active | 278,38 μs | 122,33 μs | -156,05 μs | -127,56% | :x: | Benchmark for SOUNDEX and DIFFERENCE. |
| SQL Server aggregate functions | Active | 328,93 μs | 100,60 μs | -228,33 μs | -226,97% | :x: | Benchmark for SQL Server aggregate scalar functions. |
| SQL Server context functions | Active | 274,05 μs | 174,48 μs | -99,57 μs | -57,07% | :x: | Benchmark for SQL Server context scalar functions. |
| SQL Server metadata functions | Active | 340,34 μs | 145,58 μs | -194,76 μs | -133,78% | :x: | Benchmark for SQL Server metadata scalar functions. |
| SQL Server session functions | Active | 280,86 μs | 147,43 μs | -133,44 μs | -90,51% | :x: | Benchmark for SQL Server session scalar functions. |
| SQL Server special functions | Active | 304,88 μs | 126,66 μs | -178,22 μs | -140,71% | :x: | Benchmark for SQL Server special scalar functions. |
| SQL Server system functions | Active | 315,48 μs | 98,65 μs | -216,83 μs | -219,79% | :x: | Benchmark for SQL Server system scalar functions. |
| SQL Server transaction state functions | Active | 284,19 μs | 134,55 μs | -149,64 μs | -111,22% | :x: | Benchmark for SQL Server transaction-state scalar functions. |
| String aggregate | Active | 263,88 μs | 35,14 μs | -228,74 μs | -650,92% | :x: |  |
| String aggregate custom separator | Active | 293,48 μs | 138,56 μs | -154,92 μs | -111,8% | :x: | Aggregate concatenation with custom separator benchmark. |
| String aggregate distinct | Active | 301,09 μs | 61,76 μs | -239,33 μs | -387,52% | :x: | DISTINCT aggregate concatenation benchmark. |
| String aggregate group case matrix | Active | 452,32 μs | 87,02 μs | -365,30 μs | -419,79% | :x: | Grouped string aggregation matrix with CASE and COALESCE. |
| String aggregate large group | Active | 276,74 μs | 49,35 μs | -227,39 μs | -460,77% | :x: | Large-group concatenation benchmark to stress aggregation engine. |
| String aggregate ordered | Active | 303,25 μs | 51,06 μs | -252,19 μs | -493,91% | :x: | Ordered STRING_AGG / GROUP_CONCAT / LISTAGG benchmark. |
| String aggregate summary matrix | Active | 458,78 μs | 62,00 μs | -396,78 μs | -639,97% | :x: | Summary matrix combining ordered concatenation and row-count checks. |
| String aggregation group case matrix | Active | 470,18 μs | 99,04 μs | -371,14 μs | -374,74% | :x: | Alias benchmark for the grouped string aggregation matrix. |
| String aggregation summary matrix | Deprecated | 487,72 μs | 88,82 μs | -398,90 μs | -449,11% | :x: | Alias benchmark for the string aggregation summary matrix. |
| String aggregation variants | Active | 637,60 μs | 102,45 μs | -535,15 μs | -522,35% | :x: | Composite benchmark for the plain, ordered, distinct, custom-separator, and large-group string aggregation flows. |
| String basic functions | Active | 289,50 μs | 112,54 μs | -176,96 μs | -157,24% | :x: | Benchmark for LEN, LTRIM, RTRIM, and UNICODE. |
| STRING_ESCAPE | Active | 8,58 μs | 2,27 μs | -6,31 μs | -277,97% | :x: | Benchmark for STRING_ESCAPE. |
| SQL Server string metadata functions | Active | 269,60 μs | 140,64 μs | -128,96 μs | -91,7% | :x: | Benchmark for PARSENAME, QUOTENAME, and STR. |
| SQL Server string utility functions | Active | 313,06 μs | 160,34 μs | -152,72 μs | -95,25% | :x: | Benchmark for ASCII, CHARINDEX, BINARY_CHECKSUM, CHECKSUM, REPLICATE, REVERSE, SPACE, and STUFF. |
| TRANSLATE | Active | 8,30 μs | 0,35 μs | -7,95 μs | -2271,43% | :x: | Benchmark for TRANSLATE. |
| **Json** |  |  |  |  |  |  |  |
| JSON each from array | Active | 274,52 μs | 54,90 μs | -219,62 μs | -400,05% | :x: | Read rows from json_each over a JSON array. |
| JSON each from object | Active | 240,16 μs | 101,45 μs | -138,71 μs | -136,73% | :x: | Read rows from json_each over a JSON object. |
| JSON insert cast | Active | 147,42 μs | 66,20 μs | -81,22 μs | -122,69% | :x: | JSON insert/extract flow including type coercion and cast overhead. |
| JSON insert cast returns null | Active | 163,95 μs | 45,68 μs | -118,27 μs | -258,91% | :x: | Alias benchmark for the JSON insert/cast flow when the provider returns null. |
| JSON missing path read | Active | 154,40 μs | 28,20 μs | -126,20 μs | -447,52% | :x: | Path-oriented JSON extraction when the target path is absent. |
| JSON missing path returns null | Deprecated | 147,54 μs | 39,68 μs | -107,86 μs | -271,82% | :x: | Alias benchmark for a missing JSON path that returns null. |
| JSON_MODIFY replace | Active | 8,50 μs | 3,36 μs | -5,14 μs | -152,98% | :x: | Replace a nested JSON value with JSON_MODIFY. |
| JSON path read | Active | 162,94 μs | 88,54 μs | -74,40 μs | -84,03% | :x: | Path-oriented JSON extraction with nested traversal. |
| JSON_QUERY root fragment | Active | 11,12 μs | 1,72 μs | -9,40 μs | -546,51% | :x: | Read a raw root fragment with JSON_QUERY. |
| JSON scalar read | Active | 168,44 μs | 54,26 μs | -114,18 μs | -210,43% | :x: | JSON_VALUE / JSON_EXTRACT / operator-based scalar access. |
| JSON tree structure | Active | 293,22 μs | 47,90 μs | -245,32 μs | -512,15% | :x: | Read rows from json_tree over JSON. |
| JSON typed field matrix | Active | 1.578,84 μs | 486,72 μs | -1.092,12 μs | -224,38% | :x: | Large projection query over JSON profile columns and typed fields. |
| OPENJSON array | Active | 5,40 μs | 1,32 μs | -4,08 μs | -309,09% | :x: | Read rows from OPENJSON over a JSON array. |
| Parse JSON extract | Active | N/A | N/A | - | - | - | Parser benchmark for JSON path extraction expressions. |
| **Setup** |  |  |  |  |  |  |  |
| Create schema | Active | 241,38 μs | 150,76 μs | -90,62 μs | -60,11% | :x: |  |
| Create table | Active | 226,63 μs | 122,13 μs | -104,50 μs | -85,57% | :x: | Create the benchmark users table. |
| Create table with FK | Active | 446,63 μs | 214,08 μs | -232,55 μs | -108,63% | :x: | Create the benchmark users and orders tables with a foreign-key relationship. |
| Create table with FK insert | Active | 403,10 μs | 220,50 μs | -182,60 μs | -82,81% | :x: | Create the foreign-key tables and insert a referenced row. |
| Drop table | Active | 274,00 μs | 146,38 μs | -127,63 μs | -87,19% | :x: | Drop the benchmark users table created by the DDL workflow. |
| Insert in table with FK | Deprecated | 409,48 μs | 350,80 μs | -58,68 μs | -16,73% | :x: | Alias benchmark for the foreign-key table insert flow. |
| **Temporal** |  |  |  |  |  |  |  |
| Date scalar | Active | 142,07 μs | 64,28 μs | -77,79 μs | -121,03% | :x: |  |
| Scalar temporal matrix | Active | 441,90 μs | 112,74 μs | -329,16 μs | -291,96% | :x: | Composite benchmark for date scalar, current timestamp, DATEADD, and current-time predicate/order flows. |
| Temporal arithmetic matrix | Active | 1.848,35 μs | 395,82 μs | -1.452,53 μs | -366,97% | :x: | Large projection query over temporal arithmetic and fallback logic. |
| Temporal comparison matrix | Active | 1.743,15 μs | 597,12 μs | -1.146,03 μs | -191,93% | :x: | Large projection query over temporal comparisons and fallback logic. |
| Temporal current timestamp | Active | 121,90 μs | 74,22 μs | -47,68 μs | -64,24% | :x: | CURRENT_TIMESTAMP / NOW / GETDATE / SYSTIMESTAMP benchmark. |
| Temporal DATEADD | Active | 161,35 μs | 59,50 μs | -101,85 μs | -171,18% | :x: | DATEADD / DATE_ADD / TIMESTAMPADD cross-dialect benchmark. |
| Temporal DATEDIFF_BIG | Active | 8,03 μs | 1,48 μs | -6,55 μs | -442,23% | :x: | DATEDIFF_BIG benchmark for large-span differences. |
| Temporal DATETRUNC | Active | 8,20 μs | 0,98 μs | -7,23 μs | -741,03% | :x: | DATETRUNC benchmark for SQL Server-compatible providers. |
| Temporal EOMONTH | Active | 7,83 μs | 1,83 μs | -6,00 μs | -327,6% | :x: | EOMONTH benchmark for month-end calculation. |
| Temporal field matrix | Active | 1.477,44 μs | 283,18 μs | -1.194,26 μs | -421,73% | :x: | Large projection query over temporal columns and typed fields. |
| Temporal FROMPARTS | Active | 8,03 μs | 2,72 μs | -5,31 μs | -195,04% | :x: | DATEFROMPARTS, DATETIMEFROMPARTS, and related constructor benchmark. |
| Temporal NOW in ORDER BY | Active | 224,85 μs | 58,05 μs | -166,80 μs | -287,34% | :x: | Sort/order benchmark involving current time expressions. |
| Temporal NOW in WHERE | Active | 150,20 μs | 38,69 μs | -111,51 μs | -288,21% | :x: | Predicate evaluation with current time function. |
| Temporal time zone offset | Active | 9,03 μs | 2,08 μs | -6,95 μs | -333,89% | :x: | DATEPART, DATENAME, TODATETIMEOFFSET, and SWITCHOFFSET benchmark. |
| **Transactions** |  |  |  |  |  |  |  |
| Nested savepoint flow | Active | 946,70 μs | 405,74 μs | -540,96 μs | -133,33% | :x: | Benchmark for nested savepoint orchestration in realistic transactional flows. |
| Parameter transaction commit | Active | 1.856,52 μs | 718,72 μs | -1.137,80 μs | -158,31% | :x: | Commit typed parameter inserts inside a transaction. |
| Parameter transaction rollback | Active | 974,94 μs | 533,24 μs | -441,70 μs | -82,83% | :x: | Roll back typed parameter inserts inside a transaction. |
| Release savepoint | Active | 75,84 μs | 33,72 μs | -42,12 μs | -124,91% | :x: | Benchmark for RELEASE SAVEPOINT handling. |
| Rollback to savepoint | Active | 947,58 μs | 481,60 μs | -465,98 μs | -96,76% | :x: | Benchmark for rollback-to-savepoint and snapshot restoration. |
| Savepoint create | Active | 68,95 μs | 52,83 μs | -16,13 μs | -30,53% | :x: | Benchmark for SAVEPOINT creation cost and transaction state tracking. |
| Transactional update/delete commit | Active | 1.098,13 μs | 214,44 μs | -883,69 μs | -412,09% | :x: | Commit an update/delete workflow inside one transaction. |
| Transaction commit | Active | 816,24 μs | 490,40 μs | -325,84 μs | -66,44% | :x: |  |
| Transaction rollback | Active | 834,86 μs | 505,78 μs | -329,09 μs | -65,07% | :x: |  |

Source files:
- ./../../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Sqlite_DbSqlLikeMem_Benchmarks-report.html
- ./../../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Sqlite_Native_Benchmarks-report.html

## Firebird

| Feature | Status | DbSqlLikeMem | Testcontainers | Diff | Percent | Result | Description |
|---|:---:|---:|---:|---:|---:|:---:|:---:|
| **AdvancedQuery** |  |  |  |  |  |  |  |
| Apply temporal composite | Active | 1.085,80 μs | N/A | - | - | - | Composite benchmark that combines CROSS APPLY, OUTER APPLY, and temporal joins. |
| Apply window temporal composite | Active | 1.165,63 μs | N/A | - | - | - | Composite benchmark that combines CROSS APPLY, OUTER APPLY, and window-temporal joins. |
| Batch returning insert | Deprecated | N/A | N/A | - | - | - | Alias benchmark for the batch insert returning flow. |
| BETWEEN predicate | Active | 294,94 μs | N/A | - | - | - | BETWEEN predicate benchmark over the seeded users table. |
| Cross apply projection | Active | 499,22 μs | 6.584,19 μs | 6.084,97 μs | 92,42% | :white_check_mark: | Complex query benchmark using CROSS APPLY or LATERAL semantics. |
| CTE materialized hint | Active | 6,74 μs | N/A | - | - | - | CTE query that uses a MATERIALIZED hint when the provider supports it. |
| CTE simple | Active | 299,02 μs | 6.746,80 μs | 6.447,78 μs | 95,57% | :white_check_mark: | Backlog benchmark for common table expressions. |
| Distinct LIKE order by ordinal matrix | Active | 325,66 μs | N/A | - | - | - | DISTINCT projection with a text filter ordered by ordinal position. |
| Distinct ON projection | Active | 6,38 μs | N/A | - | - | - | DISTINCT ON projection over users and orders. |
| Distinct order by ordinal matrix | Active | 275,73 μs | N/A | - | - | - | DISTINCT projection ordered by ordinal position. |
| Distinct projection | Active | 272,78 μs | 7.173,30 μs | 6.900,52 μs | 96,2% | :white_check_mark: | Complex query benchmark for DISTINCT projection paths. |
| Equal predicate | Active | 280,34 μs | N/A | - | - | - | Equality predicate benchmark over the seeded users table. |
| FOR JSON PATH projection | Active | 6,03 μs | N/A | - | - | - | Projection benchmark for FOR JSON PATH over the users table. |
| Greater-than-or-equal predicate | Active | 288,65 μs | N/A | - | - | - | Greater-than-or-equal predicate benchmark over the seeded users table. |
| Greater-than predicate | Active | 279,30 μs | N/A | - | - | - | Greater-than predicate benchmark over the seeded users table. |
| Group by HAVING | Active | 382,73 μs | 6.448,58 μs | 6.065,86 μs | 94,06% | :white_check_mark: | Complex query benchmark for GROUP BY ... HAVING. |
| Group by name having matrix | Active | 342,70 μs | N/A | - | - | - | Group users by Name with HAVING filtering. |
| Group by name initial matrix | Active | 728,94 μs | N/A | - | - | - | Group users by their initial letter and aggregate the counts. |
| Group by ordinal matrix | Active | 371,70 μs | N/A | - | - | - | Group users by ordinal position. |
| IN-list predicate | Active | 301,45 μs | N/A | - | - | - | IN-list predicate benchmark over the seeded users table. |
| Join cast null matrix | Active | 720,85 μs | N/A | - | - | - | Joined users-and-orders projection with casts and null handling. |
| Join cast text comparison matrix | Active | 688,55 μs | N/A | - | - | - | Joined users-and-orders projection with text casts and comparisons. |
| Join distinct case matrix | Active | 489,28 μs | N/A | - | - | - | Joined users-and-orders projection with DISTINCT counts and CASE expressions. |
| Join distinct HAVING matrix | Active | 577,71 μs | N/A | - | - | - | Joined users-and-orders projection with DISTINCT counts and HAVING filtering. |
| Join HAVING cast matrix | Active | 723,50 μs | N/A | - | - | - | Joined users-and-orders projection with HAVING filters and casts. |
| Join length numeric matrix | Active | 685,54 μs | N/A | - | - | - | Joined users-and-orders projection with text-length and numeric comparisons. |
| Join null aggregate matrix | Active | 584,88 μs | N/A | - | - | - | Joined users-and-orders projection with null-handling aggregates. |
| Join temporal matrix | Active | 553,37 μs | N/A | - | - | - | Joined temporal comparison matrix. |
| Join text case length matrix | Active | 643,17 μs | N/A | - | - | - | Joined users-and-orders projection with text-case, length, and aggregate comparisons. |
| Join typed expression matrix | Active | 842,93 μs | N/A | - | - | - | Joined users-and-orders projection with typed expressions and aggregates. |
| Join window aggregate temporal matrix | Active | 817,22 μs | N/A | - | - | - | Joined window, aggregate, and temporal matrix. |
| Join window matrix | Active | 583,92 μs | N/A | - | - | - | Joined window-function matrix. |
| Join window temporal matrix | Active | 653,80 μs | N/A | - | - | - | Joined window-function matrix with temporal comparisons. |
| Less-than-or-equal predicate | Active | 316,70 μs | N/A | - | - | - | Less-than-or-equal predicate benchmark over the seeded users table. |
| Less-than predicate | Active | 257,95 μs | N/A | - | - | - | Less-than predicate benchmark over the seeded users table. |
| LIKE predicate | Active | 1.248,05 μs | N/A | - | - | - | LIKE predicate benchmark over the seeded users table. |
| Merge basic | Deprecated | N/A | 259.337,38 μs | - | - | - | Provider-specific alias for the upsert path. |
| Merge insert then update | Active | N/A | N/A | - | - | - | Insert a row with merge and then update the same row with a second merge. |
| Multi-join aggregate | Active | 483,22 μs | 6.438,53 μs | 5.955,30 μs | 92,49% | :white_check_mark: | Complex query benchmark for repeated joins with aggregate cardinality. |
| Name pagination matrix | Active | 467,85 μs | N/A | - | - | - | Paginate a seeded users table ordered by Name. |
| Not equal predicate | Active | 286,08 μs | N/A | - | - | - | Not-equal predicate benchmark over the seeded users table. |
| NOT IN subquery NULL | Active | 438,90 μs | N/A | - | - | - | NOT IN subquery benchmark with a NULL branch. |
| NOT LIKE predicate | Active | 1.133,62 μs | N/A | - | - | - | NOT LIKE predicate benchmark over the seeded users table. |
| Order by Name descending matrix | Active | 208,47 μs | N/A | - | - | - | Order the seeded users table by Name in descending order. |
| Order by Name matrix | Active | 258,24 μs | N/A | - | - | - | Order the seeded users table by Name. |
| Order by ordinal matrix | Active | 298,23 μs | N/A | - | - | - | Order the seeded users table by ordinal position. |
| Outer apply projection | Active | 469,85 μs | 7.644,53 μs | 7.174,67 μs | 93,85% | :white_check_mark: | Complex query benchmark using OUTER APPLY or LEFT LATERAL semantics. |
| Paged name projection | Active | 267,72 μs | 7.708,96 μs | 7.441,24 μs | 96,53% | :white_check_mark: | Complex query benchmark for ordered pagination across dialects. |
| Parse auto-dialect TOP/LIMIT/FETCH | Active | N/A | 4,64 μs | - | - | - | Parser benchmark for automatic pagination dialect adaptation. |
| Parse complex join | Active | N/A | 7,46 μs | - | - | - | Parser-focused benchmark for larger join trees and predicates. |
| Parse insert returning | Active | N/A | 6,94 μs | - | - | - | Parser benchmark for INSERT ... RETURNING flows. |
| Parse on conflict do update | Active | N/A | 7,32 μs | - | - | - | Parser benchmark for PostgreSQL/SQLite style UPSERT syntax handling. |
| Parse simple select | Active | N/A | 5,02 μs | - | - | - | Parser-focused benchmark to isolate simple SELECT parsing cost. |
| Partition pruning select | Active | 277,07 μs | 7.817,74 μs | 7.540,67 μs | 96,46% | :white_check_mark: | Backlog benchmark for partition-pruned read paths. |
| Pivot count | Active | 1.710,13 μs | 7.401,90 μs | 5.691,77 μs | 76,9% | :white_check_mark: | Backlog benchmark for PIVOT/UNPIVOT style transformation. |
| Relational composite | Active | 4.779,93 μs | N/A | - | - | - | Composite benchmark that chains the core relational query flows. |
| Returning insert | Active | N/A | 244.887,70 μs | - | - | - | MariaDB-specific INSERT RETURNING benchmark; other providers fall back to a plain insert path. |
| Returning update | Deprecated | N/A | 261.360,58 μs | - | - | - | Provider-specific alias for a plain update/readback path when RETURNING or OUTPUT is unavailable. |
| Apply projection | Active | 705,86 μs | N/A | - | - | - | Combined CROSS APPLY and OUTER APPLY projection benchmark. |
| Select BETWEEN LIKE ORDER BY | Active | 1.209,60 μs | 5.954,16 μs | 4.744,56 μs | 79,68% | :white_check_mark: | Combined predicate and ordering benchmark using BETWEEN, LIKE, and ORDER BY. |
| Select correlated count | Active | 673,32 μs | 7.341,56 μs | 6.668,24 μs | 90,83% | :white_check_mark: | Complex query benchmark using a correlated COUNT subquery in a predicate. |
| Select EXISTS predicate | Active | 369,24 μs | 6.162,10 μs | 5.792,86 μs | 94,01% | :white_check_mark: | Complex query benchmark using EXISTS with a correlated subquery. |
| Select IN subquery | Active | 365,13 μs | 6.969,47 μs | 6.604,35 μs | 94,76% | :white_check_mark: | Complex query benchmark using an IN sub-select predicate. |
| Select LEFT JOIN anti-join | Active | 391,12 μs | 6.136,58 μs | 5.745,46 μs | 93,63% | :white_check_mark: | Complex query benchmark using LEFT JOIN ... IS NULL anti-join semantics. |
| Select NOT EXISTS predicate | Active | 326,00 μs | 7.266,60 μs | 6.940,60 μs | 95,51% | :white_check_mark: | Complex query benchmark using NOT EXISTS with a correlated subquery. |
| Select NOT IN subquery | Active | 436,22 μs | 8.623,16 μs | 8.186,94 μs | 94,94% | :white_check_mark: | Complex query benchmark using a NOT IN sub-select predicate. |
| Range and pivot | Active | 3.198,25 μs | N/A | - | - | - | Combined range filtering and pivot-style aggregation benchmark. |
| Select scalar CASE matrix | Active | 640,48 μs | 7.185,42 μs | 6.544,95 μs | 91,09% | :white_check_mark: | Complex query benchmark combining scalar subqueries and CASE expressions. |
| Select scalar subquery | Active | 273,68 μs | 9.091,06 μs | 8.817,38 μs | 96,99% | :white_check_mark: | Complex query benchmark using a scalar sub-select. |
| Scalar subquery CASE matrix | Active | 613,23 μs | N/A | - | - | - | Scalar subquery CASE matrix benchmark. |
| Window functions | Active | 507,60 μs | N/A | - | - | - | Combined row-number, lag, and lead benchmark. |
| STRING_SPLIT projection | Active | 5,90 μs | N/A | - | - | - | Projection benchmark for STRING_SPLIT over a user email column. |
| UNION ALL projection | Active | 348,70 μs | 7.616,74 μs | 7.268,04 μs | 95,42% | :white_check_mark: | Complex query benchmark for UNION ALL over compatible projections. |
| UNION projection | Active | 379,22 μs | 6.738,42 μs | 6.359,20 μs | 94,37% | :white_check_mark: | Complex query benchmark for UNION over compatible projections. |
| Upsert insert then update | Active | N/A | N/A | - | - | - | Insert a row with upsert and then update the same row with a second upsert. |
| Window FIRST_VALUE and LAST_VALUE | Active | 362,58 μs | 6.303,85 μs | 5.941,28 μs | 94,25% | :white_check_mark: | Backlog benchmark for first/last value window functions. |
| Window LAG | Active | 256,40 μs | 7.492,74 μs | 7.236,34 μs | 96,58% | :white_check_mark: | Backlog benchmark for LAG/analytic window processing. |
| Window LEAD | Active | 295,31 μs | 5.675,15 μs | 5.379,84 μs | 94,8% | :white_check_mark: | Backlog benchmark for LEAD/analytic window processing. |
| Window NTH_VALUE | Active | 381,81 μs | 8.904,28 μs | 8.522,47 μs | 95,71% | :white_check_mark: | Backlog benchmark for NTH_VALUE window function. |
| Window NTILE | Active | 410,33 μs | 9.651,22 μs | 9.240,89 μs | 95,75% | :white_check_mark: | Backlog benchmark for NTILE distribution windows. |
| Window PERCENT_RANK and CUME_DIST | Active | 632,02 μs | 8.477,75 μs | 7.845,73 μs | 92,54% | :white_check_mark: | Backlog benchmark for percentile distribution windows. |
| Window RANK and DENSE_RANK | Active | 417,26 μs | 7.525,74 μs | 7.108,48 μs | 94,46% | :white_check_mark: | Backlog benchmark for ranking window functions. |
| Window ROW_NUMBER | Active | 323,15 μs | 7.179,46 μs | 6.856,31 μs | 95,5% | :white_check_mark: | Backlog benchmark for ROW_NUMBER window function. |
| **Batch** |  |  |  |  |  |  |  |
| Batch insert 10 | Active | 1.171,36 μs | 238.845,48 μs | 237.674,12 μs | 99,51% | :white_check_mark: | Multi-statement / runner-oriented batch insert scenario. |
| Batch insert 100 | Active | 2.955,50 μs | 249.808,70 μs | 246.853,20 μs | 98,82% | :white_check_mark: | Multi-statement / runner-oriented batch insert 100 scenario. |
| Batch mixed read/write | Active | 1.473,28 μs | 237.138,85 μs | 235.665,57 μs | 99,38% | :white_check_mark: | Mixed DML and query batch flow closer to real application scripts. |
| Batch non-query | Active | 741,87 μs | 264.741,04 μs | 263.999,17 μs | 99,72% | :white_check_mark: | Benchmark for pure non-query batch execution. |
| Batch reader multi-result | Active | 1.102,10 μs | 278.453,74 μs | 277.351,64 μs | 99,6% | :white_check_mark: | ExecuteReader and multi-result batch flow. |
| Batch row count in batch | Deprecated | 566,02 μs | N/A | - | - | - | Alias benchmark for the batched row-count flow. |
| Batch scalar | Active | 1.012,65 μs | 259.727,72 μs | 258.715,07 μs | 99,61% | :white_check_mark: | Multi-statement scalar pipeline benchmark. |
| Batch transaction control | Active | 461,87 μs | 273.828,56 μs | 273.366,69 μs | 99,83% | :white_check_mark: | Batch flow with BEGIN/COMMIT/ROLLBACK or equivalent transaction control. |
| Insert batch 10 | Active | 1.025,85 μs | 386.969,22 μs | 385.943,37 μs | 99,73% | :white_check_mark: | New benchmark for smaller batch size to complement InsertBatch100. |
| Insert batch 100 | Active | 3.623,60 μs | 1.831.861,06 μs | 1.828.237,46 μs | 99,8% | :white_check_mark: |  |
| Insert batch 100 parallel | Active | 4.487,78 μs | 1.594.862,18 μs | 1.590.374,40 μs | 99,72% | :white_check_mark: | Priority benchmark to measure concurrent batch insert throughput. |
| Parse multi-statement batch | Active | N/A | 8,64 μs | - | - | - | Parser benchmark for multi-statement scripts and batch splitting. |
| Row count in batch | Active | 448,30 μs | 287.142,33 μs | 286.694,03 μs | 99,84% | :white_check_mark: | Rowcount tracking across batch statements. |
| **Core** |  |  |  |  |  |  |  |
| All rows count | Active | 373,58 μs | N/A | - | - | - | Count the rows returned by a select over the seeded users table. |
| All rows snapshot | Active | 406,38 μs | N/A | - | - | - | Capture the ordered Name snapshot returned by a select over the seeded users table. |
| Check constraints invalid insert | Active | 731,93 μs | N/A | - | - | - | Attempt an insert that violates a CHECK constraint. |
| Check constraints invalid update | Active | 1.169,52 μs | N/A | - | - | - | Attempt an update that violates a CHECK constraint. |
| Check constraints valid insert | Active | 995,93 μs | N/A | - | - | - | Insert a row that satisfies the configured CHECK constraints. |
| Connection open | Active | 49,46 μs | 36.133,93 μs | 36.084,47 μs | 99,86% | :white_check_mark: |  |
| Delete by PK | Active | 869,46 μs | 276.489,08 μs | 275.619,62 μs | 99,69% | :white_check_mark: |  |
| Insert custom start id | Active | 1.016,75 μs | 305.302,08 μs | 304.285,33 μs | 99,67% | :white_check_mark: | Insert rows starting from a custom id. |
| Insert default columns | Active | 1.407,43 μs | N/A | - | - | - | Insert a row while omitting the default-backed columns. |
| Insert NOT NULL without default | Active | 452,38 μs | N/A | - | - | - | Attempt an insert that omits a required NOT NULL column. |
| Insert nullable columns | Active | 1.112,28 μs | N/A | - | - | - | Insert a row while omitting nullable columns. |
| Insert single row | Active | 909,20 μs | 283.593,52 μs | 282.684,32 μs | 99,68% | :white_check_mark: |  |
| Parameter date and currency matrix | Active | 914,80 μs | 261.073,12 μs | 260.158,32 μs | 99,65% | :white_check_mark: | Benchmark for typed parameter projection across date and currency values. |
| Parameter insert null round trip | Active | 1.358,63 μs | N/A | - | - | - | Benchmark for inserting nullable typed parameters and reading them back. |
| Parameter insert round trip | Active | 2.064,68 μs | N/A | - | - | - | Benchmark for inserting rows with typed parameters and reading them back. |
| Parameter insert single | Active | 1.079,80 μs | 256.270,35 μs | 255.190,55 μs | 99,58% | :white_check_mark: | Benchmark for binding parameters in a single-row INSERT. |
| Parameter projection | Active | 1,72 μs | 0,20 μs | -1,52 μs | -760% | :x: | Benchmark for binding a broad set of parameter types in a scalar projection. |
| Parameter round trip matrix | Active | 1.269,80 μs | 265.274,20 μs | 264.004,40 μs | 99,52% | :white_check_mark: | Benchmark for a typed insert/select round trip over user columns. |
| Parameter select by id | Active | 322,04 μs | 6.681,98 μs | 6.359,94 μs | 95,18% | :white_check_mark: | Benchmark for a parameterized lookup by id over a seeded users table. |
| Parameter select by name | Active | 344,44 μs | 7.809,11 μs | 7.464,67 μs | 95,59% | :white_check_mark: | Benchmark for a parameterized lookup by name over a seeded users table. |
| Parameter type matrix | Active | 2,42 μs | 0,28 μs | -2,14 μs | -764,29% | :x: | Benchmark for typed parameter projection across text, numeric, temporal, GUID, and binary values. |
| Parameter update/delete round trip | Active | 1.182,66 μs | N/A | - | - | - | Parameterized update and delete round trip over the users table. |
| Row count after insert | Active | 408,00 μs | 260.071,64 μs | 259.663,64 μs | 99,84% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-insert tracking. |
| Row count after select | Active | 234,28 μs | 6.733,23 μs | 6.498,95 μs | 96,52% | :white_check_mark: | FOUND_ROWS()/rowcount-style post-select tracking. |
| Row count after update | Active | 491,00 μs | 287.268,32 μs | 286.777,32 μs | 99,83% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-update tracking. |
| Select by PK | Active | 230,92 μs | 11.862,10 μs | 11.631,18 μs | 98,05% | :white_check_mark: |  |
| Select join | Active | 388,66 μs | 8.832,82 μs | 8.444,16 μs | 95,6% | :white_check_mark: |  |
| Join count | Active | 354,52 μs | N/A | - | - | - | Count the joined rows returned by the users and orders join. |
| Sequence CASE/WHERE matrix | Active | 1.226,28 μs | N/A | - | - | - | Evaluate sequence values inside CASE and WHERE predicates. |
| Sequence current value | Active | 1.161,35 μs | N/A | - | - | - | Read the current value from a database sequence after consumption. |
| Sequence expression filter | Active | 1.178,62 μs | N/A | - | - | - | Use a sequence expression inside a filtered query. |
| Sequence insert expression | Active | 1.452,99 μs | N/A | - | - | - | Insert rows using a sequence expression inside VALUES. |
| Sequence insert round-trip | Active | 1.758,94 μs | N/A | - | - | - | Insert rows using sequence-generated keys and read them back. |
| Sequence join aggregate | Active | 2.591,32 μs | N/A | - | - | - | Join sequence-driven rows and aggregate the results. |
| Sequence next value | Active | 870,25 μs | 70.349,15 μs | 69.478,90 μs | 98,76% | :white_check_mark: |  |
| Sequence select projection | Active | 589,42 μs | N/A | - | - | - | Project the next sequence value in a SELECT query. |
| Sequence temporal matrix | Active | 1.069,42 μs | N/A | - | - | - | Combine sequence values with temporal expressions. |
| Stored procedure call | Active | 341,78 μs | 1,78 μs | -340,00 μs | -19100,84% | :x: | Benchmark for calling a registered stored procedure in the mock runtime. |
| Typed field and function blend | Active | 3.618,00 μs | 365.315,68 μs | 361.697,68 μs | 99,01% | :white_check_mark: | Typed inserts followed by common scalar functions over numeric, text, and temporal columns. |
| Typed field calculation matrix | Active | 1.413,60 μs | 284.349,49 μs | 282.935,89 μs | 99,5% | :white_check_mark: | Large projection query over typed columns with casts, arithmetic, and predicates. |
| Typed field cast calculation matrix | Active | 1.490,52 μs | 289.125,03 μs | 287.634,51 μs | 99,48% | :white_check_mark: | Typed inserts followed by casts, arithmetic, and boolean-style calculations. |
| Typed field compound predicate matrix | Active | 1.149,90 μs | 294.302,26 μs | 293.152,36 μs | 99,61% | :white_check_mark: | Typed inserts followed by a compound predicate count over text and null checks. |
| Typed field function matrix | Active | 1.380,15 μs | 286.961,63 μs | 285.581,47 μs | 99,52% | :white_check_mark: | Large projection query over typed columns with common SQL functions. |
| Typed field null comparison matrix | Active | 1.351,12 μs | 295.007,43 μs | 293.656,31 μs | 99,54% | :white_check_mark: | Typed inserts followed by null-handling and comparison predicates. |
| Typed field predicate matrix | Active | 1.439,14 μs | 305.641,80 μs | 304.202,66 μs | 99,53% | :white_check_mark: | Typed inserts followed by LIKE, BETWEEN, and null predicates. |
| Typed field storage matrix | Active | 2,12 μs | 0,44 μs | -1,68 μs | -381,82% | :x: | Insert and read back a wide typed column matrix with boundary values. |
| Typed field text case matrix | Active | 1.450,21 μs | 294.298,97 μs | 292.848,76 μs | 99,51% | :white_check_mark: | Typed inserts followed by case conversion, trimming, and text predicates. |
| Typed field text length matrix | Active | 1.684,10 μs | 311.650,58 μs | 309.966,48 μs | 99,46% | :white_check_mark: | Typed inserts followed by text length, trim, and comparison projections. |
| Update by PK | Active | 946,44 μs | 282.530,13 μs | 281.583,69 μs | 99,67% | :white_check_mark: |  |
| Update/delete round trip | Active | 1.057,09 μs | 314.812,22 μs | 313.755,13 μs | 99,66% | :white_check_mark: | Update one row and delete another row in a single benchmark flow. |
| Upsert | Active | 1.200,25 μs | 302.550,70 μs | 301.350,45 μs | 99,6% | :white_check_mark: |  |
| **Dialect** |  |  |  |  |  |  |  |
| APPROX_COUNT_DISTINCT | Active | 207,70 μs | N/A | - | - | - | Benchmark for APPROX_COUNT_DISTINCT. |
| Compression | Active | 241,48 μs | N/A | - | - | - | Benchmark for COMPRESS and DECOMPRESS. |
| DB2 alias math | Active | 5,95 μs | N/A | - | - | - | Benchmark for ABSVAL, MOD, TRUNC, and TRUNCATE. |
| Execute block SQLSTATE 23000 | Active | N/A | N/A | - | - | - | Firebird EXECUTE BLOCK benchmark that traps SQLSTATE 23000. |
| Firebird alias math | Active | 2,10 μs | N/A | - | - | - | Benchmark for ABSVAL, BIN, COSH, SINH, TANH, and TRUNC. |
| FORMAT | Active | 5,29 μs | N/A | - | - | - | Benchmark for FORMAT. |
| FORMATMESSAGE | Active | 6,64 μs | N/A | - | - | - | Benchmark for FORMATMESSAGE. |
| Greatest/least/mod | Active | 6,19 μs | N/A | - | - | - | Benchmark for GREATEST, LEAST, and MOD. |
| ISJSON | Active | 5,30 μs | N/A | - | - | - | Benchmark for ISJSON. |
| Math COT | Active | 3,53 μs | N/A | - | - | - | Benchmark for COT and related inverse-trigonometric math. |
| Math functions | Active | 6,64 μs | N/A | - | - | - | Benchmark for ABS, CEIL/CEILING, DEGREES, FLOOR, LN/LOG10, POWER, RADIANS, ROUND, SIGN, SQRT, and SQUARE. |
| Math LOG2 | Active | 4,14 μs | N/A | - | - | - | Benchmark for LOG2. |
| Math LOG base | Active | 6,26 μs | N/A | - | - | - | Benchmark for an explicit-base LOG function. |
| Math PI | Active | 5,62 μs | N/A | - | - | - | Benchmark for PI. |
| Math RAND | Active | 226,74 μs | N/A | - | - | - | Benchmark for RAND. |
| Math remainder | Active | 4,96 μs | N/A | - | - | - | Benchmark for REMAINDER or MOD-style math operations. |
| Math transcendental functions | Active | 524,06 μs | N/A | - | - | - | Benchmark for ACOS, ASIN, ATAN, ATAN2, COS, EXP, SIN, and TAN. |
| Math TRUNC | Active | 5,93 μs | N/A | - | - | - | Benchmark for TRUNC and optional scale variants. |
| MySQL utility math | Active | 5,72 μs | N/A | - | - | - | Benchmark for BIN, GREATEST, LEAST, LOG2, MOD, POW, and TRUNCATE. |
| Parse family | Active | 311,05 μs | N/A | - | - | - | Benchmark for PARSE, TRY_CONVERT, and TRY_PARSE. |
| Parse string aggregate within group | Active | N/A | 12,02 μs | - | - | - | Parser benchmark for ordered-set aggregate syntax. |
| Percentile aggregate functions | Active | 6,55 μs | N/A | - | - | - | Benchmark for PERCENTILE_CONT and PERCENTILE_DISC. |
| SCOPE_IDENTITY | Active | 268,26 μs | N/A | - | - | - | Benchmark for SCOPE_IDENTITY. |
| SOUNDEX | Active | 267,77 μs | N/A | - | - | - | Benchmark for SOUNDEX and DIFFERENCE. |
| SQL Server aggregate functions | Active | 228,58 μs | N/A | - | - | - | Benchmark for SQL Server aggregate scalar functions. |
| SQL Server context functions | Active | 222,24 μs | N/A | - | - | - | Benchmark for SQL Server context scalar functions. |
| SQL Server metadata functions | Active | 266,29 μs | N/A | - | - | - | Benchmark for SQL Server metadata scalar functions. |
| SQL Server session functions | Active | 254,16 μs | N/A | - | - | - | Benchmark for SQL Server session scalar functions. |
| SQL Server special functions | Active | 265,32 μs | N/A | - | - | - | Benchmark for SQL Server special scalar functions. |
| SQL Server system functions | Active | 212,36 μs | N/A | - | - | - | Benchmark for SQL Server system scalar functions. |
| SQL Server transaction state functions | Active | 250,16 μs | N/A | - | - | - | Benchmark for SQL Server transaction-state scalar functions. |
| String aggregate | Active | 264,02 μs | 11.379,51 μs | 11.115,49 μs | 97,68% | :white_check_mark: |  |
| String aggregate custom separator | Active | 296,42 μs | 10.119,22 μs | 9.822,80 μs | 97,07% | :white_check_mark: | Aggregate concatenation with custom separator benchmark. |
| String aggregate distinct | Active | 385,38 μs | 8.525,45 μs | 8.140,07 μs | 95,48% | :white_check_mark: | DISTINCT aggregate concatenation benchmark. |
| String aggregate group case matrix | Active | 538,74 μs | N/A | - | - | - | Grouped string aggregation matrix with CASE and COALESCE. |
| String aggregate large group | Active | 275,39 μs | 9.476,58 μs | 9.201,19 μs | 97,09% | :white_check_mark: | Large-group concatenation benchmark to stress aggregation engine. |
| String aggregate ordered | Active | 324,34 μs | 8.760,28 μs | 8.435,94 μs | 96,3% | :white_check_mark: | Ordered STRING_AGG / GROUP_CONCAT / LISTAGG benchmark. |
| String aggregate summary matrix | Active | 587,00 μs | N/A | - | - | - | Summary matrix combining ordered concatenation and row-count checks. |
| String aggregation group case matrix | Active | 510,40 μs | N/A | - | - | - | Alias benchmark for the grouped string aggregation matrix. |
| String aggregation summary matrix | Deprecated | 503,18 μs | N/A | - | - | - | Alias benchmark for the string aggregation summary matrix. |
| String aggregation variants | Active | 589,16 μs | N/A | - | - | - | Composite benchmark for the plain, ordered, distinct, custom-separator, and large-group string aggregation flows. |
| String basic functions | Active | 232,24 μs | N/A | - | - | - | Benchmark for LEN, LTRIM, RTRIM, and UNICODE. |
| STRING_ESCAPE | Active | 3,88 μs | N/A | - | - | - | Benchmark for STRING_ESCAPE. |
| SQL Server string metadata functions | Active | 306,42 μs | N/A | - | - | - | Benchmark for PARSENAME, QUOTENAME, and STR. |
| SQL Server string utility functions | Active | 236,70 μs | N/A | - | - | - | Benchmark for ASCII, CHARINDEX, BINARY_CHECKSUM, CHECKSUM, REPLICATE, REVERSE, SPACE, and STUFF. |
| TRANSLATE | Active | 4,70 μs | N/A | - | - | - | Benchmark for TRANSLATE. |
| **Json** |  |  |  |  |  |  |  |
| JSON each from array | Active | 5,53 μs | N/A | - | - | - | Read rows from json_each over a JSON array. |
| JSON each from object | Active | 5,63 μs | N/A | - | - | - | Read rows from json_each over a JSON object. |
| JSON insert cast | Active | 2,23 μs | 0,26 μs | -1,97 μs | -755,77% | :x: | JSON insert/extract flow including type coercion and cast overhead. |
| JSON insert cast returns null | Active | 292,85 μs | N/A | - | - | - | Alias benchmark for the JSON insert/cast flow when the provider returns null. |
| JSON missing path read | Active | 7,09 μs | N/A | - | - | - | Path-oriented JSON extraction when the target path is absent. |
| JSON missing path returns null | Deprecated | 6,94 μs | N/A | - | - | - | Alias benchmark for a missing JSON path that returns null. |
| JSON_MODIFY replace | Active | 5,76 μs | N/A | - | - | - | Replace a nested JSON value with JSON_MODIFY. |
| JSON path read | Active | 2,20 μs | 0,14 μs | -2,06 μs | -1471,43% | :x: | Path-oriented JSON extraction with nested traversal. |
| JSON_QUERY root fragment | Active | 5,88 μs | N/A | - | - | - | Read a raw root fragment with JSON_QUERY. |
| JSON scalar read | Active | 2,63 μs | 0,14 μs | -2,49 μs | -1775% | :x: | JSON_VALUE / JSON_EXTRACT / operator-based scalar access. |
| JSON tree structure | Active | 6,03 μs | N/A | - | - | - | Read rows from json_tree over JSON. |
| JSON typed field matrix | Active | 5,65 μs | 2,92 μs | -2,73 μs | -93,49% | :x: | Large projection query over JSON profile columns and typed fields. |
| OPENJSON array | Active | 5,24 μs | N/A | - | - | - | Read rows from OPENJSON over a JSON array. |
| Parse JSON extract | Active | N/A | 11,74 μs | - | - | - | Parser benchmark for JSON path extraction expressions. |
| **Setup** |  |  |  |  |  |  |  |
| Create schema | Active | 295,64 μs | 288.591,54 μs | 288.295,90 μs | 99,9% | :white_check_mark: |  |
| Create table | Active | 282,18 μs | 247.541,06 μs | 247.258,89 μs | 99,89% | :white_check_mark: | Create the benchmark users table. |
| Create table with FK | Active | 446,44 μs | 622.681,53 μs | 622.235,09 μs | 99,93% | :white_check_mark: | Create the benchmark users and orders tables with a foreign-key relationship. |
| Create table with FK insert | Active | 456,93 μs | 572.443,34 μs | 571.986,41 μs | 99,92% | :white_check_mark: | Create the foreign-key tables and insert a referenced row. |
| Drop table | Active | 306,46 μs | 238.508,54 μs | 238.202,08 μs | 99,87% | :white_check_mark: | Drop the benchmark users table created by the DDL workflow. |
| Insert in table with FK | Deprecated | 441,30 μs | N/A | - | - | - | Alias benchmark for the foreign-key table insert flow. |
| **Temporal** |  |  |  |  |  |  |  |
| Date scalar | Active | 214,00 μs | 9.639,44 μs | 9.425,44 μs | 97,78% | :white_check_mark: |  |
| Scalar temporal matrix | Active | 458,98 μs | N/A | - | - | - | Composite benchmark for date scalar, current timestamp, DATEADD, and current-time predicate/order flows. |
| Temporal arithmetic matrix | Active | 1.909,59 μs | 304.867,58 μs | 302.957,99 μs | 99,37% | :white_check_mark: | Large projection query over temporal arithmetic and fallback logic. |
| Temporal comparison matrix | Active | 1.696,54 μs | 296.413,50 μs | 294.716,96 μs | 99,43% | :white_check_mark: | Large projection query over temporal comparisons and fallback logic. |
| Temporal current timestamp | Active | 219,40 μs | 10.292,41 μs | 10.073,01 μs | 97,87% | :white_check_mark: | CURRENT_TIMESTAMP / NOW / GETDATE / SYSTIMESTAMP benchmark. |
| Temporal DATEADD | Active | 240,10 μs | 10.446,30 μs | 10.206,20 μs | 97,7% | :white_check_mark: | DATEADD / DATE_ADD / TIMESTAMPADD cross-dialect benchmark. |
| Temporal DATEDIFF_BIG | Active | 8,18 μs | N/A | - | - | - | DATEDIFF_BIG benchmark for large-span differences. |
| Temporal DATETRUNC | Active | 6,38 μs | N/A | - | - | - | DATETRUNC benchmark for SQL Server-compatible providers. |
| Temporal EOMONTH | Active | 6,38 μs | N/A | - | - | - | EOMONTH benchmark for month-end calculation. |
| Temporal field matrix | Active | 1.397,74 μs | 287.451,53 μs | 286.053,79 μs | 99,51% | :white_check_mark: | Large projection query over temporal columns and typed fields. |
| Temporal FROMPARTS | Active | 6,07 μs | N/A | - | - | - | DATEFROMPARTS, DATETIMEFROMPARTS, and related constructor benchmark. |
| Temporal NOW in ORDER BY | Active | 252,94 μs | 8.777,94 μs | 8.525,00 μs | 97,12% | :white_check_mark: | Sort/order benchmark involving current time expressions. |
| Temporal NOW in WHERE | Active | 151,75 μs | 8.273,70 μs | 8.121,95 μs | 98,17% | :white_check_mark: | Predicate evaluation with current time function. |
| Temporal time zone offset | Active | 6,52 μs | N/A | - | - | - | DATEPART, DATENAME, TODATETIMEOFFSET, and SWITCHOFFSET benchmark. |
| **Transactions** |  |  |  |  |  |  |  |
| Nested savepoint flow | Active | 913,63 μs | 274.635,85 μs | 273.722,22 μs | 99,67% | :white_check_mark: | Benchmark for nested savepoint orchestration in realistic transactional flows. |
| Parameter transaction commit | Active | 1.568,27 μs | 286.485,00 μs | 284.916,73 μs | 99,45% | :white_check_mark: | Commit typed parameter inserts inside a transaction. |
| Parameter transaction rollback | Active | 924,98 μs | 291.398,20 μs | 290.473,22 μs | 99,68% | :white_check_mark: | Roll back typed parameter inserts inside a transaction. |
| Release savepoint | Active | 87,18 μs | 13.016,33 μs | 12.929,15 μs | 99,33% | :white_check_mark: | Benchmark for RELEASE SAVEPOINT handling. |
| Rollback to savepoint | Active | 880,92 μs | 276.943,25 μs | 276.062,33 μs | 99,68% | :white_check_mark: | Benchmark for rollback-to-savepoint and snapshot restoration. |
| Savepoint create | Active | 73,85 μs | 5.865,96 μs | 5.792,11 μs | 98,74% | :white_check_mark: | Benchmark for SAVEPOINT creation cost and transaction state tracking. |
| Transactional update/delete commit | Active | 1.092,55 μs | 308.581,04 μs | 307.488,49 μs | 99,65% | :white_check_mark: | Commit an update/delete workflow inside one transaction. |
| Transaction commit | Active | 923,40 μs | 252.642,40 μs | 251.719,00 μs | 99,63% | :white_check_mark: |  |
| Transaction rollback | Active | 832,25 μs | 278.386,18 μs | 277.553,93 μs | 99,7% | :white_check_mark: |  |

Source files:
- ./../../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Firebird_DbSqlLikeMem_Benchmarks-report.html
- ./../../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Firebird_Testcontainers_Benchmarks-report.html

## DB2

| Feature | Status | DbSqlLikeMem | Testcontainers | Diff | Percent | Result | Description |
|---|:---:|---:|---:|---:|---:|:---:|:---:|
| **AdvancedQuery** |  |  |  |  |  |  |  |
| Apply temporal composite | Active | 1.075,06 μs | N/A | - | - | - | Composite benchmark that combines CROSS APPLY, OUTER APPLY, and temporal joins. |
| Apply window temporal composite | Active | 1.454,92 μs | N/A | - | - | - | Composite benchmark that combines CROSS APPLY, OUTER APPLY, and window-temporal joins. |
| Batch returning insert | Deprecated | N/A | N/A | - | - | - | Alias benchmark for the batch insert returning flow. |
| BETWEEN predicate | Active | 332,60 μs | N/A | - | - | - | BETWEEN predicate benchmark over the seeded users table. |
| Cross apply projection | Active | 725,62 μs | 1.599,86 μs | 874,24 μs | 54,64% | :white_check_mark: | Complex query benchmark using CROSS APPLY or LATERAL semantics. |
| CTE materialized hint | Active | 4,76 μs | N/A | - | - | - | CTE query that uses a MATERIALIZED hint when the provider supports it. |
| CTE simple | Active | 552,84 μs | 1.702,14 μs | 1.149,30 μs | 67,52% | :white_check_mark: | Backlog benchmark for common table expressions. |
| Distinct LIKE order by ordinal matrix | Active | 258,15 μs | N/A | - | - | - | DISTINCT projection with a text filter ordered by ordinal position. |
| Distinct ON projection | Active | 4,42 μs | N/A | - | - | - | DISTINCT ON projection over users and orders. |
| Distinct order by ordinal matrix | Active | 260,38 μs | N/A | - | - | - | DISTINCT projection ordered by ordinal position. |
| Distinct projection | Active | 487,18 μs | 2.643,17 μs | 2.155,99 μs | 81,57% | :white_check_mark: | Complex query benchmark for DISTINCT projection paths. |
| Equal predicate | Active | 282,57 μs | N/A | - | - | - | Equality predicate benchmark over the seeded users table. |
| FOR JSON PATH projection | Active | 3,95 μs | N/A | - | - | - | Projection benchmark for FOR JSON PATH over the users table. |
| Greater-than-or-equal predicate | Active | 194,52 μs | N/A | - | - | - | Greater-than-or-equal predicate benchmark over the seeded users table. |
| Greater-than predicate | Active | 243,16 μs | N/A | - | - | - | Greater-than predicate benchmark over the seeded users table. |
| Group by HAVING | Active | 808,60 μs | 1.187,70 μs | 379,10 μs | 31,92% | :white_check_mark: | Complex query benchmark for GROUP BY ... HAVING. |
| Group by name having matrix | Active | 283,38 μs | N/A | - | - | - | Group users by Name with HAVING filtering. |
| Group by name initial matrix | Active | 701,14 μs | N/A | - | - | - | Group users by their initial letter and aggregate the counts. |
| Group by ordinal matrix | Active | 3,25 μs | N/A | - | - | - | Group users by ordinal position. |
| IN-list predicate | Active | 503,10 μs | N/A | - | - | - | IN-list predicate benchmark over the seeded users table. |
| Join cast null matrix | Active | 640,46 μs | N/A | - | - | - | Joined users-and-orders projection with casts and null handling. |
| Join cast text comparison matrix | Active | 759,35 μs | N/A | - | - | - | Joined users-and-orders projection with text casts and comparisons. |
| Join distinct case matrix | Active | 441,48 μs | N/A | - | - | - | Joined users-and-orders projection with DISTINCT counts and CASE expressions. |
| Join distinct HAVING matrix | Active | 544,25 μs | N/A | - | - | - | Joined users-and-orders projection with DISTINCT counts and HAVING filtering. |
| Join HAVING cast matrix | Active | 821,13 μs | N/A | - | - | - | Joined users-and-orders projection with HAVING filters and casts. |
| Join length numeric matrix | Active | 593,10 μs | N/A | - | - | - | Joined users-and-orders projection with text-length and numeric comparisons. |
| Join null aggregate matrix | Active | 741,30 μs | N/A | - | - | - | Joined users-and-orders projection with null-handling aggregates. |
| Join temporal matrix | Active | 692,28 μs | N/A | - | - | - | Joined temporal comparison matrix. |
| Join text case length matrix | Active | 640,94 μs | N/A | - | - | - | Joined users-and-orders projection with text-case, length, and aggregate comparisons. |
| Join typed expression matrix | Active | 702,61 μs | N/A | - | - | - | Joined users-and-orders projection with typed expressions and aggregates. |
| Join window aggregate temporal matrix | Active | 902,74 μs | N/A | - | - | - | Joined window, aggregate, and temporal matrix. |
| Join window matrix | Active | 454,43 μs | N/A | - | - | - | Joined window-function matrix. |
| Join window temporal matrix | Active | 588,58 μs | N/A | - | - | - | Joined window-function matrix with temporal comparisons. |
| Less-than-or-equal predicate | Active | 199,18 μs | N/A | - | - | - | Less-than-or-equal predicate benchmark over the seeded users table. |
| Less-than predicate | Active | 235,75 μs | N/A | - | - | - | Less-than predicate benchmark over the seeded users table. |
| LIKE predicate | Active | 1.387,17 μs | N/A | - | - | - | LIKE predicate benchmark over the seeded users table. |
| Merge basic | Deprecated | N/A | 614.431,78 μs | - | - | - | Provider-specific alias for the upsert path. |
| Merge insert then update | Active | N/A | N/A | - | - | - | Insert a row with merge and then update the same row with a second merge. |
| Multi-join aggregate | Active | 1.102,18 μs | 1.741,30 μs | 639,13 μs | 36,7% | :white_check_mark: | Complex query benchmark for repeated joins with aggregate cardinality. |
| Name pagination matrix | Active | 363,22 μs | N/A | - | - | - | Paginate a seeded users table ordered by Name. |
| Not equal predicate | Active | 305,76 μs | N/A | - | - | - | Not-equal predicate benchmark over the seeded users table. |
| NOT IN subquery NULL | Active | 445,50 μs | N/A | - | - | - | NOT IN subquery benchmark with a NULL branch. |
| NOT LIKE predicate | Active | 1.374,03 μs | N/A | - | - | - | NOT LIKE predicate benchmark over the seeded users table. |
| Order by Name descending matrix | Active | 160,13 μs | N/A | - | - | - | Order the seeded users table by Name in descending order. |
| Order by Name matrix | Active | 245,78 μs | N/A | - | - | - | Order the seeded users table by Name. |
| Order by ordinal matrix | Active | 240,04 μs | N/A | - | - | - | Order the seeded users table by ordinal position. |
| Outer apply projection | Active | 795,96 μs | 2.567,40 μs | 1.771,44 μs | 69% | :white_check_mark: | Complex query benchmark using OUTER APPLY or LEFT LATERAL semantics. |
| Paged name projection | Active | 404,82 μs | 1.436,18 μs | 1.031,36 μs | 71,81% | :white_check_mark: | Complex query benchmark for ordered pagination across dialects. |
| Parse auto-dialect TOP/LIMIT/FETCH | Active | N/A | N/A | - | - | - | Parser benchmark for automatic pagination dialect adaptation. |
| Parse complex join | Active | N/A | N/A | - | - | - | Parser-focused benchmark for larger join trees and predicates. |
| Parse insert returning | Active | N/A | N/A | - | - | - | Parser benchmark for INSERT ... RETURNING flows. |
| Parse on conflict do update | Active | N/A | N/A | - | - | - | Parser benchmark for PostgreSQL/SQLite style UPSERT syntax handling. |
| Parse simple select | Active | N/A | N/A | - | - | - | Parser-focused benchmark to isolate simple SELECT parsing cost. |
| Partition pruning select | Active | 263,70 μs | N/A | - | - | - | Backlog benchmark for partition-pruned read paths. |
| Pivot count | Active | 1.888,80 μs | N/A | - | - | - | Backlog benchmark for PIVOT/UNPIVOT style transformation. |
| Relational composite | Active | 8.119,58 μs | N/A | - | - | - | Composite benchmark that chains the core relational query flows. |
| Returning insert | Active | N/A | 535.372,38 μs | - | - | - | MariaDB-specific INSERT RETURNING benchmark; other providers fall back to a plain insert path. |
| Returning update | Deprecated | N/A | 556.320,18 μs | - | - | - | Provider-specific alias for a plain update/readback path when RETURNING or OUTPUT is unavailable. |
| Apply projection | Active | 1.200,85 μs | N/A | - | - | - | Combined CROSS APPLY and OUTER APPLY projection benchmark. |
| Select BETWEEN LIKE ORDER BY | Active | 1.816,65 μs | 1.980,28 μs | 163,63 μs | 8,26% | :white_check_mark: | Combined predicate and ordering benchmark using BETWEEN, LIKE, and ORDER BY. |
| Select correlated count | Active | 1.297,25 μs | 1.661,86 μs | 364,61 μs | 21,94% | :white_check_mark: | Complex query benchmark using a correlated COUNT subquery in a predicate. |
| Select EXISTS predicate | Active | 785,58 μs | 1.854,12 μs | 1.068,54 μs | 57,63% | :white_check_mark: | Complex query benchmark using EXISTS with a correlated subquery. |
| Select IN subquery | Active | 745,22 μs | 2.056,56 μs | 1.311,34 μs | 63,76% | :white_check_mark: | Complex query benchmark using an IN sub-select predicate. |
| Select LEFT JOIN anti-join | Active | 930,45 μs | 2.069,78 μs | 1.139,33 μs | 55,05% | :white_check_mark: | Complex query benchmark using LEFT JOIN ... IS NULL anti-join semantics. |
| Select NOT EXISTS predicate | Active | 800,46 μs | 1.837,32 μs | 1.036,86 μs | 56,43% | :white_check_mark: | Complex query benchmark using NOT EXISTS with a correlated subquery. |
| Select NOT IN subquery | Active | 568,84 μs | 1.996,88 μs | 1.428,04 μs | 71,51% | :white_check_mark: | Complex query benchmark using a NOT IN sub-select predicate. |
| Range and pivot | Active | 5.220,80 μs | N/A | - | - | - | Combined range filtering and pivot-style aggregation benchmark. |
| Select scalar CASE matrix | Active | 1.670,34 μs | 2.926,03 μs | 1.255,69 μs | 42,91% | :white_check_mark: | Complex query benchmark combining scalar subqueries and CASE expressions. |
| Select scalar subquery | Active | 467,66 μs | 2.406,92 μs | 1.939,26 μs | 80,57% | :white_check_mark: | Complex query benchmark using a scalar sub-select. |
| Scalar subquery CASE matrix | Active | 842,45 μs | N/A | - | - | - | Scalar subquery CASE matrix benchmark. |
| Window functions | Active | 818,96 μs | N/A | - | - | - | Combined row-number, lag, and lead benchmark. |
| STRING_SPLIT projection | Active | 4,94 μs | N/A | - | - | - | Projection benchmark for STRING_SPLIT over a user email column. |
| UNION ALL projection | Active | 618,78 μs | 1.965,03 μs | 1.346,25 μs | 68,51% | :white_check_mark: | Complex query benchmark for UNION ALL over compatible projections. |
| UNION projection | Active | 577,75 μs | 1.711,44 μs | 1.133,69 μs | 66,24% | :white_check_mark: | Complex query benchmark for UNION over compatible projections. |
| Upsert insert then update | Active | N/A | N/A | - | - | - | Insert a row with upsert and then update the same row with a second upsert. |
| Window FIRST_VALUE and LAST_VALUE | Active | 331,78 μs | 998,13 μs | 666,35 μs | 66,76% | :white_check_mark: | Backlog benchmark for first/last value window functions. |
| Window LAG | Active | 684,18 μs | 1.718,04 μs | 1.033,87 μs | 60,18% | :white_check_mark: | Backlog benchmark for LAG/analytic window processing. |
| Window LEAD | Active | 271,65 μs | 1.020,86 μs | 749,21 μs | 73,39% | :white_check_mark: | Backlog benchmark for LEAD/analytic window processing. |
| Window NTH_VALUE | Active | 269,06 μs | 1.613,98 μs | 1.344,92 μs | 83,33% | :white_check_mark: | Backlog benchmark for NTH_VALUE window function. |
| Window NTILE | Active | 345,17 μs | 2.787,19 μs | 2.442,02 μs | 87,62% | :white_check_mark: | Backlog benchmark for NTILE distribution windows. |
| Window PERCENT_RANK and CUME_DIST | Active | 403,06 μs | 2.387,12 μs | 1.984,06 μs | 83,12% | :white_check_mark: | Backlog benchmark for percentile distribution windows. |
| Window RANK and DENSE_RANK | Active | 407,02 μs | 1.312,63 μs | 905,61 μs | 68,99% | :white_check_mark: | Backlog benchmark for ranking window functions. |
| Window ROW_NUMBER | Active | 690,90 μs | 1.692,83 μs | 1.001,93 μs | 59,19% | :white_check_mark: | Backlog benchmark for ROW_NUMBER window function. |
| **Batch** |  |  |  |  |  |  |  |
| Batch insert 10 | Active | 636,90 μs | 555.241,20 μs | 554.604,30 μs | 99,89% | :white_check_mark: | Multi-statement / runner-oriented batch insert scenario. |
| Batch insert 100 | Active | 873,13 μs | 569.316,35 μs | 568.443,22 μs | 99,85% | :white_check_mark: | Multi-statement / runner-oriented batch insert 100 scenario. |
| Batch mixed read/write | Active | 866,72 μs | 578.043,92 μs | 577.177,20 μs | 99,85% | :white_check_mark: | Mixed DML and query batch flow closer to real application scripts. |
| Batch non-query | Active | 672,69 μs | 552.642,72 μs | 551.970,03 μs | 99,88% | :white_check_mark: | Benchmark for pure non-query batch execution. |
| Batch reader multi-result | Active | 710,73 μs | 581.851,86 μs | 581.141,14 μs | 99,88% | :white_check_mark: | ExecuteReader and multi-result batch flow. |
| Batch row count in batch | Deprecated | 501,66 μs | N/A | - | - | - | Alias benchmark for the batched row-count flow. |
| Batch scalar | Active | 805,88 μs | 638.790,53 μs | 637.984,65 μs | 99,87% | :white_check_mark: | Multi-statement scalar pipeline benchmark. |
| Batch transaction control | Active | 473,42 μs | 551.529,72 μs | 551.056,30 μs | 99,91% | :white_check_mark: | Batch flow with BEGIN/COMMIT/ROLLBACK or equivalent transaction control. |
| Insert batch 10 | Active | 1.009,74 μs | 595.895,20 μs | 594.885,46 μs | 99,83% | :white_check_mark: | New benchmark for smaller batch size to complement InsertBatch100. |
| Insert batch 100 | Active | 3.455,23 μs | 1.130.425,04 μs | 1.126.969,82 μs | 99,69% | :white_check_mark: |  |
| Insert batch 100 parallel | Active | 3.915,50 μs | 1.641.670,02 μs | 1.637.754,52 μs | 99,76% | :white_check_mark: | Priority benchmark to measure concurrent batch insert throughput. |
| Parse multi-statement batch | Active | N/A | N/A | - | - | - | Parser benchmark for multi-statement scripts and batch splitting. |
| Row count in batch | Active | 357,94 μs | 572.498,56 μs | 572.140,62 μs | 99,94% | :white_check_mark: | Rowcount tracking across batch statements. |
| **Core** |  |  |  |  |  |  |  |
| All rows count | Active | 439,68 μs | N/A | - | - | - | Count the rows returned by a select over the seeded users table. |
| All rows snapshot | Active | 437,58 μs | N/A | - | - | - | Capture the ordered Name snapshot returned by a select over the seeded users table. |
| Check constraints invalid insert | Active | 595,54 μs | N/A | - | - | - | Attempt an insert that violates a CHECK constraint. |
| Check constraints invalid update | Active | 1.051,22 μs | N/A | - | - | - | Attempt an update that violates a CHECK constraint. |
| Check constraints valid insert | Active | 990,57 μs | N/A | - | - | - | Insert a row that satisfies the configured CHECK constraints. |
| Connection open | Active | 41,30 μs | 5.698,12 μs | 5.656,82 μs | 99,28% | :white_check_mark: |  |
| Delete by PK | Active | 898,69 μs | 374.608,93 μs | 373.710,24 μs | 99,76% | :white_check_mark: |  |
| Insert custom start id | Active | 1.198,03 μs | 613.269,64 μs | 612.071,61 μs | 99,8% | :white_check_mark: | Insert rows starting from a custom id. |
| Insert default columns | Active | 1.068,95 μs | N/A | - | - | - | Insert a row while omitting the default-backed columns. |
| Insert NOT NULL without default | Active | 310,45 μs | N/A | - | - | - | Attempt an insert that omits a required NOT NULL column. |
| Insert nullable columns | Active | 988,93 μs | N/A | - | - | - | Insert a row while omitting nullable columns. |
| Insert single row | Active | 920,30 μs | 566.079,80 μs | 565.159,50 μs | 99,84% | :white_check_mark: |  |
| Parameter date and currency matrix | Active | 707,16 μs | N/A | - | - | - | Benchmark for typed parameter projection across date and currency values. |
| Parameter insert null round trip | Active | 1.262,23 μs | N/A | - | - | - | Benchmark for inserting nullable typed parameters and reading them back. |
| Parameter insert round trip | Active | 1.848,78 μs | N/A | - | - | - | Benchmark for inserting rows with typed parameters and reading them back. |
| Parameter insert single | Active | 837,02 μs | 365.979,16 μs | 365.142,14 μs | 99,77% | :white_check_mark: | Benchmark for binding parameters in a single-row INSERT. |
| Parameter projection | Active | 1.355,70 μs | 342.858,66 μs | 341.502,96 μs | 99,6% | :white_check_mark: | Benchmark for binding a broad set of parameter types in a scalar projection. |
| Parameter round trip matrix | Active | 1.030,59 μs | N/A | - | - | - | Benchmark for a typed insert/select round trip over user columns. |
| Parameter select by id | Active | 225,74 μs | N/A | - | - | - | Benchmark for a parameterized lookup by id over a seeded users table. |
| Parameter select by name | Active | 334,61 μs | N/A | - | - | - | Benchmark for a parameterized lookup by name over a seeded users table. |
| Parameter type matrix | Active | 1.266,33 μs | N/A | - | - | - | Benchmark for typed parameter projection across text, numeric, temporal, GUID, and binary values. |
| Parameter update/delete round trip | Active | 765,64 μs | N/A | - | - | - | Parameterized update and delete round trip over the users table. |
| Row count after insert | Active | 349,64 μs | 550.213,02 μs | 549.863,38 μs | 99,94% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-insert tracking. |
| Row count after select | Active | 165,03 μs | 2.245,90 μs | 2.080,88 μs | 92,65% | :white_check_mark: | FOUND_ROWS()/rowcount-style post-select tracking. |
| Row count after update | Active | 470,30 μs | 610.315,89 μs | 609.845,59 μs | 99,92% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-update tracking. |
| Select by PK | Active | 207,32 μs | 2.232,85 μs | 2.025,53 μs | 90,72% | :white_check_mark: |  |
| Select join | Active | 291,64 μs | 1.818,98 μs | 1.527,34 μs | 83,97% | :white_check_mark: |  |
| Join count | Active | 265,98 μs | N/A | - | - | - | Count the joined rows returned by the users and orders join. |
| Sequence CASE/WHERE matrix | Active | 757,72 μs | N/A | - | - | - | Evaluate sequence values inside CASE and WHERE predicates. |
| Sequence current value | Active | 209,58 μs | N/A | - | - | - | Read the current value from a database sequence after consumption. |
| Sequence expression filter | Active | 991,48 μs | N/A | - | - | - | Use a sequence expression inside a filtered query. |
| Sequence insert expression | Active | 1.024,68 μs | N/A | - | - | - | Insert rows using a sequence expression inside VALUES. |
| Sequence insert round-trip | Active | 1.234,51 μs | N/A | - | - | - | Insert rows using sequence-generated keys and read them back. |
| Sequence join aggregate | Active | 1.919,40 μs | N/A | - | - | - | Join sequence-driven rows and aggregate the results. |
| Sequence next value | Active | 153,52 μs | 25.748,33 μs | 25.594,81 μs | 99,4% | :white_check_mark: |  |
| Sequence select projection | Active | 483,58 μs | N/A | - | - | - | Project the next sequence value in a SELECT query. |
| Sequence temporal matrix | Active | 651,91 μs | N/A | - | - | - | Combine sequence values with temporal expressions. |
| Stored procedure call | Active | 283,46 μs | N/A | - | - | - | Benchmark for calling a registered stored procedure in the mock runtime. |
| Typed field and function blend | Active | 3.560,90 μs | N/A | - | - | - | Typed inserts followed by common scalar functions over numeric, text, and temporal columns. |
| Typed field calculation matrix | Active | 1.147,92 μs | N/A | - | - | - | Large projection query over typed columns with casts, arithmetic, and predicates. |
| Typed field cast calculation matrix | Active | 1.352,70 μs | N/A | - | - | - | Typed inserts followed by casts, arithmetic, and boolean-style calculations. |
| Typed field compound predicate matrix | Active | 966,31 μs | N/A | - | - | - | Typed inserts followed by a compound predicate count over text and null checks. |
| Typed field function matrix | Active | 1.178,30 μs | N/A | - | - | - | Large projection query over typed columns with common SQL functions. |
| Typed field null comparison matrix | Active | 1.216,88 μs | N/A | - | - | - | Typed inserts followed by null-handling and comparison predicates. |
| Typed field predicate matrix | Active | 1.204,56 μs | N/A | - | - | - | Typed inserts followed by LIKE, BETWEEN, and null predicates. |
| Typed field storage matrix | Active | 1.570,14 μs | N/A | - | - | - | Insert and read back a wide typed column matrix with boundary values. |
| Typed field text case matrix | Active | 1.176,82 μs | N/A | - | - | - | Typed inserts followed by case conversion, trimming, and text predicates. |
| Typed field text length matrix | Active | 1.184,16 μs | N/A | - | - | - | Typed inserts followed by text length, trim, and comparison projections. |
| Update by PK | Active | 738,20 μs | 523.617,98 μs | 522.879,78 μs | 99,86% | :white_check_mark: |  |
| Update/delete round trip | Active | 865,15 μs | N/A | - | - | - | Update one row and delete another row in a single benchmark flow. |
| Upsert | Active | 746,33 μs | 516.884,74 μs | 516.138,42 μs | 99,86% | :white_check_mark: |  |
| **Dialect** |  |  |  |  |  |  |  |
| APPROX_COUNT_DISTINCT | Active | 245,02 μs | N/A | - | - | - | Benchmark for APPROX_COUNT_DISTINCT. |
| Compression | Active | 255,72 μs | N/A | - | - | - | Benchmark for COMPRESS and DECOMPRESS. |
| DB2 alias math | Active | 418,84 μs | N/A | - | - | - | Benchmark for ABSVAL, MOD, TRUNC, and TRUNCATE. |
| Execute block SQLSTATE 23000 | Active | N/A | N/A | - | - | - | Firebird EXECUTE BLOCK benchmark that traps SQLSTATE 23000. |
| Firebird alias math | Active | 4,04 μs | N/A | - | - | - | Benchmark for ABSVAL, BIN, COSH, SINH, TANH, and TRUNC. |
| FORMAT | Active | 5,35 μs | N/A | - | - | - | Benchmark for FORMAT. |
| FORMATMESSAGE | Active | 4,39 μs | N/A | - | - | - | Benchmark for FORMATMESSAGE. |
| Greatest/least/mod | Active | 3,40 μs | N/A | - | - | - | Benchmark for GREATEST, LEAST, and MOD. |
| ISJSON | Active | 5,53 μs | N/A | - | - | - | Benchmark for ISJSON. |
| Math COT | Active | 193,16 μs | N/A | - | - | - | Benchmark for COT and related inverse-trigonometric math. |
| Math functions | Active | 617,18 μs | N/A | - | - | - | Benchmark for ABS, CEIL/CEILING, DEGREES, FLOOR, LN/LOG10, POWER, RADIANS, ROUND, SIGN, SQRT, and SQUARE. |
| Math LOG2 | Active | 4,40 μs | N/A | - | - | - | Benchmark for LOG2. |
| Math LOG base | Active | 3,00 μs | N/A | - | - | - | Benchmark for an explicit-base LOG function. |
| Math PI | Active | 2,80 μs | N/A | - | - | - | Benchmark for PI. |
| Math RAND | Active | 200,26 μs | N/A | - | - | - | Benchmark for RAND. |
| Math remainder | Active | 3,80 μs | N/A | - | - | - | Benchmark for REMAINDER or MOD-style math operations. |
| Math transcendental functions | Active | 514,69 μs | N/A | - | - | - | Benchmark for ACOS, ASIN, ATAN, ATAN2, COS, EXP, SIN, and TAN. |
| Math TRUNC | Active | 3,08 μs | N/A | - | - | - | Benchmark for TRUNC and optional scale variants. |
| MySQL utility math | Active | 3,61 μs | N/A | - | - | - | Benchmark for BIN, GREATEST, LEAST, LOG2, MOD, POW, and TRUNCATE. |
| Parse family | Active | 168,98 μs | N/A | - | - | - | Benchmark for PARSE, TRY_CONVERT, and TRY_PARSE. |
| Parse string aggregate within group | Active | N/A | N/A | - | - | - | Parser benchmark for ordered-set aggregate syntax. |
| Percentile aggregate functions | Active | 3,90 μs | N/A | - | - | - | Benchmark for PERCENTILE_CONT and PERCENTILE_DISC. |
| SCOPE_IDENTITY | Active | 285,04 μs | N/A | - | - | - | Benchmark for SCOPE_IDENTITY. |
| SOUNDEX | Active | 216,57 μs | N/A | - | - | - | Benchmark for SOUNDEX and DIFFERENCE. |
| SQL Server aggregate functions | Active | 202,95 μs | N/A | - | - | - | Benchmark for SQL Server aggregate scalar functions. |
| SQL Server context functions | Active | 201,54 μs | N/A | - | - | - | Benchmark for SQL Server context scalar functions. |
| SQL Server metadata functions | Active | 206,15 μs | N/A | - | - | - | Benchmark for SQL Server metadata scalar functions. |
| SQL Server session functions | Active | 235,62 μs | N/A | - | - | - | Benchmark for SQL Server session scalar functions. |
| SQL Server special functions | Active | 198,88 μs | N/A | - | - | - | Benchmark for SQL Server special scalar functions. |
| SQL Server system functions | Active | 182,41 μs | N/A | - | - | - | Benchmark for SQL Server system scalar functions. |
| SQL Server transaction state functions | Active | 191,70 μs | N/A | - | - | - | Benchmark for SQL Server transaction-state scalar functions. |
| String aggregate | Active | 342,10 μs | 1.917,22 μs | 1.575,12 μs | 82,16% | :white_check_mark: |  |
| String aggregate custom separator | Active | 333,44 μs | 1.369,85 μs | 1.036,41 μs | 75,66% | :white_check_mark: | Aggregate concatenation with custom separator benchmark. |
| String aggregate distinct | Active | 320,16 μs | 1.408,39 μs | 1.088,23 μs | 77,27% | :white_check_mark: | DISTINCT aggregate concatenation benchmark. |
| String aggregate group case matrix | Active | 489,98 μs | N/A | - | - | - | Grouped string aggregation matrix with CASE and COALESCE. |
| String aggregate large group | Active | 350,78 μs | 1.697,28 μs | 1.346,51 μs | 79,33% | :white_check_mark: | Large-group concatenation benchmark to stress aggregation engine. |
| String aggregate ordered | Active | 319,88 μs | 1.553,65 μs | 1.233,78 μs | 79,41% | :white_check_mark: | Ordered STRING_AGG / GROUP_CONCAT / LISTAGG benchmark. |
| String aggregate summary matrix | Active | 543,57 μs | N/A | - | - | - | Summary matrix combining ordered concatenation and row-count checks. |
| String aggregation group case matrix | Active | 452,00 μs | N/A | - | - | - | Alias benchmark for the grouped string aggregation matrix. |
| String aggregation summary matrix | Deprecated | 488,02 μs | N/A | - | - | - | Alias benchmark for the string aggregation summary matrix. |
| String aggregation variants | Active | 691,36 μs | N/A | - | - | - | Composite benchmark for the plain, ordered, distinct, custom-separator, and large-group string aggregation flows. |
| String basic functions | Active | 163,04 μs | N/A | - | - | - | Benchmark for LEN, LTRIM, RTRIM, and UNICODE. |
| STRING_ESCAPE | Active | 3,65 μs | N/A | - | - | - | Benchmark for STRING_ESCAPE. |
| SQL Server string metadata functions | Active | 260,30 μs | N/A | - | - | - | Benchmark for PARSENAME, QUOTENAME, and STR. |
| SQL Server string utility functions | Active | 222,23 μs | N/A | - | - | - | Benchmark for ASCII, CHARINDEX, BINARY_CHECKSUM, CHECKSUM, REPLICATE, REVERSE, SPACE, and STUFF. |
| TRANSLATE | Active | 5,30 μs | N/A | - | - | - | Benchmark for TRANSLATE. |
| **Json** |  |  |  |  |  |  |  |
| JSON each from array | Active | 3,72 μs | N/A | - | - | - | Read rows from json_each over a JSON array. |
| JSON each from object | Active | 4,97 μs | N/A | - | - | - | Read rows from json_each over a JSON object. |
| JSON insert cast | Active | 249,90 μs | 2.175,36 μs | 1.925,46 μs | 88,51% | :white_check_mark: | JSON insert/extract flow including type coercion and cast overhead. |
| JSON insert cast returns null | Active | 260,35 μs | N/A | - | - | - | Alias benchmark for the JSON insert/cast flow when the provider returns null. |
| JSON missing path read | Active | 185,98 μs | N/A | - | - | - | Path-oriented JSON extraction when the target path is absent. |
| JSON missing path returns null | Deprecated | 207,55 μs | N/A | - | - | - | Alias benchmark for a missing JSON path that returns null. |
| JSON_MODIFY replace | Active | 2,90 μs | N/A | - | - | - | Replace a nested JSON value with JSON_MODIFY. |
| JSON path read | Active | 266,86 μs | 1.433,30 μs | 1.166,44 μs | 81,38% | :white_check_mark: | Path-oriented JSON extraction with nested traversal. |
| JSON_QUERY root fragment | Active | 221,25 μs | N/A | - | - | - | Read a raw root fragment with JSON_QUERY. |
| JSON scalar read | Active | 243,20 μs | 2.709,04 μs | 2.465,84 μs | 91,02% | :white_check_mark: | JSON_VALUE / JSON_EXTRACT / operator-based scalar access. |
| JSON tree structure | Active | 3,54 μs | N/A | - | - | - | Read rows from json_tree over JSON. |
| JSON typed field matrix | Active | 1.579,56 μs | N/A | - | - | - | Large projection query over JSON profile columns and typed fields. |
| OPENJSON array | Active | 4,48 μs | N/A | - | - | - | Read rows from OPENJSON over a JSON array. |
| Parse JSON extract | Active | N/A | N/A | - | - | - | Parser benchmark for JSON path extraction expressions. |
| **Setup** |  |  |  |  |  |  |  |
| Create schema | Active | 203,42 μs | 635.366,13 μs | 635.162,71 μs | 99,97% | :white_check_mark: |  |
| Create table | Active | 221,44 μs | 527.461,18 μs | 527.239,74 μs | 99,96% | :white_check_mark: | Create the benchmark users table. |
| Create table with FK | Active | 415,64 μs | 906.583,73 μs | 906.168,09 μs | 99,95% | :white_check_mark: | Create the benchmark users and orders tables with a foreign-key relationship. |
| Create table with FK insert | Active | 391,30 μs | 1.092.683,50 μs | 1.092.292,20 μs | 99,96% | :white_check_mark: | Create the foreign-key tables and insert a referenced row. |
| Drop table | Active | 272,80 μs | 636.491,52 μs | 636.218,72 μs | 99,96% | :white_check_mark: | Drop the benchmark users table created by the DDL workflow. |
| Insert in table with FK | Deprecated | 445,53 μs | N/A | - | - | - | Alias benchmark for the foreign-key table insert flow. |
| **Temporal** |  |  |  |  |  |  |  |
| Date scalar | Active | 219,68 μs | 1.754,62 μs | 1.534,95 μs | 87,48% | :white_check_mark: |  |
| Scalar temporal matrix | Active | 538,28 μs | N/A | - | - | - | Composite benchmark for date scalar, current timestamp, DATEADD, and current-time predicate/order flows. |
| Temporal arithmetic matrix | Active | 1.682,90 μs | N/A | - | - | - | Large projection query over temporal arithmetic and fallback logic. |
| Temporal comparison matrix | Active | 1.663,80 μs | N/A | - | - | - | Large projection query over temporal comparisons and fallback logic. |
| Temporal current timestamp | Active | 224,52 μs | 1.343,07 μs | 1.118,55 μs | 83,28% | :white_check_mark: | CURRENT_TIMESTAMP / NOW / GETDATE / SYSTIMESTAMP benchmark. |
| Temporal DATEADD | Active | 255,96 μs | 1.474,55 μs | 1.218,59 μs | 82,64% | :white_check_mark: | DATEADD / DATE_ADD / TIMESTAMPADD cross-dialect benchmark. |
| Temporal DATEDIFF_BIG | Active | 6,98 μs | N/A | - | - | - | DATEDIFF_BIG benchmark for large-span differences. |
| Temporal DATETRUNC | Active | 4,22 μs | N/A | - | - | - | DATETRUNC benchmark for SQL Server-compatible providers. |
| Temporal EOMONTH | Active | 5,54 μs | N/A | - | - | - | EOMONTH benchmark for month-end calculation. |
| Temporal field matrix | Active | 1.526,24 μs | N/A | - | - | - | Large projection query over temporal columns and typed fields. |
| Temporal FROMPARTS | Active | 4,60 μs | N/A | - | - | - | DATEFROMPARTS, DATETIMEFROMPARTS, and related constructor benchmark. |
| Temporal NOW in ORDER BY | Active | 186,08 μs | 1.330,12 μs | 1.144,04 μs | 86,01% | :white_check_mark: | Sort/order benchmark involving current time expressions. |
| Temporal NOW in WHERE | Active | 130,70 μs | 1.234,28 μs | 1.103,58 μs | 89,41% | :white_check_mark: | Predicate evaluation with current time function. |
| Temporal time zone offset | Active | 5,18 μs | N/A | - | - | - | DATEPART, DATENAME, TODATETIMEOFFSET, and SWITCHOFFSET benchmark. |
| **Transactions** |  |  |  |  |  |  |  |
| Nested savepoint flow | Active | 795,50 μs | 522.086,84 μs | 521.291,34 μs | 99,85% | :white_check_mark: | Benchmark for nested savepoint orchestration in realistic transactional flows. |
| Parameter transaction commit | Active | 2.215,58 μs | N/A | - | - | - | Commit typed parameter inserts inside a transaction. |
| Parameter transaction rollback | Active | 837,18 μs | N/A | - | - | - | Roll back typed parameter inserts inside a transaction. |
| Release savepoint | Active | 66,55 μs | 2.221,48 μs | 2.154,93 μs | 97% | :white_check_mark: | Benchmark for RELEASE SAVEPOINT handling. |
| Rollback to savepoint | Active | 718,79 μs | 499.304,75 μs | 498.585,96 μs | 99,86% | :white_check_mark: | Benchmark for rollback-to-savepoint and snapshot restoration. |
| Savepoint create | Active | 74,44 μs | 1.579,02 μs | 1.504,58 μs | 95,29% | :white_check_mark: | Benchmark for SAVEPOINT creation cost and transaction state tracking. |
| Transactional update/delete commit | Active | 1.126,68 μs | N/A | - | - | - | Commit an update/delete workflow inside one transaction. |
| Transaction commit | Active | 742,38 μs | 496.467,84 μs | 495.725,47 μs | 99,85% | :white_check_mark: |  |
| Transaction rollback | Active | 744,38 μs | 507.060,89 μs | 506.316,51 μs | 99,85% | :white_check_mark: |  |

Source files:
- ./../../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Db2_DbSqlLikeMem_Benchmarks-report.html
- ./../../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Db2_Testcontainers_Benchmarks-report.html

