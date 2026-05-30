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
| Method                                  | Mean [μs]     | Error [μs]     | StdDev [μs]    | Median [μs]    | Gen0      | Gen1      | Gen2      | Allocated [B] |
|---------------------------------------- |--------------:|---------------:|---------------:|---------------:|----------:|----------:|----------:|--------------:|
| CteSimple                               |    294.560 μs |     179.511 μs |     46.6185 μs |    287.2000 μs |         - |         - |         - |       59856 B |
| SelectCteSimple                         |    306.710 μs |     209.681 μs |     54.4536 μs |    285.9500 μs |         - |         - |         - |       59856 B |
| WindowRowNumber                         |    365.200 μs |     120.750 μs |     18.6863 μs |    369.6500 μs |         - |         - |         - |       67624 B |
| WindowLag                               |    401.220 μs |     280.875 μs |     72.9425 μs |    357.6000 μs |         - |         - |         - |       73096 B |
| SelectExistsPredicate                   |    504.380 μs |     288.141 μs |     74.8294 μs |    512.2000 μs |         - |         - |         - |      142192 B |
| SelectNotExistsPredicate                |    576.520 μs |     281.049 μs |     72.9876 μs |    570.2000 μs |         - |         - |         - |      138776 B |
| SelectLeftJoinAntiJoin                  |    492.175 μs |      79.230 μs |     12.2609 μs |    491.2000 μs |         - |         - |         - |      207384 B |
| SelectCorrelatedCount                   |    729.860 μs |     289.230 μs |     75.1121 μs |    717.1000 μs |         - |         - |         - |      202024 B |
| SelectScalarCaseMatrix                  |    943.650 μs |     260.622 μs |     40.3315 μs |    945.2500 μs |         - |         - |         - |      349648 B |
| GroupByHaving                           |    560.800 μs |     454.234 μs |    117.9631 μs |    564.3000 μs |         - |         - |         - |      201104 B |
| SelectGroupByHaving                     |    422.150 μs |     175.928 μs |     27.2250 μs |    432.0500 μs |         - |         - |         - |      201104 B |
| UnionAllProjection                      |    570.120 μs |     411.404 μs |    106.8403 μs |    520.5000 μs |         - |         - |         - |       97856 B |
| SelectUnionAllProjection                |    580.075 μs |     151.070 μs |     23.3782 μs |    583.5500 μs |         - |         - |         - |       97856 B |
| UnionDistinctProjection                 |    642.000 μs |     359.221 μs |     93.2885 μs |    620.8000 μs |         - |         - |         - |      110488 B |
| SelectUnionDistinctProjection           |    577.375 μs |     374.051 μs |     57.8848 μs |    603.9500 μs |         - |         - |         - |      110488 B |
| DistinctProjection                      |    269.875 μs |     323.531 μs |     50.0667 μs |    259.4500 μs |         - |         - |         - |       55784 B |
| SelectDistinctProjection                |    410.360 μs |     345.278 μs |     89.6677 μs |    415.0000 μs |         - |         - |         - |       55784 B |
| MultiJoinAggregate                      |    849.220 μs |     335.319 μs |     87.0813 μs |    873.1000 μs |         - |         - |         - |      271840 B |
| SelectMultiJoinAggregate                |    731.875 μs |     194.204 μs |     30.0533 μs |    724.1500 μs |         - |         - |         - |      271840 B |
| SelectScalarSubquery                    |    356.140 μs |     147.812 μs |     38.3863 μs |    348.5000 μs |         - |         - |         - |       56816 B |
| SelectInSubquery                        |    435.825 μs |     187.029 μs |     28.9430 μs |    434.1500 μs |         - |         - |         - |      122648 B |
| SelectNotInSubquery                     |    446.900 μs |     134.389 μs |     20.7968 μs |    443.1000 μs |         - |         - |         - |      125560 B |
| SelectBetweenLikeOrderByMatrix          |    310.300 μs |     153.912 μs |     39.9705 μs |    312.4000 μs |         - |         - |         - |       81472 B |
| CrossApplyProjection                    |    664.700 μs |     171.441 μs |     26.5306 μs |    657.9500 μs |         - |         - |         - |      352408 B |
| SelectCrossApplyProjection              |    597.825 μs |     113.857 μs |     17.6196 μs |    595.9000 μs |         - |         - |         - |      352408 B |
| OuterApplyProjection                    |    681.700 μs |     262.357 μs |     68.1333 μs |    663.9000 μs |         - |         - |         - |      298864 B |
| SelectOuterApplyProjection              |    687.775 μs |     305.606 μs |     47.2928 μs |    692.2500 μs |         - |         - |         - |      298864 B |
| PagedNameProjection                     |    266.140 μs |     248.820 μs |     64.6177 μs |    237.8000 μs |         - |         - |         - |       69328 B |
| SelectPagedNameProjection               |    264.380 μs |     118.423 μs |     30.7541 μs |    249.6000 μs |         - |         - |         - |       69328 B |
| ParseSimpleSelect                       |      5.420 μs |      15.585 μs |      4.0475 μs |      4.4000 μs |         - |         - |         - |         360 B |
| ParseComplexJoin                        |      7.320 μs |       9.987 μs |      2.5936 μs |      8.2000 μs |         - |         - |         - |        2184 B |
| ParseInsertReturning                    |      7.820 μs |      10.109 μs |      2.6253 μs |      8.4000 μs |         - |         - |         - |        1040 B |
| ParseOnConflictDoUpdate                 |      6.500 μs |       5.130 μs |      1.3323 μs |      7.3000 μs |         - |         - |         - |        1616 B |
| ParseAutoDialectTopLimitFetch           |      6.880 μs |       5.038 μs |      1.3084 μs |      7.3000 μs |         - |         - |         - |         648 B |
| PivotCount                              |    320.200 μs |     192.264 μs |     49.9304 μs |    323.7000 μs |         - |         - |         - |       58232 B |
| SelectPivotCount                        |    323.325 μs |      50.696 μs |      7.8453 μs |    326.1000 μs |         - |         - |         - |       58232 B |
| ReturningInsert                         |    995.875 μs |     763.462 μs |    118.1466 μs |    951.4000 μs |         - |         - |         - |      261088 B |
| BatchReturningInsert                    |  1,121.175 μs |     500.479 μs |     77.4497 μs |  1,101.1500 μs |         - |         - |         - |      261056 B |
| ReturningUpdate                         |  1,080.575 μs |     234.223 μs |     36.2463 μs |  1,074.8500 μs |         - |         - |         - |      313304 B |
| MergeBasic                              |  1,231.840 μs |   1,340.624 μs |    348.1559 μs |  1,033.0000 μs |         - |         - |         - |      331992 B |
| RelationalComposite                     |  7,484.375 μs |     787.615 μs |    121.8843 μs |  7,465.4500 μs |         - |         - |         - |     2833584 B |
| SelectRelationalComposite               |  8,307.740 μs |   2,688.196 μs |    698.1159 μs |  8,009.6000 μs |         - |         - |         - |     2836216 B |
| SelectApplyProjection                   |  1,149.050 μs |     300.108 μs |     46.4421 μs |  1,144.1500 μs |         - |         - |         - |      612496 B |
| SelectWindowFunctions                   |    903.680 μs |     344.949 μs |     89.5822 μs |    901.9000 μs |         - |         - |         - |      211832 B |
| SelectScalarSubqueryCaseMatrix          |    899.800 μs |     123.243 μs |     19.0720 μs |    901.8000 μs |         - |         - |         - |      349648 B |
| SelectRangeAndPivot                     |  1,744.050 μs |     438.774 μs |     67.9008 μs |  1,727.9000 μs |         - |         - |         - |      631888 B |
| InListPredicate                         |    338.260 μs |     164.374 μs |     42.6874 μs |    326.9000 μs |         - |         - |         - |       68328 B |
| BetweenPredicate                        |    308.400 μs |     212.066 μs |     32.8175 μs |    306.7000 μs |         - |         - |         - |       62248 B |
| LikePredicate                           |    359.300 μs |     156.432 μs |     40.6248 μs |    365.3000 μs |         - |         - |         - |       69632 B |
| NotLikePredicate                        |    331.075 μs |     147.747 μs |     22.8640 μs |    329.7500 μs |         - |         - |         - |       71752 B |
| NotEqualPredicate                       |    423.725 μs |     172.232 μs |     26.6531 μs |    432.7500 μs |         - |         - |         - |       71104 B |
| EqualPredicate                          |    305.250 μs |      81.824 μs |     12.6624 μs |    307.2500 μs |         - |         - |         - |       70352 B |
| GreaterThanPredicate                    |    268.725 μs |      91.560 μs |     14.1691 μs |    271.6000 μs |         - |         - |         - |       62464 B |
| LessThanPredicate                       |    271.000 μs |      71.963 μs |     11.1364 μs |    268.5500 μs |         - |         - |         - |       62464 B |
| GreaterThanOrEqualPredicate             |    267.050 μs |     140.500 μs |     21.7425 μs |    261.7500 μs |         - |         - |         - |       62688 B |
| LessThanOrEqualPredicate                |    298.575 μs |     104.920 μs |     16.2365 μs |    305.4500 μs |         - |         - |         - |       62688 B |
| NotInSubqueryNull                       | 33,455.925 μs | 308,589.358 μs | 47,754.5447 μs | 14,955.8000 μs | 7000.0000 | 7000.0000 | 2000.0000 | 12683862216 B |
| SelectInListPredicate                   |    532.960 μs |     421.710 μs |    109.5166 μs |    521.0000 μs |         - |         - |         - |       67792 B |
| SelectBetweenPredicate                  |    344.525 μs |      51.411 μs |      7.9559 μs |    343.8500 μs |         - |         - |         - |       61712 B |
| SelectLikePredicate                     |    404.520 μs |     347.655 μs |     90.2850 μs |    392.3000 μs |         - |         - |         - |       69096 B |
| SelectNotLikePredicate                  |    472.820 μs |     445.081 μs |    115.5862 μs |    426.0000 μs |         - |         - |         - |       71216 B |
| SelectNotEqualPredicate                 |    372.890 μs |     179.196 μs |     46.5367 μs |    382.6500 μs |         - |         - |         - |       70568 B |
| SelectEqualPredicate                    |    394.800 μs |     188.942 μs |     49.0677 μs |    395.2000 μs |         - |         - |         - |       69816 B |
| SelectGreaterThanPredicate              |    286.800 μs |      65.529 μs |     10.1407 μs |    289.3500 μs |         - |         - |         - |       61928 B |
| SelectLessThanPredicate                 |    300.340 μs |     266.475 μs |     69.2028 μs |    299.1000 μs |         - |         - |         - |       61928 B |
| SelectGreaterThanOrEqualPredicate       |    502.680 μs |     446.902 μs |    116.0590 μs |    506.8000 μs |         - |         - |         - |       62152 B |
| SelectLessThanOrEqualPredicate          |    294.025 μs |     112.785 μs |     17.4536 μs |    297.3500 μs |         - |         - |         - |       62152 B |
| SelectNotInSubqueryNull                 | 30,372.325 μs | 324,958.948 μs | 50,287.7568 μs |  7,377.3500 μs | 3000.0000 | 3000.0000 | 2000.0000 | 12683859576 B |
| SelectBetweenLikeOrderBy                |    424.740 μs |     337.718 μs |     87.7043 μs |    388.6000 μs |         - |         - |         - |       80936 B |
| CteMaterializedHint                     |      3.240 μs |       5.676 μs |      1.4741 μs |      3.4000 μs |         - |         - |         - |             - |
| SelectCteMaterializedHint               |      3.375 μs |       1.856 μs |      0.2872 μs |      3.4500 μs |         - |         - |         - |             - |
| DistinctOnProjection                    |      3.175 μs |       3.554 μs |      0.5500 μs |      3.0500 μs |         - |         - |         - |             - |
| SelectDistinctOnProjection              |      3.700 μs |       5.884 μs |      1.5281 μs |      3.8000 μs |         - |         - |         - |             - |
| OrderByNameMatrix                       |    262.860 μs |     134.108 μs |     34.8273 μs |    247.6000 μs |         - |         - |         - |       64784 B |
| SelectOrderByName                       |    326.625 μs |     292.971 μs |     45.3376 μs |    308.3500 μs |         - |         - |         - |       64784 B |
| SelectOrderByNameMatrix                 |    295.140 μs |     230.636 μs |     59.8955 μs |    289.5000 μs |         - |         - |         - |       64784 B |
| OrderByOrdinalMatrix                    |    353.000 μs |     215.290 μs |     33.3164 μs |    365.5500 μs |         - |         - |         - |       71688 B |
| SelectOrderByOrdinal                    |    285.375 μs |     179.892 μs |     27.8385 μs |    277.9000 μs |         - |         - |         - |       71688 B |
| SelectOrderByOrdinalMatrix              |    337.100 μs |     206.279 μs |     53.5701 μs |    304.9000 μs |         - |         - |         - |       71688 B |
| OrderByNameDescendingMatrix             |    291.760 μs |     253.698 μs |     65.8846 μs |    255.7000 μs |         - |         - |         - |       65328 B |
| SelectOrderByNameDescending             |    243.225 μs |      61.302 μs |      9.4866 μs |    242.9500 μs |         - |         - |         - |       65328 B |
| SelectOrderByNameDescendingMatrix       |    269.460 μs |     138.669 μs |     36.0118 μs |    282.9000 μs |         - |         - |         - |       65328 B |
| NamePaginationMatrix                    |    501.275 μs |     349.046 μs |     54.0153 μs |    497.2500 μs |         - |         - |         - |       99920 B |
| SelectNamePaginationMatrix              |    533.050 μs |     151.627 μs |     23.4644 μs |    532.6000 μs |         - |         - |         - |       99920 B |
| GroupByNameInitialMatrix                |  1,232.125 μs |     145.546 μs |     22.5234 μs |  1,221.5000 μs |         - |         - |         - |      316504 B |
| SelectGroupByNameInitialMatrix          |  1,578.160 μs |     455.270 μs |    118.2323 μs |  1,517.6000 μs |         - |         - |         - |      316488 B |
| GroupByNameHavingMatrix                 |    370.300 μs |     251.991 μs |     38.9958 μs |    370.4500 μs |         - |         - |         - |       98728 B |
| SelectGroupByNameHaving                 |    403.450 μs |     170.705 μs |     26.4169 μs |    393.2000 μs |         - |         - |         - |       98728 B |
| SelectGroupByNameHavingMatrix           |    370.800 μs |     197.878 μs |     30.6219 μs |    367.4500 μs |         - |         - |         - |       98728 B |
| GroupByOrdinalMatrix                    |      3.200 μs |       2.418 μs |      0.3742 μs |      3.2500 μs |         - |         - |         - |             - |
| SelectGroupByOrdinal                    |      3.300 μs |       5.237 μs |      1.3601 μs |      3.6000 μs |         - |         - |         - |             - |
| SelectGroupByOrdinalMatrix              |      2.720 μs |       4.719 μs |      1.2256 μs |      3.5000 μs |         - |         - |         - |             - |
| DistinctOrderByOrdinalMatrix            |    270.080 μs |     148.596 μs |     38.5899 μs |    252.5000 μs |         - |         - |         - |       73040 B |
| SelectDistinctOrderByOrdinal            |    313.960 μs |     266.077 μs |     69.0993 μs |    288.7000 μs |         - |         - |         - |       73040 B |
| SelectDistinctOrderByOrdinalMatrix      |    227.840 μs |     202.887 μs |     52.6892 μs |    209.6000 μs |         - |         - |         - |       73040 B |
| DistinctLikeOrderByOrdinalMatrix        |    398.620 μs |     252.760 μs |     65.6409 μs |    399.6000 μs |         - |         - |         - |       86016 B |
| SelectDistinctLikeOrderByOrdinal        |    429.700 μs |     214.871 μs |     33.2515 μs |    432.5000 μs |         - |         - |         - |       86016 B |
| SelectDistinctLikeOrderByOrdinalMatrix  |    374.720 μs |     317.517 μs |     82.4581 μs |    388.4000 μs |         - |         - |         - |       86016 B |
| JoinTypedExpressionMatrix               |  1,262.925 μs |     252.106 μs |     39.0137 μs |  1,265.2000 μs |         - |         - |         - |      434704 B |
| JoinNullAggregateMatrix                 |  1,299.725 μs |     261.723 μs |     40.5019 μs |  1,289.7000 μs |         - |         - |         - |      429944 B |
| JoinCastNullMatrix                      |  1,126.600 μs |     211.456 μs |     32.7231 μs |  1,126.1000 μs |         - |         - |         - |      392920 B |
| JoinCastTextComparisonMatrix            |  1,309.175 μs |     266.701 μs |     41.2722 μs |  1,308.8000 μs |         - |         - |         - |      425784 B |
| JoinHavingCastMatrix                    |  1,559.660 μs |     682.443 μs |    177.2282 μs |  1,469.4000 μs |         - |         - |         - |      410272 B |
| JoinLengthNumericMatrix                 |  1,393.800 μs |      56.601 μs |      8.7590 μs |  1,394.6000 μs |         - |         - |         - |      461952 B |
| JoinTextCaseLengthMatrix                |  1,392.475 μs |     594.351 μs |     91.9765 μs |  1,397.1000 μs |         - |         - |         - |      432440 B |
| JoinDistinctCaseMatrix                  |    750.625 μs |     178.288 μs |     27.5903 μs |    745.0500 μs |         - |         - |         - |      341016 B |
| JoinDistinctHavingMatrix                |  1,195.720 μs |     460.733 μs |    119.6509 μs |  1,199.6000 μs |         - |         - |         - |      401256 B |
| SelectJoinTypedExpressionMatrix         |  1,389.275 μs |     416.124 μs |     64.3957 μs |  1,412.1000 μs |         - |         - |         - |      434704 B |
| SelectJoinNullAggregateMatrix           |  1,391.775 μs |     587.914 μs |     90.9803 μs |  1,359.9000 μs |         - |         - |         - |      429944 B |
| SelectJoinCastNullMatrix                |  1,146.750 μs |     339.284 μs |     52.5046 μs |  1,149.0500 μs |         - |         - |         - |      392920 B |
| SelectJoinCastTextComparisonMatrix      |  1,415.300 μs |     632.446 μs |    164.2442 μs |  1,352.3000 μs |         - |         - |         - |      425784 B |
| SelectJoinHavingCastMatrix              |  1,553.400 μs |     460.194 μs |     71.2155 μs |  1,555.7500 μs |         - |         - |         - |      410272 B |
| SelectJoinLengthNumericMatrix           |  1,411.100 μs |     434.293 μs |     67.2073 μs |  1,400.3000 μs |         - |         - |         - |      461952 B |
| SelectJoinTextCaseLengthMatrix          |  1,240.950 μs |     506.438 μs |     78.3718 μs |  1,202.4000 μs |         - |         - |         - |      432440 B |
| SelectJoinDistinctCaseMatrix            |    830.750 μs |     416.763 μs |     64.4945 μs |    826.9500 μs |         - |         - |         - |      341016 B |
| SelectJoinDistinctHavingMatrix          |  1,248.460 μs |     705.088 μs |    183.1092 μs |  1,197.5000 μs |         - |         - |         - |      401256 B |
| SelectJoinTemporalMatrix                |    977.800 μs |     180.372 μs |     27.9128 μs |    977.4500 μs |         - |         - |         - |      342328 B |
| SelectJoinWindowMatrix                  |    993.675 μs |     431.035 μs |     66.7031 μs |    998.6000 μs |         - |         - |         - |      317720 B |
| SelectJoinWindowTemporalMatrix          |  1,328.625 μs |     188.315 μs |     29.1420 μs |  1,321.8000 μs |         - |         - |         - |      374808 B |
| SelectJoinWindowAggregateTemporalMatrix |  2,083.875 μs |     641.368 μs |     99.2525 μs |  2,079.0000 μs |         - |         - |         - |      479032 B |
| StringSplitProjection                   |      3.620 μs |       8.319 μs |      2.1603 μs |      3.3000 μs |         - |         - |         - |             - |
| SelectStringSplitFunction               |      2.380 μs |       8.904 μs |      2.3124 μs |      1.1000 μs |         - |         - |         - |             - |
| ForJsonPathProjection                   |      3.075 μs |       4.200 μs |      0.6500 μs |      3.2000 μs |         - |         - |         - |             - |
| SelectForJsonPath                       |      3.720 μs |       3.459 μs |      0.8983 μs |      4.0000 μs |         - |         - |         - |             - |
| JoinWindowTemporalMatrix                |  1,107.075 μs |     297.817 μs |     46.0876 μs |  1,094.9500 μs |         - |         - |         - |      374808 B |
| JoinTemporalMatrix                      |  1,241.650 μs |     570.427 μs |     88.2742 μs |  1,245.8500 μs |         - |         - |         - |      342328 B |
| JoinWindowMatrix                        |    847.425 μs |     260.474 μs |     40.3087 μs |    853.9000 μs |         - |         - |         - |      317720 B |
| JoinWindowAggregateTemporalMatrix       |  1,942.725 μs |     573.580 μs |     88.7622 μs |  1,926.8000 μs |         - |         - |         - |      479032 B |
| ApplyTemporalComposite                  |  3,793.820 μs |     740.548 μs |    192.3179 μs |  3,875.7000 μs |         - |         - |         - |     1186760 B |
| SelectApplyTemporalComposite            |  4,528.800 μs |   1,218.737 μs |    316.5022 μs |  4,613.9000 μs |         - |         - |         - |     1186760 B |
| ApplyWindowTemporalComposite            |  4,649.550 μs |     952.134 μs |    147.3437 μs |  4,672.1500 μs |         - |         - |         - |     1311640 B |
| SelectApplyWindowTemporalComposite      |  3,503.250 μs |     637.107 μs |     98.5930 μs |  3,492.3000 μs |         - |         - |         - |     1311640 B |
| PartitionPruningSelect                  |    321.425 μs |      69.354 μs |     10.7326 μs |    321.0000 μs |         - |         - |         - |       89192 B |
| SelectPartitionPruning                  |    480.700 μs |     239.823 μs |     62.2813 μs |    458.4000 μs |         - |         - |         - |       89192 B |
| WindowLead                              |    509.060 μs |     440.754 μs |    114.4625 μs |    495.8000 μs |         - |         - |         - |       72592 B |
| WindowRankDenseRank                     |  1,095.520 μs |     314.290 μs |     81.6201 μs |  1,090.3000 μs |         - |         - |         - |      195384 B |
| WindowFirstLastValue                    |    645.075 μs |     185.098 μs |     28.6442 μs |    640.4000 μs |         - |         - |         - |      133152 B |
| WindowNtile                             |    682.425 μs |     283.365 μs |     43.8511 μs |    677.1000 μs |         - |         - |         - |      105944 B |
| WindowPercentRankCumeDist               |    968.950 μs |     243.851 μs |     37.7362 μs |    972.2000 μs |         - |         - |         - |      160856 B |
| WindowNthValue                          |    540.900 μs |     245.595 μs |     63.7804 μs |    536.6000 μs |         - |         - |         - |      107664 B |
| SelectWindowRankDenseRank               |  1,335.410 μs |     495.029 μs |    128.5576 μs |  1,341.7500 μs |         - |         - |         - |      195384 B |
| SelectWindowFirstLastValue              |    645.940 μs |     368.250 μs |     95.6334 μs |    636.4000 μs |         - |         - |         - |      133152 B |
| SelectWindowNtile                       |    463.700 μs |     190.422 μs |     29.4681 μs |    455.0000 μs |         - |         - |         - |      105944 B |
| SelectWindowPercentRankCumeDist         |    813.580 μs |     298.640 μs |     77.5559 μs |    798.6000 μs |         - |         - |         - |      160856 B |
| SelectWindowNthValue                    |    501.120 μs |     190.936 μs |     49.5854 μs |    492.7000 μs |         - |         - |         - |      107664 B |
| InsertBatch10                           |  1,632.600 μs |     475.676 μs |     73.6115 μs |  1,649.6000 μs |         - |         - |         - |      547400 B |
| BatchInsert10                           |  1,227.940 μs |   1,087.992 μs |    282.5481 μs |  1,240.2000 μs |         - |         - |         - |      313968 B |
| BatchInsert100                          |  5,916.640 μs |  15,055.922 μs |  3,909.9751 μs |  3,368.8000 μs |         - |         - |         - |     1255568 B |
| BatchMixedReadWrite                     |  1,288.200 μs |     885.441 μs |    229.9463 μs |  1,205.1000 μs |         - |         - |         - |      316384 B |
| BatchScalar                             |  1,328.900 μs |   1,270.631 μs |    329.9788 μs |  1,212.3000 μs |         - |         - |         - |      302952 B |
| BatchNonQuery                           |  1,520.050 μs |     197.409 μs |     30.5492 μs |  1,523.2000 μs |         - |         - |         - |      295920 B |
| BatchReaderMultiResult                  |  1,168.975 μs |     276.722 μs |     42.8231 μs |  1,184.9500 μs |         - |         - |         - |      301080 B |
| BatchTransactionControl                 |    948.100 μs |     732.358 μs |    190.1911 μs |    835.4000 μs |         - |         - |         - |      234888 B |
| ParseMultiStatementBatch                |      7.920 μs |       4.600 μs |      1.1946 μs |      8.3000 μs |         - |         - |         - |        2488 B |
| RowCountInBatch                         |    828.200 μs |     425.382 μs |     65.8283 μs |    827.8500 μs |         - |         - |         - |      246440 B |
| BatchRowCountInBatch                    |    816.900 μs |     210.599 μs |     32.5905 μs |    806.4500 μs |         - |         - |         - |      251752 B |
| RowCountAfterInsert                     |    723.625 μs |     135.401 μs |     20.9535 μs |    731.5000 μs |         - |         - |         - |      204016 B |
| RowCountAfterUpdate                     |    804.225 μs |     142.514 μs |     22.0542 μs |    813.8000 μs |         - |         - |         - |      258688 B |
| RowCountAfterSelect                     |    271.880 μs |     230.692 μs |     59.9099 μs |    305.0000 μs |         - |         - |         - |       42528 B |
| ConnectionOpen                          |     26.500 μs |      22.998 μs |      3.5590 μs |     26.8000 μs |         - |         - |         - |       17384 B |
| CreateSchema                            |    408.750 μs |     177.174 μs |     27.4178 μs |    414.0500 μs |         - |         - |         - |      148664 B |
| CreateTable                             |    472.980 μs |     368.895 μs |     95.8010 μs |    474.9000 μs |         - |         - |         - |      148664 B |
| InsertSingle                            |  1,000.140 μs |     459.521 μs |    119.3363 μs |    970.8000 μs |         - |         - |         - |      264432 B |
| InsertCustomStartId                     |  1,373.750 μs |     375.800 μs |     58.1555 μs |  1,370.6000 μs |         - |         - |         - |      375480 B |
| InsertDefaultColumns                    |  1,933.420 μs |   1,128.228 μs |    292.9971 μs |  1,840.7000 μs |         - |         - |         - |      280776 B |
| InsertNullableColumns                   |  1,229.025 μs |   1,012.160 μs |    156.6330 μs |  1,187.6000 μs |         - |         - |         - |      154040 B |
| InsertNotNullWithoutDefault             |    408.200 μs |     115.497 μs |     29.9943 μs |    410.1000 μs |         - |         - |         - |       75008 B |
| CheckConstraintsValidInsert             |  2,257.460 μs |     281.851 μs |     73.1959 μs |  2,270.1000 μs |         - |         - |         - |      209656 B |
| CheckConstraintsInvalidInsert           |  1,920.125 μs |     922.259 μs |    142.7206 μs |  1,872.9500 μs |         - |         - |         - |      143496 B |
| CheckConstraintsInvalidUpdate           |  2,383.140 μs |     447.807 μs |    116.2941 μs |  2,352.5000 μs |         - |         - |         - |      234864 B |
| InsertBatch100                          | 13,075.575 μs |     922.452 μs |    142.7505 μs | 13,111.5000 μs |         - |         - |         - |     3435248 B |
| InsertBatch100Parallel                  | 14,047.150 μs |   6,092.278 μs |    942.7868 μs | 13,825.0000 μs |         - |         - |         - |     5313464 B |
| SelectByPk                              |    291.640 μs |     179.524 μs |     46.6219 μs |    294.6000 μs |         - |         - |         - |       46104 B |
| SelectJoin                              |    409.880 μs |     162.514 μs |     42.2045 μs |    402.0000 μs |         - |         - |         - |       94480 B |
| SelectJoinCount                         |    410.750 μs |     295.195 μs |     45.6817 μs |    408.2500 μs |         - |         - |         - |       94480 B |
| AllRowsCount                            |    335.300 μs |     117.076 μs |     18.1176 μs |    336.1500 μs |         - |         - |         - |       84608 B |
| SelectAllRowsCount                      |    466.740 μs |     299.979 μs |     77.9035 μs |    432.8000 μs |         - |         - |         - |       84608 B |
| AllRowsSnapshot                         |    408.125 μs |     137.258 μs |     21.2409 μs |    414.8000 μs |         - |         - |         - |       93240 B |
| SelectAllRowsSnapshot                   |    686.920 μs |     316.831 μs |     82.2801 μs |    700.7000 μs |         - |         - |         - |       93240 B |
| UpdateByPk                              |    973.920 μs |     394.866 μs |    102.5453 μs |    942.9000 μs |         - |         - |         - |      313304 B |
| UpdateDeleteRoundTrip                   |  1,312.500 μs |     302.987 μs |     46.8876 μs |  1,326.6500 μs |         - |         - |         - |      347296 B |
| ParameterUpdateDeleteRoundTrip          |  1,130.350 μs |     317.876 μs |     49.1916 μs |  1,142.1500 μs |         - |         - |         - |      357472 B |
| DeleteByPk                              |  1,180.875 μs |     430.683 μs |     66.6487 μs |  1,158.5500 μs |         - |         - |         - |      307176 B |
| ParameterProjection                     |  1,903.825 μs |     414.849 μs |     64.1984 μs |  1,908.4500 μs |         - |         - |         - |      439944 B |
| ParameterInsertSingle                   |  1,106.875 μs |     383.781 μs |     59.3906 μs |  1,106.6000 μs |         - |         - |         - |      262840 B |
| ParameterInsertRoundTrip                |  2,445.850 μs |     971.701 μs |    150.3717 μs |  2,496.4500 μs |         - |         - |         - |      524256 B |
| ParameterInsertNullRoundTrip            |  1,499.325 μs |     580.993 μs |     89.9093 μs |  1,510.6000 μs |         - |         - |         - |      347760 B |
| ParameterSelectByNameMatrix             |    452.100 μs |     342.903 μs |     89.0508 μs |    424.0000 μs |         - |         - |         - |       68800 B |
| ParameterSelectByIdMatrix               |    288.580 μs |     119.120 μs |     30.9350 μs |    301.2000 μs |         - |         - |         - |       53640 B |
| ParameterRoundTripMatrix                |  1,349.800 μs |     380.354 μs |     58.8602 μs |  1,354.6500 μs |         - |         - |         - |      342888 B |
| ParameterTypeMatrix                     |  3,379.000 μs |   1,692.790 μs |    261.9611 μs |  3,345.5000 μs |         - |         - |         - |      918920 B |
| ParameterDateCurrencyMatrix             |  2,547.875 μs |     701.329 μs |    108.5314 μs |  2,587.2000 μs |         - |         - |         - |      754304 B |
| SelectParameterByName                   |    426.900 μs |     386.107 μs |    100.2707 μs |    373.2000 μs |         - |         - |         - |       68800 B |
| SelectParameterById                     |    313.375 μs |     220.313 μs |     34.0936 μs |    314.2000 μs |         - |         - |         - |       53640 B |
| SelectParameterRoundTripMatrix          |  1,480.825 μs |     720.032 μs |    111.4258 μs |  1,432.5500 μs |         - |         - |         - |      342888 B |
| SelectParameterTypeMatrix               |  3,369.620 μs |   1,637.169 μs |    425.1676 μs |  3,404.5000 μs |         - |         - |         - |      918920 B |
| SelectParameterDateCurrencyMatrix       |  2,605.440 μs |   1,609.925 μs |    418.0924 μs |  2,618.2000 μs |         - |         - |         - |      754304 B |
| TypedFieldStorageMatrix                 |  3,053.800 μs |     715.051 μs |    110.6549 μs |  3,080.3500 μs |         - |         - |         - |      730544 B |
| TypedFieldFunctionMatrix                |  2,473.450 μs |     619.580 μs |     95.8806 μs |  2,454.3000 μs |         - |         - |         - |      599984 B |
| TypedFieldCalculationMatrix             |  2,328.300 μs |     286.175 μs |     44.2860 μs |  2,345.2000 μs |         - |         - |         - |      628464 B |
| TypedFieldAndFunctionBlend              |  4,112.900 μs |     825.696 μs |    127.7773 μs |  4,114.2500 μs |         - |         - |         - |     1013808 B |
| TypedFieldCompoundPredicateMatrix       |  1,319.900 μs |     395.797 μs |     61.2500 μs |  1,318.6500 μs |         - |         - |         - |      370144 B |
| TypedFieldCastCalculationMatrix         |  2,895.225 μs |     171.374 μs |     26.5204 μs |  2,896.6000 μs |         - |         - |         - |      704984 B |
| CastCalculationMatrix                   |  2,758.125 μs |   1,212.565 μs |    187.6458 μs |  2,809.4000 μs |         - |         - |         - |      704944 B |
| TypedFieldNullComparisonMatrix          |  2,616.800 μs |   1,010.434 μs |    156.3658 μs |  2,644.8000 μs |         - |         - |         - |      655104 B |
| NullComparisonMatrix                    |  2,632.675 μs |     617.691 μs |     95.5883 μs |  2,615.2500 μs |         - |         - |         - |      655104 B |
| TypedFieldTextLengthMatrix              |  2,704.950 μs |     287.029 μs |     44.4181 μs |  2,684.6000 μs |         - |         - |         - |      736128 B |
| TextLengthMatrix                        |  3,145.750 μs |     781.999 μs |    121.0153 μs |  3,127.9000 μs |         - |         - |         - |      736128 B |
| TypedFieldTextCaseMatrix                |  2,542.925 μs |     157.431 μs |     24.3626 μs |  2,549.9000 μs |         - |         - |         - |      654888 B |
| TextCaseMatrix                          |  2,422.175 μs |     475.491 μs |     73.5828 μs |  2,423.0000 μs |         - |         - |         - |      654888 B |
| TypedFieldPredicateMatrix               |  2,245.720 μs |     357.359 μs |     92.8049 μs |  2,266.4000 μs |         - |         - |         - |      525352 B |
| StoredProcedureCall                     |    192.025 μs |      43.378 μs |      6.7129 μs |    193.5500 μs |         - |         - |         - |       13496 B |
| SequenceNextValue                       |    140.650 μs |      67.602 μs |     10.4615 μs |    140.1500 μs |         - |         - |         - |       27072 B |
| SequenceNextValues                      |    136.260 μs |     106.540 μs |     27.6682 μs |    141.5000 μs |         - |         - |         - |       29520 B |
| SequenceCurrentValue                    |    162.050 μs |     120.582 μs |     18.6602 μs |    155.5000 μs |         - |         - |         - |       35544 B |
| SequenceInsertRoundTrip                 |  1,427.200 μs |     524.838 μs |     81.2192 μs |  1,415.0000 μs |         - |         - |         - |      345576 B |
| SequenceInsertExpression                |  1,661.480 μs |     371.495 μs |     96.4762 μs |  1,642.1000 μs |         - |         - |         - |      323712 B |
| SequenceSelectProjection                |    348.300 μs |     288.900 μs |     44.7076 μs |    345.0500 μs |         - |         - |         - |       61848 B |
| SequenceExpressionFilter                |  1,143.920 μs |     390.165 μs |    101.3246 μs |  1,117.4000 μs |         - |         - |         - |      336032 B |
| SequenceCaseWhereMatrix                 |    999.400 μs |     334.671 μs |     51.7907 μs |  1,000.5000 μs |         - |         - |         - |      166968 B |
| SequenceTemporalMatrix                  |    636.675 μs |     459.870 μs |     71.1653 μs |    621.0500 μs |         - |         - |         - |      115184 B |
| SequenceJoinAggregate                   |  3,153.925 μs |     306.620 μs |     47.4498 μs |  3,136.1000 μs |         - |         - |         - |     1079080 B |
| ExecutionPlan                           |    259.920 μs |     219.818 μs |     57.0860 μs |    230.6000 μs |         - |         - |         - |       45552 B |
| ExecutionPlanSelect                     |    231.875 μs |     183.300 μs |     28.3659 μs |    221.1000 μs |         - |         - |         - |       45552 B |
| ExecutionPlanJoin                       |    421.425 μs |     206.048 μs |     31.8861 μs |    435.4500 μs |         - |         - |         - |       80472 B |
| ExecutionPlanDml                        |    207.475 μs |     577.188 μs |     89.3205 μs |    169.3500 μs |         - |         - |         - |       30584 B |
| DebugTraceSelect                        |    188.575 μs |      67.466 μs |     10.4404 μs |    187.4000 μs |         - |         - |         - |       45648 B |
| DebugTraceBatch                         |    322.420 μs |     128.732 μs |     33.4314 μs |    326.9000 μs |         - |         - |         - |       84752 B |
| DebugTraceJson                          |     32.280 μs |      37.418 μs |      9.7174 μs |     36.4000 μs |         - |         - |         - |         952 B |
| LastExecutionPlansHistory               |    232.175 μs |      85.750 μs |     13.2699 μs |    234.0000 μs |         - |         - |         - |       56464 B |
| ParseStringAggregateWithinGroup         |      9.700 μs |      14.101 μs |      3.6620 μs |      7.8000 μs |         - |         - |         - |        1144 B |
| Upsert                                  |  1,122.775 μs |     341.923 μs |     52.9129 μs |  1,107.5500 μs |         - |         - |         - |      331992 B |
| MergeInsertThenUpdate                   |      1.900 μs |       5.079 μs |      1.3191 μs |      2.4000 μs |         - |         - |         - |             - |
| UpsertInsertThenUpdate                  |  1,495.740 μs |     331.051 μs |     85.9728 μs |  1,512.6000 μs |         - |         - |         - |      373816 B |
| StringAggregate                         |    386.800 μs |     236.089 μs |     61.3116 μs |    356.8000 μs |         - |         - |         - |       65704 B |
| DateScalar                              |    196.260 μs |     193.490 μs |     50.2488 μs |    179.7000 μs |         - |         - |         - |       30504 B |
| ScalarTemporalMatrix                    |    648.520 μs |     363.253 μs |     94.3355 μs |    644.9000 μs |         - |         - |         - |      157656 B |
| MathFunctions                           |    994.800 μs |     118.640 μs |     18.3597 μs |    998.2000 μs |         - |         - |         - |      396432 B |
| MathLogBaseFunction                     |      2.900 μs |       2.612 μs |      0.6782 μs |      2.9000 μs |         - |         - |         - |             - |
| MathLog2Function                        |      2.850 μs |       6.342 μs |      0.9815 μs |      3.2500 μs |         - |         - |         - |             - |
| MathPiFunction                          |      2.520 μs |       4.486 μs |      1.1649 μs |      2.8000 μs |         - |         - |         - |             - |
| MathRandFunction                        |    174.300 μs |     181.368 μs |     28.0668 μs |    185.9000 μs |         - |         - |         - |       32784 B |
| MathRemainderFunction                   |      3.240 μs |       5.284 μs |      1.3722 μs |      3.4000 μs |         - |         - |         - |             - |
| MathTruncFunction                       |      1.960 μs |       5.185 μs |      1.3465 μs |      2.0000 μs |         - |         - |         - |             - |
| MathCotFunction                         |    204.820 μs |     131.499 μs |     34.1498 μs |    202.7000 μs |         - |         - |         - |       32440 B |
| MySqlUtilityMathFunctions               |      2.320 μs |       4.719 μs |      1.2256 μs |      3.1000 μs |         - |         - |         - |             - |
| GreatestLeastModFunctions               |      2.320 μs |      11.168 μs |      2.9003 μs |      0.6000 μs |         - |         - |         - |             - |
| Db2AliasMathFunctions                   |    418.725 μs |     111.362 μs |     17.2334 μs |    419.0500 μs |         - |         - |         - |      131464 B |
| FirebirdAliasMathFunctions              |      2.810 μs |       2.851 μs |      0.7403 μs |      2.9500 μs |         - |         - |         - |             - |
| MathTranscendentalFunctions             |    673.000 μs |     348.423 μs |     90.4844 μs |    681.3000 μs |         - |         - |         - |      252096 B |
| SqlServerMetadataFunctions              |    138.775 μs |      83.595 μs |     12.9364 μs |    141.1500 μs |         - |         - |         - |       24608 B |
| ScopeIdentity                           |    139.320 μs |     125.219 μs |     32.5189 μs |    137.2000 μs |         - |         - |         - |       24192 B |
| SqlServerSystemFunctions                |    132.560 μs |      98.111 μs |     25.4791 μs |    126.4000 μs |         - |         - |         - |       24520 B |
| SqlServerSpecialFunctions               |    137.610 μs |     101.933 μs |     26.4717 μs |    126.1500 μs |         - |         - |         - |       24264 B |
| SqlServerContextFunctions               |    154.900 μs |     145.716 μs |     37.8419 μs |    167.0000 μs |         - |         - |         - |       24296 B |
| SqlServerTransactionStateFunctions      |    128.300 μs |      32.567 μs |      5.0398 μs |    129.0000 μs |         - |         - |         - |       24336 B |
| SqlServerSessionFunctions               |    131.210 μs |     148.877 μs |     38.6629 μs |    110.2500 μs |         - |         - |         - |       24456 B |
| StringBasicFunctions                    |    132.400 μs |     104.221 μs |     27.0659 μs |    133.1000 μs |         - |         - |         - |       24216 B |
| StringUtilityFunctions                  |    139.375 μs |      54.099 μs |      8.3719 μs |    139.1500 μs |         - |         - |         - |       24304 B |
| StringMetadataFunctions                 |    133.440 μs |     108.047 μs |     28.0594 μs |    139.9000 μs |         - |         - |         - |       24264 B |
| StringEscape                            |      2.560 μs |       6.891 μs |      1.7897 μs |      2.8000 μs |         - |         - |         - |             - |
| Translate                               |      2.450 μs |       9.230 μs |      1.4283 μs |      3.0500 μs |         - |         - |         - |             - |
| FormatMessage                           |      2.720 μs |       5.090 μs |      1.3217 μs |      3.2000 μs |         - |         - |         - |             - |
| IsJson                                  |      2.525 μs |       7.450 μs |      1.1529 μs |      3.0500 μs |         - |         - |         - |             - |
| Format                                  |      2.000 μs |       5.446 μs |      1.4142 μs |      2.6000 μs |         - |         - |         - |             - |
| ParseFamily                             |    127.725 μs |      75.875 μs |     11.7418 μs |    131.2500 μs |         - |         - |         - |       24168 B |
| Soundex                                 |    124.750 μs |      53.058 μs |      8.2108 μs |    125.7500 μs |         - |         - |         - |       24136 B |
| Compression                             |    135.800 μs |      84.823 μs |     22.0283 μs |    137.1000 μs |         - |         - |         - |       24176 B |
| ApproxCountDistinct                     |    113.070 μs |      98.490 μs |     25.5775 μs |    104.1500 μs |         - |         - |         - |       24344 B |
| PercentileAggregateFunctions            |      2.640 μs |       9.103 μs |      2.3639 μs |      2.7000 μs |         - |         - |         - |             - |
| SqlServerAggregateFunctions             |    127.420 μs |     104.146 μs |     27.0465 μs |    133.3000 μs |         - |         - |         - |       24472 B |
| StringAggregateOrdered                  |    399.275 μs |     146.500 μs |     22.6710 μs |    402.8500 μs |         - |         - |         - |       65704 B |
| StringAggregateDistinct                 |    529.100 μs |     203.047 μs |     31.4217 μs |    534.3000 μs |         - |         - |         - |       78608 B |
| StringAggregateCustomSeparator          |    410.875 μs |     134.658 μs |     20.8385 μs |    416.4000 μs |         - |         - |         - |       65704 B |
| StringAggregateLargeGroup               |    393.150 μs |      96.302 μs |     14.9029 μs |    398.0000 μs |         - |         - |         - |       69568 B |
| StringAggregateSummaryMatrix            |    972.970 μs |     227.847 μs |     59.1713 μs |    997.9500 μs |         - |         - |         - |      191744 B |
| StringAggregateGroupCaseMatrix          |    728.980 μs |     257.207 μs |     66.7958 μs |    760.5000 μs |         - |         - |         - |      152088 B |
| StringAggregationSummaryMatrix          |    873.500 μs |     312.562 μs |     81.1714 μs |    833.8000 μs |         - |         - |         - |      191744 B |
| StringAggregationGroupCaseMatrix        |    663.550 μs |     245.955 μs |     38.0617 μs |    659.6500 μs |         - |         - |         - |      152088 B |
| StringAggregationVariants               |  1,491.960 μs |     731.669 μs |    190.0122 μs |  1,398.9000 μs |         - |         - |         - |      345288 B |
| SequenceNextValue                       |    155.940 μs |     210.780 μs |     54.7390 μs |    150.5000 μs |         - |         - |         - |       27072 B |
| ParseJsonExtract                        |      8.260 μs |      13.371 μs |      3.4725 μs |      6.6000 μs |         - |         - |         - |         800 B |
| JsonInsertCast                          |    231.000 μs |     185.162 μs |     28.6540 μs |    234.9000 μs |         - |         - |         - |       38264 B |
| JsonInsertCastReturnsNull               |    178.700 μs |      62.252 μs |      9.6336 μs |    174.3000 μs |         - |         - |         - |       38264 B |
| JsonScalarRead                          |    209.200 μs |     211.284 μs |     54.8699 μs |    189.8000 μs |         - |         - |         - |       37648 B |
| JsonPathRead                            |    243.580 μs |     151.581 μs |     39.3650 μs |    241.0000 μs |         - |         - |         - |       39056 B |
| JsonMissingPathRead                     |    206.000 μs |      33.731 μs |      5.2198 μs |    205.7500 μs |         - |         - |         - |       37664 B |
| JsonMissingPathReturnsNull              |    208.800 μs |     156.407 μs |     24.2041 μs |    217.9000 μs |         - |         - |         - |       37664 B |
| JsonQueryRootFragment                   |    247.000 μs |     159.448 μs |     24.6748 μs |    244.1500 μs |         - |         - |         - |       38800 B |
| JsonModifyReplace                       |      2.980 μs |       1.914 μs |      0.4970 μs |      3.2000 μs |         - |         - |         - |             - |
| JsonTypedFieldMatrix                    |  2,591.900 μs |     627.444 μs |     97.0976 μs |  2,595.9500 μs |         - |         - |         - |      622896 B |
| JsonEachFromArray                       |      3.140 μs |       7.370 μs |      1.9139 μs |      3.2000 μs |         - |         - |         - |             - |
| JsonEachFromObject                      |      3.340 μs |       6.606 μs |      1.7155 μs |      3.1000 μs |         - |         - |         - |             - |
| JsonTreeStructure                       |      3.000 μs |       1.668 μs |      0.2582 μs |      3.0000 μs |         - |         - |         - |             - |
| OpenJsonArray                           |      2.620 μs |       2.755 μs |      0.7155 μs |      2.9000 μs |         - |         - |         - |             - |
| CreateTableWithFK                       |    798.520 μs |     288.552 μs |     74.9361 μs |    790.3000 μs |         - |         - |         - |      278648 B |
| CreateTableWithFKInsert                 |    712.050 μs |      96.265 μs |     14.8971 μs |    710.8500 μs |         - |         - |         - |      278760 B |
| InsertInTableWithFK                     |    776.625 μs |      95.376 μs |     14.7595 μs |    773.6000 μs |         - |         - |         - |      278760 B |
| DropTable                               |    460.775 μs |      73.115 μs |     11.3147 μs |    464.8500 μs |         - |         - |         - |      148664 B |
| TempTableCreateAndUse                   |  1,080.075 μs |     242.021 μs |     37.4530 μs |  1,078.4500 μs |         - |         - |         - |      292632 B |
| TempTableCrossConnectionIsolation       |    702.800 μs |     356.484 μs |     55.1663 μs |    690.8000 μs |         - |         - |         - |      173488 B |
| ResetVolatileData                       |     39.575 μs |      80.112 μs |     12.3974 μs |     42.1500 μs |         - |         - |         - |       18896 B |
| ResetAllVolatileData                    |    105.660 μs |     113.460 μs |     29.4653 μs |     94.0000 μs |         - |         - |         - |       20728 B |
| ConnectionReopenAfterClose              |     37.420 μs |      57.580 μs |     14.9533 μs |     37.8000 μs |         - |         - |         - |       17896 B |
| FluentSchemaBuild                       |      4.300 μs |       8.686 μs |      1.3441 μs |      4.8500 μs |         - |         - |         - |         216 B |
| FluentSeed100                           |     13.920 μs |       8.887 μs |      2.3080 μs |     13.4000 μs |         - |         - |         - |        8040 B |
| FluentSeed1000                          |     42.700 μs |      14.049 μs |      2.1741 μs |     42.6500 μs |         - |         - |         - |       80040 B |
| FluentScenarioCompose                   |      8.850 μs |       7.358 μs |      1.1387 μs |      9.2500 μs |         - |         - |         - |        1320 B |
| SchemaSnapshotExport                    |     33.500 μs |      45.627 μs |     11.8493 μs |     37.3000 μs |         - |         - |         - |        5192 B |
| SchemaSnapshotToJson                    |     18.120 μs |      41.472 μs |     10.7702 μs |     24.3000 μs |         - |         - |         - |         272 B |
| SchemaSnapshotLoadJson                  |     13.100 μs |      21.163 μs |      5.4959 μs |     13.0000 μs |         - |         - |         - |         368 B |
| SchemaSnapshotApply                     |     23.950 μs |      68.764 μs |     10.6413 μs |     20.2000 μs |         - |         - |         - |        5192 B |
| SchemaSnapshotRoundTrip                 |    122.740 μs |     149.154 μs |     38.7348 μs |    122.7000 μs |         - |         - |         - |       11480 B |
| SchemaSnapshotCompare                   |     85.775 μs |     142.988 μs |     22.1276 μs |     77.3000 μs |         - |         - |         - |       16968 B |
| TemporalCurrentTimestamp                |    184.660 μs |     116.533 μs |     30.2631 μs |    179.4000 μs |         - |         - |         - |       30504 B |
| TemporalDateAdd                         |    355.125 μs |     251.618 μs |     38.9381 μs |    360.1500 μs |         - |         - |         - |       35400 B |
| TemporalNowWhere                        |    136.725 μs |      35.957 μs |      5.5644 μs |    135.8500 μs |         - |         - |         - |       16504 B |
| TemporalNowOrderBy                      |    376.480 μs |     234.662 μs |     60.9408 μs |    366.5000 μs |         - |         - |         - |       44744 B |
| TemporalFieldMatrix                     |  3,167.700 μs |     942.478 μs |    145.8495 μs |  3,097.3000 μs |         - |         - |         - |      593768 B |
| TemporalComparisonMatrix                |  3,138.700 μs |     874.758 μs |    135.3697 μs |  3,098.3000 μs |         - |         - |         - |      530776 B |
| TemporalArithmeticMatrix                |  3,332.940 μs |     655.603 μs |    170.2580 μs |  3,363.7000 μs |         - |         - |         - |      603280 B |
| TemporalDateTrunc                       |      3.700 μs |       5.196 μs |      0.8042 μs |      4.0500 μs |         - |         - |         - |             - |
| TemporalTimeZoneOffset                  |      4.020 μs |       5.569 μs |      1.4464 μs |      4.2000 μs |         - |         - |         - |             - |
| TemporalFromParts                       |      2.340 μs |       5.025 μs |      1.3050 μs |      2.3000 μs |         - |         - |         - |             - |
| TemporalEndOfMonth                      |      2.700 μs |       6.602 μs |      1.7146 μs |      3.0000 μs |         - |         - |         - |             - |
| TemporalDateDiffBig                     |      3.125 μs |       6.927 μs |      1.0720 μs |      3.4000 μs |         - |         - |         - |             - |
| SavepointCreate                         |     77.550 μs |      61.922 μs |      9.5824 μs |     75.0000 μs |         - |         - |         - |        4288 B |
| RollbackToSavepoint                     |  1,766.150 μs |     515.120 μs |     79.7154 μs |  1,739.6000 μs |         - |         - |         - |      257952 B |
| ReleaseSavepoint                        |    100.080 μs |     115.215 μs |     29.9209 μs |     85.1000 μs |         - |         - |         - |        7376 B |
| NestedSavepointFlow                     |  1,633.020 μs |   1,053.864 μs |    273.6851 μs |  1,549.3000 μs |         - |         - |         - |      294376 B |
| TransactionCommit                       |  1,107.700 μs |     643.287 μs |     99.5494 μs |  1,068.4500 μs |         - |         - |         - |      221568 B |
| TransactionRollback                     |    947.175 μs |     412.836 μs |     63.8869 μs |    938.2500 μs |         - |         - |         - |      221568 B |
| TransactionalUpdateDeleteCommit         |  1,405.200 μs |   1,362.964 μs |    353.9575 μs |  1,186.8000 μs |         - |         - |         - |      350576 B |
| ParameterTransactionCommit              |  2,377.180 μs |     985.296 μs |    255.8783 μs |  2,375.8000 μs |         - |         - |         - |      525432 B |
| ParameterTransactionRollback            |  1,750.450 μs |     754.564 μs |    116.7696 μs |  1,718.2000 μs |         - |         - |         - |      291104 B |
| TempTableRollback                       |    692.275 μs |     769.258 μs |    119.0435 μs |    643.8000 μs |         - |         - |         - |      141472 B |
