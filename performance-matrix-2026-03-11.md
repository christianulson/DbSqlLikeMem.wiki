# Performance matrix

> Gerado automaticamente a partir dos relatórios `*-report-github.md` do BenchmarkDotNet e do catálogo `benchmark-feature-map.json`.
> Percentual: valor positivo = app mais rápida; valor negativo = banco mais rápido.

## MySQL

| Feature | DbSqlLikeMem | Testcontainers | Diff | Percent | Result |
|---|---:|---:|---:|---:|:---:|
| ConnectionOpen | 6.843 μs | 709.9 μs | 703,057 us | 99,04% | :white_check_mark: |
| CreateSchema | 28.032 μs | 273,522.0 μs | 273.493,968 us | 99,99% | :white_check_mark: |
| InsertSingle | 77.489 μs | 123,435.7 μs | 123.358,211 us | 99,94% | :white_check_mark: |
| InsertBatch100 | 2,327.825 μs | 1,371,496.3 μs | 1.369.168,475 us | 99,83% | :white_check_mark: |
| SelectByPk | 78.073 μs | 120,626.2 μs | 120.548,127 us | 99,94% | :white_check_mark: |
| SelectJoin | 181.833 μs | 257,932.4 μs | 257.750,567 us | 99,93% | :white_check_mark: |
| UpdateByPk | 96.835 μs | 132,350.0 μs | 132.253,165 us | 99,93% | :white_check_mark: |
| DeleteByPk | 124.069 μs | 144,336.2 μs | 144.212,131 us | 99,91% | :white_check_mark: |
| TransactionCommit | 73.292 μs | 135,471.0 μs | 135.397,708 us | 99,95% | :white_check_mark: |
| TransactionRollback | 75.682 μs | 116,590.0 μs | 116.514,318 us | 99,94% | :white_check_mark: |
| Upsert | 108.747 μs | 131,425.6 μs | 131.316,853 us | 99,92% | :white_check_mark: |
| SequenceNextValue | N/A | N/A | - | - | - |
| StringAggregate | 121.174 μs | 148,998.9 μs | 148.877,726 us | 99,92% | :white_check_mark: |
| DateScalar | 26.550 μs | 1,530.3 μs | 1.503,750 us | 98,27% | :white_check_mark: |
| ExecutionPlan | pending | N/A | - | - | - |

Source files:
- ./../../docs/Wiki/BenchmarkResults/DbSqlLikeMem.Benchmarks.Suites.MySql_DbSqlLikeMem_Benchmarks-report.html
- ./../../docs/Wiki/BenchmarkResults/DbSqlLikeMem.Benchmarks.Suites.MySql_Testcontainers_Benchmarks-report.html

## SQL Server

| Feature | DbSqlLikeMem | Testcontainers | Diff | Percent | Result |
|---|---:|---:|---:|---:|:---:|
| ConnectionOpen | 5.817 μs | 1.676 μs | -4,141 us | -247,08% | :x: |
| CreateSchema | 27.200 μs | 42,333.468 μs | 42.306,268 us | 99,94% | :white_check_mark: |
| InsertSingle | 73.274 μs | 34,190.358 μs | 34.117,084 us | 99,79% | :white_check_mark: |
| InsertBatch100 | 2,175.488 μs | 925,747.212 μs | 923.571,724 us | 99,77% | :white_check_mark: |
| SelectByPk | 67.528 μs | 41,466.976 μs | 41.399,448 us | 99,84% | :white_check_mark: |
| SelectJoin | 197.738 μs | 85,265.811 μs | 85.068,073 us | 99,77% | :white_check_mark: |
| UpdateByPk | 233.409 μs | 50,061.049 μs | 49.827,640 us | 99,53% | :white_check_mark: |
| DeleteByPk | 277.963 μs | 60,909.859 μs | 60.631,896 us | 99,54% | :white_check_mark: |
| TransactionCommit | 83.188 μs | 36,471.659 μs | 36.388,471 us | 99,77% | :white_check_mark: |
| TransactionRollback | 74.818 μs | 30,021.616 μs | 29.946,798 us | 99,75% | :white_check_mark: |
| Upsert | 360.278 μs | 51,715.131 μs | 51.354,853 us | 99,3% | :white_check_mark: |
| SequenceNextValue | 37.906 μs | 36,260.158 μs | 36.222,252 us | 99,9% | :white_check_mark: |
| StringAggregate | 125.210 μs | 50,009.552 μs | 49.884,342 us | 99,75% | :white_check_mark: |
| DateScalar | 28.455 μs | 1,040.089 μs | 1.011,634 us | 97,26% | :white_check_mark: |
| ExecutionPlan | pending | N/A | - | - | - |

