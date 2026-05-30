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
| Method                                  | Mean [μs]        | Error [μs]       | StdDev [μs]     | Median [μs]      | Gen0      | Allocated [B] |
|---------------------------------------- |-----------------:|-----------------:|----------------:|-----------------:|----------:|--------------:|
| CteSimple                               |     2,266.650 μs |       437.091 μs |      67.6403 μs |     2,262.800 μs |         - |      138960 B |
| SelectCteSimple                         |     2,270.400 μs |     1,681.060 μs |     436.5660 μs |     2,425.300 μs |         - |      138960 B |
| WindowRowNumber                         |     3,445.300 μs |     4,469.253 μs |   1,160.6509 μs |     2,754.400 μs |         - |      140360 B |
| WindowLag                               |     2,584.200 μs |     1,856.246 μs |     482.0611 μs |     2,521.900 μs |         - |      139824 B |
| SelectExistsPredicate                   |     2,283.830 μs |       850.847 μs |     220.9623 μs |     2,284.150 μs |         - |      140224 B |
| SelectNotExistsPredicate                |     2,491.420 μs |       975.468 μs |     253.3260 μs |     2,375.800 μs |         - |      140088 B |
| SelectLeftJoinAntiJoin                  |     3,026.510 μs |     1,052.160 μs |     273.2427 μs |     3,063.550 μs |         - |      140080 B |
| SelectCorrelatedCount                   |     2,169.700 μs |       740.581 μs |     192.3265 μs |     2,219.000 μs |         - |      141680 B |
| SelectScalarCaseMatrix                  |     2,494.875 μs |     2,063.835 μs |     319.3808 μs |     2,610.000 μs |         - |      168600 B |
| GroupByHaving                           |     2,086.080 μs |     1,487.594 μs |     386.3233 μs |     1,945.700 μs |         - |      139512 B |
| SelectGroupByHaving                     |     1,541.475 μs |       837.610 μs |     129.6210 μs |     1,537.200 μs |         - |      139512 B |
| UnionAllProjection                      |     2,081.420 μs |     1,206.237 μs |     313.2559 μs |     2,005.700 μs |         - |      139320 B |
| SelectUnionAllProjection                |     2,296.260 μs |     1,348.417 μs |     350.1796 μs |     2,284.700 μs |         - |      139320 B |
| UnionDistinctProjection                 |     2,112.480 μs |     1,073.387 μs |     278.7552 μs |     2,042.900 μs |         - |      139448 B |
| SelectUnionDistinctProjection           |     2,381.280 μs |     1,483.859 μs |     385.3534 μs |     2,314.200 μs |         - |      139448 B |
| DistinctProjection                      |     2,856.510 μs |       541.029 μs |     140.5034 μs |     2,918.550 μs |         - |      139016 B |
| SelectDistinctProjection                |     1,823.520 μs |       920.443 μs |     239.0360 μs |     1,799.900 μs |         - |      139016 B |
| MultiJoinAggregate                      |     2,906.725 μs |     1,226.761 μs |     189.8427 μs |     2,840.850 μs |         - |      142160 B |
| SelectMultiJoinAggregate                |     2,793.540 μs |     1,677.455 μs |     435.6297 μs |     2,635.000 μs |         - |      142160 B |
| SelectScalarSubquery                    |     1,572.125 μs |     1,053.100 μs |     162.9684 μs |     1,563.450 μs |         - |      139224 B |
| SelectInSubquery                        |     1,966.760 μs |     1,267.632 μs |     329.1999 μs |     2,017.900 μs |         - |      140144 B |
| SelectNotInSubquery                     |     2,512.580 μs |     1,541.479 μs |     400.3172 μs |     2,452.000 μs |         - |      140000 B |
| SelectBetweenLikeOrderByMatrix          |     1,570.625 μs |       519.395 μs |      80.3769 μs |     1,547.000 μs |         - |      147080 B |
| CrossApplyProjection                    |     4,185.830 μs |       822.023 μs |     213.4769 μs |     4,121.150 μs |         - |      141288 B |
| SelectCrossApplyProjection              |     1,583.120 μs |       723.433 μs |     187.8733 μs |     1,655.900 μs |         - |      141288 B |
| OuterApplyProjection                    |     1,941.870 μs |       928.755 μs |     241.1947 μs |     2,016.550 μs |         - |      141456 B |
| SelectOuterApplyProjection              |     3,354.740 μs |       937.468 μs |     243.4574 μs |     3,431.700 μs |         - |      141456 B |
| PagedNameProjection                     |     2,197.325 μs |       714.433 μs |     110.5593 μs |     2,211.650 μs |         - |      146688 B |
| SelectPagedNameProjection               |     2,685.500 μs |       863.019 μs |     224.1232 μs |     2,789.800 μs |         - |      146688 B |
| ParseSimpleSelect                       |        13.060 μs |        15.836 μs |       4.1125 μs |        14.900 μs |         - |         360 B |
| ParseComplexJoin                        |        13.740 μs |        22.467 μs |       5.8346 μs |        12.500 μs |         - |        2184 B |
| ParseInsertReturning                    |        21.060 μs |        17.550 μs |       4.5577 μs |        22.100 μs |         - |        1040 B |
| ParseOnConflictDoUpdate                 |        26.780 μs |        26.113 μs |       6.7814 μs |        27.900 μs |         - |        1616 B |
| ParseAutoDialectTopLimitFetch           |        22.920 μs |        15.957 μs |       4.1439 μs |        24.900 μs |         - |         648 B |
| PivotCount                              |     2,604.790 μs |       549.065 μs |     142.5905 μs |     2,573.550 μs |         - |      139408 B |
| SelectPivotCount                        |     2,566.360 μs |     1,506.041 μs |     391.1141 μs |     2,551.900 μs |         - |      139408 B |
| ReturningInsert                         |   364,347.480 μs |   577,174.822 μs | 149,890.4686 μs |   382,661.000 μs |         - |      156896 B |
| BatchReturningInsert                    |   241,472.070 μs |   338,084.141 μs |  87,799.3780 μs |   282,154.750 μs |         - |      156896 B |
| ReturningUpdate                         |   291,801.200 μs |   408,242.462 μs | 106,019.2712 μs |   341,727.300 μs |         - |      164096 B |
| MergeBasic                              |   460,287.275 μs |   512,756.589 μs |  79,349.6497 μs |   476,434.700 μs |         - |      165936 B |
| RelationalComposite                     |    34,249.740 μs |     9,561.452 μs |   2,483.0788 μs |    35,421.400 μs |         - |     2548184 B |
| SelectRelationalComposite               |    45,657.780 μs |    30,494.567 μs |   7,919.3422 μs |    43,198.800 μs |         - |     2548184 B |
| SelectApplyProjection                   |     4,457.870 μs |     1,481.766 μs |     384.8099 μs |     4,628.750 μs |         - |      282112 B |
| SelectWindowFunctions                   |    14,425.920 μs |     2,627.655 μs |     682.3936 μs |    14,403.200 μs |         - |      419176 B |
| SelectScalarSubqueryCaseMatrix          |     1,652.325 μs |       939.778 μs |     145.4317 μs |     1,696.400 μs |         - |      168600 B |
| SelectRangeAndPivot                     |   110,454.890 μs |    17,306.949 μs |   4,494.5598 μs |   112,079.950 μs |         - |      360016 B |
| InListPredicate                         |     2,084.725 μs |       604.801 μs |      93.5936 μs |     2,088.100 μs |         - |      140392 B |
| BetweenPredicate                        |     4,391.940 μs |     3,053.091 μs |     792.8781 μs |     4,367.100 μs |         - |      140136 B |
| LikePredicate                           |     2,179.800 μs |       794.768 μs |     206.3988 μs |     2,232.200 μs |         - |      140184 B |
| NotLikePredicate                        |     2,469.460 μs |       939.025 μs |     243.8619 μs |     2,481.100 μs |         - |      140680 B |
| NotEqualPredicate                       |     2,108.280 μs |       573.437 μs |     148.9197 μs |     2,137.200 μs |         - |      140648 B |
| EqualPredicate                          |     2,427.440 μs |     1,034.712 μs |     268.7115 μs |     2,315.800 μs |         - |      140176 B |
| GreaterThanPredicate                    |     2,192.550 μs |     1,511.322 μs |     392.4856 μs |     2,168.450 μs |         - |      139936 B |
| LessThanPredicate                       |     1,823.350 μs |       329.199 μs |      50.9440 μs |     1,809.900 μs |         - |      139936 B |
| GreaterThanOrEqualPredicate             |     2,016.840 μs |     1,326.714 μs |     344.5434 μs |     1,797.200 μs |         - |      140096 B |
| LessThanOrEqualPredicate                |     1,699.800 μs |       879.969 μs |     228.5251 μs |     1,716.700 μs |         - |      140096 B |
| NotInSubqueryNull                       |     1,631.820 μs |       452.517 μs |     117.5172 μs |     1,664.200 μs |         - |        6504 B |
| SelectInListPredicate                   |     2,712.120 μs |     2,745.166 μs |     712.9108 μs |     2,671.500 μs |         - |      140392 B |
| SelectBetweenPredicate                  |     1,813.925 μs |       396.869 μs |      61.4160 μs |     1,839.500 μs |         - |      140136 B |
| SelectLikePredicate                     |     2,378.575 μs |     1,230.693 μs |     190.4511 μs |     2,426.000 μs |         - |      140184 B |
| SelectNotLikePredicate                  |     2,340.020 μs |     1,177.849 μs |     305.8837 μs |     2,395.600 μs |         - |      140680 B |
| SelectNotEqualPredicate                 |     2,157.100 μs |     1,198.308 μs |     185.4394 μs |     2,199.900 μs |         - |      140648 B |
| SelectEqualPredicate                    |     2,251.880 μs |     1,124.984 μs |     292.1547 μs |     2,222.300 μs |         - |      140176 B |
| SelectGreaterThanPredicate              |     2,769.050 μs |        93.641 μs |      14.4910 μs |     2,765.950 μs |         - |      139936 B |
| SelectLessThanPredicate                 |     1,909.150 μs |       294.443 μs |      45.5654 μs |     1,896.350 μs |         - |      139936 B |
| SelectGreaterThanOrEqualPredicate       |     2,291.250 μs |     1,257.396 μs |     194.5835 μs |     2,359.550 μs |         - |      140096 B |
| SelectLessThanOrEqualPredicate          |     2,170.320 μs |     1,056.900 μs |     274.4736 μs |     2,008.100 μs |         - |      140096 B |
| SelectNotInSubqueryNull                 |     2,729.175 μs |     2,461.663 μs |     380.9451 μs |     2,827.050 μs |         - |        6504 B |
| SelectBetweenLikeOrderBy                |     2,382.660 μs |       583.377 μs |     151.5011 μs |     2,427.800 μs |         - |      147080 B |
| CteMaterializedHint                     |        13.280 μs |        13.243 μs |       3.4390 μs |        13.600 μs |         - |             - |
| SelectCteMaterializedHint               |        14.520 μs |        18.883 μs |       4.9038 μs |        14.300 μs |         - |             - |
| DistinctOnProjection                    |         8.460 μs |        12.920 μs |       3.3553 μs |        10.200 μs |         - |             - |
| SelectDistinctOnProjection              |         4.720 μs |        12.181 μs |       3.1634 μs |         3.600 μs |         - |             - |
| OrderByNameMatrix                       |     2,857.725 μs |       886.126 μs |     137.1290 μs |     2,902.100 μs |         - |      149800 B |
| SelectOrderByName                       |     2,935.050 μs |       599.006 μs |      92.6968 μs |     2,967.200 μs |         - |      149800 B |
| SelectOrderByNameMatrix                 |     2,113.280 μs |       526.748 μs |     136.7949 μs |     2,113.100 μs |         - |      149800 B |
| OrderByOrdinalMatrix                    |     2,351.120 μs |       824.621 μs |     214.1514 μs |     2,300.700 μs |         - |      154288 B |
| SelectOrderByOrdinal                    |     1,689.020 μs |       944.162 μs |     245.1959 μs |     1,695.500 μs |         - |      154288 B |
| SelectOrderByOrdinalMatrix              |     2,817.980 μs |       732.324 μs |     190.1822 μs |     2,890.600 μs |         - |      154288 B |
| OrderByNameDescendingMatrix             |     2,476.930 μs |     1,243.118 μs |     322.8339 μs |     2,272.550 μs |         - |      149816 B |
| SelectOrderByNameDescending             |     1,763.275 μs |       355.730 μs |      55.0496 μs |     1,771.400 μs |         - |      149816 B |
| SelectOrderByNameDescendingMatrix       |     2,630.850 μs |     1,855.665 μs |     287.1662 μs |     2,698.400 μs |         - |      149816 B |
| NamePaginationMatrix                    |     1,970.440 μs |     1,546.938 μs |     401.7348 μs |     1,997.600 μs |         - |      150232 B |
| SelectNamePaginationMatrix              |     2,129.150 μs |     1,010.584 μs |     156.3889 μs |     2,122.800 μs |         - |      150232 B |
| GroupByNameInitialMatrix                |     2,569.500 μs |     1,162.111 μs |     301.7966 μs |     2,578.200 μs |         - |      190672 B |
| SelectGroupByNameInitialMatrix          |     2,609.200 μs |       728.499 μs |     112.7360 μs |     2,639.050 μs |         - |      190672 B |
| GroupByNameHavingMatrix                 |     2,414.660 μs |     1,622.611 μs |     421.3869 μs |     2,297.200 μs |         - |      150000 B |
| SelectGroupByNameHaving                 |     2,445.420 μs |     1,159.895 μs |     301.2211 μs |     2,302.900 μs |         - |      150000 B |
| SelectGroupByNameHavingMatrix           |     2,482.375 μs |       643.268 μs |      99.5464 μs |     2,506.400 μs |         - |      150000 B |
| GroupByOrdinalMatrix                    |        13.700 μs |         8.597 μs |       2.2327 μs |        12.600 μs |         - |             - |
| SelectGroupByOrdinal                    |         8.750 μs |        14.593 μs |       2.2583 μs |         8.950 μs |         - |             - |
| SelectGroupByOrdinalMatrix              |         6.200 μs |         8.401 μs |       1.3000 μs |         6.550 μs |         - |             - |
| DistinctOrderByOrdinalMatrix            |     2,965.240 μs |     1,295.601 μs |     336.4635 μs |     2,823.800 μs |         - |      153224 B |
| SelectDistinctOrderByOrdinal            |     3,504.400 μs |     1,541.628 μs |     400.3559 μs |     3,616.800 μs |         - |      153224 B |
| SelectDistinctOrderByOrdinalMatrix      |     4,428.250 μs |     3,467.267 μs |     900.4382 μs |     4,074.150 μs |         - |      153224 B |
| DistinctLikeOrderByOrdinalMatrix        |     3,068.200 μs |     1,683.746 μs |     260.5616 μs |     3,106.050 μs |         - |      150584 B |
| SelectDistinctLikeOrderByOrdinal        |     2,576.075 μs |     1,246.655 μs |     192.9213 μs |     2,562.800 μs |         - |      150584 B |
| SelectDistinctLikeOrderByOrdinalMatrix  |     2,590.550 μs |       229.405 μs |      35.5007 μs |     2,589.200 μs |         - |      150584 B |
| JoinTypedExpressionMatrix               |     5,220.000 μs |       950.573 μs |     246.8607 μs |     5,163.600 μs |         - |      189840 B |
| JoinNullAggregateMatrix                 |     3,699.150 μs |     1,693.926 μs |     262.1369 μs |     3,765.300 μs |         - |      192792 B |
| JoinCastNullMatrix                      |     3,819.910 μs |     1,110.630 μs |     288.4272 μs |     3,859.150 μs |         - |      200304 B |
| JoinCastTextComparisonMatrix            |     3,641.770 μs |     1,941.642 μs |     504.2381 μs |     3,647.150 μs |         - |      200640 B |
| JoinHavingCastMatrix                    |     3,345.490 μs |     1,401.544 μs |     363.9766 μs |     3,185.550 μs |         - |      166000 B |
| JoinLengthNumericMatrix                 |     3,667.400 μs |     1,739.788 μs |     451.8174 μs |     3,591.000 μs |         - |      206912 B |
| JoinTextCaseLengthMatrix                |     3,220.440 μs |       253.137 μs |      65.7388 μs |     3,259.900 μs |         - |      208472 B |
| JoinDistinctCaseMatrix                  |     3,032.460 μs |       721.819 μs |     187.4541 μs |     3,117.500 μs |         - |      172760 B |
| JoinDistinctHavingMatrix                |     3,626.220 μs |     1,104.188 μs |     286.7542 μs |     3,683.300 μs |         - |      164648 B |
| SelectJoinTypedExpressionMatrix         |     3,925.200 μs |     1,901.998 μs |     493.9427 μs |     3,815.200 μs |         - |      189840 B |
| SelectJoinNullAggregateMatrix           |     3,853.800 μs |       593.539 μs |      91.8508 μs |     3,841.400 μs |         - |      192792 B |
| SelectJoinCastNullMatrix                |     3,752.060 μs |       891.579 μs |     231.5402 μs |     3,702.500 μs |         - |      200304 B |
| SelectJoinCastTextComparisonMatrix      |     3,708.030 μs |       672.812 μs |     174.7271 μs |     3,727.750 μs |         - |      200640 B |
| SelectJoinHavingCastMatrix              |     3,926.880 μs |     1,122.252 μs |     291.4453 μs |     3,991.300 μs |         - |      166000 B |
| SelectJoinLengthNumericMatrix           |     3,201.780 μs |     1,286.686 μs |     334.1483 μs |     3,132.200 μs |         - |      206912 B |
| SelectJoinTextCaseLengthMatrix          |     3,221.070 μs |       671.212 μs |     174.3116 μs |     3,194.350 μs |         - |      208472 B |
| SelectJoinDistinctCaseMatrix            |     2,908.680 μs |     1,073.311 μs |     278.7355 μs |     2,832.000 μs |         - |      172760 B |
| SelectJoinDistinctHavingMatrix          |     2,308.460 μs |       815.053 μs |     211.6666 μs |     2,341.800 μs |         - |      164648 B |
| SelectJoinTemporalMatrix                |     3,805.020 μs |     1,186.611 μs |     308.1590 μs |     3,763.200 μs |         - |      175992 B |
| SelectJoinWindowMatrix                  |     2,475.940 μs |     1,041.059 μs |     270.3597 μs |     2,502.300 μs |         - |      164776 B |
| SelectJoinWindowTemporalMatrix          |     4,007.710 μs |     2,080.162 μs |     540.2115 μs |     3,874.150 μs |         - |      179256 B |
| SelectJoinWindowAggregateTemporalMatrix |     4,010.740 μs |       680.540 μs |     176.7340 μs |     4,041.100 μs |         - |      188504 B |
| StringSplitProjection                   |         1.700 μs |         5.828 μs |       0.9018 μs |         1.400 μs |         - |             - |
| SelectStringSplitFunction               |         3.400 μs |        12.848 μs |       1.9883 μs |         3.600 μs |         - |             - |
| ForJsonPathProjection                   |         4.175 μs |        10.099 μs |       1.5628 μs |         4.800 μs |         - |             - |
| SelectForJsonPath                       |         7.880 μs |         6.048 μs |       1.5707 μs |         7.300 μs |         - |             - |
| JoinWindowTemporalMatrix                |     3,507.240 μs |     1,098.617 μs |     285.3074 μs |     3,658.300 μs |         - |      179256 B |
| JoinTemporalMatrix                      |     3,259.820 μs |     2,517.308 μs |     653.7369 μs |     2,963.100 μs |         - |      175992 B |
| JoinWindowMatrix                        |     2,720.075 μs |       874.318 μs |     135.3017 μs |     2,712.450 μs |         - |      164776 B |
| JoinWindowAggregateTemporalMatrix       |     2,213.000 μs |       873.985 μs |     135.2501 μs |     2,256.650 μs |         - |      188504 B |
| ApplyTemporalComposite                  |     6,523.425 μs |     1,355.038 μs |     209.6937 μs |     6,563.700 μs |         - |      457472 B |
| SelectApplyTemporalComposite            |    11,316.470 μs |     2,287.423 μs |     594.0365 μs |    11,488.950 μs |         - |      457472 B |
| ApplyWindowTemporalComposite            |    17,288.670 μs |    10,278.398 μs |   2,669.2673 μs |    18,252.750 μs |         - |      624664 B |
| SelectApplyWindowTemporalComposite      |    14,784.550 μs |     5,429.607 μs |     840.2378 μs |    14,900.650 μs |         - |      624664 B |
| PartitionPruningSelect                  |     2,286.050 μs |       784.368 μs |     203.6980 μs |     2,372.050 μs |         - |      140056 B |
| SelectPartitionPruning                  |     1,600.775 μs |       509.234 μs |      78.8046 μs |     1,581.300 μs |         - |      140056 B |
| WindowLead                              |     2,193.380 μs |       945.043 μs |     245.4247 μs |     2,189.900 μs |         - |      139840 B |
| WindowRankDenseRank                     |       157.790 μs |       198.694 μs |      51.6001 μs |       147.150 μs |         - |        4024 B |
| WindowFirstLastValue                    |       197.840 μs |       117.020 μs |      30.3896 μs |       193.900 μs |         - |        4584 B |
| WindowNtile                             |        69.375 μs |        40.635 μs |       6.2883 μs |        70.250 μs |         - |        4088 B |
| WindowPercentRankCumeDist               |       147.950 μs |        89.151 μs |      13.7963 μs |       149.250 μs |         - |        4368 B |
| WindowNthValue                          |        99.025 μs |       148.250 μs |      22.9419 μs |        96.150 μs |         - |        4272 B |
| SelectWindowRankDenseRank               |       153.440 μs |       185.853 μs |      48.2655 μs |       166.500 μs |         - |        4424 B |
| SelectWindowFirstLastValue              |       106.475 μs |        74.431 μs |      11.5182 μs |       112.100 μs |         - |        4584 B |
| SelectWindowNtile                       |       133.790 μs |       214.034 μs |      55.5838 μs |       125.350 μs |         - |        4152 B |
| SelectWindowPercentRankCumeDist         |       120.200 μs |       216.931 μs |      56.3364 μs |        90.400 μs |         - |        5392 B |
| SelectWindowNthValue                    |       227.850 μs |       136.798 μs |      35.5260 μs |       216.650 μs |         - |       70976 B |
| InsertBatch10                           |   507,480.360 μs |   595,314.045 μs | 154,601.1673 μs |   519,910.500 μs |         - |      193992 B |
| BatchInsert10                           |   209,108.810 μs |   289,727.507 μs |  75,241.3136 μs |   239,611.150 μs |         - |      158944 B |
| BatchInsert100                          |   465,995.850 μs |   808,757.308 μs | 210,031.7051 μs |   389,137.150 μs |         - |      180744 B |
| BatchMixedReadWrite                     |   252,615.270 μs |   386,015.130 μs | 100,246.9036 μs |   317,402.350 μs |         - |      164472 B |
| BatchScalar                             |   240,231.160 μs |   348,335.051 μs |  90,461.5068 μs |   304,924.100 μs |         - |      299016 B |
| BatchNonQuery                           |   271,013.620 μs |   404,888.623 μs | 105,148.2898 μs |   309,950.500 μs |         - |      167984 B |
| BatchReaderMultiResult                  |   263,646.920 μs |   382,591.940 μs |  99,357.9120 μs |   313,653.900 μs |         - |      297920 B |
| BatchTransactionControl                 |   394,102.700 μs |   769,625.252 μs | 119,100.3594 μs |   421,716.500 μs |         - |       22840 B |
| ParseMultiStatementBatch                |        19.440 μs |         7.025 μs |       1.8243 μs |        19.300 μs |         - |        2488 B |
| RowCountInBatch                         |   192,152.400 μs |   282,556.190 μs |  73,378.9454 μs |   230,893.600 μs |         - |      159952 B |
| BatchRowCountInBatch                    |   322,139.420 μs |   425,589.294 μs | 110,524.1884 μs |   378,481.200 μs |         - |      159952 B |
| RowCountAfterInsert                     |   230,543.850 μs |   359,155.445 μs |  93,271.5287 μs |   276,243.050 μs |         - |       17968 B |
| RowCountAfterUpdate                     |   236,133.160 μs |   351,623.140 μs |  91,315.4129 μs |   291,176.700 μs |         - |       26144 B |
| RowCountAfterSelect                     |    10,710.280 μs |     3,570.072 μs |     927.1365 μs |    10,267.400 μs |         - |       19928 B |
| ConnectionOpen                          |    58,093.510 μs |     6,622.245 μs |   1,719.7760 μs |    58,533.850 μs |         - |     1284736 B |
| CreateSchema                            |    44,368.400 μs |     7,216.257 μs |   1,874.0390 μs |    43,654.700 μs |         - |       11424 B |
| CreateTable                             |    52,675.640 μs |    17,409.007 μs |   4,521.0638 μs |    50,513.200 μs |         - |       11424 B |
| InsertSingle                            |   243,230.770 μs |   387,262.380 μs | 100,570.8106 μs |   183,254.350 μs |         - |      156896 B |
| InsertCustomStartId                     |   286,518.340 μs |   440,651.254 μs | 114,435.7316 μs |   226,023.500 μs |         - |      302128 B |
| InsertDefaultColumns                    |   245,063.500 μs |   290,970.581 μs |  75,564.1361 μs |   227,317.500 μs |         - |      195032 B |
| InsertNullableColumns                   |    82,118.950 μs |    36,004.940 μs |   5,571.8043 μs |    81,678.400 μs |         - |      191248 B |
| InsertNotNullWithoutDefault             |    73,969.750 μs |   135,435.783 μs |  20,958.8373 μs |    64,438.300 μs |         - |      249296 B |
| CheckConstraintsValidInsert             |   132,935.180 μs |   109,955.521 μs |  28,555.0996 μs |   136,472.000 μs |         - |      192848 B |
| CheckConstraintsInvalidInsert           |   179,199.620 μs |   180,308.228 μs |  46,825.4743 μs |   188,957.000 μs |         - |      395616 B |
| CheckConstraintsInvalidUpdate           |   249,058.800 μs |   356,355.680 μs |  55,146.4358 μs |   260,493.250 μs |         - |      425184 B |
| InsertBatch100                          |   877,823.600 μs |   820,508.706 μs | 126,974.6302 μs |   922,014.850 μs |         - |      569208 B |
| InsertBatch100Parallel                  | 3,994,395.570 μs | 3,814,734.021 μs | 990,674.3132 μs | 3,680,922.750 μs | 3000.0000 |   128355704 B |
| SelectByPk                              |     3,117.940 μs |       657.377 μs |     170.7186 μs |     3,022.600 μs |         - |      138928 B |
| SelectJoin                              |     3,166.360 μs |     1,345.724 μs |     349.4802 μs |     3,129.800 μs |         - |      139200 B |
| SelectJoinCount                         |     7,750.080 μs |     2,514.230 μs |     652.9375 μs |     7,890.700 μs |         - |      139200 B |
| AllRowsCount                            |    17,855.640 μs |     5,288.519 μs |   1,373.4115 μs |    17,768.900 μs |         - |       27280 B |
| SelectAllRowsCount                      |    17,897.440 μs |     4,021.427 μs |   1,044.3517 μs |    17,634.200 μs |         - |       27280 B |
| AllRowsSnapshot                         |    37,568.080 μs |    55,231.262 μs |  14,343.3835 μs |    32,730.800 μs |         - |      146296 B |
| SelectAllRowsSnapshot                   |    20,093.250 μs |    21,848.951 μs |   5,674.1031 μs |    16,698.450 μs |         - |      146296 B |
| UpdateByPk                              |   333,283.970 μs |   477,438.187 μs | 123,989.1813 μs |   354,016.250 μs |         - |      164096 B |
| UpdateDeleteRoundTrip                   |   510,401.020 μs |   775,697.893 μs | 201,446.2799 μs |   539,056.700 μs |         - |      305584 B |
| ParameterUpdateDeleteRoundTrip          |   604,432.200 μs | 2,887,458.595 μs | 446,837.4130 μs |   476,881.000 μs |         - |      305584 B |
| DeleteByPk                              |   662,505.180 μs | 1,086,542.546 μs | 282,171.6494 μs |   675,054.500 μs |         - |      164504 B |
| ParameterProjection                     |    46,004.660 μs |     7,933.868 μs |   2,060.4002 μs |    46,516.200 μs |         - |      198048 B |
| ParameterInsertSingle                   |   238,833.590 μs |   360,892.783 μs |  93,722.7098 μs |   291,230.250 μs |         - |      188736 B |
| ParameterInsertRoundTrip                |   306,851.670 μs |   463,812.772 μs | 120,450.7044 μs |   341,465.650 μs |         - |      285992 B |
| ParameterInsertNullRoundTrip            |   306,953.560 μs |   481,597.851 μs | 125,069.4328 μs |   358,903.900 μs |         - |       76544 B |
| ParameterSelectByNameMatrix             |     3,042.850 μs |     2,121.589 μs |     550.9699 μs |     2,689.550 μs |         - |      158376 B |
| ParameterSelectByIdMatrix               |     3,036.280 μs |       964.022 μs |     250.3534 μs |     3,040.300 μs |         - |      158560 B |
| ParameterRoundTripMatrix                |   250,730.460 μs |   428,906.233 μs | 111,385.5870 μs |   261,880.000 μs |         - |       86072 B |
| ParameterTypeMatrix                     |    54,992.825 μs |     7,281.341 μs |   1,126.7956 μs |    54,861.450 μs |         - |      230600 B |
| ParameterDateCurrencyMatrix             |    67,366.280 μs |    12,318.596 μs |   3,199.1002 μs |    65,870.200 μs |         - |      179512 B |
| SelectParameterByName                   |     3,305.260 μs |     1,345.881 μs |     349.5210 μs |     3,263.600 μs |         - |      158376 B |
| SelectParameterById                     |     3,292.920 μs |     1,032.368 μs |     268.1028 μs |     3,240.100 μs |         - |      158560 B |
| SelectParameterRoundTripMatrix          |   386,746.200 μs |   683,753.384 μs | 177,568.5828 μs |   337,645.300 μs |         - |       86072 B |
| SelectParameterTypeMatrix               |    62,041.920 μs |    15,056.315 μs |   3,910.0771 μs |    59,751.100 μs |         - |      230600 B |
| SelectParameterDateCurrencyMatrix       |    63,355.120 μs |    16,719.986 μs |   4,342.1273 μs |    62,030.200 μs |         - |      179512 B |
| TypedFieldStorageMatrix                 |   384,268.900 μs |   546,250.085 μs | 141,859.4127 μs |   411,558.200 μs |         - |      433848 B |
| TypedFieldFunctionMatrix                |   347,139.030 μs |   578,959.560 μs | 150,353.9596 μs |   428,748.850 μs |         - |      246272 B |
| TypedFieldCalculationMatrix             |   849,340.050 μs |   827,936.043 μs | 215,012.3617 μs |   853,676.550 μs |         - |      239528 B |
| TypedFieldAndFunctionBlend              |   385,564.620 μs |   525,151.758 μs | 136,380.2442 μs |   457,257.500 μs |         - |     1686088 B |
| TypedFieldCompoundPredicateMatrix       |   318,920.700 μs |   343,362.268 μs |  89,170.0907 μs |   367,704.000 μs |         - |      166824 B |
| TypedFieldCastCalculationMatrix         |   300,024.550 μs |   359,341.789 μs |  55,608.5395 μs |   312,726.800 μs |         - |      238576 B |
| CastCalculationMatrix                   |   390,739.010 μs |   107,301.647 μs |  27,865.8970 μs |   400,357.350 μs |         - |      238576 B |
| TypedFieldNullComparisonMatrix          |   348,513.270 μs |   424,337.993 μs | 110,199.2294 μs |   389,075.550 μs |         - |      231072 B |
| NullComparisonMatrix                    |   362,731.350 μs |   467,306.128 μs | 121,357.9177 μs |   378,735.850 μs |         - |      231072 B |
| TypedFieldTextLengthMatrix              |   309,808.540 μs |   499,826.076 μs | 129,803.2448 μs |   385,501.800 μs |         - |      232272 B |
| TextLengthMatrix                        |   333,402.840 μs |   437,890.911 μs | 113,718.8793 μs |   386,051.600 μs |         - |      232272 B |
| TypedFieldTextCaseMatrix                |   288,450.660 μs |   425,023.501 μs | 110,377.2538 μs |   346,710.900 μs |         - |      251240 B |
| TextCaseMatrix                          |   280,582.740 μs |   311,172.757 μs |  80,810.5770 μs |   327,268.600 μs |         - |      251240 B |
| TypedFieldPredicateMatrix               |   327,069.430 μs |   394,206.871 μs | 102,374.2729 μs |   318,677.950 μs |         - |      214416 B |
| StoredProcedureCall                     |         7.520 μs |        14.251 μs |       3.7009 μs |         7.500 μs |         - |             - |
| SequenceNextValue                       |    24,037.450 μs |     3,361.044 μs |     520.1253 μs |    24,039.850 μs |         - |      286304 B |
| SequenceNextValues                      |    28,769.440 μs |     4,643.396 μs |   1,205.8752 μs |    28,551.100 μs |         - |      286304 B |
| SequenceCurrentValue                    |    37,013.200 μs |    11,396.434 μs |   2,959.6178 μs |    35,823.600 μs |         - |      563008 B |
| SequenceInsertRoundTrip                 |    28,358.275 μs |    26,238.282 μs |   4,060.4032 μs |    26,637.250 μs |         - |      453816 B |
| SequenceInsertExpression                |   126,948.230 μs |   506,678.233 μs | 131,582.7284 μs |    52,473.350 μs |         - |       32656 B |
| SequenceSelectProjection                |    25,561.450 μs |     2,185.865 μs |     338.2651 μs |    25,680.250 μs |         - |      148192 B |
| SequenceExpressionFilter                |   235,839.120 μs |   310,600.582 μs |  80,661.9849 μs |   224,945.600 μs |         - |      302368 B |
| SequenceCaseWhereMatrix                 |    35,112.000 μs |    12,581.603 μs |   3,267.4024 μs |    36,350.600 μs |         - |      429896 B |
| SequenceTemporalMatrix                  |    30,295.850 μs |     4,604.068 μs |     712.4845 μs |    30,315.200 μs |         - |      430072 B |
| SequenceJoinAggregate                   |       519.125 μs |       469.008 μs |      72.5795 μs |       492.700 μs |         - |       23432 B |
| ExecutionPlan                           |     2,523.920 μs |     1,519.522 μs |     394.6150 μs |     2,468.000 μs |         - |      138520 B |
| ExecutionPlanSelect                     |     2,543.675 μs |       361.399 μs |      55.9269 μs |     2,536.950 μs |         - |      138520 B |
| ExecutionPlanJoin                       |     3,039.250 μs |       937.192 μs |     145.0314 μs |     2,972.400 μs |         - |      139192 B |
| ExecutionPlanDml                        |     7,281.980 μs |       902.855 μs |     234.4687 μs |     7,208.000 μs |         - |        4752 B |
| DebugTraceSelect                        |     2,566.920 μs |     1,183.291 μs |     307.2970 μs |     2,493.800 μs |         - |      139152 B |
| DebugTraceBatch                         |    19,487.250 μs |     5,257.351 μs |   1,365.3173 μs |    19,966.350 μs |         - |       15624 B |
| DebugTraceJson                          |        58.400 μs |        98.051 μs |      25.4634 μs |        45.200 μs |         - |         968 B |
| LastExecutionPlansHistory               |     4,544.620 μs |     1,390.276 μs |     361.0503 μs |     4,642.600 μs |         - |      276872 B |
| ParseStringAggregateWithinGroup         |        12.520 μs |        22.608 μs |       5.8713 μs |        14.800 μs |         - |        1144 B |
| Upsert                                  |   262,504.010 μs |   412,899.880 μs | 107,228.7878 μs |   279,547.850 μs |         - |      165936 B |
| MergeInsertThenUpdate                   |        11.760 μs |         7.465 μs |       1.9386 μs |        11.100 μs |         - |             - |
| UpsertInsertThenUpdate                  |   290,759.740 μs |   427,478.575 μs | 111,014.8286 μs |   230,570.100 μs |         - |      304224 B |
| StringAggregate                         |     2,127.350 μs |       901.898 μs |     234.2201 μs |     2,019.650 μs |         - |      139464 B |
| DateScalar                              |     2,298.725 μs |     1,666.185 μs |     257.8440 μs |     2,233.350 μs |         - |      138776 B |
| ScalarTemporalMatrix                    |     9,819.420 μs |       865.574 μs |     224.7868 μs |     9,764.100 μs |         - |      692456 B |
| MathFunctions                           |    11,521.180 μs |     1,241.833 μs |     322.5002 μs |    11,392.900 μs |         - |     1012856 B |
| MathLogBaseFunction                     |     2,106.825 μs |     1,074.650 μs |     166.3033 μs |     2,107.600 μs |         - |      138760 B |
| MathLog2Function                        |        27.125 μs |        13.953 μs |       2.1593 μs |        27.100 μs |         - |             - |
| MathPiFunction                          |         3.510 μs |         6.956 μs |       1.8064 μs |         3.150 μs |         - |             - |
| MathRandFunction                        |         4.320 μs |         8.175 μs |       2.1230 μs |         4.500 μs |         - |             - |
| MathRemainderFunction                   |     1,206.725 μs |       895.658 μs |     138.6040 μs |     1,178.550 μs |         - |      138784 B |
| MathTruncFunction                       |     2,733.280 μs |       853.095 μs |     221.5460 μs |     2,670.600 μs |         - |      276672 B |
| MathCotFunction                         |        10.480 μs |        18.132 μs |       4.7087 μs |         8.500 μs |         - |             - |
| MySqlUtilityMathFunctions               |         3.325 μs |         4.426 μs |       0.6850 μs |         3.150 μs |         - |             - |
| GreatestLeastModFunctions               |         8.775 μs |        17.358 μs |       2.6862 μs |         9.600 μs |         - |             - |
| Db2AliasMathFunctions                   |         5.300 μs |         9.420 μs |       2.4464 μs |         4.400 μs |         - |             - |
| FirebirdAliasMathFunctions              |         5.990 μs |        10.427 μs |       2.7080 μs |         6.050 μs |         - |             - |
| MathTranscendentalFunctions             |    13,995.660 μs |       901.760 μs |     234.1843 μs |    14,111.100 μs |         - |     1155912 B |
| SqlServerMetadataFunctions              |       223.125 μs |       177.313 μs |      27.4394 μs |       219.050 μs |         - |       24632 B |
| ScopeIdentity                           |       568.290 μs |       480.689 μs |     124.8334 μs |       593.150 μs |         - |       24208 B |
| SqlServerSystemFunctions                |       241.040 μs |       152.660 μs |      39.6454 μs |       234.400 μs |         - |       24544 B |
| SqlServerSpecialFunctions               |       215.950 μs |       280.170 μs |      43.3567 μs |       205.350 μs |         - |       24280 B |
| SqlServerContextFunctions               |       211.825 μs |       149.360 μs |      23.1137 μs |       215.600 μs |         - |       24312 B |
| SqlServerTransactionStateFunctions      |       263.075 μs |       266.822 μs |      41.2910 μs |       277.900 μs |         - |       24360 B |
| SqlServerSessionFunctions               |       284.850 μs |       157.079 μs |      24.3082 μs |       286.300 μs |         - |       24472 B |
| StringBasicFunctions                    |       231.125 μs |       176.984 μs |      27.3885 μs |       221.250 μs |         - |       24240 B |
| StringUtilityFunctions                  |       208.200 μs |       155.664 μs |      24.0891 μs |       218.450 μs |         - |       24328 B |
| StringMetadataFunctions                 |       305.375 μs |       193.707 μs |      29.9764 μs |       310.800 μs |         - |       24296 B |
| StringEscape                            |         8.325 μs |         4.200 μs |       0.6500 μs |         8.450 μs |         - |             - |
| Translate                               |         6.720 μs |        25.018 μs |       6.4971 μs |         3.000 μs |         - |             - |
| FormatMessage                           |        11.050 μs |        15.245 μs |       3.9592 μs |        11.750 μs |         - |             - |
| IsJson                                  |         5.840 μs |        10.708 μs |       2.7808 μs |         5.400 μs |         - |             - |
| Format                                  |         4.840 μs |         9.999 μs |       2.5967 μs |         4.300 μs |         - |             - |
| ParseFamily                             |       220.300 μs |       152.941 μs |      39.7183 μs |       231.200 μs |         - |       24200 B |
| Soundex                                 |       260.200 μs |       227.036 μs |      58.9606 μs |       239.000 μs |         - |       24168 B |
| Compression                             |       307.590 μs |       274.464 μs |      71.2774 μs |       264.750 μs |         - |       24208 B |
| ApproxCountDistinct                     |       239.660 μs |       182.400 μs |      47.3686 μs |       227.300 μs |         - |       24376 B |
| PercentileAggregateFunctions            |         3.930 μs |         9.678 μs |       2.5134 μs |         2.450 μs |         - |             - |
| SqlServerAggregateFunctions             |       429.925 μs |       313.831 μs |      48.5657 μs |       431.100 μs |         - |       24496 B |
| StringAggregateOrdered                  |     2,149.200 μs |     1,117.817 μs |     290.2935 μs |     2,079.100 μs |         - |      139464 B |
| StringAggregateDistinct                 |     2,799.060 μs |     2,304.077 μs |     598.3615 μs |     2,491.700 μs |         - |      139664 B |
| StringAggregateCustomSeparator          |     2,083.550 μs |       483.972 μs |      74.8951 μs |     2,078.300 μs |         - |      139464 B |
| StringAggregateLargeGroup               |     2,056.180 μs |       802.577 μs |     208.4268 μs |     1,932.600 μs |         - |      139520 B |
| StringAggregateSummaryMatrix            |     7,237.370 μs |     1,992.070 μs |     517.3342 μs |     7,347.050 μs |         - |      554536 B |
| StringAggregateGroupCaseMatrix          |     2,480.280 μs |     1,077.816 μs |     279.9054 μs |     2,514.000 μs |         - |      166104 B |
| StringAggregationSummaryMatrix          |     6,716.600 μs |     2,894.828 μs |     751.7777 μs |     6,868.000 μs |         - |      554536 B |
| StringAggregationGroupCaseMatrix        |     2,987.120 μs |       662.547 μs |     172.0614 μs |     3,030.900 μs |         - |      166104 B |
| StringAggregationVariants               |    12,292.440 μs |     3,321.334 μs |     862.5398 μs |    12,175.700 μs |         - |      695880 B |
| SequenceNextValue                       |    28,371.750 μs |    16,605.628 μs |   4,312.4289 μs |    26,271.850 μs |         - |      286304 B |
| ParseJsonExtract                        |        13.020 μs |        28.946 μs |       7.5171 μs |         8.700 μs |         - |         800 B |
| JsonInsertCast                          |     1,734.175 μs |     1,147.037 μs |     177.5052 μs |     1,689.550 μs |         - |      139072 B |
| JsonInsertCastReturnsNull               |     2,009.300 μs |       870.447 μs |     134.7027 μs |     1,988.050 μs |         - |      139072 B |
| JsonScalarRead                          |     1,777.000 μs |     1,086.367 μs |     282.1260 μs |     1,814.600 μs |         - |      139104 B |
| JsonPathRead                            |     2,469.475 μs |     1,658.767 μs |     256.6960 μs |     2,440.050 μs |         - |      139208 B |
| JsonMissingPathRead                     |     2,129.900 μs |     1,872.236 μs |     486.2137 μs |     2,127.100 μs |         - |      138984 B |
| JsonMissingPathReturnsNull              |     3,024.650 μs |       667.102 μs |     103.2348 μs |     2,988.100 μs |         - |      138984 B |
| JsonQueryRootFragment                   |     2,031.460 μs |       688.348 μs |     178.7617 μs |     1,959.900 μs |         - |      139328 B |
| JsonModifyReplace                       |         5.450 μs |        11.197 μs |       2.9077 μs |         6.250 μs |         - |             - |
| JsonTypedFieldMatrix                    |   349,659.980 μs |   603,775.158 μs | 156,798.4915 μs |   408,930.100 μs |         - |      276024 B |
| JsonEachFromArray                       |         7.230 μs |         6.060 μs |       1.5738 μs |         6.450 μs |         - |             - |
| JsonEachFromObject                      |         9.220 μs |         8.850 μs |       2.2983 μs |         8.800 μs |         - |             - |
| JsonTreeStructure                       |         9.420 μs |        12.458 μs |       3.2353 μs |        10.300 μs |         - |             - |
| OpenJsonArray                           |         6.100 μs |         4.399 μs |       1.1424 μs |         6.300 μs |         - |             - |
| CreateTableWithFK                       |   112,908.175 μs |    40,633.353 μs |   6,288.0564 μs |   113,640.800 μs |         - |       21376 B |
| CreateTableWithFKInsert                 |   115,265.600 μs |    26,058.765 μs |   4,032.6227 μs |   115,629.550 μs |         - |       21488 B |
| InsertInTableWithFK                     |   134,105.040 μs |    61,445.404 μs |  15,957.1764 μs |   133,432.400 μs |         - |       21488 B |
| DropTable                               |    53,015.925 μs |    16,182.938 μs |   2,504.3275 μs |    53,059.400 μs |         - |       11320 B |
| TempTableCreateAndUse                   |    76,096.050 μs |    50,683.379 μs |   7,843.3090 μs |    72,368.750 μs |         - |      436344 B |
| TempTableCrossConnectionIsolation       |    81,693.990 μs |    43,684.523 μs |  11,344.7319 μs |    80,388.950 μs |         - |     1433720 B |
| ResetVolatileData                       |   133,008.150 μs |    41,575.616 μs |   6,433.8725 μs |   132,227.950 μs |         - |     2566816 B |
| ResetAllVolatileData                    |   130,748.020 μs |    55,948.562 μs |  14,529.6638 μs |   126,154.800 μs |         - |     2566808 B |
| ConnectionReopenAfterClose              |   151,256.680 μs |    14,178.217 μs |   3,682.0379 μs |   150,918.600 μs |         - |     2565816 B |
| FluentSchemaBuild                       |         6.775 μs |        11.826 μs |       1.8301 μs |         6.200 μs |         - |         216 B |
| FluentSeed100                           |        39.260 μs |        66.314 μs |      17.2216 μs |        33.900 μs |         - |        8040 B |
| FluentSeed1000                          |        94.600 μs |        87.964 μs |      13.6125 μs |        92.300 μs |         - |       80040 B |
| FluentScenarioCompose                   |        12.625 μs |        13.352 μs |       2.0662 μs |        11.950 μs |         - |        1320 B |
| SchemaSnapshotExport                    |        37.620 μs |        42.439 μs |      11.0212 μs |        42.500 μs |         - |         192 B |
| SchemaSnapshotToJson                    |        59.800 μs |        98.348 μs |      25.5406 μs |        64.500 μs |         - |         280 B |
| SchemaSnapshotLoadJson                  |        30.810 μs |        43.063 μs |      11.1834 μs |        24.450 μs |         - |         400 B |
| SchemaSnapshotApply                     |        44.240 μs |       107.072 μs |      27.8063 μs |        32.500 μs |         - |         192 B |
| SchemaSnapshotRoundTrip                 |       127.200 μs |       161.822 μs |      42.0247 μs |       129.000 μs |         - |        1040 B |
| SchemaSnapshotCompare                   |       121.170 μs |       137.608 μs |      35.7363 μs |       115.150 μs |         - |        4816 B |
| TemporalCurrentTimestamp                |     2,354.475 μs |     1,135.051 μs |     175.6505 μs |     2,379.350 μs |         - |      138776 B |
| TemporalDateAdd                         |     2,296.260 μs |     1,967.244 μs |     510.8869 μs |     2,197.200 μs |         - |      138688 B |
| TemporalNowWhere                        |     2,367.760 μs |     1,346.564 μs |     349.6984 μs |     2,458.700 μs |         - |      138960 B |
| TemporalNowOrderBy                      |     3,858.660 μs |     1,764.777 μs |     458.3069 μs |     3,675.400 μs |         - |      138952 B |
| TemporalFieldMatrix                     |   400,560.310 μs |   458,096.073 μs | 118,966.0956 μs |   460,735.150 μs |         - |      228872 B |
| TemporalComparisonMatrix                |   295,641.840 μs |   433,053.960 μs | 112,462.7386 μs |   318,711.900 μs |         - |      236744 B |
| TemporalArithmeticMatrix                |   303,839.660 μs |   406,984.755 μs | 105,692.6488 μs |   341,980.800 μs |         - |      246440 B |
| TemporalDateTrunc                       |        12.120 μs |        13.531 μs |       3.5138 μs |        13.800 μs |         - |             - |
| TemporalTimeZoneOffset                  |         5.560 μs |        12.075 μs |       3.1358 μs |         4.300 μs |         - |             - |
| TemporalFromParts                       |         6.850 μs |        14.329 μs |       2.2174 μs |         7.600 μs |         - |             - |
| TemporalEndOfMonth                      |        12.750 μs |         3.358 μs |       0.5196 μs |        12.950 μs |         - |             - |
| TemporalDateDiffBig                     |         3.960 μs |        14.820 μs |       3.8488 μs |         2.400 μs |         - |             - |
| SavepointCreate                         |     2,514.740 μs |       791.255 μs |     205.4864 μs |     2,413.400 μs |         - |        2632 B |
| RollbackToSavepoint                     |   307,494.740 μs |   395,239.903 μs | 102,642.5480 μs |   337,322.100 μs |         - |      156592 B |
| ReleaseSavepoint                        |         5.900 μs |        15.045 μs |       3.9070 μs |         6.100 μs |         - |             - |
| NestedSavepointFlow                     |   305,904.440 μs |   403,413.141 μs | 104,765.1119 μs |   320,266.700 μs |         - |      158504 B |
| TransactionCommit                       |   333,987.925 μs |   504,340.977 μs |  78,047.3244 μs |   335,017.950 μs |         - |      154112 B |
| TransactionRollback                     |   228,106.460 μs |   252,200.474 μs |  65,495.6623 μs |   249,149.900 μs |         - |      154608 B |
| TransactionalUpdateDeleteCommit         |   268,577.780 μs |   262,273.004 μs |  68,111.4665 μs |   307,263.500 μs |         - |      306424 B |
| ParameterTransactionCommit              |   318,204.880 μs |   450,028.323 μs | 116,870.9267 μs |   324,088.800 μs |         - |      286320 B |
| ParameterTransactionRollback            |   279,653.310 μs |   416,105.498 μs | 108,061.2766 μs |   294,739.550 μs |         - |      350920 B |
| TempTableRollback                       |     9,360.925 μs |     2,060.540 μs |     318.8709 μs |     9,376.050 μs |         - |      147784 B |
