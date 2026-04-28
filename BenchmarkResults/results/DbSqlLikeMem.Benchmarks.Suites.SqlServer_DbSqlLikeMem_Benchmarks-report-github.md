```

BenchmarkDotNet v0.15.8, Windows 11 (10.0.26200.8246/25H2/2025Update/HudsonValley2)
Intel Core Ultra 9 285H 2.90GHz, 1 CPU, 16 logical and 16 physical cores
.NET SDK 10.0.202
  [Host] : .NET 8.0.26 (8.0.26, 8.0.2626.16921), X64 RyuJIT x86-64-v3

Job=InProcess-PreProvisioned  Toolchain=InProcessNoEmitToolchain  InvocationCount=1  
IterationCount=3  LaunchCount=1  RunStrategy=Throughput  
UnrollFactor=1  WarmupCount=1  

```
| Method                            | Mean [μs]    | Error [μs]    | StdDev [μs]   | Allocated [B] |
|---------------------------------- |-------------:|--------------:|--------------:|--------------:|
| CteSimple                         |   436.000 μs |    716.233 μs |    39.2591 μs |       79472 B |
| WindowRowNumber                   |   451.400 μs |    463.832 μs |    25.4242 μs |       94912 B |
| WindowLag                         |   605.167 μs |    771.760 μs |    42.3028 μs |      106184 B |
| WindowLead                        |   451.200 μs |  1,789.752 μs |    98.1023 μs |      105952 B |
| WindowRankDenseRank               | 1,190.317 μs |  2,600.355 μs |   142.5343 μs |      222000 B |
| WindowFirstLastValue              |   568.267 μs |    845.723 μs |    46.3569 μs |      156496 B |
| WindowNtile                       |   489.833 μs |  1,720.970 μs |    94.3322 μs |      127808 B |
| WindowPercentRankCumeDist         |   711.717 μs |  1,243.501 μs |    68.1605 μs |      167400 B |
| WindowNthValue                    |     3.100 μs |     11.097 μs |     0.6083 μs |             - |
| SelectExistsPredicate             |   461.500 μs |  1,790.105 μs |    98.1217 μs |      165200 B |
| SelectNotExistsPredicate          |   561.883 μs |    408.078 μs |    22.3681 μs |      155128 B |
| SelectLeftJoinAntiJoin            |   477.500 μs |  1,646.691 μs |    90.2607 μs |      232968 B |
| SelectCorrelatedCount             |   745.300 μs |    783.733 μs |    42.9591 μs |      204624 B |
| SelectScalarCaseMatrix            |   777.583 μs |  1,549.588 μs |    84.9382 μs |      366472 B |
| GroupByHaving                     |   557.633 μs |  1,817.359 μs |    99.6156 μs |      227512 B |
| UnionAllProjection                |   481.833 μs |  1,227.983 μs |    67.3099 μs |      110320 B |
| UnionDistinctProjection           |   489.217 μs |  1,216.325 μs |    66.6709 μs |      131648 B |
| DistinctProjection                |   473.267 μs |  1,221.945 μs |    66.9789 μs |       89136 B |
| MultiJoinAggregate                |   634.033 μs |  3,055.491 μs |   167.4818 μs |      293104 B |
| SelectScalarSubquery              |   356.333 μs |    618.288 μs |    33.8905 μs |       52840 B |
| SelectInSubquery                  |   695.967 μs |    319.824 μs |    17.5306 μs |      174496 B |
| SelectNotInSubquery               |   747.783 μs |    562.890 μs |    30.8539 μs |      174744 B |
| SelectBetweenLikeOrderByMatrix    |   476.600 μs |  1,268.388 μs |    69.5246 μs |      113216 B |
| CrossApplyProjection              |   661.200 μs |  2,193.180 μs |   120.2156 μs |      310128 B |
| OuterApplyProjection              |   696.517 μs |  2,076.826 μs |   113.8378 μs |      333872 B |
| PagedNameProjection               |   426.300 μs |  1,455.521 μs |    79.7820 μs |      108000 B |
| ParseSimpleSelect                 |    14.033 μs |     16.453 μs |     0.9018 μs |         360 B |
| ParseComplexJoin                  |    10.233 μs |     53.168 μs |     2.9143 μs |        2184 B |
| ParseInsertReturning              |    18.667 μs |     10.048 μs |     0.5508 μs |        1040 B |
| ParseOnConflictDoUpdate           |    26.333 μs |     30.107 μs |     1.6503 μs |        1664 B |
| ParseAutoDialectTopLimitFetch     |    18.067 μs |     29.095 μs |     1.5948 μs |         648 B |
| PivotCount                        |   451.133 μs |    389.931 μs |    21.3734 μs |       61552 B |
| ReturningInsert                   |   864.117 μs |    447.809 μs |    24.5459 μs |      331824 B |
| ReturningUpdate                   |   908.700 μs |    497.796 μs |    27.2859 μs |      348936 B |
| MergeBasic                        | 1,101.750 μs |  1,251.949 μs |    68.6235 μs |      463928 B |
| PartitionPruningSelect            |   512.650 μs |    580.257 μs |    31.8058 μs |      139096 B |
| InsertBatch10                     | 1,270.400 μs |  2,490.529 μs |   136.5143 μs |      668016 B |
| BatchInsert10                     |   731.250 μs |  2,252.939 μs |   123.4912 μs |      370624 B |
| BatchInsert100                    | 1,503.333 μs |  5,378.204 μs |   294.7975 μs |     1544728 B |
| BatchMixedReadWrite               |   993.000 μs |  1,557.677 μs |    85.3816 μs |      352168 B |
| BatchScalar                       | 1,046.400 μs |    923.277 μs |    50.6079 μs |      338024 B |
| BatchNonQuery                     |   737.317 μs |    918.698 μs |    50.3570 μs |      333504 B |
| BatchReaderMultiResult            |   794.750 μs |    924.105 μs |    50.6533 μs |      337312 B |
| BatchTransactionControl           |   529.467 μs |    932.057 μs |    51.0892 μs |      277440 B |
| ParseMultiStatementBatch          |    20.767 μs |     28.283 μs |     1.5503 μs |        4120 B |
| RowCountInBatch                   |   657.267 μs |  1,180.753 μs |    64.7210 μs |      287656 B |
| ConnectionOpen                    |    79.967 μs |    329.006 μs |    18.0339 μs |       20040 B |
| CreateSchema                      |   343.317 μs |    748.296 μs |    41.0166 μs |      183648 B |
| InsertSingle                      |   928.633 μs |    399.251 μs |    21.8843 μs |      331824 B |
| InsertCustomStartId               |   888.567 μs |  1,406.046 μs |    77.0701 μs |      411864 B |
| InsertBatch100                    | 4,071.967 μs | 19,316.681 μs | 1,058.8125 μs |     4048216 B |
| InsertBatch100Parallel            | 4,380.050 μs |  5,089.681 μs |   278.9826 μs |     6030416 B |
| SelectByPk                        |   396.833 μs |    567.237 μs |    31.0922 μs |       71904 B |
| SelectJoin                        |   440.533 μs |    951.956 μs |    52.1799 μs |       98632 B |
| UpdateByPk                        |   916.633 μs |  2,346.577 μs |   128.6238 μs |      348888 B |
| UpdateDeleteRoundTrip             |   906.633 μs |  1,503.591 μs |    82.4169 μs |      378456 B |
| DeleteByPk                        | 1,084.817 μs |  1,950.438 μs |   106.9101 μs |      378784 B |
| ParameterProjection               | 1,123.117 μs |  1,247.556 μs |    68.3828 μs |      333200 B |
| ParameterInsertSingle             |   928.533 μs |  1,771.128 μs |    97.0815 μs |      294992 B |
| ParameterSelectByNameMatrix       |   581.667 μs |    261.760 μs |    14.3479 μs |       81688 B |
| ParameterSelectByIdMatrix         |   357.600 μs |    412.054 μs |    22.5861 μs |       54808 B |
| ParameterRoundTripMatrix          | 1,427.133 μs |    625.718 μs |    34.2977 μs |      401792 B |
| ParameterTypeMatrix               | 1,132.133 μs |  2,523.684 μs |   138.3316 μs |      359136 B |
| ParameterDateCurrencyMatrix       | 1,092.850 μs |    364.162 μs |    19.9610 μs |      283840 B |
| TypedFieldStorageMatrix           | 1,850.433 μs |  2,980.147 μs |   163.3519 μs |      791200 B |
| TypedFieldFunctionMatrix          | 1,611.033 μs |  1,001.355 μs |    54.8876 μs |      677128 B |
| TypedFieldCalculationMatrix       | 1,675.300 μs |    498.838 μs |    27.3430 μs |      716664 B |
| TypedFieldAndFunctionBlend        | 2,263.117 μs |  8,861.584 μs |   485.7333 μs |     1044232 B |
| TypedFieldCompoundPredicateMatrix | 1,169.717 μs |    600.020 μs |    32.8891 μs |      407008 B |
| TypedFieldCastCalculationMatrix   | 1,615.017 μs |    850.215 μs |    46.6031 μs |      794584 B |
| TypedFieldNullComparisonMatrix    | 1,668.500 μs |  2,296.537 μs |   125.8809 μs |      770328 B |
| TypedFieldTextLengthMatrix        | 1,629.300 μs |  2,928.943 μs |   160.5452 μs |      831320 B |
| TypedFieldTextCaseMatrix          | 1,449.633 μs |    602.665 μs |    33.0341 μs |      742656 B |
| TypedFieldPredicateMatrix         | 1,100.733 μs |    118.883 μs |     6.5164 μs |      620056 B |
| StoredProcedureCall               |   423.200 μs |    794.905 μs |    43.5714 μs |       13064 B |
| RowCountAfterInsert               |   537.000 μs |    278.341 μs |    15.2568 μs |      243952 B |
| RowCountAfterUpdate               |   710.467 μs |    307.407 μs |    16.8500 μs |      301176 B |
| RowCountAfterSelect               |   321.500 μs |    376.069 μs |    20.6136 μs |       74216 B |
| ExecutionPlan                     |   446.667 μs |    892.193 μs |    48.9041 μs |       71496 B |
| ExecutionPlanSelect               |   466.767 μs |    353.760 μs |    19.3908 μs |       71496 B |
| ExecutionPlanJoin                 |   417.233 μs |    609.139 μs |    33.3890 μs |       84152 B |
| ExecutionPlanDml                  |   199.083 μs |    400.284 μs |    21.9409 μs |       34496 B |
| DebugTraceSelect                  |   351.750 μs |  1,257.817 μs |    68.9452 μs |       45672 B |
| DebugTraceBatch                   |   405.567 μs |    275.186 μs |    15.0839 μs |       88968 B |
| DebugTraceJson                    |    86.967 μs |    387.284 μs |    21.2284 μs |       18720 B |
| LastExecutionPlansHistory         |   419.767 μs |    537.897 μs |    29.4840 μs |       55144 B |
| Upsert                            | 1,098.900 μs |  2,329.657 μs |   127.6964 μs |      463928 B |
| StringAggregate                   |   351.433 μs |    319.121 μs |    17.4921 μs |       57800 B |
| DateScalar                        |   132.367 μs |    231.036 μs |    12.6639 μs |       10536 B |
| StringAggregateOrdered            |   663.233 μs |    852.193 μs |    46.7116 μs |      130056 B |
| StringAggregateDistinct           |   597.767 μs |    576.324 μs |    31.5902 μs |      142288 B |
| StringAggregateCustomSeparator    |   559.767 μs |  1,795.952 μs |    98.4422 μs |      125528 B |
| StringAggregateLargeGroup         |   763.500 μs |  1,053.876 μs |    57.7665 μs |      345040 B |
| ParseStringAggregateWithinGroup   |    14.517 μs |     39.015 μs |     2.1385 μs |        1144 B |
| SequenceNextValue                 |   412.633 μs |    618.754 μs |    33.9160 μs |      131136 B |
| JsonScalarRead                    |   159.917 μs |    684.799 μs |    37.5362 μs |       12800 B |
| JsonPathRead                      |   203.067 μs |    155.150 μs |     8.5043 μs |       13440 B |
| JsonTypedFieldMatrix              | 1,921.900 μs |    964.160 μs |    52.8488 μs |      688160 B |
| ParseJsonExtract                  |    20.600 μs |     13.774 μs |     0.7550 μs |        2432 B |
| JsonInsertCast                    |   158.300 μs |    739.245 μs |    40.5205 μs |       13296 B |
| CreateTableWithFK                 |   603.183 μs |  2,610.911 μs |   143.1129 μs |      355032 B |
| CreateTableWithFKInsert           |   520.233 μs |    799.642 μs |    43.8311 μs |      355192 B |
| DropTable                         |   280.333 μs |    869.585 μs |    47.6649 μs |      184944 B |
| TempTableCreateAndUse             |   977.300 μs |  1,082.794 μs |    59.3516 μs |      317152 B |
| TempTableCrossConnectionIsolation |   642.267 μs |    645.677 μs |    35.3917 μs |      165616 B |
| ResetVolatileData                 |   144.817 μs |    264.920 μs |    14.5211 μs |       22200 B |
| ResetAllVolatileData              |   113.333 μs |    536.329 μs |    29.3980 μs |       22256 B |
| ConnectionReopenAfterClose        |    86.917 μs |    267.595 μs |    14.6678 μs |       19568 B |
| FluentSchemaBuild                 |     8.033 μs |     55.944 μs |     3.0665 μs |         216 B |
| FluentSeed100                     |    20.700 μs |     36.624 μs |     2.0075 μs |        8576 B |
| FluentSeed1000                    |    58.633 μs |    287.663 μs |    15.7678 μs |       80576 B |
| FluentScenarioCompose             |    20.333 μs |     51.353 μs |     2.8148 μs |        1856 B |
| SchemaSnapshotExport              |    61.750 μs |    141.115 μs |     7.7350 μs |        1960 B |
| SchemaSnapshotToJson              |    65.883 μs |    395.457 μs |    21.6763 μs |       18048 B |
| SchemaSnapshotLoadJson            |    34.433 μs |     82.266 μs |     4.5092 μs |        1032 B |
| SchemaSnapshotApply               |    80.800 μs |     91.710 μs |     5.0269 μs |        2920 B |
| SchemaSnapshotRoundTrip           |   136.033 μs |    719.419 μs |    39.4338 μs |       21544 B |
| SchemaSnapshotCompare             |   199.300 μs |    105.246 μs |     5.7689 μs |       25376 B |
| TemporalCurrentTimestamp          |   189.133 μs |    369.210 μs |    20.2377 μs |       10536 B |
| TemporalDateAdd                   |   337.217 μs |    495.646 μs |    27.1681 μs |       36512 B |
| TemporalNowWhere                  |   159.767 μs |    716.071 μs |    39.2503 μs |       14768 B |
| TemporalNowOrderBy                |   342.800 μs |  1,260.530 μs |    69.0939 μs |       50112 B |
| TemporalFieldMatrix               | 1,571.067 μs |    453.980 μs |    24.8842 μs |      694512 B |
| TemporalComparisonMatrix          | 1,827.083 μs |  1,840.903 μs |   100.9061 μs |      666000 B |
| TemporalArithmeticMatrix          | 2,154.267 μs |    885.210 μs |    48.5214 μs |      762952 B |
| TransactionCommit                 |   921.150 μs |  1,454.111 μs |    79.7047 μs |      258760 B |
| TransactionRollback               | 1,031.767 μs |    342.172 μs |    18.7556 μs |      258760 B |
| TransactionalUpdateDeleteCommit   |   895.767 μs |  2,204.150 μs |   120.8169 μs |      381536 B |
| ParameterTransactionCommit        | 1,766.200 μs |  1,046.498 μs |    57.3621 μs |      619528 B |
| ParameterTransactionRollback      |   996.983 μs |  1,109.387 μs |    60.8092 μs |      324000 B |
| SavepointCreate                   |    93.333 μs |    119.637 μs |     6.5577 μs |        2096 B |
| RollbackToSavepoint               | 1,132.850 μs |  1,085.960 μs |    59.5251 μs |      293552 B |
| ReleaseSavepoint                  |     7.067 μs |     36.866 μs |     2.0207 μs |             - |
| NestedSavepointFlow               | 1,270.067 μs |    389.769 μs |    21.3645 μs |      328280 B |
| TempTableRollback                 |   462.300 μs |  1,783.515 μs |    97.7605 μs |      135728 B |
