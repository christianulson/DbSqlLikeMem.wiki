```

BenchmarkDotNet v0.15.8, Windows 11 (10.0.26200.8037/25H2/2025Update/HudsonValley2)
Intel Core Ultra 9 285H 2.90GHz, 1 CPU, 16 logical and 16 physical cores
.NET SDK 10.0.200
  [Host]     : .NET 8.0.25 (8.0.25, 8.0.2526.11203), X64 RyuJIT x86-64-v3
  Job-ZDAPPP : .NET 8.0.25 (8.0.25, 8.0.2526.11203), X64 RyuJIT x86-64-v3

IterationCount=3  LaunchCount=1  RunStrategy=Throughput  
WarmupCount=1  

```
| Method                         | Mean [μs]  | Error [μs]  | StdDev [μs] | Gen0   | Gen1   | Allocated [B] |
|------------------------------- |-----------:|------------:|------------:|-------:|-------:|--------------:|
| CteSimple                      |  39.259 μs |  12.0474 μs |   0.6604 μs | 0.2441 |      - |        3267 B |
| WindowRowNumber                |  50.768 μs |  11.5267 μs |   0.6318 μs | 0.3052 |      - |        4539 B |
| WindowLag                      |  49.551 μs |   5.6078 μs |   0.3074 μs | 0.3052 |      - |        4547 B |
| InsertBatch10                  |  62.029 μs |  51.5175 μs |   2.8238 μs | 0.7324 |      - |        9227 B |
| BatchInsert10                  |  59.515 μs |  20.2967 μs |   1.1125 μs | 1.0986 | 0.1221 |       13811 B |
| BatchInsert100                 | 178.877 μs | 134.2683 μs |   7.3597 μs | 5.8594 |      - |       75006 B |
| BatchMixedReadWrite            |  42.628 μs |   9.3181 μs |   0.5108 μs | 0.6714 | 0.0610 |        8979 B |
| BatchScalar                    |  44.733 μs |  16.0856 μs |   0.8817 μs | 0.6714 | 0.0610 |        9099 B |
| BatchNonQuery                  |  46.321 μs |  25.1218 μs |   1.3770 μs | 0.7324 | 0.0610 |        9507 B |
| RowCountAfterInsert            |  35.288 μs |   0.3483 μs |   0.0191 μs | 0.1831 |      - |        2387 B |
| RowCountAfterUpdate            |  39.085 μs |  11.6123 μs |   0.6365 μs | 0.1831 |      - |        3011 B |
| RowCountAfterSelect            |  37.591 μs |   6.4837 μs |   0.3554 μs | 0.2441 |      - |        3699 B |
| ConnectionOpen                 |   9.217 μs |   2.4397 μs |   0.1337 μs | 0.0153 |      - |         352 B |
| CreateSchema                   |  51.145 μs |   5.5637 μs |   0.3050 μs | 0.2441 |      - |        3212 B |
| InsertSingle                   |  38.914 μs |  24.2638 μs |   1.3300 μs | 0.2441 |      - |        3123 B |
| InsertBatch100                 | 227.767 μs |  37.0181 μs |   2.0291 μs | 5.3711 |      - |       70422 B |
| InsertBatch100Parallel         |         NA |          NA |          NA |     NA |     NA |            NA |
| SelectByPk                     |  39.903 μs |  22.8720 μs |   1.2537 μs | 0.2441 |      - |        3163 B |
| SelectJoin                     |  63.485 μs |  20.9466 μs |   1.1482 μs | 0.3662 |      - |        6062 B |
| UpdateByPk                     |  39.706 μs |  11.5439 μs |   0.6328 μs | 0.2441 |      - |        3795 B |
| DeleteByPk                     |  40.804 μs |   9.5131 μs |   0.5214 μs | 0.3052 |      - |        4307 B |
| StringAggregateOrdered         |  47.272 μs |  11.8505 μs |   0.6496 μs | 0.3052 |      - |        4547 B |
| StringAggregateDistinct        |  45.107 μs |   7.2682 μs |   0.3984 μs | 0.3052 |      - |        4547 B |
| StringAggregateCustomSeparator |  42.813 μs |   6.7765 μs |   0.3714 μs | 0.3052 |      - |        3907 B |
| StringAggregateLargeGroup      | 143.492 μs |  32.4170 μs |   1.7769 μs | 2.9297 |      - |       37358 B |
| Upsert                         |  39.333 μs |   9.7864 μs |   0.5364 μs | 0.3052 |      - |        3955 B |
| StringAggregate                |  43.468 μs |   9.0223 μs |   0.4945 μs | 0.3052 |      - |        4451 B |
| DateScalar                     |  10.628 μs |   9.0329 μs |   0.4951 μs | 0.0763 |      - |        1064 B |
| JsonScalarRead                 |  10.695 μs |   3.7688 μs |   0.2066 μs | 0.0916 |      - |        1176 B |
| JsonPathRead                   |  10.066 μs |   5.7740 μs |   0.3165 μs | 0.0916 |      - |        1216 B |
| TemporalCurrentTimestamp       |   9.391 μs |   1.7439 μs |   0.0956 μs | 0.0763 |      - |        1064 B |
| TemporalDateAdd                |  10.417 μs |   1.1110 μs |   0.0609 μs | 0.0763 |      - |        1088 B |
| TemporalNowWhere               |  38.077 μs |   6.5741 μs |   0.3604 μs | 0.2441 |      - |        3227 B |
| TemporalNowOrderBy             |  44.172 μs |  20.6365 μs |   1.1312 μs | 0.3052 |      - |        3859 B |
| SavepointCreate                |  12.481 μs |   1.4862 μs |   0.0815 μs | 0.4425 | 0.1068 |        5618 B |
| RollbackToSavepoint            |  43.831 μs |   1.9429 μs |   0.1065 μs | 0.7324 | 0.0610 |        9516 B |
| ReleaseSavepoint               |  13.203 μs |   2.0746 μs |   0.1137 μs | 0.4883 | 0.1068 |        6162 B |
| NestedSavepointFlow            |  49.363 μs |   1.3840 μs |   0.0759 μs | 0.8545 | 0.0610 |       11345 B |
| TransactionCommit              |  38.811 μs |   3.2153 μs |   0.1762 μs | 0.6104 | 0.0610 |        7707 B |
| TransactionRollback            |  42.767 μs |  24.9536 μs |   1.3678 μs | 0.6104 | 0.0610 |        7715 B |

Benchmarks with issues:
  Sqlite_Native_Benchmarks.InsertBatch100Parallel: Job-ZDAPPP(IterationCount=3, LaunchCount=1, RunStrategy=Throughput, WarmupCount=1)
