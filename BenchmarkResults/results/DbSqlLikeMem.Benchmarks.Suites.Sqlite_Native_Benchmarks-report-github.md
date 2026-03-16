```

BenchmarkDotNet v0.15.8, Windows 11 (10.0.26200.8037/25H2/2025Update/HudsonValley2)
Intel Core Ultra 9 285H 2.90GHz, 1 CPU, 16 logical and 16 physical cores
.NET SDK 10.0.200
  [Host] : .NET 8.0.25 (8.0.25, 8.0.2526.11203), X64 RyuJIT x86-64-v3

Job=InProcess-PreProvisioned  Toolchain=InProcessNoEmitToolchain  IterationCount=3  
LaunchCount=1  RunStrategy=Throughput  WarmupCount=1  

```
| Method                            | Mean [μs]      | Error [μs]     | StdDev [μs]   | Median [μs]    | Gen0   | Gen1   | Allocated [B] |
|---------------------------------- |---------------:|---------------:|--------------:|---------------:|-------:|-------:|--------------:|
| CteSimple                         |    110.8384 μs |     94.9742 μs |     5.2059 μs |    110.2105 μs | 0.2441 |      - |        3272 B |
| WindowRowNumber                   |    122.1889 μs |    130.7890 μs |     7.1690 μs |    123.9037 μs | 0.2441 |      - |        4535 B |
| WindowLag                         |    129.0771 μs |    105.9303 μs |     5.8064 μs |    126.7613 μs | 0.2441 |      - |        4553 B |
| ParseSimpleSelect                 |      0.2561 μs |      0.1466 μs |     0.0080 μs |      0.2573 μs | 0.0286 |      - |         360 B |
| ParseComplexJoin                  |      1.1337 μs |      6.0221 μs |     0.3301 μs |      0.9560 μs | 0.1736 |      - |        2184 B |
| ParseInsertReturning              |      0.6605 μs |      5.3469 μs |     0.2931 μs |      0.5473 μs | 0.0825 |      - |        1040 B |
| ParseOnConflictDoUpdate           |      0.9798 μs |      7.4017 μs |     0.4057 μs |      0.8981 μs | 0.1287 |      - |        1616 B |
| ParseAutoDialectTopLimitFetch     |      0.4767 μs |      0.4593 μs |     0.0252 μs |      0.4830 μs | 0.0515 |      - |         648 B |
| PivotCount                        |    118.1084 μs |     16.6285 μs |     0.9115 μs |    118.0114 μs | 0.2441 |      - |        4039 B |
| ReturningInsert                   |     92.2722 μs |     80.1492 μs |     4.3932 μs |     91.7091 μs | 0.2441 |      - |        3119 B |
| ReturningUpdate                   |    102.7148 μs |    150.3257 μs |     8.2399 μs |    104.3499 μs | 0.2441 |      - |        3791 B |
| MergeBasic                        |    106.9449 μs |    126.3589 μs |     6.9262 μs |    104.5976 μs | 0.2441 |      - |        3950 B |
| PartitionPruningSelect            |    179.5040 μs |    174.8625 μs |     9.5848 μs |    185.0168 μs | 1.2207 |      - |       16049 B |
| InsertBatch10                     |    148.8798 μs |    275.9588 μs |    15.1262 μs |    150.0837 μs | 0.7324 |      - |        9223 B |
| BatchInsert10                     |    118.7513 μs |     70.2988 μs |     3.8533 μs |    119.6712 μs | 0.7324 |      - |        9616 B |
| BatchInsert100                    |    225.6161 μs |    161.0952 μs |     8.8302 μs |    228.1767 μs | 1.9531 |      - |       26913 B |
| BatchMixedReadWrite               |    115.5034 μs |    122.3049 μs |     6.7039 μs |    114.7173 μs | 0.6104 |      - |        8975 B |
| BatchScalar                       |    117.5717 μs |    114.4932 μs |     6.2758 μs |    119.1928 μs | 0.4883 |      - |        9104 B |
| BatchNonQuery                     |    123.7639 μs |     46.8951 μs |     2.5705 μs |    124.2494 μs | 0.7324 |      - |        9512 B |
| BatchReaderMultiResult            |    124.4743 μs |     22.3866 μs |     1.2271 μs |    124.1448 μs | 0.2441 |      - |        4520 B |
| BatchTransactionControl           |    122.3751 μs |    450.1756 μs |    24.6756 μs |    108.7389 μs | 0.4883 |      - |        7592 B |
| ParseMultiStatementBatch          |      0.8497 μs |      1.6758 μs |     0.0919 μs |      0.8238 μs | 0.1974 |      - |        2488 B |
| RowCountInBatch                   |    148.1487 μs |    180.9532 μs |     9.9187 μs |    150.8755 μs | 0.2441 |      - |        3745 B |
| RowCountAfterInsert               |    108.5233 μs |     92.7401 μs |     5.0834 μs |    111.0194 μs | 0.1221 |      - |        2392 B |
| RowCountAfterUpdate               |    110.2575 μs |    145.9435 μs |     7.9997 μs |    109.1318 μs | 0.1221 |      - |        3016 B |
| RowCountAfterSelect               |    104.9138 μs |     81.9704 μs |     4.4931 μs |    104.3765 μs | 0.2441 |      - |        3704 B |
| ConnectionOpen                    |     15.1138 μs |     37.6023 μs |     2.0611 μs |     14.0951 μs |      - |      - |         352 B |
| CreateSchema                      |    139.9813 μs |    146.8968 μs |     8.0519 μs |    136.5614 μs | 0.2441 |      - |        3232 B |
| InsertSingle                      |     95.0463 μs |     63.9364 μs |     3.5046 μs |     95.2451 μs | 0.2441 |      - |        3128 B |
| InsertBatch100                    |    677.8277 μs |  1,387.1743 μs |    76.0357 μs |    688.4715 μs | 4.8828 |      - |       70434 B |
| InsertBatch100Parallel            | 37,632.1357 μs | 25,375.8270 μs | 1,390.9347 μs | 37,995.9214 μs |      - |      - |      507113 B |
| SelectByPk                        |     97.9713 μs |    330.7886 μs |    18.1316 μs |     90.3093 μs | 0.2441 |      - |        3168 B |
| SelectJoin                        |    209.0028 μs |    112.6154 μs |     6.1728 μs |    206.8468 μs | 0.2441 |      - |        6068 B |
| UpdateByPk                        |    109.7953 μs |     63.1835 μs |     3.4633 μs |    108.7741 μs | 0.2441 |      - |        3790 B |
| DeleteByPk                        |    121.6056 μs |     78.3686 μs |     4.2957 μs |    119.1276 μs | 0.2441 |      - |        4303 B |
| ExecutionPlan                     |    109.4592 μs |     98.2155 μs |     5.3835 μs |    107.1822 μs | 0.2441 |      - |        3159 B |
| ExecutionPlanSelect               |    101.5676 μs |     15.6597 μs |     0.8584 μs |    101.5806 μs | 0.2441 |      - |        3159 B |
| ExecutionPlanJoin                 |    166.9271 μs |    213.0851 μs |    11.6799 μs |    170.2254 μs | 0.2441 |      - |        5426 B |
| ExecutionPlanDml                  |     92.1011 μs |    158.1513 μs |     8.6688 μs |     96.2585 μs | 0.1221 |      - |        2392 B |
| DebugTraceSelect                  |     78.9272 μs |     11.2086 μs |     0.6144 μs |     78.6867 μs | 0.2441 |      - |        3281 B |
| DebugTraceBatch                   |     99.8632 μs |     75.3037 μs |     4.1276 μs |     98.4393 μs | 0.2441 |      - |        3510 B |
| DebugTraceJson                    |      0.5897 μs |      0.5368 μs |     0.0294 μs |      0.5774 μs | 0.0362 |      - |         464 B |
| LastExecutionPlansHistory         |     90.5332 μs |     39.3712 μs |     2.1581 μs |     89.6887 μs | 0.2441 |      - |        3905 B |
| StringAggregateOrdered            |    146.9936 μs |     35.8730 μs |     1.9663 μs |    146.1779 μs | 0.2441 |      - |        4552 B |
| StringAggregateDistinct           |    130.6911 μs |    143.6824 μs |     7.8757 μs |    133.7450 μs | 0.2441 |      - |        4553 B |
| StringAggregateCustomSeparator    |    133.5699 μs |  1,293.1627 μs |    70.8826 μs |     93.5915 μs | 0.2441 |      - |        3912 B |
| StringAggregateLargeGroup         |    272.2374 μs |     91.7655 μs |     5.0300 μs |    269.7742 μs | 2.9297 |      - |       37369 B |
| ParseStringAggregateWithinGroup   |      0.4192 μs |      0.2897 μs |     0.0159 μs |      0.4230 μs | 0.0911 |      - |        1144 B |
| Upsert                            |    126.2270 μs |     92.5224 μs |     5.0715 μs |    126.3781 μs | 0.2441 |      - |        3961 B |
| StringAggregate                   |    101.9862 μs |    311.1634 μs |    17.0559 μs |     92.2130 μs | 0.2441 |      - |        4456 B |
| DateScalar                        |     19.0622 μs |     44.6102 μs |     2.4452 μs |     18.7402 μs | 0.0610 |      - |        1064 B |
| JsonScalarRead                    |     18.3000 μs |     21.1322 μs |     1.1583 μs |     18.0149 μs | 0.0916 |      - |        1176 B |
| JsonPathRead                      |     21.9416 μs |      9.9070 μs |     0.5430 μs |     21.9286 μs | 0.0916 |      - |        1216 B |
| ParseJsonExtract                  |      0.3731 μs |      0.1030 μs |     0.0056 μs |      0.3717 μs | 0.0634 |      - |         800 B |
| JsonInsertCast                    |     22.3086 μs |     53.9227 μs |     2.9557 μs |     20.8511 μs | 0.0916 |      - |        1176 B |
| TempTableCreateAndUse             |    100.8120 μs |     60.7478 μs |     3.3298 μs |    100.6160 μs | 0.2441 |      - |        3152 B |
| TempTableCrossConnectionIsolation |  1,480.7951 μs |  2,155.3699 μs |   118.1431 μs |  1,547.0940 μs |      - |      - |        5675 B |
| ResetVolatileData                 |     16.1135 μs |      9.9731 μs |     0.5467 μs |     15.9191 μs |      - |      - |         352 B |
| ResetAllVolatileData              |     16.9552 μs |      6.0343 μs |     0.3308 μs |     17.0370 μs |      - |      - |         352 B |
| ConnectionReopenAfterClose        |     40.5955 μs |     92.9817 μs |     5.0966 μs |     38.7953 μs | 0.0305 |      - |         512 B |
| FluentSchemaBuild                 |      0.0406 μs |      0.1003 μs |     0.0055 μs |      0.0384 μs | 0.0172 |      - |         216 B |
| FluentSeed100                     |      4.5148 μs |      2.3182 μs |     0.1271 μs |      4.5527 μs | 0.6332 | 0.0153 |        8040 B |
| FluentSeed1000                    |     56.7336 μs |     58.5444 μs |     3.2090 μs |     57.4459 μs | 6.3477 | 1.1597 |       80040 B |
| FluentScenarioCompose             |      1.0175 μs |      1.3325 μs |     0.0730 μs |      0.9905 μs | 0.1049 |      - |        1320 B |
| SchemaSnapshotExport              |     17.8095 μs |     25.2887 μs |     1.3862 μs |     17.1483 μs | 0.0305 |      - |         384 B |
| SchemaSnapshotToJson              |     20.8564 μs |     36.3437 μs |     1.9921 μs |     20.2398 μs | 0.0305 |      - |         497 B |
| SchemaSnapshotLoadJson            |      1.2047 μs |      0.4942 μs |     0.0271 μs |      1.2090 μs | 0.0305 |      - |         400 B |
| SchemaSnapshotApply               |     21.5821 μs |     13.6013 μs |     0.7455 μs |     21.8598 μs | 0.2441 |      - |        3161 B |
| SchemaSnapshotRoundTrip           |     15.4412 μs |     19.7466 μs |     1.0824 μs |     15.0303 μs | 0.0610 |      - |         809 B |
| SchemaSnapshotCompare             |     16.7657 μs |     23.0687 μs |     1.2645 μs |     16.3227 μs | 0.0305 |      - |         729 B |
| TemporalCurrentTimestamp          |     20.1947 μs |     18.9303 μs |     1.0376 μs |     19.6078 μs | 0.0610 |      - |        1064 B |
| TemporalDateAdd                   |     21.7569 μs |     12.1493 μs |     0.6659 μs |     21.7641 μs | 0.0610 |      - |        1088 B |
| TemporalNowWhere                  |    110.3970 μs |     77.2912 μs |     4.2366 μs |    112.8406 μs | 0.2441 |      - |        3232 B |
| TemporalNowOrderBy                |    114.0636 μs |    116.9180 μs |     6.4087 μs |    112.6914 μs | 0.2441 |      - |        3855 B |
| SavepointCreate                   |     27.5395 μs |     11.2889 μs |     0.6188 μs |     27.7508 μs | 0.4272 | 0.0610 |        5622 B |
| RollbackToSavepoint               |    132.1472 μs |     75.9304 μs |     4.1620 μs |    129.8987 μs | 0.7324 |      - |        9531 B |
| ReleaseSavepoint                  |     30.0343 μs |     16.9119 μs |     0.9270 μs |     29.9902 μs | 0.4883 | 0.0916 |        6162 B |
| NestedSavepointFlow               |    129.4344 μs |     64.9034 μs |     3.5576 μs |    129.6833 μs | 0.7324 |      - |       11360 B |
| TempTableRollback                 |    150.6422 μs |  1,147.6615 μs |    62.9072 μs |    118.8628 μs | 0.6104 |      - |        8248 B |
| TransactionCommit                 |     90.9296 μs |     47.9695 μs |     2.6294 μs |     91.4036 μs | 0.6104 |      - |        7712 B |
| TransactionRollback               |    147.0909 μs |  1,069.2868 μs |    58.6112 μs |    127.1717 μs | 0.6104 |      - |        7720 B |
