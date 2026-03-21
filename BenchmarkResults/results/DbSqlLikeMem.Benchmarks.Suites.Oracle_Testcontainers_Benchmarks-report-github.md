```

BenchmarkDotNet v0.15.8, Windows 11 (10.0.26200.8037/25H2/2025Update/HudsonValley2)
Intel Core Ultra 9 285H 2.90GHz, 1 CPU, 16 logical and 16 physical cores
.NET SDK 10.0.201
  [Host] : .NET 8.0.25 (8.0.25, 8.0.2526.11203), X64 RyuJIT x86-64-v3

Job=InProcess-PreProvisioned  Toolchain=InProcessNoEmitToolchain  IterationCount=3  
LaunchCount=1  RunStrategy=Throughput  WarmupCount=1  

```
| Method                            | Mean [μs]          | Error [μs]         | StdDev [μs]     | Gen0      | Gen1      | Allocated [B] |
|---------------------------------- |-------------------:|-------------------:|----------------:|----------:|----------:|--------------:|
| CteSimple                         |    195,905.3778 μs |     35,339.3627 μs |   1,937.0697 μs |         - |         - |     1421688 B |
| WindowRowNumber                   |    238,236.0222 μs |    241,602.7191 μs |  13,243.0603 μs |         - |         - |     1423477 B |
| WindowLag                         |    199,603.1444 μs |     87,427.2489 μs |   4,792.1825 μs |         - |         - |     1423496 B |
| SelectExistsPredicate             |    358,096.3667 μs |    237,840.1027 μs |  13,036.8186 μs |         - |         - |     1428868 B |
| SelectCorrelatedCount             |    375,323.2000 μs |  1,898,925.6687 μs | 104,086.5240 μs |         - |         - |     1431392 B |
| GroupByHaving                     |    342,314.4667 μs |    467,913.2313 μs |  25,647.9032 μs |         - |         - |     1431480 B |
| UnionAllProjection                |    196,941.0222 μs |    362,651.1345 μs |  19,878.1325 μs |         - |         - |     1422645 B |
| DistinctProjection                |    217,161.1667 μs |    296,789.5554 μs |  16,268.0371 μs |         - |         - |     1423525 B |
| MultiJoinAggregate                |    339,727.2500 μs |    229,564.7288 μs |  12,583.2175 μs |         - |         - |     1429160 B |
| SelectScalarSubquery              |    340,837.3333 μs |    375,111.9153 μs |  20,561.1499 μs |         - |         - |     1428884 B |
| SelectInSubquery                  |    368,078.8667 μs |    441,679.1350 μs |  24,209.9239 μs |         - |         - |     1431320 B |
| CrossApplyProjection              |    318,545.3667 μs |    187,182.2358 μs |  10,260.0900 μs |         - |         - |     1431248 B |
| OuterApplyProjection              |    308,450.6333 μs |    510,740.8673 μs |  27,995.4305 μs |         - |         - |     1431592 B |
| ParseSimpleSelect                 |          0.2589 μs |          0.2522 μs |       0.0138 μs |    0.0286 |         - |         360 B |
| ParseComplexJoin                  |          1.0577 μs |          1.0957 μs |       0.0601 μs |    0.1736 |         - |        2184 B |
| ParseInsertReturning              |          0.5163 μs |          1.2639 μs |       0.0693 μs |    0.0820 |         - |        1040 B |
| ParseOnConflictDoUpdate           |          0.7543 μs |          1.5024 μs |       0.0823 μs |    0.1287 |         - |        1616 B |
| ParseAutoDialectTopLimitFetch     |          0.4987 μs |          0.3624 μs |       0.0199 μs |    0.0515 |         - |         648 B |
| PivotCount                        |    213,171.7000 μs |    451,157.3950 μs |  24,729.4593 μs |         - |         - |     1423549 B |
| ReturningInsert                   |    220,155.2667 μs |    378,975.2869 μs |  20,772.9144 μs |         - |         - |     1421552 B |
| ReturningUpdate                   |    215,665.2000 μs |    276,460.6174 μs |  15,153.7394 μs |         - |         - |     1422456 B |
| MergeBasic                        |    214,687.3111 μs |     68,145.5811 μs |   3,735.2893 μs |         - |         - |     1424280 B |
| PartitionPruningSelect            |    314,942.1500 μs |     44,972.2340 μs |   2,465.0799 μs |         - |         - |     1441628 B |
| InsertBatch10                     |    265,812.0667 μs |    194,289.5570 μs |  10,649.6663 μs |         - |         - |     1431248 B |
| BatchInsert10                     |    216,351.5778 μs |     95,894.7586 μs |   5,256.3153 μs |         - |         - |     1424221 B |
| BatchInsert100                    |    220,557.7444 μs |     39,473.3571 μs |   2,163.6679 μs |         - |         - |     1448493 B |
| BatchMixedReadWrite               |    199,371.3889 μs |     31,105.7875 μs |   1,705.0132 μs |         - |         - |     1423811 B |
| BatchScalar                       |    220,818.1222 μs |    180,120.5226 μs |   9,873.0137 μs |         - |         - |     1557885 B |
| BatchNonQuery                     |    309,022.3333 μs |     44,166.8676 μs |   2,420.9351 μs |         - |         - |     1425288 B |
| BatchReaderMultiResult            |    267,235.6000 μs |    427,859.8130 μs |  23,452.4402 μs |         - |         - |     1560864 B |
| BatchTransactionControl           |    235,570.8556 μs |    435,852.4544 μs |  23,890.5438 μs |         - |         - |     1287157 B |
| ParseMultiStatementBatch          |          0.9181 μs |          0.7203 μs |       0.0395 μs |    0.1965 |         - |        2488 B |
| RowCountInBatch                   |    244,135.9000 μs |    376,391.4960 μs |  20,631.2881 μs |         - |         - |     1422437 B |
| ConnectionOpen                    |     69,121.9208 μs |    120,295.2424 μs |   6,593.7882 μs |         - |         - |     1281965 B |
| CreateSchema                      |    151,149.4000 μs |    173,938.2169 μs |   9,534.1406 μs |         - |         - |     1285744 B |
| InsertSingle                      |    204,088.7111 μs |    103,064.1962 μs |   5,649.2964 μs |         - |         - |     1421592 B |
| InsertBatch100                    |    828,934.6333 μs |     62,676.4884 μs |   3,435.5098 μs |         - |         - |     1525960 B |
| InsertBatch100Parallel            | 16,922,084.5333 μs | 11,768,117.4152 μs | 645,050.2279 μs | 4000.0000 | 2000.0000 |   137407832 B |
| SelectByPk                        |    227,031.1667 μs |    248,236.7347 μs |  13,606.6931 μs |         - |         - |     1224808 B |
| SelectJoin                        |    354,519.8667 μs |    927,846.2281 μs |  50,858.3828 μs |         - |         - |     1230904 B |
| UpdateByPk                        |    225,013.4222 μs |    269,879.0494 μs |  14,792.9814 μs |         - |         - |     1224992 B |
| DeleteByPk                        |    240,795.0778 μs |    243,240.0599 μs |  13,332.8085 μs |         - |         - |     1225477 B |
| RowCountAfterInsert               |    195,824.8333 μs |    177,355.0150 μs |   9,721.4269 μs |         - |         - |     1286384 B |
| RowCountAfterUpdate               |    230,730.8333 μs |    199,119.8735 μs |  10,914.4322 μs |         - |         - |     1286592 B |
| RowCountAfterSelect               |    240,887.2000 μs |    312,495.6116 μs |  17,128.9390 μs |         - |         - |     1422781 B |
| ExecutionPlan                     |    222,698.4444 μs |    238,154.6859 μs |  13,054.0620 μs |         - |         - |     1421568 B |
| ExecutionPlanSelect               |    260,147.7111 μs |    234,763.8211 μs |  12,868.1973 μs |         - |         - |     1421557 B |
| ExecutionPlanJoin                 |    425,346.4667 μs |    458,600.4827 μs |  25,137.4400 μs |         - |         - |     1427152 B |
| ExecutionPlanDml                  |    197,021.2444 μs |     88,720.9013 μs |   4,863.0920 μs |         - |         - |     1285640 B |
| DebugTraceSelect                  |    231,042.5667 μs |     92,387.7903 μs |   5,064.0866 μs |         - |         - |     1421677 B |
| DebugTraceBatch                   |    204,861.7222 μs |    179,149.6602 μs |   9,819.7974 μs |         - |         - |     1287104 B |
| DebugTraceJson                    |          0.6559 μs |          1.1884 μs |       0.0651 μs |    0.0372 |         - |         471 B |
| LastExecutionPlansHistory         |    232,131.1778 μs |    446,312.6550 μs |  24,463.9027 μs |         - |         - |     1556456 B |
| Upsert                            |    272,567.5333 μs |    534,126.3315 μs |  29,277.2667 μs |         - |         - |     1424964 B |
| StringAggregate                   |    255,274.2333 μs |    665,281.6239 μs |  36,466.3308 μs |         - |         - |     1424104 B |
| DateScalar                        |     84,403.7762 μs |    126,823.8014 μs |   6,951.6405 μs |         - |         - |     1418262 B |
| StringAggregateOrdered            |    231,901.6667 μs |    737,118.7651 μs |  40,403.9670 μs |         - |         - |     1424000 B |
| StringAggregateDistinct           |    227,958.5222 μs |    227,315.1568 μs |  12,459.9108 μs |         - |         - |     1424176 B |
| StringAggregateCustomSeparator    |    224,242.4444 μs |    344,149.6777 μs |  18,864.0052 μs |         - |         - |     1423003 B |
| StringAggregateLargeGroup         |    547,241.8667 μs |    428,604.7443 μs |  23,493.2724 μs |         - |         - |     1475792 B |
| ParseStringAggregateWithinGroup   |          0.6017 μs |          0.8088 μs |       0.0443 μs |    0.0906 |         - |        1144 B |
| SequenceNextValue                 |    100,825.8222 μs |     57,237.0267 μs |   3,137.3546 μs |         - |         - |     1419636 B |
| JsonScalarRead                    |     62,322.8667 μs |     12,466.3847 μs |     683.3246 μs |         - |         - |     1418610 B |
| JsonPathRead                      |     70,605.7333 μs |     95,041.3487 μs |   5,209.5370 μs |         - |         - |     1418646 B |
| ParseJsonExtract                  |          0.4067 μs |          0.3260 μs |       0.0179 μs |    0.0634 |         - |         800 B |
| JsonInsertCast                    |     67,164.1292 μs |    102,227.0133 μs |   5,603.4076 μs |         - |         - |     1418538 B |
| TempTableCreateAndUse             |    212,668.6222 μs |     27,638.5245 μs |   1,514.9608 μs |         - |         - |     1421520 B |
| TempTableCrossConnectionIsolation |    240,454.4556 μs |    112,339.8534 μs |   6,157.7265 μs |         - |         - |     2703365 B |
| ResetVolatileData                 |     60,834.6250 μs |      6,896.9434 μs |     378.0447 μs |         - |         - |     1281762 B |
| ResetAllVolatileData              |     75,408.7667 μs |     83,889.3932 μs |   4,598.2607 μs |         - |         - |     1281772 B |
| ConnectionReopenAfterClose        |    152,503.0250 μs |     67,406.1802 μs |   3,694.7602 μs |         - |         - |     2561102 B |
| FluentSchemaBuild                 |          0.0475 μs |          0.0378 μs |       0.0021 μs |    0.0172 |         - |         216 B |
| FluentSeed100                     |          6.1522 μs |          2.1107 μs |       0.1157 μs |    0.6256 |    0.0153 |        8040 B |
| FluentSeed1000                    |         78.1470 μs |        109.4286 μs |       5.9982 μs |    6.3477 |    1.2207 |       80040 B |
| FluentScenarioCompose             |          1.5977 μs |          8.6071 μs |       0.4718 μs |    0.1049 |         - |        1320 B |
| SchemaSnapshotExport              |     61,637.1292 μs |     80,420.5830 μs |   4,408.1235 μs |         - |         - |     1281854 B |
| SchemaSnapshotToJson              |     68,885.0000 μs |     26,692.8800 μs |   1,463.1268 μs |         - |         - |     1283748 B |
| SchemaSnapshotLoadJson            |          1.4815 μs |          1.2610 μs |       0.0691 μs |    0.0305 |         - |         400 B |
| SchemaSnapshotApply               |     56,743.1889 μs |     13,513.5041 μs |     740.7208 μs |         - |         - |     1287105 B |
| SchemaSnapshotRoundTrip           |     57,122.6519 μs |     42,996.2972 μs |   2,356.7721 μs |         - |         - |     1284091 B |
| SchemaSnapshotCompare             |     69,419.7810 μs |     40,674.4455 μs |   2,229.5036 μs |         - |         - |     1284613 B |
| TemporalCurrentTimestamp          |    101,194.8333 μs |    821,552.6436 μs |  45,032.0728 μs |         - |         - |     1418019 B |
| TemporalDateAdd                   |     46,397.7974 μs |     59,630.4286 μs |   3,268.5450 μs |   76.9231 |         - |     1418426 B |
| TemporalNowWhere                  |    144,422.3250 μs |    196,664.1102 μs |  10,779.8235 μs |         - |         - |     1421020 B |
| TemporalNowOrderBy                |    155,488.3583 μs |    151,939.7153 μs |   8,328.3285 μs |         - |         - |     1422092 B |
| TransactionCommit                 |    140,813.1250 μs |    254,721.2028 μs |  13,962.1287 μs |         - |         - |     1421578 B |
| TransactionRollback               |    150,490.9250 μs |    249,170.4889 μs |  13,657.8753 μs |         - |         - |     1421438 B |
| SavepointCreate                   |     42,159.9205 μs |      7,334.1547 μs |     402.0098 μs |   76.9231 |         - |     1283131 B |
| RollbackToSavepoint               |    142,406.7750 μs |     39,060.5045 μs |   2,141.0381 μs |         - |         - |     1423614 B |
| ReleaseSavepoint                  |     44,483.5182 μs |     19,058.2301 μs |   1,044.6459 μs |   90.9091 |         - |     1283573 B |
| NestedSavepointFlow               |    152,703.3000 μs |    119,106.1277 μs |   6,528.6088 μs |         - |         - |     1425026 B |
| TempTableRollback                 |    141,702.6917 μs |    312,733.8915 μs |  17,141.9999 μs |         - |         - |     1286936 B |
