```

BenchmarkDotNet v0.15.8, Windows 11 (10.0.26200.8037/25H2/2025Update/HudsonValley2)
Intel Core Ultra 9 285H 2.90GHz, 1 CPU, 16 logical and 16 physical cores
.NET SDK 10.0.201
  [Host] : .NET 8.0.25 (8.0.25, 8.0.2526.11203), X64 RyuJIT x86-64-v3

Job=InProcess-PreProvisioned  Toolchain=InProcessNoEmitToolchain  IterationCount=3  
LaunchCount=1  RunStrategy=Throughput  WarmupCount=1  

```
| Method                            | Mean [μs]      | Error [μs]     | StdDev [μs] | Gen0   | Gen1   | Allocated [B] |
|---------------------------------- |---------------:|---------------:|------------:|-------:|-------:|--------------:|
| CteSimple                         |     64.1199 μs |     92.3354 μs |   5.0612 μs | 0.2441 |      - |        3416 B |
| WindowRowNumber                   |     97.7687 μs |     37.1190 μs |   2.0346 μs | 0.3662 |      - |        4688 B |
| WindowLag                         |     83.2327 μs |    143.0010 μs |   7.8384 μs | 0.3662 |      - |        4696 B |
| SelectExistsPredicate             |    136.0464 μs |     54.6834 μs |   2.9974 μs | 0.4883 |      - |        8177 B |
| SelectCorrelatedCount             |    142.2580 μs |    107.9199 μs |   5.9155 μs | 0.4883 |      - |        8193 B |
| GroupByHaving                     |    145.7836 μs |     39.7808 μs |   2.1805 μs | 0.4883 |      - |        8289 B |
| UnionAllProjection                |     88.3375 μs |     96.0626 μs |   5.2655 μs | 0.2441 |      - |        4176 B |
| DistinctProjection                |     82.6283 μs |     43.0663 μs |   2.3606 μs | 0.3662 |      - |        4624 B |
| MultiJoinAggregate                |    147.8899 μs |    478.3652 μs |  26.2208 μs | 0.4883 |      - |        8313 B |
| SelectScalarSubquery              |    159.2319 μs |    314.3134 μs |  17.2286 μs | 0.4883 |      - |        8041 B |
| SelectInSubquery                  |    143.1093 μs |    287.2928 μs |  15.7475 μs | 0.4883 |      - |        8113 B |
| CrossApplyProjection              |    128.6777 μs |     66.6923 μs |   3.6556 μs | 0.4883 |      - |        8177 B |
| OuterApplyProjection              |    125.0832 μs |    177.0706 μs |   9.7058 μs | 0.4883 |      - |        7985 B |
| ParseSimpleSelect                 |      0.2612 μs |      0.7198 μs |   0.0395 μs | 0.0286 |      - |         360 B |
| ParseComplexJoin                  |      0.8336 μs |      0.6372 μs |   0.0349 μs | 0.1736 |      - |        2184 B |
| ParseInsertReturning              |      0.4658 μs |      0.2003 μs |   0.0110 μs | 0.0825 |      - |        1040 B |
| ParseOnConflictDoUpdate           |      0.6936 μs |      0.8604 μs |   0.0472 μs | 0.1287 |      - |        1616 B |
| ParseAutoDialectTopLimitFetch     |      0.3922 μs |      0.0638 μs |   0.0035 μs | 0.0515 |      - |         648 B |
| PivotCount                        |     74.5760 μs |      9.2042 μs |   0.5045 μs | 0.2441 |      - |        4184 B |
| ReturningInsert                   |     66.7847 μs |     39.0332 μs |   2.1395 μs | 0.2441 |      - |        3272 B |
| ReturningUpdate                   |     68.1698 μs |     38.8699 μs |   2.1306 μs | 0.2441 |      - |        3944 B |
| MergeBasic                        |     68.8882 μs |     60.5274 μs |   3.3177 μs | 0.2441 |      - |        4104 B |
| PartitionPruningSelect            |    158.4311 μs |     31.4608 μs |   1.7245 μs | 1.2207 |      - |       16192 B |
| InsertBatch10                     |    108.9076 μs |     58.5787 μs |   3.2109 μs | 0.7324 |      - |        9376 B |
| BatchInsert10                     |     79.3643 μs |     30.9337 μs |   1.6956 μs | 0.7324 |      - |        9768 B |
| BatchInsert100                    |    200.7581 μs |    203.4154 μs |  11.1499 μs | 1.9531 |      - |       27066 B |
| BatchMixedReadWrite               |     82.9621 μs |     25.2907 μs |   1.3863 μs | 0.6104 |      - |        9128 B |
| BatchScalar                       |     89.3000 μs |    121.2727 μs |   6.6474 μs | 0.7324 |      - |        9248 B |
| BatchNonQuery                     |     81.4620 μs |     63.7017 μs |   3.4917 μs | 0.7324 |      - |        9656 B |
| BatchReaderMultiResult            |     75.5229 μs |     61.0215 μs |   3.3448 μs | 0.3662 |      - |        4664 B |
| BatchTransactionControl           |     71.8543 μs |     64.9632 μs |   3.5609 μs | 0.6104 |      - |        7736 B |
| ParseMultiStatementBatch          |      0.8523 μs |      0.3436 μs |   0.0188 μs | 0.1965 |      - |        2488 B |
| RowCountInBatch                   |     79.1912 μs |     34.3142 μs |   1.8809 μs | 0.2441 |      - |        3888 B |
| ConnectionOpen                    |     17.6498 μs |     30.6469 μs |   1.6799 μs | 0.0305 |      - |         496 B |
| CreateSchema                      |     99.5116 μs |     76.2888 μs |   4.1816 μs | 0.2441 |      - |        3376 B |
| InsertSingle                      |     69.1278 μs |     71.0513 μs |   3.8946 μs | 0.2441 |      - |        3272 B |
| InsertBatch100                    |    561.0037 μs |    683.8950 μs |  37.4866 μs | 4.8828 |      - |       70578 B |
| InsertBatch100Parallel            | 16,191.0260 μs | 15,552.4921 μs | 852.4846 μs |      - |      - |      148858 B |
| SelectByPk                        |     63.0169 μs |     87.3722 μs |   4.7892 μs | 0.2441 |      - |        3312 B |
| SelectJoin                        |    134.1204 μs |    453.5756 μs |  24.8620 μs | 0.4883 |      - |        6216 B |
| UpdateByPk                        |     76.1543 μs |    116.0046 μs |   6.3586 μs | 0.2441 |      - |        3944 B |
| DeleteByPk                        |     74.8140 μs |     50.8753 μs |   2.7886 μs | 0.2441 |      - |        4456 B |
| RowCountAfterInsert               |     62.4118 μs |     24.6572 μs |   1.3515 μs | 0.1221 |      - |        2536 B |
| RowCountAfterUpdate               |     65.2130 μs |     19.8851 μs |   1.0900 μs | 0.2441 |      - |        3160 B |
| RowCountAfterSelect               |     66.4950 μs |    128.0778 μs |   7.0204 μs | 0.2441 |      - |        3848 B |
| ExecutionPlan                     |     70.2182 μs |     21.1638 μs |   1.1601 μs | 0.2441 |      - |        3313 B |
| ExecutionPlanSelect               |     69.0318 μs |     44.0952 μs |   2.4170 μs | 0.2441 |      - |        3313 B |
| ExecutionPlanJoin                 |    112.3079 μs |     47.8481 μs |   2.6227 μs | 0.3662 |      - |        5585 B |
| ExecutionPlanDml                  |     66.8520 μs |     93.6574 μs |   5.1337 μs | 0.1221 |      - |        2537 B |
| DebugTraceSelect                  |     69.4928 μs |     49.5894 μs |   2.7182 μs | 0.2441 |      - |        3425 B |
| DebugTraceBatch                   |     68.1030 μs |     41.7662 μs |   2.2893 μs | 0.2441 |      - |        3657 B |
| DebugTraceJson                    |      0.4774 μs |      0.6429 μs |   0.0352 μs | 0.0362 |      - |         464 B |
| LastExecutionPlansHistory         |     68.7554 μs |     41.8824 μs |   2.2957 μs | 0.2441 |      - |        4049 B |
| Upsert                            |     72.6808 μs |     25.2940 μs |   1.3865 μs | 0.2441 |      - |        4104 B |
| StringAggregate                   |     81.1366 μs |    196.9844 μs |  10.7974 μs | 0.3662 |      - |        4600 B |
| DateScalar                        |     19.4479 μs |     12.0731 μs |   0.6618 μs | 0.0916 |      - |        1208 B |
| StringAggregateOrdered            |     85.5912 μs |     51.5485 μs |   2.8255 μs | 0.3662 |      - |        4696 B |
| StringAggregateDistinct           |     86.5759 μs |     53.3934 μs |   2.9267 μs | 0.3662 |      - |        4696 B |
| StringAggregateCustomSeparator    |     81.7073 μs |     50.8389 μs |   2.7867 μs | 0.2441 |      - |        4056 B |
| StringAggregateLargeGroup         |    344.0454 μs |     55.3190 μs |   3.0322 μs | 2.9297 |      - |       37513 B |
| ParseStringAggregateWithinGroup   |      0.5150 μs |      0.3428 μs |   0.0188 μs | 0.0906 |      - |        1144 B |
| JsonScalarRead                    |     21.6071 μs |     13.6381 μs |   0.7476 μs | 0.0916 |      - |        1320 B |
| JsonPathRead                      |     21.5842 μs |     17.7972 μs |   0.9755 μs | 0.0916 |      - |        1360 B |
| ParseJsonExtract                  |      0.4335 μs |      0.3675 μs |   0.0201 μs | 0.0634 |      - |         800 B |
| JsonInsertCast                    |     21.8041 μs |     19.5025 μs |   1.0690 μs | 0.0916 |      - |        1320 B |
| TempTableCreateAndUse             |     92.9911 μs |    506.8413 μs |  27.7817 μs | 0.1221 |      - |        2728 B |
| TempTableCrossConnectionIsolation |    123.9758 μs |    306.3843 μs |  16.7940 μs | 0.2441 |      - |        4633 B |
| ResetVolatileData                 |     23.5740 μs |     54.8509 μs |   3.0066 μs | 0.0305 |      - |         496 B |
| ResetAllVolatileData              |     17.8318 μs |     20.0872 μs |   1.1010 μs | 0.0305 |      - |         496 B |
| ConnectionReopenAfterClose        |     37.4996 μs |     68.7527 μs |   3.7686 μs | 0.0610 |      - |         800 B |
| FluentSchemaBuild                 |      0.0538 μs |      0.0482 μs |   0.0026 μs | 0.0172 |      - |         216 B |
| FluentSeed100                     |      5.6821 μs |      5.5466 μs |   0.3040 μs | 0.6332 | 0.0153 |        8040 B |
| FluentSeed1000                    |     58.7358 μs |     56.7688 μs |   3.1117 μs | 6.3477 | 1.1597 |       80040 B |
| FluentScenarioCompose             |      1.4362 μs |      1.0303 μs |   0.0565 μs | 0.1030 |      - |        1320 B |
| SchemaSnapshotExport              |     22.3006 μs |     23.8295 μs |   1.3062 μs |      - |      - |         528 B |
| SchemaSnapshotToJson              |     25.7359 μs |     37.0636 μs |   2.0316 μs |      - |      - |         641 B |
| SchemaSnapshotLoadJson            |      2.1410 μs |      2.8597 μs |   0.1568 μs | 0.0305 |      - |         400 B |
| SchemaSnapshotApply               |     19.4393 μs |     16.8741 μs |   0.9249 μs | 0.2441 |      - |        3305 B |
| SchemaSnapshotRoundTrip           |     21.4147 μs |     20.2558 μs |   1.1103 μs | 0.0610 |      - |         953 B |
| SchemaSnapshotCompare             |     19.0975 μs |     34.4132 μs |   1.8863 μs | 0.0610 |      - |         873 B |
| TemporalCurrentTimestamp          |     21.3153 μs |     53.9515 μs |   2.9573 μs | 0.0916 |      - |        1208 B |
| TemporalDateAdd                   |     24.5065 μs |     71.4513 μs |   3.9165 μs | 0.0916 |      - |        1232 B |
| TemporalNowWhere                  |     65.8117 μs |      3.1165 μs |   0.1708 μs | 0.2441 |      - |        3376 B |
| TemporalNowOrderBy                |     76.5530 μs |     58.0763 μs |   3.1834 μs | 0.2441 |      - |        4008 B |
| TransactionCommit                 |     86.6244 μs |     36.7750 μs |   2.0158 μs | 0.6104 |      - |        7856 B |
| TransactionRollback               |     73.1993 μs |     60.1171 μs |   3.2952 μs | 0.6104 |      - |        7864 B |
| SavepointCreate                   |     27.0525 μs |     14.9263 μs |   0.8182 μs | 0.4578 | 0.0916 |        5768 B |
| RollbackToSavepoint               |     74.4366 μs |     51.0921 μs |   2.8005 μs | 0.7324 |      - |        9680 B |
| ReleaseSavepoint                  |     27.8290 μs |      7.7250 μs |   0.4234 μs | 0.4883 | 0.0610 |        6312 B |
| NestedSavepointFlow               |     90.8664 μs |     78.6758 μs |   4.3125 μs | 0.8545 |      - |       11504 B |
| TempTableRollback                 |     69.5015 μs |     35.1612 μs |   1.9273 μs | 0.6104 |      - |        8584 B |
