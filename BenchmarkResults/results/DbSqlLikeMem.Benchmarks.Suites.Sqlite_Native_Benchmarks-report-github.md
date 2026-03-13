```

BenchmarkDotNet v0.15.8, Windows 11 (10.0.26200.8037/25H2/2025Update/HudsonValley2)
Intel Core Ultra 9 285H 2.90GHz, 1 CPU, 16 logical and 16 physical cores
.NET SDK 10.0.200
  [Host] : .NET 8.0.25 (8.0.25, 8.0.2526.11203), X64 RyuJIT x86-64-v3

Job=InProcess-PreProvisioned  Toolchain=InProcessNoEmitToolchain  IterationCount=3  
LaunchCount=1  RunStrategy=Throughput  WarmupCount=1  

```
| Method                            | Mean [μs]      | Error [μs]    | StdDev [μs] | Gen0    | Gen1   | Allocated [B] |
|---------------------------------- |---------------:|--------------:|------------:|--------:|-------:|--------------:|
| CteSimple                         |     49.3571 μs |    11.6817 μs |   0.6403 μs |  0.2441 |      - |        3272 B |
| WindowRowNumber                   |     64.0510 μs |    36.8667 μs |   2.0208 μs |  0.2441 |      - |        4544 B |
| WindowLag                         |     60.5888 μs |     9.0546 μs |   0.4963 μs |  0.3052 |      - |        4552 B |
| ParseSimpleSelect                 |      0.1158 μs |     0.0125 μs |   0.0007 μs |  0.0286 |      - |         360 B |
| ParseComplexJoin                  |      0.4271 μs |     0.3954 μs |   0.0217 μs |  0.1740 |      - |        2184 B |
| ParseInsertReturning              |      0.2254 μs |     0.1215 μs |   0.0067 μs |  0.0827 |      - |        1040 B |
| ParseOnConflictDoUpdate           |      0.3339 μs |     0.2213 μs |   0.0121 μs |  0.1287 |      - |        1616 B |
| ParseAutoDialectTopLimitFetch     |      0.2135 μs |     0.2195 μs |   0.0120 μs |  0.0515 |      - |         648 B |
| PivotCount                        |     55.1120 μs |    22.7730 μs |   1.2483 μs |  0.3052 |      - |        4040 B |
| ReturningInsert                   |     47.3438 μs |    12.7271 μs |   0.6976 μs |  0.2441 |      - |        3128 B |
| ReturningUpdate                   |     51.4131 μs |    30.0368 μs |   1.6464 μs |  0.2441 |      - |        3800 B |
| MergeBasic                        |     51.3554 μs |     2.6162 μs |   0.1434 μs |  0.3052 |      - |        3950 B |
| PartitionPruningSelect            |     95.0583 μs |    51.7604 μs |   2.8372 μs |  1.2207 |      - |       16038 B |
| InsertBatch10                     |     70.7997 μs |    32.8151 μs |   1.7987 μs |  0.7324 |      - |        9222 B |
| BatchInsert10                     |     57.1430 μs |     8.2651 μs |   0.4530 μs |  0.7324 | 0.0610 |        9623 B |
| BatchInsert100                    |    119.3705 μs |    15.4812 μs |   0.8486 μs |  2.0752 | 0.1221 |       26921 B |
| BatchMixedReadWrite               |     57.4259 μs |     2.9851 μs |   0.1636 μs |  0.6714 | 0.0610 |        8976 B |
| BatchScalar                       |     61.2482 μs |    50.5161 μs |   2.7690 μs |  0.6714 | 0.0610 |        9094 B |
| BatchNonQuery                     |     70.4078 μs |   228.4152 μs |  12.5202 μs |  0.7324 |      - |        9512 B |
| BatchReaderMultiResult            |     54.5488 μs |    23.9449 μs |   1.3125 μs |  0.3052 |      - |        4520 B |
| BatchTransactionControl           |     51.1841 μs |     4.4022 μs |   0.2413 μs |  0.5493 | 0.0610 |        7592 B |
| ParseMultiStatementBatch          |      0.4339 μs |     0.1381 μs |   0.0076 μs |  0.1979 | 0.0005 |        2488 B |
| RowCountInBatch                   |     56.7467 μs |    54.4936 μs |   2.9870 μs |  0.2441 |      - |        3744 B |
| RowCountAfterInsert               |     46.8291 μs |    29.9733 μs |   1.6429 μs |  0.1831 |      - |        2392 B |
| RowCountAfterUpdate               |     48.3842 μs |    15.1984 μs |   0.8331 μs |  0.1831 |      - |        3016 B |
| RowCountAfterSelect               |     53.1110 μs |    16.4396 μs |   0.9011 μs |  0.2441 |      - |        3704 B |
| ConnectionOpen                    |      8.8877 μs |     4.1813 μs |   0.2292 μs |  0.0153 |      - |         352 B |
| CreateSchema                      |     64.4608 μs |    12.6096 μs |   0.6912 μs |  0.2441 |      - |        3232 B |
| InsertSingle                      |     48.8158 μs |    26.5440 μs |   1.4550 μs |  0.2441 |      - |        3128 B |
| InsertBatch100                    |    264.6360 μs |   311.7708 μs |  17.0892 μs |  5.3711 |      - |       70433 B |
| InsertBatch100Parallel            | 19,288.8542 μs | 8,749.5159 μs | 479.5905 μs | 31.2500 |      - |      506754 B |
| SelectByPk                        |     48.7972 μs |     6.3562 μs |   0.3484 μs |  0.2441 |      - |        3168 B |
| SelectJoin                        |     80.1259 μs |    54.8653 μs |   3.0074 μs |  0.3662 |      - |        6072 B |
| UpdateByPk                        |     55.3573 μs |    24.9062 μs |   1.3652 μs |  0.2441 |      - |        3800 B |
| DeleteByPk                        |     53.1860 μs |    25.3275 μs |   1.3883 μs |  0.3052 |      - |        4312 B |
| ExecutionPlan                     |     50.2383 μs |    19.9211 μs |   1.0919 μs |  0.2441 |      - |        3168 B |
| ExecutionPlanSelect               |     49.0477 μs |     7.1096 μs |   0.3897 μs |  0.2441 |      - |        3168 B |
| ExecutionPlanJoin                 |     84.3181 μs |   125.3065 μs |   6.8685 μs |  0.3662 |      - |        5441 B |
| ExecutionPlanDml                  |     46.5090 μs |    19.3199 μs |   1.0590 μs |  0.1831 |      - |        2392 B |
| DebugTraceSelect                  |     49.3147 μs |     6.9556 μs |   0.3813 μs |  0.2441 |      - |        3280 B |
| DebugTraceBatch                   |     49.4570 μs |    28.5885 μs |   1.5670 μs |  0.2441 |      - |        3512 B |
| DebugTraceJson                    |      0.2538 μs |     0.1220 μs |   0.0067 μs |  0.0367 |      - |         464 B |
| LastExecutionPlansHistory         |     53.3290 μs |    58.8517 μs |   3.2259 μs |  0.3052 |      - |        3904 B |
| StringAggregateOrdered            |     59.1690 μs |    13.7061 μs |   0.7513 μs |  0.3052 |      - |        4552 B |
| StringAggregateDistinct           |     57.9202 μs |     7.2179 μs |   0.3956 μs |  0.3052 |      - |        4552 B |
| StringAggregateCustomSeparator    |     55.6911 μs |    26.9778 μs |   1.4787 μs |  0.3052 |      - |        3912 B |
| StringAggregateLargeGroup         |    164.4496 μs |    45.1744 μs |   2.4762 μs |  2.9297 |      - |       37368 B |
| ParseStringAggregateWithinGroup   |      0.2518 μs |     0.0791 μs |   0.0043 μs |  0.0911 |      - |        1144 B |
| Upsert                            |     53.3882 μs |    12.7970 μs |   0.7014 μs |  0.3052 |      - |        3960 B |
| StringAggregate                   |     55.5800 μs |    14.9975 μs |   0.8221 μs |  0.3052 |      - |        4456 B |
| DateScalar                        |     10.0601 μs |     2.9281 μs |   0.1605 μs |  0.0763 |      - |        1064 B |
| JsonScalarRead                    |     11.0498 μs |     7.9270 μs |   0.4345 μs |  0.0916 |      - |        1176 B |
| JsonPathRead                      |     10.7329 μs |     1.4552 μs |   0.0798 μs |  0.0916 |      - |        1216 B |
| ParseJsonExtract                  |      0.1879 μs |     0.2399 μs |   0.0132 μs |  0.0637 |      - |         800 B |
| JsonInsertCast                    |     11.1269 μs |     6.8364 μs |   0.3747 μs |  0.0916 |      - |        1176 B |
| TempTableCreateAndUse             |     49.4063 μs |    19.4679 μs |   1.0671 μs |  0.2441 |      - |        3152 B |
| TempTableCrossConnectionIsolation |    543.4766 μs |   675.3456 μs |  37.0180 μs |       - |      - |        5664 B |
| ResetVolatileData                 |      8.8769 μs |     1.8892 μs |   0.1036 μs |  0.0153 |      - |         352 B |
| ResetAllVolatileData              |      8.4928 μs |     4.2204 μs |   0.2313 μs |  0.0153 |      - |         352 B |
| ConnectionReopenAfterClose        |     18.4388 μs |    11.4323 μs |   0.6266 μs |  0.0305 |      - |         512 B |
| FluentSchemaBuild                 |      0.0261 μs |     0.0176 μs |   0.0010 μs |  0.0172 |      - |         216 B |
| FluentSeed100                     |      2.4688 μs |     1.1016 μs |   0.0604 μs |  0.6371 | 0.0153 |        8040 B |
| FluentSeed1000                    |     25.3456 μs |    20.5565 μs |   1.1268 μs |  6.3782 | 1.1902 |       80040 B |
| FluentScenarioCompose             |      0.5730 μs |     0.3466 μs |   0.0190 μs |  0.1049 |      - |        1320 B |
| SchemaSnapshotExport              |      8.4581 μs |     5.7412 μs |   0.3147 μs |  0.0305 |      - |         384 B |
| SchemaSnapshotToJson              |      8.6245 μs |     1.8348 μs |   0.1006 μs |  0.0305 |      - |         496 B |
| SchemaSnapshotLoadJson            |      0.6278 μs |     0.2488 μs |   0.0136 μs |  0.0315 |      - |         400 B |
| SchemaSnapshotApply               |     10.2601 μs |     3.8507 μs |   0.2111 μs |  0.2441 |      - |        3161 B |
| SchemaSnapshotRoundTrip           |      9.5624 μs |     6.0513 μs |   0.3317 μs |  0.0610 |      - |         808 B |
| SchemaSnapshotCompare             |      8.9348 μs |     3.9448 μs |   0.2162 μs |  0.0458 |      - |         728 B |
| TemporalCurrentTimestamp          |     10.7212 μs |     8.3399 μs |   0.4571 μs |  0.0763 |      - |        1064 B |
| TemporalDateAdd                   |     10.8165 μs |     6.8172 μs |   0.3737 μs |  0.0763 |      - |        1088 B |
| TemporalNowWhere                  |     51.3167 μs |    36.6141 μs |   2.0069 μs |  0.2441 |      - |        3232 B |
| TemporalNowOrderBy                |     56.4921 μs |    32.5614 μs |   1.7848 μs |  0.3052 |      - |        3864 B |
| SavepointCreate                   |     12.6226 μs |     3.2567 μs |   0.1785 μs |  0.4425 | 0.0763 |        5624 B |
| RollbackToSavepoint               |     59.1490 μs |    22.7661 μs |   1.2479 μs |  0.7324 | 0.0610 |        9536 B |
| ReleaseSavepoint                  |     14.0635 μs |     3.5380 μs |   0.1939 μs |  0.4883 | 0.0916 |        6168 B |
| NestedSavepointFlow               |     64.1478 μs |    54.6073 μs |   2.9932 μs |  0.8545 |      - |       11360 B |
| TempTableRollback                 |     52.1504 μs |    25.8859 μs |   1.4189 μs |  0.6104 | 0.0610 |        8248 B |
| TransactionCommit                 |     52.0355 μs |     4.8542 μs |   0.2661 μs |  0.6104 | 0.0610 |        7712 B |
| TransactionRollback               |     54.1832 μs |    36.3908 μs |   1.9947 μs |  0.6104 | 0.0610 |        7720 B |
