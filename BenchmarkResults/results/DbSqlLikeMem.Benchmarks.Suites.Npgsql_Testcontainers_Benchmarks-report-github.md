```

BenchmarkDotNet v0.15.8, Windows 11 (10.0.26200.8037/25H2/2025Update/HudsonValley2)
Intel Core Ultra 9 285H 2.90GHz, 1 CPU, 16 logical and 16 physical cores
.NET SDK 10.0.201
  [Host] : .NET 8.0.25 (8.0.25, 8.0.2526.11203), X64 RyuJIT x86-64-v3

Job=InProcess-PreProvisioned  Toolchain=InProcessNoEmitToolchain  IterationCount=3  
LaunchCount=1  RunStrategy=Throughput  WarmupCount=1  

```
| Method                            | Mean [μs]       | Error [μs]      | StdDev [μs]    | Gen0     | Gen1     | Allocated [B] |
|---------------------------------- |----------------:|----------------:|---------------:|---------:|---------:|--------------:|
| CteSimple                         |  27,519.6521 μs |  16,866.9089 μs |    924.5322 μs |        - |        - |      106575 B |
| WindowRowNumber                   |  34,556.3548 μs |  62,488.6352 μs |  3,425.2130 μs |        - |        - |      107926 B |
| WindowLag                         |  37,900.0436 μs |  71,847.8752 μs |  3,938.2245 μs |        - |        - |      107974 B |
| SelectExistsPredicate             |  63,709.4167 μs | 212,637.4677 μs | 11,655.3772 μs |        - |        - |      110289 B |
| SelectCorrelatedCount             |  60,343.1917 μs | 124,835.5146 μs |  6,842.6558 μs |        - |        - |      110261 B |
| GroupByHaving                     |  63,400.3778 μs | 210,714.3401 μs | 11,549.9641 μs |        - |        - |      110271 B |
| UnionAllProjection                |  35,868.0333 μs |  37,792.3310 μs |  2,071.5252 μs |        - |        - |      106802 B |
| DistinctProjection                |  42,481.0744 μs |  20,464.7082 μs |  1,121.7397 μs |        - |        - |      105230 B |
| MultiJoinAggregate                |  60,915.3875 μs |  76,026.8588 μs |  4,167.2887 μs |        - |        - |      107621 B |
| SelectScalarSubquery              |  54,539.1333 μs |  64,233.7260 μs |  3,520.8673 μs |        - |        - |      106749 B |
| SelectInSubquery                  |  65,086.0250 μs |  90,823.9141 μs |  4,978.3652 μs |        - |        - |      106841 B |
| CrossApplyProjection              |  61,688.9630 μs | 111,698.1388 μs |  6,122.5519 μs |        - |        - |      107607 B |
| OuterApplyProjection              |  66,664.1222 μs | 189,250.2196 μs | 10,373.4432 μs |        - |        - |      107771 B |
| ParseSimpleSelect                 |       0.1166 μs |       0.0433 μs |      0.0024 μs |   0.0286 |        - |         360 B |
| ParseComplexJoin                  |       0.4720 μs |       0.4387 μs |      0.0240 μs |   0.1740 |        - |        2184 B |
| ParseInsertReturning              |       0.2388 μs |       0.1628 μs |      0.0089 μs |   0.0825 |        - |        1040 B |
| ParseOnConflictDoUpdate           |       0.3799 μs |       0.5231 μs |      0.0287 μs |   0.1287 |        - |        1616 B |
| ParseAutoDialectTopLimitFetch     |       0.2112 μs |       0.0172 μs |      0.0009 μs |   0.0515 |        - |         648 B |
| PivotCount                        |  32,765.8292 μs |  37,674.0437 μs |  2,065.0415 μs |        - |        - |      105713 B |
| ReturningInsert                   |  31,761.2271 μs |  39,471.1512 μs |  2,163.5470 μs |        - |        - |      104827 B |
| ReturningUpdate                   |  35,457.1143 μs | 141,312.3536 μs |  7,745.8070 μs |        - |        - |      105009 B |
| MergeBasic                        |  33,898.8133 μs |  68,103.4572 μs |  3,732.9803 μs |        - |        - |      105659 B |
| PartitionPruningSelect            | 117,935.8733 μs | 290,588.6971 μs | 15,928.1471 μs |        - |        - |      108760 B |
| InsertBatch10                     |  66,636.5524 μs |  64,790.6486 μs |  3,551.3941 μs |        - |        - |      106730 B |
| BatchInsert10                     |  28,947.3375 μs |  17,233.2377 μs |    944.6119 μs |        - |        - |      106666 B |
| BatchInsert100                    |  29,990.1833 μs |  18,492.1164 μs |  1,013.6153 μs |        - |        - |      128508 B |
| BatchMixedReadWrite               |  29,560.3740 μs |  29,254.1347 μs |  1,603.5178 μs |        - |        - |      104425 B |
| BatchScalar                       |  29,088.3240 μs |  24,447.4876 μs |  1,340.0493 μs |        - |        - |      104450 B |
| BatchNonQuery                     |  29,398.9089 μs |  30,864.3461 μs |  1,691.7790 μs |        - |        - |      103711 B |
| BatchReaderMultiResult            |  30,642.4302 μs |  34,940.1478 μs |  1,915.1874 μs |        - |        - |      103455 B |
| BatchTransactionControl           |  27,020.1979 μs |   9,416.2846 μs |    516.1383 μs |        - |        - |      102939 B |
| ParseMultiStatementBatch          |       0.4255 μs |       0.0791 μs |      0.0043 μs |   0.1979 |   0.0005 |        2488 B |
| RowCountInBatch                   |  30,125.4177 μs |  22,160.8776 μs |  1,214.7125 μs |        - |        - |      103290 B |
| ConnectionOpen                    |  11,198.7760 μs |  10,120.1913 μs |    554.7218 μs |        - |        - |      101443 B |
| CreateSchema                      |  28,627.4177 μs |  19,586.3699 μs |  1,073.5950 μs |        - |        - |      103540 B |
| InsertSingle                      |  30,211.4688 μs |   6,337.1943 μs |    347.3630 μs |        - |        - |      103152 B |
| InsertBatch100                    | 384,338.9667 μs | 747,336.4178 μs | 40,964.0310 μs |        - |        - |      124336 B |
| InsertBatch100Parallel            | 245,401.9667 μs | 285,289.8827 μs | 15,637.7012 μs | 666.6667 | 333.3333 |    10556200 B |
| SelectByPk                        |  25,961.7740 μs |  21,014.0826 μs |  1,151.8528 μs |        - |        - |      102921 B |
| SelectJoin                        |  42,293.9121 μs |  41,790.1274 μs |  2,290.6579 μs |        - |        - |      104491 B |
| UpdateByPk                        |  39,333.0071 μs | 122,774.0106 μs |  6,729.6578 μs |        - |        - |      103209 B |
| DeleteByPk                        |  38,324.1282 μs |  44,764.5578 μs |  2,453.6965 μs |        - |        - |      103276 B |
| RowCountAfterInsert               |  25,857.6417 μs |  18,706.2869 μs |  1,025.3547 μs |        - |        - |      102462 B |
| RowCountAfterUpdate               |  32,322.0354 μs |  86,529.9835 μs |  4,743.0004 μs |        - |        - |      102665 B |
| RowCountAfterSelect               |  32,021.6917 μs |  48,349.1315 μs |  2,650.1791 μs |        - |        - |      103346 B |
| ExecutionPlan                     |  28,930.7000 μs |  56,937.6076 μs |  3,120.9424 μs |        - |        - |      103100 B |
| ExecutionPlanSelect               |  24,760.7927 μs |  21,451.9177 μs |  1,175.8520 μs |        - |        - |      102954 B |
| ExecutionPlanJoin                 |  40,975.1472 μs |  84,655.7766 μs |  4,640.2688 μs |        - |        - |      104385 B |
| ExecutionPlanDml                  |  26,416.5385 μs |  74,491.4471 μs |  4,083.1276 μs |        - |        - |      102484 B |
| DebugTraceSelect                  |  27,666.0250 μs |  27,993.8293 μs |  1,534.4362 μs |        - |        - |      103074 B |
| DebugTraceBatch                   |  29,732.8024 μs |  30,960.0952 μs |  1,697.0273 μs |        - |        - |      103255 B |
| DebugTraceJson                    |       0.2928 μs |       0.1350 μs |      0.0074 μs |   0.0391 |        - |         496 B |
| LastExecutionPlansHistory         |  49,758.5952 μs |  58,612.8954 μs |  3,212.7706 μs |        - |        - |      103560 B |
| Upsert                            |  30,595.6323 μs |  16,841.5807 μs |    923.1439 μs |        - |        - |      103705 B |
| StringAggregate                   |  41,284.6205 μs |  34,656.8286 μs |  1,899.6577 μs |        - |        - |      103375 B |
| DateScalar                        |  18,811.6469 μs |  10,220.4039 μs |    560.2148 μs |        - |        - |      101953 B |
| StringAggregateOrdered            |  42,486.9267 μs | 116,703.9618 μs |  6,396.9380 μs |        - |        - |      103469 B |
| StringAggregateDistinct           |  37,985.3103 μs |  32,944.3507 μs |  1,805.7910 μs |        - |        - |      103919 B |
| StringAggregateCustomSeparator    |  36,773.4641 μs |   5,503.5038 μs |    301.6656 μs |        - |        - |      103246 B |
| StringAggregateLargeGroup         | 248,281.7000 μs | 979,442.0577 μs | 53,686.5244 μs |        - |        - |      113669 B |
| ParseStringAggregateWithinGroup   |       0.3522 μs |       0.0852 μs |      0.0047 μs |   0.0911 |        - |        1144 B |
| SequenceNextValue                 |  26,480.2812 μs |  12,962.1128 μs |    710.4971 μs |        - |        - |      102616 B |
| JsonScalarRead                    |  16,461.2479 μs |   4,873.1887 μs |    267.1159 μs |        - |        - |      102069 B |
| JsonPathRead                      |  14,769.5375 μs |  19,237.9292 μs |  1,054.4958 μs |        - |        - |      102160 B |
| ParseJsonExtract                  |       0.3416 μs |       0.2685 μs |      0.0147 μs |   0.0634 |        - |         800 B |
| JsonInsertCast                    |  18,916.6365 μs |  14,881.8002 μs |    815.7217 μs |        - |        - |      102121 B |
| TempTableCreateAndUse             |  33,655.4476 μs |  23,831.9372 μs |  1,306.3089 μs |        - |        - |      103057 B |
| TempTableCrossConnectionIsolation |  60,312.9185 μs |  31,647.1949 μs |  1,734.6895 μs |        - |        - |      204650 B |
| ResetVolatileData                 |  19,905.1365 μs |   9,383.3808 μs |    514.3348 μs |        - |        - |      101234 B |
| ResetAllVolatileData              |  19,196.1552 μs |   9,362.6868 μs |    513.2005 μs |        - |        - |      101225 B |
| ConnectionReopenAfterClose        |  35,517.8821 μs |  17,795.5374 μs |    975.4335 μs |        - |        - |      202177 B |
| FluentSchemaBuild                 |       0.0447 μs |       0.0270 μs |      0.0015 μs |   0.0172 |        - |         216 B |
| FluentSeed100                     |       5.2775 μs |       7.7930 μs |      0.4272 μs |   0.6332 |   0.0153 |        8040 B |
| FluentSeed1000                    |      55.1397 μs |      36.9158 μs |      2.0235 μs |   6.3477 |   1.1597 |       80040 B |
| FluentScenarioCompose             |       1.4029 μs |       2.1181 μs |      0.1161 μs |   0.1049 |        - |        1320 B |
| SchemaSnapshotExport              |  18,040.9594 μs |  12,296.0393 μs |    673.9874 μs |        - |        - |      101176 B |
| SchemaSnapshotToJson              |  17,181.4979 μs |  15,408.5762 μs |    844.5961 μs |        - |        - |      101843 B |
| SchemaSnapshotLoadJson            |       1.1874 μs |       1.0527 μs |      0.0577 μs |   0.0343 |        - |         432 B |
| SchemaSnapshotApply               |  18,397.9646 μs |   8,537.0908 μs |    467.9468 μs |        - |        - |      104392 B |
| SchemaSnapshotRoundTrip           |  17,344.2167 μs |  20,588.7788 μs |  1,128.5404 μs |        - |        - |      102162 B |
| SchemaSnapshotCompare             |  17,673.6312 μs |  20,703.2036 μs |  1,134.8125 μs |        - |        - |      102098 B |
| TemporalCurrentTimestamp          |  19,469.5812 μs |   3,983.7451 μs |    218.3625 μs |        - |        - |      101953 B |
| TemporalDateAdd                   |  20,046.6604 μs |  12,361.3091 μs |    677.5651 μs |        - |        - |      101992 B |
| TemporalNowWhere                  |  33,501.2067 μs |  52,455.7206 μs |  2,875.2751 μs |        - |        - |      103070 B |
| TemporalNowOrderBy                |  41,938.3538 μs |  30,982.9470 μs |  1,698.2799 μs |        - |        - |      103244 B |
| TransactionCommit                 |  38,893.1846 μs |  39,652.8886 μs |  2,173.5086 μs |        - |        - |      103126 B |
| TransactionRollback               |  36,250.5889 μs |  14,506.6843 μs |    795.1603 μs |        - |        - |      103171 B |
| SavepointCreate                   |  19,205.2573 μs |  28,531.8035 μs |  1,563.9244 μs |        - |        - |      101924 B |
| RollbackToSavepoint               |  52,044.6606 μs |  83,204.1341 μs |  4,560.6994 μs |        - |        - |      103603 B |
| ReleaseSavepoint                  |  19,926.2385 μs |  17,393.9610 μs |    953.4217 μs |        - |        - |      102254 B |
| NestedSavepointFlow               |  42,244.8278 μs |  10,252.6158 μs |    561.9805 μs |        - |        - |      103961 B |
| TempTableRollback                 |  27,290.9521 μs |  11,251.9768 μs |    616.7588 μs |        - |        - |      103579 B |
