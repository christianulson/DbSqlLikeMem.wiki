```

BenchmarkDotNet v0.15.8, Windows 11 (10.0.26200.8037/25H2/2025Update/HudsonValley2)
Intel Core Ultra 9 285H 2.90GHz, 1 CPU, 16 logical and 16 physical cores
.NET SDK 10.0.200
  [Host]     : .NET 8.0.25 (8.0.25, 8.0.2526.11203), X64 RyuJIT x86-64-v3
  Job-ZDAPPP : .NET 8.0.25 (8.0.25, 8.0.2526.11203), X64 RyuJIT x86-64-v3

IterationCount=3  LaunchCount=1  RunStrategy=Throughput  
WarmupCount=1  

```
| Method                         | Mean [μs]    | Error [μs]    | StdDev [μs] | Median [μs]  | Gen0     | Gen1     | Allocated [KB] |
|------------------------------- |-------------:|--------------:|------------:|-------------:|---------:|---------:|---------------:|
| CteSimple                      |    46.146 μs |   101.2737 μs |   5.5512 μs |    43.532 μs |   7.3242 |   7.0801 |       91.58 KB |
| WindowRowNumber                |    93.480 μs |   342.7399 μs |  18.7867 μs |    88.773 μs |  11.7188 |  11.2305 |      145.65 KB |
| WindowLag                      |   108.898 μs |   556.2766 μs |  30.4914 μs |   101.190 μs |  11.7188 |  11.2305 |      146.47 KB |
| InsertBatch10                  |   195.041 μs | 1,030.6367 μs |  56.4927 μs |   167.719 μs |  20.5078 |  19.5313 |      259.47 KB |
| BatchInsert10                  |   201.830 μs | 1,302.8955 μs |  71.4161 μs |   170.036 μs |  20.5078 |  19.5313 |      261.55 KB |
| BatchInsert100                 | 1,163.535 μs | 1,479.9719 μs |  81.1223 μs | 1,156.031 μs | 183.5938 | 181.6406 |     2254.81 KB |
| BatchMixedReadWrite            |    96.815 μs |   585.8164 μs |  32.1106 μs |    86.201 μs |   9.2773 |   8.7891 |      115.08 KB |
| BatchScalar                    |    92.845 μs |   638.6663 μs |  35.0075 μs |    82.679 μs |   9.7656 |   4.8828 |      122.33 KB |
| BatchNonQuery                  |   105.558 μs |   503.1225 μs |  27.5778 μs |   109.469 μs |  10.2539 |   9.7656 |      129.64 KB |
| RowCountAfterInsert            |    21.011 μs |    23.1035 μs |   1.2664 μs |    20.862 μs |   3.7842 |   3.6621 |       47.57 KB |
| RowCountAfterUpdate            |    56.835 μs |   411.8953 μs |  22.5774 μs |    48.409 μs |   5.3711 |   5.1270 |       66.96 KB |
| RowCountAfterSelect            |    45.952 μs |   112.7269 μs |   6.1789 μs |    46.655 μs |   7.0801 |   6.8359 |       88.21 KB |
| ConnectionOpen                 |     3.119 μs |     0.2793 μs |   0.0153 μs |     3.127 μs |   1.6212 |   0.0839 |        19.9 KB |
| CreateSchema                   |    13.252 μs |     5.1137 μs |   0.2803 μs |    13.203 μs |   3.0518 |   0.1678 |       37.56 KB |
| InsertSingle                   |    49.107 μs |   263.3642 μs |  14.4359 μs |    45.980 μs |   5.8594 |   2.6855 |       73.56 KB |
| InsertBatch100                 | 1,101.053 μs |   726.0188 μs |  39.7955 μs | 1,120.928 μs | 183.5938 | 181.6406 |     2252.77 KB |
| InsertBatch100Parallel         |           NA |            NA |          NA |           NA |       NA |       NA |             NA |
| SelectByPk                     |    51.714 μs |   495.8162 μs |  27.1774 μs |    40.905 μs |   5.8594 |   2.4414 |       73.01 KB |
| SelectJoin                     |   108.201 μs |   331.3981 μs |  18.1651 μs |   101.868 μs |  12.6953 |   6.3477 |      160.53 KB |
| UpdateByPk                     |    48.274 μs |   127.1779 μs |   6.9711 μs |    47.122 μs |   7.3242 |   7.0801 |       92.41 KB |
| DeleteByPk                     |    98.982 μs |   617.2254 μs |  33.8322 μs |    99.912 μs |   8.7891 |   8.3008 |       107.9 KB |
| StringAggregateOrdered         |    96.051 μs |   317.5521 μs |  17.4061 μs |    92.716 μs |  11.2305 |  10.7422 |      139.45 KB |
| StringAggregateDistinct        |    93.998 μs |   377.8114 μs |  20.7091 μs |    93.055 μs |  11.2305 |  10.7422 |      139.73 KB |
| StringAggregateCustomSeparator |   107.649 μs |   435.3750 μs |  23.8644 μs |   112.321 μs |   9.2773 |   8.7891 |      117.55 KB |
| StringAggregateLargeGroup      |   618.420 μs |   431.7721 μs |  23.6669 μs |   616.379 μs |  99.6094 |  98.6328 |     1222.54 KB |
| Upsert                         |   119.918 μs |   647.2120 μs |  35.4759 μs |   114.190 μs |   8.3008 |   5.8594 |      102.01 KB |
| StringAggregate                |   100.278 μs |   650.5467 μs |  35.6587 μs |    87.713 μs |   9.7656 |   9.2773 |      123.12 KB |
| DateScalar                     |    12.689 μs |     3.3309 μs |   0.1826 μs |    12.747 μs |   3.2959 |   0.1831 |        40.8 KB |
| JsonScalarRead                 |    22.816 μs |   102.1457 μs |   5.5990 μs |    22.015 μs |   3.7842 |   0.2441 |       46.67 KB |
| JsonPathRead                   |    22.636 μs |    96.1204 μs |   5.2687 μs |    21.836 μs |   3.7842 |   0.2441 |       47.42 KB |
| TemporalCurrentTimestamp       |    11.780 μs |    16.9057 μs |   0.9267 μs |    11.306 μs |   3.2959 |   0.1831 |        40.8 KB |
| TemporalDateAdd                |    21.087 μs |   111.3459 μs |   6.1032 μs |    19.827 μs |   3.9063 |   0.2441 |       47.92 KB |
| TemporalNowWhere               |    55.019 μs |   207.0782 μs |  11.3507 μs |    56.237 μs |   6.3477 |   2.4414 |       78.33 KB |
| TemporalNowOrderBy             |    56.598 μs |   224.3733 μs |  12.2987 μs |    55.738 μs |   8.0566 |   6.1035 |       99.25 KB |
| SavepointCreate                |     3.935 μs |     2.6464 μs |   0.1451 μs |     3.913 μs |   1.7929 |   0.0916 |       22.02 KB |
| RollbackToSavepoint            |    53.354 μs |   136.2193 μs |   7.4666 μs |    52.516 μs |   8.0566 |   4.3945 |       99.53 KB |
| ReleaseSavepoint               |     4.746 μs |     0.7698 μs |   0.0422 μs |     4.737 μs |   1.8768 |   0.0916 |       23.08 KB |
| NestedSavepointFlow            |    99.580 μs |   608.8703 μs |  33.3742 μs |    87.951 μs |   9.7656 |   9.2773 |      124.81 KB |
| TransactionCommit              |    44.591 μs |   157.5513 μs |   8.6359 μs |    43.799 μs |   6.1035 |   2.4414 |       75.59 KB |
| TransactionRollback            |    41.261 μs |   200.0188 μs |  10.9637 μs |    40.140 μs |   5.8594 |   2.4414 |       73.23 KB |

Benchmarks with issues:
  Sqlite_DbSqlLikeMem_Benchmarks.InsertBatch100Parallel: Job-ZDAPPP(IterationCount=3, LaunchCount=1, RunStrategy=Throughput, WarmupCount=1)
