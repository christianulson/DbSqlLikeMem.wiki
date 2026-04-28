```

BenchmarkDotNet v0.15.8, Windows 11 (10.0.26200.8246/25H2/2025Update/HudsonValley2)
Intel Core Ultra 9 285H 2.90GHz, 1 CPU, 16 logical and 16 physical cores
.NET SDK 10.0.202
  [Host] : .NET 8.0.26 (8.0.26, 8.0.2626.16921), X64 RyuJIT x86-64-v3

Job=InProcess-PreProvisioned  Toolchain=InProcessNoEmitToolchain  InvocationCount=1  
IterationCount=3  LaunchCount=1  RunStrategy=Throughput  
UnrollFactor=1  WarmupCount=1  

```
| Method                            | Mean [μs]     | Error [μs]    | StdDev [μs] | Median [μs]   | Allocated [B] |
|---------------------------------- |--------------:|--------------:|------------:|--------------:|--------------:|
| CteSimple                         |    92.6333 μs |   732.6674 μs |  40.1600 μs |    91.6000 μs |        2032 B |
| WindowRowNumber                   |    81.5000 μs |   140.6897 μs |   7.7117 μs |    77.3000 μs |        3080 B |
| WindowLag                         |    97.2000 μs |   560.4625 μs |  30.7208 μs |    87.5000 μs |        3040 B |
| WindowLead                        |   100.0333 μs |   136.9778 μs |   7.5082 μs |   101.5000 μs |        2432 B |
| WindowRankDenseRank               |   524.1000 μs |   868.1233 μs |  47.5848 μs |   526.2000 μs |       86128 B |
| WindowFirstLastValue              |   125.4333 μs |   784.7692 μs |  43.0158 μs |   105.5000 μs |       36040 B |
| WindowNtile                       |   129.4333 μs |   344.0107 μs |  18.8564 μs |   130.0000 μs |       22536 B |
| WindowPercentRankCumeDist         |   143.4000 μs |    85.1613 μs |   4.6680 μs |   141.6000 μs |       27104 B |
| WindowNthValue                    |   121.8000 μs |   717.4656 μs |  39.3267 μs |   112.0000 μs |       26840 B |
| SelectExistsPredicate             |    73.0333 μs |   157.6191 μs |   8.6396 μs |    71.6000 μs |        4312 B |
| SelectNotExistsPredicate          |    87.4667 μs |   293.8165 μs |  16.1051 μs |    87.0000 μs |        3224 B |
| SelectLeftJoinAntiJoin            |   101.3000 μs |   365.7901 μs |  20.0502 μs |   109.8000 μs |        4224 B |
| SelectCorrelatedCount             |    88.7667 μs |    97.7757 μs |   5.3594 μs |    91.4000 μs |        4952 B |
| SelectScalarCaseMatrix            |   105.3000 μs |   131.3928 μs |   7.2021 μs |   105.1000 μs |       30160 B |
| GroupByHaving                     |    82.5667 μs |   253.2222 μs |  13.8800 μs |    76.1000 μs |        3144 B |
| UnionAllProjection                |    89.1667 μs |   200.1606 μs |  10.9715 μs |    95.3000 μs |        3912 B |
| UnionDistinctProjection           |   114.5333 μs |   691.6665 μs |  37.9126 μs |    93.5000 μs |        4096 B |
| DistinctProjection                |    92.9333 μs |   760.5999 μs |  41.6910 μs |    83.6000 μs |        2088 B |
| MultiJoinAggregate                |   106.5667 μs |   384.4638 μs |  21.0738 μs |   109.2000 μs |        5824 B |
| SelectScalarSubquery              |    52.2667 μs |   300.1651 μs |  16.4531 μs |    60.8000 μs |        2712 B |
| SelectInSubquery                  |    76.9333 μs |   302.9905 μs |  16.6079 μs |    80.3000 μs |        4280 B |
| SelectNotInSubquery               |    59.7333 μs |   223.8434 μs |  12.2696 μs |    52.8000 μs |        3808 B |
| SelectBetweenLikeOrderByMatrix    |    87.1333 μs |   158.1672 μs |   8.6697 μs |    88.4000 μs |        9400 B |
| CrossApplyProjection              |   104.8333 μs |   299.4213 μs |  16.4123 μs |   104.1000 μs |        4640 B |
| OuterApplyProjection              |     0.8667 μs |     7.3731 μs |   0.4041 μs |     0.8000 μs |             - |
| PagedNameProjection               |    84.7000 μs |   420.5445 μs |  23.0515 μs |    75.1000 μs |        9904 B |
| ParseSimpleSelect                 |     6.8833 μs |    33.1079 μs |   1.8148 μs |     7.1500 μs |         984 B |
| ParseComplexJoin                  |     3.7333 μs |     8.9994 μs |   0.4933 μs |     3.5000 μs |        2184 B |
| ParseInsertReturning              |     6.7667 μs |    33.1581 μs |   1.8175 μs |     6.2000 μs |        1040 B |
| ParseOnConflictDoUpdate           |    10.6333 μs |    16.4531 μs |   0.9018 μs |    10.7000 μs |        1616 B |
| ParseAutoDialectTopLimitFetch     |     6.6667 μs |    40.0670 μs |   2.1962 μs |     5.5000 μs |         936 B |
| PivotCount                        |    72.3667 μs |   143.3768 μs |   7.8590 μs |    68.6000 μs |        2488 B |
| ReturningInsert                   |   286.9000 μs |   330.2718 μs |  18.1033 μs |   287.3000 μs |        9712 B |
| ReturningUpdate                   |   230.2667 μs |   586.9528 μs |  32.1729 μs |   221.2000 μs |       11528 B |
| MergeBasic                        |   291.8000 μs |   908.8890 μs |  49.8193 μs |   280.8000 μs |       11400 B |
| PartitionPruningSelect            |    61.3000 μs |    26.8747 μs |   1.4731 μs |    61.0000 μs |        3056 B |
| InsertBatch10                     |   298.5333 μs |   421.4629 μs |  23.1018 μs |   285.8000 μs |       19560 B |
| BatchInsert10                     |   353.9000 μs |   962.6896 μs |  52.7683 μs |   363.2000 μs |       13920 B |
| BatchInsert100                    |   591.7667 μs |   869.9106 μs |  47.6827 μs |   597.2000 μs |       43280 B |
| BatchMixedReadWrite               |   246.9000 μs |   475.8885 μs |  26.0851 μs |   235.1000 μs |       12360 B |
| BatchScalar                       |   231.1000 μs |    21.0397 μs |   1.1533 μs |   231.5000 μs |       12856 B |
| BatchNonQuery                     |   307.6000 μs | 1,213.8740 μs |  66.5365 μs |   296.2000 μs |       13120 B |
| BatchReaderMultiResult            |   275.8333 μs |   266.5228 μs |  14.6090 μs |   281.2000 μs |       11512 B |
| BatchTransactionControl           |   275.5333 μs |   474.8043 μs |  26.0256 μs |   274.2000 μs |        9760 B |
| ParseMultiStatementBatch          |     6.1667 μs |    57.5280 μs |   3.1533 μs |     6.0000 μs |        2488 B |
| RowCountInBatch                   |   266.7000 μs | 1,118.4696 μs |  61.3071 μs |   243.1000 μs |       10176 B |
| ConnectionOpen                    |    44.8000 μs |   209.4217 μs |  11.4791 μs |    49.6000 μs |        1792 B |
| CreateSchema                      |   156.2333 μs |   496.4986 μs |  27.2148 μs |   158.4000 μs |        3968 B |
| InsertSingle                      |   221.0000 μs |   125.3252 μs |   6.8695 μs |   218.8000 μs |       10048 B |
| InsertCustomStartId               |   213.0667 μs |   379.5586 μs |  20.8049 μs |   202.9000 μs |       12712 B |
| InsertBatch100                    |   865.5333 μs |   569.0589 μs |  31.1920 μs |   880.3000 μs |      117192 B |
| InsertBatch100Parallel            | 2,720.0000 μs |   725.5499 μs |  39.7698 μs | 2,700.0000 μs |      200224 B |
| SelectByPk                        |    60.8000 μs |   126.7249 μs |   6.9462 μs |    57.3000 μs |        3672 B |
| SelectJoin                        |    80.0000 μs |   196.8886 μs |  10.7921 μs |    83.9000 μs |        3040 B |
| UpdateByPk                        |   241.2333 μs |   472.8481 μs |  25.9184 μs |   234.0000 μs |       11240 B |
| UpdateDeleteRoundTrip             |   299.6667 μs |   790.3688 μs |  43.3228 μs |   285.9000 μs |       13112 B |
| DeleteByPk                        |   237.1667 μs |   415.5019 μs |  22.7751 μs |   239.3000 μs |       11584 B |
| ParameterProjection               |   381.1000 μs |   788.5932 μs |  43.2255 μs |   384.9000 μs |       29272 B |
| ParameterInsertSingle             |   323.9000 μs |   509.1698 μs |  27.9093 μs |   321.8000 μs |       17360 B |
| ParameterSelectByNameMatrix       |    90.0000 μs |   339.7205 μs |  18.6212 μs |    83.5000 μs |        8352 B |
| ParameterSelectByIdMatrix         |   103.9000 μs |    97.2923 μs |   5.3329 μs |   102.1000 μs |        8712 B |
| ParameterRoundTripMatrix          |   540.5333 μs |   691.9744 μs |  37.9295 μs |   537.7000 μs |       36536 B |
| ParameterTypeMatrix               |   452.0667 μs | 1,739.7150 μs |  95.3597 μs |   405.1000 μs |       57256 B |
| ParameterDateCurrencyMatrix       |   375.4000 μs |   729.9587 μs |  40.0115 μs |   352.6000 μs |       21368 B |
| TypedFieldStorageMatrix           |   652.4000 μs |   848.0035 μs |  46.4819 μs |   659.7000 μs |      199168 B |
| TypedFieldFunctionMatrix          |   520.8000 μs |   446.9824 μs |  24.5006 μs |   520.6000 μs |       80264 B |
| TypedFieldCalculationMatrix       |   335.4667 μs | 1,101.2627 μs |  60.3639 μs |   340.6000 μs |       72696 B |
| TypedFieldAndFunctionBlend        |   298.7667 μs |   725.5231 μs |  39.7684 μs |   278.3000 μs |       23080 B |
| TypedFieldCompoundPredicateMatrix |   245.1333 μs |   821.9690 μs |  45.0549 μs |   252.9000 μs |       12088 B |
| TypedFieldCastCalculationMatrix   |   352.0500 μs |   556.5771 μs |  30.5079 μs |   365.3500 μs |       84488 B |
| TypedFieldNullComparisonMatrix    |   294.7333 μs |   374.7846 μs |  20.5432 μs |   299.9000 μs |       64200 B |
| TypedFieldTextLengthMatrix        |   330.9333 μs |   677.3050 μs |  37.1254 μs |   316.0000 μs |       69784 B |
| TypedFieldTextCaseMatrix          |   392.4000 μs |   811.1812 μs |  44.4636 μs |   377.5000 μs |       88984 B |
| TypedFieldPredicateMatrix         |   316.4000 μs |   472.5124 μs |  25.9000 μs |   305.3000 μs |       51464 B |
| StoredProcedureCall               |     0.7333 μs |    10.3738 μs |   0.5686 μs |     0.9000 μs |             - |
| RowCountAfterInsert               |   174.4333 μs |   366.1326 μs |  20.0690 μs |   168.5000 μs |        8608 B |
| RowCountAfterUpdate               |   200.4333 μs |   333.4478 μs |  18.2774 μs |   204.7000 μs |       10328 B |
| RowCountAfterSelect               |    52.6333 μs |   187.3190 μs |  10.2676 μs |    50.5000 μs |        1288 B |
| ExecutionPlan                     |    54.7333 μs |    59.8531 μs |   3.2808 μs |    53.2000 μs |        2848 B |
| ExecutionPlanSelect               |    87.8333 μs |   829.6589 μs |  45.4764 μs |    73.3000 μs |        1840 B |
| ExecutionPlanJoin                 |    95.4333 μs | 1,078.5764 μs |  59.1204 μs |    76.1000 μs |        2136 B |
| ExecutionPlanDml                  |    50.6667 μs |   207.1473 μs |  11.3544 μs |    50.3000 μs |        1680 B |
| DebugTraceSelect                  |    50.4500 μs |   607.6748 μs |  33.3087 μs |    34.3500 μs |        2136 B |
| DebugTraceBatch                   |   102.2333 μs |   596.1018 μs |  32.6744 μs |    88.7000 μs |        6272 B |
| DebugTraceJson                    |    24.8833 μs |   121.5275 μs |   6.6613 μs |    22.7500 μs |       19000 B |
| LastExecutionPlansHistory         |    88.7000 μs |   131.3548 μs |   7.2000 μs |    88.7000 μs |        2856 B |
| Upsert                            |   224.2000 μs |   551.8658 μs |  30.2496 μs |   222.2000 μs |       11160 B |
| StringAggregate                   |    56.5333 μs |   438.3710 μs |  24.0286 μs |    46.2000 μs |        2752 B |
| DateScalar                        |    36.9667 μs |   125.9918 μs |   6.9060 μs |    38.9000 μs |        1144 B |
| StringAggregateOrdered            |    60.3667 μs |   178.2883 μs |   9.7726 μs |    59.6000 μs |        2800 B |
| StringAggregateDistinct           |    62.0333 μs |     7.5955 μs |   0.4163 μs |    61.9000 μs |        1520 B |
| StringAggregateCustomSeparator    |    96.8167 μs |   278.5520 μs |  15.2684 μs |    91.8500 μs |        3016 B |
| StringAggregateLargeGroup         |    66.7167 μs |    23.4581 μs |   1.2858 μs |    67.2500 μs |        8088 B |
| ParseStringAggregateWithinGroup   |     3.4667 μs |     4.5912 μs |   0.2517 μs |     3.5000 μs |        1144 B |
| JsonScalarRead                    |   117.1000 μs |   217.4679 μs |  11.9202 μs |   122.8000 μs |        2840 B |
| JsonPathRead                      |    51.4000 μs |   459.6875 μs |  25.1970 μs |    43.1000 μs |        1248 B |
| JsonTypedFieldMatrix              |   514.5333 μs |   214.1003 μs |  11.7356 μs |   512.9000 μs |       82336 B |
| ParseJsonExtract                  |     6.9333 μs |    19.5074 μs |   1.0693 μs |     7.5000 μs |         800 B |
| JsonInsertCast                    |    42.8000 μs |   166.2182 μs |   9.1110 μs |    40.3000 μs |        2144 B |
| CreateTableWithFK                 |   257.1667 μs |   406.3985 μs |  22.2761 μs |   246.2000 μs |       13856 B |
| CreateTableWithFKInsert           |   231.9000 μs |   594.9440 μs |  32.6109 μs |   229.6000 μs |       14256 B |
| DropTable                         |   125.7667 μs |   566.5383 μs |  31.0539 μs |   109.0000 μs |        4640 B |
| TempTableCreateAndUse             |   176.6333 μs |   230.2639 μs |  12.6215 μs |   182.1000 μs |        3976 B |
| TempTableCrossConnectionIsolation |   247.6333 μs |   622.5156 μs |  34.1222 μs |   252.6000 μs |       10280 B |
| ResetVolatileData                 |   116.9667 μs |   195.7300 μs |  10.7286 μs |   113.5000 μs |        3584 B |
| ResetAllVolatileData              |    74.0333 μs |   110.3305 μs |   6.0476 μs |    71.7000 μs |        2240 B |
| ConnectionReopenAfterClose        |    90.9333 μs |    67.0400 μs |   3.6747 μs |    92.8000 μs |        1240 B |
| FluentSchemaBuild                 |     2.5333 μs |     2.7868 μs |   0.1528 μs |     2.5000 μs |         216 B |
| FluentSeed100                     |    15.8333 μs |    10.9968 μs |   0.6028 μs |    15.9000 μs |       11024 B |
| FluentSeed1000                    |    92.3333 μs |   479.9775 μs |  26.3092 μs |    84.0000 μs |      106744 B |
| FluentScenarioCompose             |    13.0333 μs |    23.4581 μs |   1.2858 μs |    12.5000 μs |        3200 B |
| SchemaSnapshotExport              |    13.1500 μs |    35.6103 μs |   1.9519 μs |    13.0500 μs |         232 B |
| SchemaSnapshotToJson              |    32.1667 μs |   174.5147 μs |   9.5657 μs |    27.1000 μs |       16728 B |
| SchemaSnapshotLoadJson            |    23.4333 μs |   171.7754 μs |   9.4156 μs |    18.3000 μs |        2368 B |
| SchemaSnapshotApply               |    14.2667 μs |    51.0281 μs |   2.7970 μs |    15.3000 μs |         232 B |
| SchemaSnapshotRoundTrip           |    71.4333 μs |    64.8957 μs |   3.5572 μs |    69.9000 μs |       18024 B |
| SchemaSnapshotCompare             |    63.6000 μs |   444.3835 μs |  24.3582 μs |    55.4000 μs |       21264 B |
| TemporalCurrentTimestamp          |    50.0000 μs |   210.3257 μs |  11.5287 μs |    54.5000 μs |        1144 B |
| TemporalDateAdd                   |    59.3000 μs |   180.8615 μs |   9.9136 μs |    59.9000 μs |        1160 B |
| TemporalNowWhere                  |   111.2667 μs |   369.6969 μs |  20.2643 μs |   104.7000 μs |        3032 B |
| TemporalNowOrderBy                |    71.3333 μs |   697.3646 μs |  38.2249 μs |    54.4000 μs |        2776 B |
| TemporalFieldMatrix               |   387.3333 μs | 1,708.1000 μs |  93.6267 μs |   350.9000 μs |       68872 B |
| TemporalComparisonMatrix          |   589.8333 μs | 2,072.7489 μs | 113.6144 μs |   541.0000 μs |       48136 B |
| TemporalArithmeticMatrix          |   423.4333 μs |   471.7064 μs |  25.8558 μs |   422.8000 μs |       55008 B |
| TransactionCommit                 |   473.2000 μs |   337.2228 μs |  18.4843 μs |   466.5000 μs |       12576 B |
| TransactionRollback               |   542.2333 μs | 2,481.6803 μs | 136.0293 μs |   513.6000 μs |       14216 B |
| TransactionalUpdateDeleteCommit   |   224.6833 μs |   753.7469 μs |  41.3154 μs |   208.4500 μs |       13408 B |
| ParameterTransactionCommit        |   503.9333 μs | 1,028.0792 μs |  56.3525 μs |   511.2000 μs |       93624 B |
| ParameterTransactionRollback      |   414.7333 μs | 1,545.3890 μs |  84.7080 μs |   386.3000 μs |       30248 B |
| SavepointCreate                   |    55.9333 μs |   296.7303 μs |  16.2648 μs |    49.1000 μs |        4464 B |
| RollbackToSavepoint               |   454.0000 μs | 1,031.4869 μs |  56.5393 μs |   460.0000 μs |       14800 B |
| ReleaseSavepoint                  |    39.5000 μs |   153.8434 μs |   8.4327 μs |    36.6000 μs |        3424 B |
| NestedSavepointFlow               |   355.7667 μs |   482.6502 μs |  26.4557 μs |   356.4000 μs |       18648 B |
| TempTableRollback                 |    79.1667 μs |   258.0589 μs |  14.1451 μs |    71.0000 μs |        4592 B |
