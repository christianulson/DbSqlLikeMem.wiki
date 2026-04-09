```

BenchmarkDotNet v0.15.8, Windows 11 (10.0.26200.8117/25H2/2025Update/HudsonValley2)
Intel Core Ultra 9 285H 2.90GHz, 1 CPU, 16 logical and 16 physical cores
.NET SDK 10.0.201
  [Host] : .NET 8.0.25 (8.0.25, 8.0.2526.11203), X64 RyuJIT x86-64-v3

Job=InProcess-PreProvisioned  Toolchain=InProcessNoEmitToolchain  IterationCount=3  
LaunchCount=1  RunStrategy=Throughput  WarmupCount=1  

```
| Method                            | Mean [μs]     | Error [μs]    | StdDev [μs] | Gen0     | Gen1     | Gen2   | Allocated [B] |
|---------------------------------- |--------------:|--------------:|------------:|---------:|---------:|-------:|--------------:|
| CteSimple                         |    94.1528 μs |    44.3112 μs |   2.4288 μs |   4.5166 |   1.0986 | 0.1221 |       61688 B |
| WindowRowNumber                   |   113.2521 μs |   103.4520 μs |   5.6706 μs |   5.3711 |   0.9766 | 0.1221 |       72504 B |
| WindowLag                         |    83.6126 μs |    32.1624 μs |   1.7629 μs |   5.2490 |   0.9766 | 0.1221 |       70872 B |
| WindowLead                        |   106.2170 μs |   163.4729 μs |   8.9605 μs |   5.6152 |   0.9766 |      - |       76256 B |
| WindowRankDenseRank               |   158.6861 μs |    99.5637 μs |   5.4574 μs |  10.2539 |   0.4883 |      - |      130227 B |
| WindowFirstLastValue              |   173.3877 μs |    71.1579 μs |   3.9004 μs |  10.2539 |   0.4883 |      - |      130661 B |
| WindowNtile                       |   111.7174 μs |    51.0413 μs |   2.7977 μs |   7.5684 |   0.2441 |      - |       95050 B |
| WindowPercentRankCumeDist         |   222.0456 μs |   195.4977 μs |  10.7159 μs |  11.9629 |   0.7324 |      - |      151923 B |
| WindowNthValue                    |   107.7120 μs |    32.7540 μs |   1.7954 μs |   8.1787 |   0.3662 |      - |      102714 B |
| SelectExistsPredicate             |    79.4040 μs |    48.8067 μs |   2.6753 μs |   8.0566 |   1.3428 | 0.1221 |      105400 B |
| SelectNotExistsPredicate          |    78.4558 μs |    47.7565 μs |   2.6177 μs |   8.1787 |   1.3428 | 0.1221 |      106889 B |
| SelectLeftJoinAntiJoin            |   139.4633 μs |    14.0021 μs |   0.7675 μs |  13.1836 |   1.4648 | 0.2441 |      180184 B |
| SelectCorrelatedCount             |   100.0244 μs |    66.1571 μs |   3.6263 μs |   8.9111 |   1.2207 | 0.1221 |      114042 B |
| SelectScalarCaseMatrix            |   222.1031 μs |   196.2530 μs |  10.7573 μs |  19.5313 |   1.2207 |      - |      246906 B |
| GroupByHaving                     |   144.2088 μs |   112.9573 μs |   6.1916 μs |  14.4043 |   0.9766 |      - |      186713 B |
| UnionAllProjection                |    75.0448 μs |     5.7551 μs |   0.3155 μs |   4.3945 |   0.9766 |      - |       59000 B |
| UnionDistinctProjection           |   145.6869 μs |    78.1571 μs |   4.2841 μs |   8.0566 |   1.7090 |      - |      109792 B |
| DistinctProjection                |    59.1250 μs |    37.4954 μs |   2.0552 μs |   4.2114 |   0.9155 | 0.0610 |       57312 B |
| MultiJoinAggregate                |   157.8352 μs |    52.1803 μs |   2.8602 μs |  13.9160 |   1.4648 |      - |      190328 B |
| SelectScalarSubquery              |    32.1568 μs |    27.2228 μs |   1.4922 μs |   2.8381 |   0.7629 | 0.0610 |       44088 B |
| SelectInSubquery                  |   103.8396 μs |     9.0944 μs |   0.4985 μs |   8.9111 |   1.0986 |      - |      115308 B |
| SelectNotInSubquery               |   102.6450 μs |    29.6077 μs |   1.6229 μs |   9.0332 |   1.0986 |      - |      116644 B |
| SelectBetweenLikeOrderByMatrix    |    85.8307 μs |    32.7941 μs |   1.7976 μs |   5.8594 |   0.3662 |      - |       74178 B |
| CrossApplyProjection              |    58.4392 μs |     9.0227 μs |   0.4946 μs |   8.1787 |   1.4648 | 0.1221 |      105400 B |
| OuterApplyProjection              |     8.4645 μs |     3.7323 μs |   0.2046 μs |   0.7935 |        - |      - |       10040 B |
| PagedNameProjection               |    32.1782 μs |    25.5622 μs |   1.4012 μs |   4.6387 |   0.2441 |      - |       58201 B |
| ParseSimpleSelect                 |     0.1302 μs |     0.0168 μs |   0.0009 μs |   0.0286 |        - |      - |         360 B |
| ParseComplexJoin                  |     0.5145 μs |     0.1277 μs |   0.0070 μs |   0.1736 |        - |      - |        2184 B |
| ParseInsertReturning              |     0.2758 μs |     0.1437 μs |   0.0079 μs |   0.0825 |        - |      - |        1040 B |
| ParseOnConflictDoUpdate           |     0.4173 μs |     0.3369 μs |   0.0185 μs |   0.1287 |        - |      - |        1616 B |
| ParseAutoDialectTopLimitFetch     |     0.2372 μs |     0.2299 μs |   0.0126 μs |   0.0515 |        - |      - |         648 B |
| PivotCount                        |    55.8518 μs |    36.0270 μs |   1.9748 μs |   3.6621 |   0.7935 |      - |       53960 B |
| ReturningInsert                   |   108.1306 μs |    47.1553 μs |   2.5847 μs |   7.4463 |   0.2441 |      - |       94578 B |
| ReturningUpdate                   |   110.3193 μs |   144.6464 μs |   7.9286 μs |   9.6436 |   0.2441 |      - |      121312 B |
| MergeBasic                        |   104.0105 μs |    60.4951 μs |   3.3159 μs |   8.7891 |   0.2441 |      - |      111632 B |
| PartitionPruningSelect            |    83.3737 μs |    86.8034 μs |   4.7580 μs |   8.4229 |   1.0986 |      - |      111248 B |
| InsertBatch10                     |   427.9575 μs |   152.7105 μs |   8.3706 μs |  26.8555 |   8.7891 |      - |      399721 B |
| BatchInsert10                     |   236.4475 μs |    56.7700 μs |   3.1118 μs |  13.6719 |   0.7324 |      - |      174344 B |
| BatchInsert100                    | 2,302.4093 μs | 1,771.0623 μs |  97.0779 μs | 117.1875 |  23.4375 |      - |     1472759 B |
| BatchMixedReadWrite               |   166.0539 μs |    61.8766 μs |   3.3917 μs |  11.9629 |   0.2441 |      - |      150529 B |
| BatchScalar                       |   113.5043 μs |    25.6618 μs |   1.4066 μs |   9.0332 |   0.2441 |      - |      114280 B |
| BatchNonQuery                     |   169.0100 μs |    54.5745 μs |   2.9914 μs |  12.4512 |   0.2441 |      - |      157632 B |
| BatchReaderMultiResult            |   105.2978 μs |    15.6663 μs |   0.8587 μs |   9.0332 |   0.2441 |      - |      114280 B |
| BatchTransactionControl           |   115.2894 μs |    23.6460 μs |   1.2961 μs |  10.9863 |   0.2441 |      - |      138184 B |
| ParseMultiStatementBatch          |     0.5380 μs |     0.3444 μs |   0.0189 μs |   0.1974 |        - |      - |        2488 B |
| RowCountInBatch                   |    73.9723 μs |    44.3011 μs |   2.4283 μs |   5.9814 |        - |      - |       75680 B |
| ConnectionOpen                    |    25.9614 μs |    20.5601 μs |   1.1270 μs |   7.3242 |   1.2207 |      - |       92123 B |
| CreateSchema                      |    35.0845 μs |    21.8548 μs |   1.1979 μs |   3.7231 |   0.0610 |      - |       47040 B |
| InsertSingle                      |    49.3509 μs |    26.7162 μs |   1.4644 μs |   3.0518 |   0.7935 |      - |       47986 B |
| InsertCustomStartId               |   273.2786 μs |   192.6675 μs |  10.5608 μs |  23.4375 |   0.9766 |      - |      297289 B |
| InsertBatch100                    | 4,180.3810 μs | 1,199.3165 μs |  65.7386 μs | 265.6250 |  85.9375 |      - |     3899670 B |
| InsertBatch100Parallel            | 6,744.7250 μs | 2,131.5145 μs | 116.8355 μs | 671.8750 | 484.3750 |      - |    13075986 B |
| SelectByPk                        |    29.8615 μs |     6.1562 μs |   0.3374 μs |   2.5330 |   0.4272 |      - |       38816 B |
| SelectJoin                        |    76.1115 μs |    49.1076 μs |   2.6918 μs |   5.9814 |   1.4648 |      - |       97435 B |
| UpdateByPk                        |   106.3661 μs |    37.3229 μs |   2.0458 μs |   9.6436 |   0.2441 |      - |      121312 B |
| DeleteByPk                        |    69.0417 μs |    25.2485 μs |   1.3840 μs |   6.1035 |   0.1221 |      - |       77472 B |
| ParameterProjection               |   122.7014 μs |    40.9950 μs |   2.2471 μs |  12.3291 |   0.6104 |      - |      155886 B |
| ParameterInsertSingle             |    19.8268 μs |    11.1459 μs |   0.6109 μs |   1.4038 |   0.3662 |      - |       22280 B |
| StoredProcedureCall               |     4.8906 μs |     1.0576 μs |   0.0580 μs |   0.2518 |        - |      - |        3208 B |
| RowCountAfterInsert               |    40.1084 μs |    11.9699 μs |   0.6561 μs |   2.6245 |   0.7935 |      - |       38954 B |
| RowCountAfterUpdate               |    76.4864 μs |    29.2833 μs |   1.6051 μs |   6.5918 |   0.1221 |      - |       82712 B |
| RowCountAfterSelect               |    14.1864 μs |     1.8695 μs |   0.1025 μs |   2.8076 |   0.1373 |      - |       35281 B |
| ExecutionPlan                     |    29.8055 μs |     6.4981 μs |   0.3562 μs |   2.5635 |   0.4272 |      - |       38840 B |
| ExecutionPlanSelect               |    33.8754 μs |    29.1362 μs |   1.5971 μs |   2.5635 |   0.4272 |      - |       38840 B |
| ExecutionPlanJoin                 |    63.2037 μs |    29.0443 μs |   1.5920 μs |   5.7373 |   1.0986 |      - |       75451 B |
| ExecutionPlanDml                  |    40.7075 μs |    18.4043 μs |   1.0088 μs |   2.6245 |   0.8545 |      - |       38922 B |
| DebugTraceSelect                  |    30.1469 μs |    16.3100 μs |   0.8940 μs |   2.5635 |   0.4272 |      - |       38968 B |
| DebugTraceBatch                   |    79.3427 μs |     5.7019 μs |   0.3125 μs |   5.3711 |   1.7090 |      - |       78734 B |
| DebugTraceJson                    |     0.3048 μs |     0.1273 μs |   0.0070 μs |   0.0367 |        - |      - |         464 B |
| LastExecutionPlansHistory         |    38.4618 μs |     6.8058 μs |   0.3731 μs |   3.2349 |   0.8545 |      - |       47872 B |
| Upsert                            |   103.8316 μs |     8.6071 μs |   0.4718 μs |   8.7891 |   0.2441 |      - |      111632 B |
| StringAggregate                   |    52.5517 μs |    17.0963 μs |   0.9371 μs |   3.4790 |   0.7935 |      - |       51304 B |
| DateScalar                        |     3.4060 μs |     0.3504 μs |   0.0192 μs |   0.5341 |        - |      - |        6728 B |
| StringAggregateOrdered            |    77.7509 μs |    15.9624 μs |   0.8750 μs |   4.8828 |   0.9766 |      - |       64088 B |
| StringAggregateDistinct           |    91.0776 μs |    57.6174 μs |   3.1582 μs |   5.6152 |   0.9766 |      - |       75456 B |
| StringAggregateCustomSeparator    |    76.2409 μs |    61.3290 μs |   3.3616 μs |   4.3945 |   0.9766 |      - |       60112 B |
| StringAggregateLargeGroup         |   281.4710 μs |    94.6639 μs |   5.1888 μs |  14.6484 |   1.4648 |      - |      189273 B |
| ParseStringAggregateWithinGroup   |     0.3124 μs |     0.1500 μs |   0.0082 μs |   0.0911 |        - |      - |        1144 B |
| JsonScalarRead                    |    32.8505 μs |    11.2080 μs |   0.6143 μs |   2.5024 |   0.4272 |      - |       37560 B |
| JsonPathRead                      |    33.5222 μs |     4.7129 μs |   0.2583 μs |   2.4414 |   0.4883 |      - |       38560 B |
| ParseJsonExtract                  |     0.2191 μs |     0.1734 μs |   0.0095 μs |   0.0637 |        - |      - |         800 B |
| JsonInsertCast                    |    33.3419 μs |    17.8189 μs |   0.9767 μs |   2.4414 |   0.4883 |      - |       38232 B |
| CreateTableWithFK                 |    77.7106 μs |    15.1341 μs |   0.8295 μs |   8.6670 |   0.2441 |      - |      109056 B |
| CreateTableWithFKInsert           |   239.5720 μs |    77.3790 μs |   4.2414 μs |  20.7520 |   1.7090 |      - |      262997 B |
| DropTable                         |    37.5715 μs |    14.3268 μs |   0.7853 μs |   4.0894 |   0.0610 |      - |       51504 B |
| TempTableCreateAndUse             |   324.2836 μs |   174.8570 μs |   9.5845 μs |  24.4141 |  12.2070 |      - |      311676 B |
| TempTableCrossConnectionIsolation |   251.6301 μs |   357.4706 μs |  19.5942 μs |  23.6816 |        - |      - |      298569 B |
| ResetVolatileData                 |    25.9407 μs |     5.5967 μs |   0.3068 μs |   7.3242 |   1.2207 |      - |       92204 B |
| ResetAllVolatileData              |    27.9463 μs |    11.9560 μs |   0.6554 μs |   7.3242 |   1.1902 |      - |       92283 B |
| ConnectionReopenAfterClose        |    24.7933 μs |    21.2432 μs |   1.1644 μs |   7.3242 |   1.2207 |      - |       92252 B |
| FluentSchemaBuild                 |     0.0331 μs |     0.0750 μs |   0.0041 μs |   0.0172 |        - |      - |         216 B |
| FluentSeed100                     |     3.1949 μs |     0.6552 μs |   0.0359 μs |   0.6371 |   0.0153 |      - |        8040 B |
| FluentSeed1000                    |    35.4466 μs |    26.9167 μs |   1.4754 μs |   6.3477 |   1.1597 |      - |       80040 B |
| FluentScenarioCompose             |     0.8494 μs |     1.8904 μs |   0.1036 μs |   0.1049 |        - |      - |        1320 B |
| SchemaSnapshotExport              |     0.4953 μs |     0.2219 μs |   0.0122 μs |   0.1287 |        - |      - |        1624 B |
| SchemaSnapshotToJson              |     0.1505 μs |     0.0544 μs |   0.0030 μs |   0.0157 |        - |      - |         200 B |
| SchemaSnapshotLoadJson            |     0.2426 μs |     0.2735 μs |   0.0150 μs |   0.0324 |        - |      - |         408 B |
| SchemaSnapshotApply               |     0.5601 μs |     1.3695 μs |   0.0751 μs |   0.1287 |        - |      - |        1624 B |
| SchemaSnapshotRoundTrip           |     2.2499 μs |     1.6010 μs |   0.0878 μs |   0.2632 |        - |      - |        3304 B |
| SchemaSnapshotCompare             |     4.7630 μs |     7.6253 μs |   0.4180 μs |   0.5493 |        - |      - |        6904 B |
| TemporalCurrentTimestamp          |     3.7556 μs |     2.1675 μs |   0.1188 μs |   0.5341 |        - |      - |        6728 B |
| TemporalDateAdd                   |    26.6955 μs |    12.4300 μs |   0.6813 μs |   2.3193 |   0.3967 |      - |       35888 B |
| TemporalNowWhere                  |    11.4521 μs |     3.2652 μs |   0.1790 μs |   1.1444 |        - |      - |       14416 B |
| TemporalNowOrderBy                |    30.9727 μs |    45.4725 μs |   2.4925 μs |   2.8381 |   0.4883 |      - |       42296 B |
| TransactionCommit                 |    84.7824 μs |   133.8152 μs |   7.3349 μs |   6.2256 |   0.1221 |      - |       79248 B |
| TransactionRollback               |    45.3326 μs |    18.9772 μs |   1.0402 μs |   3.4790 |        - |      - |       43704 B |
| SavepointCreate                   |     1.3722 μs |     0.2055 μs |   0.0113 μs |   0.1926 |        - |      - |        2432 B |
| RollbackToSavepoint               |   127.8927 μs |   199.8134 μs |  10.9524 μs |   9.2773 |   0.1221 |      - |      117880 B |
| ReleaseSavepoint                  |     2.5245 μs |     3.7017 μs |   0.2029 μs |   0.3738 |        - |      - |        4720 B |
| NestedSavepointFlow               |   183.5277 μs |   186.3858 μs |  10.2164 μs |  15.1367 |   0.2441 |      - |      191929 B |
| TempTableRollback                 |   181.5337 μs |   219.9898 μs |  12.0584 μs |  17.3340 |   8.5449 |      - |      220152 B |