Source files:
- ./../../docs/Wiki/BenchmarkResults/DbSqlLikeMem.Benchmarks.Suites.SqlServer_DbSqlLikeMem_Benchmarks-report.html
- ./../../docs/Wiki/BenchmarkResults/DbSqlLikeMem.Benchmarks.Suites.SqlServer_Testcontainers_Benchmarks-report.html

## SQL Azure

| Feature | DbSqlLikeMem | External | Diff | Percent | Result |
|---|---:|---:|---:|---:|:---:|
| ConnectionOpen | 8.313 μs | N/A | - | - | - |
| CreateSchema | 31.680 μs | N/A | - | - | - |
| InsertSingle | 85.750 μs | N/A | - | - | - |
| InsertBatch100 | 2,108.598 μs | N/A | - | - | - |
| SelectByPk | 72.695 μs | N/A | - | - | - |
| SelectJoin | 184.920 μs | N/A | - | - | - |
| UpdateByPk | 210.578 μs | N/A | - | - | - |
| DeleteByPk | 237.513 μs | N/A | - | - | - |
| TransactionCommit | 76.195 μs | N/A | - | - | - |
| TransactionRollback | 76.633 μs | N/A | - | - | - |
| Upsert | 312.503 μs | N/A | - | - | - |
| SequenceNextValue | 41.650 μs | N/A | - | - | - |
| StringAggregate | 133.804 μs | N/A | - | - | - |
| DateScalar | 27.721 μs | N/A | - | - | - |
| ExecutionPlan | pending | N/A | - | - | - |

Source files:
- ./../../docs/Wiki/BenchmarkResults/DbSqlLikeMem.Benchmarks.Suites.SqlAzure_DbSqlLikeMem_Benchmarks-report.html

## Oracle

| Feature | DbSqlLikeMem | Testcontainers | Diff | Percent | Result |
|---|---:|---:|---:|---:|:---:|
| ConnectionOpen | 5.870 μs | 11.24 μs | 5,370 us | 47,78% | :white_check_mark: |
| CreateSchema | 27.024 μs | 63,760.51 μs | 63.733,486 us | 99,96% | :white_check_mark: |
| InsertSingle | 69.453 μs | 108,519.67 μs | 108.450,217 us | 99,94% | :white_check_mark: |
| InsertBatch100 | 2,435.256 μs | 678,801.15 μs | 676.365,894 us | 99,64% | :white_check_mark: |
| SelectByPk | 81.008 μs | 112,396.45 μs | 112.315,442 us | 99,93% | :white_check_mark: |
| SelectJoin | 181.199 μs | 235,138.14 μs | 234.956,941 us | 99,92% | :white_check_mark: |
| UpdateByPk | 110.798 μs | 120,851.93 μs | 120.741,132 us | 99,91% | :white_check_mark: |
| DeleteByPk | 119.369 μs | 123,571.22 μs | 123.451,851 us | 99,9% | :white_check_mark: |
| TransactionCommit | 76.942 μs | 113,600.13 μs | 113.523,188 us | 99,93% | :white_check_mark: |
| TransactionRollback | 67.209 μs | 115,080.79 μs | 115.013,581 us | 99,94% | :white_check_mark: |
| Upsert | 260.871 μs | 135,039.14 μs | 134.778,269 us | 99,81% | :white_check_mark: |
| SequenceNextValue | 33.922 μs | 24,312.28 μs | 24.278,358 us | 99,86% | :white_check_mark: |
| StringAggregate | 180.736 μs | 127,032.24 μs | 126.851,504 us | 99,86% | :white_check_mark: |
| DateScalar | 31.912 μs | 780.54 μs | 748,628 us | 95,91% | :white_check_mark: |
| ExecutionPlan | pending | N/A | - | - | - |

