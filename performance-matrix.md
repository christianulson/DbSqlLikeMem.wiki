# Performance matrix

> Generated automatically from BenchmarkDotNet `*-report-github.md` reports and `benchmark-feature-map.json`.

| Feature | MySql-DbSqlLikeMem | MySql-Testcontainers | SqlServer-DbSqlLikeMem | SqlServer-Testcontainers | SqlAzure-DbSqlLikeMem | Oracle-DbSqlLikeMem | Oracle-Testcontainers | Npgsql-DbSqlLikeMem | Npgsql-Testcontainers | Sqlite-DbSqlLikeMem | Sqlite-Native | Db2-DbSqlLikeMem | Db2-Testcontainers |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ConnectionOpen | 4.281 μs | 452.5 μs | 3.246 μs | 928.3 ns | 4.296 μs | 3.301 μs | 5.991 μs | 3.750 μs | 218 ns | 3.696 μs | 9.867 μs | 3.234 μs | NA |
| CreateSchema | 19.258 μs | 211,794.0 μs | 15.721 μs | 35.912 ms | 16.369 μs | 15.319 μs | 43,278.978 μs | 15.531 μs | 2.937 ms | 15.243 μs | 57.695 μs | 14.557 μs | NA |
| InsertSingle | 51.257 μs | 114,122.2 μs | 35.344 μs | 30.351 ms | 37.072 μs | 36.701 μs | 96,076.573 μs | 36.646 μs | 2.638 ms | 36.465 μs | 41.067 μs | 35.441 μs | NA |
| InsertBatch100 | 1,482.873 μs | 1,148,892.7 μs | 1,164.474 μs | 859.671 ms | 1,212.257 μs | 1,467.293 μs | 630,427.561 μs | 1,212.967 μs | 45.566 ms | 1,181.119 μs | 262.114 μs | 1,230.168 μs | NA |
| SelectByPk | 44.875 μs | 86,138.3 μs | 34.409 μs | 35.482 ms | 36.509 μs | 35.868 μs | 101,756.136 μs | 34.725 μs | 2.565 ms | 34.756 μs | 51.522 μs | 35.072 μs | NA |
| SelectJoin | 119.667 μs | 212,514.4 μs | 88.058 μs | 83.64 ms | 89.948 μs | 91.174 μs | 190,656.553 μs | 89.122 μs | 5.181 ms | 94.494 μs | 84.483 μs | 88.110 μs | NA |
| UpdateByPk | 66.087 μs | 121,569.1 μs | 108.385 μs | 41.134 ms | 112.212 μs | 52.584 μs | 98,916.124 μs | 49.822 μs | 3.373 ms | 53.258 μs | 56.623 μs | 50.275 μs | NA |
| DeleteByPk | 78.094 μs | 126,712.0 μs | 115.856 μs | 51.698 ms | 117.615 μs | 59.944 μs | 97,084.651 μs | 57.775 μs | 4.765 ms | 57.200 μs | 58.957 μs | 55.665 μs | NA |
| TransactionCommit | 53.729 μs | 102,848.3 μs | 36.162 μs | 31.44 ms | 37.918 μs | 38.005 μs | 91,450.156 μs | 36.681 μs | 3.186 ms | 36.792 μs | 43.206 μs | 36.473 μs | NA |
| TransactionRollback | 46.681 μs | 110,127.5 μs | 34.660 μs | 23.21 ms | 36.637 μs | 38.210 μs | 92,575.721 μs | 35.747 μs | 3.16 ms | 36.031 μs | 45.842 μs | 49.258 μs | NA |
| Upsert | 69.534 μs | 132,908.4 μs | 150.661 μs | 44.417 ms | 153.339 μs | 132.322 μs | 107,013.895 μs | 51.979 μs | 4.52 ms | 52.526 μs | 44.880 μs | NA | NA |
| SequenceNextValue | N/A | N/A | 18.834 μs | 31.788 ms | 20.364 μs | 18.076 μs | 21,702.027 μs | 18.146 μs | 1.897 ms | N/A | N/A | 6.914 μs | NA |
| StringAggregate | 83.501 μs | 130,698.5 μs | 60.469 μs | 45.188 ms | 64.626 μs | 75.843 μs | 103,140.523 μs | 62.191 μs | 3.495 ms | 65.223 μs | 45.709 μs | 73.688 μs | NA |
| DateScalar | 16.687 μs | 927.6 μs | 12.808 μs | 645.209 us | 14.257 μs | 13.871 μs | 478.028 μs | 12.865 μs | 437.705 us | 13.006 μs | 10.594 μs | NA | NA |
| ExecutionPlan | pending | N/A | pending | N/A | pending | pending | N/A | pending | N/A | pending | N/A | pending | N/A |

## Legend

- `:white_check_mark: app +X%`: DbSqlLikeMem was faster than the paired real/native engine by X%.
- `:white_check_mark: db +X%`: The paired real/native engine was faster than DbSqlLikeMem by X%.
- `:x: db +X%`: This DbSqlLikeMem cell lost to the paired real/native engine by X%.
- `:x: app +X%`: This real/native engine cell lost to DbSqlLikeMem by X%.
- `NA`: the benchmark ran but BenchmarkDotNet reported no numeric result for that method.
- `pending`: the feature is supported in the catalog, but the report file or method row was not found.
- `N/A`: the feature is not applicable for that provider/engine pair.

> Comparison is always pairwise within the same provider family: DbSqlLikeMem vs external engine (or SQLite Native). Lower mean is better.
