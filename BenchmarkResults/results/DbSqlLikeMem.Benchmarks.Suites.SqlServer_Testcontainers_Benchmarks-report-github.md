```

BenchmarkDotNet v0.15.8, Windows 11 (10.0.26200.8037/25H2/2025Update/HudsonValley2)
Intel Core Ultra 9 285H 2.90GHz, 1 CPU, 16 logical and 16 physical cores
.NET SDK 10.0.200
  [Host] : .NET 8.0.25 (8.0.25, 8.0.2526.11203), X64 RyuJIT x86-64-v3

Job=InProcess-PreProvisioned  Toolchain=InProcessNoEmitToolchain  IterationCount=3  
LaunchCount=1  RunStrategy=Throughput  WarmupCount=1  

```
| Method                            | Mean [μs]         | Error [μs]        | StdDev [μs]     | Gen0   | Gen1   | Allocated [B] |
|---------------------------------- |------------------:|------------------:|----------------:|-------:|-------:|--------------:|
| CteSimple                         |   154,786.7222 μs |   990,815.7844 μs |  54,309.9567 μs |      - |      - |       43388 B |
| WindowRowNumber                   |    63,749.7708 μs |    35,353.1037 μs |   1,937.8229 μs |      - |      - |       44457 B |
| WindowLag                         |    70,501.7458 μs |   115,172.4521 μs |   6,312.9908 μs |      - |      - |       44462 B |
| ParseSimpleSelect                 |         0.2387 μs |         0.3690 μs |       0.0202 μs | 0.0286 |      - |         360 B |
| ParseComplexJoin                  |         0.8436 μs |         0.1302 μs |       0.0071 μs | 0.1736 |      - |        2184 B |
| ParseInsertReturning              |         0.5274 μs |         0.4248 μs |       0.0233 μs | 0.0820 |      - |        1040 B |
| ParseOnConflictDoUpdate           |         0.8489 μs |         1.6178 μs |       0.0887 μs | 0.1287 |      - |        1616 B |
| ParseAutoDialectTopLimitFetch     |         0.4076 μs |         0.5024 μs |       0.0275 μs | 0.0515 |      - |         648 B |
| PivotCount                        |    65,733.6259 μs |    39,770.5902 μs |   2,179.9603 μs |      - |      - |       44089 B |
| ReturningInsert                   |    54,287.5467 μs |    59,792.8733 μs |   3,277.4492 μs |      - |      - |       43401 B |
| ReturningUpdate                   |    74,982.2722 μs |    27,736.5456 μs |   1,520.3337 μs |      - |      - |       44257 B |
| MergeBasic                        |    85,247.9889 μs |   256,334.1869 μs |  14,050.5418 μs |      - |      - |       44561 B |
| PartitionPruningSelect            |   247,794.7167 μs |   213,280.1000 μs |  11,690.6020 μs |      - |      - |       54696 B |
| InsertBatch10                     |   141,498.0750 μs |   141,071.8447 μs |   7,732.6239 μs |      - |      - |       48490 B |
| BatchInsert10                     |    58,855.8667 μs |    20,766.5246 μs |   1,138.2833 μs |      - |      - |       45652 B |
| BatchInsert100                    |    63,466.9111 μs |   158,861.3786 μs |   8,707.7283 μs |      - |      - |       62501 B |
| BatchMixedReadWrite               |    80,118.7389 μs |   142,431.9521 μs |   7,807.1759 μs |      - |      - |       45465 B |
| BatchScalar                       |    75,842.8083 μs |    48,032.0579 μs |   2,632.7992 μs |      - |      - |       45758 B |
| BatchNonQuery                     |    78,888.3952 μs |   108,169.9861 μs |   5,929.1620 μs |      - |      - |       45639 B |
| BatchReaderMultiResult            |    88,288.5111 μs |   155,003.9966 μs |   8,496.2921 μs |      - |      - |       45325 B |
| BatchTransactionControl           |    54,376.6000 μs |    16,350.8240 μs |     896.2438 μs |      - |      - |       42925 B |
| ParseMultiStatementBatch          |         0.8907 μs |         1.6568 μs |       0.0908 μs | 0.1974 |      - |        2488 B |
| RowCountInBatch                   |    68,396.4000 μs |    49,270.6469 μs |   2,700.6904 μs |      - |      - |       43968 B |
| RowCountAfterInsert               |    56,946.1033 μs |    30,088.7393 μs |   1,649.2653 μs |      - |      - |       41780 B |
| RowCountAfterUpdate               |    81,034.6905 μs |   101,847.7438 μs |   5,582.6185 μs |      - |      - |       42565 B |
| RowCountAfterSelect               |    66,671.6958 μs |    44,780.6656 μs |   2,454.5794 μs |      - |      - |       44240 B |
| ConnectionOpen                    |    24,222.9635 μs |   116,798.4071 μs |   6,402.1148 μs |      - |      - |       40033 B |
| CreateSchema                      |    66,120.5000 μs |    64,481.2873 μs |   3,534.4370 μs |      - |      - |       42485 B |
| InsertSingle                      |    59,068.6148 μs |    41,573.1871 μs |   2,278.7667 μs |      - |      - |       43438 B |
| InsertBatch100                    | 1,099,243.8667 μs |   560,146.9417 μs |  30,703.5441 μs |      - |      - |       94960 B |
| InsertBatch100Parallel            |   848,235.3667 μs | 3,271,677.1634 μs | 179,331.6658 μs |      - |      - |     4765712 B |
| SelectByPk                        |    68,838.1750 μs |    63,203.5282 μs |   3,464.3987 μs |      - |      - |       43588 B |
| SelectJoin                        |   123,207.7400 μs |   107,477.3691 μs |   5,891.1973 μs |      - |      - |       45968 B |
| UpdateByPk                        |    77,123.9143 μs |    81,284.0170 μs |   4,455.4513 μs |      - |      - |       44160 B |
| DeleteByPk                        |   104,595.0500 μs |   246,436.4030 μs |  13,508.0109 μs |      - |      - |       44601 B |
| ExecutionPlan                     |    63,944.8958 μs |    35,161.0279 μs |   1,927.2946 μs |      - |      - |       43766 B |
| ExecutionPlanSelect               |    66,614.7792 μs |    31,935.1864 μs |   1,750.4753 μs |      - |      - |       43730 B |
| ExecutionPlanJoin                 |   129,090.1267 μs |   108,729.3421 μs |   5,959.8222 μs |      - |      - |       45709 B |
| ExecutionPlanDml                  |    47,399.1194 μs |    41,270.1357 μs |   2,262.1554 μs |      - |      - |       41889 B |
| DebugTraceSelect                  |    56,676.1296 μs |    22,069.1031 μs |   1,209.6820 μs |      - |      - |       43738 B |
| DebugTraceBatch                   |    59,370.8833 μs |    22,894.3908 μs |   1,254.9188 μs |      - |      - |       42880 B |
| DebugTraceJson                    |         0.5205 μs |         0.1952 μs |       0.0107 μs | 0.0381 |      - |         479 B |
| LastExecutionPlansHistory         |    59,907.5889 μs |    36,929.7216 μs |   2,024.2427 μs |      - |      - |       44703 B |
| StringAggregateOrdered            |    67,242.6458 μs |    20,343.4107 μs |   1,115.0910 μs |      - |      - |       44504 B |
| StringAggregateDistinct           |    77,884.3905 μs |    45,726.5248 μs |   2,506.4251 μs |      - |      - |       44648 B |
| StringAggregateCustomSeparator    |    59,612.1963 μs |    24,445.2442 μs |   1,339.9263 μs |      - |      - |       43985 B |
| StringAggregateLargeGroup         |   495,311.0667 μs |   676,604.1417 μs |  37,086.9563 μs |      - |      - |       72296 B |
| ParseStringAggregateWithinGroup   |         0.4960 μs |         0.2780 μs |       0.0152 μs | 0.0906 |      - |        1144 B |
| Upsert                            |    69,718.7917 μs |     6,018.5610 μs |     329.8976 μs |      - |      - |       44380 B |
| SequenceNextValue                 |    51,732.6067 μs |    24,049.5786 μs |   1,318.2386 μs |      - |      - |       42884 B |
| StringAggregate                   |   107,252.2917 μs |   551,817.0060 μs |  30,246.9522 μs |      - |      - |       44412 B |
| DateScalar                        |    16,143.5023 μs |    64,445.7102 μs |   3,532.4869 μs |      - |      - |       41390 B |
| JsonScalarRead                    |    19,082.8927 μs |     6,314.2090 μs |     346.1031 μs |      - |      - |       41581 B |
| JsonPathRead                      |    22,525.9839 μs |    30,385.7325 μs |   1,665.5445 μs |      - |      - |       41635 B |
| ParseJsonExtract                  |         0.6030 μs |         4.2486 μs |       0.2329 μs | 0.0634 |      - |         800 B |
| JsonInsertCast                    |    23,369.0531 μs |    34,143.8894 μs |   1,871.5418 μs |      - |      - |       41627 B |
| TempTableCreateAndUse             |    43,157.8061 μs |    34,706.4633 μs |   1,902.3784 μs |      - |      - |       43370 B |
| TempTableCrossConnectionIsolation |    74,396.2042 μs |     6,622.7877 μs |     363.0173 μs |      - |      - |       83393 B |
| ResetVolatileData                 |    17,075.1276 μs |     4,453.6601 μs |     244.1201 μs |      - |      - |       40056 B |
| ResetAllVolatileData              |    17,655.4552 μs |     7,974.5346 μs |     437.1112 μs |      - |      - |       40056 B |
| ConnectionReopenAfterClose        |    30,683.0289 μs |    55,318.7663 μs |   3,032.2083 μs |      - |      - |       79632 B |
| FluentSchemaBuild                 |         0.0444 μs |         0.0844 μs |       0.0046 μs | 0.0172 |      - |         216 B |
| FluentSeed100                     |         4.8227 μs |         0.6887 μs |       0.0378 μs | 0.6332 | 0.0153 |        8040 B |
| FluentSeed1000                    |        51.1041 μs |        72.5148 μs |       3.9748 μs | 6.3477 | 1.1597 |       80040 B |
| FluentScenarioCompose             |         0.9416 μs |         0.2795 μs |       0.0153 μs | 0.1049 |      - |        1320 B |
| SchemaSnapshotExport              |    22,126.0081 μs |   173,165.4937 μs |   9,491.7851 μs |      - |      - |       39990 B |
| SchemaSnapshotToJson              |    21,778.5836 μs |   178,770.1014 μs |   9,798.9925 μs |      - |      - |       40374 B |
| SchemaSnapshotLoadJson            |         0.7340 μs |         0.4189 μs |       0.0230 μs | 0.0324 |      - |         408 B |
| SchemaSnapshotApply               |    21,261.2318 μs |   159,569.1229 μs |   8,746.5221 μs |      - |      - |       42883 B |
| SchemaSnapshotRoundTrip           |    17,496.3604 μs |    24,365.1094 μs |   1,335.5339 μs |      - |      - |       40706 B |
| SchemaSnapshotCompare             |    16,570.0594 μs |     6,268.7699 μs |     343.6124 μs |      - |      - |       40871 B |
| TemporalCurrentTimestamp          |    19,309.1161 μs |    11,505.7691 μs |     630.6700 μs |      - |      - |       41367 B |
| TemporalDateAdd                   |    19,211.1760 μs |    11,525.8865 μs |     631.7727 μs |      - |      - |       41378 B |
| TemporalNowWhere                  |    49,801.3900 μs |    16,301.0294 μs |     893.5144 μs |      - |      - |       43348 B |
| TemporalNowOrderBy                |    59,334.1500 μs |    15,182.0548 μs |     832.1797 μs |      - |      - |       43989 B |
| SavepointCreate                   |    21,170.1667 μs |     3,299.8515 μs |     180.8760 μs |      - |      - |       41046 B |
| RollbackToSavepoint               |    56,310.0600 μs |    47,563.7092 μs |   2,607.1274 μs |      - |      - |       45358 B |
| ReleaseSavepoint                  |    21,555.6708 μs |     6,254.5120 μs |     342.8309 μs |      - |      - |       41647 B |
| NestedSavepointFlow               |    61,158.3259 μs |     1,491.2328 μs |      81.7395 μs |      - |      - |       47086 B |
| TempTableRollback                 |    27,965.8094 μs |     8,286.2879 μs |     454.1994 μs |      - |      - |       43068 B |
| TransactionCommit                 |    53,079.0100 μs |    25,236.8038 μs |   1,383.3144 μs |      - |      - |       43929 B |
| TransactionRollback               |    49,673.7788 μs |    24,840.6039 μs |   1,361.5973 μs |      - |      - |       43817 B |
