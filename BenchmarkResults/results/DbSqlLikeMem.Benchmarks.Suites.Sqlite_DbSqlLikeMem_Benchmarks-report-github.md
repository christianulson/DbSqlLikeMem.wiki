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
| Method                                  | Mean [μs]     | Error [μs]     | StdDev [μs]     | Median [μs]   | Gen0      | Gen1      | Gen2      | Allocated [B] |
|---------------------------------------- |--------------:|---------------:|----------------:|--------------:|----------:|----------:|----------:|--------------:|
| CteSimple                               |    432.060 μs |     282.056 μs |      73.2491 μs |    388.500 μs |         - |         - |         - |       54208 B |
| SelectCteSimple                         |    515.760 μs |     209.901 μs |      54.5106 μs |    495.700 μs |         - |         - |         - |       54208 B |
| WindowRowNumber                         |    473.750 μs |     255.072 μs |      39.4726 μs |    488.100 μs |         - |         - |         - |       54760 B |
| WindowLag                               |    702.000 μs |     133.145 μs |      20.6043 μs |    706.450 μs |         - |         - |         - |       67408 B |
| SelectExistsPredicate                   |    733.350 μs |     277.319 μs |      42.9155 μs |    738.900 μs |         - |         - |         - |      138696 B |
| SelectNotExistsPredicate                |    861.660 μs |     568.419 μs |     147.6166 μs |    783.800 μs |         - |         - |         - |      135240 B |
| SelectLeftJoinAntiJoin                  |    899.240 μs |     562.431 μs |     146.0615 μs |    824.000 μs |         - |         - |         - |      201616 B |
| SelectCorrelatedCount                   |  1,558.340 μs |     642.097 μs |     166.7505 μs |  1,521.300 μs |         - |         - |         - |      201424 B |
| SelectScalarCaseMatrix                  |  1,975.125 μs |     362.255 μs |      56.0593 μs |  1,981.050 μs |         - |         - |         - |      350984 B |
| GroupByHaving                           |    943.900 μs |     600.216 μs |     155.8742 μs |    846.800 μs |         - |         - |         - |      196872 B |
| SelectGroupByHaving                     |    941.875 μs |     491.956 μs |      76.1307 μs |    949.600 μs |         - |         - |         - |      196872 B |
| UnionAllProjection                      |    819.650 μs |     585.642 μs |      90.6287 μs |    841.500 μs |         - |         - |         - |       88040 B |
| SelectUnionAllProjection                |    707.980 μs |     215.260 μs |      55.9023 μs |    690.600 μs |         - |         - |         - |       88040 B |
| UnionDistinctProjection                 |    726.925 μs |     308.025 μs |      47.6671 μs |    738.550 μs |         - |         - |         - |      100344 B |
| SelectUnionDistinctProjection           |    792.060 μs |     445.188 μs |     115.6138 μs |    814.100 μs |         - |         - |         - |      100344 B |
| DistinctProjection                      |    346.400 μs |     158.491 μs |      24.5266 μs |    356.600 μs |         - |         - |         - |       42136 B |
| SelectDistinctProjection                |    478.080 μs |     380.660 μs |      98.8563 μs |    470.100 μs |         - |         - |         - |       42136 B |
| MultiJoinAggregate                      |  1,050.475 μs |     417.074 μs |      64.5427 μs |  1,078.300 μs |         - |         - |         - |      259904 B |
| SelectMultiJoinAggregate                |  1,195.125 μs |     556.393 μs |      86.1024 μs |  1,224.550 μs |         - |         - |         - |      259904 B |
| SelectScalarSubquery                    |    619.875 μs |     385.158 μs |      59.6037 μs |    599.550 μs |         - |         - |         - |       69264 B |
| SelectInSubquery                        |  1,038.700 μs |     363.227 μs |      94.3289 μs |  1,016.800 μs |         - |         - |         - |      117760 B |
| SelectNotInSubquery                     |    953.940 μs |     517.068 μs |     134.2809 μs |    891.800 μs |         - |         - |         - |      120648 B |
| SelectBetweenLikeOrderByMatrix          |    527.300 μs |     201.460 μs |      52.3186 μs |    540.700 μs |         - |         - |         - |       67336 B |
| CrossApplyProjection                    |  1,232.300 μs |     432.665 μs |     112.3618 μs |  1,236.200 μs |         - |         - |         - |      203208 B |
| SelectCrossApplyProjection              |  1,332.100 μs |     752.368 μs |     116.4298 μs |  1,345.000 μs |         - |         - |         - |      203208 B |
| OuterApplyProjection                    |    250.180 μs |     220.939 μs |      57.3772 μs |    262.800 μs |         - |         - |         - |       23408 B |
| SelectOuterApplyProjection              |    345.200 μs |     386.385 μs |      59.7935 μs |    342.850 μs |         - |         - |         - |       23408 B |
| PagedNameProjection                     |    502.450 μs |     431.960 μs |      66.8462 μs |    505.950 μs |         - |         - |         - |       54352 B |
| SelectPagedNameProjection               |    701.040 μs |     262.485 μs |      68.1666 μs |    682.700 μs |         - |         - |         - |       54352 B |
| ParseSimpleSelect                       |     12.780 μs |      23.029 μs |       5.9806 μs |     15.200 μs |         - |         - |         - |         360 B |
| ParseComplexJoin                        |     16.110 μs |      10.666 μs |       2.7700 μs |     16.150 μs |         - |         - |         - |        2184 B |
| ParseInsertReturning                    |     10.940 μs |      29.994 μs |       7.7893 μs |      6.400 μs |         - |         - |         - |        1040 B |
| ParseOnConflictDoUpdate                 |     12.150 μs |      31.116 μs |       4.8153 μs |     13.250 μs |         - |         - |         - |        1616 B |
| ParseAutoDialectTopLimitFetch           |     12.280 μs |      13.354 μs |       3.4680 μs |     13.200 μs |         - |         - |         - |         648 B |
| PivotCount                              |    528.300 μs |     315.266 μs |      48.7878 μs |    544.550 μs |         - |         - |         - |       51432 B |
| SelectPivotCount                        |    785.360 μs |     612.882 μs |     159.1634 μs |    719.900 μs |         - |         - |         - |       51432 B |
| ReturningInsert                         |  2,138.225 μs |     674.999 μs |     104.4568 μs |  2,178.000 μs |         - |         - |         - |      263344 B |
| BatchReturningInsert                    |  1,641.450 μs |     223.693 μs |      34.6168 μs |  1,646.100 μs |         - |         - |         - |      263344 B |
| ReturningUpdate                         |  2,146.625 μs |     156.745 μs |      24.2565 μs |  2,140.300 μs |         - |         - |         - |      301672 B |
| MergeBasic                              |  2,066.550 μs |     579.010 μs |      89.6025 μs |  2,038.650 μs |         - |         - |         - |      312408 B |
| RelationalComposite                     | 13,678.875 μs |   3,200.314 μs |     495.2522 μs | 13,724.000 μs |         - |         - |         - |     2353384 B |
| SelectRelationalComposite               | 23,489.800 μs |  16,718.925 μs |   4,341.8516 μs | 24,461.400 μs |         - |         - |         - |     2353384 B |
| SelectApplyProjection                   |  2,322.120 μs |     438.898 μs |     113.9805 μs |  2,294.000 μs |         - |         - |         - |      227024 B |
| SelectWindowFunctions                   |  1,432.025 μs |     917.469 μs |     141.9794 μs |  1,414.550 μs |         - |         - |         - |      189080 B |
| SelectScalarSubqueryCaseMatrix          |  1,722.550 μs |     712.644 μs |     110.2825 μs |  1,757.600 μs |         - |         - |         - |      350984 B |
| SelectRangeAndPivot                     |  2,880.050 μs |     375.640 μs |      58.1307 μs |  2,869.050 μs |         - |         - |         - |      459056 B |
| InListPredicate                         |    393.950 μs |      86.858 μs |      13.4414 μs |    390.250 μs |         - |         - |         - |       54912 B |
| BetweenPredicate                        |    427.175 μs |     255.842 μs |      39.5918 μs |    441.150 μs |         - |         - |         - |       56480 B |
| LikePredicate                           |    411.470 μs |     310.127 μs |      80.5391 μs |    408.850 μs |         - |         - |         - |       56880 B |
| NotLikePredicate                        |    492.440 μs |     319.080 μs |      82.8639 μs |    515.700 μs |         - |         - |         - |       58872 B |
| NotEqualPredicate                       |    582.270 μs |     409.583 μs |     106.3674 μs |    583.950 μs |         - |         - |         - |       58448 B |
| EqualPredicate                          |    641.260 μs |     419.939 μs |     109.0569 μs |    673.200 μs |         - |         - |         - |       57704 B |
| GreaterThanPredicate                    |  1,121.060 μs |     469.546 μs |     121.9395 μs |  1,043.600 μs |         - |         - |         - |       56960 B |
| LessThanPredicate                       |    798.080 μs |     578.886 μs |     150.3349 μs |    751.500 μs |         - |         - |         - |       56960 B |
| GreaterThanOrEqualPredicate             |    500.280 μs |     372.125 μs |      96.6397 μs |    469.600 μs |         - |         - |         - |       57184 B |
| LessThanOrEqualPredicate                |    775.600 μs |     366.604 μs |      56.7324 μs |    782.950 μs |         - |         - |         - |       57184 B |
| NotInSubqueryNull                       | 67,935.375 μs | 699,003.364 μs | 108,171.5442 μs | 19,646.100 μs | 7000.0000 | 7000.0000 | 2000.0000 | 12683840624 B |
| SelectInListPredicate                   |    556.100 μs |     444.304 μs |     115.3843 μs |    492.100 μs |         - |         - |         - |       54912 B |
| SelectBetweenPredicate                  |    475.175 μs |     248.883 μs |      38.5149 μs |    481.450 μs |         - |         - |         - |       56480 B |
| SelectLikePredicate                     |    467.980 μs |     266.880 μs |      69.3078 μs |    471.300 μs |         - |         - |         - |       56880 B |
| SelectNotLikePredicate                  |    499.040 μs |     264.089 μs |      68.5830 μs |    463.600 μs |         - |         - |         - |       58872 B |
| SelectNotEqualPredicate                 |    572.940 μs |     324.323 μs |      84.2257 μs |    560.400 μs |         - |         - |         - |       58448 B |
| SelectEqualPredicate                    |    608.110 μs |     242.898 μs |      63.0798 μs |    619.250 μs |         - |         - |         - |       57704 B |
| SelectGreaterThanPredicate              |    788.250 μs |     354.551 μs |      54.8672 μs |    783.800 μs |         - |         - |         - |       56960 B |
| SelectLessThanPredicate                 |    572.590 μs |     379.409 μs |      98.5314 μs |    574.350 μs |         - |         - |         - |       56960 B |
| SelectGreaterThanOrEqualPredicate       |    578.920 μs |     248.501 μs |      64.5349 μs |    579.900 μs |         - |         - |         - |       57184 B |
| SelectLessThanOrEqualPredicate          |    428.000 μs |     324.815 μs |      50.2654 μs |    437.000 μs |         - |         - |         - |       57184 B |
| SelectNotInSubqueryNull                 | 50,272.850 μs | 531,855.229 μs |  82,305.1852 μs | 13,022.150 μs | 4000.0000 | 4000.0000 | 2000.0000 | 12683838568 B |
| SelectBetweenLikeOrderBy                |    522.825 μs |     346.296 μs |      53.5896 μs |    536.650 μs |         - |         - |         - |       67336 B |
| CteMaterializedHint                     |    452.590 μs |     359.327 μs |      93.3161 μs |    445.550 μs |         - |         - |         - |       58304 B |
| SelectCteMaterializedHint               |    505.600 μs |     102.387 μs |      15.8445 μs |    510.000 μs |         - |         - |         - |       58304 B |
| DistinctOnProjection                    |      6.260 μs |       9.774 μs |       2.5383 μs |      6.300 μs |         - |         - |         - |             - |
| SelectDistinctOnProjection              |      7.100 μs |      18.443 μs |       4.7896 μs |      7.800 μs |         - |         - |         - |             - |
| OrderByNameMatrix                       |    602.460 μs |     581.093 μs |     150.9080 μs |    570.400 μs |         - |         - |         - |       51768 B |
| SelectOrderByName                       |    635.660 μs |     293.126 μs |      76.1240 μs |    660.500 μs |         - |         - |         - |       51768 B |
| SelectOrderByNameMatrix                 |    399.300 μs |      95.642 μs |      14.8007 μs |    395.150 μs |         - |         - |         - |       51768 B |
| OrderByOrdinalMatrix                    |    517.140 μs |     311.446 μs |      80.8815 μs |    477.200 μs |         - |         - |         - |       59568 B |
| SelectOrderByOrdinal                    |    393.340 μs |     284.430 μs |      73.8657 μs |    401.500 μs |         - |         - |         - |       59568 B |
| SelectOrderByOrdinalMatrix              |    469.800 μs |     314.444 μs |      81.6601 μs |    455.100 μs |         - |         - |         - |       59568 B |
| OrderByNameDescendingMatrix             |    460.675 μs |     109.564 μs |      16.9551 μs |    466.450 μs |         - |         - |         - |       52304 B |
| SelectOrderByNameDescending             |    419.600 μs |     260.189 μs |      67.5703 μs |    410.100 μs |         - |         - |         - |       52304 B |
| SelectOrderByNameDescendingMatrix       |    565.125 μs |     217.335 μs |      33.6329 μs |    563.550 μs |         - |         - |         - |       52304 B |
| NamePaginationMatrix                    |    845.000 μs |     319.086 μs |      49.3789 μs |    852.750 μs |         - |         - |         - |       95520 B |
| SelectNamePaginationMatrix              |    717.825 μs |     311.694 μs |      48.2349 μs |    714.100 μs |         - |         - |         - |       95520 B |
| GroupByNameInitialMatrix                |  3,370.780 μs |   2,234.376 μs |     580.2605 μs |  3,043.000 μs |         - |         - |         - |      311184 B |
| SelectGroupByNameInitialMatrix          |  2,619.360 μs |     656.810 μs |     170.5716 μs |  2,592.300 μs |         - |         - |         - |      311184 B |
| GroupByNameHavingMatrix                 |    600.375 μs |     285.219 μs |      44.1380 μs |    598.700 μs |         - |         - |         - |       87872 B |
| SelectGroupByNameHaving                 |    789.230 μs |     150.738 μs |      39.1461 μs |    806.550 μs |         - |         - |         - |       87872 B |
| SelectGroupByNameHavingMatrix           |    712.775 μs |     227.362 μs |      35.1845 μs |    712.400 μs |         - |         - |         - |       87872 B |
| GroupByOrdinalMatrix                    |  1,035.225 μs |     287.398 μs |      44.4751 μs |  1,017.650 μs |         - |         - |         - |      127408 B |
| SelectGroupByOrdinal                    |  1,018.100 μs |     973.731 μs |     150.6859 μs |    971.200 μs |         - |         - |         - |      127408 B |
| SelectGroupByOrdinalMatrix              |  1,145.875 μs |     539.035 μs |      83.4163 μs |  1,146.700 μs |         - |         - |         - |      127408 B |
| DistinctOrderByOrdinalMatrix            |    377.525 μs |      25.129 μs |       3.8888 μs |    376.800 μs |         - |         - |         - |       60024 B |
| SelectDistinctOrderByOrdinal            |    515.250 μs |     375.855 μs |      97.6084 μs |    462.750 μs |         - |         - |         - |       60024 B |
| SelectDistinctOrderByOrdinalMatrix      |    530.340 μs |     706.620 μs |     183.5069 μs |    445.100 μs |         - |         - |         - |       60024 B |
| DistinctLikeOrderByOrdinalMatrix        |    605.860 μs |     258.414 μs |      67.1092 μs |    621.900 μs |         - |         - |         - |       72464 B |
| SelectDistinctLikeOrderByOrdinal        |    659.380 μs |     293.305 μs |      76.1703 μs |    652.100 μs |         - |         - |         - |       72464 B |
| SelectDistinctLikeOrderByOrdinalMatrix  |    740.820 μs |     233.759 μs |      60.7064 μs |    724.400 μs |         - |         - |         - |       72464 B |
| JoinTypedExpressionMatrix               |  3,278.700 μs |     990.550 μs |     257.2428 μs |  3,158.900 μs |         - |         - |         - |      438600 B |
| JoinNullAggregateMatrix                 |  2,361.225 μs |     277.361 μs |      42.9219 μs |  2,369.900 μs |         - |         - |         - |      430752 B |
| JoinCastNullMatrix                      |  2,156.210 μs |     714.654 μs |     185.5933 μs |  2,049.550 μs |         - |         - |         - |      387872 B |
| JoinCastTextComparisonMatrix            |  2,426.100 μs |     658.649 μs |     101.9267 μs |  2,377.550 μs |         - |         - |         - |      420840 B |
| JoinHavingCastMatrix                    |  2,882.860 μs |     850.451 μs |     220.8593 μs |  2,817.900 μs |         - |         - |         - |      407464 B |
| JoinLengthNumericMatrix                 |  2,273.100 μs |     518.300 μs |      80.2075 μs |  2,247.550 μs |         - |         - |         - |      453928 B |
| JoinTextCaseLengthMatrix                |  2,417.400 μs |     455.057 μs |      70.4205 μs |  2,409.200 μs |         - |         - |         - |      428352 B |
| JoinDistinctCaseMatrix                  |  1,326.475 μs |     415.381 μs |      64.2807 μs |  1,302.300 μs |         - |         - |         - |      337608 B |
| JoinDistinctHavingMatrix                |  2,474.510 μs |     929.548 μs |     241.4005 μs |  2,499.750 μs |         - |         - |         - |      399536 B |
| SelectJoinTypedExpressionMatrix         |  2,516.800 μs |     440.463 μs |      68.1621 μs |  2,523.700 μs |         - |         - |         - |      438600 B |
| SelectJoinNullAggregateMatrix           |  2,075.150 μs |     437.616 μs |      67.7216 μs |  2,072.600 μs |         - |         - |         - |      430752 B |
| SelectJoinCastNullMatrix                |  1,981.775 μs |     366.493 μs |      56.7152 μs |  1,980.800 μs |         - |         - |         - |      387872 B |
| SelectJoinCastTextComparisonMatrix      |  2,630.550 μs |     503.066 μs |      77.8500 μs |  2,651.300 μs |         - |         - |         - |      420840 B |
| SelectJoinHavingCastMatrix              |  3,221.340 μs |   1,883.101 μs |     489.0355 μs |  3,259.100 μs |         - |         - |         - |      407464 B |
| SelectJoinLengthNumericMatrix           |  2,714.450 μs |     735.020 μs |     113.7451 μs |  2,684.150 μs |         - |         - |         - |      453928 B |
| SelectJoinTextCaseLengthMatrix          |  2,211.740 μs |     820.359 μs |     213.0446 μs |  2,171.400 μs |         - |         - |         - |      428352 B |
| SelectJoinDistinctCaseMatrix            |  1,651.825 μs |     467.765 μs |      72.3872 μs |  1,646.000 μs |         - |         - |         - |      337608 B |
| SelectJoinDistinctHavingMatrix          |  2,459.260 μs |     802.987 μs |     208.5333 μs |  2,347.300 μs |         - |         - |         - |      399536 B |
| SelectJoinTemporalMatrix                |  2,632.875 μs |     827.332 μs |     128.0305 μs |  2,612.900 μs |         - |         - |         - |      349376 B |
| SelectJoinWindowMatrix                  |  1,305.980 μs |     691.838 μs |     179.6681 μs |  1,208.100 μs |         - |         - |         - |      307864 B |
| SelectJoinWindowTemporalMatrix          |  2,931.160 μs |     630.607 μs |     163.7667 μs |  2,973.700 μs |         - |         - |         - |      370728 B |
| SelectJoinWindowAggregateTemporalMatrix |  4,058.590 μs |   2,611.407 μs |     678.1742 μs |  3,718.750 μs |         - |         - |         - |      487008 B |
| StringSplitProjection                   |      6.030 μs |      11.300 μs |       2.9346 μs |      6.550 μs |         - |         - |         - |             - |
| SelectStringSplitFunction               |      7.160 μs |      14.350 μs |       3.7267 μs |      7.200 μs |         - |         - |         - |             - |
| ForJsonPathProjection                   |      5.340 μs |       9.706 μs |       2.5205 μs |      6.600 μs |         - |         - |         - |             - |
| SelectForJsonPath                       |      5.350 μs |      13.379 μs |       2.0704 μs |      5.850 μs |         - |         - |         - |             - |
| JoinWindowTemporalMatrix                |  2,258.475 μs |     303.766 μs |      47.0082 μs |  2,264.150 μs |         - |         - |         - |      370728 B |
| JoinTemporalMatrix                      |  2,263.350 μs |     646.715 μs |     100.0799 μs |  2,252.650 μs |         - |         - |         - |      349376 B |
| JoinWindowMatrix                        |  1,233.625 μs |     294.020 μs |      45.4998 μs |  1,217.800 μs |         - |         - |         - |      307864 B |
| JoinWindowAggregateTemporalMatrix       |  2,991.475 μs |     507.612 μs |      78.5536 μs |  2,990.600 μs |         - |         - |         - |      487008 B |
| ApplyTemporalComposite                  |  1,943.025 μs |     326.605 μs |      50.5425 μs |  1,944.350 μs |         - |         - |         - |      227040 B |
| SelectApplyTemporalComposite            |  2,686.740 μs |   1,225.734 μs |     318.3191 μs |  2,744.600 μs |         - |         - |         - |      227040 B |
| ApplyWindowTemporalComposite            |  2,062.000 μs |   1,067.737 μs |     165.2334 μs |  2,029.600 μs |         - |         - |         - |      227056 B |
| SelectApplyWindowTemporalComposite      |  1,655.770 μs |     650.691 μs |     168.9823 μs |  1,582.150 μs |         - |         - |         - |      227056 B |
| PartitionPruningSelect                  |    466.500 μs |     271.379 μs |      41.9962 μs |    456.900 μs |         - |         - |         - |       83360 B |
| SelectPartitionPruning                  |    600.075 μs |     516.707 μs |      79.9610 μs |    601.100 μs |         - |         - |         - |       83360 B |
| WindowLead                              |    498.025 μs |     311.478 μs |      48.2015 μs |    504.300 μs |         - |         - |         - |       67440 B |
| WindowRankDenseRank                     |  1,646.850 μs |     396.871 μs |     103.0662 μs |  1,660.650 μs |         - |         - |         - |      186240 B |
| WindowFirstLastValue                    |    701.650 μs |      83.725 μs |      12.9565 μs |    704.450 μs |         - |         - |         - |      128280 B |
| WindowNtile                             |    663.525 μs |     239.701 μs |      37.0941 μs |    646.900 μs |         - |         - |         - |       93984 B |
| WindowPercentRankCumeDist               |  1,351.650 μs |     568.882 μs |      88.0350 μs |  1,357.400 μs |         - |         - |         - |      150584 B |
| WindowNthValue                          |    675.900 μs |      18.467 μs |       2.8577 μs |    675.900 μs |         - |         - |         - |      102440 B |
| SelectWindowRankDenseRank               |  1,592.700 μs |     575.739 μs |     149.5176 μs |  1,584.600 μs |         - |         - |         - |      186240 B |
| SelectWindowFirstLastValue              |    944.450 μs |     119.212 μs |      18.4482 μs |    948.150 μs |         - |         - |         - |      128280 B |
| SelectWindowNtile                       |    879.200 μs |     313.674 μs |      48.5413 μs |    893.250 μs |         - |         - |         - |       93984 B |
| SelectWindowPercentRankCumeDist         |  1,215.100 μs |     624.710 μs |     162.2351 μs |  1,138.900 μs |         - |         - |         - |      150584 B |
| SelectWindowNthValue                    |    947.200 μs |     277.421 μs |      72.0454 μs |    932.000 μs |         - |         - |         - |      102440 B |
| InsertBatch10                           |  3,684.760 μs |     930.306 μs |     241.5975 μs |  3,631.200 μs |         - |         - |         - |      488440 B |
| BatchInsert10                           |  2,066.700 μs |   1,558.252 μs |     241.1412 μs |  1,978.050 μs |         - |         - |         - |      312312 B |
| BatchInsert100                          | 12,715.800 μs |  37,610.636 μs |   9,767.3628 μs |  7,097.400 μs |         - |         - |         - |     1155392 B |
| BatchMixedReadWrite                     |  2,078.860 μs |     960.641 μs |     249.4754 μs |  1,942.500 μs |         - |         - |         - |      305176 B |
| BatchScalar                             |  2,156.280 μs |   2,124.342 μs |     551.6850 μs |  1,810.300 μs |         - |         - |         - |      299168 B |
| BatchNonQuery                           |  2,004.280 μs |     893.310 μs |     231.9897 μs |  1,896.100 μs |         - |         - |         - |      284752 B |
| BatchReaderMultiResult                  |  2,559.575 μs |     188.419 μs |      29.1581 μs |  2,546.600 μs |         - |         - |         - |      296944 B |
| BatchTransactionControl                 |  2,204.290 μs |   3,035.804 μs |     788.3888 μs |  1,845.950 μs |         - |         - |         - |      234152 B |
| ParseMultiStatementBatch                |     26.870 μs |      25.836 μs |       6.7095 μs |     22.950 μs |         - |         - |         - |        2488 B |
| RowCountInBatch                         |  1,707.300 μs |     472.280 μs |      73.0859 μs |  1,725.100 μs |         - |         - |         - |      246744 B |
| BatchRowCountInBatch                    |  1,633.325 μs |     763.589 μs |     118.1662 μs |  1,661.550 μs |         - |         - |         - |      246744 B |
| RowCountAfterInsert                     |  1,227.125 μs |     753.956 μs |     116.6756 μs |  1,190.450 μs |         - |         - |         - |      209656 B |
| RowCountAfterUpdate                     |  1,661.800 μs |     675.650 μs |     104.5576 μs |  1,671.400 μs |         - |         - |         - |      251536 B |
| RowCountAfterSelect                     |    217.320 μs |     233.460 μs |      60.6288 μs |    194.800 μs |         - |         - |         - |       36696 B |
| ConnectionOpen                          |     47.520 μs |      52.165 μs |      13.5472 μs |     43.200 μs |         - |         - |         - |       17392 B |
| CreateSchema                            |    716.575 μs |     395.150 μs |      61.1499 μs |    710.550 μs |         - |         - |         - |      162664 B |
| CreateTable                             |  1,037.860 μs |     583.409 μs |     151.5095 μs |    967.300 μs |         - |         - |         - |      162664 B |
| InsertSingle                            |  1,936.900 μs |     423.670 μs |      65.5634 μs |  1,936.950 μs |         - |         - |         - |      263344 B |
| InsertCustomStartId                     |  3,246.050 μs |   1,122.200 μs |     173.6617 μs |  3,185.400 μs |         - |         - |         - |      368048 B |
| InsertDefaultColumns                    |  2,282.275 μs |     287.131 μs |      44.4339 μs |  2,287.850 μs |         - |         - |         - |      285752 B |
| InsertNullableColumns                   |  1,622.175 μs |   1,047.564 μs |     162.1117 μs |  1,628.700 μs |         - |         - |         - |      155888 B |
| InsertNotNullWithoutDefault             |    960.725 μs |     336.950 μs |      52.1434 μs |    956.000 μs |         - |         - |         - |       86824 B |
| CheckConstraintsValidInsert             |  2,113.975 μs |     263.367 μs |      40.7563 μs |  2,119.500 μs |         - |         - |         - |      219760 B |
| CheckConstraintsInvalidInsert           |  1,698.825 μs |     198.313 μs |      30.6891 μs |  1,698.800 μs |         - |         - |         - |      158152 B |
| CheckConstraintsInvalidUpdate           |  2,709.400 μs |   1,674.871 μs |     259.1882 μs |  2,703.650 μs |         - |         - |         - |      249248 B |
| InsertBatch100                          | 23,832.800 μs |   8,233.226 μs |   2,138.1426 μs | 22,643.000 μs |         - |         - |         - |     2739576 B |
| InsertBatch100Parallel                  | 29,626.050 μs |  14,999.479 μs |   2,321.1859 μs | 28,726.300 μs |         - |         - |         - |     4701856 B |
| SelectByPk                              |    394.400 μs |     285.611 μs |      44.1986 μs |    403.250 μs |         - |         - |         - |       40544 B |
| SelectJoin                              |    631.320 μs |     398.046 μs |     103.3713 μs |    589.900 μs |         - |         - |         - |       87832 B |
| SelectJoinCount                         |    703.500 μs |     117.744 μs |      18.2211 μs |    707.450 μs |         - |         - |         - |       87832 B |
| AllRowsCount                            |    604.825 μs |     130.673 μs |      20.2218 μs |    601.100 μs |         - |         - |         - |       64840 B |
| SelectAllRowsCount                      |    536.000 μs |     306.665 μs |      47.4567 μs |    549.000 μs |         - |         - |         - |       64840 B |
| AllRowsSnapshot                         |    689.800 μs |     353.782 μs |      54.7481 μs |    696.850 μs |         - |         - |         - |       73720 B |
| SelectAllRowsSnapshot                   |    752.440 μs |     263.016 μs |      68.3045 μs |    746.200 μs |         - |         - |         - |       73720 B |
| UpdateByPk                              |  2,476.350 μs |   1,227.061 μs |     189.8891 μs |  2,469.650 μs |         - |         - |         - |      301704 B |
| UpdateDeleteRoundTrip                   |  2,650.650 μs |     539.220 μs |      83.4449 μs |  2,638.400 μs |         - |         - |         - |      341432 B |
| ParameterUpdateDeleteRoundTrip          |  2,176.275 μs |     363.352 μs |      56.2292 μs |  2,185.000 μs |         - |         - |         - |      331256 B |
| DeleteByPk                              |  2,152.325 μs |     308.485 μs |      47.7383 μs |  2,165.500 μs |         - |         - |         - |      297048 B |
| ParameterProjection                     |  1,923.170 μs |     192.497 μs |      49.9910 μs |  1,924.550 μs |         - |         - |         - |      340632 B |
| ParameterInsertSingle                   |  2,087.490 μs |     550.877 μs |     143.0609 μs |  2,065.950 μs |         - |         - |         - |      264704 B |
| ParameterInsertRoundTrip                |  4,212.120 μs |     571.118 μs |     148.3176 μs |  4,131.200 μs |         - |         - |         - |      535008 B |
| ParameterInsertNullRoundTrip            |  3,077.250 μs |     843.684 μs |     130.5610 μs |  3,015.550 μs |         - |         - |         - |      353864 B |
| ParameterSelectByNameMatrix             |    583.100 μs |     197.666 μs |      30.5890 μs |    584.450 μs |         - |         - |         - |       56056 B |
| ParameterSelectByIdMatrix               |    708.450 μs |     158.948 μs |      24.5974 μs |    712.550 μs |         - |         - |         - |       47640 B |
| ParameterRoundTripMatrix                |  2,575.850 μs |     679.062 μs |     105.0855 μs |  2,612.600 μs |         - |         - |         - |      353984 B |
| ParameterTypeMatrix                     |  2,223.150 μs |     510.802 μs |      79.0471 μs |  2,236.800 μs |         - |         - |         - |      363744 B |
| ParameterDateCurrencyMatrix             |  1,490.775 μs |     343.945 μs |      53.2259 μs |  1,470.600 μs |         - |         - |         - |      235736 B |
| SelectParameterByName                   |    525.800 μs |     268.524 μs |      69.7349 μs |    499.300 μs |         - |         - |         - |       56056 B |
| SelectParameterById                     |    462.000 μs |     116.295 μs |      17.9969 μs |    460.550 μs |         - |         - |         - |       47640 B |
| SelectParameterRoundTripMatrix          |  2,720.375 μs |     636.768 μs |      98.5405 μs |  2,748.350 μs |         - |         - |         - |      353984 B |
| SelectParameterTypeMatrix               |  2,039.450 μs |     197.781 μs |      30.6069 μs |  2,047.400 μs |         - |         - |         - |      363744 B |
| SelectParameterDateCurrencyMatrix       |  1,728.450 μs |     819.087 μs |     126.7547 μs |  1,703.450 μs |         - |         - |         - |      235736 B |
| TypedFieldStorageMatrix                 |  5,937.450 μs |     586.696 μs |      90.7918 μs |  5,931.600 μs |         - |         - |         - |      736808 B |
| TypedFieldFunctionMatrix                |  4,364.950 μs |     692.549 μs |     107.1728 μs |  4,367.850 μs |         - |         - |         - |      603168 B |
| TypedFieldCalculationMatrix             |  4,214.075 μs |   1,212.671 μs |     187.6621 μs |  4,176.000 μs |         - |         - |         - |      632688 B |
| TypedFieldAndFunctionBlend              | 11,866.820 μs |  10,622.665 μs |   2,758.6724 μs | 12,474.000 μs |         - |         - |         - |      934704 B |
| TypedFieldCompoundPredicateMatrix       |  2,119.660 μs |     652.196 μs |     169.3732 μs |  2,080.300 μs |         - |         - |         - |      356112 B |
| TypedFieldCastCalculationMatrix         |  4,911.325 μs |     258.516 μs |      40.0057 μs |  4,919.650 μs |         - |         - |         - |      701720 B |
| CastCalculationMatrix                   |  5,856.975 μs |   1,957.706 μs |     302.9572 μs |  5,820.750 μs |         - |         - |         - |      701720 B |
| TypedFieldNullComparisonMatrix          |  5,881.325 μs |     673.720 μs |     104.2589 μs |  5,892.600 μs |         - |         - |         - |      658648 B |
| NullComparisonMatrix                    |  7,447.500 μs |   3,217.243 μs |     835.5077 μs |  7,643.900 μs |         - |         - |         - |      658680 B |
| TypedFieldTextLengthMatrix              |  6,534.750 μs |   1,017.382 μs |     157.4409 μs |  6,498.500 μs |         - |         - |         - |      736744 B |
| TextLengthMatrix                        |  5,782.340 μs |   1,719.367 μs |     446.5142 μs |  5,591.100 μs |         - |         - |         - |      736744 B |
| TypedFieldTextCaseMatrix                |  5,430.050 μs |   1,601.817 μs |     247.8829 μs |  5,458.050 μs |         - |         - |         - |      657504 B |
| TextCaseMatrix                          |  5,564.725 μs |   1,053.020 μs |     162.9560 μs |  5,571.700 μs |         - |         - |         - |      657504 B |
| TypedFieldPredicateMatrix               |  3,683.850 μs |   1,399.688 μs |     216.6032 μs |  3,620.500 μs |         - |         - |         - |      524192 B |
| StoredProcedureCall                     |    497.040 μs |     282.264 μs |      73.3030 μs |    519.300 μs |         - |         - |         - |       14672 B |
| ExecutionPlan                           |    461.680 μs |     317.401 μs |      82.4279 μs |    427.700 μs |         - |         - |         - |       47752 B |
| ExecutionPlanSelect                     |    597.080 μs |     170.055 μs |      44.1627 μs |    609.600 μs |         - |         - |         - |       47752 B |
| ExecutionPlanJoin                       |    805.340 μs |     241.641 μs |      62.7534 μs |    811.700 μs |         - |         - |         - |       82760 B |
| ExecutionPlanDml                        |    318.700 μs |     454.411 μs |      70.3206 μs |    307.050 μs |         - |         - |         - |       31168 B |
| DebugTraceSelect                        |    345.925 μs |     390.339 μs |      60.4054 μs |    347.950 μs |         - |         - |         - |       39568 B |
| DebugTraceBatch                         |    534.770 μs |     339.283 μs |      88.1108 μs |    527.350 μs |         - |         - |         - |       56856 B |
| DebugTraceJson                          |     55.680 μs |     133.023 μs |      34.5456 μs |     32.600 μs |         - |         - |         - |         960 B |
| LastExecutionPlansHistory               |    594.320 μs |     252.693 μs |      65.6236 μs |    587.200 μs |         - |         - |         - |       58912 B |
| ParseStringAggregateWithinGroup         |     15.775 μs |      14.945 μs |       2.3128 μs |     15.450 μs |         - |         - |         - |        1144 B |
| Upsert                                  |  2,710.900 μs |     757.403 μs |     117.2089 μs |  2,748.250 μs |         - |         - |         - |      312408 B |
| MergeInsertThenUpdate                   |      8.470 μs |       3.921 μs |       1.0183 μs |      8.750 μs |         - |         - |         - |             - |
| UpsertInsertThenUpdate                  |  2,764.200 μs |     555.773 μs |      86.0066 μs |  2,758.450 μs |         - |         - |         - |      342976 B |
| StringAggregate                         |    306.125 μs |     170.355 μs |      26.3626 μs |    298.200 μs |         - |         - |         - |       55112 B |
| DateScalar                              |    144.570 μs |     192.878 μs |      50.0898 μs |    157.050 μs |         - |         - |         - |       12648 B |
| ScalarTemporalMatrix                    |    799.920 μs |     738.707 μs |     191.8398 μs |    707.500 μs |         - |         - |         - |      106312 B |
| MathFunctions                           |  1,419.250 μs |     732.001 μs |     190.0984 μs |  1,390.150 μs |         - |         - |         - |      330256 B |
| MathLogBaseFunction                     |      4.400 μs |      13.180 μs |       3.4227 μs |      2.600 μs |         - |         - |         - |             - |
| MathLog2Function                        |      7.130 μs |       4.486 μs |       1.1649 μs |      7.350 μs |         - |         - |         - |             - |
| MathPiFunction                          |      6.340 μs |      15.205 μs |       3.9488 μs |      6.500 μs |         - |         - |         - |             - |
| MathRandFunction                        |      3.870 μs |       8.102 μs |       2.1040 μs |      4.650 μs |         - |         - |         - |             - |
| MathRemainderFunction                   |      4.900 μs |      12.859 μs |       1.9900 μs |      5.700 μs |         - |         - |         - |             - |
| MathTruncFunction                       |      5.240 μs |      10.374 μs |       2.6941 μs |      6.300 μs |         - |         - |         - |             - |
| MathCotFunction                         |     11.340 μs |       8.062 μs |       2.0936 μs |     11.100 μs |         - |         - |         - |             - |
| MySqlUtilityMathFunctions               |      6.800 μs |       6.227 μs |       1.6171 μs |      7.200 μs |         - |         - |         - |             - |
| GreatestLeastModFunctions               |      6.360 μs |      23.374 μs |       6.0703 μs |      4.000 μs |         - |         - |         - |             - |
| Db2AliasMathFunctions                   |      5.410 μs |      11.672 μs |       3.0312 μs |      7.050 μs |         - |         - |         - |             - |
| FirebirdAliasMathFunctions              |      6.340 μs |      11.694 μs |       3.0369 μs |      7.600 μs |         - |         - |         - |             - |
| MathTranscendentalFunctions             |      4.140 μs |      11.911 μs |       3.0932 μs |      2.500 μs |         - |         - |         - |             - |
| SqlServerMetadataFunctions              |    271.950 μs |     224.563 μs |      34.7514 μs |    274.900 μs |         - |         - |         - |       24640 B |
| ScopeIdentity                           |    212.175 μs |     157.507 μs |      24.3744 μs |    209.700 μs |         - |         - |         - |       24224 B |
| SqlServerSystemFunctions                |    247.940 μs |     237.306 μs |      61.6275 μs |    266.400 μs |         - |         - |         - |       24552 B |
| SqlServerSpecialFunctions               |    513.490 μs |     417.134 μs |     108.3283 μs |    483.450 μs |         - |         - |         - |       24296 B |
| SqlServerContextFunctions               |    224.325 μs |     381.154 μs |      58.9840 μs |    229.100 μs |         - |         - |         - |       24328 B |
| SqlServerTransactionStateFunctions      |    286.490 μs |     318.228 μs |      82.6428 μs |    249.350 μs |         - |         - |         - |       24368 B |
| SqlServerSessionFunctions               |    249.230 μs |     266.165 μs |      69.1223 μs |    242.950 μs |         - |         - |         - |       24488 B |
| StringBasicFunctions                    |    236.060 μs |     252.327 μs |      65.5285 μs |    205.300 μs |         - |         - |         - |       24256 B |
| StringUtilityFunctions                  |    240.420 μs |     275.729 μs |      71.6059 μs |    200.900 μs |         - |         - |         - |       24336 B |
| StringMetadataFunctions                 |    294.510 μs |     276.491 μs |      71.8038 μs |    283.850 μs |         - |         - |         - |       24312 B |
| StringEscape                            |      5.700 μs |      10.574 μs |       2.7459 μs |      6.500 μs |         - |         - |         - |             - |
| Translate                               |      2.375 μs |       4.200 μs |       0.6500 μs |      2.500 μs |         - |         - |         - |             - |
| FormatMessage                           |      6.050 μs |      24.132 μs |       3.7345 μs |      5.550 μs |         - |         - |         - |             - |
| IsJson                                  |      7.280 μs |       4.248 μs |       1.1032 μs |      6.900 μs |         - |         - |         - |             - |
| Format                                  |      5.100 μs |       8.223 μs |       2.1354 μs |      6.100 μs |         - |         - |         - |             - |
| ParseFamily                             |    218.260 μs |     243.895 μs |      63.3387 μs |    214.800 μs |         - |         - |         - |       24208 B |
| Soundex                                 |    202.375 μs |     118.742 μs |      18.3754 μs |    207.850 μs |         - |         - |         - |       24184 B |
| Compression                             |    222.300 μs |     274.121 μs |      42.4205 μs |    215.300 μs |         - |         - |         - |       24224 B |
| ApproxCountDistinct                     |    453.050 μs |     340.737 μs |      88.4883 μs |    405.050 μs |         - |         - |         - |       24384 B |
| PercentileAggregateFunctions            |      4.810 μs |      11.089 μs |       2.8798 μs |      4.650 μs |         - |         - |         - |             - |
| SqlServerAggregateFunctions             |    218.300 μs |     246.176 μs |      63.9311 μs |    176.600 μs |         - |         - |         - |       24512 B |
| StringAggregateOrdered                  |    457.070 μs |     336.241 μs |      87.3208 μs |    410.450 μs |         - |         - |         - |       69760 B |
| StringAggregateDistinct                 |    669.275 μs |     299.699 μs |      46.3787 μs |    668.350 μs |         - |         - |         - |       70616 B |
| StringAggregateCustomSeparator          |    602.050 μs |     309.354 μs |      80.3383 μs |    590.350 μs |         - |         - |         - |       69928 B |
| StringAggregateLargeGroup               |    469.575 μs |     200.537 μs |      31.0334 μs |    481.850 μs |         - |         - |         - |       75552 B |
| StringAggregateSummaryMatrix            |    898.325 μs |     355.504 μs |      55.0146 μs |    895.700 μs |         - |         - |         - |      178056 B |
| StringAggregateGroupCaseMatrix          |    974.900 μs |     287.856 μs |      44.5461 μs |    994.100 μs |         - |         - |         - |      140160 B |
| StringAggregationSummaryMatrix          |    906.520 μs |     331.074 μs |      85.9788 μs |    905.100 μs |         - |         - |         - |      178056 B |
| StringAggregationGroupCaseMatrix        |  1,235.630 μs |     468.916 μs |     121.7759 μs |  1,219.350 μs |         - |         - |         - |      140160 B |
| StringAggregationVariants               |  2,310.500 μs |     278.425 μs |      43.0866 μs |  2,313.400 μs |         - |         - |         - |      340968 B |
| ParseJsonExtract                        |     16.480 μs |      16.238 μs |       4.2169 μs |     16.100 μs |         - |         - |         - |         800 B |
| JsonInsertCast                          |    319.620 μs |     117.217 μs |      30.4409 μs |    323.200 μs |         - |         - |         - |       17168 B |
| JsonInsertCastReturnsNull               |    282.000 μs |     349.761 μs |      54.1259 μs |    303.400 μs |         - |         - |         - |       17168 B |
| JsonScalarRead                          |    309.400 μs |     205.705 μs |      53.4209 μs |    291.900 μs |         - |         - |         - |       16720 B |
| JsonPathRead                            |    270.400 μs |      76.636 μs |      11.8595 μs |    275.600 μs |         - |         - |         - |       17344 B |
| JsonMissingPathRead                     |    244.960 μs |     217.634 μs |      56.5190 μs |    271.600 μs |         - |         - |         - |       16616 B |
| JsonMissingPathReturnsNull              |    224.210 μs |     176.966 μs |      45.9576 μs |    231.350 μs |         - |         - |         - |       16616 B |
| JsonQueryRootFragment                   |      5.920 μs |       9.259 μs |       2.4046 μs |      6.000 μs |         - |         - |         - |             - |
| JsonModifyReplace                       |      4.600 μs |      11.319 μs |       2.9394 μs |      2.900 μs |         - |         - |         - |             - |
| JsonTypedFieldMatrix                    |  5,339.175 μs |     389.160 μs |      60.2230 μs |  5,327.300 μs |         - |         - |         - |      603208 B |
| JsonEachFromArray                       |    312.160 μs |     171.837 μs |      44.6255 μs |    307.700 μs |         - |         - |         - |       34512 B |
| JsonEachFromObject                      |    370.150 μs |      93.252 μs |      14.4309 μs |    374.900 μs |         - |         - |         - |       34920 B |
| JsonTreeStructure                       |    572.725 μs |     317.514 μs |      49.1356 μs |    588.050 μs |         - |         - |         - |       56328 B |
| OpenJsonArray                           |      4.910 μs |      12.860 μs |       3.3396 μs |      5.750 μs |         - |         - |         - |             - |
| CreateTableWithFK                       |  1,551.925 μs |     762.267 μs |     117.9617 μs |  1,557.400 μs |         - |         - |         - |      300104 B |
| CreateTableWithFKInsert                 |  1,623.475 μs |     328.201 μs |      50.7895 μs |  1,610.800 μs |         - |         - |         - |      300216 B |
| InsertInTableWithFK                     |  1,620.900 μs |     950.584 μs |     147.1039 μs |  1,611.900 μs |         - |         - |         - |      300216 B |
| DropTable                               |    820.740 μs |     347.408 μs |      90.2209 μs |    775.300 μs |         - |         - |         - |      162664 B |
| TempTableCreateAndUse                   |  1,915.625 μs |     184.104 μs |      28.4903 μs |  1,904.750 μs |         - |         - |         - |      277552 B |
| TempTableCrossConnectionIsolation       |  1,615.275 μs |     605.418 μs |      93.6892 μs |  1,602.200 μs |         - |         - |         - |      196728 B |
| ResetVolatileData                       |    118.090 μs |      96.264 μs |      24.9996 μs |    113.450 μs |         - |         - |         - |       18904 B |
| ResetAllVolatileData                    |     94.100 μs |     179.383 μs |      27.7597 μs |    103.800 μs |         - |         - |         - |       18936 B |
| ConnectionReopenAfterClose              |     91.600 μs |      75.760 μs |      19.6747 μs |     88.800 μs |         - |         - |         - |       17904 B |
| FluentSchemaBuild                       |      9.460 μs |      17.404 μs |       4.5197 μs |      9.900 μs |         - |         - |         - |         216 B |
| FluentSeed100                           |     45.910 μs |      71.143 μs |      18.4756 μs |     46.750 μs |         - |         - |         - |        8040 B |
| FluentSeed1000                          |    143.450 μs |      53.403 μs |       8.2642 μs |    141.200 μs |         - |         - |         - |       80040 B |
| FluentScenarioCompose                   |     26.910 μs |      29.062 μs |       7.5474 μs |     26.350 μs |         - |         - |         - |        1320 B |
| SchemaSnapshotExport                    |     40.960 μs |      91.556 μs |      23.7767 μs |     36.600 μs |         - |         - |         - |        1960 B |
| SchemaSnapshotToJson                    |     41.900 μs |      63.593 μs |       9.8411 μs |     41.850 μs |         - |         - |         - |         280 B |
| SchemaSnapshotLoadJson                  |     35.825 μs |      21.506 μs |       3.3280 μs |     35.600 μs |         - |         - |         - |         400 B |
| SchemaSnapshotApply                     |     44.060 μs |      98.145 μs |      25.4879 μs |     41.400 μs |         - |         - |         - |        1960 B |
| SchemaSnapshotRoundTrip                 |    133.930 μs |     161.515 μs |      41.9448 μs |    133.950 μs |         - |         - |         - |        3688 B |
| SchemaSnapshotCompare                   |    153.400 μs |     237.921 μs |      36.8186 μs |    165.150 μs |         - |         - |         - |        7640 B |
| TemporalCurrentTimestamp                |    154.940 μs |     175.232 μs |      45.5071 μs |    167.600 μs |         - |         - |         - |       12648 B |
| TemporalDateAdd                         |    248.950 μs |     111.693 μs |      17.2846 μs |    245.800 μs |         - |         - |         - |       17536 B |
| TemporalNowWhere                        |    219.380 μs |     221.355 μs |      57.4852 μs |    212.200 μs |         - |         - |         - |       17400 B |
| TemporalNowOrderBy                      |    423.050 μs |     312.496 μs |      81.1543 μs |    429.450 μs |         - |         - |         - |       46080 B |
| TemporalFieldMatrix                     |  4,490.450 μs |     649.266 μs |     100.4746 μs |  4,515.850 μs |         - |         - |         - |      590792 B |
| TemporalComparisonMatrix                |  3,975.340 μs |     292.867 μs |      76.0566 μs |  3,952.000 μs |         - |         - |         - |      533448 B |
| TemporalArithmeticMatrix                |  5,434.300 μs |   1,176.173 μs |     182.0141 μs |  5,510.800 μs |         - |         - |         - |      615480 B |
| TemporalDateTrunc                       |      5.600 μs |      15.870 μs |       4.1213 μs |      3.600 μs |         - |         - |         - |             - |
| TemporalTimeZoneOffset                  |      5.350 μs |      13.728 μs |       3.5651 μs |      6.850 μs |         - |         - |         - |             - |
| TemporalFromParts                       |      5.080 μs |      12.272 μs |       3.1870 μs |      6.200 μs |         - |         - |         - |             - |
| TemporalEndOfMonth                      |      3.970 μs |      13.834 μs |       3.5926 μs |      1.650 μs |         - |         - |         - |             - |
| TemporalDateDiffBig                     |      7.700 μs |      11.686 μs |       3.0348 μs |      8.500 μs |         - |         - |         - |             - |
| SavepointCreate                         |     87.725 μs |      36.388 μs |       5.6311 μs |     85.950 μs |         - |         - |         - |        3768 B |
| RollbackToSavepoint                     |  2,370.770 μs |   1,709.246 μs |     443.8858 μs |  2,459.050 μs |         - |         - |         - |      258880 B |
| ReleaseSavepoint                        |     97.660 μs |     135.859 μs |      35.2822 μs |    106.900 μs |         - |         - |         - |        7368 B |
| NestedSavepointFlow                     |  2,173.920 μs |   1,070.752 μs |     278.0709 μs |  2,102.400 μs |         - |         - |         - |      288704 B |
| TransactionCommit                       |  2,364.675 μs |     526.773 μs |      81.5187 μs |  2,342.550 μs |         - |         - |         - |      232400 B |
| TransactionRollback                     |  2,000.275 μs |     869.201 μs |     134.5098 μs |  2,014.900 μs |         - |         - |         - |      229000 B |
| TransactionalUpdateDeleteCommit         |  2,431.175 μs |     805.686 μs |     124.6808 μs |  2,386.000 μs |         - |         - |         - |      334928 B |
| ParameterTransactionCommit              |  4,166.140 μs |   2,352.027 μs |     610.8139 μs |  3,789.500 μs |         - |         - |         - |      536576 B |
| ParameterTransactionRollback            |  2,893.540 μs |   2,525.155 μs |     655.7748 μs |  2,528.400 μs |         - |         - |         - |      292280 B |
| TempTableRollback                       |    877.250 μs |      64.909 μs |      10.0447 μs |    875.100 μs |         - |         - |         - |      168976 B |
