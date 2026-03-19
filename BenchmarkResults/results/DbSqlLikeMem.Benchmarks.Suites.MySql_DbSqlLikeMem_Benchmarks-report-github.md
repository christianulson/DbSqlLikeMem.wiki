```

BenchmarkDotNet v0.15.8, Windows 11 (10.0.26200.8037/25H2/2025Update/HudsonValley2)
Intel Core Ultra 9 285H 2.90GHz, 1 CPU, 16 logical and 16 physical cores
.NET SDK 10.0.201
  [Host] : .NET 8.0.25 (8.0.25, 8.0.2526.11203), X64 RyuJIT x86-64-v3

Job=InProcess-PreProvisioned  Toolchain=InProcessNoEmitToolchain  IterationCount=3  
LaunchCount=1  RunStrategy=Throughput  WarmupCount=1  

```
| Method                            | Mean [μs]     | Error [μs]     | StdDev [μs] | Gen0     | Gen1     | Allocated [B] |
|---------------------------------- |--------------:|---------------:|------------:|---------:|---------:|--------------:|
| CteSimple                         |   102.2242 μs |      5.2778 μs |   0.2893 μs |   8.0566 |   4.0283 |      101428 B |
| WindowRowNumber                   |   125.2939 μs |    322.0229 μs |  17.6512 μs |  12.2070 |   6.1035 |      153286 B |
| WindowLag                         |   177.7447 μs |     31.5388 μs |   1.7287 μs |  11.9629 |   5.8594 |      153102 B |
| SelectExistsPredicate             |   308.1599 μs |    211.1605 μs |  11.5744 μs |  20.9961 |   2.9297 |      283392 B |
| SelectCorrelatedCount             |   357.8919 μs |    309.2179 μs |  16.9493 μs |  22.4609 |  12.2070 |      283761 B |
| GroupByHaving                     |   286.6127 μs |    432.1897 μs |  23.6898 μs |  20.5078 |  10.2539 |      259971 B |
| UnionAllProjection                |   224.3218 μs |    246.6772 μs |  13.5212 μs |  12.2070 |   6.1035 |      152787 B |
| DistinctProjection                |   131.7812 μs |     41.2252 μs |   2.2597 μs |  10.7422 |   5.3711 |      136909 B |
| MultiJoinAggregate                |   246.6182 μs |     92.7178 μs |   5.0822 μs |  20.0195 |   9.7656 |      254366 B |
| SelectScalarSubquery              |   361.9311 μs |    472.0387 μs |  25.8740 μs |  18.5547 |   6.3477 |      238989 B |
| SelectInSubquery                  |   285.1649 μs |     57.7362 μs |   3.1647 μs |  19.5313 |   5.8594 |      249263 B |
| CrossApplyProjection              |   323.4434 μs |    363.1676 μs |  19.9064 μs |  22.9492 |  11.2305 |      291374 B |
| OuterApplyProjection              |   298.5420 μs |     94.2678 μs |   5.1671 μs |  22.9492 |  11.2305 |      292289 B |
| ParseSimpleSelect                 |     0.1951 μs |      0.2286 μs |   0.0125 μs |   0.0286 |        - |         360 B |
| ParseComplexJoin                  |     0.6071 μs |      0.1628 μs |   0.0089 μs |   0.1736 |        - |        2184 B |
| ParseInsertReturning              |     0.3376 μs |      0.1413 μs |   0.0077 μs |   0.0825 |        - |        1040 B |
| ParseOnConflictDoUpdate           |     0.5301 μs |      0.3325 μs |   0.0182 μs |   0.1287 |        - |        1616 B |
| ParseAutoDialectTopLimitFetch     |     0.3205 μs |      0.1279 μs |   0.0070 μs |   0.0515 |        - |         648 B |
| PivotCount                        |   170.7326 μs |     42.8360 μs |   2.3480 μs |  11.4746 |   5.6152 |      146452 B |
| ReturningInsert                   |    74.3612 μs |     28.1333 μs |   1.5421 μs |   5.9814 |   2.9297 |       76534 B |
| ReturningUpdate                   |   135.9716 μs |     89.5088 μs |   4.9063 μs |   9.5215 |   4.6387 |      121868 B |
| MergeBasic                        |   100.6511 μs |     54.4424 μs |   2.9842 μs |   8.5449 |   4.2725 |      108242 B |
| PartitionPruningSelect            |   503.2893 μs |    174.3576 μs |   9.5571 μs |  38.5742 |  19.0430 |      489094 B |
| InsertBatch10                     |   256.7161 μs |    618.0098 μs |  33.8752 μs |  20.9961 |  10.4980 |      263744 B |
| BatchInsert10                     |   150.6901 μs |      7.1457 μs |   0.3917 μs |   7.0801 |   6.8359 |      148266 B |
| BatchInsert100                    |   971.9689 μs |    141.4685 μs |   7.7544 μs |  17.5781 |   5.8594 |      837591 B |
| BatchMixedReadWrite               |   154.1038 μs |     51.9030 μs |   2.8450 μs |  11.4746 |   5.6152 |      145414 B |
| BatchScalar                       |   135.4677 μs |    100.9588 μs |   5.5339 μs |  10.4980 |   5.1270 |      133220 B |
| BatchNonQuery                     |   202.6126 μs |     64.7414 μs |   3.5487 μs |  13.9160 |   6.8359 |      176719 B |
| BatchReaderMultiResult            |   131.0095 μs |     40.4386 μs |   2.2166 μs |  10.2539 |   5.1270 |      129907 B |
| BatchTransactionControl           |    56.5097 μs |      8.2124 μs |   0.4501 μs |   5.6152 |   2.8076 |       70920 B |
| ParseMultiStatementBatch          |     0.6748 μs |      0.4655 μs |   0.0255 μs |   0.1974 |        - |        2488 B |
| RowCountInBatch                   |   102.2443 μs |    160.6242 μs |   8.8044 μs |   7.6904 |   3.7842 |       96780 B |
| ConnectionOpen                    |     3.5956 μs |      4.0317 μs |   0.2210 μs |   1.3313 |   0.0648 |       16728 B |
| CreateSchema                      |    23.8738 μs |      3.6247 μs |   0.1987 μs |   3.2043 |   1.0681 |       40268 B |
| InsertSingle                      |    73.2378 μs |      8.9696 μs |   0.4917 μs |   5.9814 |   2.9297 |       76539 B |
| InsertBatch100                    | 1,859.4905 μs |    380.7038 μs |  20.8677 μs | 169.9219 |  83.9844 |     2135777 B |
| InsertBatch100Parallel            | 3,620.6516 μs | 15,740.7601 μs | 862.8042 μs | 253.9063 | 214.8438 |     3863315 B |
| SelectByPk                        |    82.3220 μs |    124.4361 μs |   6.8208 μs |   6.4697 |   3.1738 |       81889 B |
| SelectJoin                        |   205.9017 μs |    466.3576 μs |  25.5626 μs |  13.1836 |   6.3477 |      170331 B |
| UpdateByPk                        |   199.0432 μs |    235.2884 μs |  12.8969 μs |   9.5215 |   4.6387 |      121867 B |
| DeleteByPk                        |   129.3010 μs |    593.5342 μs |  32.5336 μs |  10.2539 |   5.1270 |      131272 B |
| RowCountAfterInsert               |    37.2823 μs |      9.8115 μs |   0.5378 μs |   3.8452 |   1.8921 |       48669 B |
| RowCountAfterUpdate               |    93.5857 μs |    151.9773 μs |   8.3304 μs |   6.9580 |   3.4180 |       88649 B |
| RowCountAfterSelect               |    85.8280 μs |     33.2855 μs |   1.8245 μs |   7.5684 |   3.7842 |       95792 B |
| ExecutionPlan                     |    84.1310 μs |      9.3088 μs |   0.5102 μs |   6.4697 |   3.1738 |       81891 B |
| ExecutionPlanSelect               |    83.2375 μs |    102.9184 μs |   5.6413 μs |   6.4697 |   3.1738 |       81891 B |
| ExecutionPlanJoin                 |   167.4687 μs |     67.9664 μs |   3.7255 μs |  10.4980 |   5.1270 |      131691 B |
| ExecutionPlanDml                  |    44.0244 μs |     15.9932 μs |   0.8766 μs |   3.8452 |   1.8921 |       48678 B |
| DebugTraceSelect                  |    66.7200 μs |    102.4195 μs |   5.6140 μs |   6.4697 |   3.1738 |       82010 B |
| DebugTraceBatch                   |    60.7983 μs |     71.7564 μs |   3.9332 μs |   5.4321 |   2.6855 |       68374 B |
| DebugTraceJson                    |     0.4627 μs |      0.5220 μs |   0.0286 μs |   0.0362 |        - |         464 B |
| LastExecutionPlansHistory         |    68.3858 μs |     47.3134 μs |   2.5934 μs |   8.6670 |   4.2725 |      109689 B |
| Upsert                            |   104.1260 μs |    154.4427 μs |   8.4655 μs |   8.5449 |   4.1504 |      108252 B |
| StringAggregate                   |   136.0806 μs |    119.3298 μs |   6.5409 μs |   9.7656 |   4.8828 |      125275 B |
| DateScalar                        |    22.0272 μs |     56.0574 μs |   3.0727 μs |   3.3569 |   0.2136 |       42274 B |
| StringAggregateOrdered            |   273.7948 μs |    232.4120 μs |  12.7393 μs |  10.2539 |   4.8828 |      133862 B |
| StringAggregateDistinct           |   276.7396 μs |    421.3610 μs |  23.0962 μs |  11.9629 |   5.8594 |      151422 B |
| StringAggregateCustomSeparator    |   155.8446 μs |    297.8625 μs |  16.3268 μs |   8.7891 |   4.3945 |      111235 B |
| StringAggregateLargeGroup         | 1,294.8474 μs |    205.6913 μs |  11.2746 μs |  89.8438 |  44.9219 |     1134206 B |
| ParseStringAggregateWithinGroup   |     0.6361 μs |      0.7047 μs |   0.0386 μs |   0.0906 |        - |        1144 B |
| JsonScalarRead                    |    44.3232 μs |     54.5750 μs |   2.9914 μs |   3.7842 |   0.2441 |       47682 B |
| JsonPathRead                      |    49.0273 μs |    119.6937 μs |   6.5608 μs |   3.8452 |   0.2441 |       48346 B |
| ParseJsonExtract                  |     0.3273 μs |      1.0264 μs |   0.0563 μs |   0.0634 |        - |         800 B |
| JsonInsertCast                    |    44.1156 μs |     31.5155 μs |   1.7275 μs |   3.7231 |   0.2441 |       47298 B |
| TempTableCreateAndUse             |    55.8573 μs |     24.6459 μs |   1.3509 μs |   5.1270 |   2.5635 |       64883 B |
| TempTableCrossConnectionIsolation |    27.1560 μs |     25.4796 μs |   1.3966 μs |   4.3335 |   2.1667 |       54408 B |
| ResetVolatileData                 |     3.8359 μs |      4.4388 μs |   0.2433 μs |   1.3313 |   0.0648 |       16729 B |
| ResetAllVolatileData              |     3.4288 μs |      0.6624 μs |   0.0363 μs |   1.3351 |   0.0648 |       16784 B |
| ConnectionReopenAfterClose        |     3.3757 μs |      5.9653 μs |   0.3270 μs |   1.3351 |   0.0610 |       16776 B |
| FluentSchemaBuild                 |     0.0313 μs |      0.1037 μs |   0.0057 μs |   0.0172 |        - |         216 B |
| FluentSeed100                     |     3.4541 μs |      0.3427 μs |   0.0188 μs |   0.6371 |   0.0153 |        8040 B |
| FluentSeed1000                    |    34.6345 μs |     20.7821 μs |   1.1391 μs |   6.3477 |   1.1597 |       80040 B |
| FluentScenarioCompose             |     0.7773 μs |      0.3242 μs |   0.0178 μs |   0.1049 |        - |        1320 B |
| SchemaSnapshotExport              |     3.7634 μs |      1.2996 μs |   0.0712 μs |   1.4534 |   0.0687 |       18264 B |
| SchemaSnapshotToJson              |     5.4492 μs |      4.4792 μs |   0.2455 μs |   1.5030 |   0.0687 |       18896 B |
| SchemaSnapshotLoadJson            |     0.2105 μs |      0.0419 μs |   0.0023 μs |   0.0293 |        - |         368 B |
| SchemaSnapshotApply               |     5.5174 μs |      3.5213 μs |   0.1930 μs |   1.6327 |   0.0839 |       20578 B |
| SchemaSnapshotRoundTrip           |     5.9506 μs |      4.9786 μs |   0.2729 μs |   1.5640 |   0.0763 |       19656 B |
| SchemaSnapshotCompare             |     7.0657 μs |      2.2868 μs |   0.1253 μs |   1.6785 |   0.0839 |       21088 B |
| TemporalCurrentTimestamp          |    20.5667 μs |     16.9541 μs |   0.9293 μs |   3.3569 |   0.2136 |       42274 B |
| TemporalDateAdd                   |    31.8966 μs |     54.8392 μs |   3.0059 μs |   3.4180 |   0.2136 |       42994 B |
| TemporalNowWhere                  |    82.7512 μs |     65.6673 μs |   3.5994 μs |   6.4697 |   3.1738 |       82578 B |
| TemporalNowOrderBy                |    92.2455 μs |     42.3788 μs |   2.3229 μs |   8.5449 |   4.2725 |      108330 B |
| TransactionCommit                 |    76.4210 μs |     22.1986 μs |   1.2168 μs |   6.2256 |   3.0518 |       78730 B |
| TransactionRollback               |    64.2519 μs |     43.6083 μs |   2.3903 μs |   6.1035 |   3.0518 |       77091 B |
| SavepointCreate                   |     4.4956 μs |      5.6848 μs |   0.3116 μs |   1.4648 |   0.0687 |       18402 B |
| RollbackToSavepoint               |    95.5544 μs |    250.6328 μs |  13.7380 μs |   8.0566 |   4.0283 |      101740 B |
| ReleaseSavepoint                  |     4.7643 μs |      2.0098 μs |   0.1102 μs |   1.5564 |   0.0763 |       19592 B |
| NestedSavepointFlow               |   118.7353 μs |     27.1670 μs |   1.4891 μs |  10.0098 |   5.0049 |      125597 B |
| TempTableRollback                 |    68.7702 μs |     19.2498 μs |   1.0551 μs |   6.7139 |   3.2959 |       85131 B |
