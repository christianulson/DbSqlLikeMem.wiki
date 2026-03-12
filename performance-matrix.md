# Performance matrix

> All numeric values are normalized to **us**.
> Diff = OtherEngine - DbSqlLikeMem.
> :white_check_mark: means DbSqlLikeMem is faster. :x: means the external/native engine is faster.

## MySQL

| Feature | DbSqlLikeMem | Testcontainers | Diff | Result |
|---|---:|---:|---:|:---:|
| ConnectionOpen | 6,843 us | 709,900 us | 703,057 us | :white_check_mark: |
| CreateSchema | 28,032 us | 273.522,000 us | 273.493,968 us | :white_check_mark: |
| InsertSingle | 77,489 us | 123.435,700 us | 123.358,211 us | :white_check_mark: |
| InsertBatch100 | 2.327,825 us | 1.371.496,300 us | 1.369.168,475 us | :white_check_mark: |
| SelectByPk | 78,073 us | 120.626,200 us | 120.548,127 us | :white_check_mark: |
| SelectJoin | 181,833 us | 257.932,400 us | 257.750,567 us | :white_check_mark: |
| UpdateByPk | 96,835 us | 132.350,000 us | 132.253,165 us | :white_check_mark: |
| DeleteByPk | 124,069 us | 144.336,200 us | 144.212,131 us | :white_check_mark: |
| TransactionCommit | 73,292 us | 135.471,000 us | 135.397,708 us | :white_check_mark: |
| TransactionRollback | 75,682 us | 116.590,000 us | 116.514,318 us | :white_check_mark: |
| Upsert | 108,747 us | 131.425,600 us | 131.316,853 us | :white_check_mark: |
| SequenceNextValue | N/A | N/A | - | - |
| StringAggregate | 121,174 us | 148.998,900 us | 148.877,726 us | :white_check_mark: |
| DateScalar | 26,550 us | 1.530,300 us | 1.503,750 us | :white_check_mark: |
| ExecutionPlan | pending | N/A | - | - |

Source files:
- ./BenchmarkResults/DbSqlLikeMem.Benchmarks.Suites.MySql_DbSqlLikeMem_Benchmarks-report.html
- ./BenchmarkResults/DbSqlLikeMem.Benchmarks.Suites.MySql_Testcontainers_Benchmarks-report.html

## SQL Server

| Feature | DbSqlLikeMem | Testcontainers | Diff | Result |
|---|---:|---:|---:|:---:|
| ConnectionOpen | 5,817 us | 1,676 us | -4,141 us | :x: |
| CreateSchema | 27,200 us | 42.333,468 us | 42.306,268 us | :white_check_mark: |
| InsertSingle | 73,274 us | 34.190,358 us | 34.117,084 us | :white_check_mark: |
| InsertBatch100 | 2.175,488 us | 925.747,212 us | 923.571,724 us | :white_check_mark: |
| SelectByPk | 67,528 us | 41.466,976 us | 41.399,448 us | :white_check_mark: |
| SelectJoin | 197,738 us | 85.265,811 us | 85.068,073 us | :white_check_mark: |
| UpdateByPk | 233,409 us | 50.061,049 us | 49.827,640 us | :white_check_mark: |
| DeleteByPk | 277,963 us | 60.909,859 us | 60.631,896 us | :white_check_mark: |
| TransactionCommit | 83,188 us | 36.471,659 us | 36.388,471 us | :white_check_mark: |
| TransactionRollback | 74,818 us | 30.021,616 us | 29.946,798 us | :white_check_mark: |
| Upsert | 360,278 us | 51.715,131 us | 51.354,853 us | :white_check_mark: |
| SequenceNextValue | 37,906 us | 36.260,158 us | 36.222,252 us | :white_check_mark: |
| StringAggregate | 125,210 us | 50.009,552 us | 49.884,342 us | :white_check_mark: |
| DateScalar | 28,455 us | 1.040,089 us | 1.011,634 us | :white_check_mark: |
| ExecutionPlan | pending | N/A | - | - |

Source files:
- ./BenchmarkResults/DbSqlLikeMem.Benchmarks.Suites.SqlServer_DbSqlLikeMem_Benchmarks-report.html
- ./BenchmarkResults/DbSqlLikeMem.Benchmarks.Suites.SqlServer_Testcontainers_Benchmarks-report.html

## SQL Azure