Source files:
- ./../../docs/Wiki/BenchmarkResults/DbSqlLikeMem.Benchmarks.Suites.Oracle_DbSqlLikeMem_Benchmarks-report.html
- ./../../docs/Wiki/BenchmarkResults/DbSqlLikeMem.Benchmarks.Suites.Oracle_Testcontainers_Benchmarks-report.html

## PostgreSQL / Npgsql

| Feature | DbSqlLikeMem | Testcontainers | Diff | Percent | Result |
|---|---:|---:|---:|---:|:---:|
| ConnectionOpen | 7.377 μs | 339.5 ns | -7,038 us | -2072,9% | :x: |
| CreateSchema | 36.978 μs | 5,200,626.6 ns | 5.163,649 us | 99,29% | :white_check_mark: |
| InsertSingle | 92.009 μs | 4,379,982.5 ns | 4.287,974 us | 97,9% | :white_check_mark: |
| InsertBatch100 | 2,140.352 μs | 71,661,345.5 ns | 69.520,994 us | 97,01% | :white_check_mark: |
| SelectByPk | 77.593 μs | 4,268,401.1 ns | 4.190,808 us | 98,18% | :white_check_mark: |
| SelectJoin | 183.696 μs | 8,371,700.0 ns | 8.188,004 us | 97,81% | :white_check_mark: |
| UpdateByPk | 117.314 μs | 5,086,534.9 ns | 4.969,221 us | 97,69% | :white_check_mark: |
| DeleteByPk | 135.682 μs | 6,062,454.9 ns | 5.926,773 us | 97,76% | :white_check_mark: |
| TransactionCommit | 74.596 μs | 5,094,122.2 ns | 5.019,526 us | 98,54% | :white_check_mark: |
| TransactionRollback | 72.009 μs | 4,826,785.0 ns | 4.754,776 us | 98,51% | :white_check_mark: |
| Upsert | 129.429 μs | 5,477,155.0 ns | 5.347,726 us | 97,64% | :white_check_mark: |
| SequenceNextValue | 38.677 μs | 2,614,092.1 ns | 2.575,415 us | 98,52% | :white_check_mark: |
| StringAggregate | 129.815 μs | 5,984,256.6 ns | 5.854,442 us | 97,83% | :white_check_mark: |
| DateScalar | 26.889 μs | 661,254.3 ns | 634,365 us | 95,93% | :white_check_mark: |
| ExecutionPlan | pending | N/A | - | - | - |

Source files:
- ./../../docs/Wiki/BenchmarkResults/DbSqlLikeMem.Benchmarks.Suites.Npgsql_DbSqlLikeMem_Benchmarks-report.html
- ./../../docs/Wiki/BenchmarkResults/DbSqlLikeMem.Benchmarks.Suites.Npgsql_Testcontainers_Benchmarks-report.html

## SQLite

