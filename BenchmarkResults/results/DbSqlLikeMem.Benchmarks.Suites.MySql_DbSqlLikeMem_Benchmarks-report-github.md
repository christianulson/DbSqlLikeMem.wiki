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
| CteSimple                         |    40.6880 μs |   3.9252 μs |   0.2152 μs |   6.8970 |   3.4180 |      - |       86937 B |
| WindowRowNumber                   |    71.5271 μs |  64.3224 μs |   3.5257 μs |  11.2305 |   5.6152 |      - |      141884 B |
| WindowLag                         |    70.2694 μs |  23.5020 μs |   1.2882 μs |  11.3525 |   5.6152 |      - |      142694 B |
| ParseSimpleSelect                 |     0.1161 μs |   0.0301 μs |   0.0016 μs |   0.0286 |        - |      - |         360 B |
| ParseComplexJoin                  |     0.4498 μs |   0.3101 μs |   0.0170 μs |   0.1740 |        - |      - |        2184 B |
| ParseInsertReturning              |     0.2255 μs |   0.0542 μs |   0.0030 μs |   0.0827 |        - |      - |        1040 B |
| ParseOnConflictDoUpdate           |     0.3252 μs |   0.0981 μs |   0.0054 μs |   0.1287 |        - |      - |        1616 B |
| ParseAutoDialectTopLimitFetch     |     0.2227 μs |   0.3341 μs |   0.0183 μs |   0.0515 |        - |      - |         648 B |
| PivotCount                        |    60.4116 μs |  27.1723 μs |   1.4894 μs |   9.3384 |   4.6387 |      - |      117523 B |
| ReturningInsert                   |    31.1424 μs |  10.2593 μs |   0.5623 μs |   5.4321 |   2.6855 |      - |       68513 B |
| ReturningUpdate                   |    54.6315 μs |  17.5753 μs |   0.9634 μs |   8.3008 |   4.1504 |      - |      104618 B |
| MergeBasic                        |    45.6347 μs |  26.3370 μs |   1.4436 μs |   7.7515 |   3.8452 |      - |       98008 B |
| PartitionPruningSelect            |   274.6739 μs | 101.3562 μs |   5.5557 μs |  38.5742 |  19.0430 |      - |      484881 B |
| InsertBatch10                     |   124.9502 μs |  26.9804 μs |   1.4789 μs |  20.2637 |  10.0098 |      - |      256690 B |
| BatchInsert10                     |    88.2629 μs |  21.2339 μs |   1.1639 μs |  10.4980 |   2.0752 | 0.3662 |      162382 B |
| BatchInsert100                    |   700.0495 μs |  59.5959 μs |   3.2667 μs |  77.1484 |   5.8594 | 2.9297 |     1204582 B |
| BatchMixedReadWrite               |    67.4581 μs |  33.2427 μs |   1.8221 μs |  10.1318 |   5.0049 |      - |      127557 B |
| BatchScalar                       |    56.0713 μs |  15.5562 μs |   0.8527 μs |   9.3384 |   4.6387 |      - |      117852 B |
| BatchNonQuery                     |    97.8965 μs |  56.3449 μs |   3.0885 μs |  12.5732 |   6.2256 |      - |      159102 B |
| BatchReaderMultiResult            |    55.2533 μs |  15.2272 μs |   0.8347 μs |   9.2163 |   4.5776 |      - |      115836 B |
| BatchTransactionControl           |    28.1306 μs |   9.6169 μs |   0.5271 μs |   4.9438 |   2.4719 |      - |       62382 B |
| ParseMultiStatementBatch          |     0.4268 μs |   0.2377 μs |   0.0130 μs |   0.1979 |   0.0005 |      - |        2488 B |
| RowCountInBatch                   |    44.0979 μs |   8.0249 μs |   0.4399 μs |   7.0801 |   3.5400 |      - |       88930 B |
| RowCountAfterInsert               |    19.3463 μs |  25.0494 μs |   1.3730 μs |   3.3569 |   1.6785 |      - |       42305 B |
| RowCountAfterUpdate               |    39.7212 μs |   4.0263 μs |   0.2207 μs |   6.2256 |   3.1128 |      - |       78856 B |
| RowCountAfterSelect               |    37.9590 μs |  20.0550 μs |   1.0993 μs |   6.5918 |   3.2959 |      - |       83322 B |
| ConnectionOpen                    |     1.9457 μs |   0.8966 μs |   0.0491 μs |   1.1520 |   0.0458 |      - |       14480 B |
| CreateSchema                      |    12.8120 μs |   2.1020 μs |   0.1152 μs |   2.5482 |   0.1068 |      - |       32040 B |
| InsertSingle                      |    32.2786 μs |  15.4446 μs |   0.8466 μs |   5.4321 |   2.6855 |      - |       68523 B |
| InsertBatch100                    | 1,157.5530 μs | 796.1014 μs |  43.6370 μs | 179.6875 |  89.8438 |      - |     2274812 B |
| InsertBatch100Parallel            | 1,411.3569 μs | 476.5762 μs |  26.1228 μs | 304.6875 | 152.3438 |      - |     3771964 B |
| SelectByPk                        |    31.2856 μs |  23.1187 μs |   1.2672 μs |   5.3711 |   2.6245 |      - |       68083 B |
| SelectJoin                        |    80.2647 μs |  28.8642 μs |   1.5821 μs |  12.4512 |   6.2256 |      - |      156653 B |
| UpdateByPk                        |    56.2263 μs |  35.7302 μs |   1.9585 μs |   8.3008 |   4.1504 |      - |      104628 B |
| DeleteByPk                        |    63.2435 μs |   7.2605 μs |   0.3980 μs |   9.5215 |   4.7607 |      - |      120197 B |
| ExecutionPlan                     |    32.4346 μs |  21.5675 μs |   1.1822 μs |   5.3711 |   2.6245 |      - |       68090 B |
| ExecutionPlanSelect               |    34.4633 μs |  44.1609 μs |   2.4206 μs |   5.3711 |   2.6245 |      - |       68090 B |
| ExecutionPlanJoin                 |    63.2342 μs |  41.5285 μs |   2.2763 μs |   9.2773 |   4.6387 |      - |      117623 B |
| ExecutionPlanDml                  |    19.4241 μs |  13.3832 μs |   0.7336 μs |   3.3569 |   1.6785 |      - |       42317 B |
| DebugTraceSelect                  |    34.7347 μs |  15.0509 μs |   0.8250 μs |   5.4321 |   2.6855 |      - |       68200 B |
| DebugTraceBatch                   |    33.6232 μs |  25.1878 μs |   1.3806 μs |   4.9438 |   2.4414 |      - |       62181 B |
| DebugTraceJson                    |     0.2983 μs |   0.1389 μs |   0.0076 μs |   0.0367 |        - |      - |         464 B |
| LastExecutionPlansHistory         |    46.5051 μs |  24.7933 μs |   1.3590 μs |   7.5073 |   0.0610 |      - |       94212 B |
| StringAggregateOrdered            |    65.8061 μs |  14.4866 μs |   0.7941 μs |  10.0098 |   5.0049 |      - |      126013 B |
| StringAggregateDistinct           |    68.1373 μs |  38.3915 μs |   2.1044 μs |  10.9863 |   5.4932 |      - |      138909 B |
| StringAggregateCustomSeparator    |    49.2660 μs |  25.9863 μs |   1.4244 μs |   8.1787 |   4.0894 |      - |      103004 B |
| StringAggregateLargeGroup         |   587.8380 μs | 403.2072 μs |  22.1011 μs |  92.7734 |  45.8984 |      - |     1169972 B |
| ParseStringAggregateWithinGroup   |     0.2465 μs |   0.0500 μs |   0.0027 μs |   0.0911 |        - |      - |        1144 B |
| Upsert                            |    46.7434 μs |  28.7609 μs |   1.5765 μs |   7.7515 |   3.8452 |      - |       98012 B |
| StringAggregate                   |    61.6420 μs |  41.3485 μs |   2.2664 μs |   9.2773 |   4.6387 |      - |      116972 B |
| DateScalar                        |    10.6925 μs |   0.5718 μs |   0.0313 μs |   2.8229 |   0.1526 |      - |       35513 B |
| JsonScalarRead                    |    18.5588 μs |   5.4169 μs |   0.2969 μs |   3.8147 |   0.2136 |      - |       47978 B |
| JsonPathRead                      |    18.7831 μs |   7.7479 μs |   0.4247 μs |   3.8757 |   0.2136 |      - |       48866 B |
| ParseJsonExtract                  |     0.1780 μs |   0.0336 μs |   0.0018 μs |   0.0637 |        - |      - |         800 B |
| JsonInsertCast                    |    18.8105 μs |  11.9677 μs |   0.6560 μs |   3.8452 |   0.2136 |      - |       48426 B |
| TempTableCreateAndUse             |    35.0164 μs |  25.3117 μs |   1.3874 μs |   5.4321 |   2.6855 |      - |       68547 B |
| TempTableCrossConnectionIsolation |    34.4642 μs |  20.3663 μs |   1.1163 μs |   6.5918 |   2.4414 |      - |       83035 B |
| ResetVolatileData                 |     2.0162 μs |   0.2340 μs |   0.0128 μs |   1.1520 |   0.0458 |      - |       14480 B |
| ResetAllVolatileData              |     2.0189 μs |   2.0050 μs |   0.1099 μs |   1.1559 |   0.0496 |      - |       14504 B |
| ConnectionReopenAfterClose        |     2.0075 μs |   0.9823 μs |   0.0538 μs |   1.1559 |   0.0458 |      - |       14504 B |
| FluentSchemaBuild                 |     0.0231 μs |   0.0045 μs |   0.0002 μs |   0.0172 |        - |      - |         216 B |
| FluentSeed100                     |     2.4364 μs |   0.7289 μs |   0.0400 μs |   0.6371 |   0.0153 |      - |        8040 B |
| FluentSeed1000                    |    24.3805 μs |   9.6759 μs |   0.5304 μs |   6.3782 |   1.1902 |      - |       80040 B |
| FluentScenarioCompose             |     0.5696 μs |   0.2374 μs |   0.0130 μs |   0.1049 |        - |      - |        1320 B |
| SchemaSnapshotExport              |     2.4110 μs |   0.5860 μs |   0.0321 μs |   1.2283 |   0.0496 |      - |       15424 B |
| SchemaSnapshotToJson              |     3.1330 μs |   1.5492 μs |   0.0849 μs |   1.2741 |   0.0534 |      - |       16048 B |
| SchemaSnapshotLoadJson            |     0.1498 μs |   0.0295 μs |   0.0016 μs |   0.0293 |        - |      - |         368 B |
| SchemaSnapshotApply               |     3.3803 μs |   0.4959 μs |   0.0272 μs |   1.4038 |   0.0572 |      - |       17624 B |
| SchemaSnapshotRoundTrip           |     3.8705 μs |   3.6749 μs |   0.2014 μs |   1.3351 |   0.0534 |      - |       16808 B |
| SchemaSnapshotCompare             |     4.0183 μs |   5.4918 μs |   0.3010 μs |   1.4038 |   0.0534 |      - |       17640 B |
| TemporalCurrentTimestamp          |    10.7464 μs |   6.8108 μs |   0.3733 μs |   2.8229 |   0.1526 |      - |       35513 B |
| TemporalDateAdd                   |    16.9412 μs |   9.4846 μs |   0.5199 μs |   3.4790 |   0.1831 |      - |       43690 B |
| TemporalNowWhere                  |    35.3156 μs |  12.1917 μs |   0.6683 μs |   5.7983 |   2.8687 |      - |       73267 B |
| TemporalNowOrderBy                |    44.4583 μs |   3.5991 μs |   0.1973 μs |   7.5073 |   3.7231 |      - |       94572 B |
| SavepointCreate                   |     3.0633 μs |   2.9962 μs |   0.1642 μs |   1.3123 |   0.0534 |      - |       16472 B |
| RollbackToSavepoint               |    45.6906 μs |  26.8113 μs |   1.4696 μs |   7.5073 |   3.7231 |      - |       94548 B |
| ReleaseSavepoint                  |     3.3545 μs |   0.8449 μs |   0.0463 μs |   1.3847 |   0.0572 |      - |       17419 B |
| NestedSavepointFlow               |    59.5302 μs |  21.9299 μs |   1.2020 μs |   9.5215 |   4.7607 |      - |      119941 B |
| TempTableRollback                 |    29.8882 μs |  14.4021 μs |   0.7894 μs |   5.1270 |   2.5635 |      - |       64652 B |
| TransactionCommit                 |    32.6084 μs |  13.3354 μs |   0.7310 μs |   5.6152 |   2.7466 |      - |       70529 B |
| TransactionRollback               |    32.0339 μs |  14.4718 μs |   0.7933 μs |   5.3711 |   2.6245 |      - |       68105 B |
