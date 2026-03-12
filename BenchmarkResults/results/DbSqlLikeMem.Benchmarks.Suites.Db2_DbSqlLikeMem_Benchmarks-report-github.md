```

BenchmarkDotNet v0.15.8, Windows 11 (10.0.26200.8037/25H2/2025Update/HudsonValley2)
Intel Core Ultra 9 285H 2.90GHz, 1 CPU, 16 logical and 16 physical cores
.NET SDK 10.0.200
  [Host]     : .NET 8.0.25 (8.0.25, 8.0.2526.11203), X64 RyuJIT x86-64-v3
  Job-ZDAPPP : .NET 8.0.25 (8.0.25, 8.0.2526.11203), X64 RyuJIT x86-64-v3

IterationCount=3  LaunchCount=1  RunStrategy=Throughput  
WarmupCount=1  

```
| Method                         | Mean [μs]    | Error [μs]    | StdDev [μs] | Gen0     | Gen1    | Allocated [KB] |
|------------------------------- |-------------:|--------------:|------------:|---------:|--------:|---------------:|
| CteSimple                      |   118.292 μs |   968.5786 μs |  53.0911 μs |   7.3242 |  6.8359 |       94.79 KB |
| WindowRowNumber                |   114.632 μs |   263.7948 μs |  14.4595 μs |  12.2070 | 11.7188 |      154.75 KB |
| WindowLag                      |   121.455 μs |   498.7376 μs |  27.3375 μs |  12.2070 | 11.7188 |       154.9 KB |
| InsertBatch10                  |   190.875 μs |   600.2055 μs |  32.8993 μs |  21.4844 | 10.7422 |      265.63 KB |
| BatchInsert10                  |   180.264 μs |    86.6509 μs |   4.7496 μs |  21.4844 | 10.7422 |      267.72 KB |
| BatchInsert100                 | 1,735.279 μs |   892.8608 μs |  48.9407 μs | 187.5000 | 93.7500 |     2320.75 KB |
| BatchMixedReadWrite            |   112.159 μs |   637.2935 μs |  34.9322 μs |   9.7656 |  9.2773 |      120.18 KB |
| BatchScalar                    |   101.593 μs |   578.9531 μs |  31.7344 μs |  10.2539 |  4.8828 |      126.74 KB |
| BatchNonQuery                  |   205.554 μs | 1,551.0307 μs |  85.0172 μs |  10.7422 |  9.7656 |      132.51 KB |
| RowCountAfterInsert            |    33.128 μs |    39.0504 μs |   2.1405 μs |   3.7842 |  3.6621 |        46.7 KB |
| RowCountAfterUpdate            |    48.723 μs |   107.4413 μs |   5.8892 μs |   5.3711 |  5.1270 |       67.76 KB |
| RowCountAfterSelect            |    49.912 μs |   119.2602 μs |   6.5371 μs |   7.0801 |  6.8359 |       87.81 KB |
| ConnectionOpen                 |     3.972 μs |     0.6077 μs |   0.0333 μs |   1.5068 |  0.0725 |       18.48 KB |
| CreateSchema                   |    22.489 μs |    19.1093 μs |   1.0474 μs |   2.9144 |  0.1678 |       35.84 KB |
| InsertSingle                   |    51.530 μs |   264.2026 μs |  14.4818 μs |   5.8594 |  2.1973 |       73.67 KB |
| InsertBatch100                 | 1,764.562 μs | 1,507.8931 μs |  82.6527 μs | 187.5000 | 93.7500 |     2318.71 KB |
| InsertBatch100Parallel         |           NA |            NA |          NA |       NA |      NA |             NA |
| SelectByPk                     |    56.104 μs |   308.3226 μs |  16.9002 μs |   6.1035 |  2.4414 |       75.31 KB |
| SelectJoin                     |   125.197 μs |   178.0733 μs |   9.7608 μs |  13.1836 |  6.3477 |      163.56 KB |
| UpdateByPk                     |    56.780 μs |    72.2083 μs |   3.9580 μs |   7.8125 |  7.5684 |       96.38 KB |
| DeleteByPk                     |    98.527 μs |   640.0298 μs |  35.0822 μs |   8.7891 |  8.3008 |      109.03 KB |
| StringAggregateOrdered         |    97.242 μs |   295.5243 μs |  16.1987 μs |  11.2305 |  5.3711 |      140.21 KB |
| StringAggregateDistinct        |    94.092 μs |   339.4630 μs |  18.6071 μs |  12.2070 | 11.7188 |      154.53 KB |
| StringAggregateCustomSeparator |    93.419 μs |   615.1190 μs |  33.7167 μs |   9.2773 |  4.3945 |      115.94 KB |
| StringAggregateLargeGroup      |   753.894 μs |    99.7740 μs |   5.4689 μs | 101.5625 | 50.7813 |     1245.23 KB |
| Upsert                         |           NA |            NA |          NA |       NA |      NA |             NA |
| SequenceNextValue              |     7.130 μs |     2.8524 μs |   0.1564 μs |   2.1286 |  0.1068 |       26.16 KB |
| StringAggregate                |   101.540 μs |   368.3100 μs |  20.1883 μs |  11.2305 |  5.3711 |      140.21 KB |
| DateScalar                     |           NA |            NA |          NA |       NA |      NA |             NA |
| JsonScalarRead                 |           NA |            NA |          NA |       NA |      NA |             NA |
| JsonPathRead                   |           NA |            NA |          NA |       NA |      NA |             NA |
| TemporalCurrentTimestamp       |           NA |            NA |          NA |       NA |      NA |             NA |
| TemporalDateAdd                |           NA |            NA |          NA |       NA |      NA |             NA |
| TemporalNowWhere               |           NA |            NA |          NA |       NA |      NA |             NA |
| TemporalNowOrderBy             |           NA |            NA |          NA |       NA |      NA |             NA |
| SavepointCreate                |     4.648 μs |    13.2477 μs |   0.7261 μs |   1.6785 |  0.0839 |        20.6 KB |
| RollbackToSavepoint            |    89.866 μs |   547.4564 μs |  30.0079 μs |   7.8125 |  3.9063 |      100.32 KB |
| ReleaseSavepoint               |     4.785 μs |    13.0156 μs |   0.7134 μs |   1.7624 |  0.0839 |       21.66 KB |
| NestedSavepointFlow            |   100.304 μs |   631.0871 μs |  34.5920 μs |  10.2539 |  4.8828 |      126.27 KB |
| TransactionCommit              |    50.515 μs |   268.2031 μs |  14.7011 μs |   6.1035 |  2.1973 |       75.71 KB |
| TransactionRollback            |    44.780 μs |   250.0829 μs |  13.7079 μs |   5.8594 |  2.4414 |        73.3 KB |

