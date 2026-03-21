```

BenchmarkDotNet v0.15.8, Windows 11 (10.0.26200.8037/25H2/2025Update/HudsonValley2)
Intel Core Ultra 9 285H 2.90GHz, 1 CPU, 16 logical and 16 physical cores
.NET SDK 10.0.201
  [Host] : .NET 8.0.25 (8.0.25, 8.0.2526.11203), X64 RyuJIT x86-64-v3

Job=InProcess-PreProvisioned  Toolchain=InProcessNoEmitToolchain  IterationCount=3  
LaunchCount=1  RunStrategy=Throughput  WarmupCount=1  

```
| Method                            | Mean [μs]         | Error [μs]        | StdDev [μs]     | Gen0   | Gen1   | Allocated [B] |
|---------------------------------- |------------------:|------------------:|----------------:|-------:|-------:|--------------:|
| CteSimple                         |   571,676.3000 μs | 2,946,967.1499 μs | 161,533.2142 μs |      - |      - |       47800 B |
| WindowRowNumber                   |   483,642.9667 μs |   207,608.1571 μs |  11,379.7037 μs |      - |      - |       53384 B |
| WindowLag                         |   483,805.2667 μs |   378,605.4059 μs |  20,752.6399 μs |      - |      - |       53360 B |
| SelectExistsPredicate             |   928,112.9333 μs |   832,550.2123 μs |  45,634.8866 μs |      - |      - |       65296 B |
| SelectCorrelatedCount             |   988,229.0333 μs | 1,191,704.9682 μs |  65,321.3708 μs |      - |      - |       64984 B |
| GroupByHaving                     |   981,596.3000 μs |   964,381.9848 μs |  52,861.0310 μs |      - |      - |       65792 B |
| UnionAllProjection                |   513,584.7667 μs | 1,986,717.9534 μs | 108,898.7153 μs |      - |      - |       51392 B |
| DistinctProjection                |   523,047.1000 μs | 3,456,591.8449 μs | 189,467.4635 μs |      - |      - |       51912 B |
| MultiJoinAggregate                |   971,071.0000 μs | 3,666,997.2359 μs | 201,000.4930 μs |      - |      - |       65552 B |
| SelectScalarSubquery              | 1,129,252.9000 μs | 6,210,122.9213 μs | 340,397.7938 μs |      - |      - |       64504 B |
| SelectInSubquery                  |   909,866.8333 μs |   407,020.6043 μs |  22,310.1728 μs |      - |      - |       65120 B |
| CrossApplyProjection              | 1,123,835.7667 μs | 3,245,226.3634 μs | 177,881.8082 μs |      - |      - |       65600 B |
| OuterApplyProjection              |   972,471.3667 μs | 1,255,414.9489 μs |  68,813.5298 μs |      - |      - |       65672 B |
| ParseSimpleSelect                 |         0.1364 μs |         0.0226 μs |       0.0012 μs | 0.0286 |      - |         360 B |
| ParseComplexJoin                  |         0.5053 μs |         0.4000 μs |       0.0219 μs | 0.1736 |      - |        2184 B |
| ParseInsertReturning              |         0.2733 μs |         0.1318 μs |       0.0072 μs | 0.0825 |      - |        1040 B |
| ParseOnConflictDoUpdate           |         0.4104 μs |         0.4053 μs |       0.0222 μs | 0.1287 |      - |        1616 B |
| ParseAutoDialectTopLimitFetch     |         0.2658 μs |         0.1394 μs |       0.0076 μs | 0.0515 |      - |         648 B |
| PivotCount                        |   437,754.0000 μs |   790,589.3954 μs |  43,334.8727 μs |      - |      - |       50792 B |
| ReturningInsert                   |   380,332.9000 μs |   729,471.2332 μs |  39,984.7799 μs |      - |      - |       48088 B |
| ReturningUpdate                   |   343,843.2667 μs |   350,946.7582 μs |  19,236.5761 μs |      - |      - |       50712 B |
| MergeBasic                        |   366,364.2667 μs | 1,620,794.1326 μs |  88,841.1959 μs |      - |      - |       51288 B |
| PartitionPruningSelect            |   392,661.6000 μs |   874,905.0617 μs |  47,956.4989 μs |      - |      - |       96176 B |
| InsertBatch10                     |   350,438.7000 μs |   323,433.7801 μs |  17,728.4969 μs |      - |      - |       70232 B |
| BatchInsert10                     |   315,279.2667 μs |   515,136.6980 μs |  28,236.3808 μs |      - |      - |       45556 B |
| BatchInsert100                    |   297,016.3000 μs |   147,473.9395 μs |   8,083.5443 μs |      - |      - |       70584 B |
| BatchMixedReadWrite               |   359,718.1500 μs |   375,447.5817 μs |  20,579.5489 μs |      - |      - |       48380 B |
| BatchScalar                       |   369,275.2333 μs |   709,892.4217 μs |  38,911.5992 μs |      - |      - |       69816 B |
| BatchNonQuery                     |   356,726.4667 μs |   421,191.2688 μs |  23,086.9148 μs |      - |      - |       49788 B |
| BatchReaderMultiResult            |   419,628.5667 μs |   666,093.7440 μs |  36,510.8459 μs |      - |      - |       69528 B |
| BatchTransactionControl           |   398,595.3667 μs |   190,943.2117 μs |  10,466.2418 μs |      - |      - |       30800 B |
| ParseMultiStatementBatch          |         0.5421 μs |         0.6583 μs |       0.0361 μs | 0.1974 |      - |        2488 B |
| RowCountInBatch                   |   477,415.7000 μs | 1,388,613.9213 μs |  76,114.6150 μs |      - |      - |       50560 B |
| ConnectionOpen                    |     7,258.6021 μs |    11,042.4678 μs |     605.2749 μs |      - |      - |       12044 B |
| CreateSchema                      |   813,629.9667 μs |   319,778.0107 μs |  17,528.1119 μs |      - |      - |       29008 B |
| InsertSingle                      |   411,881.4667 μs |   210,892.6252 μs |  11,559.7365 μs |      - |      - |       47544 B |
| InsertBatch100                    | 1,040,299.5333 μs |   591,554.2374 μs |  32,425.0840 μs |      - |      - |      304344 B |
| InsertBatch100Parallel            |   615,590.6333 μs |   469,590.5591 μs |  25,739.8432 μs |      - |      - |     1745144 B |
| SelectByPk                        |   354,338.5667 μs |    57,872.1804 μs |   3,172.1695 μs |      - |      - |       48056 B |
| SelectJoin                        |   730,588.8000 μs | 1,675,722.2638 μs |  91,851.9921 μs |      - |      - |       57736 B |
| UpdateByPk                        |   347,670.5667 μs |   200,348.7728 μs |  10,981.7923 μs |      - |      - |       50216 B |
| DeleteByPk                        |   352,580.5333 μs |   118,526.6818 μs |   6,496.8474 μs |      - |      - |       52936 B |
| RowCountAfterInsert               |   483,031.3333 μs | 3,460,050.8256 μs | 189,657.0619 μs |      - |      - |       27624 B |
| RowCountAfterUpdate               |   349,675.3333 μs |   692,737.0413 μs |  37,971.2549 μs |      - |      - |       28816 B |
| RowCountAfterSelect               |   530,919.1000 μs | 1,861,254.0623 μs | 102,021.6161 μs |      - |      - |       51056 B |
| ExecutionPlan                     |   417,998.8000 μs |   687,150.2493 μs |  37,665.0240 μs |      - |      - |       50264 B |
| ExecutionPlanSelect               |   415,638.0000 μs |   628,142.8958 μs |  34,430.6318 μs |      - |      - |       50552 B |
| ExecutionPlanJoin                 |   897,981.9000 μs | 1,794,474.9085 μs |  98,361.2253 μs |      - |      - |       61840 B |
| ExecutionPlanDml                  |   402,329.0000 μs |   424,618.9204 μs |  23,274.7959 μs |      - |      - |       30376 B |
| DebugTraceSelect                  |   431,454.8667 μs |   605,091.2098 μs |  33,167.0911 μs |      - |      - |       54992 B |
| DebugTraceBatch                   |   463,905.4667 μs |    90,439.8509 μs |   4,957.3134 μs |      - |      - |       33352 B |
| DebugTraceJson                    |         0.3437 μs |         0.0640 μs |       0.0035 μs | 0.0367 |      - |         464 B |
| LastExecutionPlansHistory         |   414,883.2667 μs |   124,306.0654 μs |   6,813.6349 μs |      - |      - |       69888 B |
| Upsert                            |   542,718.7667 μs | 1,225,624.1561 μs |  67,180.5960 μs |      - |      - |       51624 B |
| StringAggregate                   |   382,090.1667 μs |   509,649.7302 μs |  27,935.6216 μs |      - |      - |       53416 B |
| DateScalar                        |    11,794.2362 μs |    15,218.3087 μs |     834.1669 μs |      - |      - |       31428 B |
| StringAggregateOrdered            |   336,760.0000 μs |   377,197.5638 μs |  20,675.4714 μs |      - |      - |       53208 B |
| StringAggregateDistinct           |   340,893.8000 μs |    80,155.6756 μs |   4,393.6031 μs |      - |      - |       48420 B |
| StringAggregateCustomSeparator    |   344,120.1333 μs |   482,351.6590 μs |  26,439.3222 μs |      - |      - |       50696 B |
| StringAggregateLargeGroup         |   532,589.2667 μs |   689,244.6713 μs |  37,779.8263 μs |      - |      - |      174128 B |
| ParseStringAggregateWithinGroup   |         0.3675 μs |         0.1779 μs |       0.0098 μs | 0.0911 |      - |        1144 B |
| SequenceNextValue                 |    28,959.7344 μs |    11,517.5715 μs |     631.3170 μs |      - |      - |       35614 B |
| JsonScalarRead                    |    10,245.1052 μs |    14,525.5983 μs |     796.1971 μs |      - |      - |       31660 B |
| JsonPathRead                      |    10,123.1260 μs |     5,172.0829 μs |     283.4993 μs |      - |      - |       31724 B |
| ParseJsonExtract                  |         0.2349 μs |         0.1022 μs |       0.0056 μs | 0.0637 |      - |         800 B |
| JsonInsertCast                    |    10,422.5078 μs |    12,965.6718 μs |     710.6922 μs |      - |      - |       31540 B |
| TempTableCreateAndUse             |   249,851.4889 μs |   240,951.0969 μs |  13,207.3427 μs |      - |      - |       41099 B |
| TempTableCrossConnectionIsolation |   252,433.8333 μs |   162,734.9572 μs |   8,920.0522 μs |      - |      - |       54784 B |
| ResetVolatileData                 |     7,480.8458 μs |     1,596.8860 μs |      87.5307 μs |      - |      - |       12104 B |
| ResetAllVolatileData              |     9,134.8398 μs |    17,320.9415 μs |     949.4193 μs |      - |      - |       12047 B |
| ConnectionReopenAfterClose        |    15,984.1333 μs |    15,436.0674 μs |     846.1029 μs |      - |      - |       13559 B |
| FluentSchemaBuild                 |         0.0267 μs |         0.0088 μs |       0.0005 μs | 0.0172 |      - |         216 B |
| FluentSeed100                     |         2.9296 μs |         2.4113 μs |       0.1322 μs | 0.6371 | 0.0153 |        8040 B |
| FluentSeed1000                    |        29.6064 μs |        17.9045 μs |       0.9814 μs | 6.3782 | 1.1902 |       80040 B |
| FluentScenarioCompose             |         0.7422 μs |         0.3662 μs |       0.0201 μs | 0.1049 |      - |        1320 B |
| SchemaSnapshotExport              |     6,121.7674 μs |     6,121.9094 μs |     335.5625 μs |      - |      - |       12019 B |
| SchemaSnapshotToJson              |     6,375.1594 μs |     4,616.3692 μs |     253.0388 μs |      - |      - |       12121 B |
| SchemaSnapshotLoadJson            |         0.1685 μs |         0.0454 μs |       0.0025 μs | 0.0293 |      - |         368 B |
| SchemaSnapshotApply               |     7,118.1333 μs |     2,898.0538 μs |     158.8521 μs |      - |      - |       16067 B |
| SchemaSnapshotRoundTrip           |     6,228.9664 μs |     4,371.1206 μs |     239.5959 μs |      - |      - |       12445 B |
| SchemaSnapshotCompare             |     6,008.9677 μs |     1,087.2539 μs |      59.5961 μs |      - |      - |       12353 B |
| TemporalCurrentTimestamp          |     7,747.6367 μs |     3,803.9006 μs |     208.5046 μs |      - |      - |       31303 B |
| TemporalDateAdd                   |     8,249.7203 μs |     2,181.9683 μs |     119.6010 μs |      - |      - |       31383 B |
| TemporalNowWhere                  |   304,150.0667 μs |   275,527.2345 μs |  15,102.5775 μs |      - |      - |       39968 B |
| TemporalNowOrderBy                |   306,162.5833 μs |   139,251.5856 μs |   7,632.8493 μs |      - |      - |       42816 B |
| TransactionCommit                 |   299,291.1833 μs |   161,749.9270 μs |   8,866.0593 μs |      - |      - |       40000 B |
| TransactionRollback               |   351,977.2667 μs |   570,577.2822 μs |  31,275.2663 μs |      - |      - |       40168 B |
| SavepointCreate                   |     8,488.9198 μs |    11,790.7208 μs |     646.2892 μs |      - |      - |       14813 B |
| RollbackToSavepoint               |   333,229.4333 μs |   150,833.8434 μs |   8,267.7120 μs |      - |      - |       47320 B |
| ReleaseSavepoint                  |     9,911.0984 μs |    11,660.9570 μs |     639.1764 μs |      - |      - |       17128 B |
| NestedSavepointFlow               |   350,453.7333 μs |   227,041.4257 μs |  12,444.9067 μs |      - |      - |       54688 B |
| TempTableRollback                 |   344,403.0833 μs |   167,390.2682 μs |   9,175.2255 μs |      - |      - |       27420 B |
