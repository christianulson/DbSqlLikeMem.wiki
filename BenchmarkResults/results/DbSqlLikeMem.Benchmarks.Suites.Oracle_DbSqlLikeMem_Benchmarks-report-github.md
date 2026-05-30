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
| Method                                  | Mean [μs]     | Error [μs]     | StdDev [μs]    | Median [μs]   | Gen0      | Gen1      | Gen2      | Allocated [B] |
|---------------------------------------- |--------------:|---------------:|---------------:|--------------:|----------:|----------:|----------:|--------------:|
| CteSimple                               |    808.875 μs |     436.235 μs |     67.5078 μs |    834.350 μs |         - |         - |         - |       60264 B |
| SelectCteSimple                         |    653.630 μs |     359.658 μs |     93.4021 μs |    671.750 μs |         - |         - |         - |       60264 B |
| WindowRowNumber                         |    707.260 μs |     514.566 μs |    133.6312 μs |    660.100 μs |         - |         - |         - |       67720 B |
| WindowLag                               |    770.100 μs |     367.051 μs |     56.8016 μs |    786.650 μs |         - |         - |         - |       72992 B |
| SelectExistsPredicate                   |  1,169.760 μs |     396.763 μs |    103.0381 μs |  1,190.500 μs |         - |         - |         - |      142320 B |
| SelectNotExistsPredicate                |  1,073.860 μs |     352.276 μs |     91.4849 μs |  1,039.400 μs |         - |         - |         - |      138896 B |
| SelectLeftJoinAntiJoin                  |  1,183.025 μs |     645.767 μs |     99.9331 μs |  1,168.850 μs |         - |         - |         - |      215368 B |
| SelectCorrelatedCount                   |  1,920.600 μs |     670.682 μs |    174.1741 μs |  1,910.000 μs |         - |         - |         - |      200848 B |
| SelectScalarCaseMatrix                  |  2,388.850 μs |     294.131 μs |     45.5171 μs |  2,369.650 μs |         - |         - |         - |      348952 B |
| GroupByHaving                           |  1,480.675 μs |     289.147 μs |     44.7458 μs |  1,497.300 μs |         - |         - |         - |      200728 B |
| SelectGroupByHaving                     |  1,660.480 μs |     425.690 μs |    110.5503 μs |  1,648.100 μs |         - |         - |         - |      200728 B |
| UnionAllProjection                      |  1,133.260 μs |     643.729 μs |    167.1745 μs |  1,100.900 μs |         - |         - |         - |       97960 B |
| SelectUnionAllProjection                |  1,083.650 μs |     449.670 μs |     69.5869 μs |  1,082.250 μs |         - |         - |         - |       97960 B |
| UnionDistinctProjection                 |  1,123.800 μs |     234.433 μs |     36.2788 μs |  1,118.150 μs |         - |         - |         - |      110584 B |
| SelectUnionDistinctProjection           |    991.975 μs |     228.833 μs |     35.4121 μs |    997.450 μs |         - |         - |         - |      110584 B |
| DistinctProjection                      |    549.650 μs |     880.606 μs |    228.6907 μs |    441.650 μs |         - |         - |         - |       56472 B |
| SelectDistinctProjection                |    571.230 μs |     367.263 μs |     95.3772 μs |    529.950 μs |         - |         - |         - |       56472 B |
| MultiJoinAggregate                      |  1,365.760 μs |     387.926 μs |    100.7431 μs |  1,371.400 μs |         - |         - |         - |      272728 B |
| SelectMultiJoinAggregate                |  1,822.700 μs |     827.287 μs |    128.0236 μs |  1,798.350 μs |         - |         - |         - |      272728 B |
| SelectScalarSubquery                    |    874.210 μs |     256.963 μs |     66.7325 μs |    861.750 μs |         - |         - |         - |       70976 B |
| SelectInSubquery                        |    975.000 μs |     337.078 μs |     87.5380 μs |    980.900 μs |         - |         - |         - |      122880 B |
| SelectNotInSubquery                     |    973.540 μs |     749.809 μs |    194.7230 μs |    922.600 μs |         - |         - |         - |      125784 B |
| SelectBetweenLikeOrderByMatrix          |    795.850 μs |     220.354 μs |     34.1001 μs |    781.250 μs |         - |         - |         - |       81456 B |
| CrossApplyProjection                    |  1,437.425 μs |     250.544 μs |     38.7719 μs |  1,429.650 μs |         - |         - |         - |      351720 B |
| SelectCrossApplyProjection              |  1,608.275 μs |     295.441 μs |     45.7199 μs |  1,608.050 μs |         - |         - |         - |      351720 B |
| OuterApplyProjection                    |  1,856.375 μs |     835.072 μs |    129.2283 μs |  1,809.900 μs |         - |         - |         - |      298176 B |
| SelectOuterApplyProjection              |  1,780.675 μs |     685.839 μs |    106.1343 μs |  1,801.300 μs |         - |         - |         - |      298176 B |
| PagedNameProjection                     |    638.600 μs |      44.134 μs |      6.8298 μs |    637.550 μs |         - |         - |         - |       69512 B |
| SelectPagedNameProjection               |    565.830 μs |     149.296 μs |     38.7718 μs |    588.450 μs |         - |         - |         - |       69512 B |
| ParseSimpleSelect                       |      6.840 μs |      20.375 μs |      5.2913 μs |      4.500 μs |         - |         - |         - |         360 B |
| ParseComplexJoin                        |     12.840 μs |      22.409 μs |      5.8196 μs |     12.900 μs |         - |         - |         - |        2184 B |
| ParseInsertReturning                    |     12.220 μs |      28.803 μs |      7.4801 μs |      8.200 μs |         - |         - |         - |        1040 B |
| ParseOnConflictDoUpdate                 |     12.600 μs |      25.258 μs |      6.5593 μs |      9.900 μs |         - |         - |         - |        1616 B |
| ParseAutoDialectTopLimitFetch           |     11.440 μs |      19.459 μs |      5.0535 μs |     10.500 μs |         - |         - |         - |         648 B |
| PivotCount                              |    655.825 μs |     173.118 μs |     26.7902 μs |    664.600 μs |         - |         - |         - |       57424 B |
| SelectPivotCount                        |    610.640 μs |     138.236 μs |     35.8993 μs |    624.800 μs |         - |         - |         - |       57424 B |
| ReturningInsert                         |  2,835.700 μs |   1,686.399 μs |    437.9524 μs |  2,678.200 μs |         - |         - |         - |      305432 B |
| BatchReturningInsert                    |  2,669.325 μs |     969.084 μs |    149.9668 μs |  2,647.400 μs |         - |         - |         - |      305432 B |
| ReturningUpdate                         |  2,628.860 μs |     679.002 μs |    176.3346 μs |  2,551.500 μs |         - |         - |         - |      352152 B |
| MergeBasic                              |  3,017.600 μs |     245.718 μs |     63.8123 μs |  3,000.400 μs |         - |         - |         - |      397856 B |
| RelationalComposite                     | 16,117.850 μs |   3,803.842 μs |    588.6487 μs | 15,976.900 μs |         - |         - |         - |     2870256 B |
| SelectRelationalComposite               | 24,725.430 μs |  12,462.850 μs |  3,236.5626 μs | 25,465.250 μs |         - |         - |         - |     2870256 B |
| SelectApplyProjection                   |  3,640.975 μs |     497.848 μs |     77.0425 μs |  3,631.100 μs |         - |         - |         - |      612696 B |
| SelectWindowFunctions                   |  2,610.260 μs |   1,644.604 μs |    427.0984 μs |  2,517.500 μs |         - |         - |         - |      212784 B |
| SelectScalarSubqueryCaseMatrix          |  2,141.625 μs |     212.407 μs |     32.8702 μs |  2,144.700 μs |         - |         - |         - |      348952 B |
| SelectRangeAndPivot                     |  3,658.680 μs |   1,142.631 μs |    296.7375 μs |  3,491.600 μs |         - |         - |         - |      597312 B |
| InListPredicate                         |    800.940 μs |     348.376 μs |     90.4721 μs |    777.900 μs |         - |         - |         - |       68344 B |
| BetweenPredicate                        |    614.750 μs |     234.035 μs |     36.2172 μs |    608.250 μs |         - |         - |         - |       62264 B |
| LikePredicate                           |    706.480 μs |     137.035 μs |     35.5877 μs |    708.700 μs |         - |         - |         - |       69632 B |
| NotLikePredicate                        |    857.325 μs |     139.312 μs |     21.5587 μs |    859.550 μs |         - |         - |         - |       71776 B |
| NotEqualPredicate                       |    974.370 μs |     533.500 μs |    138.5482 μs |    941.250 μs |         - |         - |         - |       71136 B |
| EqualPredicate                          |    725.175 μs |     225.501 μs |     34.8965 μs |    733.450 μs |         - |         - |         - |       70360 B |
| GreaterThanPredicate                    |    893.280 μs |     346.212 μs |     89.9102 μs |    893.800 μs |         - |         - |         - |       62472 B |
| LessThanPredicate                       |    819.810 μs |     581.873 μs |    151.1104 μs |    771.050 μs |         - |         - |         - |       62472 B |
| GreaterThanOrEqualPredicate             |    647.125 μs |     343.766 μs |     53.1981 μs |    624.950 μs |         - |         - |         - |       62704 B |
| LessThanOrEqualPredicate                |    612.830 μs |     247.034 μs |     64.1540 μs |    613.150 μs |         - |         - |         - |       62704 B |
| NotInSubqueryNull                       | 51,820.425 μs | 541,517.968 μs | 83,800.5048 μs | 14,044.200 μs | 5000.0000 | 5000.0000 | 2000.0000 | 12683864752 B |
| SelectInListPredicate                   |    702.750 μs |     176.957 μs |     27.3842 μs |    693.700 μs |         - |         - |         - |       68344 B |
| SelectBetweenPredicate                  |    603.600 μs |     379.896 μs |     98.6578 μs |    593.800 μs |         - |         - |         - |       62264 B |
| SelectLikePredicate                     |    763.340 μs |     665.833 μs |    172.9148 μs |    660.300 μs |         - |         - |         - |       69632 B |
| SelectNotLikePredicate                  |    731.320 μs |     380.753 μs |     98.8803 μs |    733.500 μs |         - |         - |         - |       71776 B |
| SelectNotEqualPredicate                 |    862.080 μs |     225.689 μs |     58.6106 μs |    860.500 μs |         - |         - |         - |       71136 B |
| SelectEqualPredicate                    |    542.375 μs |     146.414 μs |     22.6577 μs |    538.600 μs |         - |         - |         - |       70360 B |
| SelectGreaterThanPredicate              |    635.730 μs |     251.073 μs |     65.2027 μs |    654.950 μs |         - |         - |         - |       62472 B |
| SelectLessThanPredicate                 |    739.120 μs |     239.546 μs |     62.2092 μs |    750.000 μs |         - |         - |         - |       62472 B |
| SelectGreaterThanOrEqualPredicate       |    566.860 μs |     138.130 μs |     35.8720 μs |    562.100 μs |         - |         - |         - |       62704 B |
| SelectLessThanOrEqualPredicate          |    640.525 μs |     133.442 μs |     20.6503 μs |    642.400 μs |         - |         - |         - |       62704 B |
| SelectNotInSubqueryNull                 | 54,456.000 μs | 527,154.356 μs | 81,577.7200 μs | 20,550.650 μs | 4000.0000 | 4000.0000 | 2000.0000 | 12683863704 B |
| SelectBetweenLikeOrderBy                |    764.560 μs |     247.656 μs |     64.3154 μs |    746.700 μs |         - |         - |         - |       81456 B |
| CteMaterializedHint                     |      5.300 μs |      11.484 μs |      2.9824 μs |      5.900 μs |         - |         - |         - |             - |
| SelectCteMaterializedHint               |      4.525 μs |      14.777 μs |      2.2867 μs |      5.600 μs |         - |         - |         - |             - |
| DistinctOnProjection                    |      6.080 μs |       7.870 μs |      2.0438 μs |      6.700 μs |         - |         - |         - |             - |
| SelectDistinctOnProjection              |      6.610 μs |      12.553 μs |      3.2601 μs |      6.850 μs |         - |         - |         - |             - |
| OrderByNameMatrix                       |    546.520 μs |     201.315 μs |     52.2809 μs |    543.200 μs |         - |         - |         - |       65496 B |
| SelectOrderByName                       |    670.280 μs |     426.801 μs |    110.8389 μs |    683.600 μs |         - |         - |         - |       65496 B |
| SelectOrderByNameMatrix                 |    625.920 μs |     252.341 μs |     65.5321 μs |    656.800 μs |         - |         - |         - |       65496 B |
| OrderByOrdinalMatrix                    |    707.860 μs |     410.516 μs |    106.6097 μs |    666.800 μs |         - |         - |         - |       72360 B |
| SelectOrderByOrdinal                    |    793.800 μs |     339.577 μs |     88.1871 μs |    833.200 μs |         - |         - |         - |       72360 B |
| SelectOrderByOrdinalMatrix              |    838.925 μs |     544.132 μs |     84.2051 μs |    858.800 μs |         - |         - |         - |       72360 B |
| OrderByNameDescendingMatrix             |  1,018.175 μs |     720.847 μs |    111.5519 μs |  1,030.050 μs |         - |         - |         - |       66048 B |
| SelectOrderByNameDescending             |    696.920 μs |     580.831 μs |    150.8401 μs |    644.200 μs |         - |         - |         - |       66048 B |
| SelectOrderByNameDescendingMatrix       |    769.850 μs |     155.531 μs |     24.0686 μs |    761.950 μs |         - |         - |         - |       66048 B |
| NamePaginationMatrix                    |  1,026.625 μs |     400.122 μs |     61.9194 μs |  1,011.650 μs |         - |         - |         - |       99664 B |
| SelectNamePaginationMatrix              |  1,151.480 μs |     285.988 μs |     74.2701 μs |  1,128.900 μs |         - |         - |         - |       99664 B |
| GroupByNameInitialMatrix                |  3,619.225 μs |     280.432 μs |     43.3971 μs |  3,620.950 μs |         - |         - |         - |      316336 B |
| SelectGroupByNameInitialMatrix          |  3,777.180 μs |   1,529.948 μs |    397.3227 μs |  3,580.200 μs |         - |         - |         - |      316320 B |
| GroupByNameHavingMatrix                 |  1,086.380 μs |     470.669 μs |    122.2311 μs |  1,089.300 μs |         - |         - |         - |       99408 B |
| SelectGroupByNameHaving                 |  1,157.500 μs |     588.616 μs |    152.8616 μs |  1,094.700 μs |         - |         - |         - |       99408 B |
| SelectGroupByNameHavingMatrix           |  1,173.460 μs |     991.535 μs |    257.4986 μs |  1,189.200 μs |         - |         - |         - |       99408 B |
| GroupByOrdinalMatrix                    |      7.640 μs |       3.319 μs |      0.8620 μs |      7.900 μs |         - |         - |         - |             - |
| SelectGroupByOrdinal                    |      6.440 μs |       2.889 μs |      0.7503 μs |      6.600 μs |         - |         - |         - |             - |
| SelectGroupByOrdinalMatrix              |      6.750 μs |      14.866 μs |      3.8607 μs |      8.150 μs |         - |         - |         - |             - |
| DistinctOrderByOrdinalMatrix            |    701.360 μs |     670.110 μs |    174.0253 μs |    658.000 μs |         - |         - |         - |       73760 B |
| SelectDistinctOrderByOrdinal            |    882.060 μs |     388.128 μs |    100.7957 μs |    839.600 μs |         - |         - |         - |       73760 B |
| SelectDistinctOrderByOrdinalMatrix      |    942.225 μs |     485.647 μs |     75.1544 μs |    941.650 μs |         - |         - |         - |       73760 B |
| DistinctLikeOrderByOrdinalMatrix        |  1,074.740 μs |     614.167 μs |    159.4972 μs |  1,079.800 μs |         - |         - |         - |       86640 B |
| SelectDistinctLikeOrderByOrdinal        |  1,094.280 μs |     676.266 μs |    175.6242 μs |  1,029.500 μs |         - |         - |         - |       86640 B |
| SelectDistinctLikeOrderByOrdinalMatrix  |    825.360 μs |     274.788 μs |     71.3616 μs |    851.600 μs |         - |         - |         - |       86640 B |
| JoinTypedExpressionMatrix               |  3,673.175 μs |     289.995 μs |     44.8771 μs |  3,682.800 μs |         - |         - |         - |      518632 B |
| JoinNullAggregateMatrix                 |  3,350.950 μs |     394.151 μs |     60.9952 μs |  3,350.900 μs |         - |         - |         - |      524520 B |
| JoinCastNullMatrix                      |  3,954.850 μs |     205.538 μs |     31.8072 μs |  3,948.950 μs |         - |         - |         - |      654792 B |
| JoinCastTextComparisonMatrix            |  3,492.600 μs |     519.527 μs |     80.3973 μs |  3,492.100 μs |         - |         - |         - |      524760 B |
| JoinHavingCastMatrix                    |  5,244.050 μs |     820.351 μs |    126.9503 μs |  5,197.050 μs |         - |         - |         - |      761512 B |
| JoinLengthNumericMatrix                 |  3,628.975 μs |     661.029 μs |    102.2949 μs |  3,600.650 μs |         - |         - |         - |      473376 B |
| JoinTextCaseLengthMatrix                |  2,259.700 μs |     682.932 μs |    105.6845 μs |  2,299.700 μs |         - |         - |         - |      520568 B |
| JoinDistinctCaseMatrix                  |  2,112.975 μs |     150.099 μs |     23.2281 μs |  2,109.150 μs |         - |         - |         - |      408224 B |
| JoinDistinctHavingMatrix                |  3,923.680 μs |   1,670.840 μs |    433.9117 μs |  3,670.300 μs |         - |         - |         - |      743832 B |
| SelectJoinTypedExpressionMatrix         |  3,709.400 μs |     932.746 μs |    144.3434 μs |  3,704.100 μs |         - |         - |         - |      518632 B |
| SelectJoinNullAggregateMatrix           |  3,682.875 μs |     734.423 μs |    113.6527 μs |  3,701.350 μs |         - |         - |         - |      524520 B |
| SelectJoinCastNullMatrix                |  7,065.300 μs |   6,432.863 μs |  1,670.5940 μs |  6,077.100 μs |         - |         - |         - |      654792 B |
| SelectJoinCastTextComparisonMatrix      |  3,475.525 μs |   1,020.387 μs |    157.9060 μs |  3,444.200 μs |         - |         - |         - |      524760 B |
| SelectJoinHavingCastMatrix              |  5,656.600 μs |     851.083 μs |    131.7060 μs |  5,601.600 μs |         - |         - |         - |      761512 B |
| SelectJoinLengthNumericMatrix           |  4,042.030 μs |     973.963 μs |    252.9350 μs |  4,053.450 μs |         - |         - |         - |      473376 B |
| SelectJoinTextCaseLengthMatrix          |  3,651.600 μs |   1,167.284 μs |    303.1398 μs |  3,530.200 μs |         - |         - |         - |      520568 B |
| SelectJoinDistinctCaseMatrix            |  2,082.450 μs |     256.822 μs |     39.7435 μs |  2,067.750 μs |         - |         - |         - |      408224 B |
| SelectJoinDistinctHavingMatrix          |  3,841.625 μs |     365.218 μs |     56.5179 μs |  3,821.550 μs |         - |         - |         - |      743832 B |
| SelectJoinTemporalMatrix                |  2,864.000 μs |     281.163 μs |     43.5103 μs |  2,878.500 μs |         - |         - |         - |      474176 B |
| SelectJoinWindowMatrix                  |  2,188.050 μs |     189.227 μs |     29.2830 μs |  2,188.550 μs |         - |         - |         - |      318400 B |
| SelectJoinWindowTemporalMatrix          |  2,288.875 μs |     542.474 μs |     83.9485 μs |  2,278.700 μs |         - |         - |         - |      373464 B |
| SelectJoinWindowAggregateTemporalMatrix |  4,629.025 μs |   2,633.791 μs |    407.5821 μs |  4,821.000 μs |         - |         - |         - |      482688 B |
| StringSplitProjection                   |      7.120 μs |       4.957 μs |      1.2872 μs |      7.500 μs |         - |         - |         - |             - |
| SelectStringSplitFunction               |      6.980 μs |       9.928 μs |      2.5782 μs |      7.400 μs |         - |         - |         - |             - |
| ForJsonPathProjection                   |      7.170 μs |       4.616 μs |      1.1987 μs |      7.750 μs |         - |         - |         - |             - |
| SelectForJsonPath                       |      5.025 μs |      17.059 μs |      2.6399 μs |      5.950 μs |         - |         - |         - |             - |
| JoinWindowTemporalMatrix                |  2,499.550 μs |     512.930 μs |     79.3765 μs |  2,498.950 μs |         - |         - |         - |      373464 B |
| JoinTemporalMatrix                      |  3,765.150 μs |     819.393 μs |    126.8019 μs |  3,788.900 μs |         - |         - |         - |      474176 B |
| JoinWindowMatrix                        |  1,884.640 μs |     646.311 μs |    167.8450 μs |  1,909.600 μs |         - |         - |         - |      318400 B |
| JoinWindowAggregateTemporalMatrix       |  3,942.125 μs |     466.798 μs |     72.2374 μs |  3,950.300 μs |         - |         - |         - |      482688 B |
| ApplyTemporalComposite                  |  7,426.700 μs |   1,083.515 μs |    167.6752 μs |  7,458.050 μs |         - |         - |         - |     1352368 B |
| SelectApplyTemporalComposite            | 15,401.690 μs |   7,214.913 μs |  1,873.6900 μs | 15,384.550 μs |         - |         - |         - |     1352368 B |
| ApplyWindowTemporalComposite            |  9,722.720 μs |   5,887.343 μs |  1,528.9243 μs |  9,793.000 μs |         - |         - |         - |     1312760 B |
| SelectApplyWindowTemporalComposite      |  5,810.250 μs |   1,157.368 μs |    179.1039 μs |  5,786.900 μs |         - |         - |         - |     1312760 B |
| PartitionPruningSelect                  |    966.960 μs |     509.994 μs |    132.4437 μs |    907.600 μs |         - |         - |         - |       89424 B |
| SelectPartitionPruning                  |  1,026.850 μs |     601.535 μs |     93.0882 μs |  1,047.900 μs |         - |         - |         - |       89424 B |
| WindowLead                              |  1,037.300 μs |     212.005 μs |     55.0569 μs |  1,050.000 μs |         - |         - |         - |       73032 B |
| WindowRankDenseRank                     |  1,670.450 μs |     416.106 μs |     64.3929 μs |  1,652.700 μs |         - |         - |         - |      195600 B |
| WindowFirstLastValue                    |  1,388.800 μs |     273.716 μs |     42.3579 μs |  1,385.950 μs |         - |         - |         - |      133384 B |
| WindowNtile                             |  1,119.250 μs |     518.563 μs |    134.6691 μs |  1,044.950 μs |         - |         - |         - |      106376 B |
| WindowPercentRankCumeDist               |  2,059.980 μs |     633.699 μs |    164.5695 μs |  2,041.600 μs |         - |         - |         - |      160608 B |
| WindowNthValue                          |    997.875 μs |     219.760 μs |     34.0081 μs |  1,001.550 μs |         - |         - |         - |      108088 B |
| SelectWindowRankDenseRank               |  1,924.875 μs |     650.276 μs |    100.6309 μs |  1,953.300 μs |         - |         - |         - |      195600 B |
| SelectWindowFirstLastValue              |  1,768.840 μs |     638.524 μs |    165.8227 μs |  1,746.600 μs |         - |         - |         - |      133384 B |
| SelectWindowNtile                       |  1,004.925 μs |     395.948 μs |     61.2734 μs |    992.750 μs |         - |         - |         - |      106376 B |
| SelectWindowPercentRankCumeDist         |  1,450.675 μs |     498.157 μs |     77.0904 μs |  1,472.500 μs |         - |         - |         - |      160608 B |
| SelectWindowNthValue                    |    791.450 μs |     296.481 μs |     45.8808 μs |    803.700 μs |         - |         - |         - |      108088 B |
| InsertBatch10                           |  3,558.125 μs |     502.748 μs |     77.8009 μs |  3,561.650 μs |         - |         - |         - |      541912 B |
| BatchInsert10                           |  2,443.620 μs |   2,419.196 μs |    628.2574 μs |  2,076.100 μs |         - |         - |         - |      323552 B |
| BatchInsert100                          |  5,797.575 μs |   2,634.867 μs |    407.7486 μs |  5,728.600 μs |         - |         - |         - |      934096 B |
| BatchMixedReadWrite                     |  2,776.550 μs |     863.812 μs |    133.6759 μs |  2,722.000 μs |         - |         - |         - |      355664 B |
| BatchScalar                             |  4,247.520 μs |   1,903.894 μs |    494.4351 μs |  4,023.900 μs |         - |         - |         - |      341520 B |
| BatchNonQuery                           |  3,446.925 μs |     828.958 μs |    128.2822 μs |  3,459.550 μs |         - |         - |         - |      334840 B |
| BatchReaderMultiResult                  |  3,289.400 μs |   1,908.123 μs |    295.2841 μs |  3,335.250 μs |         - |         - |         - |      339256 B |
| BatchTransactionControl                 |  4,495.300 μs |   3,167.335 μs |    822.5468 μs |  4,463.900 μs |         - |         - |         - |      273616 B |
| ParseMultiStatementBatch                |     23.875 μs |      36.605 μs |      5.6647 μs |     23.800 μs |         - |         - |         - |        2488 B |
| RowCountInBatch                         |  2,704.525 μs |   1,189.781 μs |    184.1199 μs |  2,667.000 μs |         - |         - |         - |      284400 B |
| BatchRowCountInBatch                    |  2,994.775 μs |     645.820 μs |     99.9414 μs |  2,985.700 μs |         - |         - |         - |      293560 B |
| RowCountAfterInsert                     |  2,715.700 μs |   1,058.681 μs |    163.8320 μs |  2,642.750 μs |         - |         - |         - |      247912 B |
| RowCountAfterUpdate                     |  3,319.325 μs |   1,750.888 μs |    270.9518 μs |  3,237.900 μs |         - |         - |         - |      297360 B |
| RowCountAfterSelect                     |    628.875 μs |      26.198 μs |      4.0541 μs |    627.450 μs |         - |         - |         - |       43032 B |
| ConnectionOpen                          |     98.440 μs |     120.317 μs |     31.2458 μs |    101.700 μs |         - |         - |         - |       17384 B |
| CreateSchema                            |  1,591.775 μs |      72.134 μs |     11.1628 μs |  1,591.150 μs |         - |         - |         - |      188424 B |
| CreateTable                             |    845.370 μs |     391.159 μs |    101.5828 μs |    791.050 μs |         - |         - |         - |      188424 B |
| InsertSingle                            |  1,764.175 μs |     830.370 μs |    128.5007 μs |  1,735.600 μs |         - |         - |         - |      305424 B |
| InsertCustomStartId                     |  2,237.360 μs |     521.251 μs |    135.3673 μs |  2,225.500 μs |         - |         - |         - |      408968 B |
| InsertDefaultColumns                    |  2,554.450 μs |   1,154.949 μs |    178.7296 μs |  2,502.200 μs |         - |         - |         - |      331792 B |
| InsertNullableColumns                   |  2,013.550 μs |     754.038 μs |    116.6882 μs |  2,030.950 μs |         - |         - |         - |      168112 B |
| InsertNotNullWithoutDefault             |  1,474.790 μs |   1,999.413 μs |    519.2413 μs |  1,289.350 μs |         - |         - |         - |       89480 B |
| CheckConstraintsValidInsert             |  3,321.400 μs |     480.932 μs |    124.8965 μs |  3,301.400 μs |         - |         - |         - |      231648 B |
| CheckConstraintsInvalidInsert           |  2,368.575 μs |   1,479.247 μs |    228.9150 μs |  2,328.150 μs |         - |         - |         - |      153928 B |
| CheckConstraintsInvalidUpdate           |  3,405.825 μs |     583.098 μs |     90.2350 μs |  3,407.800 μs |         - |         - |         - |      251632 B |
| InsertBatch100                          | 20,563.725 μs |   4,499.148 μs |    696.2482 μs | 20,525.100 μs |         - |         - |         - |     2920024 B |
| InsertBatch100Parallel                  | 20,870.475 μs |   3,849.540 μs |    595.7206 μs | 20,748.600 μs |         - |         - |         - |     4796264 B |
| SelectByPk                              |    532.400 μs |     215.622 μs |     33.3677 μs |    533.150 μs |         - |         - |         - |       46424 B |
| SelectJoin                              |    773.430 μs |     392.075 μs |    101.8207 μs |    759.050 μs |         - |         - |         - |      102160 B |
| SelectJoinCount                         |    944.800 μs |     781.750 μs |    120.9767 μs |    966.750 μs |         - |         - |         - |      102160 B |
| AllRowsCount                            |  1,149.160 μs |     475.557 μs |    123.5006 μs |  1,124.100 μs |         - |         - |         - |       82016 B |
| SelectAllRowsCount                      |  1,068.940 μs |     792.785 μs |    205.8838 μs |  1,028.800 μs |         - |         - |         - |       82016 B |
| AllRowsSnapshot                         |    854.800 μs |     297.352 μs |     77.2213 μs |    865.700 μs |         - |         - |         - |       90472 B |
| SelectAllRowsSnapshot                   |    803.850 μs |     368.179 μs |     56.9760 μs |    818.900 μs |         - |         - |         - |       90472 B |
| UpdateByPk                              |  2,870.040 μs |     685.152 μs |    177.9319 μs |  2,876.800 μs |         - |         - |         - |      352160 B |
| UpdateDeleteRoundTrip                   |  3,104.125 μs |   1,984.499 μs |    307.1035 μs |  2,971.800 μs |         - |         - |         - |      395840 B |
| ParameterUpdateDeleteRoundTrip          |  2,761.375 μs |     693.116 μs |    107.2604 μs |  2,756.850 μs |         - |         - |         - |      386040 B |
| DeleteByPk                              |  4,343.740 μs |   3,355.056 μs |    871.2975 μs |  4,566.200 μs |         - |         - |         - |      346184 B |
| ParameterProjection                     |  2,513.825 μs |   1,409.369 μs |    218.1014 μs |  2,439.900 μs |         - |         - |         - |      354792 B |
| ParameterInsertSingle                   |  3,089.180 μs |     293.942 μs |     76.3357 μs |  3,054.300 μs |         - |         - |         - |      322128 B |
| ParameterInsertRoundTrip                |  5,311.575 μs |   1,040.619 μs |    161.0370 μs |  5,289.400 μs |         - |         - |         - |      585192 B |
| ParameterInsertNullRoundTrip            |  4,216.425 μs |     686.112 μs |    106.1767 μs |  4,239.200 μs |         - |         - |         - |      398368 B |
| ParameterSelectByNameMatrix             |    592.140 μs |     253.116 μs |     65.7334 μs |    606.800 μs |         - |         - |         - |       69264 B |
| ParameterSelectByIdMatrix               |    439.850 μs |     340.005 μs |     52.6162 μs |    449.300 μs |         - |         - |         - |       54088 B |
| ParameterRoundTripMatrix                |  3,301.680 μs |     398.064 μs |    103.3759 μs |  3,350.900 μs |         - |         - |         - |      403520 B |
| ParameterTypeMatrix                     |  2,751.540 μs |     398.230 μs |    103.4190 μs |  2,778.800 μs |         - |         - |         - |      380544 B |
| ParameterDateCurrencyMatrix             |  2,445.300 μs |   1,484.247 μs |    229.6889 μs |  2,440.200 μs |         - |         - |         - |      270808 B |
| SelectParameterByName                   |    648.700 μs |     178.389 μs |     27.6059 μs |    653.150 μs |         - |         - |         - |       69264 B |
| SelectParameterById                     |    636.200 μs |     219.204 μs |     33.9220 μs |    641.150 μs |         - |         - |         - |       54088 B |
| SelectParameterRoundTripMatrix          |  3,938.250 μs |   1,112.328 μs |    172.1340 μs |  3,887.400 μs |         - |         - |         - |      398600 B |
| SelectParameterTypeMatrix               |  2,896.775 μs |     919.634 μs |    142.3144 μs |  2,871.400 μs |         - |         - |         - |      380544 B |
| SelectParameterDateCurrencyMatrix       |  1,684.600 μs |     162.778 μs |     42.2730 μs |  1,676.900 μs |         - |         - |         - |      270808 B |
| TypedFieldStorageMatrix                 |  7,063.540 μs |   2,190.931 μs |    568.9778 μs |  6,812.100 μs |         - |         - |         - |      793544 B |
| TypedFieldFunctionMatrix                |  6,362.000 μs |   1,134.473 μs |    294.6190 μs |  6,388.500 μs |         - |         - |         - |      650312 B |
| TypedFieldCalculationMatrix             |  8,278.010 μs |   4,552.335 μs |  1,182.2269 μs |  7,652.150 μs |         - |         - |         - |      678528 B |
| TypedFieldAndFunctionBlend              |  7,419.500 μs |   1,200.082 μs |    185.7141 μs |  7,409.700 μs |         - |         - |         - |     1075272 B |
| TypedFieldCompoundPredicateMatrix       |  3,389.375 μs |     636.427 μs |     98.4878 μs |  3,393.050 μs |         - |         - |         - |      421944 B |
| TypedFieldCastCalculationMatrix         |  6,934.340 μs |   1,828.275 μs |    474.7973 μs |  6,838.600 μs |         - |         - |         - |      774432 B |
| CastCalculationMatrix                   |  7,248.625 μs |   1,015.204 μs |    157.1039 μs |  7,226.500 μs |         - |         - |         - |      780224 B |
| TypedFieldNullComparisonMatrix          |  4,839.150 μs |     520.491 μs |     80.5465 μs |  4,840.450 μs |         - |         - |         - |      705704 B |
| NullComparisonMatrix                    |  5,923.700 μs |     830.642 μs |    128.5428 μs |  5,880.500 μs |         - |         - |         - |      705704 B |
| TypedFieldTextLengthMatrix              |  8,115.800 μs |   1,162.922 μs |    179.9635 μs |  8,177.700 μs |         - |         - |         - |      809952 B |
| TextLengthMatrix                        | 10,322.330 μs |   4,042.214 μs |  1,049.7501 μs | 10,071.550 μs |         - |         - |         - |      804192 B |
| TypedFieldTextCaseMatrix                |  8,944.420 μs |   5,219.401 μs |  1,355.4620 μs |  9,876.200 μs |         - |         - |         - |      707840 B |
| TextCaseMatrix                          |  6,632.625 μs |     785.586 μs |    121.5703 μs |  6,625.850 μs |         - |         - |         - |      707808 B |
| TypedFieldPredicateMatrix               |  8,133.680 μs |   5,757.982 μs |  1,495.3297 μs |  7,777.200 μs |         - |         - |         - |      582448 B |
| StoredProcedureCall                     |    481.320 μs |     200.523 μs |     52.0752 μs |    490.500 μs |         - |         - |         - |       12944 B |
| SequenceNextValue                       |    551.200 μs |     348.608 μs |     53.9474 μs |    576.050 μs |         - |         - |         - |       53736 B |
| SequenceNextValues                      |    648.525 μs |     301.612 μs |     46.6747 μs |    629.850 μs |         - |         - |         - |       53736 B |
| SequenceCurrentValue                    |    933.350 μs |     657.342 μs |    101.7244 μs |    922.750 μs |         - |         - |         - |       84544 B |
| SequenceInsertRoundTrip                 |  3,687.410 μs |     237.134 μs |     61.5829 μs |  3,686.950 μs |         - |         - |         - |      401280 B |
| SequenceInsertExpression                |  4,391.100 μs |     960.487 μs |    249.4354 μs |  4,307.600 μs |         - |         - |         - |      379696 B |
| SequenceSelectProjection                |    485.710 μs |     200.489 μs |     52.0662 μs |    500.650 μs |         - |         - |         - |       47264 B |
| SequenceExpressionFilter                |  2,897.370 μs |     790.096 μs |    205.1855 μs |  2,857.750 μs |         - |         - |         - |      383560 B |
| SequenceCaseWhereMatrix                 |  2,351.825 μs |   1,325.925 μs |    205.1884 μs |  2,418.050 μs |         - |         - |         - |      190256 B |
| SequenceTemporalMatrix                  |  1,897.925 μs |     541.462 μs |     83.7919 μs |  1,880.500 μs |         - |         - |         - |      198664 B |
| SequenceJoinAggregate                   |  6,619.650 μs |   1,346.829 μs |    208.4232 μs |  6,637.400 μs |         - |         - |         - |     1156912 B |
| ExecutionPlan                           |    514.175 μs |     296.753 μs |     45.9228 μs |    527.000 μs |         - |         - |         - |       45864 B |
| ExecutionPlanSelect                     |    664.190 μs |     485.480 μs |    126.0776 μs |    606.450 μs |         - |         - |         - |       45864 B |
| ExecutionPlanJoin                       |    796.000 μs |     331.325 μs |     86.0439 μs |    798.500 μs |         - |         - |         - |       80192 B |
| ExecutionPlanDml                        |    384.575 μs |     540.467 μs |     83.6378 μs |    382.700 μs |         - |         - |         - |       25000 B |
| DebugTraceSelect                        |    548.480 μs |     540.485 μs |    140.3621 μs |    551.500 μs |         - |         - |         - |       45616 B |
| DebugTraceBatch                         |    672.900 μs |     432.247 μs |    112.2532 μs |    610.000 μs |         - |         - |         - |       78536 B |
| DebugTraceJson                          |     58.980 μs |     126.389 μs |     32.8228 μs |     65.300 μs |         - |         - |         - |         960 B |
| LastExecutionPlansHistory               |    650.860 μs |     175.957 μs |     45.6954 μs |    673.500 μs |         - |         - |         - |       56056 B |
| ParseStringAggregateWithinGroup         |     13.420 μs |      16.260 μs |      4.2228 μs |     14.500 μs |         - |         - |         - |        1144 B |
| Upsert                                  |  3,204.150 μs |     342.280 μs |     52.9682 μs |  3,215.250 μs |         - |         - |         - |      397856 B |
| MergeInsertThenUpdate                   |      9.620 μs |      13.371 μs |      3.4723 μs |      8.900 μs |         - |         - |         - |             - |
| UpsertInsertThenUpdate                  |  4,857.475 μs |     433.452 μs |     67.0771 μs |  4,849.700 μs |         - |         - |         - |      476920 B |
| StringAggregate                         |    797.290 μs |     260.051 μs |     67.5345 μs |    766.450 μs |         - |         - |         - |       65536 B |
| DateScalar                              |    176.440 μs |     226.288 μs |     58.7662 μs |    172.500 μs |         - |         - |         - |       11328 B |
| ScalarTemporalMatrix                    |    912.675 μs |     230.193 μs |     35.6227 μs |    912.450 μs |         - |         - |         - |      131704 B |
| MathFunctions                           |  2,988.620 μs |   1,327.315 μs |    344.6995 μs |  3,075.000 μs |         - |         - |         - |      439240 B |
| MathLogBaseFunction                     |    427.900 μs |     271.791 μs |     42.0600 μs |    440.900 μs |         - |         - |         - |       33552 B |
| MathLog2Function                        |      5.075 μs |      13.803 μs |      2.1360 μs |      5.950 μs |         - |         - |         - |             - |
| MathPiFunction                          |      5.400 μs |       9.436 μs |      2.4505 μs |      6.000 μs |         - |         - |         - |             - |
| MathRandFunction                        |      5.020 μs |       3.459 μs |      0.8983 μs |      5.000 μs |         - |         - |         - |             - |
| MathRemainderFunction                   |    431.940 μs |     292.944 μs |     76.0767 μs |    394.200 μs |         - |         - |         - |       33656 B |
| MathTruncFunction                       |    621.825 μs |     371.271 μs |     57.4546 μs |    598.900 μs |         - |         - |         - |       65960 B |
| MathCotFunction                         |      4.980 μs |      13.898 μs |      3.6093 μs |      5.000 μs |         - |         - |         - |             - |
| MySqlUtilityMathFunctions               |      5.175 μs |      13.320 μs |      2.0614 μs |      6.100 μs |         - |         - |         - |             - |
| GreatestLeastModFunctions               |      6.820 μs |      17.170 μs |      4.4589 μs |      5.700 μs |         - |         - |         - |             - |
| Db2AliasMathFunctions                   |      5.975 μs |      11.540 μs |      1.7858 μs |      6.800 μs |         - |         - |         - |             - |
| FirebirdAliasMathFunctions              |      5.150 μs |       4.237 μs |      0.6557 μs |      5.350 μs |         - |         - |         - |             - |
| MathTranscendentalFunctions             |  1,473.900 μs |     679.887 μs |    176.5646 μs |  1,380.100 μs |         - |         - |         - |      259728 B |
| SqlServerMetadataFunctions              |    288.310 μs |     198.360 μs |     51.5134 μs |    296.750 μs |         - |         - |         - |       24640 B |
| ScopeIdentity                           |    412.200 μs |     387.882 μs |    100.7316 μs |    428.200 μs |         - |         - |         - |       24224 B |
| SqlServerSystemFunctions                |    172.250 μs |      57.166 μs |      8.8465 μs |    169.350 μs |         - |         - |         - |       24552 B |
| SqlServerSpecialFunctions               |    616.650 μs |     267.290 μs |     69.4144 μs |    618.850 μs |         - |         - |         - |       24296 B |
| SqlServerContextFunctions               |    352.600 μs |     355.896 μs |     92.4251 μs |    342.700 μs |         - |         - |         - |       24328 B |
| SqlServerTransactionStateFunctions      |    314.290 μs |     254.962 μs |     66.2129 μs |    330.950 μs |         - |         - |         - |       24368 B |
| SqlServerSessionFunctions               |    284.100 μs |     123.635 μs |     32.1076 μs |    271.100 μs |         - |         - |         - |       24488 B |
| StringBasicFunctions                    |    203.420 μs |     163.526 μs |     42.4673 μs |    213.600 μs |         - |         - |         - |       24256 B |
| StringUtilityFunctions                  |    308.375 μs |      61.013 μs |      9.4419 μs |    311.000 μs |         - |         - |         - |       24336 B |
| StringMetadataFunctions                 |    247.540 μs |     300.488 μs |     78.0358 μs |    204.900 μs |         - |         - |         - |       24312 B |
| StringEscape                            |      6.040 μs |      12.366 μs |      3.2114 μs |      6.400 μs |         - |         - |         - |             - |
| Translate                               |      5.440 μs |      12.515 μs |      3.2501 μs |      6.600 μs |         - |         - |         - |             - |
| FormatMessage                           |      5.425 μs |      13.142 μs |      2.0337 μs |      6.150 μs |         - |         - |         - |             - |
| IsJson                                  |      4.850 μs |      13.854 μs |      2.1440 μs |      5.700 μs |         - |         - |         - |             - |
| Format                                  |      5.300 μs |       6.472 μs |      1.6808 μs |      5.000 μs |         - |         - |         - |             - |
| ParseFamily                             |    192.780 μs |     154.710 μs |     40.1778 μs |    206.500 μs |         - |         - |         - |       24208 B |
| Soundex                                 |    256.020 μs |     253.998 μs |     65.9626 μs |    275.400 μs |         - |         - |         - |       24184 B |
| Compression                             |    193.440 μs |     186.664 μs |     48.4761 μs |    190.500 μs |         - |         - |         - |       24224 B |
| ApproxCountDistinct                     |    354.600 μs |     398.098 μs |     61.6062 μs |    370.900 μs |         - |         - |         - |       24384 B |
| PercentileAggregateFunctions            |      5.575 μs |      14.936 μs |      2.3114 μs |      5.850 μs |         - |         - |         - |             - |
| SqlServerAggregateFunctions             |    195.850 μs |     139.176 μs |     21.5376 μs |    193.950 μs |         - |         - |         - |       24512 B |
| StringAggregateOrdered                  |    863.820 μs |     312.909 μs |     81.2616 μs |    880.000 μs |         - |         - |         - |       65536 B |
| StringAggregateDistinct                 |    870.500 μs |     350.634 μs |     54.2610 μs |    879.800 μs |         - |         - |         - |       77520 B |
| StringAggregateCustomSeparator          |    744.050 μs |     301.642 μs |     46.6794 μs |    728.200 μs |         - |         - |         - |       65536 B |
| StringAggregateLargeGroup               |    947.080 μs |     538.101 μs |    139.7431 μs |    884.700 μs |         - |         - |         - |       69400 B |
| StringAggregateSummaryMatrix            |  1,464.225 μs |     249.119 μs |     38.5515 μs |  1,468.200 μs |         - |         - |         - |      191744 B |
| StringAggregateGroupCaseMatrix          |  1,720.575 μs |     806.792 μs |    124.8520 μs |  1,734.650 μs |         - |         - |         - |      151384 B |
| StringAggregationSummaryMatrix          |  1,241.540 μs |     432.122 μs |    112.2207 μs |  1,211.300 μs |         - |         - |         - |      191744 B |
| StringAggregationGroupCaseMatrix        |  1,280.525 μs |     379.313 μs |     58.6991 μs |  1,283.300 μs |         - |         - |         - |      151384 B |
| StringAggregationVariants               |  2,862.425 μs |     568.564 μs |     87.9860 μs |  2,864.700 μs |         - |         - |         - |      343528 B |
| SequenceNextValue                       |    611.400 μs |     538.223 μs |     83.2906 μs |    588.450 μs |         - |         - |         - |       53736 B |
| ParseJsonExtract                        |     14.320 μs |      15.156 μs |      3.9360 μs |     16.000 μs |         - |         - |         - |         800 B |
| JsonInsertCast                          |    269.840 μs |      67.535 μs |     17.5386 μs |    268.300 μs |         - |         - |         - |       16392 B |
| JsonInsertCastReturnsNull               |    247.320 μs |     213.986 μs |     55.5714 μs |    268.700 μs |         - |         - |         - |       16392 B |
| JsonScalarRead                          |    370.800 μs |     319.141 μs |     82.8798 μs |    339.700 μs |         - |         - |         - |       15912 B |
| JsonPathRead                            |    257.570 μs |     288.201 μs |     74.8450 μs |    285.150 μs |         - |         - |         - |       16568 B |
| JsonMissingPathRead                     |    259.240 μs |     169.275 μs |     43.9602 μs |    262.900 μs |         - |         - |         - |       15808 B |
| JsonMissingPathReturnsNull              |    253.280 μs |     189.278 μs |     49.1548 μs |    271.300 μs |         - |         - |         - |       15808 B |
| JsonQueryRootFragment                   |    255.900 μs |     323.570 μs |     50.0728 μs |    272.950 μs |         - |         - |         - |       17080 B |
| JsonModifyReplace                       |      8.040 μs |       5.676 μs |      1.4741 μs |      8.200 μs |         - |         - |         - |             - |
| JsonTypedFieldMatrix                    |  6,312.200 μs |     907.821 μs |    140.4864 μs |  6,305.250 μs |         - |         - |         - |      672952 B |
| JsonEachFromArray                       |      6.440 μs |       5.657 μs |      1.4690 μs |      5.700 μs |         - |         - |         - |             - |
| JsonEachFromObject                      |      5.860 μs |       9.910 μs |      2.5735 μs |      7.200 μs |         - |         - |         - |             - |
| JsonTreeStructure                       |      4.920 μs |       9.263 μs |      2.4056 μs |      5.800 μs |         - |         - |         - |             - |
| OpenJsonArray                           |      5.500 μs |       8.073 μs |      2.0964 μs |      6.000 μs |         - |         - |         - |             - |
| CreateTableWithFK                       |  2,177.370 μs |     643.352 μs |    167.0764 μs |  2,114.450 μs |         - |         - |         - |      331656 B |
| CreateTableWithFKInsert                 |  1,886.300 μs |     169.312 μs |     26.2011 μs |  1,888.000 μs |         - |         - |         - |      331768 B |
| InsertInTableWithFK                     |  2,124.150 μs |     675.982 μs |    175.5504 μs |  2,056.250 μs |         - |         - |         - |      331768 B |
| DropTable                               |  1,568.500 μs |     293.519 μs |     45.4224 μs |  1,566.250 μs |         - |         - |         - |      188424 B |
| TempTableCreateAndUse                   |  2,326.775 μs |     751.621 μs |    116.3142 μs |  2,328.450 μs |         - |         - |         - |      309320 B |
| TempTableCrossConnectionIsolation       |  1,322.475 μs |     743.739 μs |    115.0944 μs |  1,292.450 μs |         - |         - |         - |      171008 B |
| ResetVolatileData                       |     92.380 μs |     167.077 μs |     43.3892 μs |     96.800 μs |         - |         - |         - |       18896 B |
| ResetAllVolatileData                    |    117.220 μs |     216.171 μs |     56.1389 μs |    116.600 μs |         - |         - |         - |       18928 B |
| ConnectionReopenAfterClose              |     76.740 μs |      61.805 μs |     16.0506 μs |     82.700 μs |         - |         - |         - |       17896 B |
| FluentSchemaBuild                       |      7.410 μs |       8.518 μs |      2.2120 μs |      7.250 μs |         - |         - |         - |         216 B |
| FluentSeed100                           |     22.275 μs |      32.359 μs |      5.0076 μs |     23.800 μs |         - |         - |         - |        8040 B |
| FluentSeed1000                          |     98.875 μs |       2.439 μs |      0.3775 μs |     98.750 μs |         - |         - |         - |       80040 B |
| FluentScenarioCompose                   |     19.880 μs |      27.520 μs |      7.1468 μs |     21.800 μs |         - |         - |         - |        1320 B |
| SchemaSnapshotExport                    |     32.500 μs |      58.579 μs |     15.2127 μs |     23.000 μs |         - |         - |         - |        1960 B |
| SchemaSnapshotToJson                    |     21.325 μs |      48.275 μs |      7.4706 μs |     19.450 μs |         - |         - |         - |         280 B |
| SchemaSnapshotLoadJson                  |     26.100 μs |      41.867 μs |     10.8727 μs |     32.400 μs |         - |         - |         - |         400 B |
| SchemaSnapshotApply                     |     43.900 μs |      92.305 μs |     23.9712 μs |     48.400 μs |         - |         - |         - |        1960 B |
| SchemaSnapshotRoundTrip                 |    123.400 μs |     159.715 μs |     41.4775 μs |    138.500 μs |         - |         - |         - |        3688 B |
| SchemaSnapshotCompare                   |    123.725 μs |     179.603 μs |     27.7937 μs |    130.900 μs |         - |         - |         - |        7640 B |
| TemporalCurrentTimestamp                |    158.580 μs |     233.819 μs |     60.7221 μs |    188.700 μs |         - |         - |         - |       11328 B |
| TemporalDateAdd                         |    639.900 μs |     288.362 μs |     74.8866 μs |    628.900 μs |         - |         - |         - |       40232 B |
| TemporalNowWhere                        |    238.410 μs |     228.714 μs |     59.3963 μs |    254.150 μs |         - |         - |         - |       15728 B |
| TemporalNowOrderBy                      |    562.575 μs |     250.473 μs |     38.7609 μs |    566.600 μs |         - |         - |         - |       53088 B |
| TemporalFieldMatrix                     |  6,062.850 μs |     940.495 μs |    145.5426 μs |  6,089.900 μs |         - |         - |         - |      651392 B |
| TemporalComparisonMatrix                |  5,874.720 μs |     862.830 μs |    224.0742 μs |  5,988.000 μs |         - |         - |         - |      596672 B |
| TemporalArithmeticMatrix                |  6,214.350 μs |     734.634 μs |    113.6854 μs |  6,229.800 μs |         - |         - |         - |      675120 B |
| TemporalDateTrunc                       |      5.575 μs |      10.584 μs |      1.6378 μs |      6.150 μs |         - |         - |         - |             - |
| TemporalTimeZoneOffset                  |      6.360 μs |      10.551 μs |      2.7401 μs |      7.100 μs |         - |         - |         - |             - |
| TemporalFromParts                       |      5.950 μs |       9.297 μs |      1.4387 μs |      6.350 μs |         - |         - |         - |             - |
| TemporalEndOfMonth                      |      6.360 μs |       9.324 μs |      2.4214 μs |      5.800 μs |         - |         - |         - |             - |
| TemporalDateDiffBig                     |      6.440 μs |      11.914 μs |      3.0940 μs |      6.900 μs |         - |         - |         - |             - |
| SavepointCreate                         |     91.080 μs |     117.093 μs |     30.4087 μs |     99.200 μs |         - |         - |         - |        4624 B |
| RollbackToSavepoint                     |  3,311.300 μs |   2,872.414 μs |    745.9568 μs |  2,847.800 μs |         - |         - |         - |      298544 B |
| ReleaseSavepoint                        |      2.375 μs |       8.077 μs |      1.2500 μs |      2.350 μs |         - |         - |         - |             - |
| NestedSavepointFlow                     |  4,004.475 μs |   3,451.460 μs |    534.1172 μs |  4,021.750 μs |         - |         - |         - |      326832 B |
| TransactionCommit                       |  3,232.440 μs |   1,934.519 μs |    502.3884 μs |  3,371.200 μs |         - |         - |         - |      265448 B |
| TransactionRollback                     |  2,291.700 μs |     378.949 μs |     58.6428 μs |  2,300.000 μs |         - |         - |         - |      265448 B |
| TransactionalUpdateDeleteCommit         |  2,991.300 μs |     987.218 μs |    152.7732 μs |  2,936.450 μs |         - |         - |         - |      389672 B |
| ParameterTransactionCommit              |  5,711.810 μs |     903.690 μs |    234.6853 μs |  5,671.550 μs |         - |         - |         - |      586728 B |
| ParameterTransactionRollback            |  2,823.775 μs |     561.845 μs |     86.9461 μs |  2,822.900 μs |         - |         - |         - |      358592 B |
| TempTableRollback                       |  1,463.400 μs |     858.742 μs |    132.8913 μs |  1,420.350 μs |         - |         - |         - |      160776 B |
