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
| CteSimple                         |    43.7794 μs |    35.4009 μs |   1.9404 μs |   4.5166 |   0.9155 |      - |       61136 B |
| WindowRowNumber                   |    55.2708 μs |    35.9966 μs |   1.9731 μs |   5.2490 |   0.9155 |      - |       71544 B |
| WindowLag                         |    46.7490 μs |    13.2773 μs |   0.7278 μs |   5.0659 |   0.8545 |      - |       70056 B |
| WindowLead                        |    55.0236 μs |     5.8722 μs |   0.3219 μs |   5.5542 |   0.9766 |      - |       75456 B |
| WindowRankDenseRank               |    83.7608 μs |    38.7704 μs |   2.1251 μs |  10.2539 |   0.6104 |      - |      128930 B |
| WindowFirstLastValue              |    84.4452 μs |    36.2409 μs |   1.9865 μs |  10.3760 |   0.4883 |      - |      130396 B |
| WindowNtile                       |    57.4335 μs |    53.8868 μs |   2.9537 μs |   7.5073 |   0.4272 |      - |       94402 B |
| WindowPercentRankCumeDist         |   242.6369 μs |    81.8963 μs |   4.4890 μs |  23.9258 |   1.9531 |      - |      302022 B |
| WindowNthValue                    |    62.0620 μs |    30.5880 μs |   1.6766 μs |   8.1177 |   0.4272 |      - |      102482 B |
| SelectExistsPredicate             |    50.0050 μs |    23.6980 μs |   1.2990 μs |   7.7515 |   1.2817 |      - |      100624 B |
| SelectNotExistsPredicate          |    49.0576 μs |    26.3121 μs |   1.4423 μs |   7.8735 |   1.2817 |      - |      102112 B |
| SelectLeftJoinAntiJoin            |    74.3542 μs |    68.1913 μs |   3.7378 μs |  12.8174 |   1.3428 |      - |      165463 B |
| SelectCorrelatedCount             |    59.3381 μs |    25.8483 μs |   1.4168 μs |   8.3008 |   1.2207 |      - |      108914 B |
| SelectScalarCaseMatrix            |   134.6703 μs |    93.4751 μs |   5.1237 μs |  19.0430 |   1.2207 |      - |      241666 B |
| GroupByHaving                     |    86.4768 μs |    32.2129 μs |   1.7657 μs |  14.0381 |   1.0986 |      - |      178960 B |
| UnionAllProjection                |    45.0668 μs |    49.7673 μs |   2.7279 μs |   4.2725 |   0.9155 |      - |       58000 B |
| UnionDistinctProjection           |    90.7112 μs |   174.7921 μs |   9.5809 μs |   7.9346 |   2.0752 |      - |      108304 B |
| DistinctProjection                |    33.2756 μs |    10.1665 μs |   0.5573 μs |   4.1504 |   0.8545 |      - |       56880 B |
| MultiJoinAggregate                |    85.5345 μs |    49.5063 μs |   2.7136 μs |  12.6953 |   1.3428 |      - |      164567 B |
| SelectScalarSubquery              |    19.3608 μs |     6.7779 μs |   0.3715 μs |   2.5330 |   0.4272 |      - |       38104 B |
| SelectInSubquery                  |    62.1386 μs |    27.6080 μs |   1.5133 μs |   8.5449 |   1.2207 |      - |      111668 B |
| SelectNotInSubquery               |    63.1394 μs |    60.0047 μs |   3.2891 μs |   8.7280 |   1.1597 |      - |      113004 B |
| SelectBetweenLikeOrderByMatrix    |    52.5775 μs |    68.4015 μs |   3.7493 μs |   5.9204 |   0.3052 |      - |       74465 B |
| CrossApplyProjection              |    51.4697 μs |    71.1641 μs |   3.9007 μs |   7.7515 |   1.2817 |      - |      100624 B |
| OuterApplyProjection              |     6.2544 μs |     1.7183 μs |   0.0942 μs |   0.7858 |        - |      - |        9888 B |
| PagedNameProjection               |    29.2880 μs |    17.6208 μs |   0.9659 μs |   4.7302 |   0.3052 |      - |       59385 B |
| ParseSimpleSelect                 |     0.1387 μs |     0.0275 μs |   0.0015 μs |   0.0286 |        - |      - |         360 B |
| ParseComplexJoin                  |     0.5706 μs |     0.2051 μs |   0.0112 μs |   0.1736 |        - |      - |        2184 B |
| ParseInsertReturning              |     0.2837 μs |     0.2815 μs |   0.0154 μs |   0.0825 |        - |      - |        1040 B |
| ParseOnConflictDoUpdate           |     0.3839 μs |     0.4017 μs |   0.0220 μs |   0.1287 |        - |      - |        1616 B |
| ParseAutoDialectTopLimitFetch     |     0.2460 μs |     0.2266 μs |   0.0124 μs |   0.0515 |        - |      - |         648 B |
| PivotCount                        |    38.5913 μs |     2.3500 μs |   0.1288 μs |   3.7231 |   0.8545 |      - |       53856 B |
| ReturningInsert                   |    39.3533 μs |    35.4810 μs |   1.9448 μs |   3.1128 |   0.7935 |      - |       47350 B |
| ReturningUpdate                   |    80.0083 μs |     7.7888 μs |   0.4269 μs |   9.6436 |   0.2441 |      - |      121539 B |
| MergeBasic                        |   136.7468 μs |   124.8001 μs |   6.8407 μs |  15.3809 |   0.4883 |      - |      193940 B |
| PartitionPruningSelect            |    67.4099 μs |    14.1735 μs |   0.7769 μs |   8.5449 |   1.0986 |      - |      111176 B |
| InsertBatch10                     |   319.9837 μs |   256.8508 μs |  14.0789 μs |  26.8555 |   8.7891 |      - |      395017 B |
| BatchInsert10                     |   235.2920 μs |   357.8277 μs |  19.6137 μs |  19.5313 |   1.4648 |      - |      249988 B |
| BatchInsert100                    | 1,012.7540 μs | 1,350.9163 μs |  74.0483 μs | 130.8594 |  41.0156 |      - |     1660184 B |
| BatchMixedReadWrite               |   213.6218 μs |   156.6947 μs |   8.5890 μs |  11.9629 |   0.2441 |      - |      152237 B |
| BatchScalar                       |   124.1869 μs |   161.8150 μs |   8.8696 μs |   9.2773 |   0.2441 |      - |      116440 B |
| BatchNonQuery                     |   207.8142 μs |   195.3187 μs |  10.7061 μs |  12.6953 |   0.2441 |      - |      159549 B |
| BatchReaderMultiResult            |   121.0471 μs |   239.4333 μs |  13.1241 μs |   9.2773 |   0.1221 |      - |      116437 B |
| BatchTransactionControl           |   133.4435 μs |   294.6566 μs |  16.1511 μs |  10.9863 |   0.2441 |      - |      140811 B |
| ParseMultiStatementBatch          |     0.5575 μs |     0.3936 μs |   0.0216 μs |   0.1974 |        - |      - |        2488 B |
| RowCountInBatch                   |    85.5337 μs |    94.2749 μs |   5.1675 μs |   6.2256 |        - |      - |       78220 B |
| ConnectionOpen                    |    24.1329 μs |    23.3426 μs |   1.2795 μs |   7.3242 |   1.2207 |      - |       92082 B |
| CreateSchema                      |    29.1422 μs |    17.1937 μs |   0.9424 μs |   3.3264 |   0.0610 |      - |       41745 B |
| InsertSingle                      |    37.7286 μs |     9.3729 μs |   0.5138 μs |   3.0518 |   0.6714 |      - |       47350 B |
| InsertCustomStartId               |   210.7090 μs |   194.5973 μs |  10.6665 μs |  23.6816 |   0.9766 |      - |      297134 B |
| InsertBatch100                    | 3,066.0027 μs |   612.1521 μs |  33.5541 μs | 261.7188 |  82.0313 |      - |     3934024 B |
| InsertBatch100Parallel            | 5,263.8646 μs | 3,439.6206 μs | 188.5372 μs | 625.0000 | 492.1875 |      - |    13026365 B |
| SelectByPk                        |    23.2454 μs |    11.2510 μs |   0.6167 μs |   2.5330 |   0.4272 |      - |       38416 B |
| SelectJoin                        |    52.8445 μs |    62.6007 μs |   3.4314 μs |   6.1646 |   1.0376 |      - |       83851 B |
| UpdateByPk                        |    80.6359 μs |    18.8533 μs |   1.0334 μs |   9.6436 |   0.2441 |      - |      121539 B |
| DeleteByPk                        |    50.6779 μs |    15.8384 μs |   0.8682 μs |   6.1646 |   0.1221 |      - |       77602 B |
| ParameterProjection               |   123.3473 μs |    28.1723 μs |   1.5442 μs |  12.4512 |   0.7324 |      - |      159198 B |
| ParameterInsertSingle             |    15.4716 μs |     5.1663 μs |   0.2832 μs |   1.4038 |   0.3357 |      - |       22480 B |
| StoredProcedureCall               |     4.9933 μs |     2.4961 μs |   0.1368 μs |   0.2213 |        - |      - |        2856 B |
| RowCountAfterInsert               |    30.0723 μs |     7.1950 μs |   0.3944 μs |   2.6245 |   0.8545 |      - |       38473 B |
| RowCountAfterUpdate               |    58.1841 μs |    28.6774 μs |   1.5719 μs |   6.5918 |   0.1831 |      - |       83338 B |
| RowCountAfterSelect               |    14.1766 μs |     8.4043 μs |   0.4607 μs |   2.8229 |   0.1373 |      - |       35465 B |
| ExecutionPlan                     |    23.5785 μs |    19.2812 μs |   1.0569 μs |   2.5024 |   0.4272 |      - |       38440 B |
| ExecutionPlanSelect               |    22.2222 μs |     7.5091 μs |   0.4116 μs |   2.5024 |   0.4272 |      - |       38440 B |
| ExecutionPlanJoin                 |    50.6620 μs |     7.2560 μs |   0.3977 μs |   5.3711 |   1.0986 |      - |       71771 B |
| ExecutionPlanDml                  |    42.3875 μs |     6.5138 μs |   0.3570 μs |   2.5940 |   0.8545 |      - |       38440 B |
| DebugTraceSelect                  |    32.8766 μs |    18.9945 μs |   1.0411 μs |   2.5024 |   0.4272 |      - |       38568 B |
| DebugTraceBatch                   |    76.6971 μs |    79.2003 μs |   4.3412 μs |   5.2490 |   1.5869 |      - |       77728 B |
| DebugTraceJson                    |     0.4203 μs |     1.1019 μs |   0.0604 μs |   0.0372 |        - |      - |         471 B |
| LastExecutionPlansHistory         |    39.6382 μs |    30.3189 μs |   1.6619 μs |   3.1128 |   0.7935 |      - |       47320 B |
| Upsert                            |   192.9611 μs |    78.3710 μs |   4.2958 μs |  15.3809 |   0.4883 |      - |      193936 B |
| StringAggregate                   |    44.7024 μs |    10.1509 μs |   0.5564 μs |   3.4790 |   0.7935 |      - |       51016 B |
| DateScalar                        |    17.2433 μs |     3.5059 μs |   0.1922 μs |   1.4343 |   0.3662 |      - |       25616 B |
| StringAggregateOrdered            |    42.1631 μs |    73.4416 μs |   4.0256 μs |   3.5400 |   0.8545 |      - |       51016 B |
| StringAggregateDistinct           |    58.6408 μs |    78.0760 μs |   4.2796 μs |   4.9438 |   0.9766 |      - |       64776 B |
| StringAggregateCustomSeparator    |    41.6921 μs |    35.2586 μs |   1.9326 μs |   3.1128 |   0.7935 |      - |       47048 B |
| StringAggregateLargeGroup         |    82.7071 μs |    53.0353 μs |   2.9070 μs |  13.6719 |   1.3428 |      - |      175824 B |
| ParseStringAggregateWithinGroup   |     0.3068 μs |     0.2676 μs |   0.0147 μs |   0.0911 |        - |      - |        1144 B |
| JsonScalarRead                    |     0.0011 μs |     0.0011 μs |   0.0001 μs |        - |        - |      - |             - |
| JsonPathRead                      |     0.0014 μs |     0.0011 μs |   0.0001 μs |        - |        - |      - |             - |
| ParseJsonExtract                  |     0.2532 μs |     0.2078 μs |   0.0114 μs |   0.0637 |        - |      - |         800 B |
| JsonInsertCast                    |     0.0010 μs |     0.0010 μs |   0.0001 μs |        - |        - |      - |             - |
| ExecuteBlockSqlState23000         |   163.3634 μs |   148.2381 μs |   8.1254 μs |  17.8223 |   2.6855 |      - |      223894 B |
| CreateTableWithFK                 |    79.3487 μs |     8.2459 μs |   0.4520 μs |   8.9111 |   0.2441 |      - |      113177 B |
| CreateTableWithFKInsert           |   229.1505 μs |   125.5515 μs |   6.8819 μs |  21.2402 |   1.9531 |      - |      267445 B |
| DropTable                         |   176.2212 μs |   499.2614 μs |  27.3662 μs |   3.6621 |        - |      - |       46913 B |
| TempTableCreateAndUse             |   265.8571 μs |   109.6487 μs |   6.0102 μs |  24.4141 |  12.2070 |      - |      309928 B |
| TempTableCrossConnectionIsolation | 1,285.7900 μs | 4,891.5925 μs | 268.1247 μs | 223.6328 |   7.3242 |      - |     2809641 B |
| ResetVolatileData                 |    26.0959 μs |    27.8055 μs |   1.5241 μs |   7.3242 |   1.0376 |      - |       92160 B |
| ResetAllVolatileData              |    23.6739 μs |    21.2292 μs |   1.1636 μs |   7.3242 |   1.1902 |      - |       92283 B |
| ConnectionReopenAfterClose        |    24.0520 μs |    24.9034 μs |   1.3650 μs |   7.3242 |   1.2207 |      - |       92212 B |
| FluentSchemaBuild                 |     0.0271 μs |     0.0221 μs |   0.0012 μs |   0.0172 |        - |      - |         216 B |
| FluentSeed100                     |     3.0109 μs |     1.7524 μs |   0.0961 μs |   0.6371 |   0.0153 |      - |        8040 B |
| FluentSeed1000                    |    32.2047 μs |    15.3004 μs |   0.8387 μs |   6.3477 |   1.1597 |      - |       80040 B |
| FluentScenarioCompose             |     1.2000 μs |     1.3456 μs |   0.0738 μs |   0.1049 |        - |      - |        1320 B |
| SchemaSnapshotExport              |     1.9743 μs |     2.3779 μs |   0.1303 μs |   0.5188 |   0.0038 |      - |        6552 B |
| SchemaSnapshotToJson              |     0.1430 μs |     0.1105 μs |   0.0061 μs |   0.0157 |        - |      - |         200 B |
| SchemaSnapshotLoadJson            |     0.2069 μs |     0.1076 μs |   0.0059 μs |   0.0324 |        - |      - |         408 B |
| SchemaSnapshotApply               |     2.1050 μs |     3.4120 μs |   0.1870 μs |   0.5188 |   0.0038 |      - |        6552 B |
| SchemaSnapshotRoundTrip           |     9.7258 μs |     5.8442 μs |   0.3203 μs |   1.2054 |   0.0305 |      - |       15248 B |
| SchemaSnapshotCompare             |    12.2586 μs |     8.6548 μs |   0.4744 μs |   1.7548 |   0.0153 |      - |       22137 B |
| TemporalCurrentTimestamp          |    12.1921 μs |     8.1626 μs |   0.4474 μs |   1.4343 |   0.3510 |      - |       25616 B |
| TemporalDateAdd                   |    10.7468 μs |     7.2963 μs |   0.3999 μs |   1.2054 |        - |      - |       15128 B |
| TemporalNowWhere                  |     9.8092 μs |     1.4735 μs |   0.0808 μs |   1.0834 |        - |      - |       13752 B |
| TemporalNowOrderBy                |    20.2018 μs |     9.1877 μs |   0.5036 μs |   2.5024 |   0.4272 |      - |       38728 B |
| TransactionCommit                 |    82.3818 μs |    71.4844 μs |   3.9183 μs |   6.4697 |   0.1221 |      - |       81479 B |
| TransactionRollback               |    58.1333 μs |   105.5918 μs |   5.7878 μs |   3.6621 |        - |      - |       45956 B |
| SavepointCreate                   |    10.4511 μs |    32.6860 μs |   1.7916 μs |   0.3815 |        - |      - |        4942 B |
| RollbackToSavepoint               |   117.9346 μs |   106.9819 μs |   5.8640 μs |   9.5215 |   0.2441 |      - |      120627 B |
| ReleaseSavepoint                  |    13.1610 μs |     6.6108 μs |   0.3624 μs |   0.5798 |        - |      - |        7372 B |
| NestedSavepointFlow               |   183.0162 μs |   101.5343 μs |   5.5654 μs |  15.3809 |   0.2441 |      - |      195148 B |
| TempTableRollback                 | 1,923.1224 μs | 4,704.2821 μs | 257.8576 μs | 158.2031 |  13.6719 | 1.9531 |     1993373 B |
