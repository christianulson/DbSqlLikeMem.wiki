```

BenchmarkDotNet v0.15.8, Windows 11 (10.0.26200.8037/25H2/2025Update/HudsonValley2)
Intel Core Ultra 9 285H 2.90GHz, 1 CPU, 16 logical and 16 physical cores
.NET SDK 10.0.200
  [Host]     : .NET 8.0.25 (8.0.25, 8.0.2526.11203), X64 RyuJIT x86-64-v3
  Job-ZDAPPP : .NET 8.0.25 (8.0.25, 8.0.2526.11203), X64 RyuJIT x86-64-v3

IterationCount=3  LaunchCount=1  RunStrategy=Throughput  
WarmupCount=1  

```
| Method                         | Mean [μs]      | Error [μs]      | StdDev [μs]  | Median [μs]    | Allocated [KB] |
|------------------------------- |---------------:|----------------:|-------------:|---------------:|---------------:|
| CteSimple                      | 2,163,278.0 μs |     69,474.5 μs |   3,808.1 μs | 2,162,144.6 μs |       46.25 KB |
| WindowRowNumber                | 1,547,324.5 μs |  9,532,153.6 μs | 522,489.5 μs | 1,247,783.6 μs |       51.17 KB |
| WindowLag                      | 2,164,064.0 μs |    157,562.5 μs |   8,636.5 μs | 2,164,838.5 μs |       51.38 KB |
| InsertBatch10                  | 1,559,217.1 μs |  9,375,038.6 μs | 513,877.5 μs | 1,284,283.6 μs |       62.71 KB |
| BatchInsert10                  | 2,150,443.1 μs |     75,333.9 μs |   4,129.3 μs | 2,152,123.1 μs |       68.62 KB |
| BatchInsert100                 | 2,171,673.7 μs |     57,313.4 μs |   3,141.5 μs | 2,171,533.8 μs |      287.37 KB |
| BatchMixedReadWrite            | 1,546,611.1 μs |  9,491,234.2 μs | 520,246.6 μs | 1,258,251.8 μs |       45.55 KB |
| BatchScalar                    | 1,264,546.7 μs |    179,036.9 μs |   9,813.6 μs | 1,262,427.9 μs |       61.85 KB |
| BatchNonQuery                  | 1,853,652.7 μs |  9,668,091.2 μs | 529,940.7 μs | 2,157,396.0 μs |       47.93 KB |
| RowCountAfterInsert            | 1,531,967.1 μs |  9,837,711.5 μs | 539,238.2 μs | 1,228,843.4 μs |        20.7 KB |
| RowCountAfterUpdate            | 2,174,873.5 μs |    307,614.2 μs |  16,861.4 μs | 2,166,785.2 μs |       23.33 KB |
| RowCountAfterSelect            | 1,247,845.5 μs |    443,612.1 μs |  24,315.9 μs | 1,261,170.8 μs |       43.33 KB |
| ConnectionOpen                 | 1,155,840.8 μs |    159,162.6 μs |   8,724.2 μs | 1,158,170.0 μs |        13.4 KB |
| CreateSchema                   | 2,145,749.7 μs |     83,393.4 μs |   4,571.1 μs | 2,144,180.3 μs |       22.59 KB |
| InsertSingle                   | 1,874,142.9 μs |  9,357,448.6 μs | 512,913.3 μs | 2,169,816.2 μs |       40.45 KB |
| InsertBatch100                 | 2,150,874.8 μs |    322,072.4 μs |  17,653.9 μs | 2,151,566.8 μs |      287.21 KB |
| InsertBatch100Parallel         | 2,170,084.1 μs |    138,327.5 μs |   7,582.2 μs | 2,173,821.4 μs |      294.14 KB |
| SelectByPk                     | 1,541,369.7 μs |  9,566,868.9 μs | 524,392.4 μs | 1,241,751.0 μs |       40.58 KB |
| SelectJoin                     | 2,165,886.0 μs |    163,825.6 μs |   8,979.8 μs | 2,170,563.0 μs |       50.09 KB |
| UpdateByPk                     | 1,546,838.4 μs |  9,641,024.8 μs | 528,457.1 μs | 1,249,902.6 μs |       43.02 KB |
| DeleteByPk                     | 1,176,483.9 μs |    257,091.4 μs |  14,092.0 μs | 1,172,864.1 μs |       45.34 KB |
| StringAggregateOrdered         | 1,882,825.4 μs |  9,253,945.2 μs | 507,240.0 μs | 2,173,441.4 μs |       45.81 KB |
| StringAggregateDistinct        | 1,225,249.7 μs |    977,769.6 μs |  53,594.9 μs | 1,241,296.3 μs |       45.76 KB |
| StringAggregateCustomSeparator | 1,224,387.6 μs |    603,537.4 μs |  33,081.9 μs | 1,234,434.8 μs |       43.34 KB |
| StringAggregateLargeGroup      | 2,158,617.2 μs |    150,055.7 μs |   8,225.1 μs | 2,156,729.7 μs |       163.7 KB |
| Upsert                         | 1,254,077.3 μs |    248,486.6 μs |  13,620.4 μs | 1,260,222.2 μs |       44.04 KB |
| SequenceNextValue              | 1,149,881.2 μs |    231,246.8 μs |  12,675.4 μs | 1,151,598.6 μs |       37.94 KB |
| StringAggregate                | 1,537,295.9 μs |  9,917,605.0 μs | 543,617.4 μs | 1,225,157.3 μs |       45.79 KB |
| DateScalar                     | 1,162,724.6 μs |    283,828.4 μs |  15,557.6 μs | 1,160,910.9 μs |       34.03 KB |
| JsonScalarRead                 | 1,156,935.6 μs |    238,435.9 μs |  13,069.5 μs | 1,155,485.5 μs |       34.26 KB |
| JsonPathRead                   | 1,144,700.5 μs |     84,366.6 μs |   4,624.4 μs | 1,143,236.8 μs |       34.33 KB |
| TemporalCurrentTimestamp       | 1,162,239.7 μs |    133,526.5 μs |   7,319.0 μs | 1,164,437.8 μs |       34.03 KB |
| TemporalDateAdd                | 1,144,218.7 μs |     71,433.3 μs |   3,915.5 μs | 1,144,283.4 μs |       34.09 KB |
| TemporalNowWhere               | 1,218,156.6 μs |    486,854.9 μs |  26,686.2 μs | 1,217,755.4 μs |       40.62 KB |
| TemporalNowOrderBy             | 1,609,604.2 μs | 10,290,602.3 μs | 564,062.6 μs | 1,292,629.3 μs |       43.23 KB |
| SavepointCreate                |             NA |              NA |           NA |             NA |             NA |
| RollbackToSavepoint            |             NA |              NA |           NA |             NA |             NA |
| ReleaseSavepoint               |             NA |              NA |           NA |             NA |             NA |
| NestedSavepointFlow            |             NA |              NA |           NA |             NA |             NA |
| TransactionCommit              | 1,537,988.7 μs |  9,482,550.8 μs | 519,770.6 μs | 1,258,585.7 μs |       40.79 KB |
| TransactionRollback            | 1,547,038.8 μs |  9,988,912.1 μs | 547,526.0 μs | 1,248,922.1 μs |       40.59 KB |

Benchmarks with issues:
  Db2_Testcontainers_Benchmarks.SavepointCreate: Job-ZDAPPP(IterationCount=3, LaunchCount=1, RunStrategy=Throughput, WarmupCount=1)
  Db2_Testcontainers_Benchmarks.RollbackToSavepoint: Job-ZDAPPP(IterationCount=3, LaunchCount=1, RunStrategy=Throughput, WarmupCount=1)
  Db2_Testcontainers_Benchmarks.ReleaseSavepoint: Job-ZDAPPP(IterationCount=3, LaunchCount=1, RunStrategy=Throughput, WarmupCount=1)
  Db2_Testcontainers_Benchmarks.NestedSavepointFlow: Job-ZDAPPP(IterationCount=3, LaunchCount=1, RunStrategy=Throughput, WarmupCount=1)
