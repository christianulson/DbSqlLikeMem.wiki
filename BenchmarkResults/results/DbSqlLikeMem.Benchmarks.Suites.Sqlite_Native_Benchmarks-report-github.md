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
| CteSimple                         |    157.1575 μs |  1,952.8576 μs |   107.0427 μs |    103.5237 μs | 0.2441 |      - |        3413 B |
| WindowRowNumber                   |     96.2134 μs |     11.4299 μs |     0.6265 μs |     95.9295 μs | 0.3662 |      - |        4688 B |
| WindowLag                         |     99.8144 μs |     12.6728 μs |     0.6946 μs |    100.0031 μs | 0.3662 |      - |        4696 B |
| ParseSimpleSelect                 |      0.3203 μs |      0.7850 μs |     0.0430 μs |      0.3078 μs | 0.0286 |      - |         360 B |
| ParseComplexJoin                  |      0.6345 μs |      0.3606 μs |     0.0198 μs |      0.6404 μs | 0.1736 |      - |        2184 B |
| ParseInsertReturning              |      0.5413 μs |      0.6107 μs |     0.0335 μs |      0.5571 μs | 0.0825 |      - |        1040 B |
| ParseOnConflictDoUpdate           |      0.5234 μs |      0.1523 μs |     0.0083 μs |      0.5266 μs | 0.1287 |      - |        1616 B |
| ParseAutoDialectTopLimitFetch     |      0.4520 μs |      0.2853 μs |     0.0156 μs |      0.4452 μs | 0.0515 |      - |         648 B |
| PivotCount                        |    109.8455 μs |     49.1111 μs |     2.6919 μs |    111.0420 μs | 0.2441 |      - |        4178 B |
| ReturningInsert                   |     90.4536 μs |    187.2518 μs |    10.2639 μs |     86.8357 μs | 0.2441 |      - |        3262 B |
| ReturningUpdate                   |     77.0859 μs |    115.9036 μs |     6.3531 μs |     74.7756 μs | 0.2441 |      - |        3935 B |
| MergeBasic                        |     87.6226 μs |     25.2737 μs |     1.3853 μs |     87.8448 μs | 0.2441 |      - |        4094 B |
| PartitionPruningSelect            |    173.1085 μs |    121.4889 μs |     6.6592 μs |    175.5330 μs | 1.2207 |      - |       16193 B |
| InsertBatch10                     |    127.7973 μs |     89.5091 μs |     4.9063 μs |    130.3285 μs | 0.7324 |      - |        9367 B |
| BatchInsert10                     |     85.7154 μs |      8.1791 μs |     0.4483 μs |     85.5882 μs | 0.7324 |      - |        9765 B |
| BatchInsert100                    |    285.6556 μs |  2,094.0127 μs |   114.7799 μs |    223.9370 μs | 1.9531 |      - |       27056 B |
| BatchMixedReadWrite               |     96.6585 μs |    384.2636 μs |    21.0628 μs |     84.9382 μs | 0.6104 |      - |        9128 B |
| BatchScalar                       |     65.0340 μs |     59.7630 μs |     3.2758 μs |     64.8674 μs | 0.7324 |      - |        9248 B |
| BatchNonQuery                     |    106.1587 μs |    284.5492 μs |    15.5971 μs |    102.5087 μs | 0.7324 |      - |        9656 B |
| BatchReaderMultiResult            |    101.8019 μs |     81.4453 μs |     4.4643 μs |    102.2188 μs | 0.2441 |      - |        4664 B |
| BatchTransactionControl           |    125.5207 μs |  1,235.9395 μs |    67.7460 μs |     87.6926 μs | 0.6104 |      - |        7736 B |
| ParseMultiStatementBatch          |      0.6780 μs |      0.0922 μs |     0.0051 μs |      0.6780 μs | 0.1974 |      - |        2488 B |
| RowCountInBatch                   |     87.5465 μs |    367.1700 μs |    20.1258 μs |     76.2097 μs | 0.2441 |      - |        3888 B |
| RowCountAfterInsert               |     61.5232 μs |     63.4339 μs |     3.4770 μs |     63.3900 μs | 0.1221 |      - |        2536 B |
| RowCountAfterUpdate               |     93.9327 μs |    203.8455 μs |    11.1735 μs |     91.8389 μs | 0.2441 |      - |        3160 B |
| RowCountAfterSelect               |     79.7043 μs |    105.7409 μs |     5.7960 μs |     77.0915 μs | 0.2441 |      - |        3848 B |
| ConnectionOpen                    |      9.9817 μs |     16.2369 μs |     0.8900 μs |      9.6963 μs | 0.0305 |      - |         496 B |
| CreateSchema                      |    181.8023 μs |  1,400.6932 μs |    76.7767 μs |    175.9743 μs | 0.2441 |      - |        3357 B |
| InsertSingle                      |     68.9957 μs |     10.6363 μs |     0.5830 μs |     68.7332 μs | 0.2441 |      - |        3263 B |
| InsertBatch100                    |    813.5264 μs |  5,789.4407 μs |   317.3388 μs |    680.7195 μs | 5.3711 |      - |       70569 B |
| InsertBatch100Parallel            | 21,814.4089 μs | 43,262.5233 μs | 2,371.3649 μs | 20,739.8734 μs |      - |      - |      148781 B |
| SelectByPk                        |     70.8149 μs |      6.5242 μs |     0.3576 μs |     70.8679 μs | 0.2441 |      - |        3302 B |
| SelectJoin                        |    162.4009 μs |    397.3079 μs |    21.7778 μs |    158.2261 μs | 0.4883 |      - |        6197 B |
| UpdateByPk                        |     75.1718 μs |     46.9211 μs |     2.5719 μs |     75.7110 μs | 0.2441 |      - |        3934 B |
| DeleteByPk                        |     99.4361 μs |    134.1531 μs |     7.3534 μs |     99.0550 μs | 0.3052 |      - |        4456 B |
| ExecutionPlan                     |     64.5873 μs |     87.1912 μs |     4.7792 μs |     64.0969 μs | 0.2441 |      - |        3313 B |
| ExecutionPlanSelect               |    177.5520 μs |  1,429.9347 μs |    78.3795 μs |    156.3203 μs | 0.2441 |      - |        3313 B |
| ExecutionPlanJoin                 |    145.2971 μs |     49.4398 μs |     2.7100 μs |    144.6974 μs | 0.3662 |      - |        5585 B |
| ExecutionPlanDml                  |     52.4460 μs |     97.0827 μs |     5.3214 μs |     53.7658 μs | 0.1221 |      - |        2536 B |
| DebugTraceSelect                  |     80.0704 μs |     76.6699 μs |     4.2025 μs |     80.5208 μs | 0.2441 |      - |        3425 B |
| DebugTraceBatch                   |     83.4893 μs |     59.0464 μs |     3.2365 μs |     84.6877 μs | 0.2441 |      - |        3657 B |
| DebugTraceJson                    |      0.5396 μs |      0.1847 μs |     0.0101 μs |      0.5339 μs | 0.0362 |      - |         464 B |
| LastExecutionPlansHistory         |     81.6425 μs |     62.1202 μs |     3.4050 μs |     83.5131 μs | 0.2441 |      - |        4049 B |
| StringAggregateOrdered            |    138.2205 μs |  1,158.0191 μs |    63.4749 μs |    103.8633 μs | 0.3662 |      - |        4696 B |
| StringAggregateDistinct           |     75.7625 μs |     56.9901 μs |     3.1238 μs |     74.2818 μs | 0.3662 |      - |        4687 B |
| StringAggregateCustomSeparator    |     80.8134 μs |     35.3303 μs |     1.9366 μs |     80.1206 μs | 0.2441 |      - |        4047 B |
| StringAggregateLargeGroup         |    357.8502 μs |    345.0151 μs |    18.9114 μs |    359.3870 μs | 2.9297 |      - |       37506 B |
| ParseStringAggregateWithinGroup   |      0.5287 μs |      0.4495 μs |     0.0246 μs |      0.5324 μs | 0.0906 |      - |        1144 B |
| Upsert                            |     88.0835 μs |     61.6656 μs |     3.3801 μs |     86.5850 μs | 0.2441 |      - |        4095 B |
| StringAggregate                   |    157.3237 μs |  1,058.6543 μs |    58.0284 μs |    130.7079 μs | 0.2441 |      - |        4590 B |
| DateScalar                        |     16.2170 μs |      4.0666 μs |     0.2229 μs |     16.2179 μs | 0.0916 |      - |        1208 B |
| JsonScalarRead                    |     15.9631 μs |     10.1724 μs |     0.5576 μs |     15.8523 μs | 0.0916 |      - |        1320 B |
| JsonPathRead                      |     30.1435 μs |    209.0365 μs |    11.4580 μs |     33.2659 μs | 0.0916 |      - |        1360 B |
| ParseJsonExtract                  |      0.2884 μs |      0.0871 μs |     0.0048 μs |      0.2894 μs | 0.0634 |      - |         800 B |
| JsonInsertCast                    |     30.0867 μs |    283.5996 μs |    15.5450 μs |     21.4098 μs | 0.0916 |      - |        1320 B |
| TempTableCreateAndUse             |     78.3400 μs |    372.6173 μs |    20.4244 μs |     82.5445 μs | 0.1831 |      - |        2723 B |
| TempTableCrossConnectionIsolation |    126.8784 μs |    324.3676 μs |    17.7797 μs |    132.6988 μs | 0.3662 | 0.1221 |        4632 B |
| ResetVolatileData                 |     17.4483 μs |     26.3230 μs |     1.4429 μs |     17.9225 μs | 0.0305 |      - |         496 B |
| ResetAllVolatileData              |     19.8030 μs |     23.3440 μs |     1.2796 μs |     19.4643 μs | 0.0305 |      - |         496 B |
| ConnectionReopenAfterClose        |     34.6409 μs |     26.3907 μs |     1.4466 μs |     34.3140 μs | 0.0610 |      - |         800 B |
| FluentSchemaBuild                 |      0.0623 μs |      0.0899 μs |     0.0049 μs |      0.0635 μs | 0.0172 |      - |         216 B |
| FluentSeed100                     |      5.2015 μs |      5.2593 μs |     0.2883 μs |      5.1130 μs | 0.6332 | 0.0153 |        8040 B |
| FluentSeed1000                    |     52.3348 μs |     17.2337 μs |     0.9446 μs |     52.4354 μs | 6.3477 | 1.2207 |       80040 B |
| FluentScenarioCompose             |      1.2296 μs |      0.3088 μs |     0.0169 μs |      1.2227 μs | 0.1049 |      - |        1320 B |
| SchemaSnapshotExport              |     18.3723 μs |     15.0340 μs |     0.8241 μs |     18.0779 μs | 0.0305 |      - |         528 B |
| SchemaSnapshotToJson              |     17.0379 μs |     14.9978 μs |     0.8221 μs |     16.9173 μs | 0.0458 |      - |         640 B |
| SchemaSnapshotLoadJson            |      1.1814 μs |      1.3288 μs |     0.0728 μs |      1.1907 μs | 0.0305 |      - |         400 B |
| SchemaSnapshotApply               |     19.9514 μs |      7.6554 μs |     0.4196 μs |     19.7719 μs | 0.2441 |      - |        3305 B |
| SchemaSnapshotRoundTrip           |     17.7889 μs |     12.0883 μs |     0.6626 μs |     17.4597 μs | 0.0610 |      - |         953 B |
| SchemaSnapshotCompare             |     13.9711 μs |      1.8224 μs |     0.0999 μs |     13.9580 μs | 0.0610 |      - |         873 B |
| TemporalCurrentTimestamp          |     25.2231 μs |    150.3218 μs |     8.2396 μs |     22.4910 μs | 0.0916 |      - |        1208 B |
| TemporalDateAdd                   |     14.6816 μs |     15.8085 μs |     0.8665 μs |     14.2224 μs | 0.0916 |      - |        1232 B |
| TemporalNowWhere                  |    107.1833 μs |  1,088.9078 μs |    59.6867 μs |     73.8463 μs | 0.2441 |      - |        3376 B |
| TemporalNowOrderBy                |     97.1416 μs |    481.7695 μs |    26.4074 μs |     81.9772 μs | 0.2441 |      - |        4008 B |
| SavepointCreate                   |     24.9342 μs |     29.5058 μs |     1.6173 μs |     24.7249 μs | 0.4578 | 0.0916 |        5768 B |
| RollbackToSavepoint               |    134.6389 μs |    476.3196 μs |    26.1087 μs |    133.3611 μs | 0.7324 |      - |        9680 B |
| ReleaseSavepoint                  |     22.2637 μs |    121.2836 μs |     6.6480 μs |     18.4968 μs | 0.4883 | 0.0916 |        6302 B |
| NestedSavepointFlow               |    111.3940 μs |    567.1169 μs |    31.0856 μs |     94.5501 μs | 0.8545 |      - |       11495 B |
| TempTableRollback                 |     90.6321 μs |    355.3660 μs |    19.4788 μs |     88.2783 μs | 0.6104 |      - |        8584 B |
| TransactionCommit                 |     66.3786 μs |    156.3351 μs |     8.5693 μs |     64.9816 μs | 0.6104 |      - |        7856 B |
| TransactionRollback               |     88.5761 μs |    109.8236 μs |     6.0198 μs |     86.6411 μs | 0.6104 |      - |        7855 B |