Benchmarks with issues:
  Db2_DbSqlLikeMem_Benchmarks.InsertBatch100Parallel: Job-ZDAPPP(IterationCount=3, LaunchCount=1, RunStrategy=Throughput, WarmupCount=1)
  Db2_DbSqlLikeMem_Benchmarks.Upsert: Job-ZDAPPP(IterationCount=3, LaunchCount=1, RunStrategy=Throughput, WarmupCount=1)
  Db2_DbSqlLikeMem_Benchmarks.DateScalar: Job-ZDAPPP(IterationCount=3, LaunchCount=1, RunStrategy=Throughput, WarmupCount=1)
  Db2_DbSqlLikeMem_Benchmarks.JsonScalarRead: Job-ZDAPPP(IterationCount=3, LaunchCount=1, RunStrategy=Throughput, WarmupCount=1)
  Db2_DbSqlLikeMem_Benchmarks.JsonPathRead: Job-ZDAPPP(IterationCount=3, LaunchCount=1, RunStrategy=Throughput, WarmupCount=1)
  Db2_DbSqlLikeMem_Benchmarks.TemporalCurrentTimestamp: Job-ZDAPPP(IterationCount=3, LaunchCount=1, RunStrategy=Throughput, WarmupCount=1)
  Db2_DbSqlLikeMem_Benchmarks.TemporalDateAdd: Job-ZDAPPP(IterationCount=3, LaunchCount=1, RunStrategy=Throughput, WarmupCount=1)
  Db2_DbSqlLikeMem_Benchmarks.TemporalNowWhere: Job-ZDAPPP(IterationCount=3, LaunchCount=1, RunStrategy=Throughput, WarmupCount=1)
  Db2_DbSqlLikeMem_Benchmarks.TemporalNowOrderBy: Job-ZDAPPP(IterationCount=3, LaunchCount=1, RunStrategy=Throughput, WarmupCount=1)
