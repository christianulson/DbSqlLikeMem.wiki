```

BenchmarkDotNet v0.15.8, Windows 11 (10.0.26200.8037/25H2/2025Update/HudsonValley2)
Intel Core Ultra 9 285H 2.90GHz, 1 CPU, 16 logical and 16 physical cores
.NET SDK 10.0.201
  [Host] : .NET 8.0.25 (8.0.25, 8.0.2526.11203), X64 RyuJIT x86-64-v3

Job=InProcess-PreProvisioned  Toolchain=InProcessNoEmitToolchain  IterationCount=3  
LaunchCount=1  RunStrategy=Throughput  WarmupCount=1  

```
| Method                            | Mean [μs]     | Error [μs]    | StdDev [μs] | Gen0     | Gen1     | Allocated [B] |
|---------------------------------- |--------------:|--------------:|------------:|---------:|---------:|--------------:|
| CteSimple                         |   764.4704 μs | 1,109.7793 μs |  60.8308 μs |   7.8125 |   3.9063 |      107404 B |
| WindowRowNumber                   |   206.9587 μs |   131.4264 μs |   7.2039 μs |  12.9395 |   6.3477 |      165325 B |
| WindowLag                         |   227.7913 μs |   119.1531 μs |   6.5312 μs |  12.9395 |   6.3477 |      163447 B |
| SelectExistsPredicate             |   411.6027 μs |   198.5884 μs |  10.8853 μs |  22.9492 |  12.2070 |      290833 B |
| SelectCorrelatedCount             |   502.2070 μs |   503.3973 μs |  27.5929 μs |  23.4375 |  12.6953 |      297254 B |
| GroupByHaving                     |   381.5290 μs |   723.7597 μs |  39.6717 μs |  21.4844 |  10.7422 |      272444 B |
| UnionAllProjection                |   297.3006 μs |   713.4480 μs |  39.1065 μs |  11.7188 |   5.8594 |      151271 B |
| DistinctProjection                |   156.0122 μs |    98.8659 μs |   5.4192 μs |  11.4746 |   5.6152 |      145012 B |
| MultiJoinAggregate                |   337.4081 μs |   543.8557 μs |  29.8106 μs |  19.5313 |   9.7656 |      248101 B |
| SelectScalarSubquery              |   282.7416 μs |   310.2644 μs |  17.0066 μs |  19.5313 |   7.3242 |      249126 B |
| SelectInSubquery                  |   397.6717 μs |   228.9825 μs |  12.5513 μs |  20.9961 |   5.8594 |      265769 B |
| CrossApplyProjection              | 1,594.7009 μs | 1,353.6183 μs |  74.1964 μs |  15.6250 |   7.8125 |      218898 B |
| OuterApplyProjection              | 1,577.9201 μs | 1,873.9427 μs | 102.7171 μs |  15.6250 |   7.8125 |      218979 B |
| ParseSimpleSelect                 |     0.2106 μs |     0.3213 μs |   0.0176 μs |   0.0286 |        - |         360 B |
| ParseComplexJoin                  |     0.9294 μs |     0.7306 μs |   0.0400 μs |   0.1736 |        - |        2184 B |
| ParseInsertReturning              |     0.5153 μs |     0.1757 μs |   0.0096 μs |   0.0820 |        - |        1040 B |
| ParseOnConflictDoUpdate           |     0.6424 μs |     0.3534 μs |   0.0194 μs |   0.1287 |        - |        1616 B |
| ParseAutoDialectTopLimitFetch     |     0.4069 μs |     0.3699 μs |   0.0203 μs |   0.0515 |        - |         648 B |
| PivotCount                        |   197.6240 μs |   156.9981 μs |   8.6056 μs |  12.6953 |   6.3477 |      161879 B |
| ReturningInsert                   |    83.1400 μs |    35.2423 μs |   1.9317 μs |   6.2256 |   3.0518 |       79227 B |
| ReturningUpdate                   |   897.1736 μs |   917.1867 μs |  50.2741 μs |   7.8125 |   3.9063 |      130665 B |
| MergeBasic                        | 1,127.2596 μs | 1,116.2914 μs |  61.1877 μs |  15.6250 |   7.8125 |      198563 B |
| PartitionPruningSelect            |   631.2762 μs |   326.9297 μs |  17.9201 μs |  41.9922 |  20.5078 |      534638 B |
| InsertBatch10                     |   386.7314 μs |   691.3054 μs |  37.8928 μs |  21.9727 |  10.7422 |      276964 B |
| BatchInsert10                     |   183.3071 μs |    47.3225 μs |   2.5939 μs |   7.5684 |   7.3242 |      159756 B |
| BatchInsert100                    | 1,497.3046 μs | 3,822.2870 μs | 209.5124 μs |  19.5313 |   5.8594 |      937654 B |
| BatchMixedReadWrite               | 1,020.9273 μs | 2,645.1066 μs | 144.9872 μs |  11.7188 |   3.9063 |      155491 B |
| BatchScalar                       |   959.9966 μs | 4,369.9756 μs | 239.5331 μs |   7.8125 |        - |      142245 B |
| BatchNonQuery                     |   250.2199 μs |   344.5908 μs |  18.8882 μs |  14.4043 |   7.0801 |      183407 B |
| BatchReaderMultiResult            |   142.9487 μs |   191.3543 μs |  10.4888 μs |  10.4980 |   5.1270 |      132494 B |
| BatchTransactionControl           |    65.0318 μs |    68.6520 μs |   3.7630 μs |   5.8594 |   2.9297 |       73624 B |
| ParseMultiStatementBatch          |     0.9887 μs |     1.1981 μs |   0.0657 μs |   0.1974 |        - |        2488 B |
| RowCountInBatch                   |    99.8044 μs |    89.5833 μs |   4.9104 μs |   7.9346 |   3.9063 |      100644 B |
| ConnectionOpen                    |     4.2030 μs |     1.8802 μs |   0.1031 μs |   1.3275 |   0.0610 |       16728 B |
| CreateSchema                      |    32.2674 μs |    35.4125 μs |   1.9411 μs |   3.2959 |   0.7935 |       41496 B |
| InsertSingle                      |    81.2836 μs |    67.2873 μs |   3.6882 μs |   6.2256 |   3.0518 |       79220 B |
| InsertBatch100                    | 3,012.4324 μs | 1,548.9845 μs |  84.9051 μs | 179.6875 |  89.8438 |     2255550 B |
| InsertBatch100Parallel            | 5,535.2440 μs | 6,343.7276 μs | 347.7211 μs | 257.8125 | 203.1250 |     3983172 B |
| SelectByPk                        |   675.7138 μs | 1,998.7357 μs | 109.5574 μs |   3.9063 |        - |       88377 B |
| SelectJoin                        | 1,088.1008 μs |   138.9399 μs |   7.6158 μs |   7.8125 |        - |      177563 B |
| UpdateByPk                        | 1,207.1177 μs |   452.0171 μs |  24.7766 μs |   9.7656 |   4.8828 |      130627 B |
| DeleteByPk                        |   172.7170 μs |   242.9977 μs |  13.3195 μs |  10.7422 |   5.3711 |      135734 B |
| RowCountAfterInsert               |    54.4722 μs |    33.3216 μs |   1.8265 μs |   3.9673 |   1.9531 |       50190 B |
| RowCountAfterUpdate               |   105.0757 μs |    61.1674 μs |   3.3528 μs |   7.3242 |   3.6621 |       92433 B |
| RowCountAfterSelect               |    93.0182 μs |    62.1637 μs |   3.4074 μs |   7.8125 |   3.9063 |       98482 B |
| ExecutionPlan                     |    78.3942 μs |     3.4864 μs |   0.1911 μs |   6.4697 |   3.1738 |       82135 B |
| ExecutionPlanSelect               |    73.8211 μs |    28.2038 μs |   1.5459 μs |   6.4697 |   3.1738 |       82131 B |
| ExecutionPlanJoin                 |   150.5828 μs |    21.4593 μs |   1.1763 μs |  10.4980 |   5.1270 |      133223 B |
| ExecutionPlanDml                  |    48.2174 μs |    34.3595 μs |   1.8834 μs |   3.9673 |   1.9531 |       50206 B |
| DebugTraceSelect                  |    72.5921 μs |     7.5372 μs |   0.4131 μs |   6.4697 |   3.1738 |       82250 B |
| DebugTraceBatch                   |    70.8091 μs |    42.4247 μs |   2.3254 μs |   5.6152 |   2.8076 |       71078 B |
| DebugTraceJson                    |     0.5002 μs |     0.1284 μs |   0.0070 μs |   0.0362 |        - |         464 B |
| LastExecutionPlansHistory         |   112.0764 μs |    79.4622 μs |   4.3556 μs |   8.7891 |   4.3945 |      111089 B |
| Upsert                            | 1,148.1490 μs | 1,542.1184 μs |  84.5287 μs |  15.6250 |   7.8125 |      198475 B |
| StringAggregate                   |   218.1616 μs |   112.6750 μs |   6.1761 μs |  14.1602 |   6.8359 |      179833 B |
| DateScalar                        |    27.8021 μs |    41.3988 μs |   2.2692 μs |   3.4180 |   0.2136 |       43090 B |
| StringAggregateOrdered            |   244.1876 μs |   519.7568 μs |  28.4896 μs |  14.1602 |   7.0801 |      179831 B |
| StringAggregateDistinct           |   262.5357 μs |   112.2001 μs |   6.1501 μs |  15.6250 |   7.8125 |      198905 B |
| StringAggregateCustomSeparator    |   174.5186 μs |   229.4635 μs |  12.5777 μs |  12.2070 |   6.1035 |      154942 B |
| StringAggregateLargeGroup         | 1,547.1337 μs | 1,051.6029 μs |  57.6419 μs | 101.5625 |  50.7813 |     1286078 B |
| ParseStringAggregateWithinGroup   |     0.4867 μs |     0.2135 μs |   0.0117 μs |   0.0911 |        - |        1144 B |
| SequenceNextValue                 |    55.6024 μs |    71.5147 μs |   3.9200 μs |   4.5166 |   2.2583 |       57282 B |
| JsonScalarRead                    |    32.1084 μs |    14.1213 μs |   0.7740 μs |   3.4485 |   0.2136 |       43538 B |
| JsonPathRead                      |    31.4603 μs |    26.7797 μs |   1.4679 μs |   3.4790 |   0.1831 |       44170 B |
| ParseJsonExtract                  |     0.3320 μs |     0.3391 μs |   0.0186 μs |   0.0634 |        - |         800 B |
| JsonInsertCast                    |    36.0995 μs |    51.4566 μs |   2.8205 μs |   3.4180 |   0.2441 |       43562 B |
| TempTableCreateAndUse             |    66.1722 μs |    27.5051 μs |   1.5076 μs |   5.2490 |   2.5635 |       67243 B |
| TempTableCrossConnectionIsolation |    35.8181 μs |    26.3343 μs |   1.4435 μs |   4.3945 |   2.1973 |       55598 B |
| ResetVolatileData                 |     4.4568 μs |     2.2957 μs |   0.1258 μs |   1.3275 |   0.0610 |       16729 B |
| ResetAllVolatileData              |     4.3172 μs |     9.0420 μs |   0.4956 μs |   1.3351 |   0.0610 |       16784 B |
| ConnectionReopenAfterClose        |     4.7486 μs |    12.8611 μs |   0.7050 μs |   1.3351 |   0.0610 |       16776 B |
| FluentSchemaBuild                 |     0.0408 μs |     0.0151 μs |   0.0008 μs |   0.0172 |        - |         216 B |
| FluentSeed100                     |     4.7157 μs |     2.6552 μs |   0.1455 μs |   0.6332 |   0.0153 |        8040 B |
| FluentSeed1000                    |    56.1038 μs |    21.9514 μs |   1.2032 μs |   6.3477 |   1.1597 |       80040 B |
| FluentScenarioCompose             |     1.2725 μs |     5.8543 μs |   0.3209 μs |   0.1049 |        - |        1320 B |
| SchemaSnapshotExport              |     5.6459 μs |     2.4139 μs |   0.1323 μs |   1.4496 |   0.0687 |       18264 B |
| SchemaSnapshotToJson              |     7.0326 μs |     3.5776 μs |   0.1961 μs |   1.4954 |   0.0610 |       18896 B |
| SchemaSnapshotLoadJson            |     1.2138 μs |     0.5308 μs |   0.0291 μs |   0.0305 |        - |         400 B |
| SchemaSnapshotApply               |     8.5539 μs |     1.0633 μs |   0.0583 μs |   1.6327 |   0.0763 |       20578 B |
| SchemaSnapshotRoundTrip           |     8.5764 μs |     4.6143 μs |   0.2529 μs |   1.5564 |   0.0763 |       19657 B |
| SchemaSnapshotCompare             |     9.2243 μs |     4.2353 μs |   0.2322 μs |   1.6785 |   0.0763 |       21088 B |
| TemporalCurrentTimestamp          |    24.9617 μs |    11.6337 μs |   0.6377 μs |   3.4180 |   0.2136 |       43090 B |
| TemporalDateAdd                   |    27.9794 μs |    37.6181 μs |   2.0620 μs |   3.4790 |   0.1831 |       44201 B |
| TemporalNowWhere                  |    90.7341 μs |    64.5935 μs |   3.5406 μs |   6.8359 |   3.4180 |       86538 B |
| TemporalNowOrderBy                |   156.6133 μs |    18.3909 μs |   1.0081 μs |  10.7422 |   5.3711 |      137158 B |
| TransactionCommit                 |    82.1745 μs |    50.1928 μs |   2.7512 μs |   6.4697 |   3.1738 |       81427 B |
| TransactionRollback               |    88.0846 μs |   227.9552 μs |  12.4950 μs |   6.3477 |   3.1738 |       79772 B |
| SavepointCreate                   |     6.0945 μs |     3.1157 μs |   0.1708 μs |   1.4725 |   0.0687 |       18554 B |
| RollbackToSavepoint               |   119.2449 μs |   110.9718 μs |   6.0827 μs |   8.4229 |   4.1504 |      105937 B |
| ReleaseSavepoint                  |     7.8438 μs |    11.1056 μs |   0.6087 μs |   1.5869 |   0.0763 |       19922 B |
| NestedSavepointFlow               |   127.4951 μs |    88.5750 μs |   4.8551 μs |  10.2539 |   5.1270 |      131327 B |
| TempTableRollback                 |    87.7733 μs |    31.2957 μs |   1.7154 μs |   6.9580 |   3.4180 |       88816 B |
