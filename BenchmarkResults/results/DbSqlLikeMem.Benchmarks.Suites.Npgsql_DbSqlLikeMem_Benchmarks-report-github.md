```

BenchmarkDotNet v0.15.8, Windows 11 (10.0.26200.8037/25H2/2025Update/HudsonValley2)
Intel Core Ultra 9 285H 2.90GHz, 1 CPU, 16 logical and 16 physical cores
.NET SDK 10.0.200
  [Host]     : .NET 8.0.25 (8.0.25, 8.0.2526.11203), X64 RyuJIT x86-64-v3
  Job-ZDAPPP : .NET 8.0.25 (8.0.25, 8.0.2526.11203), X64 RyuJIT x86-64-v3

IterationCount=3  LaunchCount=1  RunStrategy=Throughput  
WarmupCount=1  

```
| Method                         | Mean [μs]    | Error [μs]    | StdDev [μs] | Gen0     | Gen1     | Allocated [KB] |
|------------------------------- |-------------:|--------------:|------------:|---------:|---------:|---------------:|
| CteSimple                      |   106.943 μs |   904.5640 μs |  49.5822 μs |   7.3242 |   6.8359 |       92.12 KB |
| WindowRowNumber                |    90.507 μs |   156.2342 μs |   8.5637 μs |  11.7188 |  11.2305 |      146.18 KB |
| WindowLag                      |    93.844 μs |   237.0325 μs |  12.9925 μs |  11.7188 |  11.2305 |      147.01 KB |
| InsertBatch10                  |   198.474 μs | 1,512.9300 μs |  82.9288 μs |  20.5078 |  19.5313 |      260.08 KB |
| BatchInsert10                  |   206.577 μs | 1,258.6997 μs |  68.9936 μs |  20.5078 |  19.5313 |      262.11 KB |
| BatchInsert100                 | 1,418.826 μs |   116.2570 μs |   6.3724 μs | 183.5938 | 181.6406 |     2256.08 KB |
| BatchMixedReadWrite            |    90.210 μs |   665.5300 μs |  36.4799 μs |   9.2773 |   8.7891 |      115.59 KB |
| BatchScalar                    |    94.166 μs |   738.4549 μs |  40.4772 μs |   9.7656 |   4.8828 |       122.9 KB |
| BatchNonQuery                  |    99.092 μs |   420.7925 μs |  23.0651 μs |  10.2539 |   9.7656 |      130.17 KB |
| RowCountAfterInsert            |    21.506 μs |    68.6594 μs |   3.7635 μs |   3.9063 |   3.7842 |          48 KB |
| RowCountAfterUpdate            |    47.270 μs |   348.3494 μs |  19.0942 μs |   5.3711 |   5.1270 |        67.4 KB |
| RowCountAfterSelect            |    44.520 μs |    85.8228 μs |   4.7042 μs |   7.0801 |   6.8359 |       88.72 KB |
| ConnectionOpen                 |     3.616 μs |     0.2831 μs |   0.0155 μs |   1.6251 |   0.0801 |       19.95 KB |
| CreateSchema                   |    17.425 μs |     0.5460 μs |   0.0299 μs |   3.1128 |   0.1678 |        38.3 KB |
| InsertSingle                   |    45.138 μs |   152.2712 μs |   8.3465 μs |   5.8594 |   2.1973 |       74.05 KB |
| InsertBatch100                 | 1,546.963 μs | 1,723.7731 μs |  94.4858 μs | 183.5938 | 181.6406 |     2254.04 KB |
| InsertBatch100Parallel         |           NA |            NA |          NA |       NA |       NA |             NA |
| SelectByPk                     |    56.533 μs |   348.6731 μs |  19.1120 μs |   5.8594 |   2.4414 |        73.5 KB |
| SelectJoin                     |   108.927 μs |   249.0901 μs |  13.6535 μs |  12.6953 |   6.3477 |      161.35 KB |
| UpdateByPk                     |    52.560 μs |    87.5934 μs |   4.8013 μs |   7.5684 |   7.3242 |       92.91 KB |
| DeleteByPk                     |    91.716 μs |   502.9544 μs |  27.5686 μs |   8.7891 |   8.3008 |      108.43 KB |
| StringAggregateOrdered         |           NA |            NA |          NA |       NA |       NA |             NA |
| StringAggregateDistinct        |           NA |            NA |          NA |       NA |       NA |             NA |
| StringAggregateCustomSeparator |           NA |            NA |          NA |       NA |       NA |             NA |
| StringAggregateLargeGroup      |           NA |            NA |          NA |       NA |       NA |             NA |
| Upsert                         |    51.719 μs |   143.9796 μs |   7.8920 μs |   8.3008 |   4.8828 |      102.53 KB |
| SequenceNextValue              |    22.161 μs |    72.8755 μs |   3.9946 μs |   3.9063 |   0.2441 |       49.33 KB |
| StringAggregate                |   101.994 μs |   595.6277 μs |  32.6484 μs |   9.7656 |   9.2773 |      120.64 KB |
| DateScalar                     |    13.133 μs |     9.4852 μs |   0.5199 μs |   3.2959 |   0.1831 |       40.92 KB |
| JsonScalarRead                 |    24.255 μs |    96.7206 μs |   5.3016 μs |   4.0283 |   0.2441 |        50.7 KB |
| JsonPathRead                   |    20.562 μs |    56.9050 μs |   3.1192 μs |   4.1504 |   0.2441 |        52.3 KB |
| TemporalCurrentTimestamp       |    13.495 μs |    15.0346 μs |   0.8241 μs |   3.2959 |   0.1831 |       40.92 KB |
| TemporalDateAdd                |           NA |            NA |          NA |       NA |       NA |             NA |
| TemporalNowWhere               |    52.396 μs |   135.7924 μs |   7.4432 μs |   6.3477 |   2.4414 |       78.82 KB |
| TemporalNowOrderBy             |    49.372 μs |   141.4408 μs |   7.7529 μs |   8.0566 |   5.8594 |       99.76 KB |
| SavepointCreate                |     4.056 μs |     1.4424 μs |   0.0791 μs |   1.8005 |   0.0916 |       22.07 KB |
| RollbackToSavepoint            |    49.126 μs |    76.8897 μs |   4.2146 μs |   8.0566 |   4.3945 |      100.04 KB |
| ReleaseSavepoint               |     4.494 μs |     0.9001 μs |   0.0493 μs |   1.8845 |   0.0992 |       23.13 KB |
| NestedSavepointFlow            |   110.219 μs |   621.1725 μs |  34.0486 μs |   9.7656 |   9.2773 |      125.33 KB |
| TransactionCommit              |    50.875 μs |   228.9400 μs |  12.5490 μs |   6.1035 |   2.4414 |       76.09 KB |
| TransactionRollback            |    45.961 μs |   189.3355 μs |  10.3781 μs |   5.8594 |   2.1973 |       73.72 KB |

