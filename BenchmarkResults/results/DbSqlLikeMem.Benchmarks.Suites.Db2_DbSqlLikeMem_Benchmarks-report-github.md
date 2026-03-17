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
| CteSimple                         |   127.1250 μs |   595.2582 μs |  32.6281 μs |   8.3008 |   3.9063 |      - |      108525 B |
| WindowRowNumber                   |   107.1208 μs |    38.8034 μs |   2.1269 μs |  14.1602 |   7.0801 |      - |      178350 B |
| WindowLag                         |   100.2448 μs |    68.8571 μs |   3.7743 μs |  13.9160 |   6.9580 |      - |      174863 B |
| ParseSimpleSelect                 |     0.1300 μs |     0.1408 μs |   0.0077 μs |   0.0286 |        - |      - |         360 B |
| ParseComplexJoin                  |     0.4602 μs |     0.0355 μs |   0.0019 μs |   0.1740 |        - |      - |        2184 B |
| ParseInsertReturning              |     0.2652 μs |     0.1924 μs |   0.0105 μs |   0.0825 |        - |      - |        1040 B |
| ParseOnConflictDoUpdate           |     0.3578 μs |     0.2226 μs |   0.0122 μs |   0.1287 |        - |      - |        1616 B |
| ParseAutoDialectTopLimitFetch     |     0.2151 μs |     0.0288 μs |   0.0016 μs |   0.0515 |        - |      - |         648 B |
| PivotCount                        |    93.9823 μs |     9.2300 μs |   0.5059 μs |  12.4512 |   6.2256 |      - |      156838 B |
| ReturningInsert                   |    42.6744 μs |    28.8858 μs |   1.5833 μs |   6.1035 |   3.0518 |      - |       76849 B |
| ReturningUpdate                   |    84.0545 μs |    87.8288 μs |   4.8142 μs |  10.2539 |   5.1270 |      - |      130765 B |
| MergeBasic                        |   226.7232 μs |   653.8780 μs |  35.8413 μs |   6.8359 |   3.4180 |      - |       91759 B |
| PartitionPruningSelect            |   353.7955 μs |   307.1456 μs |  16.8357 μs |  46.8750 |  23.4375 |      - |      590671 B |
| InsertBatch10                     |   162.9867 μs |    74.9241 μs |   4.1068 μs |  23.1934 |  11.4746 |      - |      292491 B |
| BatchInsert10                     |   123.9433 μs |   131.1317 μs |   7.1878 μs |  11.2305 |   3.1738 | 2.9297 |      178352 B |
| BatchInsert100                    | 1,073.2172 μs |   967.0576 μs |  53.0077 μs |  27.3438 |   5.8594 | 3.9063 |     1169728 B |
| BatchMixedReadWrite               |   102.0563 μs |    22.7070 μs |   1.2446 μs |  12.3291 |   6.1035 |      - |      155124 B |
| BatchScalar                       |    76.9866 μs |    25.8418 μs |   1.4165 μs |  11.2305 |   5.6152 |      - |      142028 B |
| BatchNonQuery                     |   121.1249 μs |    32.6329 μs |   1.7887 μs |  14.4043 |   7.0801 |      - |      182909 B |
| BatchReaderMultiResult            |    77.1906 μs |    32.4373 μs |   1.7780 μs |  11.1084 |   5.4932 |      - |      140012 B |
| BatchTransactionControl           |    34.7592 μs |    18.3556 μs |   1.0061 μs |   5.5542 |   2.7466 |      - |       69704 B |
| ParseMultiStatementBatch          |     0.4527 μs |     0.0856 μs |   0.0047 μs |   0.1979 |   0.0005 |      - |        2488 B |
| RowCountInBatch                   |    55.6056 μs |    14.9845 μs |   0.8213 μs |   7.9956 |   3.9673 |      - |      100332 B |
| RowCountAfterInsert               |    22.4351 μs |     7.8821 μs |   0.4320 μs |   3.6926 |   1.8311 |      - |       46551 B |
| RowCountAfterUpdate               |    52.5273 μs |    10.9952 μs |   0.6027 μs |   7.2021 |   3.6011 |      - |       90991 B |
| RowCountAfterSelect               |    47.7814 μs |    22.8870 μs |   1.2545 μs |   7.6294 |   3.7842 |      - |       96274 B |
| ConnectionOpen                    |     2.3038 μs |     0.3235 μs |   0.0177 μs |   1.1597 |   0.0496 |      - |       14592 B |
| CreateSchema                      |    14.8797 μs |    13.3559 μs |   0.7321 μs |   2.6550 |   0.6409 |      - |       33352 B |
| InsertSingle                      |    42.2689 μs |     4.2800 μs |   0.2346 μs |   6.1035 |   3.0518 |      - |       76859 B |
| InsertBatch100                    | 1,362.9201 μs |   353.0393 μs |  19.3513 μs | 193.3594 |  95.7031 |      - |     2447267 B |
| InsertBatch100Parallel            | 2,264.9398 μs | 1,575.0331 μs |  86.3329 μs | 261.7188 | 207.0313 |      - |     3943689 B |
| SelectByPk                        |    43.5710 μs |    30.3621 μs |   1.6642 μs |   6.8359 |   3.3569 |      - |       86331 B |
| SelectJoin                        |   110.0212 μs |    55.6198 μs |   3.0487 μs |  14.2822 |   7.0801 |      - |      180019 B |
| UpdateByPk                        |    78.1782 μs |    22.5480 μs |   1.2359 μs |  10.3760 |   5.1270 |      - |      130763 B |
| DeleteByPk                        |    87.6114 μs |    65.3725 μs |   3.5833 μs |  10.8643 |   5.3711 |      - |      136536 B |
| ExecutionPlan                     |    44.3756 μs |    16.9450 μs |   0.9288 μs |   6.8359 |   3.3569 |      - |       86339 B |
| ExecutionPlanSelect               |    47.2145 μs |    49.5845 μs |   2.7179 μs |   6.8359 |   3.3569 |      - |       86331 B |
| ExecutionPlanJoin                 |    81.5448 μs |    24.0754 μs |   1.3197 μs |  10.8643 |   5.3711 |      - |      136847 B |
| ExecutionPlanDml                  |    23.1680 μs |    18.3774 μs |   1.0073 μs |   3.6926 |   1.8311 |      - |       46565 B |
| DebugTraceSelect                  |    46.1252 μs |    49.1522 μs |   2.6942 μs |   6.8359 |   3.3569 |      - |       86450 B |
| DebugTraceBatch                   |    34.7832 μs |    20.4007 μs |   1.1182 μs |   5.4932 |   2.7466 |      - |       69494 B |
| DebugTraceJson                    |     0.2918 μs |     0.1491 μs |   0.0082 μs |   0.0362 |        - |      - |         456 B |
| LastExecutionPlansHistory         |    62.4489 μs |    18.3931 μs |   1.0082 μs |   9.2773 |   0.1221 |      - |      116549 B |
| StringAggregateOrdered            |   114.2609 μs |    94.5064 μs |   5.1802 μs |  15.2588 |   7.5684 |      - |      191458 B |
| StringAggregateDistinct           |   130.9374 μs |    14.6888 μs |   0.8051 μs |  16.8457 |   8.3008 |      - |      212894 B |
| StringAggregateCustomSeparator    |    99.2845 μs |    13.1984 μs |   0.7234 μs |  12.9395 |   6.4697 |      - |      163196 B |
| StringAggregateLargeGroup         |   854.0859 μs |   258.0444 μs |  14.1443 μs | 115.2344 |  57.6172 |      - |     1451289 B |
| ParseStringAggregateWithinGroup   |     0.2736 μs |     0.0607 μs |   0.0033 μs |   0.0911 |        - |      - |        1144 B |
| Upsert                            |   174.8718 μs |    75.2076 μs |   4.1224 μs |   7.0801 |   3.4180 |      - |       91755 B |
| SequenceNextValue                 |     8.0598 μs |     6.6258 μs |   0.3632 μs |   1.8616 |   0.6104 |      - |       23498 B |
| StringAggregate                   |   119.9634 μs |    68.4892 μs |   3.7541 μs |  15.1367 |   7.5684 |      - |      191454 B |
| DateScalar                        |    81.9749 μs |   141.2746 μs |   7.7437 μs |   1.8311 |        - |      - |       24165 B |
| JsonScalarRead                    |    78.6362 μs |    30.8801 μs |   1.6926 μs |   1.8311 |        - |      - |       24397 B |
| JsonPathRead                      |    80.6672 μs |    52.6943 μs |   2.8883 μs |   1.9531 |        - |      - |       24862 B |
| ParseJsonExtract                  |     0.2145 μs |     0.0956 μs |   0.0052 μs |   0.0637 |        - |      - |         800 B |
| JsonInsertCast                    |    84.5733 μs |    50.9361 μs |   2.7920 μs |   1.9531 |        - |      - |       24710 B |
| TempTableCreateAndUse             |    36.1876 μs |    11.9289 μs |   0.6539 μs |   5.3101 |   2.6245 |      - |       66667 B |
| TempTableCrossConnectionIsolation |    39.3414 μs |    75.3699 μs |   4.1313 μs |   4.0894 |   2.0447 |      - |       51624 B |
| ResetVolatileData                 |     3.6738 μs |     9.5262 μs |   0.5222 μs |   1.1597 |   0.0458 |      - |       14592 B |
| ResetAllVolatileData              |     3.6299 μs |     8.6479 μs |   0.4740 μs |   1.1635 |   0.0496 |      - |       14616 B |
| ConnectionReopenAfterClose        |     3.4452 μs |     7.1818 μs |   0.3937 μs |   1.1635 |   0.0496 |      - |       14640 B |
| FluentSchemaBuild                 |     0.0348 μs |     0.0450 μs |   0.0025 μs |   0.0172 |        - |      - |         216 B |
| FluentSeed100                     |     3.6285 μs |     1.8138 μs |   0.0994 μs |   0.6371 |   0.0153 |      - |        8040 B |
| FluentSeed1000                    |    40.5702 μs |    23.1244 μs |   1.2675 μs |   6.3477 |   1.1597 |      - |       80040 B |
| FluentScenarioCompose             |     1.0986 μs |     1.0049 μs |   0.0551 μs |   0.1049 |        - |      - |        1320 B |
| SchemaSnapshotExport              |     4.2818 μs |     4.9426 μs |   0.2709 μs |   1.2817 |   0.0458 |      - |       16128 B |
| SchemaSnapshotToJson              |     4.5843 μs |     5.4662 μs |   0.2996 μs |   1.3351 |   0.0534 |      - |       16752 B |
| SchemaSnapshotLoadJson            |     0.1796 μs |     0.1454 μs |   0.0080 μs |   0.0293 |        - |      - |         368 B |
| SchemaSnapshotApply               |     4.5960 μs |     1.7358 μs |   0.0951 μs |   1.4648 |   0.0610 |      - |       18425 B |
| SchemaSnapshotRoundTrip           |     5.1801 μs |     4.8196 μs |   0.2642 μs |   1.3885 |   0.0610 |      - |       17512 B |
| SchemaSnapshotCompare             |     5.3169 μs |     3.1197 μs |   0.1710 μs |   1.5030 |   0.0610 |      - |       18936 B |
| TemporalCurrentTimestamp          |    86.1296 μs |   128.8005 μs |   7.0600 μs |   1.8311 |        - |      - |       24198 B |
| TemporalDateAdd                   |   101.8089 μs |   272.6103 μs |  14.9427 μs |   1.8311 |        - |      - |       24438 B |
| TemporalNowWhere                  |    50.4553 μs |    19.5020 μs |   1.0690 μs |   6.8970 |   3.4180 |      - |       86825 B |
| TemporalNowOrderBy                |    60.9073 μs |    51.4650 μs |   2.8210 μs |   9.5215 |   4.7607 |      - |      120267 B |
| SavepointCreate                   |     3.6434 μs |     2.2718 μs |   0.1245 μs |   1.3466 |   0.0572 |      - |       16903 B |
| RollbackToSavepoint               |   136.7575 μs |    50.9757 μs |   2.7942 μs |   5.8594 |   2.9297 |      - |       75890 B |
| ReleaseSavepoint                  |    84.2646 μs |    47.7208 μs |   2.6157 μs |   1.4648 |        - |      - |       19139 B |
| NestedSavepointFlow               |   153.6890 μs |   130.4200 μs |   7.1488 μs |   8.0566 |   3.9063 |      - |      101204 B |
| TempTableRollback                 |    44.7619 μs |     5.6363 μs |   0.3089 μs |   7.1411 |   3.5400 |      - |       89719 B |
| TransactionCommit                 |    42.5283 μs |    35.6902 μs |   1.9563 μs |   6.2256 |   3.1128 |      - |       78865 B |
| TransactionRollback               |    40.3487 μs |     9.7549 μs |   0.5347 μs |   6.1646 |   3.0518 |      - |       77713 B |
