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
| CteSimple                               |    687.620 μs |     318.828 μs |     82.7987 μs |    670.500 μs |         - |         - |         - |       62680 B |
| SelectCteSimple                         |    632.860 μs |     500.936 μs |    130.0914 μs |    609.200 μs |         - |         - |         - |       62680 B |
| WindowRowNumber                         |  1,018.540 μs |     682.911 μs |    177.3497 μs |    990.800 μs |         - |         - |         - |       69616 B |
| WindowLag                               |    710.150 μs |     243.725 μs |     37.7167 μs |    706.000 μs |         - |         - |         - |       76160 B |
| SelectExistsPredicate                   |  1,317.125 μs |     344.290 μs |     53.2793 μs |  1,310.000 μs |         - |         - |         - |      149368 B |
| SelectNotExistsPredicate                |    915.975 μs |     370.595 μs |     57.3500 μs |    927.950 μs |         - |         - |         - |      145944 B |
| SelectLeftJoinAntiJoin                  |  1,098.940 μs |     438.567 μs |    113.8945 μs |  1,112.800 μs |         - |         - |         - |      220200 B |
| SelectCorrelatedCount                   |  1,796.870 μs |     420.827 μs |    109.2875 μs |  1,810.750 μs |         - |         - |         - |      212616 B |
| SelectScalarCaseMatrix                  |  2,123.825 μs |     135.254 μs |     20.9307 μs |  2,128.550 μs |         - |         - |         - |      359800 B |
| GroupByHaving                           |  1,028.025 μs |     391.857 μs |     60.6404 μs |  1,011.450 μs |         - |         - |         - |      206160 B |
| SelectGroupByHaving                     |  1,057.880 μs |     561.972 μs |    145.9423 μs |  1,085.500 μs |         - |         - |         - |      206160 B |
| UnionAllProjection                      |    881.870 μs |     543.253 μs |    141.0810 μs |    860.450 μs |         - |         - |         - |      104264 B |
| SelectUnionAllProjection                |    976.850 μs |     669.051 μs |    103.5365 μs |    996.200 μs |         - |         - |         - |      104264 B |
| UnionDistinctProjection                 |    999.760 μs |     347.591 μs |     90.2682 μs |    953.100 μs |         - |         - |         - |      115744 B |
| SelectUnionDistinctProjection           |  1,271.680 μs |     832.074 μs |    216.0870 μs |  1,217.200 μs |         - |         - |         - |      115744 B |
| DistinctProjection                      |    612.350 μs |     327.477 μs |     50.6774 μs |    617.300 μs |         - |         - |         - |       56920 B |
| SelectDistinctProjection                |    494.810 μs |     134.429 μs |     34.9109 μs |    481.950 μs |         - |         - |         - |       56920 B |
| MultiJoinAggregate                      |  1,676.400 μs |     514.925 μs |     79.6852 μs |  1,660.900 μs |         - |         - |         - |      283280 B |
| SelectMultiJoinAggregate                |  1,565.760 μs |     303.638 μs |     78.8537 μs |  1,554.200 μs |         - |         - |         - |      283280 B |
| SelectScalarSubquery                    |    764.750 μs |     349.212 μs |     54.0409 μs |    777.000 μs |         - |         - |         - |       77728 B |
| SelectInSubquery                        |  1,086.520 μs |     715.363 μs |    185.7775 μs |    972.500 μs |         - |         - |         - |      127992 B |
| SelectNotInSubquery                     |  1,456.175 μs |     513.692 μs |     79.4944 μs |  1,437.450 μs |         - |         - |         - |      131016 B |
| SelectBetweenLikeOrderByMatrix          |    810.160 μs |     399.461 μs |    103.7388 μs |    747.000 μs |         - |         - |         - |       83640 B |
| CrossApplyProjection                    |  1,688.880 μs |     574.510 μs |    149.1985 μs |  1,643.300 μs |         - |         - |         - |      361464 B |
| SelectCrossApplyProjection              |  1,401.620 μs |     420.008 μs |    109.0748 μs |  1,376.500 μs |         - |         - |         - |      361464 B |
| OuterApplyProjection                    |  1,567.420 μs |     697.410 μs |    181.1151 μs |  1,562.800 μs |         - |         - |         - |      303600 B |
| SelectOuterApplyProjection              |  1,680.490 μs |     834.498 μs |    216.7165 μs |  1,543.450 μs |         - |         - |         - |      303600 B |
| PagedNameProjection                     |    547.525 μs |     227.137 μs |     35.1497 μs |    539.700 μs |         - |         - |         - |       69408 B |
| SelectPagedNameProjection               |    532.025 μs |     171.039 μs |     26.4685 μs |    530.350 μs |         - |         - |         - |       69408 B |
| ParseSimpleSelect                       |     16.225 μs |      28.337 μs |      4.3851 μs |     15.850 μs |         - |         - |         - |         360 B |
| ParseComplexJoin                        |     20.080 μs |       8.438 μs |      2.1913 μs |     21.100 μs |         - |         - |         - |        2184 B |
| ParseInsertReturning                    |     14.480 μs |      26.294 μs |      6.8284 μs |     14.100 μs |         - |         - |         - |        1040 B |
| ParseOnConflictDoUpdate                 |     12.390 μs |      22.255 μs |      5.7795 μs |     14.550 μs |         - |         - |         - |        1616 B |
| ParseAutoDialectTopLimitFetch           |     12.300 μs |      22.808 μs |      5.9233 μs |     15.700 μs |         - |         - |         - |         648 B |
| PivotCount                              |    675.060 μs |     286.369 μs |     74.3691 μs |    652.400 μs |         - |         - |         - |       60440 B |
| SelectPivotCount                        |    568.675 μs |      69.774 μs |     10.7976 μs |    569.750 μs |         - |         - |         - |       60440 B |
| ReturningInsert                         |  2,088.225 μs |   1,331.896 μs |    206.1124 μs |  2,035.350 μs |         - |         - |         - |      307832 B |
| BatchReturningInsert                    |  2,145.850 μs |     405.011 μs |     62.6759 μs |  2,139.600 μs |         - |         - |         - |      302856 B |
| ReturningUpdate                         |  2,431.080 μs |     795.059 μs |    206.4743 μs |  2,377.700 μs |         - |         - |         - |      356664 B |
| MergeBasic                              |  2,379.175 μs |     415.144 μs |     64.2440 μs |  2,368.150 μs |         - |         - |         - |      362672 B |
| RelationalComposite                     | 14,535.575 μs |   3,296.168 μs |    510.0857 μs | 14,509.550 μs |         - |         - |         - |     2972184 B |
| SelectRelationalComposite               | 15,707.150 μs |   2,165.880 μs |    335.1723 μs | 15,707.550 μs |         - |         - |         - |     2972184 B |
| SelectApplyProjection                   |  3,487.980 μs |   1,878.939 μs |    487.9546 μs |  3,387.500 μs |         - |         - |         - |      624760 B |
| SelectWindowFunctions                   |  1,576.110 μs |     465.182 μs |    120.8064 μs |  1,590.850 μs |         - |         - |         - |      221016 B |
| SelectScalarSubqueryCaseMatrix          |  2,562.000 μs |     706.300 μs |    109.3007 μs |  2,544.900 μs |         - |         - |         - |      359800 B |
| SelectRangeAndPivot                     |  3,933.875 μs |     654.389 μs |    101.2673 μs |  3,949.400 μs |         - |         - |         - |      654440 B |
| InListPredicate                         |    813.150 μs |     378.153 μs |     58.5197 μs |    814.750 μs |         - |         - |         - |       71392 B |
| BetweenPredicate                        |    673.375 μs |     247.401 μs |     38.2855 μs |    658.250 μs |         - |         - |         - |       65360 B |
| LikePredicate                           |    767.320 μs |     474.338 μs |    123.1840 μs |    757.600 μs |         - |         - |         - |       72760 B |
| NotLikePredicate                        |    653.275 μs |     273.483 μs |     42.3217 μs |    660.550 μs |         - |         - |         - |       74864 B |
| NotEqualPredicate                       |    695.125 μs |     194.729 μs |     30.1345 μs |    683.500 μs |         - |         - |         - |       74240 B |
| EqualPredicate                          |    679.940 μs |     323.685 μs |     84.0599 μs |    682.900 μs |         - |         - |         - |       73480 B |
| GreaterThanPredicate                    |    642.720 μs |     233.188 μs |     60.5582 μs |    618.800 μs |         - |         - |         - |       65624 B |
| LessThanPredicate                       |    832.600 μs |     228.295 μs |     59.2875 μs |    827.000 μs |         - |         - |         - |       65624 B |
| GreaterThanOrEqualPredicate             |    883.125 μs |     267.826 μs |     41.4464 μs |    894.350 μs |         - |         - |         - |       65832 B |
| LessThanOrEqualPredicate                |    556.200 μs |     269.892 μs |     41.7660 μs |    555.200 μs |         - |         - |         - |       65832 B |
| NotInSubqueryNull                       | 49,373.725 μs | 520,125.323 μs | 80,489.9693 μs | 12,880.250 μs | 5000.0000 | 5000.0000 | 2000.0000 | 12683870432 B |
| SelectInListPredicate                   |    723.030 μs |     406.345 μs |    105.5266 μs |    732.350 μs |         - |         - |         - |       71392 B |
| SelectBetweenPredicate                  |    592.440 μs |     343.661 μs |     89.2477 μs |    592.300 μs |         - |         - |         - |       65360 B |
| SelectLikePredicate                     |    592.400 μs |     432.707 μs |    112.3727 μs |    552.400 μs |         - |         - |         - |       72760 B |
| SelectNotLikePredicate                  |    668.480 μs |     364.078 μs |     94.5499 μs |    643.300 μs |         - |         - |         - |       74864 B |
| SelectNotEqualPredicate                 |    709.025 μs |     419.947 μs |     64.9872 μs |    729.050 μs |         - |         - |         - |       74240 B |
| SelectEqualPredicate                    |  1,131.950 μs |     453.245 μs |    117.7063 μs |  1,115.250 μs |         - |         - |         - |       73480 B |
| SelectGreaterThanPredicate              |    649.075 μs |     246.537 μs |     38.1518 μs |    638.550 μs |         - |         - |         - |       65624 B |
| SelectLessThanPredicate                 |    720.620 μs |     567.292 μs |    147.3239 μs |    705.800 μs |         - |         - |         - |       65624 B |
| SelectGreaterThanOrEqualPredicate       |    749.990 μs |     455.887 μs |    118.3924 μs |    747.750 μs |         - |         - |         - |       65832 B |
| SelectLessThanOrEqualPredicate          |    609.975 μs |     336.753 μs |     52.1129 μs |    625.000 μs |         - |         - |         - |       65832 B |
| SelectNotInSubqueryNull                 | 44,664.625 μs | 472,639.954 μs | 73,141.5559 μs | 11,525.350 μs | 4000.0000 | 4000.0000 | 2000.0000 | 12683868336 B |
| SelectBetweenLikeOrderBy                |    657.080 μs |     398.080 μs |    103.3800 μs |    599.100 μs |         - |         - |         - |       83640 B |
| CteMaterializedHint                     |      4.160 μs |       9.880 μs |      2.5657 μs |      4.600 μs |         - |         - |         - |             - |
| SelectCteMaterializedHint               |      4.625 μs |      14.889 μs |      2.3042 μs |      5.400 μs |         - |         - |         - |             - |
| DistinctOnProjection                    |      5.575 μs |       6.318 μs |      0.9777 μs |      5.800 μs |         - |         - |         - |             - |
| SelectDistinctOnProjection              |      7.075 μs |       4.550 μs |      0.7042 μs |      7.000 μs |         - |         - |         - |             - |
| OrderByNameMatrix                       |    562.450 μs |     448.259 μs |     69.3686 μs |    577.000 μs |         - |         - |         - |       66416 B |
| SelectOrderByName                       |    561.925 μs |     417.776 μs |     64.6513 μs |    563.500 μs |         - |         - |         - |       66416 B |
| SelectOrderByNameMatrix                 |    645.340 μs |     448.895 μs |    116.5766 μs |    634.700 μs |         - |         - |         - |       66416 B |
| OrderByOrdinalMatrix                    |    634.775 μs |     285.765 μs |     44.2225 μs |    617.850 μs |         - |         - |         - |       74480 B |
| SelectOrderByOrdinal                    |    867.670 μs |     520.381 μs |    135.1414 μs |    773.950 μs |         - |         - |         - |       74480 B |
| SelectOrderByOrdinalMatrix              |    727.760 μs |     351.919 μs |     91.3924 μs |    724.100 μs |         - |         - |         - |       74480 B |
| OrderByNameDescendingMatrix             |    925.550 μs |     666.903 μs |    103.2040 μs |    963.000 μs |         - |         - |         - |       66944 B |
| SelectOrderByNameDescending             |    673.260 μs |     242.480 μs |     62.9713 μs |    664.100 μs |         - |         - |         - |       66944 B |
| SelectOrderByNameDescendingMatrix       |    547.175 μs |     372.854 μs |     57.6996 μs |    552.000 μs |         - |         - |         - |       66944 B |
| NamePaginationMatrix                    |  1,086.050 μs |     145.419 μs |     22.5038 μs |  1,082.350 μs |         - |         - |         - |      105424 B |
| SelectNamePaginationMatrix              |  1,245.980 μs |     468.843 μs |    121.7570 μs |  1,219.900 μs |         - |         - |         - |      105424 B |
| GroupByNameInitialMatrix                |  3,111.125 μs |     541.561 μs |     83.8072 μs |  3,117.000 μs |         - |         - |         - |      333176 B |
| SelectGroupByNameInitialMatrix          |  4,267.925 μs |   1,860.066 μs |    287.8473 μs |  4,156.900 μs |         - |         - |         - |      333176 B |
| GroupByNameHavingMatrix                 |  1,549.150 μs |   1,204.313 μs |    312.7562 μs |  1,523.350 μs |         - |         - |         - |      103576 B |
| SelectGroupByNameHaving                 |  1,238.010 μs |     645.609 μs |    167.6627 μs |  1,251.950 μs |         - |         - |         - |      103576 B |
| SelectGroupByNameHavingMatrix           |  1,152.370 μs |     660.008 μs |    171.4021 μs |  1,051.050 μs |         - |         - |         - |      103576 B |
| GroupByOrdinalMatrix                    |  1,431.160 μs |     626.493 μs |    162.6981 μs |  1,440.200 μs |         - |         - |         - |      143488 B |
| SelectGroupByOrdinal                    |  1,501.370 μs |     459.274 μs |    119.2719 μs |  1,520.250 μs |         - |         - |         - |      143488 B |
| SelectGroupByOrdinalMatrix              |  1,391.000 μs |     460.811 μs |    119.6712 μs |  1,355.700 μs |         - |         - |         - |      143488 B |
| DistinctOrderByOrdinalMatrix            |    544.660 μs |     216.886 μs |     56.3247 μs |    560.500 μs |         - |         - |         - |       74840 B |
| SelectDistinctOrderByOrdinal            |    667.280 μs |     294.678 μs |     76.5269 μs |    625.200 μs |         - |         - |         - |       74840 B |
| SelectDistinctOrderByOrdinalMatrix      |    603.760 μs |     268.535 μs |     69.7378 μs |    588.100 μs |         - |         - |         - |       74840 B |
| DistinctLikeOrderByOrdinalMatrix        |    849.020 μs |     546.790 μs |    141.9997 μs |    775.100 μs |         - |         - |         - |       88520 B |
| SelectDistinctLikeOrderByOrdinal        |    982.525 μs |     258.338 μs |     39.9781 μs |    992.350 μs |         - |         - |         - |       88520 B |
| SelectDistinctLikeOrderByOrdinalMatrix  |    642.200 μs |     236.963 μs |     61.5386 μs |    656.100 μs |         - |         - |         - |       88520 B |
| JoinTypedExpressionMatrix               |  3,558.120 μs |   1,124.348 μs |    291.9896 μs |  3,580.300 μs |         - |         - |         - |      455248 B |
| JoinNullAggregateMatrix                 |  2,731.075 μs |     652.069 μs |    100.9084 μs |  2,684.650 μs |         - |         - |         - |      452688 B |
| JoinCastNullMatrix                      |  3,097.460 μs |   1,545.219 μs |    401.2885 μs |  3,034.100 μs |         - |         - |         - |      411224 B |
| JoinCastTextComparisonMatrix            |  2,886.100 μs |     392.711 μs |     60.7724 μs |  2,867.200 μs |         - |         - |         - |      447136 B |
| JoinHavingCastMatrix                    |  4,746.050 μs |     595.430 μs |     92.1434 μs |  4,742.500 μs |         - |         - |         - |      438512 B |
| JoinLengthNumericMatrix                 |  3,983.660 μs |     589.419 μs |    153.0702 μs |  3,906.400 μs |         - |         - |         - |      479000 B |
| JoinTextCaseLengthMatrix                |  3,017.620 μs |   1,624.678 μs |    421.9238 μs |  3,210.700 μs |         - |         - |         - |      452688 B |
| JoinDistinctCaseMatrix                  |  1,745.125 μs |     468.916 μs |     72.5652 μs |  1,738.100 μs |         - |         - |         - |      353416 B |
| JoinDistinctHavingMatrix                |  3,469.150 μs |     802.476 μs |    208.4006 μs |  3,591.250 μs |         - |         - |         - |      439912 B |
| SelectJoinTypedExpressionMatrix         |  3,370.950 μs |     461.103 μs |     71.3561 μs |  3,373.250 μs |         - |         - |         - |      455248 B |
| SelectJoinNullAggregateMatrix           |  3,435.825 μs |     735.040 μs |    113.7483 μs |  3,446.450 μs |         - |         - |         - |      452688 B |
| SelectJoinCastNullMatrix                |  3,415.950 μs |   1,752.719 μs |    271.2352 μs |  3,421.200 μs |         - |         - |         - |      411224 B |
| SelectJoinCastTextComparisonMatrix      |  3,075.375 μs |     682.063 μs |    105.5500 μs |  3,053.900 μs |         - |         - |         - |      447136 B |
| SelectJoinHavingCastMatrix              |  4,460.850 μs |     613.320 μs |     94.9120 μs |  4,447.500 μs |         - |         - |         - |      438512 B |
| SelectJoinLengthNumericMatrix           |  3,416.625 μs |     479.301 μs |     74.1723 μs |  3,408.600 μs |         - |         - |         - |      479000 B |
| SelectJoinTextCaseLengthMatrix          |  3,025.130 μs |   1,072.102 μs |    278.4215 μs |  2,892.350 μs |         - |         - |         - |      452688 B |
| SelectJoinDistinctCaseMatrix            |  2,385.870 μs |   1,146.994 μs |    297.8707 μs |  2,209.250 μs |         - |         - |         - |      353416 B |
| SelectJoinDistinctHavingMatrix          |  3,264.400 μs |     850.691 μs |    131.6454 μs |  3,312.950 μs |         - |         - |         - |      439912 B |
| SelectJoinTemporalMatrix                |  2,323.625 μs |     675.825 μs |    104.5847 μs |  2,301.900 μs |         - |         - |         - |      367464 B |
| SelectJoinWindowMatrix                  |  2,280.800 μs |   1,045.758 μs |    161.8323 μs |  2,279.300 μs |         - |         - |         - |      328592 B |
| SelectJoinWindowTemporalMatrix          |  2,558.840 μs |     846.125 μs |    219.7360 μs |  2,587.100 μs |         - |         - |         - |      393808 B |
| SelectJoinWindowAggregateTemporalMatrix |  4,249.875 μs |     988.175 μs |    152.9211 μs |  4,261.150 μs |         - |         - |         - |      511672 B |
| StringSplitProjection                   |      6.580 μs |      11.058 μs |      2.8718 μs |      8.300 μs |         - |         - |         - |             - |
| SelectStringSplitFunction               |      5.010 μs |      13.877 μs |      3.6039 μs |      6.350 μs |         - |         - |         - |             - |
| ForJsonPathProjection                   |      5.470 μs |      12.833 μs |      3.3327 μs |      7.050 μs |         - |         - |         - |             - |
| SelectForJsonPath                       |      6.620 μs |      13.834 μs |      3.5926 μs |      7.100 μs |         - |         - |         - |             - |
| JoinWindowTemporalMatrix                |  3,112.580 μs |   1,110.937 μs |    288.5068 μs |  3,097.000 μs |         - |         - |         - |      393808 B |
| JoinTemporalMatrix                      |  2,588.100 μs |     336.455 μs |     52.0668 μs |  2,567.600 μs |         - |         - |         - |      367464 B |
| JoinWindowMatrix                        |  2,903.550 μs |   1,121.279 μs |    173.5192 μs |  2,875.300 μs |         - |         - |         - |      328592 B |
| JoinWindowAggregateTemporalMatrix       |  4,053.850 μs |     144.447 μs |     22.3533 μs |  4,049.850 μs |         - |         - |         - |      511672 B |
| ApplyTemporalComposite                  |  5,887.725 μs |     810.277 μs |    125.3913 μs |  5,838.800 μs |         - |         - |         - |     1225704 B |
| SelectApplyTemporalComposite            | 26,339.300 μs |  49,972.355 μs | 12,977.6619 μs | 23,700.700 μs |         - |         - |         - |     1225704 B |
| ApplyWindowTemporalComposite            |  6,216.280 μs |   1,854.969 μs |    481.7295 μs |  6,079.500 μs |         - |         - |         - |     1355816 B |
| SelectApplyWindowTemporalComposite      |  9,444.400 μs |   7,679.081 μs |  1,994.2330 μs |  9,394.500 μs |         - |         - |         - |     1355816 B |
| PartitionPruningSelect                  |    841.320 μs |     559.169 μs |    145.2143 μs |    871.900 μs |         - |         - |         - |       91792 B |
| SelectPartitionPruning                  |    932.780 μs |     248.298 μs |     64.4822 μs |    925.300 μs |         - |         - |         - |       91792 B |
| WindowLead                              |  1,295.900 μs |     536.152 μs |     82.9702 μs |  1,263.850 μs |         - |         - |         - |       76200 B |
| WindowRankDenseRank                     |  1,527.300 μs |   1,000.204 μs |    259.7498 μs |  1,434.300 μs |         - |         - |         - |      200752 B |
| WindowFirstLastValue                    |    827.540 μs |     506.825 μs |    131.6210 μs |    831.700 μs |         - |         - |         - |      137400 B |
| WindowNtile                             |    696.360 μs |     191.312 μs |     49.6830 μs |    685.100 μs |         - |         - |         - |      109008 B |
| WindowPercentRankCumeDist               |  1,490.240 μs |     348.305 μs |     90.4537 μs |  1,504.100 μs |         - |         - |         - |      167520 B |
| WindowNthValue                          |    888.470 μs |     274.261 μs |     71.2247 μs |    868.550 μs |         - |         - |         - |      111080 B |
| SelectWindowRankDenseRank               |  2,451.880 μs |     784.252 μs |    203.6677 μs |  2,453.300 μs |         - |         - |         - |      200752 B |
| SelectWindowFirstLastValue              |  1,214.920 μs |     520.300 μs |    135.1202 μs |  1,218.300 μs |         - |         - |         - |      137400 B |
| SelectWindowNtile                       |  1,086.640 μs |     474.650 μs |    123.2651 μs |  1,025.900 μs |         - |         - |         - |      109008 B |
| SelectWindowPercentRankCumeDist         |  1,737.400 μs |     312.519 μs |     48.3627 μs |  1,746.500 μs |         - |         - |         - |      167520 B |
| SelectWindowNthValue                    |    912.175 μs |     244.700 μs |     37.8676 μs |    896.400 μs |         - |         - |         - |      111080 B |
| InsertBatch10                           |  3,564.125 μs |     617.324 μs |     95.5316 μs |  3,565.100 μs |         - |         - |         - |      596640 B |
| BatchInsert10                           |  4,106.700 μs |   3,389.199 μs |    880.1641 μs |  4,530.100 μs |         - |         - |         - |      348480 B |
| BatchInsert100                          | 10,602.820 μs |  16,914.593 μs |  4,392.6662 μs |  8,247.900 μs |         - |         - |         - |     1248672 B |
| BatchMixedReadWrite                     |  4,377.325 μs |   2,577.023 μs |    398.7971 μs |  4,456.800 μs |         - |         - |         - |      360176 B |
| BatchScalar                             |  3,224.525 μs |   1,343.963 μs |    207.9798 μs |  3,164.900 μs |         - |         - |         - |      352216 B |
| BatchNonQuery                           |  3,328.380 μs |   1,709.962 μs |    444.0717 μs |  3,193.600 μs |         - |         - |         - |      339760 B |
| BatchReaderMultiResult                  |  3,547.425 μs |     541.699 μs |     83.8285 μs |  3,552.950 μs |         - |         - |         - |      344200 B |
| BatchTransactionControl                 |  3,360.490 μs |   2,972.789 μs |    772.0240 μs |  3,081.250 μs |         - |         - |         - |      272448 B |
| ParseMultiStatementBatch                |     13.500 μs |      32.704 μs |      5.0610 μs |     12.000 μs |         - |         - |         - |        2488 B |
| RowCountInBatch                         |  2,063.410 μs |     604.396 μs |    156.9598 μs |  2,116.250 μs |         - |         - |         - |      285488 B |
| BatchRowCountInBatch                    |  3,300.080 μs |     625.337 μs |    162.3981 μs |  3,286.700 μs |         - |         - |         - |      285488 B |
| RowCountAfterInsert                     |  1,357.500 μs |     846.515 μs |    130.9991 μs |  1,339.550 μs |         - |         - |         - |      244920 B |
| RowCountAfterUpdate                     |  1,647.425 μs |     600.964 μs |     92.9998 μs |  1,630.150 μs |         - |         - |         - |      298024 B |
| RowCountAfterSelect                     |    437.690 μs |     372.155 μs |     96.6475 μs |    421.050 μs |         - |         - |         - |       44056 B |
| ConnectionOpen                          |     49.870 μs |      98.824 μs |     25.6643 μs |     41.350 μs |         - |         - |         - |       17384 B |
| CreateSchema                            |    633.010 μs |     286.533 μs |     74.4116 μs |    611.250 μs |         - |         - |         - |      180976 B |
| CreateTable                             |    915.360 μs |     617.973 μs |    160.4855 μs |    999.400 μs |         - |         - |         - |      180976 B |
| InsertSingle                            |  2,812.320 μs |     617.961 μs |    160.4825 μs |  2,745.500 μs |         - |         - |         - |      302856 B |
| InsertCustomStartId                     |  4,255.040 μs |   1,593.979 μs |    413.9512 μs |  4,012.200 μs |         - |         - |         - |      421496 B |
| InsertDefaultColumns                    |  2,385.900 μs |     410.598 μs |     63.5405 μs |  2,395.600 μs |         - |         - |         - |      326888 B |
| InsertNullableColumns                   |  1,826.300 μs |     295.830 μs |     45.7801 μs |  1,843.350 μs |         - |         - |         - |      173464 B |
| InsertNotNullWithoutDefault             |    835.275 μs |     851.286 μs |    131.7374 μs |    818.050 μs |         - |         - |         - |       87808 B |
| CheckConstraintsValidInsert             |  2,149.925 μs |     585.589 μs |     90.6205 μs |  2,149.600 μs |         - |         - |         - |      237744 B |
| CheckConstraintsInvalidInsert           |  1,633.025 μs |     229.413 μs |     35.5020 μs |  1,631.300 μs |         - |         - |         - |      159224 B |
| CheckConstraintsInvalidUpdate           |  3,640.800 μs |   1,068.032 μs |    165.2791 μs |  3,719.150 μs |         - |         - |         - |      268032 B |
| InsertBatch100                          | 27,064.125 μs |  18,313.178 μs |  2,833.9846 μs | 27,454.650 μs |         - |         - |         - |     3557936 B |
| InsertBatch100Parallel                  | 26,534.750 μs |  10,639.722 μs |  1,646.5087 μs | 26,018.300 μs |         - |         - |         - |     5429880 B |
| SelectByPk                              |    617.050 μs |     316.750 μs |     82.2590 μs |    609.950 μs |         - |         - |         - |       48704 B |
| SelectJoin                              |    904.360 μs |     376.954 μs |     97.8937 μs |    851.000 μs |         - |         - |         - |      105560 B |
| SelectJoinCount                         |    931.425 μs |     114.693 μs |     17.7489 μs |    932.950 μs |         - |         - |         - |      105560 B |
| AllRowsCount                            |    827.120 μs |     423.865 μs |    110.0764 μs |    798.700 μs |         - |         - |         - |       87768 B |
| SelectAllRowsCount                      |    652.925 μs |     173.276 μs |     26.8147 μs |    656.550 μs |         - |         - |         - |       87768 B |
| AllRowsSnapshot                         |    850.375 μs |     358.720 μs |     55.5122 μs |    867.550 μs |         - |         - |         - |       97480 B |
| SelectAllRowsSnapshot                   |    992.380 μs |     394.582 μs |    102.4717 μs |    997.100 μs |         - |         - |         - |       97480 B |
| UpdateByPk                              |  2,434.400 μs |     348.418 μs |     53.9181 μs |  2,423.900 μs |         - |         - |         - |      356664 B |
| UpdateDeleteRoundTrip                   |  3,507.700 μs |     184.533 μs |     28.5567 μs |  3,519.400 μs |         - |         - |         - |      401544 B |
| ParameterUpdateDeleteRoundTrip          |  2,910.490 μs |     876.009 μs |    227.4968 μs |  2,935.750 μs |         - |         - |         - |      394800 B |
| DeleteByPk                              |  2,535.040 μs |     763.389 μs |    198.2496 μs |  2,481.200 μs |         - |         - |         - |      352064 B |
| ParameterProjection                     |  2,425.225 μs |     664.219 μs |    102.7886 μs |  2,453.050 μs |         - |         - |         - |      367120 B |
| ParameterInsertSingle                   |  2,072.850 μs |     291.502 μs |     45.1102 μs |  2,069.850 μs |         - |         - |         - |      304408 B |
| ParameterInsertRoundTrip                |  4,353.425 μs |   1,029.854 μs |    159.3711 μs |  4,330.250 μs |         - |         - |         - |      604096 B |
| ParameterInsertNullRoundTrip            |  3,405.440 μs |     635.553 μs |    165.0510 μs |  3,501.300 μs |         - |         - |         - |      399680 B |
| ParameterSelectByNameMatrix             |    738.160 μs |     192.709 μs |     50.0459 μs |    719.000 μs |         - |         - |         - |       71424 B |
| ParameterSelectByIdMatrix               |    603.950 μs |     249.749 μs |     38.6490 μs |    596.900 μs |         - |         - |         - |       56112 B |
| ParameterRoundTripMatrix                |  3,368.850 μs |     952.229 μs |    147.3586 μs |  3,361.500 μs |         - |         - |         - |      399840 B |
| ParameterTypeMatrix                     |  2,334.760 μs |     377.307 μs |     97.9853 μs |  2,350.800 μs |         - |         - |         - |      395408 B |
| ParameterDateCurrencyMatrix             |  2,113.125 μs |     238.953 μs |     36.9783 μs |  2,122.500 μs |         - |         - |         - |      265936 B |
| SelectParameterByName                   |    712.710 μs |     290.057 μs |     75.3269 μs |    701.250 μs |         - |         - |         - |       71424 B |
| SelectParameterById                     |    432.125 μs |     176.235 μs |     27.2726 μs |    433.400 μs |         - |         - |         - |       56112 B |
| SelectParameterRoundTripMatrix          |  3,310.120 μs |   1,729.216 μs |    449.0720 μs |  3,119.900 μs |         - |         - |         - |      399840 B |
| SelectParameterTypeMatrix               |  2,940.600 μs |     734.239 μs |    113.6243 μs |  2,988.150 μs |         - |         - |         - |      392904 B |
| SelectParameterDateCurrencyMatrix       |  2,148.720 μs |   1,832.151 μs |    475.8039 μs |  1,888.600 μs |         - |         - |         - |      265936 B |
| TypedFieldStorageMatrix                 |  7,072.300 μs |   1,136.610 μs |    175.8917 μs |  7,092.350 μs |         - |         - |         - |      817976 B |
| TypedFieldFunctionMatrix                |  5,090.150 μs |     624.101 μs |     96.5804 μs |  5,100.600 μs |         - |         - |         - |      664640 B |
| TypedFieldCalculationMatrix             |  5,507.550 μs |   1,516.914 μs |    234.7441 μs |  5,515.550 μs |         - |         - |         - |      695080 B |
| TypedFieldAndFunctionBlend              |  8,263.800 μs |   3,685.577 μs |    570.3471 μs |  8,157.200 μs |         - |         - |         - |     1094640 B |
| TypedFieldCompoundPredicateMatrix       |  3,231.325 μs |   1,587.646 μs |    245.6899 μs |  3,256.700 μs |         - |         - |         - |      412432 B |
| TypedFieldCastCalculationMatrix         |  6,177.350 μs |     384.805 μs |     59.5490 μs |  6,163.750 μs |         - |         - |         - |      780464 B |
| CastCalculationMatrix                   |  7,506.660 μs |   1,067.174 μs |    277.1418 μs |  7,345.600 μs |         - |         - |         - |      780464 B |
| TypedFieldNullComparisonMatrix          |  6,010.940 μs |   1,602.909 μs |    416.2704 μs |  6,095.800 μs |         - |         - |         - |      718896 B |
| NullComparisonMatrix                    |  6,577.175 μs |   1,365.386 μs |    211.2949 μs |  6,587.400 μs |         - |         - |         - |      718896 B |
| TypedFieldTextLengthMatrix              |  6,563.750 μs |   1,614.340 μs |    249.8209 μs |  6,569.600 μs |         - |         - |         - |      802104 B |
| TextLengthMatrix                        |  6,798.550 μs |     586.632 μs |     90.7820 μs |  6,786.550 μs |         - |         - |         - |      802104 B |
| TypedFieldTextCaseMatrix                |  6,155.700 μs |   1,547.309 μs |    239.4478 μs |  6,142.700 μs |         - |         - |         - |      723680 B |
| TextCaseMatrix                          |  5,557.125 μs |     844.509 μs |    130.6887 μs |  5,550.050 μs |         - |         - |         - |      723680 B |
| TypedFieldPredicateMatrix               |  5,025.825 μs |   1,477.698 μs |    228.6754 μs |  5,011.700 μs |         - |         - |         - |      582192 B |
| StoredProcedureCall                     |    399.980 μs |     158.516 μs |     41.1661 μs |    393.400 μs |         - |         - |         - |       12632 B |
| ExecutionPlan                           |    663.420 μs |     310.861 μs |     80.7296 μs |    652.400 μs |         - |         - |         - |       48240 B |
| ExecutionPlanSelect                     |    655.180 μs |     521.388 μs |    135.4027 μs |    613.900 μs |         - |         - |         - |       48240 B |
| ExecutionPlanJoin                       |    831.175 μs |     320.108 μs |     49.5371 μs |    830.850 μs |         - |         - |         - |       84192 B |
| ExecutionPlanDml                        |    370.300 μs |     437.833 μs |     67.7552 μs |    364.150 μs |         - |         - |         - |       31416 B |
| DebugTraceSelect                        |    493.880 μs |     218.014 μs |     56.6174 μs |    496.500 μs |         - |         - |         - |       47896 B |
| DebugTraceBatch                         |    664.875 μs |     450.643 μs |     69.7375 μs |    660.450 μs |         - |         - |         - |       88000 B |
| DebugTraceJson                          |     62.180 μs |      68.595 μs |     17.8138 μs |     63.100 μs |         - |         - |         - |         960 B |
| LastExecutionPlansHistory               |    626.850 μs |     358.182 μs |     55.4290 μs |    624.500 μs |         - |         - |         - |       59800 B |
| ParseStringAggregateWithinGroup         |     14.330 μs |      45.576 μs |     11.8358 μs |      7.350 μs |         - |         - |         - |        1144 B |
| Upsert                                  |  2,670.925 μs |     846.334 μs |    130.9711 μs |  2,659.850 μs |         - |         - |         - |      362672 B |
| MergeInsertThenUpdate                   |      6.150 μs |      12.413 μs |      1.9209 μs |      6.400 μs |         - |         - |         - |             - |
| UpsertInsertThenUpdate                  |  3,357.240 μs |     317.739 μs |     82.5159 μs |  3,397.200 μs |         - |         - |         - |      390872 B |
| StringAggregate                         |    609.860 μs |     163.073 μs |     42.3497 μs |    608.600 μs |         - |         - |         - |       58976 B |
| DateScalar                              |    164.120 μs |      78.222 μs |     20.3141 μs |    156.300 μs |         - |         - |         - |       13008 B |
| ScalarTemporalMatrix                    |  1,044.610 μs |     633.722 μs |    164.5757 μs |    989.250 μs |         - |         - |         - |      141560 B |
| MathFunctions                           |  2,358.050 μs |     308.647 μs |     47.7635 μs |  2,346.500 μs |         - |         - |         - |      419888 B |
| MathLogBaseFunction                     |    408.780 μs |     216.019 μs |     56.0996 μs |    427.600 μs |         - |         - |         - |       35464 B |
| MathLog2Function                        |    363.360 μs |     159.209 μs |     41.3461 μs |    347.000 μs |         - |         - |         - |       34384 B |
| MathPiFunction                          |    497.525 μs |     252.260 μs |     39.0375 μs |    501.600 μs |         - |         - |         - |       39744 B |
| MathRandFunction                        |    412.260 μs |     283.670 μs |     73.6681 μs |    413.700 μs |         - |         - |         - |       34784 B |
| MathRemainderFunction                   |      5.820 μs |       8.102 μs |      2.1040 μs |      6.300 μs |         - |         - |         - |             - |
| MathTruncFunction                       |      7.540 μs |      14.118 μs |      3.6665 μs |      7.100 μs |         - |         - |         - |             - |
| MathCotFunction                         |    341.950 μs |     134.400 μs |     34.9033 μs |    331.750 μs |         - |         - |         - |       34440 B |
| MySqlUtilityMathFunctions               |  1,438.100 μs |     481.953 μs |     74.5827 μs |  1,413.000 μs |         - |         - |         - |      247280 B |
| GreatestLeastModFunctions               |      6.430 μs |       8.442 μs |      2.1925 μs |      6.550 μs |         - |         - |         - |             - |
| Db2AliasMathFunctions                   |      4.360 μs |      14.502 μs |      3.7660 μs |      2.200 μs |         - |         - |         - |             - |
| FirebirdAliasMathFunctions              |      7.160 μs |       2.902 μs |      0.7537 μs |      7.100 μs |         - |         - |         - |             - |
| MathTranscendentalFunctions             |  1,219.425 μs |     181.028 μs |     28.0142 μs |  1,225.800 μs |         - |         - |         - |      274992 B |
| SqlServerMetadataFunctions              |    252.180 μs |     215.260 μs |     55.9024 μs |    270.700 μs |         - |         - |         - |       24632 B |
| ScopeIdentity                           |    220.875 μs |      78.497 μs |     12.1475 μs |    220.750 μs |         - |         - |         - |       24216 B |
| SqlServerSystemFunctions                |    317.700 μs |     159.482 μs |     24.6800 μs |    312.100 μs |         - |         - |         - |       24552 B |
| SqlServerSpecialFunctions               |    711.875 μs |     588.071 μs |     91.0047 μs |    718.600 μs |         - |         - |         - |       24288 B |
| SqlServerContextFunctions               |    275.925 μs |     370.264 μs |     57.2988 μs |    278.050 μs |         - |         - |         - |       24320 B |
| SqlServerTransactionStateFunctions      |    296.960 μs |     182.933 μs |     47.5071 μs |    305.400 μs |         - |         - |         - |       24360 B |
| SqlServerSessionFunctions               |    190.875 μs |      95.063 μs |     14.7111 μs |    194.550 μs |         - |         - |         - |       24480 B |
| StringBasicFunctions                    |    422.450 μs |     230.844 μs |     35.7233 μs |    431.900 μs |         - |         - |         - |       24240 B |
| StringUtilityFunctions                  |    263.900 μs |     242.725 μs |     63.0350 μs |    249.900 μs |         - |         - |         - |       24328 B |
| StringMetadataFunctions                 |    195.825 μs |     194.001 μs |     30.0218 μs |    191.850 μs |         - |         - |         - |       24288 B |
| StringEscape                            |      6.330 μs |       1.317 μs |      0.3421 μs |      6.450 μs |         - |         - |         - |             - |
| Translate                               |      3.770 μs |      12.790 μs |      3.3214 μs |      1.550 μs |         - |         - |         - |             - |
| FormatMessage                           |      5.340 μs |      10.370 μs |      2.6931 μs |      6.300 μs |         - |         - |         - |             - |
| IsJson                                  |      4.740 μs |       7.155 μs |      1.8582 μs |      5.500 μs |         - |         - |         - |             - |
| Format                                  |      3.360 μs |      11.089 μs |      2.8798 μs |      3.100 μs |         - |         - |         - |             - |
| ParseFamily                             |    301.040 μs |     203.313 μs |     52.7998 μs |    280.500 μs |         - |         - |         - |       24200 B |
| Soundex                                 |    218.860 μs |     194.148 μs |     50.4196 μs |    205.100 μs |         - |         - |         - |       24160 B |
| Compression                             |    149.475 μs |      75.056 μs |     11.6150 μs |    147.350 μs |         - |         - |         - |       24200 B |
| ApproxCountDistinct                     |    353.680 μs |     309.054 μs |     80.2603 μs |    352.200 μs |         - |         - |         - |       24376 B |
| PercentileAggregateFunctions            |      6.940 μs |       5.919 μs |      1.5372 μs |      7.300 μs |         - |         - |         - |             - |
| SqlServerAggregateFunctions             |    301.690 μs |     160.669 μs |     41.7251 μs |    280.550 μs |         - |         - |         - |       24504 B |
| StringAggregateOrdered                  |    798.490 μs |     387.334 μs |    100.5893 μs |    843.650 μs |         - |         - |         - |       69688 B |
| StringAggregateDistinct                 |  1,110.375 μs |     112.694 μs |     17.4395 μs |  1,111.000 μs |         - |         - |         - |       83592 B |
| StringAggregateCustomSeparator          |    666.800 μs |     382.885 μs |     59.2519 μs |    691.050 μs |         - |         - |         - |       69688 B |
| StringAggregateLargeGroup               |    682.975 μs |     372.358 μs |     57.6228 μs |    666.000 μs |         - |         - |         - |       73552 B |
| StringAggregateSummaryMatrix            |  1,389.960 μs |     381.943 μs |     99.1895 μs |  1,337.200 μs |         - |         - |         - |      201576 B |
| StringAggregateGroupCaseMatrix          |  1,290.760 μs |     330.868 μs |     85.9254 μs |  1,237.900 μs |         - |         - |         - |      156488 B |
| StringAggregationSummaryMatrix          |  1,428.060 μs |     468.065 μs |    121.5550 μs |  1,482.200 μs |         - |         - |         - |      201576 B |
| StringAggregationGroupCaseMatrix        |  1,467.270 μs |     474.850 μs |    123.3171 μs |  1,481.850 μs |         - |         - |         - |      156488 B |
| StringAggregationVariants               |  3,143.475 μs |   1,368.476 μs |    211.7732 μs |  3,223.700 μs |         - |         - |         - |      355496 B |
| ParseJsonExtract                        |     14.100 μs |      38.355 μs |      5.9355 μs |     16.250 μs |         - |         - |         - |         800 B |
| JsonInsertCast                          |    359.175 μs |      60.530 μs |      9.3671 μs |    360.550 μs |         - |         - |         - |       42784 B |
| JsonInsertCastReturnsNull               |    513.490 μs |     411.114 μs |    106.7651 μs |    504.050 μs |         - |         - |         - |       42784 B |
| JsonScalarRead                          |    563.610 μs |     209.383 μs |     54.3761 μs |    589.650 μs |         - |         - |         - |       42144 B |
| JsonPathRead                            |    452.880 μs |     314.534 μs |     81.6834 μs |    449.100 μs |         - |         - |         - |       42952 B |
| JsonMissingPathRead                     |    622.720 μs |     260.820 μs |     67.7341 μs |    610.100 μs |         - |         - |         - |       42040 B |
| JsonMissingPathReturnsNull              |    527.830 μs |     214.961 μs |     55.8247 μs |    523.050 μs |         - |         - |         - |       42040 B |
| JsonQueryRootFragment                   |      5.700 μs |      15.464 μs |      2.3930 μs |      6.550 μs |         - |         - |         - |             - |
| JsonModifyReplace                       |      6.280 μs |       3.845 μs |      0.9985 μs |      6.300 μs |         - |         - |         - |             - |
| JsonTypedFieldMatrix                    |  6,741.600 μs |   1,284.925 μs |    198.8435 μs |  6,795.400 μs |         - |         - |         - |      705624 B |
| JsonEachFromArray                       |      6.475 μs |       9.777 μs |      1.5130 μs |      6.950 μs |         - |         - |         - |             - |
| JsonEachFromObject                      |      6.400 μs |       4.508 μs |      0.6976 μs |      6.250 μs |         - |         - |         - |             - |
| JsonTreeStructure                       |      6.110 μs |      11.786 μs |      3.0607 μs |      6.650 μs |         - |         - |         - |             - |
| OpenJsonArray                           |      9.340 μs |      10.470 μs |      2.7190 μs |      8.300 μs |         - |         - |         - |             - |
| CreateTableWithFK                       |  1,599.675 μs |     267.437 μs |     41.3861 μs |  1,591.450 μs |         - |         - |         - |      324408 B |
| CreateTableWithFKInsert                 |  1,734.025 μs |     220.141 μs |     34.0670 μs |  1,731.500 μs |         - |         - |         - |      324520 B |
| InsertInTableWithFK                     |  1,796.620 μs |     709.222 μs |    184.1827 μs |  1,711.100 μs |         - |         - |         - |      324520 B |
| DropTable                               |    981.920 μs |     515.520 μs |    133.8788 μs |    998.700 μs |         - |         - |         - |      180976 B |
| TempTableCreateAndUse                   |  2,293.550 μs |   1,219.982 μs |    188.7936 μs |  2,212.450 μs |         - |         - |         - |      339736 B |
| TempTableCrossConnectionIsolation       |  1,748.150 μs |     822.408 μs |    213.5768 μs |  1,758.850 μs |         - |         - |         - |      216672 B |
| ResetVolatileData                       |     84.820 μs |     143.153 μs |     37.1763 μs |     95.800 μs |         - |         - |         - |       18896 B |
| ResetAllVolatileData                    |     93.225 μs |     126.789 μs |     19.6208 μs |     97.650 μs |         - |         - |         - |       18928 B |
| ConnectionReopenAfterClose              |     66.570 μs |     108.831 μs |     28.2630 μs |     70.450 μs |         - |         - |         - |       17896 B |
| FluentSchemaBuild                       |      6.900 μs |       8.692 μs |      2.2572 μs |      7.700 μs |         - |         - |         - |         216 B |
| FluentSeed100                           |     29.540 μs |      38.544 μs |     10.0096 μs |     28.600 μs |         - |         - |         - |        8040 B |
| FluentSeed1000                          |    113.450 μs |      83.080 μs |     12.8568 μs |    107.500 μs |         - |         - |         - |       80040 B |
| FluentScenarioCompose                   |     19.050 μs |      36.495 μs |      5.6477 μs |     21.250 μs |         - |         - |         - |        1320 B |
| SchemaSnapshotExport                    |     46.570 μs |      98.190 μs |     25.4995 μs |     42.150 μs |         - |         - |         - |        1960 B |
| SchemaSnapshotToJson                    |     35.600 μs |      99.876 μs |     15.4560 μs |     35.400 μs |         - |         - |         - |         280 B |
| SchemaSnapshotLoadJson                  |     13.600 μs |      17.807 μs |      2.7556 μs |     14.350 μs |         - |         - |         - |         368 B |
| SchemaSnapshotApply                     |     38.600 μs |      72.376 μs |     11.2003 μs |     39.750 μs |         - |         - |         - |        1960 B |
| SchemaSnapshotRoundTrip                 |    164.610 μs |     171.126 μs |     44.4408 μs |    170.850 μs |         - |         - |         - |        3680 B |
| SchemaSnapshotCompare                   |     92.400 μs |     181.935 μs |     28.1547 μs |     90.100 μs |         - |         - |         - |        7624 B |
| TemporalCurrentTimestamp                |    156.380 μs |     149.952 μs |     38.9420 μs |    167.700 μs |         - |         - |         - |       13008 B |
| TemporalDateAdd                         |    522.720 μs |     300.330 μs |     77.9947 μs |    547.500 μs |         - |         - |         - |       41112 B |
| TemporalNowWhere                        |    231.240 μs |     149.618 μs |     38.8552 μs |    250.700 μs |         - |         - |         - |       18272 B |
| TemporalNowOrderBy                      |    620.125 μs |     299.266 μs |     46.3117 μs |    634.950 μs |         - |         - |         - |       56160 B |
| TemporalFieldMatrix                     |  5,477.275 μs |     964.536 μs |    149.2630 μs |  5,501.850 μs |         - |         - |         - |      661656 B |
| TemporalComparisonMatrix                |  7,168.275 μs |   1,030.143 μs |    159.4157 μs |  7,207.750 μs |         - |         - |         - |      608304 B |
| TemporalArithmeticMatrix                |  6,244.575 μs |   1,630.098 μs |    252.2594 μs |  6,287.050 μs |         - |         - |         - |      695144 B |
| TemporalDateTrunc                       |      6.660 μs |       6.843 μs |      1.7771 μs |      6.600 μs |         - |         - |         - |             - |
| TemporalTimeZoneOffset                  |      4.580 μs |      13.631 μs |      3.5401 μs |      2.700 μs |         - |         - |         - |             - |
| TemporalFromParts                       |      6.040 μs |      11.519 μs |      2.9913 μs |      6.600 μs |         - |         - |         - |             - |
| TemporalEndOfMonth                      |      5.970 μs |       8.625 μs |      2.2399 μs |      6.550 μs |         - |         - |         - |             - |
| TemporalDateDiffBig                     |      4.975 μs |      12.242 μs |      1.8945 μs |      5.800 μs |         - |         - |         - |             - |
| SavepointCreate                         |     86.875 μs |      19.780 μs |      3.0609 μs |     86.950 μs |         - |         - |         - |        3712 B |
| RollbackToSavepoint                     |  2,005.550 μs |     169.412 μs |     26.2167 μs |  2,006.150 μs |         - |         - |         - |      297464 B |
| ReleaseSavepoint                        |    118.950 μs |     148.775 μs |     38.6363 μs |    106.150 μs |         - |         - |         - |        7224 B |
| NestedSavepointFlow                     |  2,853.070 μs |     961.423 μs |    249.6785 μs |  2,805.350 μs |         - |         - |         - |      334840 B |
| TransactionCommit                       |  1,668.350 μs |     185.734 μs |     28.7426 μs |  1,666.850 μs |         - |         - |         - |      263528 B |
| TransactionRollback                     |  2,186.875 μs |     444.032 μs |     68.7145 μs |  2,184.800 μs |         - |         - |         - |      260128 B |
| TransactionalUpdateDeleteCommit         |  2,651.950 μs |   1,466.859 μs |    380.9386 μs |  2,434.850 μs |         - |         - |         - |      398440 B |
| ParameterTransactionCommit              |  5,138.300 μs |   2,077.321 μs |    539.4737 μs |  4,775.700 μs |         - |         - |         - |      605664 B |
| ParameterTransactionRollback            |  2,255.350 μs |     614.309 μs |     95.0650 μs |  2,251.750 μs |         - |         - |         - |      339120 B |
| TempTableRollback                       |  1,311.225 μs |     495.397 μs |     76.6633 μs |  1,346.000 μs |         - |         - |         - |      183000 B |
