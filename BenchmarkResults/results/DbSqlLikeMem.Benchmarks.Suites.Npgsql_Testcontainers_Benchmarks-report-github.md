```

BenchmarkDotNet v0.15.8, Windows 11 (10.0.26200.8037/25H2/2025Update/HudsonValley2)
Intel Core Ultra 9 285H 2.90GHz, 1 CPU, 16 logical and 16 physical cores
.NET SDK 10.0.200
  [Host]     : .NET 8.0.25 (8.0.25, 8.0.2526.11203), X64 RyuJIT x86-64-v3
  Job-ZDAPPP : .NET 8.0.25 (8.0.25, 8.0.2526.11203), X64 RyuJIT x86-64-v3

IterationCount=3  LaunchCount=1  RunStrategy=Throughput  
WarmupCount=1  

```
| Method                         | Mean [μs]      | Error [μs]     | StdDev [μs]   | Gen0   | Allocated [B] |
|------------------------------- |---------------:|---------------:|--------------:|-------:|--------------:|
| CteSimple                      |  2,413.8751 μs |  4,911.3997 μs |   269.2104 μs |      - |        2736 B |
| WindowRowNumber                |  3,168.2108 μs |  6,075.3398 μs |   333.0099 μs |      - |        2128 B |
| WindowLag                      |  3,699.5957 μs |  4,596.8999 μs |   251.9716 μs |      - |        2136 B |
| InsertBatch10                  |  7,076.1427 μs | 14,204.8383 μs |   778.6151 μs |      - |        3318 B |
| BatchInsert10                  |  6,999.1148 μs | 22,874.5848 μs | 1,253.8332 μs |      - |        3366 B |
| BatchInsert100                 | 45,972.2067 μs | 65,836.0261 μs | 3,608.6948 μs |      - |       19896 B |
| BatchMixedReadWrite            |  3,585.8839 μs |  4,271.2042 μs |   234.1191 μs |      - |        3438 B |
| BatchScalar                    |  4,225.2763 μs |  8,566.2477 μs |   469.5449 μs |      - |        3454 B |
| BatchNonQuery                  |  4,456.4141 μs |  9,313.6324 μs |   510.5116 μs |      - |        3766 B |
| RowCountAfterInsert            |  2,048.7254 μs |  1,893.4832 μs |   103.7882 μs |      - |        2256 B |
| RowCountAfterUpdate            |  2,491.5862 μs |  5,376.1530 μs |   294.6851 μs |      - |        2632 B |
| RowCountAfterSelect            |  2,750.9163 μs |  2,962.7605 μs |   162.3989 μs |      - |        2337 B |
| ConnectionOpen                 |      0.1919 μs |      0.0133 μs |     0.0007 μs | 0.0165 |         208 B |
| CreateSchema                   |  2,755.5270 μs |  3,305.9098 μs |   181.2081 μs |      - |        2800 B |
| InsertSingle                   |  2,363.2522 μs |  3,480.0492 μs |   190.7532 μs |      - |        2640 B |
| InsertBatch100                 | 42,219.6528 μs | 69,458.1659 μs | 3,807.2365 μs |      - |       19855 B |
| InsertBatch100Parallel         |             NA |             NA |            NA |     NA |            NA |
| SelectByPk                     |  2,271.1172 μs |  3,012.1307 μs |   165.1050 μs |      - |        2648 B |
| SelectJoin                     |  4,991.8570 μs |  6,775.4085 μs |   371.3830 μs |      - |        4609 B |
| UpdateByPk                     |  3,230.3746 μs |  7,319.5705 μs |   401.2104 μs |      - |        2319 B |
| DeleteByPk                     |  4,728.9906 μs |  5,873.2188 μs |   321.9309 μs |      - |        3350 B |
| StringAggregateOrdered         |  4,229.6448 μs |  7,212.0050 μs |   395.3143 μs |      - |        3470 B |
| StringAggregateDistinct        |  3,305.9517 μs |  3,485.2615 μs |   191.0389 μs |      - |        2136 B |
| StringAggregateCustomSeparator |  3,123.2238 μs |  8,908.2848 μs |   488.2932 μs |      - |        2168 B |
| StringAggregateLargeGroup      | 22,380.1000 μs | 13,350.1797 μs |   731.7684 μs |      - |       11495 B |
| Upsert                         |  3,138.6786 μs |  7,767.0837 μs |   425.7401 μs |      - |        2460 B |
| SequenceNextValue              |  1,763.0993 μs |  2,458.4515 μs |   134.7560 μs |      - |        1208 B |
| StringAggregate                |  4,048.3995 μs |  7,741.8984 μs |   424.3596 μs |      - |        3446 B |
| DateScalar                     |    474.2805 μs |    595.1002 μs |    32.6195 μs |      - |         648 B |
| JsonScalarRead                 |    439.8495 μs |  1,063.4923 μs |    58.2936 μs |      - |        1008 B |
| JsonPathRead                   |    465.3222 μs |    940.7897 μs |    51.5679 μs |      - |         792 B |
| TemporalCurrentTimestamp       |    497.3158 μs |    819.8746 μs |    44.9401 μs |      - |         648 B |
| TemporalDateAdd                |    474.9215 μs |    816.0258 μs |    44.7291 μs |      - |         872 B |
| TemporalNowWhere               |  3,633.7068 μs |  7,784.7424 μs |   426.7080 μs |      - |        2688 B |
| TemporalNowOrderBy             |  3,829.9242 μs |  2,859.8304 μs |   156.7570 μs |      - |        2162 B |
| SavepointCreate                |    866.5399 μs |    282.6989 μs |    15.4957 μs |      - |        1099 B |
| RollbackToSavepoint            |  4,164.1299 μs |  5,964.1662 μs |   326.9161 μs |      - |        3801 B |
| ReleaseSavepoint               |  1,101.4965 μs |  1,454.8910 μs |    79.7475 μs |      - |        1552 B |
| NestedSavepointFlow            |  6,637.7099 μs | 14,383.2308 μs |   788.3934 μs |      - |        2560 B |
| TransactionCommit              |  3,111.6467 μs | 11,988.0644 μs |   657.1063 μs |      - |        2688 B |
| TransactionRollback            |  3,428.9048 μs |  2,647.6677 μs |   145.1276 μs |      - |        2744 B |

Benchmarks with issues:
  Npgsql_Testcontainers_Benchmarks.InsertBatch100Parallel: Job-ZDAPPP(IterationCount=3, LaunchCount=1, RunStrategy=Throughput, WarmupCount=1)
