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
| Method                            | Mean [μs]     | Error [μs]     | StdDev [μs]   | Median [μs]   | Allocated [B] |
|---------------------------------- |--------------:|---------------:|--------------:|--------------:|--------------:|
| CteSimple                         |   350.5333 μs |  1,553.7209 μs |    85.1647 μs |   306.5000 μs |       58768 B |
| WindowRowNumber                   |   375.5333 μs |  1,292.4391 μs |    70.8429 μs |   369.5000 μs |       74920 B |
| WindowLag                         |   421.0667 μs |  1,265.4574 μs |    69.3640 μs |   431.7000 μs |       86592 B |
| WindowLead                        |   462.7667 μs |    824.8712 μs |    45.2140 μs |   468.4000 μs |       86624 B |
| WindowRankDenseRank               | 1,045.0333 μs |  1,993.3856 μs |   109.2642 μs | 1,000.1000 μs |      196200 B |
| WindowFirstLastValue              |   628.2667 μs |  1,755.5442 μs |    96.2273 μs |   615.6000 μs |      148360 B |
| WindowNtile                       |   451.0667 μs |  2,184.2981 μs |   119.7287 μs |   412.2000 μs |      109736 B |
| WindowPercentRankCumeDist         | 1,674.4667 μs |  3,416.4649 μs |   187.2680 μs | 1,643.2000 μs |      406680 B |
| WindowNthValue                    |   435.5667 μs |    595.5684 μs |    32.6451 μs |   426.8000 μs |      121968 B |
| SelectExistsPredicate             |   465.5667 μs |  1,101.0299 μs |    60.3512 μs |   466.0000 μs |      151760 B |
| SelectNotExistsPredicate          |   479.6000 μs |  2,291.6665 μs |   125.6140 μs |   441.7000 μs |      143800 B |
| SelectLeftJoinAntiJoin            |   518.1000 μs |  2,380.1515 μs |   130.4641 μs |   451.8000 μs |      218064 B |
| SelectCorrelatedCount             |   640.4667 μs |  1,865.0763 μs |   102.2311 μs |   605.9000 μs |      203560 B |
| SelectScalarCaseMatrix            | 1,062.0333 μs |  3,473.7012 μs |   190.4053 μs |   963.7000 μs |      398752 B |
| GroupByHaving                     |   578.5667 μs |  4,893.4903 μs |   268.2287 μs |   453.4000 μs |      216064 B |
| UnionAllProjection                |   455.7333 μs |  1,996.1804 μs |   109.4174 μs |   451.3000 μs |       96216 B |
| UnionDistinctProjection           |   524.2333 μs |  1,479.4977 μs |    81.0963 μs |   480.7000 μs |      120304 B |
| DistinctProjection                |   276.0667 μs |  1,127.3563 μs |    61.7942 μs |   246.4000 μs |       62344 B |
| MultiJoinAggregate                |   669.1333 μs |  1,200.5705 μs |    65.8073 μs |   643.5000 μs |      288120 B |
| SelectScalarSubquery              |   214.2667 μs |    716.5263 μs |    39.2752 μs |   192.7000 μs |       42512 B |
| SelectInSubquery                  |   441.6000 μs |  1,106.4468 μs |    60.6481 μs |   414.3000 μs |      128800 B |
| SelectNotInSubquery               |   446.9333 μs |  1,992.8170 μs |   109.2330 μs |   387.4000 μs |      129592 B |
| SelectBetweenLikeOrderByMatrix    |   401.2000 μs |  1,084.6549 μs |    59.4536 μs |   419.3000 μs |       93400 B |
| CrossApplyProjection              |   545.0667 μs |  1,258.4286 μs |    68.9787 μs |   537.3000 μs |      203424 B |
| OuterApplyProjection              |   472.9000 μs |  1,035.6410 μs |    56.7670 μs |   459.4000 μs |      161968 B |
| PagedNameProjection               |   301.7333 μs |  1,159.2652 μs |    63.5432 μs |   336.3000 μs |       81416 B |
| ParseSimpleSelect                 |     5.8667 μs |     49.5388 μs |     2.7154 μs |     4.4000 μs |         360 B |
| ParseComplexJoin                  |     6.8000 μs |     46.5841 μs |     2.5534 μs |     6.2000 μs |        2184 B |
| ParseInsertReturning              |     5.5667 μs |     15.9393 μs |     0.8737 μs |     5.8000 μs |        1040 B |
| ParseOnConflictDoUpdate           |     3.3333 μs |     31.4054 μs |     1.7214 μs |     2.6000 μs |        1616 B |
| ParseAutoDialectTopLimitFetch     |     2.7667 μs |     16.3516 μs |     0.8963 μs |     2.3000 μs |         648 B |
| PivotCount                        |   307.9000 μs |    892.0807 μs |    48.8980 μs |   333.8000 μs |       62352 B |
| ReturningInsert                   |   892.7667 μs |  2,463.5351 μs |   135.0347 μs |   853.8000 μs |      235328 B |
| ReturningUpdate                   | 1,123.5333 μs |  1,903.7780 μs |   104.3525 μs | 1,122.7000 μs |      285208 B |
| MergeBasic                        | 1,144.3667 μs |  2,895.4675 μs |   158.7103 μs | 1,105.5000 μs |      322616 B |
| PartitionPruningSelect            |   365.4333 μs |    584.3728 μs |    32.0314 μs |   354.5000 μs |      139680 B |
| InsertBatch10                     | 1,718.2333 μs |  2,996.2849 μs |   164.2365 μs | 1,706.1000 μs |      534024 B |
| BatchInsert10                     | 1,792.8333 μs |  4,496.3298 μs |   246.4590 μs | 1,790.4000 μs |      416856 B |
| BatchInsert100                    | 3,961.5667 μs |  9,142.5099 μs |   501.1318 μs | 3,676.8000 μs |     1978536 B |
| BatchMixedReadWrite               | 1,127.4333 μs |  1,245.5351 μs |    68.2720 μs | 1,113.2000 μs |      288488 B |
| BatchScalar                       | 1,076.5667 μs |  2,698.1240 μs |   147.8933 μs | 1,018.4000 μs |      273584 B |
| BatchNonQuery                     | 1,122.7667 μs |  1,856.2764 μs |   101.7488 μs | 1,103.7000 μs |      269368 B |
| BatchReaderMultiResult            | 1,057.8667 μs |  2,909.3918 μs |   159.4736 μs | 1,054.7000 μs |      271912 B |
| BatchTransactionControl           |   859.2333 μs |  1,540.8812 μs |    84.4609 μs |   860.8000 μs |      212472 B |
| ParseMultiStatementBatch          |     5.0667 μs |     22.9562 μs |     1.2583 μs |     4.9000 μs |        2488 B |
| RowCountInBatch                   |   915.8000 μs |  1,441.5589 μs |    79.0167 μs |   898.6000 μs |      222184 B |
| ConnectionOpen                    |    42.7333 μs |    473.8360 μs |    25.9725 μs |    38.4000 μs |       18536 B |
| CreateSchema                      |   524.4667 μs |    857.9058 μs |    47.0247 μs |   502.1000 μs |      132656 B |
| InsertSingle                      |   866.6333 μs |  1,879.4101 μs |   103.0168 μs |   826.9000 μs |      235328 B |
| InsertCustomStartId               | 1,168.5667 μs |  2,533.2756 μs |   138.8574 μs | 1,102.7000 μs |      342520 B |
| InsertBatch100                    | 7,731.3667 μs | 26,048.1481 μs | 1,427.7869 μs | 7,086.0000 μs |     3529688 B |
| InsertBatch100Parallel            | 9,739.4667 μs | 20,706.2646 μs | 1,134.9802 μs | 9,729.9000 μs |     5522456 B |
| SelectByPk                        |   192.6333 μs |    698.7139 μs |    38.2989 μs |   181.0000 μs |       46464 B |
| SelectJoin                        |   340.5333 μs |  1,485.0461 μs |    81.4004 μs |   347.9000 μs |       99088 B |
| UpdateByPk                        | 1,065.5667 μs |  1,860.4888 μs |   101.9797 μs | 1,080.1000 μs |      285208 B |
| UpdateDeleteRoundTrip             | 1,077.8333 μs |  2,372.0518 μs |   130.0202 μs | 1,069.1000 μs |      315304 B |
| DeleteByPk                        | 1,248.8000 μs |  1,698.6111 μs |    93.1066 μs | 1,237.6000 μs |      278576 B |
| ParameterProjection               |     0.2333 μs |      3.7977 μs |     0.2082 μs |     0.3000 μs |             - |
| ParameterInsertSingle             |   899.1833 μs |  1,813.8741 μs |    99.4246 μs |   882.3500 μs |      238352 B |
| ParameterSelectByNameMatrix       |   357.1333 μs |  1,673.3247 μs |    91.7206 μs |   372.5000 μs |       80096 B |
| ParameterSelectByIdMatrix         |   263.8167 μs |  1,326.7055 μs |    72.7212 μs |   235.9500 μs |       54632 B |
| ParameterRoundTripMatrix          | 1,394.7000 μs |  1,818.4489 μs |    99.6753 μs | 1,371.9000 μs |      309608 B |
| ParameterTypeMatrix               |     0.8667 μs |     12.1473 μs |     0.6658 μs |     1.2000 μs |             - |
| ParameterDateCurrencyMatrix       | 1,058.2000 μs |    798.7397 μs |    43.7816 μs | 1,070.8000 μs |      222568 B |
| TypedFieldStorageMatrix           |     0.3333 μs |      1.0533 μs |     0.0577 μs |     0.3000 μs |             - |
| TypedFieldFunctionMatrix          | 2,202.7833 μs |  1,854.6118 μs |   101.6575 μs | 2,177.6500 μs |      590816 B |
| TypedFieldCalculationMatrix       | 2,488.8667 μs |  5,390.2659 μs |   295.4587 μs | 2,423.0000 μs |      629912 B |
| TypedFieldAndFunctionBlend        | 2,918.1667 μs |  6,907.5006 μs |   378.6234 μs | 2,876.5000 μs |     1058608 B |
| TypedFieldCompoundPredicateMatrix | 1,142.7667 μs |  1,913.0145 μs |   104.8588 μs | 1,116.7000 μs |      352784 B |
| TypedFieldCastCalculationMatrix   | 2,629.4000 μs |  3,788.8628 μs |   207.6804 μs | 2,602.3000 μs |      722280 B |
| TypedFieldNullComparisonMatrix    | 2,415.3667 μs |  6,212.2049 μs |   340.5119 μs | 2,298.6000 μs |      681304 B |
| TypedFieldTextLengthMatrix        | 2,915.7000 μs |  8,986.1683 μs |   492.5622 μs | 2,682.1000 μs |      745224 B |
| TypedFieldTextCaseMatrix          | 2,311.2667 μs |  4,144.5290 μs |   227.1756 μs | 2,225.2000 μs |      661872 B |
| TypedFieldPredicateMatrix         | 1,898.0333 μs |  2,222.4736 μs |   121.8213 μs | 1,868.2000 μs |      531400 B |
| StoredProcedureCall               |   236.2333 μs |    592.0568 μs |    32.4526 μs |   245.7000 μs |       12336 B |
| RowCountAfterInsert               |   770.3000 μs |  1,704.9010 μs |    93.4514 μs |   787.9000 μs |      183128 B |
| RowCountAfterUpdate               |   938.1667 μs |  1,448.4095 μs |    79.3922 μs |   896.8000 μs |      235504 B |
| RowCountAfterSelect               |   163.4667 μs |    547.9569 μs |    30.0354 μs |   167.8000 μs |       46192 B |
| ExecutionPlan                     |   216.3333 μs |    894.2446 μs |    49.0166 μs |   201.7000 μs |       46000 B |
| ExecutionPlanSelect               |   259.4333 μs |    466.3737 μs |    25.5635 μs |   256.1000 μs |       46000 B |
| ExecutionPlanJoin                 |   312.8333 μs |    681.5400 μs |    37.3575 μs |   297.0000 μs |       83600 B |
| ExecutionPlanDml                  |   307.0667 μs |  2,334.0320 μs |   127.9362 μs |   299.1000 μs |       28168 B |
| DebugTraceSelect                  |   263.4333 μs |  1,402.2130 μs |    76.8600 μs |   262.0000 μs |       45440 B |
| DebugTraceBatch                   |   360.7000 μs |  1,123.7467 μs |    61.5963 μs |   372.1000 μs |       82768 B |
| DebugTraceJson                    |    28.6333 μs |    234.3756 μs |    12.8469 μs |    29.9000 μs |         960 B |
| LastExecutionPlansHistory         |   298.2333 μs |  1,540.8996 μs |    84.4619 μs |   252.5000 μs |       55032 B |
| Upsert                            | 1,292.5333 μs |  2,595.4864 μs |   142.2674 μs | 1,241.4000 μs |      322616 B |
| StringAggregate                   |   285.2667 μs |    580.2603 μs |    31.8060 μs |   288.9000 μs |       60528 B |
| DateScalar                        |   174.6333 μs |  1,063.2841 μs |    58.2822 μs |   184.9000 μs |       27968 B |
| StringAggregateOrdered            |   331.5667 μs |  1,667.0554 μs |    91.3769 μs |   282.4000 μs |       75016 B |
| StringAggregateDistinct           |   321.8333 μs |  1,343.1176 μs |    73.6208 μs |   281.7000 μs |       74232 B |
| StringAggregateCustomSeparator    |   283.9000 μs |  1,511.8620 μs |    82.8703 μs |   269.3000 μs |       54760 B |
| StringAggregateLargeGroup         |   365.8167 μs |  1,387.3117 μs |    76.0432 μs |   374.1500 μs |      271440 B |
| ParseStringAggregateWithinGroup   |     4.3333 μs |     42.0134 μs |     2.3029 μs |     4.9000 μs |        1144 B |
| SequenceNextValue                 |   345.5000 μs |  1,037.4264 μs |    56.8648 μs |   323.9000 μs |       69896 B |
| JsonScalarRead                    |     0.1333 μs |      2.2956 μs |     0.1258 μs |     0.1500 μs |             - |
| JsonPathRead                      |     0.2000 μs |      1.8244 μs |     0.1000 μs |     0.2000 μs |             - |
| JsonTypedFieldMatrix              |     0.7000 μs |      3.1599 μs |     0.1732 μs |     0.8000 μs |             - |
| ParseJsonExtract                  |     6.4000 μs |     41.8016 μs |     2.2913 μs |     5.9000 μs |         800 B |
| JsonInsertCast                    |     0.5000 μs |      3.1599 μs |     0.1732 μs |     0.4000 μs |             - |
| ExecuteBlockSqlState23000         |   969.0667 μs |  2,244.1420 μs |   123.0090 μs |   920.2000 μs |      212648 B |
| CreateTableWithFK                 |   948.0667 μs |  1,647.3802 μs |    90.2985 μs |   911.0000 μs |      260784 B |
| CreateTableWithFKInsert           |   954.7667 μs |  4,726.0934 μs |   259.0531 μs |   827.9000 μs |      260896 B |
| DropTable                         |   518.5667 μs |  1,500.5063 μs |    82.2478 μs |   529.0000 μs |      132656 B |
| TempTableCreateAndUse             | 1,104.4333 μs |  2,807.5141 μs |   153.8893 μs | 1,018.4000 μs |      282688 B |
| TempTableCrossConnectionIsolation |   792.0333 μs |  4,318.7220 μs |   236.7237 μs |   691.7000 μs |      152944 B |
| ResetVolatileData                 |    67.3667 μs |    265.4906 μs |    14.5524 μs |    72.7000 μs |       20048 B |
| ResetAllVolatileData              |    85.5333 μs |    715.3874 μs |    39.2128 μs |    73.7000 μs |       20120 B |
| ConnectionReopenAfterClose        |    40.0667 μs |    233.7001 μs |    12.8099 μs |    42.0000 μs |       19048 B |
| FluentSchemaBuild                 |     2.2667 μs |     13.6929 μs |     0.7506 μs |     2.3000 μs |         216 B |
| FluentSeed100                     |    12.7667 μs |    111.7096 μs |     6.1232 μs |    10.5000 μs |        8040 B |
| FluentSeed1000                    |    55.1667 μs |    471.3958 μs |    25.8388 μs |    40.6000 μs |       80040 B |
| FluentScenarioCompose             |     6.7667 μs |     45.8761 μs |     2.5146 μs |     7.8000 μs |        1320 B |
| SchemaSnapshotExport              |    31.3833 μs |    184.7697 μs |    10.1278 μs |    26.2500 μs |        3912 B |
| SchemaSnapshotToJson              |    22.6000 μs |     93.7557 μs |     5.1391 μs |    20.2000 μs |         288 B |
| SchemaSnapshotLoadJson            |     9.8667 μs |     62.8107 μs |     3.4429 μs |    11.0000 μs |         408 B |
| SchemaSnapshotApply               |    21.8167 μs |    325.4208 μs |    17.8374 μs |    12.9500 μs |        3912 B |
| SchemaSnapshotRoundTrip           |   102.6000 μs |    869.6976 μs |    47.6711 μs |    79.7000 μs |        8880 B |
| SchemaSnapshotCompare             |    92.9000 μs |    401.8302 μs |    22.0257 μs |   100.0000 μs |       14808 B |
| TemporalCurrentTimestamp          |   154.5000 μs |    214.8039 μs |    11.7741 μs |   157.9000 μs |       27968 B |
| TemporalDateAdd                   |   233.3667 μs |    874.0520 μs |    47.9097 μs |   226.6000 μs |       33448 B |
| TemporalNowWhere                  |    96.7000 μs |    513.6215 μs |    28.1533 μs |   110.6000 μs |       14592 B |
| TemporalNowOrderBy                |   187.9333 μs |    585.7182 μs |    32.1052 μs |   188.6000 μs |       46936 B |
| TemporalFieldMatrix               | 2,065.0167 μs |  6,088.2433 μs |   333.7172 μs | 1,959.4500 μs |      598088 B |
| TemporalComparisonMatrix          | 1,805.4333 μs |  1,460.0465 μs |    80.0301 μs | 1,773.5000 μs |      548776 B |
| TemporalArithmeticMatrix          | 2,244.9667 μs |    436.2514 μs |    23.9124 μs | 2,233.0000 μs |      636656 B |
| TransactionCommit                 |   931.9000 μs |  1,797.5085 μs |    98.5275 μs |   944.2000 μs |      198104 B |
| TransactionRollback               | 1,052.5667 μs |  2,892.0267 μs |   158.5217 μs |   974.3000 μs |      198104 B |
| TransactionalUpdateDeleteCommit   | 1,272.5667 μs |  3,008.2180 μs |   164.8906 μs | 1,255.8000 μs |      318384 B |
| ParameterTransactionCommit        | 1,816.4000 μs |  1,138.9052 μs |    62.4272 μs | 1,811.8000 μs |      474944 B |
| ParameterTransactionRollback      | 1,261.6667 μs |    568.5908 μs |    31.1664 μs | 1,249.4000 μs |      266424 B |
| SavepointCreate                   |    35.9000 μs |    293.2136 μs |    16.0720 μs |    39.3000 μs |        3248 B |
| RollbackToSavepoint               | 1,046.5000 μs |  1,065.2881 μs |    58.3920 μs | 1,051.2000 μs |      232464 B |
| ReleaseSavepoint                  |    76.9000 μs |    542.6611 μs |    29.7451 μs |    61.3000 μs |        6208 B |
| NestedSavepointFlow               | 1,168.8667 μs |  2,646.2608 μs |   145.0505 μs | 1,175.1000 μs |      266624 B |
| TempTableRollback                 |   545.4667 μs |  1,227.7230 μs |    67.2956 μs |   552.1000 μs |      142264 B |
