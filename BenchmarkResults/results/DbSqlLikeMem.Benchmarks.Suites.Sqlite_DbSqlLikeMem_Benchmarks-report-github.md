```

BenchmarkDotNet v0.15.8, Windows 11 (10.0.26200.8037/25H2/2025Update/HudsonValley2)
Intel Core Ultra 9 285H 2.90GHz, 1 CPU, 16 logical and 16 physical cores
.NET SDK 10.0.200
  [Host] : .NET 8.0.25 (8.0.25, 8.0.2526.11203), X64 RyuJIT x86-64-v3

Job=InProcess-PreProvisioned  Toolchain=InProcessNoEmitToolchain  IterationCount=3  
LaunchCount=1  RunStrategy=Throughput  WarmupCount=1  

```
| Method                            | Mean [μs]     | Error [μs]    | StdDev [μs] | Gen0     | Gen1     | Gen2   | Allocated [B] |
|---------------------------------- |--------------:|--------------:|------------:|---------:|---------:|-------:|--------------:|
| CteSimple                         |   133.2799 μs |   685.9849 μs |  37.6011 μs |   7.3242 |        - |      - |       97660 B |
| WindowRowNumber                   |    97.9840 μs |    56.8583 μs |   3.1166 μs |  11.9629 |        - |      - |      151285 B |
| WindowLag                         |    94.8824 μs |    41.7187 μs |   2.2867 μs |  11.9629 |        - |      - |      151262 B |
| ParseSimpleSelect                 |     0.1645 μs |     0.8012 μs |   0.0439 μs |   0.0286 |        - |      - |         360 B |
| ParseComplexJoin                  |     0.4587 μs |     0.4905 μs |   0.0269 μs |   0.1740 |        - |      - |        2184 B |
| ParseInsertReturning              |     0.2402 μs |     0.0475 μs |   0.0026 μs |   0.0827 |        - |      - |        1040 B |
| ParseOnConflictDoUpdate           |     0.3641 μs |     0.1695 μs |   0.0093 μs |   0.1287 |        - |      - |        1616 B |
| ParseAutoDialectTopLimitFetch     |     0.2155 μs |     0.0964 μs |   0.0053 μs |   0.0515 |        - |      - |         648 B |
| PivotCount                        |    85.9065 μs |    31.1099 μs |   1.7052 μs |  10.0098 |   5.0049 |      - |      125733 B |
| ReturningInsert                   |    37.9618 μs |     6.7848 μs |   0.3719 μs |   5.7373 |   2.8687 |      - |       72577 B |
| ReturningUpdate                   |    69.2785 μs |    31.9953 μs |   1.7538 μs |   9.3994 |   4.6387 |      - |      118515 B |
| MergeBasic                        |    58.5569 μs |    25.8355 μs |   1.4161 μs |   8.6670 |   4.3335 |      - |      108891 B |
| PartitionPruningSelect            |   310.0270 μs |   215.1427 μs |  11.7927 μs |  40.5273 |  20.0195 |      - |      509792 B |
| InsertBatch10                     |   157.4412 μs |   302.0271 μs |  16.5551 μs |  21.4844 |  10.7422 |      - |      271586 B |
| BatchInsert10                     |   110.9423 μs |    77.0044 μs |   4.2209 μs |   8.4229 |   3.2959 | 1.9531 |      155638 B |
| BatchInsert100                    |   856.4134 μs |   360.0231 μs |  19.7341 μs |   9.7656 |   1.9531 |      - |      962647 B |
| BatchMixedReadWrite               |    86.0621 μs |    19.0915 μs |   1.0465 μs |  11.2305 |   5.6152 |      - |      141017 B |
| BatchScalar                       |   114.3985 μs |    89.1433 μs |   4.8862 μs |  10.2539 |   5.1270 |      - |      129309 B |
| BatchNonQuery                     |   172.0229 μs |    83.9736 μs |   4.6029 μs |  13.6719 |   6.8359 |      - |      171671 B |
| BatchReaderMultiResult            |    67.1451 μs |    36.5085 μs |   2.0012 μs |  10.1318 |   5.0049 |      - |      127293 B |
| BatchTransactionControl           |    32.7889 μs |    15.5752 μs |   0.8537 μs |   5.2490 |   2.6245 |      - |       66392 B |
| ParseMultiStatementBatch          |     0.4458 μs |     0.2259 μs |   0.0124 μs |   0.1979 |   0.0005 |      - |        2488 B |
| RowCountInBatch                   |    49.1091 μs |    16.6322 μs |   0.9117 μs |   7.5073 |   3.7231 |      - |       94212 B |
| RowCountAfterInsert               |    22.6269 μs |    27.8975 μs |   1.5292 μs |   3.5706 |   1.7700 |      - |       45091 B |
| RowCountAfterUpdate               |    48.6129 μs |    16.8012 μs |   0.9209 μs |   6.7749 |   3.3569 |      - |       85350 B |
| RowCountAfterSelect               |    43.6407 μs |    17.7477 μs |   0.9728 μs |   7.3853 |   3.6621 |      - |       93240 B |
| ConnectionOpen                    |     2.1085 μs |     1.7659 μs |   0.0968 μs |   1.1597 |   0.0496 |      - |       14592 B |
| CreateSchema                      |    15.2306 μs |     2.6537 μs |   0.1455 μs |   2.7161 |   0.9003 |      - |       34132 B |
| InsertSingle                      |    37.3425 μs |    18.3054 μs |   1.0034 μs |   5.7373 |   2.8687 |      - |       72582 B |
| InsertBatch100                    | 1,257.6936 μs | 1,183.1699 μs |  64.8535 μs | 179.6875 |  89.8438 |      - |     2261451 B |
| InsertBatch100Parallel            | 2,074.5558 μs |   634.5523 μs |  34.7820 μs | 269.5313 | 179.6875 |      - |     3757811 B |
| SelectByPk                        |    39.9284 μs |     8.5550 μs |   0.4689 μs |   6.2256 |   3.1128 |      - |       78259 B |
| SelectJoin                        |    96.4723 μs |    19.1254 μs |   1.0483 μs |  13.3057 |   6.5918 |      - |      167425 B |
| UpdateByPk                        |    69.7781 μs |    47.9719 μs |   2.6295 μs |   9.3994 |   4.6387 |      - |      118525 B |
| DeleteByPk                        |    77.2316 μs |    30.6352 μs |   1.6792 μs |  10.2539 |        - |      - |      129485 B |
| ExecutionPlan                     |    41.3896 μs |    13.8257 μs |   0.7578 μs |   6.2256 |   3.1128 |      - |       78268 B |
| ExecutionPlanSelect               |    39.9337 μs |    15.0578 μs |   0.8254 μs |   6.2256 |   3.1128 |      - |       78268 B |
| ExecutionPlanJoin                 |   102.4850 μs |   312.7189 μs |  17.1412 μs |  10.1318 |   5.0049 |      - |      127092 B |
| ExecutionPlanDml                  |    34.0468 μs |    24.3308 μs |   1.3337 μs |   3.5400 |   1.7700 |      - |       45091 B |
| DebugTraceSelect                  |    59.9636 μs |    40.4172 μs |   2.2154 μs |   6.2256 |   3.0518 |      - |       78368 B |
| DebugTraceBatch                   |    44.0163 μs |    21.0427 μs |   1.1534 μs |   5.2490 |   2.6245 |      - |       66178 B |
| DebugTraceJson                    |     0.3830 μs |     0.3979 μs |   0.0218 μs |   0.0367 |        - |      - |         464 B |
| LastExecutionPlansHistory         |    90.0383 μs |    67.2825 μs |   3.6880 μs |   8.4229 |   0.1221 |      - |      105669 B |
| StringAggregateOrdered            |   137.1229 μs |    37.2689 μs |   2.0428 μs |  11.7188 |   5.8594 |      - |      147124 B |
| StringAggregateDistinct           |   128.8721 μs |    61.2120 μs |   3.3552 μs |  11.7188 |   5.8594 |      - |      147494 B |
| StringAggregateCustomSeparator    |   114.3540 μs |    82.5617 μs |   4.5255 μs |   9.7656 |   4.8828 |      - |      123730 B |
| StringAggregateLargeGroup         | 1,014.1368 μs |    73.5886 μs |   4.0336 μs | 100.5859 |  49.8047 |      - |     1272354 B |
| ParseStringAggregateWithinGroup   |     0.3167 μs |     0.2275 μs |   0.0125 μs |   0.0911 |        - |      - |        1144 B |
| Upsert                            |    88.6739 μs |   118.6821 μs |   6.5054 μs |   8.6670 |   4.2725 |      - |      108895 B |
| StringAggregate                   |   103.8511 μs |    29.9373 μs |   1.6410 μs |  10.0098 |   5.0049 |      - |      125699 B |
| DateScalar                        |    19.7340 μs |    13.3849 μs |   0.7337 μs |   3.2349 |   0.1831 |      - |       40858 B |
| JsonScalarRead                    |    29.5562 μs |    18.1407 μs |   0.9944 μs |   3.7537 |   0.2441 |      - |       47202 B |
| JsonPathRead                      |    28.0833 μs |    80.9034 μs |   4.4346 μs |   3.7842 |   0.1831 |      - |       47930 B |
| ParseJsonExtract                  |     0.2278 μs |     0.0438 μs |   0.0024 μs |   0.0637 |        - |      - |         800 B |
| JsonInsertCast                    |    26.1424 μs |    50.4188 μs |   2.7636 μs |   3.7231 |   0.1831 |      - |       47362 B |
| TempTableCreateAndUse             |    42.8449 μs |   117.7889 μs |   6.4564 μs |   4.9438 |   2.4414 |      - |       62026 B |
| TempTableCrossConnectionIsolation |    25.0880 μs |    11.5192 μs |   0.6314 μs |   3.9673 |   1.9836 |      - |       49792 B |
| ResetVolatileData                 |     2.9576 μs |     4.1642 μs |   0.2283 μs |   1.1597 |   0.0458 |      - |       14592 B |
| ResetAllVolatileData              |     3.2787 μs |     2.1201 μs |   0.1162 μs |   1.1635 |   0.0458 |      - |       14616 B |
| ConnectionReopenAfterClose        |     2.8677 μs |     2.6830 μs |   0.1471 μs |   1.1635 |   0.0496 |      - |       14640 B |
| FluentSchemaBuild                 |     0.0271 μs |     0.0275 μs |   0.0015 μs |   0.0172 |        - |      - |         216 B |
| FluentSeed100                     |     3.3572 μs |     1.3348 μs |   0.0732 μs |   0.6371 |   0.0153 |      - |        8040 B |
| FluentSeed1000                    |    33.1458 μs |    32.6305 μs |   1.7886 μs |   6.3477 |   1.1597 |      - |       80040 B |
| FluentScenarioCompose             |     0.7732 μs |     0.1550 μs |   0.0085 μs |   0.1049 |        - |      - |        1320 B |
| SchemaSnapshotExport              |     3.5953 μs |     6.1144 μs |   0.3352 μs |   1.2817 |   0.0496 |      - |       16128 B |
| SchemaSnapshotToJson              |     4.9745 μs |     3.0621 μs |   0.1678 μs |   1.3351 |   0.0534 |      - |       16760 B |
| SchemaSnapshotLoadJson            |     0.2105 μs |     0.0844 μs |   0.0046 μs |   0.0317 |        - |      - |         400 B |
| SchemaSnapshotApply               |     5.4523 μs |     1.0439 μs |   0.0572 μs |   1.4648 |   0.0610 |      - |       18425 B |
| SchemaSnapshotRoundTrip           |     6.0423 μs |     0.1596 μs |   0.0088 μs |   1.3962 |   0.0534 |      - |       17520 B |
| SchemaSnapshotCompare             |     7.5599 μs |    18.4521 μs |   1.0114 μs |   1.5106 |   0.0610 |      - |       18952 B |
| TemporalCurrentTimestamp          |    21.5666 μs |    22.0197 μs |   1.2070 μs |   3.2349 |   0.1831 |      - |       40858 B |
| TemporalDateAdd                   |    30.1061 μs |    15.2413 μs |   0.8354 μs |   3.7537 |   0.2136 |      - |       47306 B |
| TemporalNowWhere                  |    70.7480 μs |    22.5718 μs |   1.2372 μs |   6.1035 |   3.0518 |      - |       78035 B |
| TemporalNowOrderBy                |    83.6236 μs |    46.2169 μs |   2.5333 μs |   8.3008 |   4.1504 |      - |      104490 B |
| SavepointCreate                   |     4.0958 μs |     0.6898 μs |   0.0378 μs |   1.3351 |   0.0534 |      - |       16776 B |
| RollbackToSavepoint               |    88.5358 μs |    16.6848 μs |   0.9146 μs |   8.0566 |   4.0283 |      - |      102328 B |
| ReleaseSavepoint                  |     4.5112 μs |    11.2518 μs |   0.6168 μs |   1.4267 |   0.0610 |      - |       17952 B |
| NestedSavepointFlow               |   111.2078 μs |    85.5754 μs |   4.6907 μs |  10.3760 |   5.1270 |      - |      130320 B |
| TempTableRollback                 |    61.9181 μs |    36.2318 μs |   1.9860 μs |   6.5918 |   3.2959 |      - |       83157 B |
| TransactionCommit                 |    60.8846 μs |   229.7949 μs |  12.5958 μs |   5.9204 |   2.9297 |      - |       74593 B |
| TransactionRollback               |    56.3570 μs |    44.9726 μs |   2.4651 μs |   5.7373 |   2.8076 |      - |       73497 B |
