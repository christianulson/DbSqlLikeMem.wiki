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
| CteSimple                         |   183.4043 μs |   603.8741 μs |  33.1004 μs |   9.2773 |   4.6387 |      117411 B |
| WindowRowNumber                   |   183.0733 μs |   238.6231 μs |  13.0797 μs |  13.4277 |   6.5918 |      169909 B |
| WindowLag                         |   230.7316 μs |   139.7439 μs |   7.6598 μs |  13.4277 |   6.5918 |      169797 B |
| SelectExistsPredicate             |   519.9891 μs |   767.0625 μs |  42.0453 μs |  27.3438 |  13.6719 |      346269 B |
| SelectCorrelatedCount             |   507.1717 μs |   467.5622 μs |  25.6287 μs |  27.3438 |  14.6484 |      351099 B |
| GroupByHaving                     |   380.7832 μs |   375.4940 μs |  20.5821 μs |  21.9727 |  10.7422 |      277857 B |
| UnionAllProjection                |   409.8816 μs |   452.3632 μs |  24.7956 μs |  13.6719 |   6.8359 |      173905 B |
| DistinctProjection                |   190.2688 μs |   116.2748 μs |   6.3734 μs |  12.4512 |   6.1035 |      158364 B |
| MultiJoinAggregate                |   405.8019 μs |   133.6094 μs |   7.3236 μs |  23.4375 |  11.7188 |      297438 B |
| SelectScalarSubquery              |   506.9106 μs | 1,040.6293 μs |  57.0404 μs |  23.9258 |   8.3008 |      302055 B |
| SelectInSubquery                  |   498.0232 μs |   674.7816 μs |  36.9871 μs |  24.9023 |   6.8359 |      313470 B |
| CrossApplyProjection              |   531.3869 μs |   357.9234 μs |  19.6190 μs |  26.3672 |  13.6719 |      339376 B |
| OuterApplyProjection              |   320.3392 μs |   285.1931 μs |  15.6324 μs |  19.0430 |   9.2773 |      242402 B |
| ParseSimpleSelect                 |     0.2550 μs |     0.1274 μs |   0.0070 μs |   0.0286 |        - |         360 B |
| ParseComplexJoin                  |     0.7979 μs |     0.0170 μs |   0.0009 μs |   0.1736 |        - |        2184 B |
| ParseInsertReturning              |     0.4504 μs |     0.2882 μs |   0.0158 μs |   0.0820 |        - |        1040 B |
| ParseOnConflictDoUpdate           |     0.6663 μs |     0.3109 μs |   0.0170 μs |   0.1287 |        - |        1616 B |
| ParseAutoDialectTopLimitFetch     |     0.4706 μs |     0.9178 μs |   0.0503 μs |   0.0515 |        - |         648 B |
| PivotCount                        |   225.6118 μs |    65.3421 μs |   3.5816 μs |  13.1836 |   6.5918 |      167685 B |
| ReturningInsert                   |   128.4263 μs |   191.0418 μs |  10.4716 μs |   7.5684 |   3.6621 |       97516 B |
| ReturningUpdate                   |   190.4200 μs |    75.7002 μs |   4.1494 μs |  11.2305 |   5.6152 |      142900 B |
| MergeBasic                        |   161.3973 μs |    45.6396 μs |   2.5017 μs |  10.2539 |   5.1270 |      130374 B |
| PartitionPruningSelect            |   653.2078 μs |   984.8381 μs |  53.9823 μs |  41.0156 |  20.5078 |      514774 B |
| InsertBatch10                     |   334.4657 μs |   286.1521 μs |  15.6850 μs |  22.4609 |  11.2305 |      286900 B |
| BatchInsert10                     |   245.8001 μs |   243.4577 μs |  13.3447 μs |   8.3008 |   8.0566 |      169765 B |
| BatchInsert100                    | 1,397.5563 μs |   585.0599 μs |  32.0691 μs |  17.5781 |   5.8594 |      864859 B |
| BatchMixedReadWrite               |   277.1718 μs |   539.1162 μs |  29.5508 μs |  13.1836 |   6.3477 |      166664 B |
| BatchScalar                       |   198.0628 μs |   204.2697 μs |  11.1967 μs |  12.2070 |   6.1035 |      154526 B |
| BatchNonQuery                     |   314.1303 μs |   115.7724 μs |   6.3459 μs |  15.6250 |   7.8125 |      198209 B |
| BatchReaderMultiResult            |   185.4363 μs |   116.0988 μs |   6.3638 μs |  11.9629 |   5.8594 |      151214 B |
| BatchTransactionControl           |    98.0064 μs |    50.9123 μs |   2.7907 μs |   7.3242 |   3.6621 |       91912 B |
| ParseMultiStatementBatch          |     0.9301 μs |     0.6955 μs |   0.0381 μs |   0.1965 |        - |        2488 B |
| RowCountInBatch                   |   140.2599 μs |    81.5954 μs |   4.4725 μs |   9.2773 |   4.6387 |      117989 B |
| ConnectionOpen                    |     4.6893 μs |     1.0304 μs |   0.0565 μs |   1.3275 |   0.0610 |       16728 B |
| CreateSchema                      |    99.3062 μs |   126.1542 μs |   6.9149 μs |   6.4697 |   2.0752 |       81456 B |
| InsertSingle                      |   122.0779 μs |    26.1488 μs |   1.4333 μs |   7.6904 |   3.7842 |       97516 B |
| InsertBatch100                    | 2,711.3383 μs | 2,787.5551 μs | 152.7953 μs | 171.8750 |  85.9375 |     2181957 B |
| InsertBatch100Parallel            | 5,482.4620 μs | 7,948.2393 μs | 435.6698 μs | 257.8125 | 226.5625 |     3909601 B |
| SelectByPk                        |   125.5053 μs |   186.7831 μs |  10.2382 μs |   8.0566 |   3.9063 |      102731 B |
| SelectJoin                        |   324.3644 μs |   159.1229 μs |   8.7221 μs |  16.6016 |   8.3008 |      212611 B |
| UpdateByPk                        |   172.0249 μs |    86.0324 μs |   4.7157 μs |  11.2305 |   5.6152 |      142900 B |
| DeleteByPk                        |   199.4810 μs |    75.6623 μs |   4.1473 μs |  11.9629 |   5.8594 |      152589 B |
| RowCountAfterInsert               |    80.6473 μs |    24.7275 μs |   1.3554 μs |   5.4932 |   2.6855 |       69423 B |
| RowCountAfterUpdate               |   140.7266 μs |    88.9420 μs |   4.8752 μs |   8.5449 |   4.1504 |      109601 B |
| RowCountAfterSelect               |   139.2943 μs |   377.0168 μs |  20.6656 μs |   9.2773 |   4.6387 |      116986 B |
| ExecutionPlan                     |   122.3528 μs |   111.6888 μs |   6.1220 μs |   8.1787 |   4.0283 |      102746 B |
| ExecutionPlanSelect               |   131.4253 μs |   204.1146 μs |  11.1882 μs |   8.0566 |   3.9063 |      102743 B |
| ExecutionPlanJoin                 |   235.7853 μs |   122.5892 μs |   6.7195 μs |  13.6719 |   6.8359 |      173699 B |
| ExecutionPlanDml                  |    78.8950 μs |   156.3532 μs |   8.5702 μs |   5.4932 |   2.6855 |       69440 B |
| DebugTraceSelect                  |   132.2508 μs |   182.4131 μs |   9.9987 μs |   8.1787 |   4.0283 |      102860 B |
| DebugTraceBatch                   |    98.8235 μs |    12.1597 μs |   0.6665 μs |   7.0801 |   3.5400 |       89358 B |
| DebugTraceJson                    |     0.5601 μs |     0.3188 μs |   0.0175 μs |   0.0362 |        - |         464 B |
| LastExecutionPlansHistory         |   163.0118 μs |    32.5627 μs |   1.7849 μs |  10.2539 |   5.1270 |      130749 B |
| Upsert                            |   160.2135 μs |    59.8282 μs |   3.2794 μs |  10.2539 |   5.1270 |      130364 B |
| StringAggregate                   |   203.4339 μs |   143.3480 μs |   7.8574 μs |  11.7188 |   5.8594 |      148382 B |
| DateScalar                        |    26.6857 μs |    28.0541 μs |   1.5377 μs |   3.2959 |   0.2136 |       41394 B |
| StringAggregateOrdered            |   226.0431 μs |   174.2301 μs |   9.5501 μs |  13.4277 |   6.5918 |      169695 B |
| StringAggregateDistinct           |   252.7096 μs |   565.7322 μs |  31.0097 μs |  13.4277 |   6.5918 |      169711 B |
| StringAggregateCustomSeparator    |   199.3156 μs |   136.2598 μs |   7.4689 μs |  11.7188 |   5.8594 |      147470 B |
| StringAggregateLargeGroup         | 1,576.5402 μs | 1,484.3304 μs |  81.3612 μs |  97.6563 |  48.8281 |     1243693 B |
| ParseStringAggregateWithinGroup   |     0.5446 μs |     0.3435 μs |   0.0188 μs |   0.0906 |        - |        1144 B |
| JsonScalarRead                    |    35.6533 μs |     6.8418 μs |   0.3750 μs |   3.6621 |   0.2441 |       46034 B |
| JsonPathRead                      |    38.4103 μs |    60.6686 μs |   3.3254 μs |   3.6621 |   0.2441 |       46642 B |
| ParseJsonExtract                  |     0.3477 μs |     0.1049 μs |   0.0058 μs |   0.0634 |        - |         800 B |
| JsonInsertCast                    |    44.5671 μs |    51.5445 μs |   2.8253 μs |   3.6621 |   0.1831 |       46050 B |
| TempTableCreateAndUse             |    59.7077 μs |    30.1277 μs |   1.6514 μs |   5.1270 |   2.5635 |       65347 B |
| TempTableCrossConnectionIsolation |    37.6602 μs |    60.7335 μs |   3.3290 μs |   4.3335 |   2.1362 |       54656 B |
| ResetVolatileData                 |     4.6121 μs |     9.5561 μs |   0.5238 μs |   1.3275 |   0.0610 |       16729 B |
| ResetAllVolatileData              |     4.6508 μs |     1.6270 μs |   0.0892 μs |   1.3351 |   0.0610 |       16784 B |
| ConnectionReopenAfterClose        |     5.0169 μs |     8.1944 μs |   0.4492 μs |   1.3351 |   0.0610 |       16776 B |
| FluentSchemaBuild                 |     0.0523 μs |     0.1542 μs |   0.0085 μs |   0.0172 |        - |         216 B |
| FluentSeed100                     |     4.8254 μs |     2.0988 μs |   0.1150 μs |   0.6332 |   0.0153 |        8040 B |
| FluentSeed1000                    |    50.5748 μs |    24.2873 μs |   1.3313 μs |   6.3477 |   1.1597 |       80040 B |
| FluentScenarioCompose             |     1.3746 μs |     1.7467 μs |   0.0957 μs |   0.1049 |        - |        1320 B |
| SchemaSnapshotExport              |     6.2631 μs |     7.7938 μs |   0.4272 μs |   1.4496 |   0.0687 |       18264 B |
| SchemaSnapshotToJson              |     8.8649 μs |    12.9986 μs |   0.7125 μs |   1.5030 |   0.0687 |       18896 B |
| SchemaSnapshotLoadJson            |     1.2116 μs |     0.4285 μs |   0.0235 μs |   0.0305 |        - |         400 B |
| SchemaSnapshotApply               |     9.1922 μs |    21.8143 μs |   1.1957 μs |   1.6327 |   0.0763 |       20578 B |
| SchemaSnapshotRoundTrip           |     8.8011 μs |     6.2584 μs |   0.3430 μs |   1.5564 |   0.0763 |       19657 B |
| SchemaSnapshotCompare             |     9.5218 μs |    10.8220 μs |   0.5932 μs |   1.6785 |   0.0763 |       21089 B |
| TemporalCurrentTimestamp          |    26.1338 μs |    24.3727 μs |   1.3360 μs |   3.2959 |   0.1831 |       41394 B |
| TemporalDateAdd                   |    32.3416 μs |    19.0870 μs |   1.0462 μs |   3.6621 |   0.1831 |       46034 B |
| TemporalNowWhere                  |   139.3415 μs |   274.8509 μs |  15.0655 μs |   8.0566 |   3.9063 |      103181 B |
| TemporalNowOrderBy                |   178.6161 μs |   169.0546 μs |   9.2665 μs |  10.0098 |   4.8828 |      128534 B |
| TransactionCommit                 |   119.0184 μs |   161.1521 μs |   8.8333 μs |   7.9346 |   3.9063 |       99716 B |
| TransactionRollback               |   115.1690 μs |   200.8363 μs |  11.0085 μs |   7.8125 |   3.9063 |       98068 B |
| SavepointCreate                   |     6.1435 μs |     6.5834 μs |   0.3609 μs |   1.4725 |   0.0687 |       18512 B |
| RollbackToSavepoint               |   150.0564 μs |    15.9567 μs |   0.8746 μs |   9.7656 |   4.8828 |      123206 B |
| ReleaseSavepoint                  |     7.3789 μs |     2.6577 μs |   0.1457 μs |   1.5717 |   0.0763 |       19832 B |
| NestedSavepointFlow               |   196.6487 μs |   292.6299 μs |  16.0400 μs |  11.7188 |   5.8594 |      147550 B |
| TempTableRollback                 |    79.6032 μs |    43.2847 μs |   2.3726 μs |   6.8359 |   3.4180 |       85924 B |
