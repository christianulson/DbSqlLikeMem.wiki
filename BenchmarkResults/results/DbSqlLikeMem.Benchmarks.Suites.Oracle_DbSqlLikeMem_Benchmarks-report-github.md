```

BenchmarkDotNet v0.15.8, Windows 11 (10.0.26200.8037/25H2/2025Update/HudsonValley2)
Intel Core Ultra 9 285H 2.90GHz, 1 CPU, 16 logical and 16 physical cores
.NET SDK 10.0.200
  [Host]     : .NET 8.0.25 (8.0.25, 8.0.2526.11203), X64 RyuJIT x86-64-v3
  Job-ZDAPPP : .NET 8.0.25 (8.0.25, 8.0.2526.11203), X64 RyuJIT x86-64-v3

IterationCount=3  LaunchCount=1  RunStrategy=Throughput  
WarmupCount=1  

```
| Method                         | Mean [μs]    | Error [μs]   | StdDev [μs] | Gen0     | Gen1    | Allocated [KB] |
|------------------------------- |-------------:|-------------:|------------:|---------:|--------:|---------------:|
| CteSimple                      |   114.557 μs |   734.932 μs |  40.2841 μs |   7.3242 |  6.8359 |       94.98 KB |
| WindowRowNumber                |   106.986 μs |    77.280 μs |   4.2360 μs |  12.2070 | 11.7188 |      155.16 KB |
| WindowLag                      |   113.896 μs |   149.641 μs |   8.2023 μs |  12.2070 | 11.7188 |      155.28 KB |
| InsertBatch10                  |   190.189 μs |   441.058 μs |  24.1759 μs |  21.4844 | 10.7422 |      266.49 KB |
| BatchInsert10                  |   163.584 μs |   192.383 μs |  10.5452 μs |  21.4844 | 10.7422 |      268.48 KB |
| BatchInsert100                 | 1,452.752 μs | 2,865.305 μs | 157.0571 μs | 189.4531 | 93.7500 |     2327.18 KB |
| BatchMixedReadWrite            |    94.774 μs |   461.361 μs |  25.2887 μs |   9.7656 |  9.2773 |      120.68 KB |
| BatchScalar                    |    95.391 μs |   751.581 μs |  41.1967 μs |  10.2539 |  4.8828 |      126.96 KB |
| BatchNonQuery                  |   102.632 μs |   404.746 μs |  22.1855 μs |  10.7422 | 10.2539 |      132.91 KB |
| RowCountAfterInsert            |    23.318 μs |    32.917 μs |   1.8043 μs |   3.7842 |  3.6621 |        47.2 KB |
| RowCountAfterUpdate            |    42.671 μs |   120.418 μs |   6.6005 μs |   5.3711 |  5.1270 |       68.35 KB |
| RowCountAfterSelect            |    46.218 μs |   181.229 μs |   9.9338 μs |   7.0801 |  6.8359 |       88.45 KB |
| ConnectionOpen                 |     3.642 μs |     4.487 μs |   0.2460 μs |   1.5068 |  0.0725 |       18.51 KB |
| CreateSchema                   |    18.306 μs |    16.343 μs |   0.8958 μs |   3.0212 |  0.1678 |       37.13 KB |
| InsertSingle                   |    50.826 μs |   233.686 μs |  12.8091 μs |   5.8594 |  2.1973 |       73.99 KB |
| InsertBatch100                 | 1,557.544 μs |   484.382 μs |  26.5506 μs | 189.4531 | 93.7500 |     2325.15 KB |
| InsertBatch100Parallel         |           NA |           NA |          NA |       NA |      NA |             NA |
| SelectByPk                     |    50.564 μs |   339.231 μs |  18.5944 μs |   6.1035 |  2.4414 |       75.67 KB |
| SelectJoin                     |   111.744 μs |   338.001 μs |  18.5270 μs |  13.1836 |  6.3477 |      164.59 KB |
| UpdateByPk                     |    55.921 μs |   109.119 μs |   5.9812 μs |   7.8125 |  7.5684 |       96.82 KB |
| DeleteByPk                     |    92.582 μs |   631.045 μs |  34.5897 μs |   8.7891 |  8.3008 |      109.44 KB |
| StringAggregateOrdered         |    99.894 μs |   474.308 μs |  25.9984 μs |  11.2305 |  5.3711 |      140.61 KB |
| StringAggregateDistinct        |    96.994 μs |   432.854 μs |  23.7262 μs |  12.2070 | 11.7188 |      154.85 KB |
| StringAggregateCustomSeparator |   100.955 μs |   656.985 μs |  36.0116 μs |   9.2773 |  4.3945 |      116.24 KB |
| StringAggregateLargeGroup      |   811.305 μs |   702.994 μs |  38.5335 μs | 101.5625 | 50.7813 |     1249.23 KB |
| Upsert                         |   200.514 μs |   867.572 μs |  47.5546 μs |  16.1133 |  0.4883 |      197.71 KB |
| SequenceNextValue              |    20.560 μs |    52.799 μs |   2.8941 μs |   3.9368 |  0.2441 |       48.52 KB |
| StringAggregate                |    98.252 μs |   418.886 μs |  22.9605 μs |  11.2305 |  5.3711 |      140.63 KB |
| DateScalar                     |    12.921 μs |     8.639 μs |   0.4736 μs |   3.4180 |  0.1831 |       42.49 KB |
| JsonScalarRead                 |    21.474 μs |    61.387 μs |   3.3648 μs |   3.7842 |  0.2441 |       46.88 KB |
| JsonPathRead                   |    23.190 μs |    95.061 μs |   5.2106 μs |   3.7842 |  0.2441 |       47.65 KB |
| TemporalCurrentTimestamp       |    13.168 μs |     8.366 μs |   0.4586 μs |   3.4180 |  0.1831 |       42.49 KB |
| TemporalDateAdd                |    25.333 μs |     7.200 μs |   0.3947 μs |   4.2419 |  0.3357 |       52.14 KB |
| TemporalNowWhere               |    51.349 μs |   106.581 μs |   5.8420 μs |   6.3477 |  2.4414 |       79.74 KB |
| TemporalNowOrderBy             |   101.804 μs |   597.081 μs |  32.7280 μs |   9.7656 |  9.2773 |       121.5 KB |
| SavepointCreate                |     4.126 μs |     9.849 μs |   0.5399 μs |   1.6861 |  0.0839 |       20.69 KB |
| RollbackToSavepoint            |    51.816 μs |    51.304 μs |   2.8122 μs |   8.0566 |  3.9063 |      100.82 KB |
| ReleaseSavepoint               |     5.685 μs |     6.151 μs |   0.3372 μs |   1.7776 |  0.0839 |       21.81 KB |
| NestedSavepointFlow            |   104.977 μs |   750.006 μs |  41.1104 μs |  10.2539 |  4.8828 |      126.94 KB |
| TransactionCommit              |    47.767 μs |   124.585 μs |   6.8289 μs |   6.1035 |  2.1973 |       76.03 KB |
| TransactionRollback            |    42.727 μs |   166.567 μs |   9.1301 μs |   5.8594 |  2.4414 |       73.67 KB |

Benchmarks with issues:
  Oracle_DbSqlLikeMem_Benchmarks.InsertBatch100Parallel: Job-ZDAPPP(IterationCount=3, LaunchCount=1, RunStrategy=Throughput, WarmupCount=1)
