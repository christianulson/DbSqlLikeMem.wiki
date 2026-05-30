# Performance matrix

> Gerado automaticamente a partir dos relatórios `*-report-github.md` do BenchmarkDotNet e do catálogo `benchmark-feature-map.json`.
> Percentual: valor positivo = app mais rápida; valor negativo = banco mais rápido.
> Ambiente: profile=full; runId=full-20260530031957069; jobId=Full; os=Microsoft Windows 10.0.26200; framework=net8.0; runtime=.NET 8.0.27; timestampUtc=2026-05-30T03:19:57.1442771+00:00

## MySQL

| Feature | Status | DbSqlLikeMem | Testcontainers | Diff | Percent | Result | Description |
|---|:---:|---:|---:|---:|---:|:---:|:---:|
| **AdvancedQuery** |  |  |  |  |  |  |  |
| Apply temporal composite | Active | 5.887,73 μs | N/A | - | - | - | Composite benchmark that combines CROSS APPLY, OUTER APPLY, and temporal joins. |
| Apply window temporal composite | Active | 6.216,28 μs | N/A | - | - | - | Composite benchmark that combines CROSS APPLY, OUTER APPLY, and window-temporal joins. |
| Batch returning insert | Deprecated | N/A | N/A | - | - | - | Alias benchmark for the batch insert returning flow. |
| BETWEEN predicate | Active | 673,38 μs | N/A | - | - | - | BETWEEN predicate benchmark over the seeded users table. |
| Cross apply projection | Active | 1.688,88 μs | 1.934,25 μs | 245,37 μs | 12,69% | :white_check_mark: | Complex query benchmark using CROSS APPLY or LATERAL semantics. |
| CTE materialized hint | Active | 4,16 μs | N/A | - | - | - | CTE query that uses a MATERIALIZED hint when the provider supports it. |
| CTE simple | Active | 687,62 μs | 3.157,31 μs | 2.469,69 μs | 78,22% | :white_check_mark: | Backlog benchmark for common table expressions. |
| Distinct LIKE order by ordinal matrix | Active | 849,02 μs | N/A | - | - | - | DISTINCT projection with a text filter ordered by ordinal position. |
| Distinct ON projection | Active | 5,58 μs | N/A | - | - | - | DISTINCT ON projection over users and orders. |
| Distinct order by ordinal matrix | Active | 544,66 μs | N/A | - | - | - | DISTINCT projection ordered by ordinal position. |
| Distinct projection | Active | 612,35 μs | 2.557,76 μs | 1.945,41 μs | 76,06% | :white_check_mark: | Complex query benchmark for DISTINCT projection paths. |
| Equal predicate | Active | 679,94 μs | N/A | - | - | - | Equality predicate benchmark over the seeded users table. |
| FOR JSON PATH projection | Active | 5,47 μs | N/A | - | - | - | Projection benchmark for FOR JSON PATH over the users table. |
| Greater-than-or-equal predicate | Active | 883,13 μs | N/A | - | - | - | Greater-than-or-equal predicate benchmark over the seeded users table. |
| Greater-than predicate | Active | 642,72 μs | N/A | - | - | - | Greater-than predicate benchmark over the seeded users table. |
| Group by HAVING | Active | 1.028,03 μs | 2.465,24 μs | 1.437,21 μs | 58,3% | :white_check_mark: | Complex query benchmark for GROUP BY ... HAVING. |
| Group by name having matrix | Active | 1.549,15 μs | N/A | - | - | - | Group users by Name with HAVING filtering. |
| Group by name initial matrix | Active | 3.111,13 μs | N/A | - | - | - | Group users by their initial letter and aggregate the counts. |
| Group by ordinal matrix | Active | 1.431,16 μs | N/A | - | - | - | Group users by ordinal position. |
| IN-list predicate | Active | 813,15 μs | N/A | - | - | - | IN-list predicate benchmark over the seeded users table. |
| Join cast null matrix | Active | 3.097,46 μs | N/A | - | - | - | Joined users-and-orders projection with casts and null handling. |
| Join cast text comparison matrix | Active | 2.886,10 μs | N/A | - | - | - | Joined users-and-orders projection with text casts and comparisons. |
| Join distinct case matrix | Active | 1.745,13 μs | N/A | - | - | - | Joined users-and-orders projection with DISTINCT counts and CASE expressions. |
| Join distinct HAVING matrix | Active | 3.469,15 μs | N/A | - | - | - | Joined users-and-orders projection with DISTINCT counts and HAVING filtering. |
| Join HAVING cast matrix | Active | 4.746,05 μs | N/A | - | - | - | Joined users-and-orders projection with HAVING filters and casts. |
| Join length numeric matrix | Active | 3.983,66 μs | N/A | - | - | - | Joined users-and-orders projection with text-length and numeric comparisons. |
| Join null aggregate matrix | Active | 2.731,08 μs | N/A | - | - | - | Joined users-and-orders projection with null-handling aggregates. |
| Join temporal matrix | Active | 2.588,10 μs | N/A | - | - | - | Joined temporal comparison matrix. |
| Join text case length matrix | Active | 3.017,62 μs | N/A | - | - | - | Joined users-and-orders projection with text-case, length, and aggregate comparisons. |
| Join typed expression matrix | Active | 3.558,12 μs | N/A | - | - | - | Joined users-and-orders projection with typed expressions and aggregates. |
| Join window aggregate temporal matrix | Active | 4.053,85 μs | N/A | - | - | - | Joined window, aggregate, and temporal matrix. |
| Join window matrix | Active | 2.903,55 μs | N/A | - | - | - | Joined window-function matrix. |
| Join window temporal matrix | Active | 3.112,58 μs | N/A | - | - | - | Joined window-function matrix with temporal comparisons. |
| Less-than-or-equal predicate | Active | 556,20 μs | N/A | - | - | - | Less-than-or-equal predicate benchmark over the seeded users table. |
| Less-than predicate | Active | 832,60 μs | N/A | - | - | - | Less-than predicate benchmark over the seeded users table. |
| LIKE predicate | Active | 767,32 μs | N/A | - | - | - | LIKE predicate benchmark over the seeded users table. |
| Merge basic | Deprecated | N/A | 194.646,54 μs | - | - | - | Provider-specific alias for the upsert path. |
| Merge insert then update | Active | N/A | N/A | - | - | - | Insert a row with merge and then update the same row with a second merge. |
| Multi-join aggregate | Active | 1.676,40 μs | 2.380,44 μs | 704,04 μs | 29,58% | :white_check_mark: | Complex query benchmark for repeated joins with aggregate cardinality. |
| Name pagination matrix | Active | 1.086,05 μs | N/A | - | - | - | Paginate a seeded users table ordered by Name. |
| Not equal predicate | Active | 695,13 μs | N/A | - | - | - | Not-equal predicate benchmark over the seeded users table. |
| NOT IN subquery NULL | Active | 49.373,73 μs | N/A | - | - | - | NOT IN subquery benchmark with a NULL branch. |
| NOT LIKE predicate | Active | 653,28 μs | N/A | - | - | - | NOT LIKE predicate benchmark over the seeded users table. |
| Order by Name descending matrix | Active | 925,55 μs | N/A | - | - | - | Order the seeded users table by Name in descending order. |
| Order by Name matrix | Active | 562,45 μs | N/A | - | - | - | Order the seeded users table by Name. |
| Order by ordinal matrix | Active | 634,78 μs | N/A | - | - | - | Order the seeded users table by ordinal position. |
| Outer apply projection | Active | 1.567,42 μs | 1.445,68 μs | -121,75 μs | -8,42% | :x: | Complex query benchmark using OUTER APPLY or LEFT LATERAL semantics. |
| Paged name projection | Active | 547,53 μs | 2.151,98 μs | 1.604,45 μs | 74,56% | :white_check_mark: | Complex query benchmark for ordered pagination across dialects. |
| Parse auto-dialect TOP/LIMIT/FETCH | Active | N/A | N/A | - | - | - | Parser benchmark for automatic pagination dialect adaptation. |
| Parse complex join | Active | N/A | N/A | - | - | - | Parser-focused benchmark for larger join trees and predicates. |
| Parse insert returning | Active | N/A | N/A | - | - | - | Parser benchmark for INSERT ... RETURNING flows. |
| Parse on conflict do update | Active | N/A | N/A | - | - | - | Parser benchmark for PostgreSQL/SQLite style UPSERT syntax handling. |
| Parse simple select | Active | N/A | N/A | - | - | - | Parser-focused benchmark to isolate simple SELECT parsing cost. |
| Partition pruning select | Active | 841,32 μs | 1.606,35 μs | 765,03 μs | 47,63% | :white_check_mark: | Backlog benchmark for partition-pruned read paths. |
| Pivot count | Active | 675,06 μs | 2.243,00 μs | 1.567,94 μs | 69,9% | :white_check_mark: | Backlog benchmark for PIVOT/UNPIVOT style transformation. |
| Relational composite | Active | 14.535,58 μs | N/A | - | - | - | Composite benchmark that chains the core relational query flows. |
| Returning insert | Active | N/A | 135.584,82 μs | - | - | - | MariaDB-specific INSERT RETURNING benchmark; other providers fall back to a plain insert path. |
| Returning update | Deprecated | N/A | 165.284,28 μs | - | - | - | Provider-specific alias for a plain update/readback path when RETURNING or OUTPUT is unavailable. |
| Apply projection | Active | 3.487,98 μs | N/A | - | - | - | Combined CROSS APPLY and OUTER APPLY projection benchmark. |
| Select BETWEEN LIKE ORDER BY | Active | 810,16 μs | 2.109,15 μs | 1.298,99 μs | 61,59% | :white_check_mark: | Combined predicate and ordering benchmark using BETWEEN, LIKE, and ORDER BY. |
| Select correlated count | Active | 1.796,87 μs | 2.295,78 μs | 498,91 μs | 21,73% | :white_check_mark: | Complex query benchmark using a correlated COUNT subquery in a predicate. |
| Select EXISTS predicate | Active | 1.317,13 μs | 1.887,95 μs | 570,83 μs | 30,24% | :white_check_mark: | Complex query benchmark using EXISTS with a correlated subquery. |
| Select IN subquery | Active | 1.086,52 μs | 2.641,78 μs | 1.555,26 μs | 58,87% | :white_check_mark: | Complex query benchmark using an IN sub-select predicate. |
| Select LEFT JOIN anti-join | Active | 1.098,94 μs | 1.997,49 μs | 898,55 μs | 44,98% | :white_check_mark: | Complex query benchmark using LEFT JOIN ... IS NULL anti-join semantics. |
| Select NOT EXISTS predicate | Active | 915,98 μs | 1.849,65 μs | 933,68 μs | 50,48% | :white_check_mark: | Complex query benchmark using NOT EXISTS with a correlated subquery. |
| Select NOT IN subquery | Active | 1.456,18 μs | 1.827,12 μs | 370,94 μs | 20,3% | :white_check_mark: | Complex query benchmark using a NOT IN sub-select predicate. |
| Range and pivot | Active | 3.933,88 μs | N/A | - | - | - | Combined range filtering and pivot-style aggregation benchmark. |
| Select scalar CASE matrix | Active | 2.123,82 μs | 1.459,28 μs | -664,55 μs | -45,54% | :x: | Complex query benchmark combining scalar subqueries and CASE expressions. |
| Select scalar subquery | Active | 764,75 μs | 2.532,40 μs | 1.767,65 μs | 69,8% | :white_check_mark: | Complex query benchmark using a scalar sub-select. |
| Scalar subquery CASE matrix | Active | 2.562,00 μs | N/A | - | - | - | Scalar subquery CASE matrix benchmark. |
| Window functions | Active | 1.576,11 μs | N/A | - | - | - | Combined row-number, lag, and lead benchmark. |
| STRING_SPLIT projection | Active | 6,58 μs | N/A | - | - | - | Projection benchmark for STRING_SPLIT over a user email column. |
| UNION ALL projection | Active | 881,87 μs | 2.569,30 μs | 1.687,43 μs | 65,68% | :white_check_mark: | Complex query benchmark for UNION ALL over compatible projections. |
| UNION projection | Active | 999,76 μs | 2.135,76 μs | 1.136,00 μs | 53,19% | :white_check_mark: | Complex query benchmark for UNION over compatible projections. |
| Upsert insert then update | Active | N/A | N/A | - | - | - | Insert a row with upsert and then update the same row with a second upsert. |
| Window FIRST_VALUE and LAST_VALUE | Active | 827,54 μs | 198,84 μs | -628,70 μs | -316,18% | :x: | Backlog benchmark for first/last value window functions. |
| Window LAG | Active | 710,15 μs | 2.149,72 μs | 1.439,57 μs | 66,97% | :white_check_mark: | Backlog benchmark for LAG/analytic window processing. |
| Window LEAD | Active | 1.295,90 μs | 1.789,76 μs | 493,86 μs | 27,59% | :white_check_mark: | Backlog benchmark for LEAD/analytic window processing. |
| Window NTH_VALUE | Active | 888,47 μs | 243,10 μs | -645,37 μs | -265,48% | :x: | Backlog benchmark for NTH_VALUE window function. |
| Window NTILE | Active | 696,36 μs | 270,68 μs | -425,69 μs | -157,27% | :x: | Backlog benchmark for NTILE distribution windows. |
| Window PERCENT_RANK and CUME_DIST | Active | 1.490,24 μs | 206,96 μs | -1.283,28 μs | -620,06% | :x: | Backlog benchmark for percentile distribution windows. |
| Window RANK and DENSE_RANK | Active | 1.527,30 μs | 203,94 μs | -1.323,36 μs | -648,9% | :x: | Backlog benchmark for ranking window functions. |
| Window ROW_NUMBER | Active | 1.018,54 μs | 2.286,21 μs | 1.267,67 μs | 55,45% | :white_check_mark: | Backlog benchmark for ROW_NUMBER window function. |
| **Batch** |  |  |  |  |  |  |  |
| Batch insert 10 | Active | 4.106,70 μs | 197.625,88 μs | 193.519,18 μs | 97,92% | :white_check_mark: | Multi-statement / runner-oriented batch insert scenario. |
| Batch insert 100 | Active | 10.602,82 μs | 243.731,07 μs | 233.128,25 μs | 95,65% | :white_check_mark: | Multi-statement / runner-oriented batch insert 100 scenario. |
| Batch mixed read/write | Active | 4.377,33 μs | 166.542,22 μs | 162.164,89 μs | 97,37% | :white_check_mark: | Mixed DML and query batch flow closer to real application scripts. |
| Batch non-query | Active | 3.328,38 μs | 237.209,76 μs | 233.881,38 μs | 98,6% | :white_check_mark: | Benchmark for pure non-query batch execution. |
| Batch reader multi-result | Active | 3.547,43 μs | 182.409,32 μs | 178.861,90 μs | 98,06% | :white_check_mark: | ExecuteReader and multi-result batch flow. |
| Batch row count in batch | Deprecated | 3.300,08 μs | N/A | - | - | - | Alias benchmark for the batched row-count flow. |
| Batch scalar | Active | 3.224,53 μs | 172.801,82 μs | 169.577,30 μs | 98,13% | :white_check_mark: | Multi-statement scalar pipeline benchmark. |
| Batch transaction control | Active | 3.360,49 μs | 160.968,10 μs | 157.607,61 μs | 97,91% | :white_check_mark: | Batch flow with BEGIN/COMMIT/ROLLBACK or equivalent transaction control. |
| Insert batch 10 | Active | 3.564,13 μs | 541.486,12 μs | 537.922,00 μs | 99,34% | :white_check_mark: | New benchmark for smaller batch size to complement InsertBatch100. |
| Insert batch 100 | Active | 27.064,13 μs | 2.004.727,25 μs | 1.977.663,13 μs | 98,65% | :white_check_mark: |  |
| Insert batch 100 parallel | Active | 26.534,75 μs | 437.433,44 μs | 410.898,69 μs | 93,93% | :white_check_mark: | Priority benchmark to measure concurrent batch insert throughput. |
| Parse multi-statement batch | Active | N/A | N/A | - | - | - | Parser benchmark for multi-statement scripts and batch splitting. |
| Row count in batch | Active | 2.063,41 μs | 219.603,93 μs | 217.540,52 μs | 99,06% | :white_check_mark: | Rowcount tracking across batch statements. |
| **Core** |  |  |  |  |  |  |  |
| All rows count | Active | 827,12 μs | N/A | - | - | - | Count the rows returned by a select over the seeded users table. |
| All rows snapshot | Active | 850,38 μs | N/A | - | - | - | Capture the ordered Name snapshot returned by a select over the seeded users table. |
| Check constraints invalid insert | Active | 1.633,03 μs | N/A | - | - | - | Attempt an insert that violates a CHECK constraint. |
| Check constraints invalid update | Active | 3.640,80 μs | N/A | - | - | - | Attempt an update that violates a CHECK constraint. |
| Check constraints valid insert | Active | 2.149,93 μs | N/A | - | - | - | Insert a row that satisfies the configured CHECK constraints. |
| Connection open | Active | 49,87 μs | 15.147,08 μs | 15.097,21 μs | 99,67% | :white_check_mark: |  |
| Delete by PK | Active | 2.535,04 μs | 269.361,62 μs | 266.826,58 μs | 99,06% | :white_check_mark: |  |
| Insert custom start id | Active | 4.255,04 μs | 202.887,41 μs | 198.632,37 μs | 97,9% | :white_check_mark: | Insert rows starting from a custom id. |
| Insert default columns | Active | 2.385,90 μs | N/A | - | - | - | Insert a row while omitting the default-backed columns. |
| Insert NOT NULL without default | Active | 835,28 μs | N/A | - | - | - | Attempt an insert that omits a required NOT NULL column. |
| Insert nullable columns | Active | 1.826,30 μs | N/A | - | - | - | Insert a row while omitting nullable columns. |
| Insert single row | Active | 2.812,32 μs | 158.140,54 μs | 155.328,22 μs | 98,22% | :white_check_mark: |  |
| Parameter date and currency matrix | Active | 2.113,13 μs | 201.431,98 μs | 199.318,85 μs | 98,95% | :white_check_mark: | Benchmark for typed parameter projection across date and currency values. |
| Parameter insert null round trip | Active | 3.405,44 μs | N/A | - | - | - | Benchmark for inserting nullable typed parameters and reading them back. |
| Parameter insert round trip | Active | 4.353,43 μs | N/A | - | - | - | Benchmark for inserting rows with typed parameters and reading them back. |
| Parameter insert single | Active | 2.072,85 μs | 188.599,10 μs | 186.526,25 μs | 98,9% | :white_check_mark: | Benchmark for binding parameters in a single-row INSERT. |
| Parameter projection | Active | 2.425,23 μs | 161.794,50 μs | 159.369,28 μs | 98,5% | :white_check_mark: | Benchmark for binding a broad set of parameter types in a scalar projection. |
| Parameter round trip matrix | Active | 3.368,85 μs | 235.632,85 μs | 232.264,00 μs | 98,57% | :white_check_mark: | Benchmark for a typed insert/select round trip over user columns. |
| Parameter select by id | Active | 603,95 μs | 2.047,05 μs | 1.443,10 μs | 70,5% | :white_check_mark: | Benchmark for a parameterized lookup by id over a seeded users table. |
| Parameter select by name | Active | 738,16 μs | 2.420,30 μs | 1.682,14 μs | 69,5% | :white_check_mark: | Benchmark for a parameterized lookup by name over a seeded users table. |
| Parameter type matrix | Active | 2.334,76 μs | 199.137,78 μs | 196.803,02 μs | 98,83% | :white_check_mark: | Benchmark for typed parameter projection across text, numeric, temporal, GUID, and binary values. |
| Parameter update/delete round trip | Active | 2.910,49 μs | N/A | - | - | - | Parameterized update and delete round trip over the users table. |
| Row count after insert | Active | 1.357,50 μs | 166.838,00 μs | 165.480,50 μs | 99,19% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-insert tracking. |
| Row count after select | Active | 437,69 μs | 1.999,10 μs | 1.561,41 μs | 78,11% | :white_check_mark: | FOUND_ROWS()/rowcount-style post-select tracking. |
| Row count after update | Active | 1.647,43 μs | 195.881,65 μs | 194.234,23 μs | 99,16% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-update tracking. |
| Select by PK | Active | 617,05 μs | 2.260,69 μs | 1.643,64 μs | 72,71% | :white_check_mark: |  |
| Select join | Active | 904,36 μs | 2.583,36 μs | 1.679,00 μs | 64,99% | :white_check_mark: |  |
| Join count | Active | 931,43 μs | N/A | - | - | - | Count the joined rows returned by the users and orders join. |
| Sequence CASE/WHERE matrix | Active | pending | N/A | - | - | - | Evaluate sequence values inside CASE and WHERE predicates. |
| Sequence current value | Active | pending | N/A | - | - | - | Read the current value from a database sequence after consumption. |
| Sequence expression filter | Active | pending | N/A | - | - | - | Use a sequence expression inside a filtered query. |
| Sequence insert expression | Active | pending | N/A | - | - | - | Insert rows using a sequence expression inside VALUES. |
| Sequence insert round-trip | Active | pending | N/A | - | - | - | Insert rows using sequence-generated keys and read them back. |
| Sequence join aggregate | Active | pending | N/A | - | - | - | Join sequence-driven rows and aggregate the results. |
| Sequence next value | Active | pending | N/A | - | - | - |  |
| Sequence select projection | Active | pending | N/A | - | - | - | Project the next sequence value in a SELECT query. |
| Sequence temporal matrix | Active | pending | N/A | - | - | - | Combine sequence values with temporal expressions. |
| Stored procedure call | Active | 399,98 μs | 6,43 μs | -393,56 μs | -6125,37% | :x: | Benchmark for calling a registered stored procedure in the mock runtime. |
| Typed field and function blend | Active | 8.263,80 μs | 342.544,78 μs | 334.280,98 μs | 97,59% | :white_check_mark: | Typed inserts followed by common scalar functions over numeric, text, and temporal columns. |
| Typed field calculation matrix | Active | 5.507,55 μs | 360.344,24 μs | 354.836,69 μs | 98,47% | :white_check_mark: | Large projection query over typed columns with casts, arithmetic, and predicates. |
| Typed field cast calculation matrix | Active | 6.177,35 μs | 250.389,54 μs | 244.212,19 μs | 97,53% | :white_check_mark: | Typed inserts followed by casts, arithmetic, and boolean-style calculations. |
| Typed field compound predicate matrix | Active | 3.231,33 μs | 280.554,02 μs | 277.322,70 μs | 98,85% | :white_check_mark: | Typed inserts followed by a compound predicate count over text and null checks. |
| Typed field function matrix | Active | 5.090,15 μs | 296.705,32 μs | 291.615,17 μs | 98,28% | :white_check_mark: | Large projection query over typed columns with common SQL functions. |
| Typed field null comparison matrix | Active | 6.010,94 μs | 237.067,95 μs | 231.057,01 μs | 97,46% | :white_check_mark: | Typed inserts followed by null-handling and comparison predicates. |
| Typed field predicate matrix | Active | 5.025,83 μs | 251.650,63 μs | 246.624,81 μs | 98% | :white_check_mark: | Typed inserts followed by LIKE, BETWEEN, and null predicates. |
| Typed field storage matrix | Active | 7.072,30 μs | 344.408,48 μs | 337.336,18 μs | 97,95% | :white_check_mark: | Insert and read back a wide typed column matrix with boundary values. |
| Typed field text case matrix | Active | 6.155,70 μs | 277.350,63 μs | 271.194,93 μs | 97,78% | :white_check_mark: | Typed inserts followed by case conversion, trimming, and text predicates. |
| Typed field text length matrix | Active | 6.563,75 μs | 242.712,76 μs | 236.149,01 μs | 97,3% | :white_check_mark: | Typed inserts followed by text length, trim, and comparison projections. |
| Update by PK | Active | 2.434,40 μs | 307.588,88 μs | 305.154,47 μs | 99,21% | :white_check_mark: |  |
| Update/delete round trip | Active | 3.507,70 μs | 311.906,78 μs | 308.399,08 μs | 98,88% | :white_check_mark: | Update one row and delete another row in a single benchmark flow. |
| Upsert | Active | 2.670,93 μs | 156.599,20 μs | 153.928,28 μs | 98,29% | :white_check_mark: |  |
| **Dialect** |  |  |  |  |  |  |  |
| APPROX_COUNT_DISTINCT | Active | 353,68 μs | N/A | - | - | - | Benchmark for APPROX_COUNT_DISTINCT. |
| Compression | Active | 149,48 μs | N/A | - | - | - | Benchmark for COMPRESS and DECOMPRESS. |
| DB2 alias math | Active | 4,36 μs | N/A | - | - | - | Benchmark for ABSVAL, MOD, TRUNC, and TRUNCATE. |
| Execute block SQLSTATE 23000 | Active | N/A | N/A | - | - | - | Firebird EXECUTE BLOCK benchmark that traps SQLSTATE 23000. |
| Firebird alias math | Active | 7,16 μs | N/A | - | - | - | Benchmark for ABSVAL, BIN, COSH, SINH, TANH, and TRUNC. |
| FORMAT | Active | 3,36 μs | N/A | - | - | - | Benchmark for FORMAT. |
| FORMATMESSAGE | Active | 5,34 μs | N/A | - | - | - | Benchmark for FORMATMESSAGE. |
| Greatest/least/mod | Active | 6,43 μs | N/A | - | - | - | Benchmark for GREATEST, LEAST, and MOD. |
| ISJSON | Active | 4,74 μs | N/A | - | - | - | Benchmark for ISJSON. |
| Math COT | Active | 341,95 μs | N/A | - | - | - | Benchmark for COT and related inverse-trigonometric math. |
| Math functions | Active | 2.358,05 μs | N/A | - | - | - | Benchmark for ABS, CEIL/CEILING, DEGREES, FLOOR, LN/LOG10, POWER, RADIANS, ROUND, SIGN, SQRT, and SQUARE. |
| Math LOG2 | Active | 363,36 μs | N/A | - | - | - | Benchmark for LOG2. |
| Math LOG base | Active | 408,78 μs | N/A | - | - | - | Benchmark for an explicit-base LOG function. |
| Math PI | Active | 497,53 μs | N/A | - | - | - | Benchmark for PI. |
| Math RAND | Active | 412,26 μs | N/A | - | - | - | Benchmark for RAND. |
| Math remainder | Active | 5,82 μs | N/A | - | - | - | Benchmark for REMAINDER or MOD-style math operations. |
| Math transcendental functions | Active | 1.219,43 μs | N/A | - | - | - | Benchmark for ACOS, ASIN, ATAN, ATAN2, COS, EXP, SIN, and TAN. |
| Math TRUNC | Active | 7,54 μs | N/A | - | - | - | Benchmark for TRUNC and optional scale variants. |
| MySQL utility math | Active | 1.438,10 μs | N/A | - | - | - | Benchmark for BIN, GREATEST, LEAST, LOG2, MOD, POW, and TRUNCATE. |
| Parse family | Active | 301,04 μs | N/A | - | - | - | Benchmark for PARSE, TRY_CONVERT, and TRY_PARSE. |
| Parse string aggregate within group | Active | N/A | N/A | - | - | - | Parser benchmark for ordered-set aggregate syntax. |
| Percentile aggregate functions | Active | 6,94 μs | N/A | - | - | - | Benchmark for PERCENTILE_CONT and PERCENTILE_DISC. |
| SCOPE_IDENTITY | Active | 220,88 μs | N/A | - | - | - | Benchmark for SCOPE_IDENTITY. |
| SOUNDEX | Active | 218,86 μs | N/A | - | - | - | Benchmark for SOUNDEX and DIFFERENCE. |
| SQL Server aggregate functions | Active | 301,69 μs | N/A | - | - | - | Benchmark for SQL Server aggregate scalar functions. |
| SQL Server context functions | Active | 275,93 μs | N/A | - | - | - | Benchmark for SQL Server context scalar functions. |
| SQL Server metadata functions | Active | 252,18 μs | N/A | - | - | - | Benchmark for SQL Server metadata scalar functions. |
| SQL Server session functions | Active | 190,88 μs | N/A | - | - | - | Benchmark for SQL Server session scalar functions. |
| SQL Server special functions | Active | 711,88 μs | N/A | - | - | - | Benchmark for SQL Server special scalar functions. |
| SQL Server system functions | Active | 317,70 μs | N/A | - | - | - | Benchmark for SQL Server system scalar functions. |
| SQL Server transaction state functions | Active | 296,96 μs | N/A | - | - | - | Benchmark for SQL Server transaction-state scalar functions. |
| String aggregate | Active | 609,86 μs | 2.448,22 μs | 1.838,36 μs | 75,09% | :white_check_mark: |  |
| String aggregate custom separator | Active | 666,80 μs | 2.298,40 μs | 1.631,60 μs | 70,99% | :white_check_mark: | Aggregate concatenation with custom separator benchmark. |
| String aggregate distinct | Active | 1.110,38 μs | 5.270,46 μs | 4.160,09 μs | 78,93% | :white_check_mark: | DISTINCT aggregate concatenation benchmark. |
| String aggregate group case matrix | Active | 1.290,76 μs | N/A | - | - | - | Grouped string aggregation matrix with CASE and COALESCE. |
| String aggregate large group | Active | 682,98 μs | 3.242,44 μs | 2.559,47 μs | 78,94% | :white_check_mark: | Large-group concatenation benchmark to stress aggregation engine. |
| String aggregate ordered | Active | 798,49 μs | 5.517,29 μs | 4.718,80 μs | 85,53% | :white_check_mark: | Ordered STRING_AGG / GROUP_CONCAT / LISTAGG benchmark. |
| String aggregate summary matrix | Active | 1.389,96 μs | N/A | - | - | - | Summary matrix combining ordered concatenation and row-count checks. |
| String aggregation group case matrix | Active | 1.467,27 μs | N/A | - | - | - | Alias benchmark for the grouped string aggregation matrix. |
| String aggregation summary matrix | Deprecated | 1.428,06 μs | N/A | - | - | - | Alias benchmark for the string aggregation summary matrix. |
| String aggregation variants | Active | 3.143,48 μs | N/A | - | - | - | Composite benchmark for the plain, ordered, distinct, custom-separator, and large-group string aggregation flows. |
| String basic functions | Active | 422,45 μs | N/A | - | - | - | Benchmark for LEN, LTRIM, RTRIM, and UNICODE. |
| STRING_ESCAPE | Active | 6,33 μs | N/A | - | - | - | Benchmark for STRING_ESCAPE. |
| SQL Server string metadata functions | Active | 195,83 μs | N/A | - | - | - | Benchmark for PARSENAME, QUOTENAME, and STR. |
| SQL Server string utility functions | Active | 263,90 μs | N/A | - | - | - | Benchmark for ASCII, CHARINDEX, BINARY_CHECKSUM, CHECKSUM, REPLICATE, REVERSE, SPACE, and STUFF. |
| TRANSLATE | Active | 3,77 μs | N/A | - | - | - | Benchmark for TRANSLATE. |
| **Json** |  |  |  |  |  |  |  |
| JSON each from array | Active | 6,48 μs | N/A | - | - | - | Read rows from json_each over a JSON array. |
| JSON each from object | Active | 6,40 μs | N/A | - | - | - | Read rows from json_each over a JSON object. |
| JSON insert cast | Active | 359,18 μs | 1.900,68 μs | 1.541,50 μs | 81,1% | :white_check_mark: | JSON insert/extract flow including type coercion and cast overhead. |
| JSON insert cast returns null | Active | 513,49 μs | N/A | - | - | - | Alias benchmark for the JSON insert/cast flow when the provider returns null. |
| JSON missing path read | Active | 622,72 μs | N/A | - | - | - | Path-oriented JSON extraction when the target path is absent. |
| JSON missing path returns null | Deprecated | 527,83 μs | N/A | - | - | - | Alias benchmark for a missing JSON path that returns null. |
| JSON_MODIFY replace | Active | 6,28 μs | N/A | - | - | - | Replace a nested JSON value with JSON_MODIFY. |
| JSON path read | Active | 452,88 μs | 1.975,05 μs | 1.522,17 μs | 77,07% | :white_check_mark: | Path-oriented JSON extraction with nested traversal. |
| JSON_QUERY root fragment | Active | 5,70 μs | N/A | - | - | - | Read a raw root fragment with JSON_QUERY. |
| JSON scalar read | Active | 563,61 μs | 1.335,20 μs | 771,59 μs | 57,79% | :white_check_mark: | JSON_VALUE / JSON_EXTRACT / operator-based scalar access. |
| JSON tree structure | Active | 6,11 μs | N/A | - | - | - | Read rows from json_tree over JSON. |
| JSON typed field matrix | Active | 6.741,60 μs | 162.020,00 μs | 155.278,40 μs | 95,84% | :white_check_mark: | Large projection query over JSON profile columns and typed fields. |
| OPENJSON array | Active | 9,34 μs | N/A | - | - | - | Read rows from OPENJSON over a JSON array. |
| Parse JSON extract | Active | N/A | N/A | - | - | - | Parser benchmark for JSON path extraction expressions. |
| **Setup** |  |  |  |  |  |  |  |
| Create schema | Active | 633,01 μs | 145.106,17 μs | 144.473,16 μs | 99,56% | :white_check_mark: |  |
| Create table | Active | 915,36 μs | 146.019,10 μs | 145.103,74 μs | 99,37% | :white_check_mark: | Create the benchmark users table. |
| Create table with FK | Active | 1.599,68 μs | 291.961,24 μs | 290.361,57 μs | 99,45% | :white_check_mark: | Create the benchmark users and orders tables with a foreign-key relationship. |
| Create table with FK insert | Active | 1.734,03 μs | 240.621,24 μs | 238.887,22 μs | 99,28% | :white_check_mark: | Create the foreign-key tables and insert a referenced row. |
| Drop table | Active | 981,92 μs | 106.593,34 μs | 105.611,42 μs | 99,08% | :white_check_mark: | Drop the benchmark users table created by the DDL workflow. |
| Insert in table with FK | Deprecated | 1.796,62 μs | N/A | - | - | - | Alias benchmark for the foreign-key table insert flow. |
| **Temporal** |  |  |  |  |  |  |  |
| Date scalar | Active | 164,12 μs | 2.043,93 μs | 1.879,80 μs | 91,97% | :white_check_mark: |  |
| Scalar temporal matrix | Active | 1.044,61 μs | N/A | - | - | - | Composite benchmark for date scalar, current timestamp, DATEADD, and current-time predicate/order flows. |
| Temporal arithmetic matrix | Active | 6.244,58 μs | 160.139,94 μs | 153.895,37 μs | 96,1% | :white_check_mark: | Large projection query over temporal arithmetic and fallback logic. |
| Temporal comparison matrix | Active | 7.168,28 μs | 144.611,60 μs | 137.443,33 μs | 95,04% | :white_check_mark: | Large projection query over temporal comparisons and fallback logic. |
| Temporal current timestamp | Active | 156,38 μs | 2.676,03 μs | 2.519,65 μs | 94,16% | :white_check_mark: | CURRENT_TIMESTAMP / NOW / GETDATE / SYSTIMESTAMP benchmark. |
| Temporal DATEADD | Active | 522,72 μs | 1.509,33 μs | 986,61 μs | 65,37% | :white_check_mark: | DATEADD / DATE_ADD / TIMESTAMPADD cross-dialect benchmark. |
| Temporal DATEDIFF_BIG | Active | 4,97 μs | N/A | - | - | - | DATEDIFF_BIG benchmark for large-span differences. |
| Temporal DATETRUNC | Active | 6,66 μs | N/A | - | - | - | DATETRUNC benchmark for SQL Server-compatible providers. |
| Temporal EOMONTH | Active | 5,97 μs | N/A | - | - | - | EOMONTH benchmark for month-end calculation. |
| Temporal field matrix | Active | 5.477,28 μs | 167.272,92 μs | 161.795,65 μs | 96,73% | :white_check_mark: | Large projection query over temporal columns and typed fields. |
| Temporal FROMPARTS | Active | 6,04 μs | N/A | - | - | - | DATEFROMPARTS, DATETIMEFROMPARTS, and related constructor benchmark. |
| Temporal NOW in ORDER BY | Active | 620,13 μs | 1.735,88 μs | 1.115,75 μs | 64,28% | :white_check_mark: | Sort/order benchmark involving current time expressions. |
| Temporal NOW in WHERE | Active | 231,24 μs | 2.538,58 μs | 2.307,34 μs | 90,89% | :white_check_mark: | Predicate evaluation with current time function. |
| Temporal time zone offset | Active | 4,58 μs | N/A | - | - | - | DATEPART, DATENAME, TODATETIMEOFFSET, and SWITCHOFFSET benchmark. |
| **Transactions** |  |  |  |  |  |  |  |
| Nested savepoint flow | Active | 2.853,07 μs | 163.732,53 μs | 160.879,45 μs | 98,26% | :white_check_mark: | Benchmark for nested savepoint orchestration in realistic transactional flows. |
| Parameter transaction commit | Active | 5.138,30 μs | 133.765,11 μs | 128.626,81 μs | 96,16% | :white_check_mark: | Commit typed parameter inserts inside a transaction. |
| Parameter transaction rollback | Active | 2.255,35 μs | 153.349,26 μs | 151.093,91 μs | 98,53% | :white_check_mark: | Roll back typed parameter inserts inside a transaction. |
| Release savepoint | Active | 118,95 μs | 3.757,76 μs | 3.638,81 μs | 96,83% | :white_check_mark: | Benchmark for RELEASE SAVEPOINT handling. |
| Rollback to savepoint | Active | 2.005,55 μs | 134.854,88 μs | 132.849,33 μs | 98,51% | :white_check_mark: | Benchmark for rollback-to-savepoint and snapshot restoration. |
| Savepoint create | Active | 86,88 μs | 3.356,23 μs | 3.269,36 μs | 97,41% | :white_check_mark: | Benchmark for SAVEPOINT creation cost and transaction state tracking. |
| Transactional update/delete commit | Active | 2.651,95 μs | 160.142,66 μs | 157.490,71 μs | 98,34% | :white_check_mark: | Commit an update/delete workflow inside one transaction. |
| Transaction commit | Active | 1.668,35 μs | 132.644,33 μs | 130.975,98 μs | 98,74% | :white_check_mark: |  |
| Transaction rollback | Active | 2.186,88 μs | 121.066,85 μs | 118.879,98 μs | 98,19% | :white_check_mark: |  |

Source files:
- ./../../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.MySql_DbSqlLikeMem_Benchmarks-report.html
- ./../../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.MySql_Testcontainers_Benchmarks-report.html

## MariaDB

| Feature | Status | DbSqlLikeMem | Testcontainers | Diff | Percent | Result | Description |
|---|:---:|---:|---:|---:|---:|:---:|:---:|
| **AdvancedQuery** |  |  |  |  |  |  |  |
| Apply temporal composite | Active | 6.848,73 μs | N/A | - | - | - | Composite benchmark that combines CROSS APPLY, OUTER APPLY, and temporal joins. |
| Apply window temporal composite | Active | 19.257,80 μs | N/A | - | - | - | Composite benchmark that combines CROSS APPLY, OUTER APPLY, and window-temporal joins. |
| Batch returning insert | Deprecated | N/A | N/A | - | - | - | Alias benchmark for the batch insert returning flow. |
| BETWEEN predicate | Active | 702,68 μs | N/A | - | - | - | BETWEEN predicate benchmark over the seeded users table. |
| Cross apply projection | Active | 1.836,70 μs | 1.562,35 μs | -274,35 μs | -17,56% | :x: | Complex query benchmark using CROSS APPLY or LATERAL semantics. |
| CTE materialized hint | Active | 9,17 μs | N/A | - | - | - | CTE query that uses a MATERIALIZED hint when the provider supports it. |
| CTE simple | Active | 741,43 μs | 2.817,25 μs | 2.075,82 μs | 73,68% | :white_check_mark: | Backlog benchmark for common table expressions. |
| Distinct LIKE order by ordinal matrix | Active | 1.019,84 μs | N/A | - | - | - | DISTINCT projection with a text filter ordered by ordinal position. |
| Distinct ON projection | Active | 5,18 μs | N/A | - | - | - | DISTINCT ON projection over users and orders. |
| Distinct order by ordinal matrix | Active | 948,75 μs | N/A | - | - | - | DISTINCT projection ordered by ordinal position. |
| Distinct projection | Active | 564,13 μs | 1.847,20 μs | 1.283,08 μs | 69,46% | :white_check_mark: | Complex query benchmark for DISTINCT projection paths. |
| Equal predicate | Active | 982,48 μs | N/A | - | - | - | Equality predicate benchmark over the seeded users table. |
| FOR JSON PATH projection | Active | 4,40 μs | N/A | - | - | - | Projection benchmark for FOR JSON PATH over the users table. |
| Greater-than-or-equal predicate | Active | 727,85 μs | N/A | - | - | - | Greater-than-or-equal predicate benchmark over the seeded users table. |
| Greater-than predicate | Active | 648,05 μs | N/A | - | - | - | Greater-than predicate benchmark over the seeded users table. |
| Group by HAVING | Active | 1.454,42 μs | 2.885,66 μs | 1.431,24 μs | 49,6% | :white_check_mark: | Complex query benchmark for GROUP BY ... HAVING. |
| Group by name having matrix | Active | 1.258,28 μs | N/A | - | - | - | Group users by Name with HAVING filtering. |
| Group by name initial matrix | Active | 3.706,44 μs | N/A | - | - | - | Group users by their initial letter and aggregate the counts. |
| Group by ordinal matrix | Active | 1.087,47 μs | N/A | - | - | - | Group users by ordinal position. |
| IN-list predicate | Active | 737,12 μs | N/A | - | - | - | IN-list predicate benchmark over the seeded users table. |
| Join cast null matrix | Active | 2.609,00 μs | N/A | - | - | - | Joined users-and-orders projection with casts and null handling. |
| Join cast text comparison matrix | Active | 3.969,08 μs | N/A | - | - | - | Joined users-and-orders projection with text casts and comparisons. |
| Join distinct case matrix | Active | 1.897,28 μs | N/A | - | - | - | Joined users-and-orders projection with DISTINCT counts and CASE expressions. |
| Join distinct HAVING matrix | Active | 2.442,50 μs | N/A | - | - | - | Joined users-and-orders projection with DISTINCT counts and HAVING filtering. |
| Join HAVING cast matrix | Active | 4.790,20 μs | N/A | - | - | - | Joined users-and-orders projection with HAVING filters and casts. |
| Join length numeric matrix | Active | 3.596,38 μs | N/A | - | - | - | Joined users-and-orders projection with text-length and numeric comparisons. |
| Join null aggregate matrix | Active | 3.246,85 μs | N/A | - | - | - | Joined users-and-orders projection with null-handling aggregates. |
| Join temporal matrix | Active | 3.135,95 μs | N/A | - | - | - | Joined temporal comparison matrix. |
| Join text case length matrix | Active | 3.032,90 μs | N/A | - | - | - | Joined users-and-orders projection with text-case, length, and aggregate comparisons. |
| Join typed expression matrix | Active | 3.925,63 μs | N/A | - | - | - | Joined users-and-orders projection with typed expressions and aggregates. |
| Join window aggregate temporal matrix | Active | 4.298,20 μs | N/A | - | - | - | Joined window, aggregate, and temporal matrix. |
| Join window matrix | Active | 2.005,63 μs | N/A | - | - | - | Joined window-function matrix. |
| Join window temporal matrix | Active | 2.415,23 μs | N/A | - | - | - | Joined window-function matrix with temporal comparisons. |
| Less-than-or-equal predicate | Active | 769,42 μs | N/A | - | - | - | Less-than-or-equal predicate benchmark over the seeded users table. |
| Less-than predicate | Active | 693,73 μs | N/A | - | - | - | Less-than predicate benchmark over the seeded users table. |
| LIKE predicate | Active | 887,70 μs | N/A | - | - | - | LIKE predicate benchmark over the seeded users table. |
| Merge basic | Deprecated | N/A | 74.718,88 μs | - | - | - | Provider-specific alias for the upsert path. |
| Merge insert then update | Active | N/A | N/A | - | - | - | Insert a row with merge and then update the same row with a second merge. |
| Multi-join aggregate | Active | 1.803,23 μs | 2.360,60 μs | 557,38 μs | 23,61% | :white_check_mark: | Complex query benchmark for repeated joins with aggregate cardinality. |
| Name pagination matrix | Active | 943,00 μs | N/A | - | - | - | Paginate a seeded users table ordered by Name. |
| Not equal predicate | Active | 952,04 μs | N/A | - | - | - | Not-equal predicate benchmark over the seeded users table. |
| NOT IN subquery NULL | Active | 53.018,33 μs | N/A | - | - | - | NOT IN subquery benchmark with a NULL branch. |
| NOT LIKE predicate | Active | 667,90 μs | N/A | - | - | - | NOT LIKE predicate benchmark over the seeded users table. |
| Order by Name descending matrix | Active | 617,67 μs | N/A | - | - | - | Order the seeded users table by Name in descending order. |
| Order by Name matrix | Active | 624,00 μs | N/A | - | - | - | Order the seeded users table by Name. |
| Order by ordinal matrix | Active | 737,74 μs | N/A | - | - | - | Order the seeded users table by ordinal position. |
| Outer apply projection | Active | 1.575,43 μs | 3.689,31 μs | 2.113,88 μs | 57,3% | :white_check_mark: | Complex query benchmark using OUTER APPLY or LEFT LATERAL semantics. |
| Paged name projection | Active | 700,40 μs | 4.650,52 μs | 3.950,12 μs | 84,94% | :white_check_mark: | Complex query benchmark for ordered pagination across dialects. |
| Parse auto-dialect TOP/LIMIT/FETCH | Active | N/A | N/A | - | - | - | Parser benchmark for automatic pagination dialect adaptation. |
| Parse complex join | Active | N/A | N/A | - | - | - | Parser-focused benchmark for larger join trees and predicates. |
| Parse insert returning | Active | N/A | N/A | - | - | - | Parser benchmark for INSERT ... RETURNING flows. |
| Parse on conflict do update | Active | N/A | N/A | - | - | - | Parser benchmark for PostgreSQL/SQLite style UPSERT syntax handling. |
| Parse simple select | Active | N/A | N/A | - | - | - | Parser-focused benchmark to isolate simple SELECT parsing cost. |
| Partition pruning select | Active | 1.016,42 μs | 2.376,63 μs | 1.360,21 μs | 57,23% | :white_check_mark: | Backlog benchmark for partition-pruned read paths. |
| Pivot count | Active | 936,64 μs | 1.796,05 μs | 859,41 μs | 47,85% | :white_check_mark: | Backlog benchmark for PIVOT/UNPIVOT style transformation. |
| Relational composite | Active | 16.697,00 μs | N/A | - | - | - | Composite benchmark that chains the core relational query flows. |
| Returning insert | Active | N/A | 66.235,34 μs | - | - | - | MariaDB-specific INSERT RETURNING benchmark; other providers fall back to a plain insert path. |
| Returning update | Deprecated | N/A | 74.417,10 μs | - | - | - | Provider-specific alias for a plain update/readback path when RETURNING or OUTPUT is unavailable. |
| Apply projection | Active | 2.465,87 μs | N/A | - | - | - | Combined CROSS APPLY and OUTER APPLY projection benchmark. |
| Select BETWEEN LIKE ORDER BY | Active | 866,10 μs | 2.373,81 μs | 1.507,71 μs | 63,51% | :white_check_mark: | Combined predicate and ordering benchmark using BETWEEN, LIKE, and ORDER BY. |
| Select correlated count | Active | 1.963,90 μs | 2.326,35 μs | 362,45 μs | 15,58% | :white_check_mark: | Complex query benchmark using a correlated COUNT subquery in a predicate. |
| Select EXISTS predicate | Active | 1.064,08 μs | 2.574,81 μs | 1.510,74 μs | 58,67% | :white_check_mark: | Complex query benchmark using EXISTS with a correlated subquery. |
| Select IN subquery | Active | 1.086,33 μs | 1.514,58 μs | 428,25 μs | 28,27% | :white_check_mark: | Complex query benchmark using an IN sub-select predicate. |
| Select LEFT JOIN anti-join | Active | 1.296,37 μs | 1.487,85 μs | 191,48 μs | 12,87% | :white_check_mark: | Complex query benchmark using LEFT JOIN ... IS NULL anti-join semantics. |
| Select NOT EXISTS predicate | Active | 1.168,42 μs | 3.487,76 μs | 2.319,34 μs | 66,5% | :white_check_mark: | Complex query benchmark using NOT EXISTS with a correlated subquery. |
| Select NOT IN subquery | Active | 1.285,08 μs | 2.178,50 μs | 893,43 μs | 41,01% | :white_check_mark: | Complex query benchmark using a NOT IN sub-select predicate. |
| Range and pivot | Active | 3.805,15 μs | N/A | - | - | - | Combined range filtering and pivot-style aggregation benchmark. |
| Select scalar CASE matrix | Active | 2.303,96 μs | 2.942,15 μs | 638,19 μs | 21,69% | :white_check_mark: | Complex query benchmark combining scalar subqueries and CASE expressions. |
| Select scalar subquery | Active | 1.004,15 μs | 2.483,78 μs | 1.479,63 μs | 59,57% | :white_check_mark: | Complex query benchmark using a scalar sub-select. |
| Scalar subquery CASE matrix | Active | 2.559,73 μs | N/A | - | - | - | Scalar subquery CASE matrix benchmark. |
| Window functions | Active | 2.115,00 μs | N/A | - | - | - | Combined row-number, lag, and lead benchmark. |
| STRING_SPLIT projection | Active | 5,68 μs | N/A | - | - | - | Projection benchmark for STRING_SPLIT over a user email column. |
| UNION ALL projection | Active | 1.048,34 μs | 2.038,23 μs | 989,89 μs | 48,57% | :white_check_mark: | Complex query benchmark for UNION ALL over compatible projections. |
| UNION projection | Active | 1.069,15 μs | 1.441,40 μs | 372,25 μs | 25,83% | :white_check_mark: | Complex query benchmark for UNION over compatible projections. |
| Upsert insert then update | Active | N/A | N/A | - | - | - | Insert a row with upsert and then update the same row with a second upsert. |
| Window FIRST_VALUE and LAST_VALUE | Active | 2.335,28 μs | 360,00 μs | -1.975,28 μs | -548,69% | :x: | Backlog benchmark for first/last value window functions. |
| Window LAG | Active | 899,46 μs | 2.084,03 μs | 1.184,57 μs | 56,84% | :white_check_mark: | Backlog benchmark for LAG/analytic window processing. |
| Window LEAD | Active | 1.383,70 μs | 2.100,50 μs | 716,80 μs | 34,13% | :white_check_mark: | Backlog benchmark for LEAD/analytic window processing. |
| Window NTH_VALUE | Active | 1.487,10 μs | 181,10 μs | -1.306,00 μs | -721,15% | :x: | Backlog benchmark for NTH_VALUE window function. |
| Window NTILE | Active | 1.052,80 μs | 196,18 μs | -856,63 μs | -436,66% | :x: | Backlog benchmark for NTILE distribution windows. |
| Window PERCENT_RANK and CUME_DIST | Active | 2.783,33 μs | 209,28 μs | -2.574,05 μs | -1229,96% | :x: | Backlog benchmark for percentile distribution windows. |
| Window RANK and DENSE_RANK | Active | 3.281,48 μs | 212,68 μs | -3.068,80 μs | -1442,92% | :x: | Backlog benchmark for ranking window functions. |
| Window ROW_NUMBER | Active | 809,93 μs | 1.487,73 μs | 677,80 μs | 45,56% | :white_check_mark: | Backlog benchmark for ROW_NUMBER window function. |
| **Batch** |  |  |  |  |  |  |  |
| Batch insert 10 | Active | 1.937,26 μs | 72.541,15 μs | 70.603,89 μs | 97,33% | :white_check_mark: | Multi-statement / runner-oriented batch insert scenario. |
| Batch insert 100 | Active | 8.649,24 μs | 66.701,48 μs | 58.052,24 μs | 87,03% | :white_check_mark: | Multi-statement / runner-oriented batch insert 100 scenario. |
| Batch mixed read/write | Active | 2.322,45 μs | 68.915,20 μs | 66.592,75 μs | 96,63% | :white_check_mark: | Mixed DML and query batch flow closer to real application scripts. |
| Batch non-query | Active | 2.650,08 μs | 72.126,62 μs | 69.476,55 μs | 96,33% | :white_check_mark: | Benchmark for pure non-query batch execution. |
| Batch reader multi-result | Active | 2.846,80 μs | 76.850,61 μs | 74.003,81 μs | 96,3% | :white_check_mark: | ExecuteReader and multi-result batch flow. |
| Batch row count in batch | Deprecated | 1.991,45 μs | N/A | - | - | - | Alias benchmark for the batched row-count flow. |
| Batch scalar | Active | 2.785,50 μs | 70.844,38 μs | 68.058,88 μs | 96,07% | :white_check_mark: | Multi-statement scalar pipeline benchmark. |
| Batch transaction control | Active | 2.565,26 μs | 66.691,82 μs | 64.126,56 μs | 96,15% | :white_check_mark: | Batch flow with BEGIN/COMMIT/ROLLBACK or equivalent transaction control. |
| Insert batch 10 | Active | 6.404,53 μs | 114.259,88 μs | 107.855,36 μs | 94,39% | :white_check_mark: | New benchmark for smaller batch size to complement InsertBatch100. |
| Insert batch 100 | Active | 24.806,18 μs | 556.061,00 μs | 531.254,82 μs | 95,54% | :white_check_mark: |  |
| Insert batch 100 parallel | Active | 30.451,75 μs | 149.282,02 μs | 118.830,27 μs | 79,6% | :white_check_mark: | Priority benchmark to measure concurrent batch insert throughput. |
| Parse multi-statement batch | Active | N/A | N/A | - | - | - | Parser benchmark for multi-statement scripts and batch splitting. |
| Row count in batch | Active | 2.018,55 μs | 65.727,48 μs | 63.708,93 μs | 96,93% | :white_check_mark: | Rowcount tracking across batch statements. |
| **Core** |  |  |  |  |  |  |  |
| All rows count | Active | 993,48 μs | N/A | - | - | - | Count the rows returned by a select over the seeded users table. |
| All rows snapshot | Active | 917,35 μs | N/A | - | - | - | Capture the ordered Name snapshot returned by a select over the seeded users table. |
| Check constraints invalid insert | Active | 2.326,50 μs | N/A | - | - | - | Attempt an insert that violates a CHECK constraint. |
| Check constraints invalid update | Active | 3.939,04 μs | N/A | - | - | - | Attempt an update that violates a CHECK constraint. |
| Check constraints valid insert | Active | 3.457,02 μs | N/A | - | - | - | Insert a row that satisfies the configured CHECK constraints. |
| Connection open | Active | 85,44 μs | 5.532,80 μs | 5.447,36 μs | 98,46% | :white_check_mark: |  |
| Delete by PK | Active | 3.086,20 μs | 69.339,32 μs | 66.253,12 μs | 95,55% | :white_check_mark: |  |
| Insert custom start id | Active | 3.509,28 μs | 76.430,77 μs | 72.921,50 μs | 95,41% | :white_check_mark: | Insert rows starting from a custom id. |
| Insert default columns | Active | 3.336,20 μs | N/A | - | - | - | Insert a row while omitting the default-backed columns. |
| Insert NOT NULL without default | Active | 976,75 μs | N/A | - | - | - | Attempt an insert that omits a required NOT NULL column. |
| Insert nullable columns | Active | 2.847,30 μs | N/A | - | - | - | Insert a row while omitting nullable columns. |
| Insert single row | Active | 2.881,08 μs | 53.987,78 μs | 51.106,70 μs | 94,66% | :white_check_mark: |  |
| Parameter date and currency matrix | Active | 2.182,15 μs | 50.525,80 μs | 48.343,65 μs | 95,68% | :white_check_mark: | Benchmark for typed parameter projection across date and currency values. |
| Parameter insert null round trip | Active | 4.743,70 μs | N/A | - | - | - | Benchmark for inserting nullable typed parameters and reading them back. |
| Parameter insert round trip | Active | 5.947,16 μs | N/A | - | - | - | Benchmark for inserting rows with typed parameters and reading them back. |
| Parameter insert single | Active | 2.917,35 μs | 65.037,29 μs | 62.119,94 μs | 95,51% | :white_check_mark: | Benchmark for binding parameters in a single-row INSERT. |
| Parameter projection | Active | 3.031,51 μs | 59.931,95 μs | 56.900,44 μs | 94,94% | :white_check_mark: | Benchmark for binding a broad set of parameter types in a scalar projection. |
| Parameter round trip matrix | Active | 5.000,75 μs | 56.302,58 μs | 51.301,83 μs | 91,12% | :white_check_mark: | Benchmark for a typed insert/select round trip over user columns. |
| Parameter select by id | Active | 807,18 μs | 1.741,54 μs | 934,37 μs | 53,65% | :white_check_mark: | Benchmark for a parameterized lookup by id over a seeded users table. |
| Parameter select by name | Active | 1.056,21 μs | 1.490,36 μs | 434,15 μs | 29,13% | :white_check_mark: | Benchmark for a parameterized lookup by name over a seeded users table. |
| Parameter type matrix | Active | 3.491,78 μs | 64.248,94 μs | 60.757,16 μs | 94,57% | :white_check_mark: | Benchmark for typed parameter projection across text, numeric, temporal, GUID, and binary values. |
| Parameter update/delete round trip | Active | 3.173,65 μs | N/A | - | - | - | Parameterized update and delete round trip over the users table. |
| Row count after insert | Active | 1.613,75 μs | 63.466,27 μs | 61.852,52 μs | 97,46% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-insert tracking. |
| Row count after select | Active | 355,10 μs | 1.851,38 μs | 1.496,28 μs | 80,82% | :white_check_mark: | FOUND_ROWS()/rowcount-style post-select tracking. |
| Row count after update | Active | 1.849,60 μs | 77.811,19 μs | 75.961,59 μs | 97,62% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-update tracking. |
| Select by PK | Active | 596,88 μs | 1.515,38 μs | 918,50 μs | 60,61% | :white_check_mark: |  |
| Select join | Active | 1.160,62 μs | 1.734,09 μs | 573,47 μs | 33,07% | :white_check_mark: |  |
| Join count | Active | 1.061,83 μs | N/A | - | - | - | Count the joined rows returned by the users and orders join. |
| Sequence CASE/WHERE matrix | Active | 1.864,90 μs | N/A | - | - | - | Evaluate sequence values inside CASE and WHERE predicates. |
| Sequence current value | Active | 764,38 μs | N/A | - | - | - | Read the current value from a database sequence after consumption. |
| Sequence expression filter | Active | 3.028,46 μs | N/A | - | - | - | Use a sequence expression inside a filtered query. |
| Sequence insert expression | Active | 3.414,80 μs | N/A | - | - | - | Insert rows using a sequence expression inside VALUES. |
| Sequence insert round-trip | Active | 3.530,88 μs | N/A | - | - | - | Insert rows using sequence-generated keys and read them back. |
| Sequence join aggregate | Active | 7.666,55 μs | N/A | - | - | - | Join sequence-driven rows and aggregate the results. |
| Sequence next value | Active | 510,44 μs | 63.288,78 μs | 62.778,34 μs | 99,19% | :white_check_mark: |  |
| Sequence select projection | Active | 427,30 μs | N/A | - | - | - | Project the next sequence value in a SELECT query. |
| Sequence temporal matrix | Active | 1.149,60 μs | N/A | - | - | - | Combine sequence values with temporal expressions. |
| Stored procedure call | Active | 402,63 μs | 7,43 μs | -395,20 μs | -5318,98% | :x: | Benchmark for calling a registered stored procedure in the mock runtime. |
| Typed field and function blend | Active | 11.579,63 μs | 95.615,68 μs | 84.036,06 μs | 87,89% | :white_check_mark: | Typed inserts followed by common scalar functions over numeric, text, and temporal columns. |
| Typed field calculation matrix | Active | 7.139,48 μs | 68.591,65 μs | 61.452,18 μs | 89,59% | :white_check_mark: | Large projection query over typed columns with casts, arithmetic, and predicates. |
| Typed field cast calculation matrix | Active | 9.122,58 μs | 76.235,15 μs | 67.112,58 μs | 88,03% | :white_check_mark: | Typed inserts followed by casts, arithmetic, and boolean-style calculations. |
| Typed field compound predicate matrix | Active | 4.253,93 μs | 77.749,30 μs | 73.495,38 μs | 94,53% | :white_check_mark: | Typed inserts followed by a compound predicate count over text and null checks. |
| Typed field function matrix | Active | 6.041,75 μs | 78.510,06 μs | 72.468,31 μs | 92,3% | :white_check_mark: | Large projection query over typed columns with common SQL functions. |
| Typed field null comparison matrix | Active | 7.579,78 μs | 73.262,36 μs | 65.682,59 μs | 89,65% | :white_check_mark: | Typed inserts followed by null-handling and comparison predicates. |
| Typed field predicate matrix | Active | 3.794,00 μs | 74.900,03 μs | 71.106,03 μs | 94,93% | :white_check_mark: | Typed inserts followed by LIKE, BETWEEN, and null predicates. |
| Typed field storage matrix | Active | 6.704,98 μs | 95.327,94 μs | 88.622,97 μs | 92,97% | :white_check_mark: | Insert and read back a wide typed column matrix with boundary values. |
| Typed field text case matrix | Active | 6.401,50 μs | 83.164,86 μs | 76.763,36 μs | 92,3% | :white_check_mark: | Typed inserts followed by case conversion, trimming, and text predicates. |
| Typed field text length matrix | Active | 6.401,78 μs | 71.709,85 μs | 65.308,08 μs | 91,07% | :white_check_mark: | Typed inserts followed by text length, trim, and comparison projections. |
| Update by PK | Active | 2.652,28 μs | 92.121,71 μs | 89.469,44 μs | 97,12% | :white_check_mark: |  |
| Update/delete round trip | Active | 3.229,13 μs | 72.877,38 μs | 69.648,26 μs | 95,57% | :white_check_mark: | Update one row and delete another row in a single benchmark flow. |
| Upsert | Active | 2.508,68 μs | 73.459,77 μs | 70.951,10 μs | 96,58% | :white_check_mark: |  |
| **Dialect** |  |  |  |  |  |  |  |
| APPROX_COUNT_DISTINCT | Active | 277,83 μs | N/A | - | - | - | Benchmark for APPROX_COUNT_DISTINCT. |
| Compression | Active | 246,00 μs | N/A | - | - | - | Benchmark for COMPRESS and DECOMPRESS. |
| DB2 alias math | Active | 7,56 μs | N/A | - | - | - | Benchmark for ABSVAL, MOD, TRUNC, and TRUNCATE. |
| Execute block SQLSTATE 23000 | Active | N/A | N/A | - | - | - | Firebird EXECUTE BLOCK benchmark that traps SQLSTATE 23000. |
| Firebird alias math | Active | 5,70 μs | N/A | - | - | - | Benchmark for ABSVAL, BIN, COSH, SINH, TANH, and TRUNC. |
| FORMAT | Active | 4,78 μs | N/A | - | - | - | Benchmark for FORMAT. |
| FORMATMESSAGE | Active | 3,92 μs | N/A | - | - | - | Benchmark for FORMATMESSAGE. |
| Greatest/least/mod | Active | 5,12 μs | N/A | - | - | - | Benchmark for GREATEST, LEAST, and MOD. |
| ISJSON | Active | 4,92 μs | N/A | - | - | - | Benchmark for ISJSON. |
| Math COT | Active | 448,20 μs | N/A | - | - | - | Benchmark for COT and related inverse-trigonometric math. |
| Math functions | Active | 2.324,73 μs | N/A | - | - | - | Benchmark for ABS, CEIL/CEILING, DEGREES, FLOOR, LN/LOG10, POWER, RADIANS, ROUND, SIGN, SQRT, and SQUARE. |
| Math LOG2 | Active | 524,73 μs | N/A | - | - | - | Benchmark for LOG2. |
| Math LOG base | Active | 442,42 μs | N/A | - | - | - | Benchmark for an explicit-base LOG function. |
| Math PI | Active | 477,12 μs | N/A | - | - | - | Benchmark for PI. |
| Math RAND | Active | 419,54 μs | N/A | - | - | - | Benchmark for RAND. |
| Math remainder | Active | 6,58 μs | N/A | - | - | - | Benchmark for REMAINDER or MOD-style math operations. |
| Math transcendental functions | Active | 1.235,22 μs | N/A | - | - | - | Benchmark for ACOS, ASIN, ATAN, ATAN2, COS, EXP, SIN, and TAN. |
| Math TRUNC | Active | 7,04 μs | N/A | - | - | - | Benchmark for TRUNC and optional scale variants. |
| MySQL utility math | Active | 1.999,98 μs | N/A | - | - | - | Benchmark for BIN, GREATEST, LEAST, LOG2, MOD, POW, and TRUNCATE. |
| Parse family | Active | 276,23 μs | N/A | - | - | - | Benchmark for PARSE, TRY_CONVERT, and TRY_PARSE. |
| Parse string aggregate within group | Active | N/A | N/A | - | - | - | Parser benchmark for ordered-set aggregate syntax. |
| Percentile aggregate functions | Active | 4,96 μs | N/A | - | - | - | Benchmark for PERCENTILE_CONT and PERCENTILE_DISC. |
| SCOPE_IDENTITY | Active | 254,73 μs | N/A | - | - | - | Benchmark for SCOPE_IDENTITY. |
| SOUNDEX | Active | 214,50 μs | N/A | - | - | - | Benchmark for SOUNDEX and DIFFERENCE. |
| SQL Server aggregate functions | Active | 308,90 μs | N/A | - | - | - | Benchmark for SQL Server aggregate scalar functions. |
| SQL Server context functions | Active | 569,06 μs | N/A | - | - | - | Benchmark for SQL Server context scalar functions. |
| SQL Server metadata functions | Active | 257,00 μs | N/A | - | - | - | Benchmark for SQL Server metadata scalar functions. |
| SQL Server session functions | Active | 207,50 μs | N/A | - | - | - | Benchmark for SQL Server session scalar functions. |
| SQL Server special functions | Active | 667,65 μs | N/A | - | - | - | Benchmark for SQL Server special scalar functions. |
| SQL Server system functions | Active | 291,68 μs | N/A | - | - | - | Benchmark for SQL Server system scalar functions. |
| SQL Server transaction state functions | Active | 290,73 μs | N/A | - | - | - | Benchmark for SQL Server transaction-state scalar functions. |
| String aggregate | Active | 740,02 μs | 1.809,80 μs | 1.069,78 μs | 59,11% | :white_check_mark: |  |
| String aggregate custom separator | Active | 845,44 μs | 2.132,38 μs | 1.286,94 μs | 60,35% | :white_check_mark: | Aggregate concatenation with custom separator benchmark. |
| String aggregate distinct | Active | 825,38 μs | 1.961,68 μs | 1.136,30 μs | 57,92% | :white_check_mark: | DISTINCT aggregate concatenation benchmark. |
| String aggregate group case matrix | Active | 1.698,20 μs | N/A | - | - | - | Grouped string aggregation matrix with CASE and COALESCE. |
| String aggregate large group | Active | 606,40 μs | 1.690,05 μs | 1.083,65 μs | 64,12% | :white_check_mark: | Large-group concatenation benchmark to stress aggregation engine. |
| String aggregate ordered | Active | 650,08 μs | 1.655,42 μs | 1.005,35 μs | 60,73% | :white_check_mark: | Ordered STRING_AGG / GROUP_CONCAT / LISTAGG benchmark. |
| String aggregate summary matrix | Active | 1.441,76 μs | N/A | - | - | - | Summary matrix combining ordered concatenation and row-count checks. |
| String aggregation group case matrix | Active | 1.848,96 μs | N/A | - | - | - | Alias benchmark for the grouped string aggregation matrix. |
| String aggregation summary matrix | Deprecated | 1.541,78 μs | N/A | - | - | - | Alias benchmark for the string aggregation summary matrix. |
| String aggregation variants | Active | 3.202,96 μs | N/A | - | - | - | Composite benchmark for the plain, ordered, distinct, custom-separator, and large-group string aggregation flows. |
| String basic functions | Active | 249,48 μs | N/A | - | - | - | Benchmark for LEN, LTRIM, RTRIM, and UNICODE. |
| STRING_ESCAPE | Active | 4,62 μs | N/A | - | - | - | Benchmark for STRING_ESCAPE. |
| SQL Server string metadata functions | Active | 273,68 μs | N/A | - | - | - | Benchmark for PARSENAME, QUOTENAME, and STR. |
| SQL Server string utility functions | Active | 278,23 μs | N/A | - | - | - | Benchmark for ASCII, CHARINDEX, BINARY_CHECKSUM, CHECKSUM, REPLICATE, REVERSE, SPACE, and STUFF. |
| TRANSLATE | Active | 6,30 μs | N/A | - | - | - | Benchmark for TRANSLATE. |
| **Json** |  |  |  |  |  |  |  |
| JSON each from array | Active | 5,17 μs | N/A | - | - | - | Read rows from json_each over a JSON array. |
| JSON each from object | Active | 6,66 μs | N/A | - | - | - | Read rows from json_each over a JSON object. |
| JSON insert cast | Active | 628,86 μs | 2.047,45 μs | 1.418,59 μs | 69,29% | :white_check_mark: | JSON insert/extract flow including type coercion and cast overhead. |
| JSON insert cast returns null | Active | 495,64 μs | N/A | - | - | - | Alias benchmark for the JSON insert/cast flow when the provider returns null. |
| JSON missing path read | Active | 521,72 μs | N/A | - | - | - | Path-oriented JSON extraction when the target path is absent. |
| JSON missing path returns null | Deprecated | 668,38 μs | N/A | - | - | - | Alias benchmark for a missing JSON path that returns null. |
| JSON_MODIFY replace | Active | 5,86 μs | N/A | - | - | - | Replace a nested JSON value with JSON_MODIFY. |
| JSON path read | Active | 614,58 μs | 1.710,86 μs | 1.096,28 μs | 64,08% | :white_check_mark: | Path-oriented JSON extraction with nested traversal. |
| JSON_QUERY root fragment | Active | 4,40 μs | N/A | - | - | - | Read a raw root fragment with JSON_QUERY. |
| JSON scalar read | Active | 507,10 μs | 1.712,03 μs | 1.204,93 μs | 70,38% | :white_check_mark: | JSON_VALUE / JSON_EXTRACT / operator-based scalar access. |
| JSON tree structure | Active | 6,02 μs | N/A | - | - | - | Read rows from json_tree over JSON. |
| JSON typed field matrix | Active | 6.497,38 μs | 74.606,08 μs | 68.108,71 μs | 91,29% | :white_check_mark: | Large projection query over JSON profile columns and typed fields. |
| OPENJSON array | Active | 1,93 μs | N/A | - | - | - | Read rows from OPENJSON over a JSON array. |
| Parse JSON extract | Active | N/A | N/A | - | - | - | Parser benchmark for JSON path extraction expressions. |
| **Setup** |  |  |  |  |  |  |  |
| Create schema | Active | 1.100,40 μs | 54.428,76 μs | 53.328,36 μs | 97,98% | :white_check_mark: |  |
| Create table | Active | 1.433,73 μs | 57.287,03 μs | 55.853,31 μs | 97,5% | :white_check_mark: | Create the benchmark users table. |
| Create table with FK | Active | 1.527,46 μs | 123.941,52 μs | 122.414,06 μs | 98,77% | :white_check_mark: | Create the benchmark users and orders tables with a foreign-key relationship. |
| Create table with FK insert | Active | 1.609,55 μs | 121.744,84 μs | 120.135,29 μs | 98,68% | :white_check_mark: | Create the foreign-key tables and insert a referenced row. |
| Drop table | Active | 1.121,52 μs | 51.232,64 μs | 50.111,12 μs | 97,81% | :white_check_mark: | Drop the benchmark users table created by the DDL workflow. |
| Insert in table with FK | Deprecated | 1.527,98 μs | N/A | - | - | - | Alias benchmark for the foreign-key table insert flow. |
| **Temporal** |  |  |  |  |  |  |  |
| Date scalar | Active | 206,40 μs | 1.326,00 μs | 1.119,60 μs | 84,43% | :white_check_mark: |  |
| Scalar temporal matrix | Active | 1.383,78 μs | N/A | - | - | - | Composite benchmark for date scalar, current timestamp, DATEADD, and current-time predicate/order flows. |
| Temporal arithmetic matrix | Active | 7.593,18 μs | 75.763,75 μs | 68.170,58 μs | 89,98% | :white_check_mark: | Large projection query over temporal arithmetic and fallback logic. |
| Temporal comparison matrix | Active | 4.890,09 μs | 84.363,17 μs | 79.473,08 μs | 94,2% | :white_check_mark: | Large projection query over temporal comparisons and fallback logic. |
| Temporal current timestamp | Active | 183,40 μs | 1.430,30 μs | 1.246,90 μs | 87,18% | :white_check_mark: | CURRENT_TIMESTAMP / NOW / GETDATE / SYSTIMESTAMP benchmark. |
| Temporal DATEADD | Active | 418,00 μs | 1.839,62 μs | 1.421,62 μs | 77,28% | :white_check_mark: | DATEADD / DATE_ADD / TIMESTAMPADD cross-dialect benchmark. |
| Temporal DATEDIFF_BIG | Active | 6,55 μs | N/A | - | - | - | DATEDIFF_BIG benchmark for large-span differences. |
| Temporal DATETRUNC | Active | 7,84 μs | N/A | - | - | - | DATETRUNC benchmark for SQL Server-compatible providers. |
| Temporal EOMONTH | Active | 7,33 μs | N/A | - | - | - | EOMONTH benchmark for month-end calculation. |
| Temporal field matrix | Active | 5.458,68 μs | 75.815,75 μs | 70.357,08 μs | 92,8% | :white_check_mark: | Large projection query over temporal columns and typed fields. |
| Temporal FROMPARTS | Active | 7,83 μs | N/A | - | - | - | DATEFROMPARTS, DATETIMEFROMPARTS, and related constructor benchmark. |
| Temporal NOW in ORDER BY | Active | 608,61 μs | 1.529,78 μs | 921,17 μs | 60,22% | :white_check_mark: | Sort/order benchmark involving current time expressions. |
| Temporal NOW in WHERE | Active | 271,35 μs | 1.424,48 μs | 1.153,13 μs | 80,95% | :white_check_mark: | Predicate evaluation with current time function. |
| Temporal time zone offset | Active | 8,16 μs | N/A | - | - | - | DATEPART, DATENAME, TODATETIMEOFFSET, and SWITCHOFFSET benchmark. |
| **Transactions** |  |  |  |  |  |  |  |
| Nested savepoint flow | Active | 2.578,00 μs | 94.408,45 μs | 91.830,45 μs | 97,27% | :white_check_mark: | Benchmark for nested savepoint orchestration in realistic transactional flows. |
| Parameter transaction commit | Active | 4.875,45 μs | 77.944,80 μs | 73.069,35 μs | 93,74% | :white_check_mark: | Commit typed parameter inserts inside a transaction. |
| Parameter transaction rollback | Active | 2.575,43 μs | 83.089,48 μs | 80.514,05 μs | 96,9% | :white_check_mark: | Roll back typed parameter inserts inside a transaction. |
| Release savepoint | Active | 114,04 μs | 4.665,78 μs | 4.551,74 μs | 97,56% | :white_check_mark: | Benchmark for RELEASE SAVEPOINT handling. |
| Rollback to savepoint | Active | 2.343,38 μs | 68.402,90 μs | 66.059,52 μs | 96,57% | :white_check_mark: | Benchmark for rollback-to-savepoint and snapshot restoration. |
| Savepoint create | Active | 86,70 μs | 5.130,50 μs | 5.043,80 μs | 98,31% | :white_check_mark: | Benchmark for SAVEPOINT creation cost and transaction state tracking. |
| Transactional update/delete commit | Active | 3.458,15 μs | 76.858,88 μs | 73.400,73 μs | 95,5% | :white_check_mark: | Commit an update/delete workflow inside one transaction. |
| Transaction commit | Active | 2.494,17 μs | 70.893,70 μs | 68.399,53 μs | 96,48% | :white_check_mark: |  |
| Transaction rollback | Active | 2.420,53 μs | 66.812,30 μs | 64.391,77 μs | 96,38% | :white_check_mark: |  |

Source files:
- ./../../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.MariaDb_DbSqlLikeMem_Benchmarks-report.html
- ./../../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.MariaDb_Testcontainers_Benchmarks-report.html

## SQL Server

| Feature | Status | DbSqlLikeMem | Testcontainers | Diff | Percent | Result | Description |
|---|:---:|---:|---:|---:|---:|:---:|:---:|
| **AdvancedQuery** |  |  |  |  |  |  |  |
| Apply temporal composite | Active | 5.838,33 μs | N/A | - | - | - | Composite benchmark that combines CROSS APPLY, OUTER APPLY, and temporal joins. |
| Apply window temporal composite | Active | 4.719,10 μs | N/A | - | - | - | Composite benchmark that combines CROSS APPLY, OUTER APPLY, and window-temporal joins. |
| Batch returning insert | Deprecated | N/A | N/A | - | - | - | Alias benchmark for the batch insert returning flow. |
| BETWEEN predicate | Active | 461,10 μs | N/A | - | - | - | BETWEEN predicate benchmark over the seeded users table. |
| Cross apply projection | Active | 1.314,63 μs | 2.813,50 μs | 1.498,88 μs | 53,27% | :white_check_mark: | Complex query benchmark using CROSS APPLY or LATERAL semantics. |
| CTE materialized hint | Active | 6,53 μs | N/A | - | - | - | CTE query that uses a MATERIALIZED hint when the provider supports it. |
| CTE simple | Active | 445,54 μs | 1.603,62 μs | 1.158,08 μs | 72,22% | :white_check_mark: | Backlog benchmark for common table expressions. |
| Distinct LIKE order by ordinal matrix | Active | 516,63 μs | N/A | - | - | - | DISTINCT projection with a text filter ordered by ordinal position. |
| Distinct ON projection | Active | 4,26 μs | N/A | - | - | - | DISTINCT ON projection over users and orders. |
| Distinct order by ordinal matrix | Active | 483,46 μs | N/A | - | - | - | DISTINCT projection ordered by ordinal position. |
| Distinct projection | Active | 515,55 μs | 2.921,21 μs | 2.405,66 μs | 82,35% | :white_check_mark: | Complex query benchmark for DISTINCT projection paths. |
| Equal predicate | Active | 541,54 μs | N/A | - | - | - | Equality predicate benchmark over the seeded users table. |
| FOR JSON PATH projection | Active | 1.059,51 μs | N/A | - | - | - | Projection benchmark for FOR JSON PATH over the users table. |
| Greater-than-or-equal predicate | Active | 457,26 μs | N/A | - | - | - | Greater-than-or-equal predicate benchmark over the seeded users table. |
| Greater-than predicate | Active | 401,42 μs | N/A | - | - | - | Greater-than predicate benchmark over the seeded users table. |
| Group by HAVING | Active | 555,28 μs | 1.817,13 μs | 1.261,85 μs | 69,44% | :white_check_mark: | Complex query benchmark for GROUP BY ... HAVING. |
| Group by name having matrix | Active | 768,84 μs | N/A | - | - | - | Group users by Name with HAVING filtering. |
| Group by name initial matrix | Active | 2.176,20 μs | N/A | - | - | - | Group users by their initial letter and aggregate the counts. |
| Group by ordinal matrix | Active | 7,18 μs | N/A | - | - | - | Group users by ordinal position. |
| IN-list predicate | Active | 553,84 μs | N/A | - | - | - | IN-list predicate benchmark over the seeded users table. |
| Join cast null matrix | Active | 1.398,73 μs | N/A | - | - | - | Joined users-and-orders projection with casts and null handling. |
| Join cast text comparison matrix | Active | 1.616,60 μs | N/A | - | - | - | Joined users-and-orders projection with text casts and comparisons. |
| Join distinct case matrix | Active | 1.093,18 μs | N/A | - | - | - | Joined users-and-orders projection with DISTINCT counts and CASE expressions. |
| Join distinct HAVING matrix | Active | 1.641,98 μs | N/A | - | - | - | Joined users-and-orders projection with DISTINCT counts and HAVING filtering. |
| Join HAVING cast matrix | Active | 2.527,60 μs | N/A | - | - | - | Joined users-and-orders projection with HAVING filters and casts. |
| Join length numeric matrix | Active | 1.834,26 μs | N/A | - | - | - | Joined users-and-orders projection with text-length and numeric comparisons. |
| Join null aggregate matrix | Active | 1.931,84 μs | N/A | - | - | - | Joined users-and-orders projection with null-handling aggregates. |
| Join temporal matrix | Active | 1.626,14 μs | N/A | - | - | - | Joined temporal comparison matrix. |
| Join text case length matrix | Active | 1.494,70 μs | N/A | - | - | - | Joined users-and-orders projection with text-case, length, and aggregate comparisons. |
| Join typed expression matrix | Active | 1.665,53 μs | N/A | - | - | - | Joined users-and-orders projection with typed expressions and aggregates. |
| Join window aggregate temporal matrix | Active | 3.204,95 μs | N/A | - | - | - | Joined window, aggregate, and temporal matrix. |
| Join window matrix | Active | 1.455,50 μs | N/A | - | - | - | Joined window-function matrix. |
| Join window temporal matrix | Active | 1.369,68 μs | N/A | - | - | - | Joined window-function matrix with temporal comparisons. |
| Less-than-or-equal predicate | Active | 485,00 μs | N/A | - | - | - | Less-than-or-equal predicate benchmark over the seeded users table. |
| Less-than predicate | Active | 508,88 μs | N/A | - | - | - | Less-than predicate benchmark over the seeded users table. |
| LIKE predicate | Active | 561,38 μs | N/A | - | - | - | LIKE predicate benchmark over the seeded users table. |
| Merge basic | Deprecated | N/A | 142.831,26 μs | - | - | - | Provider-specific alias for the upsert path. |
| Merge insert then update | Active | N/A | N/A | - | - | - | Insert a row with merge and then update the same row with a second merge. |
| Multi-join aggregate | Active | 1.007,83 μs | 2.027,85 μs | 1.020,02 μs | 50,3% | :white_check_mark: | Complex query benchmark for repeated joins with aggregate cardinality. |
| Name pagination matrix | Active | 1.219,83 μs | N/A | - | - | - | Paginate a seeded users table ordered by Name. |
| Not equal predicate | Active | 476,35 μs | N/A | - | - | - | Not-equal predicate benchmark over the seeded users table. |
| NOT IN subquery NULL | Active | 55.723,95 μs | N/A | - | - | - | NOT IN subquery benchmark with a NULL branch. |
| NOT LIKE predicate | Active | 526,25 μs | N/A | - | - | - | NOT LIKE predicate benchmark over the seeded users table. |
| Order by Name descending matrix | Active | 601,16 μs | N/A | - | - | - | Order the seeded users table by Name in descending order. |
| Order by Name matrix | Active | 421,58 μs | N/A | - | - | - | Order the seeded users table by Name. |
| Order by ordinal matrix | Active | 685,65 μs | N/A | - | - | - | Order the seeded users table by ordinal position. |
| Outer apply projection | Active | 793,25 μs | 2.412,02 μs | 1.618,77 μs | 67,11% | :white_check_mark: | Complex query benchmark using OUTER APPLY or LEFT LATERAL semantics. |
| Paged name projection | Active | 445,50 μs | 2.181,12 μs | 1.735,62 μs | 79,57% | :white_check_mark: | Complex query benchmark for ordered pagination across dialects. |
| Parse auto-dialect TOP/LIMIT/FETCH | Active | N/A | N/A | - | - | - | Parser benchmark for automatic pagination dialect adaptation. |
| Parse complex join | Active | N/A | N/A | - | - | - | Parser-focused benchmark for larger join trees and predicates. |
| Parse insert returning | Active | N/A | N/A | - | - | - | Parser benchmark for INSERT ... RETURNING flows. |
| Parse on conflict do update | Active | N/A | N/A | - | - | - | Parser benchmark for PostgreSQL/SQLite style UPSERT syntax handling. |
| Parse simple select | Active | N/A | N/A | - | - | - | Parser-focused benchmark to isolate simple SELECT parsing cost. |
| Partition pruning select | Active | 1.169,68 μs | 1.862,80 μs | 693,13 μs | 37,21% | :white_check_mark: | Backlog benchmark for partition-pruned read paths. |
| Pivot count | Active | 587,60 μs | 2.007,78 μs | 1.420,18 μs | 70,73% | :white_check_mark: | Backlog benchmark for PIVOT/UNPIVOT style transformation. |
| Relational composite | Active | 11.973,26 μs | N/A | - | - | - | Composite benchmark that chains the core relational query flows. |
| Returning insert | Active | N/A | 72.135,52 μs | - | - | - | MariaDB-specific INSERT RETURNING benchmark; other providers fall back to a plain insert path. |
| Returning update | Deprecated | N/A | 121.374,10 μs | - | - | - | Provider-specific alias for a plain update/readback path when RETURNING or OUTPUT is unavailable. |
| Apply projection | Active | 1.726,48 μs | N/A | - | - | - | Combined CROSS APPLY and OUTER APPLY projection benchmark. |
| Select BETWEEN LIKE ORDER BY | Active | 710,52 μs | 2.539,65 μs | 1.829,13 μs | 72,02% | :white_check_mark: | Combined predicate and ordering benchmark using BETWEEN, LIKE, and ORDER BY. |
| Select correlated count | Active | 1.434,48 μs | 2.435,16 μs | 1.000,68 μs | 41,09% | :white_check_mark: | Complex query benchmark using a correlated COUNT subquery in a predicate. |
| Select EXISTS predicate | Active | 738,95 μs | 1.869,50 μs | 1.130,55 μs | 60,47% | :white_check_mark: | Complex query benchmark using EXISTS with a correlated subquery. |
| Select IN subquery | Active | 1.111,44 μs | 2.150,82 μs | 1.039,38 μs | 48,32% | :white_check_mark: | Complex query benchmark using an IN sub-select predicate. |
| Select LEFT JOIN anti-join | Active | 808,44 μs | 1.770,90 μs | 962,46 μs | 54,35% | :white_check_mark: | Complex query benchmark using LEFT JOIN ... IS NULL anti-join semantics. |
| Select NOT EXISTS predicate | Active | 703,95 μs | 2.650,05 μs | 1.946,10 μs | 73,44% | :white_check_mark: | Complex query benchmark using NOT EXISTS with a correlated subquery. |
| Select NOT IN subquery | Active | 836,25 μs | 1.991,90 μs | 1.155,65 μs | 58,02% | :white_check_mark: | Complex query benchmark using a NOT IN sub-select predicate. |
| Range and pivot | Active | 4.391,27 μs | N/A | - | - | - | Combined range filtering and pivot-style aggregation benchmark. |
| Select scalar CASE matrix | Active | 1.594,98 μs | 2.281,60 μs | 686,62 μs | 30,09% | :white_check_mark: | Complex query benchmark combining scalar subqueries and CASE expressions. |
| Select scalar subquery | Active | 779,90 μs | 2.041,18 μs | 1.261,28 μs | 61,79% | :white_check_mark: | Complex query benchmark using a scalar sub-select. |
| Scalar subquery CASE matrix | Active | 1.365,28 μs | N/A | - | - | - | Scalar subquery CASE matrix benchmark. |
| Window functions | Active | 1.144,09 μs | N/A | - | - | - | Combined row-number, lag, and lead benchmark. |
| STRING_SPLIT projection | Active | 574,03 μs | N/A | - | - | - | Projection benchmark for STRING_SPLIT over a user email column. |
| UNION ALL projection | Active | 742,08 μs | 2.273,66 μs | 1.531,58 μs | 67,36% | :white_check_mark: | Complex query benchmark for UNION ALL over compatible projections. |
| UNION projection | Active | 711,95 μs | 1.984,43 μs | 1.272,47 μs | 64,12% | :white_check_mark: | Complex query benchmark for UNION over compatible projections. |
| Upsert insert then update | Active | N/A | N/A | - | - | - | Insert a row with upsert and then update the same row with a second upsert. |
| Window FIRST_VALUE and LAST_VALUE | Active | 737,85 μs | 179,40 μs | -558,45 μs | -311,29% | :x: | Backlog benchmark for first/last value window functions. |
| Window LAG | Active | 497,83 μs | 3.062,25 μs | 2.564,43 μs | 83,74% | :white_check_mark: | Backlog benchmark for LAG/analytic window processing. |
| Window LEAD | Active | 924,25 μs | 1.614,68 μs | 690,43 μs | 42,76% | :white_check_mark: | Backlog benchmark for LEAD/analytic window processing. |
| Window NTH_VALUE | Active | 0,72 μs | 69,98 μs | 69,26 μs | 98,97% | :white_check_mark: | Backlog benchmark for NTH_VALUE window function. |
| Window NTILE | Active | 697,60 μs | 253,26 μs | -444,34 μs | -175,45% | :x: | Backlog benchmark for NTILE distribution windows. |
| Window PERCENT_RANK and CUME_DIST | Active | 1.626,86 μs | 179,95 μs | -1.446,91 μs | -804,06% | :x: | Backlog benchmark for percentile distribution windows. |
| Window RANK and DENSE_RANK | Active | 1.990,74 μs | 221,38 μs | -1.769,37 μs | -799,26% | :x: | Backlog benchmark for ranking window functions. |
| Window ROW_NUMBER | Active | 593,28 μs | 2.313,16 μs | 1.719,88 μs | 74,35% | :white_check_mark: | Backlog benchmark for ROW_NUMBER window function. |
| **Batch** |  |  |  |  |  |  |  |
| Batch insert 10 | Active | 3.488,14 μs | 59.107,08 μs | 55.618,94 μs | 94,1% | :white_check_mark: | Multi-statement / runner-oriented batch insert scenario. |
| Batch insert 100 | Active | 15.778,36 μs | 97.618,28 μs | 81.839,91 μs | 83,84% | :white_check_mark: | Multi-statement / runner-oriented batch insert 100 scenario. |
| Batch mixed read/write | Active | 3.910,02 μs | 70.589,32 μs | 66.679,30 μs | 94,46% | :white_check_mark: | Mixed DML and query batch flow closer to real application scripts. |
| Batch non-query | Active | 6.531,05 μs | 64.006,83 μs | 57.475,77 μs | 89,8% | :white_check_mark: | Benchmark for pure non-query batch execution. |
| Batch reader multi-result | Active | 5.356,88 μs | 69.911,45 μs | 64.554,58 μs | 92,34% | :white_check_mark: | ExecuteReader and multi-result batch flow. |
| Batch row count in batch | Deprecated | 2.992,75 μs | N/A | - | - | - | Alias benchmark for the batched row-count flow. |
| Batch scalar | Active | 4.203,96 μs | 62.921,16 μs | 58.717,20 μs | 93,32% | :white_check_mark: | Multi-statement scalar pipeline benchmark. |
| Batch transaction control | Active | 2.517,06 μs | 55.891,13 μs | 53.374,07 μs | 95,5% | :white_check_mark: | Batch flow with BEGIN/COMMIT/ROLLBACK or equivalent transaction control. |
| Insert batch 10 | Active | 21.481,58 μs | 177.756,18 μs | 156.274,60 μs | 87,92% | :white_check_mark: | New benchmark for smaller batch size to complement InsertBatch100. |
| Insert batch 100 | Active | 39.696,96 μs | 1.337.420,56 μs | 1.297.723,60 μs | 97,03% | :white_check_mark: |  |
| Insert batch 100 parallel | Active | 45.670,28 μs | 715.312,35 μs | 669.642,07 μs | 93,62% | :white_check_mark: | Priority benchmark to measure concurrent batch insert throughput. |
| Parse multi-statement batch | Active | N/A | N/A | - | - | - | Parser benchmark for multi-statement scripts and batch splitting. |
| Row count in batch | Active | 4.800,85 μs | 55.516,85 μs | 50.716,00 μs | 91,35% | :white_check_mark: | Rowcount tracking across batch statements. |
| **Core** |  |  |  |  |  |  |  |
| All rows count | Active | 1.833,38 μs | N/A | - | - | - | Count the rows returned by a select over the seeded users table. |
| All rows snapshot | Active | 1.076,44 μs | N/A | - | - | - | Capture the ordered Name snapshot returned by a select over the seeded users table. |
| Check constraints invalid insert | Active | 2.977,10 μs | N/A | - | - | - | Attempt an insert that violates a CHECK constraint. |
| Check constraints invalid update | Active | 3.987,53 μs | N/A | - | - | - | Attempt an update that violates a CHECK constraint. |
| Check constraints valid insert | Active | 3.673,53 μs | N/A | - | - | - | Insert a row that satisfies the configured CHECK constraints. |
| Connection open | Active | 69,00 μs | 17.515,76 μs | 17.446,76 μs | 99,61% | :white_check_mark: |  |
| Delete by PK | Active | 4.661,10 μs | 70.979,04 μs | 66.317,94 μs | 93,43% | :white_check_mark: |  |
| Insert custom start id | Active | 3.845,90 μs | 79.338,04 μs | 75.492,14 μs | 95,15% | :white_check_mark: | Insert rows starting from a custom id. |
| Insert default columns | Active | 4.359,76 μs | N/A | - | - | - | Insert a row while omitting the default-backed columns. |
| Insert NOT NULL without default | Active | 957,00 μs | N/A | - | - | - | Attempt an insert that omits a required NOT NULL column. |
| Insert nullable columns | Active | 2.314,73 μs | N/A | - | - | - | Insert a row while omitting nullable columns. |
| Insert single row | Active | 4.446,40 μs | 45.592,83 μs | 41.146,42 μs | 90,25% | :white_check_mark: |  |
| Parameter date and currency matrix | Active | 4.278,55 μs | 32.113,22 μs | 27.834,67 μs | 86,68% | :white_check_mark: | Benchmark for typed parameter projection across date and currency values. |
| Parameter insert null round trip | Active | 6.562,36 μs | N/A | - | - | - | Benchmark for inserting nullable typed parameters and reading them back. |
| Parameter insert round trip | Active | 8.739,08 μs | N/A | - | - | - | Benchmark for inserting rows with typed parameters and reading them back. |
| Parameter insert single | Active | 4.892,58 μs | 60.336,22 μs | 55.443,65 μs | 91,89% | :white_check_mark: | Benchmark for binding parameters in a single-row INSERT. |
| Parameter projection | Active | 2.980,28 μs | 32.203,36 μs | 29.223,09 μs | 90,75% | :white_check_mark: | Benchmark for binding a broad set of parameter types in a scalar projection. |
| Parameter round trip matrix | Active | 6.927,93 μs | 60.450,02 μs | 53.522,09 μs | 88,54% | :white_check_mark: | Benchmark for a typed insert/select round trip over user columns. |
| Parameter select by id | Active | 953,20 μs | 2.003,50 μs | 1.050,30 μs | 52,42% | :white_check_mark: | Benchmark for a parameterized lookup by id over a seeded users table. |
| Parameter select by name | Active | 1.173,25 μs | 2.261,50 μs | 1.088,25 μs | 48,12% | :white_check_mark: | Benchmark for a parameterized lookup by name over a seeded users table. |
| Parameter type matrix | Active | 5.404,65 μs | 33.583,00 μs | 28.178,35 μs | 83,91% | :white_check_mark: | Benchmark for typed parameter projection across text, numeric, temporal, GUID, and binary values. |
| Parameter update/delete round trip | Active | 5.522,27 μs | N/A | - | - | - | Parameterized update and delete round trip over the users table. |
| Row count after insert | Active | 3.661,28 μs | 45.701,37 μs | 42.040,10 μs | 91,99% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-insert tracking. |
| Row count after select | Active | 700,42 μs | 2.405,48 μs | 1.705,06 μs | 70,88% | :white_check_mark: | FOUND_ROWS()/rowcount-style post-select tracking. |
| Row count after update | Active | 3.662,48 μs | 104.602,00 μs | 100.939,53 μs | 96,5% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-update tracking. |
| Select by PK | Active | 443,82 μs | 2.246,43 μs | 1.802,61 μs | 80,24% | :white_check_mark: |  |
| Select join | Active | 1.031,00 μs | 2.049,54 μs | 1.018,54 μs | 49,7% | :white_check_mark: |  |
| Join count | Active | 927,28 μs | N/A | - | - | - | Count the joined rows returned by the users and orders join. |
| Sequence CASE/WHERE matrix | Active | 712,23 μs | N/A | - | - | - | Evaluate sequence values inside CASE and WHERE predicates. |
| Sequence current value | Active | 795,63 μs | N/A | - | - | - | Read the current value from a database sequence after consumption. |
| Sequence expression filter | Active | 4.219,77 μs | N/A | - | - | - | Use a sequence expression inside a filtered query. |
| Sequence insert expression | Active | 4.110,18 μs | N/A | - | - | - | Insert rows using a sequence expression inside VALUES. |
| Sequence insert round-trip | Active | 5.731,68 μs | N/A | - | - | - | Insert rows using sequence-generated keys and read them back. |
| Sequence join aggregate | Active | 10.808,35 μs | N/A | - | - | - | Join sequence-driven rows and aggregate the results. |
| Sequence next value | Active | 556,42 μs | 41.358,85 μs | 40.802,42 μs | 98,65% | :white_check_mark: |  |
| Sequence select projection | Active | 495,53 μs | N/A | - | - | - | Project the next sequence value in a SELECT query. |
| Sequence temporal matrix | Active | 1.280,30 μs | N/A | - | - | - | Combine sequence values with temporal expressions. |
| Stored procedure call | Active | 572,40 μs | 5,00 μs | -567,40 μs | -11348% | :x: | Benchmark for calling a registered stored procedure in the mock runtime. |
| Typed field and function blend | Active | 11.290,39 μs | 129.376,78 μs | 118.086,39 μs | 91,27% | :white_check_mark: | Typed inserts followed by common scalar functions over numeric, text, and temporal columns. |
| Typed field calculation matrix | Active | 5.941,90 μs | 76.952,84 μs | 71.010,94 μs | 92,28% | :white_check_mark: | Large projection query over typed columns with casts, arithmetic, and predicates. |
| Typed field cast calculation matrix | Active | 10.369,90 μs | 111.473,30 μs | 101.103,40 μs | 90,7% | :white_check_mark: | Typed inserts followed by casts, arithmetic, and boolean-style calculations. |
| Typed field compound predicate matrix | Active | 5.157,33 μs | 106.567,14 μs | 101.409,82 μs | 95,16% | :white_check_mark: | Typed inserts followed by a compound predicate count over text and null checks. |
| Typed field function matrix | Active | 4.399,63 μs | 87.624,44 μs | 83.224,82 μs | 94,98% | :white_check_mark: | Large projection query over typed columns with common SQL functions. |
| Typed field null comparison matrix | Active | 7.142,30 μs | 63.154,85 μs | 56.012,55 μs | 88,69% | :white_check_mark: | Typed inserts followed by null-handling and comparison predicates. |
| Typed field predicate matrix | Active | 6.373,05 μs | 73.843,98 μs | 67.470,93 μs | 91,37% | :white_check_mark: | Typed inserts followed by LIKE, BETWEEN, and null predicates. |
| Typed field storage matrix | Active | 6.266,06 μs | 96.972,58 μs | 90.706,52 μs | 93,54% | :white_check_mark: | Insert and read back a wide typed column matrix with boundary values. |
| Typed field text case matrix | Active | 9.715,70 μs | 77.344,24 μs | 67.628,54 μs | 87,44% | :white_check_mark: | Typed inserts followed by case conversion, trimming, and text predicates. |
| Typed field text length matrix | Active | 9.348,05 μs | 69.029,60 μs | 59.681,55 μs | 86,46% | :white_check_mark: | Typed inserts followed by text length, trim, and comparison projections. |
| Update by PK | Active | 3.481,55 μs | 91.095,15 μs | 87.613,60 μs | 96,18% | :white_check_mark: |  |
| Update/delete round trip | Active | 4.002,94 μs | 80.840,38 μs | 76.837,44 μs | 95,05% | :white_check_mark: | Update one row and delete another row in a single benchmark flow. |
| Upsert | Active | 4.149,10 μs | 89.066,66 μs | 84.917,56 μs | 95,34% | :white_check_mark: |  |
| **Dialect** |  |  |  |  |  |  |  |
| APPROX_COUNT_DISTINCT | Active | 504,94 μs | N/A | - | - | - | Benchmark for APPROX_COUNT_DISTINCT. |
| Compression | Active | 828,04 μs | N/A | - | - | - | Benchmark for COMPRESS and DECOMPRESS. |
| DB2 alias math | Active | 5,96 μs | N/A | - | - | - | Benchmark for ABSVAL, MOD, TRUNC, and TRUNCATE. |
| Execute block SQLSTATE 23000 | Active | N/A | N/A | - | - | - | Firebird EXECUTE BLOCK benchmark that traps SQLSTATE 23000. |
| Firebird alias math | Active | 7,46 μs | N/A | - | - | - | Benchmark for ABSVAL, BIN, COSH, SINH, TANH, and TRUNC. |
| FORMAT | Active | 444,98 μs | N/A | - | - | - | Benchmark for FORMAT. |
| FORMATMESSAGE | Active | 520,39 μs | N/A | - | - | - | Benchmark for FORMATMESSAGE. |
| Greatest/least/mod | Active | 7,48 μs | N/A | - | - | - | Benchmark for GREATEST, LEAST, and MOD. |
| ISJSON | Active | 369,70 μs | N/A | - | - | - | Benchmark for ISJSON. |
| Math COT | Active | 501,05 μs | N/A | - | - | - | Benchmark for COT and related inverse-trigonometric math. |
| Math functions | Active | 2.450,15 μs | N/A | - | - | - | Benchmark for ABS, CEIL/CEILING, DEGREES, FLOOR, LN/LOG10, POWER, RADIANS, ROUND, SIGN, SQRT, and SQUARE. |
| Math LOG2 | Active | 7,28 μs | N/A | - | - | - | Benchmark for LOG2. |
| Math LOG base | Active | 515,15 μs | N/A | - | - | - | Benchmark for an explicit-base LOG function. |
| Math PI | Active | 598,24 μs | N/A | - | - | - | Benchmark for PI. |
| Math RAND | Active | 620,54 μs | N/A | - | - | - | Benchmark for RAND. |
| Math remainder | Active | 8,63 μs | N/A | - | - | - | Benchmark for REMAINDER or MOD-style math operations. |
| Math transcendental functions | Active | 2.411,56 μs | N/A | - | - | - | Benchmark for ACOS, ASIN, ATAN, ATAN2, COS, EXP, SIN, and TAN. |
| Math TRUNC | Active | 5,52 μs | N/A | - | - | - | Benchmark for TRUNC and optional scale variants. |
| MySQL utility math | Active | 6,83 μs | N/A | - | - | - | Benchmark for BIN, GREATEST, LEAST, LOG2, MOD, POW, and TRUNCATE. |
| Parse family | Active | 1.139,53 μs | N/A | - | - | - | Benchmark for PARSE, TRY_CONVERT, and TRY_PARSE. |
| Parse string aggregate within group | Active | N/A | N/A | - | - | - | Parser benchmark for ordered-set aggregate syntax. |
| Percentile aggregate functions | Active | 956,94 μs | N/A | - | - | - | Benchmark for PERCENTILE_CONT and PERCENTILE_DISC. |
| SCOPE_IDENTITY | Active | 730,86 μs | N/A | - | - | - | Benchmark for SCOPE_IDENTITY. |
| SOUNDEX | Active | 841,76 μs | N/A | - | - | - | Benchmark for SOUNDEX and DIFFERENCE. |
| SQL Server aggregate functions | Active | 2.598,74 μs | N/A | - | - | - | Benchmark for SQL Server aggregate scalar functions. |
| SQL Server context functions | Active | 901,95 μs | N/A | - | - | - | Benchmark for SQL Server context scalar functions. |
| SQL Server metadata functions | Active | 541,46 μs | N/A | - | - | - | Benchmark for SQL Server metadata scalar functions. |
| SQL Server session functions | Active | 2.133,75 μs | N/A | - | - | - | Benchmark for SQL Server session scalar functions. |
| SQL Server special functions | Active | 1.192,70 μs | N/A | - | - | - | Benchmark for SQL Server special scalar functions. |
| SQL Server system functions | Active | 295,62 μs | N/A | - | - | - | Benchmark for SQL Server system scalar functions. |
| SQL Server transaction state functions | Active | 866,62 μs | N/A | - | - | - | Benchmark for SQL Server transaction-state scalar functions. |
| String aggregate | Active | 770,68 μs | 1.871,98 μs | 1.101,30 μs | 58,83% | :white_check_mark: |  |
| String aggregate custom separator | Active | 820,24 μs | 2.446,18 μs | 1.625,94 μs | 66,47% | :white_check_mark: | Aggregate concatenation with custom separator benchmark. |
| String aggregate distinct | Active | 994,00 μs | 2.971,32 μs | 1.977,32 μs | 66,55% | :white_check_mark: | DISTINCT aggregate concatenation benchmark. |
| String aggregate group case matrix | Active | 942,40 μs | N/A | - | - | - | Grouped string aggregation matrix with CASE and COALESCE. |
| String aggregate large group | Active | 832,48 μs | 2.039,05 μs | 1.206,57 μs | 59,17% | :white_check_mark: | Large-group concatenation benchmark to stress aggregation engine. |
| String aggregate ordered | Active | 723,08 μs | 1.780,65 μs | 1.057,57 μs | 59,39% | :white_check_mark: | Ordered STRING_AGG / GROUP_CONCAT / LISTAGG benchmark. |
| String aggregate summary matrix | Active | 2.237,04 μs | N/A | - | - | - | Summary matrix combining ordered concatenation and row-count checks. |
| String aggregation group case matrix | Active | 1.058,64 μs | N/A | - | - | - | Alias benchmark for the grouped string aggregation matrix. |
| String aggregation summary matrix | Deprecated | 1.611,13 μs | N/A | - | - | - | Alias benchmark for the string aggregation summary matrix. |
| String aggregation variants | Active | 3.826,30 μs | N/A | - | - | - | Composite benchmark for the plain, ordered, distinct, custom-separator, and large-group string aggregation flows. |
| String basic functions | Active | 794,88 μs | N/A | - | - | - | Benchmark for LEN, LTRIM, RTRIM, and UNICODE. |
| STRING_ESCAPE | Active | 489,16 μs | N/A | - | - | - | Benchmark for STRING_ESCAPE. |
| SQL Server string metadata functions | Active | 873,66 μs | N/A | - | - | - | Benchmark for PARSENAME, QUOTENAME, and STR. |
| SQL Server string utility functions | Active | 2.044,26 μs | N/A | - | - | - | Benchmark for ASCII, CHARINDEX, BINARY_CHECKSUM, CHECKSUM, REPLICATE, REVERSE, SPACE, and STUFF. |
| TRANSLATE | Active | 457,48 μs | N/A | - | - | - | Benchmark for TRANSLATE. |
| **Json** |  |  |  |  |  |  |  |
| JSON each from array | Active | 5,82 μs | N/A | - | - | - | Read rows from json_each over a JSON array. |
| JSON each from object | Active | 6,40 μs | N/A | - | - | - | Read rows from json_each over a JSON object. |
| JSON insert cast | Active | 389,13 μs | 1.854,36 μs | 1.465,24 μs | 79,02% | :white_check_mark: | JSON insert/extract flow including type coercion and cast overhead. |
| JSON insert cast returns null | Active | 190,25 μs | N/A | - | - | - | Alias benchmark for the JSON insert/cast flow when the provider returns null. |
| JSON missing path read | Active | 243,08 μs | N/A | - | - | - | Path-oriented JSON extraction when the target path is absent. |
| JSON missing path returns null | Deprecated | 223,18 μs | N/A | - | - | - | Alias benchmark for a missing JSON path that returns null. |
| JSON_MODIFY replace | Active | 653,85 μs | N/A | - | - | - | Replace a nested JSON value with JSON_MODIFY. |
| JSON path read | Active | 313,56 μs | 2.034,13 μs | 1.720,57 μs | 84,59% | :white_check_mark: | Path-oriented JSON extraction with nested traversal. |
| JSON_QUERY root fragment | Active | 218,50 μs | N/A | - | - | - | Read a raw root fragment with JSON_QUERY. |
| JSON scalar read | Active | 310,72 μs | 1.869,22 μs | 1.558,50 μs | 83,38% | :white_check_mark: | JSON_VALUE / JSON_EXTRACT / operator-based scalar access. |
| JSON tree structure | Active | 5,56 μs | N/A | - | - | - | Read rows from json_tree over JSON. |
| JSON typed field matrix | Active | 5.250,05 μs | 93.123,90 μs | 87.873,85 μs | 94,36% | :white_check_mark: | Large projection query over JSON profile columns and typed fields. |
| OPENJSON array | Active | 370,33 μs | N/A | - | - | - | Read rows from OPENJSON over a JSON array. |
| Parse JSON extract | Active | N/A | N/A | - | - | - | Parser benchmark for JSON path extraction expressions. |
| **Setup** |  |  |  |  |  |  |  |
| Create schema | Active | 1.818,25 μs | 36.902,28 μs | 35.084,03 μs | 95,07% | :white_check_mark: |  |
| Create table | Active | 1.555,05 μs | 29.073,72 μs | 27.518,67 μs | 94,65% | :white_check_mark: | Create the benchmark users table. |
| Create table with FK | Active | 2.330,14 μs | 101.181,54 μs | 98.851,40 μs | 97,7% | :white_check_mark: | Create the benchmark users and orders tables with a foreign-key relationship. |
| Create table with FK insert | Active | 2.588,30 μs | 87.777,08 μs | 85.188,78 μs | 97,05% | :white_check_mark: | Create the foreign-key tables and insert a referenced row. |
| Drop table | Active | 1.261,10 μs | 28.111,11 μs | 26.850,01 μs | 95,51% | :white_check_mark: | Drop the benchmark users table created by the DDL workflow. |
| Insert in table with FK | Deprecated | 2.659,86 μs | N/A | - | - | - | Alias benchmark for the foreign-key table insert flow. |
| **Temporal** |  |  |  |  |  |  |  |
| Date scalar | Active | 204,35 μs | 2.182,14 μs | 1.977,79 μs | 90,64% | :white_check_mark: |  |
| Scalar temporal matrix | Active | 1.232,65 μs | N/A | - | - | - | Composite benchmark for date scalar, current timestamp, DATEADD, and current-time predicate/order flows. |
| Temporal arithmetic matrix | Active | 5.917,06 μs | 76.409,23 μs | 70.492,17 μs | 92,26% | :white_check_mark: | Large projection query over temporal arithmetic and fallback logic. |
| Temporal comparison matrix | Active | 5.090,13 μs | 81.151,48 μs | 76.061,35 μs | 93,73% | :white_check_mark: | Large projection query over temporal comparisons and fallback logic. |
| Temporal current timestamp | Active | 186,90 μs | 2.716,26 μs | 2.529,36 μs | 93,12% | :white_check_mark: | CURRENT_TIMESTAMP / NOW / GETDATE / SYSTIMESTAMP benchmark. |
| Temporal DATEADD | Active | 573,70 μs | 1.888,10 μs | 1.314,40 μs | 69,61% | :white_check_mark: | DATEADD / DATE_ADD / TIMESTAMPADD cross-dialect benchmark. |
| Temporal DATEDIFF_BIG | Active | 1.565,08 μs | N/A | - | - | - | DATEDIFF_BIG benchmark for large-span differences. |
| Temporal DATETRUNC | Active | 1.703,59 μs | N/A | - | - | - | DATETRUNC benchmark for SQL Server-compatible providers. |
| Temporal EOMONTH | Active | 527,17 μs | N/A | - | - | - | EOMONTH benchmark for month-end calculation. |
| Temporal field matrix | Active | 6.140,90 μs | 85.600,60 μs | 79.459,70 μs | 92,83% | :white_check_mark: | Large projection query over temporal columns and typed fields. |
| Temporal FROMPARTS | Active | 1.759,56 μs | N/A | - | - | - | DATEFROMPARTS, DATETIMEFROMPARTS, and related constructor benchmark. |
| Temporal NOW in ORDER BY | Active | 472,54 μs | 2.363,44 μs | 1.890,90 μs | 80,01% | :white_check_mark: | Sort/order benchmark involving current time expressions. |
| Temporal NOW in WHERE | Active | 269,52 μs | 1.708,55 μs | 1.439,03 μs | 84,23% | :white_check_mark: | Predicate evaluation with current time function. |
| Temporal time zone offset | Active | 2.457,67 μs | N/A | - | - | - | DATEPART, DATENAME, TODATETIMEOFFSET, and SWITCHOFFSET benchmark. |
| **Transactions** |  |  |  |  |  |  |  |
| Nested savepoint flow | Active | 3.566,98 μs | 67.461,02 μs | 63.894,05 μs | 94,71% | :white_check_mark: | Benchmark for nested savepoint orchestration in realistic transactional flows. |
| Parameter transaction commit | Active | 6.439,82 μs | 78.530,35 μs | 72.090,53 μs | 91,8% | :white_check_mark: | Commit typed parameter inserts inside a transaction. |
| Parameter transaction rollback | Active | 3.971,52 μs | 57.438,62 μs | 53.467,10 μs | 93,09% | :white_check_mark: | Roll back typed parameter inserts inside a transaction. |
| Release savepoint | Active | 6,26 μs | 5,10 μs | -1,16 μs | -22,75% | :x: | Benchmark for RELEASE SAVEPOINT handling. |
| Rollback to savepoint | Active | 4.196,56 μs | 63.685,58 μs | 59.489,02 μs | 93,41% | :white_check_mark: | Benchmark for rollback-to-savepoint and snapshot restoration. |
| Savepoint create | Active | 68,16 μs | 4.652,70 μs | 4.584,54 μs | 98,54% | :white_check_mark: | Benchmark for SAVEPOINT creation cost and transaction state tracking. |
| Transactional update/delete commit | Active | 3.323,14 μs | 112.000,42 μs | 108.677,28 μs | 97,03% | :white_check_mark: | Commit an update/delete workflow inside one transaction. |
| Transaction commit | Active | 2.729,60 μs | 45.711,28 μs | 42.981,68 μs | 94,03% | :white_check_mark: |  |
| Transaction rollback | Active | 2.901,75 μs | 44.397,58 μs | 41.495,82 μs | 93,46% | :white_check_mark: |  |

Source files:
- ./../../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.SqlServer_DbSqlLikeMem_Benchmarks-report.html
- ./../../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.SqlServer_Testcontainers_Benchmarks-report.html

## SQL Azure

| Feature | Status | DbSqlLikeMem | External | Diff | Percent | Result | Description |
|---|:---:|---:|---:|---:|---:|:---:|:---:|
| **AdvancedQuery** |  |  |  |  |  |  |  |
| Apply temporal composite | Active | 5.411,33 μs | N/A | - | - | - | Composite benchmark that combines CROSS APPLY, OUTER APPLY, and temporal joins. |
| Apply window temporal composite | Active | 4.551,33 μs | N/A | - | - | - | Composite benchmark that combines CROSS APPLY, OUTER APPLY, and window-temporal joins. |
| Batch returning insert | Deprecated | N/A | N/A | - | - | - | Alias benchmark for the batch insert returning flow. |
| BETWEEN predicate | Active | 500,75 μs | N/A | - | - | - | BETWEEN predicate benchmark over the seeded users table. |
| Cross apply projection | Active | 1.241,43 μs | N/A | - | - | - | Complex query benchmark using CROSS APPLY or LATERAL semantics. |
| CTE materialized hint | Active | 6,12 μs | N/A | - | - | - | CTE query that uses a MATERIALIZED hint when the provider supports it. |
| CTE simple | Active | 429,64 μs | N/A | - | - | - | Backlog benchmark for common table expressions. |
| Distinct LIKE order by ordinal matrix | Active | 795,78 μs | N/A | - | - | - | DISTINCT projection with a text filter ordered by ordinal position. |
| Distinct ON projection | Active | 7,26 μs | N/A | - | - | - | DISTINCT ON projection over users and orders. |
| Distinct order by ordinal matrix | Active | 532,20 μs | N/A | - | - | - | DISTINCT projection ordered by ordinal position. |
| Distinct projection | Active | 427,76 μs | N/A | - | - | - | Complex query benchmark for DISTINCT projection paths. |
| Equal predicate | Active | 467,70 μs | N/A | - | - | - | Equality predicate benchmark over the seeded users table. |
| FOR JSON PATH projection | Active | 1.013,33 μs | N/A | - | - | - | Projection benchmark for FOR JSON PATH over the users table. |
| Greater-than-or-equal predicate | Active | 576,82 μs | N/A | - | - | - | Greater-than-or-equal predicate benchmark over the seeded users table. |
| Greater-than predicate | Active | 391,35 μs | N/A | - | - | - | Greater-than predicate benchmark over the seeded users table. |
| Group by HAVING | Active | 667,20 μs | N/A | - | - | - | Complex query benchmark for GROUP BY ... HAVING. |
| Group by name having matrix | Active | 932,23 μs | N/A | - | - | - | Group users by Name with HAVING filtering. |
| Group by name initial matrix | Active | 3.146,88 μs | N/A | - | - | - | Group users by their initial letter and aggregate the counts. |
| Group by ordinal matrix | Active | 5,72 μs | N/A | - | - | - | Group users by ordinal position. |
| IN-list predicate | Active | 587,78 μs | N/A | - | - | - | IN-list predicate benchmark over the seeded users table. |
| Join cast null matrix | Active | 1.241,00 μs | N/A | - | - | - | Joined users-and-orders projection with casts and null handling. |
| Join cast text comparison matrix | Active | 1.925,54 μs | N/A | - | - | - | Joined users-and-orders projection with text casts and comparisons. |
| Join distinct case matrix | Active | 1.283,80 μs | N/A | - | - | - | Joined users-and-orders projection with DISTINCT counts and CASE expressions. |
| Join distinct HAVING matrix | Active | 2.574,18 μs | N/A | - | - | - | Joined users-and-orders projection with DISTINCT counts and HAVING filtering. |
| Join HAVING cast matrix | Active | 2.797,63 μs | N/A | - | - | - | Joined users-and-orders projection with HAVING filters and casts. |
| Join length numeric matrix | Active | 2.026,20 μs | N/A | - | - | - | Joined users-and-orders projection with text-length and numeric comparisons. |
| Join null aggregate matrix | Active | 1.787,78 μs | N/A | - | - | - | Joined users-and-orders projection with null-handling aggregates. |
| Join temporal matrix | Active | 1.699,40 μs | N/A | - | - | - | Joined temporal comparison matrix. |
| Join text case length matrix | Active | 1.551,38 μs | N/A | - | - | - | Joined users-and-orders projection with text-case, length, and aggregate comparisons. |
| Join typed expression matrix | Active | 2.327,38 μs | N/A | - | - | - | Joined users-and-orders projection with typed expressions and aggregates. |
| Join window aggregate temporal matrix | Active | 2.753,60 μs | N/A | - | - | - | Joined window, aggregate, and temporal matrix. |
| Join window matrix | Active | 1.121,50 μs | N/A | - | - | - | Joined window-function matrix. |
| Join window temporal matrix | Active | 1.485,70 μs | N/A | - | - | - | Joined window-function matrix with temporal comparisons. |
| Less-than-or-equal predicate | Active | 301,80 μs | N/A | - | - | - | Less-than-or-equal predicate benchmark over the seeded users table. |
| Less-than predicate | Active | 469,07 μs | N/A | - | - | - | Less-than predicate benchmark over the seeded users table. |
| LIKE predicate | Active | 470,06 μs | N/A | - | - | - | LIKE predicate benchmark over the seeded users table. |
| Merge basic | Deprecated | N/A | N/A | - | - | - | Provider-specific alias for the upsert path. |
| Merge insert then update | Active | N/A | N/A | - | - | - | Insert a row with merge and then update the same row with a second merge. |
| Multi-join aggregate | Active | 993,98 μs | N/A | - | - | - | Complex query benchmark for repeated joins with aggregate cardinality. |
| Name pagination matrix | Active | 712,64 μs | N/A | - | - | - | Paginate a seeded users table ordered by Name. |
| Not equal predicate | Active | 741,25 μs | N/A | - | - | - | Not-equal predicate benchmark over the seeded users table. |
| NOT IN subquery NULL | Active | 54.150,50 μs | N/A | - | - | - | NOT IN subquery benchmark with a NULL branch. |
| NOT LIKE predicate | Active | 826,34 μs | N/A | - | - | - | NOT LIKE predicate benchmark over the seeded users table. |
| Order by Name descending matrix | Active | 536,68 μs | N/A | - | - | - | Order the seeded users table by Name in descending order. |
| Order by Name matrix | Active | 500,64 μs | N/A | - | - | - | Order the seeded users table by Name. |
| Order by ordinal matrix | Active | 614,98 μs | N/A | - | - | - | Order the seeded users table by ordinal position. |
| Outer apply projection | Active | 1.029,66 μs | N/A | - | - | - | Complex query benchmark using OUTER APPLY or LEFT LATERAL semantics. |
| Paged name projection | Active | 489,02 μs | pending | - | - | - | Complex query benchmark for ordered pagination across dialects. |
| Parse auto-dialect TOP/LIMIT/FETCH | Active | N/A | N/A | - | - | - | Parser benchmark for automatic pagination dialect adaptation. |
| Parse complex join | Active | N/A | N/A | - | - | - | Parser-focused benchmark for larger join trees and predicates. |
| Parse insert returning | Active | N/A | N/A | - | - | - | Parser benchmark for INSERT ... RETURNING flows. |
| Parse on conflict do update | Active | N/A | N/A | - | - | - | Parser benchmark for PostgreSQL/SQLite style UPSERT syntax handling. |
| Parse simple select | Active | N/A | N/A | - | - | - | Parser-focused benchmark to isolate simple SELECT parsing cost. |
| Partition pruning select | Active | 830,64 μs | N/A | - | - | - | Backlog benchmark for partition-pruned read paths. |
| Pivot count | Active | 987,42 μs | N/A | - | - | - | Backlog benchmark for PIVOT/UNPIVOT style transformation. |
| Relational composite | Active | 11.665,43 μs | N/A | - | - | - | Composite benchmark that chains the core relational query flows. |
| Returning insert | Active | N/A | N/A | - | - | - | MariaDB-specific INSERT RETURNING benchmark; other providers fall back to a plain insert path. |
| Returning update | Deprecated | N/A | N/A | - | - | - | Provider-specific alias for a plain update/readback path when RETURNING or OUTPUT is unavailable. |
| Apply projection | Active | 2.448,51 μs | N/A | - | - | - | Combined CROSS APPLY and OUTER APPLY projection benchmark. |
| Select BETWEEN LIKE ORDER BY | Active | 477,60 μs | pending | - | - | - | Combined predicate and ordering benchmark using BETWEEN, LIKE, and ORDER BY. |
| Select correlated count | Active | 939,00 μs | N/A | - | - | - | Complex query benchmark using a correlated COUNT subquery in a predicate. |
| Select EXISTS predicate | Active | 761,28 μs | N/A | - | - | - | Complex query benchmark using EXISTS with a correlated subquery. |
| Select IN subquery | Active | 821,02 μs | N/A | - | - | - | Complex query benchmark using an IN sub-select predicate. |
| Select LEFT JOIN anti-join | Active | 888,73 μs | pending | - | - | - | Complex query benchmark using LEFT JOIN ... IS NULL anti-join semantics. |
| Select NOT EXISTS predicate | Active | 768,72 μs | pending | - | - | - | Complex query benchmark using NOT EXISTS with a correlated subquery. |
| Select NOT IN subquery | Active | 774,08 μs | pending | - | - | - | Complex query benchmark using a NOT IN sub-select predicate. |
| Range and pivot | Active | 5.017,53 μs | N/A | - | - | - | Combined range filtering and pivot-style aggregation benchmark. |
| Select scalar CASE matrix | Active | 1.473,02 μs | pending | - | - | - | Complex query benchmark combining scalar subqueries and CASE expressions. |
| Select scalar subquery | Active | 709,22 μs | N/A | - | - | - | Complex query benchmark using a scalar sub-select. |
| Scalar subquery CASE matrix | Active | 1.283,15 μs | N/A | - | - | - | Scalar subquery CASE matrix benchmark. |
| Window functions | Active | 1.157,95 μs | N/A | - | - | - | Combined row-number, lag, and lead benchmark. |
| STRING_SPLIT projection | Active | 698,05 μs | N/A | - | - | - | Projection benchmark for STRING_SPLIT over a user email column. |
| UNION ALL projection | Active | 556,16 μs | N/A | - | - | - | Complex query benchmark for UNION ALL over compatible projections. |
| UNION projection | Active | 619,53 μs | pending | - | - | - | Complex query benchmark for UNION over compatible projections. |
| Upsert insert then update | Active | N/A | N/A | - | - | - | Insert a row with upsert and then update the same row with a second upsert. |
| Window FIRST_VALUE and LAST_VALUE | Active | 761,66 μs | pending | - | - | - | Backlog benchmark for first/last value window functions. |
| Window LAG | Active | 557,15 μs | N/A | - | - | - | Backlog benchmark for LAG/analytic window processing. |
| Window LEAD | Active | 1.433,68 μs | pending | - | - | - | Backlog benchmark for LEAD/analytic window processing. |
| Window NTH_VALUE | Active | 0,46 μs | pending | - | - | - | Backlog benchmark for NTH_VALUE window function. |
| Window NTILE | Active | 901,31 μs | pending | - | - | - | Backlog benchmark for NTILE distribution windows. |
| Window PERCENT_RANK and CUME_DIST | Active | 1.522,31 μs | pending | - | - | - | Backlog benchmark for percentile distribution windows. |
| Window RANK and DENSE_RANK | Active | 2.136,25 μs | pending | - | - | - | Backlog benchmark for ranking window functions. |
| Window ROW_NUMBER | Active | 649,90 μs | N/A | - | - | - | Backlog benchmark for ROW_NUMBER window function. |
| **Batch** |  |  |  |  |  |  |  |
| Batch insert 10 | Active | 2.794,86 μs | N/A | - | - | - | Multi-statement / runner-oriented batch insert scenario. |
| Batch insert 100 | Active | 16.012,10 μs | N/A | - | - | - | Multi-statement / runner-oriented batch insert 100 scenario. |
| Batch mixed read/write | Active | 2.684,75 μs | N/A | - | - | - | Mixed DML and query batch flow closer to real application scripts. |
| Batch non-query | Active | 3.123,30 μs | N/A | - | - | - | Benchmark for pure non-query batch execution. |
| Batch reader multi-result | Active | 3.542,70 μs | N/A | - | - | - | ExecuteReader and multi-result batch flow. |
| Batch row count in batch | Deprecated | 4.293,10 μs | N/A | - | - | - | Alias benchmark for the batched row-count flow. |
| Batch scalar | Active | 3.371,03 μs | N/A | - | - | - | Multi-statement scalar pipeline benchmark. |
| Batch transaction control | Active | 2.657,35 μs | N/A | - | - | - | Batch flow with BEGIN/COMMIT/ROLLBACK or equivalent transaction control. |
| Insert batch 10 | Active | 5.206,60 μs | N/A | - | - | - | New benchmark for smaller batch size to complement InsertBatch100. |
| Insert batch 100 | Active | 29.264,18 μs | N/A | - | - | - |  |
| Insert batch 100 parallel | Active | 31.943,32 μs | N/A | - | - | - | Priority benchmark to measure concurrent batch insert throughput. |
| Parse multi-statement batch | Active | N/A | N/A | - | - | - | Parser benchmark for multi-statement scripts and batch splitting. |
| Row count in batch | Active | 2.592,70 μs | N/A | - | - | - | Rowcount tracking across batch statements. |
| **Core** |  |  |  |  |  |  |  |
| All rows count | Active | 857,82 μs | N/A | - | - | - | Count the rows returned by a select over the seeded users table. |
| All rows snapshot | Active | 977,13 μs | N/A | - | - | - | Capture the ordered Name snapshot returned by a select over the seeded users table. |
| Check constraints invalid insert | Active | 1.906,10 μs | N/A | - | - | - | Attempt an insert that violates a CHECK constraint. |
| Check constraints invalid update | Active | 2.963,25 μs | N/A | - | - | - | Attempt an update that violates a CHECK constraint. |
| Check constraints valid insert | Active | 2.541,90 μs | N/A | - | - | - | Insert a row that satisfies the configured CHECK constraints. |
| Connection open | Active | 115,37 μs | N/A | - | - | - |  |
| Delete by PK | Active | 3.283,88 μs | N/A | - | - | - |  |
| Insert custom start id | Active | 3.376,12 μs | N/A | - | - | - | Insert rows starting from a custom id. |
| Insert default columns | Active | 3.992,52 μs | N/A | - | - | - | Insert a row while omitting the default-backed columns. |
| Insert NOT NULL without default | Active | 817,75 μs | N/A | - | - | - | Attempt an insert that omits a required NOT NULL column. |
| Insert nullable columns | Active | 1.856,45 μs | N/A | - | - | - | Insert a row while omitting nullable columns. |
| Insert single row | Active | 3.989,83 μs | N/A | - | - | - |  |
| Parameter date and currency matrix | Active | 2.725,70 μs | N/A | - | - | - | Benchmark for typed parameter projection across date and currency values. |
| Parameter insert null round trip | Active | 4.024,93 μs | N/A | - | - | - | Benchmark for inserting nullable typed parameters and reading them back. |
| Parameter insert round trip | Active | 7.713,48 μs | N/A | - | - | - | Benchmark for inserting rows with typed parameters and reading them back. |
| Parameter insert single | Active | 3.445,55 μs | pending | - | - | - | Benchmark for binding parameters in a single-row INSERT. |
| Parameter projection | Active | 3.666,53 μs | pending | - | - | - | Benchmark for binding a broad set of parameter types in a scalar projection. |
| Parameter round trip matrix | Active | 3.920,18 μs | N/A | - | - | - | Benchmark for a typed insert/select round trip over user columns. |
| Parameter select by id | Active | 886,98 μs | N/A | - | - | - | Benchmark for a parameterized lookup by id over a seeded users table. |
| Parameter select by name | Active | 634,70 μs | N/A | - | - | - | Benchmark for a parameterized lookup by name over a seeded users table. |
| Parameter type matrix | Active | 2.580,66 μs | N/A | - | - | - | Benchmark for typed parameter projection across text, numeric, temporal, GUID, and binary values. |
| Parameter update/delete round trip | Active | 4.170,80 μs | N/A | - | - | - | Parameterized update and delete round trip over the users table. |
| Row count after insert | Active | 3.240,15 μs | N/A | - | - | - | ROWCOUNT/ROW_COUNT/CHANGES style post-insert tracking. |
| Row count after select | Active | 891,01 μs | N/A | - | - | - | FOUND_ROWS()/rowcount-style post-select tracking. |
| Row count after update | Active | 3.770,54 μs | N/A | - | - | - | ROWCOUNT/ROW_COUNT/CHANGES style post-update tracking. |
| Select by PK | Active | 308,78 μs | N/A | - | - | - |  |
| Select join | Active | 871,70 μs | N/A | - | - | - |  |
| Join count | Active | 804,00 μs | N/A | - | - | - | Count the joined rows returned by the users and orders join. |
| Sequence CASE/WHERE matrix | Active | 875,25 μs | N/A | - | - | - | Evaluate sequence values inside CASE and WHERE predicates. |
| Sequence current value | Active | 731,88 μs | N/A | - | - | - | Read the current value from a database sequence after consumption. |
| Sequence expression filter | Active | 4.527,38 μs | N/A | - | - | - | Use a sequence expression inside a filtered query. |
| Sequence insert expression | Active | 4.630,20 μs | N/A | - | - | - | Insert rows using a sequence expression inside VALUES. |
| Sequence insert round-trip | Active | 5.904,67 μs | N/A | - | - | - | Insert rows using sequence-generated keys and read them back. |
| Sequence join aggregate | Active | 14.056,27 μs | N/A | - | - | - | Join sequence-driven rows and aggregate the results. |
| Sequence next value | Active | 688,53 μs | N/A | - | - | - |  |
| Sequence select projection | Active | 883,15 μs | N/A | - | - | - | Project the next sequence value in a SELECT query. |
| Sequence temporal matrix | Active | 1.439,45 μs | N/A | - | - | - | Combine sequence values with temporal expressions. |
| Stored procedure call | Active | 552,66 μs | N/A | - | - | - | Benchmark for calling a registered stored procedure in the mock runtime. |
| Typed field and function blend | Active | 10.267,72 μs | N/A | - | - | - | Typed inserts followed by common scalar functions over numeric, text, and temporal columns. |
| Typed field calculation matrix | Active | 8.699,12 μs | N/A | - | - | - | Large projection query over typed columns with casts, arithmetic, and predicates. |
| Typed field cast calculation matrix | Active | 7.832,70 μs | N/A | - | - | - | Typed inserts followed by casts, arithmetic, and boolean-style calculations. |
| Typed field compound predicate matrix | Active | 3.090,78 μs | N/A | - | - | - | Typed inserts followed by a compound predicate count over text and null checks. |
| Typed field function matrix | Active | 6.233,42 μs | N/A | - | - | - | Large projection query over typed columns with common SQL functions. |
| Typed field null comparison matrix | Active | 8.575,51 μs | N/A | - | - | - | Typed inserts followed by null-handling and comparison predicates. |
| Typed field predicate matrix | Active | 9.625,62 μs | N/A | - | - | - | Typed inserts followed by LIKE, BETWEEN, and null predicates. |
| Typed field storage matrix | Active | 7.504,40 μs | N/A | - | - | - | Insert and read back a wide typed column matrix with boundary values. |
| Typed field text case matrix | Active | 7.339,18 μs | N/A | - | - | - | Typed inserts followed by case conversion, trimming, and text predicates. |
| Typed field text length matrix | Active | 10.607,26 μs | N/A | - | - | - | Typed inserts followed by text length, trim, and comparison projections. |
| Update by PK | Active | 5.164,13 μs | N/A | - | - | - |  |
| Update/delete round trip | Active | 3.641,33 μs | N/A | - | - | - | Update one row and delete another row in a single benchmark flow. |
| Upsert | Active | 3.416,20 μs | N/A | - | - | - |  |
| **Dialect** |  |  |  |  |  |  |  |
| APPROX_COUNT_DISTINCT | Active | 596,17 μs | N/A | - | - | - | Benchmark for APPROX_COUNT_DISTINCT. |
| Compression | Active | 928,56 μs | N/A | - | - | - | Benchmark for COMPRESS and DECOMPRESS. |
| DB2 alias math | Active | 6,82 μs | N/A | - | - | - | Benchmark for ABSVAL, MOD, TRUNC, and TRUNCATE. |
| Execute block SQLSTATE 23000 | Active | N/A | N/A | - | - | - | Firebird EXECUTE BLOCK benchmark that traps SQLSTATE 23000. |
| Firebird alias math | Active | 6,14 μs | N/A | - | - | - | Benchmark for ABSVAL, BIN, COSH, SINH, TANH, and TRUNC. |
| FORMAT | Active | 428,74 μs | N/A | - | - | - | Benchmark for FORMAT. |
| FORMATMESSAGE | Active | 584,20 μs | N/A | - | - | - | Benchmark for FORMATMESSAGE. |
| Greatest/least/mod | Active | 5,34 μs | N/A | - | - | - | Benchmark for GREATEST, LEAST, and MOD. |
| ISJSON | Active | 395,75 μs | N/A | - | - | - | Benchmark for ISJSON. |
| Math COT | Active | 464,24 μs | N/A | - | - | - | Benchmark for COT and related inverse-trigonometric math. |
| Math functions | Active | 2.235,63 μs | N/A | - | - | - | Benchmark for ABS, CEIL/CEILING, DEGREES, FLOOR, LN/LOG10, POWER, RADIANS, ROUND, SIGN, SQRT, and SQUARE. |
| Math LOG2 | Active | 6,60 μs | N/A | - | - | - | Benchmark for LOG2. |
| Math LOG base | Active | 432,21 μs | N/A | - | - | - | Benchmark for an explicit-base LOG function. |
| Math PI | Active | 409,50 μs | N/A | - | - | - | Benchmark for PI. |
| Math RAND | Active | 469,91 μs | N/A | - | - | - | Benchmark for RAND. |
| Math remainder | Active | 4,66 μs | N/A | - | - | - | Benchmark for REMAINDER or MOD-style math operations. |
| Math transcendental functions | Active | 1.407,33 μs | N/A | - | - | - | Benchmark for ACOS, ASIN, ATAN, ATAN2, COS, EXP, SIN, and TAN. |
| Math TRUNC | Active | 4,95 μs | N/A | - | - | - | Benchmark for TRUNC and optional scale variants. |
| MySQL utility math | Active | 5,78 μs | N/A | - | - | - | Benchmark for BIN, GREATEST, LEAST, LOG2, MOD, POW, and TRUNCATE. |
| Parse family | Active | 1.156,83 μs | N/A | - | - | - | Benchmark for PARSE, TRY_CONVERT, and TRY_PARSE. |
| Parse string aggregate within group | Active | N/A | N/A | - | - | - | Parser benchmark for ordered-set aggregate syntax. |
| Percentile aggregate functions | Active | 847,83 μs | N/A | - | - | - | Benchmark for PERCENTILE_CONT and PERCENTILE_DISC. |
| SCOPE_IDENTITY | Active | 485,55 μs | N/A | - | - | - | Benchmark for SCOPE_IDENTITY. |
| SOUNDEX | Active | 729,30 μs | N/A | - | - | - | Benchmark for SOUNDEX and DIFFERENCE. |
| SQL Server aggregate functions | Active | 2.211,88 μs | N/A | - | - | - | Benchmark for SQL Server aggregate scalar functions. |
| SQL Server context functions | Active | 752,45 μs | N/A | - | - | - | Benchmark for SQL Server context scalar functions. |
| SQL Server metadata functions | Active | 360,34 μs | N/A | - | - | - | Benchmark for SQL Server metadata scalar functions. |
| SQL Server session functions | Active | 2.387,32 μs | N/A | - | - | - | Benchmark for SQL Server session scalar functions. |
| SQL Server special functions | Active | 1.156,15 μs | N/A | - | - | - | Benchmark for SQL Server special scalar functions. |
| SQL Server system functions | Active | 251,70 μs | N/A | - | - | - | Benchmark for SQL Server system scalar functions. |
| SQL Server transaction state functions | Active | 1.228,24 μs | N/A | - | - | - | Benchmark for SQL Server transaction-state scalar functions. |
| String aggregate | Active | 643,30 μs | N/A | - | - | - |  |
| String aggregate custom separator | Active | 926,95 μs | N/A | - | - | - | Aggregate concatenation with custom separator benchmark. |
| String aggregate distinct | Active | 881,42 μs | N/A | - | - | - | DISTINCT aggregate concatenation benchmark. |
| String aggregate group case matrix | Active | 953,33 μs | N/A | - | - | - | Grouped string aggregation matrix with CASE and COALESCE. |
| String aggregate large group | Active | 705,85 μs | N/A | - | - | - | Large-group concatenation benchmark to stress aggregation engine. |
| String aggregate ordered | Active | 870,33 μs | N/A | - | - | - | Ordered STRING_AGG / GROUP_CONCAT / LISTAGG benchmark. |
| String aggregate summary matrix | Active | 1.667,88 μs | N/A | - | - | - | Summary matrix combining ordered concatenation and row-count checks. |
| String aggregation group case matrix | Active | 929,23 μs | N/A | - | - | - | Alias benchmark for the grouped string aggregation matrix. |
| String aggregation summary matrix | Deprecated | 1.743,27 μs | N/A | - | - | - | Alias benchmark for the string aggregation summary matrix. |
| String aggregation variants | Active | 2.766,28 μs | N/A | - | - | - | Composite benchmark for the plain, ordered, distinct, custom-separator, and large-group string aggregation flows. |
| String basic functions | Active | 607,95 μs | N/A | - | - | - | Benchmark for LEN, LTRIM, RTRIM, and UNICODE. |
| STRING_ESCAPE | Active | 361,15 μs | N/A | - | - | - | Benchmark for STRING_ESCAPE. |
| SQL Server string metadata functions | Active | 748,92 μs | N/A | - | - | - | Benchmark for PARSENAME, QUOTENAME, and STR. |
| SQL Server string utility functions | Active | 1.509,85 μs | N/A | - | - | - | Benchmark for ASCII, CHARINDEX, BINARY_CHECKSUM, CHECKSUM, REPLICATE, REVERSE, SPACE, and STUFF. |
| TRANSLATE | Active | 492,20 μs | N/A | - | - | - | Benchmark for TRANSLATE. |
| **Json** |  |  |  |  |  |  |  |
| JSON each from array | Active | 5,20 μs | N/A | - | - | - | Read rows from json_each over a JSON array. |
| JSON each from object | Active | 7,85 μs | N/A | - | - | - | Read rows from json_each over a JSON object. |
| JSON insert cast | Active | 320,80 μs | N/A | - | - | - | JSON insert/extract flow including type coercion and cast overhead. |
| JSON insert cast returns null | Active | 250,28 μs | N/A | - | - | - | Alias benchmark for the JSON insert/cast flow when the provider returns null. |
| JSON missing path read | Active | 286,05 μs | N/A | - | - | - | Path-oriented JSON extraction when the target path is absent. |
| JSON missing path returns null | Deprecated | 236,42 μs | N/A | - | - | - | Alias benchmark for a missing JSON path that returns null. |
| JSON_MODIFY replace | Active | 527,96 μs | N/A | - | - | - | Replace a nested JSON value with JSON_MODIFY. |
| JSON path read | Active | 238,13 μs | N/A | - | - | - | Path-oriented JSON extraction with nested traversal. |
| JSON_QUERY root fragment | Active | 210,18 μs | N/A | - | - | - | Read a raw root fragment with JSON_QUERY. |
| JSON scalar read | Active | 245,98 μs | N/A | - | - | - | JSON_VALUE / JSON_EXTRACT / operator-based scalar access. |
| JSON tree structure | Active | 6,78 μs | N/A | - | - | - | Read rows from json_tree over JSON. |
| JSON typed field matrix | Active | 6.345,53 μs | N/A | - | - | - | Large projection query over JSON profile columns and typed fields. |
| OPENJSON array | Active | 292,38 μs | N/A | - | - | - | Read rows from OPENJSON over a JSON array. |
| Parse JSON extract | Active | N/A | N/A | - | - | - | Parser benchmark for JSON path extraction expressions. |
| **Setup** |  |  |  |  |  |  |  |
| Create schema | Active | 1.347,58 μs | N/A | - | - | - |  |
| Create table | Active | 1.641,70 μs | N/A | - | - | - | Create the benchmark users table. |
| Create table with FK | Active | 2.685,35 μs | N/A | - | - | - | Create the benchmark users and orders tables with a foreign-key relationship. |
| Create table with FK insert | Active | 2.091,05 μs | N/A | - | - | - | Create the foreign-key tables and insert a referenced row. |
| Drop table | Active | 1.333,48 μs | N/A | - | - | - | Drop the benchmark users table created by the DDL workflow. |
| Insert in table with FK | Deprecated | 2.153,78 μs | N/A | - | - | - | Alias benchmark for the foreign-key table insert flow. |
| **Temporal** |  |  |  |  |  |  |  |
| Date scalar | Active | 212,53 μs | N/A | - | - | - |  |
| Scalar temporal matrix | Active | 1.008,70 μs | N/A | - | - | - | Composite benchmark for date scalar, current timestamp, DATEADD, and current-time predicate/order flows. |
| Temporal arithmetic matrix | Active | 6.767,36 μs | N/A | - | - | - | Large projection query over temporal arithmetic and fallback logic. |
| Temporal comparison matrix | Active | 5.285,83 μs | N/A | - | - | - | Large projection query over temporal comparisons and fallback logic. |
| Temporal current timestamp | Active | 172,42 μs | N/A | - | - | - | CURRENT_TIMESTAMP / NOW / GETDATE / SYSTIMESTAMP benchmark. |
| Temporal DATEADD | Active | 545,64 μs | N/A | - | - | - | DATEADD / DATE_ADD / TIMESTAMPADD cross-dialect benchmark. |
| Temporal DATEDIFF_BIG | Active | 1.198,56 μs | N/A | - | - | - | DATEDIFF_BIG benchmark for large-span differences. |
| Temporal DATETRUNC | Active | 2.095,62 μs | N/A | - | - | - | DATETRUNC benchmark for SQL Server-compatible providers. |
| Temporal EOMONTH | Active | 432,22 μs | N/A | - | - | - | EOMONTH benchmark for month-end calculation. |
| Temporal field matrix | Active | 5.879,20 μs | N/A | - | - | - | Large projection query over temporal columns and typed fields. |
| Temporal FROMPARTS | Active | 1.883,42 μs | N/A | - | - | - | DATEFROMPARTS, DATETIMEFROMPARTS, and related constructor benchmark. |
| Temporal NOW in ORDER BY | Active | 534,13 μs | N/A | - | - | - | Sort/order benchmark involving current time expressions. |
| Temporal NOW in WHERE | Active | 215,72 μs | N/A | - | - | - | Predicate evaluation with current time function. |
| Temporal time zone offset | Active | 2.517,86 μs | N/A | - | - | - | DATEPART, DATENAME, TODATETIMEOFFSET, and SWITCHOFFSET benchmark. |
| **Transactions** |  |  |  |  |  |  |  |
| Nested savepoint flow | Active | 4.327,28 μs | N/A | - | - | - | Benchmark for nested savepoint orchestration in realistic transactional flows. |
| Parameter transaction commit | Active | 6.391,06 μs | N/A | - | - | - | Commit typed parameter inserts inside a transaction. |
| Parameter transaction rollback | Active | 3.152,33 μs | N/A | - | - | - | Roll back typed parameter inserts inside a transaction. |
| Release savepoint | Active | 7,30 μs | N/A | - | - | - | Benchmark for RELEASE SAVEPOINT handling. |
| Rollback to savepoint | Active | 3.487,50 μs | N/A | - | - | - | Benchmark for rollback-to-savepoint and snapshot restoration. |
| Savepoint create | Active | 64,03 μs | N/A | - | - | - | Benchmark for SAVEPOINT creation cost and transaction state tracking. |
| Transactional update/delete commit | Active | 3.738,83 μs | N/A | - | - | - | Commit an update/delete workflow inside one transaction. |
| Transaction commit | Active | 2.236,73 μs | N/A | - | - | - |  |
| Transaction rollback | Active | 2.754,16 μs | N/A | - | - | - |  |

Source files:
- ./../../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.SqlAzure_DbSqlLikeMem_Benchmarks-report.html

## Oracle

| Feature | Status | DbSqlLikeMem | Testcontainers | Diff | Percent | Result | Description |
|---|:---:|---:|---:|---:|---:|:---:|:---:|
| **AdvancedQuery** |  |  |  |  |  |  |  |
| Apply temporal composite | Active | 7.426,70 μs | N/A | - | - | - | Composite benchmark that combines CROSS APPLY, OUTER APPLY, and temporal joins. |
| Apply window temporal composite | Active | 9.722,72 μs | N/A | - | - | - | Composite benchmark that combines CROSS APPLY, OUTER APPLY, and window-temporal joins. |
| Batch returning insert | Deprecated | N/A | N/A | - | - | - | Alias benchmark for the batch insert returning flow. |
| BETWEEN predicate | Active | 614,75 μs | N/A | - | - | - | BETWEEN predicate benchmark over the seeded users table. |
| Cross apply projection | Active | 1.437,43 μs | 4.185,83 μs | 2.748,41 μs | 65,66% | :white_check_mark: | Complex query benchmark using CROSS APPLY or LATERAL semantics. |
| CTE materialized hint | Active | 5,30 μs | N/A | - | - | - | CTE query that uses a MATERIALIZED hint when the provider supports it. |
| CTE simple | Active | 808,88 μs | 2.266,65 μs | 1.457,78 μs | 64,31% | :white_check_mark: | Backlog benchmark for common table expressions. |
| Distinct LIKE order by ordinal matrix | Active | 1.074,74 μs | N/A | - | - | - | DISTINCT projection with a text filter ordered by ordinal position. |
| Distinct ON projection | Active | 6,08 μs | N/A | - | - | - | DISTINCT ON projection over users and orders. |
| Distinct order by ordinal matrix | Active | 701,36 μs | N/A | - | - | - | DISTINCT projection ordered by ordinal position. |
| Distinct projection | Active | 549,65 μs | 2.856,51 μs | 2.306,86 μs | 80,76% | :white_check_mark: | Complex query benchmark for DISTINCT projection paths. |
| Equal predicate | Active | 725,18 μs | N/A | - | - | - | Equality predicate benchmark over the seeded users table. |
| FOR JSON PATH projection | Active | 7,17 μs | N/A | - | - | - | Projection benchmark for FOR JSON PATH over the users table. |
| Greater-than-or-equal predicate | Active | 647,13 μs | N/A | - | - | - | Greater-than-or-equal predicate benchmark over the seeded users table. |
| Greater-than predicate | Active | 893,28 μs | N/A | - | - | - | Greater-than predicate benchmark over the seeded users table. |
| Group by HAVING | Active | 1.480,68 μs | 2.086,08 μs | 605,41 μs | 29,02% | :white_check_mark: | Complex query benchmark for GROUP BY ... HAVING. |
| Group by name having matrix | Active | 1.086,38 μs | N/A | - | - | - | Group users by Name with HAVING filtering. |
| Group by name initial matrix | Active | 3.619,23 μs | N/A | - | - | - | Group users by their initial letter and aggregate the counts. |
| Group by ordinal matrix | Active | 7,64 μs | N/A | - | - | - | Group users by ordinal position. |
| IN-list predicate | Active | 800,94 μs | N/A | - | - | - | IN-list predicate benchmark over the seeded users table. |
| Join cast null matrix | Active | 3.954,85 μs | N/A | - | - | - | Joined users-and-orders projection with casts and null handling. |
| Join cast text comparison matrix | Active | 3.492,60 μs | N/A | - | - | - | Joined users-and-orders projection with text casts and comparisons. |
| Join distinct case matrix | Active | 2.112,98 μs | N/A | - | - | - | Joined users-and-orders projection with DISTINCT counts and CASE expressions. |
| Join distinct HAVING matrix | Active | 3.923,68 μs | N/A | - | - | - | Joined users-and-orders projection with DISTINCT counts and HAVING filtering. |
| Join HAVING cast matrix | Active | 5.244,05 μs | N/A | - | - | - | Joined users-and-orders projection with HAVING filters and casts. |
| Join length numeric matrix | Active | 3.628,98 μs | N/A | - | - | - | Joined users-and-orders projection with text-length and numeric comparisons. |
| Join null aggregate matrix | Active | 3.350,95 μs | N/A | - | - | - | Joined users-and-orders projection with null-handling aggregates. |
| Join temporal matrix | Active | 3.765,15 μs | N/A | - | - | - | Joined temporal comparison matrix. |
| Join text case length matrix | Active | 2.259,70 μs | N/A | - | - | - | Joined users-and-orders projection with text-case, length, and aggregate comparisons. |
| Join typed expression matrix | Active | 3.673,18 μs | N/A | - | - | - | Joined users-and-orders projection with typed expressions and aggregates. |
| Join window aggregate temporal matrix | Active | 3.942,13 μs | N/A | - | - | - | Joined window, aggregate, and temporal matrix. |
| Join window matrix | Active | 1.884,64 μs | N/A | - | - | - | Joined window-function matrix. |
| Join window temporal matrix | Active | 2.499,55 μs | N/A | - | - | - | Joined window-function matrix with temporal comparisons. |
| Less-than-or-equal predicate | Active | 612,83 μs | N/A | - | - | - | Less-than-or-equal predicate benchmark over the seeded users table. |
| Less-than predicate | Active | 819,81 μs | N/A | - | - | - | Less-than predicate benchmark over the seeded users table. |
| LIKE predicate | Active | 706,48 μs | N/A | - | - | - | LIKE predicate benchmark over the seeded users table. |
| Merge basic | Deprecated | N/A | 460.287,28 μs | - | - | - | Provider-specific alias for the upsert path. |
| Merge insert then update | Active | N/A | N/A | - | - | - | Insert a row with merge and then update the same row with a second merge. |
| Multi-join aggregate | Active | 1.365,76 μs | 2.906,73 μs | 1.540,97 μs | 53,01% | :white_check_mark: | Complex query benchmark for repeated joins with aggregate cardinality. |
| Name pagination matrix | Active | 1.026,63 μs | N/A | - | - | - | Paginate a seeded users table ordered by Name. |
| Not equal predicate | Active | 974,37 μs | N/A | - | - | - | Not-equal predicate benchmark over the seeded users table. |
| NOT IN subquery NULL | Active | 51.820,43 μs | N/A | - | - | - | NOT IN subquery benchmark with a NULL branch. |
| NOT LIKE predicate | Active | 857,33 μs | N/A | - | - | - | NOT LIKE predicate benchmark over the seeded users table. |
| Order by Name descending matrix | Active | 1.018,18 μs | N/A | - | - | - | Order the seeded users table by Name in descending order. |
| Order by Name matrix | Active | 546,52 μs | N/A | - | - | - | Order the seeded users table by Name. |
| Order by ordinal matrix | Active | 707,86 μs | N/A | - | - | - | Order the seeded users table by ordinal position. |
| Outer apply projection | Active | 1.856,38 μs | 1.941,87 μs | 85,49 μs | 4,4% | :white_check_mark: | Complex query benchmark using OUTER APPLY or LEFT LATERAL semantics. |
| Paged name projection | Active | 638,60 μs | 2.197,32 μs | 1.558,73 μs | 70,94% | :white_check_mark: | Complex query benchmark for ordered pagination across dialects. |
| Parse auto-dialect TOP/LIMIT/FETCH | Active | N/A | N/A | - | - | - | Parser benchmark for automatic pagination dialect adaptation. |
| Parse complex join | Active | N/A | N/A | - | - | - | Parser-focused benchmark for larger join trees and predicates. |
| Parse insert returning | Active | N/A | N/A | - | - | - | Parser benchmark for INSERT ... RETURNING flows. |
| Parse on conflict do update | Active | N/A | N/A | - | - | - | Parser benchmark for PostgreSQL/SQLite style UPSERT syntax handling. |
| Parse simple select | Active | N/A | N/A | - | - | - | Parser-focused benchmark to isolate simple SELECT parsing cost. |
| Partition pruning select | Active | 966,96 μs | 2.286,05 μs | 1.319,09 μs | 57,7% | :white_check_mark: | Backlog benchmark for partition-pruned read paths. |
| Pivot count | Active | 655,83 μs | 2.604,79 μs | 1.948,97 μs | 74,82% | :white_check_mark: | Backlog benchmark for PIVOT/UNPIVOT style transformation. |
| Relational composite | Active | 16.117,85 μs | N/A | - | - | - | Composite benchmark that chains the core relational query flows. |
| Returning insert | Active | N/A | 364.347,48 μs | - | - | - | MariaDB-specific INSERT RETURNING benchmark; other providers fall back to a plain insert path. |
| Returning update | Deprecated | N/A | 291.801,20 μs | - | - | - | Provider-specific alias for a plain update/readback path when RETURNING or OUTPUT is unavailable. |
| Apply projection | Active | 3.640,98 μs | N/A | - | - | - | Combined CROSS APPLY and OUTER APPLY projection benchmark. |
| Select BETWEEN LIKE ORDER BY | Active | 795,85 μs | 1.570,63 μs | 774,78 μs | 49,33% | :white_check_mark: | Combined predicate and ordering benchmark using BETWEEN, LIKE, and ORDER BY. |
| Select correlated count | Active | 1.920,60 μs | 2.169,70 μs | 249,10 μs | 11,48% | :white_check_mark: | Complex query benchmark using a correlated COUNT subquery in a predicate. |
| Select EXISTS predicate | Active | 1.169,76 μs | 2.283,83 μs | 1.114,07 μs | 48,78% | :white_check_mark: | Complex query benchmark using EXISTS with a correlated subquery. |
| Select IN subquery | Active | 975,00 μs | 1.966,76 μs | 991,76 μs | 50,43% | :white_check_mark: | Complex query benchmark using an IN sub-select predicate. |
| Select LEFT JOIN anti-join | Active | 1.183,03 μs | 3.026,51 μs | 1.843,49 μs | 60,91% | :white_check_mark: | Complex query benchmark using LEFT JOIN ... IS NULL anti-join semantics. |
| Select NOT EXISTS predicate | Active | 1.073,86 μs | 2.491,42 μs | 1.417,56 μs | 56,9% | :white_check_mark: | Complex query benchmark using NOT EXISTS with a correlated subquery. |
| Select NOT IN subquery | Active | 973,54 μs | 2.512,58 μs | 1.539,04 μs | 61,25% | :white_check_mark: | Complex query benchmark using a NOT IN sub-select predicate. |
| Range and pivot | Active | 3.658,68 μs | N/A | - | - | - | Combined range filtering and pivot-style aggregation benchmark. |
| Select scalar CASE matrix | Active | 2.388,85 μs | 2.494,88 μs | 106,03 μs | 4,25% | :white_check_mark: | Complex query benchmark combining scalar subqueries and CASE expressions. |
| Select scalar subquery | Active | 874,21 μs | 1.572,13 μs | 697,92 μs | 44,39% | :white_check_mark: | Complex query benchmark using a scalar sub-select. |
| Scalar subquery CASE matrix | Active | 2.141,63 μs | N/A | - | - | - | Scalar subquery CASE matrix benchmark. |
| Window functions | Active | 2.610,26 μs | N/A | - | - | - | Combined row-number, lag, and lead benchmark. |
| STRING_SPLIT projection | Active | 7,12 μs | N/A | - | - | - | Projection benchmark for STRING_SPLIT over a user email column. |
| UNION ALL projection | Active | 1.133,26 μs | 2.081,42 μs | 948,16 μs | 45,55% | :white_check_mark: | Complex query benchmark for UNION ALL over compatible projections. |
| UNION projection | Active | 1.123,80 μs | 2.112,48 μs | 988,68 μs | 46,8% | :white_check_mark: | Complex query benchmark for UNION over compatible projections. |
| Upsert insert then update | Active | N/A | N/A | - | - | - | Insert a row with upsert and then update the same row with a second upsert. |
| Window FIRST_VALUE and LAST_VALUE | Active | 1.388,80 μs | 197,84 μs | -1.190,96 μs | -601,98% | :x: | Backlog benchmark for first/last value window functions. |
| Window LAG | Active | 770,10 μs | 2.584,20 μs | 1.814,10 μs | 70,2% | :white_check_mark: | Backlog benchmark for LAG/analytic window processing. |
| Window LEAD | Active | 1.037,30 μs | 2.193,38 μs | 1.156,08 μs | 52,71% | :white_check_mark: | Backlog benchmark for LEAD/analytic window processing. |
| Window NTH_VALUE | Active | 997,88 μs | 99,03 μs | -898,85 μs | -907,7% | :x: | Backlog benchmark for NTH_VALUE window function. |
| Window NTILE | Active | 1.119,25 μs | 69,38 μs | -1.049,88 μs | -1513,33% | :x: | Backlog benchmark for NTILE distribution windows. |
| Window PERCENT_RANK and CUME_DIST | Active | 2.059,98 μs | 147,95 μs | -1.912,03 μs | -1292,35% | :x: | Backlog benchmark for percentile distribution windows. |
| Window RANK and DENSE_RANK | Active | 1.670,45 μs | 157,79 μs | -1.512,66 μs | -958,65% | :x: | Backlog benchmark for ranking window functions. |
| Window ROW_NUMBER | Active | 707,26 μs | 3.445,30 μs | 2.738,04 μs | 79,47% | :white_check_mark: | Backlog benchmark for ROW_NUMBER window function. |
| **Batch** |  |  |  |  |  |  |  |
| Batch insert 10 | Active | 2.443,62 μs | 209.108,81 μs | 206.665,19 μs | 98,83% | :white_check_mark: | Multi-statement / runner-oriented batch insert scenario. |
| Batch insert 100 | Active | 5.797,58 μs | 465.995,85 μs | 460.198,28 μs | 98,76% | :white_check_mark: | Multi-statement / runner-oriented batch insert 100 scenario. |
| Batch mixed read/write | Active | 2.776,55 μs | 252.615,27 μs | 249.838,72 μs | 98,9% | :white_check_mark: | Mixed DML and query batch flow closer to real application scripts. |
| Batch non-query | Active | 3.446,93 μs | 271.013,62 μs | 267.566,70 μs | 98,73% | :white_check_mark: | Benchmark for pure non-query batch execution. |
| Batch reader multi-result | Active | 3.289,40 μs | 263.646,92 μs | 260.357,52 μs | 98,75% | :white_check_mark: | ExecuteReader and multi-result batch flow. |
| Batch row count in batch | Deprecated | 2.994,78 μs | N/A | - | - | - | Alias benchmark for the batched row-count flow. |
| Batch scalar | Active | 4.247,52 μs | 240.231,16 μs | 235.983,64 μs | 98,23% | :white_check_mark: | Multi-statement scalar pipeline benchmark. |
| Batch transaction control | Active | 4.495,30 μs | 394.102,70 μs | 389.607,40 μs | 98,86% | :white_check_mark: | Batch flow with BEGIN/COMMIT/ROLLBACK or equivalent transaction control. |
| Insert batch 10 | Active | 3.558,13 μs | 507.480,36 μs | 503.922,24 μs | 99,3% | :white_check_mark: | New benchmark for smaller batch size to complement InsertBatch100. |
| Insert batch 100 | Active | 20.563,72 μs | 877.823,60 μs | 857.259,88 μs | 97,66% | :white_check_mark: |  |
| Insert batch 100 parallel | Active | 20.870,47 μs | 3.994.395,57 μs | 3.973.525,10 μs | 99,48% | :white_check_mark: | Priority benchmark to measure concurrent batch insert throughput. |
| Parse multi-statement batch | Active | N/A | N/A | - | - | - | Parser benchmark for multi-statement scripts and batch splitting. |
| Row count in batch | Active | 2.704,53 μs | 192.152,40 μs | 189.447,88 μs | 98,59% | :white_check_mark: | Rowcount tracking across batch statements. |
| **Core** |  |  |  |  |  |  |  |
| All rows count | Active | 1.149,16 μs | N/A | - | - | - | Count the rows returned by a select over the seeded users table. |
| All rows snapshot | Active | 854,80 μs | N/A | - | - | - | Capture the ordered Name snapshot returned by a select over the seeded users table. |
| Check constraints invalid insert | Active | 2.368,57 μs | N/A | - | - | - | Attempt an insert that violates a CHECK constraint. |
| Check constraints invalid update | Active | 3.405,83 μs | N/A | - | - | - | Attempt an update that violates a CHECK constraint. |
| Check constraints valid insert | Active | 3.321,40 μs | N/A | - | - | - | Insert a row that satisfies the configured CHECK constraints. |
| Connection open | Active | 98,44 μs | 58.093,51 μs | 57.995,07 μs | 99,83% | :white_check_mark: |  |
| Delete by PK | Active | 4.343,74 μs | 662.505,18 μs | 658.161,44 μs | 99,34% | :white_check_mark: |  |
| Insert custom start id | Active | 2.237,36 μs | 286.518,34 μs | 284.280,98 μs | 99,22% | :white_check_mark: | Insert rows starting from a custom id. |
| Insert default columns | Active | 2.554,45 μs | N/A | - | - | - | Insert a row while omitting the default-backed columns. |
| Insert NOT NULL without default | Active | 1.474,79 μs | N/A | - | - | - | Attempt an insert that omits a required NOT NULL column. |
| Insert nullable columns | Active | 2.013,55 μs | N/A | - | - | - | Insert a row while omitting nullable columns. |
| Insert single row | Active | 1.764,18 μs | 243.230,77 μs | 241.466,60 μs | 99,27% | :white_check_mark: |  |
| Parameter date and currency matrix | Active | 2.445,30 μs | 67.366,28 μs | 64.920,98 μs | 96,37% | :white_check_mark: | Benchmark for typed parameter projection across date and currency values. |
| Parameter insert null round trip | Active | 4.216,43 μs | N/A | - | - | - | Benchmark for inserting nullable typed parameters and reading them back. |
| Parameter insert round trip | Active | 5.311,58 μs | N/A | - | - | - | Benchmark for inserting rows with typed parameters and reading them back. |
| Parameter insert single | Active | 3.089,18 μs | 238.833,59 μs | 235.744,41 μs | 98,71% | :white_check_mark: | Benchmark for binding parameters in a single-row INSERT. |
| Parameter projection | Active | 2.513,82 μs | 46.004,66 μs | 43.490,84 μs | 94,54% | :white_check_mark: | Benchmark for binding a broad set of parameter types in a scalar projection. |
| Parameter round trip matrix | Active | 3.301,68 μs | 250.730,46 μs | 247.428,78 μs | 98,68% | :white_check_mark: | Benchmark for a typed insert/select round trip over user columns. |
| Parameter select by id | Active | 439,85 μs | 3.036,28 μs | 2.596,43 μs | 85,51% | :white_check_mark: | Benchmark for a parameterized lookup by id over a seeded users table. |
| Parameter select by name | Active | 592,14 μs | 3.042,85 μs | 2.450,71 μs | 80,54% | :white_check_mark: | Benchmark for a parameterized lookup by name over a seeded users table. |
| Parameter type matrix | Active | 2.751,54 μs | 54.992,83 μs | 52.241,29 μs | 95% | :white_check_mark: | Benchmark for typed parameter projection across text, numeric, temporal, GUID, and binary values. |
| Parameter update/delete round trip | Active | 2.761,38 μs | N/A | - | - | - | Parameterized update and delete round trip over the users table. |
| Row count after insert | Active | 2.715,70 μs | 230.543,85 μs | 227.828,15 μs | 98,82% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-insert tracking. |
| Row count after select | Active | 628,88 μs | 10.710,28 μs | 10.081,41 μs | 94,13% | :white_check_mark: | FOUND_ROWS()/rowcount-style post-select tracking. |
| Row count after update | Active | 3.319,33 μs | 236.133,16 μs | 232.813,84 μs | 98,59% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-update tracking. |
| Select by PK | Active | 532,40 μs | 3.117,94 μs | 2.585,54 μs | 82,92% | :white_check_mark: |  |
| Select join | Active | 773,43 μs | 3.166,36 μs | 2.392,93 μs | 75,57% | :white_check_mark: |  |
| Join count | Active | 944,80 μs | N/A | - | - | - | Count the joined rows returned by the users and orders join. |
| Sequence CASE/WHERE matrix | Active | 2.351,82 μs | N/A | - | - | - | Evaluate sequence values inside CASE and WHERE predicates. |
| Sequence current value | Active | 933,35 μs | N/A | - | - | - | Read the current value from a database sequence after consumption. |
| Sequence expression filter | Active | 2.897,37 μs | N/A | - | - | - | Use a sequence expression inside a filtered query. |
| Sequence insert expression | Active | 4.391,10 μs | N/A | - | - | - | Insert rows using a sequence expression inside VALUES. |
| Sequence insert round-trip | Active | 3.687,41 μs | N/A | - | - | - | Insert rows using sequence-generated keys and read them back. |
| Sequence join aggregate | Active | 6.619,65 μs | N/A | - | - | - | Join sequence-driven rows and aggregate the results. |
| Sequence next value | Active | 611,40 μs | 28.371,75 μs | 27.760,35 μs | 97,85% | :white_check_mark: |  |
| Sequence select projection | Active | 485,71 μs | N/A | - | - | - | Project the next sequence value in a SELECT query. |
| Sequence temporal matrix | Active | 1.897,93 μs | N/A | - | - | - | Combine sequence values with temporal expressions. |
| Stored procedure call | Active | 481,32 μs | 7,52 μs | -473,80 μs | -6300,53% | :x: | Benchmark for calling a registered stored procedure in the mock runtime. |
| Typed field and function blend | Active | 7.419,50 μs | 385.564,62 μs | 378.145,12 μs | 98,08% | :white_check_mark: | Typed inserts followed by common scalar functions over numeric, text, and temporal columns. |
| Typed field calculation matrix | Active | 8.278,01 μs | 849.340,05 μs | 841.062,04 μs | 99,03% | :white_check_mark: | Large projection query over typed columns with casts, arithmetic, and predicates. |
| Typed field cast calculation matrix | Active | 6.934,34 μs | 300.024,55 μs | 293.090,21 μs | 97,69% | :white_check_mark: | Typed inserts followed by casts, arithmetic, and boolean-style calculations. |
| Typed field compound predicate matrix | Active | 3.389,38 μs | 318.920,70 μs | 315.531,33 μs | 98,94% | :white_check_mark: | Typed inserts followed by a compound predicate count over text and null checks. |
| Typed field function matrix | Active | 6.362,00 μs | 347.139,03 μs | 340.777,03 μs | 98,17% | :white_check_mark: | Large projection query over typed columns with common SQL functions. |
| Typed field null comparison matrix | Active | 4.839,15 μs | 348.513,27 μs | 343.674,12 μs | 98,61% | :white_check_mark: | Typed inserts followed by null-handling and comparison predicates. |
| Typed field predicate matrix | Active | 8.133,68 μs | 327.069,43 μs | 318.935,75 μs | 97,51% | :white_check_mark: | Typed inserts followed by LIKE, BETWEEN, and null predicates. |
| Typed field storage matrix | Active | 7.063,54 μs | 384.268,90 μs | 377.205,36 μs | 98,16% | :white_check_mark: | Insert and read back a wide typed column matrix with boundary values. |
| Typed field text case matrix | Active | 8.944,42 μs | 288.450,66 μs | 279.506,24 μs | 96,9% | :white_check_mark: | Typed inserts followed by case conversion, trimming, and text predicates. |
| Typed field text length matrix | Active | 8.115,80 μs | 309.808,54 μs | 301.692,74 μs | 97,38% | :white_check_mark: | Typed inserts followed by text length, trim, and comparison projections. |
| Update by PK | Active | 2.870,04 μs | 333.283,97 μs | 330.413,93 μs | 99,14% | :white_check_mark: |  |
| Update/delete round trip | Active | 3.104,13 μs | 510.401,02 μs | 507.296,90 μs | 99,39% | :white_check_mark: | Update one row and delete another row in a single benchmark flow. |
| Upsert | Active | 3.204,15 μs | 262.504,01 μs | 259.299,86 μs | 98,78% | :white_check_mark: |  |
| **Dialect** |  |  |  |  |  |  |  |
| APPROX_COUNT_DISTINCT | Active | 354,60 μs | N/A | - | - | - | Benchmark for APPROX_COUNT_DISTINCT. |
| Compression | Active | 193,44 μs | N/A | - | - | - | Benchmark for COMPRESS and DECOMPRESS. |
| DB2 alias math | Active | 5,98 μs | N/A | - | - | - | Benchmark for ABSVAL, MOD, TRUNC, and TRUNCATE. |
| Execute block SQLSTATE 23000 | Active | N/A | N/A | - | - | - | Firebird EXECUTE BLOCK benchmark that traps SQLSTATE 23000. |
| Firebird alias math | Active | 5,15 μs | N/A | - | - | - | Benchmark for ABSVAL, BIN, COSH, SINH, TANH, and TRUNC. |
| FORMAT | Active | 5,30 μs | N/A | - | - | - | Benchmark for FORMAT. |
| FORMATMESSAGE | Active | 5,43 μs | N/A | - | - | - | Benchmark for FORMATMESSAGE. |
| Greatest/least/mod | Active | 6,82 μs | N/A | - | - | - | Benchmark for GREATEST, LEAST, and MOD. |
| ISJSON | Active | 4,85 μs | N/A | - | - | - | Benchmark for ISJSON. |
| Math COT | Active | 4,98 μs | N/A | - | - | - | Benchmark for COT and related inverse-trigonometric math. |
| Math functions | Active | 2.988,62 μs | N/A | - | - | - | Benchmark for ABS, CEIL/CEILING, DEGREES, FLOOR, LN/LOG10, POWER, RADIANS, ROUND, SIGN, SQRT, and SQUARE. |
| Math LOG2 | Active | 5,08 μs | N/A | - | - | - | Benchmark for LOG2. |
| Math LOG base | Active | 427,90 μs | N/A | - | - | - | Benchmark for an explicit-base LOG function. |
| Math PI | Active | 5,40 μs | N/A | - | - | - | Benchmark for PI. |
| Math RAND | Active | 5,02 μs | N/A | - | - | - | Benchmark for RAND. |
| Math remainder | Active | 431,94 μs | N/A | - | - | - | Benchmark for REMAINDER or MOD-style math operations. |
| Math transcendental functions | Active | 1.473,90 μs | N/A | - | - | - | Benchmark for ACOS, ASIN, ATAN, ATAN2, COS, EXP, SIN, and TAN. |
| Math TRUNC | Active | 621,83 μs | N/A | - | - | - | Benchmark for TRUNC and optional scale variants. |
| MySQL utility math | Active | 5,18 μs | N/A | - | - | - | Benchmark for BIN, GREATEST, LEAST, LOG2, MOD, POW, and TRUNCATE. |
| Parse family | Active | 192,78 μs | N/A | - | - | - | Benchmark for PARSE, TRY_CONVERT, and TRY_PARSE. |
| Parse string aggregate within group | Active | N/A | N/A | - | - | - | Parser benchmark for ordered-set aggregate syntax. |
| Percentile aggregate functions | Active | 5,58 μs | N/A | - | - | - | Benchmark for PERCENTILE_CONT and PERCENTILE_DISC. |
| SCOPE_IDENTITY | Active | 412,20 μs | N/A | - | - | - | Benchmark for SCOPE_IDENTITY. |
| SOUNDEX | Active | 256,02 μs | N/A | - | - | - | Benchmark for SOUNDEX and DIFFERENCE. |
| SQL Server aggregate functions | Active | 195,85 μs | N/A | - | - | - | Benchmark for SQL Server aggregate scalar functions. |
| SQL Server context functions | Active | 352,60 μs | N/A | - | - | - | Benchmark for SQL Server context scalar functions. |
| SQL Server metadata functions | Active | 288,31 μs | N/A | - | - | - | Benchmark for SQL Server metadata scalar functions. |
| SQL Server session functions | Active | 284,10 μs | N/A | - | - | - | Benchmark for SQL Server session scalar functions. |
| SQL Server special functions | Active | 616,65 μs | N/A | - | - | - | Benchmark for SQL Server special scalar functions. |
| SQL Server system functions | Active | 172,25 μs | N/A | - | - | - | Benchmark for SQL Server system scalar functions. |
| SQL Server transaction state functions | Active | 314,29 μs | N/A | - | - | - | Benchmark for SQL Server transaction-state scalar functions. |
| String aggregate | Active | 797,29 μs | 2.127,35 μs | 1.330,06 μs | 62,52% | :white_check_mark: |  |
| String aggregate custom separator | Active | 744,05 μs | 2.083,55 μs | 1.339,50 μs | 64,29% | :white_check_mark: | Aggregate concatenation with custom separator benchmark. |
| String aggregate distinct | Active | 870,50 μs | 2.799,06 μs | 1.928,56 μs | 68,9% | :white_check_mark: | DISTINCT aggregate concatenation benchmark. |
| String aggregate group case matrix | Active | 1.720,58 μs | N/A | - | - | - | Grouped string aggregation matrix with CASE and COALESCE. |
| String aggregate large group | Active | 947,08 μs | 2.056,18 μs | 1.109,10 μs | 53,94% | :white_check_mark: | Large-group concatenation benchmark to stress aggregation engine. |
| String aggregate ordered | Active | 863,82 μs | 2.149,20 μs | 1.285,38 μs | 59,81% | :white_check_mark: | Ordered STRING_AGG / GROUP_CONCAT / LISTAGG benchmark. |
| String aggregate summary matrix | Active | 1.464,23 μs | N/A | - | - | - | Summary matrix combining ordered concatenation and row-count checks. |
| String aggregation group case matrix | Active | 1.280,53 μs | N/A | - | - | - | Alias benchmark for the grouped string aggregation matrix. |
| String aggregation summary matrix | Deprecated | 1.241,54 μs | N/A | - | - | - | Alias benchmark for the string aggregation summary matrix. |
| String aggregation variants | Active | 2.862,43 μs | N/A | - | - | - | Composite benchmark for the plain, ordered, distinct, custom-separator, and large-group string aggregation flows. |
| String basic functions | Active | 203,42 μs | N/A | - | - | - | Benchmark for LEN, LTRIM, RTRIM, and UNICODE. |
| STRING_ESCAPE | Active | 6,04 μs | N/A | - | - | - | Benchmark for STRING_ESCAPE. |
| SQL Server string metadata functions | Active | 247,54 μs | N/A | - | - | - | Benchmark for PARSENAME, QUOTENAME, and STR. |
| SQL Server string utility functions | Active | 308,38 μs | N/A | - | - | - | Benchmark for ASCII, CHARINDEX, BINARY_CHECKSUM, CHECKSUM, REPLICATE, REVERSE, SPACE, and STUFF. |
| TRANSLATE | Active | 5,44 μs | N/A | - | - | - | Benchmark for TRANSLATE. |
| **Json** |  |  |  |  |  |  |  |
| JSON each from array | Active | 6,44 μs | N/A | - | - | - | Read rows from json_each over a JSON array. |
| JSON each from object | Active | 5,86 μs | N/A | - | - | - | Read rows from json_each over a JSON object. |
| JSON insert cast | Active | 269,84 μs | 1.734,18 μs | 1.464,34 μs | 84,44% | :white_check_mark: | JSON insert/extract flow including type coercion and cast overhead. |
| JSON insert cast returns null | Active | 247,32 μs | N/A | - | - | - | Alias benchmark for the JSON insert/cast flow when the provider returns null. |
| JSON missing path read | Active | 259,24 μs | N/A | - | - | - | Path-oriented JSON extraction when the target path is absent. |
| JSON missing path returns null | Deprecated | 253,28 μs | N/A | - | - | - | Alias benchmark for a missing JSON path that returns null. |
| JSON_MODIFY replace | Active | 8,04 μs | N/A | - | - | - | Replace a nested JSON value with JSON_MODIFY. |
| JSON path read | Active | 257,57 μs | 2.469,48 μs | 2.211,90 μs | 89,57% | :white_check_mark: | Path-oriented JSON extraction with nested traversal. |
| JSON_QUERY root fragment | Active | 255,90 μs | N/A | - | - | - | Read a raw root fragment with JSON_QUERY. |
| JSON scalar read | Active | 370,80 μs | 1.777,00 μs | 1.406,20 μs | 79,13% | :white_check_mark: | JSON_VALUE / JSON_EXTRACT / operator-based scalar access. |
| JSON tree structure | Active | 4,92 μs | N/A | - | - | - | Read rows from json_tree over JSON. |
| JSON typed field matrix | Active | 6.312,20 μs | 349.659,98 μs | 343.347,78 μs | 98,19% | :white_check_mark: | Large projection query over JSON profile columns and typed fields. |
| OPENJSON array | Active | 5,50 μs | N/A | - | - | - | Read rows from OPENJSON over a JSON array. |
| Parse JSON extract | Active | N/A | N/A | - | - | - | Parser benchmark for JSON path extraction expressions. |
| **Setup** |  |  |  |  |  |  |  |
| Create schema | Active | 1.591,78 μs | 44.368,40 μs | 42.776,63 μs | 96,41% | :white_check_mark: |  |
| Create table | Active | 845,37 μs | 52.675,64 μs | 51.830,27 μs | 98,4% | :white_check_mark: | Create the benchmark users table. |
| Create table with FK | Active | 2.177,37 μs | 112.908,18 μs | 110.730,81 μs | 98,07% | :white_check_mark: | Create the benchmark users and orders tables with a foreign-key relationship. |
| Create table with FK insert | Active | 1.886,30 μs | 115.265,60 μs | 113.379,30 μs | 98,36% | :white_check_mark: | Create the foreign-key tables and insert a referenced row. |
| Drop table | Active | 1.568,50 μs | 53.015,93 μs | 51.447,43 μs | 97,04% | :white_check_mark: | Drop the benchmark users table created by the DDL workflow. |
| Insert in table with FK | Deprecated | 2.124,15 μs | N/A | - | - | - | Alias benchmark for the foreign-key table insert flow. |
| **Temporal** |  |  |  |  |  |  |  |
| Date scalar | Active | 176,44 μs | 2.298,73 μs | 2.122,29 μs | 92,32% | :white_check_mark: |  |
| Scalar temporal matrix | Active | 912,68 μs | N/A | - | - | - | Composite benchmark for date scalar, current timestamp, DATEADD, and current-time predicate/order flows. |
| Temporal arithmetic matrix | Active | 6.214,35 μs | 303.839,66 μs | 297.625,31 μs | 97,95% | :white_check_mark: | Large projection query over temporal arithmetic and fallback logic. |
| Temporal comparison matrix | Active | 5.874,72 μs | 295.641,84 μs | 289.767,12 μs | 98,01% | :white_check_mark: | Large projection query over temporal comparisons and fallback logic. |
| Temporal current timestamp | Active | 158,58 μs | 2.354,48 μs | 2.195,90 μs | 93,26% | :white_check_mark: | CURRENT_TIMESTAMP / NOW / GETDATE / SYSTIMESTAMP benchmark. |
| Temporal DATEADD | Active | 639,90 μs | 2.296,26 μs | 1.656,36 μs | 72,13% | :white_check_mark: | DATEADD / DATE_ADD / TIMESTAMPADD cross-dialect benchmark. |
| Temporal DATEDIFF_BIG | Active | 6,44 μs | N/A | - | - | - | DATEDIFF_BIG benchmark for large-span differences. |
| Temporal DATETRUNC | Active | 5,58 μs | N/A | - | - | - | DATETRUNC benchmark for SQL Server-compatible providers. |
| Temporal EOMONTH | Active | 6,36 μs | N/A | - | - | - | EOMONTH benchmark for month-end calculation. |
| Temporal field matrix | Active | 6.062,85 μs | 400.560,31 μs | 394.497,46 μs | 98,49% | :white_check_mark: | Large projection query over temporal columns and typed fields. |
| Temporal FROMPARTS | Active | 5,95 μs | N/A | - | - | - | DATEFROMPARTS, DATETIMEFROMPARTS, and related constructor benchmark. |
| Temporal NOW in ORDER BY | Active | 562,58 μs | 3.858,66 μs | 3.296,09 μs | 85,42% | :white_check_mark: | Sort/order benchmark involving current time expressions. |
| Temporal NOW in WHERE | Active | 238,41 μs | 2.367,76 μs | 2.129,35 μs | 89,93% | :white_check_mark: | Predicate evaluation with current time function. |
| Temporal time zone offset | Active | 6,36 μs | N/A | - | - | - | DATEPART, DATENAME, TODATETIMEOFFSET, and SWITCHOFFSET benchmark. |
| **Transactions** |  |  |  |  |  |  |  |
| Nested savepoint flow | Active | 4.004,48 μs | 305.904,44 μs | 301.899,97 μs | 98,69% | :white_check_mark: | Benchmark for nested savepoint orchestration in realistic transactional flows. |
| Parameter transaction commit | Active | 5.711,81 μs | 318.204,88 μs | 312.493,07 μs | 98,2% | :white_check_mark: | Commit typed parameter inserts inside a transaction. |
| Parameter transaction rollback | Active | 2.823,78 μs | 279.653,31 μs | 276.829,53 μs | 98,99% | :white_check_mark: | Roll back typed parameter inserts inside a transaction. |
| Release savepoint | Active | 2,38 μs | 5,90 μs | 3,53 μs | 59,75% | :white_check_mark: | Benchmark for RELEASE SAVEPOINT handling. |
| Rollback to savepoint | Active | 3.311,30 μs | 307.494,74 μs | 304.183,44 μs | 98,92% | :white_check_mark: | Benchmark for rollback-to-savepoint and snapshot restoration. |
| Savepoint create | Active | 91,08 μs | 2.514,74 μs | 2.423,66 μs | 96,38% | :white_check_mark: | Benchmark for SAVEPOINT creation cost and transaction state tracking. |
| Transactional update/delete commit | Active | 2.991,30 μs | 268.577,78 μs | 265.586,48 μs | 98,89% | :white_check_mark: | Commit an update/delete workflow inside one transaction. |
| Transaction commit | Active | 3.232,44 μs | 333.987,93 μs | 330.755,49 μs | 99,03% | :white_check_mark: |  |
| Transaction rollback | Active | 2.291,70 μs | 228.106,46 μs | 225.814,76 μs | 99% | :white_check_mark: |  |

Source files:
- ./../../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Oracle_DbSqlLikeMem_Benchmarks-report.html
- ./../../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Oracle_Testcontainers_Benchmarks-report.html

## PostgreSQL / Npgsql

| Feature | Status | DbSqlLikeMem | Testcontainers | Diff | Percent | Result | Description |
|---|:---:|---:|---:|---:|---:|:---:|:---:|
| **AdvancedQuery** |  |  |  |  |  |  |  |
| Apply temporal composite | Active | 7.179,86 μs | N/A | - | - | - | Composite benchmark that combines CROSS APPLY, OUTER APPLY, and temporal joins. |
| Apply window temporal composite | Active | 7.427,78 μs | N/A | - | - | - | Composite benchmark that combines CROSS APPLY, OUTER APPLY, and window-temporal joins. |
| Batch returning insert | Deprecated | N/A | N/A | - | - | - | Alias benchmark for the batch insert returning flow. |
| BETWEEN predicate | Active | 694,66 μs | N/A | - | - | - | BETWEEN predicate benchmark over the seeded users table. |
| Cross apply projection | Active | 1.588,00 μs | 2.108,48 μs | 520,48 μs | 24,69% | :white_check_mark: | Complex query benchmark using CROSS APPLY or LATERAL semantics. |
| CTE materialized hint | Active | 789,17 μs | N/A | - | - | - | CTE query that uses a MATERIALIZED hint when the provider supports it. |
| CTE simple | Active | 592,50 μs | 1.851,84 μs | 1.259,34 μs | 68% | :white_check_mark: | Backlog benchmark for common table expressions. |
| Distinct LIKE order by ordinal matrix | Active | 717,83 μs | N/A | - | - | - | DISTINCT projection with a text filter ordered by ordinal position. |
| Distinct ON projection | Active | 1.413,85 μs | N/A | - | - | - | DISTINCT ON projection over users and orders. |
| Distinct order by ordinal matrix | Active | 1.663,18 μs | N/A | - | - | - | DISTINCT projection ordered by ordinal position. |
| Distinct projection | Active | 415,90 μs | 2.319,74 μs | 1.903,84 μs | 82,07% | :white_check_mark: | Complex query benchmark for DISTINCT projection paths. |
| Equal predicate | Active | 888,84 μs | N/A | - | - | - | Equality predicate benchmark over the seeded users table. |
| FOR JSON PATH projection | Active | 8,34 μs | N/A | - | - | - | Projection benchmark for FOR JSON PATH over the users table. |
| Greater-than-or-equal predicate | Active | 725,88 μs | N/A | - | - | - | Greater-than-or-equal predicate benchmark over the seeded users table. |
| Greater-than predicate | Active | 796,85 μs | N/A | - | - | - | Greater-than predicate benchmark over the seeded users table. |
| Group by HAVING | Active | 970,86 μs | 2.438,75 μs | 1.467,89 μs | 60,19% | :white_check_mark: | Complex query benchmark for GROUP BY ... HAVING. |
| Group by name having matrix | Active | 1.572,88 μs | N/A | - | - | - | Group users by Name with HAVING filtering. |
| Group by name initial matrix | Active | 3.823,88 μs | N/A | - | - | - | Group users by their initial letter and aggregate the counts. |
| Group by ordinal matrix | Active | 1.324,35 μs | N/A | - | - | - | Group users by ordinal position. |
| IN-list predicate | Active | 570,25 μs | N/A | - | - | - | IN-list predicate benchmark over the seeded users table. |
| Join cast null matrix | Active | 2.940,25 μs | N/A | - | - | - | Joined users-and-orders projection with casts and null handling. |
| Join cast text comparison matrix | Active | 3.711,80 μs | N/A | - | - | - | Joined users-and-orders projection with text casts and comparisons. |
| Join distinct case matrix | Active | 3.522,10 μs | N/A | - | - | - | Joined users-and-orders projection with DISTINCT counts and CASE expressions. |
| Join distinct HAVING matrix | Active | 3.385,13 μs | N/A | - | - | - | Joined users-and-orders projection with DISTINCT counts and HAVING filtering. |
| Join HAVING cast matrix | Active | 3.708,48 μs | N/A | - | - | - | Joined users-and-orders projection with HAVING filters and casts. |
| Join length numeric matrix | Active | 3.565,58 μs | N/A | - | - | - | Joined users-and-orders projection with text-length and numeric comparisons. |
| Join null aggregate matrix | Active | 3.089,33 μs | N/A | - | - | - | Joined users-and-orders projection with null-handling aggregates. |
| Join temporal matrix | Active | 2.332,18 μs | N/A | - | - | - | Joined temporal comparison matrix. |
| Join text case length matrix | Active | 3.472,88 μs | N/A | - | - | - | Joined users-and-orders projection with text-case, length, and aggregate comparisons. |
| Join typed expression matrix | Active | 3.264,80 μs | N/A | - | - | - | Joined users-and-orders projection with typed expressions and aggregates. |
| Join window aggregate temporal matrix | Active | 3.665,33 μs | N/A | - | - | - | Joined window, aggregate, and temporal matrix. |
| Join window matrix | Active | 1.841,45 μs | N/A | - | - | - | Joined window-function matrix. |
| Join window temporal matrix | Active | 2.609,90 μs | N/A | - | - | - | Joined window-function matrix with temporal comparisons. |
| Less-than-or-equal predicate | Active | 600,21 μs | N/A | - | - | - | Less-than-or-equal predicate benchmark over the seeded users table. |
| Less-than predicate | Active | 558,00 μs | N/A | - | - | - | Less-than predicate benchmark over the seeded users table. |
| LIKE predicate | Active | 915,18 μs | N/A | - | - | - | LIKE predicate benchmark over the seeded users table. |
| Merge basic | Deprecated | N/A | 34.814,44 μs | - | - | - | Provider-specific alias for the upsert path. |
| Merge insert then update | Active | N/A | N/A | - | - | - | Insert a row with merge and then update the same row with a second merge. |
| Multi-join aggregate | Active | 1.577,86 μs | 2.726,63 μs | 1.148,77 μs | 42,13% | :white_check_mark: | Complex query benchmark for repeated joins with aggregate cardinality. |
| Name pagination matrix | Active | 1.031,34 μs | N/A | - | - | - | Paginate a seeded users table ordered by Name. |
| Not equal predicate | Active | 836,44 μs | N/A | - | - | - | Not-equal predicate benchmark over the seeded users table. |
| NOT IN subquery NULL | Active | 59.164,88 μs | N/A | - | - | - | NOT IN subquery benchmark with a NULL branch. |
| NOT LIKE predicate | Active | 986,08 μs | N/A | - | - | - | NOT LIKE predicate benchmark over the seeded users table. |
| Order by Name descending matrix | Active | 785,99 μs | N/A | - | - | - | Order the seeded users table by Name in descending order. |
| Order by Name matrix | Active | 1.018,62 μs | N/A | - | - | - | Order the seeded users table by Name. |
| Order by ordinal matrix | Active | 635,19 μs | N/A | - | - | - | Order the seeded users table by ordinal position. |
| Outer apply projection | Active | 2.030,60 μs | 1.485,25 μs | -545,35 μs | -36,72% | :x: | Complex query benchmark using OUTER APPLY or LEFT LATERAL semantics. |
| Paged name projection | Active | 579,35 μs | 1.265,18 μs | 685,83 μs | 54,21% | :white_check_mark: | Complex query benchmark for ordered pagination across dialects. |
| Parse auto-dialect TOP/LIMIT/FETCH | Active | N/A | N/A | - | - | - | Parser benchmark for automatic pagination dialect adaptation. |
| Parse complex join | Active | N/A | N/A | - | - | - | Parser-focused benchmark for larger join trees and predicates. |
| Parse insert returning | Active | N/A | N/A | - | - | - | Parser benchmark for INSERT ... RETURNING flows. |
| Parse on conflict do update | Active | N/A | N/A | - | - | - | Parser benchmark for PostgreSQL/SQLite style UPSERT syntax handling. |
| Parse simple select | Active | N/A | N/A | - | - | - | Parser-focused benchmark to isolate simple SELECT parsing cost. |
| Partition pruning select | Active | 737,02 μs | 1.669,94 μs | 932,92 μs | 55,87% | :white_check_mark: | Backlog benchmark for partition-pruned read paths. |
| Pivot count | Active | 695,00 μs | 2.034,52 μs | 1.339,52 μs | 65,84% | :white_check_mark: | Backlog benchmark for PIVOT/UNPIVOT style transformation. |
| Relational composite | Active | 21.943,12 μs | N/A | - | - | - | Composite benchmark that chains the core relational query flows. |
| Returning insert | Active | N/A | 23.734,43 μs | - | - | - | MariaDB-specific INSERT RETURNING benchmark; other providers fall back to a plain insert path. |
| Returning update | Deprecated | N/A | 32.407,63 μs | - | - | - | Provider-specific alias for a plain update/readback path when RETURNING or OUTPUT is unavailable. |
| Apply projection | Active | 2.354,82 μs | N/A | - | - | - | Combined CROSS APPLY and OUTER APPLY projection benchmark. |
| Select BETWEEN LIKE ORDER BY | Active | 737,23 μs | 2.103,43 μs | 1.366,21 μs | 64,95% | :white_check_mark: | Combined predicate and ordering benchmark using BETWEEN, LIKE, and ORDER BY. |
| Select correlated count | Active | 1.822,23 μs | 2.410,80 μs | 588,57 μs | 24,41% | :white_check_mark: | Complex query benchmark using a correlated COUNT subquery in a predicate. |
| Select EXISTS predicate | Active | 1.017,88 μs | 2.106,70 μs | 1.088,82 μs | 51,68% | :white_check_mark: | Complex query benchmark using EXISTS with a correlated subquery. |
| Select IN subquery | Active | 1.098,88 μs | 1.944,34 μs | 845,46 μs | 43,48% | :white_check_mark: | Complex query benchmark using an IN sub-select predicate. |
| Select LEFT JOIN anti-join | Active | 876,13 μs | 1.310,98 μs | 434,85 μs | 33,17% | :white_check_mark: | Complex query benchmark using LEFT JOIN ... IS NULL anti-join semantics. |
| Select NOT EXISTS predicate | Active | 875,90 μs | 2.263,22 μs | 1.387,32 μs | 61,3% | :white_check_mark: | Complex query benchmark using NOT EXISTS with a correlated subquery. |
| Select NOT IN subquery | Active | 906,34 μs | 1.925,04 μs | 1.018,70 μs | 52,92% | :white_check_mark: | Complex query benchmark using a NOT IN sub-select predicate. |
| Range and pivot | Active | 2.456,70 μs | N/A | - | - | - | Combined range filtering and pivot-style aggregation benchmark. |
| Select scalar CASE matrix | Active | 2.571,66 μs | 2.165,23 μs | -406,43 μs | -18,77% | :x: | Complex query benchmark combining scalar subqueries and CASE expressions. |
| Select scalar subquery | Active | 1.025,92 μs | 1.829,70 μs | 803,78 μs | 43,93% | :white_check_mark: | Complex query benchmark using a scalar sub-select. |
| Scalar subquery CASE matrix | Active | 1.507,21 μs | N/A | - | - | - | Scalar subquery CASE matrix benchmark. |
| Window functions | Active | 1.156,82 μs | N/A | - | - | - | Combined row-number, lag, and lead benchmark. |
| STRING_SPLIT projection | Active | 7,42 μs | N/A | - | - | - | Projection benchmark for STRING_SPLIT over a user email column. |
| UNION ALL projection | Active | 804,33 μs | 2.540,60 μs | 1.736,28 μs | 68,34% | :white_check_mark: | Complex query benchmark for UNION ALL over compatible projections. |
| UNION projection | Active | 956,38 μs | 1.612,25 μs | 655,88 μs | 40,68% | :white_check_mark: | Complex query benchmark for UNION over compatible projections. |
| Upsert insert then update | Active | N/A | N/A | - | - | - | Insert a row with upsert and then update the same row with a second upsert. |
| Window FIRST_VALUE and LAST_VALUE | Active | 2.044,06 μs | 214,98 μs | -1.829,08 μs | -850,81% | :x: | Backlog benchmark for first/last value window functions. |
| Window LAG | Active | 757,98 μs | 1.477,36 μs | 719,38 μs | 48,69% | :white_check_mark: | Backlog benchmark for LAG/analytic window processing. |
| Window LEAD | Active | 805,48 μs | 2.789,20 μs | 1.983,73 μs | 71,12% | :white_check_mark: | Backlog benchmark for LEAD/analytic window processing. |
| Window NTH_VALUE | Active | 786,78 μs | 162,01 μs | -624,77 μs | -385,63% | :x: | Backlog benchmark for NTH_VALUE window function. |
| Window NTILE | Active | 1.455,02 μs | 186,12 μs | -1.268,90 μs | -681,76% | :x: | Backlog benchmark for NTILE distribution windows. |
| Window PERCENT_RANK and CUME_DIST | Active | 1.948,30 μs | 111,12 μs | -1.837,18 μs | -1653,33% | :x: | Backlog benchmark for percentile distribution windows. |
| Window RANK and DENSE_RANK | Active | 2.282,07 μs | 203,54 μs | -2.078,54 μs | -1021,19% | :x: | Backlog benchmark for ranking window functions. |
| Window ROW_NUMBER | Active | 934,26 μs | 2.380,60 μs | 1.446,34 μs | 60,76% | :white_check_mark: | Backlog benchmark for ROW_NUMBER window function. |
| **Batch** |  |  |  |  |  |  |  |
| Batch insert 10 | Active | 3.173,83 μs | 18.544,38 μs | 15.370,56 μs | 82,89% | :white_check_mark: | Multi-statement / runner-oriented batch insert scenario. |
| Batch insert 100 | Active | 14.306,64 μs | 25.543,93 μs | 11.237,29 μs | 43,99% | :white_check_mark: | Multi-statement / runner-oriented batch insert 100 scenario. |
| Batch mixed read/write | Active | 3.154,68 μs | 27.072,98 μs | 23.918,30 μs | 88,35% | :white_check_mark: | Mixed DML and query batch flow closer to real application scripts. |
| Batch non-query | Active | 2.971,15 μs | 32.333,64 μs | 29.362,49 μs | 90,81% | :white_check_mark: | Benchmark for pure non-query batch execution. |
| Batch reader multi-result | Active | 3.009,18 μs | 29.777,00 μs | 26.767,83 μs | 89,89% | :white_check_mark: | ExecuteReader and multi-result batch flow. |
| Batch row count in batch | Deprecated | 2.663,65 μs | N/A | - | - | - | Alias benchmark for the batched row-count flow. |
| Batch scalar | Active | 3.415,82 μs | 26.661,93 μs | 23.246,11 μs | 87,19% | :white_check_mark: | Multi-statement scalar pipeline benchmark. |
| Batch transaction control | Active | 3.412,47 μs | 26.606,58 μs | 23.194,11 μs | 87,17% | :white_check_mark: | Batch flow with BEGIN/COMMIT/ROLLBACK or equivalent transaction control. |
| Insert batch 10 | Active | 7.849,40 μs | 62.982,60 μs | 55.133,20 μs | 87,54% | :white_check_mark: | New benchmark for smaller batch size to complement InsertBatch100. |
| Insert batch 100 | Active | 25.330,00 μs | 645.122,65 μs | 619.792,65 μs | 96,07% | :white_check_mark: |  |
| Insert batch 100 parallel | Active | 34.128,20 μs | 571.521,02 μs | 537.392,82 μs | 94,03% | :white_check_mark: | Priority benchmark to measure concurrent batch insert throughput. |
| Parse multi-statement batch | Active | N/A | N/A | - | - | - | Parser benchmark for multi-statement scripts and batch splitting. |
| Row count in batch | Active | 2.220,98 μs | 20.527,30 μs | 18.306,33 μs | 89,18% | :white_check_mark: | Rowcount tracking across batch statements. |
| **Core** |  |  |  |  |  |  |  |
| All rows count | Active | 977,48 μs | N/A | - | - | - | Count the rows returned by a select over the seeded users table. |
| All rows snapshot | Active | 1.010,52 μs | N/A | - | - | - | Capture the ordered Name snapshot returned by a select over the seeded users table. |
| Check constraints invalid insert | Active | 2.269,10 μs | N/A | - | - | - | Attempt an insert that violates a CHECK constraint. |
| Check constraints invalid update | Active | 4.357,74 μs | N/A | - | - | - | Attempt an update that violates a CHECK constraint. |
| Check constraints valid insert | Active | 3.623,52 μs | N/A | - | - | - | Insert a row that satisfies the configured CHECK constraints. |
| Connection open | Active | 57,52 μs | 18.639,22 μs | 18.581,70 μs | 99,69% | :white_check_mark: |  |
| Delete by PK | Active | 5.801,44 μs | 34.553,05 μs | 28.751,61 μs | 83,21% | :white_check_mark: |  |
| Insert custom start id | Active | 3.675,23 μs | 28.159,68 μs | 24.484,46 μs | 86,95% | :white_check_mark: | Insert rows starting from a custom id. |
| Insert default columns | Active | 3.271,40 μs | N/A | - | - | - | Insert a row while omitting the default-backed columns. |
| Insert NOT NULL without default | Active | 963,83 μs | N/A | - | - | - | Attempt an insert that omits a required NOT NULL column. |
| Insert nullable columns | Active | 2.368,82 μs | N/A | - | - | - | Insert a row while omitting nullable columns. |
| Insert single row | Active | 2.633,25 μs | 22.916,40 μs | 20.283,15 μs | 88,51% | :white_check_mark: |  |
| Parameter date and currency matrix | Active | 2.413,32 μs | 15.814,54 μs | 13.401,22 μs | 84,74% | :white_check_mark: | Benchmark for typed parameter projection across date and currency values. |
| Parameter insert null round trip | Active | 4.771,43 μs | N/A | - | - | - | Benchmark for inserting nullable typed parameters and reading them back. |
| Parameter insert round trip | Active | 6.237,90 μs | N/A | - | - | - | Benchmark for inserting rows with typed parameters and reading them back. |
| Parameter insert single | Active | 2.613,55 μs | 19.114,03 μs | 16.500,48 μs | 86,33% | :white_check_mark: | Benchmark for binding parameters in a single-row INSERT. |
| Parameter projection | Active | 3.317,00 μs | 15.442,63 μs | 12.125,63 μs | 78,52% | :white_check_mark: | Benchmark for binding a broad set of parameter types in a scalar projection. |
| Parameter round trip matrix | Active | 4.021,25 μs | 22.089,88 μs | 18.068,63 μs | 81,8% | :white_check_mark: | Benchmark for a typed insert/select round trip over user columns. |
| Parameter select by id | Active | 730,76 μs | 1.580,40 μs | 849,64 μs | 53,76% | :white_check_mark: | Benchmark for a parameterized lookup by id over a seeded users table. |
| Parameter select by name | Active | 954,15 μs | 2.159,35 μs | 1.205,20 μs | 55,81% | :white_check_mark: | Benchmark for a parameterized lookup by name over a seeded users table. |
| Parameter type matrix | Active | 3.489,50 μs | 19.686,66 μs | 16.197,16 μs | 82,27% | :white_check_mark: | Benchmark for typed parameter projection across text, numeric, temporal, GUID, and binary values. |
| Parameter update/delete round trip | Active | 4.650,35 μs | N/A | - | - | - | Parameterized update and delete round trip over the users table. |
| Row count after insert | Active | 2.435,40 μs | 18.511,53 μs | 16.076,13 μs | 86,84% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-insert tracking. |
| Row count after select | Active | 744,10 μs | 1.885,89 μs | 1.141,79 μs | 60,54% | :white_check_mark: | FOUND_ROWS()/rowcount-style post-select tracking. |
| Row count after update | Active | 3.289,90 μs | 27.895,48 μs | 24.605,58 μs | 88,21% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-update tracking. |
| Select by PK | Active | 652,20 μs | 2.445,26 μs | 1.793,06 μs | 73,33% | :white_check_mark: |  |
| Select join | Active | 818,02 μs | 1.762,50 μs | 944,48 μs | 53,59% | :white_check_mark: |  |
| Join count | Active | 1.163,15 μs | N/A | - | - | - | Count the joined rows returned by the users and orders join. |
| Sequence CASE/WHERE matrix | Active | 2.253,20 μs | N/A | - | - | - | Evaluate sequence values inside CASE and WHERE predicates. |
| Sequence current value | Active | 886,43 μs | N/A | - | - | - | Read the current value from a database sequence after consumption. |
| Sequence expression filter | Active | 2.563,05 μs | N/A | - | - | - | Use a sequence expression inside a filtered query. |
| Sequence insert expression | Active | 4.891,83 μs | N/A | - | - | - | Insert rows using a sequence expression inside VALUES. |
| Sequence insert round-trip | Active | 4.180,42 μs | N/A | - | - | - | Insert rows using sequence-generated keys and read them back. |
| Sequence join aggregate | Active | 8.990,44 μs | N/A | - | - | - | Join sequence-driven rows and aggregate the results. |
| Sequence next value | Active | 634,38 μs | 18.248,00 μs | 17.613,63 μs | 96,52% | :white_check_mark: |  |
| Sequence select projection | Active | 540,65 μs | N/A | - | - | - | Project the next sequence value in a SELECT query. |
| Sequence temporal matrix | Active | 1.939,70 μs | N/A | - | - | - | Combine sequence values with temporal expressions. |
| Stored procedure call | Active | 463,88 μs | 6,30 μs | -457,58 μs | -7263,17% | :x: | Benchmark for calling a registered stored procedure in the mock runtime. |
| Typed field and function blend | Active | 18.782,10 μs | 44.306,93 μs | 25.524,83 μs | 57,61% | :white_check_mark: | Typed inserts followed by common scalar functions over numeric, text, and temporal columns. |
| Typed field calculation matrix | Active | 8.486,48 μs | 32.421,70 μs | 23.935,23 μs | 73,82% | :white_check_mark: | Large projection query over typed columns with casts, arithmetic, and predicates. |
| Typed field cast calculation matrix | Active | 7.730,18 μs | 32.647,08 μs | 24.916,90 μs | 76,32% | :white_check_mark: | Typed inserts followed by casts, arithmetic, and boolean-style calculations. |
| Typed field compound predicate matrix | Active | 3.860,67 μs | 27.076,03 μs | 23.215,36 μs | 85,74% | :white_check_mark: | Typed inserts followed by a compound predicate count over text and null checks. |
| Typed field function matrix | Active | 9.927,62 μs | 30.823,97 μs | 20.896,35 μs | 67,79% | :white_check_mark: | Large projection query over typed columns with common SQL functions. |
| Typed field null comparison matrix | Active | 7.774,65 μs | 41.986,48 μs | 34.211,83 μs | 81,48% | :white_check_mark: | Typed inserts followed by null-handling and comparison predicates. |
| Typed field predicate matrix | Active | 4.839,20 μs | 30.526,81 μs | 25.687,61 μs | 84,15% | :white_check_mark: | Typed inserts followed by LIKE, BETWEEN, and null predicates. |
| Typed field storage matrix | Active | 8.489,96 μs | 48.615,62 μs | 40.125,66 μs | 82,54% | :white_check_mark: | Insert and read back a wide typed column matrix with boundary values. |
| Typed field text case matrix | Active | 11.283,63 μs | 30.295,00 μs | 19.011,38 μs | 62,75% | :white_check_mark: | Typed inserts followed by case conversion, trimming, and text predicates. |
| Typed field text length matrix | Active | 5.851,08 μs | 34.286,46 μs | 28.435,39 μs | 82,93% | :white_check_mark: | Typed inserts followed by text length, trim, and comparison projections. |
| Update by PK | Active | 3.103,35 μs | 29.133,38 μs | 26.030,03 μs | 89,35% | :white_check_mark: |  |
| Update/delete round trip | Active | 4.392,30 μs | 41.705,95 μs | 37.313,65 μs | 89,47% | :white_check_mark: | Update one row and delete another row in a single benchmark flow. |
| Upsert | Active | 2.272,05 μs | 34.625,25 μs | 32.353,20 μs | 93,44% | :white_check_mark: |  |
| **Dialect** |  |  |  |  |  |  |  |
| APPROX_COUNT_DISTINCT | Active | 321,93 μs | N/A | - | - | - | Benchmark for APPROX_COUNT_DISTINCT. |
| Compression | Active | 237,60 μs | N/A | - | - | - | Benchmark for COMPRESS and DECOMPRESS. |
| DB2 alias math | Active | 8,30 μs | N/A | - | - | - | Benchmark for ABSVAL, MOD, TRUNC, and TRUNCATE. |
| Execute block SQLSTATE 23000 | Active | N/A | N/A | - | - | - | Firebird EXECUTE BLOCK benchmark that traps SQLSTATE 23000. |
| Firebird alias math | Active | 5,63 μs | N/A | - | - | - | Benchmark for ABSVAL, BIN, COSH, SINH, TANH, and TRUNC. |
| FORMAT | Active | 3,26 μs | N/A | - | - | - | Benchmark for FORMAT. |
| FORMATMESSAGE | Active | 4,35 μs | N/A | - | - | - | Benchmark for FORMATMESSAGE. |
| Greatest/least/mod | Active | 701,70 μs | N/A | - | - | - | Benchmark for GREATEST, LEAST, and MOD. |
| ISJSON | Active | 4,06 μs | N/A | - | - | - | Benchmark for ISJSON. |
| Math COT | Active | 410,05 μs | N/A | - | - | - | Benchmark for COT and related inverse-trigonometric math. |
| Math functions | Active | 2.312,40 μs | N/A | - | - | - | Benchmark for ABS, CEIL/CEILING, DEGREES, FLOOR, LN/LOG10, POWER, RADIANS, ROUND, SIGN, SQRT, and SQUARE. |
| Math LOG2 | Active | 4,83 μs | N/A | - | - | - | Benchmark for LOG2. |
| Math LOG base | Active | 320,20 μs | N/A | - | - | - | Benchmark for an explicit-base LOG function. |
| Math PI | Active | 440,88 μs | N/A | - | - | - | Benchmark for PI. |
| Math RAND | Active | 6,24 μs | N/A | - | - | - | Benchmark for RAND. |
| Math remainder | Active | 4,58 μs | N/A | - | - | - | Benchmark for REMAINDER or MOD-style math operations. |
| Math transcendental functions | Active | 1.508,20 μs | N/A | - | - | - | Benchmark for ACOS, ASIN, ATAN, ATAN2, COS, EXP, SIN, and TAN. |
| Math TRUNC | Active | 1,63 μs | N/A | - | - | - | Benchmark for TRUNC and optional scale variants. |
| MySQL utility math | Active | 6,78 μs | N/A | - | - | - | Benchmark for BIN, GREATEST, LEAST, LOG2, MOD, POW, and TRUNCATE. |
| Parse family | Active | 186,46 μs | N/A | - | - | - | Benchmark for PARSE, TRY_CONVERT, and TRY_PARSE. |
| Parse string aggregate within group | Active | N/A | N/A | - | - | - | Parser benchmark for ordered-set aggregate syntax. |
| Percentile aggregate functions | Active | 10,20 μs | N/A | - | - | - | Benchmark for PERCENTILE_CONT and PERCENTILE_DISC. |
| SCOPE_IDENTITY | Active | 277,75 μs | N/A | - | - | - | Benchmark for SCOPE_IDENTITY. |
| SOUNDEX | Active | 208,30 μs | N/A | - | - | - | Benchmark for SOUNDEX and DIFFERENCE. |
| SQL Server aggregate functions | Active | 234,90 μs | N/A | - | - | - | Benchmark for SQL Server aggregate scalar functions. |
| SQL Server context functions | Active | 173,43 μs | N/A | - | - | - | Benchmark for SQL Server context scalar functions. |
| SQL Server metadata functions | Active | 284,35 μs | N/A | - | - | - | Benchmark for SQL Server metadata scalar functions. |
| SQL Server session functions | Active | 147,93 μs | N/A | - | - | - | Benchmark for SQL Server session scalar functions. |
| SQL Server special functions | Active | 557,78 μs | N/A | - | - | - | Benchmark for SQL Server special scalar functions. |
| SQL Server system functions | Active | 313,36 μs | N/A | - | - | - | Benchmark for SQL Server system scalar functions. |
| SQL Server transaction state functions | Active | 219,76 μs | N/A | - | - | - | Benchmark for SQL Server transaction-state scalar functions. |
| String aggregate | Active | 618,10 μs | 1.901,63 μs | 1.283,53 μs | 67,5% | :white_check_mark: |  |
| String aggregate custom separator | Active | 762,70 μs | 13.486,65 μs | 12.723,95 μs | 94,34% | :white_check_mark: | Aggregate concatenation with custom separator benchmark. |
| String aggregate distinct | Active | 753,76 μs | 36.691,85 μs | 35.938,09 μs | 97,95% | :white_check_mark: | DISTINCT aggregate concatenation benchmark. |
| String aggregate group case matrix | Active | 1.345,65 μs | N/A | - | - | - | Grouped string aggregation matrix with CASE and COALESCE. |
| String aggregate large group | Active | 537,85 μs | 3.613,02 μs | 3.075,17 μs | 85,11% | :white_check_mark: | Large-group concatenation benchmark to stress aggregation engine. |
| String aggregate ordered | Active | 504,68 μs | 2.100,30 μs | 1.595,62 μs | 75,97% | :white_check_mark: | Ordered STRING_AGG / GROUP_CONCAT / LISTAGG benchmark. |
| String aggregate summary matrix | Active | 1.414,08 μs | N/A | - | - | - | Summary matrix combining ordered concatenation and row-count checks. |
| String aggregation group case matrix | Active | 1.599,53 μs | N/A | - | - | - | Alias benchmark for the grouped string aggregation matrix. |
| String aggregation summary matrix | Deprecated | 1.346,13 μs | N/A | - | - | - | Alias benchmark for the string aggregation summary matrix. |
| String aggregation variants | Active | 2.642,50 μs | N/A | - | - | - | Composite benchmark for the plain, ordered, distinct, custom-separator, and large-group string aggregation flows. |
| String basic functions | Active | 243,58 μs | N/A | - | - | - | Benchmark for LEN, LTRIM, RTRIM, and UNICODE. |
| STRING_ESCAPE | Active | 0,88 μs | N/A | - | - | - | Benchmark for STRING_ESCAPE. |
| SQL Server string metadata functions | Active | 295,02 μs | N/A | - | - | - | Benchmark for PARSENAME, QUOTENAME, and STR. |
| SQL Server string utility functions | Active | 237,82 μs | N/A | - | - | - | Benchmark for ASCII, CHARINDEX, BINARY_CHECKSUM, CHECKSUM, REPLICATE, REVERSE, SPACE, and STUFF. |
| TRANSLATE | Active | 4,54 μs | N/A | - | - | - | Benchmark for TRANSLATE. |
| **Json** |  |  |  |  |  |  |  |
| JSON each from array | Active | 507,82 μs | N/A | - | - | - | Read rows from json_each over a JSON array. |
| JSON each from object | Active | 423,68 μs | N/A | - | - | - | Read rows from json_each over a JSON object. |
| JSON insert cast | Active | 420,90 μs | 1.727,68 μs | 1.306,78 μs | 75,64% | :white_check_mark: | JSON insert/extract flow including type coercion and cast overhead. |
| JSON insert cast returns null | Active | 473,26 μs | N/A | - | - | - | Alias benchmark for the JSON insert/cast flow when the provider returns null. |
| JSON missing path read | Active | 542,88 μs | N/A | - | - | - | Path-oriented JSON extraction when the target path is absent. |
| JSON missing path returns null | Deprecated | 705,63 μs | N/A | - | - | - | Alias benchmark for a missing JSON path that returns null. |
| JSON_MODIFY replace | Active | 6,66 μs | N/A | - | - | - | Replace a nested JSON value with JSON_MODIFY. |
| JSON path read | Active | 615,60 μs | 2.380,48 μs | 1.764,88 μs | 74,14% | :white_check_mark: | Path-oriented JSON extraction with nested traversal. |
| JSON_QUERY root fragment | Active | 8,20 μs | N/A | - | - | - | Read a raw root fragment with JSON_QUERY. |
| JSON scalar read | Active | 521,08 μs | 1.817,73 μs | 1.296,65 μs | 71,33% | :white_check_mark: | JSON_VALUE / JSON_EXTRACT / operator-based scalar access. |
| JSON tree structure | Active | 5,13 μs | N/A | - | - | - | Read rows from json_tree over JSON. |
| JSON typed field matrix | Active | 5.359,35 μs | 27.135,28 μs | 21.775,93 μs | 80,25% | :white_check_mark: | Large projection query over JSON profile columns and typed fields. |
| OPENJSON array | Active | 5,16 μs | N/A | - | - | - | Read rows from OPENJSON over a JSON array. |
| Parse JSON extract | Active | N/A | N/A | - | - | - | Parser benchmark for JSON path extraction expressions. |
| **Setup** |  |  |  |  |  |  |  |
| Create schema | Active | 815,92 μs | 14.142,86 μs | 13.326,94 μs | 94,23% | :white_check_mark: |  |
| Create table | Active | 854,75 μs | 15.032,24 μs | 14.177,49 μs | 94,31% | :white_check_mark: | Create the benchmark users table. |
| Create table with FK | Active | 1.771,28 μs | 36.288,04 μs | 34.516,76 μs | 95,12% | :white_check_mark: | Create the benchmark users and orders tables with a foreign-key relationship. |
| Create table with FK insert | Active | 2.202,82 μs | 40.415,40 μs | 38.212,58 μs | 94,55% | :white_check_mark: | Create the foreign-key tables and insert a referenced row. |
| Drop table | Active | 1.103,48 μs | 12.134,33 μs | 11.030,85 μs | 90,91% | :white_check_mark: | Drop the benchmark users table created by the DDL workflow. |
| Insert in table with FK | Deprecated | 1.591,33 μs | N/A | - | - | - | Alias benchmark for the foreign-key table insert flow. |
| **Temporal** |  |  |  |  |  |  |  |
| Date scalar | Active | 143,80 μs | 1.777,03 μs | 1.633,23 μs | 91,91% | :white_check_mark: |  |
| Scalar temporal matrix | Active | 1.164,35 μs | N/A | - | - | - | Composite benchmark for date scalar, current timestamp, DATEADD, and current-time predicate/order flows. |
| Temporal arithmetic matrix | Active | 6.352,63 μs | 30.207,03 μs | 23.854,40 μs | 78,97% | :white_check_mark: | Large projection query over temporal arithmetic and fallback logic. |
| Temporal comparison matrix | Active | 4.435,20 μs | 27.322,02 μs | 22.886,82 μs | 83,77% | :white_check_mark: | Large projection query over temporal comparisons and fallback logic. |
| Temporal current timestamp | Active | 149,12 μs | 2.308,63 μs | 2.159,51 μs | 93,54% | :white_check_mark: | CURRENT_TIMESTAMP / NOW / GETDATE / SYSTIMESTAMP benchmark. |
| Temporal DATEADD | Active | 518,16 μs | 1.788,90 μs | 1.270,74 μs | 71,03% | :white_check_mark: | DATEADD / DATE_ADD / TIMESTAMPADD cross-dialect benchmark. |
| Temporal DATEDIFF_BIG | Active | 6,38 μs | N/A | - | - | - | DATEDIFF_BIG benchmark for large-span differences. |
| Temporal DATETRUNC | Active | 6,60 μs | N/A | - | - | - | DATETRUNC benchmark for SQL Server-compatible providers. |
| Temporal EOMONTH | Active | 5,30 μs | N/A | - | - | - | EOMONTH benchmark for month-end calculation. |
| Temporal field matrix | Active | 5.993,28 μs | 30.943,12 μs | 24.949,85 μs | 80,63% | :white_check_mark: | Large projection query over temporal columns and typed fields. |
| Temporal FROMPARTS | Active | 5,96 μs | N/A | - | - | - | DATEFROMPARTS, DATETIMEFROMPARTS, and related constructor benchmark. |
| Temporal NOW in ORDER BY | Active | 496,00 μs | 1.833,38 μs | 1.337,38 μs | 72,95% | :white_check_mark: | Sort/order benchmark involving current time expressions. |
| Temporal NOW in WHERE | Active | 197,42 μs | 1.406,43 μs | 1.209,00 μs | 85,96% | :white_check_mark: | Predicate evaluation with current time function. |
| Temporal time zone offset | Active | 5,56 μs | N/A | - | - | - | DATEPART, DATENAME, TODATETIMEOFFSET, and SWITCHOFFSET benchmark. |
| **Transactions** |  |  |  |  |  |  |  |
| Nested savepoint flow | Active | 2.976,57 μs | 29.531,98 μs | 26.555,41 μs | 89,92% | :white_check_mark: | Benchmark for nested savepoint orchestration in realistic transactional flows. |
| Parameter transaction commit | Active | 5.166,94 μs | 30.255,37 μs | 25.088,43 μs | 82,92% | :white_check_mark: | Commit typed parameter inserts inside a transaction. |
| Parameter transaction rollback | Active | 2.572,06 μs | 24.228,75 μs | 21.656,69 μs | 89,38% | :white_check_mark: | Roll back typed parameter inserts inside a transaction. |
| Release savepoint | Active | 91,65 μs | 3.539,20 μs | 3.447,55 μs | 97,41% | :white_check_mark: | Benchmark for RELEASE SAVEPOINT handling. |
| Rollback to savepoint | Active | 2.130,73 μs | 23.116,17 μs | 20.985,45 μs | 90,78% | :white_check_mark: | Benchmark for rollback-to-savepoint and snapshot restoration. |
| Savepoint create | Active | 70,32 μs | 2.782,20 μs | 2.711,88 μs | 97,47% | :white_check_mark: | Benchmark for SAVEPOINT creation cost and transaction state tracking. |
| Transactional update/delete commit | Active | 3.296,37 μs | 36.108,38 μs | 32.812,00 μs | 90,87% | :white_check_mark: | Commit an update/delete workflow inside one transaction. |
| Transaction commit | Active | 2.552,28 μs | 16.681,28 μs | 14.129,00 μs | 84,7% | :white_check_mark: |  |
| Transaction rollback | Active | 1.981,96 μs | 18.426,08 μs | 16.444,12 μs | 89,24% | :white_check_mark: |  |

Source files:
- ./../../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Npgsql_DbSqlLikeMem_Benchmarks-report.html
- ./../../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Npgsql_Testcontainers_Benchmarks-report.html

## SQLite

| Feature | Status | DbSqlLikeMem | Native | Diff | Percent | Result | Description |
|---|:---:|---:|---:|---:|---:|:---:|:---:|
| **AdvancedQuery** |  |  |  |  |  |  |  |
| Apply temporal composite | Active | 1.943,03 μs | 467,46 μs | -1.475,57 μs | -315,66% | :x: | Composite benchmark that combines CROSS APPLY, OUTER APPLY, and temporal joins. |
| Apply window temporal composite | Active | 2.062,00 μs | 392,26 μs | -1.669,74 μs | -425,67% | :x: | Composite benchmark that combines CROSS APPLY, OUTER APPLY, and window-temporal joins. |
| Batch returning insert | Deprecated | N/A | N/A | - | - | - | Alias benchmark for the batch insert returning flow. |
| BETWEEN predicate | Active | 427,18 μs | 106,84 μs | -320,34 μs | -299,83% | :x: | BETWEEN predicate benchmark over the seeded users table. |
| Cross apply projection | Active | 1.232,30 μs | 182,15 μs | -1.050,15 μs | -576,53% | :x: | Complex query benchmark using CROSS APPLY or LATERAL semantics. |
| CTE materialized hint | Active | 452,59 μs | 112,96 μs | -339,63 μs | -300,66% | :x: | CTE query that uses a MATERIALIZED hint when the provider supports it. |
| CTE simple | Active | 432,06 μs | 178,27 μs | -253,79 μs | -142,36% | :x: | Backlog benchmark for common table expressions. |
| Distinct LIKE order by ordinal matrix | Active | 605,86 μs | 162,88 μs | -442,98 μs | -271,97% | :x: | DISTINCT projection with a text filter ordered by ordinal position. |
| Distinct ON projection | Active | 6,26 μs | 5,53 μs | -0,73 μs | -13,3% | :x: | DISTINCT ON projection over users and orders. |
| Distinct order by ordinal matrix | Active | 377,53 μs | 206,88 μs | -170,65 μs | -82,49% | :x: | DISTINCT projection ordered by ordinal position. |
| Distinct projection | Active | 346,40 μs | 143,80 μs | -202,60 μs | -140,89% | :x: | Complex query benchmark for DISTINCT projection paths. |
| Equal predicate | Active | 641,26 μs | 136,82 μs | -504,44 μs | -368,69% | :x: | Equality predicate benchmark over the seeded users table. |
| FOR JSON PATH projection | Active | 5,34 μs | 8,30 μs | 2,96 μs | 35,66% | :white_check_mark: | Projection benchmark for FOR JSON PATH over the users table. |
| Greater-than-or-equal predicate | Active | 500,28 μs | 156,11 μs | -344,17 μs | -220,47% | :x: | Greater-than-or-equal predicate benchmark over the seeded users table. |
| Greater-than predicate | Active | 1.121,06 μs | 150,40 μs | -970,66 μs | -645,39% | :x: | Greater-than predicate benchmark over the seeded users table. |
| Group by HAVING | Active | 943,90 μs | 144,22 μs | -799,68 μs | -554,49% | :x: | Complex query benchmark for GROUP BY ... HAVING. |
| Group by name having matrix | Active | 600,38 μs | 195,12 μs | -405,26 μs | -207,7% | :x: | Group users by Name with HAVING filtering. |
| Group by name initial matrix | Active | 3.370,78 μs | 296,43 μs | -3.074,35 μs | -1037,13% | :x: | Group users by their initial letter and aggregate the counts. |
| Group by ordinal matrix | Active | 1.035,22 μs | 291,47 μs | -743,75 μs | -255,17% | :x: | Group users by ordinal position. |
| IN-list predicate | Active | 393,95 μs | 108,28 μs | -285,67 μs | -263,83% | :x: | IN-list predicate benchmark over the seeded users table. |
| Join cast null matrix | Active | 2.156,21 μs | 502,18 μs | -1.654,04 μs | -329,37% | :x: | Joined users-and-orders projection with casts and null handling. |
| Join cast text comparison matrix | Active | 2.426,10 μs | 456,43 μs | -1.969,68 μs | -431,54% | :x: | Joined users-and-orders projection with text casts and comparisons. |
| Join distinct case matrix | Active | 1.326,48 μs | 292,75 μs | -1.033,72 μs | -353,11% | :x: | Joined users-and-orders projection with DISTINCT counts and CASE expressions. |
| Join distinct HAVING matrix | Active | 2.474,51 μs | 273,56 μs | -2.200,95 μs | -804,56% | :x: | Joined users-and-orders projection with DISTINCT counts and HAVING filtering. |
| Join HAVING cast matrix | Active | 2.882,86 μs | 397,26 μs | -2.485,60 μs | -625,69% | :x: | Joined users-and-orders projection with HAVING filters and casts. |
| Join length numeric matrix | Active | 2.273,10 μs | 584,60 μs | -1.688,50 μs | -288,83% | :x: | Joined users-and-orders projection with text-length and numeric comparisons. |
| Join null aggregate matrix | Active | 2.361,23 μs | 361,56 μs | -1.999,67 μs | -553,07% | :x: | Joined users-and-orders projection with null-handling aggregates. |
| Join temporal matrix | Active | 2.263,35 μs | 355,85 μs | -1.907,50 μs | -536,04% | :x: | Joined temporal comparison matrix. |
| Join text case length matrix | Active | 2.417,40 μs | 405,63 μs | -2.011,78 μs | -495,97% | :x: | Joined users-and-orders projection with text-case, length, and aggregate comparisons. |
| Join typed expression matrix | Active | 3.278,70 μs | 337,66 μs | -2.941,04 μs | -871,01% | :x: | Joined users-and-orders projection with typed expressions and aggregates. |
| Join window aggregate temporal matrix | Active | 2.991,48 μs | 531,44 μs | -2.460,04 μs | -462,9% | :x: | Joined window, aggregate, and temporal matrix. |
| Join window matrix | Active | 1.233,63 μs | 338,34 μs | -895,29 μs | -264,61% | :x: | Joined window-function matrix. |
| Join window temporal matrix | Active | 2.258,48 μs | 416,76 μs | -1.841,72 μs | -441,91% | :x: | Joined window-function matrix with temporal comparisons. |
| Less-than-or-equal predicate | Active | 775,60 μs | 306,98 μs | -468,62 μs | -152,65% | :x: | Less-than-or-equal predicate benchmark over the seeded users table. |
| Less-than predicate | Active | 798,08 μs | 184,15 μs | -613,93 μs | -333,39% | :x: | Less-than predicate benchmark over the seeded users table. |
| LIKE predicate | Active | 411,47 μs | 103,92 μs | -307,55 μs | -295,95% | :x: | LIKE predicate benchmark over the seeded users table. |
| Merge basic | Deprecated | N/A | N/A | - | - | - | Provider-specific alias for the upsert path. |
| Merge insert then update | Active | N/A | N/A | - | - | - | Insert a row with merge and then update the same row with a second merge. |
| Multi-join aggregate | Active | 1.050,47 μs | 239,94 μs | -810,53 μs | -337,81% | :x: | Complex query benchmark for repeated joins with aggregate cardinality. |
| Name pagination matrix | Active | 845,00 μs | 292,04 μs | -552,96 μs | -189,34% | :x: | Paginate a seeded users table ordered by Name. |
| Not equal predicate | Active | 582,27 μs | 113,10 μs | -469,17 μs | -414,83% | :x: | Not-equal predicate benchmark over the seeded users table. |
| NOT IN subquery NULL | Active | 67.935,38 μs | 223,94 μs | -67.711,44 μs | -30236,42% | :x: | NOT IN subquery benchmark with a NULL branch. |
| NOT LIKE predicate | Active | 492,44 μs | 92,43 μs | -400,02 μs | -432,8% | :x: | NOT LIKE predicate benchmark over the seeded users table. |
| Order by Name descending matrix | Active | 460,68 μs | 108,06 μs | -352,62 μs | -326,31% | :x: | Order the seeded users table by Name in descending order. |
| Order by Name matrix | Active | 602,46 μs | 140,68 μs | -461,78 μs | -328,25% | :x: | Order the seeded users table by Name. |
| Order by ordinal matrix | Active | 517,14 μs | 166,02 μs | -351,12 μs | -211,49% | :x: | Order the seeded users table by ordinal position. |
| Outer apply projection | Active | 250,18 μs | 281,42 μs | 31,24 μs | 11,1% | :white_check_mark: | Complex query benchmark using OUTER APPLY or LEFT LATERAL semantics. |
| Paged name projection | Active | 502,45 μs | 248,40 μs | -254,05 μs | -102,27% | :x: | Complex query benchmark for ordered pagination across dialects. |
| Parse auto-dialect TOP/LIMIT/FETCH | Active | N/A | N/A | - | - | - | Parser benchmark for automatic pagination dialect adaptation. |
| Parse complex join | Active | N/A | N/A | - | - | - | Parser-focused benchmark for larger join trees and predicates. |
| Parse insert returning | Active | N/A | N/A | - | - | - | Parser benchmark for INSERT ... RETURNING flows. |
| Parse on conflict do update | Active | N/A | N/A | - | - | - | Parser benchmark for PostgreSQL/SQLite style UPSERT syntax handling. |
| Parse simple select | Active | N/A | N/A | - | - | - | Parser-focused benchmark to isolate simple SELECT parsing cost. |
| Partition pruning select | Active | 466,50 μs | 139,50 μs | -327,00 μs | -234,41% | :x: | Backlog benchmark for partition-pruned read paths. |
| Pivot count | Active | 528,30 μs | 244,27 μs | -284,03 μs | -116,28% | :x: | Backlog benchmark for PIVOT/UNPIVOT style transformation. |
| Relational composite | Active | 13.678,88 μs | 1.212,97 μs | -12.465,90 μs | -1027,71% | :x: | Composite benchmark that chains the core relational query flows. |
| Returning insert | Active | N/A | N/A | - | - | - | MariaDB-specific INSERT RETURNING benchmark; other providers fall back to a plain insert path. |
| Returning update | Deprecated | N/A | N/A | - | - | - | Provider-specific alias for a plain update/readback path when RETURNING or OUTPUT is unavailable. |
| Apply projection | Active | 2.322,12 μs | 448,88 μs | -1.873,25 μs | -417,32% | :x: | Combined CROSS APPLY and OUTER APPLY projection benchmark. |
| Select BETWEEN LIKE ORDER BY | Active | 527,30 μs | 128,24 μs | -399,06 μs | -311,18% | :x: | Combined predicate and ordering benchmark using BETWEEN, LIKE, and ORDER BY. |
| Select correlated count | Active | 1.558,34 μs | 191,23 μs | -1.367,12 μs | -714,92% | :x: | Complex query benchmark using a correlated COUNT subquery in a predicate. |
| Select EXISTS predicate | Active | 733,35 μs | 184,38 μs | -548,98 μs | -297,75% | :x: | Complex query benchmark using EXISTS with a correlated subquery. |
| Select IN subquery | Active | 1.038,70 μs | 185,10 μs | -853,60 μs | -461,16% | :x: | Complex query benchmark using an IN sub-select predicate. |
| Select LEFT JOIN anti-join | Active | 899,24 μs | 152,14 μs | -747,10 μs | -491,06% | :x: | Complex query benchmark using LEFT JOIN ... IS NULL anti-join semantics. |
| Select NOT EXISTS predicate | Active | 861,66 μs | 171,06 μs | -690,60 μs | -403,72% | :x: | Complex query benchmark using NOT EXISTS with a correlated subquery. |
| Select NOT IN subquery | Active | 953,94 μs | 149,99 μs | -803,95 μs | -536% | :x: | Complex query benchmark using a NOT IN sub-select predicate. |
| Range and pivot | Active | 2.880,05 μs | 384,07 μs | -2.495,98 μs | -649,88% | :x: | Combined range filtering and pivot-style aggregation benchmark. |
| Select scalar CASE matrix | Active | 1.975,13 μs | 280,20 μs | -1.694,93 μs | -604,9% | :x: | Complex query benchmark combining scalar subqueries and CASE expressions. |
| Select scalar subquery | Active | 619,88 μs | 102,62 μs | -517,26 μs | -504,05% | :x: | Complex query benchmark using a scalar sub-select. |
| Scalar subquery CASE matrix | Active | 1.722,55 μs | 277,01 μs | -1.445,54 μs | -521,84% | :x: | Scalar subquery CASE matrix benchmark. |
| Window functions | Active | 1.432,03 μs | 611,45 μs | -820,58 μs | -134,2% | :x: | Combined row-number, lag, and lead benchmark. |
| STRING_SPLIT projection | Active | 6,03 μs | 4,36 μs | -1,67 μs | -38,3% | :x: | Projection benchmark for STRING_SPLIT over a user email column. |
| UNION ALL projection | Active | 819,65 μs | 117,54 μs | -702,11 μs | -597,34% | :x: | Complex query benchmark for UNION ALL over compatible projections. |
| UNION projection | Active | 726,93 μs | 203,91 μs | -523,02 μs | -256,49% | :x: | Complex query benchmark for UNION over compatible projections. |
| Upsert insert then update | Active | N/A | N/A | - | - | - | Insert a row with upsert and then update the same row with a second upsert. |
| Window FIRST_VALUE and LAST_VALUE | Active | 701,65 μs | 236,42 μs | -465,23 μs | -196,78% | :x: | Backlog benchmark for first/last value window functions. |
| Window LAG | Active | 702,00 μs | 168,63 μs | -533,37 μs | -316,3% | :x: | Backlog benchmark for LAG/analytic window processing. |
| Window LEAD | Active | 498,03 μs | 201,23 μs | -296,80 μs | -147,5% | :x: | Backlog benchmark for LEAD/analytic window processing. |
| Window NTH_VALUE | Active | 675,90 μs | 120,20 μs | -555,70 μs | -462,31% | :x: | Backlog benchmark for NTH_VALUE window function. |
| Window NTILE | Active | 663,53 μs | 177,81 μs | -485,72 μs | -273,17% | :x: | Backlog benchmark for NTILE distribution windows. |
| Window PERCENT_RANK and CUME_DIST | Active | 1.351,65 μs | 272,48 μs | -1.079,17 μs | -396,05% | :x: | Backlog benchmark for percentile distribution windows. |
| Window RANK and DENSE_RANK | Active | 1.646,85 μs | 768,50 μs | -878,35 μs | -114,29% | :x: | Backlog benchmark for ranking window functions. |
| Window ROW_NUMBER | Active | 473,75 μs | 181,32 μs | -292,43 μs | -161,28% | :x: | Backlog benchmark for ROW_NUMBER window function. |
| **Batch** |  |  |  |  |  |  |  |
| Batch insert 10 | Active | 2.066,70 μs | 396,18 μs | -1.670,53 μs | -421,66% | :x: | Multi-statement / runner-oriented batch insert scenario. |
| Batch insert 100 | Active | 12.715,80 μs | 1.029,93 μs | -11.685,88 μs | -1134,63% | :x: | Multi-statement / runner-oriented batch insert 100 scenario. |
| Batch mixed read/write | Active | 2.078,86 μs | 472,06 μs | -1.606,80 μs | -340,38% | :x: | Mixed DML and query batch flow closer to real application scripts. |
| Batch non-query | Active | 2.004,28 μs | 404,34 μs | -1.599,94 μs | -395,69% | :x: | Benchmark for pure non-query batch execution. |
| Batch reader multi-result | Active | 2.559,57 μs | 477,60 μs | -2.081,98 μs | -435,92% | :x: | ExecuteReader and multi-result batch flow. |
| Batch row count in batch | Deprecated | 1.633,33 μs | 440,36 μs | -1.192,97 μs | -270,91% | :x: | Alias benchmark for the batched row-count flow. |
| Batch scalar | Active | 2.156,28 μs | 524,68 μs | -1.631,60 μs | -310,97% | :x: | Multi-statement scalar pipeline benchmark. |
| Batch transaction control | Active | 2.204,29 μs | 465,08 μs | -1.739,21 μs | -373,96% | :x: | Batch flow with BEGIN/COMMIT/ROLLBACK or equivalent transaction control. |
| Insert batch 10 | Active | 3.684,76 μs | 631,08 μs | -3.053,69 μs | -483,89% | :x: | New benchmark for smaller batch size to complement InsertBatch100. |
| Insert batch 100 | Active | 23.832,80 μs | 2.134,46 μs | -21.698,34 μs | -1016,57% | :x: |  |
| Insert batch 100 parallel | Active | 29.626,05 μs | 5.567,36 μs | -24.058,69 μs | -432,14% | :x: | Priority benchmark to measure concurrent batch insert throughput. |
| Parse multi-statement batch | Active | N/A | N/A | - | - | - | Parser benchmark for multi-statement scripts and batch splitting. |
| Row count in batch | Active | 1.707,30 μs | 436,65 μs | -1.270,65 μs | -291% | :x: | Rowcount tracking across batch statements. |
| **Core** |  |  |  |  |  |  |  |
| All rows count | Active | 604,83 μs | 166,62 μs | -438,21 μs | -263% | :x: | Count the rows returned by a select over the seeded users table. |
| All rows snapshot | Active | 689,80 μs | 207,97 μs | -481,83 μs | -231,68% | :x: | Capture the ordered Name snapshot returned by a select over the seeded users table. |
| Check constraints invalid insert | Active | 1.698,83 μs | 827,20 μs | -871,63 μs | -105,37% | :x: | Attempt an insert that violates a CHECK constraint. |
| Check constraints invalid update | Active | 2.709,40 μs | 993,44 μs | -1.715,96 μs | -172,73% | :x: | Attempt an update that violates a CHECK constraint. |
| Check constraints valid insert | Active | 2.113,98 μs | 763,76 μs | -1.350,22 μs | -176,79% | :x: | Insert a row that satisfies the configured CHECK constraints. |
| Connection open | Active | 47,52 μs | 100,14 μs | 52,62 μs | 52,55% | :white_check_mark: |  |
| Delete by PK | Active | 2.152,32 μs | 508,32 μs | -1.644,01 μs | -323,42% | :x: |  |
| Insert custom start id | Active | 3.246,05 μs | 461,49 μs | -2.784,56 μs | -603,38% | :x: | Insert rows starting from a custom id. |
| Insert default columns | Active | 2.282,28 μs | 689,75 μs | -1.592,53 μs | -230,88% | :x: | Insert a row while omitting the default-backed columns. |
| Insert NOT NULL without default | Active | 960,73 μs | 503,18 μs | -457,55 μs | -90,93% | :x: | Attempt an insert that omits a required NOT NULL column. |
| Insert nullable columns | Active | 1.622,18 μs | 589,62 μs | -1.032,55 μs | -175,12% | :x: | Insert a row while omitting nullable columns. |
| Insert single row | Active | 1.936,90 μs | 426,33 μs | -1.510,58 μs | -354,32% | :x: |  |
| Parameter date and currency matrix | Active | 1.490,78 μs | 747,78 μs | -743,00 μs | -99,36% | :x: | Benchmark for typed parameter projection across date and currency values. |
| Parameter insert null round trip | Active | 3.077,25 μs | 788,92 μs | -2.288,33 μs | -290,06% | :x: | Benchmark for inserting nullable typed parameters and reading them back. |
| Parameter insert round trip | Active | 4.212,12 μs | 1.268,49 μs | -2.943,63 μs | -232,06% | :x: | Benchmark for inserting rows with typed parameters and reading them back. |
| Parameter insert single | Active | 2.087,49 μs | 820,78 μs | -1.266,71 μs | -154,33% | :x: | Benchmark for binding parameters in a single-row INSERT. |
| Parameter projection | Active | 1.923,17 μs | 729,50 μs | -1.193,67 μs | -163,63% | :x: | Benchmark for binding a broad set of parameter types in a scalar projection. |
| Parameter round trip matrix | Active | 2.575,85 μs | 875,30 μs | -1.700,55 μs | -194,28% | :x: | Benchmark for a typed insert/select round trip over user columns. |
| Parameter select by id | Active | 708,45 μs | 160,07 μs | -548,38 μs | -342,59% | :x: | Benchmark for a parameterized lookup by id over a seeded users table. |
| Parameter select by name | Active | 583,10 μs | 135,28 μs | -447,82 μs | -331,03% | :x: | Benchmark for a parameterized lookup by name over a seeded users table. |
| Parameter type matrix | Active | 2.223,15 μs | 741,05 μs | -1.482,10 μs | -200% | :x: | Benchmark for typed parameter projection across text, numeric, temporal, GUID, and binary values. |
| Parameter update/delete round trip | Active | 2.176,28 μs | 522,20 μs | -1.654,08 μs | -316,75% | :x: | Parameterized update and delete round trip over the users table. |
| Row count after insert | Active | 1.227,13 μs | 348,26 μs | -878,87 μs | -252,36% | :x: | ROWCOUNT/ROW_COUNT/CHANGES style post-insert tracking. |
| Row count after select | Active | 217,32 μs | 116,50 μs | -100,82 μs | -86,54% | :x: | FOUND_ROWS()/rowcount-style post-select tracking. |
| Row count after update | Active | 1.661,80 μs | 450,04 μs | -1.211,76 μs | -269,26% | :x: | ROWCOUNT/ROW_COUNT/CHANGES style post-update tracking. |
| Select by PK | Active | 394,40 μs | 129,10 μs | -265,30 μs | -205,5% | :x: |  |
| Select join | Active | 631,32 μs | 68,15 μs | -563,17 μs | -826,37% | :x: |  |
| Join count | Active | 703,50 μs | 105,50 μs | -598,00 μs | -566,82% | :x: | Count the joined rows returned by the users and orders join. |
| Sequence CASE/WHERE matrix | Active | pending | pending | - | - | - | Evaluate sequence values inside CASE and WHERE predicates. |
| Sequence current value | Active | pending | pending | - | - | - | Read the current value from a database sequence after consumption. |
| Sequence expression filter | Active | pending | pending | - | - | - | Use a sequence expression inside a filtered query. |
| Sequence insert expression | Active | pending | pending | - | - | - | Insert rows using a sequence expression inside VALUES. |
| Sequence insert round-trip | Active | pending | pending | - | - | - | Insert rows using sequence-generated keys and read them back. |
| Sequence join aggregate | Active | pending | pending | - | - | - | Join sequence-driven rows and aggregate the results. |
| Sequence next value | Active | pending | pending | - | - | - |  |
| Sequence select projection | Active | pending | pending | - | - | - | Project the next sequence value in a SELECT query. |
| Sequence temporal matrix | Active | pending | pending | - | - | - | Combine sequence values with temporal expressions. |
| Stored procedure call | Active | 497,04 μs | 4,76 μs | -492,28 μs | -10342,02% | :x: | Benchmark for calling a registered stored procedure in the mock runtime. |
| Typed field and function blend | Active | 11.866,82 μs | 612,01 μs | -11.254,81 μs | -1838,99% | :x: | Typed inserts followed by common scalar functions over numeric, text, and temporal columns. |
| Typed field calculation matrix | Active | 4.214,08 μs | 618,66 μs | -3.595,42 μs | -581,16% | :x: | Large projection query over typed columns with casts, arithmetic, and predicates. |
| Typed field cast calculation matrix | Active | 4.911,33 μs | 600,17 μs | -4.311,15 μs | -718,32% | :x: | Typed inserts followed by casts, arithmetic, and boolean-style calculations. |
| Typed field compound predicate matrix | Active | 2.119,66 μs | 425,62 μs | -1.694,04 μs | -398,02% | :x: | Typed inserts followed by a compound predicate count over text and null checks. |
| Typed field function matrix | Active | 4.364,95 μs | 617,75 μs | -3.747,20 μs | -606,59% | :x: | Large projection query over typed columns with common SQL functions. |
| Typed field null comparison matrix | Active | 5.881,33 μs | 577,30 μs | -5.304,03 μs | -918,76% | :x: | Typed inserts followed by null-handling and comparison predicates. |
| Typed field predicate matrix | Active | 3.683,85 μs | 688,57 μs | -2.995,28 μs | -435% | :x: | Typed inserts followed by LIKE, BETWEEN, and null predicates. |
| Typed field storage matrix | Active | 5.937,45 μs | 1.887,88 μs | -4.049,58 μs | -214,5% | :x: | Insert and read back a wide typed column matrix with boundary values. |
| Typed field text case matrix | Active | 5.430,05 μs | 733,90 μs | -4.696,15 μs | -639,89% | :x: | Typed inserts followed by case conversion, trimming, and text predicates. |
| Typed field text length matrix | Active | 6.534,75 μs | 535,92 μs | -5.998,83 μs | -1119,34% | :x: | Typed inserts followed by text length, trim, and comparison projections. |
| Update by PK | Active | 2.476,35 μs | 461,66 μs | -2.014,69 μs | -436,4% | :x: |  |
| Update/delete round trip | Active | 2.650,65 μs | 527,04 μs | -2.123,61 μs | -402,93% | :x: | Update one row and delete another row in a single benchmark flow. |
| Upsert | Active | 2.710,90 μs | 370,78 μs | -2.340,12 μs | -631,13% | :x: |  |
| **Dialect** |  |  |  |  |  |  |  |
| APPROX_COUNT_DISTINCT | Active | 453,05 μs | 630,14 μs | 177,09 μs | 28,1% | :white_check_mark: | Benchmark for APPROX_COUNT_DISTINCT. |
| Compression | Active | 222,30 μs | 154,73 μs | -67,58 μs | -43,67% | :x: | Benchmark for COMPRESS and DECOMPRESS. |
| DB2 alias math | Active | 5,41 μs | 3,94 μs | -1,47 μs | -37,31% | :x: | Benchmark for ABSVAL, MOD, TRUNC, and TRUNCATE. |
| Execute block SQLSTATE 23000 | Active | N/A | N/A | - | - | - | Firebird EXECUTE BLOCK benchmark that traps SQLSTATE 23000. |
| Firebird alias math | Active | 6,34 μs | 4,56 μs | -1,78 μs | -39,04% | :x: | Benchmark for ABSVAL, BIN, COSH, SINH, TANH, and TRUNC. |
| FORMAT | Active | 5,10 μs | 4,42 μs | -0,68 μs | -15,38% | :x: | Benchmark for FORMAT. |
| FORMATMESSAGE | Active | 6,05 μs | 6,54 μs | 0,49 μs | 7,49% | :white_check_mark: | Benchmark for FORMATMESSAGE. |
| Greatest/least/mod | Active | 6,36 μs | 5,24 μs | -1,12 μs | -21,37% | :x: | Benchmark for GREATEST, LEAST, and MOD. |
| ISJSON | Active | 7,28 μs | 3,26 μs | -4,02 μs | -123,31% | :x: | Benchmark for ISJSON. |
| Math COT | Active | 11,34 μs | 5,90 μs | -5,44 μs | -92,2% | :x: | Benchmark for COT and related inverse-trigonometric math. |
| Math functions | Active | 1.419,25 μs | 213,02 μs | -1.206,23 μs | -566,25% | :x: | Benchmark for ABS, CEIL/CEILING, DEGREES, FLOOR, LN/LOG10, POWER, RADIANS, ROUND, SIGN, SQRT, and SQUARE. |
| Math LOG2 | Active | 7,13 μs | 4,61 μs | -2,52 μs | -54,66% | :x: | Benchmark for LOG2. |
| Math LOG base | Active | 4,40 μs | 4,28 μs | -0,12 μs | -2,8% | :x: | Benchmark for an explicit-base LOG function. |
| Math PI | Active | 6,34 μs | 7,44 μs | 1,10 μs | 14,78% | :white_check_mark: | Benchmark for PI. |
| Math RAND | Active | 3,87 μs | 4,85 μs | 0,98 μs | 20,21% | :white_check_mark: | Benchmark for RAND. |
| Math remainder | Active | 4,90 μs | 5,32 μs | 0,42 μs | 7,89% | :white_check_mark: | Benchmark for REMAINDER or MOD-style math operations. |
| Math transcendental functions | Active | 4,14 μs | 5,55 μs | 1,41 μs | 25,41% | :white_check_mark: | Benchmark for ACOS, ASIN, ATAN, ATAN2, COS, EXP, SIN, and TAN. |
| Math TRUNC | Active | 5,24 μs | 5,88 μs | 0,64 μs | 10,88% | :white_check_mark: | Benchmark for TRUNC and optional scale variants. |
| MySQL utility math | Active | 6,80 μs | 6,33 μs | -0,47 μs | -7,51% | :x: | Benchmark for BIN, GREATEST, LEAST, LOG2, MOD, POW, and TRUNCATE. |
| Parse family | Active | 218,26 μs | 220,13 μs | 1,87 μs | 0,85% | :white_check_mark: | Benchmark for PARSE, TRY_CONVERT, and TRY_PARSE. |
| Parse string aggregate within group | Active | N/A | N/A | - | - | - | Parser benchmark for ordered-set aggregate syntax. |
| Percentile aggregate functions | Active | 4,81 μs | 5,23 μs | 0,42 μs | 8,03% | :white_check_mark: | Benchmark for PERCENTILE_CONT and PERCENTILE_DISC. |
| SCOPE_IDENTITY | Active | 212,18 μs | 249,44 μs | 37,26 μs | 14,94% | :white_check_mark: | Benchmark for SCOPE_IDENTITY. |
| SOUNDEX | Active | 202,38 μs | 200,34 μs | -2,03 μs | -1,02% | :x: | Benchmark for SOUNDEX and DIFFERENCE. |
| SQL Server aggregate functions | Active | 218,30 μs | 288,82 μs | 70,52 μs | 24,42% | :white_check_mark: | Benchmark for SQL Server aggregate scalar functions. |
| SQL Server context functions | Active | 224,33 μs | 270,83 μs | 46,50 μs | 17,17% | :white_check_mark: | Benchmark for SQL Server context scalar functions. |
| SQL Server metadata functions | Active | 271,95 μs | 301,93 μs | 29,98 μs | 9,93% | :white_check_mark: | Benchmark for SQL Server metadata scalar functions. |
| SQL Server session functions | Active | 249,23 μs | 318,00 μs | 68,77 μs | 21,63% | :white_check_mark: | Benchmark for SQL Server session scalar functions. |
| SQL Server special functions | Active | 513,49 μs | 440,15 μs | -73,34 μs | -16,66% | :x: | Benchmark for SQL Server special scalar functions. |
| SQL Server system functions | Active | 247,94 μs | 265,78 μs | 17,84 μs | 6,71% | :white_check_mark: | Benchmark for SQL Server system scalar functions. |
| SQL Server transaction state functions | Active | 286,49 μs | 145,38 μs | -141,12 μs | -97,07% | :x: | Benchmark for SQL Server transaction-state scalar functions. |
| String aggregate | Active | 306,13 μs | 95,26 μs | -210,87 μs | -221,36% | :x: |  |
| String aggregate custom separator | Active | 602,05 μs | 193,10 μs | -408,95 μs | -211,78% | :x: | Aggregate concatenation with custom separator benchmark. |
| String aggregate distinct | Active | 669,28 μs | 86,44 μs | -582,84 μs | -674,27% | :x: | DISTINCT aggregate concatenation benchmark. |
| String aggregate group case matrix | Active | 974,90 μs | 210,90 μs | -764,00 μs | -362,26% | :x: | Grouped string aggregation matrix with CASE and COALESCE. |
| String aggregate large group | Active | 469,58 μs | 107,68 μs | -361,90 μs | -336,1% | :x: | Large-group concatenation benchmark to stress aggregation engine. |
| String aggregate ordered | Active | 457,07 μs | 117,02 μs | -340,05 μs | -290,59% | :x: | Ordered STRING_AGG / GROUP_CONCAT / LISTAGG benchmark. |
| String aggregate summary matrix | Active | 898,33 μs | 148,62 μs | -749,71 μs | -504,44% | :x: | Summary matrix combining ordered concatenation and row-count checks. |
| String aggregation group case matrix | Active | 1.235,63 μs | 255,68 μs | -979,95 μs | -383,27% | :x: | Alias benchmark for the grouped string aggregation matrix. |
| String aggregation summary matrix | Deprecated | 906,52 μs | 222,86 μs | -683,66 μs | -306,77% | :x: | Alias benchmark for the string aggregation summary matrix. |
| String aggregation variants | Active | 2.310,50 μs | 210,13 μs | -2.100,37 μs | -999,56% | :x: | Composite benchmark for the plain, ordered, distinct, custom-separator, and large-group string aggregation flows. |
| String basic functions | Active | 236,06 μs | 171,65 μs | -64,41 μs | -37,52% | :x: | Benchmark for LEN, LTRIM, RTRIM, and UNICODE. |
| STRING_ESCAPE | Active | 5,70 μs | 6,49 μs | 0,79 μs | 12,17% | :white_check_mark: | Benchmark for STRING_ESCAPE. |
| SQL Server string metadata functions | Active | 294,51 μs | 273,38 μs | -21,13 μs | -7,73% | :x: | Benchmark for PARSENAME, QUOTENAME, and STR. |
| SQL Server string utility functions | Active | 240,42 μs | 291,98 μs | 51,56 μs | 17,66% | :white_check_mark: | Benchmark for ASCII, CHARINDEX, BINARY_CHECKSUM, CHECKSUM, REPLICATE, REVERSE, SPACE, and STUFF. |
| TRANSLATE | Active | 2,38 μs | 4,28 μs | 1,91 μs | 44,51% | :white_check_mark: | Benchmark for TRANSLATE. |
| **Json** |  |  |  |  |  |  |  |
| JSON each from array | Active | 312,16 μs | 167,80 μs | -144,36 μs | -86,03% | :x: | Read rows from json_each over a JSON array. |
| JSON each from object | Active | 370,15 μs | 115,10 μs | -255,05 μs | -221,59% | :x: | Read rows from json_each over a JSON object. |
| JSON insert cast | Active | 319,62 μs | 119,72 μs | -199,90 μs | -166,97% | :x: | JSON insert/extract flow including type coercion and cast overhead. |
| JSON insert cast returns null | Active | 282,00 μs | 63,26 μs | -218,74 μs | -345,78% | :x: | Alias benchmark for the JSON insert/cast flow when the provider returns null. |
| JSON missing path read | Active | 244,96 μs | 88,31 μs | -156,65 μs | -177,39% | :x: | Path-oriented JSON extraction when the target path is absent. |
| JSON missing path returns null | Deprecated | 224,21 μs | 71,64 μs | -152,57 μs | -212,97% | :x: | Alias benchmark for a missing JSON path that returns null. |
| JSON_MODIFY replace | Active | 4,60 μs | 4,34 μs | -0,26 μs | -5,99% | :x: | Replace a nested JSON value with JSON_MODIFY. |
| JSON path read | Active | 270,40 μs | 85,73 μs | -184,67 μs | -215,41% | :x: | Path-oriented JSON extraction with nested traversal. |
| JSON_QUERY root fragment | Active | 5,92 μs | 6,58 μs | 0,66 μs | 10,03% | :white_check_mark: | Read a raw root fragment with JSON_QUERY. |
| JSON scalar read | Active | 309,40 μs | 100,97 μs | -208,43 μs | -206,43% | :x: | JSON_VALUE / JSON_EXTRACT / operator-based scalar access. |
| JSON tree structure | Active | 572,73 μs | 158,59 μs | -414,14 μs | -261,14% | :x: | Read rows from json_tree over JSON. |
| JSON typed field matrix | Active | 5.339,18 μs | 964,36 μs | -4.374,82 μs | -453,65% | :x: | Large projection query over JSON profile columns and typed fields. |
| OPENJSON array | Active | 4,91 μs | 5,60 μs | 0,69 μs | 12,32% | :white_check_mark: | Read rows from OPENJSON over a JSON array. |
| Parse JSON extract | Active | N/A | N/A | - | - | - | Parser benchmark for JSON path extraction expressions. |
| **Setup** |  |  |  |  |  |  |  |
| Create schema | Active | 716,58 μs | 347,20 μs | -369,38 μs | -106,39% | :x: |  |
| Create table | Active | 1.037,86 μs | 275,90 μs | -761,96 μs | -276,17% | :x: | Create the benchmark users table. |
| Create table with FK | Active | 1.551,93 μs | 571,87 μs | -980,06 μs | -171,38% | :x: | Create the benchmark users and orders tables with a foreign-key relationship. |
| Create table with FK insert | Active | 1.623,48 μs | 597,88 μs | -1.025,59 μs | -171,54% | :x: | Create the foreign-key tables and insert a referenced row. |
| Drop table | Active | 820,74 μs | 244,98 μs | -575,76 μs | -235,02% | :x: | Drop the benchmark users table created by the DDL workflow. |
| Insert in table with FK | Deprecated | 1.620,90 μs | 692,48 μs | -928,42 μs | -134,07% | :x: | Alias benchmark for the foreign-key table insert flow. |
| **Temporal** |  |  |  |  |  |  |  |
| Date scalar | Active | 144,57 μs | 80,70 μs | -63,87 μs | -79,14% | :x: |  |
| Scalar temporal matrix | Active | 799,92 μs | 241,88 μs | -558,04 μs | -230,71% | :x: | Composite benchmark for date scalar, current timestamp, DATEADD, and current-time predicate/order flows. |
| Temporal arithmetic matrix | Active | 5.434,30 μs | 915,84 μs | -4.518,46 μs | -493,37% | :x: | Large projection query over temporal arithmetic and fallback logic. |
| Temporal comparison matrix | Active | 3.975,34 μs | 1.068,30 μs | -2.907,04 μs | -272,12% | :x: | Large projection query over temporal comparisons and fallback logic. |
| Temporal current timestamp | Active | 154,94 μs | 76,01 μs | -78,93 μs | -103,84% | :x: | CURRENT_TIMESTAMP / NOW / GETDATE / SYSTIMESTAMP benchmark. |
| Temporal DATEADD | Active | 248,95 μs | 108,95 μs | -140,00 μs | -128,5% | :x: | DATEADD / DATE_ADD / TIMESTAMPADD cross-dialect benchmark. |
| Temporal DATEDIFF_BIG | Active | 7,70 μs | 8,82 μs | 1,12 μs | 12,7% | :white_check_mark: | DATEDIFF_BIG benchmark for large-span differences. |
| Temporal DATETRUNC | Active | 5,60 μs | 6,53 μs | 0,93 μs | 14,24% | :white_check_mark: | DATETRUNC benchmark for SQL Server-compatible providers. |
| Temporal EOMONTH | Active | 3,97 μs | 8,46 μs | 4,49 μs | 53,07% | :white_check_mark: | EOMONTH benchmark for month-end calculation. |
| Temporal field matrix | Active | 4.490,45 μs | 609,78 μs | -3.880,68 μs | -636,41% | :x: | Large projection query over temporal columns and typed fields. |
| Temporal FROMPARTS | Active | 5,08 μs | 4,88 μs | -0,20 μs | -4,1% | :x: | DATEFROMPARTS, DATETIMEFROMPARTS, and related constructor benchmark. |
| Temporal NOW in ORDER BY | Active | 423,05 μs | 101,40 μs | -321,65 μs | -317,21% | :x: | Sort/order benchmark involving current time expressions. |
| Temporal NOW in WHERE | Active | 219,38 μs | 179,71 μs | -39,67 μs | -22,07% | :x: | Predicate evaluation with current time function. |
| Temporal time zone offset | Active | 5,35 μs | 5,14 μs | -0,21 μs | -4,09% | :x: | DATEPART, DATENAME, TODATETIMEOFFSET, and SWITCHOFFSET benchmark. |
| **Transactions** |  |  |  |  |  |  |  |
| Nested savepoint flow | Active | 2.173,92 μs | 800,86 μs | -1.373,06 μs | -171,45% | :x: | Benchmark for nested savepoint orchestration in realistic transactional flows. |
| Parameter transaction commit | Active | 4.166,14 μs | 1.039,95 μs | -3.126,19 μs | -300,61% | :x: | Commit typed parameter inserts inside a transaction. |
| Parameter transaction rollback | Active | 2.893,54 μs | 845,22 μs | -2.048,32 μs | -242,34% | :x: | Roll back typed parameter inserts inside a transaction. |
| Release savepoint | Active | 97,66 μs | 111,30 μs | 13,64 μs | 12,26% | :white_check_mark: | Benchmark for RELEASE SAVEPOINT handling. |
| Rollback to savepoint | Active | 2.370,77 μs | 1.000,05 μs | -1.370,72 μs | -137,07% | :x: | Benchmark for rollback-to-savepoint and snapshot restoration. |
| Savepoint create | Active | 87,73 μs | 119,42 μs | 31,70 μs | 26,54% | :white_check_mark: | Benchmark for SAVEPOINT creation cost and transaction state tracking. |
| Transactional update/delete commit | Active | 2.431,18 μs | 545,06 μs | -1.886,12 μs | -346,04% | :x: | Commit an update/delete workflow inside one transaction. |
| Transaction commit | Active | 2.364,68 μs | 783,78 μs | -1.580,90 μs | -201,7% | :x: |  |
| Transaction rollback | Active | 2.000,28 μs | 806,09 μs | -1.194,19 μs | -148,15% | :x: |  |

Source files:
- ./../../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Sqlite_DbSqlLikeMem_Benchmarks-report.html
- ./../../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Sqlite_Native_Benchmarks-report.html

## Firebird

| Feature | Status | DbSqlLikeMem | Testcontainers | Diff | Percent | Result | Description |
|---|:---:|---:|---:|---:|---:|:---:|:---:|
| **AdvancedQuery** |  |  |  |  |  |  |  |
| Apply temporal composite | Active | 2.793,38 μs | N/A | - | - | - | Composite benchmark that combines CROSS APPLY, OUTER APPLY, and temporal joins. |
| Apply window temporal composite | Active | 3.269,15 μs | N/A | - | - | - | Composite benchmark that combines CROSS APPLY, OUTER APPLY, and window-temporal joins. |
| Batch returning insert | Deprecated | N/A | N/A | - | - | - | Alias benchmark for the batch insert returning flow. |
| BETWEEN predicate | Active | 300,32 μs | N/A | - | - | - | BETWEEN predicate benchmark over the seeded users table. |
| Cross apply projection | Active | 589,74 μs | 41.003,08 μs | 40.413,34 μs | 98,56% | :white_check_mark: | Complex query benchmark using CROSS APPLY or LATERAL semantics. |
| CTE materialized hint | Active | 3,10 μs | N/A | - | - | - | CTE query that uses a MATERIALIZED hint when the provider supports it. |
| CTE simple | Active | 277,16 μs | 9.431,03 μs | 9.153,87 μs | 97,06% | :white_check_mark: | Backlog benchmark for common table expressions. |
| Distinct LIKE order by ordinal matrix | Active | 329,40 μs | N/A | - | - | - | DISTINCT projection with a text filter ordered by ordinal position. |
| Distinct ON projection | Active | 3,78 μs | N/A | - | - | - | DISTINCT ON projection over users and orders. |
| Distinct order by ordinal matrix | Active | 292,13 μs | N/A | - | - | - | DISTINCT projection ordered by ordinal position. |
| Distinct projection | Active | 327,98 μs | 14.456,95 μs | 14.128,97 μs | 97,73% | :white_check_mark: | Complex query benchmark for DISTINCT projection paths. |
| Equal predicate | Active | 250,85 μs | N/A | - | - | - | Equality predicate benchmark over the seeded users table. |
| FOR JSON PATH projection | Active | 2,63 μs | N/A | - | - | - | Projection benchmark for FOR JSON PATH over the users table. |
| Greater-than-or-equal predicate | Active | 292,02 μs | N/A | - | - | - | Greater-than-or-equal predicate benchmark over the seeded users table. |
| Greater-than predicate | Active | 325,83 μs | N/A | - | - | - | Greater-than predicate benchmark over the seeded users table. |
| Group by HAVING | Active | 492,74 μs | 16.061,22 μs | 15.568,48 μs | 96,93% | :white_check_mark: | Complex query benchmark for GROUP BY ... HAVING. |
| Group by name having matrix | Active | 499,47 μs | N/A | - | - | - | Group users by Name with HAVING filtering. |
| Group by name initial matrix | Active | 1.198,83 μs | N/A | - | - | - | Group users by their initial letter and aggregate the counts. |
| Group by ordinal matrix | Active | 435,15 μs | N/A | - | - | - | Group users by ordinal position. |
| IN-list predicate | Active | 330,93 μs | N/A | - | - | - | IN-list predicate benchmark over the seeded users table. |
| Join cast null matrix | Active | 1.019,58 μs | N/A | - | - | - | Joined users-and-orders projection with casts and null handling. |
| Join cast text comparison matrix | Active | 1.113,70 μs | N/A | - | - | - | Joined users-and-orders projection with text casts and comparisons. |
| Join distinct case matrix | Active | 774,28 μs | N/A | - | - | - | Joined users-and-orders projection with DISTINCT counts and CASE expressions. |
| Join distinct HAVING matrix | Active | 888,03 μs | N/A | - | - | - | Joined users-and-orders projection with DISTINCT counts and HAVING filtering. |
| Join HAVING cast matrix | Active | 1.460,28 μs | N/A | - | - | - | Joined users-and-orders projection with HAVING filters and casts. |
| Join length numeric matrix | Active | 1.177,18 μs | N/A | - | - | - | Joined users-and-orders projection with text-length and numeric comparisons. |
| Join null aggregate matrix | Active | 1.073,53 μs | N/A | - | - | - | Joined users-and-orders projection with null-handling aggregates. |
| Join temporal matrix | Active | 958,13 μs | N/A | - | - | - | Joined temporal comparison matrix. |
| Join text case length matrix | Active | 1.138,25 μs | N/A | - | - | - | Joined users-and-orders projection with text-case, length, and aggregate comparisons. |
| Join typed expression matrix | Active | 1.170,90 μs | N/A | - | - | - | Joined users-and-orders projection with typed expressions and aggregates. |
| Join window aggregate temporal matrix | Active | 1.623,43 μs | N/A | - | - | - | Joined window, aggregate, and temporal matrix. |
| Join window matrix | Active | 812,35 μs | N/A | - | - | - | Joined window-function matrix. |
| Join window temporal matrix | Active | 1.165,92 μs | N/A | - | - | - | Joined window-function matrix with temporal comparisons. |
| Less-than-or-equal predicate | Active | 264,42 μs | N/A | - | - | - | Less-than-or-equal predicate benchmark over the seeded users table. |
| Less-than predicate | Active | 258,00 μs | N/A | - | - | - | Less-than predicate benchmark over the seeded users table. |
| LIKE predicate | Active | 377,28 μs | N/A | - | - | - | LIKE predicate benchmark over the seeded users table. |
| Merge basic | Deprecated | N/A | 1.038.461,92 μs | - | - | - | Provider-specific alias for the upsert path. |
| Merge insert then update | Active | N/A | N/A | - | - | - | Insert a row with merge and then update the same row with a second merge. |
| Multi-join aggregate | Active | 594,67 μs | 14.085,55 μs | 13.490,88 μs | 95,78% | :white_check_mark: | Complex query benchmark for repeated joins with aggregate cardinality. |
| Name pagination matrix | Active | 407,72 μs | N/A | - | - | - | Paginate a seeded users table ordered by Name. |
| Not equal predicate | Active | 487,40 μs | N/A | - | - | - | Not-equal predicate benchmark over the seeded users table. |
| NOT IN subquery NULL | Active | 29.899,85 μs | N/A | - | - | - | NOT IN subquery benchmark with a NULL branch. |
| NOT LIKE predicate | Active | 310,90 μs | N/A | - | - | - | NOT LIKE predicate benchmark over the seeded users table. |
| Order by Name descending matrix | Active | 268,75 μs | N/A | - | - | - | Order the seeded users table by Name in descending order. |
| Order by Name matrix | Active | 298,25 μs | N/A | - | - | - | Order the seeded users table by Name. |
| Order by ordinal matrix | Active | 281,15 μs | N/A | - | - | - | Order the seeded users table by ordinal position. |
| Outer apply projection | Active | 535,52 μs | 13.107,70 μs | 12.572,18 μs | 95,91% | :white_check_mark: | Complex query benchmark using OUTER APPLY or LEFT LATERAL semantics. |
| Paged name projection | Active | 267,30 μs | 10.373,27 μs | 10.105,97 μs | 97,42% | :white_check_mark: | Complex query benchmark for ordered pagination across dialects. |
| Parse auto-dialect TOP/LIMIT/FETCH | Active | N/A | 13,94 μs | - | - | - | Parser benchmark for automatic pagination dialect adaptation. |
| Parse complex join | Active | N/A | 17,84 μs | - | - | - | Parser-focused benchmark for larger join trees and predicates. |
| Parse insert returning | Active | N/A | 15,35 μs | - | - | - | Parser benchmark for INSERT ... RETURNING flows. |
| Parse on conflict do update | Active | N/A | 19,42 μs | - | - | - | Parser benchmark for PostgreSQL/SQLite style UPSERT syntax handling. |
| Parse simple select | Active | N/A | 26,22 μs | - | - | - | Parser-focused benchmark to isolate simple SELECT parsing cost. |
| Partition pruning select | Active | 432,06 μs | 10.166,14 μs | 9.734,08 μs | 95,75% | :white_check_mark: | Backlog benchmark for partition-pruned read paths. |
| Pivot count | Active | 318,02 μs | 12.965,83 μs | 12.647,81 μs | 97,55% | :white_check_mark: | Backlog benchmark for PIVOT/UNPIVOT style transformation. |
| Relational composite | Active | 5.795,58 μs | N/A | - | - | - | Composite benchmark that chains the core relational query flows. |
| Returning insert | Active | N/A | 1.034.910,72 μs | - | - | - | MariaDB-specific INSERT RETURNING benchmark; other providers fall back to a plain insert path. |
| Returning update | Deprecated | N/A | 1.225.313,75 μs | - | - | - | Provider-specific alias for a plain update/readback path when RETURNING or OUTPUT is unavailable. |
| Apply projection | Active | 1.176,36 μs | N/A | - | - | - | Combined CROSS APPLY and OUTER APPLY projection benchmark. |
| Select BETWEEN LIKE ORDER BY | Active | 394,04 μs | 10.609,40 μs | 10.215,36 μs | 96,29% | :white_check_mark: | Combined predicate and ordering benchmark using BETWEEN, LIKE, and ORDER BY. |
| Select correlated count | Active | 657,20 μs | 9.430,92 μs | 8.773,72 μs | 93,03% | :white_check_mark: | Complex query benchmark using a correlated COUNT subquery in a predicate. |
| Select EXISTS predicate | Active | 394,88 μs | 18.025,37 μs | 17.630,50 μs | 97,81% | :white_check_mark: | Complex query benchmark using EXISTS with a correlated subquery. |
| Select IN subquery | Active | 503,38 μs | 29.045,22 μs | 28.541,85 μs | 98,27% | :white_check_mark: | Complex query benchmark using an IN sub-select predicate. |
| Select LEFT JOIN anti-join | Active | 364,68 μs | 9.010,50 μs | 8.645,83 μs | 95,95% | :white_check_mark: | Complex query benchmark using LEFT JOIN ... IS NULL anti-join semantics. |
| Select NOT EXISTS predicate | Active | 445,40 μs | 11.700,85 μs | 11.255,45 μs | 96,19% | :white_check_mark: | Complex query benchmark using NOT EXISTS with a correlated subquery. |
| Select NOT IN subquery | Active | 438,38 μs | 11.970,03 μs | 11.531,66 μs | 96,34% | :white_check_mark: | Complex query benchmark using a NOT IN sub-select predicate. |
| Range and pivot | Active | 1.487,73 μs | N/A | - | - | - | Combined range filtering and pivot-style aggregation benchmark. |
| Select scalar CASE matrix | Active | 932,12 μs | 33.681,15 μs | 32.749,03 μs | 97,23% | :white_check_mark: | Complex query benchmark combining scalar subqueries and CASE expressions. |
| Select scalar subquery | Active | 253,05 μs | 8.885,38 μs | 8.632,33 μs | 97,15% | :white_check_mark: | Complex query benchmark using a scalar sub-select. |
| Scalar subquery CASE matrix | Active | 1.051,10 μs | N/A | - | - | - | Scalar subquery CASE matrix benchmark. |
| Window functions | Active | 654,15 μs | N/A | - | - | - | Combined row-number, lag, and lead benchmark. |
| STRING_SPLIT projection | Active | 2,37 μs | N/A | - | - | - | Projection benchmark for STRING_SPLIT over a user email column. |
| UNION ALL projection | Active | 390,98 μs | 7.587,75 μs | 7.196,77 μs | 94,85% | :white_check_mark: | Complex query benchmark for UNION ALL over compatible projections. |
| UNION projection | Active | 459,14 μs | 10.661,66 μs | 10.202,52 μs | 95,69% | :white_check_mark: | Complex query benchmark for UNION over compatible projections. |
| Upsert insert then update | Active | N/A | N/A | - | - | - | Insert a row with upsert and then update the same row with a second upsert. |
| Window FIRST_VALUE and LAST_VALUE | Active | 743,48 μs | 1.327,48 μs | 583,99 μs | 43,99% | :white_check_mark: | Backlog benchmark for first/last value window functions. |
| Window LAG | Active | 308,93 μs | 11.428,95 μs | 11.120,03 μs | 97,3% | :white_check_mark: | Backlog benchmark for LAG/analytic window processing. |
| Window LEAD | Active | 376,03 μs | 11.320,76 μs | 10.944,74 μs | 96,68% | :white_check_mark: | Backlog benchmark for LEAD/analytic window processing. |
| Window NTH_VALUE | Active | 331,20 μs | 476,38 μs | 145,18 μs | 30,47% | :white_check_mark: | Backlog benchmark for NTH_VALUE window function. |
| Window NTILE | Active | 420,46 μs | 313,83 μs | -106,64 μs | -33,98% | :x: | Backlog benchmark for NTILE distribution windows. |
| Window PERCENT_RANK and CUME_DIST | Active | 1.017,65 μs | 436,13 μs | -581,53 μs | -133,34% | :x: | Backlog benchmark for percentile distribution windows. |
| Window RANK and DENSE_RANK | Active | 1.022,75 μs | 457,70 μs | -565,05 μs | -123,45% | :x: | Backlog benchmark for ranking window functions. |
| Window ROW_NUMBER | Active | 322,04 μs | 8.292,72 μs | 7.970,68 μs | 96,12% | :white_check_mark: | Backlog benchmark for ROW_NUMBER window function. |
| **Batch** |  |  |  |  |  |  |  |
| Batch insert 10 | Active | 1.718,83 μs | 983.343,93 μs | 981.625,10 μs | 99,83% | :white_check_mark: | Multi-statement / runner-oriented batch insert scenario. |
| Batch insert 100 | Active | 4.146,28 μs | 1.003.808,73 μs | 999.662,45 μs | 99,59% | :white_check_mark: | Multi-statement / runner-oriented batch insert 100 scenario. |
| Batch mixed read/write | Active | 1.539,42 μs | 1.201.423,01 μs | 1.199.883,59 μs | 99,87% | :white_check_mark: | Mixed DML and query batch flow closer to real application scripts. |
| Batch non-query | Active | 1.063,08 μs | 738.180,78 μs | 737.117,70 μs | 99,86% | :white_check_mark: | Benchmark for pure non-query batch execution. |
| Batch reader multi-result | Active | 1.144,40 μs | 718.259,05 μs | 717.114,65 μs | 99,84% | :white_check_mark: | ExecuteReader and multi-result batch flow. |
| Batch row count in batch | Deprecated | 1.099,03 μs | N/A | - | - | - | Alias benchmark for the batched row-count flow. |
| Batch scalar | Active | 1.351,20 μs | 950.563,20 μs | 949.212,00 μs | 99,86% | :white_check_mark: | Multi-statement scalar pipeline benchmark. |
| Batch transaction control | Active | 1.085,24 μs | 629.251,90 μs | 628.166,66 μs | 99,83% | :white_check_mark: | Batch flow with BEGIN/COMMIT/ROLLBACK or equivalent transaction control. |
| Insert batch 10 | Active | 1.913,58 μs | 1.318.794,04 μs | 1.316.880,46 μs | 99,85% | :white_check_mark: | New benchmark for smaller batch size to complement InsertBatch100. |
| Insert batch 100 | Active | 25.636,50 μs | 2.556.682,56 μs | 2.531.046,06 μs | 99% | :white_check_mark: |  |
| Insert batch 100 parallel | Active | 30.402,30 μs | 27.831.959,66 μs | 27.801.557,36 μs | 99,89% | :white_check_mark: | Priority benchmark to measure concurrent batch insert throughput. |
| Parse multi-statement batch | Active | N/A | 15,08 μs | - | - | - | Parser benchmark for multi-statement scripts and batch splitting. |
| Row count in batch | Active | 1.009,85 μs | 834.248,02 μs | 833.238,17 μs | 99,88% | :white_check_mark: | Rowcount tracking across batch statements. |
| **Core** |  |  |  |  |  |  |  |
| All rows count | Active | 394,48 μs | N/A | - | - | - | Count the rows returned by a select over the seeded users table. |
| All rows snapshot | Active | 554,40 μs | N/A | - | - | - | Capture the ordered Name snapshot returned by a select over the seeded users table. |
| Check constraints invalid insert | Active | 858,82 μs | N/A | - | - | - | Attempt an insert that violates a CHECK constraint. |
| Check constraints invalid update | Active | 1.463,50 μs | N/A | - | - | - | Attempt an update that violates a CHECK constraint. |
| Check constraints valid insert | Active | 1.081,28 μs | N/A | - | - | - | Insert a row that satisfies the configured CHECK constraints. |
| Connection open | Active | 59,26 μs | 276.746,86 μs | 276.687,60 μs | 99,98% | :white_check_mark: |  |
| Delete by PK | Active | 1.588,35 μs | 614.868,90 μs | 613.280,55 μs | 99,74% | :white_check_mark: |  |
| Insert custom start id | Active | 1.392,75 μs | 618.105,20 μs | 616.712,45 μs | 99,77% | :white_check_mark: | Insert rows starting from a custom id. |
| Insert default columns | Active | 1.692,20 μs | N/A | - | - | - | Insert a row while omitting the default-backed columns. |
| Insert NOT NULL without default | Active | 455,94 μs | N/A | - | - | - | Attempt an insert that omits a required NOT NULL column. |
| Insert nullable columns | Active | 1.069,15 μs | N/A | - | - | - | Insert a row while omitting nullable columns. |
| Insert single row | Active | 1.018,15 μs | 867.495,06 μs | 866.476,91 μs | 99,88% | :white_check_mark: |  |
| Parameter date and currency matrix | Active | 3.259,60 μs | 1.148.758,76 μs | 1.145.499,16 μs | 99,72% | :white_check_mark: | Benchmark for typed parameter projection across date and currency values. |
| Parameter insert null round trip | Active | 2.127,35 μs | N/A | - | - | - | Benchmark for inserting nullable typed parameters and reading them back. |
| Parameter insert round trip | Active | 2.867,40 μs | N/A | - | - | - | Benchmark for inserting rows with typed parameters and reading them back. |
| Parameter insert single | Active | 1.710,30 μs | 882.087,87 μs | 880.377,57 μs | 99,81% | :white_check_mark: | Benchmark for binding parameters in a single-row INSERT. |
| Parameter projection | Active | 0,25 μs | 0,68 μs | 0,43 μs | 62,96% | :white_check_mark: | Benchmark for binding a broad set of parameter types in a scalar projection. |
| Parameter round trip matrix | Active | 2.199,82 μs | 676.670,86 μs | 674.471,04 μs | 99,67% | :white_check_mark: | Benchmark for a typed insert/select round trip over user columns. |
| Parameter select by id | Active | 378,46 μs | 9.112,62 μs | 8.734,16 μs | 95,85% | :white_check_mark: | Benchmark for a parameterized lookup by id over a seeded users table. |
| Parameter select by name | Active | 444,43 μs | 17.255,25 μs | 16.810,83 μs | 97,42% | :white_check_mark: | Benchmark for a parameterized lookup by name over a seeded users table. |
| Parameter type matrix | Active | 0,41 μs | 1,08 μs | 0,67 μs | 62,04% | :white_check_mark: | Benchmark for typed parameter projection across text, numeric, temporal, GUID, and binary values. |
| Parameter update/delete round trip | Active | 1.616,68 μs | N/A | - | - | - | Parameterized update and delete round trip over the users table. |
| Row count after insert | Active | 1.023,93 μs | 1.337.678,86 μs | 1.336.654,94 μs | 99,92% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-insert tracking. |
| Row count after select | Active | 276,55 μs | 18.543,65 μs | 18.267,10 μs | 98,51% | :white_check_mark: | FOUND_ROWS()/rowcount-style post-select tracking. |
| Row count after update | Active | 1.360,12 μs | 984.672,66 μs | 983.312,54 μs | 99,86% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-update tracking. |
| Select by PK | Active | 463,13 μs | 9.952,93 μs | 9.489,81 μs | 95,35% | :white_check_mark: |  |
| Select join | Active | 659,72 μs | 9.886,41 μs | 9.226,69 μs | 93,33% | :white_check_mark: |  |
| Join count | Active | 516,76 μs | N/A | - | - | - | Count the joined rows returned by the users and orders join. |
| Sequence CASE/WHERE matrix | Active | 1.494,10 μs | N/A | - | - | - | Evaluate sequence values inside CASE and WHERE predicates. |
| Sequence current value | Active | 1.718,22 μs | N/A | - | - | - | Read the current value from a database sequence after consumption. |
| Sequence expression filter | Active | 1.860,83 μs | N/A | - | - | - | Use a sequence expression inside a filtered query. |
| Sequence insert expression | Active | 2.300,65 μs | N/A | - | - | - | Insert rows using a sequence expression inside VALUES. |
| Sequence insert round-trip | Active | 2.834,12 μs | N/A | - | - | - | Insert rows using sequence-generated keys and read them back. |
| Sequence join aggregate | Active | 5.688,15 μs | N/A | - | - | - | Join sequence-driven rows and aggregate the results. |
| Sequence next value | Active | 673,95 μs | 96.060,72 μs | 95.386,77 μs | 99,3% | :white_check_mark: |  |
| Sequence select projection | Active | 542,00 μs | N/A | - | - | - | Project the next sequence value in a SELECT query. |
| Sequence temporal matrix | Active | 1.207,33 μs | N/A | - | - | - | Combine sequence values with temporal expressions. |
| Stored procedure call | Active | 334,02 μs | 7,16 μs | -326,86 μs | -4565,08% | :x: | Benchmark for calling a registered stored procedure in the mock runtime. |
| Typed field and function blend | Active | 5.935,32 μs | 873.014,13 μs | 867.078,81 μs | 99,32% | :white_check_mark: | Typed inserts followed by common scalar functions over numeric, text, and temporal columns. |
| Typed field calculation matrix | Active | 3.379,88 μs | 684.808,85 μs | 681.428,98 μs | 99,51% | :white_check_mark: | Large projection query over typed columns with casts, arithmetic, and predicates. |
| Typed field cast calculation matrix | Active | 4.432,80 μs | 698.154,06 μs | 693.721,26 μs | 99,37% | :white_check_mark: | Typed inserts followed by casts, arithmetic, and boolean-style calculations. |
| Typed field compound predicate matrix | Active | 1.821,17 μs | 649.732,35 μs | 647.911,18 μs | 99,72% | :white_check_mark: | Typed inserts followed by a compound predicate count over text and null checks. |
| Typed field function matrix | Active | 2.928,95 μs | 971.137,56 μs | 968.208,61 μs | 99,7% | :white_check_mark: | Large projection query over typed columns with common SQL functions. |
| Typed field null comparison matrix | Active | 3.586,93 μs | 607.939,60 μs | 604.352,67 μs | 99,41% | :white_check_mark: | Typed inserts followed by null-handling and comparison predicates. |
| Typed field predicate matrix | Active | 3.252,44 μs | 602.220,10 μs | 598.967,66 μs | 99,46% | :white_check_mark: | Typed inserts followed by LIKE, BETWEEN, and null predicates. |
| Typed field storage matrix | Active | 0,28 μs | 1,15 μs | 0,87 μs | 75,65% | :white_check_mark: | Insert and read back a wide typed column matrix with boundary values. |
| Typed field text case matrix | Active | 4.112,85 μs | 1.094.033,62 μs | 1.089.920,77 μs | 99,62% | :white_check_mark: | Typed inserts followed by case conversion, trimming, and text predicates. |
| Typed field text length matrix | Active | 4.170,83 μs | 856.546,48 μs | 852.375,65 μs | 99,51% | :white_check_mark: | Typed inserts followed by text length, trim, and comparison projections. |
| Update by PK | Active | 1.522,90 μs | 724.794,00 μs | 723.271,10 μs | 99,79% | :white_check_mark: |  |
| Update/delete round trip | Active | 1.828,33 μs | 904.942,42 μs | 903.114,10 μs | 99,8% | :white_check_mark: | Update one row and delete another row in a single benchmark flow. |
| Upsert | Active | 1.847,70 μs | 863.021,78 μs | 861.174,08 μs | 99,79% | :white_check_mark: |  |
| **Dialect** |  |  |  |  |  |  |  |
| APPROX_COUNT_DISTINCT | Active | 171,42 μs | N/A | - | - | - | Benchmark for APPROX_COUNT_DISTINCT. |
| Compression | Active | 115,38 μs | N/A | - | - | - | Benchmark for COMPRESS and DECOMPRESS. |
| DB2 alias math | Active | 5,40 μs | N/A | - | - | - | Benchmark for ABSVAL, MOD, TRUNC, and TRUNCATE. |
| Execute block SQLSTATE 23000 | Active | N/A | N/A | - | - | - | Firebird EXECUTE BLOCK benchmark that traps SQLSTATE 23000. |
| Firebird alias math | Active | 738,94 μs | N/A | - | - | - | Benchmark for ABSVAL, BIN, COSH, SINH, TANH, and TRUNC. |
| FORMAT | Active | 5,00 μs | N/A | - | - | - | Benchmark for FORMAT. |
| FORMATMESSAGE | Active | 4,50 μs | N/A | - | - | - | Benchmark for FORMATMESSAGE. |
| Greatest/least/mod | Active | 590,48 μs | N/A | - | - | - | Benchmark for GREATEST, LEAST, and MOD. |
| ISJSON | Active | 3,68 μs | N/A | - | - | - | Benchmark for ISJSON. |
| Math COT | Active | 363,08 μs | N/A | - | - | - | Benchmark for COT and related inverse-trigonometric math. |
| Math functions | Active | 1.304,85 μs | N/A | - | - | - | Benchmark for ABS, CEIL/CEILING, DEGREES, FLOOR, LN/LOG10, POWER, RADIANS, ROUND, SIGN, SQRT, and SQUARE. |
| Math LOG2 | Active | 4,80 μs | N/A | - | - | - | Benchmark for LOG2. |
| Math LOG base | Active | 301,43 μs | N/A | - | - | - | Benchmark for an explicit-base LOG function. |
| Math PI | Active | 266,58 μs | N/A | - | - | - | Benchmark for PI. |
| Math RAND | Active | 319,45 μs | N/A | - | - | - | Benchmark for RAND. |
| Math remainder | Active | 5,13 μs | N/A | - | - | - | Benchmark for REMAINDER or MOD-style math operations. |
| Math transcendental functions | Active | 784,86 μs | N/A | - | - | - | Benchmark for ACOS, ASIN, ATAN, ATAN2, COS, EXP, SIN, and TAN. |
| Math TRUNC | Active | 4,02 μs | N/A | - | - | - | Benchmark for TRUNC and optional scale variants. |
| MySQL utility math | Active | 5,15 μs | N/A | - | - | - | Benchmark for BIN, GREATEST, LEAST, LOG2, MOD, POW, and TRUNCATE. |
| Parse family | Active | 116,33 μs | N/A | - | - | - | Benchmark for PARSE, TRY_CONVERT, and TRY_PARSE. |
| Parse string aggregate within group | Active | N/A | 10,17 μs | - | - | - | Parser benchmark for ordered-set aggregate syntax. |
| Percentile aggregate functions | Active | 0,90 μs | N/A | - | - | - | Benchmark for PERCENTILE_CONT and PERCENTILE_DISC. |
| SCOPE_IDENTITY | Active | 206,28 μs | N/A | - | - | - | Benchmark for SCOPE_IDENTITY. |
| SOUNDEX | Active | 227,10 μs | N/A | - | - | - | Benchmark for SOUNDEX and DIFFERENCE. |
| SQL Server aggregate functions | Active | 209,53 μs | N/A | - | - | - | Benchmark for SQL Server aggregate scalar functions. |
| SQL Server context functions | Active | 183,05 μs | N/A | - | - | - | Benchmark for SQL Server context scalar functions. |
| SQL Server metadata functions | Active | 244,28 μs | N/A | - | - | - | Benchmark for SQL Server metadata scalar functions. |
| SQL Server session functions | Active | 222,14 μs | N/A | - | - | - | Benchmark for SQL Server session scalar functions. |
| SQL Server special functions | Active | 382,83 μs | N/A | - | - | - | Benchmark for SQL Server special scalar functions. |
| SQL Server system functions | Active | 211,83 μs | N/A | - | - | - | Benchmark for SQL Server system scalar functions. |
| SQL Server transaction state functions | Active | 311,61 μs | N/A | - | - | - | Benchmark for SQL Server transaction-state scalar functions. |
| String aggregate | Active | 334,05 μs | 12.488,92 μs | 12.154,87 μs | 97,33% | :white_check_mark: |  |
| String aggregate custom separator | Active | 355,88 μs | 15.078,72 μs | 14.722,85 μs | 97,64% | :white_check_mark: | Aggregate concatenation with custom separator benchmark. |
| String aggregate distinct | Active | 533,12 μs | 13.135,11 μs | 12.601,99 μs | 95,94% | :white_check_mark: | DISTINCT aggregate concatenation benchmark. |
| String aggregate group case matrix | Active | 894,43 μs | N/A | - | - | - | Grouped string aggregation matrix with CASE and COALESCE. |
| String aggregate large group | Active | 413,72 μs | 14.069,90 μs | 13.656,18 μs | 97,06% | :white_check_mark: | Large-group concatenation benchmark to stress aggregation engine. |
| String aggregate ordered | Active | 503,85 μs | 14.440,13 μs | 13.936,28 μs | 96,51% | :white_check_mark: | Ordered STRING_AGG / GROUP_CONCAT / LISTAGG benchmark. |
| String aggregate summary matrix | Active | 942,70 μs | N/A | - | - | - | Summary matrix combining ordered concatenation and row-count checks. |
| String aggregation group case matrix | Active | 944,90 μs | N/A | - | - | - | Alias benchmark for the grouped string aggregation matrix. |
| String aggregation summary matrix | Deprecated | 792,70 μs | N/A | - | - | - | Alias benchmark for the string aggregation summary matrix. |
| String aggregation variants | Active | 1.313,30 μs | N/A | - | - | - | Composite benchmark for the plain, ordered, distinct, custom-separator, and large-group string aggregation flows. |
| String basic functions | Active | 241,62 μs | N/A | - | - | - | Benchmark for LEN, LTRIM, RTRIM, and UNICODE. |
| STRING_ESCAPE | Active | 1,10 μs | N/A | - | - | - | Benchmark for STRING_ESCAPE. |
| SQL Server string metadata functions | Active | 234,98 μs | N/A | - | - | - | Benchmark for PARSENAME, QUOTENAME, and STR. |
| SQL Server string utility functions | Active | 184,40 μs | N/A | - | - | - | Benchmark for ASCII, CHARINDEX, BINARY_CHECKSUM, CHECKSUM, REPLICATE, REVERSE, SPACE, and STUFF. |
| TRANSLATE | Active | 5,34 μs | N/A | - | - | - | Benchmark for TRANSLATE. |
| **Json** |  |  |  |  |  |  |  |
| JSON each from array | Active | 5,10 μs | N/A | - | - | - | Read rows from json_each over a JSON array. |
| JSON each from object | Active | 5,08 μs | N/A | - | - | - | Read rows from json_each over a JSON object. |
| JSON insert cast | Active | 0,53 μs | 0,80 μs | 0,27 μs | 33,75% | :white_check_mark: | JSON insert/extract flow including type coercion and cast overhead. |
| JSON insert cast returns null | Active | 206,70 μs | N/A | - | - | - | Alias benchmark for the JSON insert/cast flow when the provider returns null. |
| JSON missing path read | Active | 9,36 μs | N/A | - | - | - | Path-oriented JSON extraction when the target path is absent. |
| JSON missing path returns null | Deprecated | 0,80 μs | N/A | - | - | - | Alias benchmark for a missing JSON path that returns null. |
| JSON_MODIFY replace | Active | 3,72 μs | N/A | - | - | - | Replace a nested JSON value with JSON_MODIFY. |
| JSON path read | Active | 0,41 μs | 1,53 μs | 1,12 μs | 73,11% | :white_check_mark: | Path-oriented JSON extraction with nested traversal. |
| JSON_QUERY root fragment | Active | 5,12 μs | N/A | - | - | - | Read a raw root fragment with JSON_QUERY. |
| JSON scalar read | Active | 0,26 μs | 0,73 μs | 0,47 μs | 64,14% | :white_check_mark: | JSON_VALUE / JSON_EXTRACT / operator-based scalar access. |
| JSON tree structure | Active | 3,04 μs | N/A | - | - | - | Read rows from json_tree over JSON. |
| JSON typed field matrix | Active | 4,74 μs | 3,80 μs | -0,94 μs | -24,74% | :x: | Large projection query over JSON profile columns and typed fields. |
| OPENJSON array | Active | 5,84 μs | N/A | - | - | - | Read rows from OPENJSON over a JSON array. |
| Parse JSON extract | Active | N/A | 15,98 μs | - | - | - | Parser benchmark for JSON path extraction expressions. |
| **Setup** |  |  |  |  |  |  |  |
| Create schema | Active | 609,97 μs | 920.913,08 μs | 920.303,11 μs | 99,93% | :white_check_mark: |  |
| Create table | Active | 502,58 μs | 872.189,74 μs | 871.687,17 μs | 99,94% | :white_check_mark: | Create the benchmark users table. |
| Create table with FK | Active | 1.266,33 μs | 1.305.794,23 μs | 1.304.527,90 μs | 99,9% | :white_check_mark: | Create the benchmark users and orders tables with a foreign-key relationship. |
| Create table with FK insert | Active | 1.703,35 μs | 1.310.728,12 μs | 1.309.024,77 μs | 99,87% | :white_check_mark: | Create the foreign-key tables and insert a referenced row. |
| Drop table | Active | 800,04 μs | 674.106,38 μs | 673.306,34 μs | 99,88% | :white_check_mark: | Drop the benchmark users table created by the DDL workflow. |
| Insert in table with FK | Deprecated | 1.400,65 μs | N/A | - | - | - | Alias benchmark for the foreign-key table insert flow. |
| **Temporal** |  |  |  |  |  |  |  |
| Date scalar | Active | 282,98 μs | 11.840,74 μs | 11.557,76 μs | 97,61% | :white_check_mark: |  |
| Scalar temporal matrix | Active | 839,90 μs | N/A | - | - | - | Composite benchmark for date scalar, current timestamp, DATEADD, and current-time predicate/order flows. |
| Temporal arithmetic matrix | Active | 4.709,45 μs | 775.242,42 μs | 770.532,97 μs | 99,39% | :white_check_mark: | Large projection query over temporal arithmetic and fallback logic. |
| Temporal comparison matrix | Active | 3.611,84 μs | 1.004.986,90 μs | 1.001.375,06 μs | 99,64% | :white_check_mark: | Large projection query over temporal comparisons and fallback logic. |
| Temporal current timestamp | Active | 316,20 μs | 11.533,21 μs | 11.217,01 μs | 97,26% | :white_check_mark: | CURRENT_TIMESTAMP / NOW / GETDATE / SYSTIMESTAMP benchmark. |
| Temporal DATEADD | Active | 381,45 μs | 12.115,66 μs | 11.734,21 μs | 96,85% | :white_check_mark: | DATEADD / DATE_ADD / TIMESTAMPADD cross-dialect benchmark. |
| Temporal DATEDIFF_BIG | Active | 3,86 μs | N/A | - | - | - | DATEDIFF_BIG benchmark for large-span differences. |
| Temporal DATETRUNC | Active | 5,77 μs | N/A | - | - | - | DATETRUNC benchmark for SQL Server-compatible providers. |
| Temporal EOMONTH | Active | 5,83 μs | N/A | - | - | - | EOMONTH benchmark for month-end calculation. |
| Temporal field matrix | Active | 3.933,00 μs | 721.437,53 μs | 717.504,53 μs | 99,45% | :white_check_mark: | Large projection query over temporal columns and typed fields. |
| Temporal FROMPARTS | Active | 4,31 μs | N/A | - | - | - | DATEFROMPARTS, DATETIMEFROMPARTS, and related constructor benchmark. |
| Temporal NOW in ORDER BY | Active | 380,76 μs | 12.650,13 μs | 12.269,37 μs | 96,99% | :white_check_mark: | Sort/order benchmark involving current time expressions. |
| Temporal NOW in WHERE | Active | 227,97 μs | 10.445,33 μs | 10.217,36 μs | 97,82% | :white_check_mark: | Predicate evaluation with current time function. |
| Temporal time zone offset | Active | 5,18 μs | N/A | - | - | - | DATEPART, DATENAME, TODATETIMEOFFSET, and SWITCHOFFSET benchmark. |
| **Transactions** |  |  |  |  |  |  |  |
| Nested savepoint flow | Active | 2.317,13 μs | 1.014.402,40 μs | 1.012.085,28 μs | 99,77% | :white_check_mark: | Benchmark for nested savepoint orchestration in realistic transactional flows. |
| Parameter transaction commit | Active | 4.067,18 μs | 662.043,41 μs | 657.976,23 μs | 99,39% | :white_check_mark: | Commit typed parameter inserts inside a transaction. |
| Parameter transaction rollback | Active | 2.100,23 μs | 826.196,10 μs | 824.095,88 μs | 99,75% | :white_check_mark: | Roll back typed parameter inserts inside a transaction. |
| Release savepoint | Active | 90,09 μs | 8.592,28 μs | 8.502,19 μs | 98,95% | :white_check_mark: | Benchmark for RELEASE SAVEPOINT handling. |
| Rollback to savepoint | Active | 1.937,00 μs | 793.688,78 μs | 791.751,78 μs | 99,76% | :white_check_mark: | Benchmark for rollback-to-savepoint and snapshot restoration. |
| Savepoint create | Active | 96,05 μs | 10.024,52 μs | 9.928,47 μs | 99,04% | :white_check_mark: | Benchmark for SAVEPOINT creation cost and transaction state tracking. |
| Transactional update/delete commit | Active | 2.587,48 μs | 1.126.315,34 μs | 1.123.727,86 μs | 99,77% | :white_check_mark: | Commit an update/delete workflow inside one transaction. |
| Transaction commit | Active | 1.918,94 μs | 749.240,47 μs | 747.321,53 μs | 99,74% | :white_check_mark: |  |
| Transaction rollback | Active | 2.011,38 μs | 707.058,35 μs | 705.046,97 μs | 99,72% | :white_check_mark: |  |

Source files:
- ./../../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Firebird_DbSqlLikeMem_Benchmarks-report.html
- ./../../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Firebird_Testcontainers_Benchmarks-report.html

## DB2

| Feature | Status | DbSqlLikeMem | Testcontainers | Diff | Percent | Result | Description |
|---|:---:|---:|---:|---:|---:|:---:|:---:|
| **AdvancedQuery** |  |  |  |  |  |  |  |
| Apply temporal composite | Active | 3.793,82 μs | N/A | - | - | - | Composite benchmark that combines CROSS APPLY, OUTER APPLY, and temporal joins. |
| Apply window temporal composite | Active | 4.649,55 μs | N/A | - | - | - | Composite benchmark that combines CROSS APPLY, OUTER APPLY, and window-temporal joins. |
| Batch returning insert | Deprecated | N/A | N/A | - | - | - | Alias benchmark for the batch insert returning flow. |
| BETWEEN predicate | Active | 308,40 μs | N/A | - | - | - | BETWEEN predicate benchmark over the seeded users table. |
| Cross apply projection | Active | 664,70 μs | 1.696,62 μs | 1.031,92 μs | 60,82% | :white_check_mark: | Complex query benchmark using CROSS APPLY or LATERAL semantics. |
| CTE materialized hint | Active | 3,24 μs | N/A | - | - | - | CTE query that uses a MATERIALIZED hint when the provider supports it. |
| CTE simple | Active | 294,56 μs | 2.722,27 μs | 2.427,71 μs | 89,18% | :white_check_mark: | Backlog benchmark for common table expressions. |
| Distinct LIKE order by ordinal matrix | Active | 398,62 μs | N/A | - | - | - | DISTINCT projection with a text filter ordered by ordinal position. |
| Distinct ON projection | Active | 3,18 μs | N/A | - | - | - | DISTINCT ON projection over users and orders. |
| Distinct order by ordinal matrix | Active | 270,08 μs | N/A | - | - | - | DISTINCT projection ordered by ordinal position. |
| Distinct projection | Active | 269,88 μs | 2.370,28 μs | 2.100,40 μs | 88,61% | :white_check_mark: | Complex query benchmark for DISTINCT projection paths. |
| Equal predicate | Active | 305,25 μs | N/A | - | - | - | Equality predicate benchmark over the seeded users table. |
| FOR JSON PATH projection | Active | 3,08 μs | N/A | - | - | - | Projection benchmark for FOR JSON PATH over the users table. |
| Greater-than-or-equal predicate | Active | 267,05 μs | N/A | - | - | - | Greater-than-or-equal predicate benchmark over the seeded users table. |
| Greater-than predicate | Active | 268,73 μs | N/A | - | - | - | Greater-than predicate benchmark over the seeded users table. |
| Group by HAVING | Active | 560,80 μs | 2.648,73 μs | 2.087,93 μs | 78,83% | :white_check_mark: | Complex query benchmark for GROUP BY ... HAVING. |
| Group by name having matrix | Active | 370,30 μs | N/A | - | - | - | Group users by Name with HAVING filtering. |
| Group by name initial matrix | Active | 1.232,13 μs | N/A | - | - | - | Group users by their initial letter and aggregate the counts. |
| Group by ordinal matrix | Active | 3,20 μs | N/A | - | - | - | Group users by ordinal position. |
| IN-list predicate | Active | 338,26 μs | N/A | - | - | - | IN-list predicate benchmark over the seeded users table. |
| Join cast null matrix | Active | 1.126,60 μs | N/A | - | - | - | Joined users-and-orders projection with casts and null handling. |
| Join cast text comparison matrix | Active | 1.309,18 μs | N/A | - | - | - | Joined users-and-orders projection with text casts and comparisons. |
| Join distinct case matrix | Active | 750,63 μs | N/A | - | - | - | Joined users-and-orders projection with DISTINCT counts and CASE expressions. |
| Join distinct HAVING matrix | Active | 1.195,72 μs | N/A | - | - | - | Joined users-and-orders projection with DISTINCT counts and HAVING filtering. |
| Join HAVING cast matrix | Active | 1.559,66 μs | N/A | - | - | - | Joined users-and-orders projection with HAVING filters and casts. |
| Join length numeric matrix | Active | 1.393,80 μs | N/A | - | - | - | Joined users-and-orders projection with text-length and numeric comparisons. |
| Join null aggregate matrix | Active | 1.299,72 μs | N/A | - | - | - | Joined users-and-orders projection with null-handling aggregates. |
| Join temporal matrix | Active | 1.241,65 μs | N/A | - | - | - | Joined temporal comparison matrix. |
| Join text case length matrix | Active | 1.392,48 μs | N/A | - | - | - | Joined users-and-orders projection with text-case, length, and aggregate comparisons. |
| Join typed expression matrix | Active | 1.262,93 μs | N/A | - | - | - | Joined users-and-orders projection with typed expressions and aggregates. |
| Join window aggregate temporal matrix | Active | 1.942,73 μs | N/A | - | - | - | Joined window, aggregate, and temporal matrix. |
| Join window matrix | Active | 847,43 μs | N/A | - | - | - | Joined window-function matrix. |
| Join window temporal matrix | Active | 1.107,08 μs | N/A | - | - | - | Joined window-function matrix with temporal comparisons. |
| Less-than-or-equal predicate | Active | 298,58 μs | N/A | - | - | - | Less-than-or-equal predicate benchmark over the seeded users table. |
| Less-than predicate | Active | 271,00 μs | N/A | - | - | - | Less-than predicate benchmark over the seeded users table. |
| LIKE predicate | Active | 359,30 μs | N/A | - | - | - | LIKE predicate benchmark over the seeded users table. |
| Merge basic | Deprecated | N/A | 570.217,10 μs | - | - | - | Provider-specific alias for the upsert path. |
| Merge insert then update | Active | N/A | N/A | - | - | - | Insert a row with merge and then update the same row with a second merge. |
| Multi-join aggregate | Active | 849,22 μs | 2.172,20 μs | 1.322,98 μs | 60,91% | :white_check_mark: | Complex query benchmark for repeated joins with aggregate cardinality. |
| Name pagination matrix | Active | 501,28 μs | N/A | - | - | - | Paginate a seeded users table ordered by Name. |
| Not equal predicate | Active | 423,73 μs | N/A | - | - | - | Not-equal predicate benchmark over the seeded users table. |
| NOT IN subquery NULL | Active | 33.455,93 μs | N/A | - | - | - | NOT IN subquery benchmark with a NULL branch. |
| NOT LIKE predicate | Active | 331,08 μs | N/A | - | - | - | NOT LIKE predicate benchmark over the seeded users table. |
| Order by Name descending matrix | Active | 291,76 μs | N/A | - | - | - | Order the seeded users table by Name in descending order. |
| Order by Name matrix | Active | 262,86 μs | N/A | - | - | - | Order the seeded users table by Name. |
| Order by ordinal matrix | Active | 353,00 μs | N/A | - | - | - | Order the seeded users table by ordinal position. |
| Outer apply projection | Active | 681,70 μs | 2.743,96 μs | 2.062,26 μs | 75,16% | :white_check_mark: | Complex query benchmark using OUTER APPLY or LEFT LATERAL semantics. |
| Paged name projection | Active | 266,14 μs | 1.778,56 μs | 1.512,42 μs | 85,04% | :white_check_mark: | Complex query benchmark for ordered pagination across dialects. |
| Parse auto-dialect TOP/LIMIT/FETCH | Active | N/A | N/A | - | - | - | Parser benchmark for automatic pagination dialect adaptation. |
| Parse complex join | Active | N/A | N/A | - | - | - | Parser-focused benchmark for larger join trees and predicates. |
| Parse insert returning | Active | N/A | N/A | - | - | - | Parser benchmark for INSERT ... RETURNING flows. |
| Parse on conflict do update | Active | N/A | N/A | - | - | - | Parser benchmark for PostgreSQL/SQLite style UPSERT syntax handling. |
| Parse simple select | Active | N/A | N/A | - | - | - | Parser-focused benchmark to isolate simple SELECT parsing cost. |
| Partition pruning select | Active | 321,43 μs | N/A | - | - | - | Backlog benchmark for partition-pruned read paths. |
| Pivot count | Active | 320,20 μs | N/A | - | - | - | Backlog benchmark for PIVOT/UNPIVOT style transformation. |
| Relational composite | Active | 7.484,38 μs | N/A | - | - | - | Composite benchmark that chains the core relational query flows. |
| Returning insert | Active | N/A | 791.505,07 μs | - | - | - | MariaDB-specific INSERT RETURNING benchmark; other providers fall back to a plain insert path. |
| Returning update | Deprecated | N/A | 603.862,10 μs | - | - | - | Provider-specific alias for a plain update/readback path when RETURNING or OUTPUT is unavailable. |
| Apply projection | Active | 1.149,05 μs | N/A | - | - | - | Combined CROSS APPLY and OUTER APPLY projection benchmark. |
| Select BETWEEN LIKE ORDER BY | Active | 310,30 μs | 1.619,05 μs | 1.308,75 μs | 80,83% | :white_check_mark: | Combined predicate and ordering benchmark using BETWEEN, LIKE, and ORDER BY. |
| Select correlated count | Active | 729,86 μs | 2.702,63 μs | 1.972,77 μs | 72,99% | :white_check_mark: | Complex query benchmark using a correlated COUNT subquery in a predicate. |
| Select EXISTS predicate | Active | 504,38 μs | 6.648,02 μs | 6.143,64 μs | 92,41% | :white_check_mark: | Complex query benchmark using EXISTS with a correlated subquery. |
| Select IN subquery | Active | 435,83 μs | 1.409,73 μs | 973,90 μs | 69,08% | :white_check_mark: | Complex query benchmark using an IN sub-select predicate. |
| Select LEFT JOIN anti-join | Active | 492,18 μs | 1.884,78 μs | 1.392,61 μs | 73,89% | :white_check_mark: | Complex query benchmark using LEFT JOIN ... IS NULL anti-join semantics. |
| Select NOT EXISTS predicate | Active | 576,52 μs | 1.863,23 μs | 1.286,71 μs | 69,06% | :white_check_mark: | Complex query benchmark using NOT EXISTS with a correlated subquery. |
| Select NOT IN subquery | Active | 446,90 μs | 1.890,75 μs | 1.443,85 μs | 76,36% | :white_check_mark: | Complex query benchmark using a NOT IN sub-select predicate. |
| Range and pivot | Active | 1.744,05 μs | N/A | - | - | - | Combined range filtering and pivot-style aggregation benchmark. |
| Select scalar CASE matrix | Active | 943,65 μs | 2.442,16 μs | 1.498,51 μs | 61,36% | :white_check_mark: | Complex query benchmark combining scalar subqueries and CASE expressions. |
| Select scalar subquery | Active | 356,14 μs | 1.452,35 μs | 1.096,21 μs | 75,48% | :white_check_mark: | Complex query benchmark using a scalar sub-select. |
| Scalar subquery CASE matrix | Active | 899,80 μs | N/A | - | - | - | Scalar subquery CASE matrix benchmark. |
| Window functions | Active | 903,68 μs | N/A | - | - | - | Combined row-number, lag, and lead benchmark. |
| STRING_SPLIT projection | Active | 3,62 μs | N/A | - | - | - | Projection benchmark for STRING_SPLIT over a user email column. |
| UNION ALL projection | Active | 570,12 μs | 1.503,68 μs | 933,56 μs | 62,09% | :white_check_mark: | Complex query benchmark for UNION ALL over compatible projections. |
| UNION projection | Active | 642,00 μs | 2.314,39 μs | 1.672,39 μs | 72,26% | :white_check_mark: | Complex query benchmark for UNION over compatible projections. |
| Upsert insert then update | Active | N/A | N/A | - | - | - | Insert a row with upsert and then update the same row with a second upsert. |
| Window FIRST_VALUE and LAST_VALUE | Active | 645,08 μs | 1.924,63 μs | 1.279,55 μs | 66,48% | :white_check_mark: | Backlog benchmark for first/last value window functions. |
| Window LAG | Active | 401,22 μs | 4.038,15 μs | 3.636,93 μs | 90,06% | :white_check_mark: | Backlog benchmark for LAG/analytic window processing. |
| Window LEAD | Active | 509,06 μs | 1.838,96 μs | 1.329,90 μs | 72,32% | :white_check_mark: | Backlog benchmark for LEAD/analytic window processing. |
| Window NTH_VALUE | Active | 540,90 μs | 1.719,58 μs | 1.178,68 μs | 68,54% | :white_check_mark: | Backlog benchmark for NTH_VALUE window function. |
| Window NTILE | Active | 682,43 μs | 1.702,33 μs | 1.019,91 μs | 59,91% | :white_check_mark: | Backlog benchmark for NTILE distribution windows. |
| Window PERCENT_RANK and CUME_DIST | Active | 968,95 μs | 1.791,32 μs | 822,37 μs | 45,91% | :white_check_mark: | Backlog benchmark for percentile distribution windows. |
| Window RANK and DENSE_RANK | Active | 1.095,52 μs | 3.004,10 μs | 1.908,58 μs | 63,53% | :white_check_mark: | Backlog benchmark for ranking window functions. |
| Window ROW_NUMBER | Active | 365,20 μs | 2.850,07 μs | 2.484,87 μs | 87,19% | :white_check_mark: | Backlog benchmark for ROW_NUMBER window function. |
| **Batch** |  |  |  |  |  |  |  |
| Batch insert 10 | Active | 1.227,94 μs | 523.254,80 μs | 522.026,86 μs | 99,77% | :white_check_mark: | Multi-statement / runner-oriented batch insert scenario. |
| Batch insert 100 | Active | 5.916,64 μs | 535.287,20 μs | 529.370,56 μs | 98,89% | :white_check_mark: | Multi-statement / runner-oriented batch insert 100 scenario. |
| Batch mixed read/write | Active | 1.288,20 μs | 532.076,74 μs | 530.788,54 μs | 99,76% | :white_check_mark: | Mixed DML and query batch flow closer to real application scripts. |
| Batch non-query | Active | 1.520,05 μs | 504.573,83 μs | 503.053,78 μs | 99,7% | :white_check_mark: | Benchmark for pure non-query batch execution. |
| Batch reader multi-result | Active | 1.168,97 μs | 548.572,35 μs | 547.403,38 μs | 99,79% | :white_check_mark: | ExecuteReader and multi-result batch flow. |
| Batch row count in batch | Deprecated | 816,90 μs | N/A | - | - | - | Alias benchmark for the batched row-count flow. |
| Batch scalar | Active | 1.328,90 μs | 524.553,42 μs | 523.224,52 μs | 99,75% | :white_check_mark: | Multi-statement scalar pipeline benchmark. |
| Batch transaction control | Active | 948,10 μs | 513.780,04 μs | 512.831,94 μs | 99,82% | :white_check_mark: | Batch flow with BEGIN/COMMIT/ROLLBACK or equivalent transaction control. |
| Insert batch 10 | Active | 1.632,60 μs | 594.418,26 μs | 592.785,66 μs | 99,73% | :white_check_mark: | New benchmark for smaller batch size to complement InsertBatch100. |
| Insert batch 100 | Active | 13.075,58 μs | 2.062.166,04 μs | 2.049.090,47 μs | 99,37% | :white_check_mark: |  |
| Insert batch 100 parallel | Active | 14.047,15 μs | 2.387.078,28 μs | 2.373.031,13 μs | 99,41% | :white_check_mark: | Priority benchmark to measure concurrent batch insert throughput. |
| Parse multi-statement batch | Active | N/A | N/A | - | - | - | Parser benchmark for multi-statement scripts and batch splitting. |
| Row count in batch | Active | 828,20 μs | 552.685,38 μs | 551.857,18 μs | 99,85% | :white_check_mark: | Rowcount tracking across batch statements. |
| **Core** |  |  |  |  |  |  |  |
| All rows count | Active | 335,30 μs | N/A | - | - | - | Count the rows returned by a select over the seeded users table. |
| All rows snapshot | Active | 408,13 μs | N/A | - | - | - | Capture the ordered Name snapshot returned by a select over the seeded users table. |
| Check constraints invalid insert | Active | 1.920,13 μs | N/A | - | - | - | Attempt an insert that violates a CHECK constraint. |
| Check constraints invalid update | Active | 2.383,14 μs | N/A | - | - | - | Attempt an update that violates a CHECK constraint. |
| Check constraints valid insert | Active | 2.257,46 μs | N/A | - | - | - | Insert a row that satisfies the configured CHECK constraints. |
| Connection open | Active | 26,50 μs | 6.272,40 μs | 6.245,90 μs | 99,58% | :white_check_mark: |  |
| Delete by PK | Active | 1.180,88 μs | 566.659,85 μs | 565.478,98 μs | 99,79% | :white_check_mark: |  |
| Insert custom start id | Active | 1.373,75 μs | 556.743,00 μs | 555.369,25 μs | 99,75% | :white_check_mark: | Insert rows starting from a custom id. |
| Insert default columns | Active | 1.933,42 μs | N/A | - | - | - | Insert a row while omitting the default-backed columns. |
| Insert NOT NULL without default | Active | 408,20 μs | N/A | - | - | - | Attempt an insert that omits a required NOT NULL column. |
| Insert nullable columns | Active | 1.229,03 μs | N/A | - | - | - | Insert a row while omitting nullable columns. |
| Insert single row | Active | 1.000,14 μs | 538.239,90 μs | 537.239,76 μs | 99,81% | :white_check_mark: |  |
| Parameter date and currency matrix | Active | 2.547,88 μs | N/A | - | - | - | Benchmark for typed parameter projection across date and currency values. |
| Parameter insert null round trip | Active | 1.499,33 μs | N/A | - | - | - | Benchmark for inserting nullable typed parameters and reading them back. |
| Parameter insert round trip | Active | 2.445,85 μs | N/A | - | - | - | Benchmark for inserting rows with typed parameters and reading them back. |
| Parameter insert single | Active | 1.106,88 μs | 909.395,28 μs | 908.288,40 μs | 99,88% | :white_check_mark: | Benchmark for binding parameters in a single-row INSERT. |
| Parameter projection | Active | 1.903,83 μs | 551.008,62 μs | 549.104,80 μs | 99,65% | :white_check_mark: | Benchmark for binding a broad set of parameter types in a scalar projection. |
| Parameter round trip matrix | Active | 1.349,80 μs | N/A | - | - | - | Benchmark for a typed insert/select round trip over user columns. |
| Parameter select by id | Active | 288,58 μs | N/A | - | - | - | Benchmark for a parameterized lookup by id over a seeded users table. |
| Parameter select by name | Active | 452,10 μs | N/A | - | - | - | Benchmark for a parameterized lookup by name over a seeded users table. |
| Parameter type matrix | Active | 3.379,00 μs | N/A | - | - | - | Benchmark for typed parameter projection across text, numeric, temporal, GUID, and binary values. |
| Parameter update/delete round trip | Active | 1.130,35 μs | N/A | - | - | - | Parameterized update and delete round trip over the users table. |
| Row count after insert | Active | 723,63 μs | 543.005,52 μs | 542.281,90 μs | 99,87% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-insert tracking. |
| Row count after select | Active | 271,88 μs | 2.206,27 μs | 1.934,39 μs | 87,68% | :white_check_mark: | FOUND_ROWS()/rowcount-style post-select tracking. |
| Row count after update | Active | 804,23 μs | 542.122,45 μs | 541.318,23 μs | 99,85% | :white_check_mark: | ROWCOUNT/ROW_COUNT/CHANGES style post-update tracking. |
| Select by PK | Active | 291,64 μs | 1.923,00 μs | 1.631,36 μs | 84,83% | :white_check_mark: |  |
| Select join | Active | 409,88 μs | 11.322,16 μs | 10.912,28 μs | 96,38% | :white_check_mark: |  |
| Join count | Active | 410,75 μs | N/A | - | - | - | Count the joined rows returned by the users and orders join. |
| Sequence CASE/WHERE matrix | Active | 999,40 μs | N/A | - | - | - | Evaluate sequence values inside CASE and WHERE predicates. |
| Sequence current value | Active | 162,05 μs | N/A | - | - | - | Read the current value from a database sequence after consumption. |
| Sequence expression filter | Active | 1.143,92 μs | N/A | - | - | - | Use a sequence expression inside a filtered query. |
| Sequence insert expression | Active | 1.661,48 μs | N/A | - | - | - | Insert rows using a sequence expression inside VALUES. |
| Sequence insert round-trip | Active | 1.427,20 μs | N/A | - | - | - | Insert rows using sequence-generated keys and read them back. |
| Sequence join aggregate | Active | 3.153,93 μs | N/A | - | - | - | Join sequence-driven rows and aggregate the results. |
| Sequence next value | Active | 155,94 μs | 23.442,85 μs | 23.286,91 μs | 99,33% | :white_check_mark: |  |
| Sequence select projection | Active | 348,30 μs | N/A | - | - | - | Project the next sequence value in a SELECT query. |
| Sequence temporal matrix | Active | 636,67 μs | N/A | - | - | - | Combine sequence values with temporal expressions. |
| Stored procedure call | Active | 192,03 μs | N/A | - | - | - | Benchmark for calling a registered stored procedure in the mock runtime. |
| Typed field and function blend | Active | 4.112,90 μs | N/A | - | - | - | Typed inserts followed by common scalar functions over numeric, text, and temporal columns. |
| Typed field calculation matrix | Active | 2.328,30 μs | N/A | - | - | - | Large projection query over typed columns with casts, arithmetic, and predicates. |
| Typed field cast calculation matrix | Active | 2.895,23 μs | N/A | - | - | - | Typed inserts followed by casts, arithmetic, and boolean-style calculations. |
| Typed field compound predicate matrix | Active | 1.319,90 μs | N/A | - | - | - | Typed inserts followed by a compound predicate count over text and null checks. |
| Typed field function matrix | Active | 2.473,45 μs | N/A | - | - | - | Large projection query over typed columns with common SQL functions. |
| Typed field null comparison matrix | Active | 2.616,80 μs | N/A | - | - | - | Typed inserts followed by null-handling and comparison predicates. |
| Typed field predicate matrix | Active | 2.245,72 μs | N/A | - | - | - | Typed inserts followed by LIKE, BETWEEN, and null predicates. |
| Typed field storage matrix | Active | 3.053,80 μs | N/A | - | - | - | Insert and read back a wide typed column matrix with boundary values. |
| Typed field text case matrix | Active | 2.542,93 μs | N/A | - | - | - | Typed inserts followed by case conversion, trimming, and text predicates. |
| Typed field text length matrix | Active | 2.704,95 μs | N/A | - | - | - | Typed inserts followed by text length, trim, and comparison projections. |
| Update by PK | Active | 973,92 μs | 577.438,76 μs | 576.464,84 μs | 99,83% | :white_check_mark: |  |
| Update/delete round trip | Active | 1.312,50 μs | N/A | - | - | - | Update one row and delete another row in a single benchmark flow. |
| Upsert | Active | 1.122,78 μs | 587.757,33 μs | 586.634,55 μs | 99,81% | :white_check_mark: |  |
| **Dialect** |  |  |  |  |  |  |  |
| APPROX_COUNT_DISTINCT | Active | 113,07 μs | N/A | - | - | - | Benchmark for APPROX_COUNT_DISTINCT. |
| Compression | Active | 135,80 μs | N/A | - | - | - | Benchmark for COMPRESS and DECOMPRESS. |
| DB2 alias math | Active | 418,73 μs | N/A | - | - | - | Benchmark for ABSVAL, MOD, TRUNC, and TRUNCATE. |
| Execute block SQLSTATE 23000 | Active | N/A | N/A | - | - | - | Firebird EXECUTE BLOCK benchmark that traps SQLSTATE 23000. |
| Firebird alias math | Active | 2,81 μs | N/A | - | - | - | Benchmark for ABSVAL, BIN, COSH, SINH, TANH, and TRUNC. |
| FORMAT | Active | 2,00 μs | N/A | - | - | - | Benchmark for FORMAT. |
| FORMATMESSAGE | Active | 2,72 μs | N/A | - | - | - | Benchmark for FORMATMESSAGE. |
| Greatest/least/mod | Active | 2,32 μs | N/A | - | - | - | Benchmark for GREATEST, LEAST, and MOD. |
| ISJSON | Active | 2,53 μs | N/A | - | - | - | Benchmark for ISJSON. |
| Math COT | Active | 204,82 μs | N/A | - | - | - | Benchmark for COT and related inverse-trigonometric math. |
| Math functions | Active | 994,80 μs | N/A | - | - | - | Benchmark for ABS, CEIL/CEILING, DEGREES, FLOOR, LN/LOG10, POWER, RADIANS, ROUND, SIGN, SQRT, and SQUARE. |
| Math LOG2 | Active | 2,85 μs | N/A | - | - | - | Benchmark for LOG2. |
| Math LOG base | Active | 2,90 μs | N/A | - | - | - | Benchmark for an explicit-base LOG function. |
| Math PI | Active | 2,52 μs | N/A | - | - | - | Benchmark for PI. |
| Math RAND | Active | 174,30 μs | N/A | - | - | - | Benchmark for RAND. |
| Math remainder | Active | 3,24 μs | N/A | - | - | - | Benchmark for REMAINDER or MOD-style math operations. |
| Math transcendental functions | Active | 673,00 μs | N/A | - | - | - | Benchmark for ACOS, ASIN, ATAN, ATAN2, COS, EXP, SIN, and TAN. |
| Math TRUNC | Active | 1,96 μs | N/A | - | - | - | Benchmark for TRUNC and optional scale variants. |
| MySQL utility math | Active | 2,32 μs | N/A | - | - | - | Benchmark for BIN, GREATEST, LEAST, LOG2, MOD, POW, and TRUNCATE. |
| Parse family | Active | 127,73 μs | N/A | - | - | - | Benchmark for PARSE, TRY_CONVERT, and TRY_PARSE. |
| Parse string aggregate within group | Active | N/A | N/A | - | - | - | Parser benchmark for ordered-set aggregate syntax. |
| Percentile aggregate functions | Active | 2,64 μs | N/A | - | - | - | Benchmark for PERCENTILE_CONT and PERCENTILE_DISC. |
| SCOPE_IDENTITY | Active | 139,32 μs | N/A | - | - | - | Benchmark for SCOPE_IDENTITY. |
| SOUNDEX | Active | 124,75 μs | N/A | - | - | - | Benchmark for SOUNDEX and DIFFERENCE. |
| SQL Server aggregate functions | Active | 127,42 μs | N/A | - | - | - | Benchmark for SQL Server aggregate scalar functions. |
| SQL Server context functions | Active | 154,90 μs | N/A | - | - | - | Benchmark for SQL Server context scalar functions. |
| SQL Server metadata functions | Active | 138,78 μs | N/A | - | - | - | Benchmark for SQL Server metadata scalar functions. |
| SQL Server session functions | Active | 131,21 μs | N/A | - | - | - | Benchmark for SQL Server session scalar functions. |
| SQL Server special functions | Active | 137,61 μs | N/A | - | - | - | Benchmark for SQL Server special scalar functions. |
| SQL Server system functions | Active | 132,56 μs | N/A | - | - | - | Benchmark for SQL Server system scalar functions. |
| SQL Server transaction state functions | Active | 128,30 μs | N/A | - | - | - | Benchmark for SQL Server transaction-state scalar functions. |
| String aggregate | Active | 386,80 μs | 1.741,76 μs | 1.354,96 μs | 77,79% | :white_check_mark: |  |
| String aggregate custom separator | Active | 410,88 μs | 1.807,70 μs | 1.396,83 μs | 77,27% | :white_check_mark: | Aggregate concatenation with custom separator benchmark. |
| String aggregate distinct | Active | 529,10 μs | 1.655,04 μs | 1.125,94 μs | 68,03% | :white_check_mark: | DISTINCT aggregate concatenation benchmark. |
| String aggregate group case matrix | Active | 728,98 μs | N/A | - | - | - | Grouped string aggregation matrix with CASE and COALESCE. |
| String aggregate large group | Active | 393,15 μs | 1.147,98 μs | 754,83 μs | 65,75% | :white_check_mark: | Large-group concatenation benchmark to stress aggregation engine. |
| String aggregate ordered | Active | 399,28 μs | 1.514,75 μs | 1.115,47 μs | 73,64% | :white_check_mark: | Ordered STRING_AGG / GROUP_CONCAT / LISTAGG benchmark. |
| String aggregate summary matrix | Active | 972,97 μs | N/A | - | - | - | Summary matrix combining ordered concatenation and row-count checks. |
| String aggregation group case matrix | Active | 663,55 μs | N/A | - | - | - | Alias benchmark for the grouped string aggregation matrix. |
| String aggregation summary matrix | Deprecated | 873,50 μs | N/A | - | - | - | Alias benchmark for the string aggregation summary matrix. |
| String aggregation variants | Active | 1.491,96 μs | N/A | - | - | - | Composite benchmark for the plain, ordered, distinct, custom-separator, and large-group string aggregation flows. |
| String basic functions | Active | 132,40 μs | N/A | - | - | - | Benchmark for LEN, LTRIM, RTRIM, and UNICODE. |
| STRING_ESCAPE | Active | 2,56 μs | N/A | - | - | - | Benchmark for STRING_ESCAPE. |
| SQL Server string metadata functions | Active | 133,44 μs | N/A | - | - | - | Benchmark for PARSENAME, QUOTENAME, and STR. |
| SQL Server string utility functions | Active | 139,38 μs | N/A | - | - | - | Benchmark for ASCII, CHARINDEX, BINARY_CHECKSUM, CHECKSUM, REPLICATE, REVERSE, SPACE, and STUFF. |
| TRANSLATE | Active | 2,45 μs | N/A | - | - | - | Benchmark for TRANSLATE. |
| **Json** |  |  |  |  |  |  |  |
| JSON each from array | Active | 3,14 μs | N/A | - | - | - | Read rows from json_each over a JSON array. |
| JSON each from object | Active | 3,34 μs | N/A | - | - | - | Read rows from json_each over a JSON object. |
| JSON insert cast | Active | 231,00 μs | 2.330,10 μs | 2.099,10 μs | 90,09% | :white_check_mark: | JSON insert/extract flow including type coercion and cast overhead. |
| JSON insert cast returns null | Active | 178,70 μs | N/A | - | - | - | Alias benchmark for the JSON insert/cast flow when the provider returns null. |
| JSON missing path read | Active | 206,00 μs | N/A | - | - | - | Path-oriented JSON extraction when the target path is absent. |
| JSON missing path returns null | Deprecated | 208,80 μs | N/A | - | - | - | Alias benchmark for a missing JSON path that returns null. |
| JSON_MODIFY replace | Active | 2,98 μs | N/A | - | - | - | Replace a nested JSON value with JSON_MODIFY. |
| JSON path read | Active | 243,58 μs | 2.550,18 μs | 2.306,60 μs | 90,45% | :white_check_mark: | Path-oriented JSON extraction with nested traversal. |
| JSON_QUERY root fragment | Active | 247,00 μs | N/A | - | - | - | Read a raw root fragment with JSON_QUERY. |
| JSON scalar read | Active | 209,20 μs | 2.630,28 μs | 2.421,08 μs | 92,05% | :white_check_mark: | JSON_VALUE / JSON_EXTRACT / operator-based scalar access. |
| JSON tree structure | Active | 3,00 μs | N/A | - | - | - | Read rows from json_tree over JSON. |
| JSON typed field matrix | Active | 2.591,90 μs | N/A | - | - | - | Large projection query over JSON profile columns and typed fields. |
| OPENJSON array | Active | 2,62 μs | N/A | - | - | - | Read rows from OPENJSON over a JSON array. |
| Parse JSON extract | Active | N/A | N/A | - | - | - | Parser benchmark for JSON path extraction expressions. |
| **Setup** |  |  |  |  |  |  |  |
| Create schema | Active | 408,75 μs | 531.430,25 μs | 531.021,50 μs | 99,92% | :white_check_mark: |  |
| Create table | Active | 472,98 μs | 535.180,45 μs | 534.707,47 μs | 99,91% | :white_check_mark: | Create the benchmark users table. |
| Create table with FK | Active | 798,52 μs | 1.142.574,58 μs | 1.141.776,06 μs | 99,93% | :white_check_mark: | Create the benchmark users and orders tables with a foreign-key relationship. |
| Create table with FK insert | Active | 712,05 μs | 1.139.561,35 μs | 1.138.849,30 μs | 99,94% | :white_check_mark: | Create the foreign-key tables and insert a referenced row. |
| Drop table | Active | 460,78 μs | 524.597,77 μs | 524.137,00 μs | 99,91% | :white_check_mark: | Drop the benchmark users table created by the DDL workflow. |
| Insert in table with FK | Deprecated | 776,63 μs | N/A | - | - | - | Alias benchmark for the foreign-key table insert flow. |
| **Temporal** |  |  |  |  |  |  |  |
| Date scalar | Active | 196,26 μs | 1.786,65 μs | 1.590,39 μs | 89,02% | :white_check_mark: |  |
| Scalar temporal matrix | Active | 648,52 μs | N/A | - | - | - | Composite benchmark for date scalar, current timestamp, DATEADD, and current-time predicate/order flows. |
| Temporal arithmetic matrix | Active | 3.332,94 μs | N/A | - | - | - | Large projection query over temporal arithmetic and fallback logic. |
| Temporal comparison matrix | Active | 3.138,70 μs | N/A | - | - | - | Large projection query over temporal comparisons and fallback logic. |
| Temporal current timestamp | Active | 184,66 μs | 1.609,34 μs | 1.424,68 μs | 88,53% | :white_check_mark: | CURRENT_TIMESTAMP / NOW / GETDATE / SYSTIMESTAMP benchmark. |
| Temporal DATEADD | Active | 355,13 μs | 1.585,58 μs | 1.230,46 μs | 77,6% | :white_check_mark: | DATEADD / DATE_ADD / TIMESTAMPADD cross-dialect benchmark. |
| Temporal DATEDIFF_BIG | Active | 3,13 μs | N/A | - | - | - | DATEDIFF_BIG benchmark for large-span differences. |
| Temporal DATETRUNC | Active | 3,70 μs | N/A | - | - | - | DATETRUNC benchmark for SQL Server-compatible providers. |
| Temporal EOMONTH | Active | 2,70 μs | N/A | - | - | - | EOMONTH benchmark for month-end calculation. |
| Temporal field matrix | Active | 3.167,70 μs | N/A | - | - | - | Large projection query over temporal columns and typed fields. |
| Temporal FROMPARTS | Active | 2,34 μs | N/A | - | - | - | DATEFROMPARTS, DATETIMEFROMPARTS, and related constructor benchmark. |
| Temporal NOW in ORDER BY | Active | 376,48 μs | 2.405,30 μs | 2.028,82 μs | 84,35% | :white_check_mark: | Sort/order benchmark involving current time expressions. |
| Temporal NOW in WHERE | Active | 136,73 μs | 1.745,10 μs | 1.608,38 μs | 92,17% | :white_check_mark: | Predicate evaluation with current time function. |
| Temporal time zone offset | Active | 4,02 μs | N/A | - | - | - | DATEPART, DATENAME, TODATETIMEOFFSET, and SWITCHOFFSET benchmark. |
| **Transactions** |  |  |  |  |  |  |  |
| Nested savepoint flow | Active | 1.633,02 μs | 547.488,40 μs | 545.855,38 μs | 99,7% | :white_check_mark: | Benchmark for nested savepoint orchestration in realistic transactional flows. |
| Parameter transaction commit | Active | 2.377,18 μs | N/A | - | - | - | Commit typed parameter inserts inside a transaction. |
| Parameter transaction rollback | Active | 1.750,45 μs | N/A | - | - | - | Roll back typed parameter inserts inside a transaction. |
| Release savepoint | Active | 100,08 μs | 3.027,26 μs | 2.927,18 μs | 96,69% | :white_check_mark: | Benchmark for RELEASE SAVEPOINT handling. |
| Rollback to savepoint | Active | 1.766,15 μs | 552.111,56 μs | 550.345,41 μs | 99,68% | :white_check_mark: | Benchmark for rollback-to-savepoint and snapshot restoration. |
| Savepoint create | Active | 77,55 μs | 2.039,50 μs | 1.961,95 μs | 96,2% | :white_check_mark: | Benchmark for SAVEPOINT creation cost and transaction state tracking. |
| Transactional update/delete commit | Active | 1.405,20 μs | N/A | - | - | - | Commit an update/delete workflow inside one transaction. |
| Transaction commit | Active | 1.107,70 μs | 528.232,97 μs | 527.125,27 μs | 99,79% | :white_check_mark: |  |
| Transaction rollback | Active | 947,18 μs | 552.317,84 μs | 551.370,66 μs | 99,83% | :white_check_mark: |  |

Source files:
- ./../../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Db2_DbSqlLikeMem_Benchmarks-report.html
- ./../../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Db2_Testcontainers_Benchmarks-report.html

