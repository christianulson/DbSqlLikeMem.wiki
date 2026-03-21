```

BenchmarkDotNet v0.15.8, Windows 11 (10.0.26200.8037/25H2/2025Update/HudsonValley2)
Intel Core Ultra 9 285H 2.90GHz, 1 CPU, 16 logical and 16 physical cores
.NET SDK 10.0.201
  [Host] : .NET 8.0.25 (8.0.25, 8.0.2526.11203), X64 RyuJIT x86-64-v3

Job=InProcess-PreProvisioned  Toolchain=InProcessNoEmitToolchain  IterationCount=3  
LaunchCount=1  RunStrategy=Throughput  WarmupCount=1  

```
| Method                            | Mean [μs]     | Error [μs]     | StdDev [μs] | Gen0     | Gen1     | Allocated [B] |
|---------------------------------- |--------------:|---------------:|------------:|---------:|---------:|--------------:|
| CteSimple                         | 1,362.9408 μs |  6,715.2050 μs | 368.0830 μs |   7.8125 |   3.9063 |      117014 B |
| WindowRowNumber                   |   257.9693 μs |    841.7171 μs |  46.1374 μs |  13.9160 |   6.8359 |      177601 B |
| WindowLag                         |   229.6581 μs |    193.3712 μs |  10.5993 μs |  13.6719 |   6.8359 |      174953 B |
| SelectExistsPredicate             |   358.3718 μs |    427.1525 μs |  23.4137 μs |  20.9961 |  10.2539 |      265489 B |
| SelectCorrelatedCount             |   404.6204 μs |    561.2065 μs |  30.7616 μs |  21.4844 |  10.7422 |      275774 B |
| GroupByHaving                     |   388.6787 μs |    481.4616 μs |  26.3905 μs |  22.9492 |  11.2305 |      288601 B |
| UnionAllProjection                |   168.5172 μs |    353.2107 μs |  19.3607 μs |  10.0098 |   4.8828 |      127513 B |
| DistinctProjection                |   210.3062 μs |    478.1325 μs |  26.2081 μs |  12.2070 |   6.1035 |      155425 B |
| MultiJoinAggregate                |   407.0305 μs |  1,661.4912 μs |  91.0719 μs |  20.9961 |  10.2539 |      266485 B |
| SelectScalarSubquery              |   453.3388 μs |    790.7119 μs |  43.3416 μs |  21.9727 |   5.8594 |      282604 B |
| SelectInSubquery                  |   484.5746 μs |    198.0507 μs |  10.8558 μs |  25.3906 |   7.8125 |      325293 B |
| CrossApplyProjection              |   575.8773 μs |  2,014.3006 μs | 110.4106 μs |  27.3438 |  13.6719 |      346802 B |
| OuterApplyProjection              |   537.6896 μs |  1,025.8075 μs |  56.2280 μs |  27.3438 |  13.6719 |      348664 B |
| ParseSimpleSelect                 |     0.2609 μs |      0.0650 μs |   0.0036 μs |   0.0286 |        - |         360 B |
| ParseComplexJoin                  |     0.9673 μs |      0.6738 μs |   0.0369 μs |   0.1736 |        - |        2184 B |
| ParseInsertReturning              |     0.6231 μs |      0.3730 μs |   0.0204 μs |   0.0820 |        - |        1040 B |
| ParseOnConflictDoUpdate           |     1.0347 μs |      1.8566 μs |   0.1018 μs |   0.1278 |        - |        1616 B |
| ParseAutoDialectTopLimitFetch     |     0.7953 μs |      0.6631 μs |   0.0363 μs |   0.0515 |        - |         648 B |
| PivotCount                        |   399.2030 μs |  1,494.9037 μs |  81.9407 μs |  14.1602 |   6.8359 |      179769 B |
| ReturningInsert                   |   108.1135 μs |    584.7491 μs |  32.0521 μs |   4.7607 |   2.3193 |       59744 B |
| ReturningUpdate                   | 1,678.5187 μs |  4,022.8586 μs | 220.5065 μs |   7.8125 |        - |      137338 B |
| MergeBasic                        | 3,568.1773 μs |  9,031.9443 μs | 495.0713 μs |  15.6250 |        - |      220524 B |
| PartitionPruningSelect            | 1,537.3055 μs |  3,596.6989 μs | 197.1472 μs |  42.9688 |  21.4844 |      553844 B |
| InsertBatch10                     |   501.1357 μs |  1,490.0508 μs |  81.6747 μs |  19.5313 |   9.7656 |      251770 B |
| BatchInsert10                     |   210.3377 μs |    359.3977 μs |  19.6998 μs |   6.3477 |   5.8594 |      134713 B |
| BatchInsert100                    | 1,587.0346 μs |    266.7599 μs |  14.6220 μs |  17.5781 |   5.8594 |      865811 B |
| BatchMixedReadWrite               |   974.2202 μs |  1,006.3303 μs |  55.1604 μs |   7.8125 |        - |      162778 B |
| BatchScalar                       | 1,115.1107 μs |  3,424.0897 μs | 187.6859 μs |   7.8125 |   3.9063 |      127355 B |
| BatchNonQuery                     |   245.8192 μs |    473.3279 μs |  25.9447 μs |  12.6953 |   6.3477 |      164585 B |
| BatchReaderMultiResult            |   147.1246 μs |    212.2468 μs |  11.6340 μs |   9.2773 |   4.6387 |      117641 B |
| BatchTransactionControl           |    89.7890 μs |    213.1384 μs |  11.6828 μs |   5.9814 |   2.9297 |       75936 B |
| ParseMultiStatementBatch          |     1.0197 μs |      0.2608 μs |   0.0143 μs |   0.1965 |        - |        2488 B |
| RowCountInBatch                   |   103.7907 μs |    219.8861 μs |  12.0527 μs |   6.3477 |   3.1738 |       80744 B |
| ConnectionOpen                    |     4.8198 μs |      6.5294 μs |   0.3579 μs |   1.4114 |   0.0687 |       17752 B |
| CreateSchema                      |    41.2483 μs |     85.2084 μs |   4.6706 μs |   3.3569 |   0.7935 |       42523 B |
| InsertSingle                      |    71.7483 μs |    188.7632 μs |  10.3467 μs |   4.7607 |   2.3804 |       59739 B |
| InsertBatch100                    | 3,276.5329 μs |  5,613.8991 μs | 307.7168 μs | 171.8750 |  85.9375 |     2182641 B |
| InsertBatch100Parallel            | 7,072.0193 μs | 11,101.1663 μs | 608.4924 μs | 250.0000 | 203.1250 |     4004513 B |
| SelectByPk                        |   794.3215 μs |    777.8006 μs |  42.6339 μs |   3.9063 |        - |       95015 B |
| SelectJoin                        | 1,100.9477 μs |  2,737.4015 μs | 150.0462 μs |   7.8125 |        - |      190526 B |
| UpdateByPk                        | 1,097.1296 μs |  1,172.8902 μs |  64.2901 μs |   9.7656 |   3.9063 |      137273 B |
| DeleteByPk                        |   162.1330 μs |    230.5973 μs |  12.6398 μs |   9.2773 |   4.6387 |      116871 B |
| RowCountAfterInsert               |    55.5350 μs |     84.8580 μs |   4.6514 μs |   4.0894 |   2.0142 |       51853 B |
| RowCountAfterUpdate               |   128.9055 μs |     80.0031 μs |   4.3852 μs |   7.3242 |   3.6621 |       94079 B |
| RowCountAfterSelect               |   113.1540 μs |    165.2385 μs |   9.0573 μs |   8.3008 |   4.1504 |      105288 B |
| ExecutionPlan                     |   100.5098 μs |     84.7689 μs |   4.6465 μs |   6.9580 |   3.4180 |       88753 B |
| ExecutionPlanSelect               |    90.8452 μs |     33.6233 μs |   1.8430 μs |   6.9580 |   3.4180 |       88753 B |
| ExecutionPlanJoin                 |   188.4908 μs |    243.7003 μs |  13.3580 μs |  11.4746 |   5.6152 |      145189 B |
| ExecutionPlanDml                  |    58.9533 μs |     50.3907 μs |   2.7621 μs |   4.0894 |   2.0142 |       51862 B |
| DebugTraceSelect                  |   114.5575 μs |    160.2736 μs |   8.7851 μs |   7.0801 |   3.5400 |       88872 B |
| DebugTraceBatch                   |    84.9860 μs |     38.2191 μs |   2.0949 μs |   5.7373 |   2.8076 |       73366 B |
| DebugTraceJson                    |     0.6308 μs |      0.6238 μs |   0.0342 μs |   0.0362 |        - |         464 B |
| LastExecutionPlansHistory         |   116.1965 μs |    173.6677 μs |   9.5193 μs |   7.6904 |   3.7842 |       96652 B |
| Upsert                            | 1,477.1900 μs |  1,555.2577 μs |  85.2489 μs |  15.6250 |   7.8125 |      220331 B |
| StringAggregate                   |   213.5283 μs |    349.9453 μs |  19.1817 μs |  12.6953 |   6.3477 |      160265 B |
| DateScalar                        |    10.1148 μs |     21.5091 μs |   1.1790 μs |   1.8158 |   0.0916 |       22840 B |
| StringAggregateOrdered            |   249.9810 μs |    316.4718 μs |  17.3469 μs |  12.6953 |   6.3477 |      160265 B |
| StringAggregateDistinct           |   240.4535 μs |    283.8865 μs |  15.5608 μs |  14.1602 |   6.8359 |      181529 B |
| StringAggregateCustomSeparator    |   176.3353 μs |     94.2100 μs |   5.1640 μs |  10.7422 |   5.3711 |      136289 B |
| StringAggregateLargeGroup         | 1,543.1230 μs |    151.5364 μs |   8.3062 μs |  95.7031 |  46.8750 |     1222036 B |
| ParseStringAggregateWithinGroup   |     0.5695 μs |      0.3512 μs |   0.0193 μs |   0.0906 |        - |        1144 B |
| SequenceNextValue                 |    65.3313 μs |     98.5472 μs |   5.4017 μs |   5.0659 |   2.5024 |       64205 B |
| JsonScalarRead                    |    13.6954 μs |     14.9060 μs |   0.8171 μs |   1.8768 |   0.0916 |       23576 B |
| JsonPathRead                      |    16.2794 μs |     33.9889 μs |   1.8630 μs |   1.8921 |   0.0916 |       24000 B |
| ParseJsonExtract                  |     0.4245 μs |      0.1953 μs |   0.0107 μs |   0.0634 |        - |         800 B |
| JsonInsertCast                    |    13.3327 μs |     16.9283 μs |   0.9279 μs |   1.8768 |   0.0916 |       23680 B |
| TempTableCreateAndUse             |    49.9384 μs |     44.7743 μs |   2.4542 μs |   3.7842 |   1.8921 |       48054 B |
| TempTableCrossConnectionIsolation |    51.9217 μs |     33.0581 μs |   1.8120 μs |   4.6387 |   2.3193 |       58278 B |
| ResetVolatileData                 |     5.9472 μs |      3.6373 μs |   0.1994 μs |   1.4114 |   0.0687 |       17753 B |
| ResetAllVolatileData              |     5.4395 μs |      5.1742 μs |   0.2836 μs |   1.4191 |   0.0763 |       17808 B |
| ConnectionReopenAfterClose        |     5.7364 μs |      5.9339 μs |   0.3253 μs |   1.4114 |   0.0687 |       17800 B |
| FluentSchemaBuild                 |     0.0513 μs |      0.1949 μs |   0.0107 μs |   0.0172 |        - |         216 B |
| FluentSeed100                     |     6.4731 μs |     35.1779 μs |   1.9282 μs |   0.6332 |   0.0153 |        8040 B |
| FluentSeed1000                    |    57.7917 μs |     24.0041 μs |   1.3157 μs |   6.3477 |   1.1597 |       80040 B |
| FluentScenarioCompose             |     1.2818 μs |      1.2776 μs |   0.0700 μs |   0.1049 |        - |        1320 B |
| SchemaSnapshotExport              |     7.3183 μs |     23.9550 μs |   1.3131 μs |   1.5335 |   0.0763 |       19288 B |
| SchemaSnapshotToJson              |     9.4007 μs |     30.1171 μs |   1.6508 μs |   1.5869 |   0.0763 |       19921 B |
| SchemaSnapshotLoadJson            |     1.3285 μs |      0.5603 μs |   0.0307 μs |   0.0305 |        - |         400 B |
| SchemaSnapshotApply               |     9.2169 μs |      7.1103 μs |   0.3897 μs |   1.7242 |   0.0916 |       21706 B |
| SchemaSnapshotRoundTrip           |    10.7415 μs |      4.5237 μs |   0.2480 μs |   1.6479 |   0.0763 |       20680 B |
| SchemaSnapshotCompare             |    11.1752 μs |      5.5033 μs |   0.3017 μs |   1.7548 |   0.0916 |       22112 B |
| TemporalCurrentTimestamp          |     9.9714 μs |     14.2468 μs |   0.7809 μs |   1.8158 |   0.0916 |       22840 B |
| TemporalDateAdd                   |    40.5453 μs |     44.2630 μs |   2.4262 μs |   4.1504 |   0.3052 |       52704 B |
| TemporalNowWhere                  |    93.6785 μs |    262.0650 μs |  14.3647 μs |   5.2490 |   2.5635 |       66367 B |
| TemporalNowOrderBy                |   175.5695 μs |    271.1689 μs |  14.8637 μs |  11.4746 |   5.6152 |      145055 B |
| TransactionCommit                 |    74.3602 μs |    106.5759 μs |   5.8418 μs |   4.8828 |   2.4414 |       61943 B |
| TransactionRollback               |    89.0685 μs |    136.9466 μs |   7.5065 μs |   4.8828 |   2.4414 |       62150 B |
| SavepointCreate                   |     7.1707 μs |     12.3963 μs |   0.6795 μs |   1.5564 |   0.0763 |       19616 B |
| RollbackToSavepoint               |   100.3387 μs |    102.0509 μs |   5.5938 μs |   6.8359 |   3.4180 |       87144 B |
| ReleaseSavepoint                  | 1,608.1786 μs |  5,605.4752 μs | 307.2550 μs |        - |        - |       46523 B |
| NestedSavepointFlow               | 2,002.0768 μs |  2,918.4790 μs | 159.9717 μs |   9.7656 |   3.9063 |      129825 B |
| TempTableRollback                 |    92.9056 μs |    210.5519 μs |  11.5411 μs |   5.7373 |   2.8076 |       72188 B |
