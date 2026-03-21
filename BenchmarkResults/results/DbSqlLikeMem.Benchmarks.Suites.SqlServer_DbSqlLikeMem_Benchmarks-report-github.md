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
| CteSimple                         |   138.8687 μs |    237.2747 μs |  13.0058 μs |   8.7891 |   4.3945 |      110287 B |
| WindowRowNumber                   |   264.6901 μs |    757.2335 μs |  41.5065 μs |  12.6953 |   6.3477 |      163993 B |
| WindowLag                         |   223.0453 μs |     48.8886 μs |   2.6797 μs |  12.9395 |   6.3477 |      163271 B |
| SelectExistsPredicate             |   371.6204 μs |    751.0208 μs |  41.1660 μs |  20.0195 |   9.7656 |      253974 B |
| SelectCorrelatedCount             |   423.4378 μs |    641.0517 μs |  35.1382 μs |  20.5078 |  10.2539 |      261915 B |
| GroupByHaving                     |   396.9332 μs |    350.1913 μs |  19.1952 μs |  21.4844 |  10.7422 |      275246 B |
| UnionAllProjection                |   180.7695 μs |    353.2942 μs |  19.3652 μs |   9.7656 |   4.8828 |      122945 B |
| DistinctProjection                |   209.8171 μs |    534.7481 μs |  29.3113 μs |  11.4746 |   5.6152 |      146847 B |
| MultiJoinAggregate                |   403.0369 μs |    480.8267 μs |  26.3557 μs |  21.9727 |  10.7422 |      280413 B |
| SelectScalarSubquery              |   468.6207 μs |    509.1656 μs |  27.9091 μs |  21.4844 |   5.3711 |      272664 B |
| SelectInSubquery                  |   546.5175 μs |  1,519.9765 μs |  83.3150 μs |  23.4375 |   7.8125 |      307088 B |
| CrossApplyProjection              |   445.1855 μs |    847.6653 μs |  46.4634 μs |  25.8789 |  12.6953 |      329137 B |
| OuterApplyProjection              |   454.8449 μs |    878.8040 μs |  48.1702 μs |  25.8789 |  12.6953 |      330750 B |
| ParseSimpleSelect                 |     0.2599 μs |      0.2016 μs |   0.0110 μs |   0.0286 |        - |         360 B |
| ParseComplexJoin                  |     1.1469 μs |      3.8618 μs |   0.2117 μs |   0.1736 |        - |        2184 B |
| ParseInsertReturning              |     0.5334 μs |      0.8599 μs |   0.0471 μs |   0.0820 |        - |        1040 B |
| ParseOnConflictDoUpdate           |     0.7260 μs |      0.3319 μs |   0.0182 μs |   0.1287 |        - |        1616 B |
| ParseAutoDialectTopLimitFetch     |     0.4748 μs |      0.5002 μs |   0.0274 μs |   0.0515 |        - |         648 B |
| PivotCount                        |   225.6788 μs |    187.2099 μs |  10.2616 μs |  11.9629 |   5.8594 |      152673 B |
| ReturningInsert                   |    67.3657 μs |     48.3947 μs |   2.6527 μs |   4.6387 |   2.3193 |       58367 B |
| ReturningUpdate                   |   186.4149 μs |    188.3448 μs |  10.3238 μs |  10.2539 |   5.1270 |      128647 B |
| MergeBasic                        |   361.6372 μs |    560.9340 μs |  30.7467 μs |  16.1133 |   7.8125 |      207823 B |
| PartitionPruningSelect            |   725.4290 μs |    635.4688 μs |  34.8322 μs |  40.0391 |  19.5313 |      505764 B |
| InsertBatch10                     |   305.0360 μs |    658.6247 μs |  36.1014 μs |  19.0430 |   9.2773 |      239730 B |
| BatchInsert10                     |   159.8806 μs |    294.4617 μs |  16.1404 μs |   5.8594 |   5.6152 |      122911 B |
| BatchInsert100                    | 1,628.7365 μs |    445.9291 μs |  24.4429 μs |  13.6719 |   5.8594 |      749587 B |
| BatchMixedReadWrite               |   221.0871 μs |    259.3216 μs |  14.2143 μs |  11.9629 |   5.8594 |      152815 B |
| BatchScalar                       |   139.6107 μs |    153.6401 μs |   8.4215 μs |   9.2773 |   4.6387 |      119137 B |
| BatchNonQuery                     |   214.9769 μs |    259.3781 μs |  14.2174 μs |  12.6953 |   6.3477 |      159570 B |
| BatchReaderMultiResult            |   148.2632 μs |    373.6264 μs |  20.4797 μs |   9.0332 |   4.3945 |      115809 B |
| BatchTransactionControl           |    84.5658 μs |     73.0054 μs |   4.0017 μs |   5.8594 |   2.9297 |       73792 B |
| ParseMultiStatementBatch          |     1.0130 μs |      1.6436 μs |   0.0901 μs |   0.1965 |        - |        2488 B |
| RowCountInBatch                   |   105.1788 μs |    312.3763 μs |  17.1224 μs |   6.2256 |   3.0518 |       78176 B |
| ConnectionOpen                    |     5.6011 μs |      5.0572 μs |   0.2772 μs |   1.4114 |   0.0687 |       17768 B |
| CreateSchema                      |    40.1140 μs |     54.3638 μs |   2.9799 μs |   3.3569 |   1.0986 |       42608 B |
| InsertSingle                      |    80.9821 μs |    159.3664 μs |   8.7354 μs |   4.6387 |   2.3193 |       58376 B |
| InsertBatch100                    | 2,653.0923 μs |  4,704.5212 μs | 257.8707 μs | 164.0625 |  82.0313 |     2062633 B |
| InsertBatch100Parallel            | 7,208.8276 μs | 10,678.2279 μs | 585.3097 μs | 218.7500 | 171.8750 |     3886301 B |
| SelectByPk                        |   105.1599 μs |     96.8210 μs |   5.3071 μs |   6.9580 |   3.4180 |       88539 B |
| SelectJoin                        |   253.1637 μs |     77.1312 μs |   4.2278 μs |  14.1602 |   6.8359 |      182414 B |
| UpdateByPk                        |   168.9086 μs |     58.1717 μs |   3.1886 μs |  10.2539 |   5.1270 |      128647 B |
| DeleteByPk                        |   135.3819 μs |     94.2435 μs |   5.1658 μs |   9.0332 |   4.3945 |      113969 B |
| RowCountAfterInsert               |    55.7278 μs |    101.6778 μs |   5.5733 μs |   4.0283 |   1.9531 |       50912 B |
| RowCountAfterUpdate               |   128.7717 μs |    193.1332 μs |  10.5863 μs |   7.0801 |   3.4180 |       91015 B |
| RowCountAfterSelect               |   162.0022 μs |    201.1023 μs |  11.0231 μs |  10.4980 |   5.1270 |      133203 B |
| ExecutionPlan                     |    99.6891 μs |    195.0608 μs |  10.6919 μs |   6.9580 |   3.4180 |       88545 B |
| ExecutionPlanSelect               |   103.1388 μs |    131.2141 μs |   7.1923 μs |   6.9580 |   3.4180 |       88545 B |
| ExecutionPlanJoin                 |   205.2154 μs |    409.9396 μs |  22.4702 μs |  11.2305 |   5.6152 |      143228 B |
| ExecutionPlanDml                  |    55.8657 μs |    112.5039 μs |   6.1667 μs |   4.0283 |   2.0142 |       50913 B |
| DebugTraceSelect                  |    95.9573 μs |     69.4431 μs |   3.8064 μs |   6.9580 |   3.4180 |       88664 B |
| DebugTraceBatch                   |    88.4673 μs |    233.2356 μs |  12.7844 μs |   5.6152 |   2.8076 |       71222 B |
| DebugTraceJson                    |     0.5773 μs |      0.4567 μs |   0.0250 μs |   0.0372 |        - |         472 B |
| LastExecutionPlansHistory         |   105.6392 μs |     90.1311 μs |   4.9404 μs |   7.5684 |   3.7842 |       96020 B |
| Upsert                            |   316.5465 μs |    465.4622 μs |  25.5136 μs |  16.1133 |   7.8125 |      207834 B |
| StringAggregate                   |   177.0644 μs |     95.5121 μs |   5.2353 μs |  10.0098 |   4.8828 |      126809 B |
| DateScalar                        |     8.9150 μs |      1.2825 μs |   0.0703 μs |   1.7242 |   0.0916 |       21664 B |
| StringAggregateOrdered            |   198.7017 μs |    132.1553 μs |   7.2439 μs |  11.7188 |   5.8594 |      149497 B |
| StringAggregateDistinct           |   236.3668 μs |    283.7254 μs |  15.5519 μs |  13.1836 |   6.5918 |      167697 B |
| StringAggregateCustomSeparator    |   188.7806 μs |    529.2950 μs |  29.0124 μs |  10.0098 |   4.8828 |      126721 B |
| StringAggregateLargeGroup         | 1,568.4679 μs |  1,672.3433 μs |  91.6668 μs |  91.7969 |  44.9219 |     1155013 B |
| ParseStringAggregateWithinGroup   |     0.5686 μs |      0.4438 μs |   0.0243 μs |   0.0906 |        - |        1144 B |
| SequenceNextValue                 |    66.8312 μs |     46.7604 μs |   2.5631 μs |   5.0049 |   2.4414 |       63312 B |
| JsonScalarRead                    |    16.8826 μs |      7.8952 μs |   0.4328 μs |   1.8311 |   0.0916 |       22984 B |
| JsonPathRead                      |    13.5768 μs |      7.7466 μs |   0.4246 μs |   1.8616 |   0.0916 |       23416 B |
| ParseJsonExtract                  |     0.3887 μs |      0.2618 μs |   0.0144 μs |   0.0629 |        - |         800 B |
| JsonInsertCast                    |    13.6157 μs |     32.6900 μs |   1.7919 μs |   1.8311 |   0.0916 |       23128 B |
| TempTableCreateAndUse             |    53.5685 μs |     35.4299 μs |   1.9420 μs |   3.6621 |   1.8311 |       46422 B |
| TempTableCrossConnectionIsolation |    40.8501 μs |     36.9506 μs |   2.0254 μs |   4.5166 |   2.2583 |       57091 B |
| ResetVolatileData                 |     5.5757 μs |      9.3032 μs |   0.5099 μs |   1.4114 |   0.0687 |       17769 B |
| ResetAllVolatileData              |     5.2587 μs |      3.9502 μs |   0.2165 μs |   1.4191 |   0.0687 |       17824 B |
| ConnectionReopenAfterClose        |     7.1800 μs |      3.2596 μs |   0.1787 μs |   1.4191 |   0.0687 |       17816 B |
| FluentSchemaBuild                 |     0.0480 μs |      0.0763 μs |   0.0042 μs |   0.0172 |        - |         216 B |
| FluentSeed100                     |     6.3100 μs |     11.0059 μs |   0.6033 μs |   0.6332 |   0.0153 |        8040 B |
| FluentSeed1000                    |    58.4903 μs |    148.4651 μs |   8.1379 μs |   6.3477 |   1.1597 |       80040 B |
| FluentScenarioCompose             |     1.2996 μs |      0.9705 μs |   0.0532 μs |   0.1049 |        - |        1320 B |
| SchemaSnapshotExport              |     7.2755 μs |     14.5374 μs |   0.7968 μs |   1.5335 |   0.0839 |       19304 B |
| SchemaSnapshotToJson              |     8.9327 μs |     15.4473 μs |   0.8467 μs |   1.5869 |   0.0763 |       19944 B |
| SchemaSnapshotLoadJson            |     1.4384 μs |      0.5672 μs |   0.0311 μs |   0.0324 |        - |         408 B |
| SchemaSnapshotApply               |     9.7137 μs |      5.0155 μs |   0.2749 μs |   1.7242 |   0.0916 |       21723 B |
| SchemaSnapshotRoundTrip           |    11.0554 μs |     24.1600 μs |   1.3243 μs |   1.6479 |   0.0763 |       20832 B |
| SchemaSnapshotCompare             |    11.9077 μs |     13.5212 μs |   0.7411 μs |   1.7548 |   0.0916 |       22145 B |
| TemporalCurrentTimestamp          |    10.2344 μs |     14.0215 μs |   0.7686 μs |   1.7242 |   0.0916 |       21664 B |
| TemporalDateAdd                   |    69.4666 μs |     97.5546 μs |   5.3473 μs |   4.3945 |   0.3662 |       56184 B |
| TemporalNowWhere                  |    78.6219 μs |    148.4786 μs |   8.1386 μs |   5.0049 |   2.4414 |       63232 B |
| TemporalNowOrderBy                |   137.3419 μs |     79.2855 μs |   4.3459 μs |   9.0332 |   4.3945 |      114543 B |
| TransactionCommit                 |    72.6519 μs |    117.7076 μs |   6.4520 μs |   4.7607 |   2.3193 |       60575 B |
| TransactionRollback               |    75.3553 μs |    114.6580 μs |   6.2848 μs |   4.7607 |   2.3193 |       60783 B |
| SavepointCreate                   | 2,766.9317 μs |  8,086.1103 μs | 443.2270 μs |        - |        - |       46162 B |
| RollbackToSavepoint               | 1,740.9625 μs |  2,967.8744 μs | 162.6792 μs |   3.9063 |        - |       85295 B |
| ReleaseSavepoint                  | 1,935.0945 μs |  4,834.9731 μs | 265.0212 μs |   3.9063 |        - |       50351 B |
| NestedSavepointFlow               | 2,070.2457 μs |  4,545.0696 μs | 249.1306 μs |   5.8594 |   1.9531 |       85298 B |
| TempTableRollback                 | 1,830.4377 μs |  1,011.8479 μs |  55.4628 μs |   3.9063 |   1.9531 |       72938 B |