| Feature | DbSqlLikeMem | External | Diff | Result |
|---|---:|---:|---:|:---:|
| ConnectionOpen | 8,313 us | pending | - | - |
| CreateSchema | 31,680 us | pending | - | - |
| InsertSingle | 85,750 us | pending | - | - |
| InsertBatch100 | 2.108,598 us | pending | - | - |
| SelectByPk | 72,695 us | pending | - | - |
| SelectJoin | 184,920 us | pending | - | - |
| UpdateByPk | 210,578 us | pending | - | - |
| DeleteByPk | 237,513 us | pending | - | - |
| TransactionCommit | 76,195 us | pending | - | - |
| TransactionRollback | 76,633 us | pending | - | - |
| Upsert | 312,503 us | pending | - | - |
| SequenceNextValue | 41,650 us | pending | - | - |
| StringAggregate | 133,804 us | pending | - | - |
| DateScalar | 27,721 us | pending | - | - |
| ExecutionPlan | pending | pending | - | - |

Source files:
- ./BenchmarkResults/DbSqlLikeMem.Benchmarks.Suites.SqlAzure_DbSqlLikeMem_Benchmarks-report.html

## Oracle

| Feature | DbSqlLikeMem | Testcontainers | Diff | Result |
|---|---:|---:|---:|:---:|
| ConnectionOpen | 5,870 us | 11,240 us | 5,370 us | :white_check_mark: |
| CreateSchema | 27,024 us | 63.760,510 us | 63.733,486 us | :white_check_mark: |
| InsertSingle | 69,453 us | 108.519,670 us | 108.450,217 us | :white_check_mark: |
| InsertBatch100 | 2.435,256 us | 678.801,150 us | 676.365,894 us | :white_check_mark: |
| SelectByPk | 81,008 us | 112.396,450 us | 112.315,442 us | :white_check_mark: |
| SelectJoin | 181,199 us | 235.138,140 us | 234.956,941 us | :white_check_mark: |
| UpdateByPk | 110,798 us | 120.851,930 us | 120.741,132 us | :white_check_mark: |
| DeleteByPk | 119,369 us | 123.571,220 us | 123.451,851 us | :white_check_mark: |
| TransactionCommit | 76,942 us | 113.600,130 us | 113.523,188 us | :white_check_mark: |
| TransactionRollback | 67,209 us | 115.080,790 us | 115.013,581 us | :white_check_mark: |
| Upsert | 260,871 us | 135.039,140 us | 134.778,269 us | :white_check_mark: |
| SequenceNextValue | 33,922 us | 24.312,280 us | 24.278,358 us | :white_check_mark: |
| StringAggregate | 180,736 us | 127.032,240 us | 126.851,504 us | :white_check_mark: |
| DateScalar | 31,912 us | 780,540 us | 748,628 us | :white_check_mark: |
| ExecutionPlan | pending | N/A | - | - |

Source files:
- ./BenchmarkResults/DbSqlLikeMem.Benchmarks.Suites.Oracle_DbSqlLikeMem_Benchmarks-report.html
- ./BenchmarkResults/DbSqlLikeMem.Benchmarks.Suites.Oracle_Testcontainers_Benchmarks-report.html

## PostgreSQL / Npgsql

| Feature | DbSqlLikeMem | Testcontainers | Diff | Result |
|---|---:|---:|---:|:---:|
| ConnectionOpen | 7,377 us | 0,340 us | -7,038 us | :x: |
| CreateSchema | 36,978 us | 5.200,627 us | 5.163,649 us | :white_check_mark: |
| InsertSingle | 92,009 us | 4.379,983 us | 4.287,974 us | :white_check_mark: |
| InsertBatch100 | 2.140,352 us | 71.661,346 us | 69.520,994 us | :white_check_mark: |
| SelectByPk | 77,593 us | 4.268,401 us | 4.190,808 us | :white_check_mark: |
| SelectJoin | 183,696 us | 8.371,700 us | 8.188,004 us | :white_check_mark: |
| UpdateByPk | 117,314 us | 5.086,535 us | 4.969,221 us | :white_check_mark: |
| DeleteByPk | 135,682 us | 6.062,455 us | 5.926,773 us | :white_check_mark: |
| TransactionCommit | 74,596 us | 5.094,122 us | 5.019,526 us | :white_check_mark: |
| TransactionRollback | 72,009 us | 4.826,785 us | 4.754,776 us | :white_check_mark: |
| Upsert | 129,429 us | 5.477,155 us | 5.347,726 us | :white_check_mark: |
| SequenceNextValue | 38,677 us | 2.614,092 us | 2.575,415 us | :white_check_mark: |
| StringAggregate | 129,815 us | 5.984,257 us | 5.854,442 us | :white_check_mark: |
| DateScalar | 26,889 us | 661,254 us | 634,365 us | :white_check_mark: |
| ExecutionPlan | pending | N/A | - | - |

