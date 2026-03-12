# Performance matrix

> All numeric values are normalized to **us**.
> Diff = OtherEngine - DbSqlLikeMem.
> :white_check_mark: means DbSqlLikeMem is faster. :x: means the external/native engine is faster.

## MySQL

| Feature | DbSqlLikeMem | Testcontainers | Diff | Result |
|---|---:|---:|---:|:---:|
| ConnectionOpen | 4,281 us | 452,500 us | 448,219 us | :white_check_mark: |
| CreateSchema | 19,258 us | 211.794,000 us | 211.774,742 us | :white_check_mark: |
| InsertSingle | 51,257 us | 114.122,200 us | 114.070,943 us | :white_check_mark: |
| InsertBatch100 | 1.482,873 us | 1.148.892,700 us | 1.147.409,827 us | :white_check_mark: |
| SelectByPk | 44,875 us | 86.138,300 us | 86.093,425 us | :white_check_mark: |
| SelectJoin | 119,667 us | 212.514,400 us | 212.394,733 us | :white_check_mark: |
| UpdateByPk | 66,087 us | 121.569,100 us | 121.503,013 us | :white_check_mark: |
| DeleteByPk | 78,094 us | 126.712,000 us | 126.633,906 us | :white_check_mark: |
| TransactionCommit | 53,729 us | 102.848,300 us | 102.794,571 us | :white_check_mark: |
| TransactionRollback | 46,681 us | 110.127,500 us | 110.080,819 us | :white_check_mark: |
| Upsert | 69,534 us | 132.908,400 us | 132.838,866 us | :white_check_mark: |
| SequenceNextValue | N/A | N/A | - | - |
| StringAggregate | 83,501 us | 130.698,500 us | 130.614,999 us | :white_check_mark: |
| DateScalar | 16,687 us | 927,600 us | 910,913 us | :white_check_mark: |
| ExecutionPlan | pending | N/A | - | - |

Source files:
- ./BenchmarkResults/DbSqlLikeMem.Benchmarks.Suites.MySql_DbSqlLikeMem_Benchmarks-report.html
- ./BenchmarkResults/DbSqlLikeMem.Benchmarks.Suites.MySql_Testcontainers_Benchmarks-report.html

## SQL Server

| Feature | DbSqlLikeMem | Testcontainers | Diff | Result |
|---|---:|---:|---:|:---:|
| ConnectionOpen | 3,246 us | 0,928 us | -2,318 us | :x: |
| CreateSchema | 15,721 us | 35.912,098 us | 35.896,377 us | :white_check_mark: |
| InsertSingle | 35,344 us | 30.351,116 us | 30.315,772 us | :white_check_mark: |
| InsertBatch100 | 1.164,474 us | 859.670,604 us | 858.506,130 us | :white_check_mark: |
| SelectByPk | 34,409 us | 35.481,658 us | 35.447,249 us | :white_check_mark: |
| SelectJoin | 88,058 us | 83.640,433 us | 83.552,374 us | :white_check_mark: |
| UpdateByPk | 108,385 us | 41.133,704 us | 41.025,319 us | :white_check_mark: |
| DeleteByPk | 115,856 us | 51.697,975 us | 51.582,119 us | :white_check_mark: |
| TransactionCommit | 36,162 us | 31.439,858 us | 31.403,696 us | :white_check_mark: |
| TransactionRollback | 34,660 us | 23.210,289 us | 23.175,629 us | :white_check_mark: |
| Upsert | 150,661 us | 44.417,410 us | 44.266,749 us | :white_check_mark: |
| SequenceNextValue | 18,834 us | 31.788,004 us | 31.769,170 us | :white_check_mark: |
| StringAggregate | 60,469 us | 45.188,235 us | 45.127,766 us | :white_check_mark: |
| DateScalar | 12,808 us | 645,209 us | 632,401 us | :white_check_mark: |
| ExecutionPlan | pending | N/A | - | - |

Source files:
- ./BenchmarkResults/DbSqlLikeMem.Benchmarks.Suites.SqlServer_DbSqlLikeMem_Benchmarks-report.html
- ./BenchmarkResults/DbSqlLikeMem.Benchmarks.Suites.SqlServer_Testcontainers_Benchmarks-report.html

