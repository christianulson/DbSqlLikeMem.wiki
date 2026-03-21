```

BenchmarkDotNet v0.15.8, Windows 11 (10.0.26200.8037/25H2/2025Update/HudsonValley2)
Intel Core Ultra 9 285H 2.90GHz, 1 CPU, 16 logical and 16 physical cores
.NET SDK 10.0.201
  [Host] : .NET 8.0.25 (8.0.25, 8.0.2526.11203), X64 RyuJIT x86-64-v3

Job=InProcess-PreProvisioned  Toolchain=InProcessNoEmitToolchain  IterationCount=3  
LaunchCount=1  RunStrategy=Throughput  WarmupCount=1  

```
| Method                            | Mean [μs]         | Error [μs]        | StdDev [μs]     | Gen0   | Gen1   | Allocated [B] |
|---------------------------------- |------------------:|------------------:|----------------:|-------:|-------:|--------------:|
| CteSimple                         |    80,346.8286 μs |   132,451.5907 μs |   7,260.1187 μs |      - |      - |       43717 B |
| WindowRowNumber                   |    89,549.0944 μs |    50,522.9557 μs |   2,769.3337 μs |      - |      - |       44709 B |
| WindowLag                         |    90,556.7778 μs |   123,940.5769 μs |   6,793.6013 μs |      - |      - |       44761 B |
| SelectExistsPredicate             |   170,322.1667 μs |   128,514.1244 μs |   7,044.2928 μs |      - |      - |       48155 B |
| SelectCorrelatedCount             |   187,441.3778 μs |    26,838.7197 μs |   1,471.1208 μs |      - |      - |       48155 B |
| GroupByHaving                     |   169,741.6167 μs |   109,762.3531 μs |   6,016.4450 μs |      - |      - |       47704 B |
| UnionAllProjection                |    87,456.2444 μs |    74,850.9537 μs |   4,102.8334 μs |      - |      - |       44429 B |
| DistinctProjection                |    96,196.4444 μs |    69,000.9252 μs |   3,782.1736 μs |      - |      - |       44733 B |
| MultiJoinAggregate                |   168,941.3000 μs |   115,545.0881 μs |   6,333.4162 μs |      - |      - |       48235 B |
| SelectScalarSubquery              |   168,447.7000 μs |   319,719.7881 μs |  17,524.9205 μs |      - |      - |       47536 B |
| SelectInSubquery                  |   191,048.9444 μs |   552,218.4374 μs |  30,268.9561 μs |      - |      - |       48115 B |
| CrossApplyProjection              |   159,184.8444 μs |   213,313.3770 μs |  11,692.4260 μs |      - |      - |       48219 B |
| OuterApplyProjection              |   140,910.4750 μs |   160,026.5170 μs |   8,771.5934 μs |      - |      - |       47704 B |
| ParseSimpleSelect                 |         0.2985 μs |         0.2572 μs |       0.0141 μs | 0.0286 |      - |         360 B |
| ParseComplexJoin                  |         0.9898 μs |         1.1927 μs |       0.0654 μs | 0.1736 |      - |        2184 B |
| ParseInsertReturning              |         0.5116 μs |         0.5734 μs |       0.0314 μs | 0.0820 |      - |        1040 B |
| ParseOnConflictDoUpdate           |         0.8328 μs |         0.9093 μs |       0.0498 μs | 0.1287 |      - |        1616 B |
| ParseAutoDialectTopLimitFetch     |         0.4786 μs |         0.4505 μs |       0.0247 μs | 0.0515 |      - |         648 B |
| PivotCount                        |    73,543.4944 μs |    54,050.0295 μs |   2,962.6645 μs |      - |      - |       44385 B |
| ReturningInsert                   |    70,992.7750 μs |    45,907.2087 μs |   2,516.3290 μs |      - |      - |       43524 B |
| ReturningUpdate                   |    89,977.0222 μs |   135,544.3111 μs |   7,429.6411 μs |      - |      - |       44309 B |
| MergeBasic                        |    84,895.2444 μs |    57,615.4214 μs |   3,158.0957 μs |      - |      - |       44629 B |
| PartitionPruningSelect            |   278,436.3833 μs |   623,651.4998 μs |  34,184.4433 μs |      - |      - |       54540 B |
| InsertBatch10                     |   147,319.9833 μs |    68,542.0203 μs |   3,757.0194 μs |      - |      - |       48490 B |
| BatchInsert10                     |    80,013.1667 μs |    97,535.3105 μs |   5,346.2395 μs |      - |      - |       46072 B |
| BatchInsert100                    |    76,997.4381 μs |   156,903.3647 μs |   8,600.4029 μs |      - |      - |       62921 B |
| BatchMixedReadWrite               |    83,167.6611 μs |    63,492.4329 μs |   3,480.2345 μs |      - |      - |       45517 B |
| BatchScalar                       |   102,783.9400 μs |   205,718.6099 μs |  11,276.1312 μs |      - |      - |       46270 B |
| BatchNonQuery                     |    90,453.2867 μs |    31,351.3379 μs |   1,718.4726 μs |      - |      - |       46034 B |
| BatchReaderMultiResult            |    86,300.9056 μs |   126,788.1724 μs |   6,949.6876 μs |      - |      - |       45373 B |
| BatchTransactionControl           |    54,284.1407 μs |    53,231.2742 μs |   2,917.7858 μs |      - |      - |       43065 B |
| ParseMultiStatementBatch          |         1.1450 μs |         1.7034 μs |       0.0934 μs | 0.1965 |      - |        2488 B |
| RowCountInBatch                   |    74,729.2429 μs |   136,467.2942 μs |   7,480.2329 μs |      - |      - |       44033 B |
| ConnectionOpen                    |    24,962.5052 μs |    14,804.9546 μs |     811.5095 μs |      - |      - |       40042 B |
| CreateSchema                      |    78,119.6905 μs |   134,345.2221 μs |   7,363.9150 μs |      - |      - |       42626 B |
| InsertSingle                      |    69,553.9292 μs |    32,676.9332 μs |   1,791.1330 μs |      - |      - |       43522 B |
| InsertBatch100                    | 1,222,083.5667 μs | 1,701,651.3625 μs |  93,273.2535 μs |      - |      - |       94920 B |
| InsertBatch100Parallel            |   876,086.0333 μs | 2,257,467.7354 μs | 123,739.4246 μs |      - |      - |     4140464 B |
| SelectByPk                        |    89,095.6167 μs |    38,579.4266 μs |   2,114.6686 μs |      - |      - |       43855 B |
| SelectJoin                        |   167,345.2417 μs |   661,980.0690 μs |  36,285.3615 μs |      - |      - |       46338 B |
| UpdateByPk                        |    96,596.4333 μs |   107,963.4457 μs |   5,917.8408 μs |      - |      - |       44514 B |
| DeleteByPk                        |   106,313.8467 μs |   190,344.2137 μs |  10,433.4087 μs |      - |      - |       44774 B |
| RowCountAfterInsert               |    67,139.6458 μs |    36,617.7011 μs |   2,007.1398 μs |      - |      - |       41981 B |
| RowCountAfterUpdate               |    81,845.1944 μs |   130,086.0878 μs |   7,130.4575 μs |      - |      - |       42625 B |
| RowCountAfterSelect               |    91,587.1619 μs |    48,473.9485 μs |   2,657.0207 μs |      - |      - |       44352 B |
| ExecutionPlan                     |   125,263.4444 μs |   276,383.7756 μs |  15,149.5274 μs |      - |      - |       44031 B |
| ExecutionPlanSelect               |    66,107.9417 μs |    26,733.9615 μs |   1,465.3786 μs |      - |      - |       43741 B |
| ExecutionPlanJoin                 |    95,861.8533 μs |    91,389.3062 μs |   5,009.3563 μs |      - |      - |       45829 B |
| ExecutionPlanDml                  |    67,132.8042 μs |    27,479.2640 μs |   1,506.2312 μs |      - |      - |       42143 B |
| DebugTraceSelect                  |    68,021.9074 μs |   127,337.9504 μs |   6,979.8228 μs |      - |      - |       43708 B |
| DebugTraceBatch                   |    66,479.8042 μs |    46,235.1823 μs |   2,534.3064 μs |      - |      - |       43056 B |
| DebugTraceJson                    |         0.6837 μs |         0.8488 μs |       0.0465 μs | 0.0381 |      - |         479 B |
| LastExecutionPlansHistory         |    71,132.8429 μs |   113,006.8349 μs |   6,194.2860 μs |      - |      - |       44975 B |
| Upsert                            |    95,892.8667 μs |    71,086.4584 μs |   3,896.4887 μs |      - |      - |       44886 B |
| StringAggregate                   |    84,810.0389 μs |   285,666.2425 μs |  15,658.3308 μs |      - |      - |       44655 B |
| DateScalar                        |    23,430.0500 μs |    34,173.7540 μs |   1,873.1788 μs |      - |      - |       41474 B |
| StringAggregateOrdered            |    74,605.7000 μs |    76,465.1603 μs |   4,191.3135 μs |      - |      - |       44610 B |
| StringAggregateDistinct           |   108,591.5833 μs |    98,108.4050 μs |   5,377.6528 μs |      - |      - |       44749 B |
| StringAggregateCustomSeparator    |    68,519.0810 μs |    59,397.1048 μs |   3,255.7558 μs |      - |      - |       44181 B |
| StringAggregateLargeGroup         |   456,669.3333 μs |   332,626.2762 μs |  18,232.3687 μs |      - |      - |       72344 B |
| ParseStringAggregateWithinGroup   |         0.6034 μs |         0.3921 μs |       0.0215 μs | 0.0906 |      - |        1144 B |
| SequenceNextValue                 |    68,079.3556 μs |     8,522.2099 μs |     467.1311 μs |      - |      - |       42944 B |
| JsonScalarRead                    |    20,322.7052 μs |    12,969.5899 μs |     710.9070 μs |      - |      - |       41610 B |
| JsonPathRead                      |    23,513.9146 μs |    39,388.3412 μs |   2,159.0079 μs |      - |      - |       41634 B |
| ParseJsonExtract                  |         0.4219 μs |         0.3299 μs |       0.0181 μs | 0.0634 |      - |         800 B |
| JsonInsertCast                    |    22,964.6500 μs |    33,722.9126 μs |   1,848.4666 μs |      - |      - |       41626 B |
| TempTableCreateAndUse             |    58,547.3222 μs |    65,305.9670 μs |   3,579.6404 μs |      - |      - |       43438 B |
| TempTableCrossConnectionIsolation |    83,461.4722 μs |   152,778.4106 μs |   8,374.3002 μs |      - |      - |       83693 B |
| ResetVolatileData                 |    19,807.6115 μs |    12,741.3895 μs |     698.3986 μs |      - |      - |       40056 B |
| ResetAllVolatileData              |    19,620.6740 μs |    20,315.2205 μs |   1,113.5458 μs |      - |      - |       40056 B |
| ConnectionReopenAfterClose        |    44,191.7917 μs |    16,052.3196 μs |     879.8818 μs |      - |      - |       79812 B |
| FluentSchemaBuild                 |         0.0476 μs |         0.0978 μs |       0.0054 μs | 0.0172 |      - |         216 B |
| FluentSeed100                     |         5.8930 μs |         8.8922 μs |       0.4874 μs | 0.6332 | 0.0153 |        8040 B |
| FluentSeed1000                    |        58.9275 μs |        23.0257 μs |       1.2621 μs | 6.3477 | 1.1597 |       80040 B |
| FluentScenarioCompose             |         1.2579 μs |         0.8898 μs |       0.0488 μs | 0.1049 |      - |        1320 B |
| SchemaSnapshotExport              |    20,479.2021 μs |     8,519.3658 μs |     466.9752 μs |      - |      - |       40103 B |
| SchemaSnapshotToJson              |    20,070.7865 μs |    37,598.1529 μs |   2,060.8816 μs |      - |      - |       40744 B |
| SchemaSnapshotLoadJson            |         1.5355 μs |         0.6423 μs |       0.0352 μs | 0.0324 |      - |         408 B |
| SchemaSnapshotApply               |    19,884.8411 μs |     5,241.8086 μs |     287.3212 μs |      - |      - |       43472 B |
| SchemaSnapshotRoundTrip           |    19,449.4927 μs |     7,287.0954 μs |     399.4303 μs |      - |      - |       41076 B |
| SchemaSnapshotCompare             |    19,661.6745 μs |    21,667.1600 μs |   1,187.6502 μs |      - |      - |       40976 B |
| TemporalCurrentTimestamp          |    20,790.8250 μs |    25,552.9378 μs |   1,400.6427 μs |      - |      - |       41483 B |
| TemporalDateAdd                   |    25,666.8812 μs |    13,472.2995 μs |     738.4622 μs |      - |      - |       41474 B |
| TemporalNowWhere                  |    63,088.9593 μs |   166,915.2791 μs |   9,149.1897 μs |      - |      - |       43470 B |
| TemporalNowOrderBy                |    69,180.1714 μs |    75,158.2560 μs |   4,119.6776 μs |      - |      - |       44119 B |
| TransactionCommit                 |    69,867.7125 μs |   147,837.7882 μs |   8,103.4881 μs |      - |      - |       44184 B |
| TransactionRollback               |    55,769.6852 μs |    22,113.3049 μs |   1,212.1049 μs |      - |      - |       44079 B |
| SavepointCreate                   |    24,498.8255 μs |    41,367.0923 μs |   2,267.4699 μs |      - |      - |       41163 B |
| RollbackToSavepoint               |    69,329.8917 μs |   113,294.8514 μs |   6,210.0731 μs |      - |      - |       45590 B |
| ReleaseSavepoint                  |    26,618.2828 μs |    24,721.7277 μs |   1,355.0813 μs |      - |      - |       41763 B |
| NestedSavepointFlow               |    71,890.9625 μs |    37,357.0333 μs |   2,047.6651 μs |      - |      - |       47233 B |
| TempTableRollback                 |    33,910.8333 μs |    33,140.9431 μs |   1,816.5669 μs |      - |      - |       43416 B |