Source files:
- ./BenchmarkResults/DbSqlLikeMem.Benchmarks.Suites.Npgsql_DbSqlLikeMem_Benchmarks-report.html
- ./BenchmarkResults/DbSqlLikeMem.Benchmarks.Suites.Npgsql_Testcontainers_Benchmarks-report.html

## SQLite

| Feature | DbSqlLikeMem | Native | Diff | Result |
|---|---:|---:|---:|:---:|
| ConnectionOpen | 7,350 us | 15,260 us | 7,910 us | :white_check_mark: |
| CreateSchema | 28,515 us | 95,100 us | 66,585 us | :white_check_mark: |
| InsertSingle | 82,806 us | 68,100 us | -14,706 us | :x: |
| InsertBatch100 | 2.343,207 us | 505,680 us | -1.837,527 us | :x: |
| SelectByPk | 75,297 us | 72,660 us | -2,637 us | :x: |
| SelectJoin | 196,536 us | 122,400 us | -74,136 us | :x: |
| UpdateByPk | 104,148 us | 73,690 us | -30,458 us | :x: |
| DeleteByPk | 120,750 us | 84,180 us | -36,570 us | :x: |
| TransactionCommit | 72,352 us | 77,490 us | 5,138 us | :white_check_mark: |
| TransactionRollback | 70,527 us | 73,670 us | 3,143 us | :white_check_mark: |
| Upsert | 106,933 us | 78,380 us | -28,553 us | :x: |
| SequenceNextValue | N/A | N/A | - | - |
| StringAggregate | 132,991 us | 85,180 us | -47,811 us | :x: |
| DateScalar | 26,656 us | 17,880 us | -8,776 us | :x: |
| ExecutionPlan | pending | N/A | - | - |

Source files:
- ./BenchmarkResults/DbSqlLikeMem.Benchmarks.Suites.Sqlite_DbSqlLikeMem_Benchmarks-report.html
- ./BenchmarkResults/DbSqlLikeMem.Benchmarks.Suites.Sqlite_Native_Benchmarks-report.html

## DB2

| Feature | DbSqlLikeMem | Testcontainers | Diff | Result |
|---|---:|---:|---:|:---:|
| ConnectionOpen | 3,360 us | 1.164.000,000 us | 1.163.996,640 us | :white_check_mark: |
| CreateSchema | 15,069 us | 2.191.000,000 us | 2.190.984,931 us | :white_check_mark: |
| InsertSingle | 35,289 us | 2.212.000,000 us | 2.211.964,711 us | :white_check_mark: |
| InsertBatch100 | 1.199,457 us | 2.201.000,000 us | 2.199.800,543 us | :white_check_mark: |
| SelectByPk | 35,380 us | 2.224.000,000 us | 2.223.964,620 us | :white_check_mark: |
| SelectJoin | 88,177 us | 2.189.000,000 us | 2.188.911,823 us | :white_check_mark: |
| UpdateByPk | 50,373 us | 2.185.000,000 us | 2.184.949,627 us | :white_check_mark: |
| DeleteByPk | 55,276 us | 2.222.000,000 us | 2.221.944,724 us | :white_check_mark: |
| TransactionCommit | 35,840 us | 2.170.000,000 us | 2.169.964,160 us | :white_check_mark: |
| TransactionRollback | 35,275 us | 2.192.000,000 us | 2.191.964,725 us | :white_check_mark: |
| Upsert | NA | 2.028.000,000 us | - | - |
| SequenceNextValue | 6,909 us | 1.210.000,000 us | 1.209.993,091 us | :white_check_mark: |
| StringAggregate | 72,055 us | 2.203.000,000 us | 2.202.927,945 us | :white_check_mark: |
| DateScalar | NA | 1.211.000,000 us | - | - |
| ExecutionPlan | pending | N/A | - | - |

Source files:
- ./BenchmarkResults/DbSqlLikeMem.Benchmarks.Suites.Db2_DbSqlLikeMem_Benchmarks-report.html
- ./BenchmarkResults/DbSqlLikeMem.Benchmarks.Suites.Db2_Testcontainers_Benchmarks-report.html

