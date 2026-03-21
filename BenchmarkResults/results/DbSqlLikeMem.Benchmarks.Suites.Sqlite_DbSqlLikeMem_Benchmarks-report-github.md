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
| CteSimple                         |    65.0103 μs |    28.8396 μs |   1.5808 μs |   7.6294 |   3.7842 |       96478 B |
| WindowRowNumber                   |    96.5339 μs |    20.5669 μs |   1.1273 μs |  10.8643 |   5.3711 |      137551 B |
| WindowLag                         |    92.9607 μs |     9.6148 μs |   0.5270 μs |  10.8643 |   5.3711 |      137215 B |
| SelectExistsPredicate             |   146.3688 μs |   117.5041 μs |   6.4408 μs |  16.3574 |   8.0566 |      206413 B |
| SelectCorrelatedCount             |   165.3466 μs |   255.2155 μs |  13.9892 μs |  17.0898 |   8.5449 |      216359 B |
| GroupByHaving                     |   161.4198 μs |    55.0126 μs |   3.0154 μs |  18.0664 |   9.0332 |      228713 B |
| UnionAllProjection                |    63.9678 μs |    34.1876 μs |   1.8739 μs |   8.0566 |   4.0283 |      101880 B |
| DistinctProjection                |    87.2046 μs |    27.2036 μs |   1.4911 μs |   9.5215 |   4.7607 |      119911 B |
| MultiJoinAggregate                |   167.2505 μs |    84.2499 μs |   4.6180 μs |  17.8223 |   8.7891 |      225501 B |
| SelectScalarSubquery              |   179.4604 μs |    44.0229 μs |   2.4130 μs |  17.8223 |   6.3477 |      226698 B |
| SelectInSubquery                  |   228.1225 μs |   425.5188 μs |  23.3241 μs |  20.5078 |   7.0801 |      260452 B |
| CrossApplyProjection              |   143.4490 μs |    42.0869 μs |   2.3069 μs |  16.3574 |   8.0566 |      206433 B |
| OuterApplyProjection              |    96.3611 μs |    46.7574 μs |   2.5629 μs |  11.1084 |   5.4932 |      140888 B |
| ParseSimpleSelect                 |     0.1253 μs |     0.0603 μs |   0.0033 μs |   0.0286 |        - |         360 B |
| ParseComplexJoin                  |     0.4825 μs |     0.3411 μs |   0.0187 μs |   0.1736 |        - |        2184 B |
| ParseInsertReturning              |     0.2706 μs |     0.0588 μs |   0.0032 μs |   0.0825 |        - |        1040 B |
| ParseOnConflictDoUpdate           |     0.3768 μs |     0.3096 μs |   0.0170 μs |   0.1287 |        - |        1616 B |
| ParseAutoDialectTopLimitFetch     |     0.2335 μs |     0.0571 μs |   0.0031 μs |   0.0515 |        - |         648 B |
| PivotCount                        |    97.4760 μs |    55.3220 μs |   3.0324 μs |  10.6201 |   5.2490 |      133552 B |
| ReturningInsert                   |    29.1841 μs |    16.4332 μs |   0.9008 μs |   4.0588 |   2.0142 |       51291 B |
| ReturningUpdate                   |    73.2139 μs |    43.2676 μs |   2.3716 μs |   8.5449 |   4.2725 |      107351 B |
| MergeBasic                        |    57.7995 μs |     4.3254 μs |   0.2371 μs |   7.5684 |   3.7842 |       95304 B |
| PartitionPruningSelect            |   271.3628 μs |    84.1355 μs |   4.6117 μs |  28.8086 |  14.1602 |      366489 B |
| InsertBatch10                     |   117.1701 μs |    51.3782 μs |   2.8162 μs |  13.6719 |   6.8359 |      172256 B |
| BatchInsert10                     |    78.6398 μs |    17.4118 μs |   0.9544 μs |   5.4932 |   5.3711 |      115880 B |
| BatchInsert100                    |   759.3898 μs |   255.1726 μs |  13.9869 μs |   8.7891 |   3.9063 |      743265 B |
| BatchMixedReadWrite               |    87.7623 μs |    54.7534 μs |   3.0012 μs |   9.8877 |   4.8828 |      124808 B |
| BatchScalar                       |    57.4098 μs |    57.5645 μs |   3.1553 μs |   7.8125 |   3.9063 |       98206 B |
| BatchNonQuery                     |    92.7308 μs |    44.1433 μs |   2.4196 μs |  10.4980 |   5.2490 |      132207 B |
| BatchReaderMultiResult            |    57.8170 μs |    39.2263 μs |   2.1501 μs |   7.5073 |   3.7231 |       94880 B |
| BatchTransactionControl           |    36.3012 μs |    21.7082 μs |   1.1899 μs |   4.7607 |   2.3804 |       59752 B |
| ParseMultiStatementBatch          |     0.4917 μs |     0.3748 μs |   0.0205 μs |   0.1974 |        - |        2488 B |
| RowCountInBatch                   |    39.1413 μs |    15.8533 μs |   0.8690 μs |   5.1270 |   2.5635 |       64384 B |
| ConnectionOpen                    |     2.7316 μs |     1.7278 μs |   0.0947 μs |   1.4114 |   0.0725 |       17752 B |
| CreateSchema                      |    21.2215 μs |    20.7192 μs |   1.1357 μs |   3.2959 |   1.0986 |       41684 B |
| InsertSingle                      |    28.5128 μs |     6.7288 μs |   0.3688 μs |   4.0588 |   2.0142 |       51289 B |
| InsertBatch100                    | 1,020.3777 μs |   336.7957 μs |  18.4609 μs | 109.3750 |  54.6875 |     1392469 B |
| InsertBatch100Parallel            | 1,600.5263 μs |    85.4502 μs |   4.6838 μs | 210.9375 | 160.1563 |     3199931 B |
| SelectByPk                        |    41.7729 μs |     7.8844 μs |   0.4322 μs |   5.8594 |   2.9297 |       74080 B |
| SelectJoin                        |   105.1139 μs |    54.1292 μs |   2.9670 μs |  11.7188 |   5.8594 |      148088 B |
| UpdateByPk                        |    72.4532 μs |    52.3476 μs |   2.8693 μs |   8.5449 |   4.2725 |      107360 B |
| DeleteByPk                        |    62.8268 μs |    39.6353 μs |   2.1725 μs |   7.4463 |   3.6621 |       93544 B |
| RowCountAfterInsert               |    23.6249 μs |    10.8515 μs |   0.5948 μs |   3.4485 |   1.7090 |       43580 B |
| RowCountAfterUpdate               |    52.1187 μs |    30.9759 μs |   1.6979 μs |   6.1035 |   3.0518 |       76864 B |
| RowCountAfterSelect               |    45.7431 μs |    14.7074 μs |   0.8062 μs |   6.5308 |   3.2349 |       82571 B |
| ExecutionPlan                     |    50.9300 μs |    27.0513 μs |   1.4828 μs |   6.9580 |   3.4790 |       87720 B |
| ExecutionPlanSelect               |    49.6314 μs |    11.8132 μs |   0.6475 μs |   6.9580 |   3.4790 |       87722 B |
| ExecutionPlanJoin                 |   105.0836 μs |    91.8439 μs |   5.0343 μs |  11.3525 |   5.6152 |      143191 B |
| ExecutionPlanDml                  |    27.9470 μs |    13.3835 μs |   0.7336 μs |   3.9978 |   1.9836 |       50302 B |
| DebugTraceSelect                  |    40.6440 μs |     8.9943 μs |   0.4930 μs |   5.8594 |   2.9297 |       74198 B |
| DebugTraceBatch                   |    33.0349 μs |    16.3679 μs |   0.8972 μs |   4.5166 |   2.2583 |       57181 B |
| DebugTraceJson                    |     0.3075 μs |     0.2501 μs |   0.0137 μs |   0.0367 |        - |         464 B |
| LastExecutionPlansHistory         |    56.6123 μs |    16.5055 μs |   0.9047 μs |   7.5684 |   3.7842 |       95443 B |
| Upsert                            |    60.6689 μs |    32.9590 μs |   1.8066 μs |   7.5684 |   3.7842 |       95304 B |
| StringAggregate                   |    70.6528 μs |    48.7891 μs |   2.6743 μs |   8.1787 |   4.0283 |      102744 B |
| DateScalar                        |     4.7723 μs |     4.8931 μs |   0.2682 μs |   1.7166 |   0.0839 |       21616 B |
| StringAggregateOrdered            |   117.3050 μs |   215.8307 μs |  11.8304 μs |   9.7656 |   4.8828 |      125105 B |
| StringAggregateDistinct           |   114.6074 μs |    67.6983 μs |   3.7108 μs |   9.8877 |   4.8828 |      125568 B |
| StringAggregateCustomSeparator    |    93.7583 μs |    62.9748 μs |   3.4519 μs |   8.6670 |   4.2725 |      109872 B |
| StringAggregateLargeGroup         | 1,182.1215 μs | 2,519.9332 μs | 138.1260 μs |  68.3594 |  33.2031 |      871477 B |
| ParseStringAggregateWithinGroup   |     0.4379 μs |     0.4886 μs |   0.0268 μs |   0.0911 |        - |        1144 B |
| JsonScalarRead                    |     9.9143 μs |     4.4736 μs |   0.2452 μs |   1.8311 |   0.0916 |       23056 B |
| JsonPathRead                      |    11.0444 μs |    17.2971 μs |   0.9481 μs |   1.8616 |   0.0916 |       23496 B |
| ParseJsonExtract                  |     0.3127 μs |     0.2505 μs |   0.0137 μs |   0.0634 |        - |         800 B |
| JsonInsertCast                    |    11.5693 μs |     8.3420 μs |   0.4573 μs |   1.8463 |   0.0916 |       23176 B |
| TempTableCreateAndUse             |    32.6325 μs |     5.8347 μs |   0.3198 μs |   3.1738 |   1.5869 |       39824 B |
| TempTableCrossConnectionIsolation |    33.2397 μs |    27.3898 μs |   1.5013 μs |   3.9673 |   1.9531 |       50224 B |
| ResetVolatileData                 |     5.0861 μs |     5.0729 μs |   0.2781 μs |   1.4114 |   0.0687 |       17753 B |
| ResetAllVolatileData              |     5.0687 μs |     5.5412 μs |   0.3037 μs |   1.4191 |   0.0763 |       17808 B |
| ConnectionReopenAfterClose        |     5.4702 μs |    12.2445 μs |   0.6712 μs |   1.4114 |   0.0687 |       17800 B |
| FluentSchemaBuild                 |     0.0451 μs |     0.0677 μs |   0.0037 μs |   0.0172 |        - |         216 B |
| FluentSeed100                     |     5.8403 μs |    11.5468 μs |   0.6329 μs |   0.6332 |   0.0153 |        8040 B |
| FluentSeed1000                    |    58.7959 μs |   104.7445 μs |   5.7414 μs |   6.3477 |   1.1597 |       80040 B |
| FluentScenarioCompose             |     1.4831 μs |     7.0254 μs |   0.3851 μs |   0.1049 |        - |        1320 B |
| SchemaSnapshotExport              |     6.9360 μs |    17.4706 μs |   0.9576 μs |   1.5335 |   0.0763 |       19288 B |
| SchemaSnapshotToJson              |     9.0551 μs |    10.0848 μs |   0.5528 μs |   1.5869 |   0.0763 |       19920 B |
| SchemaSnapshotLoadJson            |     1.3537 μs |     0.4219 μs |   0.0231 μs |   0.0305 |        - |         400 B |
| SchemaSnapshotApply               |     9.8397 μs |     9.7734 μs |   0.5357 μs |   1.7242 |   0.0916 |       21706 B |
| SchemaSnapshotRoundTrip           |    11.9337 μs |    14.9073 μs |   0.8171 μs |   1.6479 |   0.0763 |       20680 B |
| SchemaSnapshotCompare             |    10.9317 μs |    25.4552 μs |   1.3953 μs |   1.7548 |   0.0916 |       22113 B |
| TemporalCurrentTimestamp          |    10.7315 μs |    23.9607 μs |   1.3134 μs |   1.7090 |   0.0763 |       21616 B |
| TemporalDateAdd                   |    11.8697 μs |    14.9181 μs |   0.8177 μs |   1.8158 |   0.0916 |       22840 B |
| TemporalNowWhere                  |    59.8140 μs |    43.1997 μs |   2.3679 μs |   4.3945 |   2.1973 |       56272 B |
| TemporalNowOrderBy                |   122.0814 μs |   307.1185 μs |  16.8342 μs |   7.3242 |   3.6621 |       92784 B |
| TransactionCommit                 |    60.6018 μs |   126.5127 μs |   6.9346 μs |   4.2114 |   2.0752 |       53504 B |
| TransactionRollback               |    59.8533 μs |    43.4055 μs |   2.3792 μs |   4.2725 |   2.0752 |       53712 B |
| SavepointCreate                   |     8.4609 μs |    33.5120 μs |   1.8369 μs |   1.5564 |   0.0763 |       19568 B |
| RollbackToSavepoint               |    78.8776 μs |    58.3077 μs |   3.1960 μs |   5.6152 |   2.8076 |       70696 B |
| ReleaseSavepoint                  |     8.5787 μs |     7.2175 μs |   0.3956 μs |   1.6632 |   0.0763 |       20888 B |
| NestedSavepointFlow               |   107.3397 μs |   136.9951 μs |   7.5092 μs |   6.9580 |   3.4180 |       87696 B |
| TempTableRollback                 |    60.6451 μs |    50.0227 μs |   2.7419 μs |   4.4556 |   2.1973 |       55968 B |