| Feature | DbSqlLikeMem | Native | Diff | Percent | Result |
|---|---:|---:|---:|---:|:---:|
| ConnectionOpen | 7.350 μs | 15.26 μs | 7,910 us | 51,83% | :white_check_mark: |
| CreateSchema | 28.515 μs | 95.10 μs | 66,585 us | 70,02% | :white_check_mark: |
| InsertSingle | 82.806 μs | 68.10 μs | -14,706 us | -21,59% | :x: |
| InsertBatch100 | 2,343.207 μs | 505.68 μs | -1.837,527 us | -363,38% | :x: |
| SelectByPk | 75.297 μs | 72.66 μs | -2,637 us | -3,63% | :x: |
| SelectJoin | 196.536 μs | 122.40 μs | -74,136 us | -60,57% | :x: |
| UpdateByPk | 104.148 μs | 73.69 μs | -30,458 us | -41,33% | :x: |
| DeleteByPk | 120.750 μs | 84.18 μs | -36,570 us | -43,44% | :x: |
| TransactionCommit | 72.352 μs | 77.49 μs | 5,138 us | 6,63% | :white_check_mark: |
| TransactionRollback | 70.527 μs | 73.67 μs | 3,143 us | 4,27% | :white_check_mark: |
| Upsert | 106.933 μs | 78.38 μs | -28,553 us | -36,43% | :x: |
| SequenceNextValue | N/A | N/A | - | - | - |
| StringAggregate | 132.991 μs | 85.18 μs | -47,811 us | -56,13% | :x: |
| DateScalar | 26.656 μs | 17.88 μs | -8,776 us | -49,08% | :x: |
| ExecutionPlan | pending | N/A | - | - | - |

Source files:
- ./../../docs/Wiki/BenchmarkResults/DbSqlLikeMem.Benchmarks.Suites.Sqlite_DbSqlLikeMem_Benchmarks-report.html
- ./../../docs/Wiki/BenchmarkResults/DbSqlLikeMem.Benchmarks.Suites.Sqlite_Native_Benchmarks-report.html

## DB2

| Feature | DbSqlLikeMem | Testcontainers | Diff | Percent | Result |
|---|---:|---:|---:|---:|:---:|
| ConnectionOpen | 3.360 μs | 1.164 s | 1.163.996,640 us | 100% | :white_check_mark: |
| CreateSchema | 15.069 μs | 2.191 s | 2.190.984,931 us | 100% | :white_check_mark: |
| InsertSingle | 35.289 μs | 2.212 s | 2.211.964,711 us | 100% | :white_check_mark: |
| InsertBatch100 | 1,199.457 μs | 2.201 s | 2.199.800,543 us | 99,95% | :white_check_mark: |
| SelectByPk | 35.380 μs | 2.224 s | 2.223.964,620 us | 100% | :white_check_mark: |
| SelectJoin | 88.177 μs | 2.189 s | 2.188.911,823 us | 100% | :white_check_mark: |
| UpdateByPk | 50.373 μs | 2.185 s | 2.184.949,627 us | 100% | :white_check_mark: |
| DeleteByPk | 55.276 μs | 2.222 s | 2.221.944,724 us | 100% | :white_check_mark: |
| TransactionCommit | 35.840 μs | 2.170 s | 2.169.964,160 us | 100% | :white_check_mark: |
| TransactionRollback | 35.275 μs | 2.192 s | 2.191.964,725 us | 100% | :white_check_mark: |
| Upsert | NA | 2.028 s | - | - | - |
| SequenceNextValue | 6.909 μs | 1.210 s | 1.209.993,091 us | 100% | :white_check_mark: |
| StringAggregate | 72.055 μs | 2.203 s | 2.202.927,945 us | 100% | :white_check_mark: |
| DateScalar | NA | 1.211 s | - | - | - |
| ExecutionPlan | pending | N/A | - | - | - |

Source files:
- ./../../docs/Wiki/BenchmarkResults/DbSqlLikeMem.Benchmarks.Suites.Db2_DbSqlLikeMem_Benchmarks-report.html
- ./../../docs/Wiki/BenchmarkResults/DbSqlLikeMem.Benchmarks.Suites.Db2_Testcontainers_Benchmarks-report.html

