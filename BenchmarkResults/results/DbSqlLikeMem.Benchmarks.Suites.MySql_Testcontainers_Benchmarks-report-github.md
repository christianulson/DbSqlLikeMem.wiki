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
| Method                            | Mean [μs]         | Error [μs]        | StdDev [μs]    | Median [μs]       | Allocated [B] |
|---------------------------------- |------------------:|------------------:|---------------:|------------------:|--------------:|
| CteSimple                         |       900.5000 μs |     4,033.9296 μs |    221.1133 μs |       787.2000 μs |        3920 B |
| WindowRowNumber                   |     1,137.1667 μs |     2,473.7750 μs |    135.5960 μs |     1,106.1000 μs |        4856 B |
| WindowLag                         |     1,985.0000 μs |    11,275.3938 μs |    618.0424 μs |     1,715.7000 μs |        4480 B |
| WindowLead                        |     1,195.1333 μs |     4,761.6383 μs |    261.0015 μs |     1,118.4000 μs |        4496 B |
| WindowRankDenseRank               |        76.9333 μs |       723.5478 μs |     39.6601 μs |        60.9000 μs |        8376 B |
| WindowFirstLastValue              |       140.2333 μs |     1,367.7808 μs |     74.9727 μs |        97.7000 μs |        3512 B |
| WindowNtile                       |        74.7333 μs |       557.4117 μs |     30.5536 μs |        59.6000 μs |        3184 B |
| WindowPercentRankCumeDist         |       107.3000 μs |       716.4303 μs |     39.2700 μs |        86.4000 μs |        7824 B |
| WindowNthValue                    |        93.6333 μs |       626.6668 μs |     34.3497 μs |        91.5000 μs |        3288 B |
| SelectExistsPredicate             |       751.1333 μs |     1,672.0412 μs |     91.6502 μs |       723.2000 μs |        4544 B |
| SelectNotExistsPredicate          |     1,183.8000 μs |     3,752.6326 μs |    205.6945 μs |     1,067.4000 μs |        4704 B |
| SelectLeftJoinAntiJoin            |       978.3000 μs |     4,737.5417 μs |    259.6807 μs |     1,070.5000 μs |        4704 B |
| SelectCorrelatedCount             |     1,278.1667 μs |     6,123.7134 μs |    335.6614 μs |     1,146.5000 μs |        5304 B |
| SelectScalarCaseMatrix            |     1,510.6667 μs |     5,754.6642 μs |    315.4326 μs |     1,454.8000 μs |       30552 B |
| GroupByHaving                     |     1,616.0333 μs |    12,119.8509 μs |    664.3299 μs |     1,745.5000 μs |        4216 B |
| UnionAllProjection                |     1,182.6500 μs |     9,107.7390 μs |    499.2259 μs |     1,010.1500 μs |        4208 B |
| UnionDistinctProjection           |       973.4333 μs |     2,319.5904 μs |    127.1446 μs |       985.7000 μs |        4336 B |
| DistinctProjection                |       896.3333 μs |     4,374.6493 μs |    239.7893 μs |       823.1000 μs |        3808 B |
| MultiJoinAggregate                |       896.3667 μs |       436.6098 μs |     23.9321 μs |       903.8000 μs |        6096 B |
| SelectScalarSubquery              |     1,112.6333 μs |     2,022.7462 μs |    110.8735 μs |     1,073.8000 μs |        2992 B |
| SelectInSubquery                  |       925.3000 μs |     4,054.9176 μs |    222.2637 μs |       801.3000 μs |        4552 B |
| SelectNotInSubquery               |     1,328.9333 μs |     3,936.5060 μs |    215.7732 μs |     1,316.4000 μs |        4712 B |
| SelectBetweenLikeOrderByMatrix    |     1,008.4333 μs |     2,131.2833 μs |    116.8228 μs |       955.9000 μs |       11248 B |
| CrossApplyProjection              |     1,465.0667 μs |     6,679.1724 μs |    366.1080 μs |     1,454.8000 μs |        5512 B |
| OuterApplyProjection              |     1,367.7000 μs |    10,886.6449 μs |    596.7337 μs |     1,642.3000 μs |        5688 B |
| PagedNameProjection               |     1,045.0333 μs |     8,496.5923 μs |    465.7269 μs |       899.3000 μs |       11080 B |
| ParseSimpleSelect                 |         5.2667 μs |        43.5308 μs |      2.3861 μs |         4.2000 μs |         360 B |
| ParseComplexJoin                  |         6.1000 μs |        16.2154 μs |      0.8888 μs |         5.8000 μs |        2184 B |
| ParseInsertReturning              |         4.7000 μs |        32.4308 μs |      1.7776 μs |         5.3000 μs |        1040 B |
| ParseOnConflictDoUpdate           |         4.6667 μs |        22.0691 μs |      1.2097 μs |         5.1000 μs |        1616 B |
| ParseAutoDialectTopLimitFetch     |         4.7000 μs |        17.4034 μs |      0.9539 μs |         4.6000 μs |         648 B |
| PivotCount                        |     1,680.4333 μs |     5,443.9807 μs |    298.4030 μs |     1,716.1000 μs |        3192 B |
| ReturningInsert                   |   128,089.2333 μs |   248,646.3090 μs | 13,629.1433 μs |   121,487.5000 μs |       14688 B |
| ReturningUpdate                   |   140,532.6667 μs |    47,787.4482 μs |  2,619.3913 μs |   141,188.1000 μs |       19352 B |
| MergeBasic                        |   138,603.0333 μs |   125,947.7742 μs |  6,903.6225 μs |   136,664.8000 μs |       19384 B |
| PartitionPruningSelect            |     1,202.7667 μs |     4,781.5959 μs |    262.0954 μs |     1,053.4000 μs |        4312 B |
| InsertBatch10                     |   229,871.4333 μs | 1,227,829.4392 μs | 67,301.4750 μs |   205,870.8000 μs |       72032 B |
| BatchInsert10                     |   120,347.6333 μs |   142,490.7774 μs |  7,810.4004 μs |   120,841.1000 μs |       51400 B |
| BatchInsert100                    |   135,173.0667 μs |   371,474.0831 μs | 20,361.7481 μs |   131,119.5000 μs |       50824 B |
| BatchMixedReadWrite               |   121,535.7333 μs |   247,941.8262 μs | 13,590.5282 μs |   125,164.0000 μs |       19152 B |
| BatchScalar                       |   137,991.3000 μs |   407,588.1899 μs | 22,341.2841 μs |   133,392.3000 μs |       19656 B |
| BatchNonQuery                     |   122,343.2167 μs |    99,524.0792 μs |  5,455.2506 μs |   123,481.1500 μs |       21536 B |
| BatchReaderMultiResult            |   133,539.3667 μs |   389,923.8360 μs | 21,373.0413 μs |   128,038.7000 μs |       18992 B |
| BatchTransactionControl           |   114,748.4667 μs |    52,194.9036 μs |  2,860.9788 μs |   114,033.9000 μs |       14616 B |
| ParseMultiStatementBatch          |         7.7000 μs |        55.4861 μs |      3.0414 μs |         6.2000 μs |        2488 B |
| RowCountInBatch                   |   133,696.0667 μs |   227,190.9578 μs | 12,453.1031 μs |   131,065.8000 μs |       50696 B |
| ConnectionOpen                    |     7,659.8500 μs |    40,339.9470 μs |  2,211.1686 μs |     6,395.2500 μs |       50344 B |
| CreateSchema                      |    98,526.5667 μs |   119,339.6057 μs |  6,541.4065 μs |   101,420.1000 μs |        6608 B |
| InsertSingle                      |   112,044.9833 μs |   106,099.1422 μs |  5,815.6520 μs |   111,836.5500 μs |       14688 B |
| InsertCustomStartId               |   130,706.5500 μs |   250,995.8486 μs | 13,757.9295 μs |   134,940.5500 μs |       21424 B |
| InsertBatch100                    | 1,086,134.1667 μs | 1,226,108.7148 μs | 67,207.1562 μs | 1,068,492.3000 μs |      276064 B |
| InsertBatch100Parallel            |   225,385.0667 μs |   174,663.9340 μs |  9,573.9196 μs |   225,609.3000 μs |     5880656 B |
| SelectByPk                        |     1,316.7333 μs |     7,997.7653 μs |    438.3845 μs |     1,272.4000 μs |        3752 B |
| SelectJoin                        |       835.3000 μs |     2,863.7781 μs |    156.9733 μs |       798.2000 μs |        3304 B |
| UpdateByPk                        |   119,713.6333 μs |   259,076.1651 μs | 14,200.8389 μs |   125,103.1000 μs |       19352 B |
| UpdateDeleteRoundTrip             |   143,613.5000 μs |   116,508.6407 μs |  6,386.2318 μs |   142,757.9000 μs |       24168 B |
| DeleteByPk                        |   135,793.6500 μs |   270,672.5367 μs | 14,836.4751 μs |   143,010.1500 μs |       19464 B |
| ParameterProjection               |    95,710.0667 μs |   173,496.5716 μs |  9,509.9326 μs |    97,660.0000 μs |       30768 B |
| ParameterInsertSingle             |    99,703.9000 μs |   303,789.1665 μs | 16,651.7094 μs |    99,683.5000 μs |       23488 B |
| ParameterSelectByNameMatrix       |     1,250.6667 μs |     3,882.0654 μs |    212.7891 μs |     1,201.3000 μs |        9176 B |
| ParameterSelectByIdMatrix         |     1,048.1333 μs |     3,267.7957 μs |    179.1189 μs |     1,129.3000 μs |        9168 B |
| ParameterRoundTripMatrix          |   119,802.0667 μs |   323,028.6089 μs | 17,706.2881 μs |   117,815.4000 μs |       41608 B |
| ParameterTypeMatrix               |   104,675.9667 μs |   139,818.3918 μs |  7,663.9179 μs |   102,609.3000 μs |       60064 B |
| ParameterDateCurrencyMatrix       |    90,650.6000 μs |   273,517.2819 μs | 14,992.4052 μs |    86,680.8000 μs |       24288 B |
| TypedFieldStorageMatrix           |   148,799.9000 μs |   535,423.3406 μs | 29,348.3601 μs |   150,424.9000 μs |      209288 B |
| TypedFieldFunctionMatrix          |   136,228.4667 μs |   293,023.5487 μs | 16,061.6095 μs |   131,765.1000 μs |       89104 B |
| TypedFieldCalculationMatrix       |   125,053.3000 μs |   222,502.2625 μs | 12,196.0999 μs |   119,553.5000 μs |       80432 B |
| TypedFieldAndFunctionBlend        |   139,481.2833 μs |   261,638.3088 μs | 14,341.2786 μs |   145,626.2500 μs |       48168 B |
| TypedFieldCompoundPredicateMatrix |   132,324.5667 μs |   177,759.9444 μs |  9,743.6224 μs |   133,952.0000 μs |       20416 B |
| TypedFieldCastCalculationMatrix   |   140,270.3333 μs |    47,653.9770 μs |  2,612.0753 μs |   140,974.7000 μs |       87840 B |
| TypedFieldNullComparisonMatrix    |   127,329.6167 μs |    51,419.7574 μs |  2,818.4904 μs |   126,066.3500 μs |       72848 B |
| TypedFieldTextLengthMatrix        |   117,555.3333 μs |   110,992.5272 μs |  6,083.8750 μs |   114,274.5000 μs |       77320 B |
| TypedFieldTextCaseMatrix          |   127,868.3333 μs |    47,722.0517 μs |  2,615.8067 μs |   128,506.8000 μs |       94600 B |
| TypedFieldPredicateMatrix         |   135,086.3333 μs |   155,474.0595 μs |  8,522.0579 μs |   135,099.7000 μs |       60840 B |
| StoredProcedureCall               |         0.4000 μs |         4.8268 μs |      0.2646 μs |         0.3000 μs |             - |
| RowCountAfterInsert               |    90,445.2333 μs |   208,006.7580 μs | 11,401.5523 μs |    92,639.0000 μs |       11656 B |
| RowCountAfterUpdate               |   112,320.4333 μs |    52,541.8902 μs |  2,879.9983 μs |   113,002.9000 μs |       16944 B |
| RowCountAfterSelect               |       945.1333 μs |     4,497.5281 μs |    246.5247 μs |       994.1000 μs |        3304 B |
| ExecutionPlan                     |     1,150.3167 μs |     4,722.3876 μs |    258.8500 μs |     1,074.3500 μs |        3112 B |
| ExecutionPlanSelect               |       982.8500 μs |     5,815.4944 μs |    318.7669 μs |       840.0500 μs |        3112 B |
| ExecutionPlanJoin                 |     1,591.0667 μs |     9,307.8853 μs |    510.1966 μs |     1,861.2000 μs |        3112 B |
| ExecutionPlanDml                  |     9,450.5333 μs |    23,567.1689 μs |  1,291.7961 μs |     9,418.6000 μs |        3144 B |
| DebugTraceSelect                  |     1,305.3833 μs |    10,249.5072 μs |    561.8101 μs |     1,259.4500 μs |        3368 B |
| DebugTraceBatch                   |    35,510.3667 μs |    48,035.2075 μs |  2,632.9718 μs |    35,643.4000 μs |       11392 B |
| DebugTraceJson                    |        33.0667 μs |        57.7013 μs |      3.1628 μs |        32.1000 μs |         960 B |
| LastExecutionPlansHistory         |     2,998.9333 μs |     4,166.5501 μs |    228.3827 μs |     2,956.1000 μs |        5608 B |
| Upsert                            |   111,719.2667 μs |    20,039.6258 μs |  1,098.4395 μs |   112,008.0000 μs |       19088 B |
| StringAggregate                   |       688.5000 μs |       725.6256 μs |     39.7740 μs |       707.4000 μs |        3304 B |
| DateScalar                        |     1,190.2667 μs |     5,633.5068 μs |    308.7915 μs |     1,259.0000 μs |        2952 B |
| StringAggregateOrdered            |       798.5000 μs |     2,175.4505 μs |    119.2438 μs |       747.9000 μs |        3032 B |
| StringAggregateDistinct           |     1,046.5667 μs |     5,996.1270 μs |    328.6680 μs |       915.2000 μs |        3376 B |
| StringAggregateCustomSeparator    |       784.1000 μs |     3,550.8059 μs |    194.6317 μs |       685.5000 μs |        3296 B |
| StringAggregateLargeGroup         |     1,197.8667 μs |     5,471.8159 μs |    299.9287 μs |     1,244.9000 μs |        6536 B |
| ParseStringAggregateWithinGroup   |         4.2667 μs |        21.7654 μs |      1.1930 μs |         4.8000 μs |        1144 B |
| JsonScalarRead                    |     1,000.4333 μs |     8,249.8114 μs |    452.2000 μs |     1,000.5000 μs |        3040 B |
| JsonPathRead                      |     1,185.1667 μs |     7,335.5316 μs |    402.0852 μs |     1,398.0000 μs |        2768 B |
| JsonTypedFieldMatrix              |   130,354.9000 μs |   141,605.4877 μs |  7,761.8746 μs |   134,779.2000 μs |       85432 B |
| ParseJsonExtract                  |         5.4333 μs |         5.8645 μs |      0.3215 μs |         5.3000 μs |         800 B |
| JsonInsertCast                    |     1,185.2833 μs |    10,941.0150 μs |    599.7140 μs |       891.4500 μs |        2736 B |
| CreateTableWithFK                 |   210,956.5667 μs |   154,974.9799 μs |  8,494.7016 μs |   209,339.7000 μs |       14552 B |
| CreateTableWithFKInsert           |   210,668.4833 μs |   136,075.7849 μs |  7,458.7730 μs |   214,759.9500 μs |       14664 B |
| DropTable                         |   105,216.8667 μs |   194,584.9341 μs | 10,665.8569 μs |   102,064.5000 μs |        6504 B |
| TempTableCreateAndUse             |     9,079.8333 μs |     6,530.8120 μs |    357.9758 μs |     9,084.8000 μs |       10376 B |
| TempTableCrossConnectionIsolation |    10,429.2000 μs |    18,924.2812 μs |  1,037.3037 μs |     9,952.2000 μs |       77056 B |
| ResetVolatileData                 |    13,567.8667 μs |     6,314.5046 μs |    346.1193 μs |    13,718.2000 μs |       91448 B |
| ResetAllVolatileData              |    12,482.1667 μs |    10,584.1281 μs |    580.1518 μs |    12,738.5000 μs |       91448 B |
| ConnectionReopenAfterClose        |    12,209.2667 μs |    11,096.6327 μs |    608.2439 μs |    12,451.1000 μs |       90448 B |
| FluentSchemaBuild                 |         1.9000 μs |         7.9523 μs |      0.4359 μs |         1.7000 μs |         216 B |
| FluentSeed100                     |        12.5167 μs |        77.5805 μs |      4.2525 μs |        10.8500 μs |        8040 B |
| FluentSeed1000                    |        71.7333 μs |       714.7846 μs |     39.1798 μs |        62.2000 μs |       80040 B |
| FluentScenarioCompose             |         6.7667 μs |        30.1067 μs |      1.6503 μs |         6.3000 μs |        1320 B |
| SchemaSnapshotExport              |         4.9333 μs |        22.8107 μs |      1.2503 μs |         4.9000 μs |         192 B |
| SchemaSnapshotToJson              |        24.2333 μs |       235.1412 μs |     12.8889 μs |        17.4000 μs |         280 B |
| SchemaSnapshotLoadJson            |        13.4333 μs |        32.6524 μs |      1.7898 μs |        13.0000 μs |         368 B |
| SchemaSnapshotApply               |         8.9333 μs |         8.2266 μs |      0.4509 μs |         8.9000 μs |         192 B |
| SchemaSnapshotRoundTrip           |        40.8667 μs |       215.6338 μs |     11.8196 μs |        34.6000 μs |        1040 B |
| SchemaSnapshotCompare             |        26.2000 μs |       275.6614 μs |     15.1099 μs |        21.1000 μs |        4816 B |
| TemporalCurrentTimestamp          |       774.2000 μs |     4,485.5215 μs |    245.8666 μs |       672.5000 μs |        2952 B |
| TemporalDateAdd                   |       755.9667 μs |     3,186.5534 μs |    174.6657 μs |       671.6000 μs |        2952 B |
| TemporalNowWhere                  |     1,378.3500 μs |     4,946.3059 μs |    271.1237 μs |     1,303.4500 μs |        3160 B |
| TemporalNowOrderBy                |       818.1000 μs |     3,025.2972 μs |    165.8267 μs |       831.0000 μs |        3264 B |
| TemporalFieldMatrix               |   134,350.7000 μs |   289,137.0578 μs | 15,848.5779 μs |   137,550.4000 μs |       74360 B |
| TemporalComparisonMatrix          |   131,683.7000 μs |   197,976.9856 μs | 10,851.7867 μs |   136,013.7000 μs |       54416 B |
| TemporalArithmeticMatrix          |   139,014.5667 μs |    99,527.9777 μs |  5,455.4643 μs |   137,690.8000 μs |       62184 B |
| TransactionCommit                 |   109,690.3667 μs |   107,266.4212 μs |  5,879.6345 μs |   111,036.8000 μs |       14112 B |
| TransactionRollback               |   111,729.0000 μs |   126,230.8610 μs |  6,919.1395 μs |   108,181.8000 μs |       14112 B |
| TransactionalUpdateDeleteCommit   |   151,760.6667 μs |   198,442.7379 μs | 10,877.3161 μs |   145,644.3000 μs |       24576 B |
| ParameterTransactionCommit        |   115,466.0000 μs |    65,318.2905 μs |  3,580.3159 μs |   117,263.0000 μs |       87360 B |
| ParameterTransactionRollback      |   119,692.6000 μs |    76,846.1157 μs |  4,212.1949 μs |   121,877.1000 μs |       39968 B |
| SavepointCreate                   |     1,284.9667 μs |     1,033.6326 μs |     56.6569 μs |     1,263.6000 μs |        1200 B |
| RollbackToSavepoint               |   113,651.5000 μs |   152,031.5323 μs |  8,333.3613 μs |   116,500.8000 μs |       16040 B |
| ReleaseSavepoint                  |     2,217.2333 μs |     1,177.2748 μs |     64.5304 μs |     2,190.1000 μs |        1720 B |
| NestedSavepointFlow               |   133,054.7333 μs |   268,476.9964 μs | 14,716.1302 μs |   124,905.2000 μs |       17968 B |
| TempTableRollback                 |     2,972.2333 μs |    10,077.3304 μs |    552.3725 μs |     2,809.1000 μs |        8192 B |
