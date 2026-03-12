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
| CteSimple                      |    50.258 μs |   156.147 μs |   8.5589 μs |    53.396 μs |   7.5684 |   7.3242 |       93.65 KB |
| WindowRowNumber                |   100.643 μs |   297.814 μs |  16.3242 μs |    97.124 μs |  11.7188 |  11.2305 |      146.11 KB |
| WindowLag                      |    96.841 μs |   264.214 μs |  14.4825 μs |    93.943 μs |  11.7188 |  11.2305 |      146.76 KB |
| InsertBatch10                  |   158.811 μs |   475.658 μs |  26.0724 μs |   155.755 μs |  20.5078 |  19.5313 |      260.52 KB |
| BatchInsert10                  |   214.487 μs | 1,537.273 μs |  84.2631 μs |   182.841 μs |  20.5078 |  19.5313 |      262.56 KB |
| BatchInsert100                 | 1,167.847 μs |   104.465 μs |   5.7261 μs | 1,168.007 μs | 181.6406 | 179.6875 |     2241.76 KB |
| BatchMixedReadWrite            |   169.772 μs |   811.629 μs |  44.4881 μs |   147.649 μs |  16.1133 |   7.8125 |      199.08 KB |
| BatchScalar                    |    97.904 μs |   477.412 μs |  26.1686 μs |    92.386 μs |   9.7656 |   4.8828 |      124.56 KB |
| BatchNonQuery                  |   148.801 μs |   502.234 μs |  27.5291 μs |   146.803 μs |  15.6250 |   9.2773 |      197.04 KB |
| RowCountAfterInsert            |    24.267 μs |    31.817 μs |   1.7440 μs |    23.293 μs |   4.0283 |   2.9297 |       50.35 KB |
| RowCountAfterUpdate            |    42.623 μs |   133.607 μs |   7.3235 μs |    42.806 μs |   5.6152 |   5.3711 |       69.68 KB |
| RowCountAfterSelect            |    48.175 μs |    78.611 μs |   4.3090 μs |    50.466 μs |   7.3242 |   7.0801 |       91.02 KB |
| ConnectionOpen                 |     3.841 μs |     2.941 μs |   0.1612 μs |     3.765 μs |   1.8082 |   0.0916 |       22.17 KB |
| CreateSchema                   |    14.159 μs |     1.516 μs |   0.0831 μs |    14.205 μs |   3.3417 |   0.1831 |       41.12 KB |
| InsertSingle                   |    43.641 μs |   208.433 μs |  11.4249 μs |    42.294 μs |   6.1035 |   2.4414 |        75.9 KB |
| InsertBatch100                 | 1,232.921 μs | 1,197.983 μs |  65.6655 μs | 1,197.020 μs | 181.6406 | 179.6875 |     2239.72 KB |
| InsertBatch100Parallel         |           NA |           NA |          NA |           NA |       NA |       NA |             NA |
| SelectByPk                     |    47.697 μs |   329.298 μs |  18.0499 μs |    42.545 μs |   6.1035 |   2.4414 |       75.88 KB |
| SelectJoin                     |   111.886 μs |   429.201 μs |  23.5259 μs |   104.528 μs |  13.1836 |   6.3477 |      162.44 KB |
| UpdateByPk                     |   220.973 μs | 2,003.675 μs | 109.8282 μs |   181.782 μs |  14.1602 |   4.8828 |      176.61 KB |
| DeleteByPk                     |   172.174 μs | 1,271.809 μs |  69.7121 μs |   146.953 μs |  15.6250 |   7.3242 |      191.85 KB |
| StringAggregateOrdered         |   153.879 μs |   942.202 μs |  51.6453 μs |   134.920 μs |  15.6250 |   7.8125 |      197.06 KB |
| StringAggregateDistinct        |   152.201 μs | 1,038.075 μs |  56.9004 μs |   128.140 μs |  15.6250 |   9.7656 |       195.6 KB |
| StringAggregateCustomSeparator |   188.996 μs | 1,628.333 μs |  89.2544 μs |   149.587 μs |  14.1602 |   4.3945 |      174.63 KB |
| StringAggregateLargeGroup      |   965.625 μs | 5,603.676 μs | 307.1564 μs |   836.095 μs |  97.6563 |  93.7500 |     1215.76 KB |
| Upsert                         |   177.315 μs |   776.709 μs |  42.5741 μs |   160.838 μs |  18.0664 |   0.4883 |      226.38 KB |
| SequenceNextValue              |    17.758 μs |     8.663 μs |   0.4749 μs |    18.003 μs |   4.2725 |   0.2441 |       52.54 KB |
| StringAggregate                |   105.008 μs |   514.017 μs |  28.1750 μs |   101.314 μs |   9.7656 |   9.2773 |       121.9 KB |
| DateScalar                     |    13.175 μs |    13.892 μs |   0.7615 μs |    13.113 μs |   3.4790 |   0.1831 |       43.18 KB |
| JsonScalarRead                 |    22.691 μs |    86.194 μs |   4.7246 μs |    19.992 μs |   3.9063 |   0.2441 |       48.48 KB |
| JsonPathRead                   |    23.953 μs |    65.884 μs |   3.6113 μs |    23.133 μs |   3.9063 |   0.2441 |       49.24 KB |
| TemporalCurrentTimestamp       |    11.957 μs |     8.005 μs |   0.4388 μs |    11.844 μs |   3.4790 |   0.1831 |       43.18 KB |
| TemporalDateAdd                |    20.958 μs |     6.481 μs |   0.3553 μs |    20.980 μs |   4.7607 |   0.3052 |       58.55 KB |
| TemporalNowWhere               |    50.834 μs |   154.160 μs |   8.4500 μs |    51.300 μs |   6.3477 |   2.1973 |       80.61 KB |
| TemporalNowOrderBy             |    51.234 μs |    54.461 μs |   2.9852 μs |    49.720 μs |   8.3008 |   5.3711 |      102.08 KB |
| SavepointCreate                |           NA |           NA |          NA |           NA |       NA |       NA |             NA |
| RollbackToSavepoint            |           NA |           NA |          NA |           NA |       NA |       NA |             NA |
| ReleaseSavepoint               |           NA |           NA |          NA |           NA |       NA |       NA |             NA |
| NestedSavepointFlow            |           NA |           NA |          NA |           NA |       NA |       NA |             NA |
| TransactionCommit              |    41.846 μs |   116.019 μs |   6.3594 μs |    40.874 μs |   6.3477 |   2.4414 |       77.94 KB |
| TransactionRollback            |    43.940 μs |   223.012 μs |  12.2241 μs |    41.454 μs |   6.1035 |   2.4414 |       75.57 KB |

Benchmarks with issues:
  SqlAzure_DbSqlLikeMem_Benchmarks.InsertBatch100Parallel: Job-ZDAPPP(IterationCount=3, LaunchCount=1, RunStrategy=Throughput, WarmupCount=1)
  SqlAzure_DbSqlLikeMem_Benchmarks.SavepointCreate: Job-ZDAPPP(IterationCount=3, LaunchCount=1, RunStrategy=Throughput, WarmupCount=1)
  SqlAzure_DbSqlLikeMem_Benchmarks.RollbackToSavepoint: Job-ZDAPPP(IterationCount=3, LaunchCount=1, RunStrategy=Throughput, WarmupCount=1)
  SqlAzure_DbSqlLikeMem_Benchmarks.ReleaseSavepoint: Job-ZDAPPP(IterationCount=3, LaunchCount=1, RunStrategy=Throughput, WarmupCount=1)
  SqlAzure_DbSqlLikeMem_Benchmarks.NestedSavepointFlow: Job-ZDAPPP(IterationCount=3, LaunchCount=1, RunStrategy=Throughput, WarmupCount=1)
