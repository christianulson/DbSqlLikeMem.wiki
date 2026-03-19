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
| CteSimple                         |    63.9815 μs |    18.0386 μs |   0.9888 μs |   8.1787 |   4.0894 |      102756 B |
| WindowRowNumber                   |   109.0745 μs |    44.3514 μs |   2.4310 μs |  12.3291 |   6.1035 |      155150 B |
| WindowLag                         |   105.4363 μs |    68.4394 μs |   3.7514 μs |  12.3291 |   6.1035 |      154990 B |
| SelectExistsPredicate             |   195.0797 μs |     0.2221 μs |   0.0122 μs |  22.4609 |  11.9629 |      282914 B |
| SelectCorrelatedCount             |   210.6612 μs |    68.7293 μs |   3.7673 μs |  22.7051 |  12.2070 |      287215 B |
| GroupByHaving                     |   192.5951 μs |   264.5620 μs |  14.5015 μs |  20.9961 |  10.4980 |      263506 B |
| UnionAllProjection                |   198.4601 μs |   241.4583 μs |  13.2351 μs |  12.2070 |   6.1035 |      154360 B |
| DistinctProjection                |    86.5814 μs |    32.8617 μs |   1.8013 μs |  10.9863 |   5.3711 |      138678 B |
| MultiJoinAggregate                |   173.5883 μs |   114.4558 μs |   6.2737 μs |  20.5078 |  10.2539 |      257917 B |
| SelectScalarSubquery              |   166.9475 μs |    79.5449 μs |   4.3601 μs |  19.2871 |   9.0332 |      242304 B |
| SelectInSubquery                  |   192.4485 μs |   138.2033 μs |   7.5754 μs |  18.0664 |   3.9063 |      257239 B |
| CrossApplyProjection              |   197.4931 μs |    20.4742 μs |   1.1223 μs |  23.4375 |  11.7188 |      294929 B |
| OuterApplyProjection              |   204.6294 μs |   180.7706 μs |   9.9086 μs |  23.4375 |  11.7188 |      295841 B |
| ParseSimpleSelect                 |     0.1229 μs |     0.1071 μs |   0.0059 μs |   0.0286 |        - |         360 B |
| ParseComplexJoin                  |     0.4375 μs |     0.1414 μs |   0.0077 μs |   0.1740 |        - |        2184 B |
| ParseInsertReturning              |     0.2436 μs |     0.1822 μs |   0.0100 μs |   0.0825 |        - |        1040 B |
| ParseOnConflictDoUpdate           |     0.3741 μs |     0.4687 μs |   0.0257 μs |   0.1287 |        - |        1616 B |
| ParseAutoDialectTopLimitFetch     |     0.2054 μs |     0.1333 μs |   0.0073 μs |   0.0515 |        - |         648 B |
| PivotCount                        |   107.8719 μs |    78.8667 μs |   4.3229 μs |  11.7188 |   5.8594 |      148166 B |
| ReturningInsert                   |    42.7433 μs |    26.8357 μs |   1.4710 μs |   6.1646 |   3.0518 |       77683 B |
| ReturningUpdate                   |    88.9498 μs |    65.4954 μs |   3.5900 μs |   9.7656 |   4.8828 |      123269 B |
| MergeBasic                        |    65.6017 μs |    39.8521 μs |   2.1844 μs |   8.7891 |   4.3945 |      110828 B |
| PartitionPruningSelect            |   338.5902 μs |   254.7369 μs |  13.9630 μs |  39.0625 |  19.5313 |      495451 B |
| InsertBatch10                     |   159.5981 μs |    72.2294 μs |   3.9591 μs |  21.2402 |  10.4980 |      267211 B |
| BatchInsert10                     |    99.7427 μs |    28.0565 μs |   1.5379 μs |   7.0801 |   6.9580 |      149932 B |
| BatchInsert100                    |   765.4134 μs |   350.8071 μs |  19.2289 μs |  11.7188 |   2.9297 |      845009 B |
| BatchMixedReadWrite               |    96.7263 μs |    14.9601 μs |   0.8200 μs |  11.7188 |   5.8594 |      147054 B |
| BatchScalar                       |    99.6645 μs |   359.6795 μs |  19.7152 μs |  10.7422 |   5.3711 |      134981 B |
| BatchNonQuery                     |   154.8060 μs |    32.0316 μs |   1.7558 μs |  14.1602 |   7.0801 |      178551 B |
| BatchReaderMultiResult            |    93.6792 μs |   345.4763 μs |  18.9367 μs |  10.3760 |   5.1270 |      131669 B |
| BatchTransactionControl           |    39.1549 μs |    48.4447 μs |   2.6554 μs |   5.7373 |   2.8687 |       71984 B |
| ParseMultiStatementBatch          |     0.4434 μs |     0.1481 μs |   0.0081 μs |   0.1979 |   0.0005 |        2488 B |
| RowCountInBatch                   |    58.6063 μs |    28.3424 μs |   1.5535 μs |   7.8125 |   3.9063 |       98188 B |
| ConnectionOpen                    |     3.0054 μs |     9.9121 μs |   0.5433 μs |   1.3313 |   0.0648 |       16736 B |
| CreateSchema                      |    24.6927 μs |    26.6769 μs |   1.4622 μs |   3.2959 |   1.0986 |       41440 B |
| InsertSingle                      |    72.5935 μs |    49.1316 μs |   2.6931 μs |   6.1035 |   3.0518 |       77683 B |
| InsertBatch100                    | 1,818.7056 μs | 1,925.8565 μs | 105.5627 μs | 171.8750 |  85.9375 |     2163699 B |
| InsertBatch100Parallel            | 2,729.0874 μs | 2,942.4862 μs | 161.2876 μs | 261.7188 | 207.0313 |     3892069 B |
| SelectByPk                        |    66.1441 μs |    23.5723 μs |   1.2921 μs |   6.5918 |   3.2959 |       83035 B |
| SelectJoin                        |   174.9941 μs |   125.6303 μs |   6.8862 μs |  13.6719 |   6.8359 |      172895 B |
| UpdateByPk                        |   121.1997 μs |    71.9759 μs |   3.9452 μs |   9.7656 |   4.8828 |      123269 B |
| DeleteByPk                        |   143.7114 μs |    42.7107 μs |   2.3411 μs |  10.4980 |   5.1270 |      132878 B |
| RowCountAfterInsert               |    34.9430 μs |    23.0639 μs |   1.2642 μs |   3.9063 |   1.9531 |       49472 B |
| RowCountAfterUpdate               |    92.2284 μs |    27.0624 μs |   1.4834 μs |   7.0801 |   3.5400 |       89704 B |
| RowCountAfterSelect               |    91.5583 μs |    52.4120 μs |   2.8729 μs |   7.6904 |   3.8452 |       97170 B |
| ExecutionPlan                     |    69.6561 μs |    27.8298 μs |   1.5254 μs |   6.5918 |   3.2959 |       83045 B |
| ExecutionPlanSelect               |    43.7812 μs |    22.2907 μs |   1.2218 μs |   6.5918 |   3.2959 |       83045 B |
| ExecutionPlanJoin                 |    86.5939 μs |    23.8753 μs |   1.3087 μs |  10.6201 |   5.2490 |      133962 B |
| ExecutionPlanDml                  |    25.6868 μs |    11.1369 μs |   0.6105 μs |   3.9368 |   1.9531 |       49478 B |
| DebugTraceSelect                  |    46.2530 μs |    30.6882 μs |   1.6821 μs |   6.5918 |   3.2959 |       83154 B |
| DebugTraceBatch                   |    44.3471 μs |   177.7526 μs |   9.7432 μs |   5.4932 |   2.7466 |       69438 B |
| DebugTraceJson                    |     0.2732 μs |     0.0643 μs |   0.0035 μs |   0.0386 |        - |         488 B |
| LastExecutionPlansHistory         |    65.9161 μs |    28.9849 μs |   1.5888 μs |   8.7891 |   4.3945 |      111177 B |
| Upsert                            |    65.3643 μs |    29.2486 μs |   1.6032 μs |   8.7891 |   4.3945 |      110828 B |
| StringAggregate                   |    91.4067 μs |   130.9179 μs |   7.1761 μs |  10.2539 |   5.1270 |      128725 B |
| DateScalar                        |    18.2883 μs |    45.4391 μs |   2.4907 μs |   3.2959 |   0.2136 |       41514 B |
| StringAggregateOrdered            |   103.1419 μs |   130.2393 μs |   7.1389 μs |  10.8643 |   5.3711 |      137285 B |
| StringAggregateDistinct           |   112.8773 μs |   512.0714 μs |  28.0684 μs |  12.3291 |   6.1035 |      154990 B |
| StringAggregateCustomSeparator    |    76.1191 μs |    31.8366 μs |   1.7451 μs |   9.0332 |   4.5166 |      114381 B |
| StringAggregateLargeGroup         |   736.9005 μs |   539.9793 μs |  29.5981 μs |  90.8203 |  44.9219 |     1150276 B |
| ParseStringAggregateWithinGroup   |     0.4203 μs |     0.2331 μs |   0.0128 μs |   0.0911 |        - |        1144 B |
| SequenceNextValue                 |    27.4334 μs |    14.5299 μs |   0.7964 μs |   4.5776 |   2.2888 |       57602 B |
| JsonScalarRead                    |    20.8713 μs |     2.2405 μs |   0.1228 μs |   3.6621 |   0.2136 |       46050 B |
| JsonPathRead                      |    31.4909 μs |    21.4208 μs |   1.1741 μs |   4.1199 |   0.2747 |       51754 B |
| ParseJsonExtract                  |     0.1996 μs |     0.1694 μs |   0.0093 μs |   0.0637 |        - |         800 B |
| JsonInsertCast                    |    22.2819 μs |     4.3157 μs |   0.2366 μs |   3.6926 |   0.2441 |       46442 B |
| TempTableCreateAndUse             |    36.2863 μs |     9.6227 μs |   0.5275 μs |   5.1880 |   2.5635 |       65499 B |
| TempTableCrossConnectionIsolation |    19.2864 μs |    10.5977 μs |   0.5809 μs |   4.3335 |   2.1667 |       54688 B |
| ResetVolatileData                 |     2.3655 μs |     1.0912 μs |   0.0598 μs |   1.3313 |   0.0648 |       16737 B |
| ResetAllVolatileData              |     2.5004 μs |     1.3207 μs |   0.0724 μs |   1.3351 |   0.0648 |       16792 B |
| ConnectionReopenAfterClose        |     2.3684 μs |     1.3706 μs |   0.0751 μs |   1.3351 |   0.0648 |       16784 B |
| FluentSchemaBuild                 |     0.0211 μs |     0.0179 μs |   0.0010 μs |   0.0172 |        - |         216 B |
| FluentSeed100                     |     2.5974 μs |     2.1660 μs |   0.1187 μs |   0.6371 |   0.0153 |        8040 B |
| FluentSeed1000                    |    30.3035 μs |   163.5540 μs |   8.9649 μs |   6.3477 |   1.1597 |       80040 B |
| FluentScenarioCompose             |     0.7134 μs |     3.5226 μs |   0.1931 μs |   0.1049 |        - |        1320 B |
| SchemaSnapshotExport              |     2.9427 μs |     0.4261 μs |   0.0234 μs |   1.4534 |   0.0725 |       18272 B |
| SchemaSnapshotToJson              |     4.1529 μs |    15.2605 μs |   0.8365 μs |   1.5030 |   0.0687 |       18912 B |
| SchemaSnapshotLoadJson            |     0.6715 μs |     0.1957 μs |   0.0107 μs |   0.0343 |        - |         432 B |
| SchemaSnapshotApply               |     4.1050 μs |     2.8368 μs |   0.1555 μs |   1.6403 |   0.0839 |       20587 B |
| SchemaSnapshotRoundTrip           |     4.6573 μs |     4.4316 μs |   0.2429 μs |   1.5717 |   0.0763 |       19800 B |
| SchemaSnapshotCompare             |     5.1058 μs |     3.2699 μs |   0.1792 μs |   1.6785 |   0.0839 |       21112 B |
| TemporalCurrentTimestamp          |    13.6194 μs |     1.3565 μs |   0.0744 μs |   3.2959 |   0.2136 |       41514 B |
| TemporalDateAdd                   |   664.6967 μs |   387.7779 μs |  21.2554 μs |   3.9063 |        - |       69130 B |
| TemporalNowWhere                  |    49.5163 μs |    12.6560 μs |   0.6937 μs |   6.5918 |   3.2959 |       83347 B |
| TemporalNowOrderBy                |    57.4497 μs |    45.2117 μs |   2.4782 μs |   8.6670 |   4.2725 |      108812 B |
| TransactionCommit                 |    44.4806 μs |     9.0649 μs |   0.4969 μs |   6.3477 |   3.1738 |       79883 B |
| TransactionRollback               |    41.3389 μs |    16.6560 μs |   0.9130 μs |   6.2256 |   3.1128 |       78235 B |
| SavepointCreate                   |     3.0941 μs |     2.3674 μs |   0.1298 μs |   1.4725 |   0.0725 |       18520 B |
| RollbackToSavepoint               |    59.6312 μs |    20.9433 μs |   1.1480 μs |   8.1787 |   4.0283 |      103385 B |
| ReleaseSavepoint                  |     3.7385 μs |     0.4714 μs |   0.0258 μs |   1.5793 |   0.0763 |       19840 B |
| NestedSavepointFlow               |    77.4639 μs |    48.5317 μs |   2.6602 μs |  10.1318 |   5.0049 |      127771 B |
| TempTableRollback                 |    44.8119 μs |    27.9487 μs |   1.5320 μs |   6.8359 |   3.4180 |       86088 B |
