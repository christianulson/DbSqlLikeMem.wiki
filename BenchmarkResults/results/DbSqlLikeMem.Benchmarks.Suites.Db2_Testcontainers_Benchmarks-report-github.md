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
| Method                            | Mean [μs]         | Error [μs]        | StdDev [μs]     | Median [μs]       | Allocated [B] |
|---------------------------------- |------------------:|------------------:|----------------:|------------------:|--------------:|
| CteSimple                         |     2,923.0667 μs |     9,175.9863 μs |     502.9668 μs |     2,832.4000 μs |       22696 B |
| WindowRowNumber                   |     1,365.1500 μs |     5,839.0892 μs |     320.0602 μs |     1,249.5500 μs |       24800 B |
| WindowLag                         |     1,451.2667 μs |     8,072.5399 μs |     442.4832 μs |     1,204.7000 μs |       24576 B |
| WindowLead                        |     2,399.2333 μs |     5,691.4965 μs |     311.9701 μs |     2,473.6000 μs |       24600 B |
| WindowRankDenseRank               |     3,722.4667 μs |    18,763.4935 μs |   1,028.4904 μs |     4,140.4000 μs |      104848 B |
| WindowFirstLastValue              |     8,708.7833 μs |   195,829.6968 μs |  10,734.0865 μs |     2,632.9500 μs |       61608 B |
| WindowNtile                       |     1,783.8333 μs |    10,488.6721 μs |     574.9195 μs |     1,653.9000 μs |       44400 B |
| WindowPercentRankCumeDist         |     1,818.2500 μs |     8,124.6474 μs |     445.3393 μs |     1,724.6500 μs |       61816 B |
| WindowNthValue                    |     1,987.8500 μs |     3,144.7288 μs |     172.3732 μs |     1,982.0500 μs |       49600 B |
| SelectExistsPredicate             |     1,904.8667 μs |     4,392.1232 μs |     240.7471 μs |     1,885.3000 μs |       24520 B |
| SelectNotExistsPredicate          |     1,573.0000 μs |     2,293.6786 μs |     125.7243 μs |     1,635.2000 μs |       24016 B |
| SelectLeftJoinAntiJoin            |     3,066.6167 μs |     5,321.5755 μs |     291.6935 μs |     3,001.8500 μs |       24008 B |
| SelectCorrelatedCount             |     2,367.7667 μs |    14,577.5454 μs |     799.0445 μs |     2,703.7000 μs |       26088 B |
| SelectScalarCaseMatrix            |     1,835.5667 μs |     2,296.1980 μs |     125.8624 μs |     1,762.9000 μs |       54408 B |
| GroupByHaving                     |     1,638.3333 μs |    11,548.2837 μs |     633.0004 μs |     1,408.7000 μs |       23392 B |
| UnionAllProjection                |     1,478.0000 μs |     7,435.7593 μs |     407.5791 μs |     1,361.3000 μs |       23632 B |
| UnionDistinctProjection           |     2,380.0000 μs |     3,555.9103 μs |     194.9114 μs |     2,366.3000 μs |       24080 B |
| DistinctProjection                |     1,917.9333 μs |    13,672.3289 μs |     749.4265 μs |     1,747.8000 μs |       23016 B |
| MultiJoinAggregate                |     1,853.7667 μs |     5,921.6696 μs |     324.5867 μs |     1,682.8000 μs |       27208 B |
| SelectScalarSubquery              |     1,673.9500 μs |     4,254.3317 μs |     233.1943 μs |     1,544.6500 μs |       22152 B |
| SelectInSubquery                  |     2,210.1333 μs |     8,482.1540 μs |     464.9355 μs |     2,387.1000 μs |       24352 B |
| SelectNotInSubquery               |     2,090.3667 μs |     7,092.7883 μs |     388.7797 μs |     2,256.0000 μs |       23848 B |
| SelectBetweenLikeOrderByMatrix    |     1,350.4167 μs |     3,424.5549 μs |     187.7114 μs |     1,250.5500 μs |       30600 B |
| CrossApplyProjection              |     2,366.8667 μs |     1,525.7734 μs |      83.6328 μs |     2,397.2000 μs |       26280 B |
| OuterApplyProjection              |     1,808.7167 μs |     6,589.3327 μs |     361.1836 μs |     1,729.4500 μs |       26952 B |
| PagedNameProjection               |     2,851.3333 μs |     8,311.5838 μs |     455.5860 μs |     2,949.4000 μs |       30632 B |
| ParseSimpleSelect                 |         2.3333 μs |        18.9887 μs |       1.0408 μs |         2.0000 μs |         360 B |
| ParseComplexJoin                  |         5.3667 μs |        13.6929 μs |       0.7506 μs |         5.8000 μs |        2184 B |
| ParseInsertReturning              |         4.8333 μs |        37.5809 μs |       2.0599 μs |         4.6000 μs |        1040 B |
| ParseOnConflictDoUpdate           |         4.9667 μs |        31.8787 μs |       1.7474 μs |         4.5000 μs |        1616 B |
| ParseAutoDialectTopLimitFetch     |         2.2000 μs |        10.9462 μs |       0.6000 μs |         2.2000 μs |         648 B |
| PivotCount                        |     1,433.4333 μs |     3,052.0915 μs |     167.2954 μs |     1,456.0000 μs |       22024 B |
| ReturningInsert                   |   250,015.1000 μs |   165,577.1883 μs |   9,075.8444 μs |   252,781.4000 μs |       33688 B |
| ReturningUpdate                   |   256,497.5500 μs |   133,098.5882 μs |   7,295.5828 μs |   260,338.2500 μs |       38456 B |
| MergeBasic                        |   261,454.3000 μs |   298,455.5737 μs |  16,359.3572 μs |   254,520.1000 μs |       39552 B |
| PartitionPruningSelect            |     1,312.7333 μs |     6,548.7942 μs |     358.9615 μs |     1,259.6000 μs |       23024 B |
| InsertBatch10                     |   270,454.2833 μs |   113,908.9739 μs |   6,243.7353 μs |   270,134.7500 μs |       65088 B |
| BatchInsert10                     |   257,167.6333 μs |   311,872.8301 μs |  17,094.8023 μs |   256,995.2000 μs |       37960 B |
| BatchInsert100                    |   268,078.2333 μs |   178,583.6217 μs |   9,788.7709 μs |   267,683.5000 μs |       87656 B |
| BatchMixedReadWrite               |   260,894.0333 μs |   410,058.7439 μs |  22,476.7035 μs |   273,344.4000 μs |       38320 B |
| BatchScalar                       |   250,209.1000 μs |   390,216.7860 μs |  21,389.0989 μs |   247,369.9000 μs |       55400 B |
| BatchNonQuery                     |   245,946.0167 μs |   412,698.9551 μs |  22,621.4224 μs |   246,168.7500 μs |       40744 B |
| BatchReaderMultiResult            |   257,565.4833 μs |   471,109.6940 μs |  25,823.1121 μs |   267,431.5500 μs |       54984 B |
| BatchTransactionControl           |   244,136.3333 μs |   522,144.8032 μs |  28,620.5187 μs |   229,194.1000 μs |       15048 B |
| ParseMultiStatementBatch          |         5.9167 μs |         8.6216 μs |       0.4726 μs |         5.7500 μs |        2488 B |
| RowCountInBatch                   |   267,790.4333 μs |   450,724.3021 μs |  24,705.7200 μs |   257,593.9000 μs |       35480 B |
| ConnectionOpen                    |     7,666.7333 μs |    14,191.5011 μs |     777.8841 μs |     7,644.7000 μs |       13136 B |
| CreateSchema                      |   329,990.3000 μs | 1,785,255.8449 μs |  97,855.8973 μs |   381,479.2000 μs |        6576 B |
| InsertSingle                      |   444,264.1333 μs | 1,371,386.3382 μs |  75,170.3130 μs |   484,018.2000 μs |       33688 B |
| InsertCustomStartId               |   532,863.9667 μs |   668,295.0338 μs |  36,631.5060 μs |   536,089.4000 μs |       58592 B |
| InsertBatch100                    |   968,227.0000 μs |   282,306.4380 μs |  15,474.1685 μs |   966,296.1000 μs |      378936 B |
| InsertBatch100Parallel            | 1,558,200.2000 μs |   568,986.8128 μs |  31,188.0873 μs | 1,565,886.5000 μs |     1753784 B |
| SelectByPk                        |     2,014.0000 μs |     7,307.2800 μs |     400.5367 μs |     1,912.9000 μs |       22440 B |
| SelectJoin                        |     1,431.2000 μs |     6,136.5790 μs |     336.3666 μs |     1,540.0000 μs |       22168 B |
| UpdateByPk                        |   558,224.8333 μs |   500,340.5541 μs |  27,425.3542 μs |   557,590.4000 μs |       38664 B |
| UpdateDeleteRoundTrip             |   704,582.5833 μs |   785,434.1882 μs |  43,052.2984 μs |   717,920.0500 μs |       60376 B |
| DeleteByPk                        |   539,764.3167 μs |   155,407.5468 μs |   8,518.4121 μs |   541,086.9500 μs |       39472 B |
| ParameterProjection               |   534,831.1667 μs |   632,486.4434 μs |  34,668.7163 μs |   515,251.8000 μs |       77168 B |
| ParameterInsertSingle             |   537,064.2333 μs |   467,375.9594 μs |  25,618.4535 μs |   547,565.5000 μs |       45272 B |
| ParameterSelectByNameMatrix       |     1,818.3667 μs |    10,890.8480 μs |     596.9641 μs |     1,609.5000 μs |       29432 B |
| ParameterSelectByIdMatrix         |     2,346.1333 μs |    30,199.7639 μs |   1,655.3510 μs |     1,623.8000 μs |       29648 B |
| ParameterRoundTripMatrix          |   532,982.2333 μs |   233,840.2194 μs |  12,817.5715 μs |   527,618.2000 μs |       73520 B |
| ParameterTypeMatrix               |   503,793.2000 μs |   429,574.6237 μs |  23,546.4348 μs |   515,472.5000 μs |      101416 B |
| ParameterDateCurrencyMatrix       |   608,881.9167 μs |   561,740.0717 μs |  30,790.8690 μs |   622,226.4500 μs |       45928 B |
| TypedFieldStorageMatrix           |   737,304.2667 μs |   899,505.2765 μs |  49,304.9196 μs |   734,996.6000 μs |      311504 B |
| TypedFieldFunctionMatrix          |   599,842.1667 μs |   705,055.9291 μs |  38,646.4947 μs |   581,060.8000 μs |      124072 B |
| TypedFieldCalculationMatrix       |   577,179.0000 μs |   579,100.1686 μs |  31,742.4345 μs |   578,567.5000 μs |      116024 B |
| TypedFieldAndFunctionBlend        |   597,835.6000 μs |   300,180.4417 μs |  16,453.9030 μs |   607,305.7000 μs |      254208 B |
| TypedFieldCompoundPredicateMatrix |   547,722.7000 μs |   113,108.9560 μs |   6,199.8836 μs |   544,532.1000 μs |       40544 B |
| TypedFieldCastCalculationMatrix   |   597,550.4667 μs |   268,516.1758 μs |  14,718.2777 μs |   589,751.9000 μs |      122448 B |
| TypedFieldNullComparisonMatrix    |   582,846.4000 μs |   467,756.7279 μs |  25,639.3247 μs |   571,914.2000 μs |      105872 B |
| TypedFieldTextLengthMatrix        |   624,432.2000 μs |   534,662.6282 μs |  29,306.6629 μs |   615,864.8000 μs |      109000 B |
| TypedFieldTextCaseMatrix          |   662,879.2000 μs | 1,331,075.1568 μs |  72,960.7212 μs |   688,689.2000 μs |      129008 B |
| TypedFieldPredicateMatrix         |   626,848.2667 μs |   523,208.5743 μs |  28,678.8276 μs |   610,797.6000 μs |       89968 B |
| StoredProcedureCall               |         0.6000 μs |         1.8244 μs |       0.1000 μs |         0.6000 μs |             - |
| RowCountAfterInsert               |   559,506.1000 μs |   233,837.2876 μs |  12,817.4108 μs |   565,540.9000 μs |       11864 B |
| RowCountAfterUpdate               |   574,202.1500 μs |   370,044.9420 μs |  20,283.4120 μs |   578,515.3500 μs |       17680 B |
| RowCountAfterSelect               |     2,377.8667 μs |    12,161.9962 μs |     666.6401 μs |     2,038.6000 μs |       29416 B |
| ExecutionPlan                     |     2,270.4667 μs |     5,391.5649 μs |     295.5299 μs |     2,249.1000 μs |       21720 B |
| ExecutionPlanSelect               |     2,987.0333 μs |    10,857.3576 μs |     595.1284 μs |     2,819.4000 μs |       21720 B |
| ExecutionPlanJoin                 |     2,456.8333 μs |     2,996.4904 μs |     164.2477 μs |     2,383.3000 μs |       22200 B |
| ExecutionPlanDml                  |     5,048.3000 μs |     6,444.1965 μs |     353.2282 μs |     4,915.9000 μs |        3920 B |
| DebugTraceSelect                  |     1,190.8667 μs |     4,383.6125 μs |     240.2806 μs |     1,084.3000 μs |       22104 B |
| DebugTraceBatch                   |    18,419.3667 μs |    69,211.1331 μs |   3,793.6958 μs |    16,964.8000 μs |       13024 B |
| DebugTraceJson                    |        35.5500 μs |       265.7892 μs |      14.5688 μs |        32.0500 μs |         960 B |
| LastExecutionPlansHistory         |     2,774.9667 μs |     8,501.5517 μs |     465.9987 μs |     2,818.8000 μs |       41224 B |
| Upsert                            |   572,176.1000 μs |   408,808.3698 μs |  22,408.1663 μs |   573,398.4000 μs |       39552 B |
| StringAggregate                   |     1,234.7667 μs |     2,980.8039 μs |     163.3879 μs |     1,305.7000 μs |       22120 B |
| DateScalar                        |     1,350.0000 μs |     6,520.8330 μs |     357.4289 μs |     1,181.8000 μs |       21824 B |
| StringAggregateOrdered            |     1,816.6667 μs |    13,254.8875 μs |     726.5451 μs |     1,785.7000 μs |       22120 B |
| StringAggregateDistinct           |     1,348.4667 μs |     7,237.1797 μs |     396.6942 μs |     1,277.1000 μs |       22272 B |
| StringAggregateCustomSeparator    |     1,370.6000 μs |     9,519.2701 μs |     521.7833 μs |     1,199.3000 μs |       22088 B |
| StringAggregateLargeGroup         |     1,684.5333 μs |    14,643.3101 μs |     802.6492 μs |     1,318.9000 μs |       25656 B |
| ParseStringAggregateWithinGroup   |         5.6000 μs |        46.9045 μs |       2.5710 μs |         4.7000 μs |        1144 B |
| SequenceNextValue                 |     2,713.2667 μs |     1,407.6854 μs |      77.1600 μs |     2,714.7000 μs |       41032 B |
| JsonScalarRead                    |     2,895.3333 μs |     4,659.4919 μs |     255.4025 μs |     3,036.8000 μs |       21880 B |
| JsonPathRead                      |     1,753.3667 μs |     4,645.4609 μs |     254.6334 μs |     1,622.8000 μs |       21952 B |
| JsonTypedFieldMatrix              |   636,835.6000 μs | 1,915,959.6648 μs | 105,020.2148 μs |   611,812.2000 μs |      138056 B |
| ParseJsonExtract                  |        11.6333 μs |       195.1510 μs |      10.6969 μs |         8.3000 μs |         800 B |
| JsonInsertCast                    |     2,928.7667 μs |     4,706.4623 μs |     257.9771 μs |     2,828.1000 μs |       21712 B |
| CreateTableWithFK                 | 1,325,776.3167 μs | 3,013,926.5846 μs | 165,203.4868 μs | 1,287,933.2500 μs |       20656 B |
| CreateTableWithFKInsert           | 1,028,610.1667 μs |   407,434.2911 μs |  22,332.8484 μs | 1,029,210.3000 μs |       18696 B |
| DropTable                         |   479,571.6667 μs |   278,874.1566 μs |  15,286.0336 μs |   475,986.0000 μs |        6368 B |
| TempTableCreateAndUse             |    37,050.6000 μs |    76,616.5868 μs |   4,199.6137 μs |    39,409.1000 μs |       37096 B |
| TempTableCrossConnectionIsolation |     9,645.0833 μs |     7,454.7262 μs |     408.6187 μs |     9,590.2500 μs |       42464 B |
| ResetVolatileData                 |    12,934.2000 μs |     6,305.6394 μs |     345.6334 μs |    13,132.4000 μs |       16184 B |
| ResetAllVolatileData              |    10,665.6000 μs |     9,866.8873 μs |     540.8374 μs |    10,633.0000 μs |       16184 B |
| ConnectionReopenAfterClose        |    10,981.8167 μs |    12,773.2329 μs |     700.1440 μs |    11,132.3500 μs |       15136 B |
| FluentSchemaBuild                 |         1.1500 μs |         6.3198 μs |       0.3464 μs |         0.9500 μs |         216 B |
| FluentSeed100                     |        10.7667 μs |       123.7932 μs |       6.7855 μs |         7.0000 μs |        8040 B |
| FluentSeed1000                    |        57.0000 μs |       449.3551 μs |      24.6307 μs |        48.3000 μs |       80040 B |
| FluentScenarioCompose             |         4.6667 μs |        44.1382 μs |       2.4194 μs |         3.8000 μs |        1320 B |
| SchemaSnapshotExport              |         4.9333 μs |        38.4563 μs |       2.1079 μs |         5.5000 μs |         264 B |
| SchemaSnapshotToJson              |        13.6333 μs |       162.3725 μs |       8.9002 μs |         8.9000 μs |         344 B |
| SchemaSnapshotLoadJson            |         7.0167 μs |        54.6500 μs |       2.9956 μs |         6.1500 μs |         368 B |
| SchemaSnapshotApply               |        12.3333 μs |        87.9554 μs |       4.8211 μs |         9.6000 μs |         264 B |
| SchemaSnapshotRoundTrip           |        27.9000 μs |       327.9357 μs |      17.9753 μs |        19.8000 μs |        1040 B |
| SchemaSnapshotCompare             |        54.7667 μs |       582.6844 μs |      31.9389 μs |        67.1000 μs |        4856 B |
| TemporalCurrentTimestamp          |     1,341.7333 μs |     4,002.7211 μs |     219.4027 μs |     1,314.7000 μs |       21824 B |
| TemporalDateAdd                   |     1,565.9333 μs |    10,526.3567 μs |     576.9851 μs |     1,241.7000 μs |       21736 B |
| TemporalNowWhere                  |     2,082.9667 μs |    12,008.3614 μs |     658.2188 μs |     2,017.2000 μs |       21936 B |
| TemporalNowOrderBy                |     2,516.4333 μs |    13,905.8859 μs |     762.2285 μs |     2,325.1000 μs |       22040 B |
| TemporalFieldMatrix               |   479,300.0500 μs | 1,062,165.2067 μs |  58,220.8593 μs |   447,078.2500 μs |      105696 B |
| TemporalComparisonMatrix          |   489,796.8333 μs |   686,746.6001 μs |  37,642.8986 μs |   488,878.7000 μs |       83736 B |
| TemporalArithmeticMatrix          |   522,797.5667 μs |   817,515.2104 μs |  44,810.7674 μs |   520,987.8000 μs |       93912 B |
| TransactionCommit                 |   464,102.1333 μs |   749,060.2120 μs |  41,058.5180 μs |   454,232.0000 μs |       35784 B |
| TransactionRollback               |   471,230.2000 μs |   176,101.6266 μs |   9,652.7244 μs |   469,330.9000 μs |       35784 B |
| TransactionalUpdateDeleteCommit   |   510,949.7500 μs |   354,218.5080 μs |  19,415.9118 μs |   514,502.3500 μs |       60744 B |
| ParameterTransactionCommit        |   490,272.2333 μs |   630,423.0548 μs |  34,555.6150 μs |   502,435.2000 μs |      164400 B |
| ParameterTransactionRollback      |   493,365.2667 μs |   344,597.5993 μs |  18,888.5573 μs |   501,118.6000 μs |       91256 B |
| SavepointCreate                   |     1,767.8000 μs |     6,507.4034 μs |     356.6927 μs |     1,640.4000 μs |        3680 B |
| RollbackToSavepoint               |   495,223.0000 μs | 1,041,631.1841 μs |  57,095.3203 μs |   467,312.8000 μs |       43648 B |
| ReleaseSavepoint                  |     1,948.5667 μs |     3,325.0736 μs |     182.2585 μs |     1,993.0000 μs |        6008 B |
| NestedSavepointFlow               |   561,746.4333 μs |   442,466.0870 μs |  24,253.0594 μs |   573,798.8000 μs |       51304 B |
| TempTableRollback                 |     4,186.8000 μs |     6,299.9008 μs |     345.3188 μs |     4,348.5000 μs |       27232 B |
