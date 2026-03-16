```

BenchmarkDotNet v0.15.8, Windows 11 (10.0.26200.8037/25H2/2025Update/HudsonValley2)
Intel Core Ultra 9 285H 2.90GHz, 1 CPU, 16 logical and 16 physical cores
.NET SDK 10.0.200
  [Host] : .NET 8.0.25 (8.0.25, 8.0.2526.11203), X64 RyuJIT x86-64-v3

Job=InProcess-PreProvisioned  Toolchain=InProcessNoEmitToolchain  IterationCount=3  
LaunchCount=1  RunStrategy=Throughput  WarmupCount=1  

```
| Method                            | Mean [μs]     | Error [μs]  | StdDev [μs] | Gen0     | Gen1     | Gen2   | Allocated [B] |
|---------------------------------- |--------------:|------------:|------------:|---------:|---------:|-------:|--------------:|
| CteSimple                         |   150.0041 μs | 960.9292 μs |  52.6718 μs |   8.3008 |   3.9063 |      - |      107709 B |
| WindowRowNumber                   |    78.9677 μs |  14.5893 μs |   0.7997 μs |  13.3057 |   6.5918 |      - |      167917 B |
| WindowLag                         |    84.9633 μs |  13.6141 μs |   0.7462 μs |  13.1836 |   6.5918 |      - |      166262 B |
| ParseSimpleSelect                 |     0.1173 μs |   0.0089 μs |   0.0005 μs |   0.0286 |        - |      - |         360 B |
| ParseComplexJoin                  |     0.3960 μs |   0.1375 μs |   0.0075 μs |   0.1740 |        - |      - |        2184 B |
| ParseInsertReturning              |     0.2335 μs |   0.0382 μs |   0.0021 μs |   0.0827 |        - |      - |        1040 B |
| ParseOnConflictDoUpdate           |     0.3765 μs |   0.0282 μs |   0.0015 μs |   0.1287 |        - |      - |        1616 B |
| ParseAutoDialectTopLimitFetch     |     0.2039 μs |   0.0722 μs |   0.0040 μs |   0.0515 |        - |      - |         648 B |
| PivotCount                        |    71.6162 μs |  74.8096 μs |   4.1006 μs |  12.5732 |   5.0049 |      - |      158094 B |
| ReturningInsert                   |    34.9839 μs |  23.2600 μs |   1.2750 μs |   6.5918 |   2.1973 |      - |       82769 B |
| ReturningUpdate                   |    57.5645 μs |  25.5532 μs |   1.4007 μs |   9.0332 |   4.5166 |      - |      114715 B |
| MergeBasic                        |   142.0103 μs | 145.3942 μs |   7.9695 μs |   6.8359 |   3.4180 |      - |       87761 B |
| PartitionPruningSelect            |   265.5459 μs | 167.5923 μs |   9.1863 μs |  42.4805 |  20.9961 |      - |      538864 B |
| InsertBatch10                     |   139.8479 μs | 103.6062 μs |   5.6790 μs |  22.2168 |  10.9863 |      - |      280745 B |
| BatchInsert10                     |    97.0355 μs |   7.8563 μs |   0.4306 μs |  12.6953 |   1.7090 | 0.6104 |      185717 B |
| BatchInsert100                    |   767.8137 μs |  17.5850 μs |   0.9639 μs |  82.0313 |   6.8359 | 3.9063 |     1319437 B |
| BatchMixedReadWrite               |    72.5663 μs |  65.1688 μs |   3.5721 μs |  10.9863 |   5.4932 |      - |      139204 B |
| BatchScalar                       |    62.2416 μs |  16.0927 μs |   0.8821 μs |  11.1084 |   5.4932 |      - |      140540 B |
| BatchNonQuery                     |    95.1294 μs |  49.0971 μs |   2.6912 μs |  14.0381 |   6.9580 |      - |      176959 B |
| BatchReaderMultiResult            |    61.2605 μs |  54.8245 μs |   3.0051 μs |  10.9863 |   5.3711 |      - |      138533 B |
| BatchTransactionControl           |    28.8063 μs |  25.8070 μs |   1.4146 μs |   5.1270 |   2.5635 |      - |       64672 B |
| ParseMultiStatementBatch          |     0.4164 μs |   0.0873 μs |   0.0048 μs |   0.1979 |   0.0005 |      - |        2488 B |
| RowCountInBatch                   |    48.6978 μs |   8.8300 μs |   0.4840 μs |   8.3008 |   4.1504 |      - |      104276 B |
| RowCountAfterInsert               |    18.3347 μs |  11.5007 μs |   0.6304 μs |   3.4485 |   1.7090 |      - |       43510 B |
| RowCountAfterUpdate               |    41.4332 μs |  22.5953 μs |   1.2385 μs |   6.5308 |   3.2349 |      - |       82078 B |
| RowCountAfterSelect               |    39.8699 μs |   8.7132 μs |   0.4776 μs |   7.1411 |   3.5400 |      - |       89768 B |
| ConnectionOpen                    |     2.0331 μs |   2.0508 μs |   0.1124 μs |   1.1597 |   0.0496 |      - |       14592 B |
| CreateSchema                      |    12.8857 μs |   4.0880 μs |   0.2241 μs |   2.5635 |   0.1221 |      - |       32236 B |
| InsertSingle                      |    38.7489 μs |  54.0475 μs |   2.9625 μs |   6.5918 |   2.1973 |      - |       82769 B |
| InsertBatch100                    | 1,194.8340 μs | 412.4630 μs |  22.6085 μs | 189.4531 |  93.7500 |      - |     2397525 B |
| InsertBatch100Parallel            | 1,470.9454 μs | 134.4219 μs |   7.3681 μs | 314.4531 | 158.2031 |      - |     3905554 B |
| SelectByPk                        |    33.8184 μs |  27.0748 μs |   1.4841 μs |   6.0425 |   2.3804 |      - |       76148 B |
| SelectJoin                        |    87.3009 μs |  24.9672 μs |   1.3685 μs |  13.9160 |   6.9580 |      - |      175294 B |
| UpdateByPk                        |    59.0426 μs |  12.0779 μs |   0.6620 μs |   9.0942 |   4.5166 |      - |      114724 B |
| DeleteByPk                        |    68.2998 μs |   4.0822 μs |   0.2238 μs |  10.7422 |   5.3711 |      - |      136037 B |
| ExecutionPlan                     |    33.2014 μs |  21.2522 μs |   1.1649 μs |   6.0425 |   2.3804 |      - |       76162 B |
| ExecutionPlanSelect               |    33.4474 μs |  17.0692 μs |   0.9356 μs |   6.0425 |   2.3804 |      - |       76162 B |
| ExecutionPlanJoin                 |    71.4698 μs |  64.1792 μs |   3.5179 μs |  10.7422 |   5.2490 |      - |      134749 B |
| ExecutionPlanDml                  |    19.4943 μs |  12.6013 μs |   0.6907 μs |   3.4485 |   1.7090 |      - |       43511 B |
| DebugTraceSelect                  |    34.0469 μs |  16.4757 μs |   0.9031 μs |   6.0425 |   2.3804 |      - |       76271 B |
| DebugTraceBatch                   |    28.3576 μs |  12.4758 μs |   0.6838 μs |   5.1270 |   2.5635 |      - |       64451 B |
| DebugTraceJson                    |     0.2667 μs |   0.1182 μs |   0.0065 μs |   0.0362 |        - |      - |         456 B |
| LastExecutionPlansHistory         |    47.8667 μs |  14.8928 μs |   0.8163 μs |   9.1553 |   0.0610 |      - |      115341 B |
| StringAggregateOrdered            |   108.4759 μs | 106.0698 μs |   5.8140 μs |  14.5264 |   7.2021 |      - |      183263 B |
| StringAggregateDistinct           |   117.8618 μs |  59.4135 μs |   3.2567 μs |  15.8691 |   7.8125 |      - |      201184 B |
| StringAggregateCustomSeparator    |    93.3558 μs |  29.9559 μs |   1.6420 μs |  12.5732 |   5.0049 |      - |      158182 B |
| StringAggregateLargeGroup         |   727.8031 μs | 347.2924 μs |  19.0363 μs | 105.4688 |  52.7344 |      - |     1324573 B |
| ParseStringAggregateWithinGroup   |     0.2803 μs |   0.1005 μs |   0.0055 μs |   0.0911 |        - |      - |        1144 B |
| Upsert                            |   157.0074 μs |   1.1594 μs |   0.0636 μs |   6.8359 |   3.4180 |      - |       87753 B |
| SequenceNextValue                 |     6.1178 μs |   1.9284 μs |   0.1057 μs |   1.7776 |   0.0763 |      - |       22344 B |
| StringAggregate                   |   108.3029 μs |  23.5305 μs |   1.2898 μs |  14.5264 |   7.2021 |      - |      183263 B |
| DateScalar                        |    86.0062 μs | 269.2183 μs |  14.7568 μs |        - |        - |      - |       23583 B |
| JsonScalarRead                    |    77.0482 μs |  28.8057 μs |   1.5789 μs |   1.9531 |        - |      - |       24630 B |
| JsonPathRead                      |    83.1529 μs |  51.4188 μs |   2.8184 μs |   1.9531 |        - |      - |       25246 B |
| ParseJsonExtract                  |     0.2024 μs |   0.0941 μs |   0.0052 μs |   0.0637 |        - |      - |         800 B |
| JsonInsertCast                    |    80.3473 μs |  26.7968 μs |   1.4688 μs |   1.9531 |        - |      - |       25006 B |
| TempTableCreateAndUse             |    38.9803 μs |   9.0743 μs |   0.4974 μs |   6.5918 |   2.1973 |      - |       82803 B |
| TempTableCrossConnectionIsolation |    42.4694 μs |   6.2962 μs |   0.3451 μs |   7.7515 |   0.0610 |      - |       97394 B |
| ResetVolatileData                 |     2.2834 μs |   2.7355 μs |   0.1499 μs |   1.1597 |   0.0458 |      - |       14592 B |
| ResetAllVolatileData              |     2.4340 μs |   3.0589 μs |   0.1677 μs |   1.1635 |   0.0458 |      - |       14616 B |
| ConnectionReopenAfterClose        |     2.2439 μs |   1.2933 μs |   0.0709 μs |   1.1635 |   0.0496 |      - |       14616 B |
| FluentSchemaBuild                 |     0.0256 μs |   0.0287 μs |   0.0016 μs |   0.0172 |        - |      - |         216 B |
| FluentSeed100                     |     2.5680 μs |   1.4260 μs |   0.0782 μs |   0.6371 |   0.0153 |      - |        8040 B |
| FluentSeed1000                    |    25.6833 μs |   7.5734 μs |   0.4151 μs |   6.3782 |   1.1902 |      - |       80040 B |
| FluentScenarioCompose             |     0.6269 μs |   0.0600 μs |   0.0033 μs |   0.1049 |        - |      - |        1320 B |
| SchemaSnapshotExport              |     2.5126 μs |   2.5307 μs |   0.1387 μs |   1.2360 |   0.0496 |      - |       15536 B |
| SchemaSnapshotToJson              |     3.3317 μs |   0.4875 μs |   0.0267 μs |   1.2856 |   0.0534 |      - |       16152 B |
| SchemaSnapshotLoadJson            |     0.1494 μs |   0.0467 μs |   0.0026 μs |   0.0293 |        - |      - |         368 B |
| SchemaSnapshotApply               |     3.9513 μs |   8.2007 μs |   0.4495 μs |   1.4114 |   0.0610 |      - |       17801 B |
| SchemaSnapshotRoundTrip           |     3.7456 μs |   1.0053 μs |   0.0551 μs |   1.3466 |   0.0572 |      - |       16912 B |
| SchemaSnapshotCompare             |     4.1548 μs |   1.4942 μs |   0.0819 μs |   1.4114 |   0.0534 |      - |       17736 B |
| TemporalCurrentTimestamp          |    73.2166 μs | 104.0872 μs |   5.7054 μs |   1.8311 |        - |      - |       23157 B |
| TemporalDateAdd                   |    76.1966 μs |  54.3315 μs |   2.9781 μs |   1.9531 |        - |      - |       25094 B |
| TemporalNowWhere                  |    38.4177 μs |  15.9141 μs |   0.8723 μs |   7.1411 |   0.0610 |      - |       90125 B |
| TemporalNowOrderBy                |    50.5391 μs |   7.4980 μs |   0.4110 μs |   8.4839 |   4.2114 |      - |      106844 B |
| SavepointCreate                   |     3.3014 μs |   2.6185 μs |   0.1435 μs |   1.3466 |   0.0572 |      - |       16904 B |
| RollbackToSavepoint               |   127.2221 μs | 113.3708 μs |   6.2142 μs |   5.6152 |   2.6855 |      - |       70856 B |
| ReleaseSavepoint                  |    76.0438 μs |  25.2893 μs |   1.3862 μs |   1.4648 |        - |      - |       19132 B |
| NestedSavepointFlow               |   138.8589 μs | 100.8435 μs |   5.5276 μs |   7.3242 |   3.6621 |      - |       94220 B |
| TempTableRollback                 |    32.2015 μs |   7.3651 μs |   0.4037 μs |   5.3101 |   2.6245 |      - |       67246 B |
| TransactionCommit                 |    38.1913 μs |  19.3663 μs |   1.0615 μs |   6.7139 |   2.1973 |      - |       84787 B |
| TransactionRollback               |    35.7428 μs |  10.7747 μs |   0.5906 μs |   5.6152 |   2.7466 |      - |       70899 B |
