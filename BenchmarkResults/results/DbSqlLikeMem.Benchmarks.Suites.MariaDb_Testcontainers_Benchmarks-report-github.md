```

BenchmarkDotNet v0.15.8, Windows 11 (10.0.26200.8117/25H2/2025Update/HudsonValley2)
Intel Core Ultra 9 285H 2.90GHz, 1 CPU, 16 logical and 16 physical cores
.NET SDK 10.0.201
  [Host]         : .NET 8.0.25 (8.0.25, 8.0.2526.11203), X64 RyuJIT x86-64-v3
  PreProvisioned : .NET 8.0.25 (8.0.25, 8.0.2526.11203), X64 RyuJIT x86-64-v3

Job=PreProvisioned  IterationCount=3  LaunchCount=1  
RunStrategy=Throughput  WarmupCount=1  

```
| Method                            | Mean [μs]       | Error [μs]      | StdDev [μs]    | Median [μs]     | Gen0     | Gen1   | Allocated [B] |
|---------------------------------- |----------------:|----------------:|---------------:|----------------:|---------:|-------:|--------------:|
| CteSimple                         |     676.5879 μs |     619.2577 μs |     33.9436 μs |     666.3003 μs |        - |      - |        1080 B |
| WindowRowNumber                   |     709.6565 μs |     545.0864 μs |     29.8780 μs |     716.1857 μs |        - |      - |        1224 B |
| WindowLag                         |     765.6734 μs |     951.8114 μs |     52.1720 μs |     752.6535 μs |        - |      - |        1232 B |
| WindowLead                        |     738.5502 μs |     447.8274 μs |     24.5469 μs |     735.5027 μs |        - |      - |        1288 B |
| WindowRankDenseRank               |     765.9483 μs |   1,020.1250 μs |     55.9165 μs |     741.6220 μs |   1.9531 |      - |       28976 B |
| WindowFirstLastValue              |     742.2730 μs |     729.3607 μs |     39.9787 μs |     732.9015 μs |   1.9531 |      - |       34465 B |
| WindowNtile                       |     751.3817 μs |   1,320.2851 μs |     72.3693 μs |     727.6795 μs |   0.9766 |      - |       19760 B |
| WindowPercentRankCumeDist         |     807.6878 μs |     415.4904 μs |     22.7744 μs |     809.7926 μs |   1.9531 |      - |       24626 B |
| WindowNthValue                    |     741.7868 μs |     404.8864 μs |     22.1932 μs |     749.5439 μs |   1.9531 |      - |       24600 B |
| SelectExistsPredicate             |     788.7634 μs |     899.2877 μs |     49.2930 μs |     772.1616 μs |        - |      - |        1560 B |
| SelectNotExistsPredicate          |     756.6793 μs |     707.8483 μs |     38.7996 μs |     739.7646 μs |        - |      - |        1568 B |
| SelectLeftJoinAntiJoin            |     692.9754 μs |     767.2332 μs |     42.0546 μs |     683.2313 μs |        - |      - |        1328 B |
| SelectCorrelatedCount             |     754.7286 μs |   2,275.3389 μs |    124.7190 μs |     705.8248 μs |        - |      - |        1568 B |
| SelectScalarCaseMatrix            |     842.7309 μs |     676.0504 μs |     37.0566 μs |     863.5870 μs |   1.9531 |      - |       26440 B |
| GroupByHaving                     |     801.4184 μs |   1,155.9195 μs |     63.3598 μs |     775.1625 μs |        - |      - |        1632 B |
| UnionAllProjection                |     892.0317 μs |   3,961.6535 μs |    217.1516 μs |     787.2809 μs |        - |      - |        1296 B |
| UnionDistinctProjection           |     760.1975 μs |   1,021.9660 μs |     56.0174 μs |     743.0486 μs |        - |      - |        1328 B |
| DistinctProjection                |     735.2016 μs |   1,408.4005 μs |     77.1992 μs |     718.3807 μs |        - |      - |        1176 B |
| MultiJoinAggregate                |     857.5924 μs |   3,803.2583 μs |    208.4694 μs |     762.2580 μs |        - |      - |        1616 B |
| SelectScalarSubquery              |     710.5547 μs |     373.7534 μs |     20.4867 μs |     713.8305 μs |        - |      - |        1336 B |
| SelectInSubquery                  |     718.7051 μs |     424.0115 μs |     23.2415 μs |     714.8116 μs |        - |      - |        1520 B |
| SelectNotInSubquery               |     682.6739 μs |     602.9359 μs |     33.0490 μs |     669.2388 μs |        - |      - |        1528 B |
| SelectBetweenLikeOrderByMatrix    |     843.0954 μs |   1,790.4387 μs |     98.1400 μs |     885.9119 μs |        - |      - |        1008 B |
| CrossApplyProjection              |     798.7545 μs |   2,057.0765 μs |    112.7553 μs |     745.6648 μs |        - |      - |        1560 B |
| OuterApplyProjection              |     697.8278 μs |   1,563.0136 μs |     85.6741 μs |     676.4008 μs |        - |      - |        1376 B |
| PagedNameProjection               |     682.9908 μs |     150.7755 μs |      8.2645 μs |     683.0077 μs |        - |      - |        1016 B |
| ParseSimpleSelect                 |       0.1535 μs |       0.4523 μs |      0.0248 μs |       0.1638 μs |   0.0286 |      - |         360 B |
| ParseComplexJoin                  |       0.5046 μs |       0.9212 μs |      0.0505 μs |       0.4785 μs |   0.1736 |      - |        2184 B |
| ParseInsertReturning              |       0.3045 μs |       0.1830 μs |      0.0100 μs |       0.3022 μs |   0.0825 |      - |        1040 B |
| ParseOnConflictDoUpdate           |       0.4335 μs |       0.2439 μs |      0.0134 μs |       0.4411 μs |   0.1287 |      - |        1616 B |
| ParseAutoDialectTopLimitFetch     |       0.3737 μs |       1.1706 μs |      0.0642 μs |       0.3672 μs |   0.0515 |      - |         648 B |
| PivotCount                        |     679.5059 μs |     425.7039 μs |     23.3343 μs |     678.7793 μs |        - |      - |        1176 B |
| ReturningInsert                   |  12,760.3365 μs |  54,654.5732 μs |  2,995.8016 μs |  11,122.9188 μs |        - |      - |        2440 B |
| ReturningUpdate                   |  11,284.4432 μs |  11,900.6359 μs |    652.3140 μs |  11,362.7719 μs |        - |      - |        2832 B |
| MergeBasic                        |  12,744.9271 μs |  13,281.4492 μs |    728.0010 μs |  12,650.9344 μs |        - |      - |        3016 B |
| PartitionPruningSelect            |     939.5019 μs |   5,976.9522 μs |    327.6169 μs |     852.7241 μs |        - |      - |        2160 B |
| InsertBatch10                     |  56,904.4571 μs |  56,171.7573 μs |  3,078.9636 μs |  58,253.0714 μs |        - |      - |       16832 B |
| BatchInsert10                     |   2,762.9186 μs |   3,730.4416 μs |    204.4781 μs |   2,682.5047 μs |        - |      - |        5016 B |
| BatchInsert100                    |   3,793.3548 μs |  21,700.3933 μs |  1,189.4718 μs |   3,206.7484 μs |        - |      - |       32744 B |
| BatchMixedReadWrite               |   3,886.4023 μs |   3,809.8075 μs |    208.8284 μs |   3,881.4508 μs |        - |      - |        3520 B |
| BatchScalar                       |   4,481.7129 μs |   5,646.3863 μs |    309.4975 μs |   4,632.6598 μs |        - |      - |        3648 B |
| BatchNonQuery                     |   4,903.3995 μs |   3,106.2816 μs |    170.2658 μs |   4,839.1203 μs |        - |      - |        4144 B |
| BatchReaderMultiResult            |   3,967.2276 μs |   6,224.1447 μs |    341.1664 μs |   4,159.7664 μs |        - |      - |        3600 B |
| BatchTransactionControl           |  17,204.2052 μs |  55,002.8738 μs |  3,014.8931 μs |  15,833.5688 μs |        - |      - |        3392 B |
| ParseMultiStatementBatch          |       0.5701 μs |       2.7962 μs |      0.1533 μs |       0.5090 μs |   0.1974 |      - |        2488 B |
| RowCountInBatch                   |   4,415.5880 μs |  17,905.9364 μs |    981.4848 μs |   4,572.8711 μs |        - |      - |        2808 B |
| ConnectionOpen                    |   3,185.3674 μs |   1,262.7187 μs |     69.2139 μs |   3,182.8061 μs |        - |      - |       28667 B |
| CreateSchema                      |  58,543.9091 μs |  79,390.8462 μs |  4,351.6802 μs |  59,452.9818 μs |        - |      - |        5304 B |
| InsertSingle                      |   5,613.7495 μs |  19,053.9043 μs |  1,044.4088 μs |   5,521.2250 μs |        - |      - |        2512 B |
| InsertCustomStartId               |  30,229.6917 μs |  71,076.8154 μs |  3,895.9601 μs |  30,631.2156 μs |        - |      - |        8992 B |
| InsertBatch100                    | 403,049.4333 μs | 411,598.7500 μs | 22,561.1165 μs | 392,715.3000 μs |        - |      - |      159392 B |
| InsertBatch100Parallel            |  91,238.6333 μs | 177,462.1865 μs |  9,727.3013 μs |  93,733.8000 μs | 250.0000 |      - |     3233424 B |
| SelectByPk                        |     661.2124 μs |     963.3842 μs |     52.8063 μs |     682.6421 μs |        - |      - |         944 B |
| SelectJoin                        |     906.7291 μs |   3,929.3969 μs |    215.3835 μs |     959.1451 μs |        - |      - |        1288 B |
| UpdateByPk                        |  12,927.3062 μs |  53,566.5010 μs |  2,936.1607 μs |  14,079.4297 μs |        - |      - |        2832 B |
| DeleteByPk                        |  12,135.4438 μs |  58,601.4051 μs |  3,212.1408 μs |  10,426.5703 μs |        - |      - |        2808 B |
| ParameterProjection               |     811.8643 μs |   2,139.4796 μs |    117.2721 μs |     801.5696 μs |        - |      - |        9608 B |
| ParameterInsertSingle             |   4,225.7060 μs |   2,048.6302 μs |    112.2923 μs |   4,255.6250 μs |        - |      - |        1658 B |
| StoredProcedureCall               |              NA |              NA |             NA |              NA |       NA |     NA |            NA |
| RowCountAfterInsert               |   4,376.2857 μs |  11,521.6854 μs |    631.5425 μs |   4,125.8133 μs |        - |      - |        1744 B |
| RowCountAfterUpdate               |   8,106.1443 μs |   3,176.9890 μs |    174.1415 μs |   8,035.5500 μs |        - |      - |        2136 B |
| RowCountAfterSelect               |     692.2425 μs |     916.0102 μs |     50.2096 μs |     676.9119 μs |        - |      - |        1152 B |
| ExecutionPlan                     |     720.8452 μs |     411.1531 μs |     22.5367 μs |     708.1685 μs |        - |      - |         968 B |
| ExecutionPlanSelect               |     724.9797 μs |     626.7480 μs |     34.3542 μs |     730.1465 μs |        - |      - |         968 B |
| ExecutionPlanJoin                 |     756.8910 μs |     794.8944 μs |     43.5708 μs |     759.0221 μs |        - |      - |        1304 B |
| ExecutionPlanDml                  |   4,733.5716 μs |  14,406.0791 μs |    789.6458 μs |   4,283.3758 μs |        - |      - |        1712 B |
| DebugTraceSelect                  |     853.2761 μs |     517.3892 μs |     28.3598 μs |     844.7665 μs |        - |      - |        1072 B |
| DebugTraceBatch                   |  14,446.3937 μs | 179,047.0446 μs |  9,814.1727 μs |   8,943.3125 μs |        - |      - |        4354 B |
| DebugTraceJson                    |       0.4348 μs |       0.9380 μs |      0.0514 μs |       0.4639 μs |   0.0372 |      - |         472 B |
| LastExecutionPlansHistory         |   1,477.9463 μs |   3,269.7565 μs |    179.2264 μs |   1,522.7023 μs |        - |      - |        1712 B |
| Upsert                            |   9,274.2839 μs |  11,255.8956 μs |    616.9736 μs |   8,973.0281 μs |        - |      - |        3016 B |
| StringAggregate                   |     736.1071 μs |   1,070.5798 μs |     58.6821 μs |     766.5024 μs |        - |      - |        1112 B |
| DateScalar                        |     723.2326 μs |     163.0547 μs |      8.9376 μs |     720.5187 μs |        - |      - |         600 B |
| StringAggregateOrdered            |     766.6617 μs |   1,241.8566 μs |     68.0704 μs |     803.7174 μs |        - |      - |        1136 B |
| StringAggregateDistinct           |     841.2845 μs |   2,450.3289 μs |    134.3108 μs |     837.7361 μs |        - |      - |        1184 B |
| StringAggregateCustomSeparator    |     698.8742 μs |     865.1544 μs |     47.4220 μs |     725.5020 μs |        - |      - |        1104 B |
| StringAggregateLargeGroup         |     739.4011 μs |     148.8525 μs |      8.1591 μs |     741.5343 μs |        - |      - |        4641 B |
| ParseStringAggregateWithinGroup   |       0.3161 μs |       0.5148 μs |      0.0282 μs |       0.3234 μs |   0.0911 |      - |        1144 B |
| JsonScalarRead                    |     810.0491 μs |   4,530.7880 μs |    248.3478 μs |     728.0935 μs |        - |      - |         736 B |
| JsonPathRead                      |     654.2609 μs |   1,176.0711 μs |     64.4644 μs |     647.2437 μs |        - |      - |         760 B |
| ParseJsonExtract                  |       0.2186 μs |       0.0373 μs |      0.0020 μs |       0.2177 μs |   0.0637 |      - |         800 B |
| JsonInsertCast                    |     573.4676 μs |     839.9284 μs |     46.0393 μs |     561.9679 μs |        - |      - |         728 B |
| CreateTableWithFK                 | 127,543.9067 μs | 207,179.5475 μs | 11,356.2101 μs | 121,244.9200 μs |        - |      - |       13757 B |
| CreateTableWithFKInsert           | 125,976.2500 μs |  32,634.8767 μs |  1,788.8277 μs | 126,998.5500 μs |        - |      - |       16744 B |
| DropTable                         |  65,648.1583 μs |  14,812.1493 μs |    811.9039 μs |  65,205.8750 μs |        - |      - |        6116 B |
| TempTableCreateAndUse             |   2,472.9941 μs |   4,932.1864 μs |    270.3498 μs |   2,491.9449 μs |        - |      - |        3747 B |
| TempTableCrossConnectionIsolation |   6,365.3711 μs |   6,416.2770 μs |    351.6978 μs |   6,359.6820 μs |        - |      - |       40146 B |
| ResetVolatileData                 |   3,135.0826 μs |   3,071.1967 μs |    168.3427 μs |   3,129.8916 μs |        - |      - |       28749 B |
| ResetAllVolatileData              |   3,863.4711 μs |   2,654.7574 μs |    145.5162 μs |   3,829.5324 μs |        - |      - |       28749 B |
| ConnectionReopenAfterClose        |   8,814.7807 μs |  13,409.4849 μs |    735.0191 μs |   8,414.2945 μs |        - |      - |       48033 B |
| FluentSchemaBuild                 |       0.0284 μs |       0.0536 μs |      0.0029 μs |       0.0296 μs |   0.0172 |      - |         216 B |
| FluentSeed100                     |       4.0281 μs |       0.6354 μs |      0.0348 μs |       4.0419 μs |   0.6371 | 0.0153 |        8040 B |
| FluentSeed1000                    |      37.0874 μs |     136.0624 μs |      7.4580 μs |      32.7903 μs |   6.3477 | 1.5259 |       80040 B |
| FluentScenarioCompose             |       1.1025 μs |       4.1475 μs |      0.2273 μs |       0.9821 μs |   0.1049 |      - |        1320 B |
| SchemaSnapshotExport              |       0.0455 μs |       0.0233 μs |      0.0013 μs |       0.0461 μs |   0.0083 |      - |         104 B |
| SchemaSnapshotToJson              |       0.2004 μs |       0.2966 μs |      0.0163 μs |       0.2083 μs |   0.0157 |      - |         200 B |
| SchemaSnapshotLoadJson            |       0.2351 μs |       0.0801 μs |      0.0044 μs |       0.2347 μs |   0.0324 |      - |         408 B |
| SchemaSnapshotApply               |       0.0800 μs |       0.0318 μs |      0.0017 μs |       0.0807 μs |   0.0082 |      - |         104 B |
| SchemaSnapshotRoundTrip           |       0.6753 μs |       1.4889 μs |      0.0816 μs |       0.6854 μs |   0.0753 |      - |         952 B |
| SchemaSnapshotCompare             |       2.9206 μs |       1.6595 μs |      0.0910 μs |       2.9475 μs |   0.3548 |      - |        4472 B |
| TemporalCurrentTimestamp          |     646.7183 μs |     773.9988 μs |     42.4255 μs |     623.9702 μs |        - |      - |         600 B |
| TemporalDateAdd                   |   1,052.7436 μs |  14,317.1973 μs |    784.7739 μs |     609.9307 μs |        - |      - |         600 B |
| TemporalNowWhere                  |     656.9316 μs |     695.6695 μs |     38.1320 μs |     654.3358 μs |        - |      - |        1088 B |
| TemporalNowOrderBy                |   2,354.7792 μs |  38,932.6551 μs |  2,134.0302 μs |   1,421.8625 μs |        - |      - |        1114 B |
| TransactionCommit                 |  11,819.3828 μs |  33,399.2044 μs |  1,830.7231 μs |  11,066.7672 μs |        - |      - |        3465 B |
| TransactionRollback               |   2,521.3919 μs |   1,991.7070 μs |    109.1722 μs |   2,558.9969 μs |        - |      - |        2828 B |
| SavepointCreate                   |   2,113.4477 μs |   4,999.0201 μs |    274.0132 μs |   2,121.1836 μs |        - |      - |        1427 B |
| RollbackToSavepoint               |  14,860.3115 μs |  53,876.4816 μs |  2,953.1518 μs |  13,849.4688 μs |        - |      - |        6938 B |
| ReleaseSavepoint                  |   4,357.5835 μs |  36,559.7085 μs |  2,003.9610 μs |   4,464.9488 μs |        - |      - |        2291 B |
| NestedSavepointFlow               |  32,109.4500 μs | 385,899.2115 μs | 21,152.4380 μs |  20,336.8156 μs |        - |      - |       11052 B |
| TempTableRollback                 |   5,047.4585 μs |  51,941.0292 μs |  2,847.0631 μs |   3,534.7211 μs |        - |      - |        2289 B |

Benchmarks with issues:
  MariaDb_Testcontainers_Benchmarks.StoredProcedureCall: PreProvisioned(IterationCount=3, LaunchCount=1, RunStrategy=Throughput, WarmupCount=1)
