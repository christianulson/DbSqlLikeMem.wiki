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
| CteSimple                         |   148.9513 μs |   932.8947 μs |  51.1351 μs |   7.3242 |        - |      - |       92476 B |
| WindowRowNumber                   |    78.4336 μs |    60.4380 μs |   3.3128 μs |  12.2070 |        - |      - |      153885 B |
| WindowLag                         |    75.6915 μs |    16.8441 μs |   0.9233 μs |  12.2070 |        - |      - |      154054 B |
| ParseSimpleSelect                 |     0.1248 μs |     0.0550 μs |   0.0030 μs |   0.0286 |        - |      - |         360 B |
| ParseComplexJoin                  |     0.4293 μs |     0.2875 μs |   0.0158 μs |   0.1740 |        - |      - |        2184 B |
| ParseInsertReturning              |     0.2257 μs |     0.1088 μs |   0.0060 μs |   0.0827 |        - |      - |        1040 B |
| ParseOnConflictDoUpdate           |     0.3279 μs |     0.0993 μs |   0.0054 μs |   0.1287 |        - |      - |        1616 B |
| ParseAutoDialectTopLimitFetch     |     0.2083 μs |     0.1259 μs |   0.0069 μs |   0.0515 |        - |      - |         648 B |
| PivotCount                        |    70.1032 μs |    16.3369 μs |   0.8955 μs |  10.1318 |   5.0049 |      - |      127493 B |
| ReturningInsert                   |    33.9167 μs |    40.0775 μs |   2.1968 μs |   5.6152 |   2.7466 |      - |       70857 B |
| ReturningUpdate                   |    56.6980 μs |    39.7694 μs |   2.1799 μs |   8.7891 |   4.3945 |      - |      110994 B |
| MergeBasic                        |   244.4633 μs |   670.0798 μs |  36.7293 μs |   6.8359 |   3.4180 |      - |       87459 B |
| PartitionPruningSelect            |   283.0799 μs |    74.3658 μs |   4.0762 μs |  41.5039 |  20.5078 |      - |      522292 B |
| InsertBatch10                     |   126.3739 μs |    64.2427 μs |   3.5214 μs |  21.2402 |  10.4980 |      - |      267392 B |
| BatchInsert10                     |    90.7486 μs |    16.0321 μs |   0.8788 μs |  11.4746 |   1.9531 | 0.7324 |      172437 B |
| BatchInsert100                    |   761.4554 μs |   656.7248 μs |  35.9973 μs |  81.0547 |   5.8594 | 2.9297 |     1292456 B |
| BatchMixedReadWrite               |    69.4601 μs |    28.7451 μs |   1.5756 μs |  10.7422 |   5.3711 |      - |      135300 B |
| BatchScalar                       |    56.7561 μs |    46.2070 μs |   2.5328 μs |   9.9487 |   4.9438 |      - |      125117 B |
| BatchNonQuery                     |    92.7571 μs |   146.9508 μs |   8.0549 μs |  13.0615 |   6.4697 |      - |      164750 B |
| BatchReaderMultiResult            |    57.9210 μs |    19.6044 μs |   1.0746 μs |   9.7656 |   4.8828 |      - |      123101 B |
| BatchTransactionControl           |    27.6485 μs |    11.3544 μs |   0.6224 μs |   5.0964 |   2.5330 |      - |       64230 B |
| ParseMultiStatementBatch          |     0.4380 μs |     0.1090 μs |   0.0060 μs |   0.1979 |   0.0005 |      - |        2488 B |
| RowCountInBatch                   |    42.4458 μs |    33.5362 μs |   1.8382 μs |   7.3242 |   3.6621 |      - |       92202 B |
| RowCountAfterInsert               |    18.3759 μs |     5.2592 μs |   0.2883 μs |   3.4180 |   1.7090 |      - |       43225 B |
| RowCountAfterUpdate               |    39.4576 μs |    10.6505 μs |   0.5838 μs |   6.4697 |   3.2349 |      - |       81692 B |
| RowCountAfterSelect               |    38.2571 μs |    15.5560 μs |   0.8527 μs |   6.7749 |   3.3569 |      - |       85344 B |
| ConnectionOpen                    |     2.0250 μs |     0.3924 μs |   0.0215 μs |   1.1520 |   0.0496 |      - |       14480 B |
| CreateSchema                      |    13.2378 μs |     7.0671 μs |   0.3874 μs |   2.5482 |   0.1068 |      - |       32108 B |
| InsertSingle                      |    34.2750 μs |    29.0990 μs |   1.5950 μs |   5.6152 |   2.7466 |      - |       70857 B |
| InsertBatch100                    | 1,168.8420 μs |   575.4158 μs |  31.5405 μs | 187.5000 |  93.7500 |      - |     2369782 B |
| InsertBatch100Parallel            | 1,462.1504 μs | 1,435.1589 μs |  78.6659 μs | 312.5000 | 156.2500 |      - |     3867622 B |
| SelectByPk                        |    32.3014 μs |    12.9269 μs |   0.7086 μs |   5.7373 |   2.8076 |      - |       72539 B |
| SelectJoin                        |    90.9704 μs |    54.9633 μs |   3.0127 μs |  12.9395 |   6.4697 |      - |      162917 B |
| UpdateByPk                        |    62.2565 μs |    20.8019 μs |   1.1402 μs |   8.7891 |        - |      - |      111004 B |
| DeleteByPk                        |    60.1059 μs |    30.2211 μs |   1.6565 μs |   9.7656 |        - |      - |      123933 B |
| ExecutionPlan                     |    35.4949 μs |    32.3841 μs |   1.7751 μs |   5.7373 |   2.8076 |      - |       72537 B |
| ExecutionPlanSelect               |    32.8542 μs |    10.1427 μs |   0.5560 μs |   5.7373 |   2.8076 |      - |       72537 B |
| ExecutionPlanJoin                 |    62.6893 μs |    18.1712 μs |   0.9960 μs |   9.7656 |   4.8828 |      - |      122555 B |
| ExecutionPlanDml                  |    18.7935 μs |    17.6436 μs |   0.9671 μs |   3.4180 |   1.7090 |      - |       43227 B |
| DebugTraceSelect                  |    32.8359 μs |     6.3464 μs |   0.3479 μs |   5.7373 |   2.8076 |      - |       72647 B |
| DebugTraceBatch                   |    30.2116 μs |    19.5659 μs |   1.0725 μs |   5.0659 |   2.5024 |      - |       64021 B |
| DebugTraceJson                    |     0.2644 μs |     0.0724 μs |   0.0040 μs |   0.0362 |        - |      - |         456 B |
| LastExecutionPlansHistory         |    44.4222 μs |     3.0583 μs |   0.1676 μs |   7.9346 |   0.0610 |      - |      100092 B |
| StringAggregateOrdered            |    98.8499 μs |   121.2003 μs |   6.6434 μs |  13.3057 |   6.5918 |      - |      168174 B |
| StringAggregateDistinct           |    92.5871 μs |    23.6030 μs |   1.2938 μs |  14.5264 |   7.2021 |      - |      182839 B |
| StringAggregateCustomSeparator    |    75.7746 μs |    50.2057 μs |   2.7519 μs |  11.3525 |   5.6152 |      - |      143302 B |
| StringAggregateLargeGroup         |   645.4036 μs |   101.5745 μs |   5.5676 μs | 103.5156 |  51.7578 |      - |     1299707 B |
| ParseStringAggregateWithinGroup   |     0.2595 μs |     0.0743 μs |   0.0041 μs |   0.0911 |        - |      - |        1144 B |
| Upsert                            |   146.9093 μs |   181.0880 μs |   9.9260 μs |   6.8359 |   3.4180 |      - |       87449 B |
| SequenceNextValue                 |     6.4416 μs |     5.7837 μs |   0.3170 μs |   1.7700 |   0.0763 |      - |       22208 B |
| StringAggregate                   |    87.2883 μs |    71.8035 μs |   3.9358 μs |  13.3057 |   6.5918 |      - |      168174 B |
| DateScalar                        |    62.1302 μs |    13.0273 μs |   0.7141 μs |   1.3428 |        - |      - |       17787 B |
| JsonScalarRead                    |    67.3407 μs |    41.7836 μs |   2.2903 μs |   1.4648 |        - |      - |       18627 B |
| JsonPathRead                      |    66.9157 μs |    52.1092 μs |   2.8563 μs |   1.4648 |        - |      - |       18963 B |
| ParseJsonExtract                  |     0.1823 μs |     0.0244 μs |   0.0013 μs |   0.0637 |        - |      - |         800 B |
| JsonInsertCast                    |    68.4774 μs |    34.1024 μs |   1.8693 μs |   1.4648 |        - |      - |       18835 B |
| TempTableCreateAndUse             |    34.8247 μs |    23.9532 μs |   1.3130 μs |   5.6152 |   2.7466 |      - |       70881 B |
| TempTableCrossConnectionIsolation |    34.3303 μs |    25.8177 μs |   1.4152 μs |   6.7749 |   2.2583 |      - |       85369 B |
| ResetVolatileData                 |     2.0905 μs |     3.1830 μs |   0.1745 μs |   1.1520 |   0.0458 |      - |       14480 B |
| ResetAllVolatileData              |     2.1540 μs |     0.9094 μs |   0.0498 μs |   1.1559 |   0.0458 |      - |       14504 B |
| ConnectionReopenAfterClose        |     2.0319 μs |     0.6256 μs |   0.0343 μs |   1.1559 |   0.0458 |      - |       14504 B |
| FluentSchemaBuild                 |     0.0224 μs |     0.0039 μs |   0.0002 μs |   0.0172 |        - |      - |         216 B |
| FluentSeed100                     |     2.5011 μs |     1.6926 μs |   0.0928 μs |   0.6371 |   0.0153 |      - |        8040 B |
| FluentSeed1000                    |    25.8174 μs |    11.4861 μs |   0.6296 μs |   6.3782 |   1.1902 |      - |       80040 B |
| FluentScenarioCompose             |     0.5963 μs |     0.3116 μs |   0.0171 μs |   0.1049 |        - |      - |        1320 B |
| SchemaSnapshotExport              |     2.4401 μs |     1.6971 μs |   0.0930 μs |   1.2283 |   0.0496 |      - |       15424 B |
| SchemaSnapshotToJson              |     3.1197 μs |     0.9380 μs |   0.0514 μs |   1.2779 |   0.0534 |      - |       16040 B |
| SchemaSnapshotLoadJson            |     0.1385 μs |     0.0373 μs |   0.0020 μs |   0.0293 |        - |      - |         368 B |
| SchemaSnapshotApply               |     3.4027 μs |     2.6936 μs |   0.1476 μs |   1.4038 |   0.0572 |      - |       17624 B |
| SchemaSnapshotRoundTrip           |     4.0496 μs |     9.7307 μs |   0.5334 μs |   1.3390 |   0.0572 |      - |       16800 B |
| SchemaSnapshotCompare             |     3.9728 μs |     3.5859 μs |   0.1966 μs |   1.4038 |   0.0534 |      - |       17624 B |
| TemporalCurrentTimestamp          |    61.1590 μs |    21.7854 μs |   1.1941 μs |   1.3428 |        - |      - |       17811 B |
| TemporalDateAdd                   |    71.9341 μs |    47.4747 μs |   2.6022 μs |   1.9531 |        - |      - |       24926 B |
| TemporalNowWhere                  |   109.3137 μs |   145.4587 μs |   7.9731 μs |   4.6387 |   2.3193 |      - |       58402 B |
| TemporalNowOrderBy                |   140.4972 μs |    16.6363 μs |   0.9119 μs |   7.0801 |   3.4180 |      - |       91299 B |
| SavepointCreate                   |     3.0200 μs |     1.7918 μs |   0.0982 μs |   1.3351 |   0.0572 |      - |       16792 B |
| RollbackToSavepoint               |   133.1926 μs |   335.6141 μs |  18.3961 μs |   5.3711 |   2.6855 |      - |       70395 B |
| ReleaseSavepoint                  |    71.0806 μs |    48.8814 μs |   2.6794 μs |   1.4648 |        - |      - |       19017 B |
| NestedSavepointFlow               |   120.2295 μs |   105.6936 μs |   5.7934 μs |   7.4463 |   3.6621 |      - |       93615 B |
| TempTableRollback                 |    29.0324 μs |     4.9435 μs |   0.2710 μs |   5.3101 |   2.6550 |      - |       66824 B |
| TransactionCommit                 |    36.3788 μs |    15.8797 μs |   0.8704 μs |   5.7983 |   2.8687 |      - |       72883 B |
| TransactionRollback               |    32.7075 μs |    23.2365 μs |   1.2737 μs |   5.5542 |   2.7466 |      - |       70411 B |
