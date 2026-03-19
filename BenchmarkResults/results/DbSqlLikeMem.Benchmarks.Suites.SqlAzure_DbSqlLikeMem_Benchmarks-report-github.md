```

BenchmarkDotNet v0.15.8, Windows 11 (10.0.26200.8037/25H2/2025Update/HudsonValley2)
Intel Core Ultra 9 285H 2.90GHz, 1 CPU, 16 logical and 16 physical cores
.NET SDK 10.0.201
  [Host] : .NET 8.0.25 (8.0.25, 8.0.2526.11203), X64 RyuJIT x86-64-v3

Job=InProcess-PreProvisioned  Toolchain=InProcessNoEmitToolchain  IterationCount=3  
LaunchCount=1  RunStrategy=Throughput  WarmupCount=1  

```
| Method                            | Mean [μs]     | Error [μs]    | StdDev [μs] | Gen0     | Gen1     | Allocated [B] |
|---------------------------------- |--------------:|--------------:|------------:|---------:|---------:|--------------:|
| CteSimple                         |   152.9259 μs |   273.3406 μs |  14.9827 μs |  10.4980 |   5.1270 |      132238 B |
| WindowRowNumber                   |   265.7928 μs |   142.4410 μs |   7.8077 μs |  14.1602 |   6.8359 |      183538 B |
| WindowLag                         |   232.4141 μs |    82.4509 μs |   4.5194 μs |  14.1602 |   6.8359 |      183203 B |
| SelectExistsPredicate             |   494.8486 μs |   221.7321 μs |  12.1539 μs |  25.3906 |  12.6953 |      328247 B |
| SelectCorrelatedCount             |   495.9794 μs |   298.3233 μs |  16.3521 μs |  25.3906 |  13.6719 |      330536 B |
| GroupByHaving                     |   394.4138 μs |   127.6031 μs |   6.9944 μs |  22.9492 |  11.2305 |      291290 B |
| UnionAllProjection                |   433.7728 μs |   533.3467 μs |  29.2345 μs |  14.6484 |   6.8359 |      183709 B |
| DistinctProjection                |   212.2135 μs |   210.5022 μs |  11.5383 μs |  13.1836 |   6.5918 |      167895 B |
| MultiJoinAggregate                |   364.5649 μs |   178.1471 μs |   9.7648 μs |  22.4609 |  11.2305 |      286400 B |
| SelectScalarSubquery              |   439.4885 μs |   336.4152 μs |  18.4401 μs |  22.4609 |   9.2773 |      287004 B |
| SelectInSubquery                  |   481.0279 μs |   445.1644 μs |  24.4010 μs |  25.3906 |  11.7188 |      320691 B |
| CrossApplyProjection              |   511.9037 μs | 1,108.2982 μs |  60.7496 μs |  26.3672 |  12.6953 |      342232 B |
| OuterApplyProjection              |   469.8372 μs |   268.9510 μs |  14.7421 μs |  26.3672 |  12.6953 |      342936 B |
| ParseSimpleSelect                 |     0.2282 μs |     0.1197 μs |   0.0066 μs |   0.0286 |        - |         360 B |
| ParseComplexJoin                  |     0.8316 μs |     0.3646 μs |   0.0200 μs |   0.1736 |        - |        2184 B |
| ParseInsertReturning              |     0.4685 μs |     0.5398 μs |   0.0296 μs |   0.0820 |        - |        1040 B |
| ParseOnConflictDoUpdate           |     0.6952 μs |     0.5995 μs |   0.0329 μs |   0.1287 |        - |        1616 B |
| ParseAutoDialectTopLimitFetch     |     0.3584 μs |     0.3528 μs |   0.0193 μs |   0.0515 |        - |         648 B |
| PivotCount                        |   265.7154 μs |   207.9939 μs |  11.4008 μs |  15.1367 |   7.3242 |      190753 B |
| ReturningInsert                   |   138.6619 μs |   139.2088 μs |   7.6305 μs |   9.0332 |   4.3945 |      115709 B |
| ReturningUpdate                   |   211.3544 μs |   252.0503 μs |  13.8157 μs |  12.9395 |   6.3477 |      163007 B |
| MergeBasic                        |   338.7274 μs |   302.7000 μs |  16.5920 μs |  18.0664 |   8.7891 |      232499 B |
| PartitionPruningSelect            |   676.8942 μs |   490.9231 μs |  26.9092 μs |  41.9922 |  20.5078 |      530271 B |
| InsertBatch10                     |   366.9261 μs |   153.7610 μs |   8.4282 μs |  23.9258 |  11.7188 |      305357 B |
| BatchInsert10                     |   245.0666 μs |   295.6622 μs |  16.2062 μs |  10.2539 |   9.7656 |      187014 B |
| BatchInsert100                    | 1,418.0379 μs |   557.3478 μs |  30.5501 μs |  17.5781 |   5.8594 |      860493 B |
| BatchMixedReadWrite               |   231.6023 μs |   195.0557 μs |  10.6917 μs |  14.6484 |   7.3242 |      186672 B |
| BatchScalar                       |   276.5107 μs |   345.6117 μs |  18.9441 μs |  16.6016 |   8.3008 |      213490 B |
| BatchNonQuery                     |   369.2830 μs |   440.6149 μs |  24.1516 μs |  17.0898 |   8.3008 |      217898 B |
| BatchReaderMultiResult            |   287.0344 μs |   217.1725 μs |  11.9040 μs |  16.6016 |   8.3008 |      210178 B |
| BatchTransactionControl           |    71.8866 μs |    73.8766 μs |   4.0494 μs |   5.7373 |   2.8076 |       72136 B |
| ParseMultiStatementBatch          |     0.9325 μs |     1.4093 μs |   0.0772 μs |   0.1974 |        - |        2488 B |
| RowCountInBatch                   |   181.5401 μs |   195.0009 μs |  10.6887 μs |  10.7422 |   5.3711 |      137278 B |
| ConnectionOpen                    |     4.7208 μs |     2.2556 μs |   0.1236 μs |   1.3351 |   0.0534 |       16792 B |
| CreateSchema                      |    34.4474 μs |    22.7256 μs |   1.2457 μs |   3.3569 |   1.0986 |       42235 B |
| InsertSingle                      |   141.6486 μs |   114.8474 μs |   6.2952 μs |   9.2773 |   4.6387 |      116899 B |
| InsertBatch100                    | 2,631.0371 μs | 3,630.8406 μs | 199.0186 μs | 171.8750 |  85.9375 |     2189616 B |
| InsertBatch100Parallel            | 5,962.8922 μs | 6,289.8561 μs | 344.7682 μs | 257.8125 | 210.9375 |     3923681 B |
| SelectByPk                        |   137.6635 μs |    78.2116 μs |   4.2870 μs |   9.7656 |   4.8828 |      122732 B |
| SelectJoin                        |   307.6487 μs |   157.2103 μs |   8.6172 μs |  16.6016 |   8.3008 |      211671 B |
| UpdateByPk                        |   209.1379 μs |   141.5644 μs |   7.7596 μs |  12.6953 |   6.3477 |      163007 B |
| DeleteByPk                        |   226.5296 μs |   117.8038 μs |   6.4572 μs |  13.6719 |   6.8359 |      172165 B |
| RowCountAfterInsert               |    43.8195 μs |    38.7202 μs |   2.1224 μs |   3.9063 |   1.9531 |       49760 B |
| RowCountAfterUpdate               |    95.5775 μs |    44.4096 μs |   2.4342 μs |   7.0801 |   3.5400 |       90024 B |
| RowCountAfterSelect               |   159.1726 μs |   231.1325 μs |  12.6692 μs |  10.7422 |   5.3711 |      136793 B |
| ExecutionPlan                     |   137.5352 μs |    56.3842 μs |   3.0906 μs |   9.7656 |   4.8828 |      122750 B |
| ExecutionPlanSelect               |   157.7667 μs |   154.5368 μs |   8.4707 μs |   9.7656 |   4.8828 |      122746 B |
| ExecutionPlanJoin                 |   235.3617 μs |   139.5690 μs |   7.6503 μs |  13.6719 |   6.8359 |      173035 B |
| ExecutionPlanDml                  |    45.0542 μs |    12.1596 μs |   0.6665 μs |   3.9673 |   1.9531 |       49766 B |
| DebugTraceSelect                  |   158.4561 μs |   109.1080 μs |   5.9806 μs |   9.7656 |   4.8828 |      122863 B |
| DebugTraceBatch                   |    67.3528 μs |    38.3619 μs |   2.1027 μs |   5.4932 |   2.6855 |       69590 B |
| DebugTraceJson                    |     0.6120 μs |     0.7846 μs |   0.0430 μs |   0.0372 |        - |         472 B |
| LastExecutionPlansHistory         |   238.9412 μs |    78.0850 μs |   4.2801 μs |  14.6484 |   7.3242 |      189831 B |
| Upsert                            |   304.3641 μs |   542.0755 μs |  29.7130 μs |  18.0664 |   8.7891 |      232499 B |
| StringAggregate                   |   222.4042 μs |   130.0378 μs |   7.1278 μs |  12.6953 |   6.3477 |      164496 B |
| DateScalar                        |    67.1445 μs |   106.0873 μs |   5.8150 μs |   5.9814 |   0.4272 |       75203 B |
| StringAggregateOrdered            |   304.0417 μs |   169.1498 μs |   9.2717 μs |  16.6016 |   8.3008 |      213009 B |
| StringAggregateDistinct           |   324.7974 μs |   136.5551 μs |   7.4850 μs |  18.0664 |   8.7891 |      230258 B |
| StringAggregateCustomSeparator    |   254.9093 μs |     2.3586 μs |   0.1293 μs |  14.1602 |   6.8359 |      182848 B |
| StringAggregateLargeGroup         | 1,582.2051 μs |   690.5260 μs |  37.8501 μs |  95.7031 |  46.8750 |     1206987 B |
| ParseStringAggregateWithinGroup   |     0.5153 μs |     0.1994 μs |   0.0109 μs |   0.0911 |        - |        1144 B |
| SequenceNextValue                 |   183.3381 μs |   125.0413 μs |   6.8539 μs |  13.6719 |   4.3945 |      172951 B |
| JsonScalarRead                    |    72.0907 μs |    27.8035 μs |   1.5240 μs |   6.3477 |   0.4883 |       80868 B |
| JsonPathRead                      |    75.5612 μs |    29.9594 μs |   1.6422 μs |   6.4697 |   0.4883 |       81508 B |
| ParseJsonExtract                  |     0.3650 μs |     0.3219 μs |   0.0176 μs |   0.0634 |        - |         800 B |
| JsonInsertCast                    |    79.2996 μs |    97.3021 μs |   5.3335 μs |   6.3477 |   0.4883 |       80931 B |
| TempTableCreateAndUse             |   135.8755 μs |   100.4917 μs |   5.5083 μs |   8.0566 |   3.9063 |      102501 B |
| TempTableCrossConnectionIsolation |    38.6004 μs |    11.5791 μs |   0.6347 μs |   4.3335 |   2.1362 |       54664 B |
| ResetVolatileData                 |     4.7540 μs |     6.4675 μs |   0.3545 μs |   1.3351 |   0.0610 |       16793 B |
| ResetAllVolatileData              |     4.6984 μs |     5.9190 μs |   0.3244 μs |   1.3428 |   0.0534 |       16848 B |
| ConnectionReopenAfterClose        |     5.0175 μs |     4.1934 μs |   0.2299 μs |   1.3351 |   0.0610 |       16840 B |
| FluentSchemaBuild                 |     0.0526 μs |     0.0068 μs |   0.0004 μs |   0.0172 |        - |         216 B |
| FluentSeed100                     |     4.7311 μs |     7.3178 μs |   0.4011 μs |   0.6332 |   0.0153 |        8040 B |
| FluentSeed1000                    |    51.9762 μs |    26.0125 μs |   1.4258 μs |   6.3477 |   1.1597 |       80040 B |
| FluentScenarioCompose             |     1.1796 μs |     0.9174 μs |   0.0503 μs |   0.1049 |        - |        1320 B |
| SchemaSnapshotExport              |     6.0735 μs |     4.2502 μs |   0.2330 μs |   1.4572 |   0.0687 |       18328 B |
| SchemaSnapshotToJson              |     7.0821 μs |     4.0838 μs |   0.2238 μs |   1.5106 |   0.0687 |       18968 B |
| SchemaSnapshotLoadJson            |     1.2030 μs |     0.2784 μs |   0.0153 μs |   0.0324 |        - |         408 B |
| SchemaSnapshotApply               |     9.1799 μs |     8.8738 μs |   0.4864 μs |   1.6327 |   0.0763 |       20642 B |
| SchemaSnapshotRoundTrip           |     9.0265 μs |     4.4315 μs |   0.2429 μs |   1.5717 |   0.0763 |       19856 B |
| SchemaSnapshotCompare             |     9.5695 μs |     4.6553 μs |   0.2552 μs |   1.6785 |   0.0763 |       21169 B |
| TemporalCurrentTimestamp          |    63.7043 μs |    26.7558 μs |   1.4666 μs |   6.2256 |   0.4883 |       78995 B |
| TemporalDateAdd                   |    86.3309 μs |    31.6486 μs |   1.7348 μs |   6.7139 |   0.4883 |       85164 B |
| TemporalNowWhere                  |   146.8632 μs |    18.1128 μs |   0.9928 μs |   9.5215 |   4.6387 |      120587 B |
| TemporalNowOrderBy                |   184.1091 μs |   208.9684 μs |  11.4543 μs |  11.4746 |   5.6152 |      146558 B |
| TransactionCommit                 |   142.9377 μs |    55.9873 μs |   3.0689 μs |   9.2773 |   4.6387 |      117243 B |
| TransactionRollback               |   139.7182 μs |   183.5308 μs |  10.0599 μs |   9.0332 |   4.3945 |      115605 B |
| SavepointCreate                   | 1,247.7087 μs | 2,935.3658 μs | 160.8973 μs |        - |        - |       45352 B |
| RollbackToSavepoint               | 1,774.2568 μs | 2,065.6274 μs | 113.2240 μs |   5.8594 |   1.9531 |       84290 B |
| ReleaseSavepoint                  | 1,366.6408 μs | 1,573.7958 μs |  86.2651 μs |   3.9063 |        - |       49543 B |
| NestedSavepointFlow               | 2,021.1203 μs | 5,126.2558 μs | 280.9874 μs |   5.8594 |   1.9531 |       84298 B |
| TempTableRollback                 | 1,589.6974 μs | 6,480.9573 μs | 355.2431 μs |   3.9063 |   1.9531 |       71626 B |
