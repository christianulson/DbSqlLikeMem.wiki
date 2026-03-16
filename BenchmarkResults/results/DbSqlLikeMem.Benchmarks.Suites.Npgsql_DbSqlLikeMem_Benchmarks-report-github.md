```

BenchmarkDotNet v0.15.8, Windows 11 (10.0.26200.8037/25H2/2025Update/HudsonValley2)
Intel Core Ultra 9 285H 2.90GHz, 1 CPU, 16 logical and 16 physical cores
.NET SDK 10.0.200
  [Host] : .NET 8.0.25 (8.0.25, 8.0.2526.11203), X64 RyuJIT x86-64-v3

Job=InProcess-PreProvisioned  Toolchain=InProcessNoEmitToolchain  IterationCount=3  
LaunchCount=1  RunStrategy=Throughput  WarmupCount=1  

```
| Method                            | Mean [μs]     | Error [μs]    | StdDev [μs] | Gen0     | Gen1     | Gen2   | Allocated [B] |
|---------------------------------- |--------------:|--------------:|------------:|---------:|---------:|-------:|--------------:|
| CteSimple                         |    68.0813 μs |    38.7495 μs |   2.1240 μs |   8.1787 |   4.0283 |      - |      103668 B |
| WindowRowNumber                   |   271.0543 μs | 1,396.9862 μs |  76.5735 μs |  12.4512 |   6.1035 |      - |      157262 B |
| WindowLag                         |   138.9564 μs |    62.0346 μs |   3.4003 μs |  12.4512 |   6.1035 |      - |      157206 B |
| ParseSimpleSelect                 |     0.3932 μs |     2.3705 μs |   0.1299 μs |   0.0286 |        - |      - |         360 B |
| ParseComplexJoin                  |     1.2344 μs |     2.7533 μs |   0.1509 μs |   0.1736 |        - |      - |        2184 B |
| ParseInsertReturning              |     0.6835 μs |     4.1764 μs |   0.2289 μs |   0.0825 |        - |      - |        1040 B |
| ParseOnConflictDoUpdate           |     0.5155 μs |     0.2488 μs |   0.0136 μs |   0.1287 |        - |      - |        1616 B |
| ParseAutoDialectTopLimitFetch     |     0.4024 μs |     0.8405 μs |   0.0461 μs |   0.0515 |        - |      - |         648 B |
| PivotCount                        |   140.5771 μs |    67.1446 μs |   3.6804 μs |  11.4746 |   5.6152 |      - |      145310 B |
| ReturningInsert                   |    88.2856 μs |   270.6065 μs |  14.8329 μs |   6.4697 |   2.4414 |      - |       81571 B |
| ReturningUpdate                   |    69.0289 μs |    38.5108 μs |   2.1109 μs |   8.6670 |   4.2725 |      - |      109868 B |
| MergeBasic                        |    56.2824 μs |    26.6691 μs |   1.4618 μs |   8.1787 |   4.0894 |      - |      102836 B |
| PartitionPruningSelect            |   279.1297 μs |   100.5456 μs |   5.5112 μs |  40.0391 |  20.0195 |      - |      505267 B |
| InsertBatch10                     |   143.6401 μs |   117.9839 μs |   6.4671 μs |  21.7285 |  10.7422 |      - |      272995 B |
| BatchInsert10                     |   105.4374 μs |    30.2723 μs |   1.6593 μs |  11.8408 |   1.7090 | 0.2441 |      176878 B |
| BatchInsert100                    |   819.8473 μs |   221.8870 μs |  12.1624 μs |  78.1250 |   5.8594 | 2.9297 |     1234247 B |
| BatchMixedReadWrite               |   141.6226 μs |   926.8352 μs |  50.8030 μs |  10.4980 |   5.2490 |      - |      133141 B |
| BatchScalar                       |   119.8665 μs |   372.1446 μs |  20.3985 μs |  10.7422 |   5.2490 |      - |      135293 B |
| BatchNonQuery                     |   123.4528 μs |    95.6919 μs |   5.2452 μs |  13.6719 |   6.8359 |      - |      172863 B |
| BatchReaderMultiResult            |    76.5870 μs |    68.8102 μs |   3.7717 μs |  10.6201 |   5.2490 |      - |      133277 B |
| BatchTransactionControl           |    33.8227 μs |    18.5798 μs |   1.0184 μs |   5.0659 |   2.5024 |      - |       63744 B |
| ParseMultiStatementBatch          |     0.4722 μs |     0.4131 μs |   0.0226 μs |   0.1974 |        - |      - |        2488 B |
| RowCountInBatch                   |    52.2327 μs |    70.2662 μs |   3.8515 μs |   8.1177 |   4.0283 |      - |      102348 B |
| RowCountAfterInsert               |    21.4925 μs |     9.6411 μs |   0.5285 μs |   3.4485 |   1.7090 |      - |       43304 B |
| RowCountAfterUpdate               |    43.2006 μs |    14.5322 μs |   0.7966 μs |   6.3477 |   3.1738 |      - |       80064 B |
| RowCountAfterSelect               |    41.9449 μs |    17.3641 μs |   0.9518 μs |   7.0801 |   3.5400 |      - |       89138 B |
| ConnectionOpen                    |     2.1548 μs |     0.6920 μs |   0.0379 μs |   1.1635 |   0.0496 |      - |       14600 B |
| CreateSchema                      |    13.6669 μs |    11.6290 μs |   0.6374 μs |   2.6398 |   0.1221 |      - |       33252 B |
| InsertSingle                      |    39.1993 μs |    26.2550 μs |   1.4391 μs |   6.4697 |   2.5024 |      - |       81564 B |
| InsertBatch100                    | 1,271.2642 μs |   775.1596 μs |  42.4891 μs | 183.5938 |  91.7969 |      - |     2324935 B |
| InsertBatch100Parallel            | 1,551.1921 μs |   302.3371 μs |  16.5721 μs | 308.5938 | 154.2969 |      - |     3834024 B |
| SelectByPk                        |    34.8355 μs |    10.6328 μs |   0.5828 μs |   5.7983 |   2.8687 |      - |       73097 B |
| SelectJoin                        |    96.2051 μs |    19.9033 μs |   1.0910 μs |  13.5498 |   6.7139 |      - |      171203 B |
| UpdateByPk                        |    61.4365 μs |    37.7117 μs |   2.0671 μs |   8.7280 |   4.3335 |      - |      109868 B |
| DeleteByPk                        |    70.2747 μs |    43.2023 μs |   2.3681 μs |  10.6201 |   5.2490 |      - |      133757 B |
| ExecutionPlan                     |    34.5992 μs |    27.3688 μs |   1.5002 μs |   5.7983 |        - |      - |       73107 B |
| ExecutionPlanSelect               |    34.6220 μs |     5.7925 μs |   0.3175 μs |   5.7983 |   2.8687 |      - |       73115 B |
| ExecutionPlanJoin                 |    70.1671 μs |    10.4010 μs |   0.5701 μs |  10.4980 |   5.2490 |      - |      131803 B |
| ExecutionPlanDml                  |    20.1704 μs |     7.2826 μs |   0.3992 μs |   3.4485 |   1.7090 |      - |       43300 B |
| DebugTraceSelect                  |    33.8869 μs |    24.0043 μs |   1.3158 μs |   5.7983 |   2.8687 |      - |       73215 B |
| DebugTraceBatch                   |    31.3068 μs |    15.3600 μs |   0.8419 μs |   5.0049 |   2.5024 |      - |       63526 B |
| DebugTraceJson                    |     0.2656 μs |     0.1424 μs |   0.0078 μs |   0.0386 |        - |      - |         488 B |
| LastExecutionPlansHistory         |    51.1540 μs |     5.5706 μs |   0.3053 μs |   8.8501 |   0.0610 |      - |      111293 B |
| StringAggregateOrdered            |    71.8540 μs |    52.5607 μs |   2.8810 μs |  11.2305 |   5.6152 |      - |      141909 B |
| StringAggregateDistinct           |    78.9203 μs |    20.6516 μs |   1.1320 μs |  12.5732 |   6.2256 |      - |      158430 B |
| StringAggregateCustomSeparator    |    58.9589 μs |    25.5227 μs |   1.3990 μs |   9.3994 |   4.6997 |      - |      118524 B |
| StringAggregateLargeGroup         |   617.2281 μs |   326.7573 μs |  17.9107 μs |  95.7031 |  47.8516 |      - |     1203430 B |
| ParseStringAggregateWithinGroup   |     0.2540 μs |     0.1573 μs |   0.0086 μs |   0.0911 |        - |      - |        1144 B |
| Upsert                            |    50.1342 μs |     8.4260 μs |   0.4619 μs |   8.1787 |   4.0894 |      - |      102836 B |
| SequenceNextValue                 |    18.8053 μs |     8.9035 μs |   0.4880 μs |   4.7302 |   0.2747 |      - |       59380 B |
| StringAggregate                   |    68.6783 μs |    37.6126 μs |   2.0617 μs |  10.4980 |   5.2490 |      - |      132888 B |
| DateScalar                        |    12.0313 μs |     4.9046 μs |   0.2688 μs |   3.1738 |   0.1831 |      - |       39978 B |
| JsonScalarRead                    |    31.2008 μs |    49.4274 μs |   2.7093 μs |   9.1858 |   0.5798 |      - |      115484 B |
| JsonPathRead                      |    45.3105 μs |    13.9901 μs |   0.7668 μs |  16.6626 |   1.0986 |      - |      209744 B |
| ParseJsonExtract                  |     0.1781 μs |     0.0705 μs |   0.0039 μs |   0.0637 |        - |      - |         800 B |
| JsonInsertCast                    |    33.1863 μs |    47.9290 μs |   2.6272 μs |   9.2163 |   0.5493 |      - |      116076 B |
| TempTableCreateAndUse             |    38.7889 μs |    22.8961 μs |   1.2550 μs |   6.4697 |   2.4414 |      - |       81585 B |
| TempTableCrossConnectionIsolation |    41.5156 μs |    22.5286 μs |   1.2349 μs |   7.6294 |   0.0610 |      - |       96197 B |
| ResetVolatileData                 |     2.0903 μs |     1.6556 μs |   0.0908 μs |   1.1635 |   0.0496 |      - |       14600 B |
| ResetAllVolatileData              |     2.0802 μs |     1.3346 μs |   0.0732 μs |   1.1635 |   0.0496 |      - |       14624 B |
| ConnectionReopenAfterClose        |     2.2208 μs |     2.0586 μs |   0.1128 μs |   1.1635 |   0.0496 |      - |       14624 B |
| FluentSchemaBuild                 |     0.0243 μs |     0.0188 μs |   0.0010 μs |   0.0172 |        - |      - |         216 B |
| FluentSeed100                     |     3.4485 μs |     7.8802 μs |   0.4319 μs |   0.6371 |   0.0153 |      - |        8040 B |
| FluentSeed1000                    |    44.3942 μs |    47.1886 μs |   2.5866 μs |   6.3477 |   1.1597 |      - |       80040 B |
| FluentScenarioCompose             |     0.7471 μs |     0.3199 μs |   0.0175 μs |   0.1049 |        - |      - |        1320 B |
| SchemaSnapshotExport              |     3.1490 μs |     0.2984 μs |   0.0164 μs |   1.2360 |   0.0496 |      - |       15544 B |
| SchemaSnapshotToJson              |     4.0886 μs |     1.6227 μs |   0.0889 μs |   1.2894 |   0.0534 |      - |       16176 B |
| SchemaSnapshotLoadJson            |     0.5485 μs |     0.2832 μs |   0.0155 μs |   0.0343 |        - |      - |         432 B |
| SchemaSnapshotApply               |     4.5020 μs |     4.1223 μs |   0.2260 μs |   1.4191 |   0.0610 |      - |       17809 B |
| SchemaSnapshotRoundTrip           |     5.3606 μs |     6.0570 μs |   0.3320 μs |   1.3580 |   0.0534 |      - |       17064 B |
| SchemaSnapshotCompare             |     5.6677 μs |     1.1113 μs |   0.0609 μs |   1.4114 |   0.0534 |      - |       17776 B |
| TemporalCurrentTimestamp          |    18.3910 μs |     7.8372 μs |   0.4296 μs |   3.1738 |   0.1831 |      - |       39978 B |
| TemporalDateAdd                   |   105.1630 μs |    14.6955 μs |   0.8055 μs |   2.9297 |   0.1221 |      - |       37118 B |
| TemporalNowWhere                  |    67.8873 μs |    16.2057 μs |   0.8883 μs |   6.8359 |   2.1973 |      - |       86719 B |
| TemporalNowOrderBy                |    72.9102 μs |    62.5469 μs |   3.4284 μs |   7.9346 |   3.9063 |      - |      100108 B |
| SavepointCreate                   |     3.7487 μs |     4.8957 μs |   0.2684 μs |   1.3275 |   0.0534 |      - |       16690 B |
| RollbackToSavepoint               |    88.4362 μs |    59.8832 μs |   3.2824 μs |   8.5449 |   4.2725 |      - |      108197 B |
| ReleaseSavepoint                  |     4.4823 μs |     7.9771 μs |   0.4373 μs |   1.4114 |   0.0610 |      - |       17778 B |
| NestedSavepointFlow               |   105.4715 μs |   379.7107 μs |  20.8132 μs |  10.6201 |   5.2490 |      - |      134197 B |
| TempTableRollback                 |    46.7625 μs |    23.8737 μs |   1.3086 μs |   5.2490 |   2.6245 |      - |       66120 B |
| TransactionCommit                 |    66.7236 μs |    69.4542 μs |   3.8070 μs |   6.5918 |   2.1973 |      - |       83587 B |
| TransactionRollback               |    51.2942 μs |    29.9777 μs |   1.6432 μs |   5.5542 |   2.7466 |      - |       69747 B |
