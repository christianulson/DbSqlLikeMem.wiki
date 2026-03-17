```

BenchmarkDotNet v0.15.8, Windows 11 (10.0.26200.8037/25H2/2025Update/HudsonValley2)
Intel Core Ultra 9 285H 2.90GHz, 1 CPU, 16 logical and 16 physical cores
.NET SDK 10.0.200
  [Host] : .NET 8.0.25 (8.0.25, 8.0.2526.11203), X64 RyuJIT x86-64-v3

Job=InProcess-PreProvisioned  Toolchain=InProcessNoEmitToolchain  IterationCount=3  
LaunchCount=1  RunStrategy=Throughput  WarmupCount=1  

```
| Method                            | Mean [μs]       | Error [μs]      | StdDev [μs]    | Gen0     | Gen1   | Allocated [B] |
|---------------------------------- |----------------:|----------------:|---------------:|---------:|-------:|--------------:|
| CteSimple                         | 164,242.9400 μs | 452,377.5205 μs | 24,796.3385 μs |        - |      - |       51992 B |
| WindowRowNumber                   | 137,245.4556 μs | 174,737.3399 μs |  9,577.9433 μs |        - |      - |       53952 B |
| WindowLag                         | 132,802.7250 μs | 154,058.8604 μs |  8,444.4860 μs |        - |      - |       53306 B |
| ParseSimpleSelect                 |       0.1143 μs |       0.0477 μs |      0.0026 μs |   0.0286 |      - |         360 B |
| ParseComplexJoin                  |       0.4164 μs |       0.0315 μs |      0.0017 μs |   0.1740 |      - |        2184 B |
| ParseInsertReturning              |       0.2370 μs |       0.0573 μs |      0.0031 μs |   0.0827 |      - |        1040 B |
| ParseOnConflictDoUpdate           |       0.3421 μs |       0.3707 μs |      0.0203 μs |   0.1287 |      - |        1616 B |
| ParseAutoDialectTopLimitFetch     |       0.2180 μs |       0.0694 μs |      0.0038 μs |   0.0515 |      - |         648 B |
| PivotCount                        | 125,855.1500 μs |  79,576.4707 μs |  4,361.8549 μs |        - |      - |       53028 B |
| ReturningInsert                   | 115,957.1133 μs | 201,590.3707 μs | 11,049.8485 μs |        - |      - |       52098 B |
| ReturningUpdate                   | 121,692.0000 μs |  93,010.5108 μs |  5,098.2200 μs |        - |      - |       52894 B |
| MergeBasic                        |  93,678.0600 μs |  17,990.3675 μs |    986.1128 μs |        - |      - |       52603 B |
| PartitionPruningSelect            | 223,490.4556 μs | 103,879.5843 μs |  5,693.9906 μs |        - |      - |       63888 B |
| InsertBatch10                     | 157,993.2222 μs | 124,007.4937 μs |  6,797.2692 μs |        - |      - |       58000 B |
| BatchInsert10                     | 112,300.2167 μs | 181,740.7540 μs |  9,961.8240 μs |        - |      - |       54312 B |
| BatchInsert100                    | 136,260.1267 μs | 139,955.4166 μs |  7,671.4287 μs |        - |      - |       69992 B |
| BatchMixedReadWrite               | 137,063.6083 μs | 178,645.7527 μs |  9,792.1766 μs |        - |      - |       53674 B |
| BatchScalar                       | 139,888.0583 μs |  81,074.4039 μs |  4,443.9617 μs |        - |      - |       53808 B |
| BatchNonQuery                     | 153,197.0583 μs | 327,341.2531 μs | 17,942.6787 μs |        - |      - |       54416 B |
| BatchReaderMultiResult            | 125,895.0417 μs |  16,854.1949 μs |    923.8353 μs |        - |      - |       53414 B |
| BatchTransactionControl           | 142,530.6833 μs | 122,604.2218 μs |  6,720.3511 μs |        - |      - |       52460 B |
| ParseMultiStatementBatch          |       0.4294 μs |       0.1104 μs |      0.0061 μs |   0.1979 | 0.0005 |        2488 B |
| RowCountInBatch                   | 144,832.1333 μs |  89,690.6016 μs |  4,916.2445 μs |        - |      - |       52698 B |
| RowCountAfterInsert               | 109,313.7417 μs |  69,261.5577 μs |  3,796.4597 μs |        - |      - |       51330 B |
| RowCountAfterUpdate               | 123,692.4067 μs |  59,165.1570 μs |  3,243.0419 μs |        - |      - |       51674 B |
| RowCountAfterSelect               | 123,306.1933 μs | 123,154.1452 μs |  6,750.4943 μs |        - |      - |       52862 B |
| ConnectionOpen                    |   7,251.4592 μs |   6,754.6907 μs |    370.2474 μs |        - |      - |       49106 B |
| CreateSchema                      | 170,606.8889 μs | 312,546.2332 μs | 17,131.7138 μs |        - |      - |       52016 B |
| InsertSingle                      |  65,498.9259 μs |  48,950.0333 μs |  2,683.1165 μs |        - |      - |       51968 B |
| InsertBatch100                    | 598,319.7333 μs | 949,261.9231 μs | 52,032.2494 μs |        - |      - |      114736 B |
| InsertBatch100Parallel            | 241,722.5222 μs | 191,759.4120 μs | 10,510.9805 μs | 333.3333 |      - |     5537451 B |
| SelectByPk                        | 115,895.8733 μs |  68,190.2584 μs |  3,737.7382 μs |        - |      - |       51941 B |
| SelectJoin                        | 249,172.5778 μs | 324,903.9529 μs | 17,809.0821 μs |        - |      - |       54856 B |
| UpdateByPk                        | 125,400.4067 μs |  94,190.1186 μs |  5,162.8783 μs |        - |      - |       52786 B |
| DeleteByPk                        | 152,096.4083 μs | 507,293.1321 μs | 27,806.4485 μs |        - |      - |       53392 B |
| ExecutionPlan                     | 153,040.6000 μs | 277,375.6072 μs | 15,203.8931 μs |        - |      - |       52480 B |
| ExecutionPlanSelect               | 119,727.3733 μs |  34,174.5626 μs |  1,873.2231 μs |        - |      - |       52147 B |
| ExecutionPlanJoin                 | 227,857.1667 μs | 213,416.6721 μs | 11,698.0880 μs |        - |      - |       54632 B |
| ExecutionPlanDml                  | 113,796.2917 μs |  30,699.1276 μs |  1,682.7228 μs |        - |      - |       51518 B |
| DebugTraceSelect                  | 118,681.9267 μs | 113,563.9840 μs |  6,224.8252 μs |        - |      - |       52269 B |
| DebugTraceBatch                   | 138,220.3467 μs | 132,807.1683 μs |  7,279.6091 μs |        - |      - |       52445 B |
| DebugTraceJson                    |       0.2583 μs |       0.1391 μs |      0.0076 μs |   0.0367 |      - |         464 B |
| LastExecutionPlansHistory         | 114,024.9533 μs |  65,616.1578 μs |  3,596.6430 μs |        - |      - |       52882 B |
| StringAggregateOrdered            | 134,353.1750 μs |  91,018.2353 μs |  4,989.0166 μs |        - |      - |       53306 B |
| StringAggregateDistinct           | 132,097.5833 μs |  68,588.8532 μs |  3,759.5865 μs |        - |      - |       53746 B |
| StringAggregateCustomSeparator    | 124,957.2267 μs | 147,655.2751 μs |  8,093.4839 μs |        - |      - |       52840 B |
| StringAggregateLargeGroup         | 659,513.9667 μs | 805,457.0053 μs | 44,149.8165 μs |        - |      - |       85800 B |
| ParseStringAggregateWithinGroup   |       0.2521 μs |       0.1701 μs |      0.0093 μs |   0.0911 |      - |        1144 B |
| Upsert                            | 130,297.9500 μs | 196,121.7499 μs | 10,750.0949 μs |        - |      - |       52676 B |
| StringAggregate                   | 138,468.7583 μs | 229,548.6135 μs | 12,582.3341 μs |        - |      - |       53436 B |
| DateScalar                        |   7,143.4767 μs |   3,802.2543 μs |    208.4144 μs |        - |      - |       49882 B |
| JsonScalarRead                    |   8,173.0117 μs |   8,867.8768 μs |    486.0783 μs |        - |      - |       50018 B |
| JsonPathRead                      |   7,887.7064 μs |   7,684.7047 μs |    421.2246 μs |        - |      - |       50050 B |
| ParseJsonExtract                  |       0.1798 μs |       0.0173 μs |      0.0010 μs |   0.0637 |      - |         800 B |
| JsonInsertCast                    |   7,498.2056 μs |   2,589.1347 μs |    141.9192 μs |        - |      - |       50015 B |
| TempTableCreateAndUse             | 117,070.9867 μs | 149,102.3618 μs |  8,172.8036 μs |        - |      - |       52062 B |
| TempTableCrossConnectionIsolation | 118,817.9250 μs |  74,658.2983 μs |  4,092.2733 μs |        - |      - |      101190 B |
| ResetVolatileData                 |   7,198.5112 μs |   4,690.9423 μs |    257.1264 μs |        - |      - |       49109 B |
| ResetAllVolatileData              |   7,163.0927 μs |   2,575.2658 μs |    141.1590 μs |        - |      - |       49106 B |
| ConnectionReopenAfterClose        |  13,730.7156 μs |  20,628.3637 μs |  1,130.7102 μs |        - |      - |       88828 B |
| FluentSchemaBuild                 |       0.0229 μs |       0.0078 μs |      0.0004 μs |   0.0172 |      - |         216 B |
| FluentSeed100                     |       3.5500 μs |       5.6710 μs |      0.3108 μs |   0.6371 | 0.0153 |        8040 B |
| FluentSeed1000                    |      33.9303 μs |      12.0253 μs |      0.6591 μs |   6.3477 | 1.1597 |       80040 B |
| FluentScenarioCompose             |       0.7584 μs |       0.0265 μs |      0.0015 μs |   0.1049 |      - |        1320 B |
| SchemaSnapshotExport              |   7,745.0723 μs |   5,600.0926 μs |    306.9600 μs |        - |      - |       49137 B |
| SchemaSnapshotToJson              |   7,932.0568 μs |   7,342.1775 μs |    402.4495 μs |        - |      - |       49296 B |
| SchemaSnapshotLoadJson            |       0.5743 μs |       0.1252 μs |      0.0069 μs |   0.0286 |      - |         368 B |
| SchemaSnapshotApply               |   8,778.9206 μs |   8,101.9759 μs |    444.0966 μs |        - |      - |       51476 B |
| SchemaSnapshotRoundTrip           |   7,845.2745 μs |   1,917.9172 μs |    105.1275 μs |        - |      - |       49612 B |
| SchemaSnapshotCompare             |   7,760.4367 μs |   3,147.0140 μs |    172.4985 μs |        - |      - |       49509 B |
| TemporalCurrentTimestamp          |   8,484.8781 μs |   9,804.9460 μs |    537.4422 μs |        - |      - |       49908 B |
| TemporalDateAdd                   |   8,359.7797 μs |  10,030.5639 μs |    549.8091 μs |        - |      - |       49924 B |
| TemporalNowWhere                  | 101,782.4267 μs | 200,662.3863 μs | 10,998.9825 μs |        - |      - |       51976 B |
| TemporalNowOrderBy                |  99,869.1200 μs |  57,447.0151 μs |  3,148.8648 μs |        - |      - |       52894 B |
| SavepointCreate                   |   8,798.5771 μs |  10,722.3137 μs |    587.7262 μs |        - |      - |       50137 B |
| RollbackToSavepoint               | 100,775.7389 μs |  76,027.1796 μs |  4,167.3063 μs |        - |      - |       54212 B |
| ReleaseSavepoint                  |   9,428.3703 μs |   8,664.0536 μs |    474.9060 μs |        - |      - |       50657 B |
| NestedSavepointFlow               | 101,535.4533 μs | 173,035.1062 μs |  9,484.6381 μs |        - |      - |       55952 B |
| TempTableRollback                 | 120,670.4267 μs | 110,463.4711 μs |  6,054.8756 μs |        - |      - |       52552 B |
| TransactionCommit                 | 104,716.3933 μs | 119,415.0881 μs |  6,545.5440 μs |        - |      - |       52626 B |
| TransactionRollback               | 103,962.4800 μs |  32,279.0071 μs |  1,769.3213 μs |        - |      - |       52573 B |
