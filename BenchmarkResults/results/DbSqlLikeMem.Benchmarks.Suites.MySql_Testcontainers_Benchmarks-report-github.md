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
| Method                                  | Mean [μs]        | Error [μs]     | StdDev [μs]    | Median [μs]      | Allocated [B] |
|---------------------------------------- |-----------------:|---------------:|---------------:|-----------------:|--------------:|
| CteSimple                               |     3,552.980 μs |   2,388.829 μs |    620.3712 μs |     3,695.900 μs |       37192 B |
| SelectCteSimple                         |     1,544.920 μs |     590.913 μs |    153.4582 μs |     1,531.100 μs |       37192 B |
| WindowRowNumber                         |     1,861.950 μs |     161.577 μs |     25.0042 μs |     1,867.600 μs |       38128 B |
| WindowLag                               |     2,587.560 μs |     895.404 μs |    232.5337 μs |     2,713.400 μs |       37456 B |
| SelectExistsPredicate                   |     1,905.410 μs |     548.315 μs |    142.3957 μs |     1,864.450 μs |       38496 B |
| SelectNotExistsPredicate                |     1,849.550 μs |     851.242 μs |    131.7306 μs |     1,890.550 μs |       38632 B |
| SelectLeftJoinAntiJoin                  |     2,461.880 μs |   1,111.104 μs |    288.5503 μs |     2,378.000 μs |       38336 B |
| SelectCorrelatedCount                   |     2,824.800 μs |   1,663.215 μs |    257.3844 μs |     2,859.900 μs |       40072 B |
| SelectScalarCaseMatrix                  |     2,712.200 μs |   1,025.397 μs |    266.2922 μs |     2,807.300 μs |       65616 B |
| GroupByHaving                           |     2,342.220 μs |     909.384 μs |    236.1641 μs |     2,255.900 μs |       38448 B |
| SelectGroupByHaving                     |     2,258.180 μs |     598.587 μs |    155.4511 μs |     2,174.800 μs |       38448 B |
| UnionAllProjection                      |     2,213.100 μs |     593.019 μs |     91.7704 μs |     2,190.200 μs |       38144 B |
| SelectUnionAllProjection                |     1,937.460 μs |     726.892 μs |    188.7716 μs |     1,930.100 μs |       37848 B |
| UnionDistinctProjection                 |     1,875.075 μs |     840.557 μs |    130.0771 μs |     1,869.350 μs |       38264 B |
| SelectUnionDistinctProjection           |     1,932.880 μs |   1,006.763 μs |    261.4532 μs |     1,847.300 μs |       37968 B |
| DistinctProjection                      |     2,162.660 μs |   1,226.238 μs |    318.4500 μs |     2,249.800 μs |       36888 B |
| SelectDistinctProjection                |     2,493.800 μs |   1,562.114 μs |    241.7389 μs |     2,587.850 μs |       37184 B |
| MultiJoinAggregate                      |     1,766.720 μs |     729.089 μs |    189.3420 μs |     1,702.100 μs |       40568 B |
| SelectMultiJoinAggregate                |     2,796.520 μs |   1,257.786 μs |    326.6429 μs |     2,822.800 μs |       40272 B |
| SelectScalarSubquery                    |     1,686.925 μs |     654.146 μs |    101.2298 μs |     1,702.750 μs |       36928 B |
| SelectInSubquery                        |     1,757.925 μs |     812.410 μs |    125.7213 μs |     1,772.500 μs |       38360 B |
| SelectNotInSubquery                     |     2,461.920 μs |     387.921 μs |    100.7420 μs |     2,501.300 μs |       38216 B |
| SelectBetweenLikeOrderByMatrix          |     1,871.180 μs |     645.843 μs |    167.7235 μs |     1,826.700 μs |       44328 B |
| CrossApplyProjection                    |     2,239.150 μs |     822.787 μs |    127.3271 μs |     2,258.600 μs |       39688 B |
| SelectCrossApplyProjection              |     2,010.600 μs |   1,082.957 μs |    281.2406 μs |     1,969.600 μs |       39688 B |
| OuterApplyProjection                    |     2,195.775 μs |     785.193 μs |    121.5095 μs |     2,219.900 μs |       39816 B |
| SelectOuterApplyProjection              |     1,900.480 μs |     487.845 μs |    126.6918 μs |     1,897.600 μs |       39816 B |
| PagedNameProjection                     |     1,702.040 μs |   1,368.716 μs |    355.4511 μs |     1,578.100 μs |       45288 B |
| SelectPagedNameProjection               |     1,845.100 μs |     588.738 μs |     91.1078 μs |     1,829.300 μs |       44992 B |
| ParseSimpleSelect                       |        13.150 μs |      12.289 μs |      1.9018 μs |        14.050 μs |         360 B |
| ParseComplexJoin                        |        17.080 μs |       6.175 μs |      1.6037 μs |        17.300 μs |        2184 B |
| ParseInsertReturning                    |        13.740 μs |      15.581 μs |      4.0464 μs |        14.200 μs |        1040 B |
| ParseOnConflictDoUpdate                 |        15.300 μs |      19.159 μs |      4.9754 μs |        15.700 μs |        1616 B |
| ParseAutoDialectTopLimitFetch           |        12.400 μs |      20.073 μs |      5.2130 μs |        13.400 μs |         648 B |
| PivotCount                              |     3,303.850 μs |   1,776.606 μs |    274.9318 μs |     3,287.950 μs |       36712 B |
| SelectPivotCount                        |     1,826.975 μs |   1,095.127 μs |    169.4721 μs |     1,875.850 μs |       36416 B |
| ReturningInsert                         |   146,753.940 μs |  64,180.503 μs | 16,667.4728 μs |   150,268.800 μs |       50800 B |
| BatchReturningInsert                    |   145,445.280 μs |  15,661.652 μs |  4,067.2812 μs |   145,382.900 μs |       50504 B |
| ReturningUpdate                         |   170,224.240 μs |  63,026.010 μs | 16,367.6548 μs |   166,253.700 μs |       55536 B |
| MergeBasic                              |   172,786.440 μs |  38,283.985 μs |  9,942.2292 μs |   170,242.600 μs |       55568 B |
| RelationalComposite                     |    34,310.540 μs |   7,301.296 μs |  1,896.1233 μs |    34,648.200 μs |      143224 B |
| SelectRelationalComposite               |    40,890.010 μs |  42,732.958 μs | 11,097.6134 μs |    37,246.950 μs |      143680 B |
| SelectApplyProjection                   |     3,381.110 μs |   1,579.039 μs |    410.0714 μs |     3,403.050 μs |       45328 B |
| SelectWindowFunctions                   |     4,139.550 μs |     944.971 μs |    146.2353 μs |     4,138.750 μs |       46400 B |
| SelectScalarSubqueryCaseMatrix          |     2,386.580 μs |   1,416.768 μs |    367.9302 μs |     2,207.000 μs |       65320 B |
| SelectRangeAndPivot                     |   302,873.200 μs |  52,548.175 μs |  8,131.8882 μs |   303,034.200 μs |       97672 B |
| InListPredicate                         |     2,180.300 μs |     409.204 μs |    106.2689 μs |     2,162.600 μs |       37968 B |
| BetweenPredicate                        |     2,316.420 μs |   1,371.301 μs |    356.1226 μs |     2,144.600 μs |       38136 B |
| LikePredicate                           |     2,239.350 μs |     840.849 μs |    218.3659 μs |     2,276.350 μs |       37520 B |
| NotLikePredicate                        |     1,825.450 μs |     531.265 μs |    137.9679 μs |     1,746.250 μs |       38288 B |
| NotEqualPredicate                       |     2,467.270 μs |     509.050 μs |    132.1987 μs |     2,479.050 μs |       37984 B |
| EqualPredicate                          |     1,891.700 μs |     630.320 μs |    163.6922 μs |     1,950.600 μs |       37808 B |
| GreaterThanPredicate                    |     1,913.660 μs |     695.582 μs |    180.6405 μs |     1,928.100 μs |       37952 B |
| LessThanPredicate                       |     1,851.740 μs |     750.839 μs |    194.9904 μs |     1,958.900 μs |       37952 B |
| GreaterThanOrEqualPredicate             |     1,774.550 μs |   1,131.942 μs |    293.9618 μs |     1,632.550 μs |       38112 B |
| LessThanOrEqualPredicate                |     2,581.020 μs |     728.318 μs |    189.1418 μs |     2,590.200 μs |       38112 B |
| NotInSubqueryNull                       |     1,750.020 μs |     852.928 μs |    221.5026 μs |     1,811.100 μs |       38400 B |
| SelectInListPredicate                   |     2,372.600 μs |   1,293.801 μs |    335.9961 μs |     2,441.800 μs |       37968 B |
| SelectBetweenPredicate                  |     1,485.160 μs |     462.064 μs |    119.9966 μs |     1,437.200 μs |       38136 B |
| SelectLikePredicate                     |     2,403.770 μs |   1,720.615 μs |    446.8383 μs |     2,115.550 μs |       37816 B |
| SelectNotLikePredicate                  |     2,086.440 μs |     665.135 μs |    172.7335 μs |     2,152.300 μs |       38288 B |
| SelectNotEqualPredicate                 |     1,543.550 μs |     358.741 μs |     55.5156 μs |     1,562.050 μs |       37984 B |
| SelectEqualPredicate                    |     1,747.360 μs |   1,212.462 μs |    314.8725 μs |     1,643.100 μs |       37512 B |
| SelectGreaterThanPredicate              |     2,713.290 μs |   1,791.259 μs |    465.1844 μs |     2,744.450 μs |       37656 B |
| SelectLessThanPredicate                 |     1,775.450 μs |   1,041.717 μs |    161.2068 μs |     1,820.700 μs |       37952 B |
| SelectGreaterThanOrEqualPredicate       |     2,954.670 μs |   1,132.995 μs |    294.2352 μs |     2,902.050 μs |       37816 B |
| SelectLessThanOrEqualPredicate          |     1,395.000 μs |     390.521 μs |     60.4336 μs |     1,369.450 μs |       38112 B |
| SelectNotInSubqueryNull                 |     1,992.600 μs |     828.422 μs |    215.1385 μs |     1,987.700 μs |       38400 B |
| SelectBetweenLikeOrderBy                |     1,926.625 μs |     469.841 μs |     72.7085 μs |     1,898.750 μs |       44328 B |
| CteMaterializedHint                     |         5.325 μs |       2.382 μs |      0.3686 μs |         5.300 μs |             - |
| SelectCteMaterializedHint               |         7.760 μs |       7.529 μs |      1.9552 μs |         7.800 μs |             - |
| DistinctOnProjection                    |         5.020 μs |      14.452 μs |      3.7533 μs |         2.900 μs |             - |
| SelectDistinctOnProjection              |         5.650 μs |      15.333 μs |      2.3728 μs |         6.750 μs |             - |
| OrderByNameMatrix                       |     1,783.300 μs |   1,031.782 μs |    159.6694 μs |     1,798.200 μs |       47456 B |
| SelectOrderByName                       |     1,898.440 μs |   1,114.618 μs |    289.4627 μs |     1,732.300 μs |       47456 B |
| SelectOrderByNameMatrix                 |     1,470.380 μs |     508.613 μs |    132.0853 μs |     1,473.100 μs |       47752 B |
| OrderByOrdinalMatrix                    |     1,676.000 μs |     897.600 μs |    233.1040 μs |     1,648.400 μs |       51728 B |
| SelectOrderByOrdinal                    |     1,946.840 μs |     623.727 μs |    161.9798 μs |     1,894.900 μs |       52024 B |
| SelectOrderByOrdinalMatrix              |     1,571.940 μs |     504.814 μs |    131.0985 μs |     1,546.500 μs |       51728 B |
| OrderByNameDescendingMatrix             |     1,716.180 μs |     784.912 μs |    203.8391 μs |     1,825.000 μs |       47760 B |
| SelectOrderByNameDescending             |     4,461.100 μs |   9,019.763 μs |  1,395.8183 μs |     4,727.350 μs |       47464 B |
| SelectOrderByNameDescendingMatrix       |     2,187.520 μs |     782.302 μs |    203.1613 μs |     2,182.500 μs |       47464 B |
| NamePaginationMatrix                    |     2,720.720 μs |   1,164.278 μs |    302.3592 μs |     2,679.800 μs |       48368 B |
| SelectNamePaginationMatrix              |     1,588.675 μs |     914.928 μs |    141.5862 μs |     1,580.100 μs |       48368 B |
| GroupByNameInitialMatrix                |     2,390.200 μs |     814.770 μs |    211.5932 μs |     2,294.400 μs |       86424 B |
| SelectGroupByNameInitialMatrix          |     1,917.800 μs |     599.593 μs |    155.7125 μs |     1,889.900 μs |       86424 B |
| GroupByNameHavingMatrix                 |     2,047.650 μs |     908.791 μs |    236.0100 μs |     1,901.350 μs |       47056 B |
| SelectGroupByNameHaving                 |     1,475.575 μs |     529.613 μs |     81.9583 μs |     1,448.700 μs |       47352 B |
| SelectGroupByNameHavingMatrix           |     2,531.490 μs |     872.148 μs |    226.4941 μs |     2,404.150 μs |       47056 B |
| GroupByOrdinalMatrix                    |     1,775.100 μs |   1,103.918 μs |    286.6841 μs |     1,787.500 μs |       51704 B |
| SelectGroupByOrdinal                    |     2,085.300 μs |     933.704 μs |    144.4918 μs |     2,087.300 μs |       52000 B |
| SelectGroupByOrdinalMatrix              |     1,698.260 μs |     757.948 μs |    196.8368 μs |     1,604.300 μs |       52000 B |
| DistinctOrderByOrdinalMatrix            |     2,408.350 μs |   1,046.915 μs |    271.8804 μs |     2,332.950 μs |       51056 B |
| SelectDistinctOrderByOrdinal            |     1,905.160 μs |     871.186 μs |    226.2443 μs |     1,764.100 μs |       51056 B |
| SelectDistinctOrderByOrdinalMatrix      |     2,312.800 μs |   1,122.798 μs |    291.5871 μs |     2,348.900 μs |       51488 B |
| DistinctLikeOrderByOrdinalMatrix        |     3,459.900 μs |   1,858.208 μs |    482.5708 μs |     3,638.500 μs |       47752 B |
| SelectDistinctLikeOrderByOrdinal        |     2,353.360 μs |   1,370.657 μs |    355.9553 μs |     2,211.300 μs |       47752 B |
| SelectDistinctLikeOrderByOrdinalMatrix  |     2,454.740 μs |   1,710.201 μs |    444.1338 μs |     2,298.300 μs |       47752 B |
| JoinTypedExpressionMatrix               |     2,511.740 μs |   1,230.196 μs |    319.4780 μs |     2,393.000 μs |       82400 B |
| JoinNullAggregateMatrix                 |     3,713.175 μs |   1,248.776 μs |    193.2494 μs |     3,796.350 μs |       86456 B |
| JoinCastNullMatrix                      |     1,766.270 μs |     933.707 μs |    242.4807 μs |     1,702.950 μs |       92776 B |
| JoinCastTextComparisonMatrix            |     2,989.020 μs |   1,289.668 μs |    334.9226 μs |     3,172.400 μs |       92920 B |
| JoinHavingCastMatrix                    |     2,842.420 μs |     979.110 μs |    254.2717 μs |     2,959.500 μs |       59416 B |
| JoinLengthNumericMatrix                 |     2,414.810 μs |     536.156 μs |    139.2380 μs |     2,385.050 μs |      100184 B |
| JoinTextCaseLengthMatrix                |     2,452.000 μs |   1,126.180 μs |    292.4654 μs |     2,357.800 μs |      103408 B |
| JoinDistinctCaseMatrix                  |     2,856.190 μs |   1,366.208 μs |    354.7998 μs |     2,845.550 μs |       67104 B |
| JoinDistinctHavingMatrix                |     2,506.950 μs |     943.926 μs |    146.0735 μs |     2,566.200 μs |       60096 B |
| SelectJoinTypedExpressionMatrix         |     1,861.125 μs |     221.570 μs |     34.2882 μs |     1,856.950 μs |       82104 B |
| SelectJoinNullAggregateMatrix           |     2,840.360 μs |     891.814 μs |    231.6012 μs |     2,728.400 μs |       86456 B |
| SelectJoinCastNullMatrix                |     2,529.400 μs |   1,331.570 μs |    206.0620 μs |     2,514.050 μs |       92776 B |
| SelectJoinCastTextComparisonMatrix      |     2,992.300 μs |   1,243.102 μs |    322.8297 μs |     2,940.400 μs |       93216 B |
| SelectJoinHavingCastMatrix              |     3,244.680 μs |   1,312.030 μs |    340.7301 μs |     3,086.200 μs |       59712 B |
| SelectJoinLengthNumericMatrix           |     2,206.575 μs |     490.187 μs |     75.8570 μs |     2,227.400 μs |      100184 B |
| SelectJoinTextCaseLengthMatrix          |     2,653.800 μs |     971.849 μs |    150.3948 μs |     2,669.100 μs |      103408 B |
| SelectJoinDistinctCaseMatrix            |     1,687.470 μs |     897.788 μs |    233.1526 μs |     1,611.750 μs |       67104 B |
| SelectJoinDistinctHavingMatrix          |     2,282.780 μs |   1,274.967 μs |    331.1050 μs |     2,148.400 μs |       60096 B |
| SelectJoinTemporalMatrix                |     2,407.325 μs |   1,369.636 μs |    211.9527 μs |     2,446.900 μs |       72248 B |
| SelectJoinWindowMatrix                  |     2,505.875 μs |     520.843 μs |     80.6011 μs |     2,521.700 μs |       62424 B |
| SelectJoinWindowTemporalMatrix          |     1,781.760 μs |     648.517 μs |    168.4179 μs |     1,770.000 μs |       76160 B |
| SelectJoinWindowAggregateTemporalMatrix |     2,494.030 μs |   1,069.237 μs |    277.6775 μs |     2,434.550 μs |       84240 B |
| StringSplitProjection                   |         9.700 μs |       7.773 μs |      2.0187 μs |         8.800 μs |             - |
| SelectStringSplitFunction               |         5.100 μs |       9.627 μs |      2.5000 μs |         6.400 μs |             - |
| ForJsonPathProjection                   |         5.575 μs |      11.358 μs |      1.7576 μs |         6.350 μs |             - |
| SelectForJsonPath                       |         5.160 μs |      11.637 μs |      3.0221 μs |         6.500 μs |             - |
| JoinWindowTemporalMatrix                |     2,607.425 μs |   1,032.829 μs |    159.8315 μs |     2,632.000 μs |       76160 B |
| JoinTemporalMatrix                      |     3,125.150 μs |   2,314.336 μs |    358.1460 μs |     3,274.650 μs |       71952 B |
| JoinWindowMatrix                        |     2,374.575 μs |     899.874 μs |    139.2565 μs |     2,417.900 μs |       62424 B |
| JoinWindowAggregateTemporalMatrix       |     2,834.820 μs |   1,058.280 μs |    274.8320 μs |     2,914.500 μs |       84240 B |
| ApplyTemporalComposite                  |     6,079.420 μs |     910.645 μs |    236.4916 μs |     5,942.200 μs |       84128 B |
| SelectApplyTemporalComposite            |     6,501.725 μs |   1,804.529 μs |    279.2528 μs |     6,632.600 μs |       84424 B |
| ApplyWindowTemporalComposite            |     9,861.680 μs |   1,369.890 μs |    355.7561 μs |     9,929.800 μs |      115528 B |
| SelectApplyWindowTemporalComposite      |     8,717.075 μs |  10,659.756 μs |  1,649.6091 μs |     8,090.600 μs |      115232 B |
| PartitionPruningSelect                  |     2,216.500 μs |     841.306 μs |    130.1930 μs |     2,232.100 μs |       38224 B |
| SelectPartitionPruning                  |     2,865.730 μs |   1,328.948 μs |    345.1237 μs |     2,825.450 μs |       38224 B |
| WindowLead                              |     1,877.050 μs |     944.303 μs |    245.2326 μs |     1,780.650 μs |       37768 B |
| WindowRankDenseRank                     |       233.750 μs |     163.012 μs |     42.3336 μs |       228.750 μs |        8512 B |
| WindowFirstLastValue                    |       273.080 μs |     243.541 μs |     63.2468 μs |       233.700 μs |        5112 B |
| WindowNtile                             |       193.860 μs |     107.241 μs |     27.8501 μs |       200.200 μs |        3488 B |
| WindowPercentRankCumeDist               |       245.340 μs |      76.263 μs |     19.8054 μs |       251.800 μs |       25104 B |
| WindowNthValue                          |       182.250 μs |     296.820 μs |     45.9332 μs |       182.200 μs |        4280 B |
| SelectWindowRankDenseRank               |       246.330 μs |     126.661 μs |     32.8935 μs |       241.950 μs |        9400 B |
| SelectWindowFirstLastValue              |       277.275 μs |     155.198 μs |     24.0170 μs |       280.550 μs |        5272 B |
| SelectWindowNtile                       |       186.375 μs |     127.781 μs |     19.7743 μs |       189.650 μs |        3488 B |
| SelectWindowPercentRankCumeDist         |       207.025 μs |      39.825 μs |      6.1630 μs |       207.200 μs |        5152 B |
| SelectWindowNthValue                    |       249.750 μs |     200.698 μs |     31.0583 μs |       238.750 μs |        4144 B |
| InsertBatch10                           |   242,030.240 μs |  60,493.702 μs | 15,710.0223 μs |   240,525.000 μs |       74560 B |
| BatchInsert10                           |   135,434.980 μs |  33,432.624 μs |  8,682.3462 μs |   134,101.400 μs |       71664 B |
| BatchInsert100                          |   162,793.260 μs |  36,534.330 μs |  9,487.8495 μs |   161,145.300 μs |      143168 B |
| BatchMixedReadWrite                     |   146,210.450 μs |  22,012.693 μs |  3,406.4887 μs |   146,274.250 μs |       72008 B |
| BatchScalar                             |   150,777.620 μs |  41,090.870 μs | 10,671.1686 μs |   147,205.600 μs |       71920 B |
| BatchNonQuery                           |   163,141.540 μs |  45,979.640 μs | 11,940.7666 μs |   160,794.900 μs |       74392 B |
| BatchReaderMultiResult                  |   151,922.700 μs |  52,939.943 μs |  8,192.5148 μs |   148,754.950 μs |       55104 B |
| BatchTransactionControl                 |   133,732.700 μs |  38,384.966 μs |  9,968.4538 μs |   134,289.000 μs |       67176 B |
| ParseMultiStatementBatch                |        10.650 μs |      29.851 μs |      4.6195 μs |        12.650 μs |        2488 B |
| RowCountInBatch                         |   157,209.800 μs |  27,132.472 μs |  7,046.2168 μs |   158,701.400 μs |       52680 B |
| BatchRowCountInBatch                    |   157,243.600 μs |  24,905.961 μs |  6,467.9991 μs |   158,380.900 μs |       52384 B |
| RowCountAfterInsert                     |   141,343.860 μs |  41,919.112 μs | 10,886.2603 μs |   140,875.800 μs |       47768 B |
| RowCountAfterUpdate                     |   172,932.440 μs |  32,400.483 μs |  8,414.3026 μs |   176,566.000 μs |       53128 B |
| RowCountAfterSelect                     |     2,460.200 μs |   1,648.895 μs |    255.1683 μs |     2,485.100 μs |       36784 B |
| ConnectionOpen                          |    18,660.560 μs |   3,826.114 μs |    993.6298 μs |    19,053.600 μs |      108696 B |
| CreateSchema                            |   129,411.250 μs |  47,374.888 μs |  7,331.3163 μs |   129,563.400 μs |       41592 B |
| CreateTable                             |   109,204.800 μs |  27,243.825 μs |  4,216.0121 μs |   109,633.800 μs |       42184 B |
| InsertSingle                            |   138,312.220 μs |  33,010.324 μs |  8,572.6764 μs |   135,174.800 μs |       50504 B |
| InsertCustomStartId                     |   158,645.340 μs |  59,822.052 μs | 15,535.5969 μs |   151,264.600 μs |       57832 B |
| InsertDefaultColumns                    |   138,638.360 μs |  47,950.808 μs | 12,452.6725 μs |   145,202.500 μs |       64632 B |
| InsertNullableColumns                   |   126,896.450 μs |  51,892.146 μs |  8,030.3670 μs |   126,519.700 μs |       60720 B |
| InsertNotNullWithoutDefault             |   106,940.340 μs |  16,402.063 μs |  4,259.5638 μs |   108,735.800 μs |       61376 B |
| CheckConstraintsValidInsert             |   127,978.825 μs |  22,125.353 μs |  3,423.9229 μs |   127,086.350 μs |       61088 B |
| CheckConstraintsInvalidInsert           |   118,733.640 μs |  39,053.865 μs | 10,142.1647 μs |   118,517.000 μs |       71992 B |
| CheckConstraintsInvalidUpdate           |   125,738.290 μs |  12,985.772 μs |  3,372.3638 μs |   127,516.050 μs |       78424 B |
| InsertBatch100                          | 1,487,936.925 μs | 185,044.786 μs | 28,635.8853 μs | 1,487,068.150 μs |      311152 B |
| InsertBatch100Parallel                  |   466,195.120 μs |  92,371.704 μs | 23,988.6382 μs |   473,510.100 μs |     6931312 B |
| SelectByPk                              |     2,636.280 μs |     505.905 μs |    131.3820 μs |     2,666.900 μs |       37288 B |
| SelectJoin                              |     2,216.200 μs |     673.816 μs |    104.2738 μs |     2,209.150 μs |       37328 B |
| SelectJoinCount                         |     1,804.870 μs |     524.887 μs |    136.3116 μs |     1,742.650 μs |       37032 B |
| AllRowsCount                            |    25,811.900 μs |   9,187.502 μs |  1,421.7760 μs |    25,864.500 μs |       42392 B |
| SelectAllRowsCount                      |    25,751.100 μs |   7,607.111 μs |  1,975.5425 μs |    26,156.900 μs |       42096 B |
| AllRowsSnapshot                         |    23,922.600 μs |   5,216.956 μs |    807.3297 μs |    23,870.300 μs |       42968 B |
| SelectAllRowsSnapshot                   |    26,469.825 μs |   6,376.725 μs |    986.8053 μs |    26,500.000 μs |       42672 B |
| UpdateByPk                              |   168,802.130 μs |  44,266.842 μs | 11,495.9583 μs |   166,683.850 μs |       55240 B |
| UpdateDeleteRoundTrip                   |   201,352.700 μs |  45,627.465 μs | 11,849.3078 μs |   202,275.700 μs |       60352 B |
| ParameterUpdateDeleteRoundTrip          |   168,467.480 μs |  20,785.842 μs |  5,398.0171 μs |   167,874.600 μs |       60352 B |
| DeleteByPk                              |   206,646.100 μs |  95,961.515 μs | 14,850.1506 μs |   211,611.300 μs |       55944 B |
| ParameterProjection                     |   149,702.825 μs |  91,340.048 μs | 14,134.9735 μs |   155,674.100 μs |       86408 B |
| ParameterInsertSingle                   |   171,920.150 μs |  52,211.818 μs |  8,079.8366 μs |   174,023.750 μs |       59600 B |
| ParameterInsertRoundTrip                |   177,920.110 μs |  33,437.401 μs |  8,683.5868 μs |   178,594.050 μs |      141368 B |
| ParameterInsertNullRoundTrip            |   140,573.580 μs |  44,477.873 μs | 11,550.7624 μs |   139,940.700 μs |       79256 B |
| ParameterSelectByNameMatrix             |     2,744.700 μs |     877.188 μs |    135.7458 μs |     2,721.950 μs |       42200 B |
| ParameterSelectByIdMatrix               |       976.800 μs |     339.469 μs |     52.5332 μs |       978.200 μs |       42352 B |
| ParameterRoundTripMatrix                |   141,405.550 μs |  32,270.881 μs |  4,993.9546 μs |   143,674.100 μs |       78744 B |
| ParameterTypeMatrix                     |   133,766.080 μs |  18,082.557 μs |  4,695.9826 μs |   136,987.600 μs |       99272 B |
| ParameterDateCurrencyMatrix             |   114,168.475 μs |  54,698.151 μs |  8,464.5994 μs |   112,403.650 μs |       60376 B |
| SelectParameterByName                   |     2,463.950 μs |     552.017 μs |    143.3571 μs |     2,519.650 μs |       42360 B |
| SelectParameterById                     |     1,467.600 μs |     446.048 μs |     69.0264 μs |     1,463.600 μs |       42352 B |
| SelectParameterRoundTripMatrix          |   147,654.560 μs |  23,420.572 μs |  6,082.2483 μs |   151,284.400 μs |       78448 B |
| SelectParameterTypeMatrix               |   130,019.800 μs |  38,800.276 μs | 10,076.3086 μs |   127,987.800 μs |       98976 B |
| SelectParameterDateCurrencyMatrix       |   133,689.730 μs |  24,208.319 μs |  6,286.8235 μs |   133,154.850 μs |       60080 B |
| TypedFieldStorageMatrix                 |   190,363.825 μs |  63,977.773 μs |  9,900.6311 μs |   191,695.000 μs |      265736 B |
| TypedFieldFunctionMatrix                |   177,815.560 μs |  37,548.389 μs |  9,751.1974 μs |   177,230.000 μs |      124680 B |
| TypedFieldCalculationMatrix             |   169,880.000 μs |  39,510.265 μs | 10,260.6904 μs |   167,413.800 μs |      118080 B |
| TypedFieldAndFunctionBlend              |   186,546.190 μs |  16,801.123 μs |  4,363.1983 μs |   189,160.950 μs |       84256 B |
| TypedFieldCompoundPredicateMatrix       |   157,097.925 μs |  90,979.470 μs | 14,079.1737 μs |   157,052.600 μs |       55968 B |
| TypedFieldCastCalculationMatrix         |   161,982.120 μs |  61,037.846 μs | 15,851.3349 μs |   162,997.900 μs |      127368 B |
| CastCalculationMatrix                   |   164,078.625 μs |  86,876.165 μs | 13,444.1826 μs |   168,905.750 μs |      127072 B |
| TypedFieldNullComparisonMatrix          |   173,181.000 μs |  13,161.732 μs |  3,418.0601 μs |   175,168.700 μs |      108424 B |
| NullComparisonMatrix                    |   160,606.625 μs |  51,654.673 μs |  7,993.6179 μs |   162,800.200 μs |      108424 B |
| TypedFieldTextLengthMatrix              |   167,428.825 μs |  23,973.043 μs |  3,709.8550 μs |   168,900.700 μs |      115208 B |
| TextLengthMatrix                        |   163,999.880 μs |  60,429.674 μs | 15,693.3946 μs |   164,021.300 μs |      115208 B |
| TypedFieldTextCaseMatrix                |   175,152.510 μs |  35,032.363 μs |  9,097.7934 μs |   178,547.750 μs |      132488 B |
| TextCaseMatrix                          |   155,265.000 μs |  34,286.379 μs |  8,904.0638 μs |   153,782.400 μs |      132784 B |
| TypedFieldPredicateMatrix               |   162,910.670 μs |  37,253.198 μs |  9,674.5373 μs |   165,804.450 μs |       96712 B |
| StoredProcedureCall                     |         6.780 μs |       4.178 μs |      1.0849 μs |         6.800 μs |             - |
| ExecutionPlan                           |     1,558.340 μs |     807.554 μs |    209.7191 μs |     1,471.200 μs |       36832 B |
| ExecutionPlanSelect                     |     1,556.620 μs |   1,028.025 μs |    266.9749 μs |     1,415.000 μs |       36832 B |
| ExecutionPlanJoin                       |     1,600.425 μs |     681.848 μs |    105.5168 μs |     1,610.550 μs |       37320 B |
| ExecutionPlanDml                        |    12,999.850 μs |   7,439.203 μs |  1,151.2249 μs |    12,664.550 μs |       36760 B |
| DebugTraceSelect                        |     2,506.600 μs |   1,071.091 μs |    278.1590 μs |     2,483.200 μs |       37440 B |
| DebugTraceBatch                         |    52,274.550 μs |   8,019.455 μs |  2,082.6271 μs |    52,380.750 μs |       44896 B |
| DebugTraceJson                          |        69.140 μs |     116.795 μs |     30.3314 μs |        52.800 μs |       17368 B |
| LastExecutionPlansHistory               |     6,282.675 μs |   3,268.430 μs |    505.7931 μs |     6,086.800 μs |       39120 B |
| ParseStringAggregateWithinGroup         |        15.150 μs |      41.662 μs |      6.4472 μs |        17.900 μs |        1144 B |
| Upsert                                  |   156,907.400 μs |  35,107.913 μs |  9,117.4136 μs |   155,662.800 μs |       55272 B |
| MergeInsertThenUpdate                   |         5.075 μs |      13.630 μs |      2.1093 μs |         6.000 μs |             - |
| UpsertInsertThenUpdate                  |   169,270.375 μs |  64,752.272 μs | 10,020.4858 μs |   168,085.650 μs |       57840 B |
| StringAggregate                         |     2,218.890 μs |     705.550 μs |    183.2291 μs |     2,163.250 μs |       36384 B |
| DateScalar                              |     1,200.050 μs |     175.921 μs |     27.2240 μs |     1,200.950 μs |       35808 B |
| ScalarTemporalMatrix                    |     8,647.060 μs |   4,277.153 μs |  1,110.7632 μs |     8,223.800 μs |       47936 B |
| MathFunctions                           |    20,979.470 μs |  21,398.545 μs |  5,557.1342 μs |    18,844.150 μs |       63560 B |
| MathLogBaseFunction                     |     1,525.600 μs |   1,388.663 μs |    214.8972 μs |     1,451.650 μs |       36728 B |
| MathLog2Function                        |     1,638.950 μs |   1,250.107 μs |    193.4554 μs |     1,583.250 μs |       36080 B |
| MathPiFunction                          |     1,654.500 μs |   1,097.583 μs |    169.8522 μs |     1,650.100 μs |       36144 B |
| MathRandFunction                        |     1,699.300 μs |     475.238 μs |     73.5435 μs |     1,698.500 μs |       36176 B |
| MathRemainderFunction                   |         4.640 μs |       9.883 μs |      2.5667 μs |         6.000 μs |             - |
| MathTruncFunction                       |         4.960 μs |       7.558 μs |      1.9629 μs |         5.300 μs |             - |
| MathCotFunction                         |     1,863.940 μs |     450.238 μs |    116.9255 μs |     1,932.700 μs |       36168 B |
| MySqlUtilityMathFunctions               |    12,364.775 μs |   6,786.960 μs |  1,050.2895 μs |    12,351.250 μs |       50120 B |
| GreatestLeastModFunctions               |         3.440 μs |      14.489 μs |      3.7627 μs |         1.600 μs |             - |
| Db2AliasMathFunctions                   |         5.725 μs |      11.684 μs |      1.8081 μs |         5.900 μs |             - |
| FirebirdAliasMathFunctions              |         8.260 μs |       9.236 μs |      2.3985 μs |         7.300 μs |             - |
| MathTranscendentalFunctions             |     9,439.150 μs |   2,748.019 μs |    713.6519 μs |     9,717.950 μs |       53608 B |
| SqlServerMetadataFunctions              |       283.960 μs |      71.569 μs |     18.5864 μs |       281.000 μs |       25144 B |
| ScopeIdentity                           |       284.980 μs |     316.502 μs |     82.1945 μs |       327.300 μs |       24736 B |
| SqlServerSystemFunctions                |       363.940 μs |     316.112 μs |     82.0933 μs |       325.700 μs |       25064 B |
| SqlServerSpecialFunctions               |       498.630 μs |     584.972 μs |    151.9154 μs |       403.950 μs |       24808 B |
| SqlServerContextFunctions               |       272.540 μs |     216.618 μs |     56.2551 μs |       279.200 μs |       24840 B |
| SqlServerTransactionStateFunctions      |       219.750 μs |     222.240 μs |     34.3920 μs |       222.100 μs |       24880 B |
| SqlServerSessionFunctions               |       155.925 μs |     107.342 μs |     16.6113 μs |       149.400 μs |       24904 B |
| StringBasicFunctions                    |       224.450 μs |     184.282 μs |     28.5179 μs |       229.800 μs |       24752 B |
| StringUtilityFunctions                  |       284.280 μs |     451.445 μs |    117.2389 μs |       220.300 μs |       24848 B |
| StringMetadataFunctions                 |       271.670 μs |      77.847 μs |     20.2166 μs |       275.250 μs |       24800 B |
| StringEscape                            |         4.560 μs |      10.791 μs |      2.8023 μs |         4.100 μs |             - |
| Translate                               |         7.875 μs |       1.615 μs |      0.2500 μs |         7.900 μs |             - |
| FormatMessage                           |         5.360 μs |       3.330 μs |      0.8649 μs |         5.100 μs |             - |
| IsJson                                  |         4.760 μs |       6.656 μs |      1.7286 μs |         5.200 μs |             - |
| Format                                  |         6.280 μs |       9.247 μs |      2.4015 μs |         6.600 μs |             - |
| ParseFamily                             |       199.375 μs |     142.240 μs |     22.0117 μs |       197.650 μs |       24720 B |
| Soundex                                 |       233.540 μs |     152.673 μs |     39.6487 μs |       244.900 μs |       24672 B |
| Compression                             |       194.075 μs |     126.186 μs |     19.5275 μs |       187.500 μs |       24712 B |
| ApproxCountDistinct                     |       527.280 μs |     603.813 μs |    156.8083 μs |       481.700 μs |       24800 B |
| PercentileAggregateFunctions            |         5.680 μs |       5.753 μs |      1.4940 μs |         5.500 μs |             - |
| SqlServerAggregateFunctions             |       199.100 μs |     242.819 μs |     63.0594 μs |       164.400 μs |       24928 B |
| StringAggregateOrdered                  |     1,631.460 μs |   1,005.752 μs |    261.1906 μs |     1,590.100 μs |       36408 B |
| StringAggregateDistinct                 |     2,120.000 μs |     874.983 μs |    135.4046 μs |     2,151.450 μs |       36768 B |
| StringAggregateCustomSeparator          |     1,406.940 μs |     480.779 μs |    124.8569 μs |     1,478.000 μs |       36704 B |
| StringAggregateLargeGroup               |     1,310.475 μs |     342.471 μs |     52.9978 μs |     1,286.650 μs |       36760 B |
| StringAggregateSummaryMatrix            |     6,103.975 μs |     583.468 μs |     90.2924 μs |     6,130.250 μs |       44640 B |
| StringAggregateGroupCaseMatrix          |     4,790.680 μs |   2,468.600 μs |    641.0877 μs |     4,685.000 μs |      547112 B |
| StringAggregationSummaryMatrix          |     7,646.120 μs |   1,595.759 μs |    414.4135 μs |     7,811.000 μs |       44344 B |
| StringAggregationGroupCaseMatrix        |     4,501.730 μs |   3,163.735 μs |    821.6118 μs |     4,102.450 μs |      546816 B |
| StringAggregationVariants               |    20,820.280 μs |   9,920.773 μs |  2,576.3933 μs |    19,927.100 μs |       50368 B |
| ParseJsonExtract                        |        13.670 μs |      46.861 μs |     12.1697 μs |         6.850 μs |         800 B |
| JsonInsertCast                          |     1,117.900 μs |     502.012 μs |     77.6869 μs |     1,104.250 μs |       36408 B |
| JsonInsertCastReturnsNull               |     1,226.075 μs |   1,466.955 μs |    227.0129 μs |     1,151.600 μs |       36112 B |
| JsonScalarRead                          |     1,184.825 μs |     990.589 μs |    153.2948 μs |     1,188.350 μs |       36416 B |
| JsonPathRead                            |     1,243.175 μs |     671.126 μs |    103.8575 μs |     1,243.750 μs |       36144 B |
| JsonMissingPathRead                     |     1,285.200 μs |   1,471.443 μs |    227.7075 μs |     1,206.650 μs |       36088 B |
| JsonMissingPathReturnsNull              |     1,628.925 μs |     882.597 μs |    136.5829 μs |     1,613.150 μs |       36384 B |
| JsonQueryRootFragment                   |         5.280 μs |      10.061 μs |      2.6129 μs |         6.200 μs |             - |
| JsonModifyReplace                       |         4.730 μs |      11.145 μs |      2.8943 μs |         6.250 μs |             - |
| JsonTypedFieldMatrix                    |   153,046.300 μs |  32,764.144 μs |  8,508.7442 μs |   155,245.100 μs |      140264 B |
| JsonEachFromArray                       |         6.420 μs |      12.000 μs |      3.1164 μs |         6.600 μs |             - |
| JsonEachFromObject                      |         4.690 μs |      12.485 μs |      3.2424 μs |         3.050 μs |             - |
| JsonTreeStructure                       |         5.740 μs |       7.228 μs |      1.8770 μs |         6.600 μs |             - |
| OpenJsonArray                           |         5.190 μs |       8.834 μs |      2.2941 μs |         5.650 μs |             - |
| CreateTableWithFK                       |   270,250.910 μs |  24,762.827 μs |  6,430.8275 μs |   272,167.050 μs |       51400 B |
| CreateTableWithFKInsert                 |   279,096.050 μs |  90,946.577 μs | 14,074.0835 μs |   278,383.950 μs |       51808 B |
| InsertInTableWithFK                     |   254,734.025 μs | 119,037.283 μs | 18,421.1512 μs |   250,871.250 μs |       52104 B |
| DropTable                               |   130,589.920 μs |  54,455.563 μs | 14,141.9369 μs |   126,982.900 μs |       42080 B |
| TempTableCreateAndUse                   |    13,461.750 μs |   4,707.914 μs |    728.5550 μs |    13,216.400 μs |       44480 B |
| TempTableCrossConnectionIsolation       |    25,411.000 μs |   4,387.783 μs |    679.0143 μs |    25,356.050 μs |      120192 B |
| ResetVolatileData                       |    29,387.640 μs |   3,570.584 μs |    927.2693 μs |    29,107.400 μs |      149800 B |
| ResetAllVolatileData                    |    36,014.540 μs |  10,709.832 μs |  2,781.3093 μs |    35,995.800 μs |      149800 B |
| ConnectionReopenAfterClose              |    27,967.480 μs |   3,759.184 μs |    976.2482 μs |    28,315.800 μs |      148800 B |
| FluentSchemaBuild                       |        10.320 μs |       3.470 μs |      0.9011 μs |        10.300 μs |         216 B |
| FluentSeed100                           |        26.540 μs |      63.321 μs |     16.4442 μs |        20.800 μs |        8576 B |
| FluentSeed1000                          |       107.925 μs |      82.537 μs |     12.7727 μs |       106.900 μs |       80576 B |
| FluentScenarioCompose                   |        22.160 μs |      53.345 μs |     13.8536 μs |        17.700 μs |        1856 B |
| SchemaSnapshotExport                    |        12.940 μs |      19.339 μs |      5.0223 μs |        14.900 μs |         192 B |
| SchemaSnapshotToJson                    |        55.420 μs |      93.276 μs |     24.2234 μs |        47.100 μs |       16688 B |
| SchemaSnapshotLoadJson                  |        36.060 μs |      13.610 μs |      3.5345 μs |        36.100 μs |         992 B |
| SchemaSnapshotApply                     |        23.200 μs |      35.489 μs |      9.2163 μs |        24.200 μs |         192 B |
| SchemaSnapshotRoundTrip                 |        93.175 μs |      53.849 μs |      8.3332 μs |        95.900 μs |       17984 B |
| SchemaSnapshotCompare                   |        80.220 μs |     149.540 μs |     38.8351 μs |        89.800 μs |       21224 B |
| TemporalCurrentTimestamp                |     1,832.175 μs |     699.140 μs |    108.1927 μs |     1,825.650 μs |       36104 B |
| TemporalDateAdd                         |     2,196.080 μs |   2,032.202 μs |    527.7565 μs |     2,105.600 μs |       36136 B |
| TemporalNowWhere                        |     2,499.625 μs |     883.742 μs |    136.7601 μs |     2,528.450 μs |       36264 B |
| TemporalNowOrderBy                      |     1,848.780 μs |     657.002 μs |    170.6214 μs |     1,908.800 μs |       36640 B |
| TemporalFieldMatrix                     |   168,889.440 μs |  55,702.805 μs | 14,465.8416 μs |   165,384.400 μs |      112248 B |
| TemporalComparisonMatrix                |   160,925.270 μs |  29,950.231 μs |  7,777.9799 μs |   158,136.950 μs |       91816 B |
| TemporalArithmeticMatrix                |   168,686.025 μs |   3,926.268 μs |    607.5943 μs |   168,706.600 μs |      100368 B |
| TemporalDateTrunc                       |         7.450 μs |       7.508 μs |      1.1619 μs |         7.150 μs |             - |
| TemporalTimeZoneOffset                  |         5.970 μs |       9.976 μs |      2.5908 μs |         7.450 μs |             - |
| TemporalFromParts                       |         6.150 μs |       6.027 μs |      0.9327 μs |         6.450 μs |             - |
| TemporalEndOfMonth                      |         7.080 μs |       5.576 μs |      1.4481 μs |         6.300 μs |             - |
| TemporalDateDiffBig                     |         6.520 μs |       7.636 μs |      1.9829 μs |         6.800 μs |             - |
| SavepointCreate                         |     4,383.540 μs |   1,485.422 μs |    385.7594 μs |     4,408.600 μs |       51464 B |
| RollbackToSavepoint                     |   188,844.360 μs |  60,752.029 μs | 15,777.1092 μs |   194,332.400 μs |       68640 B |
| ReleaseSavepoint                        |     6,079.620 μs |   1,739.126 μs |    451.6455 μs |     5,822.500 μs |       52072 B |
| NestedSavepointFlow                     |   154,372.400 μs |  24,309.652 μs |  6,313.1393 μs |   153,043.100 μs |       70272 B |
| TransactionCommit                       |   133,024.900 μs |  65,147.963 μs | 16,918.7190 μs |   139,221.300 μs |       66360 B |
| TransactionRollback                     |   136,210.970 μs |  56,759.046 μs | 14,740.1441 μs |   140,687.850 μs |       66656 B |
| TransactionalUpdateDeleteCommit         |   178,673.225 μs |  14,013.642 μs |  2,168.6266 μs |   177,962.950 μs |       77208 B |
| ParameterTransactionCommit              |   158,997.540 μs |  39,478.514 μs | 10,252.4447 μs |   155,958.700 μs |      141264 B |
| ParameterTransactionRollback            |   138,482.530 μs |  43,316.743 μs | 11,249.2207 μs |   144,577.150 μs |       93576 B |
| TempTableRollback                       |     7,115.350 μs |   1,093.565 μs |    169.2304 μs |     7,092.450 μs |      108656 B |
