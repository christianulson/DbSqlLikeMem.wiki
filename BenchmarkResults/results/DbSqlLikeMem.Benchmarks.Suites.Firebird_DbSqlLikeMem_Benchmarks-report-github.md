```

BenchmarkDotNet v0.15.8, Windows 11 (10.0.26200.8246/25H2/2025Update/HudsonValley2)
Intel Core Ultra 9 285H 2.90GHz, 1 CPU, 16 logical and 16 physical cores
.NET SDK 10.0.202
  [Host] : .NET 8.0.26 (8.0.26, 8.0.2626.16921), X64 RyuJIT x86-64-v3

Job=InProcess-PreProvisioned  Toolchain=InProcessNoEmitToolchain  InvocationCount=1  
IterationCount=3  LaunchCount=1  RunStrategy=Throughput  
UnrollFactor=1  WarmupCount=1  

```
| Method                            | Mean [μs]    | Error [μs]   | StdDev [μs] | Median [μs]  | Allocated [B] |
|---------------------------------- |-------------:|-------------:|------------:|-------------:|--------------:|
| CteSimple                         |   463.467 μs | 1,951.162 μs | 106.9498 μs |   470.000 μs |       60792 B |
| WindowRowNumber                   |   370.850 μs | 1,261.099 μs |  69.1251 μs |   366.050 μs |       75104 B |
| WindowLag                         |   702.267 μs | 2,997.566 μs | 164.3067 μs |   749.200 μs |       88016 B |
| WindowLead                        |   515.067 μs | 1,071.887 μs |  58.7538 μs |   514.300 μs |       87040 B |
| WindowRankDenseRank               | 1,195.833 μs | 1,476.836 μs |  80.9504 μs | 1,223.400 μs |      195808 B |
| WindowFirstLastValue              |   432.267 μs |   675.127 μs |  37.0060 μs |   420.600 μs |      148824 B |
| WindowNtile                       |   660.000 μs |   762.267 μs |  41.7824 μs |   661.900 μs |      109872 B |
| WindowPercentRankCumeDist         | 1,208.300 μs | 2,305.283 μs | 126.3603 μs | 1,221.400 μs |      407856 B |
| WindowNthValue                    |   675.333 μs | 1,778.876 μs |  97.5062 μs |   659.200 μs |      122384 B |
| SelectExistsPredicate             |   441.050 μs | 2,060.397 μs | 112.9373 μs |   387.050 μs |      151944 B |
| SelectNotExistsPredicate          |   554.383 μs | 1,081.319 μs |  59.2708 μs |   537.550 μs |      144032 B |
| SelectLeftJoinAntiJoin            |   465.900 μs | 1,556.876 μs |  85.3376 μs |   485.400 μs |      218272 B |
| SelectCorrelatedCount             |   600.800 μs | 1,308.874 μs |  71.7438 μs |   610.000 μs |      205904 B |
| SelectScalarCaseMatrix            |   951.100 μs | 1,723.294 μs |  94.4596 μs |   936.000 μs |      401520 B |
| GroupByHaving                     |   667.833 μs | 1,255.668 μs |  68.8274 μs |   636.900 μs |      224528 B |
| UnionAllProjection                |   387.333 μs |   501.056 μs |  27.4646 μs |   386.300 μs |       99864 B |
| UnionDistinctProjection           |   775.533 μs | 3,927.555 μs | 215.2825 μs |   742.300 μs |      125056 B |
| DistinctProjection                |   422.333 μs |   947.930 μs |  51.9592 μs |   449.900 μs |       62688 B |
| MultiJoinAggregate                |   652.167 μs | 2,030.360 μs | 111.2909 μs |   625.400 μs |      288256 B |
| SelectScalarSubquery              |   271.683 μs | 2,026.585 μs | 111.0839 μs |   237.850 μs |       42928 B |
| SelectInSubquery                  |   632.733 μs |   868.586 μs |  47.6101 μs |   631.600 μs |      129680 B |
| SelectNotInSubquery               |   545.100 μs | 1,092.817 μs |  59.9010 μs |   513.200 μs |      131432 B |
| SelectBetweenLikeOrderByMatrix    |   373.733 μs | 1,191.529 μs |  65.3117 μs |   338.400 μs |       93744 B |
| CrossApplyProjection              |   779.933 μs | 1,974.689 μs | 108.2394 μs |   832.000 μs |      206256 B |
| OuterApplyProjection              |   660.900 μs |   821.229 μs |  45.0143 μs |   682.100 μs |      164160 B |
| PagedNameProjection               |   438.133 μs | 1,876.374 μs | 102.8504 μs |   472.500 μs |       82216 B |
| ParseSimpleSelect                 |    11.567 μs |    27.628 μs |   1.5144 μs |    10.900 μs |        1704 B |
| ParseComplexJoin                  |     7.400 μs |    53.718 μs |   2.9445 μs |     9.100 μs |        2184 B |
| ParseInsertReturning              |     7.267 μs |    31.086 μs |   1.7039 μs |     7.400 μs |        1040 B |
| ParseOnConflictDoUpdate           |    14.400 μs |    88.477 μs |   4.8497 μs |    15.200 μs |        1616 B |
| ParseAutoDialectTopLimitFetch     |    12.283 μs |    49.974 μs |   2.7392 μs |    11.750 μs |         648 B |
| PivotCount                        |   305.200 μs |   784.020 μs |  42.9748 μs |   321.300 μs |       62696 B |
| ReturningInsert                   |   746.100 μs | 1,046.574 μs |  57.3663 μs |   725.600 μs |      235456 B |
| ReturningUpdate                   |   915.600 μs | 2,290.599 μs | 125.5554 μs |   882.800 μs |      286560 B |
| MergeBasic                        | 1,138.967 μs | 1,597.006 μs |  87.5373 μs | 1,105.500 μs |      387896 B |
| PartitionPruningSelect            |   411.317 μs |   939.030 μs |  51.4714 μs |   438.550 μs |      140696 B |
| InsertBatch10                     | 1,211.283 μs | 1,620.705 μs |  88.8363 μs | 1,175.950 μs |      532208 B |
| BatchInsert10                     | 1,145.200 μs | 4,033.650 μs | 221.0980 μs | 1,186.400 μs |      428960 B |
| BatchInsert100                    | 2,357.267 μs | 2,570.148 μs | 140.8785 μs | 2,389.700 μs |     2123744 B |
| BatchMixedReadWrite               |   921.300 μs | 1,736.129 μs |  95.1631 μs |   917.300 μs |      288256 B |
| BatchScalar                       |   885.133 μs |   880.305 μs |  48.2525 μs |   885.700 μs |      273496 B |
| BatchNonQuery                     |   706.317 μs | 2,716.804 μs | 148.9172 μs |   682.650 μs |      269784 B |
| BatchReaderMultiResult            |   709.567 μs | 1,680.825 μs |  92.1317 μs |   679.400 μs |      271824 B |
| BatchTransactionControl           |   550.967 μs | 2,287.962 μs | 125.4109 μs |   524.200 μs |      212576 B |
| ParseMultiStatementBatch          |     7.900 μs |    18.959 μs |   1.0392 μs |     7.300 μs |        2536 B |
| RowCountInBatch                   |   468.467 μs | 1,116.615 μs |  61.2054 μs |   473.500 μs |      222288 B |
| ConnectionOpen                    |   110.750 μs |   434.649 μs |  23.8246 μs |    97.650 μs |       20704 B |
| CreateSchema                      |   355.300 μs |   408.855 μs |  22.4107 μs |   354.500 μs |      132656 B |
| InsertSingle                      |   885.900 μs | 1,142.477 μs |  62.6230 μs |   916.100 μs |      235456 B |
| InsertCustomStartId               | 1,179.200 μs | 1,627.401 μs |  89.2034 μs | 1,128.400 μs |      343656 B |
| InsertBatch100                    | 4,468.767 μs | 3,377.820 μs | 185.1497 μs | 4,392.900 μs |     3507640 B |
| InsertBatch100Parallel            | 5,361.317 μs | 4,943.943 μs | 270.9942 μs | 5,398.250 μs |     5496520 B |
| SelectByPk                        |   324.467 μs |   876.657 μs |  48.0525 μs |   346.900 μs |       46760 B |
| SelectJoin                        |   337.300 μs | 1,454.824 μs |  79.7438 μs |   318.700 μs |       99384 B |
| UpdateByPk                        |   696.300 μs | 1,134.975 μs |  62.2118 μs |   697.700 μs |      284736 B |
| UpdateDeleteRoundTrip             | 1,167.717 μs | 2,157.629 μs | 118.2669 μs | 1,104.650 μs |      315672 B |
| DeleteByPk                        | 1,005.617 μs |   585.479 μs |  32.0921 μs | 1,014.050 μs |      279808 B |
| ParameterProjection               | 1,297.533 μs | 3,244.890 μs | 177.8634 μs | 1,210.000 μs |      406208 B |
| ParameterInsertSingle             |   992.100 μs | 1,255.490 μs |  68.8177 μs |   993.900 μs |      240040 B |
| ParameterSelectByNameMatrix       |   571.300 μs |   124.900 μs |   6.8462 μs |   569.000 μs |       81832 B |
| ParameterSelectByIdMatrix         |   299.967 μs | 1,099.292 μs |  60.2559 μs |   331.300 μs |       54928 B |
| ParameterRoundTripMatrix          |   819.667 μs | 1,480.770 μs |  81.1660 μs |   863.700 μs |      311048 B |
| ParameterTypeMatrix               | 1,308.700 μs |   305.390 μs |  16.7395 μs | 1,313.100 μs |      433072 B |
| ParameterDateCurrencyMatrix       |   713.700 μs | 1,706.555 μs |  93.5420 μs |   686.600 μs |      222864 B |
| TypedFieldStorageMatrix           | 1,743.217 μs | 6,295.695 μs | 345.0883 μs | 1,618.850 μs |      704608 B |
| TypedFieldFunctionMatrix          | 1,351.967 μs | 1,313.417 μs |  71.9928 μs | 1,377.900 μs |      589760 B |
| TypedFieldCalculationMatrix       | 1,323.583 μs | 2,072.491 μs | 113.6002 μs | 1,262.650 μs |      630928 B |
| TypedFieldAndFunctionBlend        | 1,816.800 μs | 5,181.630 μs | 284.0226 μs | 1,661.800 μs |     1054952 B |
| TypedFieldCompoundPredicateMatrix |   894.850 μs |   892.756 μs |  48.9350 μs |   880.150 μs |      352168 B |
| TypedFieldCastCalculationMatrix   | 1,727.917 μs | 2,898.607 μs | 158.8824 μs | 1,647.250 μs |      724816 B |
| TypedFieldNullComparisonMatrix    | 1,334.633 μs | 2,225.442 μs | 121.9840 μs | 1,326.900 μs |      680672 B |
| TypedFieldTextLengthMatrix        | 1,853.700 μs | 4,045.617 μs | 221.7539 μs | 1,740.600 μs |      746664 B |
| TypedFieldTextCaseMatrix          | 1,614.183 μs | 2,306.617 μs | 126.4335 μs | 1,591.150 μs |      663312 B |
| TypedFieldPredicateMatrix         | 1,021.150 μs |   964.843 μs |  52.8863 μs | 1,043.550 μs |      530768 B |
| StoredProcedureCall               |   569.517 μs | 2,326.553 μs | 127.5262 μs |   544.350 μs |       12336 B |
| RowCountAfterInsert               |   479.917 μs | 1,030.013 μs |  56.4585 μs |   457.450 μs |      183424 B |
| RowCountAfterUpdate               |   529.267 μs | 1,231.972 μs |  67.5285 μs |   560.300 μs |      235320 B |
| RowCountAfterSelect               |   276.267 μs |   311.174 μs |  17.0565 μs |   267.800 μs |       45952 B |
| ExecutionPlan                     |   390.233 μs |   424.073 μs |  23.2449 μs |   391.900 μs |       47928 B |
| ExecutionPlanSelect               |   231.017 μs | 1,042.332 μs |  57.1337 μs |   228.750 μs |       46296 B |
| ExecutionPlanJoin                 |   352.033 μs |   742.146 μs |  40.6795 μs |   329.200 μs |       83944 B |
| ExecutionPlanDml                  |   221.300 μs |   356.304 μs |  19.5302 μs |   215.400 μs |       29136 B |
| DebugTraceSelect                  |   252.983 μs | 1,330.188 μs |  72.9121 μs |   257.650 μs |       45736 B |
| DebugTraceBatch                   |   292.467 μs |   996.250 μs |  54.6078 μs |   264.400 μs |       82440 B |
| DebugTraceJson                    |    68.250 μs |   265.551 μs |  14.5558 μs |    72.850 μs |       19008 B |
| LastExecutionPlansHistory         |   396.533 μs | 1,320.954 μs |  72.4060 μs |   406.400 μs |       57496 B |
| Upsert                            |   966.767 μs | 2,495.135 μs | 136.7667 μs |   984.000 μs |      387800 B |
| StringAggregate                   |   271.700 μs | 1,417.373 μs |  77.6910 μs |   228.000 μs |       60824 B |
| DateScalar                        |   288.933 μs |   364.881 μs |  20.0003 μs |   283.800 μs |       28264 B |
| StringAggregateOrdered            |   306.817 μs | 1,077.032 μs |  59.0358 μs |   274.650 μs |       76808 B |
| StringAggregateDistinct           |   307.767 μs | 1,202.876 μs |  65.9337 μs |   334.300 μs |       76472 B |
| StringAggregateCustomSeparator    |   411.317 μs | 1,000.605 μs |  54.8465 μs |   382.750 μs |       55056 B |
| StringAggregateLargeGroup         |   485.533 μs | 1,844.696 μs | 101.1140 μs |   437.600 μs |      271736 B |
| ParseStringAggregateWithinGroup   |     7.633 μs |    47.585 μs |   2.6083 μs |     6.600 μs |        1144 B |
| JsonScalarRead                    |     2.367 μs |    24.836 μs |   1.3614 μs |     1.900 μs |             - |
| JsonPathRead                      |     3.733 μs |    19.163 μs |   1.0504 μs |     3.700 μs |         624 B |
| JsonTypedFieldMatrix              |     2.000 μs |    22.119 μs |   1.2124 μs |     2.200 μs |             - |
| ParseJsonExtract                  |     7.783 μs |    26.396 μs |   1.4468 μs |     7.050 μs |         800 B |
| JsonInsertCast                    |     2.867 μs |    15.300 μs |   0.8386 μs |     3.300 μs |             - |
| ExecuteBlockSqlState23000         |   542.300 μs |   354.121 μs |  19.4106 μs |   533.100 μs |      212656 B |
| CreateTableWithFK                 |   544.167 μs | 2,470.481 μs | 135.4154 μs |   612.500 μs |      262856 B |
| CreateTableWithFKInsert           |   561.300 μs |   556.577 μs |  30.5079 μs |   574.600 μs |      262968 B |
| DropTable                         |   265.233 μs | 1,105.516 μs |  60.5971 μs |   238.500 μs |      132656 B |
| TempTableCreateAndUse             |   833.600 μs |   446.144 μs |  24.4547 μs |   826.200 μs |      281808 B |
| TempTableCrossConnectionIsolation |   687.183 μs |   620.920 μs |  34.0347 μs |   668.950 μs |      153024 B |
| ResetVolatileData                 |   107.333 μs |   206.447 μs |  11.3161 μs |   100.800 μs |       20584 B |
| ResetAllVolatileData              |    93.067 μs |   479.773 μs |  26.2980 μs |    86.900 μs |       21664 B |
| ConnectionReopenAfterClose        |    53.983 μs |   539.917 μs |  29.5947 μs |    41.650 μs |       19584 B |
| FluentSchemaBuild                 |     8.083 μs |    26.895 μs |   1.4742 μs |     7.550 μs |         216 B |
| FluentSeed100                     |    15.200 μs |   153.323 μs |   8.4042 μs |    10.600 μs |        8576 B |
| FluentSeed1000                    |    46.400 μs |   168.821 μs |   9.2536 μs |    46.100 μs |       80576 B |
| FluentScenarioCompose             |    17.433 μs |   115.878 μs |   6.3516 μs |    20.000 μs |        1856 B |
| SchemaSnapshotExport              |    89.167 μs |    82.245 μs |   4.5081 μs |    87.800 μs |        5544 B |
| SchemaSnapshotToJson              |    37.917 μs |   286.330 μs |  15.6947 μs |    36.550 μs |       16696 B |
| SchemaSnapshotLoadJson            |    20.233 μs |   143.191 μs |   7.8488 μs |    18.800 μs |        1032 B |
| SchemaSnapshotApply               |    90.433 μs |   227.208 μs |  12.4540 μs |    95.200 μs |        3912 B |
| SchemaSnapshotRoundTrip           |   167.183 μs |   465.302 μs |  25.5048 μs |   169.850 μs |       25824 B |
| SchemaSnapshotCompare             |   161.200 μs |   793.189 μs |  43.4774 μs |   141.800 μs |       31216 B |
| TemporalCurrentTimestamp          |   256.867 μs |   682.852 μs |  37.4294 μs |   246.800 μs |       28264 B |
| TemporalDateAdd                   |   328.833 μs |   425.866 μs |  23.3432 μs |   318.200 μs |       33744 B |
| TemporalNowWhere                  |   138.667 μs |   779.424 μs |  42.7229 μs |   143.100 μs |       15176 B |
| TemporalNowOrderBy                |   289.983 μs |   574.612 μs |  31.4964 μs |   272.150 μs |       47928 B |
| TemporalFieldMatrix               | 1,603.733 μs |   666.414 μs |  36.5284 μs | 1,600.200 μs |      598936 B |
| TemporalComparisonMatrix          | 1,799.133 μs | 1,024.398 μs |  56.1507 μs | 1,810.700 μs |      552056 B |
| TemporalArithmeticMatrix          | 2,022.250 μs |   319.077 μs |  17.4897 μs | 2,016.250 μs |      639560 B |
| TransactionCommit                 |   975.133 μs | 1,022.255 μs |  56.0332 μs |   996.300 μs |      198400 B |
| TransactionRollback               |   959.467 μs | 1,048.342 μs |  57.4631 μs |   950.200 μs |      198400 B |
| TransactionalUpdateDeleteCommit   |   976.950 μs |   247.792 μs |  13.5823 μs |   983.350 μs |      317744 B |
| ParameterTransactionCommit        | 1,717.533 μs |   308.537 μs |  16.9119 μs | 1,716.800 μs |      492696 B |
| ParameterTransactionRollback      |   708.400 μs | 1,534.440 μs |  84.1078 μs |   665.600 μs |      266992 B |
| SavepointCreate                   |    93.000 μs |   345.631 μs |  18.9452 μs |   100.800 μs |        3784 B |
| RollbackToSavepoint               |   954.017 μs | 2,441.018 μs | 133.8005 μs |   983.450 μs |      232520 B |
| ReleaseSavepoint                  |    88.033 μs |   492.115 μs |  26.9745 μs |    95.900 μs |        6744 B |
| NestedSavepointFlow               |   929.500 μs | 4,855.281 μs | 266.1343 μs |   874.900 μs |      266440 B |
| TempTableRollback                 |   704.583 μs | 2,127.649 μs | 116.6236 μs |   675.650 μs |      142296 B |
