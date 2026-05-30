```

BenchmarkDotNet v0.15.8, Windows 11 (10.0.26200.8524/25H2/2025Update/HudsonValley2)
Intel Core Ultra 9 285H 2.90GHz, 1 CPU, 16 logical and 16 physical cores
.NET SDK 10.0.300
  [Host]              : .NET 8.0.27 (8.0.27, 8.0.2726.22922), X64 RyuJIT x86-64-v3
  Full-PreProvisioned : .NET 8.0.27 (8.0.27, 8.0.2726.22922), X64 RyuJIT x86-64-v3

Job=Full-PreProvisioned  InvocationCount=1  IterationCount=5  
LaunchCount=1  RunStrategy=Throughput  UnrollFactor=1  
WarmupCount=1  

```
| Method                                  | Mean [μs]      | Error [μs]      | StdDev [μs]     | Median [μs]    | Gen0      | Gen1      | Gen2      | Allocated [B] |
|---------------------------------------- |---------------:|----------------:|----------------:|---------------:|----------:|----------:|----------:|--------------:|
| CteSimple                               |    445.5400 μs |     340.7364 μs |      88.4882 μs |    480.7000 μs |         - |         - |         - |       47720 B |
| SelectCteSimple                         |    367.2200 μs |      95.6036 μs |      24.8279 μs |    363.5000 μs |         - |         - |         - |       47720 B |
| WindowRowNumber                         |    593.2750 μs |     507.8091 μs |      78.5840 μs |    620.6000 μs |         - |         - |         - |       56936 B |
| WindowLag                               |    497.8250 μs |     361.6703 μs |      55.9689 μs |    498.8500 μs |         - |         - |         - |       61168 B |
| SelectExistsPredicate                   |    738.9500 μs |     393.4211 μs |     102.1702 μs |    763.4500 μs |         - |         - |         - |      115728 B |
| SelectNotExistsPredicate                |    703.9500 μs |     415.8502 μs |     107.9950 μs |    699.9500 μs |         - |         - |         - |      111576 B |
| SelectLeftJoinAntiJoin                  |    808.4400 μs |     207.9424 μs |      54.0020 μs |    786.0000 μs |         - |         - |         - |      192008 B |
| SelectCorrelatedCount                   |  1,434.4800 μs |     972.9275 μs |     252.6662 μs |  1,443.1000 μs |         - |         - |         - |      147552 B |
| SelectScalarCaseMatrix                  |  1,594.9800 μs |     224.4776 μs |      58.2961 μs |  1,589.0000 μs |         - |         - |         - |      266832 B |
| GroupByHaving                           |    555.2800 μs |     244.2616 μs |      63.4340 μs |    513.9000 μs |         - |         - |         - |      180520 B |
| SelectGroupByHaving                     |    768.1200 μs |     367.0788 μs |      95.3292 μs |    739.6000 μs |         - |         - |         - |      180520 B |
| UnionAllProjection                      |    742.0750 μs |     640.1214 μs |      99.0595 μs |    739.3000 μs |         - |         - |         - |       77648 B |
| SelectUnionAllProjection                |    707.9500 μs |     126.3249 μs |      32.8062 μs |    695.6500 μs |         - |         - |         - |       77648 B |
| UnionDistinctProjection                 |    711.9500 μs |     151.7788 μs |      23.4879 μs |    717.2500 μs |         - |         - |         - |       87768 B |
| SelectUnionDistinctProjection           |    912.2500 μs |     623.5300 μs |     161.9287 μs |    830.9500 μs |         - |         - |         - |       87768 B |
| DistinctProjection                      |    515.5500 μs |     434.5169 μs |      67.2420 μs |    538.0500 μs |         - |         - |         - |       51168 B |
| SelectDistinctProjection                |    542.9750 μs |     438.7703 μs |      67.9002 μs |    549.2000 μs |         - |         - |         - |       51168 B |
| MultiJoinAggregate                      |  1,007.8250 μs |     261.4945 μs |      40.4666 μs |  1,015.3500 μs |         - |         - |         - |      248632 B |
| SelectMultiJoinAggregate                |  1,235.8400 μs |     420.0976 μs |     109.0980 μs |  1,204.8000 μs |         - |         - |         - |      248632 B |
| SelectScalarSubquery                    |    779.9000 μs |     104.9564 μs |      27.2568 μs |    786.2000 μs |         - |         - |         - |       70608 B |
| SelectInSubquery                        |  1,111.4400 μs |     852.2728 μs |     221.3326 μs |  1,104.9000 μs |         - |         - |         - |      103488 B |
| SelectNotInSubquery                     |    836.2500 μs |     168.9469 μs |      26.1447 μs |    842.7500 μs |         - |         - |         - |      105912 B |
| SelectBetweenLikeOrderByMatrix          |    710.5200 μs |     656.1025 μs |     170.3877 μs |    690.5000 μs |         - |         - |         - |       70360 B |
| CrossApplyProjection                    |  1,314.6250 μs |     229.9714 μs |      35.5883 μs |  1,314.6000 μs |         - |         - |         - |      323024 B |
| SelectCrossApplyProjection              |  1,177.9500 μs |     190.9577 μs |      29.5509 μs |  1,176.6000 μs |         - |         - |         - |      323024 B |
| OuterApplyProjection                    |    793.2500 μs |     217.3948 μs |      33.6421 μs |    784.9500 μs |         - |         - |         - |      269160 B |
| SelectOuterApplyProjection              |    982.3750 μs |     318.3186 μs |      49.2602 μs |    978.0000 μs |         - |         - |         - |      269160 B |
| PagedNameProjection                     |    445.5000 μs |     336.4945 μs |      52.0729 μs |    459.3000 μs |         - |         - |         - |       64632 B |
| SelectPagedNameProjection               |    485.2500 μs |     453.0148 μs |     117.6465 μs |    454.0500 μs |         - |         - |         - |       64632 B |
| ParseSimpleSelect                       |      3.4750 μs |       9.0372 μs |       1.3985 μs |      3.1000 μs |         - |         - |         - |         360 B |
| ParseComplexJoin                        |     14.7800 μs |      27.2736 μs |       7.0829 μs |     15.6000 μs |         - |         - |         - |        2184 B |
| ParseInsertReturning                    |     13.7100 μs |      16.2951 μs |       4.2318 μs |     13.8500 μs |         - |         - |         - |        1040 B |
| ParseOnConflictDoUpdate                 |     13.1600 μs |      24.7126 μs |       6.4178 μs |     13.9000 μs |         - |         - |         - |        1616 B |
| ParseAutoDialectTopLimitFetch           |     16.7250 μs |      19.3958 μs |       3.0015 μs |     15.4500 μs |         - |         - |         - |         648 B |
| PivotCount                              |    587.6000 μs |      74.1206 μs |      11.4703 μs |    588.8500 μs |         - |         - |         - |       57456 B |
| SelectPivotCount                        |    685.2800 μs |     333.9114 μs |      86.7157 μs |    670.4000 μs |         - |         - |         - |       57456 B |
| ReturningInsert                         |  3,295.9500 μs |   2,074.5486 μs |     538.7537 μs |  3,111.0500 μs |         - |         - |         - |      342696 B |
| BatchReturningInsert                    |  2,870.5250 μs |   1,053.5548 μs |     163.0388 μs |  2,795.5000 μs |         - |         - |         - |      342736 B |
| ReturningUpdate                         |  3,157.0900 μs |     632.7506 μs |     164.3233 μs |  3,221.0500 μs |         - |         - |         - |      399656 B |
| MergeBasic                              |  3,434.0800 μs |     649.9351 μs |     168.7861 μs |  3,442.0000 μs |         - |         - |         - |      443640 B |
| RelationalComposite                     | 11,973.2600 μs |   3,785.2241 μs |     983.0107 μs | 11,573.3000 μs |         - |         - |         - |     2442712 B |
| SelectRelationalComposite               | 10,906.7000 μs |   1,081.6843 μs |     167.3918 μs | 10,972.0500 μs |         - |         - |         - |     2442712 B |
| SelectApplyProjection                   |  1,726.4800 μs |     966.4776 μs |     250.9912 μs |  1,595.5000 μs |         - |         - |         - |      555304 B |
| SelectWindowFunctions                   |  1,144.0900 μs |     538.2429 μs |     139.7800 μs |  1,075.1500 μs |         - |         - |         - |      178320 B |
| SelectScalarSubqueryCaseMatrix          |  1,365.2800 μs |     550.2422 μs |     142.8962 μs |  1,359.7000 μs |         - |         - |         - |      266832 B |
| SelectRangeAndPivot                     |  4,391.2750 μs |   1,147.6352 μs |     177.5978 μs |  4,388.8500 μs |         - |         - |         - |      679232 B |
| InListPredicate                         |    553.8400 μs |     285.3432 μs |      74.1027 μs |    555.2000 μs |         - |         - |         - |       57088 B |
| BetweenPredicate                        |    461.1000 μs |     114.0231 μs |      17.6452 μs |    464.5500 μs |         - |         - |         - |       51552 B |
| LikePredicate                           |    561.3750 μs |     315.8776 μs |      48.8824 μs |    558.2500 μs |         - |         - |         - |       59280 B |
| NotLikePredicate                        |    526.2500 μs |     529.4723 μs |      81.9364 μs |    527.0500 μs |         - |         - |         - |       61200 B |
| NotEqualPredicate                       |    476.3500 μs |     205.4510 μs |      31.7938 μs |    485.0500 μs |         - |         - |         - |       61176 B |
| EqualPredicate                          |    541.5400 μs |     152.9745 μs |      39.7270 μs |    552.8000 μs |         - |         - |         - |       60424 B |
| GreaterThanPredicate                    |    401.4200 μs |     275.1593 μs |      71.4580 μs |    402.6000 μs |         - |         - |         - |       52600 B |
| LessThanPredicate                       |    508.8800 μs |     429.2242 μs |     111.4682 μs |    443.3000 μs |         - |         - |         - |       52600 B |
| GreaterThanOrEqualPredicate             |    457.2600 μs |     320.0707 μs |      83.1213 μs |    409.4000 μs |         - |         - |         - |       52840 B |
| LessThanOrEqualPredicate                |    485.0000 μs |     162.3808 μs |      25.1286 μs |    477.8500 μs |         - |         - |         - |       52840 B |
| NotInSubqueryNull                       | 55,723.9500 μs | 595,143.3195 μs |  92,099.0873 μs | 13,947.3500 μs | 4000.0000 | 4000.0000 | 2000.0000 | 12683825960 B |
| SelectInListPredicate                   |    536.1600 μs |     300.5586 μs |      78.0541 μs |    545.8000 μs |         - |         - |         - |       57088 B |
| SelectBetweenPredicate                  |    577.1800 μs |     241.5134 μs |      62.7203 μs |    577.7000 μs |         - |         - |         - |       51552 B |
| SelectLikePredicate                     |    550.4000 μs |     280.5026 μs |      72.8456 μs |    522.9000 μs |         - |         - |         - |       59280 B |
| SelectNotLikePredicate                  |    606.5800 μs |     290.6358 μs |      75.4772 μs |    601.2000 μs |         - |         - |         - |       61200 B |
| SelectNotEqualPredicate                 |    574.0800 μs |     287.3445 μs |      74.6225 μs |    556.6000 μs |         - |         - |         - |       61176 B |
| SelectEqualPredicate                    |    475.6200 μs |     194.2564 μs |      50.4478 μs |    504.5000 μs |         - |         - |         - |       60424 B |
| SelectGreaterThanPredicate              |    519.5200 μs |     364.6932 μs |      94.7097 μs |    551.2000 μs |         - |         - |         - |       52600 B |
| SelectLessThanPredicate                 |    434.0800 μs |     287.5550 μs |      74.6771 μs |    440.5000 μs |         - |         - |         - |       52600 B |
| SelectGreaterThanOrEqualPredicate       |    488.5000 μs |     301.1172 μs |      78.1992 μs |    484.1000 μs |         - |         - |         - |       52840 B |
| SelectLessThanOrEqualPredicate          |    455.9400 μs |     193.1175 μs |      50.1520 μs |    452.8000 μs |         - |         - |         - |       52840 B |
| SelectNotInSubqueryNull                 | 62,598.9750 μs | 673,886.4736 μs | 104,284.6776 μs | 15,010.1500 μs | 3000.0000 | 3000.0000 | 2000.0000 | 12683825960 B |
| SelectBetweenLikeOrderBy                |    753.5100 μs |     384.9681 μs |      99.9750 μs |    785.6500 μs |         - |         - |         - |       70360 B |
| CteMaterializedHint                     |      6.5250 μs |       6.1389 μs |       0.9500 μs |      6.5000 μs |         - |         - |         - |             - |
| SelectCteMaterializedHint               |      4.5900 μs |      13.4541 μs |       3.4940 μs |      5.6500 μs |         - |         - |         - |             - |
| DistinctOnProjection                    |      4.2600 μs |      11.0487 μs |       2.8693 μs |      3.2000 μs |         - |         - |         - |             - |
| SelectDistinctOnProjection              |      5.8700 μs |      12.4012 μs |       3.2206 μs |      5.3500 μs |         - |         - |         - |             - |
| OrderByNameMatrix                       |    421.5750 μs |     224.1925 μs |      34.6940 μs |    428.1000 μs |         - |         - |         - |       60560 B |
| SelectOrderByName                       |    654.0000 μs |     256.6383 μs |      39.7151 μs |    638.2000 μs |         - |         - |         - |       60560 B |
| SelectOrderByNameMatrix                 |    719.0800 μs |     613.3507 μs |     159.2852 μs |    672.1000 μs |         - |         - |         - |       60560 B |
| OrderByOrdinalMatrix                    |    685.6500 μs |     427.1658 μs |      66.1044 μs |    675.6500 μs |         - |         - |         - |       65224 B |
| SelectOrderByOrdinal                    |    759.9000 μs |     413.9845 μs |     107.5105 μs |    743.2000 μs |         - |         - |         - |       65224 B |
| SelectOrderByOrdinalMatrix              |    688.5600 μs |     614.3753 μs |     159.5513 μs |    651.9000 μs |         - |         - |         - |       65224 B |
| OrderByNameDescendingMatrix             |    601.1600 μs |     473.1074 μs |     122.8645 μs |    538.8000 μs |         - |         - |         - |       61096 B |
| SelectOrderByNameDescending             |    604.8500 μs |     463.3002 μs |     120.3176 μs |    535.3500 μs |         - |         - |         - |       61096 B |
| SelectOrderByNameDescendingMatrix       |    762.3750 μs |     251.0705 μs |      38.8534 μs |    764.4500 μs |         - |         - |         - |       61096 B |
| NamePaginationMatrix                    |  1,219.8250 μs |     403.2410 μs |      62.4020 μs |  1,239.7500 μs |         - |         - |         - |       78392 B |
| SelectNamePaginationMatrix              |    930.8750 μs |     332.0089 μs |      51.3787 μs |    918.0500 μs |         - |         - |         - |       78392 B |
| GroupByNameInitialMatrix                |  2,176.2000 μs |     471.4126 μs |      72.9516 μs |  2,197.0500 μs |         - |         - |         - |      265944 B |
| SelectGroupByNameInitialMatrix          |  2,278.1600 μs |     624.6071 μs |     162.2085 μs |  2,166.2000 μs |         - |         - |         - |      265928 B |
| GroupByNameHavingMatrix                 |    768.8400 μs |     601.7834 μs |     156.2812 μs |    708.7000 μs |         - |         - |         - |       87688 B |
| SelectGroupByNameHaving                 |    761.4000 μs |     348.6683 μs |      90.5481 μs |    725.3000 μs |         - |         - |         - |       87688 B |
| SelectGroupByNameHavingMatrix           |    979.2200 μs |     445.7425 μs |     115.7579 μs |    999.8000 μs |         - |         - |         - |       87688 B |
| GroupByOrdinalMatrix                    |      7.1800 μs |      10.9402 μs |       2.8411 μs |      6.8000 μs |         - |         - |         - |             - |
| SelectGroupByOrdinal                    |      4.9700 μs |       9.4807 μs |       2.4621 μs |      4.9500 μs |         - |         - |         - |             - |
| SelectGroupByOrdinalMatrix              |      5.6400 μs |      12.6680 μs |       3.2898 μs |      6.5000 μs |         - |         - |         - |             - |
| DistinctOrderByOrdinalMatrix            |    483.4600 μs |     171.7294 μs |      44.5976 μs |    461.5000 μs |         - |         - |         - |       69032 B |
| SelectDistinctOrderByOrdinal            |    508.5600 μs |     502.2541 μs |     130.4338 μs |    461.3000 μs |         - |         - |         - |       69032 B |
| SelectDistinctOrderByOrdinalMatrix      |    440.8800 μs |     252.7409 μs |      65.6360 μs |    423.1000 μs |         - |         - |         - |       69032 B |
| DistinctLikeOrderByOrdinalMatrix        |    516.6250 μs |     314.3390 μs |      48.6443 μs |    524.3000 μs |         - |         - |         - |       75840 B |
| SelectDistinctLikeOrderByOrdinal        |    743.6250 μs |     578.9467 μs |      89.5926 μs |    749.0500 μs |         - |         - |         - |       75840 B |
| SelectDistinctLikeOrderByOrdinalMatrix  |    696.5900 μs |     406.6179 μs |     105.5974 μs |    661.8500 μs |         - |         - |         - |       75840 B |
| JoinTypedExpressionMatrix               |  1,665.5250 μs |     416.8828 μs |      64.5131 μs |  1,641.4500 μs |         - |         - |         - |      326544 B |
| JoinNullAggregateMatrix                 |  1,931.8400 μs |     915.5975 μs |     237.7778 μs |  2,043.5000 μs |         - |         - |         - |      348080 B |
| JoinCastNullMatrix                      |  1,398.7250 μs |     387.1792 μs |      59.9164 μs |  1,400.4500 μs |         - |         - |         - |      324128 B |
| JoinCastTextComparisonMatrix            |  1,616.6000 μs |     828.2846 μs |     215.1029 μs |  1,547.5000 μs |         - |         - |         - |      342728 B |
| JoinHavingCastMatrix                    |  2,527.6000 μs |     375.6601 μs |      58.1338 μs |  2,551.7000 μs |         - |         - |         - |      345088 B |
| JoinLengthNumericMatrix                 |  1,834.2600 μs |   1,041.8674 μs |     270.5696 μs |  1,747.4000 μs |         - |         - |         - |      362736 B |
| JoinTextCaseLengthMatrix                |  1,494.7000 μs |     773.2635 μs |     119.6634 μs |  1,480.6000 μs |         - |         - |         - |      342024 B |
| JoinDistinctCaseMatrix                  |  1,093.1750 μs |     444.3420 μs |      68.7624 μs |  1,096.2000 μs |         - |         - |         - |      295880 B |
| JoinDistinctHavingMatrix                |  1,641.9750 μs |     393.1016 μs |      60.8329 μs |  1,622.9500 μs |         - |         - |         - |      345984 B |
| SelectJoinTypedExpressionMatrix         |  1,537.5000 μs |     527.0831 μs |      81.5667 μs |  1,529.6500 μs |         - |         - |         - |      326544 B |
| SelectJoinNullAggregateMatrix           |  1,822.9700 μs |     868.1511 μs |     225.4561 μs |  1,750.7500 μs |         - |         - |         - |      348080 B |
| SelectJoinCastNullMatrix                |  1,830.8000 μs |     355.2492 μs |      54.9752 μs |  1,827.2000 μs |         - |         - |         - |      324128 B |
| SelectJoinCastTextComparisonMatrix      |  2,809.6600 μs |   1,530.3923 μs |     397.4380 μs |  2,882.4000 μs |         - |         - |         - |      342728 B |
| SelectJoinHavingCastMatrix              |  2,952.9600 μs |   1,043.6848 μs |     271.0416 μs |  3,127.4000 μs |         - |         - |         - |      345088 B |
| SelectJoinLengthNumericMatrix           |  2,093.7600 μs |   1,427.4747 μs |     370.7107 μs |  2,023.0000 μs |         - |         - |         - |      362736 B |
| SelectJoinTextCaseLengthMatrix          |  1,709.5500 μs |     450.5684 μs |      69.7260 μs |  1,699.8000 μs |         - |         - |         - |      342024 B |
| SelectJoinDistinctCaseMatrix            |  1,103.2750 μs |     403.0957 μs |      62.3795 μs |  1,110.9500 μs |         - |         - |         - |      295880 B |
| SelectJoinDistinctHavingMatrix          |  1,599.3000 μs |     297.9246 μs |      46.1042 μs |  1,611.8500 μs |         - |         - |         - |      345984 B |
| SelectJoinTemporalMatrix                |  1,778.5300 μs |     982.2690 μs |     255.0921 μs |  1,656.0500 μs |         - |         - |         - |      298160 B |
| SelectJoinWindowMatrix                  |  1,854.6800 μs |     824.0498 μs |     214.0031 μs |  1,822.5000 μs |         - |         - |         - |      280904 B |
| SelectJoinWindowTemporalMatrix          |  2,661.8750 μs |   2,882.6903 μs |     446.0995 μs |  2,754.0000 μs |         - |         - |         - |      327592 B |
| SelectJoinWindowAggregateTemporalMatrix |  3,478.0800 μs |   1,355.3601 μs |     351.9827 μs |  3,711.9000 μs |         - |         - |         - |      420328 B |
| StringSplitProjection                   |    574.0250 μs |     257.1928 μs |      39.8009 μs |    582.2500 μs |         - |         - |         - |       94992 B |
| SelectStringSplitFunction               |    689.3500 μs |     240.2849 μs |      37.1844 μs |    688.4000 μs |         - |         - |         - |       94992 B |
| ForJsonPathProjection                   |  1,059.5100 μs |     942.9774 μs |     244.8882 μs |    957.8500 μs |         - |         - |         - |      124912 B |
| SelectForJsonPath                       |  1,298.6000 μs |     395.4403 μs |      61.1948 μs |  1,310.5500 μs |         - |         - |         - |      124912 B |
| JoinWindowTemporalMatrix                |  1,369.6800 μs |     535.2619 μs |     139.0058 μs |  1,284.1000 μs |         - |         - |         - |      327592 B |
| JoinTemporalMatrix                      |  1,626.1400 μs |     742.6966 μs |     192.8759 μs |  1,504.5000 μs |         - |         - |         - |      298160 B |
| JoinWindowMatrix                        |  1,455.5000 μs |     484.5271 μs |      74.9811 μs |  1,463.7500 μs |         - |         - |         - |      280904 B |
| JoinWindowAggregateTemporalMatrix       |  3,204.9500 μs |     553.0513 μs |      85.5853 μs |  3,174.9500 μs |         - |         - |         - |      420328 B |
| ApplyTemporalComposite                  |  5,838.3250 μs |   1,239.4522 μs |     191.8066 μs |  5,844.5500 μs |         - |         - |         - |     1092744 B |
| SelectApplyTemporalComposite            |  7,622.0750 μs |   2,929.1742 μs |     453.2930 μs |  7,428.0000 μs |         - |         - |         - |     1092744 B |
| ApplyWindowTemporalComposite            |  4,719.1000 μs |   1,827.8990 μs |     282.8694 μs |  4,720.8500 μs |         - |         - |         - |     1171920 B |
| SelectApplyWindowTemporalComposite      |  6,057.2500 μs |   2,558.3602 μs |     395.9091 μs |  6,130.2500 μs |         - |         - |         - |     1171920 B |
| PartitionPruningSelect                  |  1,169.6750 μs |     856.4345 μs |     132.5342 μs |  1,184.3000 μs |         - |         - |         - |       89456 B |
| SelectPartitionPruning                  |  1,120.3250 μs |     463.2543 μs |      71.6891 μs |  1,113.9000 μs |         - |         - |         - |       89456 B |
| WindowLead                              |    924.2500 μs |     386.8832 μs |     100.4723 μs |    863.5500 μs |         - |         - |         - |       61208 B |
| WindowRankDenseRank                     |  1,990.7400 μs |     678.3269 μs |     176.1593 μs |  1,950.2000 μs |         - |         - |         - |      174232 B |
| WindowFirstLastValue                    |    737.8500 μs |     622.2120 μs |     161.5865 μs |    645.1500 μs |         - |         - |         - |      110992 B |
| WindowNtile                             |    697.6000 μs |     137.0318 μs |      21.2058 μs |    697.6500 μs |         - |         - |         - |       94232 B |
| WindowPercentRankCumeDist               |  1,626.8600 μs |     365.5365 μs |      94.9287 μs |  1,627.4000 μs |         - |         - |         - |      137248 B |
| WindowNthValue                          |      0.7200 μs |       1.0685 μs |       0.2775 μs |      0.8000 μs |         - |         - |         - |             - |
| SelectWindowRankDenseRank               |  1,484.0000 μs |     358.9139 μs |      55.5423 μs |  1,489.0000 μs |         - |         - |         - |      174232 B |
| SelectWindowFirstLastValue              |    926.9600 μs |     666.9565 μs |     173.2065 μs |    841.1000 μs |         - |         - |         - |      110992 B |
| SelectWindowNtile                       |    921.7800 μs |     716.0630 μs |     185.9593 μs |    810.4000 μs |         - |         - |         - |       94232 B |
| SelectWindowPercentRankCumeDist         |  1,417.3800 μs |     731.8437 μs |     190.0575 μs |  1,359.3000 μs |         - |         - |         - |      137248 B |
| SelectWindowNthValue                    |      0.8000 μs |       1.7855 μs |       0.4637 μs |      1.0000 μs |         - |         - |         - |             - |
| InsertBatch10                           | 21,481.5750 μs |  11,598.5660 μs |   1,794.8909 μs | 21,084.0000 μs |         - |         - |         - |      676904 B |
| BatchInsert10                           |  3,488.1400 μs |   2,603.3428 μs |     676.0799 μs |  3,177.0000 μs |         - |         - |         - |      417520 B |
| BatchInsert100                          | 15,778.3600 μs |  26,780.3656 μs |   6,954.7759 μs | 12,225.4000 μs |         - |         - |         - |     1610392 B |
| BatchMixedReadWrite                     |  3,910.0200 μs |   3,166.7591 μs |     822.3973 μs |  3,363.1000 μs |         - |         - |         - |      403128 B |
| BatchScalar                             |  4,203.9600 μs |   3,065.9900 μs |     796.2279 μs |  3,832.1000 μs |         - |         - |         - |      389272 B |
| BatchNonQuery                           |  6,531.0500 μs |   5,394.1657 μs |   1,400.8477 μs |  6,396.4500 μs |         - |         - |         - |      381760 B |
| BatchReaderMultiResult                  |  5,356.8750 μs |     662.2417 μs |     102.4826 μs |  5,315.2500 μs |         - |         - |         - |      387016 B |
| BatchTransactionControl                 |  2,517.0600 μs |   2,319.7617 μs |     602.4347 μs |  2,336.6000 μs |         - |         - |         - |      320880 B |
| ParseMultiStatementBatch                |     21.1250 μs |      48.6795 μs |       7.5332 μs |     23.3000 μs |         - |         - |         - |        2488 B |
| RowCountInBatch                         |  4,800.8500 μs |     743.7843 μs |     193.1584 μs |  4,805.6500 μs |         - |         - |         - |      336984 B |
| BatchRowCountInBatch                    |  2,992.7500 μs |     947.7453 μs |     246.1265 μs |  3,003.4500 μs |         - |         - |         - |      331728 B |
| RowCountAfterInsert                     |  3,661.2750 μs |   1,106.3455 μs |     171.2082 μs |  3,634.3000 μs |         - |         - |         - |      284328 B |
| RowCountAfterUpdate                     |  3,662.4750 μs |     534.4893 μs |      82.7128 μs |  3,636.9000 μs |         - |         - |         - |      344400 B |
| RowCountAfterSelect                     |    700.4200 μs |     376.9647 μs |      97.8965 μs |    709.1000 μs |         - |         - |         - |       39440 B |
| ConnectionOpen                          |     69.0000 μs |     154.4219 μs |      40.1029 μs |     51.7000 μs |         - |         - |         - |       17400 B |
| CreateSchema                            |  1,818.2500 μs |     731.4467 μs |     113.1922 μs |  1,861.2500 μs |         - |         - |         - |      214544 B |
| CreateTable                             |  1,555.0500 μs |     464.5490 μs |      71.8895 μs |  1,538.8000 μs |         - |         - |         - |      214544 B |
| InsertSingle                            |  4,446.4000 μs |   2,458.0967 μs |     380.3932 μs |  4,441.6500 μs |         - |         - |         - |      342736 B |
| InsertCustomStartId                     |  3,845.9000 μs |     441.6253 μs |      68.3420 μs |  3,824.2500 μs |         - |         - |         - |      467976 B |
| InsertDefaultColumns                    |  4,359.7600 μs |   2,278.8873 μs |     591.8198 μs |  4,239.7000 μs |         - |         - |         - |      358520 B |
| InsertNullableColumns                   |  2,314.7250 μs |     796.1273 μs |     123.2016 μs |  2,264.7000 μs |         - |         - |         - |      173000 B |
| InsertNotNullWithoutDefault             |    957.0000 μs |     302.1923 μs |      46.7646 μs |    956.5000 μs |         - |         - |         - |       97872 B |
| CheckConstraintsValidInsert             |  3,673.5250 μs |   2,896.2911 μs |     448.2042 μs |  3,558.1500 μs |         - |         - |         - |      238680 B |
| CheckConstraintsInvalidInsert           |  2,977.1000 μs |   2,732.4337 μs |     709.6044 μs |  2,650.5000 μs |         - |         - |         - |      167232 B |
| CheckConstraintsInvalidUpdate           |  3,987.5250 μs |   2,018.0857 μs |     312.3010 μs |  3,975.5000 μs |         - |         - |         - |      266776 B |
| InsertBatch100                          | 39,696.9600 μs |  19,854.7780 μs |   5,156.2228 μs | 42,717.9000 μs |         - |         - |         - |     4031984 B |
| InsertBatch100Parallel                  | 45,670.2750 μs |  26,119.1351 μs |   4,041.9651 μs | 45,479.0500 μs |         - |         - |         - |     5908544 B |
| SelectByPk                              |    443.8200 μs |     171.6125 μs |      44.5672 μs |    452.4000 μs |         - |         - |         - |       39224 B |
| SelectJoin                              |  1,031.0000 μs |     440.8280 μs |      68.2186 μs |  1,053.7000 μs |         - |         - |         - |       95120 B |
| SelectJoinCount                         |    927.2800 μs |     442.8597 μs |     115.0092 μs |    895.0000 μs |         - |         - |         - |       95120 B |
| AllRowsCount                            |  1,833.3800 μs |   1,257.5558 μs |     326.5832 μs |  1,921.7000 μs |         - |         - |         - |       85856 B |
| SelectAllRowsCount                      |  1,073.2000 μs |     368.1064 μs |      56.9649 μs |  1,076.0500 μs |         - |         - |         - |       85856 B |
| AllRowsSnapshot                         |  1,076.4400 μs |     665.7204 μs |     172.8855 μs |  1,019.4000 μs |         - |         - |         - |       93024 B |
| SelectAllRowsSnapshot                   |    987.3800 μs |     674.4161 μs |     175.1437 μs |    987.4000 μs |         - |         - |         - |       93024 B |
| UpdateByPk                              |  3,481.5500 μs |     460.7824 μs |      71.3066 μs |  3,509.4000 μs |         - |         - |         - |      399624 B |
| UpdateDeleteRoundTrip                   |  4,002.9400 μs |     440.5386 μs |     114.4065 μs |  4,000.3000 μs |         - |         - |         - |      443528 B |
| ParameterUpdateDeleteRoundTrip          |  5,522.2700 μs |   2,181.5493 μs |     566.5414 μs |  5,179.6500 μs |         - |         - |         - |      433360 B |
| DeleteByPk                              |  4,661.1000 μs |   1,234.9607 μs |     191.1115 μs |  4,665.3000 μs |         - |         - |         - |      399792 B |
| ParameterProjection                     |  2,980.2750 μs |   1,538.4249 μs |     238.0729 μs |  2,961.4000 μs |         - |         - |         - |      355888 B |
| ParameterInsertSingle                   |  4,892.5750 μs |   1,043.7625 μs |     161.5234 μs |  4,910.8000 μs |         - |         - |         - |      344616 B |
| ParameterInsertRoundTrip                |  8,739.0750 μs |   1,810.8365 μs |     280.2290 μs |  8,723.2000 μs |         - |         - |         - |      607264 B |
| ParameterInsertNullRoundTrip            |  6,562.3600 μs |   3,363.1708 μs |     873.4048 μs |  6,096.5000 μs |         - |         - |         - |      420720 B |
| ParameterSelectByNameMatrix             |  1,173.2500 μs |     490.1711 μs |     127.2959 μs |  1,121.2500 μs |         - |         - |         - |       69736 B |
| ParameterSelectByIdMatrix               |    953.2000 μs |     540.5583 μs |      83.6520 μs |    968.9500 μs |         - |         - |         - |       54432 B |
| ParameterRoundTripMatrix                |  6,927.9250 μs |   1,533.6225 μs |     237.3298 μs |  6,913.8000 μs |         - |         - |         - |      420944 B |
| ParameterTypeMatrix                     |  5,404.6500 μs |   1,277.5818 μs |     197.7072 μs |  5,385.8500 μs |         - |         - |         - |      381536 B |
| ParameterDateCurrencyMatrix             |  4,278.5500 μs |   2,351.0365 μs |     363.8255 μs |  4,326.7000 μs |         - |         - |         - |      291120 B |
| SelectParameterByName                   |  1,108.3750 μs |     771.0402 μs |     119.3193 μs |  1,134.2000 μs |         - |         - |         - |       69736 B |
| SelectParameterById                     |  1,011.5600 μs |     865.7979 μs |     224.8450 μs |    981.8000 μs |         - |         - |         - |       54432 B |
| SelectParameterRoundTripMatrix          |  4,763.5900 μs |     984.5045 μs |     255.6727 μs |  4,884.5500 μs |         - |         - |         - |      420944 B |
| SelectParameterTypeMatrix               |  3,911.8000 μs |     520.2205 μs |     135.0996 μs |  3,869.4000 μs |         - |         - |         - |      384104 B |
| SelectParameterDateCurrencyMatrix       |  9,495.7250 μs |   5,415.4017 μs |     838.0394 μs |  9,234.1500 μs |         - |         - |         - |      291128 B |
| TypedFieldStorageMatrix                 |  6,266.0600 μs |   2,005.6439 μs |     520.8594 μs |  6,242.2000 μs |         - |         - |         - |      826600 B |
| TypedFieldFunctionMatrix                |  4,399.6250 μs |     704.4381 μs |     109.0126 μs |  4,427.3500 μs |         - |         - |         - |      681232 B |
| TypedFieldCalculationMatrix             |  5,941.9000 μs |   1,362.7514 μs |     210.8873 μs |  5,882.1500 μs |         - |         - |         - |      709904 B |
| TypedFieldAndFunctionBlend              | 11,290.3900 μs |   6,144.1829 μs |   1,595.6248 μs | 10,902.9500 μs |         - |         - |         - |     1098632 B |
| TypedFieldCompoundPredicateMatrix       |  5,157.3250 μs |   2,449.7714 μs |     379.1048 μs |  5,213.9500 μs |         - |         - |         - |      447384 B |
| TypedFieldCastCalculationMatrix         | 10,369.9000 μs |   1,850.4109 μs |     286.3531 μs | 10,496.6500 μs |         - |         - |         - |      802424 B |
| CastCalculationMatrix                   |  9,473.7800 μs |   2,837.1860 μs |     736.8082 μs |  9,440.9000 μs |         - |         - |         - |      802424 B |
| TypedFieldNullComparisonMatrix          |  7,142.3000 μs |   2,058.8935 μs |     318.6160 μs |  7,259.8000 μs |         - |         - |         - |      743184 B |
| NullComparisonMatrix                    |  7,446.6200 μs |   2,703.1678 μs |     702.0041 μs |  7,072.5000 μs |         - |         - |         - |      737312 B |
| TypedFieldTextLengthMatrix              |  9,348.0500 μs |     838.3752 μs |     129.7395 μs |  9,356.5500 μs |         - |         - |         - |      828680 B |
| TextLengthMatrix                        |  9,686.1750 μs |   2,366.4664 μs |     366.2133 μs |  9,594.7000 μs |         - |         - |         - |      828744 B |
| TypedFieldTextCaseMatrix                |  9,715.7000 μs |  10,096.2253 μs |   2,621.9576 μs |  8,233.4000 μs |         - |         - |         - |      738320 B |
| TextCaseMatrix                          |  7,337.6300 μs |   2,897.4886 μs |     752.4686 μs |  6,998.6500 μs |         - |         - |         - |      738320 B |
| TypedFieldPredicateMatrix               |  6,373.0500 μs |   1,510.0663 μs |     233.6844 μs |  6,356.2500 μs |         - |         - |         - |      606136 B |
| StoredProcedureCall                     |    572.4000 μs |     228.0017 μs |      35.2835 μs |    576.6500 μs |         - |         - |         - |       12464 B |
| SequenceNextValue                       |    815.8000 μs |   1,438.1978 μs |     222.5627 μs |    739.8500 μs |         - |         - |         - |       58208 B |
| SequenceNextValues                      |  1,064.6200 μs |   2,139.7143 μs |     555.6770 μs |    712.1000 μs |         - |         - |         - |       58208 B |
| SequenceCurrentValue                    |    795.6250 μs |     252.3214 μs |      39.0470 μs |    779.3000 μs |         - |         - |         - |       61832 B |
| SequenceInsertRoundTrip                 |  5,731.6800 μs |   2,855.8059 μs |     741.6437 μs |  5,644.1000 μs |         - |         - |         - |      453608 B |
| SequenceInsertExpression                |  4,110.1750 μs |     915.3574 μs |     141.6526 μs |  4,157.0500 μs |         - |         - |         - |      420200 B |
| SequenceSelectProjection                |    495.5250 μs |     309.9714 μs |      47.9684 μs |    506.2000 μs |         - |         - |         - |       44320 B |
| SequenceExpressionFilter                |  4,219.7750 μs |     542.0731 μs |      83.8864 μs |  4,260.4000 μs |         - |         - |         - |      426288 B |
| SequenceCaseWhereMatrix                 |    712.2250 μs |     486.1971 μs |      75.2395 μs |    733.8000 μs |         - |         - |         - |       55768 B |
| SequenceTemporalMatrix                  |  1,280.3000 μs |     667.9949 μs |     103.3729 μs |  1,287.4000 μs |         - |         - |         - |      113824 B |
| SequenceJoinAggregate                   | 10,808.3500 μs |   2,443.5644 μs |     634.5859 μs | 10,467.5500 μs |         - |         - |         - |     1293104 B |
| ExecutionPlan                           |    421.3200 μs |     285.8111 μs |      74.2242 μs |    409.9000 μs |         - |         - |         - |       38744 B |
| ExecutionPlanSelect                     |    362.6750 μs |     322.0433 μs |      49.8366 μs |    345.2500 μs |         - |         - |         - |       38744 B |
| ExecutionPlanJoin                       |  1,001.8000 μs |     394.2488 μs |      61.0104 μs |    992.6500 μs |         - |         - |         - |       80504 B |
| ExecutionPlanDml                        |    853.3100 μs |   1,162.9310 μs |     302.0095 μs |    740.8500 μs |         - |         - |         - |       35872 B |
| DebugTraceSelect                        |    880.1250 μs |     197.8772 μs |      30.6217 μs |    889.7500 μs |         - |         - |         - |       45952 B |
| DebugTraceBatch                         |  1,380.4000 μs |     586.4301 μs |     152.2940 μs |  1,304.4000 μs |         - |         - |         - |       93424 B |
| DebugTraceJson                          |     64.1500 μs |      92.9269 μs |      14.3805 μs |     66.6500 μs |         - |         - |         - |         968 B |
| LastExecutionPlansHistory               |    734.8600 μs |     335.2367 μs |      87.0599 μs |    692.6000 μs |         - |         - |         - |       56456 B |
| ParseStringAggregateWithinGroup         |     18.4500 μs |      20.9625 μs |       3.2440 μs |     18.2500 μs |         - |         - |         - |        1144 B |
| Upsert                                  |  4,149.1000 μs |     156.4220 μs |      24.2065 μs |  4,154.0500 μs |         - |         - |         - |      443640 B |
| MergeInsertThenUpdate                   |      7.3000 μs |      18.5831 μs |       2.8758 μs |      8.2500 μs |         - |         - |         - |             - |
| UpsertInsertThenUpdate                  |  5,493.7000 μs |   2,365.1814 μs |     366.0144 μs |  5,603.8500 μs |         - |         - |         - |      499456 B |
| StringAggregate                         |    770.6800 μs |     511.5573 μs |     132.8498 μs |    683.2000 μs |         - |         - |         - |       52472 B |
| DateScalar                              |    204.3500 μs |     258.5252 μs |      67.1382 μs |    225.5500 μs |         - |         - |         - |       10920 B |
| ScalarTemporalMatrix                    |  1,232.6500 μs |     306.0758 μs |      47.3656 μs |  1,211.4000 μs |         - |         - |         - |      127496 B |
| MathFunctions                           |  2,450.1500 μs |     738.0089 μs |     114.2077 μs |  2,462.8000 μs |         - |         - |         - |      396464 B |
| MathLogBaseFunction                     |    515.1500 μs |     332.1442 μs |      51.3997 μs |    519.9500 μs |         - |         - |         - |       33576 B |
| MathLog2Function                        |      7.2750 μs |      25.2728 μs |       3.9110 μs |      8.9000 μs |         - |         - |         - |             - |
| MathPiFunction                          |    598.2400 μs |     341.8707 μs |      88.7827 μs |    620.9000 μs |         - |         - |         - |       32464 B |
| MathRandFunction                        |    620.5400 μs |     537.2653 μs |     139.5261 μs |    616.3000 μs |         - |         - |         - |       32624 B |
| MathRemainderFunction                   |      8.6250 μs |      11.4552 μs |       1.7727 μs |      8.9000 μs |         - |         - |         - |             - |
| MathTruncFunction                       |      5.5200 μs |      16.6813 μs |       4.3321 μs |      3.7000 μs |         - |         - |         - |             - |
| MathCotFunction                         |    501.0500 μs |     379.8318 μs |      58.7794 μs |    521.5500 μs |         - |         - |         - |       32568 B |
| MySqlUtilityMathFunctions               |      6.8250 μs |       3.4346 μs |       0.5315 μs |      6.8500 μs |         - |         - |         - |             - |
| GreatestLeastModFunctions               |      7.4800 μs |      13.6288 μs |       3.5394 μs |      8.6000 μs |         - |         - |         - |             - |
| Db2AliasMathFunctions                   |      5.9600 μs |      12.9114 μs |       3.3531 μs |      6.8000 μs |         - |         - |         - |             - |
| FirebirdAliasMathFunctions              |      7.4600 μs |      11.9047 μs |       3.0916 μs |      8.0000 μs |         - |         - |         - |             - |
| MathTranscendentalFunctions             |  2,411.5600 μs |   1,579.1200 μs |     410.0925 μs |  2,173.4000 μs |         - |         - |         - |      259928 B |
| SqlServerMetadataFunctions              |    541.4600 μs |     403.6219 μs |     104.8193 μs |    538.3000 μs |         - |         - |         - |       50920 B |
| ScopeIdentity                           |    730.8600 μs |     217.1083 μs |      56.3823 μs |    713.3000 μs |         - |         - |         - |       67392 B |
| SqlServerSystemFunctions                |    295.6200 μs |     269.9485 μs |      70.1048 μs |    305.1000 μs |         - |         - |         - |       24824 B |
| SqlServerSpecialFunctions               |  1,192.7000 μs |     542.0063 μs |     140.7573 μs |  1,181.5000 μs |         - |         - |         - |      129184 B |
| SqlServerContextFunctions               |    901.9500 μs |     139.5979 μs |      21.6029 μs |    906.0000 μs |         - |         - |         - |       99408 B |
| SqlServerTransactionStateFunctions      |    866.6200 μs |     691.1093 μs |     179.4789 μs |    812.1000 μs |         - |         - |         - |       70360 B |
| SqlServerSessionFunctions               |  2,133.7500 μs |     790.6287 μs |     122.3507 μs |  2,174.9500 μs |         - |         - |         - |      410808 B |
| StringBasicFunctions                    |    794.8800 μs |     347.7301 μs |      90.3044 μs |    739.6000 μs |         - |         - |         - |      131064 B |
| StringUtilityFunctions                  |  2,044.2600 μs |   2,320.2557 μs |     602.5630 μs |  1,978.8000 μs |         - |         - |         - |      334352 B |
| StringMetadataFunctions                 |    873.6600 μs |     361.4182 μs |      93.8592 μs |    916.6000 μs |         - |         - |         - |      108968 B |
| StringEscape                            |    489.1600 μs |     414.9315 μs |     107.7564 μs |    500.3000 μs |         - |         - |         - |       41048 B |
| Translate                               |    457.4750 μs |      96.1373 μs |      14.8774 μs |    458.5500 μs |         - |         - |         - |       36320 B |
| FormatMessage                           |    520.3900 μs |     273.4910 μs |      71.0247 μs |    483.9500 μs |         - |         - |         - |       36672 B |
| IsJson                                  |    369.7000 μs |     199.3392 μs |      51.7678 μs |    380.3000 μs |         - |         - |         - |       33048 B |
| Format                                  |    444.9800 μs |     225.4198 μs |      58.5408 μs |    456.6000 μs |         - |         - |         - |       33888 B |
| ParseFamily                             |  1,139.5250 μs |     369.5578 μs |      57.1895 μs |  1,144.2500 μs |         - |         - |         - |      174880 B |
| Soundex                                 |    841.7600 μs |     458.6389 μs |     119.1071 μs |    836.8000 μs |         - |         - |         - |       68240 B |
| Compression                             |    828.0400 μs |     166.6312 μs |      43.2736 μs |    838.6000 μs |         - |         - |         - |       72328 B |
| ApproxCountDistinct                     |    504.9400 μs |     261.9984 μs |      68.0402 μs |    497.9000 μs |         - |         - |         - |       48312 B |
| PercentileAggregateFunctions            |    956.9400 μs |     251.6235 μs |      65.3458 μs |    946.4000 μs |         - |         - |         - |       97792 B |
| SqlServerAggregateFunctions             |  2,598.7400 μs |   1,657.1469 μs |     430.3558 μs |  2,643.1000 μs |         - |         - |         - |      309384 B |
| StringAggregateOrdered                  |    723.0800 μs |     251.2207 μs |      65.2412 μs |    734.5000 μs |         - |         - |         - |       65872 B |
| StringAggregateDistinct                 |    994.0000 μs |     494.1207 μs |     128.3216 μs |    935.6000 μs |         - |         - |         - |       78136 B |
| StringAggregateCustomSeparator          |    820.2400 μs |     127.7342 μs |      33.1722 μs |    816.3000 μs |         - |         - |         - |       65872 B |
| StringAggregateLargeGroup               |    832.4750 μs |     193.6121 μs |      29.9617 μs |    840.9000 μs |         - |         - |         - |       69736 B |
| StringAggregateSummaryMatrix            |  2,237.0400 μs |     658.8246 μs |     171.0946 μs |  2,211.6000 μs |         - |         - |         - |      192248 B |
| StringAggregateGroupCaseMatrix          |    942.4000 μs |     299.8832 μs |      46.4073 μs |    956.0500 μs |         - |         - |         - |      120048 B |
| StringAggregationSummaryMatrix          |  1,611.1250 μs |     576.7125 μs |      89.2469 μs |  1,599.6500 μs |         - |         - |         - |      192248 B |
| StringAggregationGroupCaseMatrix        |  1,058.6400 μs |     322.0806 μs |      83.6433 μs |  1,053.1000 μs |         - |         - |         - |      120048 B |
| StringAggregationVariants               |  3,826.3000 μs |   2,838.7810 μs |     737.2224 μs |  3,417.2000 μs |         - |         - |         - |      332088 B |
| SequenceNextValue                       |    556.4250 μs |     394.9015 μs |      61.1114 μs |    565.8000 μs |         - |         - |         - |       58208 B |
| ParseJsonExtract                        |     13.6400 μs |      12.4496 μs |       3.2331 μs |     14.6000 μs |         - |         - |         - |         800 B |
| JsonInsertCast                          |    389.1250 μs |     120.2884 μs |      18.6148 μs |    393.6000 μs |         - |         - |         - |       15504 B |
| JsonInsertCastReturnsNull               |    190.2500 μs |     150.0601 μs |      23.2220 μs |    190.4500 μs |         - |         - |         - |       15504 B |
| JsonScalarRead                          |    310.7200 μs |     200.8829 μs |      52.1686 μs |    298.8000 μs |         - |         - |         - |       15008 B |
| JsonPathRead                            |    313.5600 μs |     301.6923 μs |      78.3485 μs |    327.4000 μs |         - |         - |         - |       15656 B |
| JsonMissingPathRead                     |    243.0800 μs |     418.5998 μs |     108.7090 μs |    183.2000 μs |         - |         - |         - |       14904 B |
| JsonMissingPathReturnsNull              |    223.1750 μs |      85.7546 μs |      13.2706 μs |    220.4500 μs |         - |         - |         - |       14904 B |
| JsonQueryRootFragment                   |    218.5000 μs |     341.3793 μs |      88.6551 μs |    168.6000 μs |         - |         - |         - |       15072 B |
| JsonModifyReplace                       |    653.8500 μs |      96.8684 μs |      25.1564 μs |    656.9500 μs |         - |         - |         - |       39352 B |
| JsonTypedFieldMatrix                    |  5,250.0500 μs |     525.9399 μs |      81.3898 μs |  5,245.5500 μs |         - |         - |         - |      689224 B |
| JsonEachFromArray                       |      5.8200 μs |      13.0621 μs |       3.3922 μs |      5.9000 μs |         - |         - |         - |             - |
| JsonEachFromObject                      |      6.4000 μs |       2.0091 μs |       0.3109 μs |      6.5000 μs |         - |         - |         - |             - |
| JsonTreeStructure                       |      5.5600 μs |      12.4704 μs |       3.2385 μs |      6.1000 μs |         - |         - |         - |             - |
| OpenJsonArray                           |    370.3250 μs |     162.3254 μs |      25.1200 μs |    359.6000 μs |         - |         - |         - |       33784 B |
| CreateTableWithFK                       |  2,330.1400 μs |     847.0915 μs |     219.9870 μs |  2,217.7000 μs |         - |         - |         - |      411280 B |
| CreateTableWithFKInsert                 |  2,588.3000 μs |     860.8901 μs |     223.5704 μs |  2,476.2000 μs |         - |         - |         - |      411392 B |
| InsertInTableWithFK                     |  2,659.8600 μs |     466.9127 μs |     121.2557 μs |  2,635.9000 μs |         - |         - |         - |      411392 B |
| DropTable                               |  1,261.1000 μs |     451.0399 μs |     117.1336 μs |  1,256.0000 μs |         - |         - |         - |      214544 B |
| TempTableCreateAndUse                   |  2,063.5000 μs |     715.0012 μs |     185.6835 μs |  1,944.8000 μs |         - |         - |         - |      302312 B |
| TempTableCrossConnectionIsolation       |  1,402.0000 μs |   1,786.1430 μs |     276.4076 μs |  1,328.1000 μs |         - |         - |         - |      185088 B |
| ResetVolatileData                       |     84.3500 μs |      91.6001 μs |      14.1752 μs |     79.0500 μs |         - |         - |         - |       18888 B |
| ResetAllVolatileData                    |     90.5500 μs |      63.2824 μs |       9.7930 μs |     92.2000 μs |         - |         - |         - |       18944 B |
| ConnectionReopenAfterClose              |     64.4800 μs |     104.5769 μs |      27.1583 μs |     58.7000 μs |         - |         - |         - |       17888 B |
| FluentSchemaBuild                       |      9.1600 μs |       5.7990 μs |       1.5060 μs |      9.2000 μs |         - |         - |         - |         216 B |
| FluentSeed100                           |     28.6750 μs |      50.6635 μs |       7.8402 μs |     30.1500 μs |         - |         - |         - |        8040 B |
| FluentSeed1000                          |    105.9000 μs |      34.9505 μs |       5.4086 μs |    103.8000 μs |         - |         - |         - |       80040 B |
| FluentScenarioCompose                   |     12.9000 μs |      25.2431 μs |       3.9064 μs |     11.9000 μs |         - |         - |         - |        1320 B |
| SchemaSnapshotExport                    |     37.0600 μs |      71.7309 μs |      18.6283 μs |     44.5000 μs |         - |         - |         - |        1960 B |
| SchemaSnapshotToJson                    |     43.9000 μs |      71.6225 μs |      18.6001 μs |     50.1000 μs |         - |         - |         - |         296 B |
| SchemaSnapshotLoadJson                  |     26.7400 μs |      42.5122 μs |      11.0403 μs |     33.8000 μs |         - |         - |         - |         408 B |
| SchemaSnapshotApply                     |     50.5400 μs |     138.7271 μs |      36.0270 μs |     39.7000 μs |         - |         - |         - |        1960 B |
| SchemaSnapshotRoundTrip                 |    108.0300 μs |     195.1274 μs |      50.6740 μs |    104.7500 μs |         - |         - |         - |        3696 B |
| SchemaSnapshotCompare                   |     78.1250 μs |     107.0513 μs |      16.5663 μs |     76.2000 μs |         - |         - |         - |        7672 B |
| TemporalCurrentTimestamp                |    186.9000 μs |     211.7150 μs |      54.9817 μs |    206.6000 μs |         - |         - |         - |       10920 B |
| TemporalDateAdd                         |    573.7000 μs |     297.1697 μs |      77.1740 μs |    548.2000 μs |         - |         - |         - |       37096 B |
| TemporalNowWhere                        |    269.5200 μs |     170.1271 μs |      44.1815 μs |    261.7000 μs |         - |         - |         - |       15704 B |
| TemporalNowOrderBy                      |    472.5400 μs |     116.3658 μs |      30.2198 μs |    467.0000 μs |         - |         - |         - |       52856 B |
| TemporalFieldMatrix                     |  6,140.9000 μs |     716.3544 μs |     110.8566 μs |  6,154.1500 μs |         - |         - |         - |      684192 B |
| TemporalComparisonMatrix                |  5,090.1250 μs |     967.3801 μs |     149.7031 μs |  5,046.7000 μs |         - |         - |         - |      642640 B |
| TemporalArithmeticMatrix                |  5,917.0600 μs |     919.2190 μs |     238.7183 μs |  6,011.2000 μs |         - |         - |         - |      728256 B |
| TemporalDateTrunc                       |  1,703.5900 μs |     558.1886 μs |     144.9598 μs |  1,637.8500 μs |         - |         - |         - |      222528 B |
| TemporalTimeZoneOffset                  |  2,457.6700 μs |     945.8106 μs |     245.6240 μs |  2,411.0500 μs |         - |         - |         - |      381936 B |
| TemporalFromParts                       |  1,759.5600 μs |     810.7249 μs |     210.5427 μs |  1,770.3000 μs |         - |         - |         - |      236672 B |
| TemporalEndOfMonth                      |    527.1700 μs |     194.4483 μs |      50.4976 μs |    516.1500 μs |         - |         - |         - |       33288 B |
| TemporalDateDiffBig                     |  1,565.0750 μs |     469.5842 μs |      72.6687 μs |  1,592.1000 μs |         - |         - |         - |      187848 B |
| SavepointCreate                         |     68.1600 μs |     151.1103 μs |      39.2429 μs |     82.3000 μs |         - |         - |         - |        1496 B |
| RollbackToSavepoint                     |  4,196.5600 μs |   2,320.1150 μs |     602.5265 μs |  3,896.7000 μs |         - |         - |         - |      338864 B |
| ReleaseSavepoint                        |      6.2600 μs |      18.2461 μs |       4.7385 μs |      3.9000 μs |         - |         - |         - |             - |
| NestedSavepointFlow                     |  3,566.9750 μs |     693.2112 μs |     107.2752 μs |  3,548.4500 μs |         - |         - |         - |      375736 B |
| TransactionCommit                       |  2,729.6000 μs |     351.5350 μs |      54.4004 μs |  2,729.1500 μs |         - |         - |         - |      301928 B |
| TransactionRollback                     |  2,901.7500 μs |     523.4032 μs |      80.9972 μs |  2,917.0000 μs |         - |         - |         - |      301928 B |
| TransactionalUpdateDeleteCommit         |  3,323.1400 μs |   1,087.0640 μs |     282.3071 μs |  3,212.8000 μs |         - |         - |         - |      437024 B |
| ParameterTransactionCommit              |  6,439.8200 μs |   3,311.3242 μs |     859.9404 μs |  5,973.4000 μs |         - |         - |         - |      606504 B |
| ParameterTransactionRollback            |  3,971.5200 μs |   2,278.1795 μs |     591.6360 μs |  3,639.9000 μs |         - |         - |         - |      373400 B |
| TempTableRollback                       |  1,189.9750 μs |     632.2907 μs |      97.8477 μs |  1,214.9000 μs |         - |         - |         - |      152264 B |
