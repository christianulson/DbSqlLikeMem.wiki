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
| CteSimple                         |     1,605.4333 μs |     3,808.0162 μs |     208.7302 μs |     1,501.8000 μs |        3496 B |
| WindowRowNumber                   |     2,194.5833 μs |    11,035.3496 μs |     604.8848 μs |     2,001.8500 μs |        4464 B |
| WindowLag                         |     1,590.8833 μs |     4,057.4451 μs |     222.4023 μs |     1,526.9500 μs |        4104 B |
| WindowLead                        |     2,040.7833 μs |     4,572.1631 μs |     250.6157 μs |     1,949.9500 μs |        4120 B |
| WindowRankDenseRank               |       183.8000 μs |       955.1717 μs |      52.3562 μs |       181.0000 μs |        6040 B |
| WindowFirstLastValue              |       193.0667 μs |       774.4677 μs |      42.4512 μs |       171.1000 μs |        5256 B |
| WindowNtile                       |       180.7333 μs |       571.7954 μs |      31.3420 μs |       169.7000 μs |        4344 B |
| WindowPercentRankCumeDist         |       207.4333 μs |     1,226.2338 μs |      67.2140 μs |       177.6000 μs |        4112 B |
| WindowNthValue                    |        43.0000 μs |       354.9424 μs |      19.4556 μs |        36.8000 μs |        1080 B |
| SelectExistsPredicate             |     2,106.0667 μs |     8,752.9695 μs |     479.7798 μs |     2,191.8000 μs |        4464 B |
| SelectNotExistsPredicate          |     1,679.5500 μs |       300.6453 μs |      16.4794 μs |     1,676.7500 μs |        4328 B |
| SelectLeftJoinAntiJoin            |     1,382.0833 μs |     4,604.1822 μs |     252.3708 μs |     1,354.6500 μs |        4328 B |
| SelectCorrelatedCount             |     1,914.4333 μs |     4,946.1277 μs |     271.1139 μs |     1,855.1000 μs |        5208 B |
| SelectScalarCaseMatrix            |     1,843.6000 μs |       729.7489 μs |      40.0000 μs |     1,843.6000 μs |       31864 B |
| GroupByHaving                     |     1,697.9000 μs |     5,208.3269 μs |     285.4860 μs |     1,623.9000 μs |        4552 B |
| UnionAllProjection                |     1,838.6000 μs |     4,177.8423 μs |     229.0016 μs |     1,837.6000 μs |        3808 B |
| UnionDistinctProjection           |     1,891.2333 μs |     1,012.6044 μs |      55.5043 μs |     1,870.1000 μs |        3936 B |
| DistinctProjection                |     2,228.4333 μs |     2,856.4067 μs |     156.5693 μs |     2,140.6000 μs |        3576 B |
| MultiJoinAggregate                |     1,957.0667 μs |       948.8425 μs |      52.0093 μs |     1,958.2000 μs |        5744 B |
| SelectScalarSubquery              |     2,154.6667 μs |     2,216.5232 μs |     121.4951 μs |     2,216.4000 μs |        3640 B |
| SelectInSubquery                  |     2,201.3000 μs |     3,326.6606 μs |     182.3455 μs |     2,237.7000 μs |        4408 B |
| SelectNotInSubquery               |     2,487.4667 μs |     4,274.6316 μs |     234.3070 μs |     2,481.5000 μs |        4272 B |
| SelectBetweenLikeOrderByMatrix    |     1,754.3333 μs |       954.8011 μs |      52.3359 μs |     1,743.9000 μs |       11008 B |
| CrossApplyProjection              |     2,041.0000 μs |     6,303.3160 μs |     345.5060 μs |     1,996.5000 μs |        5024 B |
| OuterApplyProjection              |     1,690.2500 μs |     5,219.8820 μs |     286.1193 μs |     1,534.6500 μs |        5192 B |
| PagedNameProjection               |     1,823.8333 μs |     4,596.6308 μs |     251.9568 μs |     1,737.1000 μs |       11088 B |
| ParseSimpleSelect                 |        10.6333 μs |        19.6773 μs |       1.0786 μs |        11.1000 μs |         360 B |
| ParseComplexJoin                  |        12.6333 μs |        15.5161 μs |       0.8505 μs |        12.3000 μs |        2184 B |
| ParseInsertReturning              |        13.4000 μs |        64.1650 μs |       3.5171 μs |        13.0000 μs |        1040 B |
| ParseOnConflictDoUpdate           |        11.3333 μs |        51.2883 μs |       2.8113 μs |        12.7000 μs |        1616 B |
| ParseAutoDialectTopLimitFetch     |        10.5000 μs |        48.5777 μs |       2.6627 μs |        10.2000 μs |         648 B |
| PivotCount                        |     1,997.0000 μs |     8,369.3634 μs |     458.7530 μs |     1,935.0000 μs |        3608 B |
| ReturningInsert                   |    57,681.8833 μs |   127,074.6671 μs |   6,965.3913 μs |    54,864.4500 μs |       16456 B |
| ReturningUpdate                   |    67,977.6500 μs |    80,229.2695 μs |   4,397.6370 μs |    67,294.8500 μs |       22168 B |
| MergeBasic                        |    69,090.6167 μs |   125,961.4220 μs |   6,904.3706 μs |    72,609.3500 μs |       22536 B |
| PartitionPruningSelect            |     1,916.7333 μs |     7,199.5696 μs |     394.6327 μs |     1,692.2000 μs |        5200 B |
| InsertBatch10                     |   115,346.0667 μs |   159,368.2425 μs |   8,735.5112 μs |   115,362.2000 μs |       36400 B |
| BatchInsert10                     |    46,404.1833 μs |    51,130.6539 μs |   2,802.6437 μs |    45,313.2500 μs |       20632 B |
| BatchInsert100                    |    60,747.7833 μs |    54,965.3555 μs |   3,012.8366 μs |    59,257.2500 μs |       82056 B |
| BatchMixedReadWrite               |    60,138.4333 μs |    39,671.1510 μs |   2,174.5097 μs |    60,738.5000 μs |       20224 B |
| BatchScalar                       |    64,269.4667 μs |   148,034.4431 μs |   8,114.2674 μs |    62,223.5000 μs |       21736 B |
| BatchNonQuery                     |    60,350.3833 μs |    40,284.5961 μs |   2,208.1347 μs |    60,158.1500 μs |       21968 B |
| BatchReaderMultiResult            |    56,829.3833 μs |    40,369.1801 μs |   2,212.7710 μs |    55,623.6500 μs |       20984 B |
| BatchTransactionControl           |    38,690.5667 μs |    12,233.6491 μs |     670.5676 μs |    38,346.9000 μs |       15272 B |
| ParseMultiStatementBatch          |        11.9333 μs |        16.5539 μs |       0.9074 μs |        12.3000 μs |        2488 B |
| RowCountInBatch                   |    44,962.2833 μs |    75,271.8871 μs |   4,125.9061 μs |    43,626.6500 μs |       18408 B |
| ConnectionOpen                    |    20,352.1333 μs |     5,530.9591 μs |     303.1705 μs |    20,373.6000 μs |       43608 B |
| CreateSchema                      |    23,131.3500 μs |     3,059.0665 μs |     167.6778 μs |    23,119.2500 μs |        7680 B |
| InsertSingle                      |    41,697.2667 μs |    12,362.9426 μs |     677.6546 μs |    41,707.2000 μs |       14384 B |
| InsertCustomStartId               |    81,380.8667 μs |   121,434.3086 μs |   6,656.2242 μs |    81,703.7000 μs |       20712 B |
| InsertBatch100                    | 1,083,610.5667 μs | 4,092,952.1097 μs | 224,348.5171 μs | 1,109,037.2000 μs |      223488 B |
| InsertBatch100Parallel            |   409,445.7833 μs |   551,200.8962 μs |  30,213.1812 μs |   422,368.2500 μs |     4764088 B |
| SelectByPk                        |     2,219.7000 μs |     6,205.6370 μs |     340.1519 μs |     2,162.3000 μs |        3304 B |
| SelectJoin                        |     1,457.8000 μs |     1,921.8417 μs |     105.3426 μs |     1,415.6000 μs |        3656 B |
| UpdateByPk                        |    64,611.5833 μs |    90,484.4156 μs |   4,959.7562 μs |    62,765.4500 μs |       19560 B |
| UpdateDeleteRoundTrip             |    84,750.4333 μs |    14,022.4694 μs |     768.6189 μs |    84,346.5000 μs |       22464 B |
| DeleteByPk                        |    66,722.8000 μs |    37,181.7536 μs |   2,038.0574 μs |    66,035.3000 μs |       18832 B |
| ParameterProjection               |    34,296.4000 μs |    43,704.6053 μs |   2,395.5969 μs |    34,184.9000 μs |       35632 B |
| ParameterInsertSingle             |    45,837.7000 μs |     5,231.3209 μs |     286.7464 μs |    45,981.6000 μs |       24064 B |
| ParameterSelectByNameMatrix       |     2,206.9667 μs |     6,620.2727 μs |     362.8795 μs |     2,228.5000 μs |       10408 B |
| ParameterSelectByIdMatrix         |     2,096.0667 μs |     7,656.5549 μs |     419.6816 μs |     2,006.8000 μs |       10360 B |
| ParameterRoundTripMatrix          |    51,085.2500 μs |    36,874.1495 μs |   2,021.1966 μs |    51,692.8500 μs |       45088 B |
| ParameterTypeMatrix               |    30,332.8333 μs |    25,283.7351 μs |   1,385.8868 μs |    29,571.5000 μs |       67992 B |
| ParameterDateCurrencyMatrix       |    33,992.8333 μs |    54,059.5064 μs |   2,963.1840 μs |    32,462.3000 μs |       24672 B |
| TypedFieldStorageMatrix           |    80,923.1500 μs |    92,472.0552 μs |   5,068.7054 μs |    80,417.4500 μs |      212768 B |
| TypedFieldFunctionMatrix          |    82,770.1333 μs |   548,074.7689 μs |  30,041.8276 μs |    65,659.5000 μs |       88312 B |
| TypedFieldCalculationMatrix       |    65,507.2500 μs |    57,753.5800 μs |   3,165.6686 μs |    66,360.3500 μs |       83672 B |
| TypedFieldAndFunctionBlend        |   128,796.1667 μs |   184,883.9721 μs |  10,134.1144 μs |   125,594.2000 μs |       53288 B |
| TypedFieldCompoundPredicateMatrix |    89,922.9333 μs |    52,866.2844 μs |   2,897.7794 μs |    90,170.3000 μs |       21544 B |
| TypedFieldCastCalculationMatrix   |    64,794.8333 μs |   105,986.2255 μs |   5,809.4627 μs |    63,157.7000 μs |       92984 B |
| TypedFieldNullComparisonMatrix    |    70,875.3000 μs |    76,493.8699 μs |   4,192.8871 μs |    73,035.6000 μs |       73360 B |
| TypedFieldTextLengthMatrix        |    63,158.5000 μs |    42,145.0909 μs |   2,310.1147 μs |    63,854.9000 μs |       81320 B |
| TypedFieldTextCaseMatrix          |    65,356.1500 μs |    31,872.1911 μs |   1,747.0223 μs |    66,263.4500 μs |       97896 B |
| TypedFieldPredicateMatrix         |    69,655.5833 μs |    56,680.6908 μs |   3,106.8599 μs |    69,543.7500 μs |       61936 B |
| StoredProcedureCall               |         0.8000 μs |        15.5874 μs |       0.8544 μs |         0.7000 μs |             - |
| RowCountAfterInsert               |    39,852.1667 μs |    31,309.0101 μs |   1,716.1525 μs |    40,392.8000 μs |       12744 B |
| RowCountAfterUpdate               |    62,226.7667 μs |    47,374.1602 μs |   2,596.7376 μs |    62,894.4000 μs |       16936 B |
| RowCountAfterSelect               |     1,733.5667 μs |     5,199.9974 μs |     285.0294 μs |     1,617.6000 μs |        8240 B |
| ExecutionPlan                     |     1,766.2500 μs |     1,428.7677 μs |      78.3156 μs |     1,796.3500 μs |        3120 B |
| ExecutionPlanSelect               |     1,711.3667 μs |     3,352.0756 μs |     183.7386 μs |     1,667.4000 μs |        3120 B |
| ExecutionPlanJoin                 |     1,559.1000 μs |     2,899.8574 μs |     158.9510 μs |     1,470.7000 μs |        3760 B |
| ExecutionPlanDml                  |     8,083.8333 μs |     7,289.0047 μs |     399.5349 μs |     8,166.3000 μs |        2328 B |
| DebugTraceSelect                  |     1,872.2667 μs |     6,689.7306 μs |     366.6867 μs |     1,810.0000 μs |        3848 B |
| DebugTraceBatch                   |    43,556.6333 μs |    97,886.2597 μs |   5,365.4762 μs |    45,690.0000 μs |        9536 B |
| DebugTraceJson                    |        37.9167 μs |       379.7690 μs |      20.8164 μs |        26.2500 μs |       17384 B |
| LastExecutionPlansHistory         |     3,614.2833 μs |     1,074.5000 μs |      58.8970 μs |     3,635.3500 μs |        6736 B |
| Upsert                            |    70,742.6000 μs |    45,888.9587 μs |   2,515.3287 μs |    70,895.3000 μs |       20488 B |
| StringAggregate                   |     1,959.5333 μs |     3,257.7896 μs |     178.5704 μs |     1,901.1000 μs |        3648 B |
| DateScalar                        |     1,548.8667 μs |     1,932.6659 μs |     105.9359 μs |     1,525.0000 μs |        3280 B |
| StringAggregateOrdered            |     2,059.1333 μs |     5,722.0628 μs |     313.6456 μs |     2,030.3000 μs |        3704 B |
| StringAggregateDistinct           |     1,626.1333 μs |     7,873.4848 μs |     431.5723 μs |     1,505.1000 μs |        3752 B |
| StringAggregateCustomSeparator    |     1,870.3667 μs |     3,983.6815 μs |     218.3590 μs |     1,745.8000 μs |        3672 B |
| StringAggregateLargeGroup         |     2,120.1833 μs |       627.5319 μs |      34.3971 μs |     2,111.9500 μs |        7208 B |
| ParseStringAggregateWithinGroup   |         6.6500 μs |        47.3283 μs |       2.5942 μs |         5.8500 μs |        1144 B |
| SequenceNextValue                 |     2,805.2333 μs |     6,064.2464 μs |     332.4018 μs |     2,930.0000 μs |        6528 B |
| JsonScalarRead                    |     1,804.7000 μs |     6,647.4530 μs |     364.3693 μs |     1,650.6000 μs |        3536 B |
| JsonPathRead                      |     1,697.3000 μs |     2,420.3315 μs |     132.6665 μs |     1,681.4000 μs |        3480 B |
| JsonTypedFieldMatrix              |    65,655.2500 μs |    71,687.1787 μs |   3,929.4162 μs |    67,145.7500 μs |       89656 B |
| ParseJsonExtract                  |         6.4500 μs |        56.9660 μs |       3.1225 μs |         5.4500 μs |         800 B |
| JsonInsertCast                    |     1,748.7500 μs |     4,516.8613 μs |     247.5844 μs |     1,674.5500 μs |        3352 B |
| CreateTableWithFK                 |    80,654.7500 μs |   356,794.5335 μs |  19,557.1124 μs |    70,159.9500 μs |       19680 B |
| CreateTableWithFKInsert           |    80,519.2167 μs |    95,872.8227 μs |   5,255.1129 μs |    80,505.7500 μs |       18744 B |
| DropTable                         |    28,504.0000 μs |   118,833.2729 μs |   6,513.6527 μs |    25,131.4000 μs |        5504 B |
| TempTableCreateAndUse             |    12,140.8333 μs |     7,936.6403 μs |     435.0340 μs |    11,985.1000 μs |        8720 B |
| TempTableCrossConnectionIsolation |    21,739.4333 μs |    28,428.9923 μs |   1,558.2890 μs |    21,057.8000 μs |       63280 B |
| ResetVolatileData                 |    38,199.1667 μs |     8,685.8009 μs |     476.0981 μs |    37,945.2000 μs |       84544 B |
| ResetAllVolatileData              |    42,312.5333 μs |    38,982.9431 μs |   2,136.7867 μs |    42,683.1000 μs |       84544 B |
| ConnectionReopenAfterClose        |    36,158.8833 μs |    15,421.3186 μs |     845.2945 μs |    36,531.1500 μs |       83544 B |
| FluentSchemaBuild                 |         3.5667 μs |        27.3858 μs |       1.5011 μs |         3.5000 μs |         216 B |
| FluentSeed100                     |        35.8333 μs |       298.5642 μs |      16.3653 μs |        30.5000 μs |        8576 B |
| FluentSeed1000                    |       119.5000 μs |       956.8150 μs |      52.4463 μs |        95.9000 μs |       80576 B |
| FluentScenarioCompose             |        16.2000 μs |       118.7525 μs |       6.5092 μs |        16.6000 μs |        1856 B |
| SchemaSnapshotExport              |        30.6333 μs |       119.3721 μs |       6.5432 μs |        33.9000 μs |         312 B |
| SchemaSnapshotToJson              |        60.3667 μs |       470.9013 μs |      25.8117 μs |        64.6000 μs |       16824 B |
| SchemaSnapshotLoadJson            |        26.0667 μs |       251.7986 μs |      13.8019 μs |        25.8000 μs |        1032 B |
| SchemaSnapshotApply               |        26.8833 μs |       214.7599 μs |      11.7717 μs |        32.5500 μs |         312 B |
| SchemaSnapshotRoundTrip           |        69.4000 μs |       776.1048 μs |      42.5409 μs |        53.0000 μs |       18112 B |
| SchemaSnapshotCompare             |       106.0333 μs |       728.8186 μs |      39.9490 μs |       122.4000 μs |       21360 B |
| TemporalCurrentTimestamp          |     2,456.6833 μs |     6,118.5348 μs |     335.3775 μs |     2,343.7500 μs |        3280 B |
| TemporalDateAdd                   |     2,509.9667 μs |     5,347.2386 μs |     293.1002 μs |     2,456.0000 μs |        3280 B |
| TemporalNowWhere                  |     2,843.3500 μs |    16,710.8578 μs |     915.9785 μs |     2,356.4500 μs |        3536 B |
| TemporalNowOrderBy                |     2,911.4000 μs |     6,168.4562 μs |     338.1139 μs |     2,733.9000 μs |        3688 B |
| TemporalFieldMatrix               |    72,823.7000 μs |   105,332.0686 μs |   5,773.6061 μs |    74,100.4000 μs |       79168 B |
| TemporalComparisonMatrix          |    72,720.3667 μs |    96,570.6712 μs |   5,293.3644 μs |    70,167.1000 μs |       61080 B |
| TemporalArithmeticMatrix          |    66,747.0167 μs |    26,386.0186 μs |   1,446.3067 μs |    65,944.5500 μs |       67168 B |
| TransactionCommit                 |    44,170.1333 μs |     5,391.2538 μs |     295.5128 μs |    44,102.5000 μs |       16184 B |
| TransactionRollback               |    39,363.1667 μs |    29,285.6549 μs |   1,605.2456 μs |    40,252.0000 μs |       16184 B |
| TransactionalUpdateDeleteCommit   |    72,970.9167 μs |    67,166.5031 μs |   3,681.6227 μs |    74,631.8500 μs |       27208 B |
| ParameterTransactionCommit        |    70,062.9167 μs |    85,198.8318 μs |   4,670.0355 μs |    72,275.0500 μs |      112840 B |
| ParameterTransactionRollback      |    46,556.9333 μs |    56,078.3566 μs |   3,073.8440 μs |    46,119.4000 μs |       45032 B |
| SavepointCreate                   |     4,425.9667 μs |     6,508.3192 μs |     356.7429 μs |     4,473.1000 μs |        2480 B |
| RollbackToSavepoint               |    47,679.1333 μs |    81,055.5278 μs |   4,442.9270 μs |    48,174.7000 μs |       19208 B |
| ReleaseSavepoint                  |         1.6333 μs |        24.6347 μs |       1.3503 μs |         1.6000 μs |             - |
| NestedSavepointFlow               |    61,291.1667 μs |   146,638.6855 μs |   8,037.7612 μs |    59,027.6000 μs |       21816 B |
| TempTableRollback                 |     7,515.1000 μs |    11,681.5217 μs |     640.3036 μs |     7,183.4000 μs |       10120 B |
