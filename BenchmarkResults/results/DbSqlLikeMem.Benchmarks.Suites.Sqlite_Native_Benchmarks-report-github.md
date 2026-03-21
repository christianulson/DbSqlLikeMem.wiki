```

BenchmarkDotNet v0.15.8, Windows 11 (10.0.26200.8037/25H2/2025Update/HudsonValley2)
Intel Core Ultra 9 285H 2.90GHz, 1 CPU, 16 logical and 16 physical cores
.NET SDK 10.0.201
  [Host] : .NET 8.0.25 (8.0.25, 8.0.2526.11203), X64 RyuJIT x86-64-v3

Job=InProcess-PreProvisioned  Toolchain=InProcessNoEmitToolchain  IterationCount=3  
LaunchCount=1  RunStrategy=Throughput  WarmupCount=1  

```
| Method                            | Mean [μs]      | Error [μs]    | StdDev [μs] | Gen0   | Gen1   | Allocated [B] |
|---------------------------------- |---------------:|--------------:|------------:|-------:|-------:|--------------:|
| CteSimple                         |     76.9579 μs |    15.7278 μs |   0.8621 μs | 0.2441 |      - |        3416 B |
| WindowRowNumber                   |    192.6674 μs | 1,144.5713 μs |  62.7378 μs | 0.3662 |      - |        4688 B |
| WindowLag                         |    107.1032 μs |   382.2920 μs |  20.9547 μs | 0.2441 |      - |        4697 B |
| SelectExistsPredicate             |    168.5147 μs |    70.2615 μs |   3.8513 μs | 0.4883 |      - |        8177 B |
| SelectCorrelatedCount             |    158.3067 μs |   211.6787 μs |  11.6028 μs | 0.4883 |      - |        8193 B |
| GroupByHaving                     |    172.2448 μs |   446.6451 μs |  24.4821 μs | 0.4883 |      - |        8289 B |
| UnionAllProjection                |     98.1973 μs |   109.7892 μs |   6.0179 μs | 0.2441 |      - |        4176 B |
| DistinctProjection                |     99.3630 μs |    48.2784 μs |   2.6463 μs | 0.3662 |      - |        4624 B |
| MultiJoinAggregate                |    180.8348 μs |   354.0139 μs |  19.4047 μs | 0.4883 |      - |        8313 B |
| SelectScalarSubquery              |    164.0225 μs |   151.8292 μs |   8.3223 μs | 0.4883 |      - |        8041 B |
| SelectInSubquery                  |    198.0956 μs |   299.7833 μs |  16.4321 μs | 0.4883 |      - |        8113 B |
| CrossApplyProjection              |    186.6052 μs |   162.3013 μs |   8.8963 μs | 0.4883 |      - |        8177 B |
| OuterApplyProjection              |    173.6706 μs |   267.6957 μs |  14.6733 μs | 0.4883 |      - |        7985 B |
| ParseSimpleSelect                 |      0.2594 μs |     0.2877 μs |   0.0158 μs | 0.0286 |      - |         360 B |
| ParseComplexJoin                  |      0.9063 μs |     0.1550 μs |   0.0085 μs | 0.1736 |      - |        2184 B |
| ParseInsertReturning              |      0.5297 μs |     0.3524 μs |   0.0193 μs | 0.0820 |      - |        1040 B |
| ParseOnConflictDoUpdate           |      1.3554 μs |     2.8639 μs |   0.1570 μs | 0.1287 |      - |        1616 B |
| ParseAutoDialectTopLimitFetch     |      0.4491 μs |     0.6898 μs |   0.0378 μs | 0.0515 |      - |         648 B |
| PivotCount                        |    102.2024 μs |   188.8435 μs |  10.3512 μs | 0.2441 |      - |        4184 B |
| ReturningInsert                   |     80.2789 μs |    34.9500 μs |   1.9157 μs | 0.2441 |      - |        3272 B |
| ReturningUpdate                   |     91.4503 μs |   118.7005 μs |   6.5064 μs | 0.2441 |      - |        3944 B |
| MergeBasic                        |     85.3811 μs |   130.5788 μs |   7.1575 μs | 0.2441 |      - |        4104 B |
| PartitionPruningSelect            |    192.3418 μs |   189.9697 μs |  10.4129 μs | 1.2207 |      - |       16193 B |
| InsertBatch10                     |    130.0513 μs |   105.8145 μs |   5.8001 μs | 0.7324 |      - |        9376 B |
| BatchInsert10                     |     93.8843 μs |   161.5153 μs |   8.8532 μs | 0.7324 |      - |        9768 B |
| BatchInsert100                    |    234.0474 μs |   390.3183 μs |  21.3947 μs | 1.9531 |      - |       27069 B |
| BatchMixedReadWrite               |     97.3718 μs |    86.3225 μs |   4.7316 μs | 0.6104 |      - |        9128 B |
| BatchScalar                       |    110.1486 μs |    60.4696 μs |   3.3145 μs | 0.7324 |      - |        9248 B |
| BatchNonQuery                     |    105.2836 μs |   124.1460 μs |   6.8049 μs | 0.7324 |      - |        9656 B |
| BatchReaderMultiResult            |     95.3680 μs |    75.2349 μs |   4.1239 μs | 0.3662 |      - |        4664 B |
| BatchTransactionControl           |     86.6316 μs |    25.1317 μs |   1.3776 μs | 0.6104 |      - |        7736 B |
| ParseMultiStatementBatch          |      1.0111 μs |     1.8394 μs |   0.1008 μs | 0.1965 |      - |        2488 B |
| RowCountInBatch                   |     87.7346 μs |   203.5303 μs |  11.1562 μs | 0.2441 |      - |        3888 B |
| ConnectionOpen                    |     19.5526 μs |    14.5961 μs |   0.8001 μs | 0.0305 |      - |         496 B |
| CreateSchema                      |    117.0593 μs |   324.0320 μs |  17.7613 μs | 0.2441 |      - |        3376 B |
| InsertSingle                      |     72.6126 μs |    45.2410 μs |   2.4798 μs | 0.2441 |      - |        3272 B |
| InsertBatch100                    |    644.0465 μs | 1,280.5172 μs |  70.1895 μs | 4.8828 |      - |       70578 B |
| InsertBatch100Parallel            | 20,163.1562 μs | 7,432.6532 μs | 407.4088 μs |      - |      - |      141076 B |
| SelectByPk                        |     86.3091 μs |    37.7852 μs |   2.0711 μs | 0.2441 |      - |        3312 B |
| SelectJoin                        |    170.1051 μs |   337.5070 μs |  18.4999 μs | 0.4883 |      - |        6217 B |
| UpdateByPk                        |     80.5874 μs |   136.9226 μs |   7.5052 μs | 0.2441 |      - |        3944 B |
| DeleteByPk                        |     96.6178 μs |    96.8475 μs |   5.3085 μs | 0.2441 |      - |        4456 B |
| RowCountAfterInsert               |     80.1901 μs |   192.0386 μs |  10.5263 μs | 0.1221 |      - |        2536 B |
| RowCountAfterUpdate               |     90.0681 μs |   183.9040 μs |  10.0804 μs | 0.2441 |      - |        3160 B |
| RowCountAfterSelect               |     80.4101 μs |    24.2322 μs |   1.3282 μs | 0.2441 |      - |        3848 B |
| ExecutionPlan                     |     82.4097 μs |   145.4896 μs |   7.9748 μs | 0.2441 |      - |        3313 B |
| ExecutionPlanSelect               |     76.1598 μs |    89.4836 μs |   4.9049 μs | 0.2441 |      - |        3313 B |
| ExecutionPlanJoin                 |    140.3308 μs |    59.6068 μs |   3.2672 μs | 0.2441 |      - |        5585 B |
| ExecutionPlanDml                  |     76.7392 μs |   184.5629 μs |  10.1165 μs | 0.1221 |      - |        2537 B |
| DebugTraceSelect                  |     85.2585 μs |    62.6361 μs |   3.4333 μs | 0.2441 |      - |        3425 B |
| DebugTraceBatch                   |     84.4524 μs |   259.9308 μs |  14.2477 μs | 0.2441 |      - |        3657 B |
| DebugTraceJson                    |      0.6096 μs |     0.8586 μs |   0.0471 μs | 0.0362 |      - |         464 B |
| LastExecutionPlansHistory         |     86.8039 μs |   173.5941 μs |   9.5153 μs | 0.2441 |      - |        4049 B |
| Upsert                            |     91.0323 μs |   126.4039 μs |   6.9286 μs | 0.2441 |      - |        4104 B |
| StringAggregate                   |    102.3875 μs |   145.6202 μs |   7.9819 μs | 0.3662 |      - |        4600 B |
| DateScalar                        |     24.4761 μs |    53.4754 μs |   2.9312 μs | 0.0916 |      - |        1208 B |
| StringAggregateOrdered            |    100.2904 μs |   162.1913 μs |   8.8903 μs | 0.3662 |      - |        4696 B |
| StringAggregateDistinct           |    102.6707 μs |   161.7242 μs |   8.8646 μs | 0.3662 |      - |        4696 B |
| StringAggregateCustomSeparator    |     85.9735 μs |    67.3283 μs |   3.6905 μs | 0.2441 |      - |        4056 B |
| StringAggregateLargeGroup         |    401.8984 μs |   791.8364 μs |  43.4032 μs | 2.9297 |      - |       37513 B |
| ParseStringAggregateWithinGroup   |      0.5342 μs |     0.8538 μs |   0.0468 μs | 0.0906 |      - |        1144 B |
| JsonScalarRead                    |     25.5877 μs |     8.8236 μs |   0.4837 μs | 0.0916 |      - |        1320 B |
| JsonPathRead                      |     27.6577 μs |    95.0907 μs |   5.2122 μs | 0.0916 |      - |        1360 B |
| ParseJsonExtract                  |      0.4011 μs |     0.1723 μs |   0.0094 μs | 0.0634 |      - |         800 B |
| JsonInsertCast                    |     25.5415 μs |    42.6212 μs |   2.3362 μs | 0.0916 |      - |        1320 B |
| TempTableCreateAndUse             |     60.9599 μs |   148.4616 μs |   8.1377 μs | 0.1221 |      - |        2728 B |
| TempTableCrossConnectionIsolation |    121.7342 μs |    75.3872 μs |   4.1322 μs | 0.3662 | 0.1221 |        4632 B |
| ResetVolatileData                 |     17.7931 μs |    15.3349 μs |   0.8406 μs | 0.0305 |      - |         496 B |
| ResetAllVolatileData              |     17.8005 μs |    29.1892 μs |   1.6000 μs | 0.0305 |      - |         496 B |
| ConnectionReopenAfterClose        |     37.4263 μs |    38.3852 μs |   2.1040 μs | 0.0610 |      - |         800 B |
| FluentSchemaBuild                 |      0.0541 μs |     0.0415 μs |   0.0023 μs | 0.0172 |      - |         216 B |
| FluentSeed100                     |      5.7248 μs |    11.7333 μs |   0.6431 μs | 0.6332 | 0.0153 |        8040 B |
| FluentSeed1000                    |     56.1880 μs |    24.3273 μs |   1.3335 μs | 6.3477 | 1.0986 |       80040 B |
| FluentScenarioCompose             |      1.7812 μs |     8.3905 μs |   0.4599 μs | 0.1049 |      - |        1320 B |
| SchemaSnapshotExport              |     18.3699 μs |    19.5025 μs |   1.0690 μs | 0.0305 |      - |         528 B |
| SchemaSnapshotToJson              |     19.8451 μs |     5.4954 μs |   0.3012 μs | 0.0305 |      - |         641 B |
| SchemaSnapshotLoadJson            |      1.3177 μs |     2.1411 μs |   0.1174 μs | 0.0305 |      - |         400 B |
| SchemaSnapshotApply               |     22.8520 μs |    36.6886 μs |   2.0110 μs | 0.2441 |      - |        3305 B |
| SchemaSnapshotRoundTrip           |     20.1015 μs |    21.5948 μs |   1.1837 μs | 0.0610 |      - |         953 B |
| SchemaSnapshotCompare             |     19.9161 μs |    26.0809 μs |   1.4296 μs | 0.0610 |      - |         873 B |
| TemporalCurrentTimestamp          |     24.7358 μs |    21.2061 μs |   1.1624 μs | 0.0916 |      - |        1208 B |
| TemporalDateAdd                   |     23.8099 μs |    31.4678 μs |   1.7249 μs | 0.0916 |      - |        1232 B |
| TemporalNowWhere                  |     80.9110 μs |    62.4405 μs |   3.4226 μs | 0.2441 |      - |        3376 B |
| TemporalNowOrderBy                |    102.6434 μs |   220.1327 μs |  12.0662 μs | 0.2441 |      - |        4008 B |
| TransactionCommit                 |     88.8417 μs |    49.9325 μs |   2.7370 μs | 0.6104 |      - |        7856 B |
| TransactionRollback               |     86.6330 μs |   326.5896 μs |  17.9015 μs | 0.6104 |      - |        7864 B |
| SavepointCreate                   |     29.8691 μs |    82.2844 μs |   4.5103 μs | 0.4578 | 0.0916 |        5768 B |
| RollbackToSavepoint               |     99.0840 μs |   144.6367 μs |   7.9280 μs | 0.7324 |      - |        9680 B |
| ReleaseSavepoint                  |     30.1658 μs |    33.3258 μs |   1.8267 μs | 0.4883 | 0.0610 |        6312 B |
| NestedSavepointFlow               |    105.3706 μs |   101.1054 μs |   5.5419 μs | 0.8545 |      - |       11504 B |
| TempTableRollback                 |     95.3512 μs |   218.8693 μs |  11.9970 μs | 0.6104 |      - |        8579 B |
