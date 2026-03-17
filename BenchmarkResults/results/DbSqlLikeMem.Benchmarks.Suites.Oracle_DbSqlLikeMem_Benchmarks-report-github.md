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
| CteSimple                         |    51.6110 μs |  34.0885 μs |   1.8685 μs |   8.7280 |   4.3335 |      - |      110200 B |
| WindowRowNumber                   |    88.9354 μs |  70.7226 μs |   3.8765 μs |  13.5498 |   6.7139 |      - |      170254 B |
| WindowLag                         |    86.5840 μs |  25.5336 μs |   1.3996 μs |  13.4277 |   6.7139 |      - |      168613 B |
| ParseSimpleSelect                 |     0.1212 μs |   0.0640 μs |   0.0035 μs |   0.0286 |        - |      - |         360 B |
| ParseComplexJoin                  |     0.4474 μs |   0.1038 μs |   0.0057 μs |   0.1740 |        - |      - |        2184 B |
| ParseInsertReturning              |     0.2342 μs |   0.0920 μs |   0.0050 μs |   0.0827 |        - |      - |        1040 B |
| ParseOnConflictDoUpdate           |     0.3210 μs |   0.3153 μs |   0.0173 μs |   0.1287 |        - |      - |        1616 B |
| ParseAutoDialectTopLimitFetch     |     0.2053 μs |   0.0775 μs |   0.0042 μs |   0.0515 |        - |      - |         648 B |
| PivotCount                        |    95.8420 μs |  28.3567 μs |   1.5543 μs |  13.7939 |   4.5166 |      - |      174143 B |
| ReturningInsert                   |    39.2085 μs |  21.3179 μs |   1.1685 μs |   6.7749 |   2.2583 |      - |       85299 B |
| ReturningUpdate                   |    62.7779 μs |  43.4631 μs |   2.3824 μs |   9.1553 |   4.5166 |      - |      115108 B |
| MergeBasic                        |   125.5627 μs |  48.9732 μs |   2.6844 μs |  15.0146 |   0.1221 |      - |      188567 B |
| PartitionPruningSelect            |   303.2170 μs | 289.7795 μs |  15.8838 μs |  42.9688 |  21.4844 |      - |      540892 B |
| InsertBatch10                     |   153.5899 μs |  62.9013 μs |   3.4478 μs |  22.4609 |  11.2305 |      - |      283339 B |
| BatchInsert10                     |   119.8289 μs |  53.3540 μs |   2.9245 μs |  12.8174 |   1.7090 | 0.2441 |      187735 B |
| BatchInsert100                    |   918.3222 μs |  30.7878 μs |   1.6876 μs |  80.0781 |   5.8594 | 2.9297 |     1316356 B |
| BatchMixedReadWrite               |    79.0733 μs |   4.1922 μs |   0.2298 μs |  11.1084 |   5.4932 |      - |      139556 B |
| BatchScalar                       |    70.6669 μs |  34.9608 μs |   1.9163 μs |  11.3525 |   5.6152 |      - |      143020 B |
| BatchNonQuery                     |   108.2765 μs |  77.7180 μs |   4.2600 μs |  14.2822 |   7.0801 |      - |      179429 B |
| BatchReaderMultiResult            |    71.9063 μs |  66.6930 μs |   3.6557 μs |  11.2305 |   5.4932 |      - |      141010 B |
| BatchTransactionControl           |    34.5273 μs |  10.1377 μs |   0.5557 μs |   5.1880 |   2.5635 |      - |       65125 B |
| ParseMultiStatementBatch          |     0.4337 μs |   0.3829 μs |   0.0210 μs |   0.1979 |   0.0005 |      - |        2488 B |
| RowCountInBatch                   |    53.5071 μs |  21.6272 μs |   1.1855 μs |   8.4839 |   4.2114 |      - |      106794 B |
| RowCountAfterInsert               |    20.7947 μs |  10.9136 μs |   0.5982 μs |   3.4790 |   1.7395 |      - |       43950 B |
| RowCountAfterUpdate               |    48.7425 μs |  35.3306 μs |   1.9366 μs |   6.5308 |   3.2349 |      - |       82504 B |
| RowCountAfterSelect               |    45.0705 μs |  13.6124 μs |   0.7461 μs |   7.2021 |   3.6011 |      - |       90570 B |
| ConnectionOpen                    |     2.2226 μs |   3.7022 μs |   0.2029 μs |   1.1597 |   0.0496 |      - |       14592 B |
| CreateSchema                      |    13.7955 μs |   2.9848 μs |   0.1636 μs |   2.6703 |   0.1221 |      - |       33535 B |
| InsertSingle                      |    37.8543 μs |   9.1982 μs |   0.5042 μs |   6.7749 |   2.2583 |      - |       85299 B |
| InsertBatch100                    | 1,408.3536 μs | 429.3045 μs |  23.5316 μs | 191.4063 |  95.7031 |      - |     2401511 B |
| InsertBatch100Parallel            | 2,155.7951 μs | 570.6924 μs |  31.2816 μs | 312.5000 | 156.2500 |      - |     3897926 B |
| SelectByPk                        |    37.0489 μs |  20.4975 μs |   1.1235 μs |   6.0425 |   2.3804 |      - |       76555 B |
| SelectJoin                        |   101.8227 μs |  54.6979 μs |   2.9982 μs |  14.1602 |   7.0801 |      - |      178311 B |
| UpdateByPk                        |    68.8775 μs |  19.5648 μs |   1.0724 μs |   9.1553 |   4.5166 |      - |      115109 B |
| DeleteByPk                        |    79.9975 μs |  14.1019 μs |   0.7730 μs |  10.9863 |   5.4932 |      - |      138565 B |
| ExecutionPlan                     |    36.2593 μs |  26.0001 μs |   1.4252 μs |   6.0425 |   2.3804 |      - |       76552 B |
| ExecutionPlanSelect               |    36.5983 μs |  23.1937 μs |   1.2713 μs |   6.1035 |   2.3804 |      - |       76556 B |
| ExecutionPlanJoin                 |    77.5270 μs |  18.0162 μs |   0.9875 μs |  10.8643 |   5.3711 |      - |      137787 B |
| ExecutionPlanDml                  |    21.2591 μs |  12.5541 μs |   0.6881 μs |   3.4790 |   1.7395 |      - |       43957 B |
| DebugTraceSelect                  |    36.4033 μs |  18.7280 μs |   1.0265 μs |   6.1035 |   2.3804 |      - |       76673 B |
| DebugTraceBatch                   |    32.1956 μs |   3.1859 μs |   0.1746 μs |   5.1270 |   2.5635 |      - |       64917 B |
| DebugTraceJson                    |     0.2785 μs |   0.0672 μs |   0.0037 μs |   0.0367 |        - |      - |         464 B |
| LastExecutionPlansHistory         |    55.4527 μs |  38.5069 μs |   2.1107 μs |   9.3384 |   0.0610 |      - |      117812 B |
| StringAggregateOrdered            |    81.0483 μs |  29.1646 μs |   1.5986 μs |  12.4512 |   6.2256 |      - |      156220 B |
| StringAggregateDistinct           |    90.6250 μs |  15.6101 μs |   0.8556 μs |  13.7939 |   6.8359 |      - |      174245 B |
| StringAggregateCustomSeparator    |    69.0764 μs |  38.0807 μs |   2.0873 μs |  10.3760 |   5.1270 |      - |      131155 B |
| StringAggregateLargeGroup         |   738.5185 μs | 182.5188 μs |  10.0045 μs | 102.5391 |  50.7813 |      - |     1296706 B |
| ParseStringAggregateWithinGroup   |     0.2625 μs |   0.1396 μs |   0.0077 μs |   0.0911 |        - |      - |        1144 B |
| Upsert                            |   109.9392 μs |  37.6726 μs |   2.0650 μs |  14.5264 |   4.7607 |      - |      182909 B |
| SequenceNextValue                 |    24.9482 μs |  71.3896 μs |   3.9131 μs |   4.9438 |   0.2747 |      - |       62267 B |
| StringAggregate                   |    88.0930 μs |  75.2037 μs |   4.1222 μs |  12.4512 |   6.2256 |      - |      156220 B |
| DateScalar                        |    16.2630 μs |  21.8457 μs |   1.1974 μs |   3.3875 |   0.1831 |      - |       42778 B |
| JsonScalarRead                    |    27.4870 μs |   6.8604 μs |   0.3760 μs |   5.7983 |   0.3662 |      - |       72875 B |
| JsonPathRead                      |    27.3163 μs |  13.4340 μs |   0.7364 μs |   5.8594 |   0.3662 |      - |       73659 B |
| ParseJsonExtract                  |     0.1748 μs |   0.0708 μs |   0.0039 μs |   0.0637 |        - |      - |         800 B |
| JsonInsertCast                    |    23.3414 μs |  17.6783 μs |   0.9690 μs |   5.8289 |   0.3662 |      - |       73163 B |
| TempTableCreateAndUse             |    31.3824 μs |  20.2555 μs |   1.1103 μs |   6.0425 |   2.7466 |      - |       75811 B |
| TempTableCrossConnectionIsolation |    19.0005 μs |  34.1734 μs |   1.8732 μs |   3.9368 |   1.9531 |      - |       49720 B |
| ResetVolatileData                 |     2.1829 μs |   1.2683 μs |   0.0695 μs |   1.1597 |   0.0458 |      - |       14592 B |
| ResetAllVolatileData              |     2.2105 μs |   2.0032 μs |   0.1098 μs |   1.1635 |   0.0458 |      - |       14616 B |
| ConnectionReopenAfterClose        |     2.1558 μs |   0.8832 μs |   0.0484 μs |   1.1635 |   0.0496 |      - |       14616 B |
| FluentSchemaBuild                 |     0.0236 μs |   0.0073 μs |   0.0004 μs |   0.0172 |        - |      - |         216 B |
| FluentSeed100                     |     2.5544 μs |   0.3082 μs |   0.0169 μs |   0.6371 |   0.0153 |      - |        8040 B |
| FluentSeed1000                    |    27.6691 μs |  26.4574 μs |   1.4502 μs |   6.3782 |   1.1902 |      - |       80040 B |
| FluentScenarioCompose             |     0.6130 μs |   0.1169 μs |   0.0064 μs |   0.1049 |        - |      - |        1320 B |
| SchemaSnapshotExport              |     2.5680 μs |   1.6374 μs |   0.0898 μs |   1.2360 |   0.0534 |      - |       15536 B |
| SchemaSnapshotToJson              |     3.3216 μs |   2.3999 μs |   0.1315 μs |   1.2856 |   0.0534 |      - |       16160 B |
| SchemaSnapshotLoadJson            |     0.5608 μs |   0.2995 μs |   0.0164 μs |   0.0315 |        - |      - |         400 B |
| SchemaSnapshotApply               |     3.7227 μs |   1.1555 μs |   0.0633 μs |   1.4153 |   0.0648 |      - |       17801 B |
| SchemaSnapshotRoundTrip           |     4.2569 μs |   4.6610 μs |   0.2555 μs |   1.3428 |   0.0534 |      - |       16920 B |
| SchemaSnapshotCompare             |     4.2557 μs |   2.8346 μs |   0.1554 μs |   1.4114 |   0.0534 |      - |       17752 B |
| TemporalCurrentTimestamp          |    13.7354 μs |   5.6748 μs |   0.3111 μs |   3.4027 |   0.1984 |      - |       42778 B |
| TemporalDateAdd                   |    26.2693 μs |  10.5575 μs |   0.5787 μs |   5.4016 |   0.3357 |      - |       68057 B |
| TemporalNowWhere                  |    44.8472 μs |  44.0802 μs |   2.4162 μs |   7.3242 |   0.0610 |      - |       91916 B |
| TemporalNowOrderBy                |    62.6799 μs |  54.1271 μs |   2.9669 μs |  10.0098 |   5.0049 |      - |      127053 B |
| SavepointCreate                   |     3.3308 μs |   0.8575 μs |   0.0470 μs |   1.3351 |   0.0572 |      - |       16752 B |
| RollbackToSavepoint               |    57.1026 μs |  21.8964 μs |   1.2002 μs |   8.9722 |   4.4556 |      - |      112804 B |
| ReleaseSavepoint                  |     3.6490 μs |   2.5787 μs |   0.1413 μs |   1.4267 |   0.0610 |      - |       17904 B |
| NestedSavepointFlow               |    75.2696 μs |  64.2100 μs |   3.5196 μs |  11.1084 |   5.4932 |      - |      139669 B |
| TempTableRollback                 |    40.4513 μs |  10.1358 μs |   0.5556 μs |   6.5308 |   3.2349 |      - |       82571 B |
| TransactionCommit                 |    41.2301 μs |  31.1567 μs |   1.7078 μs |   6.9580 |   2.2583 |      - |       87315 B |
| TransactionRollback               |    35.2364 μs |  29.4505 μs |   1.6143 μs |   5.6152 |   2.7466 |      - |       71107 B |
