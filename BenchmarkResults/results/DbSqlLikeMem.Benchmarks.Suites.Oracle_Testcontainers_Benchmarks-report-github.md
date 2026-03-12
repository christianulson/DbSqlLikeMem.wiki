```

BenchmarkDotNet v0.15.8, Windows 11 (10.0.26200.8037/25H2/2025Update/HudsonValley2)
Intel Core Ultra 9 285H 2.90GHz, 1 CPU, 16 logical and 16 physical cores
.NET SDK 10.0.200
  [Host]     : .NET 8.0.25 (8.0.25, 8.0.2526.11203), X64 RyuJIT x86-64-v3
  Job-ZDAPPP : .NET 8.0.25 (8.0.25, 8.0.2526.11203), X64 RyuJIT x86-64-v3

IterationCount=3  LaunchCount=1  RunStrategy=Throughput  
WarmupCount=1  

```
| Method                         | Mean [μs]      | Error [μs]       | StdDev [μs]     | Median [μs]    | Gen0   | Allocated [KB] |
|------------------------------- |---------------:|-----------------:|----------------:|---------------:|-------:|---------------:|
| CteSimple                      | 205,049.000 μs | 2,341,834.494 μs | 128,363.8513 μs | 161,851.000 μs |      - |          10 KB |
| WindowRowNumber                |  84,605.106 μs |   102,495.604 μs |   5,618.1299 μs |  86,448.783 μs |      - |       11.39 KB |
| WindowLag                      |  83,160.648 μs |    66,928.106 μs |   3,668.5554 μs |  84,474.014 μs |      - |       11.41 KB |
| InsertBatch10                  | 102,946.858 μs |    38,728.307 μs |   2,122.8292 μs | 102,529.200 μs |      - |       19.63 KB |
| BatchInsert10                  |  87,546.650 μs |   141,207.815 μs |   7,740.0769 μs |  90,524.425 μs |      - |       20.18 KB |
| BatchInsert100                 | 176,856.700 μs |   148,151.271 μs |   8,120.6711 μs | 172,983.425 μs |      - |      131.04 KB |
| BatchMixedReadWrite            |  69,422.944 μs |    70,486.864 μs |   3,863.6229 μs |  68,174.883 μs |      - |       11.67 KB |
| BatchScalar                    |  90,496.643 μs |    59,874.962 μs |   3,281.9487 μs |  92,055.214 μs |      - |       14.06 KB |
| BatchNonQuery                  |  90,521.390 μs |   263,108.441 μs |  14,421.8615 μs |  87,617.571 μs |      - |       12.64 KB |
| RowCountAfterInsert            |  80,117.633 μs |   249,779.901 μs |  13,691.2793 μs |  73,002.812 μs |      - |        5.55 KB |
| RowCountAfterUpdate            |  83,657.850 μs |   261,468.573 μs |  14,331.9748 μs |  75,928.875 μs |      - |        6.75 KB |
| RowCountAfterSelect            |  88,186.675 μs |    41,100.516 μs |   2,252.8580 μs |  87,479.125 μs |      - |       10.49 KB |
| ConnectionOpen                 |       5.958 μs |         3.861 μs |       0.2116 μs |       5.911 μs | 0.2365 |        2.98 KB |
| CreateSchema                   |  38,933.000 μs |    48,656.808 μs |   2,667.0438 μs |  38,616.133 μs |      - |        5.87 KB |
| InsertSingle                   |  86,993.000 μs |   411,855.163 μs |  22,575.1713 μs |  83,464.175 μs |      - |         9.2 KB |
| InsertBatch100                 | 511,380.400 μs |   738,720.906 μs |  40,491.7857 μs | 529,647.300 μs |      - |      126.59 KB |
| InsertBatch100Parallel         | 528,587.167 μs | 1,354,178.355 μs |  74,227.0854 μs | 562,412.200 μs |      - |      200.33 KB |
| SelectByPk                     | 104,105.838 μs |   503,133.647 μs |  27,578.4531 μs | 108,502.643 μs |      - |        9.05 KB |
| SelectJoin                     | 222,062.167 μs | 1,482,328.831 μs |  81,251.4455 μs | 187,877.300 μs |      - |        15.4 KB |
| UpdateByPk                     | 101,149.150 μs |   447,464.869 μs |  24,527.0595 μs |  89,598.550 μs |      - |       10.12 KB |
| DeleteByPk                     |  90,362.508 μs |   136,143.308 μs |   7,462.4741 μs |  86,063.025 μs |      - |       10.97 KB |
| StringAggregateOrdered         |  88,429.083 μs |   123,810.128 μs |   6,786.4509 μs |  88,641.275 μs |      - |       11.89 KB |
| StringAggregateDistinct        | 116,450.278 μs |   842,607.538 μs |  46,186.1626 μs |  96,735.400 μs |      - |       11.95 KB |
| StringAggregateCustomSeparator |  91,618.581 μs |   298,257.847 μs |  16,348.5191 μs |  90,404.457 μs |      - |       10.68 KB |
| StringAggregateLargeGroup      | 381,244.000 μs | 2,822,542.178 μs | 154,713.0617 μs | 318,711.700 μs |      - |       68.89 KB |
| Upsert                         | 101,412.710 μs |   223,480.285 μs |  12,249.7086 μs |  99,834.729 μs |      - |       11.91 KB |
| SequenceNextValue              |  19,610.143 μs |     8,211.584 μs |     450.1046 μs |  19,378.466 μs |      - |        7.87 KB |
| StringAggregate                |  92,402.810 μs |   123,347.711 μs |   6,761.1043 μs |  89,043.357 μs |      - |       11.78 KB |
| DateScalar                     |     432.121 μs |     1,050.218 μs |      57.5660 μs |     458.811 μs |      - |        3.99 KB |
| JsonScalarRead                 |     428.246 μs |     1,270.465 μs |      69.6384 μs |     465.108 μs |      - |        3.99 KB |
| JsonPathRead                   |     463.245 μs |     1,509.875 μs |      82.7613 μs |     435.108 μs |      - |        4.02 KB |
| TemporalCurrentTimestamp       |     459.408 μs |     1,113.256 μs |      61.0213 μs |     447.026 μs |      - |        4.02 KB |
| TemporalDateAdd                |     481.108 μs |     1,273.297 μs |      69.7937 μs |     456.775 μs |      - |        3.85 KB |
| TemporalNowWhere               | 104,268.667 μs |   452,379.678 μs |  24,796.4567 μs |  96,612.214 μs |      - |        9.17 KB |
| TemporalNowOrderBy             |  79,030.200 μs |    19,558.158 μs |   1,072.0486 μs |  79,045.057 μs |      - |       10.28 KB |
| SavepointCreate                |     902.978 μs |     1,980.884 μs |     108.5789 μs |     946.082 μs |      - |        4.07 KB |
| RollbackToSavepoint            |  82,797.343 μs |   106,704.043 μs |   5,848.8087 μs |  80,730.529 μs |      - |       11.84 KB |
| ReleaseSavepoint               |             NA |               NA |              NA |             NA |     NA |             NA |
| NestedSavepointFlow            |             NA |               NA |              NA |             NA |     NA |             NA |
| TransactionCommit              |  96,844.419 μs |   298,660.032 μs |  16,370.5642 μs |  99,544.286 μs |      - |        9.59 KB |
| TransactionRollback            |  81,467.700 μs |   119,141.497 μs |   6,530.5475 μs |  80,584.083 μs |      - |        9.66 KB |

Benchmarks with issues:
  Oracle_Testcontainers_Benchmarks.ReleaseSavepoint: Job-ZDAPPP(IterationCount=3, LaunchCount=1, RunStrategy=Throughput, WarmupCount=1)
  Oracle_Testcontainers_Benchmarks.NestedSavepointFlow: Job-ZDAPPP(IterationCount=3, LaunchCount=1, RunStrategy=Throughput, WarmupCount=1)
