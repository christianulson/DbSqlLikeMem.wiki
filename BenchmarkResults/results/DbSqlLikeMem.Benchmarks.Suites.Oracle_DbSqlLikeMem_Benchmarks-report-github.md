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
| Method                                  | Mean [μs]     | Error [μs]   | StdDev [μs]   | Median [μs]   | Allocated [B] |
|---------------------------------------- |--------------:|-------------:|--------------:|--------------:|--------------:|
| CteSimple                               |    519.875 μs |   172.374 μs |    26.6751 μs |    529.700 μs |       59664 B |
| SelectCteSimple                         |    507.775 μs |   347.163 μs |    53.7238 μs |    494.450 μs |       59664 B |
| WindowRowNumber                         |    684.150 μs |   271.700 μs |    42.0459 μs |    686.900 μs |       74328 B |
| WindowLag                               |    899.670 μs |   239.194 μs |    62.1178 μs |    901.850 μs |       85944 B |
| SelectExistsPredicate                   |  1,029.990 μs |   289.491 μs |    75.1799 μs |  1,002.450 μs |      158384 B |
| SelectNotExistsPredicate                |  1,321.220 μs | 1,152.780 μs |   299.3733 μs |  1,399.700 μs |      150480 B |
| SelectLeftJoinAntiJoin                  |  1,508.020 μs |   494.633 μs |   128.4546 μs |  1,534.000 μs |      224568 B |
| SelectCorrelatedCount                   |  1,743.280 μs |   613.573 μs |   159.3430 μs |  1,702.400 μs |      220616 B |
| SelectScalarCaseMatrix                  |  2,494.700 μs |   566.840 μs |    87.7191 μs |  2,483.900 μs |      424936 B |
| GroupByHaving                           |  1,129.450 μs |   477.053 μs |    73.8245 μs |  1,127.650 μs |      217064 B |
| SelectGroupByHaving                     |    813.725 μs |   241.913 μs |    37.4364 μs |    807.700 μs |      217064 B |
| UnionAllProjection                      |  1,017.450 μs |   288.556 μs |    44.6544 μs |  1,016.950 μs |       97240 B |
| SelectUnionAllProjection                |  1,134.720 μs |   643.518 μs |   167.1195 μs |  1,058.300 μs |       97240 B |
| UnionDistinctProjection                 |  1,183.590 μs |   237.689 μs |    61.7270 μs |  1,185.450 μs |      120968 B |
| SelectUnionDistinctProjection           |  1,008.325 μs |   275.554 μs |    42.6423 μs |  1,016.700 μs |      120968 B |
| DistinctProjection                      |    551.200 μs |   332.973 μs |    51.5279 μs |    557.100 μs |       63184 B |
| SelectDistinctProjection                |    647.240 μs |   410.520 μs |   106.6108 μs |    661.400 μs |       63184 B |
| MultiJoinAggregate                      |  1,537.800 μs |   360.714 μs |    55.8210 μs |  1,529.800 μs |      286224 B |
| SelectMultiJoinAggregate                |    993.500 μs |   326.597 μs |    50.5412 μs |    983.050 μs |      286224 B |
| SelectScalarSubquery                    |    491.425 μs |    66.105 μs |    10.2298 μs |    488.950 μs |       66888 B |
| SelectInSubquery                        |  1,319.000 μs |   884.051 μs |   229.5852 μs |  1,254.100 μs |      131832 B |
| SelectNotInSubquery                     |  1,056.280 μs |   333.545 μs |    86.6206 μs |  1,035.300 μs |      132680 B |
| SelectBetweenLikeOrderByMatrix          |    750.750 μs |   195.434 μs |    30.2436 μs |    747.300 μs |       92984 B |
| CrossApplyProjection                    |  1,349.650 μs |   451.920 μs |    69.9351 μs |  1,378.900 μs |      309080 B |
| SelectCrossApplyProjection              |  1,584.760 μs |   453.374 μs |   117.7397 μs |  1,576.000 μs |      309080 B |
| OuterApplyProjection                    |  2,037.280 μs | 1,303.505 μs |   338.5160 μs |  1,851.300 μs |      333160 B |
| SelectOuterApplyProjection              |  1,508.375 μs |   509.298 μs |    78.8144 μs |  1,518.350 μs |      333160 B |
| PagedNameProjection                     |    593.840 μs |   352.079 μs |    91.4339 μs |    545.300 μs |       81616 B |
| SelectPagedNameProjection               |    478.475 μs |   187.448 μs |    29.0077 μs |    492.150 μs |       81616 B |
| ParseSimpleSelect                       |     10.625 μs |     6.947 μs |     1.0751 μs |     10.550 μs |         360 B |
| ParseComplexJoin                        |     12.160 μs |    26.862 μs |     6.9759 μs |     11.200 μs |        2184 B |
| ParseInsertReturning                    |     15.600 μs |    15.686 μs |     4.0737 μs |     14.400 μs |        1040 B |
| ParseOnConflictDoUpdate                 |     13.100 μs |    15.415 μs |     4.0031 μs |     12.000 μs |        1616 B |
| ParseAutoDialectTopLimitFetch           |      9.140 μs |    16.208 μs |     4.2093 μs |      9.300 μs |         648 B |
| PivotCount                              |    690.175 μs |   179.523 μs |    27.7815 μs |    693.950 μs |       61880 B |
| SelectPivotCount                        |    763.640 μs |   128.957 μs |    33.4896 μs |    765.400 μs |       61880 B |
| ReturningInsert                         |  2,860.950 μs |   383.133 μs |    59.2903 μs |  2,854.250 μs |      271128 B |
| BatchReturningInsert                    |  2,767.340 μs |   966.300 μs |   250.9449 μs |  2,739.300 μs |      271128 B |
| ReturningUpdate                         |  3,076.840 μs |   887.318 μs |   230.4337 μs |  2,974.800 μs |      315920 B |
| MergeBasic                              |  3,439.675 μs |   599.141 μs |    92.7178 μs |  3,454.700 μs |      359232 B |
| RelationalComposite                     | 15,179.650 μs | 1,032.821 μs |   159.8302 μs | 15,208.300 μs |     3130112 B |
| SelectRelationalComposite               | 15,609.325 μs | 2,778.858 μs |   430.0313 μs | 15,598.300 μs |     3130112 B |
| SelectApplyProjection                   |  3,306.260 μs | 1,137.181 μs |   295.3222 μs |  3,260.900 μs |      639632 B |
| SelectWindowFunctions                   |  1,873.100 μs |   532.443 μs |    82.3962 μs |  1,846.050 μs |      244224 B |
| SelectScalarSubqueryCaseMatrix          |  2,303.775 μs |   304.874 μs |    47.1795 μs |  2,302.150 μs |      424936 B |
| SelectRangeAndPivot                     |  3,642.690 μs |   735.093 μs |   190.9012 μs |  3,635.750 μs |      637552 B |
| InListPredicate                         |    693.125 μs |   273.865 μs |    42.3809 μs |    676.600 μs |       73704 B |
| BetweenPredicate                        |    774.150 μs |   217.159 μs |    33.6056 μs |    773.450 μs |       72960 B |
| LikePredicate                           |    874.975 μs |   415.560 μs |    64.3084 μs |    884.950 μs |       79784 B |
| NotLikePredicate                        |    889.010 μs |   439.229 μs |   114.0665 μs |    842.650 μs |       82520 B |
| NotEqualPredicate                       |    730.600 μs |   256.255 μs |    39.6558 μs |    728.250 μs |       81808 B |
| EqualPredicate                          |    665.420 μs |   405.002 μs |   105.1776 μs |    610.500 μs |       80528 B |
| GreaterThanPredicate                    |    720.030 μs |   212.235 μs |    55.1167 μs |    715.750 μs |       72776 B |
| LessThanPredicate                       |    844.880 μs |   511.697 μs |   132.8861 μs |    785.800 μs |       72776 B |
| GreaterThanOrEqualPredicate             |    737.560 μs |   421.448 μs |   109.4487 μs |    684.400 μs |       73192 B |
| LessThanOrEqualPredicate                |    572.675 μs |   399.450 μs |    61.8153 μs |    573.850 μs |       73192 B |
| NotInSubqueryNull                       |  2,111.030 μs |   885.851 μs |   230.0528 μs |  1,947.950 μs |      307904 B |
| SelectInListPredicate                   |    763.520 μs |   337.957 μs |    87.7663 μs |    707.300 μs |       73704 B |
| SelectBetweenPredicate                  |    738.925 μs |   490.692 μs |    75.9351 μs |    752.850 μs |       72960 B |
| SelectLikePredicate                     |    675.475 μs |   374.051 μs |    57.8848 μs |    692.800 μs |       79784 B |
| SelectNotLikePredicate                  |    801.660 μs |   271.946 μs |    70.6234 μs |    771.300 μs |       82520 B |
| SelectNotEqualPredicate                 |    686.575 μs |   389.764 μs |    60.3164 μs |    708.750 μs |       81808 B |
| SelectEqualPredicate                    |    745.720 μs |   312.922 μs |    81.2648 μs |    777.300 μs |       80528 B |
| SelectGreaterThanPredicate              |    703.880 μs |   415.107 μs |   107.8020 μs |    664.800 μs |       72776 B |
| SelectLessThanPredicate                 |    586.540 μs |   293.767 μs |    76.2905 μs |    573.000 μs |       72776 B |
| SelectGreaterThanOrEqualPredicate       |    787.060 μs |   362.712 μs |    94.1952 μs |    803.600 μs |       73192 B |
| SelectLessThanOrEqualPredicate          |    712.560 μs |   319.058 μs |    82.8583 μs |    701.100 μs |       73192 B |
| SelectNotInSubqueryNull                 |  1,885.820 μs |   776.130 μs |   201.5586 μs |  1,888.200 μs |      307904 B |
| SelectBetweenLikeOrderBy                |    752.000 μs |   422.707 μs |   109.7757 μs |    731.100 μs |       92984 B |
| CteMaterializedHint                     |      3.800 μs |    11.626 μs |     3.0191 μs |      3.400 μs |             - |
| SelectCteMaterializedHint               |      6.040 μs |     3.923 μs |     1.0188 μs |      6.600 μs |             - |
| DistinctOnProjection                    |      6.260 μs |    10.374 μs |     2.6941 μs |      7.000 μs |             - |
| SelectDistinctOnProjection              |      4.740 μs |    16.124 μs |     4.1872 μs |      2.800 μs |             - |
| OrderByNameMatrix                       |    658.640 μs |   400.070 μs |   103.8968 μs |    634.700 μs |       71952 B |
| SelectOrderByName                       |    506.480 μs |   335.285 μs |    87.0725 μs |    465.200 μs |       71952 B |
| SelectOrderByNameMatrix                 |    555.150 μs |   320.407 μs |    83.2087 μs |    536.950 μs |       71952 B |
| OrderByOrdinalMatrix                    |    637.040 μs |   374.976 μs |    97.3802 μs |    639.000 μs |       78360 B |
| SelectOrderByOrdinal                    |    700.360 μs |   730.794 μs |   189.7849 μs |    589.000 μs |       78360 B |
| SelectOrderByOrdinalMatrix              |    639.160 μs |   416.489 μs |   108.1608 μs |    625.100 μs |       78360 B |
| OrderByNameDescendingMatrix             |    539.525 μs |   199.502 μs |    30.8731 μs |    543.850 μs |       72616 B |
| SelectOrderByNameDescending             |    603.280 μs |   254.872 μs |    66.1896 μs |    573.300 μs |       72616 B |
| SelectOrderByNameDescendingMatrix       |    639.660 μs |   305.702 μs |    79.3899 μs |    625.400 μs |       72616 B |
| NamePaginationMatrix                    |  1,051.840 μs |   385.175 μs |   100.0286 μs |  1,047.000 μs |      113672 B |
| SelectNamePaginationMatrix              |  1,024.925 μs |   230.181 μs |    35.6208 μs |  1,029.150 μs |      113672 B |
| GroupByNameInitialMatrix                |  3,588.875 μs |   945.595 μs |   146.3318 μs |  3,628.750 μs |      369168 B |
| SelectGroupByNameInitialMatrix          |  3,780.475 μs | 1,153.300 μs |   178.4744 μs |  3,797.800 μs |      369168 B |
| GroupByNameHavingMatrix                 |    754.300 μs |   326.553 μs |    84.8049 μs |    772.900 μs |      111192 B |
| SelectGroupByNameHaving                 |    924.700 μs |   194.623 μs |    30.1182 μs |    920.650 μs |      111192 B |
| SelectGroupByNameHavingMatrix           |    995.750 μs |   338.983 μs |    52.4580 μs |    998.150 μs |      111192 B |
| GroupByOrdinalMatrix                    |      4.920 μs |    10.167 μs |     2.6405 μs |      6.000 μs |             - |
| SelectGroupByOrdinal                    |      1.525 μs |     2.955 μs |     0.4573 μs |      1.350 μs |             - |
| SelectGroupByOrdinalMatrix              |      6.560 μs |     5.256 μs |     1.3649 μs |      6.000 μs |             - |
| DistinctOrderByOrdinalMatrix            |    516.960 μs |   313.425 μs |    81.3955 μs |    480.700 μs |       85640 B |
| SelectDistinctOrderByOrdinal            |    616.260 μs |   408.078 μs |   105.9767 μs |    616.400 μs |       85640 B |
| SelectDistinctOrderByOrdinalMatrix      |    608.960 μs |   255.943 μs |    66.4676 μs |    610.000 μs |       85640 B |
| DistinctLikeOrderByOrdinalMatrix        |    809.925 μs |   249.866 μs |    38.6671 μs |    794.650 μs |       98000 B |
| SelectDistinctLikeOrderByOrdinal        |    702.450 μs |   295.252 μs |    45.6906 μs |    694.600 μs |       98000 B |
| SelectDistinctLikeOrderByOrdinalMatrix  |    882.740 μs |   424.875 μs |   110.3387 μs |    835.000 μs |       98000 B |
| JoinTypedExpressionMatrix               |  3,679.575 μs |    99.388 μs |    15.3804 μs |  3,678.750 μs |      554520 B |
| JoinNullAggregateMatrix                 |  3,269.225 μs |   474.921 μs |    73.4946 μs |  3,292.900 μs |      598480 B |
| JoinCastNullMatrix                      |  4,983.950 μs |   768.234 μs |   118.8850 μs |  4,987.250 μs |      774328 B |
| JoinCastTextComparisonMatrix            |  3,510.750 μs |   786.008 μs |   121.6356 μs |  3,471.250 μs |      595704 B |
| JoinHavingCastMatrix                    |  6,869.200 μs |   979.407 μs |   151.5643 μs |  6,857.600 μs |      838720 B |
| JoinLengthNumericMatrix                 |  3,141.020 μs |   945.537 μs |   245.5531 μs |  3,082.600 μs |      538920 B |
| JoinTextCaseLengthMatrix                |  3,300.950 μs |   816.148 μs |   126.2998 μs |  3,291.450 μs |      602944 B |
| JoinDistinctCaseMatrix                  |  2,520.400 μs |   700.604 μs |   108.4193 μs |  2,523.250 μs |      472112 B |
| JoinDistinctHavingMatrix                |  4,386.025 μs |   657.867 μs |   101.8056 μs |  4,353.200 μs |      845456 B |
| SelectJoinTypedExpressionMatrix         |  4,401.775 μs |   853.323 μs |   132.0528 μs |  4,423.350 μs |      554520 B |
| SelectJoinNullAggregateMatrix           |  4,222.690 μs | 1,164.434 μs |   302.3998 μs |  4,063.850 μs |      598480 B |
| SelectJoinCastNullMatrix                |  5,715.950 μs |   811.006 μs |   125.5041 μs |  5,691.200 μs |      774328 B |
| SelectJoinCastTextComparisonMatrix      |  4,031.475 μs |   685.691 μs |   106.1114 μs |  4,015.200 μs |      595704 B |
| SelectJoinHavingCastMatrix              |  5,688.525 μs |   886.240 μs |   137.1466 μs |  5,714.750 μs |      838720 B |
| SelectJoinLengthNumericMatrix           |  4,369.940 μs | 1,190.029 μs |   309.0467 μs |  4,273.900 μs |      538920 B |
| SelectJoinTextCaseLengthMatrix          |  4,006.220 μs |   986.652 μs |   256.2304 μs |  4,096.800 μs |      602944 B |
| SelectJoinDistinctCaseMatrix            |  2,652.250 μs |   459.343 μs |    71.0839 μs |  2,678.450 μs |      472112 B |
| SelectJoinDistinctHavingMatrix          |  4,095.780 μs | 1,539.051 μs |   399.6865 μs |  3,881.700 μs |      845456 B |
| SelectJoinTemporalMatrix                |  4,055.425 μs | 1,315.396 μs |   203.5590 μs |  4,153.400 μs |      562744 B |
| SelectJoinWindowMatrix                  |  2,109.010 μs |   804.442 μs |   208.9109 μs |  2,052.050 μs |      348400 B |
| SelectJoinWindowTemporalMatrix          |  2,954.300 μs |   343.897 μs |    53.2185 μs |  2,957.400 μs |      418800 B |
| SelectJoinWindowAggregateTemporalMatrix |  3,922.850 μs |   868.844 μs |   134.4545 μs |  3,881.500 μs |      556496 B |
| StringSplitProjection                   |      4.500 μs |    18.684 μs |     2.8914 μs |      4.600 μs |             - |
| SelectStringSplitFunction               |      7.720 μs |     4.616 μs |     1.1987 μs |      7.800 μs |             - |
| ForJsonPathProjection                   |      7.275 μs |     7.956 μs |     1.2312 μs |      7.250 μs |             - |
| SelectForJsonPath                       |      9.420 μs |     5.338 μs |     1.3864 μs |      9.400 μs |             - |
| JoinWindowTemporalMatrix                |  2,739.825 μs |   732.207 μs |   113.3098 μs |  2,775.000 μs |      418800 B |
| JoinTemporalMatrix                      |  3,250.150 μs |   736.160 μs |   113.9216 μs |  3,247.450 μs |      562744 B |
| JoinWindowMatrix                        |  2,135.475 μs |   635.901 μs |    98.4064 μs |  2,108.700 μs |      348400 B |
| JoinWindowAggregateTemporalMatrix       |  4,790.400 μs |   588.768 μs |    91.1125 μs |  4,802.100 μs |      556496 B |
| ApplyTemporalComposite                  |  6,978.850 μs |   810.870 μs |   125.4831 μs |  7,000.000 μs |     1201080 B |
| SelectApplyTemporalComposite            |  6,372.950 μs | 2,544.039 μs |   660.6788 μs |  6,081.250 μs |     1201080 B |
| ApplyWindowTemporalComposite            |  6,615.325 μs |   559.409 μs |    86.5691 μs |  6,614.750 μs |     1403192 B |
| SelectApplyWindowTemporalComposite      |  7,401.825 μs | 2,035.596 μs |   315.0107 μs |  7,300.950 μs |     1403192 B |
| PartitionPruningSelect                  |    809.875 μs |   283.461 μs |    43.8659 μs |    818.800 μs |      139504 B |
| SelectPartitionPruning                  |    965.940 μs |   472.283 μs |   122.6504 μs |    968.700 μs |      139504 B |
| WindowLead                              |    825.475 μs |   115.466 μs |    17.8685 μs |    830.450 μs |       85984 B |
| WindowRankDenseRank                     |  1,703.780 μs |   478.127 μs |   124.1680 μs |  1,767.400 μs |      201800 B |
| WindowFirstLastValue                    |  1,643.060 μs |   417.411 μs |   108.4003 μs |  1,665.400 μs |      146800 B |
| WindowNtile                             |    920.480 μs |   457.712 μs |   118.8663 μs |    919.600 μs |      108856 B |
| WindowPercentRankCumeDist               |  1,674.025 μs |   522.939 μs |    80.9254 μs |  1,703.800 μs |      160608 B |
| WindowNthValue                          |  1,082.260 μs |   534.576 μs |   138.8277 μs |  1,037.100 μs |      121144 B |
| SelectWindowRankDenseRank               |  2,500.620 μs |   842.107 μs |   218.6926 μs |  2,489.700 μs |      201800 B |
| SelectWindowFirstLastValue              |  1,514.410 μs |   391.942 μs |   101.7860 μs |  1,538.150 μs |      146800 B |
| SelectWindowNtile                       |    954.850 μs |   475.914 μs |    73.6482 μs |    937.350 μs |      108856 B |
| SelectWindowPercentRankCumeDist         |  1,546.275 μs |   449.795 μs |    69.6062 μs |  1,539.500 μs |      160608 B |
| SelectWindowNthValue                    |    946.225 μs |   364.258 μs |    56.3694 μs |    956.250 μs |      121144 B |
| InsertBatch10                           |  3,571.750 μs |   441.146 μs |    68.2678 μs |  3,553.800 μs |      520176 B |
| BatchInsert10                           |  2,711.640 μs |   855.884 μs |   222.2703 μs |  2,620.700 μs |      292896 B |
| BatchInsert100                          |  5,227.440 μs | 1,349.782 μs |   350.5340 μs |  5,010.900 μs |      943888 B |
| BatchMixedReadWrite                     |  3,040.225 μs |   645.235 μs |    99.8508 μs |  3,066.300 μs |      319544 B |
| BatchScalar                             |  3,790.160 μs | 2,665.865 μs |   692.3167 μs |  4,144.300 μs |      304392 B |
| BatchNonQuery                           |  2,410.750 μs |   250.801 μs |    38.8117 μs |  2,406.350 μs |      297288 B |
| BatchReaderMultiResult                  |  2,670.460 μs |   595.823 μs |   154.7332 μs |  2,697.300 μs |      302328 B |
| BatchTransactionControl                 |  2,194.740 μs |   773.550 μs |   200.8885 μs |  2,146.500 μs |      240296 B |
| ParseMultiStatementBatch                |     15.900 μs |    19.565 μs |     3.0277 μs |     15.250 μs |        2488 B |
| RowCountInBatch                         |  2,565.160 μs |   511.234 μs |   132.7658 μs |  2,505.400 μs |      249440 B |
| BatchRowCountInBatch                    |  2,181.025 μs |   182.257 μs |    28.2045 μs |  2,182.600 μs |      249440 B |
| RowCountAfterInsert                     |  2,129.450 μs |   714.527 μs |   110.5738 μs |  2,168.200 μs |      216096 B |
| RowCountAfterUpdate                     |  2,679.010 μs |   666.298 μs |   173.0355 μs |  2,720.850 μs |      263080 B |
| RowCountAfterSelect                     |    328.000 μs |   306.720 μs |    47.4653 μs |    339.550 μs |       45992 B |
| ConnectionOpen                          |     88.240 μs |    52.769 μs |    13.7039 μs |     82.900 μs |       19064 B |
| CreateSchema                            |  1,395.700 μs |   420.625 μs |   109.2349 μs |  1,366.100 μs |      159288 B |
| CreateTable                             |  1,432.940 μs |   228.753 μs |    59.4063 μs |  1,471.900 μs |      159288 B |
| InsertSingle                            |  2,819.150 μs |   728.262 μs |   112.6993 μs |  2,870.850 μs |      271096 B |
| InsertCustomStartId                     |  3,043.800 μs |   376.844 μs |    58.3170 μs |  3,017.300 μs |      370632 B |
| InsertDefaultColumns                    |  3,515.620 μs |   195.981 μs |    50.8957 μs |  3,541.800 μs |      296064 B |
| InsertNullableColumns                   |  2,679.940 μs | 2,627.253 μs |   682.2893 μs |  2,318.100 μs |      146880 B |
| InsertNotNullWithoutDefault             |  1,182.730 μs |   679.598 μs |   176.4894 μs |  1,168.350 μs |       73408 B |
| CheckConstraintsValidInsert             |  2,946.760 μs |   724.370 μs |   188.1166 μs |  3,011.100 μs |      200024 B |
| CheckConstraintsInvalidInsert           |  2,224.000 μs |   629.475 μs |   163.4726 μs |  2,139.600 μs |      135440 B |
| CheckConstraintsInvalidUpdate           |  2,702.570 μs |   401.717 μs |   104.3245 μs |  2,671.350 μs |      226312 B |
| InsertBatch100                          | 14,813.920 μs | 3,132.582 μs |   813.5217 μs | 14,718.500 μs |     3016904 B |
| InsertBatch100Parallel                  | 19,818.470 μs | 8,363.208 μs | 2,171.8986 μs | 18,712.750 μs |     5009520 B |
| SelectByPk                              |    474.130 μs |   157.385 μs |    40.8723 μs |    456.650 μs |       46664 B |
| SelectJoin                              |  1,500.580 μs |   563.005 μs |   146.2105 μs |  1,459.900 μs |      106184 B |
| SelectJoinCount                         |    989.500 μs |   538.480 μs |   139.8416 μs |    962.300 μs |      106184 B |
| AllRowsCount                            |    852.020 μs |   450.990 μs |   117.1207 μs |    859.200 μs |       83800 B |
| SelectAllRowsCount                      |    591.800 μs |   248.518 μs |    38.4585 μs |    578.250 μs |       83800 B |
| AllRowsSnapshot                         |    894.950 μs |   330.539 μs |    51.1513 μs |    892.650 μs |       91104 B |
| SelectAllRowsSnapshot                   |    859.780 μs |   453.681 μs |   117.8196 μs |    858.100 μs |       91104 B |
| UpdateByPk                              |  3,508.680 μs |   827.962 μs |   215.0191 μs |  3,436.400 μs |      315912 B |
| UpdateDeleteRoundTrip                   |  2,890.225 μs |   674.674 μs |   104.4066 μs |  2,890.850 μs |      346032 B |
| ParameterUpdateDeleteRoundTrip          |  3,281.000 μs |   672.515 μs |   104.0724 μs |  3,279.900 μs |      346032 B |
| DeleteByPk                              |  3,221.840 μs | 1,191.656 μs |   309.4694 μs |  3,131.500 μs |      308480 B |
| ParameterProjection                     |  2,612.525 μs |   284.034 μs |    43.9546 μs |  2,631.100 μs |      315848 B |
| ParameterInsertSingle                   |  3,244.440 μs |   429.345 μs |   111.4997 μs |  3,283.900 μs |      280680 B |
| ParameterInsertRoundTrip                |  4,941.250 μs |   462.726 μs |    71.6074 μs |  4,954.450 μs |      544344 B |
| ParameterInsertNullRoundTrip            |  4,179.250 μs |   805.747 μs |   209.2499 μs |  4,207.450 μs |      355288 B |
| ParameterSelectByNameMatrix             |    973.980 μs |   482.013 μs |   125.1772 μs |    979.800 μs |       80376 B |
| ParameterSelectByIdMatrix               |    592.200 μs |   249.166 μs |    64.7075 μs |    634.600 μs |       55040 B |
| ParameterRoundTripMatrix                |  4,447.200 μs | 1,350.749 μs |   209.0299 μs |  4,544.700 μs |      356216 B |
| ParameterTypeMatrix                     |  2,894.640 μs |   631.656 μs |   164.0391 μs |  2,819.100 μs |      341320 B |
| ParameterDateCurrencyMatrix             |  2,349.050 μs |   469.832 μs |    72.7070 μs |  2,379.450 μs |      239520 B |
| SelectParameterByName                   |    727.670 μs |   314.202 μs |    81.5974 μs |    733.350 μs |       80376 B |
| SelectParameterById                     |    676.480 μs |   486.388 μs |   126.3134 μs |    649.000 μs |       55040 B |
| SelectParameterRoundTripMatrix          |  3,754.550 μs |   378.106 μs |    58.5123 μs |  3,755.300 μs |      356216 B |
| SelectParameterTypeMatrix               |  3,253.530 μs |   540.985 μs |   140.4920 μs |  3,248.550 μs |      341352 B |
| SelectParameterDateCurrencyMatrix       |  2,266.180 μs |   297.047 μs |    77.1423 μs |  2,254.200 μs |      239488 B |
| TypedFieldStorageMatrix                 |  6,645.200 μs |   871.548 μs |   134.8731 μs |  6,626.300 μs |      747008 B |
| TypedFieldFunctionMatrix                |  6,931.875 μs | 1,899.058 μs |   293.8814 μs |  6,945.500 μs |      633104 B |
| TypedFieldCalculationMatrix             |  7,813.850 μs |   954.190 μs |   147.6619 μs |  7,800.900 μs |      677592 B |
| TypedFieldAndFunctionBlend              | 13,402.140 μs | 9,644.475 μs | 2,504.6396 μs | 13,752.600 μs |     1057048 B |
| TypedFieldCompoundPredicateMatrix       |  3,343.775 μs |   917.429 μs |   141.9731 μs |  3,369.400 μs |      393224 B |
| TypedFieldCastCalculationMatrix         | 10,013.740 μs | 3,520.659 μs |   914.3038 μs |  9,585.800 μs |      749856 B |
| CastCalculationMatrix                   |  6,797.300 μs |   708.098 μs |   109.5789 μs |  6,812.200 μs |      749824 B |
| TypedFieldNullComparisonMatrix          |  6,672.325 μs |   518.618 μs |    80.2567 μs |  6,706.300 μs |      743104 B |
| NullComparisonMatrix                    |  6,698.725 μs |   906.729 μs |   140.3173 μs |  6,693.050 μs |      743104 B |
| TypedFieldTextLengthMatrix              |  7,952.125 μs | 1,345.593 μs |   208.2320 μs |  7,999.300 μs |      807144 B |
| TextLengthMatrix                        |  7,888.460 μs | 2,175.592 μs |   564.9943 μs |  7,879.600 μs |      807144 B |
| TypedFieldTextCaseMatrix                |  7,281.240 μs | 2,282.875 μs |   592.8555 μs |  6,933.700 μs |      705992 B |
| TextCaseMatrix                          |  6,156.800 μs |   563.300 μs |    87.1713 μs |  6,178.750 μs |      705992 B |
| TypedFieldPredicateMatrix               |  5,232.380 μs | 1,506.705 μs |   391.2865 μs |  5,111.200 μs |      583336 B |
| StoredProcedureCall                     |    409.930 μs |   289.231 μs |    75.1125 μs |    427.150 μs |       12944 B |
| SequenceNextValue                       |    557.580 μs |   195.797 μs |    50.8479 μs |    562.300 μs |       45224 B |
| SequenceNextValues                      |    544.360 μs |   264.269 μs |    68.6297 μs |    532.500 μs |       45224 B |
| SequenceCurrentValue                    |  1,049.500 μs |   204.709 μs |    53.1623 μs |  1,038.700 μs |       71448 B |
| SequenceInsertRoundTrip                 |  4,263.720 μs |   287.288 μs |    74.6079 μs |  4,256.800 μs |      360504 B |
| SequenceInsertExpression                |  3,485.220 μs |   583.496 μs |   151.5322 μs |  3,421.200 μs |      341952 B |
| SequenceSelectProjection                |    543.160 μs |   182.261 μs |    47.3327 μs |    559.100 μs |       33368 B |
| SequenceExpressionFilter                |  3,110.900 μs |   472.138 μs |   122.6128 μs |  3,094.500 μs |      344584 B |
| SequenceCaseWhereMatrix                 |  2,433.740 μs |   528.800 μs |   137.3277 μs |  2,356.300 μs |      206320 B |
| SequenceTemporalMatrix                  |  2,482.920 μs |   805.504 μs |   209.1869 μs |  2,458.400 μs |      213752 B |
| SequenceJoinAggregate                   |  6,891.025 μs |   889.508 μs |   137.6524 μs |  6,850.200 μs |     1130848 B |
| ExecutionPlan                           |    546.860 μs |   532.271 μs |   138.2291 μs |    579.300 μs |       46104 B |
| ExecutionPlanSelect                     |    485.600 μs |   336.951 μs |    87.5052 μs |    463.500 μs |       46104 B |
| ExecutionPlanJoin                       |  1,072.150 μs |   657.047 μs |   101.6788 μs |  1,102.100 μs |       83344 B |
| ExecutionPlanDml                        |    267.875 μs |   269.236 μs |    41.6646 μs |    279.950 μs |       24232 B |
| DebugTraceSelect                        |    706.075 μs |   211.431 μs |    32.7191 μs |    706.400 μs |       45856 B |
| DebugTraceBatch                         |    661.580 μs |   430.601 μs |   111.8256 μs |    624.700 μs |       75648 B |
| DebugTraceJson                          |     69.510 μs |    81.189 μs |    21.0844 μs |     69.350 μs |       17368 B |
| LastExecutionPlansHistory               |    595.440 μs |   218.782 μs |    56.8170 μs |    584.600 μs |       55200 B |
| ParseStringAggregateWithinGroup         |     11.260 μs |    20.866 μs |     5.4188 μs |     12.200 μs |        1144 B |
| Upsert                                  |  3,270.600 μs |   734.374 μs |   190.7145 μs |  3,235.100 μs |      359232 B |
| MergeInsertThenUpdate                   |      8.620 μs |     9.747 μs |     2.5312 μs |      8.100 μs |             - |
| UpsertInsertThenUpdate                  |  4,997.250 μs |   832.872 μs |   128.8879 μs |  5,040.700 μs |      437048 B |
| StringAggregate                         |    901.140 μs |   237.755 μs |    61.7441 μs |    941.700 μs |       76360 B |
| DateScalar                              |    179.600 μs |   287.743 μs |    44.5285 μs |    196.800 μs |        9816 B |
| ScalarTemporalMatrix                    |  1,276.700 μs |   601.973 μs |   156.3305 μs |  1,206.000 μs |      127464 B |
| MathFunctions                           |  2,462.175 μs |   523.219 μs |    80.9687 μs |  2,457.550 μs |      385728 B |
| MathLogBaseFunction                     |    315.880 μs |   175.924 μs |    45.6868 μs |    297.500 μs |       32256 B |
| MathLog2Function                        |      5.360 μs |     7.150 μs |     1.8569 μs |      5.700 μs |             - |
| MathPiFunction                          |      6.040 μs |    10.649 μs |     2.7655 μs |      5.200 μs |             - |
| MathRandFunction                        |      6.025 μs |     5.126 μs |     0.7932 μs |      6.000 μs |             - |
| MathRemainderFunction                   |    368.300 μs |   248.837 μs |    38.5077 μs |    372.200 μs |       32368 B |
| MathTruncFunction                       |    400.520 μs |   133.616 μs |    34.6996 μs |    412.700 μs |       62280 B |
| MathCotFunction                         |      2.790 μs |     9.212 μs |     2.3923 μs |      1.750 μs |             - |
| MySqlUtilityMathFunctions               |      6.160 μs |     8.421 μs |     2.1870 μs |      6.100 μs |             - |
| GreatestLeastModFunctions               |      4.740 μs |     9.748 μs |     2.5314 μs |      5.800 μs |             - |
| Db2AliasMathFunctions                   |      6.900 μs |    13.527 μs |     3.5128 μs |      6.100 μs |             - |
| FirebirdAliasMathFunctions              |      4.910 μs |    15.409 μs |     4.0016 μs |      6.250 μs |             - |
| MathTranscendentalFunctions             |  1,306.140 μs |   440.770 μs |   114.4666 μs |  1,320.000 μs |      245384 B |
| SqlServerMetadataFunctions              |    332.780 μs |   349.834 μs |    90.8507 μs |    318.200 μs |       25168 B |
| ScopeIdentity                           |    686.975 μs |   415.901 μs |    64.3611 μs |    692.350 μs |       24752 B |
| SqlServerSystemFunctions                |    522.975 μs |   132.168 μs |    20.4531 μs |    520.700 μs |       25080 B |
| SqlServerSpecialFunctions               |    198.225 μs |   117.197 μs |    18.1364 μs |    192.550 μs |       24824 B |
| SqlServerContextFunctions               |    697.730 μs |   324.532 μs |    84.2800 μs |    708.950 μs |       24856 B |
| SqlServerTransactionStateFunctions      |    293.225 μs |   187.117 μs |    28.9566 μs |    304.800 μs |       24896 B |
| SqlServerSessionFunctions               |    225.780 μs |   188.772 μs |    49.0234 μs |    211.500 μs |       24920 B |
| StringBasicFunctions                    |    431.580 μs |   499.929 μs |   129.8300 μs |    364.500 μs |       24784 B |
| StringUtilityFunctions                  |    536.500 μs |   248.028 μs |    38.3825 μs |    532.850 μs |       24864 B |
| StringMetadataFunctions                 |    325.660 μs |   230.868 μs |    59.9558 μs |    324.600 μs |       24840 B |
| StringEscape                            |      4.325 μs |    11.814 μs |     1.8283 μs |      5.100 μs |             - |
| Translate                               |      5.975 μs |    16.804 μs |     2.6005 μs |      6.750 μs |             - |
| FormatMessage                           |      3.980 μs |     9.804 μs |     2.5460 μs |      5.000 μs |             - |
| IsJson                                  |      2.980 μs |     9.045 μs |     2.3488 μs |      2.500 μs |             - |
| Format                                  |      3.475 μs |    10.263 μs |     1.5882 μs |      4.200 μs |             - |
| ParseFamily                             |    197.480 μs |   269.681 μs |    70.0353 μs |    195.200 μs |       24736 B |
| Soundex                                 |    235.880 μs |   128.041 μs |    33.2518 μs |    246.300 μs |       24712 B |
| Compression                             |    215.880 μs |   278.179 μs |    72.2423 μs |    229.800 μs |       24752 B |
| ApproxCountDistinct                     |    389.500 μs |   346.062 μs |    89.8713 μs |    355.500 μs |       24816 B |
| PercentileAggregateFunctions            |      5.000 μs |    16.974 μs |     2.6268 μs |      6.100 μs |             - |
| SqlServerAggregateFunctions             |    218.120 μs |   146.102 μs |    37.9422 μs |    235.500 μs |       24944 B |
| StringAggregateOrdered                  |    868.050 μs |   201.501 μs |    31.1825 μs |    859.850 μs |       76360 B |
| StringAggregateDistinct                 |  1,321.440 μs | 1,243.431 μs |   322.9151 μs |  1,191.400 μs |       88776 B |
| StringAggregateCustomSeparator          |  1,036.700 μs |   496.345 μs |    76.8099 μs |  1,050.150 μs |       76360 B |
| StringAggregateLargeGroup               |    844.600 μs |   197.385 μs |    51.2602 μs |    819.900 μs |       85432 B |
| StringAggregateSummaryMatrix            |  1,571.400 μs |   517.432 μs |   134.3755 μs |  1,533.500 μs |      215120 B |
| StringAggregateGroupCaseMatrix          |  5,648.650 μs | 2,023.853 μs |   313.1935 μs |  5,555.150 μs |      595008 B |
| StringAggregationSummaryMatrix          |  4,222.200 μs |   856.417 μs |   222.4089 μs |  4,212.500 μs |      215120 B |
| StringAggregationGroupCaseMatrix        |  5,779.360 μs | 4,025.211 μs | 1,045.3346 μs |  5,294.500 μs |      596288 B |
| StringAggregationVariants               |  3,388.960 μs | 1,461.657 μs |   379.5876 μs |  3,274.100 μs |      401144 B |
| SequenceNextValue                       |    620.550 μs |   257.042 μs |    39.7775 μs |    625.950 μs |       45224 B |
| ParseJsonExtract                        |     20.800 μs |    22.053 μs |     3.4127 μs |     21.650 μs |         800 B |
| JsonInsertCast                          |    209.175 μs |   216.660 μs |    33.5283 μs |    223.350 μs |       14400 B |
| JsonInsertCastReturnsNull               |    190.025 μs |    76.794 μs |    11.8840 μs |    195.000 μs |       14400 B |
| JsonScalarRead                          |    183.480 μs |   185.936 μs |    48.2869 μs |    181.000 μs |       13920 B |
| JsonPathRead                            |    187.480 μs |   240.404 μs |    62.4321 μs |    180.200 μs |       14576 B |
| JsonMissingPathRead                     |    136.825 μs |   121.855 μs |    18.8572 μs |    137.050 μs |       13816 B |
| JsonMissingPathReturnsNull              |    216.070 μs |   178.415 μs |    46.3337 μs |    230.050 μs |       13816 B |
| JsonQueryRootFragment                   |    231.940 μs |   377.340 μs |    97.9941 μs |    177.300 μs |       15088 B |
| JsonModifyReplace                       |      4.900 μs |    11.568 μs |     3.0042 μs |      3.500 μs |             - |
| JsonTypedFieldMatrix                    |  7,263.020 μs |   524.370 μs |   136.1772 μs |  7,215.600 μs |      658904 B |
| JsonEachFromArray                       |      4.020 μs |    15.873 μs |     4.1221 μs |      1.900 μs |             - |
| JsonEachFromObject                      |      4.125 μs |    13.414 μs |     2.0759 μs |      4.850 μs |             - |
| JsonTreeStructure                       |      4.290 μs |    11.528 μs |     2.9938 μs |      4.150 μs |             - |
| OpenJsonArray                           |      8.075 μs |     4.550 μs |     0.7042 μs |      8.000 μs |             - |
| CreateTableWithFK                       |  2,365.900 μs |   677.633 μs |   175.9793 μs |  2,320.400 μs |      282176 B |
| CreateTableWithFKInsert                 |  1,860.980 μs |   514.392 μs |   133.5860 μs |  1,888.000 μs |      282288 B |
| InsertInTableWithFK                     |  2,414.925 μs |   463.498 μs |    71.7268 μs |  2,439.800 μs |      282288 B |
| DropTable                               |  1,408.820 μs |   621.007 μs |   161.2736 μs |  1,359.200 μs |      159288 B |
| TempTableCreateAndUse                   |  2,522.825 μs |   577.436 μs |    89.3589 μs |  2,506.950 μs |      290208 B |
| TempTableCrossConnectionIsolation       |  1,445.560 μs |   585.799 μs |   152.1301 μs |  1,443.000 μs |      160176 B |
| ResetVolatileData                       |     84.725 μs |   225.490 μs |    34.8948 μs |     72.600 μs |       20576 B |
| ResetAllVolatileData                    |    124.650 μs |    17.614 μs |     2.7258 μs |    124.300 μs |       20608 B |
| ConnectionReopenAfterClose              |     59.975 μs |    90.356 μs |    13.9827 μs |     57.200 μs |       19576 B |
| FluentSchemaBuild                       |      9.060 μs |    35.138 μs |     9.1251 μs |      6.400 μs |         216 B |
| FluentSeed100                           |     35.060 μs |    52.499 μs |    13.6337 μs |     30.100 μs |        8576 B |
| FluentSeed1000                          |    112.750 μs |    62.332 μs |     9.6459 μs |    110.850 μs |       80576 B |
| FluentScenarioCompose                   |     15.390 μs |    37.113 μs |     9.6381 μs |      9.450 μs |        1856 B |
| SchemaSnapshotExport                    |     29.480 μs |    61.746 μs |    16.0353 μs |     26.300 μs |        1960 B |
| SchemaSnapshotToJson                    |     54.800 μs |    51.595 μs |    13.3991 μs |     55.800 μs |       16688 B |
| SchemaSnapshotLoadJson                  |     26.120 μs |    72.313 μs |    18.7796 μs |     13.200 μs |        1024 B |
| SchemaSnapshotApply                     |     40.950 μs |    88.276 μs |    13.6608 μs |     46.200 μs |        1960 B |
| SchemaSnapshotRoundTrip                 |     76.125 μs |   101.537 μs |    15.7129 μs |     69.750 μs |       20912 B |
| SchemaSnapshotCompare                   |    127.910 μs |   249.259 μs |    64.7318 μs |    105.150 μs |       24048 B |
| TemporalCurrentTimestamp                |    174.400 μs |   165.846 μs |    25.6649 μs |    186.300 μs |        9816 B |
| TemporalDateAdd                         |    690.950 μs |   269.723 μs |    41.7399 μs |    674.000 μs |       39288 B |
| TemporalNowWhere                        |    251.820 μs |   190.180 μs |    49.3892 μs |    274.300 μs |       14752 B |
| TemporalNowOrderBy                      |    433.600 μs |   234.296 μs |    60.8460 μs |    407.900 μs |       55936 B |
| TemporalFieldMatrix                     |  4,816.625 μs |   778.530 μs |   120.4784 μs |  4,813.400 μs |      643536 B |
| TemporalComparisonMatrix                |  5,422.280 μs |   435.792 μs |   113.1739 μs |  5,430.800 μs |      611792 B |
| TemporalArithmeticMatrix                |  7,262.750 μs |   406.291 μs |    62.8740 μs |  7,261.600 μs |      706528 B |
| TemporalDateTrunc                       |      7.360 μs |     7.410 μs |     1.9243 μs |      8.100 μs |             - |
| TemporalTimeZoneOffset                  |      5.660 μs |     9.671 μs |     2.5116 μs |      7.000 μs |             - |
| TemporalFromParts                       |      5.450 μs |    16.995 μs |     2.6300 μs |      6.000 μs |             - |
| TemporalEndOfMonth                      |      5.100 μs |    13.733 μs |     3.5665 μs |      5.400 μs |             - |
| TemporalDateDiffBig                     |      6.320 μs |     9.640 μs |     2.5034 μs |      7.500 μs |             - |
| SavepointCreate                         |     97.320 μs |    33.365 μs |     8.6647 μs |     96.900 μs |        3624 B |
| RollbackToSavepoint                     |  2,745.580 μs |   419.095 μs |   108.8375 μs |  2,739.500 μs |      260184 B |
| ReleaseSavepoint                        |      5.760 μs |     8.230 μs |     2.1373 μs |      6.300 μs |             - |
| NestedSavepointFlow                     |  3,806.200 μs |   843.235 μs |   218.9854 μs |  3,715.300 μs |      285896 B |
| TransactionCommit                       |  2,989.450 μs |   422.066 μs |    65.3152 μs |  3,018.600 μs |      231264 B |
| TransactionRollback                     |  2,905.650 μs |   573.931 μs |   149.0481 μs |  2,837.150 μs |      231264 B |
| TransactionalUpdateDeleteCommit         |  3,372.750 μs |   697.806 μs |   107.9862 μs |  3,369.100 μs |      349504 B |
| ParameterTransactionCommit              |  4,328.030 μs |   445.958 μs |   115.8140 μs |  4,247.350 μs |      545704 B |
| ParameterTransactionRollback            |  3,014.350 μs |   272.507 μs |    42.1707 μs |  3,014.000 μs |      317376 B |
| TempTableRollback                       |  1,402.700 μs |   399.805 μs |    61.8702 μs |  1,397.950 μs |      149856 B |
