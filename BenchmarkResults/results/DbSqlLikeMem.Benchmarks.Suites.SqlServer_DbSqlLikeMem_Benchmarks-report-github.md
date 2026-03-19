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
| CteSimple                         |   228.3016 μs |   298.4093 μs |  16.3568 μs |  11.9629 |   5.8594 |      151975 B |
| WindowRowNumber                   |   295.4622 μs |   252.4969 μs |  13.8402 μs |  16.1133 |   7.8125 |      202977 B |
| WindowLag                         |   283.1844 μs |   167.2746 μs |   9.1689 μs |  16.1133 |   7.8125 |      202649 B |
| SelectExistsPredicate             |   559.0725 μs |   106.4998 μs |   5.8376 μs |  28.3203 |  14.6484 |      367325 B |
| SelectCorrelatedCount             |   672.6070 μs | 1,332.8061 μs |  73.0556 μs |  29.2969 |  15.6250 |      369604 B |
| GroupByHaving                     |   461.5826 μs |   230.5830 μs |  12.6390 μs |  25.8789 |  12.6953 |      330374 B |
| UnionAllProjection                |   470.6734 μs |   738.4754 μs |  40.4783 μs |  15.6250 |   7.8125 |      203367 B |
| DistinctProjection                |   253.2391 μs |   220.7306 μs |  12.0990 μs |  14.6484 |   7.3242 |      187329 B |
| MultiJoinAggregate                |   458.6492 μs |   281.7809 μs |  15.4454 μs |  25.8789 |  12.6953 |      325468 B |
| SelectScalarSubquery              |   536.0917 μs |   561.2352 μs |  30.7632 μs |  25.3906 |   7.8125 |      326075 B |
| SelectInSubquery                  |   503.1462 μs |   117.2260 μs |   6.4256 μs |  28.3203 |  12.6953 |      359709 B |
| CrossApplyProjection              |   597.4826 μs | 1,072.2905 μs |  58.7759 μs |  30.2734 |  14.6484 |      381298 B |
| OuterApplyProjection              |   573.8212 μs |   251.1925 μs |  13.7687 μs |  30.2734 |  14.6484 |      382002 B |
| ParseSimpleSelect                 |     0.2496 μs |     0.1820 μs |   0.0100 μs |   0.0286 |        - |         360 B |
| ParseComplexJoin                  |     0.9511 μs |     0.6116 μs |   0.0335 μs |   0.1736 |        - |        2184 B |
| ParseInsertReturning              |     0.4558 μs |     0.8589 μs |   0.0471 μs |   0.0820 |        - |        1040 B |
| ParseOnConflictDoUpdate           |     0.7094 μs |     1.3632 μs |   0.0747 μs |   0.1287 |        - |        1616 B |
| ParseAutoDialectTopLimitFetch     |     0.3999 μs |     0.0603 μs |   0.0033 μs |   0.0515 |        - |         648 B |
| PivotCount                        |   315.8172 μs |   406.2840 μs |  22.2698 μs |  16.6016 |   8.3008 |      210337 B |
| ReturningInsert                   |   175.1764 μs |   216.4016 μs |  11.8617 μs |  10.7422 |   5.3711 |      135446 B |
| ReturningUpdate                   |   267.3742 μs |    95.7856 μs |   5.2503 μs |  14.6484 |   7.3242 |      187289 B |
| MergeBasic                        |   362.0874 μs |   282.1657 μs |  15.4665 μs |  20.0195 |   0.4883 |      253955 B |
| PartitionPruningSelect            |   757.4562 μs |   650.1463 μs |  35.6367 μs |  42.9688 |  21.4844 |      548744 B |
| InsertBatch10                     |   393.5729 μs |   192.5276 μs |  10.5531 μs |  25.3906 |  12.6953 |      322526 B |
| BatchInsert10                     |   277.2271 μs |   135.7136 μs |   7.4389 μs |  12.2070 |   6.8359 |      205551 B |
| BatchInsert100                    | 1,301.8303 μs |   482.8297 μs |  26.4655 μs |  17.5781 |   5.8594 |      879028 B |
| BatchMixedReadWrite               |   276.9122 μs |    54.9603 μs |   3.0126 μs |  16.1133 |   7.8125 |      206105 B |
| BatchScalar                       |   352.6819 μs |   676.5902 μs |  37.0862 μs |  18.5547 |   9.2773 |      232922 B |
| BatchNonQuery                     |   365.6079 μs |    80.1180 μs |   4.3915 μs |  18.5547 |   9.2773 |      237179 B |
| BatchReaderMultiResult            |   326.3754 μs |   780.8028 μs |  42.7984 μs |  18.0664 |   8.7891 |      229610 B |
| BatchTransactionControl           |   100.9958 μs |   157.4020 μs |   8.6277 μs |   7.2021 |   3.5400 |       91872 B |
| ParseMultiStatementBatch          |     0.8444 μs |     1.2329 μs |   0.0676 μs |   0.1965 |        - |        2488 B |
| RowCountInBatch                   |   194.8579 μs |   210.0631 μs |  11.5143 μs |  12.4512 |   6.1035 |      156863 B |
| ConnectionOpen                    |     5.0957 μs |     2.5287 μs |   0.1386 μs |   1.3275 |   0.0610 |       16744 B |
| CreateSchema                      |    90.2782 μs |    57.9458 μs |   3.1762 μs |   6.4697 |   2.0752 |       82368 B |
| InsertSingle                      |   181.2948 μs |    69.2993 μs |   3.7985 μs |  10.7422 |   5.3711 |      136646 B |
| InsertBatch100                    | 2,601.4047 μs | 1,206.4795 μs |  66.1312 μs | 171.8750 |  85.9375 |     2194317 B |
| InsertBatch100Parallel            | 5,618.1108 μs | 9,422.5886 μs | 516.4839 μs | 250.0000 | 179.6875 |     3923546 B |
| SelectByPk                        |   163.7131 μs |    96.8108 μs |   5.3065 μs |  11.2305 |   5.6152 |      142478 B |
| SelectJoin                        |   353.7138 μs |   163.8214 μs |   8.9796 μs |  20.0195 |   9.7656 |      251195 B |
| UpdateByPk                        |   240.5219 μs |   266.9079 μs |  14.6301 μs |  14.4043 |   7.0801 |      182582 B |
| DeleteByPk                        |   276.3944 μs |    85.2555 μs |   4.6731 μs |  15.1367 |   7.3242 |      191609 B |
| RowCountAfterInsert               |    73.4390 μs |    43.1121 μs |   2.3631 μs |   5.4932 |   2.6855 |       69640 B |
| RowCountAfterUpdate               |   162.9930 μs |   381.5597 μs |  20.9146 μs |   8.5449 |   4.1504 |      109751 B |
| RowCountAfterSelect               |   184.8323 μs |    48.5406 μs |   2.6607 μs |  12.4512 |   6.1035 |      156378 B |
| ExecutionPlan                     |   197.2475 μs |   382.9612 μs |  20.9914 μs |  11.2305 |   5.6152 |      142495 B |
| ExecutionPlanSelect               |   168.2278 μs |    70.8022 μs |   3.8809 μs |  11.2305 |   5.6152 |      142485 B |
| ExecutionPlanJoin                 |   315.0523 μs |   157.1835 μs |   8.6158 μs |  16.6016 |   8.3008 |      212716 B |
| ExecutionPlanDml                  |    79.7613 μs |    70.7143 μs |   3.8761 μs |   5.4932 |   2.6855 |       69653 B |
| DebugTraceSelect                  |   175.1909 μs |    49.4484 μs |   2.7104 μs |  11.2305 |   5.6152 |      142592 B |
| DebugTraceBatch                   |    97.1343 μs |    28.0087 μs |   1.5353 μs |   7.0801 |   3.5400 |       89326 B |
| DebugTraceJson                    |     0.5336 μs |     0.3451 μs |   0.0189 μs |   0.0372 |        - |         472 B |
| LastExecutionPlansHistory         |   272.1379 μs |   276.0107 μs |  15.1291 μs |  16.6016 |   8.3008 |      209407 B |
| Upsert                            |   460.3157 μs |   717.6430 μs |  39.3364 μs |  19.5313 |   0.9766 |      252070 B |
| StringAggregate                   |   258.9864 μs |   446.2825 μs |  24.4622 μs |  14.6484 |   7.3242 |      183928 B |
| DateScalar                        |    64.6073 μs |    83.0613 μs |   4.5529 μs |   5.8594 |   0.3662 |       75003 B |
| StringAggregateOrdered            |   349.7435 μs |   244.2982 μs |  13.3908 μs |  18.0664 |   8.7891 |      232442 B |
| StringAggregateDistinct           |   362.8348 μs |   293.5148 μs |  16.0885 μs |  19.5313 |   9.7656 |      249675 B |
| StringAggregateCustomSeparator    |   295.7742 μs |   294.0473 μs |  16.1177 μs |  16.1133 |   7.8125 |      202429 B |
| StringAggregateLargeGroup         | 1,496.3160 μs | 1,044.4029 μs |  57.2472 μs |  95.7031 |  46.8750 |     1219275 B |
| ParseStringAggregateWithinGroup   |     0.5010 μs |     0.1423 μs |   0.0078 μs |   0.0906 |        - |        1144 B |
| SequenceNextValue                 |   189.2550 μs |    74.7423 μs |   4.0969 μs |  13.6719 |   4.3945 |      172447 B |
| JsonScalarRead                    |    71.8858 μs |     6.4832 μs |   0.3554 μs |   6.3477 |   0.4883 |       80668 B |
| JsonPathRead                      |    77.5464 μs |   116.4798 μs |   6.3846 μs |   6.4697 |   0.4883 |       81308 B |
| ParseJsonExtract                  |     0.3692 μs |     0.0701 μs |   0.0038 μs |   0.0634 |        - |         800 B |
| JsonInsertCast                    |    74.2329 μs |    74.8790 μs |   4.1044 μs |   6.3477 |   0.4883 |       80732 B |
| TempTableCreateAndUse             |   118.7748 μs |   105.0805 μs |   5.7598 μs |   8.0566 |   4.0283 |      102148 B |
| TempTableCrossConnectionIsolation |    34.8271 μs |    48.7662 μs |   2.6730 μs |   4.3335 |   2.1362 |       54416 B |
| ResetVolatileData                 |     4.5517 μs |     4.1904 μs |   0.2297 μs |   1.3275 |   0.0610 |       16745 B |
| ResetAllVolatileData              |     5.7127 μs |     5.8467 μs |   0.3205 μs |   1.3351 |   0.0610 |       16800 B |
| ConnectionReopenAfterClose        |     4.8709 μs |     4.0100 μs |   0.2198 μs |   1.3351 |   0.0610 |       16792 B |
| FluentSchemaBuild                 |     0.0455 μs |     0.0967 μs |   0.0053 μs |   0.0172 |        - |         216 B |
| FluentSeed100                     |     5.1201 μs |     1.8157 μs |   0.0995 μs |   0.6332 |   0.0153 |        8040 B |
| FluentSeed1000                    |    50.4383 μs |    25.0587 μs |   1.3735 μs |   6.3477 |   1.1597 |       80040 B |
| FluentScenarioCompose             |     1.1456 μs |     1.0132 μs |   0.0555 μs |   0.1049 |        - |        1320 B |
| SchemaSnapshotExport              |     6.1177 μs |    14.1952 μs |   0.7781 μs |   1.4496 |   0.0687 |       18280 B |
| SchemaSnapshotToJson              |     7.6320 μs |     4.8929 μs |   0.2682 μs |   1.4954 |   0.0610 |       18920 B |
| SchemaSnapshotLoadJson            |     1.2309 μs |     0.2506 μs |   0.0137 μs |   0.0324 |        - |         408 B |
| SchemaSnapshotApply               |     8.0962 μs |     4.3785 μs |   0.2400 μs |   1.6327 |   0.0763 |       20595 B |
| SchemaSnapshotRoundTrip           |    11.1201 μs |    17.0166 μs |   0.9327 μs |   1.5717 |   0.0763 |       19808 B |
| SchemaSnapshotCompare             |    10.4696 μs |    17.7105 μs |   0.9708 μs |   1.6785 |   0.0763 |       21120 B |
| TemporalCurrentTimestamp          |    63.8903 μs |     5.5306 μs |   0.3032 μs |   6.2256 |   0.4883 |       78795 B |
| TemporalDateAdd                   |    90.1734 μs |    25.6971 μs |   1.4085 μs |   6.7139 |   0.4883 |       84964 B |
| TemporalNowWhere                  |   169.4890 μs |   256.9915 μs |  14.0866 μs |  10.9863 |   5.3711 |      140334 B |
| TemporalNowOrderBy                |   213.8571 μs |   188.5798 μs |  10.3367 μs |  13.1836 |   6.3477 |      166144 B |
| TransactionCommit                 |   181.7085 μs |   475.4682 μs |  26.0620 μs |  10.7422 |   5.3711 |      136990 B |
| TransactionRollback               |   176.9643 μs |   168.8834 μs |   9.2571 μs |  10.7422 |   5.3711 |      135342 B |
| SavepointCreate                   | 1,466.6299 μs | 4,136.9398 μs | 226.7596 μs |   1.9531 |        - |       45117 B |
| RollbackToSavepoint               | 2,099.0556 μs | 1,432.4936 μs |  78.5198 μs |   7.8125 |   1.9531 |      104062 B |
| ReleaseSavepoint                  | 1,289.7682 μs | 1,860.2132 μs | 101.9646 μs |   3.9063 |        - |       49343 B |
| NestedSavepointFlow               | 1,666.2679 μs | 3,750.3385 μs | 205.5687 μs |   7.8125 |   1.9531 |      104070 B |
| TempTableRollback                 | 1,414.1065 μs | 2,543.8710 μs | 139.4382 μs |   3.9063 |   1.9531 |       71313 B |
