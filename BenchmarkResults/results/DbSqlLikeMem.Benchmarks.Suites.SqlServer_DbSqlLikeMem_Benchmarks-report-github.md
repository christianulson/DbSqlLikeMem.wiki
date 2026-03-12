```

BenchmarkDotNet v0.15.8, Windows 11 (10.0.26200.8037/25H2/2025Update/HudsonValley2)
Intel Core Ultra 9 285H 2.90GHz, 1 CPU, 16 logical and 16 physical cores
.NET SDK 10.0.200
  [Host]     : .NET 8.0.25 (8.0.25, 8.0.2526.11203), X64 RyuJIT x86-64-v3
  Job-ZDAPPP : .NET 8.0.25 (8.0.25, 8.0.2526.11203), X64 RyuJIT x86-64-v3

IterationCount=3  LaunchCount=1  RunStrategy=Throughput  
WarmupCount=1  

```
| Method                         | Mean [μs]    | Error [μs]   | StdDev [μs] | Median [μs]  | Gen0     | Gen1     | Allocated [KB] |
|------------------------------- |-------------:|-------------:|------------:|-------------:|---------:|---------:|---------------:|
| CteSimple                      |    56.757 μs |   118.921 μs |   6.5185 μs |    57.629 μs |   7.0801 |   6.8359 |       89.38 KB |
| WindowRowNumber                |   100.919 μs |   320.133 μs |  17.5476 μs |   100.549 μs |  11.2305 |  10.7422 |      141.52 KB |
| WindowLag                      |    99.184 μs |   204.337 μs |  11.2004 μs |   102.302 μs |  11.2305 |  10.7422 |      142.19 KB |
| InsertBatch10                  |   191.648 μs | 1,240.596 μs |  68.0012 μs |   160.438 μs |  20.5078 |  19.5313 |      254.92 KB |
| BatchInsert10                  |   175.731 μs |   572.858 μs |  31.4003 μs |   174.287 μs |  20.5078 |  19.5313 |      256.96 KB |
| BatchInsert100                 | 1,133.019 μs |   855.018 μs |  46.8664 μs | 1,135.835 μs | 179.6875 | 177.7344 |      2222.8 KB |
| BatchMixedReadWrite            |   170.964 μs | 1,263.215 μs |  69.2411 μs |   145.200 μs |  15.6250 |   7.8125 |      194.52 KB |
| BatchScalar                    |    97.449 μs |   776.015 μs |  42.5360 μs |    81.622 μs |   9.7656 |   4.8828 |         120 KB |
| BatchNonQuery                  |   155.302 μs |   816.082 μs |  44.7322 μs |   154.576 μs |  15.6250 |  15.1367 |      192.33 KB |
| RowCountAfterInsert            |    24.280 μs |    98.209 μs |   5.3832 μs |    24.885 μs |   3.6621 |   3.5400 |       46.23 KB |
| RowCountAfterUpdate            |    30.767 μs |    25.863 μs |   1.4176 μs |    30.119 μs |   5.2490 |   5.1270 |       65.42 KB |
| RowCountAfterSelect            |    46.415 μs |    74.472 μs |   4.0820 μs |    46.855 μs |   6.8359 |   6.5918 |        86.6 KB |
| ConnectionOpen                 |     2.875 μs |     1.447 μs |   0.0793 μs |     2.864 μs |   1.5068 |   0.0725 |        18.5 KB |
| CreateSchema                   |    13.289 μs |     2.302 μs |   0.1262 μs |    13.259 μs |   3.0060 |   0.1678 |       36.85 KB |
| InsertSingle                   |    45.201 μs |   244.943 μs |  13.4261 μs |    42.461 μs |   5.6152 |   2.6855 |       71.63 KB |
| InsertBatch100                 | 1,197.866 μs | 1,385.070 μs |  75.9204 μs | 1,238.917 μs | 179.6875 | 177.7344 |     2220.76 KB |
| InsertBatch100Parallel         |           NA |           NA |          NA |           NA |       NA |       NA |             NA |
| SelectByPk                     |    53.310 μs |   361.422 μs |  19.8107 μs |    46.183 μs |   5.6152 |   2.6855 |       71.62 KB |
| SelectJoin                     |   110.572 μs |   315.751 μs |  17.3074 μs |   107.897 μs |  12.6953 |   6.3477 |      157.58 KB |
| UpdateByPk                     |   187.877 μs | 1,482.604 μs |  81.2665 μs |   149.005 μs |  13.6719 |   4.3945 |      172.19 KB |
| DeleteByPk                     |   174.086 μs | 1,071.807 μs |  58.7494 μs |   152.223 μs |  15.1367 |   7.3242 |      187.29 KB |
| StringAggregateOrdered         |   154.829 μs |   677.327 μs |  37.1266 μs |   148.928 μs |  15.6250 |   7.8125 |       192.5 KB |
| StringAggregateDistinct        |   144.053 μs |   857.781 μs |  47.0179 μs |   128.338 μs |  15.1367 |  14.6484 |      191.04 KB |
| StringAggregateCustomSeparator |   163.245 μs | 1,197.581 μs |  65.6434 μs |   143.099 μs |  13.6719 |   4.3945 |      170.19 KB |
| StringAggregateLargeGroup      | 1,008.068 μs | 7,191.370 μs | 394.1833 μs |   891.252 μs |  97.6563 |  93.7500 |     1204.22 KB |
| Upsert                         |   183.310 μs |   881.706 μs |  48.3293 μs |   163.268 μs |  18.0664 |   0.4883 |      221.96 KB |
| SequenceNextValue              |    21.727 μs |   104.508 μs |   5.7284 μs |    20.673 μs |   3.9063 |   0.1221 |       48.43 KB |
| StringAggregate                |   106.384 μs |   598.682 μs |  32.8158 μs |   104.260 μs |   9.2773 |   8.7891 |      117.33 KB |
| DateScalar                     |    11.643 μs |    18.720 μs |   1.0261 μs |    11.143 μs |   3.1738 |   0.1831 |       39.36 KB |
| JsonScalarRead                 |    19.601 μs |    53.993 μs |   2.9596 μs |    19.846 μs |   3.5400 |   0.1221 |       44.66 KB |
| JsonPathRead                   |    20.378 μs |    68.934 μs |   3.7785 μs |    18.894 μs |   3.6621 |   0.2441 |       45.42 KB |
| TemporalCurrentTimestamp       |    12.707 μs |    34.918 μs |   1.9140 μs |    12.319 μs |   3.1738 |   0.1831 |       39.36 KB |
| TemporalDateAdd                |    19.180 μs |     8.674 μs |   0.4754 μs |    19.005 μs |   4.4556 |   0.2747 |       54.73 KB |
| TemporalNowWhere               |    47.958 μs |   141.692 μs |   7.7666 μs |    48.318 μs |   6.1035 |   2.4414 |       76.34 KB |
| TemporalNowOrderBy             |    51.984 μs |   185.139 μs |  10.1481 μs |    48.248 μs |   7.8125 |   7.3242 |       97.67 KB |
| SavepointCreate                |           NA |           NA |          NA |           NA |       NA |       NA |             NA |
| RollbackToSavepoint            |           NA |           NA |          NA |           NA |       NA |       NA |             NA |
| ReleaseSavepoint               |           NA |           NA |          NA |           NA |       NA |       NA |             NA |
| NestedSavepointFlow            |           NA |           NA |          NA |           NA |       NA |       NA |             NA |
| TransactionCommit              |    43.134 μs |   242.240 μs |  13.2780 μs |    40.646 μs |   5.8594 |   2.4414 |       73.67 KB |
| TransactionRollback            |    43.588 μs |   193.699 μs |  10.6173 μs |    44.097 μs |   5.6152 |   2.6855 |       71.31 KB |

Benchmarks with issues:
  SqlServer_DbSqlLikeMem_Benchmarks.InsertBatch100Parallel: Job-ZDAPPP(IterationCount=3, LaunchCount=1, RunStrategy=Throughput, WarmupCount=1)
  SqlServer_DbSqlLikeMem_Benchmarks.SavepointCreate: Job-ZDAPPP(IterationCount=3, LaunchCount=1, RunStrategy=Throughput, WarmupCount=1)
  SqlServer_DbSqlLikeMem_Benchmarks.RollbackToSavepoint: Job-ZDAPPP(IterationCount=3, LaunchCount=1, RunStrategy=Throughput, WarmupCount=1)
  SqlServer_DbSqlLikeMem_Benchmarks.ReleaseSavepoint: Job-ZDAPPP(IterationCount=3, LaunchCount=1, RunStrategy=Throughput, WarmupCount=1)
  SqlServer_DbSqlLikeMem_Benchmarks.NestedSavepointFlow: Job-ZDAPPP(IterationCount=3, LaunchCount=1, RunStrategy=Throughput, WarmupCount=1)
