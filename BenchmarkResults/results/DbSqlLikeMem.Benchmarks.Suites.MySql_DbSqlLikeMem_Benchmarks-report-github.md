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
| CteSimple                      |    46.977 μs |   151.6115 μs |   8.3103 μs |   7.3242 |   7.0801 |       90.79 KB |
| WindowRowNumber                |   110.196 μs |   631.4858 μs |  34.6139 μs |  11.7188 |  11.2305 |      144.49 KB |
| WindowLag                      |   100.997 μs |   505.3057 μs |  27.6975 μs |  11.7188 |  11.2305 |      145.23 KB |
| InsertBatch10                  |   185.251 μs | 1,219.9176 μs |  66.8678 μs |  20.5078 |  19.5313 |      256.58 KB |
| BatchInsert10                  |   192.706 μs | 1,227.5834 μs |  67.2880 μs |  20.5078 |  19.5313 |      258.62 KB |
| BatchInsert100                 | 1,088.686 μs |   684.9799 μs |  37.5461 μs | 181.6406 | 179.6875 |     2229.43 KB |
| BatchMixedReadWrite            |    61.033 μs |    85.6505 μs |   4.6948 μs |   9.2773 |   9.0332 |      114.03 KB |
| BatchScalar                    |   113.153 μs |   710.5085 μs |  38.9454 μs |   9.7656 |   4.8828 |      121.06 KB |
| BatchNonQuery                  |   107.065 μs |   429.7538 μs |  23.5563 μs |  10.2539 |   9.7656 |      128.35 KB |
| RowCountAfterInsert            |    21.148 μs |    70.6934 μs |   3.8749 μs |   3.7842 |   3.6621 |       47.21 KB |
| RowCountAfterUpdate            |    46.465 μs |   233.4474 μs |  12.7960 μs |   5.3711 |   5.1270 |        66.4 KB |
| RowCountAfterSelect            |    43.903 μs |   104.7568 μs |   5.7421 μs |   7.0801 |   6.8359 |       87.25 KB |
| ConnectionOpen                 |     3.304 μs |     2.4070 μs |   0.1319 μs |   1.6212 |   0.0839 |        19.9 KB |
| CreateSchema                   |    13.352 μs |     5.5717 μs |   0.3054 μs |   3.0212 |   0.1678 |       37.18 KB |
| InsertSingle                   |    64.207 μs |   507.6193 μs |  27.8243 μs |   5.8594 |   2.6855 |        72.8 KB |
| InsertBatch100                 | 1,085.989 μs |    65.2608 μs |   3.5772 μs | 181.6406 | 179.6875 |     2227.39 KB |
| InsertBatch100Parallel         |           NA |            NA |          NA |       NA |       NA |             NA |
| SelectByPk                     |    54.150 μs |   410.9330 μs |  22.5246 μs |   5.8594 |   2.6855 |       72.37 KB |
| SelectJoin                     |   110.250 μs |   376.9773 μs |  20.6634 μs |  12.6953 |   6.3477 |      158.85 KB |
| UpdateByPk                     |    52.372 μs |   127.6726 μs |   6.9982 μs |   7.3242 |   7.0801 |       91.57 KB |
| DeleteByPk                     |   108.290 μs |   704.7817 μs |  38.6315 μs |   8.3008 |   7.8125 |      106.79 KB |
| StringAggregateOrdered         |   101.220 μs |   527.8934 μs |  28.9356 μs |  10.2539 |   9.7656 |      128.93 KB |
| StringAggregateDistinct        |   112.597 μs |   451.4095 μs |  24.7433 μs |  11.2305 |  10.7422 |      141.55 KB |
| StringAggregateCustomSeparator |   115.661 μs |   680.9327 μs |  37.3242 μs |   8.3008 |   4.3945 |      106.49 KB |
| StringAggregateLargeGroup      |   561.314 μs |   330.3383 μs |  18.1070 μs |  92.7734 |  91.7969 |     1148.44 KB |
| Upsert                         |    52.839 μs |    82.4798 μs |   4.5210 μs |   8.0566 |   3.9063 |       101.6 KB |
| StringAggregate                |    96.987 μs |   639.0907 μs |  35.0307 μs |   9.7656 |   9.2773 |      120.11 KB |
| DateScalar                     |    12.765 μs |    42.0404 μs |   2.3044 μs |   3.2959 |   0.1831 |       40.44 KB |
| JsonScalarRead                 |    23.523 μs |    95.8242 μs |   5.2524 μs |   4.2725 |   0.2441 |       52.61 KB |
| JsonPathRead                   |    23.283 μs |    53.0582 μs |   2.9083 μs |   4.2725 |   0.2441 |       53.48 KB |
| TemporalCurrentTimestamp       |    12.216 μs |    22.1412 μs |   1.2136 μs |   3.2959 |   0.1831 |       40.44 KB |
| TemporalDateAdd                |    23.116 μs |    87.3091 μs |   4.7857 μs |   3.9063 |   0.1221 |       48.42 KB |
| TemporalNowWhere               |    53.709 μs |   166.7538 μs |   9.1403 μs |   6.1035 |   2.4414 |       77.43 KB |
| TemporalNowOrderBy             |    56.391 μs |   229.1224 μs |  12.5590 μs |   7.8125 |   4.6387 |       98.24 KB |
| SavepointCreate                |     3.950 μs |     3.8781 μs |   0.2126 μs |   1.7853 |   0.0916 |       21.91 KB |
| RollbackToSavepoint            |    48.691 μs |   142.2237 μs |   7.7958 μs |   7.8125 |   4.3945 |       98.29 KB |
| ReleaseSavepoint               |     4.282 μs |     0.6759 μs |   0.0370 μs |   1.8616 |   0.0916 |       22.84 KB |
| NestedSavepointFlow            |   104.602 μs |   621.4939 μs |  34.0662 μs |   9.7656 |   9.2773 |      123.07 KB |
| TransactionCommit              |    48.662 μs |   249.4626 μs |  13.6739 μs |   6.1035 |   2.4414 |       74.84 KB |
| TransactionRollback            |    43.534 μs |   253.0731 μs |  13.8718 μs |   5.8594 |   2.6855 |       72.47 KB |

Benchmarks with issues:
  MySql_DbSqlLikeMem_Benchmarks.InsertBatch100Parallel: Job-ZDAPPP(IterationCount=3, LaunchCount=1, RunStrategy=Throughput, WarmupCount=1)
