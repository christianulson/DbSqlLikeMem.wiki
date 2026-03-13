```

BenchmarkDotNet v0.15.8, Windows 11 (10.0.26200.8037/25H2/2025Update/HudsonValley2)
Intel Core Ultra 9 285H 2.90GHz, 1 CPU, 16 logical and 16 physical cores
.NET SDK 10.0.200
  [Host] : .NET 8.0.25 (8.0.25, 8.0.2526.11203), X64 RyuJIT x86-64-v3

Job=InProcess-PreProvisioned  Toolchain=InProcessNoEmitToolchain  IterationCount=3  
LaunchCount=1  RunStrategy=Throughput  WarmupCount=1  

```
| Method                            | Mean [μs]     | Error [μs]  | StdDev [μs] | Gen0     | Gen1     | Gen2   | Allocated [B] |
|---------------------------------- |--------------:|------------:|------------:|---------:|---------:|-------:|--------------:|
| CteSimple                         |    63.9486 μs |  47.1373 μs |   2.5838 μs |   9.2773 |   4.5166 |      - |      116701 B |
| WindowRowNumber                   |    92.2639 μs |  42.4571 μs |   2.3272 μs |  13.5498 |   6.7139 |      - |      170094 B |
| WindowLag                         |    97.4496 μs |  81.6786 μs |   4.4771 μs |  13.5498 |   6.7139 |      - |      170759 B |
| ParseSimpleSelect                 |     0.1168 μs |   0.0198 μs |   0.0011 μs |   0.0286 |        - |      - |         360 B |
| ParseComplexJoin                  |     0.4101 μs |   0.0671 μs |   0.0037 μs |   0.1740 |        - |      - |        2184 B |
| ParseInsertReturning              |     0.2427 μs |   0.2820 μs |   0.0155 μs |   0.0825 |        - |      - |        1040 B |
| ParseOnConflictDoUpdate           |     0.3304 μs |   0.1368 μs |   0.0075 μs |   0.1287 |        - |      - |        1616 B |
| ParseAutoDialectTopLimitFetch     |     0.2088 μs |   0.1732 μs |   0.0095 μs |   0.0515 |        - |      - |         648 B |
| PivotCount                        |    83.7356 μs |  14.6613 μs |   0.8036 μs |  12.4512 |   4.8828 |      - |      156254 B |
| ReturningInsert                   |    49.2137 μs |   4.2467 μs |   0.2328 μs |   7.8125 |   0.0610 |      - |       98524 B |
| ReturningUpdate                   |    96.4206 μs | 180.7814 μs |   9.9092 μs |  10.7422 |   5.2490 |      - |      135037 B |
| MergeBasic                        |   129.1780 μs |  42.9674 μs |   2.3552 μs |  15.3809 |   0.2441 |      - |      195447 B |
| PartitionPruningSelect            |   310.7011 μs | 192.2508 μs |  10.5379 μs |  40.5273 |  20.0195 |      - |      511852 B |
| InsertBatch10                     |   156.5307 μs |  18.7986 μs |   1.0304 μs |  22.7051 |  11.2305 |      - |      286131 B |
| BatchInsert10                     |   115.9121 μs |  88.9300 μs |   4.8746 μs |  13.1836 |   1.5869 | 0.1221 |      190743 B |
| BatchInsert100                    |   757.4245 μs | 112.1212 μs |   6.1457 μs |  78.1250 |   5.8594 | 0.9766 |     1217110 B |
| BatchMixedReadWrite               |   107.3852 μs |  65.7048 μs |   3.6015 μs |  12.4512 |   6.1035 |      - |      157830 B |
| BatchScalar                       |   102.9124 μs |  51.2104 μs |   2.8070 μs |  14.1602 |   4.6387 |      - |      177703 B |
| BatchNonQuery                     |   114.1725 μs | 155.4631 μs |   8.5215 μs |  15.0146 |   7.4463 |      - |      189103 B |
| BatchReaderMultiResult            |   100.7096 μs |  61.4783 μs |   3.3698 μs |  13.9160 |   4.5166 |      - |      175687 B |
| BatchTransactionControl           |    31.0299 μs |  14.7347 μs |   0.8077 μs |   4.9438 |   2.4414 |      - |       62768 B |
| ParseMultiStatementBatch          |     0.4651 μs |   0.2571 μs |   0.0141 μs |   0.1979 |   0.0005 |      - |        2488 B |
| RowCountInBatch                   |    67.9318 μs |  20.1737 μs |   1.1058 μs |   9.4604 |   4.6997 |      - |      118869 B |
| RowCountAfterInsert               |    20.2154 μs |  13.5243 μs |   0.7413 μs |   3.3875 |   1.6785 |      - |       42760 B |
| RowCountAfterUpdate               |    46.4280 μs |  26.9150 μs |   1.4753 μs |   6.2866 |   3.1128 |      - |       79288 B |
| RowCountAfterSelect               |    56.9081 μs |  23.9585 μs |   1.3132 μs |   9.0332 |   4.5166 |      - |      113850 B |
| ConnectionOpen                    |     2.1448 μs |   3.2960 μs |   0.1807 μs |   1.1520 |   0.0458 |      - |       14496 B |
| CreateSchema                      |    13.8706 μs |   7.0074 μs |   0.3841 μs |   2.6398 |   0.1221 |      - |       33140 B |
| InsertSingle                      |    48.3794 μs |  22.9323 μs |   1.2570 μs |   7.8125 |   0.0610 |      - |       98524 B |
| InsertBatch100                    | 1,213.0557 μs | 389.2835 μs |  21.3379 μs | 181.6406 |  89.8438 |      - |     2299198 B |
| InsertBatch100Parallel            | 1,523.8176 μs | 127.9190 μs |   7.0117 μs | 306.6406 | 152.3438 |      - |     3797131 B |
| SelectByPk                        |    53.8274 μs |  70.1092 μs |   3.8429 μs |   7.8125 |   0.0610 |      - |       98508 B |
| SelectJoin                        |   105.7677 μs |   9.8229 μs |   0.5384 μs |  14.7705 |   7.3242 |      - |      186543 B |
| UpdateByPk                        |    73.8537 μs |  35.4410 μs |   1.9426 μs |  10.7422 |   5.2490 |      - |      135037 B |
| DeleteByPk                        |    81.1011 μs |  66.5655 μs |   3.6487 μs |  11.9629 |   5.9814 |      - |      150212 B |
| ExecutionPlan                     |    48.2686 μs |  12.3635 μs |   0.6777 μs |   7.8125 |   0.0610 |      - |       98506 B |
| ExecutionPlanSelect               |    49.6469 μs |  15.0316 μs |   0.8239 μs |   7.8125 |   0.0610 |      - |       98506 B |
| ExecutionPlanJoin                 |    84.1751 μs |  44.7114 μs |   2.4508 μs |  11.7188 |   5.7373 |      - |      147681 B |
| ExecutionPlanDml                  |    21.8798 μs |  34.6646 μs |   1.9001 μs |   3.3875 |   1.6785 |      - |       42762 B |
| DebugTraceSelect                  |    52.9274 μs |  80.2265 μs |   4.3975 μs |   7.8125 |   0.0610 |      - |       98627 B |
| DebugTraceBatch                   |    29.9658 μs |  12.9627 μs |   0.7105 μs |   4.9744 |   2.4719 |      - |       62557 B |
| DebugTraceJson                    |     0.2663 μs |   0.1083 μs |   0.0059 μs |   0.0372 |        - |      - |         472 B |
| LastExecutionPlansHistory         |    81.8404 μs |  38.0108 μs |   2.0835 μs |  12.2070 |   0.1221 |      - |      154191 B |
| StringAggregateOrdered            |    86.5889 μs |  73.2149 μs |   4.0132 μs |  12.5732 |   6.2256 |      - |      158401 B |
| StringAggregateDistinct           |    97.8552 μs |  66.9328 μs |   3.6688 μs |  13.5498 |   6.7139 |      - |      170663 B |
| StringAggregateCustomSeparator    |    76.8620 μs |  27.4912 μs |   1.5069 μs |  10.7422 |   5.2490 |      - |      135565 B |
| StringAggregateLargeGroup         |   694.8191 μs | 653.9458 μs |  35.8450 μs |  94.7266 |  46.8750 |      - |     1194430 B |
| ParseStringAggregateWithinGroup   |     0.2524 μs |   0.1366 μs |   0.0075 μs |   0.0911 |        - |      - |        1144 B |
| Upsert                            |   123.3178 μs | 133.1752 μs |   7.2998 μs |  15.5029 |   0.1221 |      - |      195447 B |
| SequenceNextValue                 |    35.3424 μs |   3.5662 μs |   0.1955 μs |   5.9204 |   0.4272 |      - |       74745 B |
| StringAggregate                   |    75.7672 μs |  51.1209 μs |   2.8021 μs |  11.4746 |   5.7373 |      - |      145316 B |
| DateScalar                        |    26.8501 μs |   4.9488 μs |   0.2713 μs |   5.2185 |   0.3967 |      - |       65602 B |
| JsonScalarRead                    |    38.9375 μs |  87.7552 μs |   4.8102 μs |   5.6458 |   0.4272 |      - |       71027 B |
| JsonPathRead                      |    31.4908 μs |  17.5360 μs |   0.9612 μs |   5.6763 |   0.4272 |      - |       71803 B |
| ParseJsonExtract                  |     0.1812 μs |   0.0568 μs |   0.0031 μs |   0.0637 |        - |      - |         800 B |
| JsonInsertCast                    |    30.1581 μs |   7.9330 μs |   0.4348 μs |   5.6763 |   0.4272 |      - |       71355 B |
| TempTableCreateAndUse             |    49.3578 μs |   5.6140 μs |   0.3077 μs |   7.8125 |   0.0610 |      - |       98541 B |
| TempTableCrossConnectionIsolation |    52.7445 μs |  33.5857 μs |   1.8409 μs |   8.9722 |   0.0610 |      - |      113052 B |
| ResetVolatileData                 |     2.0820 μs |   1.5835 μs |   0.0868 μs |   1.1520 |   0.0458 |      - |       14496 B |
| ResetAllVolatileData              |     1.9917 μs |   0.6035 μs |   0.0331 μs |   1.1559 |   0.0496 |      - |       14520 B |
| ConnectionReopenAfterClose        |     2.0071 μs |   1.3851 μs |   0.0759 μs |   1.1559 |   0.0458 |      - |       14520 B |
| FluentSchemaBuild                 |     0.0245 μs |   0.0321 μs |   0.0018 μs |   0.0172 |        - |      - |         216 B |
| FluentSeed100                     |     2.4863 μs |   2.9277 μs |   0.1605 μs |   0.6371 |   0.0153 |      - |        8040 B |
| FluentSeed1000                    |    25.5604 μs |  18.9969 μs |   1.0413 μs |   6.3782 |   1.1902 |      - |       80040 B |
| FluentScenarioCompose             |     0.5811 μs |   0.0719 μs |   0.0039 μs |   0.1049 |        - |      - |        1320 B |
| SchemaSnapshotExport              |     2.5191 μs |   1.2409 μs |   0.0680 μs |   1.2283 |   0.0496 |      - |       15440 B |
| SchemaSnapshotToJson              |     3.1497 μs |   0.3805 μs |   0.0209 μs |   1.2779 |   0.0534 |      - |       16072 B |
| SchemaSnapshotLoadJson            |     0.6164 μs |   0.2415 μs |   0.0132 μs |   0.0324 |        - |      - |         408 B |
| SchemaSnapshotApply               |     3.9080 μs |   3.7890 μs |   0.2077 μs |   1.4038 |   0.0648 |      - |       17642 B |
| SchemaSnapshotRoundTrip           |     3.9275 μs |   0.1660 μs |   0.0091 μs |   1.3504 |   0.0572 |      - |       16960 B |
| SchemaSnapshotCompare             |     4.0372 μs |   3.5916 μs |   0.1969 μs |   1.4038 |   0.0534 |      - |       17672 B |
| TemporalCurrentTimestamp          |    26.9563 μs |  16.8340 μs |   0.9227 μs |   5.2185 |   0.3967 |      - |       65602 B |
| TemporalDateAdd                   |    36.3132 μs |  24.5739 μs |   1.3470 μs |   6.4697 |   0.4883 |      - |       81339 B |
| TemporalNowWhere                  |    53.8343 μs |  53.5172 μs |   2.9335 μs |   8.1787 |   0.0610 |      - |      103348 B |
| TemporalNowOrderBy                |    63.6158 μs |  21.9854 μs |   1.2051 μs |   9.9487 |   4.9438 |      - |      125181 B |
| SavepointCreate                   |    78.9437 μs | 105.3616 μs |   5.7752 μs |   1.4648 |        - |      - |       19027 B |
| RollbackToSavepoint               |   127.3620 μs |  53.1182 μs |   2.9116 μs |   3.6621 |   1.7090 |      - |       48635 B |
| ReleaseSavepoint                  |    76.0061 μs |  82.5613 μs |   4.5255 μs |   1.4648 |        - |      - |       19035 B |
| NestedSavepointFlow               |   156.3322 μs | 408.2119 μs |  22.3755 μs |   3.6621 |   1.7090 |      - |       48635 B |
| TempTableRollback                 |   164.3332 μs | 209.2779 μs |  11.4712 μs |   3.6621 |   1.7090 |      - |       47339 B |
| TransactionCommit                 |    53.7819 μs |  21.5165 μs |   1.1794 μs |   7.9956 |   0.0610 |      - |      100530 B |
| TransactionRollback               |    50.4958 μs |  13.9459 μs |   0.7644 μs |   7.8125 |   0.0610 |      - |       98106 B |
