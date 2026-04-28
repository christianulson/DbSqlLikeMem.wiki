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
| Method                            | Mean [μs]      | Error [μs]     | StdDev [μs]   | Median [μs]    | Allocated [B] |
|---------------------------------- |---------------:|---------------:|--------------:|---------------:|--------------:|
| CteSimple                         |    442.4667 μs |  2,839.8166 μs |   155.6599 μs |    354.0000 μs |       59304 B |
| WindowRowNumber                   |    499.0000 μs |  1,348.7319 μs |    73.9285 μs |    519.1000 μs |       75456 B |
| WindowLag                         |    523.0000 μs |  1,586.7330 μs |    86.9742 μs |    495.5000 μs |       87128 B |
| WindowLead                        |    544.7667 μs |  2,727.6240 μs |   149.5103 μs |    506.8000 μs |       87160 B |
| WindowRankDenseRank               |  1,547.6000 μs |  4,157.2941 μs |   227.8753 μs |  1,470.6000 μs |      200856 B |
| WindowFirstLastValue              |    747.2667 μs |  3,325.8348 μs |   182.3002 μs |    649.4000 μs |      148896 B |
| WindowNtile                       |    631.6333 μs |  2,760.1235 μs |   151.2917 μs |    547.1000 μs |      110272 B |
| WindowPercentRankCumeDist         |  1,842.6000 μs |  5,330.2316 μs |   292.1680 μs |  1,696.5000 μs |      408264 B |
| WindowNthValue                    |    629.0000 μs |  1,993.6149 μs |   109.2768 μs |    601.5000 μs |      122504 B |
| SelectExistsPredicate             |    638.4000 μs |  1,883.6535 μs |   103.2494 μs |    585.2000 μs |      152296 B |
| SelectNotExistsPredicate          |    601.4000 μs |    893.5849 μs |    48.9804 μs |    587.6000 μs |      144336 B |
| SelectLeftJoinAntiJoin            |    602.9333 μs |  3,478.5351 μs |   190.6702 μs |    493.2000 μs |      218600 B |
| SelectCorrelatedCount             |    820.8333 μs |  2,645.3689 μs |   145.0016 μs |    772.2000 μs |      205144 B |
| SelectScalarCaseMatrix            |  1,298.0667 μs |  3,530.4056 μs |   193.5134 μs |  1,387.6000 μs |      401384 B |
| GroupByHaving                     |    525.4333 μs |  2,403.5994 μs |   131.7494 μs |    462.0000 μs |      216600 B |
| UnionAllProjection                |    525.0333 μs |  1,978.5621 μs |   108.4517 μs |    517.4000 μs |       96752 B |
| UnionDistinctProjection           |    761.3333 μs |  2,916.4183 μs |   159.8587 μs |    688.8000 μs |      120840 B |
| DistinctProjection                |    391.9000 μs |  2,846.6995 μs |   156.0372 μs |    357.4000 μs |       62880 B |
| MultiJoinAggregate                |    648.7333 μs |  1,928.4058 μs |   105.7024 μs |    607.7000 μs |      288656 B |
| SelectScalarSubquery              |    217.5333 μs |    872.0830 μs |    47.8018 μs |    222.6000 μs |       43048 B |
| SelectInSubquery                  |    486.9000 μs |  1,477.7156 μs |    80.9986 μs |    448.1000 μs |      129336 B |
| SelectNotInSubquery               |    534.5667 μs |  2,260.7037 μs |   123.9168 μs |    476.1000 μs |      130128 B |
| SelectBetweenLikeOrderByMatrix    |    411.4333 μs |  1,593.9641 μs |    87.3706 μs |    403.5000 μs |       93936 B |
| CrossApplyProjection              |    666.9000 μs |  2,432.9740 μs |   133.3595 μs |    605.5000 μs |      206056 B |
| OuterApplyProjection              |    557.0667 μs |  1,961.0061 μs |   107.4894 μs |    513.5000 μs |      163552 B |
| PagedNameProjection               |    291.4000 μs |  1,287.6644 μs |    70.5812 μs |    250.8000 μs |       81952 B |
| ParseSimpleSelect                 |      4.9667 μs |     10.0479 μs |     0.5508 μs |      4.7000 μs |         360 B |
| ParseComplexJoin                  |      6.5333 μs |     16.3516 μs |     0.8963 μs |      7.0000 μs |        2184 B |
| ParseInsertReturning              |      6.5000 μs |     22.8593 μs |     1.2530 μs |      6.4000 μs |        1040 B |
| ParseOnConflictDoUpdate           |      6.1667 μs |     37.4478 μs |     2.0526 μs |      6.7000 μs |        1616 B |
| ParseAutoDialectTopLimitFetch     |      6.1333 μs |     53.2621 μs |     2.9195 μs |      4.6000 μs |         648 B |
| PivotCount                        |    342.7333 μs |    445.9884 μs |    24.4461 μs |    354.8000 μs |       62888 B |
| ReturningInsert                   |  1,087.6000 μs |  1,928.6506 μs |   105.7158 μs |  1,068.4000 μs |      235864 B |
| ReturningUpdate                   |  1,105.0667 μs |  1,612.8734 μs |    88.4070 μs |  1,077.0000 μs |      285744 B |
| MergeBasic                        |  1,342.0000 μs |  1,992.6814 μs |   109.2256 μs |  1,298.9000 μs |      323152 B |
| PartitionPruningSelect            |    414.1333 μs |  1,013.6064 μs |    55.5592 μs |    440.5000 μs |      140216 B |
| InsertBatch10                     |  2,006.2000 μs |  4,779.0740 μs |   261.9572 μs |  2,091.6000 μs |      534560 B |
| BatchInsert10                     |  1,488.8667 μs |  3,147.3617 μs |   172.5175 μs |  1,413.8000 μs |      416400 B |
| BatchInsert100                    |  4,628.3333 μs |  8,000.8651 μs |   438.5544 μs |  4,578.2000 μs |     1982784 B |
| BatchMixedReadWrite               |  1,230.3000 μs |  2,519.6404 μs |   138.1100 μs |  1,193.1000 μs |      289024 B |
| BatchScalar                       |  1,327.4333 μs |  2,597.4758 μs |   142.3764 μs |  1,296.6000 μs |      274120 B |
| BatchNonQuery                     |  1,162.0333 μs |  2,686.0475 μs |   147.2313 μs |  1,080.3000 μs |      269904 B |
| BatchReaderMultiResult            |  1,240.6667 μs |  3,529.4556 μs |   193.4614 μs |  1,167.2000 μs |      272448 B |
| BatchTransactionControl           |    943.4000 μs |  1,681.1657 μs |    92.1504 μs |    943.7000 μs |      213008 B |
| ParseMultiStatementBatch          |      7.4000 μs |     83.6032 μs |     4.5826 μs |      6.4000 μs |        2488 B |
| RowCountInBatch                   |    923.2167 μs |  2,678.2607 μs |   146.8045 μs |    893.9500 μs |      222720 B |
| ConnectionOpen                    |     45.1333 μs |    274.1075 μs |    15.0248 μs |     39.3000 μs |       19072 B |
| CreateSchema                      |    536.6000 μs |  2,101.2136 μs |   115.1746 μs |    518.9000 μs |      132656 B |
| InsertSingle                      |  1,009.0000 μs |  1,983.9006 μs |   108.7443 μs |    971.2000 μs |      235864 B |
| InsertCustomStartId               |  1,217.3000 μs |  2,431.7664 μs |   133.2933 μs |  1,247.8000 μs |      343056 B |
| InsertBatch100                    |  9,605.4333 μs | 10,056.7881 μs |   551.2465 μs |  9,349.7000 μs |     3530224 B |
| InsertBatch100Parallel            | 11,460.1167 μs | 33,399.9702 μs | 1,830.7651 μs | 10,640.0500 μs |     5522992 B |
| SelectByPk                        |    307.6667 μs |  1,260.8647 μs |    69.1123 μs |    291.9000 μs |       47000 B |
| SelectJoin                        |    389.7833 μs |    995.7820 μs |    54.5822 μs |    379.8500 μs |       99624 B |
| UpdateByPk                        |  1,315.7333 μs |  2,562.2244 μs |   140.4442 μs |  1,319.8000 μs |      285744 B |
| UpdateDeleteRoundTrip             |  1,195.8000 μs |  2,743.4865 μs |   150.3798 μs |  1,140.5000 μs |      315840 B |
| DeleteByPk                        |  1,272.0000 μs |  2,689.3104 μs |   147.4102 μs |  1,228.0000 μs |      279112 B |
| ParameterProjection               |      0.3333 μs |      3.7977 μs |     0.2082 μs |      0.4000 μs |             - |
| ParameterInsertSingle             |  1,067.7667 μs |    886.1274 μs |    48.5716 μs |  1,046.8000 μs |      238888 B |
| ParameterSelectByNameMatrix       |    336.2667 μs |  1,349.3664 μs |    73.9633 μs |    318.8000 μs |       80632 B |
| ParameterSelectByIdMatrix         |    295.2167 μs |    925.6426 μs |    50.7376 μs |    272.4500 μs |       55168 B |
| ParameterRoundTripMatrix          |  1,429.5667 μs |    420.6448 μs |    23.0570 μs |  1,424.9000 μs |      311192 B |
| ParameterTypeMatrix               |      0.1667 μs |      3.7977 μs |     0.2082 μs |      0.1000 μs |             - |
| ParameterDateCurrencyMatrix       |  1,163.9667 μs |  1,650.3808 μs |    90.4629 μs |  1,133.2000 μs |      223104 B |
| TypedFieldStorageMatrix           |      0.4000 μs |      6.5779 μs |     0.3606 μs |      0.5000 μs |             - |
| TypedFieldFunctionMatrix          |  2,897.2500 μs |  4,602.5456 μs |   252.2811 μs |  2,814.3500 μs |      591352 B |
| TypedFieldCalculationMatrix       |  2,814.2000 μs |  6,735.4131 μs |   369.1907 μs |  2,704.9000 μs |      632520 B |
| TypedFieldAndFunctionBlend        |  3,800.0500 μs |  6,464.4120 μs |   354.3362 μs |  3,724.8500 μs |     1062080 B |
| TypedFieldCompoundPredicateMatrix |  1,542.2000 μs |  3,514.4286 μs |   192.6377 μs |  1,537.8000 μs |      353320 B |
| TypedFieldCastCalculationMatrix   |  3,256.5667 μs |  7,450.3513 μs |   408.3789 μs |  3,082.1000 μs |      725936 B |
| TypedFieldNullComparisonMatrix    |  3,340.8333 μs |  6,957.7380 μs |   381.3771 μs |  3,248.5000 μs |      681840 B |
| TypedFieldTextLengthMatrix        |  3,669.9000 μs |  5,210.8278 μs |   285.6231 μs |  3,702.2000 μs |      747832 B |
| TypedFieldTextCaseMatrix          |  3,323.5500 μs |  3,728.5309 μs |   204.3734 μs |  3,264.8500 μs |      664480 B |
| TypedFieldPredicateMatrix         |  2,482.7333 μs |  6,398.3667 μs |   350.7161 μs |  2,288.3000 μs |      531936 B |
| StoredProcedureCall               |    288.3667 μs |    152.3578 μs |     8.3512 μs |    285.8000 μs |       12336 B |
| RowCountAfterInsert               |    917.4000 μs |  1,940.3115 μs |   106.3550 μs |    870.1000 μs |      183664 B |
| RowCountAfterUpdate               |  1,136.2333 μs |  3,830.6958 μs |   209.9734 μs |  1,027.1000 μs |      236040 B |
| RowCountAfterSelect               |    206.9333 μs |  1,258.8781 μs |    69.0034 μs |    234.0000 μs |       46192 B |
| ExecutionPlan                     |    304.8333 μs |  1,203.8235 μs |    65.9856 μs |    298.4000 μs |       46536 B |
| ExecutionPlanSelect               |    255.8333 μs |  1,037.0499 μs |    56.8442 μs |    225.7000 μs |       46536 B |
| ExecutionPlanJoin                 |    454.6333 μs |  1,046.2808 μs |    57.3502 μs |    454.8000 μs |       84136 B |
| ExecutionPlanDml                  |    281.4333 μs |  1,700.6774 μs |    93.2199 μs |    259.7000 μs |       28704 B |
| DebugTraceSelect                  |    352.5333 μs |  2,017.3114 μs |   110.5756 μs |    290.4000 μs |       45976 B |
| DebugTraceBatch                   |    406.2333 μs |  1,292.1004 μs |    70.8244 μs |    396.3000 μs |       83304 B |
| DebugTraceJson                    |     46.4000 μs |    209.1991 μs |    11.4669 μs |     40.7000 μs |       17376 B |
| LastExecutionPlansHistory         |    303.4333 μs |    685.1783 μs |    37.5569 μs |    320.3000 μs |       55568 B |
| Upsert                            |  1,340.7667 μs |  4,673.6958 μs |   256.1810 μs |  1,216.3000 μs |      323152 B |
| StringAggregate                   |    295.1833 μs |    968.7646 μs |    53.1013 μs |    289.8500 μs |       61064 B |
| DateScalar                        |    171.2667 μs |    396.7636 μs |    21.7480 μs |    169.6000 μs |       28504 B |
| StringAggregateOrdered            |    343.8000 μs |  1,048.0904 μs |    57.4494 μs |    315.6000 μs |       75552 B |
| StringAggregateDistinct           |    326.7000 μs |  1,513.4958 μs |    82.9598 μs |    293.6000 μs |       74768 B |
| StringAggregateCustomSeparator    |    254.8667 μs |  1,197.3517 μs |    65.6309 μs |    219.4000 μs |       55296 B |
| StringAggregateLargeGroup         |    438.0000 μs |  2,347.1746 μs |   128.6566 μs |    386.1000 μs |      271976 B |
| ParseStringAggregateWithinGroup   |      6.1333 μs |     43.7215 μs |     2.3965 μs |      4.8000 μs |        1144 B |
| SequenceNextValue                 |    334.9000 μs |    694.1898 μs |    38.0509 μs |    317.0000 μs |       69896 B |
| JsonScalarRead                    |      0.2000 μs |      3.1599 μs |     0.1732 μs |      0.3000 μs |             - |
| JsonPathRead                      |      0.4333 μs |      6.4070 μs |     0.3512 μs |      0.4000 μs |             - |
| JsonTypedFieldMatrix              |      0.8000 μs |      4.8268 μs |     0.2646 μs |      0.7000 μs |             - |
| ParseJsonExtract                  |      8.1667 μs |     38.2828 μs |     2.0984 μs |      8.9000 μs |         800 B |
| JsonInsertCast                    |      0.5333 μs |      4.2132 μs |     0.2309 μs |      0.4000 μs |             - |
| ExecuteBlockSqlState23000         |    906.2667 μs |  1,232.9090 μs |    67.5799 μs |    872.2000 μs |      213184 B |
| CreateTableWithFK                 |    971.9667 μs |  2,472.2030 μs |   135.5098 μs |    952.9000 μs |      262856 B |
| CreateTableWithFKInsert           |    932.4667 μs |  1,480.2219 μs |    81.1360 μs |    905.3000 μs |      262968 B |
| DropTable                         |    525.7333 μs |  1,093.9699 μs |    59.9642 μs |    503.2000 μs |      132656 B |
| TempTableCreateAndUse             |  1,130.1667 μs |  1,945.8641 μs |   106.6594 μs |  1,131.8000 μs |      283224 B |
| TempTableCrossConnectionIsolation |    645.0667 μs |  1,224.7033 μs |    67.1301 μs |    671.2000 μs |      153480 B |
| ResetVolatileData                 |     65.2333 μs |    377.2365 μs |    20.6776 μs |     61.0000 μs |       20584 B |
| ResetAllVolatileData              |     67.0000 μs |    423.5688 μs |    23.2172 μs |     54.2000 μs |       20656 B |
| ConnectionReopenAfterClose        |     78.7000 μs |    950.7693 μs |    52.1149 μs |     56.1000 μs |       19584 B |
| FluentSchemaBuild                 |      2.1667 μs |     14.1707 μs |     0.7767 μs |      2.4000 μs |         216 B |
| FluentSeed100                     |     19.8000 μs |     70.3744 μs |     3.8575 μs |     21.4000 μs |        8576 B |
| FluentSeed1000                    |     58.8333 μs |    575.8123 μs |    31.5622 μs |     46.5000 μs |       80576 B |
| FluentScenarioCompose             |     11.3667 μs |     55.5261 μs |     3.0436 μs |     10.3000 μs |        1856 B |
| SchemaSnapshotExport              |     32.0000 μs |     75.8597 μs |     4.1581 μs |     32.8000 μs |        3912 B |
| SchemaSnapshotToJson              |     28.0667 μs |    173.6351 μs |     9.5175 μs |     27.4000 μs |       16696 B |
| SchemaSnapshotLoadJson            |     15.5667 μs |    139.6370 μs |     7.6540 μs |     18.4000 μs |        1032 B |
| SchemaSnapshotApply               |     35.8667 μs |    377.0865 μs |    20.6694 μs |     36.9000 μs |        3912 B |
| SchemaSnapshotRoundTrip           |    125.2500 μs |    875.0219 μs |    47.9629 μs |    118.4500 μs |       25824 B |
| SchemaSnapshotCompare             |     92.4667 μs |    878.9316 μs |    48.1772 μs |     68.8000 μs |       31216 B |
| TemporalCurrentTimestamp          |    163.2667 μs |    537.3708 μs |    29.4551 μs |    154.9000 μs |       28504 B |
| TemporalDateAdd                   |    229.6667 μs |    512.0618 μs |    28.0678 μs |    226.7000 μs |       33984 B |
| TemporalNowWhere                  |    154.7000 μs |    924.4240 μs |    50.6708 μs |    136.3000 μs |       15128 B |
| TemporalNowOrderBy                |    335.1000 μs |  2,200.5045 μs |   120.6171 μs |    269.5000 μs |       47472 B |
| TemporalFieldMatrix               |  2,487.9000 μs |  3,039.7256 μs |   166.6176 μs |  2,418.5000 μs |      600696 B |
| TemporalComparisonMatrix          |  2,433.9000 μs |  2,462.6721 μs |   134.9874 μs |  2,422.1000 μs |      552432 B |
| TemporalArithmeticMatrix          |  2,335.9667 μs |  1,247.0293 μs |    68.3539 μs |  2,372.7000 μs |      639264 B |
| TransactionCommit                 |  1,064.9333 μs |  1,079.5943 μs |    59.1762 μs |  1,068.4000 μs |      198640 B |
| TransactionRollback               |  1,069.8667 μs |  1,739.6864 μs |    95.3581 μs |  1,020.3000 μs |      198640 B |
| TransactionalUpdateDeleteCommit   |  1,155.2667 μs |  2,088.2221 μs |   114.4625 μs |  1,123.7000 μs |      318920 B |
| ParameterTransactionCommit        |  2,084.2667 μs |  3,047.5413 μs |   167.0460 μs |  2,030.4000 μs |      493656 B |
| ParameterTransactionRollback      |  1,225.1667 μs |  1,370.7609 μs |    75.1360 μs |  1,193.2000 μs |      267472 B |
| SavepointCreate                   |     46.5333 μs |    133.6947 μs |     7.3283 μs |     45.3000 μs |        3784 B |
| RollbackToSavepoint               |  1,194.2333 μs |  1,358.4376 μs |    74.4605 μs |  1,197.7000 μs |      233000 B |
| ReleaseSavepoint                  |     72.6667 μs |    793.6865 μs |    43.5046 μs |     67.8000 μs |        6744 B |
| NestedSavepointFlow               |  1,255.6333 μs |    960.8301 μs |    52.6663 μs |  1,239.8000 μs |      267160 B |
| TempTableRollback                 |    614.2667 μs |    580.0509 μs |    31.7945 μs |    607.2000 μs |      142800 B |