Benchmarks with issues:
  Npgsql_DbSqlLikeMem_Benchmarks.InsertBatch100Parallel: Job-ZDAPPP(IterationCount=3, LaunchCount=1, RunStrategy=Throughput, WarmupCount=1)
  Npgsql_DbSqlLikeMem_Benchmarks.StringAggregateOrdered: Job-ZDAPPP(IterationCount=3, LaunchCount=1, RunStrategy=Throughput, WarmupCount=1)
  Npgsql_DbSqlLikeMem_Benchmarks.StringAggregateDistinct: Job-ZDAPPP(IterationCount=3, LaunchCount=1, RunStrategy=Throughput, WarmupCount=1)
  Npgsql_DbSqlLikeMem_Benchmarks.StringAggregateCustomSeparator: Job-ZDAPPP(IterationCount=3, LaunchCount=1, RunStrategy=Throughput, WarmupCount=1)
  Npgsql_DbSqlLikeMem_Benchmarks.StringAggregateLargeGroup: Job-ZDAPPP(IterationCount=3, LaunchCount=1, RunStrategy=Throughput, WarmupCount=1)
  Npgsql_DbSqlLikeMem_Benchmarks.TemporalDateAdd: Job-ZDAPPP(IterationCount=3, LaunchCount=1, RunStrategy=Throughput, WarmupCount=1)
