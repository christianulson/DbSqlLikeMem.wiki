```

BenchmarkDotNet v0.15.8, Windows 11 (10.0.26200.8037/25H2/2025Update/HudsonValley2)
Intel Core Ultra 9 285H 2.90GHz, 1 CPU, 16 logical and 16 physical cores
.NET SDK 10.0.200
  [Host]     : .NET 8.0.25 (8.0.25, 8.0.2526.11203), X64 RyuJIT x86-64-v3
  Job-ZDAPPP : .NET 8.0.25 (8.0.25, 8.0.2526.11203), X64 RyuJIT x86-64-v3

IterationCount=3  LaunchCount=1  RunStrategy=Throughput  
WarmupCount=1  

```
| Method                         | Mean [μs]      | Error [μs]   | StdDev [μs]  | Allocated [B] |
|------------------------------- |---------------:|-------------:|-------------:|--------------:|
| CteSimple                      |    54,246.0 μs |  57,738.3 μs |  3,164.83 μs |        3452 B |
| WindowRowNumber                |    98,498.4 μs | 139,956.2 μs |  7,671.47 μs |        4701 B |
| WindowLag                      |   120,307.4 μs |  32,386.5 μs |  1,775.22 μs |        4696 B |
| InsertBatch10                  |   185,048.9 μs |  99,117.5 μs |  5,432.96 μs |        8944 B |
| BatchInsert10                  |   101,953.3 μs |  43,187.9 μs |  2,367.27 μs |        9344 B |
| BatchInsert100                 |   160,486.0 μs | 136,674.7 μs |  7,491.60 μs |       70344 B |
| BatchMixedReadWrite            |   117,837.5 μs |  58,815.3 μs |  3,223.86 μs |        5040 B |
| BatchScalar                    |   118,225.6 μs |  51,042.3 μs |  2,797.80 μs |        4928 B |
| BatchNonQuery                  |   117,168.0 μs | 110,004.5 μs |  6,029.72 μs |        5488 B |
| RowCountAfterInsert            |   110,437.2 μs |  67,656.4 μs |  3,708.48 μs |        2480 B |
| RowCountAfterUpdate            |    99,483.9 μs |  99,323.8 μs |  5,444.27 μs |        3120 B |
| RowCountAfterSelect            |   117,307.9 μs | 276,103.7 μs | 15,134.17 μs |        4184 B |
| ConnectionOpen                 |       436.1 μs |     263.9 μs |     14.46 μs |         816 B |
| CreateSchema                   |   140,123.9 μs | 188,329.0 μs | 10,322.95 μs |        3038 B |
| InsertSingle                   |    79,737.1 μs |  72,753.1 μs |  3,987.84 μs |        3386 B |
| InsertBatch100                 | 1,156,817.7 μs | 561,762.9 μs | 30,792.12 μs |       65104 B |
| InsertBatch100Parallel         |             NA |           NA |           NA |            NA |
| SelectByPk                     |   118,595.0 μs |  51,989.8 μs |  2,849.74 μs |        3400 B |
| SelectJoin                     |   228,537.0 μs |  41,865.1 μs |  2,294.77 μs |        5932 B |
| UpdateByPk                     |   116,845.8 μs | 197,613.1 μs | 10,831.84 μs |        4008 B |
| DeleteByPk                     |   114,833.3 μs | 256,656.9 μs | 14,068.23 μs |        4456 B |
| StringAggregateOrdered         |   130,188.9 μs | 253,287.5 μs | 13,883.54 μs |        4664 B |
| StringAggregateDistinct        |   131,057.8 μs |  63,490.2 μs |  3,480.11 μs |        4696 B |
| StringAggregateCustomSeparator |   113,930.5 μs | 105,633.9 μs |  5,790.15 μs |        4072 B |
| StringAggregateLargeGroup      |   574,118.2 μs | 777,389.5 μs | 42,611.34 μs |       34824 B |
| Upsert                         |   119,007.7 μs | 187,428.9 μs | 10,273.61 μs |        4040 B |
| StringAggregate                |   119,577.8 μs |  47,068.0 μs |  2,579.95 μs |        4672 B |
| DateScalar                     |       735.7 μs |     139.0 μs |      7.62 μs |        1600 B |
| JsonScalarRead                 |       938.1 μs |   1,406.7 μs |     77.10 μs |        1736 B |
| JsonPathRead                   |       825.9 μs |     309.0 μs |     16.94 μs |        1760 B |
| TemporalCurrentTimestamp       |       783.5 μs |     234.7 μs |     12.87 μs |        1600 B |
| TemporalDateAdd                |       738.2 μs |     777.9 μs |     42.64 μs |        1616 B |
| TemporalNowWhere               |   103,364.5 μs |  25,678.3 μs |  1,407.51 μs |        3400 B |
| TemporalNowOrderBy             |   130,603.0 μs | 158,724.2 μs |  8,700.21 μs |        4064 B |
| SavepointCreate                |     1,412.9 μs |   1,694.6 μs |     92.89 μs |        1824 B |
| RollbackToSavepoint            |    99,169.5 μs | 286,288.0 μs | 15,692.41 μs |        5814 B |
| ReleaseSavepoint               |     1,884.6 μs |   1,873.5 μs |    102.69 μs |        2344 B |
| NestedSavepointFlow            |   115,736.3 μs | 128,855.2 μs |  7,062.99 μs |        7502 B |
| TransactionCommit              |   101,750.5 μs |  85,525.0 μs |  4,687.91 μs |        3752 B |
| TransactionRollback            |    99,089.9 μs |  78,078.0 μs |  4,279.72 μs |        3792 B |

Benchmarks with issues:
  MySql_Testcontainers_Benchmarks.InsertBatch100Parallel: Job-ZDAPPP(IterationCount=3, LaunchCount=1, RunStrategy=Throughput, WarmupCount=1)
