```

BenchmarkDotNet v0.15.8, Windows 11 (10.0.26200.8037/25H2/2025Update/HudsonValley2)
Intel Core Ultra 9 285H 2.90GHz, 1 CPU, 16 logical and 16 physical cores
.NET SDK 10.0.201
  [Host] : .NET 8.0.25 (8.0.25, 8.0.2526.11203), X64 RyuJIT x86-64-v3

Job=InProcess-PreProvisioned  Toolchain=InProcessNoEmitToolchain  IterationCount=3  
LaunchCount=1  RunStrategy=Throughput  WarmupCount=1  

```
| Method                            | Mean [μs]       | Error [μs]      | StdDev [μs]    | Gen0   | Gen1   | Allocated [B] |
|---------------------------------- |----------------:|----------------:|---------------:|-------:|-------:|--------------:|
| CteSimple                         |  46,452.3750 μs |  15,053.2083 μs |    825.1171 μs |      - |      - |      106769 B |
| WindowRowNumber                   |  54,716.4000 μs |  34,066.2831 μs |  1,867.2879 μs |      - |      - |      108068 B |
| WindowLag                         |  54,109.9200 μs |  48,528.8132 μs |  2,660.0280 μs |      - |      - |      108040 B |
| SelectExistsPredicate             | 100,993.2238 μs | 101,716.1432 μs |  5,575.4051 μs |      - |      - |      110350 B |
| SelectCorrelatedCount             |  87,473.0722 μs |  70,547.9022 μs |  3,866.9686 μs |      - |      - |      110439 B |
| GroupByHaving                     |  84,139.9000 μs |  45,424.4324 μs |  2,489.8664 μs |      - |      - |      111163 B |
| UnionAllProjection                |  56,056.1133 μs |  72,135.4183 μs |  3,953.9857 μs |      - |      - |      107850 B |
| DistinctProjection                |  57,389.4370 μs |  78,822.8715 μs |  4,320.5476 μs |      - |      - |      107551 B |
| MultiJoinAggregate                |  83,318.4667 μs |  76,001.4674 μs |  4,165.8969 μs |      - |      - |      111126 B |
| SelectScalarSubquery              | 103,668.3429 μs | 271,591.6268 μs | 14,886.8536 μs |      - |      - |      110254 B |
| SelectInSubquery                  |  85,438.7600 μs |  23,144.7045 μs |  1,268.6394 μs |      - |      - |      110499 B |
| CrossApplyProjection              |  81,192.6722 μs |  39,028.4111 μs |  2,139.2789 μs |      - |      - |      111203 B |
| OuterApplyProjection              |  80,577.2167 μs |  52,648.5280 μs |  2,885.8435 μs |      - |      - |      111231 B |
| ParseSimpleSelect                 |       0.4097 μs |       1.4738 μs |      0.0808 μs | 0.0286 |      - |         360 B |
| ParseComplexJoin                  |       1.1641 μs |       0.8979 μs |      0.0492 μs | 0.1736 |      - |        2184 B |
| ParseInsertReturning              |       0.6625 μs |       0.9802 μs |      0.0537 μs | 0.0820 |      - |        1040 B |
| ParseOnConflictDoUpdate           |       0.8896 μs |       1.1417 μs |      0.0626 μs | 0.1287 |      - |        1616 B |
| ParseAutoDialectTopLimitFetch     |       0.5821 μs |       0.8655 μs |      0.0474 μs | 0.0515 |      - |         648 B |
| PivotCount                        |  56,474.7370 μs |  37,527.2435 μs |  2,056.9949 μs |      - |      - |      107828 B |
| ReturningInsert                   |  63,078.5778 μs |  98,977.9565 μs |  5,425.3158 μs |      - |      - |      106907 B |
| ReturningUpdate                   |  43,664.6515 μs |  54,149.3253 μs |  2,968.1073 μs |      - |      - |      105797 B |
| MergeBasic                        |  42,819.1306 μs |  37,703.5683 μs |  2,066.6598 μs |      - |      - |      105715 B |
| PartitionPruningSelect            | 117,501.8500 μs | 163,430.3204 μs |  8,958.1674 μs |      - |      - |      108924 B |
| InsertBatch10                     |  83,055.2571 μs |  96,829.8792 μs |  5,307.5724 μs |      - |      - |      106734 B |
| BatchInsert10                     |  50,841.5694 μs | 102,991.3846 μs |  5,645.3053 μs |      - |      - |      107515 B |
| BatchInsert100                    |  41,297.6528 μs |  11,593.0237 μs |    635.4528 μs |      - |      - |      129741 B |
| BatchMixedReadWrite               |  45,234.7900 μs |  49,958.6859 μs |  2,738.4042 μs |      - |      - |      105340 B |
| BatchScalar                       |  45,551.9564 μs |  32,822.0427 μs |  1,799.0869 μs |      - |      - |      105255 B |
| BatchNonQuery                     |  45,481.3727 μs |  60,901.3492 μs |  3,338.2085 μs |      - |      - |      105373 B |
| BatchReaderMultiResult            |  57,942.8000 μs |  42,572.8099 μs |  2,333.5594 μs |      - |      - |      105258 B |
| BatchTransactionControl           |  42,944.1000 μs |  69,622.8686 μs |  3,816.2644 μs |      - |      - |      104695 B |
| ParseMultiStatementBatch          |       1.0014 μs |       2.2495 μs |      0.1233 μs | 0.1974 |      - |        2488 B |
| RowCountInBatch                   |  47,946.0121 μs |  59,017.6702 μs |  3,234.9577 μs |      - |      - |      105027 B |
| ConnectionOpen                    |  20,895.7583 μs |  44,818.3873 μs |  2,456.6471 μs |      - |      - |      103036 B |
| CreateSchema                      |  44,497.7250 μs |  42,073.4232 μs |  2,306.1863 μs |      - |      - |      104554 B |
| InsertSingle                      |  40,584.3051 μs |  60,614.9206 μs |  3,322.5083 μs |      - |      - |      104206 B |
| InsertBatch100                    | 508,624.3333 μs | 588,365.8110 μs | 32,250.3156 μs |      - |      - |      125248 B |
| InsertBatch100Parallel            | 654,481.7333 μs | 696,737.9118 μs | 38,190.5561 μs |      - |      - |    10428848 B |
| SelectByPk                        |  40,550.5949 μs |   8,506.9598 μs |    466.2952 μs |      - |      - |      104238 B |
| SelectJoin                        |  66,191.5259 μs |  24,438.6058 μs |  1,339.5625 μs |      - |      - |      105679 B |
| UpdateByPk                        |  52,155.5424 μs |  77,845.7693 μs |  4,266.9893 μs |      - |      - |      104403 B |
| DeleteByPk                        |  49,759.0633 μs |  48,020.1634 μs |  2,632.1472 μs |      - |      - |      103618 B |
| RowCountAfterInsert               |  40,604.3758 μs |  34,663.8140 μs |  1,900.0406 μs |      - |      - |      102889 B |
| RowCountAfterUpdate               |  47,174.1152 μs |  86,726.9731 μs |  4,753.7981 μs |      - |      - |      103023 B |
| RowCountAfterSelect               |  45,040.5361 μs |  25,005.3382 μs |  1,370.6270 μs |      - |      - |      103697 B |
| ExecutionPlan                     |  45,813.6121 μs |  31,886.3060 μs |  1,747.7960 μs |      - |      - |      103489 B |
| ExecutionPlanSelect               |  43,056.6303 μs |  32,206.7841 μs |  1,765.3625 μs |      - |      - |      103463 B |
| ExecutionPlanJoin                 |  56,978.6815 μs |  14,025.8386 μs |    768.8035 μs |      - |      - |      104796 B |
| ExecutionPlanDml                  |  40,146.3000 μs |  34,882.3563 μs |  1,912.0197 μs |      - |      - |      102908 B |
| DebugTraceSelect                  |  39,795.2381 μs |  38,755.5845 μs |  2,124.3244 μs |      - |      - |      103494 B |
| DebugTraceBatch                   |  43,850.7472 μs |   7,276.1590 μs |    398.8308 μs |      - |      - |      103532 B |
| DebugTraceJson                    |       0.6309 μs |       0.6894 μs |      0.0378 μs | 0.0391 |      - |         496 B |
| LastExecutionPlansHistory         |  41,596.6111 μs |  23,025.1327 μs |  1,262.0852 μs |      - |      - |      103599 B |
| Upsert                            |  44,651.7636 μs |  23,859.4056 μs |  1,307.8145 μs |      - |      - |      104155 B |
| StringAggregate                   |  49,597.3758 μs |  29,093.2360 μs |  1,594.6984 μs |      - |      - |      103707 B |
| DateScalar                        |  21,918.6125 μs |  11,259.3562 μs |    617.1633 μs |      - |      - |      102226 B |
| StringAggregateOrdered            |  50,024.9767 μs |  22,898.3369 μs |  1,255.1351 μs |      - |      - |      103764 B |
| StringAggregateDistinct           |  57,825.7000 μs |  46,490.0560 μs |  2,548.2769 μs |      - |      - |      104319 B |
| StringAggregateCustomSeparator    |  47,853.9154 μs | 114,489.1051 μs |  6,275.5342 μs |      - |      - |      103534 B |
| StringAggregateLargeGroup         | 297,878.6333 μs | 658,420.9243 μs | 36,090.2728 μs |      - |      - |      114592 B |
| ParseStringAggregateWithinGroup   |       0.5810 μs |       1.1807 μs |      0.0647 μs | 0.0906 |      - |        1144 B |
| SequenceNextValue                 |  39,114.7692 μs |  41,961.3422 μs |  2,300.0428 μs |      - |      - |      103044 B |
| JsonScalarRead                    |  23,144.0229 μs |  36,655.5943 μs |  2,009.2168 μs |      - |      - |      102386 B |
| JsonPathRead                      |  23,737.1677 μs |  44,324.1081 μs |  2,429.5539 μs |      - |      - |      102424 B |
| ParseJsonExtract                  |       0.4058 μs |       0.3780 μs |      0.0207 μs | 0.0634 |      - |         800 B |
| JsonInsertCast                    |  27,708.4667 μs |  46,482.5545 μs |  2,547.8657 μs |      - |      - |      102384 B |
| TempTableCreateAndUse             |  49,061.8810 μs |  89,433.8594 μs |  4,902.1716 μs |      - |      - |      103566 B |
| TempTableCrossConnectionIsolation |  65,956.9704 μs |  41,906.9497 μs |  2,297.0613 μs |      - |      - |      205207 B |
| ResetVolatileData                 |  20,748.3802 μs |  25,441.3938 μs |  1,394.5286 μs |      - |      - |      101498 B |
| ResetAllVolatileData              |  21,614.9885 μs |  15,443.6499 μs |    846.5186 μs |      - |      - |      101490 B |
| ConnectionReopenAfterClose        |  40,611.6795 μs |  24,665.6625 μs |  1,352.0082 μs |      - |      - |      202177 B |
| FluentSchemaBuild                 |       0.0482 μs |       0.0555 μs |      0.0030 μs | 0.0172 |      - |         216 B |
| FluentSeed100                     |       5.2908 μs |       1.4223 μs |      0.0780 μs | 0.6332 | 0.0153 |        8040 B |
| FluentSeed1000                    |      60.7514 μs |      63.2365 μs |      3.4662 μs | 6.3477 | 1.0986 |       80040 B |
| FluentScenarioCompose             |       1.2567 μs |       0.7087 μs |      0.0388 μs | 0.1049 |      - |        1320 B |
| SchemaSnapshotExport              |  20,145.1406 μs |  10,352.2911 μs |    567.4440 μs |      - |      - |      101176 B |
| SchemaSnapshotToJson              |  21,724.3031 μs |  35,651.0982 μs |  1,954.1570 μs |      - |      - |      101834 B |
| SchemaSnapshotLoadJson            |       1.3879 μs |       0.9213 μs |      0.0505 μs | 0.0343 |      - |         432 B |
| SchemaSnapshotApply               |  21,503.1125 μs |  43,533.5016 μs |  2,386.2181 μs |      - |      - |      104401 B |
| SchemaSnapshotRoundTrip           |  21,253.8302 μs |  15,053.1743 μs |    825.1153 μs |      - |      - |      102172 B |
| SchemaSnapshotCompare             |  23,709.6750 μs |  30,282.0216 μs |  1,659.8598 μs |      - |      - |      102107 B |
| TemporalCurrentTimestamp          |  22,658.7000 μs |  23,782.9300 μs |  1,303.6227 μs |      - |      - |      101962 B |
| TemporalDateAdd                   |  21,461.4313 μs |  17,282.0972 μs |    947.2901 μs |      - |      - |      101993 B |
| TemporalNowWhere                  |  40,458.3083 μs |   3,948.0772 μs |    216.4074 μs |      - |      - |      103123 B |
| TemporalNowOrderBy                |  47,797.6389 μs |  43,926.4071 μs |  2,407.7546 μs |      - |      - |      103267 B |
| TransactionCommit                 |  42,120.7152 μs |  54,635.6286 μs |  2,994.7632 μs |      - |      - |      103171 B |
| TransactionRollback               |  38,594.7381 μs |  38,041.2825 μs |  2,085.1711 μs |      - |      - |      103187 B |
| SavepointCreate                   |  25,956.3344 μs |  28,837.4029 μs |  1,580.6754 μs |      - |      - |      101924 B |
| RollbackToSavepoint               |  47,849.9500 μs |  83,581.6452 μs |  4,581.3920 μs |      - |      - |      103636 B |
| ReleaseSavepoint                  |  24,819.1625 μs |  27,818.9885 μs |  1,524.8526 μs |      - |      - |      102234 B |
| NestedSavepointFlow               |  46,717.3303 μs |  61,647.5832 μs |  3,379.1121 μs |      - |      - |      104013 B |
| TempTableRollback                 |  31,587.9531 μs |  29,323.4628 μs |  1,607.3180 μs |      - |      - |      103605 B |
