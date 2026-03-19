```

BenchmarkDotNet v0.15.8, Windows 11 (10.0.26200.8037/25H2/2025Update/HudsonValley2)
Intel Core Ultra 9 285H 2.90GHz, 1 CPU, 16 logical and 16 physical cores
.NET SDK 10.0.201
  [Host] : .NET 8.0.25 (8.0.25, 8.0.2526.11203), X64 RyuJIT x86-64-v3

Job=InProcess-PreProvisioned  Toolchain=InProcessNoEmitToolchain  IterationCount=3  
LaunchCount=1  RunStrategy=Throughput  WarmupCount=1  

```
| Method                            | Mean [μs]     | Error [μs]     | StdDev [μs]   | Gen0     | Gen1     | Gen2   | Allocated [B] |
|---------------------------------- |--------------:|---------------:|--------------:|---------:|---------:|-------:|--------------:|
| CteSimple                         |   130.5079 μs |    563.9595 μs |    30.9125 μs |   8.7891 |   4.3945 |      - |      112797 B |
| WindowRowNumber                   |   111.3227 μs |     44.9798 μs |     2.4655 μs |  14.1602 |   7.0801 |      - |      178022 B |
| WindowLag                         |   119.0811 μs |    171.4716 μs |     9.3989 μs |  13.6719 |   6.8359 |      - |      174429 B |
| SelectExistsPredicate             |   222.6354 μs |     66.5844 μs |     3.6497 μs |  23.4375 |  12.6953 | 0.4883 |      299620 B |
| SelectCorrelatedCount             |   237.2199 μs |    285.3434 μs |    15.6406 μs |  24.6582 |  13.1836 | 0.2441 |      310031 B |
| GroupByHaving                     |   180.2737 μs |      8.8111 μs |     0.4830 μs |  22.4609 |  11.2305 |      - |      283736 B |
| UnionAllProjection                |   176.2280 μs |    671.4188 μs |    36.8027 μs |  13.6719 |   6.8359 |      - |      172753 B |
| DistinctProjection                |   102.3966 μs |    344.5699 μs |    18.8870 μs |  12.0850 |   5.9814 |      - |      152452 B |
| MultiJoinAggregate                |   189.9289 μs |    139.2982 μs |     7.6354 μs |  21.9727 |  10.9863 |      - |      277811 B |
| SelectScalarSubquery              |   176.5707 μs |     31.1069 μs |     1.7051 μs |  20.2637 |   6.5918 |      - |      257133 B |
| SelectInSubquery                  |   195.7911 μs |     92.3516 μs |     5.0621 μs |  21.9727 |   4.1504 |      - |      279238 B |
| CrossApplyProjection              |   209.4298 μs |     64.9861 μs |     3.5621 μs |  25.3906 |  12.6953 |      - |      320839 B |
| OuterApplyProjection              |   214.3477 μs |    115.1602 μs |     6.3123 μs |  25.6348 |  12.6953 |      - |      321811 B |
| ParseSimpleSelect                 |     0.1304 μs |      0.0683 μs |     0.0037 μs |   0.0286 |        - |      - |         360 B |
| ParseComplexJoin                  |     0.4672 μs |      0.4391 μs |     0.0241 μs |   0.1736 |        - |      - |        2184 B |
| ParseInsertReturning              |     0.2712 μs |      0.3776 μs |     0.0207 μs |   0.0825 |        - |      - |        1040 B |
| ParseOnConflictDoUpdate           |     0.4322 μs |      0.6882 μs |     0.0377 μs |   0.1287 |        - |      - |        1616 B |
| ParseAutoDialectTopLimitFetch     |     0.2287 μs |      0.0562 μs |     0.0031 μs |   0.0515 |        - |      - |         648 B |
| PivotCount                        |   112.5147 μs |     24.1853 μs |     1.3257 μs |  14.1602 |   7.0801 |      - |      178335 B |
| ReturningInsert                   |    44.1356 μs |     31.1561 μs |     1.7078 μs |   6.4697 |   3.2349 |      - |       81331 B |
| ReturningUpdate                   |    81.4625 μs |     29.1761 μs |     1.5992 μs |  10.6201 |   5.2490 |      - |      134693 B |
| MergeBasic                        |   824.7870 μs |    250.3233 μs |    13.7211 μs |   7.8125 |   3.9063 |      - |      129778 B |
| PartitionPruningSelect            |   345.2347 μs |     71.3936 μs |     3.9133 μs |  45.4102 |  22.4609 |      - |      575198 B |
| InsertBatch10                     |   171.3656 μs |     92.9748 μs |     5.0963 μs |  22.7051 |  11.2305 |      - |      287347 B |
| BatchInsert10                     |   115.1591 μs |     84.6801 μs |     4.6416 μs |   9.0332 |   8.9111 | 0.2441 |      172029 B |
| BatchInsert100                    |   936.4358 μs |     96.4524 μs |     5.2869 μs |  15.6250 |   2.9297 |      - |     1051438 B |
| BatchMixedReadWrite               |    99.2725 μs |     43.8147 μs |     2.4016 μs |  12.6953 |   6.3477 |      - |      160310 B |
| BatchScalar                       |    92.0336 μs |     72.9506 μs |     3.9987 μs |  11.5967 |   5.7373 |      - |      146790 B |
| BatchNonQuery                     |   139.4419 μs |     87.5883 μs |     4.8010 μs |  14.8926 |   7.3242 |      - |      188990 B |
| BatchReaderMultiResult            |    80.4385 μs |     49.7504 μs |     2.7270 μs |  11.3525 |   5.6152 |      - |      143468 B |
| BatchTransactionControl           |    39.4480 μs |     18.6296 μs |     1.0212 μs |   5.9204 |   2.9297 |      - |       74768 B |
| ParseMultiStatementBatch          |     0.5109 μs |      0.2174 μs |     0.0119 μs |   0.1979 |   0.0005 |      - |        2488 B |
| RowCountInBatch                   |    58.7278 μs |      8.4427 μs |     0.4628 μs |   8.2397 |   4.0894 |      - |      103646 B |
| ConnectionOpen                    |     2.4336 μs |      0.4287 μs |     0.0235 μs |   1.3313 |   0.0648 |      - |       16728 B |
| CreateSchema                      |    17.4933 μs |      9.5753 μs |     0.5249 μs |   3.1433 |   0.7629 |      - |       39752 B |
| InsertSingle                      |    44.3800 μs |     18.0661 μs |     0.9903 μs |   6.4697 |   3.2349 |      - |       81331 B |
| InsertBatch100                    | 1,417.8238 μs |    877.2756 μs |    48.0864 μs | 185.5469 |  91.7969 |      - |     2347332 B |
| InsertBatch100Parallel            | 2,552.9971 μs |  1,914.7610 μs |   104.9545 μs | 289.0625 | 167.9688 |      - |     4074912 B |
| SelectByPk                        |    47.1838 μs |     11.1092 μs |     0.6089 μs |   7.1411 |   3.5400 |      - |       90347 B |
| SelectJoin                        |   131.1097 μs |     38.8285 μs |     2.1283 μs |  14.6484 |   7.3242 |      - |      184282 B |
| UpdateByPk                        |    83.5551 μs |     18.3032 μs |     1.0033 μs |  10.6201 |   5.2490 |      - |      134693 B |
| DeleteByPk                        |    92.2142 μs |      5.9065 μs |     0.3238 μs |  10.9863 |   5.4932 |      - |      139197 B |
| RowCountAfterInsert               |    24.8544 μs |     12.2026 μs |     0.6689 μs |   3.9978 |   1.9836 |      - |       50434 B |
| RowCountAfterUpdate               |    59.7301 μs |     58.9803 μs |     3.2329 μs |   7.5073 |   3.7231 |      - |       94782 B |
| RowCountAfterSelect               |    57.3138 μs |     18.0877 μs |     0.9914 μs |   7.8735 |   3.9063 |      - |       99543 B |
| ExecutionPlan                     |    46.9759 μs |     17.8894 μs |     0.9806 μs |   7.2021 |   3.6011 |      - |       90358 B |
| ExecutionPlanSelect               |    46.8551 μs |     16.4144 μs |     0.8997 μs |   7.2021 |   3.6011 |      - |       90358 B |
| ExecutionPlanJoin                 |    93.3989 μs |     54.3205 μs |     2.9775 μs |  11.3525 |   5.6152 |      - |      142532 B |
| ExecutionPlanDml                  |    25.8485 μs |      0.6013 μs |     0.0330 μs |   3.9978 |   1.9836 |      - |       50436 B |
| DebugTraceSelect                  |    46.9090 μs |     21.6425 μs |     1.1863 μs |   7.2021 |   3.6011 |      - |       90457 B |
| DebugTraceBatch                   |    38.7541 μs |     18.4472 μs |     1.0112 μs |   5.7373 |   2.8687 |      - |       72220 B |
| DebugTraceJson                    |     0.2917 μs |      0.1178 μs |     0.0065 μs |   0.0362 |        - |      - |         456 B |
| LastExecutionPlansHistory         |    70.7356 μs |     12.4743 μs |     0.6838 μs |   9.6436 |   4.7607 |      - |      121171 B |
| Upsert                            |   787.6906 μs |    689.0022 μs |    37.7665 μs |   9.7656 |   4.8828 |      - |      127134 B |
| StringAggregate                   |   125.9104 μs |     66.0144 μs |     3.6185 μs |  15.3809 |   7.5684 |      - |      193070 B |
| DateScalar                        |   422.2697 μs |    221.2302 μs |    12.1264 μs |   3.4180 |        - |      - |       44498 B |
| StringAggregateOrdered            |   129.0981 μs |     85.6907 μs |     4.6970 μs |  15.3809 |   7.5684 |      - |      193080 B |
| StringAggregateDistinct           |   143.2621 μs |    112.4776 μs |     6.1653 μs |  17.0898 |   8.5449 |      - |      214559 B |
| StringAggregateCustomSeparator    |   106.3594 μs |     13.1133 μs |     0.7188 μs |  13.1836 |   6.5918 |      - |      166173 B |
| StringAggregateLargeGroup         |   863.1933 μs |    254.0544 μs |    13.9256 μs | 110.3516 |  54.6875 |      - |     1393838 B |
| ParseStringAggregateWithinGroup   |     0.2855 μs |      0.2237 μs |     0.0123 μs |   0.0911 |        - |      - |        1144 B |
| SequenceNextValue                 |     9.1097 μs |     11.6826 μs |     0.6404 μs |   2.2430 |   0.7477 |      - |       28325 B |
| JsonScalarRead                    |   383.5006 μs |     72.6149 μs |     3.9803 μs |   3.4180 |        - |      - |       44942 B |
| JsonPathRead                      |   380.5013 μs |     53.7747 μs |     2.9476 μs |   3.4180 |        - |      - |       45458 B |
| ParseJsonExtract                  |     0.2008 μs |      0.1821 μs |     0.0100 μs |   0.0637 |        - |      - |         800 B |
| JsonInsertCast                    |   384.6135 μs |    385.7384 μs |    21.1436 μs |   3.4180 |        - |      - |       45316 B |
| TempTableCreateAndUse             |    36.1763 μs |      7.5510 μs |     0.4139 μs |   5.5542 |   2.7466 |      - |       69984 B |
| TempTableCrossConnectionIsolation |    20.5401 μs |     11.0631 μs |     0.6064 μs |   4.4861 |   2.2278 |      - |       56478 B |
| ResetVolatileData                 |     2.4675 μs |      1.9367 μs |     0.1062 μs |   1.3313 |   0.0648 |      - |       16729 B |
| ResetAllVolatileData              |     2.6596 μs |      0.5828 μs |     0.0319 μs |   1.3351 |   0.0648 |      - |       16784 B |
| ConnectionReopenAfterClose        |     2.5276 μs |      1.2005 μs |     0.0658 μs |   1.3351 |   0.0610 |      - |       16776 B |
| FluentSchemaBuild                 |     0.0236 μs |      0.0082 μs |     0.0004 μs |   0.0172 |        - |      - |         216 B |
| FluentSeed100                     |     4.3783 μs |     24.7412 μs |     1.3561 μs |   0.6371 |   0.0153 |      - |        8040 B |
| FluentSeed1000                    |    33.8091 μs |    183.4415 μs |    10.0550 μs |   6.3782 |   1.1902 |      - |       80040 B |
| FluentScenarioCompose             |     0.6733 μs |      0.7112 μs |     0.0390 μs |   0.1049 |        - |      - |        1320 B |
| SchemaSnapshotExport              |     3.2349 μs |      1.9353 μs |     0.1061 μs |   1.4496 |   0.0687 |      - |       18264 B |
| SchemaSnapshotToJson              |     4.6803 μs |      6.2420 μs |     0.3421 μs |   1.5030 |   0.0687 |      - |       18888 B |
| SchemaSnapshotLoadJson            |     0.1613 μs |      0.0285 μs |     0.0016 μs |   0.0293 |        - |      - |         368 B |
| SchemaSnapshotApply               |     4.6625 μs |      2.2177 μs |     0.1216 μs |   1.6327 |   0.0839 |      - |       20578 B |
| SchemaSnapshotRoundTrip           |     4.6725 μs |      1.3303 μs |     0.0729 μs |   1.5640 |   0.0763 |      - |       19648 B |
| SchemaSnapshotCompare             |     6.7062 μs |     20.6692 μs |     1.1329 μs |   1.6785 |   0.0839 |      - |       21072 B |
| TemporalCurrentTimestamp          |   387.2651 μs |    239.1379 μs |    13.1080 μs |   3.4180 |        - |      - |       44580 B |
| TemporalDateAdd                   |   395.5058 μs |    143.9800 μs |     7.8920 μs |   3.4180 |        - |      - |       44942 B |
| TemporalNowWhere                  |    51.6808 μs |      6.3894 μs |     0.3502 μs |   7.2632 |   3.6011 |      - |       91514 B |
| TemporalNowOrderBy                |    76.9530 μs |     44.3296 μs |     2.4299 μs |   9.7656 |   4.8828 |      - |      123923 B |
| TransactionCommit                 |    89.7136 μs |     47.9935 μs |     2.6307 μs |   6.5918 |   3.2959 |      - |       83525 B |
| TransactionRollback               |    49.5506 μs |    153.4686 μs |     8.4121 μs |   6.4697 |   3.1738 |      - |       81827 B |
| SavepointCreate                   |     3.9821 μs |      3.1356 μs |     0.1719 μs |   1.4801 |   0.0687 |      - |       18634 B |
| RollbackToSavepoint               | 3,839.8768 μs | 42,456.6741 μs | 2,327.1936 μs |   7.8125 |   3.9063 |      - |      106754 B |
| ReleaseSavepoint                  | 1,118.6458 μs |  1,338.6837 μs |    73.3778 μs |        - |        - |      - |       49648 B |
| NestedSavepointFlow               | 1,230.1977 μs |    732.0121 μs |    40.1241 μs |        - |        - |      - |      131018 B |
| TempTableRollback                 |    56.6478 μs |     59.4720 μs |     3.2599 μs |   7.3242 |   3.6621 |      - |       92484 B |
