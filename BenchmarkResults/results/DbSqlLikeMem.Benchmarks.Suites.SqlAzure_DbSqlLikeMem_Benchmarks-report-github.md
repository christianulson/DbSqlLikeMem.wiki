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
| CteSimple                         |   121.2503 μs |    75.2980 μs |   4.1273 μs |   8.7891 |   4.3945 |      110943 B |
| WindowRowNumber                   |   187.5029 μs |    57.5085 μs |   3.1522 μs |  12.9395 |   6.3477 |      164953 B |
| WindowLag                         |   145.7370 μs |   635.5999 μs |  34.8394 μs |  12.9395 |   6.3477 |      164231 B |
| SelectExistsPredicate             |   258.4381 μs |   331.4939 μs |  18.1703 μs |  20.2637 |  10.0098 |      255693 B |
| SelectCorrelatedCount             |   268.2902 μs |   676.2185 μs |  37.0658 μs |  20.9961 |  10.2539 |      263646 B |
| GroupByHaving                     |   286.1374 μs |    94.8611 μs |   5.1997 μs |  21.9727 |  10.7422 |      276966 B |
| UnionAllProjection                |   113.8218 μs |    21.8989 μs |   1.2004 μs |   9.7656 |   4.8828 |      123752 B |
| DistinctProjection                |   146.3974 μs |   210.8716 μs |  11.5586 μs |  11.7188 |   5.8594 |      147816 B |
| MultiJoinAggregate                |   261.7692 μs |   720.8468 μs |  39.5120 μs |  22.4609 |  11.2305 |      282114 B |
| SelectScalarSubquery              |   308.4565 μs |   724.2960 μs |  39.7011 μs |  21.4844 |   6.3477 |      274404 B |
| SelectInSubquery                  |   379.4601 μs |   112.8547 μs |   6.1859 μs |  24.4141 |   7.3242 |      308807 B |
| CrossApplyProjection              |   277.0594 μs |   638.9282 μs |  35.0218 μs |  26.3672 |  13.1836 |      330838 B |
| OuterApplyProjection              |   333.8400 μs |    64.5107 μs |   3.5361 μs |  26.3672 |  13.1836 |      332470 B |
| ParseSimpleSelect                 |     0.1879 μs |     0.0056 μs |   0.0003 μs |   0.0286 |        - |         360 B |
| ParseComplexJoin                  |     0.5930 μs |     0.8832 μs |   0.0484 μs |   0.1736 |        - |        2184 B |
| ParseInsertReturning              |     0.3105 μs |     0.4816 μs |   0.0264 μs |   0.0825 |        - |        1040 B |
| ParseOnConflictDoUpdate           |     0.4822 μs |     0.2668 μs |   0.0146 μs |   0.1287 |        - |        1616 B |
| ParseAutoDialectTopLimitFetch     |     0.2962 μs |     0.4327 μs |   0.0237 μs |   0.0515 |        - |         648 B |
| PivotCount                        |   159.0420 μs |   469.2885 μs |  25.7233 μs |  12.2070 |   6.1035 |      153471 B |
| ReturningInsert                   |    45.5318 μs |    65.0298 μs |   3.5645 μs |   4.6997 |   2.3193 |       59032 B |
| ReturningUpdate                   |   137.4359 μs |    26.8191 μs |   1.4700 μs |  10.2539 |   5.1270 |      129465 B |
| MergeBasic                        |   209.5306 μs |   188.4041 μs |  10.3271 μs |  16.6016 |   8.3008 |      208641 B |
| PartitionPruningSelect            |   472.4882 μs | 1,058.2954 μs |  58.0087 μs |  40.5273 |  20.0195 |      509313 B |
| InsertBatch10                     |   188.6130 μs |   461.1465 μs |  25.2770 μs |  19.0430 |   9.5215 |      241769 B |
| BatchInsert10                     |    98.5190 μs |    61.4162 μs |   3.3664 μs |   5.8594 |   5.6152 |      123577 B |
| BatchInsert100                    |   803.3918 μs |   449.0835 μs |  24.6158 μs |  10.7422 |   2.9297 |      750250 B |
| BatchMixedReadWrite               |   169.0845 μs |   237.7752 μs |  13.0333 μs |  12.2070 |   6.1035 |      153785 B |
| BatchScalar                       |    96.1860 μs |    67.0365 μs |   3.6745 μs |   9.5215 |   4.7607 |      120096 B |
| BatchNonQuery                     |   152.1049 μs |   569.8717 μs |  31.2366 μs |  12.6953 |   6.3477 |      160681 B |
| BatchReaderMultiResult            |   106.3818 μs |   215.9348 μs |  11.8361 μs |   9.2773 |   4.6387 |      116768 B |
| BatchTransactionControl           |    59.4132 μs |   186.6881 μs |  10.2330 μs |   5.8594 |   2.9297 |       74448 B |
| ParseMultiStatementBatch          |     0.7154 μs |     0.1644 μs |   0.0090 μs |   0.1974 |        - |        2488 B |
| RowCountInBatch                   |    70.0817 μs |    98.1637 μs |   5.3807 μs |   6.2256 |   3.0518 |       78981 B |
| ConnectionOpen                    |     4.3188 μs |     6.6846 μs |   0.3664 μs |   1.4191 |   0.0725 |       17816 B |
| CreateSchema                      |    27.7087 μs |    11.5971 μs |   0.6357 μs |   3.4180 |   1.1292 |       43252 B |
| InsertSingle                      |    42.3193 μs |    91.4201 μs |   5.0110 μs |   4.6997 |   2.3193 |       59032 B |
| InsertBatch100                    | 1,621.3516 μs | 3,370.5875 μs | 184.7533 μs | 164.0625 |  82.0313 |     2078332 B |
| InsertBatch100Parallel            | 2,989.9719 μs | 2,429.8595 μs | 133.1888 μs | 257.8125 | 214.8438 |     3906544 B |
| SelectByPk                        |    50.3967 μs |    19.7201 μs |   1.0809 μs |   7.0801 |   3.5400 |       89200 B |
| SelectJoin                        |   133.0590 μs |    19.4194 μs |   1.0644 μs |  14.4043 |   7.0801 |      183697 B |
| UpdateByPk                        |    87.4320 μs |    29.5370 μs |   1.6190 μs |  10.2539 |   5.1270 |      129464 B |
| DeleteByPk                        |    74.5715 μs |     3.9075 μs |   0.2142 μs |   9.1553 |   4.5166 |      114928 B |
| RowCountAfterInsert               |    28.3777 μs |    15.2440 μs |   0.8356 μs |   4.0894 |   2.0447 |       51408 B |
| RowCountAfterUpdate               |    61.2516 μs |     5.4468 μs |   0.2986 μs |   7.2632 |   3.6011 |       91673 B |
| RowCountAfterSelect               |    87.7557 μs |    79.4966 μs |   4.3575 μs |  10.6201 |   5.2490 |      134007 B |
| ExecutionPlan                     |    71.2014 μs |   155.0571 μs |   8.4992 μs |   7.0801 |   3.5400 |       89208 B |
| ExecutionPlanSelect               |    74.4441 μs |   127.1984 μs |   6.9722 μs |   7.0801 |   3.5400 |       89205 B |
| ExecutionPlanJoin                 |   162.0730 μs |    94.1646 μs |   5.1615 μs |  11.4746 |   5.6152 |      144340 B |
| ExecutionPlanDml                  |    40.8772 μs |    18.5764 μs |   1.0182 μs |   4.0894 |   2.0142 |       51422 B |
| DebugTraceSelect                  |    76.5992 μs |    81.1490 μs |   4.4481 μs |   7.0801 |   3.5400 |       89320 B |
| DebugTraceBatch                   |    59.0074 μs |   117.1644 μs |   6.4222 μs |   5.6152 |   2.8076 |       71878 B |
| DebugTraceJson                    |     0.4505 μs |     0.9086 μs |   0.0498 μs |   0.0372 |        - |         472 B |
| LastExecutionPlansHistory         |    88.6270 μs |    39.6002 μs |   2.1706 μs |   7.6904 |   3.7842 |       96828 B |
| Upsert                            |   161.0410 μs |   101.8860 μs |   5.5847 μs |  16.6016 |   8.3008 |      208641 B |
| StringAggregate                   |    84.7869 μs |    32.7263 μs |   1.7938 μs |  10.1318 |   5.0049 |      127768 B |
| DateScalar                        |     5.3355 μs |     9.4181 μs |   0.5162 μs |   1.7395 |   0.0916 |       21864 B |
| StringAggregateOrdered            |   103.5370 μs |    62.0254 μs |   3.3998 μs |  11.9629 |   5.9814 |      150456 B |
| StringAggregateDistinct           |   116.1231 μs |    39.7597 μs |   2.1794 μs |  13.4277 |   6.7139 |      168656 B |
| StringAggregateCustomSeparator    |    89.4316 μs |    46.3421 μs |   2.5402 μs |  10.1318 |   5.0049 |      127528 B |
| StringAggregateLargeGroup         |   779.6925 μs |   197.8985 μs |  10.8475 μs |  91.7969 |  45.8984 |     1163114 B |
| ParseStringAggregateWithinGroup   |     0.2967 μs |     0.3492 μs |   0.0191 μs |   0.0911 |        - |        1144 B |
| SequenceNextValue                 |    32.3612 μs |     9.2953 μs |   0.5095 μs |   5.0659 |   2.5024 |       63810 B |
| JsonScalarRead                    |     6.9896 μs |     2.8754 μs |   0.1576 μs |   1.8463 |   0.0916 |       23184 B |
| JsonPathRead                      |     8.4618 μs |     3.6203 μs |   0.1984 μs |   1.8768 |   0.0916 |       23616 B |
| ParseJsonExtract                  |     0.2234 μs |     0.1193 μs |   0.0065 μs |   0.0637 |        - |         800 B |
| JsonInsertCast                    |     6.8113 μs |    11.6926 μs |   0.6409 μs |   1.8539 |   0.0992 |       23328 B |
| TempTableCreateAndUse             |    23.5605 μs |     7.3260 μs |   0.4016 μs |   3.7231 |   1.8616 |       46780 B |
| TempTableCrossConnectionIsolation |    22.7647 μs |    21.1082 μs |   1.1570 μs |   4.5471 |   2.2583 |       57336 B |
| ResetVolatileData                 |     2.8557 μs |     1.4491 μs |   0.0794 μs |   1.4191 |   0.0725 |       17817 B |
| ResetAllVolatileData              |     3.2468 μs |     6.5403 μs |   0.3585 μs |   1.4229 |   0.0725 |       17872 B |
| ConnectionReopenAfterClose        |     3.0637 μs |     0.9829 μs |   0.0539 μs |   1.4229 |   0.0725 |       17864 B |
| FluentSchemaBuild                 |     0.0236 μs |     0.0171 μs |   0.0009 μs |   0.0172 |        - |         216 B |
| FluentSeed100                     |     2.9539 μs |     0.6760 μs |   0.0371 μs |   0.6371 |   0.0153 |        8040 B |
| FluentSeed1000                    |    29.3565 μs |    17.1907 μs |   0.9423 μs |   6.3782 |   1.1902 |       80040 B |
| FluentScenarioCompose             |     0.6935 μs |     0.4525 μs |   0.0248 μs |   0.1049 |        - |        1320 B |
| SchemaSnapshotExport              |     3.4305 μs |     3.7463 μs |   0.2053 μs |   1.5411 |   0.0801 |       19352 B |
| SchemaSnapshotToJson              |     4.8525 μs |     1.6292 μs |   0.0893 μs |   1.5869 |   0.0763 |       19992 B |
| SchemaSnapshotLoadJson            |     0.7204 μs |     0.0965 μs |   0.0053 μs |   0.0324 |        - |         408 B |
| SchemaSnapshotApply               |     4.7092 μs |     2.7498 μs |   0.1507 μs |   1.7319 |   0.0992 |       21771 B |
| SchemaSnapshotRoundTrip           |     5.3255 μs |     1.0613 μs |   0.0582 μs |   1.6632 |   0.0916 |       20880 B |
| SchemaSnapshotCompare             |     5.8834 μs |     8.6584 μs |   0.4746 μs |   1.7624 |   0.0916 |       22192 B |
| TemporalCurrentTimestamp          |     4.9718 μs |     8.0257 μs |   0.4399 μs |   1.7395 |   0.0916 |       21864 B |
| TemporalDateAdd                   |    30.5047 μs |    24.5430 μs |   1.3453 μs |   4.4861 |   0.3662 |       56384 B |
| TemporalNowWhere                  |    37.4486 μs |    13.8851 μs |   0.7611 μs |   5.0659 |   2.5024 |       63888 B |
| TemporalNowOrderBy                |   101.7657 μs |   206.8878 μs |  11.3402 μs |   9.1553 |   4.5166 |      115360 B |
| TransactionCommit                 |    35.4271 μs |    25.4711 μs |   1.3962 μs |   4.8218 |   2.3804 |       61240 B |
| TransactionRollback               |    35.5849 μs |    20.3624 μs |   1.1161 μs |   4.8828 |   2.4414 |       61448 B |
| SavepointCreate                   |   523.7740 μs |   684.4136 μs |  37.5150 μs |   1.9531 |        - |       46355 B |
| RollbackToSavepoint               |   641.2674 μs |   301.9613 μs |  16.5515 μs |   6.8359 |   2.9297 |       85912 B |
| ReleaseSavepoint                  |   601.6035 μs |   263.0273 μs |  14.4174 μs |   3.9063 |   0.9766 |       50509 B |
| NestedSavepointFlow               |   617.9540 μs |   361.1381 μs |  19.7952 μs |   6.8359 |   2.9297 |       85920 B |
| TempTableRollback                 |   595.6314 μs |   627.1868 μs |  34.3782 μs |   4.8828 |   1.9531 |       73318 B |
