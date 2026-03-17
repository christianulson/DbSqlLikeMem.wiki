```

BenchmarkDotNet v0.15.8, Windows 11 (10.0.26200.8037/25H2/2025Update/HudsonValley2)
Intel Core Ultra 9 285H 2.90GHz, 1 CPU, 16 logical and 16 physical cores
.NET SDK 10.0.200
  [Host] : .NET 8.0.25 (8.0.25, 8.0.2526.11203), X64 RyuJIT x86-64-v3

Job=InProcess-PreProvisioned  Toolchain=InProcessNoEmitToolchain  IterationCount=3  
LaunchCount=1  RunStrategy=Throughput  WarmupCount=1  

```
| Method                            | Mean [μs]         | Error [μs]        | StdDev [μs]     | Gen0   | Gen1   | Allocated [B] |
|---------------------------------- |------------------:|------------------:|----------------:|-------:|-------:|--------------:|
| CteSimple                         |   576,400.0000 μs | 1,721,288.6033 μs |  94,349.6370 μs |      - |      - |       48304 B |
| WindowRowNumber                   |   501,517.1667 μs |   587,753.5863 μs |  32,216.7575 μs |      - |      - |       53136 B |
| WindowLag                         |   537,196.8000 μs | 1,036,987.6512 μs |  56,840.7925 μs |      - |      - |       53408 B |
| ParseSimpleSelect                 |         0.1199 μs |         0.0368 μs |       0.0020 μs | 0.0286 |      - |         360 B |
| ParseComplexJoin                  |         0.4532 μs |         0.0549 μs |       0.0030 μs | 0.1740 |      - |        2184 B |
| ParseInsertReturning              |         0.2500 μs |         0.2419 μs |       0.0133 μs | 0.0825 |      - |        1040 B |
| ParseOnConflictDoUpdate           |         0.3403 μs |         0.0753 μs |       0.0041 μs | 0.1287 |      - |        1616 B |
| ParseAutoDialectTopLimitFetch     |         0.2278 μs |         0.0660 μs |       0.0036 μs | 0.0515 |      - |         648 B |
| PivotCount                        |   536,618.5667 μs |   372,147.0735 μs |  20,398.6369 μs |      - |      - |       49536 B |
| ReturningInsert                   |   530,261.2667 μs |   376,224.4361 μs |  20,622.1309 μs |      - |      - |       46608 B |
| ReturningUpdate                   |   539,795.4000 μs |   610,223.6236 μs |  33,448.4160 μs |      - |      - |       50464 B |
| MergeBasic                        |   512,577.7000 μs |   497,721.4988 μs |  27,281.7949 μs |      - |      - |       51624 B |
| PartitionPruningSelect            |   577,521.3667 μs |   562,689.5791 μs |  30,842.9147 μs |      - |      - |       96184 B |
| InsertBatch10                     |   553,304.1333 μs |   696,727.8609 μs |  38,190.0052 μs |      - |      - |       71152 B |
| BatchInsert10                     |   595,670.4667 μs | 2,770,945.2380 μs | 151,884.8592 μs |      - |      - |       49952 B |
| BatchInsert100                    |   489,646.5333 μs |   439,764.2822 μs |  24,104.9643 μs |      - |      - |       79680 B |
| BatchMixedReadWrite               |   614,775.7667 μs | 2,550,273.7000 μs | 139,789.1076 μs |      - |      - |       52016 B |
| BatchScalar                       |   503,091.7000 μs |   361,212.3005 μs |  19,799.2651 μs |      - |      - |       68432 B |
| BatchNonQuery                     |   545,609.7667 μs | 1,707,763.6891 μs |  93,608.2908 μs |      - |      - |       55640 B |
| BatchReaderMultiResult            |   556,321.8333 μs |   388,449.2254 μs |  21,292.2129 μs |      - |      - |       69824 B |
| BatchTransactionControl           |   468,681.9000 μs |   539,959.2262 μs |  29,596.9873 μs |      - |      - |       29968 B |
| ParseMultiStatementBatch          |         0.4588 μs |         0.0781 μs |       0.0043 μs | 0.1979 | 0.0005 |        2488 B |
| RowCountInBatch                   |   500,269.3667 μs |   587,090.7645 μs |  32,180.4260 μs |      - |      - |       48968 B |
| RowCountAfterInsert               |   337,160.9333 μs |   103,583.7461 μs |   5,677.7747 μs |      - |      - |       26912 B |
| RowCountAfterUpdate               |   342,218.2000 μs |   250,292.1016 μs |  13,719.3547 μs |      - |      - |       30368 B |
| RowCountAfterSelect               |   355,228.7667 μs |   595,226.4388 μs |  32,626.3697 μs |      - |      - |       49464 B |
| ConnectionOpen                    |     6,840.4921 μs |     3,853.5669 μs |     211.2270 μs |      - |      - |       12046 B |
| CreateSchema                      |   668,052.6667 μs |   554,104.2721 μs |  30,372.3250 μs |      - |      - |       29008 B |
| InsertSingle                      |   358,115.7333 μs |   904,003.6062 μs |  49,551.4883 μs |      - |      - |       52496 B |
| InsertBatch100                    |   804,504.4000 μs | 1,210,878.4608 μs |  66,372.3346 μs |      - |      - |      300272 B |
| InsertBatch100Parallel            |   544,952.1000 μs |   461,935.3220 μs |  25,320.2338 μs |      - |      - |     1739296 B |
| SelectByPk                        |   340,615.2333 μs |   551,958.4119 μs |  30,254.7032 μs |      - |      - |       48264 B |
| SelectJoin                        |   652,823.5333 μs |   521,012.1686 μs |  28,558.4352 μs |      - |      - |       57528 B |
| UpdateByPk                        |   332,260.4833 μs |   253,425.1984 μs |  13,891.0903 μs |      - |      - |       45300 B |
| DeleteByPk                        |   404,542.6167 μs | 2,102,836.1523 μs | 115,263.5457 μs |      - |      - |       47556 B |
| ExecutionPlan                     |   463,374.5333 μs | 2,130,446.8551 μs | 116,776.9815 μs |      - |      - |       50216 B |
| ExecutionPlanSelect               |   723,004.9000 μs | 4,088,050.2657 μs | 224,079.8305 μs |      - |      - |       50424 B |
| ExecutionPlanJoin                 | 1,173,084.4000 μs | 1,241,438.3230 μs |  68,047.4238 μs |      - |      - |       56680 B |
| ExecutionPlanDml                  |   652,494.3000 μs |   307,252.1664 μs |  16,841.5281 μs |      - |      - |       30088 B |
| DebugTraceSelect                  |   662,283.5333 μs |   626,967.3746 μs |  34,366.1975 μs |      - |      - |       49824 B |
| DebugTraceBatch                   |   626,426.9667 μs | 1,463,000.5263 μs |  80,191.9958 μs |      - |      - |       33064 B |
| DebugTraceJson                    |         0.3219 μs |         0.2281 μs |       0.0125 μs | 0.0367 |      - |         464 B |
| LastExecutionPlansHistory         |   636,089.4000 μs | 1,952,876.3154 μs | 107,043.7410 μs |      - |      - |       69512 B |
| StringAggregateOrdered            |   568,460.7667 μs |   544,307.7958 μs |  29,835.3471 μs |      - |      - |       52656 B |
| StringAggregateDistinct           |   521,868.2667 μs |   459,574.3945 μs |  25,190.8234 μs |      - |      - |       53568 B |
| StringAggregateCustomSeparator    |   699,274.4333 μs | 5,358,843.8700 μs | 293,736.3163 μs |      - |      - |       50144 B |
| StringAggregateLargeGroup         |   593,261.9000 μs |   193,097.1996 μs |  10,584.3091 μs |      - |      - |      172624 B |
| ParseStringAggregateWithinGroup   |         0.3002 μs |         0.1597 μs |       0.0088 μs | 0.0911 |      - |        1144 B |
| Upsert                            |   333,531.0667 μs |   198,001.0380 μs |  10,853.1051 μs |      - |      - |       46016 B |
| SequenceNextValue                 |    31,365.8083 μs |    45,328.3832 μs |   2,484.6016 μs |      - |      - |       35895 B |
| StringAggregate                   |   323,474.7833 μs |   186,972.9910 μs |  10,248.6206 μs |      - |      - |       47644 B |
| DateScalar                        |     8,133.5260 μs |     3,425.7789 μs |     187.7785 μs |      - |      - |       31356 B |
| JsonScalarRead                    |     8,294.6336 μs |     3,965.0675 μs |     217.3387 μs |      - |      - |       31647 B |
| JsonPathRead                      |    10,193.5500 μs |     8,518.8247 μs |     466.9455 μs |      - |      - |       31718 B |
| ParseJsonExtract                  |         0.1912 μs |         0.0339 μs |       0.0019 μs | 0.0637 |      - |         800 B |
| JsonInsertCast                    |     7,345.9771 μs |    10,707.7916 μs |     586.9302 μs |      - |      - |       31556 B |
| TempTableCreateAndUse             |   316,118.4333 μs |   340,023.6553 μs |  18,637.8440 μs |      - |      - |       42316 B |
| TempTableCrossConnectionIsolation |   311,463.0500 μs |   109,261.4257 μs |   5,988.9875 μs |      - |      - |       54448 B |
| ResetVolatileData                 |     5,669.2210 μs |     8,967.6217 μs |     491.5456 μs |      - |      - |       12050 B |
| ResetAllVolatileData              |     5,907.1227 μs |     5,052.3128 μs |     276.9343 μs |      - |      - |       12037 B |
| ConnectionReopenAfterClose        |    10,768.0380 μs |    14,325.8418 μs |     785.2477 μs |      - |      - |       13619 B |
| FluentSchemaBuild                 |         0.0247 μs |         0.0205 μs |       0.0011 μs | 0.0172 |      - |         216 B |
| FluentSeed100                     |         2.9021 μs |         2.3655 μs |       0.1297 μs | 0.6371 | 0.0153 |        8040 B |
| FluentSeed1000                    |        32.1800 μs |       164.0938 μs |       8.9945 μs | 6.3782 | 1.1902 |       80040 B |
| FluentScenarioCompose             |         0.9742 μs |         0.4685 μs |       0.0257 μs | 0.1049 |      - |        1320 B |
| SchemaSnapshotExport              |     5,775.4802 μs |     5,937.3770 μs |     325.4477 μs |      - |      - |       12049 B |
| SchemaSnapshotToJson              |     5,320.2609 μs |     6,746.1754 μs |     369.7806 μs |      - |      - |       12297 B |
| SchemaSnapshotLoadJson            |         0.1474 μs |         0.0751 μs |       0.0041 μs | 0.0293 |      - |         368 B |
| SchemaSnapshotApply               |     5,804.8832 μs |     5,314.0119 μs |     291.2789 μs |      - |      - |       16108 B |
| SchemaSnapshotRoundTrip           |     5,708.4384 μs |    10,331.7143 μs |     566.3161 μs |      - |      - |       12606 B |
| SchemaSnapshotCompare             |     5,706.1496 μs |     3,558.6409 μs |     195.0611 μs |      - |      - |       12521 B |
| TemporalCurrentTimestamp          |     7,230.2296 μs |     1,559.3951 μs |      85.4757 μs |      - |      - |       31343 B |
| TemporalDateAdd                   |     6,442.0852 μs |     1,527.6092 μs |      83.7334 μs |      - |      - |       31415 B |
| TemporalNowWhere                  |   218,358.0667 μs |   129,752.3405 μs |   7,112.1636 μs |      - |      - |       42404 B |
| TemporalNowOrderBy                |   220,707.8000 μs |   200,571.8763 μs |  10,994.0214 μs |      - |      - |       43635 B |
| SavepointCreate                   |     7,447.0129 μs |    11,794.2415 μs |     646.4822 μs |      - |      - |       14834 B |
| RollbackToSavepoint               |   241,493.0667 μs |   418,869.4950 μs |  22,959.6505 μs |      - |      - |       53028 B |
| ReleaseSavepoint                  |     8,346.1690 μs |    18,401.0162 μs |   1,008.6218 μs |      - |      - |       17183 B |
| NestedSavepointFlow               |   229,387.4000 μs |   430,664.5199 μs |  23,606.1756 μs |      - |      - |       55536 B |
| TempTableRollback                 |   248,592.8444 μs |   456,320.5809 μs |  25,012.4709 μs |      - |      - |       29256 B |
| TransactionCommit                 |   309,197.0556 μs |   246,981.0915 μs |  13,537.8671 μs |      - |      - |       40944 B |
| TransactionRollback               |   308,980.2500 μs |    39,061.8250 μs |   2,141.1104 μs |      - |      - |       42892 B |
