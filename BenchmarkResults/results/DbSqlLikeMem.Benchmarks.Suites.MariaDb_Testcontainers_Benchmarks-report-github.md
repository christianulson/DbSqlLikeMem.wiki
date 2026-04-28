```

BenchmarkDotNet v0.15.8, Windows 11 (10.0.26200.8246/25H2/2025Update/HudsonValley2)
Intel Core Ultra 9 285H 2.90GHz, 1 CPU, 16 logical and 16 physical cores
.NET SDK 10.0.202
  [Host]         : .NET 8.0.26 (8.0.26, 8.0.2626.16921), X64 RyuJIT x86-64-v3
  PreProvisioned : .NET 8.0.26 (8.0.26, 8.0.2626.16921), X64 RyuJIT x86-64-v3

Job=PreProvisioned  InvocationCount=1  IterationCount=3  
LaunchCount=1  RunStrategy=Throughput  UnrollFactor=1  
WarmupCount=1  

```
| Method                            | Mean [μs]       | Error [μs]      | StdDev [μs]    | Median [μs]     | Allocated [B] |
|---------------------------------- |----------------:|----------------:|---------------:|----------------:|--------------:|
| CteSimple                         |   1,052.8333 μs |   8,630.4491 μs |    473.0640 μs |     822.0000 μs |        3608 B |
| WindowRowNumber                   |   1,549.6333 μs |   5,128.8151 μs |    281.1277 μs |   1,408.1000 μs |        4512 B |
| WindowLag                         |   1,178.9333 μs |   1,739.1563 μs |     95.3290 μs |   1,200.1000 μs |        4152 B |
| WindowLead                        |     940.6000 μs |   3,150.3338 μs |    172.6804 μs |   1,027.9000 μs |        4168 B |
| WindowRankDenseRank               |      71.8333 μs |     463.3199 μs |     25.3961 μs |      58.8000 μs |        7864 B |
| WindowFirstLastValue              |     154.9000 μs |   1,835.3430 μs |    100.6013 μs |     109.5000 μs |        3224 B |
| WindowNtile                       |      96.0667 μs |     675.9301 μs |     37.0500 μs |     101.5000 μs |        2896 B |
| WindowPercentRankCumeDist         |     111.3000 μs |     554.1769 μs |     30.3763 μs |      97.7000 μs |        7992 B |
| WindowNthValue                    |      85.9333 μs |     225.2219 μs |     12.3452 μs |      87.7000 μs |        3280 B |
| SelectExistsPredicate             |     987.0000 μs |   1,340.1588 μs |     73.4586 μs |     988.3000 μs |        4632 B |
| SelectNotExistsPredicate          |     810.7333 μs |   4,613.6042 μs |    252.8872 μs |     685.5000 μs |        4496 B |
| SelectLeftJoinAntiJoin            |   1,449.7000 μs |   7,810.9861 μs |    428.1465 μs |   1,689.1000 μs |        4496 B |
| SelectCorrelatedCount             |   1,311.4333 μs |   5,063.7865 μs |    277.5632 μs |   1,251.7000 μs |        5392 B |
| SelectScalarCaseMatrix            |     885.6000 μs |   3,447.6335 μs |    188.9764 μs |     836.1000 μs |       30344 B |
| GroupByHaving                     |     836.9333 μs |   2,607.2982 μs |    142.9148 μs |     814.6000 μs |        4184 B |
| UnionAllProjection                |   1,173.5333 μs |   7,945.0468 μs |    435.4948 μs |   1,236.2000 μs |        3920 B |
| UnionDistinctProjection           |   1,130.5167 μs |   8,328.2005 μs |    456.4968 μs |     908.5500 μs |        4048 B |
| DistinctProjection                |     974.8000 μs |   5,181.6553 μs |    284.0240 μs |     855.6000 μs |        3816 B |
| MultiJoinAggregate                |   1,623.0667 μs |   5,797.4131 μs |    317.7758 μs |   1,477.9000 μs |        5808 B |
| SelectScalarSubquery              |   1,323.9000 μs |   1,767.4382 μs |     96.8793 μs |   1,310.2000 μs |        3000 B |
| SelectInSubquery                  |   1,040.1000 μs |     618.8280 μs |     33.9201 μs |   1,049.4000 μs |        4640 B |
| SelectNotInSubquery               |   1,329.0000 μs |   5,176.0856 μs |    283.7187 μs |   1,353.1000 μs |        4504 B |
| SelectBetweenLikeOrderByMatrix    |   1,212.5833 μs |     871.0978 μs |     47.7478 μs |   1,215.0500 μs |       10960 B |
| CrossApplyProjection              |   1,125.7000 μs |   4,964.6090 μs |    272.1270 μs |   1,168.0000 μs |        5256 B |
| OuterApplyProjection              |   1,079.4667 μs |   1,099.8443 μs |     60.2862 μs |   1,061.1000 μs |        5224 B |
| PagedNameProjection               |   1,068.1667 μs |   2,745.5210 μs |    150.4913 μs |   1,113.2000 μs |       11088 B |
| ParseSimpleSelect                 |       4.5333 μs |       2.7868 μs |      0.1528 μs |       4.5000 μs |         360 B |
| ParseComplexJoin                  |       5.6667 μs |      56.3590 μs |      3.0892 μs |       5.1000 μs |        2184 B |
| ParseInsertReturning              |       5.1000 μs |       4.8268 μs |      0.2646 μs |       5.2000 μs |        1040 B |
| ParseOnConflictDoUpdate           |       3.3667 μs |      26.2058 μs |      1.4364 μs |       2.8000 μs |        1616 B |
| ParseAutoDialectTopLimitFetch     |       3.7500 μs |      15.7995 μs |      0.8660 μs |       3.2500 μs |         648 B |
| PivotCount                        |     629.5667 μs |   1,085.3656 μs |     59.4925 μs |     615.6000 μs |        3048 B |
| ReturningInsert                   |  54,570.0667 μs |   9,186.5218 μs |    503.5443 μs |  54,477.7000 μs |       12616 B |
| ReturningUpdate                   |  63,359.6000 μs | 130,713.2260 μs |  7,164.8330 μs |  60,591.2000 μs |       19104 B |
| MergeBasic                        |  60,273.8833 μs |  98,910.4199 μs |  5,421.6139 μs |  57,838.3500 μs |       19136 B |
| PartitionPruningSelect            |     746.7667 μs |   2,378.4143 μs |    130.3689 μs |     693.7000 μs |        4024 B |
| InsertBatch10                     |  77,761.4667 μs |  39,282.9096 μs |  2,153.2288 μs |  78,352.3000 μs |       38488 B |
| BatchInsert10                     |  54,754.5667 μs |  82,194.4398 μs |  4,505.3546 μs |  52,202.1000 μs |       17872 B |
| BatchInsert100                    |  62,914.1167 μs | 130,706.9080 μs |  7,164.4867 μs |  61,379.2500 μs |       50640 B |
| BatchMixedReadWrite               |  55,339.1167 μs |  88,966.3391 μs |  4,876.5453 μs |  55,478.5500 μs |       19200 B |
| BatchScalar                       |  53,115.7333 μs |  60,652.2041 μs |  3,324.5520 μs |  51,956.5000 μs |       19488 B |
| BatchNonQuery                     |  62,028.7333 μs |  61,794.3763 μs |  3,387.1583 μs |  63,762.1000 μs |       21720 B |
| BatchReaderMultiResult            |  66,297.0000 μs | 121,882.5870 μs |  6,680.7959 μs |  64,484.6000 μs |       18824 B |
| BatchTransactionControl           |  51,124.6333 μs |  24,224.4587 μs |  1,327.8243 μs |  50,879.9000 μs |       14352 B |
| ParseMultiStatementBatch          |       5.4500 μs |      35.6103 μs |      1.9519 μs |       5.3500 μs |        2488 B |
| RowCountInBatch                   |  64,318.2333 μs |  22,368.1129 μs |  1,226.0718 μs |  64,003.8000 μs |       16392 B |
| ConnectionOpen                    |   2,544.5000 μs |   4,774.6569 μs |    261.7151 μs |   2,490.8000 μs |       29296 B |
| CreateSchema                      |  49,433.5333 μs |  21,939.1969 μs |  1,202.5614 μs |  49,858.0000 μs |        7448 B |
| InsertSingle                      |  47,769.9667 μs |  17,625.6677 μs |    966.1223 μs |  47,666.4000 μs |       14504 B |
| InsertCustomStartId               |  62,281.4667 μs |  22,771.9739 μs |  1,248.2087 μs |  62,339.4000 μs |       21480 B |
| InsertBatch100                    | 382,647.3333 μs | 206,368.8096 μs | 11,311.7709 μs | 388,234.3000 μs |      277552 B |
| InsertBatch100Parallel            |  97,595.0333 μs |  40,019.3057 μs |  2,193.5932 μs |  97,262.0000 μs |     3669168 B |
| SelectByPk                        |     968.7000 μs |   7,988.1587 μs |    437.8579 μs |     913.6000 μs |        3464 B |
| SelectJoin                        |   1,269.5667 μs |   6,416.7486 μs |    351.7236 μs |   1,192.6000 μs |        3016 B |
| UpdateByPk                        |  62,174.8333 μs |  46,670.7997 μs |  2,558.1840 μs |  61,982.4000 μs |       19104 B |
| UpdateDeleteRoundTrip             |  66,591.1333 μs |  17,737.3477 μs |    972.2439 μs |  66,310.6000 μs |       24016 B |
| DeleteByPk                        |  60,128.7333 μs |  80,808.2248 μs |  4,429.3715 μs |  58,229.6000 μs |       21112 B |
| ParameterProjection               |  48,021.3000 μs |  34,785.2436 μs |  1,906.6966 μs |  48,687.0000 μs |       30504 B |
| ParameterInsertSingle             |  54,289.0000 μs |  56,095.5343 μs |  3,074.7855 μs |  53,372.6000 μs |       23224 B |
| ParameterSelectByNameMatrix       |   1,009.7667 μs |   6,234.1377 μs |    341.7141 μs |     871.2000 μs |        8888 B |
| ParameterSelectByIdMatrix         |     996.9500 μs |   5,463.0488 μs |    299.4481 μs |     990.7500 μs |        8880 B |
| ParameterRoundTripMatrix          |  49,641.5333 μs |  49,944.2526 μs |  2,737.6130 μs |  51,126.5000 μs |       41872 B |
| ParameterTypeMatrix               |  75,900.8000 μs | 798,674.1366 μs | 43,778.0246 μs |  51,873.4000 μs |       59848 B |
| ParameterDateCurrencyMatrix       |  49,156.1333 μs | 109,457.6197 μs |  5,999.7415 μs |  46,094.8000 μs |       24016 B |
| TypedFieldStorageMatrix           |  67,993.5000 μs |  56,300.0793 μs |  3,085.9973 μs |  68,115.1000 μs |      209336 B |
| TypedFieldFunctionMatrix          |  70,992.5333 μs | 176,290.8262 μs |  9,663.0951 μs |  65,846.3000 μs |       88824 B |
| TypedFieldCalculationMatrix       |  64,565.1500 μs |  21,839.9316 μs |  1,197.1203 μs |  65,226.7500 μs |       80312 B |
| TypedFieldAndFunctionBlend        |  65,992.0333 μs |  65,045.7539 μs |  3,565.3773 μs |  65,677.4000 μs |       48096 B |
| TypedFieldCompoundPredicateMatrix |  77,802.2667 μs | 319,820.9044 μs | 17,530.4630 μs |  69,991.5000 μs |       20168 B |
| TypedFieldCastCalculationMatrix   |  65,348.9667 μs | 165,636.4695 μs |  9,079.0938 μs |  60,333.1000 μs |       94168 B |
| TypedFieldNullComparisonMatrix    |  61,265.8000 μs |  61,566.6721 μs |  3,374.6771 μs |  60,837.7000 μs |       72472 B |
| TypedFieldTextLengthMatrix        |  68,689.9500 μs | 116,081.1176 μs |  6,362.7978 μs |  67,552.2500 μs |       76944 B |
| TypedFieldTextCaseMatrix          |  59,684.3000 μs | 115,300.1510 μs |  6,319.9904 μs |  56,546.0000 μs |       94224 B |
| TypedFieldPredicateMatrix         |  65,198.2333 μs | 164,466.3602 μs |  9,014.9562 μs |  61,476.4000 μs |       60760 B |
| StoredProcedureCall               |       0.5000 μs |       1.8244 μs |      0.1000 μs |       0.5000 μs |             - |
| RowCountAfterInsert               |  53,374.7667 μs |  74,109.5371 μs |  4,062.1938 μs |  52,822.6000 μs |       11384 B |
| RowCountAfterUpdate               |  64,835.7000 μs |  98,345.3567 μs |  5,390.6409 μs |  64,541.1000 μs |       16688 B |
| RowCountAfterSelect               |     880.4667 μs |   3,166.6312 μs |    173.5737 μs |     872.9000 μs |        3312 B |
| ExecutionPlan                     |     832.7333 μs |   2,238.6797 μs |    122.7096 μs |     813.3000 μs |        2824 B |
| ExecutionPlanSelect               |     927.1333 μs |   5,207.9771 μs |    285.4668 μs |     794.4000 μs |        2824 B |
| ExecutionPlanJoin                 |   1,508.0667 μs |   6,051.7357 μs |    331.7161 μs |   1,344.5000 μs |        3120 B |
| ExecutionPlanDml                  |   3,939.9667 μs |  16,865.3168 μs |    924.4449 μs |   3,494.5000 μs |        2856 B |
| DebugTraceSelect                  |     783.3667 μs |   2,689.0222 μs |    147.3944 μs |     745.5000 μs |        3080 B |
| DebugTraceBatch                   |  14,398.6333 μs |  18,478.2904 μs |  1,012.8575 μs |  14,217.6000 μs |       12880 B |
| DebugTraceJson                    |      17.1000 μs |     197.1335 μs |     10.8056 μs |      12.1000 μs |         968 B |
| LastExecutionPlansHistory         |   1,858.6000 μs |   9,766.1091 μs |    535.3134 μs |   1,791.5000 μs |        5408 B |
| Upsert                            |  62,452.9667 μs |  88,985.6299 μs |  4,877.6027 μs |  61,040.6000 μs |       19136 B |
| StringAggregate                   |     850.9333 μs |   3,385.6547 μs |    185.5792 μs |     770.9000 μs |        3016 B |
| DateScalar                        |     851.9167 μs |   5,864.5275 μs |    321.4545 μs |     675.5500 μs |        2664 B |
| StringAggregateOrdered            |     698.2333 μs |   2,523.7138 μs |    138.3333 μs |     663.9000 μs |        3040 B |
| StringAggregateDistinct           |     782.5167 μs |     793.3866 μs |     43.4882 μs |     777.8500 μs |        3088 B |
| StringAggregateCustomSeparator    |   1,202.9667 μs |   9,997.5237 μs |    547.9980 μs |     901.8000 μs |        3008 B |
| StringAggregateLargeGroup         |     909.6667 μs |   5,182.1249 μs |    284.0498 μs |     829.8000 μs |        6544 B |
| ParseStringAggregateWithinGroup   |       5.3667 μs |      10.0479 μs |      0.5508 μs |       5.1000 μs |        1144 B |
| JsonScalarRead                    |     854.6333 μs |   5,107.5113 μs |    279.9599 μs |     804.7000 μs |        2752 B |
| JsonPathRead                      |   1,229.0333 μs |   8,152.2471 μs |    446.8522 μs |   1,073.8000 μs |        2776 B |
| JsonTypedFieldMatrix              |  57,156.3333 μs |  18,115.5587 μs |    992.9749 μs |  57,313.1000 μs |       85240 B |
| ParseJsonExtract                  |       4.9667 μs |      13.9339 μs |      0.7638 μs |       4.8000 μs |         800 B |
| JsonInsertCast                    |   1,210.1333 μs |   9,595.8079 μs |    525.9786 μs |     960.0000 μs |        2744 B |
| CreateTableWithFK                 | 106,683.0667 μs |  53,980.1295 μs |  2,958.8331 μs | 105,358.3000 μs |       13696 B |
| CreateTableWithFKInsert           | 125,068.4333 μs | 382,429.2468 μs | 20,962.2376 μs | 115,723.5000 μs |       13808 B |
| DropTable                         |  52,412.3000 μs |  27,342.6613 μs |  1,498.7435 μs |  52,461.0000 μs |        6712 B |
| TempTableCreateAndUse             |  22,316.7333 μs |  10,919.3899 μs |    598.5286 μs |  22,348.4000 μs |       10112 B |
| TempTableCrossConnectionIsolation |   4,685.0000 μs |  12,354.6340 μs |    677.1992 μs |   4,585.1000 μs |       54896 B |
| ResetVolatileData                 |   4,239.1333 μs |   5,348.7040 μs |    293.1805 μs |   4,231.2000 μs |       49976 B |
| ResetAllVolatileData              |   4,078.7833 μs |  17,415.2751 μs |    954.5900 μs |   4,321.5500 μs |       49976 B |
| ConnectionReopenAfterClose        |   5,288.1000 μs |  27,774.7478 μs |  1,522.4277 μs |   4,529.3000 μs |       48976 B |
| FluentSchemaBuild                 |       1.9500 μs |       9.6537 μs |      0.5292 μs |       1.7500 μs |         216 B |
| FluentSeed100                     |      11.8000 μs |     116.4601 μs |      6.3836 μs |      10.3000 μs |        8040 B |
| FluentSeed1000                    |      54.2000 μs |     398.8789 μs |     21.8639 μs |      44.0000 μs |       80040 B |
| FluentScenarioCompose             |       4.7833 μs |      39.3546 μs |      2.1572 μs |       3.8500 μs |        1320 B |
| SchemaSnapshotExport              |       4.9000 μs |      43.5945 μs |      2.3896 μs |       5.4000 μs |         192 B |
| SchemaSnapshotToJson              |      20.0000 μs |      69.3981 μs |      3.8039 μs |      20.2000 μs |         288 B |
| SchemaSnapshotLoadJson            |      10.7333 μs |      78.0510 μs |      4.2782 μs |      11.3000 μs |         408 B |
| SchemaSnapshotApply               |      10.1333 μs |      45.3287 μs |      2.4846 μs |       8.8000 μs |         192 B |
| SchemaSnapshotRoundTrip           |      19.7333 μs |     152.5980 μs |      8.3644 μs |      16.1000 μs |        1040 B |
| SchemaSnapshotCompare             |      31.1667 μs |     428.1695 μs |     23.4694 μs |      20.3000 μs |        4816 B |
| TemporalCurrentTimestamp          |   1,034.4333 μs |   6,063.0795 μs |    332.3378 μs |   1,125.0000 μs |        2664 B |
| TemporalDateAdd                   |   1,297.1000 μs |   8,109.0318 μs |    444.4834 μs |   1,046.4000 μs |        2664 B |
| TemporalNowWhere                  |     761.0333 μs |   1,715.5933 μs |     94.0375 μs |     808.8000 μs |        2952 B |
| TemporalNowOrderBy                |   1,191.9333 μs |     773.7497 μs |     42.4118 μs |   1,186.5000 μs |        2976 B |
| TemporalFieldMatrix               |  63,312.8667 μs |  61,392.4638 μs |  3,365.1281 μs |  61,391.9000 μs |       73952 B |
| TemporalComparisonMatrix          |  59,767.6000 μs |  56,290.5237 μs |  3,085.4736 μs |  61,483.3000 μs |       53960 B |
| TemporalArithmeticMatrix          |  65,223.5167 μs |  49,091.3789 μs |  2,690.8641 μs |  64,282.3500 μs |       61728 B |
| TransactionCommit                 |  55,647.9667 μs |  24,259.1274 μs |  1,329.7246 μs |  55,593.9000 μs |       13912 B |
| TransactionRollback               |  54,937.9000 μs |  96,834.9791 μs |  5,307.8520 μs |  53,439.8000 μs |       13912 B |
| TransactionalUpdateDeleteCommit   |  66,110.3333 μs |   6,346.2704 μs |    347.8605 μs |  65,911.7000 μs |       24424 B |
| ParameterTransactionCommit        |  55,080.8333 μs |  67,500.7760 μs |  3,699.9453 μs |  56,365.0000 μs |       87352 B |
| ParameterTransactionRollback      |  56,484.5500 μs |  61,640.7483 μs |  3,378.7374 μs |  54,743.0500 μs |       39960 B |
| SavepointCreate                   |   1,627.2333 μs |   4,884.5278 μs |    267.7375 μs |   1,493.4000 μs |        1200 B |
| RollbackToSavepoint               |  60,381.3333 μs |  73,488.6680 μs |  4,028.1619 μs |  58,918.1000 μs |       15840 B |
| ReleaseSavepoint                  |   2,118.1000 μs |  15,295.6355 μs |    838.4054 μs |   1,898.0000 μs |        1720 B |
| NestedSavepointFlow               |  61,652.5667 μs | 136,775.7693 μs |  7,497.1415 μs |  57,340.2000 μs |       17768 B |
| TempTableRollback                 |   2,696.3667 μs |   9,844.2918 μs |    539.5989 μs |   2,447.4000 μs |        7920 B |
