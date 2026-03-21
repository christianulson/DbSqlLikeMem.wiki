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
| CteSimple                         |   141.3692 μs |   233.2678 μs |  12.7862 μs |   8.7891 |   4.3945 |      111392 B |
| WindowRowNumber                   |   234.0331 μs |   190.3483 μs |  10.4336 μs |  13.1836 |   6.3477 |      166369 B |
| WindowLag                         |   275.4209 μs |   816.6484 μs |  44.7633 μs |  13.1836 |   6.3477 |      165937 B |
| SelectExistsPredicate             |   423.3947 μs |   574.9119 μs |  31.5129 μs |  20.0195 |   9.7656 |      257273 B |
| SelectCorrelatedCount             |   389.0945 μs |   567.5302 μs |  31.1082 μs |  20.9961 |  10.2539 |      266558 B |
| GroupByHaving                     |   493.2558 μs |   467.8882 μs |  25.6465 μs |  21.9727 |  10.7422 |      279105 B |
| UnionAllProjection                |   198.2293 μs |   312.6978 μs |  17.1400 μs |   9.7656 |   4.8828 |      123857 B |
| DistinctProjection                |   188.5681 μs |   151.2123 μs |   8.2885 μs |  11.7188 |   5.8594 |      148520 B |
| MultiJoinAggregate                |   422.8048 μs |   485.4568 μs |  26.6095 μs |  22.4609 |  11.2305 |      283574 B |
| SelectScalarSubquery              |   441.4324 μs |   735.5547 μs |  40.3182 μs |  21.4844 |   7.3242 |      276388 B |
| SelectInSubquery                  |   578.5506 μs | 1,285.3948 μs |  70.4568 μs |  24.4141 |   7.8125 |      311694 B |
| CrossApplyProjection              |   442.0897 μs |   388.5552 μs |  21.2980 μs |  26.3672 |  13.1836 |      333280 B |
| OuterApplyProjection              |   480.3387 μs | 1,078.3400 μs |  59.1075 μs |  26.3672 |  13.1836 |      335136 B |
| ParseSimpleSelect                 |     0.2529 μs |     0.3110 μs |   0.0170 μs |   0.0286 |        - |         360 B |
| ParseComplexJoin                  |     1.0064 μs |     0.8351 μs |   0.0458 μs |   0.1736 |        - |        2184 B |
| ParseInsertReturning              |     0.5681 μs |     0.6148 μs |   0.0337 μs |   0.0820 |        - |        1040 B |
| ParseOnConflictDoUpdate           |     0.6923 μs |     0.3851 μs |   0.0211 μs |   0.1287 |        - |        1616 B |
| ParseAutoDialectTopLimitFetch     |     0.4375 μs |     0.1814 μs |   0.0099 μs |   0.0515 |        - |         648 B |
| PivotCount                        |   236.5403 μs |   218.2119 μs |  11.9609 μs |  12.9395 |   6.3477 |      163128 B |
| ReturningInsert                   |    72.4111 μs |   124.5166 μs |   6.8252 μs |   4.6387 |   2.3193 |       58872 B |
| ReturningUpdate                   |   206.8722 μs |   645.0363 μs |  35.3566 μs |  10.2539 |   5.1270 |      128953 B |
| MergeBasic                        |   157.7764 μs |   146.6995 μs |   8.0411 μs |   9.2773 |   4.6387 |      117144 B |
| PartitionPruningSelect            |   697.7206 μs | 1,175.8860 μs |  64.4543 μs |  40.0391 |  19.5313 |      514090 B |
| InsertBatch10                     |   298.5134 μs |   312.7338 μs |  17.1420 μs |  19.0430 |   9.2773 |      242689 B |
| BatchInsert10                     |   159.3367 μs |   209.3084 μs |  11.4729 μs |   5.8594 |   5.6152 |      125561 B |
| BatchInsert100                    | 1,577.3304 μs | 1,981.0088 μs | 108.5858 μs |  15.6250 |   5.8594 |      773858 B |
| BatchMixedReadWrite               |   210.1742 μs |   123.6466 μs |   6.7775 μs |  12.2070 |   6.1035 |      153393 B |
| BatchScalar                       |   147.3303 μs |   237.4158 μs |  13.0136 μs |   9.5215 |   4.6387 |      119880 B |
| BatchNonQuery                     |   212.8619 μs |    93.9454 μs |   5.1495 μs |  12.6953 |   6.3477 |      160401 B |
| BatchReaderMultiResult            |   149.6320 μs |   298.1523 μs |  16.3427 μs |   9.2773 |   4.6387 |      116552 B |
| BatchTransactionControl           |    79.6820 μs |    64.8184 μs |   3.5529 μs |   5.8594 |   2.9297 |       74296 B |
| ParseMultiStatementBatch          |     0.9653 μs |     1.1697 μs |   0.0641 μs |   0.1974 |        - |        2488 B |
| RowCountInBatch                   |    89.2140 μs |    38.8161 μs |   2.1276 μs |   6.2256 |   3.0518 |       78960 B |
| ConnectionOpen                    |     6.2445 μs |     2.9266 μs |   0.1604 μs |   1.4114 |   0.0687 |       17760 B |
| CreateSchema                      |    41.8620 μs |    23.3003 μs |   1.2772 μs |   3.3569 |   1.0986 |       42464 B |
| InsertSingle                      |    66.1527 μs |    54.8579 μs |   3.0069 μs |   4.6387 |   2.3193 |       58872 B |
| InsertBatch100                    | 2,767.4442 μs | 2,067.1187 μs | 113.3058 μs | 164.0625 |  82.0313 |     2091479 B |
| InsertBatch100Parallel            | 7,031.3622 μs | 5,789.7157 μs | 317.3539 μs | 265.6250 | 218.7500 |     3914155 B |
| SelectByPk                        |   147.0976 μs |    81.2869 μs |   4.4556 μs |   6.9580 |   3.4180 |       88720 B |
| SelectJoin                        |   297.1589 μs |   278.2827 μs |  15.2536 μs |  14.6484 |   7.3242 |      184489 B |
| UpdateByPk                        |   177.5487 μs |   269.4593 μs |  14.7700 μs |  10.2539 |   5.1270 |      128953 B |
| DeleteByPk                        |   168.7844 μs |   567.3411 μs |  31.0979 μs |   8.7891 |   4.3945 |      114697 B |
| RowCountAfterInsert               |    63.9097 μs |    30.3329 μs |   1.6626 μs |   4.0283 |   2.0142 |       51128 B |
| RowCountAfterUpdate               |   122.2478 μs |   238.0677 μs |  13.0493 μs |   7.2021 |   3.5400 |       91360 B |
| RowCountAfterSelect               |   115.0363 μs |   138.0219 μs |   7.5654 μs |   8.1787 |   4.0283 |      103930 B |
| ExecutionPlan                     |   116.1254 μs |   107.0358 μs |   5.8670 μs |   6.9580 |   3.4180 |       88730 B |
| ExecutionPlanSelect               |   102.3069 μs |   158.9721 μs |   8.7138 μs |   6.9580 |   3.4180 |       88730 B |
| ExecutionPlanJoin                 |   210.7269 μs |   341.8210 μs |  18.7364 μs |  11.4746 |   5.6152 |      144880 B |
| ExecutionPlanDml                  |    60.7201 μs |    88.8981 μs |   4.8728 μs |   4.0283 |   2.0142 |       51134 B |
| DebugTraceSelect                  |   114.7040 μs |   366.8976 μs |  20.1109 μs |   7.0801 |   3.5400 |       88840 B |
| DebugTraceBatch                   |    84.9011 μs |    87.4327 μs |   4.7925 μs |   5.6152 |   2.8076 |       71726 B |
| DebugTraceJson                    |     0.6398 μs |     0.5698 μs |   0.0312 μs |   0.0381 |        - |         488 B |
| LastExecutionPlansHistory         |   111.2531 μs |   155.9767 μs |   8.5496 μs |   7.6904 |   3.7842 |       96476 B |
| Upsert                            |   159.5786 μs |   255.9810 μs |  14.0312 μs |   9.2773 |   4.6387 |      117144 B |
| StringAggregate                   |   178.0343 μs |   669.3740 μs |  36.6906 μs |  10.2539 |   5.1270 |      131137 B |
| DateScalar                        |    11.2080 μs |    20.3724 μs |   1.1167 μs |   1.7242 |   0.0916 |       21640 B |
| StringAggregateOrdered            |   187.3228 μs |    69.9074 μs |   3.8319 μs |  11.7188 |   5.8594 |      148841 B |
| StringAggregateDistinct           |   242.4071 μs |   252.9784 μs |  13.8666 μs |  13.1836 |   6.5918 |      167673 B |
| StringAggregateCustomSeparator    |   160.6394 μs |   144.5634 μs |   7.9240 μs |  10.0098 |   4.8828 |      125777 B |
| StringAggregateLargeGroup         | 1,632.9484 μs | 2,908.6538 μs | 159.4331 μs |  91.7969 |  44.9219 |     1167749 B |
| ParseStringAggregateWithinGroup   |     0.6325 μs |     0.2265 μs |   0.0124 μs |   0.0906 |        - |        1144 B |
| SequenceNextValue                 |    59.6494 μs |    79.2496 μs |   4.3439 μs |   5.0659 |   2.5024 |       64168 B |
| JsonScalarRead                    |    54.1297 μs |    90.0768 μs |   4.9374 μs |   4.2114 |   0.3052 |       53432 B |
| JsonPathRead                      |    66.1313 μs |    53.0961 μs |   2.9104 μs |   4.6387 |   0.3662 |       59184 B |
| ParseJsonExtract                  |     0.3797 μs |     0.1850 μs |   0.0101 μs |   0.0634 |        - |         800 B |
| JsonInsertCast                    |    49.1276 μs |    73.6686 μs |   4.0380 μs |   4.2725 |   0.3052 |       54000 B |
| TempTableCreateAndUse             |    48.0331 μs |    70.6731 μs |   3.8738 μs |   3.7231 |   1.8311 |       46992 B |
| TempTableCrossConnectionIsolation |    47.8010 μs |    38.1045 μs |   2.0886 μs |   4.5166 |   2.2583 |       57368 B |
| ResetVolatileData                 |     6.1291 μs |    15.0361 μs |   0.8242 μs |   1.4114 |   0.0687 |       17761 B |
| ResetAllVolatileData              |     6.9113 μs |     3.4004 μs |   0.1864 μs |   1.4191 |   0.0763 |       17816 B |
| ConnectionReopenAfterClose        |     6.2245 μs |     9.3711 μs |   0.5137 μs |   1.4191 |   0.0687 |       17808 B |
| FluentSchemaBuild                 |     0.0506 μs |     0.0324 μs |   0.0018 μs |   0.0172 |        - |         216 B |
| FluentSeed100                     |     5.9230 μs |     5.3792 μs |   0.2949 μs |   0.6332 |   0.0153 |        8040 B |
| FluentSeed1000                    |    60.7703 μs |    77.7673 μs |   4.2627 μs |   6.3477 |   1.0986 |       80040 B |
| FluentScenarioCompose             |     1.2334 μs |     0.6713 μs |   0.0368 μs |   0.1049 |        - |        1320 B |
| SchemaSnapshotExport              |     8.4277 μs |    15.7030 μs |   0.8607 μs |   1.5335 |   0.0763 |       19296 B |
| SchemaSnapshotToJson              |     8.0653 μs |     8.3992 μs |   0.4604 μs |   1.5869 |   0.0763 |       19936 B |
| SchemaSnapshotLoadJson            |     1.4299 μs |     0.9217 μs |   0.0505 μs |   0.0343 |        - |         432 B |
| SchemaSnapshotApply               |     9.6399 μs |     9.9739 μs |   0.5467 μs |   1.7242 |   0.0916 |       21715 B |
| SchemaSnapshotRoundTrip           |    10.7706 μs |    10.6308 μs |   0.5827 μs |   1.6479 |   0.0763 |       20825 B |
| SchemaSnapshotCompare             |    12.3335 μs |    14.6510 μs |   0.8031 μs |   1.7548 |   0.0916 |       22136 B |
| TemporalCurrentTimestamp          |     9.6436 μs |     9.5450 μs |   0.5232 μs |   1.7242 |   0.0916 |       21640 B |
| TemporalDateAdd                   |    39.6219 μs |    17.5852 μs |   0.9639 μs |   3.8452 |   0.3052 |       48464 B |
| TemporalNowWhere                  |    79.7163 μs |   132.6901 μs |   7.2732 μs |   5.0049 |   2.4414 |       63848 B |
| TemporalNowOrderBy                |   138.9641 μs |   188.8566 μs |  10.3519 μs |   9.1553 |   4.5166 |      114928 B |
| TransactionCommit                 |    71.0708 μs |   161.1293 μs |   8.8320 μs |   4.7607 |   2.3193 |       61080 B |
| TransactionRollback               |    84.7788 μs |    93.5352 μs |   5.1270 μs |   4.8828 |   2.4414 |       61288 B |
| SavepointCreate                   |     8.5040 μs |    24.7533 μs |   1.3568 μs |   1.5564 |   0.0763 |       19576 B |
| RollbackToSavepoint               |   102.8065 μs |   112.5891 μs |   6.1714 μs |   6.7139 |   3.2959 |       85272 B |
| ReleaseSavepoint                  |     9.1540 μs |    16.3249 μs |   0.8948 μs |   1.6632 |   0.0763 |       20896 B |
| NestedSavepointFlow               |   155.0084 μs |   214.1661 μs |  11.7392 μs |   8.5449 |   4.1504 |      109272 B |
| TempTableRollback                 |    79.9868 μs |   169.0327 μs |   9.2653 μs |   5.4932 |   2.6855 |       70136 B |
