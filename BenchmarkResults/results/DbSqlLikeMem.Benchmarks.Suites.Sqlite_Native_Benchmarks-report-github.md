```

BenchmarkDotNet v0.15.8, Windows 11 (10.0.26200.8037/25H2/2025Update/HudsonValley2)
Intel Core Ultra 9 285H 2.90GHz, 1 CPU, 16 logical and 16 physical cores
.NET SDK 10.0.200
  [Host] : .NET 8.0.25 (8.0.25, 8.0.2526.11203), X64 RyuJIT x86-64-v3

Job=InProcess-PreProvisioned  Toolchain=InProcessNoEmitToolchain  IterationCount=3  
LaunchCount=1  RunStrategy=Throughput  WarmupCount=1  

```
| Method                            | Mean [μs]     | Error [μs]    | StdDev [μs] | Gen0   | Gen1   | Allocated [B] |
|---------------------------------- |--------------:|--------------:|------------:|-------:|-------:|--------------:|
| CteSimple                         |    56.1754 μs |    12.1563 μs |   0.6663 μs | 0.2441 |      - |        3406 B |
| WindowRowNumber                   |    73.6994 μs |    30.9203 μs |   1.6948 μs | 0.3662 |      - |        4683 B |
| WindowLag                         |    73.7948 μs |    44.1863 μs |   2.4220 μs | 0.3662 |      - |        4696 B |
| ParseSimpleSelect                 |     0.1676 μs |     0.0763 μs |   0.0042 μs | 0.0286 |      - |         360 B |
| ParseComplexJoin                  |     0.5290 μs |     0.3015 μs |   0.0165 μs | 0.1736 |      - |        2184 B |
| ParseInsertReturning              |     0.2686 μs |     0.0919 μs |   0.0050 μs | 0.0825 |      - |        1040 B |
| ParseOnConflictDoUpdate           |     0.3975 μs |     0.2417 μs |   0.0132 μs | 0.1287 |      - |        1616 B |
| ParseAutoDialectTopLimitFetch     |     0.3026 μs |     0.1169 μs |   0.0064 μs | 0.0515 |      - |         648 B |
| PivotCount                        |    60.5621 μs |     6.1992 μs |   0.3398 μs | 0.3052 |      - |        4177 B |
| ReturningInsert                   |    46.6984 μs |   178.9523 μs |   9.8090 μs | 0.2441 |      - |        3272 B |
| ReturningUpdate                   |    57.5826 μs |     6.5635 μs |   0.3598 μs | 0.3052 |      - |        3944 B |
| MergeBasic                        |    59.5203 μs |     7.2917 μs |   0.3997 μs | 0.3052 |      - |        4104 B |
| PartitionPruningSelect            |   130.6137 μs |    17.8478 μs |   0.9783 μs | 1.2207 |      - |       16192 B |
| InsertBatch10                     |    83.7251 μs |    66.8804 μs |   3.6659 μs | 0.7324 |      - |        9366 B |
| BatchInsert10                     |    64.7741 μs |    31.6548 μs |   1.7351 μs | 0.7324 |      - |        9758 B |
| BatchInsert100                    |   132.9547 μs |    12.2574 μs |   0.6719 μs | 1.9531 |      - |       27054 B |
| BatchMixedReadWrite               |    65.7210 μs |    34.4455 μs |   1.8881 μs | 0.6104 |      - |        9118 B |
| BatchScalar                       |    69.2690 μs |    44.4789 μs |   2.4380 μs | 0.7324 |      - |        9238 B |
| BatchNonQuery                     |    70.2179 μs |    17.2904 μs |   0.9477 μs | 0.7324 |      - |        9646 B |
| BatchReaderMultiResult            |    60.6125 μs |    44.2535 μs |   2.4257 μs | 0.3662 |      - |        4659 B |
| BatchTransactionControl           |    56.7150 μs |    22.0954 μs |   1.2111 μs | 0.6104 | 0.0610 |        7734 B |
| ParseMultiStatementBatch          |     0.5051 μs |     1.3785 μs |   0.0756 μs | 0.1974 |      - |        2488 B |
| RowCountInBatch                   |    57.5919 μs |     7.7487 μs |   0.4247 μs | 0.3052 |      - |        3878 B |
| RowCountAfterInsert               |    49.2467 μs |    18.8639 μs |   1.0340 μs | 0.1831 |      - |        2536 B |
| RowCountAfterUpdate               |    52.5576 μs |     4.5380 μs |   0.2487 μs | 0.2441 |      - |        3160 B |
| RowCountAfterSelect               |    56.4280 μs |     4.2966 μs |   0.2355 μs | 0.3052 |      - |        3848 B |
| ConnectionOpen                    |    10.0083 μs |     1.8122 μs |   0.0993 μs | 0.0305 |      - |         496 B |
| CreateSchema                      |    71.8633 μs |     7.9581 μs |   0.4362 μs | 0.2441 |      - |        3376 B |
| InsertSingle                      |    53.0777 μs |    26.2750 μs |   1.4402 μs | 0.2441 |      - |        3262 B |
| InsertBatch100                    |   421.1034 μs |    24.2390 μs |   1.3286 μs | 5.3711 |      - |       70561 B |
| InsertBatch100Parallel            | 6,370.8438 μs | 2,684.8149 μs | 147.1638 μs | 7.8125 |      - |      148552 B |
| SelectByPk                        |    53.6394 μs |     4.7089 μs |   0.2581 μs | 0.2441 |      - |        3302 B |
| SelectJoin                        |    98.7306 μs |    11.2586 μs |   0.6171 μs | 0.4883 |      - |        6211 B |
| UpdateByPk                        |    57.9135 μs |     5.5860 μs |   0.3062 μs | 0.3052 |      - |        3942 B |
| DeleteByPk                        |    59.2959 μs |     7.5007 μs |   0.4111 μs | 0.3052 |      - |        4446 B |
| ExecutionPlan                     |    53.0105 μs |    16.9341 μs |   0.9282 μs | 0.2441 |      - |        3312 B |
| ExecutionPlanSelect               |    53.4001 μs |    12.3392 μs |   0.6764 μs | 0.2441 |      - |        3312 B |
| ExecutionPlanJoin                 |    94.2126 μs |    38.1203 μs |   2.0895 μs | 0.3662 |      - |        5584 B |
| ExecutionPlanDml                  |    48.8061 μs |    20.6135 μs |   1.1299 μs | 0.1831 |      - |        2536 B |
| DebugTraceSelect                  |    53.0812 μs |    16.6739 μs |   0.9140 μs | 0.2441 |      - |        3415 B |
| DebugTraceBatch                   |    52.3920 μs |     7.6698 μs |   0.4204 μs | 0.2441 |      - |        3654 B |
| DebugTraceJson                    |     0.3835 μs |     0.1384 μs |   0.0076 μs | 0.0367 |      - |         464 B |
| LastExecutionPlansHistory         |    56.5139 μs |    12.2769 μs |   0.6729 μs | 0.3052 |      - |        4046 B |
| StringAggregateOrdered            |    67.0512 μs |    21.6354 μs |   1.1859 μs | 0.3662 |      - |        4691 B |
| StringAggregateDistinct           |    67.9465 μs |     7.4426 μs |   0.4080 μs | 0.3662 |      - |        4686 B |
| StringAggregateCustomSeparator    |    62.1226 μs |    24.2463 μs |   1.3290 μs | 0.2441 |      - |        4046 B |
| StringAggregateLargeGroup         |   246.6078 μs |    76.4942 μs |   4.1929 μs | 2.9297 |      - |       37512 B |
| ParseStringAggregateWithinGroup   |     0.3056 μs |     0.1487 μs |   0.0081 μs | 0.0911 |      - |        1144 B |
| Upsert                            |    59.3336 μs |    17.8155 μs |   0.9765 μs | 0.3052 |      - |        4094 B |
| StringAggregate                   |    63.8523 μs |    12.1314 μs |   0.6650 μs | 0.3662 |      - |        4600 B |
| DateScalar                        |    13.8861 μs |     1.7685 μs |   0.0969 μs | 0.0916 |      - |        1208 B |
| JsonScalarRead                    |    15.5298 μs |     2.4166 μs |   0.1325 μs | 0.0916 |      - |        1320 B |
| JsonPathRead                      |    14.8136 μs |     1.7974 μs |   0.0985 μs | 0.1068 |      - |        1360 B |
| ParseJsonExtract                  |     0.2164 μs |     0.1121 μs |   0.0061 μs | 0.0637 |      - |         800 B |
| JsonInsertCast                    |    14.8076 μs |     1.7254 μs |   0.0946 μs | 0.0916 |      - |        1320 B |
| TempTableCreateAndUse             |    43.0750 μs |    30.0417 μs |   1.6467 μs | 0.1831 |      - |        2728 B |
| TempTableCrossConnectionIsolation |    70.5930 μs |    23.1496 μs |   1.2689 μs | 0.3662 | 0.1221 |        4632 B |
| ResetVolatileData                 |    10.7502 μs |     4.3709 μs |   0.2396 μs | 0.0305 |      - |         496 B |
| ResetAllVolatileData              |    10.2432 μs |     5.4931 μs |   0.3011 μs | 0.0305 |      - |         496 B |
| ConnectionReopenAfterClose        |    21.3753 μs |     5.9796 μs |   0.3278 μs | 0.0610 |      - |         800 B |
| FluentSchemaBuild                 |     0.0250 μs |     0.0166 μs |   0.0009 μs | 0.0172 |      - |         216 B |
| FluentSeed100                     |     3.2861 μs |     0.6696 μs |   0.0367 μs | 0.6371 | 0.0153 |        8040 B |
| FluentSeed1000                    |    32.6698 μs |     4.1259 μs |   0.2262 μs | 6.3477 | 1.1597 |       80040 B |
| FluentScenarioCompose             |     0.7645 μs |     0.4420 μs |   0.0242 μs | 0.1049 |      - |        1320 B |
| SchemaSnapshotExport              |    10.6337 μs |     6.2956 μs |   0.3451 μs | 0.0305 |      - |         528 B |
| SchemaSnapshotToJson              |    10.7650 μs |     1.7512 μs |   0.0960 μs | 0.0458 |      - |         640 B |
| SchemaSnapshotLoadJson            |     0.2077 μs |     0.0692 μs |   0.0038 μs | 0.0317 |      - |         400 B |
| SchemaSnapshotApply               |    12.2286 μs |     2.3706 μs |   0.1299 μs | 0.2594 |      - |        3305 B |
| SchemaSnapshotRoundTrip           |    10.8312 μs |     2.2224 μs |   0.1218 μs | 0.0610 |      - |         952 B |
| SchemaSnapshotCompare             |    10.7453 μs |     3.7894 μs |   0.2077 μs | 0.0610 |      - |         872 B |
| TemporalCurrentTimestamp          |    13.6123 μs |     4.6355 μs |   0.2541 μs | 0.0916 |      - |        1208 B |
| TemporalDateAdd                   |    13.6173 μs |     0.7661 μs |   0.0420 μs | 0.0916 |      - |        1232 B |
| TemporalNowWhere                  |    54.5798 μs |     8.4157 μs |   0.4613 μs | 0.2441 |      - |        3376 B |
| TemporalNowOrderBy                |    62.5784 μs |     7.3213 μs |   0.4013 μs | 0.2441 |      - |        4008 B |
| SavepointCreate                   |    16.8576 μs |     2.3671 μs |   0.1298 μs | 0.4578 | 0.0916 |        5768 B |
| RollbackToSavepoint               |    61.8979 μs |   143.8406 μs |   7.8844 μs | 0.7324 |      - |        9680 B |
| ReleaseSavepoint                  |    20.2820 μs |     2.7629 μs |   0.1514 μs | 0.4883 | 0.0916 |        6312 B |
| NestedSavepointFlow               |    70.7230 μs |    84.9390 μs |   4.6558 μs | 0.8545 |      - |       11504 B |
| TempTableRollback                 |    52.1345 μs |   159.4596 μs |   8.7405 μs | 0.6714 | 0.0610 |        8584 B |
| TransactionCommit                 |    62.8018 μs |    32.1012 μs |   1.7596 μs | 0.6104 |      - |        7856 B |
| TransactionRollback               |    60.0183 μs |    54.8419 μs |   3.0061 μs | 0.6104 |      - |        7864 B |