## SQL Azure

| Feature | DbSqlLikeMem | External | Diff | Result |
|---|---:|---:|---:|:---:|
| ConnectionOpen | 4,296 us | pending | - | - |
| CreateSchema | 16,369 us | pending | - | - |
| InsertSingle | 37,072 us | pending | - | - |
| InsertBatch100 | 1.212,257 us | pending | - | - |
| SelectByPk | 36,509 us | pending | - | - |
| SelectJoin | 89,948 us | pending | - | - |
| UpdateByPk | 112,212 us | pending | - | - |
| DeleteByPk | 117,615 us | pending | - | - |
| TransactionCommit | 37,918 us | pending | - | - |
| TransactionRollback | 36,637 us | pending | - | - |
| Upsert | 153,339 us | pending | - | - |
| SequenceNextValue | 20,364 us | pending | - | - |
| StringAggregate | 64,626 us | pending | - | - |
| DateScalar | 14,257 us | pending | - | - |
| ExecutionPlan | pending | pending | - | - |

Source files:
- ./BenchmarkResults/DbSqlLikeMem.Benchmarks.Suites.SqlAzure_DbSqlLikeMem_Benchmarks-report.html

## Oracle

| Feature | DbSqlLikeMem | Testcontainers | Diff | Result |
|---|---:|---:|---:|:---:|
| ConnectionOpen | 3,301 us | 5,991 us | 2,690 us | :white_check_mark: |
| CreateSchema | 15,319 us | 43.278,978 us | 43.263,659 us | :white_check_mark: |
| InsertSingle | 36,701 us | 96.076,573 us | 96.039,872 us | :white_check_mark: |
| InsertBatch100 | 1.467,293 us | 630.427,561 us | 628.960,268 us | :white_check_mark: |
| SelectByPk | 35,868 us | 101.756,136 us | 101.720,268 us | :white_check_mark: |
| SelectJoin | 91,174 us | 190.656,553 us | 190.565,379 us | :white_check_mark: |
| UpdateByPk | 52,584 us | 98.916,124 us | 98.863,540 us | :white_check_mark: |
| DeleteByPk | 59,944 us | 97.084,651 us | 97.024,707 us | :white_check_mark: |
| TransactionCommit | 38,005 us | 91.450,156 us | 91.412,151 us | :white_check_mark: |
| TransactionRollback | 38,210 us | 92.575,721 us | 92.537,511 us | :white_check_mark: |
| Upsert | 132,322 us | 107.013,895 us | 106.881,573 us | :white_check_mark: |
| SequenceNextValue | 18,076 us | 21.702,027 us | 21.683,951 us | :white_check_mark: |
| StringAggregate | 75,843 us | 103.140,523 us | 103.064,680 us | :white_check_mark: |
| DateScalar | 13,871 us | 478,028 us | 464,157 us | :white_check_mark: |
| ExecutionPlan | pending | N/A | - | - |

Source files:
- ./BenchmarkResults/DbSqlLikeMem.Benchmarks.Suites.Oracle_DbSqlLikeMem_Benchmarks-report.html
- ./BenchmarkResults/DbSqlLikeMem.Benchmarks.Suites.Oracle_Testcontainers_Benchmarks-report.html

## PostgreSQL / Npgsql

| Feature | DbSqlLikeMem | Testcontainers | Diff | Result |
|---|---:|---:|---:|:---:|
| ConnectionOpen | 3,750 us | 0,218 us | -3,532 us | :x: |
| CreateSchema | 15,531 us | 2.936,585 us | 2.921,054 us | :white_check_mark: |
| InsertSingle | 36,646 us | 2.638,431 us | 2.601,785 us | :white_check_mark: |
| InsertBatch100 | 1.212,967 us | 45.565,843 us | 44.352,876 us | :white_check_mark: |
| SelectByPk | 34,725 us | 2.564,506 us | 2.529,781 us | :white_check_mark: |
| SelectJoin | 89,122 us | 5.180,792 us | 5.091,670 us | :white_check_mark: |
| UpdateByPk | 49,822 us | 3.372,665 us | 3.322,843 us | :white_check_mark: |
| DeleteByPk | 57,775 us | 4.765,143 us | 4.707,368 us | :white_check_mark: |
| TransactionCommit | 36,681 us | 3.185,634 us | 3.148,953 us | :white_check_mark: |
| TransactionRollback | 35,747 us | 3.159,528 us | 3.123,781 us | :white_check_mark: |
| Upsert | 51,979 us | 4.520,258 us | 4.468,279 us | :white_check_mark: |
| SequenceNextValue | 18,146 us | 1.896,780 us | 1.878,634 us | :white_check_mark: |
| StringAggregate | 62,191 us | 3.495,198 us | 3.433,007 us | :white_check_mark: |
| DateScalar | 12,865 us | 437,705 us | 424,840 us | :white_check_mark: |
| ExecutionPlan | pending | N/A | - | - |

