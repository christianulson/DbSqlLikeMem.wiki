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
| CteSimple                         |   109.0333 μs |   862.9744 μs |  47.3025 μs |   8.7891 |   3.9063 |      - |      116357 B |
| WindowRowNumber                   |    87.2132 μs |    12.4163 μs |   0.6806 μs |  14.6484 |   7.3242 |      - |      185294 B |
| WindowLag                         |    86.0821 μs |    16.4674 μs |   0.9026 μs |  14.4043 |   7.2021 |      - |      181975 B |
| ParseSimpleSelect                 |     0.1144 μs |     0.0346 μs |   0.0019 μs |   0.0286 |        - |      - |         360 B |
| ParseComplexJoin                  |     0.4302 μs |     0.0581 μs |   0.0032 μs |   0.1740 |        - |      - |        2184 B |
| ParseInsertReturning              |     0.2334 μs |     0.1049 μs |   0.0058 μs |   0.0827 |        - |      - |        1040 B |
| ParseOnConflictDoUpdate           |     0.3339 μs |     0.0480 μs |   0.0026 μs |   0.1287 |        - |      - |        1616 B |
| ParseAutoDialectTopLimitFetch     |     0.2059 μs |     0.0686 μs |   0.0038 μs |   0.0515 |        - |      - |         648 B |
| PivotCount                        |    79.8371 μs |    40.3712 μs |   2.2129 μs |  14.2822 |   4.6387 |      - |      179215 B |
| ReturningInsert                   |    36.9073 μs |     6.1197 μs |   0.3354 μs |   6.9580 |   2.2583 |      - |       87794 B |
| ReturningUpdate                   |    60.4440 μs |    14.3431 μs |   0.7862 μs |   9.6436 |   4.7607 |      - |      121627 B |
| MergeBasic                        |   142.7739 μs |    63.9345 μs |   3.5045 μs |   6.8359 |   3.4180 |      - |       88809 B |
| PartitionPruningSelect            |   288.5574 μs |    85.0156 μs |   4.6600 μs |  46.3867 |  22.9492 |      - |      584666 B |
| InsertBatch10                     |   144.2487 μs |   122.3412 μs |   6.7059 μs |  23.4375 |  11.7188 |      - |      295409 B |
| BatchInsert10                     |   105.0899 μs |     6.0672 μs |   0.3326 μs |  13.6719 |   1.5869 | 0.6104 |      200390 B |
| BatchInsert100                    |   810.5170 μs |   580.9208 μs |  31.8422 μs |  91.7969 |   5.8594 | 2.9297 |     1430592 B |
| BatchMixedReadWrite               |    76.5206 μs |    16.5477 μs |   0.9070 μs |  11.7188 |   5.8594 |      - |      147724 B |
| BatchScalar                       |    68.2204 μs |    24.5572 μs |   1.3461 μs |  11.9629 |   4.8828 |      - |      150820 B |
| BatchNonQuery                     |    98.4973 μs |    25.3665 μs |   1.3904 μs |  14.7705 |   7.3242 |      - |      185831 B |
| BatchReaderMultiResult            |    72.8545 μs |    11.9351 μs |   0.6542 μs |  11.8408 |   5.4932 |      - |      148814 B |
| BatchTransactionControl           |    29.9050 μs |    17.3962 μs |   0.9535 μs |   5.3101 |   2.6245 |      - |       66808 B |
| ParseMultiStatementBatch          |     0.4546 μs |     0.2234 μs |   0.0122 μs |   0.1979 |   0.0005 |      - |        2488 B |
| RowCountInBatch                   |    49.4189 μs |    22.7396 μs |   1.2464 μs |   8.7891 |   4.3945 |      - |      110364 B |
| RowCountAfterInsert               |    19.6001 μs |    10.2721 μs |   0.5631 μs |   3.5400 |   1.7700 |      - |       44574 B |
| RowCountAfterUpdate               |    49.5142 μs |     3.7033 μs |   0.2030 μs |   6.7749 |   3.3569 |      - |       85342 B |
| RowCountAfterSelect               |    41.7968 μs |    20.5650 μs |   1.1272 μs |   7.3242 |   3.6621 |      - |       92176 B |
| ConnectionOpen                    |     2.0796 μs |     1.2491 μs |   0.0685 μs |   1.1597 |   0.0496 |      - |       14592 B |
| CreateSchema                      |    13.1323 μs |     8.3253 μs |   0.4563 μs |   2.5635 |   0.1221 |      - |       32236 B |
| InsertSingle                      |    37.6103 μs |    33.5568 μs |   1.8394 μs |   6.9580 |   2.2583 |      - |       87794 B |
| InsertBatch100                    | 1,284.9634 μs |   871.9183 μs |  47.7928 μs | 199.2188 |  99.6094 |      - |     2508666 B |
| InsertBatch100Parallel            | 1,961.6544 μs | 1,850.4059 μs | 101.4270 μs | 320.3125 | 160.1563 |      - |     4005141 B |
| SelectByPk                        |    36.8710 μs |     5.1365 μs |   0.2815 μs |   6.4087 |   2.5024 |      - |       80862 B |
| SelectJoin                        |   103.5870 μs |    29.9308 μs |   1.6406 μs |  14.6484 |   7.3242 |      - |      185295 B |
| UpdateByPk                        |    61.9477 μs |    51.4267 μs |   2.8189 μs |   9.6436 |   4.7607 |      - |      121637 B |
| DeleteByPk                        |    73.2380 μs |    31.1462 μs |   1.7072 μs |  11.3525 |        - |      - |      142717 B |
| ExecutionPlan                     |    36.4624 μs |    20.9467 μs |   1.1482 μs |   6.4087 |   2.5024 |      - |       80874 B |
| ExecutionPlanSelect               |    36.6440 μs |    26.2494 μs |   1.4388 μs |   6.4087 |   2.5024 |      - |       80874 B |
| ExecutionPlanJoin                 |    86.8295 μs |    84.6401 μs |   4.6394 μs |  11.3525 |   5.6152 |      - |      143148 B |
| ExecutionPlanDml                  |    22.6147 μs |    11.2414 μs |   0.6162 μs |   3.5400 |   1.7700 |      - |       44574 B |
| DebugTraceSelect                  |    37.2067 μs |    21.1254 μs |   1.1580 μs |   6.4087 |   2.4414 |      - |       80980 B |
| DebugTraceBatch                   |    30.8894 μs |     0.4875 μs |   0.0267 μs |   5.2795 |   2.6245 |      - |       66588 B |
| DebugTraceJson                    |     0.2778 μs |     0.1509 μs |   0.0083 μs |   0.0362 |        - |      - |         456 B |
| LastExecutionPlansHistory         |    55.5626 μs |    31.6952 μs |   1.7373 μs |   9.8267 |   0.0610 |      - |      124013 B |
| StringAggregateOrdered            |   110.3968 μs |    70.9070 μs |   3.8867 μs |  15.8691 |   7.9346 |      - |      199336 B |
| StringAggregateDistinct           |   115.0073 μs |    23.3988 μs |   1.2826 μs |  17.4561 |   8.6670 |      - |      219800 B |
| StringAggregateCustomSeparator    |    87.1292 μs |    30.3419 μs |   1.6631 μs |  13.6719 |   4.5166 |      - |      172111 B |
| StringAggregateLargeGroup         |   751.6081 μs |   315.0141 μs |  17.2670 μs | 114.2578 |  56.6406 |      - |     1441409 B |
| ParseStringAggregateWithinGroup   |     0.2644 μs |     0.1471 μs |   0.0081 μs |   0.0911 |        - |      - |        1144 B |
| Upsert                            |   151.2495 μs |    40.7186 μs |   2.2319 μs |   6.8359 |   3.4180 |      - |       88801 B |
| SequenceNextValue                 |     5.7952 μs |     3.0729 μs |   0.1684 μs |   1.7776 |   0.0763 |      - |       22344 B |
| StringAggregate                   |   105.0388 μs |    41.4522 μs |   2.2721 μs |  15.8691 |   7.9346 |      - |      199336 B |
| DateScalar                        |    74.8823 μs |   196.3218 μs |  10.7611 μs |   1.8311 |        - |      - |       24189 B |
| JsonScalarRead                    |    77.7302 μs |    96.8553 μs |   5.3090 μs |   1.9531 |        - |      - |       25150 B |
| JsonPathRead                      |    80.9288 μs |    61.9756 μs |   3.3971 μs |   1.9531 |        - |      - |       25766 B |
| ParseJsonExtract                  |     0.2060 μs |     0.1581 μs |   0.0087 μs |   0.0637 |        - |      - |         800 B |
| JsonInsertCast                    |    81.8835 μs |   107.8716 μs |   5.9128 μs |   1.9531 |        - |      - |       25526 B |
| TempTableCreateAndUse             |    33.7195 μs |    29.3370 μs |   1.6081 μs |   6.2256 |   2.4414 |      - |       78723 B |
| TempTableCrossConnectionIsolation |    17.7501 μs |    12.9030 μs |   0.7073 μs |   4.0283 |   2.0142 |      - |       50744 B |
| ResetVolatileData                 |     2.2144 μs |     1.5440 μs |   0.0846 μs |   1.1597 |   0.0458 |      - |       14592 B |
| ResetAllVolatileData              |     2.2920 μs |     1.3556 μs |   0.0743 μs |   1.1635 |   0.0458 |      - |       14616 B |
| ConnectionReopenAfterClose        |     2.2721 μs |     1.6194 μs |   0.0888 μs |   1.1635 |   0.0496 |      - |       14616 B |
| FluentSchemaBuild                 |     0.0282 μs |     0.0610 μs |   0.0033 μs |   0.0172 |        - |      - |         216 B |
| FluentSeed100                     |     2.7841 μs |     0.6181 μs |   0.0339 μs |   0.6371 |   0.0153 |      - |        8040 B |
| FluentSeed1000                    |    27.8761 μs |     5.5021 μs |   0.3016 μs |   6.3782 |   1.1902 |      - |       80040 B |
| FluentScenarioCompose             |     0.6717 μs |     0.5010 μs |   0.0275 μs |   0.1049 |        - |      - |        1320 B |
| SchemaSnapshotExport              |     2.6024 μs |     2.2095 μs |   0.1211 μs |   1.2360 |   0.0534 |      - |       15536 B |
| SchemaSnapshotToJson              |     3.4588 μs |     4.6854 μs |   0.2568 μs |   1.2856 |   0.0534 |      - |       16152 B |
| SchemaSnapshotLoadJson            |     0.1503 μs |     0.0625 μs |   0.0034 μs |   0.0293 |        - |      - |         368 B |
| SchemaSnapshotApply               |     3.7046 μs |     1.6527 μs |   0.0906 μs |   1.4153 |   0.0648 |      - |       17801 B |
| SchemaSnapshotRoundTrip           |     3.7712 μs |     2.8379 μs |   0.1556 μs |   1.3466 |   0.0572 |      - |       16912 B |
| SchemaSnapshotCompare             |     4.3366 μs |     2.0151 μs |   0.1105 μs |   1.4114 |   0.0534 |      - |       17736 B |
| TemporalCurrentTimestamp          |    71.9871 μs |    25.2417 μs |   1.3836 μs |   1.8311 |        - |      - |       24214 B |
| TemporalDateAdd                   |    75.0519 μs |   121.2555 μs |   6.6464 μs |   1.9531 |        - |      - |       25614 B |
| TemporalNowWhere                  |    42.5730 μs |    35.8351 μs |   1.9642 μs |   7.7515 |   0.0610 |      - |       97282 B |
| TemporalNowOrderBy                |    50.9514 μs |    12.0040 μs |   0.6580 μs |   9.1553 |   4.5776 |      - |      115237 B |
| SavepointCreate                   |     3.3444 μs |     2.3175 μs |   0.1270 μs |   1.3466 |   0.0572 |      - |       16902 B |
| RollbackToSavepoint               |   139.3280 μs |   224.4306 μs |  12.3018 μs |   5.6152 |   2.6855 |      - |       72983 B |
| ReleaseSavepoint                  |    74.1409 μs |    40.7050 μs |   2.2312 μs |   1.4648 |        - |      - |       19139 B |
| NestedSavepointFlow               |   138.9793 μs |   174.4102 μs |   9.5600 μs |   7.5684 |   3.6621 |      - |       97401 B |
| TempTableRollback                 |    40.0967 μs |    23.2203 μs |   1.2728 μs |   6.8970 |   3.4180 |      - |       86597 B |
| TransactionCommit                 |    40.1875 μs |    30.4964 μs |   1.6716 μs |   7.1411 |   0.0610 |      - |       89810 B |
| TransactionRollback               |    39.8903 μs |    44.5885 μs |   2.4440 μs |   5.8594 |   2.8687 |      - |       73555 B |
