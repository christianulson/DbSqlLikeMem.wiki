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
| Method                            | Mean [μs]         | Error [μs]         | StdDev [μs]     | Median [μs]       | Gen0      | Allocated [B] |
|---------------------------------- |------------------:|-------------------:|----------------:|------------------:|----------:|--------------:|
| CteSimple                         |     6,392.4333 μs |     11,669.3137 μs |     639.6345 μs |     6,446.0000 μs |         - |       14776 B |
| WindowRowNumber                   |     6,685.0000 μs |     10,258.0724 μs |     562.2796 μs |     6,597.5000 μs |         - |       16784 B |
| WindowLag                         |     8,937.0667 μs |     25,111.7016 μs |   1,376.4571 μs |     8,255.8000 μs |         - |       16440 B |
| WindowLead                        |     6,060.8000 μs |      9,043.3625 μs |     495.6972 μs |     6,320.7000 μs |         - |       16456 B |
| WindowRankDenseRank               |       299.2000 μs |      1,839.0242 μs |     100.8031 μs |       261.1000 μs |         - |       46120 B |
| WindowFirstLastValue              |       164.3000 μs |      2,225.0544 μs |     121.9627 μs |       102.4000 μs |         - |        5304 B |
| WindowNtile                       |       146.1000 μs |        824.5053 μs |      45.1939 μs |       126.4000 μs |         - |        8472 B |
| WindowPercentRankCumeDist         |       544.9000 μs |      8,027.4915 μs |     440.0139 μs |       330.7000 μs |         - |       69304 B |
| WindowNthValue                    |       413.8333 μs |      9,067.6723 μs |     497.0297 μs |       144.5000 μs |         - |        6432 B |
| SelectExistsPredicate             |     6,674.3000 μs |      9,819.8887 μs |     538.2612 μs |     6,738.3000 μs |         - |       16496 B |
| SelectNotExistsPredicate          |     8,091.9667 μs |      5,822.6627 μs |     319.1598 μs |     7,969.1000 μs |         - |       15944 B |
| SelectLeftJoinAntiJoin            |     7,060.3000 μs |      7,749.2127 μs |     424.7605 μs |     7,188.9000 μs |         - |       15928 B |
| SelectCorrelatedCount             |     6,610.1333 μs |     10,249.0604 μs |     561.7856 μs |     6,499.8000 μs |         - |       18032 B |
| SelectScalarCaseMatrix            |     8,225.8000 μs |     21,156.9163 μs |   1,159.6820 μs |     7,849.1000 μs |         - |       45704 B |
| GroupByHaving                     |    11,402.1500 μs |     80,952.7350 μs |   4,437.2926 μs |    10,699.7500 μs |         - |       15456 B |
| UnionAllProjection                |     6,459.2333 μs |     11,990.4476 μs |     657.2369 μs |     6,631.9000 μs |         - |       15776 B |
| UnionDistinctProjection           |     7,588.4333 μs |     26,985.3970 μs |   1,479.1607 μs |     7,166.2000 μs |         - |       16392 B |
| DistinctProjection                |     7,096.1167 μs |     22,675.0144 μs |   1,242.8941 μs |     7,726.4500 μs |         - |       15160 B |
| MultiJoinAggregate                |     7,676.0000 μs |     35,751.0842 μs |   1,959.6376 μs |     7,324.5000 μs |         - |       19248 B |
| SelectScalarSubquery              |     5,525.7333 μs |      2,535.9813 μs |     139.0057 μs |     5,592.9000 μs |         - |       16400 B |
| SelectInSubquery                  |     7,148.9000 μs |     15,904.2201 μs |     871.7640 μs |     6,770.0000 μs |         - |       16328 B |
| SelectNotInSubquery               |     5,755.9667 μs |      7,640.0198 μs |     418.7753 μs |     5,518.6000 μs |         - |       15776 B |
| SelectBetweenLikeOrderByMatrix    |     8,187.6333 μs |     11,301.4495 μs |     619.4706 μs |     8,341.6000 μs |         - |       23784 B |
| CrossApplyProjection              |     8,553.9667 μs |      5,934.9340 μs |     325.3138 μs |     8,563.9000 μs |         - |       18280 B |
| OuterApplyProjection              |     6,547.9000 μs |      7,005.2975 μs |     383.9840 μs |     6,542.0000 μs |         - |       18440 B |
| PagedNameProjection               |     5,498.7000 μs |      3,782.7148 μs |     207.3434 μs |     5,611.8000 μs |         - |       23816 B |
| ParseSimpleSelect                 |         5.1500 μs |         72.2645 μs |       3.9611 μs |         4.3500 μs |         - |         360 B |
| ParseComplexJoin                  |         6.1000 μs |         17.5936 μs |       0.9644 μs |         5.7000 μs |         - |        2184 B |
| ParseInsertReturning              |         4.5333 μs |         37.5809 μs |       2.0599 μs |         5.3000 μs |         - |        1040 B |
| ParseOnConflictDoUpdate           |         7.7667 μs |         36.9557 μs |       2.0257 μs |         8.4000 μs |         - |        1616 B |
| ParseAutoDialectTopLimitFetch     |         4.3833 μs |          6.9070 μs |       0.3786 μs |         4.5500 μs |         - |         648 B |
| PivotCount                        |     6,134.6667 μs |     12,136.4157 μs |     665.2379 μs |     6,037.1000 μs |         - |       16184 B |
| ReturningInsert                   |   284,339.7000 μs |    113,936.6673 μs |   6,245.2532 μs |   282,308.5000 μs |         - |       60808 B |
| ReturningUpdate                   |   297,958.8000 μs |    257,352.9166 μs |  14,106.3818 μs |   292,534.4000 μs |         - |       87008 B |
| MergeBasic                        |   301,698.4333 μs |    132,012.4863 μs |   7,236.0499 μs |   299,950.0000 μs |         - |       88160 B |
| PartitionPruningSelect            |     6,041.5333 μs |     10,936.3036 μs |     599.4557 μs |     6,265.7000 μs |         - |       17192 B |
| InsertBatch10                     |   478,902.0000 μs |    983,403.0118 μs |  53,903.6376 μs |   460,598.6000 μs |         - |      189432 B |
| BatchInsert10                     |   432,265.5000 μs |    534,710.7342 μs |  29,309.2998 μs |   416,904.0000 μs |         - |       61952 B |
| BatchInsert100                    |   400,868.7333 μs |    742,731.4780 μs |  40,711.6187 μs |   391,207.6000 μs |         - |      111376 B |
| BatchMixedReadWrite               |   413,609.6000 μs |    394,311.7233 μs |  21,613.5562 μs |   411,085.7000 μs |         - |       70232 B |
| BatchScalar                       |   444,151.3167 μs |    135,455.3377 μs |   7,424.7642 μs |   441,981.5500 μs |         - |       80568 B |
| BatchNonQuery                     |   455,923.1333 μs |    505,229.8086 μs |  27,693.3507 μs |   470,685.5000 μs |         - |       77880 B |
| BatchReaderMultiResult            |   489,143.2333 μs |    188,948.3398 μs |  10,356.8961 μs |   494,989.7000 μs |         - |       88776 B |
| BatchTransactionControl           |   508,117.6667 μs |  1,402,051.1498 μs |  76,851.1548 μs |   474,963.5000 μs |         - |       49224 B |
| ParseMultiStatementBatch          |         5.2000 μs |         39.2558 μs |       2.1517 μs |         5.3000 μs |         - |        2488 B |
| RowCountInBatch                   |   485,122.3000 μs |    676,824.3167 μs |  37,099.0248 μs |   488,592.5000 μs |         - |       74408 B |
| ConnectionOpen                    |   110,001.0667 μs |    154,476.4296 μs |   8,467.3744 μs |   106,534.2000 μs |         - |      152968 B |
| CreateSchema                      |   438,351.4333 μs |    254,834.4985 μs |  13,968.3388 μs |   446,038.1000 μs |         - |       27624 B |
| InsertSingle                      |   603,684.4667 μs |  1,099,913.4041 μs |  60,289.9654 μs |   608,017.9000 μs |         - |       59856 B |
| InsertCustomStartId               |   521,614.2833 μs |    656,553.1462 μs |  35,987.8935 μs |   528,445.8500 μs |         - |      103016 B |
| InsertBatch100                    | 2,028,077.7333 μs |    364,596.3918 μs |  19,984.7586 μs | 2,038,250.7000 μs |         - |     1486424 B |
| InsertBatch100Parallel            | 8,598,128.0667 μs | 15,340,388.6744 μs | 840,858.4705 μs | 8,389,308.4000 μs | 1000.0000 |    17639584 B |
| SelectByPk                        |     8,589.4333 μs |     30,380.2389 μs |   1,665.2434 μs |     8,609.8000 μs |         - |       14928 B |
| SelectJoin                        |     7,826.1000 μs |      4,854.7393 μs |     266.1046 μs |     7,872.9000 μs |         - |       16880 B |
| UpdateByPk                        |   469,046.1333 μs |    583,641.0465 μs |  31,991.3353 μs |   452,115.4000 μs |         - |       88640 B |
| UpdateDeleteRoundTrip             |   472,917.3333 μs |    636,054.7968 μs |  34,864.3098 μs |   483,442.0000 μs |         - |      134456 B |
| DeleteByPk                        |   454,772.7500 μs |    364,333.1835 μs |  19,970.3313 μs |   464,637.3500 μs |         - |       87416 B |
| ParameterProjection               |         0.3000 μs |          4.8268 μs |       0.2646 μs |         0.4000 μs |         - |             - |
| ParameterInsertSingle             |   450,383.6667 μs |    341,466.7312 μs |  18,716.9438 μs |   453,718.4000 μs |         - |       71648 B |
| ParameterSelectByNameMatrix       |     6,088.4333 μs |     28,983.9412 μs |   1,588.7076 μs |     5,177.6000 μs |         - |       23432 B |
| ParameterSelectByIdMatrix         |     6,474.2333 μs |      4,959.4325 μs |     271.8432 μs |     6,368.8000 μs |         - |       23200 B |
| ParameterRoundTripMatrix          |   465,316.0333 μs |    201,148.9268 μs |  11,025.6515 μs |   464,221.1000 μs |         - |       94248 B |
| ParameterTypeMatrix               |         0.4667 μs |          6.4070 μs |       0.3512 μs |         0.5000 μs |         - |             - |
| ParameterDateCurrencyMatrix       |   441,227.5333 μs |    572,661.2332 μs |  31,389.4947 μs |   426,395.3000 μs |         - |       62536 B |
| TypedFieldStorageMatrix           |         0.4000 μs |          4.8268 μs |       0.2646 μs |         0.5000 μs |         - |             - |
| TypedFieldFunctionMatrix          |   477,396.0667 μs |    575,793.3314 μs |  31,561.1755 μs |   464,721.5000 μs |         - |      164976 B |
| TypedFieldCalculationMatrix       |   438,083.9000 μs |    538,589.3451 μs |  29,521.8995 μs |   442,800.1000 μs |         - |      155608 B |
| TypedFieldAndFunctionBlend        |   481,530.3833 μs |    704,272.9205 μs |  38,603.5754 μs |   502,630.4500 μs |         - |      272272 B |
| TypedFieldCompoundPredicateMatrix |   434,947.0333 μs |    744,421.3775 μs |  40,804.2478 μs |   443,059.3000 μs |         - |       89480 B |
| TypedFieldCastCalculationMatrix   |   415,909.7000 μs |    206,530.5306 μs |  11,320.6353 μs |   420,478.7000 μs |         - |      163616 B |
| TypedFieldNullComparisonMatrix    |   474,459.5500 μs |    282,135.8046 μs |  15,464.8155 μs |   483,178.3500 μs |         - |      149528 B |
| TypedFieldTextLengthMatrix        |   664,068.5333 μs |  3,050,741.6995 μs | 167,221.4475 μs |   640,192.2000 μs |         - |      153784 B |
| TypedFieldTextCaseMatrix          |   546,756.5333 μs |    884,580.8265 μs |  48,486.8602 μs |   522,131.7000 μs |         - |      171040 B |
| TypedFieldPredicateMatrix         |   610,587.3000 μs |  1,982,881.4894 μs | 108,688.4258 μs |   589,602.8000 μs |         - |      133640 B |
| StoredProcedureCall               |         0.7333 μs |         10.9968 μs |       0.6028 μs |         0.8000 μs |         - |             - |
| RowCountAfterInsert               |   453,396.9000 μs |    246,193.7752 μs |  13,494.7116 μs |   454,663.6000 μs |         - |       43904 B |
| RowCountAfterUpdate               |   470,888.7667 μs |    121,745.4153 μs |   6,673.2771 μs |   468,092.4000 μs |         - |       71360 B |
| RowCountAfterSelect               |     6,193.4000 μs |     14,475.9400 μs |     793.4751 μs |     6,389.7000 μs |         - |       23984 B |
| ExecutionPlan                     |     6,198.6333 μs |      8,704.0205 μs |     477.0967 μs |     6,268.9000 μs |         - |       15264 B |
| ExecutionPlanSelect               |     6,173.6000 μs |      7,176.3354 μs |     393.3592 μs |     6,332.2000 μs |         - |       15264 B |
| ExecutionPlanJoin                 |    25,929.9333 μs |    150,001.4726 μs |   8,222.0869 μs |    21,274.2000 μs |         - |       16448 B |
| ExecutionPlanDml                  |    15,377.0500 μs |     14,484.1402 μs |     793.9246 μs |    15,190.1500 μs |         - |       14080 B |
| DebugTraceSelect                  |     7,496.7000 μs |     13,886.1692 μs |     761.1478 μs |     7,297.3000 μs |         - |       16312 B |
| DebugTraceBatch                   |    53,707.2333 μs |     84,014.8614 μs |   4,605.1381 μs |    54,472.5000 μs |         - |       55400 B |
| DebugTraceJson                    |        32.6667 μs |        296.0284 μs |      16.2263 μs |        40.6000 μs |         - |         968 B |
| LastExecutionPlansHistory         |    16,905.5000 μs |     45,837.5590 μs |   2,512.5113 μs |    15,900.2000 μs |         - |       31616 B |
| Upsert                            |   588,842.1667 μs |    905,907.6138 μs |  49,655.8534 μs |   613,827.0000 μs |         - |       88160 B |
| StringAggregate                   |     9,690.9667 μs |     33,757.9666 μs |   1,850.3881 μs |    10,655.2000 μs |         - |       20872 B |
| DateScalar                        |    10,283.3667 μs |     32,972.6592 μs |   1,807.3427 μs |     9,637.1000 μs |         - |       15824 B |
| StringAggregateOrdered            |     8,155.0333 μs |     31,880.8914 μs |   1,747.4992 μs |     7,653.0000 μs |         - |       21720 B |
| StringAggregateDistinct           |     8,481.5000 μs |     26,307.4079 μs |   1,441.9978 μs |     8,047.7000 μs |         - |       21736 B |
| StringAggregateCustomSeparator    |     9,157.5000 μs |      2,799.2215 μs |     153.4348 μs |     9,241.7000 μs |         - |       21456 B |
| StringAggregateLargeGroup         |     9,420.0667 μs |     12,379.3128 μs |     678.5519 μs |     9,363.8000 μs |         - |       27016 B |
| ParseStringAggregateWithinGroup   |         3.9333 μs |         28.3415 μs |       1.5535 μs |         4.4000 μs |         - |        1144 B |
| ExecuteBlockSqlState23000         |   581,223.7667 μs |  2,312,066.7124 μs | 126,732.1787 μs |   647,288.2000 μs |         - |      236208 B |
| SequenceNextValue                 |    20,974.8000 μs |     33,984.3484 μs |   1,862.7968 μs |    19,929.1000 μs |         - |       31648 B |
| JsonScalarRead                    |         0.4667 μs |          6.9070 μs |       0.3786 μs |         0.3000 μs |         - |             - |
| JsonPathRead                      |         0.1667 μs |          3.7977 μs |       0.2082 μs |         0.1000 μs |         - |             - |
| JsonTypedFieldMatrix              |         0.6333 μs |          9.1825 μs |       0.5033 μs |         0.7000 μs |         - |             - |
| ParseJsonExtract                  |         4.3333 μs |         38.2828 μs |       2.0984 μs |         3.6000 μs |         - |         800 B |
| JsonInsertCast                    |         0.4667 μs |          1.0533 μs |       0.0577 μs |         0.5000 μs |         - |             - |
| CreateTableWithFK                 |   944,091.4000 μs |  1,652,460.9264 μs |  90,576.9597 μs |   905,912.4000 μs |         - |       83432 B |
| CreateTableWithFKInsert           |   994,309.5333 μs |  2,957,524.0479 μs | 162,111.8734 μs |   925,858.8000 μs |         - |       83544 B |
| DropTable                         |   479,623.2833 μs |  1,136,260.5545 μs |  62,282.2754 μs |   484,634.3500 μs |         - |       27592 B |
| TempTableCreateAndUse             |   195,851.0667 μs |    239,688.6398 μs |  13,138.1432 μs |   189,376.3000 μs |         - |       78096 B |
| TempTableCrossConnectionIsolation |   122,507.0667 μs |     41,973.1848 μs |   2,300.6919 μs |   122,381.0000 μs |         - |      204184 B |
| ResetVolatileData                 |   238,929.7667 μs |    163,351.1353 μs |   8,953.8270 μs |   242,499.5000 μs |         - |      294968 B |
| ResetAllVolatileData              |   244,310.1667 μs |    347,391.5937 μs |  19,041.7055 μs |   237,079.1000 μs |         - |      295120 B |
| ConnectionReopenAfterClose        |   224,746.7833 μs |    211,263.5794 μs |  11,580.0697 μs |   225,513.8500 μs |         - |      294072 B |
| FluentSchemaBuild                 |         2.1667 μs |          5.8645 μs |       0.3215 μs |         2.3000 μs |         - |         216 B |
| FluentSeed100                     |        15.1667 μs |         70.8066 μs |       3.8812 μs |        14.6000 μs |         - |        8576 B |
| FluentSeed1000                    |        57.2333 μs |        402.0924 μs |      22.0400 μs |        55.7000 μs |         - |       80576 B |
| FluentScenarioCompose             |        11.1333 μs |         78.4763 μs |       4.3016 μs |         8.7000 μs |         - |        1856 B |
| SchemaSnapshotExport              |         5.4000 μs |          6.5779 μs |       0.3606 μs |         5.3000 μs |         - |         192 B |
| SchemaSnapshotToJson              |        28.0667 μs |        241.7437 μs |      13.2508 μs |        27.9000 μs |         - |       16696 B |
| SchemaSnapshotLoadJson            |        10.3667 μs |         97.0582 μs |       5.3201 μs |         7.6000 μs |         - |        1032 B |
| SchemaSnapshotApply               |         5.0000 μs |         60.7272 μs |       3.3287 μs |         3.6000 μs |         - |         192 B |
| SchemaSnapshotRoundTrip           |        25.1167 μs |        192.0392 μs |      10.5263 μs |        22.3500 μs |         - |       17984 B |
| SchemaSnapshotCompare             |        54.4667 μs |        426.3739 μs |      23.3710 μs |        65.7000 μs |         - |       21224 B |
| TemporalCurrentTimestamp          |     6,781.0000 μs |     10,171.7829 μs |     557.5497 μs |     7,088.8000 μs |         - |       15824 B |
| TemporalDateAdd                   |     6,052.8000 μs |      1,781.4161 μs |      97.6454 μs |     6,013.9000 μs |         - |       15840 B |
| TemporalNowWhere                  |     6,234.7333 μs |     10,005.8196 μs |     548.4527 μs |     6,011.5000 μs |         - |       16096 B |
| TemporalNowOrderBy                |     5,663.2667 μs |      8,427.7232 μs |     461.9519 μs |     5,846.0000 μs |         - |       16160 B |
| TemporalFieldMatrix               |   496,336.7000 μs |    975,317.1258 μs |  53,460.4229 μs |   507,387.7000 μs |         - |      151824 B |
| TemporalComparisonMatrix          |   479,965.6667 μs |    477,920.6738 μs |  26,196.4449 μs |   490,641.3000 μs |         - |      131752 B |
| TemporalArithmeticMatrix          |   594,171.0333 μs |  1,984,054.5982 μs | 108,752.7279 μs |   597,165.7000 μs |         - |      139864 B |
| TransactionCommit                 |   498,882.9833 μs |    256,243.0322 μs |  14,045.5453 μs |   493,544.5500 μs |         - |       46472 B |
| TransactionRollback               |   474,654.6667 μs |    453,918.5383 μs |  24,880.8069 μs |   486,613.3000 μs |         - |       46472 B |
| TransactionalUpdateDeleteCommit   |   667,622.3000 μs |  4,419,773.7731 μs | 242,262.7153 μs |   544,563.7000 μs |         - |      107896 B |
| ParameterTransactionCommit        |   487,059.5667 μs |    289,565.2821 μs |  15,872.0503 μs |   493,865.0000 μs |         - |      207328 B |
| ParameterTransactionRollback      |   506,324.3000 μs |    780,597.7062 μs |  42,787.1945 μs |   502,459.0000 μs |         - |      122688 B |
| SavepointCreate                   |     5,781.0667 μs |     14,266.5153 μs |     781.9958 μs |     5,372.8000 μs |         - |        5832 B |
| RollbackToSavepoint               |   615,943.4333 μs |  2,090,044.3660 μs | 114,562.3847 μs |   595,683.3000 μs |         - |       57880 B |
| ReleaseSavepoint                  |     5,656.8333 μs |     11,810.3706 μs |     647.3663 μs |     5,671.0000 μs |         - |        8944 B |
| NestedSavepointFlow               |   518,415.1333 μs |    270,697.0278 μs |  14,837.8176 μs |   517,155.3000 μs |         - |       69824 B |
| TempTableRollback                 |    14,659.6000 μs |      5,132.9027 μs |     281.3517 μs |    14,621.4000 μs |         - |       35208 B |
