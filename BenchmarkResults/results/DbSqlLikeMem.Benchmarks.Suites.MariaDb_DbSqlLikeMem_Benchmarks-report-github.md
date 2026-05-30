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
| CteSimple                               |    741.425 μs |     107.663 μs |     16.6610 μs |    743.050 μs |         - |         - |         - |       62704 B |
| SelectCteSimple                         |    774.760 μs |     460.109 μs |    119.4887 μs |    761.300 μs |         - |         - |         - |       62704 B |
| WindowRowNumber                         |    809.925 μs |     202.407 μs |     31.3227 μs |    805.150 μs |         - |         - |         - |       69616 B |
| WindowLag                               |    899.460 μs |     332.195 μs |     86.2701 μs |    911.900 μs |         - |         - |         - |       76176 B |
| SelectExistsPredicate                   |  1,064.075 μs |     239.254 μs |     37.0249 μs |  1,054.450 μs |         - |         - |         - |      149376 B |
| SelectNotExistsPredicate                |  1,168.420 μs |     492.819 μs |    127.9836 μs |  1,224.400 μs |         - |         - |         - |      145952 B |
| SelectLeftJoinAntiJoin                  |  1,296.370 μs |     447.413 μs |    116.1917 μs |  1,283.150 μs |         - |         - |         - |      220216 B |
| SelectCorrelatedCount                   |  1,963.900 μs |     745.769 μs |    193.6738 μs |  1,908.700 μs |         - |         - |         - |      212640 B |
| SelectScalarCaseMatrix                  |  2,303.960 μs |   1,067.538 μs |    277.2362 μs |  2,225.400 μs |         - |         - |         - |      359840 B |
| GroupByHaving                           |  1,454.420 μs |     982.390 μs |    255.1236 μs |  1,300.700 μs |         - |         - |         - |      206184 B |
| SelectGroupByHaving                     |  1,027.375 μs |     292.012 μs |     45.1892 μs |  1,012.650 μs |         - |         - |         - |      206184 B |
| UnionAllProjection                      |  1,048.340 μs |     567.075 μs |    147.2675 μs |    963.600 μs |         - |         - |         - |      104288 B |
| SelectUnionAllProjection                |  1,076.000 μs |     545.287 μs |    141.6092 μs |  1,032.500 μs |         - |         - |         - |      104288 B |
| UnionDistinctProjection                 |  1,069.150 μs |     317.999 μs |     49.2107 μs |  1,073.450 μs |         - |         - |         - |      115768 B |
| SelectUnionDistinctProjection           |  1,068.100 μs |     290.166 μs |     75.3551 μs |  1,062.200 μs |         - |         - |         - |      115768 B |
| DistinctProjection                      |    564.125 μs |     240.156 μs |     37.1644 μs |    578.950 μs |         - |         - |         - |       56920 B |
| SelectDistinctProjection                |    535.480 μs |     267.416 μs |     69.4470 μs |    520.000 μs |         - |         - |         - |       56920 B |
| MultiJoinAggregate                      |  1,803.225 μs |     380.016 μs |     58.8080 μs |  1,818.600 μs |         - |         - |         - |      283296 B |
| SelectMultiJoinAggregate                |  1,474.825 μs |     360.533 μs |     55.7929 μs |  1,457.000 μs |         - |         - |         - |      283296 B |
| SelectScalarSubquery                    |  1,004.150 μs |     524.626 μs |     81.1865 μs |  1,027.600 μs |         - |         - |         - |       77744 B |
| SelectInSubquery                        |  1,086.330 μs |     482.221 μs |    125.2312 μs |  1,017.450 μs |         - |         - |         - |      128024 B |
| SelectNotInSubquery                     |  1,285.075 μs |     542.918 μs |     84.0171 μs |  1,319.450 μs |         - |         - |         - |      131048 B |
| SelectBetweenLikeOrderByMatrix          |    866.100 μs |     337.117 μs |     52.1692 μs |    871.700 μs |         - |         - |         - |       83656 B |
| CrossApplyProjection                    |  1,836.700 μs |     757.159 μs |    196.6318 μs |  1,721.600 μs |         - |         - |         - |      213160 B |
| SelectCrossApplyProjection              |  1,660.720 μs |     434.956 μs |    112.9568 μs |  1,609.200 μs |         - |         - |         - |      213160 B |
| OuterApplyProjection                    |  1,575.430 μs |     916.276 μs |    237.9540 μs |  1,601.350 μs |         - |         - |         - |      157072 B |
| SelectOuterApplyProjection              |  1,307.500 μs |     359.941 μs |     93.4755 μs |  1,338.300 μs |         - |         - |         - |      157072 B |
| PagedNameProjection                     |    700.400 μs |     204.585 μs |     53.1300 μs |    691.200 μs |         - |         - |         - |       69408 B |
| SelectPagedNameProjection               |    581.100 μs |     257.731 μs |     39.8841 μs |    588.850 μs |         - |         - |         - |       69408 B |
| ParseSimpleSelect                       |     15.760 μs |      39.021 μs |     10.1338 μs |     17.200 μs |         - |         - |         - |         360 B |
| ParseComplexJoin                        |     17.830 μs |      55.522 μs |     14.4190 μs |      9.150 μs |         - |         - |         - |        2184 B |
| ParseInsertReturning                    |     11.400 μs |      19.193 μs |      4.9845 μs |     10.400 μs |         - |         - |         - |        1040 B |
| ParseOnConflictDoUpdate                 |     17.920 μs |      15.725 μs |      4.0837 μs |     19.700 μs |         - |         - |         - |        1616 B |
| ParseAutoDialectTopLimitFetch           |     11.100 μs |      31.199 μs |      4.8280 μs |     12.750 μs |         - |         - |         - |         648 B |
| PivotCount                              |    936.640 μs |     390.255 μs |    101.3481 μs |    919.200 μs |         - |         - |         - |       60440 B |
| SelectPivotCount                        |    798.140 μs |     198.622 μs |     51.5816 μs |    797.100 μs |         - |         - |         - |       60440 B |
| ReturningInsert                         |  1,526.525 μs |     196.138 μs |     30.3525 μs |  1,533.800 μs |         - |         - |         - |      243464 B |
| BatchReturningInsert                    |  1,933.075 μs |     470.096 μs |     72.7479 μs |  1,930.050 μs |         - |         - |         - |      243464 B |
| ReturningUpdate                         |  2,546.325 μs |     615.014 μs |     95.1740 μs |  2,549.700 μs |         - |         - |         - |      356704 B |
| MergeBasic                              |  2,387.775 μs |     173.742 μs |     26.8867 μs |  2,380.650 μs |         - |         - |         - |      362712 B |
| RelationalComposite                     | 16,697.000 μs |   4,293.643 μs |    664.4459 μs | 16,824.150 μs |         - |         - |         - |     2743800 B |
| SelectRelationalComposite               | 21,485.340 μs |   8,001.295 μs |  2,077.9110 μs | 21,543.400 μs |         - |         - |         - |     2743800 B |
| SelectApplyProjection                   |  2,465.870 μs |     945.783 μs |    245.6168 μs |  2,422.350 μs |         - |         - |         - |      369352 B |
| SelectWindowFunctions                   |  2,115.000 μs |     681.114 μs |    105.4032 μs |  2,123.900 μs |         - |         - |         - |      221032 B |
| SelectScalarSubqueryCaseMatrix          |  2,559.725 μs |     340.562 μs |     52.7023 μs |  2,556.650 μs |         - |         - |         - |      359840 B |
| SelectRangeAndPivot                     |  3,805.150 μs |     524.002 μs |     81.0898 μs |  3,785.000 μs |         - |         - |         - |      654632 B |
| InListPredicate                         |    737.120 μs |     261.654 μs |     67.9506 μs |    725.600 μs |         - |         - |         - |       71400 B |
| BetweenPredicate                        |    702.680 μs |     570.170 μs |    148.0714 μs |    653.300 μs |         - |         - |         - |       65376 B |
| LikePredicate                           |    887.700 μs |     503.478 μs |    130.7516 μs |    868.200 μs |         - |         - |         - |       72776 B |
| NotLikePredicate                        |    667.900 μs |     286.912 μs |     44.3999 μs |    682.550 μs |         - |         - |         - |       74880 B |
| NotEqualPredicate                       |    952.040 μs |     327.796 μs |     85.1275 μs |    942.300 μs |         - |         - |         - |       74248 B |
| EqualPredicate                          |    982.475 μs |     842.470 μs |    130.3731 μs |  1,002.050 μs |         - |         - |         - |       73488 B |
| GreaterThanPredicate                    |    648.050 μs |     236.944 μs |     36.6673 μs |    654.900 μs |         - |         - |         - |       65640 B |
| LessThanPredicate                       |    693.725 μs |     293.191 μs |     45.3717 μs |    675.950 μs |         - |         - |         - |       65640 B |
| GreaterThanOrEqualPredicate             |    727.850 μs |     574.558 μs |     88.9135 μs |    751.650 μs |         - |         - |         - |       65848 B |
| LessThanOrEqualPredicate                |    769.420 μs |     342.433 μs |     88.9286 μs |    718.000 μs |         - |         - |         - |       65848 B |
| NotInSubqueryNull                       | 53,018.325 μs | 555,102.144 μs | 85,902.6712 μs | 14,266.900 μs | 4000.0000 | 4000.0000 | 2000.0000 | 12683868360 B |
| SelectInListPredicate                   |    729.280 μs |     294.244 μs |     76.4141 μs |    694.800 μs |         - |         - |         - |       71400 B |
| SelectBetweenPredicate                  |    671.820 μs |     361.713 μs |     93.9356 μs |    674.100 μs |         - |         - |         - |       65376 B |
| SelectLikePredicate                     |    868.675 μs |     415.093 μs |     64.2361 μs |    896.950 μs |         - |         - |         - |       72776 B |
| SelectNotLikePredicate                  |    956.750 μs |     587.042 μs |    152.4530 μs |    942.150 μs |         - |         - |         - |       74880 B |
| SelectNotEqualPredicate                 |    999.000 μs |     394.719 μs |     61.0832 μs |    995.550 μs |         - |         - |         - |       74248 B |
| SelectEqualPredicate                    |    769.775 μs |     555.584 μs |     85.9773 μs |    768.600 μs |         - |         - |         - |       73488 B |
| SelectGreaterThanPredicate              |    755.020 μs |     336.772 μs |     87.4586 μs |    711.500 μs |         - |         - |         - |       65640 B |
| SelectLessThanPredicate                 |    609.770 μs |     196.434 μs |     51.0133 μs |    590.550 μs |         - |         - |         - |       65640 B |
| SelectGreaterThanOrEqualPredicate       |    612.180 μs |     386.147 μs |    100.2811 μs |    592.600 μs |         - |         - |         - |       65848 B |
| SelectLessThanOrEqualPredicate          |    655.400 μs |     320.623 μs |     49.6167 μs |    666.750 μs |         - |         - |         - |       65848 B |
| SelectNotInSubqueryNull                 | 49,526.525 μs | 518,416.638 μs | 80,225.5485 μs | 13,410.150 μs | 4000.0000 | 4000.0000 | 2000.0000 | 12683868360 B |
| SelectBetweenLikeOrderBy                |  1,073.450 μs |     498.957 μs |     77.2141 μs |  1,079.450 μs |         - |         - |         - |       83656 B |
| CteMaterializedHint                     |      9.170 μs |       4.600 μs |      1.1946 μs |      8.650 μs |         - |         - |         - |             - |
| SelectCteMaterializedHint               |      6.160 μs |       9.324 μs |      2.4214 μs |      7.100 μs |         - |         - |         - |             - |
| DistinctOnProjection                    |      5.180 μs |      11.741 μs |      3.0491 μs |      6.200 μs |         - |         - |         - |             - |
| SelectDistinctOnProjection              |      4.320 μs |      13.946 μs |      3.6217 μs |      2.000 μs |         - |         - |         - |             - |
| OrderByNameMatrix                       |    624.000 μs |     402.842 μs |     62.3402 μs |    625.250 μs |         - |         - |         - |       66432 B |
| SelectOrderByName                       |    430.100 μs |     400.257 μs |    103.9454 μs |    361.800 μs |         - |         - |         - |       66432 B |
| SelectOrderByNameMatrix                 |    710.520 μs |     499.738 μs |    129.7803 μs |    712.100 μs |         - |         - |         - |       66432 B |
| OrderByOrdinalMatrix                    |    737.740 μs |     255.149 μs |     66.2613 μs |    724.000 μs |         - |         - |         - |       74496 B |
| SelectOrderByOrdinal                    |  1,236.740 μs |     336.289 μs |     87.3332 μs |  1,264.000 μs |         - |         - |         - |       74496 B |
| SelectOrderByOrdinalMatrix              |    888.900 μs |     727.373 μs |    188.8965 μs |    828.400 μs |         - |         - |         - |       74496 B |
| OrderByNameDescendingMatrix             |    617.675 μs |     441.435 μs |     68.3125 μs |    625.650 μs |         - |         - |         - |       66952 B |
| SelectOrderByNameDescending             |    565.460 μs |     232.011 μs |     60.2525 μs |    573.000 μs |         - |         - |         - |       66952 B |
| SelectOrderByNameDescendingMatrix       |    669.100 μs |     529.412 μs |    137.4867 μs |    608.200 μs |         - |         - |         - |       66952 B |
| NamePaginationMatrix                    |    943.000 μs |     223.212 μs |     34.5422 μs |    948.050 μs |         - |         - |         - |      105456 B |
| SelectNamePaginationMatrix              |  1,148.720 μs |     552.372 μs |    143.4491 μs |  1,060.000 μs |         - |         - |         - |      105456 B |
| GroupByNameInitialMatrix                |  3,706.440 μs |     985.879 μs |    256.0296 μs |  3,714.400 μs |         - |         - |         - |      333192 B |
| SelectGroupByNameInitialMatrix          |  4,123.750 μs |   1,240.642 μs |    322.1907 μs |  4,128.050 μs |         - |         - |         - |      333192 B |
| GroupByNameHavingMatrix                 |  1,258.280 μs |     247.333 μs |     64.2317 μs |  1,249.800 μs |         - |         - |         - |      103584 B |
| SelectGroupByNameHaving                 |    964.920 μs |     478.176 μs |    124.1809 μs |    952.700 μs |         - |         - |         - |      103584 B |
| SelectGroupByNameHavingMatrix           |    896.125 μs |     124.328 μs |     19.2400 μs |    895.350 μs |         - |         - |         - |      103584 B |
| GroupByOrdinalMatrix                    |  1,087.475 μs |     401.785 μs |     62.1767 μs |  1,094.850 μs |         - |         - |         - |      143504 B |
| SelectGroupByOrdinal                    |  1,263.820 μs |     557.869 μs |    144.8768 μs |  1,338.200 μs |         - |         - |         - |      143504 B |
| SelectGroupByOrdinalMatrix              |  1,063.320 μs |     397.195 μs |    103.1503 μs |  1,076.800 μs |         - |         - |         - |      143504 B |
| DistinctOrderByOrdinalMatrix            |    948.750 μs |     700.399 μs |    181.8914 μs |    901.250 μs |         - |         - |         - |       74848 B |
| SelectDistinctOrderByOrdinal            |    584.175 μs |     255.479 μs |     39.5356 μs |    569.650 μs |         - |         - |         - |       74848 B |
| SelectDistinctOrderByOrdinalMatrix      |    832.420 μs |     493.257 μs |    128.0972 μs |    771.300 μs |         - |         - |         - |       74848 B |
| DistinctLikeOrderByOrdinalMatrix        |  1,019.840 μs |     510.132 μs |    132.4797 μs |  1,067.700 μs |         - |         - |         - |       88536 B |
| SelectDistinctLikeOrderByOrdinal        |    931.100 μs |     406.650 μs |    105.6058 μs |    892.000 μs |         - |         - |         - |       88536 B |
| SelectDistinctLikeOrderByOrdinalMatrix  |    768.675 μs |     348.266 μs |     53.8946 μs |    787.000 μs |         - |         - |         - |       88536 B |
| JoinTypedExpressionMatrix               |  3,925.625 μs |     406.575 μs |     62.9180 μs |  3,902.200 μs |         - |         - |         - |      455272 B |
| JoinNullAggregateMatrix                 |  3,246.850 μs |     885.855 μs |    137.0870 μs |  3,202.300 μs |         - |         - |         - |      452712 B |
| JoinCastNullMatrix                      |  2,609.000 μs |     316.290 μs |     48.9462 μs |  2,629.000 μs |         - |         - |         - |      411232 B |
| JoinCastTextComparisonMatrix            |  3,969.080 μs |   1,321.999 μs |    343.3188 μs |  3,823.300 μs |         - |         - |         - |      447144 B |
| JoinHavingCastMatrix                    |  4,790.200 μs |   1,438.466 μs |    373.5651 μs |  4,725.000 μs |         - |         - |         - |      438520 B |
| JoinLengthNumericMatrix                 |  3,596.375 μs |   1,317.966 μs |    203.9567 μs |  3,514.250 μs |         - |         - |         - |      479016 B |
| JoinTextCaseLengthMatrix                |  3,032.900 μs |     380.742 μs |     58.9202 μs |  3,006.700 μs |         - |         - |         - |      452696 B |
| JoinDistinctCaseMatrix                  |  1,897.275 μs |     263.894 μs |     40.8378 μs |  1,883.100 μs |         - |         - |         - |      353432 B |
| JoinDistinctHavingMatrix                |  2,442.500 μs |     724.530 μs |    188.1580 μs |  2,435.400 μs |         - |         - |         - |      439928 B |
| SelectJoinTypedExpressionMatrix         |  3,838.550 μs |     773.860 μs |    119.7557 μs |  3,883.700 μs |         - |         - |         - |      455272 B |
| SelectJoinNullAggregateMatrix           |  2,696.175 μs |     288.532 μs |     44.6507 μs |  2,678.450 μs |         - |         - |         - |      452712 B |
| SelectJoinCastNullMatrix                |  3,603.540 μs |   1,991.397 μs |    517.1595 μs |  3,439.900 μs |         - |         - |         - |      411232 B |
| SelectJoinCastTextComparisonMatrix      |  3,426.975 μs |   2,044.916 μs |    316.4530 μs |  3,296.450 μs |         - |         - |         - |      447144 B |
| SelectJoinHavingCastMatrix              |  4,755.080 μs |   1,148.778 μs |    298.3339 μs |  4,835.500 μs |         - |         - |         - |      438520 B |
| SelectJoinLengthNumericMatrix           |  4,375.540 μs |   1,185.512 μs |    307.8736 μs |  4,263.400 μs |         - |         - |         - |      479016 B |
| SelectJoinTextCaseLengthMatrix          |  3,718.400 μs |     736.850 μs |    114.0283 μs |  3,744.750 μs |         - |         - |         - |      452696 B |
| SelectJoinDistinctCaseMatrix            |  2,609.310 μs |   1,016.753 μs |    264.0475 μs |  2,525.150 μs |         - |         - |         - |      353432 B |
| SelectJoinDistinctHavingMatrix          |  4,078.725 μs |     870.581 μs |    134.7233 μs |  4,093.950 μs |         - |         - |         - |      439928 B |
| SelectJoinTemporalMatrix                |  2,778.600 μs |     702.010 μs |    108.6368 μs |  2,760.100 μs |         - |         - |         - |      367472 B |
| SelectJoinWindowMatrix                  |  1,908.640 μs |     711.147 μs |    184.6825 μs |  1,845.300 μs |         - |         - |         - |      328608 B |
| SelectJoinWindowTemporalMatrix          |  2,762.200 μs |     776.793 μs |    120.2095 μs |  2,781.350 μs |         - |         - |         - |      393824 B |
| SelectJoinWindowAggregateTemporalMatrix |  3,683.025 μs |     385.576 μs |     59.6683 μs |  3,692.250 μs |         - |         - |         - |      511680 B |
| StringSplitProjection                   |      5.680 μs |      15.202 μs |      3.9480 μs |      5.800 μs |         - |         - |         - |             - |
| SelectStringSplitFunction               |      5.270 μs |      14.326 μs |      3.7205 μs |      3.650 μs |         - |         - |         - |             - |
| ForJsonPathProjection                   |      4.400 μs |      13.441 μs |      3.4907 μs |      2.600 μs |         - |         - |         - |             - |
| SelectForJsonPath                       |      6.180 μs |       9.693 μs |      2.5173 μs |      7.300 μs |         - |         - |         - |             - |
| JoinWindowTemporalMatrix                |  2,415.225 μs |   1,067.655 μs |    165.2208 μs |  2,380.800 μs |         - |         - |         - |      393824 B |
| JoinTemporalMatrix                      |  3,135.950 μs |   1,369.408 μs |    211.9174 μs |  3,085.900 μs |         - |         - |         - |      367472 B |
| JoinWindowMatrix                        |  2,005.625 μs |     315.149 μs |     48.7697 μs |  2,015.550 μs |         - |         - |         - |      328608 B |
| JoinWindowAggregateTemporalMatrix       |  4,298.200 μs |   1,177.088 μs |    182.1557 μs |  4,348.750 μs |         - |         - |         - |      511680 B |
| ApplyTemporalComposite                  |  6,848.725 μs |     397.464 μs |     61.5080 μs |  6,844.100 μs |         - |         - |         - |     1010936 B |
| SelectApplyTemporalComposite            | 30,134.825 μs | 175,428.033 μs | 27,147.6823 μs | 17,188.650 μs |         - |         - |         - |     1010936 B |
| ApplyWindowTemporalComposite            | 19,257.800 μs |  23,279.018 μs |  6,045.4871 μs | 17,029.600 μs |         - |         - |         - |     1091040 B |
| SelectApplyWindowTemporalComposite      | 13,827.230 μs |   2,996.908 μs |    778.2875 μs | 13,986.850 μs |         - |         - |         - |     1091040 B |
| PartitionPruningSelect                  |  1,016.420 μs |     269.519 μs |     69.9932 μs |  1,038.200 μs |         - |         - |         - |       91808 B |
| SelectPartitionPruning                  |    890.440 μs |     394.372 μs |    102.4172 μs |    931.600 μs |         - |         - |         - |       91808 B |
| WindowLead                              |  1,383.700 μs |      45.259 μs |     11.7535 μs |  1,386.900 μs |         - |         - |         - |       76200 B |
| WindowRankDenseRank                     |  3,281.480 μs |   1,001.273 μs |    260.0275 μs |  3,117.600 μs |         - |         - |         - |      200768 B |
| WindowFirstLastValue                    |  2,335.275 μs |   1,221.649 μs |    189.0516 μs |  2,314.000 μs |         - |         - |         - |      137408 B |
| WindowNtile                             |  1,052.800 μs |     296.465 μs |     45.8783 μs |  1,072.050 μs |         - |         - |         - |      109024 B |
| WindowPercentRankCumeDist               |  2,783.330 μs |     836.823 μs |    217.3202 μs |  2,704.950 μs |         - |         - |         - |      167528 B |
| WindowNthValue                          |  1,487.100 μs |     268.056 μs |     41.4820 μs |  1,478.950 μs |         - |         - |         - |      111096 B |
| SelectWindowRankDenseRank               |  3,204.180 μs |     903.497 μs |    234.6353 μs |  3,269.800 μs |         - |         - |         - |      200768 B |
| SelectWindowFirstLastValue              |  2,190.300 μs |     815.347 μs |    126.1758 μs |  2,186.800 μs |         - |         - |         - |      137408 B |
| SelectWindowNtile                       |  1,540.270 μs |     927.650 μs |    240.9078 μs |  1,398.550 μs |         - |         - |         - |      109024 B |
| SelectWindowPercentRankCumeDist         |  1,401.900 μs |     264.453 μs |     40.9243 μs |  1,402.400 μs |         - |         - |         - |      167528 B |
| SelectWindowNthValue                    |  1,498.640 μs |     740.745 μs |    192.3692 μs |  1,527.900 μs |         - |         - |         - |      111096 B |
| InsertBatch10                           |  6,404.525 μs |   1,670.563 μs |    258.5215 μs |  6,331.550 μs |         - |         - |         - |      596736 B |
| BatchInsert10                           |  1,937.260 μs |   1,249.786 μs |    324.5656 μs |  1,719.000 μs |         - |         - |         - |      353528 B |
| BatchInsert100                          |  8,649.240 μs |  11,999.811 μs |  3,116.3128 μs |  7,916.600 μs |         - |         - |         - |     1248688 B |
| BatchMixedReadWrite                     |  2,322.450 μs |   1,041.293 μs |    161.1413 μs |  2,264.300 μs |         - |         - |         - |      360168 B |
| BatchScalar                             |  2,785.500 μs |   3,228.023 μs |    838.3074 μs |  2,324.400 μs |         - |         - |         - |      346488 B |
| BatchNonQuery                           |  2,650.075 μs |     694.102 μs |    107.4130 μs |  2,658.200 μs |         - |         - |         - |      339792 B |
| BatchReaderMultiResult                  |  2,846.800 μs |   1,003.656 μs |    260.6463 μs |  2,713.300 μs |         - |         - |         - |      344232 B |
| BatchTransactionControl                 |  2,565.260 μs |   3,226.145 μs |    837.8197 μs |  2,081.200 μs |         - |         - |         - |      272464 B |
| ParseMultiStatementBatch                |     20.650 μs |      28.118 μs |      7.3021 μs |     19.650 μs |         - |         - |         - |        2488 B |
| RowCountInBatch                         |  2,018.550 μs |   1,486.733 μs |    230.0736 μs |  1,928.600 μs |         - |         - |         - |      285512 B |
| BatchRowCountInBatch                    |  1,991.450 μs |   1,340.390 μs |    207.4268 μs |  1,961.300 μs |         - |         - |         - |      285512 B |
| RowCountAfterInsert                     |  1,613.750 μs |   1,003.990 μs |    155.3686 μs |  1,600.250 μs |         - |         - |         - |      240344 B |
| RowCountAfterUpdate                     |  1,849.600 μs |     598.148 μs |     92.5640 μs |  1,836.350 μs |         - |         - |         - |      298048 B |
| RowCountAfterSelect                     |    355.100 μs |     317.985 μs |     49.2086 μs |    352.800 μs |         - |         - |         - |       44072 B |
| ConnectionOpen                          |     85.440 μs |     126.400 μs |     32.8256 μs |     85.300 μs |         - |         - |         - |       17432 B |
| CreateSchema                            |  1,100.400 μs |     637.847 μs |    165.6467 μs |  1,022.800 μs |         - |         - |         - |      180984 B |
| CreateTable                             |  1,433.725 μs |     774.577 μs |    119.8666 μs |  1,461.100 μs |         - |         - |         - |      180984 B |
| InsertSingle                            |  2,881.075 μs |   1,200.925 μs |    185.8445 μs |  2,828.500 μs |         - |         - |         - |      302880 B |
| InsertCustomStartId                     |  3,509.280 μs |   1,097.415 μs |    284.9951 μs |  3,414.400 μs |         - |         - |         - |      421592 B |
| InsertDefaultColumns                    |  3,336.200 μs |     939.495 μs |    145.3878 μs |  3,293.650 μs |         - |         - |         - |      326912 B |
| InsertNullableColumns                   |  2,847.300 μs |   2,746.914 μs |    425.0880 μs |  2,668.850 μs |         - |         - |         - |      176904 B |
| InsertNotNullWithoutDefault             |    976.750 μs |     993.504 μs |    153.7459 μs |    959.200 μs |         - |         - |         - |       87832 B |
| CheckConstraintsValidInsert             |  3,457.020 μs |   1,477.954 μs |    383.8200 μs |  3,241.600 μs |         - |         - |         - |      237808 B |
| CheckConstraintsInvalidInsert           |  2,326.500 μs |     888.467 μs |    230.7321 μs |  2,226.900 μs |         - |         - |         - |      167512 B |
| CheckConstraintsInvalidUpdate           |  3,939.040 μs |     334.234 μs |     86.7995 μs |  3,913.000 μs |         - |         - |         - |      268072 B |
| InsertBatch100                          | 24,806.175 μs |   4,489.743 μs |    694.7926 μs | 24,860.200 μs |         - |         - |         - |     3558760 B |
| InsertBatch100Parallel                  | 30,451.750 μs |  24,277.329 μs |  3,756.9435 μs | 30,116.850 μs |         - |         - |         - |     5435512 B |
| SelectByPk                              |    596.880 μs |     277.539 μs |     72.0761 μs |    632.000 μs |         - |         - |         - |       48720 B |
| SelectJoin                              |  1,160.620 μs |     712.134 μs |    184.9389 μs |  1,137.300 μs |         - |         - |         - |      105576 B |
| SelectJoinCount                         |  1,061.825 μs |     256.176 μs |     39.6435 μs |  1,064.550 μs |         - |         - |         - |      105576 B |
| AllRowsCount                            |    993.480 μs |     448.180 μs |    116.3909 μs |    976.400 μs |         - |         - |         - |       87800 B |
| SelectAllRowsCount                      |    815.000 μs |     512.219 μs |    133.0217 μs |    779.700 μs |         - |         - |         - |       87800 B |
| AllRowsSnapshot                         |    917.350 μs |     295.231 μs |     76.6706 μs |    893.150 μs |         - |         - |         - |       97512 B |
| SelectAllRowsSnapshot                   |  1,104.930 μs |     328.319 μs |     85.2634 μs |  1,120.050 μs |         - |         - |         - |       97512 B |
| UpdateByPk                              |  2,652.275 μs |     302.114 μs |     46.7524 μs |  2,668.100 μs |         - |         - |         - |      356704 B |
| UpdateDeleteRoundTrip                   |  3,229.125 μs |     326.126 μs |     50.4684 μs |  3,242.000 μs |         - |         - |         - |      404728 B |
| ParameterUpdateDeleteRoundTrip          |  3,173.650 μs |     768.035 μs |    118.8543 μs |  3,172.750 μs |         - |         - |         - |      404896 B |
| DeleteByPk                              |  3,086.200 μs |     695.477 μs |    107.6258 μs |  3,063.250 μs |         - |         - |         - |      352104 B |
| ParameterProjection                     |  3,031.510 μs |     321.478 μs |     83.4869 μs |  3,053.250 μs |         - |         - |         - |      367168 B |
| ParameterInsertSingle                   |  2,917.350 μs |     843.833 μs |    130.5841 μs |  2,931.800 μs |         - |         - |         - |      304432 B |
| ParameterInsertRoundTrip                |  5,947.160 μs |     405.045 μs |    105.1890 μs |  5,882.300 μs |         - |         - |         - |      604272 B |
| ParameterInsertNullRoundTrip            |  4,743.700 μs |     684.975 μs |    106.0006 μs |  4,787.500 μs |         - |         - |         - |      399704 B |
| ParameterSelectByNameMatrix             |  1,056.210 μs |     347.114 μs |     90.1444 μs |  1,038.950 μs |         - |         - |         - |       71424 B |
| ParameterSelectByIdMatrix               |    807.175 μs |     445.057 μs |     68.8731 μs |    790.700 μs |         - |         - |         - |       56112 B |
| ParameterRoundTripMatrix                |  5,000.750 μs |   1,092.560 μs |    169.0749 μs |  5,006.200 μs |         - |         - |         - |      399832 B |
| ParameterTypeMatrix                     |  3,491.780 μs |   2,129.231 μs |    552.9546 μs |  3,238.700 μs |         - |         - |         - |      392952 B |
| ParameterDateCurrencyMatrix             |  2,182.150 μs |     860.686 μs |    133.1922 μs |  2,173.500 μs |         - |         - |         - |      265960 B |
| SelectParameterByName                   |    697.500 μs |     367.832 μs |     95.5248 μs |    690.100 μs |         - |         - |         - |       71424 B |
| SelectParameterById                     |    752.040 μs |     184.451 μs |     47.9013 μs |    761.100 μs |         - |         - |         - |       56112 B |
| SelectParameterRoundTripMatrix          |  4,022.430 μs |     322.687 μs |     83.8007 μs |  4,050.550 μs |         - |         - |         - |      403152 B |
| SelectParameterTypeMatrix               |  2,779.350 μs |     221.123 μs |     34.2191 μs |  2,778.250 μs |         - |         - |         - |      392952 B |
| SelectParameterDateCurrencyMatrix       |  2,117.525 μs |     892.432 μs |    138.1048 μs |  2,165.500 μs |         - |         - |         - |      265960 B |
| TypedFieldStorageMatrix                 |  6,704.975 μs |     793.165 μs |    122.7431 μs |  6,684.100 μs |         - |         - |         - |      818160 B |
| TypedFieldFunctionMatrix                |  6,041.750 μs |   1,358.242 μs |    210.1895 μs |  6,037.150 μs |         - |         - |         - |      664672 B |
| TypedFieldCalculationMatrix             |  7,139.475 μs |   1,319.152 μs |    204.1403 μs |  7,139.850 μs |         - |         - |         - |      695104 B |
| TypedFieldAndFunctionBlend              | 11,579.625 μs |   3,646.348 μs |    564.2764 μs | 11,641.350 μs |         - |         - |         - |     1096992 B |
| TypedFieldCompoundPredicateMatrix       |  4,253.925 μs |     569.372 μs |     88.1110 μs |  4,262.650 μs |         - |         - |         - |      412480 B |
| TypedFieldCastCalculationMatrix         |  9,122.575 μs |   2,329.807 μs |    360.5403 μs |  9,173.150 μs |         - |         - |         - |      780536 B |
| CastCalculationMatrix                   |  9,610.450 μs |   1,615.124 μs |    249.9422 μs |  9,726.700 μs |         - |         - |         - |      780536 B |
| TypedFieldNullComparisonMatrix          |  7,579.775 μs |   1,650.551 μs |    255.4246 μs |  7,473.900 μs |         - |         - |         - |      718896 B |
| NullComparisonMatrix                    |  6,456.350 μs |   1,105.610 μs |    171.0944 μs |  6,398.750 μs |         - |         - |         - |      718896 B |
| TypedFieldTextLengthMatrix              |  6,401.775 μs |     907.273 μs |    140.4015 μs |  6,435.000 μs |         - |         - |         - |      802128 B |
| TextLengthMatrix                        |  8,074.480 μs |   2,200.131 μs |    571.3670 μs |  7,776.000 μs |         - |         - |         - |      802128 B |
| TypedFieldTextCaseMatrix                |  6,401.500 μs |   1,706.143 μs |    264.0276 μs |  6,282.200 μs |         - |         - |         - |      723712 B |
| TextCaseMatrix                          |  5,988.700 μs |     576.822 μs |     89.2639 μs |  6,014.000 μs |         - |         - |         - |      723712 B |
| TypedFieldPredicateMatrix               |  3,794.000 μs |     566.822 μs |     87.7163 μs |  3,822.200 μs |         - |         - |         - |      582232 B |
| StoredProcedureCall                     |    402.630 μs |     125.733 μs |     32.6525 μs |    389.050 μs |         - |         - |         - |       12632 B |
| SequenceNextValue                       |    533.100 μs |     533.896 μs |     82.6209 μs |    537.050 μs |         - |         - |         - |       57344 B |
| SequenceNextValues                      |    469.700 μs |     227.901 μs |     35.2680 μs |    465.600 μs |         - |         - |         - |       61816 B |
| SequenceCurrentValue                    |    764.375 μs |     195.453 μs |     30.2466 μs |    753.000 μs |         - |         - |         - |       93016 B |
| SequenceInsertRoundTrip                 |  3,530.875 μs |     390.029 μs |     60.3575 μs |  3,526.850 μs |         - |         - |         - |      427216 B |
| SequenceInsertExpression                |  3,414.800 μs |     792.324 μs |    205.7641 μs |  3,408.500 μs |         - |         - |         - |      373288 B |
| SequenceSelectProjection                |    427.300 μs |     813.745 μs |    125.9280 μs |    418.350 μs |         - |         - |         - |       41016 B |
| SequenceExpressionFilter                |  3,028.460 μs |     639.492 μs |    166.0740 μs |  3,120.000 μs |         - |         - |         - |      387344 B |
| SequenceCaseWhereMatrix                 |  1,864.900 μs |     488.761 μs |     75.6363 μs |  1,843.500 μs |         - |         - |         - |      202568 B |
| SequenceTemporalMatrix                  |  1,149.600 μs |     292.466 μs |     45.2595 μs |  1,145.050 μs |         - |         - |         - |      159240 B |
| SequenceJoinAggregate                   |  7,666.550 μs |   1,037.253 μs |    160.5161 μs |  7,706.800 μs |         - |         - |         - |     1191496 B |
| ExecutionPlan                           |    541.220 μs |     430.646 μs |    111.8375 μs |    550.700 μs |         - |         - |         - |       48256 B |
| ExecutionPlanSelect                     |    666.160 μs |     676.979 μs |    175.8092 μs |    592.000 μs |         - |         - |         - |       48256 B |
| ExecutionPlanJoin                       |    955.220 μs |     425.107 μs |    110.3989 μs |    956.300 μs |         - |         - |         - |       84208 B |
| ExecutionPlanDml                        |    802.040 μs |   2,208.123 μs |    573.4426 μs |    517.800 μs |         - |         - |         - |       31416 B |
| DebugTraceSelect                        |    586.775 μs |     197.443 μs |     30.5546 μs |    584.950 μs |         - |         - |         - |       47912 B |
| DebugTraceBatch                         |    706.200 μs |     341.555 μs |     88.7008 μs |    732.300 μs |         - |         - |         - |       88024 B |
| DebugTraceJson                          |     59.560 μs |     128.664 μs |     33.4135 μs |     59.300 μs |         - |         - |         - |         960 B |
| LastExecutionPlansHistory               |    676.020 μs |     226.526 μs |     58.8280 μs |    683.000 μs |         - |         - |         - |       59824 B |
| ParseStringAggregateWithinGroup         |     14.200 μs |      16.125 μs |      2.4953 μs |     13.700 μs |         - |         - |         - |        1144 B |
| Upsert                                  |  2,508.675 μs |   1,408.883 μs |    218.0263 μs |  2,462.000 μs |         - |         - |         - |      362712 B |
| MergeInsertThenUpdate                   |      8.020 μs |      13.612 μs |      3.5351 μs |      9.400 μs |         - |         - |         - |             - |
| UpsertInsertThenUpdate                  |  2,853.160 μs |     579.915 μs |    150.6021 μs |  2,889.000 μs |         - |         - |         - |      390960 B |
| StringAggregate                         |    740.020 μs |     361.019 μs |     93.7555 μs |    724.800 μs |         - |         - |         - |       58992 B |
| DateScalar                              |    206.400 μs |     117.524 μs |     18.1870 μs |    208.900 μs |         - |         - |         - |       13016 B |
| ScalarTemporalMatrix                    |  1,383.775 μs |   1,546.815 μs |    239.3713 μs |  1,329.400 μs |         - |         - |         - |      141600 B |
| MathFunctions                           |  2,324.725 μs |     589.679 μs |     91.2534 μs |  2,345.550 μs |         - |         - |         - |      420000 B |
| MathLogBaseFunction                     |    442.420 μs |     354.832 μs |     92.1486 μs |    447.100 μs |         - |         - |         - |       35480 B |
| MathLog2Function                        |    524.730 μs |     520.590 μs |    135.1956 μs |    532.650 μs |         - |         - |         - |       34384 B |
| MathPiFunction                          |    477.120 μs |     210.853 μs |     54.7578 μs |    474.900 μs |         - |         - |         - |       39760 B |
| MathRandFunction                        |    419.540 μs |     245.114 μs |     63.6553 μs |    406.400 μs |         - |         - |         - |       34784 B |
| MathRemainderFunction                   |      6.580 μs |      15.222 μs |      3.9531 μs |      8.100 μs |         - |         - |         - |             - |
| MathTruncFunction                       |      7.040 μs |      13.506 μs |      3.5076 μs |      7.700 μs |         - |         - |         - |             - |
| MathCotFunction                         |    448.200 μs |     202.329 μs |     52.5442 μs |    439.900 μs |         - |         - |         - |       34456 B |
| MySqlUtilityMathFunctions               |  1,999.980 μs |     815.779 μs |    211.8552 μs |  1,999.700 μs |         - |         - |         - |      247376 B |
| GreatestLeastModFunctions               |      5.120 μs |      11.198 μs |      2.9081 μs |      6.400 μs |         - |         - |         - |             - |
| Db2AliasMathFunctions                   |      7.560 μs |      14.629 μs |      3.7991 μs |      7.500 μs |         - |         - |         - |             - |
| FirebirdAliasMathFunctions              |      5.700 μs |      13.358 μs |      2.0672 μs |      6.700 μs |         - |         - |         - |             - |
| MathTranscendentalFunctions             |  1,235.225 μs |     183.622 μs |     28.4157 μs |  1,229.300 μs |         - |         - |         - |      275056 B |
| SqlServerMetadataFunctions              |    257.000 μs |     354.637 μs |     54.8805 μs |    268.300 μs |         - |         - |         - |       24656 B |
| ScopeIdentity                           |    254.725 μs |     271.562 μs |     42.0245 μs |    270.100 μs |         - |         - |         - |       24240 B |
| SqlServerSystemFunctions                |    291.675 μs |     306.656 μs |     47.4553 μs |    306.350 μs |         - |         - |         - |       24568 B |
| SqlServerSpecialFunctions               |    667.650 μs |     635.234 μs |    164.9682 μs |    629.450 μs |         - |         - |         - |       24312 B |
| SqlServerContextFunctions               |    569.060 μs |     516.628 μs |    134.1665 μs |    541.200 μs |         - |         - |         - |       24344 B |
| SqlServerTransactionStateFunctions      |    290.725 μs |     271.456 μs |     42.0080 μs |    308.200 μs |         - |         - |         - |       24384 B |
| SqlServerSessionFunctions               |    207.500 μs |     300.633 μs |     78.0733 μs |    156.200 μs |         - |         - |         - |       24504 B |
| StringBasicFunctions                    |    249.475 μs |     189.558 μs |     29.3343 μs |    259.400 μs |         - |         - |         - |       24264 B |
| StringUtilityFunctions                  |    278.230 μs |     191.045 μs |     49.6138 μs |    280.650 μs |         - |         - |         - |       24352 B |
| StringMetadataFunctions                 |    273.680 μs |     242.107 μs |     62.8744 μs |    260.400 μs |         - |         - |         - |       24312 B |
| StringEscape                            |      4.620 μs |      12.638 μs |      3.2821 μs |      4.100 μs |         - |         - |         - |             - |
| Translate                               |      6.300 μs |       8.182 μs |      1.2662 μs |      6.750 μs |         - |         - |         - |             - |
| FormatMessage                           |      3.920 μs |      12.873 μs |      3.3432 μs |      2.900 μs |         - |         - |         - |             - |
| IsJson                                  |      4.920 μs |      12.502 μs |      3.2468 μs |      3.500 μs |         - |         - |         - |             - |
| Format                                  |      4.780 μs |       7.232 μs |      1.8780 μs |      4.800 μs |         - |         - |         - |             - |
| ParseFamily                             |    276.230 μs |     101.583 μs |     26.3807 μs |    271.850 μs |         - |         - |         - |       24216 B |
| Soundex                                 |    214.500 μs |     210.590 μs |     32.5891 μs |    216.150 μs |         - |         - |         - |       24184 B |
| Compression                             |    246.000 μs |     260.630 μs |     67.6847 μs |    213.600 μs |         - |         - |         - |       24224 B |
| ApproxCountDistinct                     |    277.830 μs |     147.757 μs |     38.3722 μs |    269.850 μs |         - |         - |         - |       24392 B |
| PercentileAggregateFunctions            |      4.960 μs |      12.674 μs |      3.2914 μs |      4.200 μs |         - |         - |         - |             - |
| SqlServerAggregateFunctions             |    308.900 μs |      97.493 μs |     15.0871 μs |    311.550 μs |         - |         - |         - |       24520 B |
| StringAggregateOrdered                  |    650.075 μs |     154.801 μs |     23.9556 μs |    655.400 μs |         - |         - |         - |       69704 B |
| StringAggregateDistinct                 |    825.375 μs |     144.168 μs |     22.3101 μs |    832.250 μs |         - |         - |         - |       83616 B |
| StringAggregateCustomSeparator          |    845.440 μs |     333.024 μs |     86.4853 μs |    815.700 μs |         - |         - |         - |       69704 B |
| StringAggregateLargeGroup               |    606.400 μs |      96.358 μs |     25.0239 μs |    597.000 μs |         - |         - |         - |       73568 B |
| StringAggregateSummaryMatrix            |  1,441.760 μs |     655.650 μs |    170.2703 μs |  1,392.700 μs |         - |         - |         - |      201616 B |
| StringAggregateGroupCaseMatrix          |  1,698.200 μs |     504.403 μs |    130.9919 μs |  1,657.700 μs |         - |         - |         - |      156504 B |
| StringAggregationSummaryMatrix          |  1,541.775 μs |     442.880 μs |     68.5361 μs |  1,545.550 μs |         - |         - |         - |      201616 B |
| StringAggregationGroupCaseMatrix        |  1,848.960 μs |     416.262 μs |    108.1018 μs |  1,808.500 μs |         - |         - |         - |      156504 B |
| StringAggregationVariants               |  3,202.960 μs |   1,514.829 μs |    393.3962 μs |  3,069.300 μs |         - |         - |         - |      355584 B |
| SequenceNextValue                       |    510.440 μs |     271.266 μs |     70.4470 μs |    491.600 μs |         - |         - |         - |       60184 B |
| ParseJsonExtract                        |     15.840 μs |       4.729 μs |      1.2280 μs |     15.900 μs |         - |         - |         - |         800 B |
| JsonInsertCast                          |    628.860 μs |     311.494 μs |     80.8939 μs |    604.900 μs |         - |         - |         - |       42784 B |
| JsonInsertCastReturnsNull               |    495.640 μs |     201.353 μs |     52.2908 μs |    477.700 μs |         - |         - |         - |       42784 B |
| JsonScalarRead                          |    507.100 μs |      38.603 μs |      5.9738 μs |    507.550 μs |         - |         - |         - |       42160 B |
| JsonPathRead                            |    614.580 μs |     345.728 μs |     89.7844 μs |    596.100 μs |         - |         - |         - |       42968 B |
| JsonMissingPathRead                     |    521.720 μs |     243.654 μs |     63.2761 μs |    525.900 μs |         - |         - |         - |       42056 B |
| JsonMissingPathReturnsNull              |    668.380 μs |     194.760 μs |     50.5786 μs |    646.100 μs |         - |         - |         - |       42056 B |
| JsonQueryRootFragment                   |      4.400 μs |      10.629 μs |      2.7604 μs |      4.200 μs |         - |         - |         - |             - |
| JsonModifyReplace                       |      5.860 μs |      17.764 μs |      4.6134 μs |      6.400 μs |         - |         - |         - |             - |
| JsonTypedFieldMatrix                    |  6,497.375 μs |   1,595.875 μs |    246.9634 μs |  6,483.650 μs |         - |         - |         - |      705648 B |
| JsonEachFromArray                       |      5.170 μs |      11.035 μs |      2.8657 μs |      5.750 μs |         - |         - |         - |             - |
| JsonEachFromObject                      |      6.660 μs |       4.062 μs |      1.0550 μs |      6.500 μs |         - |         - |         - |             - |
| JsonTreeStructure                       |      6.020 μs |      16.040 μs |      4.1656 μs |      5.900 μs |         - |         - |         - |             - |
| OpenJsonArray                           |      1.925 μs |       5.312 μs |      0.8221 μs |      1.700 μs |         - |         - |         - |             - |
| CreateTableWithFK                       |  1,527.460 μs |     561.542 μs |    145.8307 μs |  1,456.900 μs |         - |         - |         - |      324432 B |
| CreateTableWithFKInsert                 |  1,609.550 μs |     839.175 μs |    129.8633 μs |  1,645.550 μs |         - |         - |         - |      324544 B |
| InsertInTableWithFK                     |  1,527.980 μs |     695.491 μs |    180.6168 μs |  1,470.400 μs |         - |         - |         - |      324544 B |
| DropTable                               |  1,121.520 μs |     583.104 μs |    151.4304 μs |  1,157.900 μs |         - |         - |         - |      180984 B |
| TempTableCreateAndUse                   |  2,216.550 μs |     262.467 μs |     40.6171 μs |  2,217.450 μs |         - |         - |         - |      329144 B |
| TempTableCrossConnectionIsolation       |  2,439.940 μs |     650.883 μs |    169.0323 μs |  2,385.300 μs |         - |         - |         - |      216832 B |
| ResetVolatileData                       |    133.120 μs |     151.124 μs |     39.2463 μs |    116.500 μs |         - |         - |         - |       18944 B |
| ResetAllVolatileData                    |    106.780 μs |     165.920 μs |     43.0888 μs |    114.400 μs |         - |         - |         - |       18976 B |
| ConnectionReopenAfterClose              |     71.180 μs |     144.977 μs |     37.6501 μs |     78.500 μs |         - |         - |         - |       17944 B |
| FluentSchemaBuild                       |      9.340 μs |      10.080 μs |      2.6178 μs |      9.800 μs |         - |         - |         - |         216 B |
| FluentSeed100                           |     26.360 μs |      37.386 μs |      9.7089 μs |     27.600 μs |         - |         - |         - |        8040 B |
| FluentSeed1000                          |    135.940 μs |     176.397 μs |     45.8096 μs |    105.700 μs |         - |         - |         - |       80040 B |
| FluentScenarioCompose                   |     19.840 μs |      29.985 μs |      7.7870 μs |     21.100 μs |         - |         - |         - |        1320 B |
| SchemaSnapshotExport                    |     31.350 μs |      87.532 μs |     13.5457 μs |     26.400 μs |         - |         - |         - |        1960 B |
| SchemaSnapshotToJson                    |     48.975 μs |      31.624 μs |      4.8938 μs |     49.050 μs |         - |         - |         - |         288 B |
| SchemaSnapshotLoadJson                  |     33.300 μs |      47.039 μs |     12.2160 μs |     34.800 μs |         - |         - |         - |         408 B |
| SchemaSnapshotApply                     |     50.650 μs |     114.086 μs |     17.6549 μs |     56.250 μs |         - |         - |         - |        1960 B |
| SchemaSnapshotRoundTrip                 |     60.900 μs |      74.880 μs |     11.5878 μs |     55.750 μs |         - |         - |         - |        3688 B |
| SchemaSnapshotCompare                   |    177.700 μs |     289.386 μs |     44.7828 μs |    192.550 μs |         - |         - |         - |        7640 B |
| TemporalCurrentTimestamp                |    183.400 μs |     210.470 μs |     32.5704 μs |    189.750 μs |         - |         - |         - |       13016 B |
| TemporalDateAdd                         |    418.000 μs |     129.325 μs |     20.0132 μs |    422.650 μs |         - |         - |         - |       41112 B |
| TemporalNowWhere                        |    271.350 μs |     273.711 μs |     42.3570 μs |    280.200 μs |         - |         - |         - |       18280 B |
| TemporalNowOrderBy                      |    608.610 μs |     245.114 μs |     63.6553 μs |    623.450 μs |         - |         - |         - |       56176 B |
| TemporalFieldMatrix                     |  5,458.675 μs |     808.111 μs |    125.0561 μs |  5,472.600 μs |         - |         - |         - |      667456 B |
| TemporalComparisonMatrix                |  4,890.090 μs |   1,498.181 μs |    389.0727 μs |  4,747.750 μs |         - |         - |         - |      608224 B |
| TemporalArithmeticMatrix                |  7,593.175 μs |   2,288.517 μs |    354.1506 μs |  7,487.550 μs |         - |         - |         - |      695088 B |
| TemporalDateTrunc                       |      7.840 μs |       3.979 μs |      1.0334 μs |      8.300 μs |         - |         - |         - |             - |
| TemporalTimeZoneOffset                  |      8.160 μs |      14.453 μs |      3.7534 μs |      8.600 μs |         - |         - |         - |             - |
| TemporalFromParts                       |      7.830 μs |      12.040 μs |      3.1268 μs |      7.650 μs |         - |         - |         - |             - |
| TemporalEndOfMonth                      |      7.325 μs |       7.653 μs |      1.1843 μs |      6.750 μs |         - |         - |         - |             - |
| TemporalDateDiffBig                     |      6.550 μs |      11.070 μs |      2.8749 μs |      6.550 μs |         - |         - |         - |             - |
| SavepointCreate                         |     86.700 μs |     108.925 μs |     28.2874 μs |     97.300 μs |         - |         - |         - |        3712 B |
| RollbackToSavepoint                     |  2,343.375 μs |   1,025.999 μs |    158.7744 μs |  2,278.200 μs |         - |         - |         - |      297488 B |
| ReleaseSavepoint                        |    114.040 μs |      72.656 μs |     18.8686 μs |    110.100 μs |         - |         - |         - |        7224 B |
| NestedSavepointFlow                     |  2,578.000 μs |   1,452.368 μs |    377.1755 μs |  2,423.200 μs |         - |         - |         - |      334872 B |
| TransactionCommit                       |  2,494.170 μs |   1,717.074 μs |    445.9186 μs |  2,254.750 μs |         - |         - |         - |      265064 B |
| TransactionRollback                     |  2,420.530 μs |   1,959.725 μs |    508.9343 μs |  2,148.050 μs |         - |         - |         - |      260144 B |
| TransactionalUpdateDeleteCommit         |  3,458.150 μs |   1,872.743 μs |    486.3454 μs |  3,351.950 μs |         - |         - |         - |      408448 B |
| ParameterTransactionCommit              |  4,875.450 μs |     579.679 μs |     89.7059 μs |  4,852.200 μs |         - |         - |         - |      605840 B |
| ParameterTransactionRollback            |  2,575.425 μs |     899.236 μs |    139.1578 μs |  2,595.200 μs |         - |         - |         - |      334368 B |
| TempTableRollback                       |  1,301.580 μs |     398.449 μs |    103.4761 μs |  1,272.800 μs |         - |         - |         - |      188424 B |