Source files:
- ./BenchmarkResults/DbSqlLikeMem.Benchmarks.Suites.Npgsql_DbSqlLikeMem_Benchmarks-report.html
- ./BenchmarkResults/DbSqlLikeMem.Benchmarks.Suites.Npgsql_Testcontainers_Benchmarks-report.html

## SQLite

| Feature | DbSqlLikeMem | Native | Diff | Result |
|---|---:|---:|---:|:---:|
| ConnectionOpen | 3,696 us | 9,867 us | 6,171 us | :white_check_mark: |
| CreateSchema | 15,243 us | 57,695 us | 42,452 us | :white_check_mark: |
| InsertSingle | 36,465 us | 41,067 us | 4,602 us | :white_check_mark: |
| InsertBatch100 | 1.181,119 us | 262,114 us | -919,005 us | :x: |
| SelectByPk | 34,756 us | 51,522 us | 16,766 us | :white_check_mark: |
| SelectJoin | 94,494 us | 84,483 us | -10,011 us | :x: |
| UpdateByPk | 53,258 us | 56,623 us | 3,365 us | :white_check_mark: |
| DeleteByPk | 57,200 us | 58,957 us | 1,757 us | :white_check_mark: |
| TransactionCommit | 36,792 us | 43,206 us | 6,414 us | :white_check_mark: |
| TransactionRollback | 36,031 us | 45,842 us | 9,811 us | :white_check_mark: |
| Upsert | 52,526 us | 44,880 us | -7,646 us | :x: |
| SequenceNextValue | N/A | N/A | - | - |
| StringAggregate | 65,223 us | 45,709 us | -19,514 us | :x: |
| DateScalar | 13,006 us | 10,594 us | -2,412 us | :x: |
| ExecutionPlan | pending | N/A | - | - |

Source files:
- ./BenchmarkResults/DbSqlLikeMem.Benchmarks.Suites.Sqlite_DbSqlLikeMem_Benchmarks-report.html
- ./BenchmarkResults/DbSqlLikeMem.Benchmarks.Suites.Sqlite_Native_Benchmarks-report.html

## DB2

| Feature | DbSqlLikeMem | Testcontainers | Diff | Result |
|---|---:|---:|---:|:---:|
| ConnectionOpen | 3,234 us | NA | - | - |
| CreateSchema | 14,557 us | NA | - | - |
| InsertSingle | 35,441 us | NA | - | - |
| InsertBatch100 | 1.230,168 us | NA | - | - |
| SelectByPk | 35,072 us | NA | - | - |
| SelectJoin | 88,110 us | NA | - | - |
| UpdateByPk | 50,275 us | NA | - | - |
| DeleteByPk | 55,665 us | NA | - | - |
| TransactionCommit | 36,473 us | NA | - | - |
| TransactionRollback | 49,258 us | NA | - | - |
| Upsert | NA | NA | - | - |
| SequenceNextValue | 6,914 us | NA | - | - |
| StringAggregate | 73,688 us | NA | - | - |
| DateScalar | NA | NA | - | - |
| ExecutionPlan | pending | N/A | - | - |

Source files:
- ./BenchmarkResults/DbSqlLikeMem.Benchmarks.Suites.Db2_DbSqlLikeMem_Benchmarks-report.html
- ./BenchmarkResults/DbSqlLikeMem.Benchmarks.Suites.Db2_Testcontainers_Benchmarks-report.html

