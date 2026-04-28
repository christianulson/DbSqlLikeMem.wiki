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
| Method                            | Mean [μs]       | Error [μs]      | StdDev [μs]    | Median [μs]     | Gen0      | Allocated [B] |
|---------------------------------- |----------------:|----------------:|---------------:|----------------:|----------:|--------------:|
| CteSimple                         |   1,220.0000 μs |   2,138.2546 μs |    117.2049 μs |   1,228.0000 μs |         - |        2528 B |
| WindowRowNumber                   |   1,435.7667 μs |   3,448.4904 μs |    189.0234 μs |   1,375.0000 μs |         - |        3352 B |
| WindowLag                         |     863.0167 μs |   4,930.8231 μs |    270.2751 μs |     986.5500 μs |         - |        2992 B |
| WindowLead                        |   1,015.6000 μs |   3,424.5970 μs |    187.7137 μs |   1,081.6000 μs |         - |        3008 B |
| WindowRankDenseRank               |      52.7500 μs |     260.0355 μs |     14.2534 μs |      45.7500 μs |         - |        7264 B |
| WindowFirstLastValue              |      72.5333 μs |     325.8756 μs |     17.8623 μs |      73.3000 μs |         - |        7536 B |
| WindowNtile                       |      75.5000 μs |     367.0980 μs |     20.1219 μs |      86.0000 μs |         - |        6816 B |
| WindowPercentRankCumeDist         |      75.4333 μs |     192.8693 μs |     10.5718 μs |      71.0000 μs |         - |        7272 B |
| WindowNthValue                    |      58.0333 μs |     298.1570 μs |     16.3430 μs |      51.1000 μs |         - |        7032 B |
| SelectExistsPredicate             |     775.5667 μs |   1,639.0381 μs |     89.8412 μs |     786.4000 μs |         - |        3304 B |
| SelectNotExistsPredicate          |   1,161.8333 μs |   5,093.9418 μs |    279.2161 μs |   1,165.3000 μs |         - |        3120 B |
| SelectLeftJoinAntiJoin            |     903.1000 μs |   2,716.9681 μs |    148.9262 μs |     867.5000 μs |         - |        3120 B |
| SelectCorrelatedCount             |   1,999.2833 μs |  14,084.4059 μs |    772.0138 μs |   1,993.9500 μs |         - |        3704 B |
| SelectScalarCaseMatrix            |   1,071.2667 μs |     500.4447 μs |     27.4311 μs |   1,074.9000 μs |         - |       28624 B |
| GroupByHaving                     |   1,196.9333 μs |   4,184.4953 μs |    229.3663 μs |   1,188.5000 μs |         - |        2736 B |
| UnionAllProjection                |   1,706.3333 μs |   6,937.5800 μs |    380.2722 μs |   1,665.2000 μs |         - |        2888 B |
| UnionDistinctProjection           |   1,186.4667 μs |   9,270.0931 μs |    508.1251 μs |   1,073.1000 μs |         - |        4024 B |
| DistinctProjection                |   1,192.8500 μs |   5,578.9462 μs |    305.8009 μs |   1,178.5500 μs |         - |        2656 B |
| MultiJoinAggregate                |   1,523.6333 μs |   6,097.2754 μs |    334.2122 μs |   1,402.6000 μs |         - |        4440 B |
| SelectScalarSubquery              |   1,293.7167 μs |   6,762.9645 μs |    370.7009 μs |   1,088.3500 μs |         - |        2048 B |
| SelectInSubquery                  |   1,078.6000 μs |   1,409.4607 μs |     77.2573 μs |   1,098.3000 μs |         - |        3248 B |
| SelectNotInSubquery               |   1,395.6333 μs |  13,347.6823 μs |    731.6315 μs |     981.1000 μs |         - |        3064 B |
| SelectBetweenLikeOrderByMatrix    |   1,847.0667 μs |   6,079.8366 μs |    333.2564 μs |   1,941.8000 μs |         - |        9960 B |
| CrossApplyProjection              |   1,004.5333 μs |   2,311.6613 μs |    126.7100 μs |   1,020.0000 μs |         - |        3696 B |
| OuterApplyProjection              |   1,263.9000 μs |   2,107.2953 μs |    115.5080 μs |   1,230.6000 μs |         - |        3920 B |
| PagedNameProjection               |     785.3333 μs |   2,520.3565 μs |    138.1492 μs |     742.6000 μs |         - |       10048 B |
| ParseSimpleSelect                 |       3.8000 μs |      15.9045 μs |      0.8718 μs |       3.4000 μs |         - |         360 B |
| ParseComplexJoin                  |       5.9000 μs |      16.7206 μs |      0.9165 μs |       5.7000 μs |         - |        2184 B |
| ParseInsertReturning              |       5.2000 μs |       3.1599 μs |      0.1732 μs |       5.3000 μs |         - |        1040 B |
| ParseOnConflictDoUpdate           |       4.2000 μs |       8.3603 μs |      0.4583 μs |       4.3000 μs |         - |        1616 B |
| ParseAutoDialectTopLimitFetch     |       3.1667 μs |      40.3979 μs |      2.2143 μs |       2.2000 μs |         - |         648 B |
| PivotCount                        |     784.8000 μs |   1,926.8196 μs |    105.6155 μs |     727.0000 μs |         - |        2328 B |
| ReturningInsert                   |  12,469.8667 μs |  16,701.4701 μs |    915.4639 μs |  12,475.7000 μs |         - |       10496 B |
| ReturningUpdate                   |  19,983.5000 μs |  31,266.2674 μs |  1,713.8096 μs |  20,038.4000 μs |         - |       13256 B |
| MergeBasic                        |  19,634.2000 μs |   6,286.8114 μs |    344.6013 μs |  19,769.4000 μs |         - |       13680 B |
| PartitionPruningSelect            |   1,147.6333 μs |  13,294.4731 μs |    728.7149 μs |     799.7000 μs |         - |        3384 B |
| InsertBatch10                     |  42,190.2000 μs |  54,647.8455 μs |  2,995.4328 μs |  42,128.1000 μs |         - |       26216 B |
| BatchInsert10                     |  20,386.6000 μs |  37,867.0122 μs |  2,075.6187 μs |  21,426.3000 μs |         - |       13872 B |
| BatchInsert100                    |  17,578.3333 μs |  77,649.9769 μs |  4,256.2573 μs |  16,410.5000 μs |         - |       46328 B |
| BatchMixedReadWrite               |  22,220.3833 μs |  81,043.8281 μs |  4,442.2857 μs |  22,240.9500 μs |         - |       12920 B |
| BatchScalar                       |  15,431.8667 μs |  21,692.2009 μs |  1,189.0227 μs |  14,753.5000 μs |         - |       13432 B |
| BatchNonQuery                     |  17,787.8333 μs |  52,849.7283 μs |  2,896.8720 μs |  17,120.0000 μs |         - |       14328 B |
| BatchReaderMultiResult            |  19,089.4333 μs |  20,327.1891 μs |  1,114.2018 μs |  19,087.1000 μs |         - |       13304 B |
| BatchTransactionControl           |  14,876.5000 μs |   4,096.5360 μs |    224.5450 μs |  14,776.3000 μs |         - |       10336 B |
| ParseMultiStatementBatch          |       3.9000 μs |      28.6723 μs |      1.5716 μs |       4.6000 μs |         - |        2488 B |
| RowCountInBatch                   |  20,010.6000 μs |  39,903.8298 μs |  2,187.2636 μs |  20,809.0000 μs |         - |       11824 B |
| ConnectionOpen                    |   9,796.1667 μs |  16,999.9121 μs |    931.8225 μs |   9,877.6000 μs |         - |      103936 B |
| CreateSchema                      |  11,111.8000 μs |  63,922.5295 μs |  3,503.8096 μs |   9,801.1000 μs |         - |        5072 B |
| InsertSingle                      |  12,968.0000 μs |  20,181.2166 μs |  1,106.2006 μs |  13,190.1000 μs |         - |       11768 B |
| InsertCustomStartId               |  23,056.9667 μs |  22,888.5856 μs |  1,254.6006 μs |  23,527.6000 μs |         - |       15056 B |
| InsertBatch100                    | 344,645.3333 μs | 481,217.4131 μs | 26,377.1503 μs | 338,148.3000 μs |         - |      181184 B |
| InsertBatch100Parallel            | 161,918.5667 μs | 189,208.9850 μs | 10,371.1830 μs | 165,149.1000 μs | 1000.0000 |    11166560 B |
| SelectByPk                        |   1,005.1167 μs |   6,587.8864 μs |    361.1043 μs |   1,081.1500 μs |         - |        2336 B |
| SelectJoin                        |   1,034.4333 μs |   4,966.4742 μs |    272.2292 μs |     923.0000 μs |         - |        2376 B |
| UpdateByPk                        |  19,237.7000 μs |  14,327.8863 μs |    785.3598 μs |  19,034.8000 μs |         - |       13256 B |
| UpdateDeleteRoundTrip             |  24,644.2333 μs |  35,933.9750 μs |  1,969.6624 μs |  24,074.0000 μs |         - |       16464 B |
| DeleteByPk                        |  19,071.4667 μs |  10,594.5179 μs |    580.7213 μs |  18,747.5000 μs |         - |       13848 B |
| ParameterProjection               |  13,661.6667 μs |  19,119.0658 μs |  1,047.9805 μs |  14,009.9000 μs |         - |       29784 B |
| ParameterInsertSingle             |  18,106.5000 μs |  18,405.8876 μs |  1,008.8888 μs |  17,676.8000 μs |         - |       19800 B |
| ParameterSelectByNameMatrix       |   1,432.6333 μs |   9,386.4152 μs |    514.5011 μs |   1,200.5000 μs |         - |        8152 B |
| ParameterSelectByIdMatrix         |   1,714.2000 μs |   2,173.7447 μs |    119.1503 μs |   1,713.9000 μs |         - |        8224 B |
| ParameterRoundTripMatrix          |  14,765.2333 μs |  33,510.2855 μs |  1,836.8118 μs |  14,815.3000 μs |         - |       39488 B |
| ParameterTypeMatrix               |   9,720.2333 μs |  12,889.3490 μs |    706.5087 μs |   9,543.6000 μs |         - |       58712 B |
| ParameterDateCurrencyMatrix       |  10,645.0667 μs |   9,082.4860 μs |    497.8417 μs |  10,916.5000 μs |         - |       23736 B |
| TypedFieldStorageMatrix           |  29,174.6667 μs |  30,637.8101 μs |  1,679.3618 μs |  30,063.3000 μs |         - |      213336 B |
| TypedFieldFunctionMatrix          |  19,885.3333 μs |  22,995.4540 μs |  1,260.4584 μs |  20,591.1000 μs |         - |       82808 B |
| TypedFieldCalculationMatrix       |  27,053.5000 μs |   4,452.5254 μs |    244.0579 μs |  27,113.3000 μs |         - |       73744 B |
| TypedFieldAndFunctionBlend        |  23,165.2667 μs |  29,719.4991 μs |  1,629.0260 μs |  23,465.8000 μs |         - |       31432 B |
| TypedFieldCompoundPredicateMatrix |  21,766.5333 μs |  21,872.4596 μs |  1,198.9033 μs |  21,702.0000 μs |         - |       14616 B |
| TypedFieldCastCalculationMatrix   |  22,780.3667 μs |  20,875.1699 μs |  1,144.2385 μs |  22,574.4000 μs |         - |       81384 B |
| TypedFieldNullComparisonMatrix    |  24,431.7333 μs |  39,399.5936 μs |  2,159.6247 μs |  23,465.3000 μs |         - |       65656 B |
| TypedFieldTextLengthMatrix        |  27,526.3500 μs |  15,884.3567 μs |    870.6752 μs |  27,876.8500 μs |         - |       70464 B |
| TypedFieldTextCaseMatrix          |  26,420.7000 μs |  13,215.7389 μs |    724.3992 μs |  26,316.9000 μs |         - |       87696 B |
| TypedFieldPredicateMatrix         |  23,001.7000 μs |  10,481.8179 μs |    574.5438 μs |  23,219.0000 μs |         - |       54264 B |
| StoredProcedureCall               |       0.9667 μs |      14.6329 μs |      0.8021 μs |       0.9000 μs |         - |             - |
| RowCountAfterInsert               |  22,881.7000 μs |  86,402.1196 μs |  4,735.9917 μs |  21,389.0000 μs |         - |        8832 B |
| RowCountAfterUpdate               |  30,939.9667 μs |  32,075.2299 μs |  1,758.1516 μs |  30,866.5000 μs |         - |       12104 B |
| RowCountAfterSelect               |   2,169.7500 μs |   4,179.0706 μs |    229.0690 μs |   2,189.9500 μs |         - |        2792 B |
| ExecutionPlan                     |   1,912.3000 μs |   6,821.5914 μs |    373.9144 μs |   2,043.8000 μs |         - |        1960 B |
| ExecutionPlanSelect               |   1,648.2667 μs |   6,183.5717 μs |    338.9424 μs |   1,670.4000 μs |         - |        1960 B |
| ExecutionPlanJoin                 |   2,202.7000 μs |   4,742.3700 μs |    259.9453 μs |   2,154.7000 μs |         - |        2480 B |
| ExecutionPlanDml                  |   4,072.7667 μs |   4,798.4432 μs |    263.0189 μs |   4,089.9000 μs |         - |        2184 B |
| DebugTraceSelect                  |   1,780.3833 μs |   2,917.1777 μs |    159.9004 μs |   1,775.7500 μs |         - |        2128 B |
| DebugTraceBatch                   |  17,310.5000 μs |   9,180.6261 μs |    503.2211 μs |  17,156.6000 μs |         - |        7192 B |
| DebugTraceJson                    |      24.5500 μs |     327.9357 μs |     17.9753 μs |      16.4500 μs |         - |         992 B |
| LastExecutionPlansHistory         |   2,321.0667 μs |   1,547.0766 μs |     84.8005 μs |   2,334.9000 μs |         - |        3736 B |
| Upsert                            |  24,818.1833 μs |  17,904.0715 μs |    981.3826 μs |  24,808.9500 μs |         - |       13368 B |
| StringAggregate                   |   1,460.3667 μs |   3,080.9323 μs |    168.8763 μs |   1,419.9000 μs |         - |        1976 B |
| DateScalar                        |   1,070.0667 μs |   7,915.5516 μs |    433.8781 μs |     888.7000 μs |         - |        1712 B |
| StringAggregateOrdered            |   1,260.9000 μs |   1,474.4032 μs |     80.8170 μs |   1,243.2000 μs |         - |        2008 B |
| StringAggregateDistinct           |   1,416.6000 μs |   4,518.2806 μs |    247.6622 μs |   1,495.9000 μs |         - |        2360 B |
| StringAggregateCustomSeparator    |   1,037.5000 μs |   2,788.7939 μs |    152.8632 μs |     989.9000 μs |         - |        2288 B |
| StringAggregateLargeGroup         |   1,135.9333 μs |   2,683.9339 μs |    147.1155 μs |   1,060.0000 μs |         - |        5824 B |
| ParseStringAggregateWithinGroup   |       6.4667 μs |      11.7291 μs |      0.6429 μs |       6.2000 μs |         - |        1144 B |
| SequenceNextValue                 |   1,898.8667 μs |   3,176.1762 μs |    174.0969 μs |   1,840.7000 μs |         - |        3656 B |
| JsonScalarRead                    |   1,126.1333 μs |   2,889.5139 μs |    158.3840 μs |   1,068.8000 μs |         - |        2168 B |
| JsonPathRead                      |   1,195.3000 μs |   9,034.1619 μs |    495.1929 μs |     983.3000 μs |         - |        1896 B |
| JsonTypedFieldMatrix              |  23,954.1000 μs |  15,825.9082 μs |    867.4714 μs |  24,044.9000 μs |         - |       83368 B |
| ParseJsonExtract                  |       6.0000 μs |      39.0006 μs |      2.1378 μs |       6.7000 μs |         - |         800 B |
| JsonInsertCast                    |   1,211.3667 μs |   6,999.2893 μs |    383.6547 μs |   1,095.5000 μs |         - |        2160 B |
| CreateTableWithFK                 |  30,068.2500 μs |  37,164.2916 μs |  2,037.1002 μs |  29,981.0500 μs |         - |       13960 B |
| CreateTableWithFKInsert           |  29,583.1333 μs |  19,552.3897 μs |  1,071.7325 μs |  29,777.0000 μs |         - |       14384 B |
| DropTable                         |   9,861.9667 μs |   7,394.8522 μs |    405.3368 μs |   9,783.5000 μs |         - |        4656 B |
| TempTableCreateAndUse             |  12,220.5667 μs |  10,476.8685 μs |    574.2725 μs |  12,136.6000 μs |         - |        7048 B |
| TempTableCrossConnectionIsolation |  19,643.8333 μs |  54,045.4391 μs |  2,962.4129 μs |  18,669.5000 μs |         - |      129456 B |
| ResetVolatileData                 |  24,867.1667 μs |   6,985.0938 μs |    382.8766 μs |  25,047.7000 μs |         - |      208944 B |
| ResetAllVolatileData              |  26,820.2333 μs |   7,553.9984 μs |    414.0601 μs |  26,991.6000 μs |         - |      208944 B |
| ConnectionReopenAfterClose        |  27,793.7833 μs |   9,189.7259 μs |    503.7199 μs |  27,859.9500 μs |         - |      207752 B |
| FluentSchemaBuild                 |       2.6000 μs |      16.7206 μs |      0.9165 μs |       2.8000 μs |         - |         216 B |
| FluentSeed100                     |      12.9000 μs |     109.1121 μs |      5.9808 μs |      11.0000 μs |         - |        8040 B |
| FluentSeed1000                    |      73.8500 μs |     492.9486 μs |     27.0202 μs |      58.3500 μs |         - |       80040 B |
| FluentScenarioCompose             |       6.8333 μs |      77.6663 μs |      4.2572 μs |       5.0000 μs |         - |        1320 B |
| SchemaSnapshotExport              |      11.2333 μs |       1.0533 μs |      0.0577 μs |      11.2000 μs |         - |         336 B |
| SchemaSnapshotToJson              |      25.5333 μs |     210.2571 μs |     11.5249 μs |      28.9000 μs |         - |         432 B |
| SchemaSnapshotLoadJson            |      12.2833 μs |      88.2765 μs |      4.8387 μs |      10.5500 μs |         - |         432 B |
| SchemaSnapshotApply               |       8.2667 μs |     113.6444 μs |      6.2292 μs |       5.5000 μs |         - |         336 B |
| SchemaSnapshotRoundTrip           |      34.9500 μs |     344.8643 μs |     18.9032 μs |      28.8500 μs |         - |        1192 B |
| SchemaSnapshotCompare             |      74.9000 μs |     936.9337 μs |     51.3565 μs |      45.6000 μs |         - |        4976 B |
| TemporalCurrentTimestamp          |   1,237.3500 μs |   6,339.0077 μs |    347.4624 μs |   1,061.9500 μs |         - |        2024 B |
| TemporalDateAdd                   |     877.0000 μs |   2,490.2989 μs |    136.5017 μs |     832.9000 μs |         - |        1696 B |
| TemporalNowWhere                  |   1,310.1667 μs |   5,954.3761 μs |    326.3794 μs |   1,345.4000 μs |         - |        2256 B |
| TemporalNowOrderBy                |   1,185.2333 μs |   2,958.3941 μs |    162.1596 μs |   1,100.6000 μs |         - |        1968 B |
| TemporalFieldMatrix               |  21,203.7500 μs |  10,839.8991 μs |    594.1714 μs |  20,961.6500 μs |         - |       67496 B |
| TemporalComparisonMatrix          |  26,063.0333 μs |  25,641.0888 μs |  1,405.4746 μs |  26,424.6000 μs |         - |       47760 B |
| TemporalArithmeticMatrix          |  22,597.2333 μs |  43,353.7160 μs |  2,376.3635 μs |  23,594.1000 μs |         - |       55768 B |
| TransactionCommit                 |  15,314.0333 μs |   5,659.6560 μs |    310.2248 μs |  15,309.5000 μs |         - |       11832 B |
| TransactionRollback               |  12,796.4333 μs |   9,574.1253 μs |    524.7901 μs |  12,827.5000 μs |         - |       11888 B |
| TransactionalUpdateDeleteCommit   |  27,732.6667 μs |  22,133.7458 μs |  1,213.2253 μs |  27,483.3000 μs |         - |       16520 B |
| ParameterTransactionCommit        |  18,830.9833 μs |   7,390.3616 μs |    405.0907 μs |  18,974.1500 μs |         - |       80464 B |
| ParameterTransactionRollback      |  17,326.2667 μs |   7,699.4225 μs |    422.0313 μs |  17,316.7000 μs |         - |       34080 B |
| SavepointCreate                   |   1,298.4000 μs |   2,983.6341 μs |    163.5431 μs |   1,232.0000 μs |         - |         896 B |
| RollbackToSavepoint               |  17,642.7000 μs |  20,913.4634 μs |  1,146.3375 μs |  17,758.4000 μs |         - |       13136 B |
| ReleaseSavepoint                  |   1,971.9000 μs |   4,488.0551 μs |    246.0054 μs |   2,004.3000 μs |         - |        1312 B |
| NestedSavepointFlow               |  21,385.5333 μs |  12,909.9744 μs |    707.6393 μs |  21,048.4000 μs |         - |       15064 B |
| TempTableRollback                 |   3,607.3667 μs |   6,448.7927 μs |    353.4801 μs |   3,428.9000 μs |         - |        5120 B |
