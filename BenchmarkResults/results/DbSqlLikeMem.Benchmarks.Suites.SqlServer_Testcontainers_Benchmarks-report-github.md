```

BenchmarkDotNet v0.15.8, Windows 11 (10.0.26200.8037/25H2/2025Update/HudsonValley2)
Intel Core Ultra 9 285H 2.90GHz, 1 CPU, 16 logical and 16 physical cores
.NET SDK 10.0.200
  [Host]     : .NET 8.0.25 (8.0.25, 8.0.2526.11203), X64 RyuJIT x86-64-v3
  Job-ZDAPPP : .NET 8.0.25 (8.0.25, 8.0.2526.11203), X64 RyuJIT x86-64-v3

IterationCount=3  LaunchCount=1  RunStrategy=Throughput  
WarmupCount=1  

```
| Method                         | Mean [μs]       | Error [μs]        | StdDev [μs]    | Gen0   | Allocated [B] |
|------------------------------- |----------------:|------------------:|---------------:|-------:|--------------:|
| CteSimple                      |  17,984.4219 μs |    30,638.6503 μs |  1,679.4078 μs |      - |        3095 B |
| WindowRowNumber                |  32,666.3222 μs |    88,105.2573 μs |  4,829.3465 μs |      - |        3960 B |
| WindowLag                      |  30,876.7396 μs |    48,886.3210 μs |  2,679.6242 μs |      - |        3968 B |
| InsertBatch10                  |  75,481.3467 μs |   113,009.6620 μs |  6,194.4409 μs |      - |        7136 B |
| BatchInsert10                  |  26,843.8323 μs |     8,272.8725 μs |    453.4641 μs |      - |        8831 B |
| BatchInsert100                 |  76,425.8867 μs |   153,533.9740 μs |  8,415.7152 μs |      - |       60656 B |
| BatchMixedReadWrite            |  23,290.8250 μs |    10,736.2446 μs |    588.4898 μs |      - |        4671 B |
| BatchScalar                    |  36,170.7622 μs |   119,424.7470 μs |  6,546.0734 μs |      - |        5240 B |
| BatchNonQuery                  |  37,991.9795 μs |    12,246.9283 μs |    671.2955 μs |      - |        5001 B |
| RowCountAfterInsert            |  24,769.5021 μs |    18,762.4256 μs |  1,028.4319 μs |      - |        1919 B |
| RowCountAfterUpdate            |  41,203.1583 μs |   148,055.5983 μs |  8,115.4270 μs |      - |        2327 B |
| RowCountAfterSelect            |  30,927.2911 μs |    44,875.3844 μs |  2,459.7713 μs |      - |        3704 B |
| ConnectionOpen                 |       0.8333 μs |         0.0783 μs |      0.0043 μs | 0.0315 |         400 B |
| CreateSchema                   |  30,408.6800 μs |    24,275.2755 μs |  1,330.6098 μs |      - |        2464 B |
| InsertSingle                   |  23,390.3969 μs |     5,732.1129 μs |    314.1965 μs |      - |        2999 B |
| InsertBatch100                 | 719,054.6333 μs | 1,435,193.5295 μs | 78,667.8005 μs |      - |       48896 B |
| InsertBatch100Parallel         |              NA |                NA |             NA |     NA |            NA |
| SelectByPk                     |  29,471.2490 μs |     5,030.7655 μs |    275.7532 μs |      - |        3039 B |
| SelectJoin                     |  57,509.4963 μs |    50,314.9553 μs |  2,757.9325 μs |      - |        5024 B |
| UpdateByPk                     |  40,935.4000 μs |     5,359.2657 μs |    293.7594 μs |      - |        3457 B |
| DeleteByPk                     |  52,346.8394 μs |   146,647.3513 μs |  8,038.2362 μs |      - |        3772 B |
| StringAggregateOrdered         |  46,714.3806 μs |    61,895.6794 μs |  3,392.7111 μs |      - |        3911 B |
| StringAggregateDistinct        |  48,982.9848 μs |   139,463.4221 μs |  7,644.4608 μs |      - |        3940 B |
| StringAggregateCustomSeparator |  31,806.1958 μs |    83,277.3407 μs |  4,564.7121 μs |      - |        3487 B |
| StringAggregateLargeGroup      | 354,232.8667 μs |   275,800.0380 μs | 15,117.5308 μs |      - |       26544 B |
| Upsert                         |  38,697.6667 μs |     1,579.1517 μs |     86.5586 μs |      - |        3825 B |
| SequenceNextValue              |  24,125.9990 μs |    30,591.9664 μs |  1,676.8489 μs |      - |        2519 B |
| StringAggregate                |  36,952.2833 μs |    32,247.7341 μs |  1,767.6071 μs |      - |        3888 B |
| DateScalar                     |     564.9288 μs |     1,233.3448 μs |     67.6038 μs |      - |        1528 B |
| JsonScalarRead                 |     599.2258 μs |       996.0081 μs |     54.5946 μs |      - |        1656 B |
| JsonPathRead                   |     654.8914 μs |       205.2350 μs |     11.2496 μs |      - |        1680 B |
| TemporalCurrentTimestamp       |     524.3409 μs |       459.1536 μs |     25.1678 μs |      - |        1528 B |
| TemporalDateAdd                |     611.3628 μs |     1,744.6498 μs |     95.6301 μs |      - |        1528 B |
| TemporalNowWhere               |  24,342.5938 μs |    29,201.3705 μs |  1,600.6257 μs |      - |        3047 B |
| TemporalNowOrderBy             |  33,756.8133 μs |    97,570.4949 μs |  5,348.1681 μs |      - |        3528 B |
| SavepointCreate                |   1,694.7946 μs |     3,192.6538 μs |    175.0001 μs |      - |        1648 B |
| RollbackToSavepoint            |  27,525.1708 μs |    20,672.1866 μs |  1,133.1123 μs |      - |        5054 B |
| ReleaseSavepoint               |   2,161.3933 μs |     5,160.4280 μs |    282.8605 μs |      - |        2248 B |
| NestedSavepointFlow            |  27,510.8604 μs |    56,709.5208 μs |  3,108.4402 μs |      - |        6661 B |
| TransactionCommit              |  25,265.9479 μs |    49,528.1874 μs |  2,714.8071 μs |      - |        3648 B |
| TransactionRollback            |  19,352.9844 μs |    18,887.0806 μs |  1,035.2646 μs |      - |        3623 B |

Benchmarks with issues:
  SqlServer_Testcontainers_Benchmarks.InsertBatch100Parallel: Job-ZDAPPP(IterationCount=3, LaunchCount=1, RunStrategy=Throughput, WarmupCount=1)
