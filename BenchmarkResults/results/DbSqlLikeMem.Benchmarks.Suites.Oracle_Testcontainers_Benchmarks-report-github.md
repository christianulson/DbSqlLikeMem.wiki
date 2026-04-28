```

BenchmarkDotNet v0.15.8, Windows 11 (10.0.26200.8246/25H2/2025Update/HudsonValley2)
Intel Core Ultra 9 285H 2.90GHz, 1 CPU, 16 logical and 16 physical cores
.NET SDK 10.0.202
  [Host]         : .NET 8.0.26 (8.0.26, 8.0.2626.16921), X64 RyuJIT x86-64-v3
  PreProvisioned : .NET 8.0.26 (8.0.26, 8.0.2626.16921), X64 RyuJIT x86-64-v3

Job=PreProvisioned  InvocationCount=1  IterationCount=3  
LaunchCount=1  RunStrategy=Throughput  UnrollFactor=1  
WarmupCount=1  

```
| Method                            | Mean [μs]       | Error [μs]        | StdDev [μs]     | Median [μs]     | Gen0      | Allocated [B] |
|---------------------------------- |----------------:|------------------:|----------------:|----------------:|----------:|--------------:|
| CteSimple                         |   1,948.6333 μs |     5,579.3138 μs |     305.8210 μs |   2,054.7000 μs |         - |       73216 B |
| WindowRowNumber                   |   1,741.8000 μs |     3,758.4499 μs |     206.0133 μs |   1,651.8000 μs |         - |       74616 B |
| WindowLag                         |   1,113.6000 μs |     6,012.5921 μs |     329.5705 μs |     994.8000 μs |         - |       74080 B |
| WindowLead                        |   1,075.1000 μs |     3,636.3803 μs |     199.3223 μs |     990.3000 μs |         - |       74096 B |
| WindowRankDenseRank               |      59.9333 μs |       451.5693 μs |      24.7520 μs |      60.3000 μs |         - |        4424 B |
| WindowFirstLastValue              |      71.0000 μs |       664.7553 μs |      36.4375 μs |      59.5000 μs |         - |        4584 B |
| WindowNtile                       |      69.8333 μs |       599.5980 μs |      32.8660 μs |      60.7000 μs |         - |        4088 B |
| WindowPercentRankCumeDist         |      77.7333 μs |       514.4773 μs |      28.2002 μs |      83.2000 μs |         - |        5392 B |
| WindowNthValue                    |      66.8667 μs |       583.6974 μs |      31.9944 μs |      62.8000 μs |         - |        4248 B |
| SelectExistsPredicate             |   1,713.9167 μs |     1,702.8679 μs |      93.3399 μs |   1,766.3500 μs |         - |       74480 B |
| SelectNotExistsPredicate          |   1,560.3500 μs |     3,579.5750 μs |     196.2086 μs |   1,480.7500 μs |         - |       74352 B |
| SelectLeftJoinAntiJoin            |   1,501.7333 μs |     8,036.8637 μs |     440.5276 μs |   1,598.4000 μs |         - |       74344 B |
| SelectCorrelatedCount             |   1,299.2667 μs |     3,104.6905 μs |     170.1786 μs |   1,210.1000 μs |         - |       75936 B |
| SelectScalarCaseMatrix            |   1,601.4667 μs |     7,364.1600 μs |     403.6545 μs |   1,616.3000 μs |         - |      102752 B |
| GroupByHaving                     |   1,363.9000 μs |     5,584.4381 μs |     306.1019 μs |   1,461.1000 μs |         - |       73768 B |
| UnionAllProjection                |     955.8667 μs |     3,328.2872 μs |     182.4347 μs |     931.4000 μs |         - |       73576 B |
| UnionDistinctProjection           |   1,456.5667 μs |     7,300.1869 μs |     400.1479 μs |   1,346.6000 μs |         - |       73712 B |
| DistinctProjection                |   1,274.6667 μs |     8,045.9066 μs |     441.0233 μs |   1,079.5000 μs |         - |       73272 B |
| MultiJoinAggregate                |   1,644.2000 μs |     4,194.5088 μs |     229.9152 μs |   1,601.7000 μs |         - |       76416 B |
| SelectScalarSubquery              |   1,162.3833 μs |     4,797.2722 μs |     262.9547 μs |   1,082.7500 μs |         - |       73352 B |
| SelectInSubquery                  |   1,674.4667 μs |     2,067.7538 μs |     113.3406 μs |   1,720.8000 μs |         - |       74400 B |
| SelectNotInSubquery               |   1,728.8000 μs |     5,407.1024 μs |     296.3815 μs |   1,570.9000 μs |         - |       74264 B |
| SelectBetweenLikeOrderByMatrix    |   1,258.9667 μs |     4,456.0584 μs |     244.2516 μs |   1,209.4000 μs |         - |       81232 B |
| CrossApplyProjection              |   1,363.2333 μs |     6,384.7140 μs |     349.9677 μs |   1,166.2000 μs |         - |       75560 B |
| OuterApplyProjection              |   1,435.0833 μs |     4,581.1024 μs |     251.1057 μs |   1,338.4500 μs |         - |       75736 B |
| PagedNameProjection               |   1,218.8667 μs |     2,929.2002 μs |     160.5593 μs |   1,229.4000 μs |         - |       80840 B |
| ParseSimpleSelect                 |       6.3000 μs |        25.8649 μs |       1.4177 μs |       6.8000 μs |         - |         360 B |
| ParseComplexJoin                  |       8.9000 μs |        15.5874 μs |       0.8544 μs |       9.0000 μs |         - |        2184 B |
| ParseInsertReturning              |       8.1333 μs |        13.1978 μs |       0.7234 μs |       8.5000 μs |         - |        1040 B |
| ParseOnConflictDoUpdate           |       8.8500 μs |        90.2834 μs |       4.9487 μs |       9.6500 μs |         - |        1616 B |
| ParseAutoDialectTopLimitFetch     |       3.9333 μs |        33.9026 μs |       1.8583 μs |       3.4000 μs |         - |         648 B |
| PivotCount                        |     937.9333 μs |     2,061.6588 μs |     113.0065 μs |     969.5000 μs |         - |       73560 B |
| ReturningInsert                   | 181,503.5333 μs | 2,416,968.8614 μs | 132,482.2195 μs | 108,705.2000 μs |         - |       91032 B |
| ReturningUpdate                   | 148,225.4333 μs | 1,215,511.1648 μs |  66,626.2688 μs | 110,047.7000 μs |         - |       98160 B |
| MergeBasic                        | 159,453.5833 μs | 1,314,711.8408 μs |  72,063.7926 μs | 130,259.9500 μs |         - |      100000 B |
| PartitionPruningSelect            |   1,319.7833 μs |     7,334.8481 μs |     402.0478 μs |   1,233.8500 μs |         - |       74208 B |
| InsertBatch10                     | 240,705.7667 μs | 1,325,484.2971 μs |  72,654.2673 μs | 277,247.9000 μs |         - |      128128 B |
| BatchInsert10                     | 192,994.6000 μs | 1,284,816.6975 μs |  70,425.1389 μs | 229,643.2000 μs |         - |       93080 B |
| BatchInsert100                    | 181,880.4500 μs | 1,181,665.9372 μs |  64,771.0976 μs | 211,513.9500 μs |         - |      114880 B |
| BatchMixedReadWrite               | 250,423.3333 μs | 1,249,623.5897 μs |  68,496.0859 μs | 277,676.0000 μs |         - |       98608 B |
| BatchScalar                       | 183,940.9000 μs | 1,102,035.6516 μs |  60,406.2930 μs | 217,499.3000 μs |         - |      299000 B |
| BatchNonQuery                     | 148,810.1667 μs | 1,130,754.5884 μs |  61,980.4748 μs | 113,734.9000 μs |         - |      102120 B |
| BatchReaderMultiResult            | 187,533.6667 μs | 1,386,405.7364 μs |  75,993.5769 μs | 220,899.2000 μs |         - |      297904 B |
| BatchTransactionControl           | 179,655.6000 μs | 1,260,656.2006 μs |  69,100.8205 μs | 207,816.5000 μs |         - |       22824 B |
| ParseMultiStatementBatch          |       7.7000 μs |        62.7489 μs |       3.4395 μs |       7.1000 μs |         - |        2488 B |
| RowCountInBatch                   | 171,726.1000 μs | 1,113,479.3318 μs |  61,033.5597 μs | 204,492.5000 μs |         - |       94088 B |
| ConnectionOpen                    |  41,675.9000 μs |     9,008.2764 μs |     493.7740 μs |  41,529.2000 μs |         - |     1284760 B |
| CreateSchema                      |  40,612.2000 μs |   172,374.9368 μs |   9,448.4520 μs |  35,446.6000 μs |         - |       11424 B |
| InsertSingle                      | 143,954.3667 μs | 1,193,485.9267 μs |  65,418.9911 μs | 109,252.2000 μs |         - |       91032 B |
| InsertCustomStartId               | 215,698.5333 μs |   376,732.5469 μs |  20,649.9822 μs | 227,420.8000 μs |         - |      302112 B |
| InsertBatch100                    | 643,403.8000 μs | 1,298,121.9654 μs |  71,154.4455 μs | 636,702.1000 μs |         - |      503344 B |
| InsertBatch100Parallel            | 415,948.7167 μs | 7,384,660.1056 μs | 404,778.1404 μs | 183,602.2500 μs | 1000.0000 |    35495304 B |
| SelectByPk                        |   4,324.1667 μs |    15,696.9990 μs |     860.4055 μs |   3,923.8000 μs |         - |       72968 B |
| SelectJoin                        |   2,173.1333 μs |     6,986.5336 μs |     382.9555 μs |   2,039.5000 μs |         - |       73240 B |
| UpdateByPk                        | 183,836.6833 μs | 1,097,719.2311 μs |  60,169.6954 μs | 209,060.9500 μs |         - |       98160 B |
| UpdateDeleteRoundTrip             | 164,071.1333 μs | 1,436,586.2356 μs |  78,744.1394 μs | 129,932.5000 μs |         - |      308104 B |
| DeleteByPk                        | 128,582.2167 μs | 1,041,928.1873 μs |  57,111.6000 μs | 105,157.8500 μs |         - |       98568 B |
| ParameterProjection               |  43,247.4333 μs |   133,467.3879 μs |   7,315.7979 μs |  39,644.8000 μs |         - |      132184 B |
| ParameterInsertSingle             | 153,976.0333 μs | 1,257,167.1713 μs |  68,909.5751 μs | 117,857.3000 μs |         - |      122872 B |
| ParameterSelectByNameMatrix       |   1,785.3333 μs |     6,049.5021 μs |     331.5936 μs |   1,621.0000 μs |         - |       92528 B |
| ParameterSelectByIdMatrix         |   1,943.6333 μs |     5,552.0948 μs |     304.3291 μs |   1,785.1000 μs |         - |       93248 B |
| ParameterRoundTripMatrix          | 186,374.9667 μs | 1,197,818.6718 μs |  65,656.4835 μs | 207,122.7000 μs |         - |       89736 B |
| ParameterTypeMatrix               |  46,111.7667 μs |    20,169.0823 μs |   1,105.5355 μs |  45,937.2000 μs |         - |      170488 B |
| ParameterDateCurrencyMatrix       |  42,579.9333 μs |    16,774.9850 μs |     919.4935 μs |  42,384.3000 μs |         - |      116816 B |
| TypedFieldStorageMatrix           | 181,277.7500 μs |   917,828.7840 μs |  50,309.2929 μs | 193,220.3500 μs |         - |      377080 B |
| TypedFieldFunctionMatrix          | 182,660.4500 μs | 1,330,200.8542 μs |  72,912.7977 μs | 216,694.5500 μs |         - |      180408 B |
| TypedFieldCalculationMatrix       | 246,114.2833 μs |   728,044.2806 μs |  39,906.5639 μs | 224,216.1500 μs |         - |      173664 B |
| TypedFieldAndFunctionBlend        | 243,207.3667 μs | 1,130,382.9065 μs |  61,960.1017 μs | 277,883.3000 μs |         - |     1688704 B |
| TypedFieldCompoundPredicateMatrix | 203,847.7333 μs |   508,664.9929 μs |  27,881.6448 μs | 210,818.8000 μs |         - |      103056 B |
| TypedFieldCastCalculationMatrix   | 173,856.5000 μs | 1,145,637.4777 μs |  62,796.2562 μs | 203,742.3000 μs |         - |      178440 B |
| TypedFieldNullComparisonMatrix    | 178,918.3500 μs |   975,099.4785 μs |  53,448.4930 μs | 202,887.4500 μs |         - |      167280 B |
| TypedFieldTextLengthMatrix        | 205,044.5167 μs | 1,056,589.3963 μs |  57,915.2303 μs | 233,083.7500 μs |         - |      171088 B |
| TypedFieldTextCaseMatrix          | 199,376.1667 μs | 1,375,124.3004 μs |  75,375.2034 μs | 242,841.4000 μs |         - |      190056 B |
| TypedFieldPredicateMatrix         | 204,247.8500 μs | 1,506,226.2313 μs |  82,561.3426 μs | 209,217.2500 μs |         - |      150624 B |
| StoredProcedureCall               |       0.5333 μs |         7.3731 μs |       0.4041 μs |       0.6000 μs |         - |             - |
| RowCountAfterInsert               | 167,331.3667 μs | 1,170,866.8770 μs |  64,179.1647 μs | 198,071.2000 μs |         - |       20560 B |
| RowCountAfterUpdate               | 187,943.4167 μs | 1,495,320.4800 μs |  81,963.5616 μs | 230,251.7500 μs |         - |       28664 B |
| RowCountAfterSelect               |   2,332.2000 μs |     6,119.1765 μs |     335.4127 μs |   2,183.9000 μs |         - |       19928 B |
| ExecutionPlan                     |   1,428.3000 μs |     6,219.1502 μs |     340.8926 μs |   1,304.0000 μs |         - |       73208 B |
| ExecutionPlanSelect               |   1,523.2333 μs |     3,121.1018 μs |     171.0781 μs |   1,537.2000 μs |         - |       73208 B |
| ExecutionPlanJoin                 |   1,061.8000 μs |     3,752.6978 μs |     205.6980 μs |     959.4000 μs |         - |       73880 B |
| ExecutionPlanDml                  |   5,229.8500 μs |    11,872.3459 μs |     650.7633 μs |   4,962.2500 μs |         - |        5288 B |
| DebugTraceSelect                  |   1,144.1000 μs |     2,804.9574 μs |     153.7492 μs |   1,200.1000 μs |         - |       74264 B |
| DebugTraceBatch                   |  15,936.6333 μs |    16,462.8557 μs |     902.3847 μs |  16,020.6000 μs |         - |       17424 B |
| DebugTraceJson                    |      50.4667 μs |       194.5874 μs |      10.6660 μs |      53.2000 μs |         - |       17368 B |
| LastExecutionPlansHistory         |   2,587.6667 μs |     4,358.2464 μs |     238.8902 μs |   2,668.7000 μs |         - |      277408 B |
| Upsert                            | 200,576.3667 μs | 1,090,665.7290 μs |  59,783.0691 μs | 233,600.9000 μs |         - |      100000 B |
| StringAggregate                   |   1,399.9333 μs |     5,126.7215 μs |     281.0129 μs |   1,270.0000 μs |         - |       73616 B |
| DateScalar                        |   1,956.7000 μs |    10,488.7486 μs |     574.9237 μs |   1,838.9000 μs |         - |       72928 B |
| StringAggregateOrdered            |   2,059.7667 μs |     3,875.8600 μs |     212.4490 μs |   2,009.0000 μs |         - |       73616 B |
| StringAggregateDistinct           |   1,933.8333 μs |     3,039.8730 μs |     166.6257 μs |   1,870.7000 μs |         - |       73800 B |
| StringAggregateCustomSeparator    |   1,765.0333 μs |     3,692.8919 μs |     202.4199 μs |   1,875.9000 μs |         - |       73584 B |
| StringAggregateLargeGroup         |   1,843.6667 μs |     7,005.5739 μs |     383.9991 μs |   1,700.9000 μs |         - |       77120 B |
| ParseStringAggregateWithinGroup   |       9.2667 μs |        71.1583 μs |       3.9004 μs |      11.0000 μs |         - |        1144 B |
| SequenceNextValue                 |   2,828.7000 μs |     7,268.3822 μs |     398.4046 μs |   2,632.0000 μs |         - |      276840 B |
| JsonScalarRead                    |   2,082.5333 μs |     8,338.8303 μs |     457.0794 μs |   1,969.9000 μs |         - |       73256 B |
| JsonPathRead                      |   2,171.5667 μs |    10,129.7299 μs |     555.2447 μs |   1,982.3000 μs |         - |       73360 B |
| JsonTypedFieldMatrix              | 200,554.0333 μs | 1,293,209.9982 μs |  70,885.2040 μs | 238,465.8000 μs |         - |      210160 B |
| ParseJsonExtract                  |       6.0000 μs |        63.8530 μs |       3.5000 μs |       4.5000 μs |         - |         800 B |
| JsonInsertCast                    |   1,734.7833 μs |     7,239.8099 μs |     396.8384 μs |   1,713.2500 μs |         - |       73224 B |
| CreateTableWithFK                 |  85,098.2667 μs |    16,102.2232 μs |     882.6172 μs |  85,459.7000 μs |         - |       21376 B |
| CreateTableWithFKInsert           |  83,783.2000 μs |    70,745.4569 μs |   3,877.7972 μs |  84,693.6000 μs |         - |       21488 B |
| DropTable                         |  46,101.1667 μs |   109,289.1040 μs |   5,990.5046 μs |  45,378.8000 μs |         - |       11320 B |
| TempTableCreateAndUse             |  19,040.7000 μs |     8,948.3447 μs |     490.4890 μs |  19,011.8000 μs |         - |      367632 B |
| TempTableCrossConnectionIsolation |  67,097.0667 μs |    56,077.8919 μs |   3,073.8185 μs |  65,328.3000 μs |         - |     1433712 B |
| ResetVolatileData                 | 109,255.3333 μs |    87,752.0186 μs |   4,809.9843 μs | 108,465.1000 μs |         - |     2566816 B |
| ResetAllVolatileData              |  98,097.2167 μs |    44,010.7240 μs |   2,412.3763 μs |  97,212.9500 μs |         - |     2566808 B |
| ConnectionReopenAfterClose        |  84,797.7000 μs |    50,048.2570 μs |   2,743.3139 μs |  85,104.7000 μs |         - |     2565808 B |
| FluentSchemaBuild                 |       4.0500 μs |        21.0397 μs |       1.1533 μs |       3.6500 μs |         - |         216 B |
| FluentSeed100                     |      19.6167 μs |        63.8878 μs |       3.5019 μs |      17.8500 μs |         - |        8040 B |
| FluentSeed1000                    |      90.8833 μs |       632.8030 μs |      34.6861 μs |      75.8500 μs |         - |       80040 B |
| FluentScenarioCompose             |       9.0333 μs |        58.6454 μs |       3.2146 μs |       7.7000 μs |         - |        1320 B |
| SchemaSnapshotExport              |      39.9000 μs |       126.5673 μs |       6.9376 μs |      37.1000 μs |         - |         192 B |
| SchemaSnapshotToJson              |      57.4333 μs |       182.8594 μs |      10.0231 μs |      52.0000 μs |         - |         280 B |
| SchemaSnapshotLoadJson            |      29.0333 μs |        67.6823 μs |       3.7099 μs |      29.8000 μs |         - |         400 B |
| SchemaSnapshotApply               |      36.5333 μs |       339.3251 μs |      18.5996 μs |      38.1000 μs |         - |         192 B |
| SchemaSnapshotRoundTrip           |      74.5833 μs |       703.4471 μs |      38.5583 μs |      60.7500 μs |         - |        1040 B |
| SchemaSnapshotCompare             |     103.7000 μs |       613.2089 μs |      33.6121 μs |     120.5000 μs |         - |        4816 B |
| TemporalCurrentTimestamp          |   2,353.6333 μs |     6,841.3902 μs |     374.9997 μs |   2,266.9000 μs |         - |       72928 B |
| TemporalDateAdd                   |   1,874.9333 μs |     8,742.3474 μs |     479.1976 μs |   1,768.8000 μs |         - |       72840 B |
| TemporalNowWhere                  |   1,419.3000 μs |     3,033.4456 μs |     166.2734 μs |   1,470.3000 μs |         - |       73088 B |
| TemporalNowOrderBy                |   2,691.3833 μs |     2,019.2614 μs |     110.6825 μs |   2,638.8500 μs |         - |       73104 B |
| TemporalFieldMatrix               | 178,620.7333 μs | 1,245,671.9981 μs |  68,279.4858 μs | 143,912.6000 μs |         - |      163008 B |
| TemporalComparisonMatrix          | 167,427.6333 μs | 1,045,799.3190 μs |  57,323.7898 μs | 139,953.7000 μs |         - |      170880 B |
| TemporalArithmeticMatrix          | 214,155.2667 μs | 1,629,014.8432 μs |  89,291.8008 μs | 219,822.8000 μs |         - |      180576 B |
| TransactionCommit                 | 161,990.4500 μs | 1,421,485.4240 μs |  77,916.4130 μs | 117,062.3500 μs |         - |       88264 B |
| TransactionRollback               | 163,212.8000 μs | 1,108,257.4485 μs |  60,747.3306 μs | 135,704.1000 μs |         - |       88760 B |
| TransactionalUpdateDeleteCommit   | 181,213.8000 μs | 1,327,501.0858 μs |  72,764.8143 μs | 156,935.3000 μs |         - |      306336 B |
| ParameterTransactionCommit        | 238,443.5333 μs | 1,587,928.4251 μs |  87,039.7156 μs | 280,320.2000 μs |         - |      220456 B |
| ParameterTransactionRollback      | 184,315.5667 μs | 1,778,618.4909 μs |  97,492.0816 μs | 130,618.2000 μs |         - |      350904 B |
| SavepointCreate                   |   2,433.8333 μs |     4,122.9361 μs |     225.9920 μs |   2,521.2000 μs |         - |        2632 B |
| RollbackToSavepoint               | 198,713.5500 μs | 1,165,477.4786 μs |  63,883.7536 μs | 199,346.7500 μs |         - |       90744 B |
| ReleaseSavepoint                  |       1.7000 μs |        15.9045 μs |       0.8718 μs |       1.3000 μs |         - |             - |
| NestedSavepointFlow               | 162,238.5000 μs | 1,304,288.9247 μs |  71,492.4774 μs | 126,145.8000 μs |         - |       92656 B |
| TempTableRollback                 |   9,800.9333 μs |    20,907.3754 μs |   1,146.0038 μs |   9,323.9000 μs |         - |       81936 B |
