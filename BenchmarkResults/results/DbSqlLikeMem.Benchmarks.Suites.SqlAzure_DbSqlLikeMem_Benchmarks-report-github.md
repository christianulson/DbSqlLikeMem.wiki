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
| CteSimple                               |    429.6400 μs |     324.7602 μs |      84.3392 μs |    399.5000 μs |         - |         - |         - |       47872 B |
| SelectCteSimple                         |    399.0800 μs |     233.5577 μs |      60.6542 μs |    394.4000 μs |         - |         - |         - |       47872 B |
| WindowRowNumber                         |    649.9000 μs |     355.4517 μs |      92.3097 μs |    626.9000 μs |         - |         - |         - |       57088 B |
| WindowLag                               |    557.1500 μs |     327.7715 μs |      85.1212 μs |    550.3500 μs |         - |         - |         - |       61320 B |
| SelectExistsPredicate                   |    761.2800 μs |     418.9975 μs |     108.8123 μs |    735.1000 μs |         - |         - |         - |      115880 B |
| SelectNotExistsPredicate                |    768.7200 μs |     578.7102 μs |     150.2892 μs |    735.0000 μs |         - |         - |         - |      111728 B |
| SelectLeftJoinAntiJoin                  |    888.7250 μs |     443.8715 μs |      68.6896 μs |    892.4500 μs |         - |         - |         - |      192160 B |
| SelectCorrelatedCount                   |    939.0000 μs |     234.9159 μs |      36.3535 μs |    938.2000 μs |         - |         - |         - |      147704 B |
| SelectScalarCaseMatrix                  |  1,473.0200 μs |     702.2490 μs |     182.3718 μs |  1,422.7000 μs |         - |         - |         - |      266984 B |
| GroupByHaving                           |    667.2000 μs |     200.3140 μs |      30.9988 μs |    664.4500 μs |         - |         - |         - |      180672 B |
| SelectGroupByHaving                     |    829.4600 μs |     390.9951 μs |     101.5402 μs |    833.8000 μs |         - |         - |         - |      180672 B |
| UnionAllProjection                      |    556.1600 μs |     231.4430 μs |      60.1050 μs |    550.0000 μs |         - |         - |         - |       77800 B |
| SelectUnionAllProjection                |    724.8800 μs |     500.0753 μs |     129.8680 μs |    693.8000 μs |         - |         - |         - |       77800 B |
| UnionDistinctProjection                 |    619.5250 μs |     224.2415 μs |      34.7016 μs |    628.9500 μs |         - |         - |         - |       87920 B |
| SelectUnionDistinctProjection           |    813.3750 μs |     218.7040 μs |      33.8447 μs |    811.3000 μs |         - |         - |         - |       87920 B |
| DistinctProjection                      |    427.7600 μs |     167.7623 μs |      43.5673 μs |    437.3000 μs |         - |         - |         - |       51320 B |
| SelectDistinctProjection                |    491.0500 μs |     683.9666 μs |     177.6240 μs |    385.1500 μs |         - |         - |         - |       51320 B |
| MultiJoinAggregate                      |    993.9750 μs |     293.1120 μs |      45.3594 μs |    983.2500 μs |         - |         - |         - |      248784 B |
| SelectMultiJoinAggregate                |    836.8750 μs |     317.7321 μs |      49.1694 μs |    858.3500 μs |         - |         - |         - |      248784 B |
| SelectScalarSubquery                    |    709.2200 μs |     277.0299 μs |      71.9438 μs |    730.4000 μs |         - |         - |         - |       70760 B |
| SelectInSubquery                        |    821.0200 μs |     377.0734 μs |      97.9248 μs |    801.8000 μs |         - |         - |         - |      103640 B |
| SelectNotInSubquery                     |    774.0750 μs |     323.9786 μs |      50.1360 μs |    795.4000 μs |         - |         - |         - |      106064 B |
| SelectBetweenLikeOrderByMatrix          |    477.6000 μs |     355.0779 μs |      92.2126 μs |    467.4000 μs |         - |         - |         - |       70512 B |
| CrossApplyProjection                    |  1,241.4250 μs |     759.8868 μs |     117.5933 μs |  1,255.0500 μs |         - |         - |         - |      323176 B |
| SelectCrossApplyProjection              |    815.4000 μs |     243.3766 μs |      37.6628 μs |    811.4500 μs |         - |         - |         - |      323176 B |
| OuterApplyProjection                    |  1,029.6600 μs |     903.0393 μs |     234.5164 μs |    896.3000 μs |         - |         - |         - |      269312 B |
| SelectOuterApplyProjection              |  1,016.8250 μs |     271.2837 μs |      41.9815 μs |  1,006.3000 μs |         - |         - |         - |      269312 B |
| PagedNameProjection                     |    489.0200 μs |     282.1365 μs |      73.2700 μs |    488.7000 μs |         - |         - |         - |       64784 B |
| SelectPagedNameProjection               |    533.9700 μs |     309.7880 μs |      80.4510 μs |    562.1500 μs |         - |         - |         - |       64784 B |
| ParseSimpleSelect                       |     13.0600 μs |      21.8413 μs |       5.6721 μs |     13.8000 μs |         - |         - |         - |         360 B |
| ParseComplexJoin                        |     13.5300 μs |      24.4196 μs |       6.3417 μs |     10.9500 μs |         - |         - |         - |        2184 B |
| ParseInsertReturning                    |     18.1250 μs |      13.4556 μs |       2.0823 μs |     18.1500 μs |         - |         - |         - |        1040 B |
| ParseOnConflictDoUpdate                 |     13.0400 μs |      46.5925 μs |      12.0999 μs |      7.9000 μs |         - |         - |         - |        1616 B |
| ParseAutoDialectTopLimitFetch           |     13.0400 μs |       5.8563 μs |       1.5209 μs |     13.0000 μs |         - |         - |         - |         648 B |
| PivotCount                              |    987.4200 μs |     415.2461 μs |     107.8381 μs |  1,015.3000 μs |         - |         - |         - |       57608 B |
| SelectPivotCount                        |    686.5000 μs |     292.6133 μs |      45.2822 μs |    699.8000 μs |         - |         - |         - |       57608 B |
| ReturningInsert                         |  2,663.1500 μs |     561.1057 μs |      86.8317 μs |  2,636.5500 μs |         - |         - |         - |      343344 B |
| BatchReturningInsert                    |  2,774.5250 μs |     722.4823 μs |     111.8049 μs |  2,738.2500 μs |         - |         - |         - |      343344 B |
| ReturningUpdate                         |  2,548.7750 μs |     471.6141 μs |      72.9828 μs |  2,543.0500 μs |         - |         - |         - |      400536 B |
| MergeBasic                              |  2,803.0000 μs |     462.7090 μs |      71.6047 μs |  2,821.5500 μs |         - |         - |         - |      444552 B |
| RelationalComposite                     | 11,665.4250 μs |   2,588.8973 μs |     400.6347 μs | 11,684.7000 μs |         - |         - |         - |     2445448 B |
| SelectRelationalComposite               |  9,400.9250 μs |   1,341.2758 μs |     207.5639 μs |  9,443.1500 μs |         - |         - |         - |     2445448 B |
| SelectApplyProjection                   |  2,448.5100 μs |   1,213.2886 μs |     315.0872 μs |  2,432.8500 μs |         - |         - |         - |      555608 B |
| SelectWindowFunctions                   |  1,157.9500 μs |     467.8317 μs |      72.3975 μs |  1,144.7500 μs |         - |         - |         - |      178776 B |
| SelectScalarSubqueryCaseMatrix          |  1,283.1500 μs |     595.5759 μs |      92.1660 μs |  1,297.9500 μs |         - |         - |         - |      266984 B |
| SelectRangeAndPivot                     |  5,017.5300 μs |   1,348.4685 μs |     350.1930 μs |  4,877.0500 μs |         - |         - |         - |      682880 B |
| InListPredicate                         |    587.7750 μs |     240.6426 μs |      37.2397 μs |    595.6500 μs |         - |         - |         - |       57240 B |
| BetweenPredicate                        |    500.7500 μs |     312.0713 μs |      48.2934 μs |    508.0000 μs |         - |         - |         - |       51704 B |
| LikePredicate                           |    470.0600 μs |     245.7560 μs |      63.8220 μs |    488.5000 μs |         - |         - |         - |       59432 B |
| NotLikePredicate                        |    826.3400 μs |     449.5337 μs |     116.7425 μs |    864.6000 μs |         - |         - |         - |       61352 B |
| NotEqualPredicate                       |    741.2500 μs |     264.9796 μs |      41.0059 μs |    742.1500 μs |         - |         - |         - |       61328 B |
| EqualPredicate                          |    467.7000 μs |     174.2711 μs |      45.2577 μs |    463.6000 μs |         - |         - |         - |       60576 B |
| GreaterThanPredicate                    |    391.3500 μs |     330.6306 μs |      51.1655 μs |    384.9000 μs |         - |         - |         - |       52752 B |
| LessThanPredicate                       |    469.0700 μs |     331.8933 μs |      86.1916 μs |    440.9500 μs |         - |         - |         - |       52752 B |
| GreaterThanOrEqualPredicate             |    576.8200 μs |     282.8435 μs |      73.4536 μs |    605.6000 μs |         - |         - |         - |       52992 B |
| LessThanOrEqualPredicate                |    301.8000 μs |     190.6933 μs |      29.5100 μs |    305.8000 μs |         - |         - |         - |       52992 B |
| NotInSubqueryNull                       | 54,150.5000 μs | 576,284.9725 μs |  89,180.7373 μs | 13,823.1500 μs | 4000.0000 | 4000.0000 | 2000.0000 | 12683828208 B |
| SelectInListPredicate                   |    639.4750 μs |     260.6516 μs |      40.3361 μs |    631.3500 μs |         - |         - |         - |       57240 B |
| SelectBetweenPredicate                  |    382.2600 μs |     356.3696 μs |      92.5481 μs |    335.2000 μs |         - |         - |         - |       51704 B |
| SelectLikePredicate                     |    501.5200 μs |     300.7244 μs |      78.0972 μs |    499.9000 μs |         - |         - |         - |       59432 B |
| SelectNotLikePredicate                  |    704.7200 μs |     401.0792 μs |     104.1590 μs |    683.4000 μs |         - |         - |         - |       61352 B |
| SelectNotEqualPredicate                 |    530.4600 μs |     327.6462 μs |      85.0887 μs |    516.1000 μs |         - |         - |         - |       61328 B |
| SelectEqualPredicate                    |    868.8800 μs |     689.9080 μs |     179.1669 μs |    827.7000 μs |         - |         - |         - |       60576 B |
| SelectGreaterThanPredicate              |    691.8300 μs |     481.1074 μs |     124.9421 μs |    677.3500 μs |         - |         - |         - |       52752 B |
| SelectLessThanPredicate                 |    637.2800 μs |     373.0212 μs |      96.8724 μs |    640.3000 μs |         - |         - |         - |       52752 B |
| SelectGreaterThanOrEqualPredicate       |    584.9800 μs |     510.8635 μs |     132.6696 μs |    542.1000 μs |         - |         - |         - |       52992 B |
| SelectLessThanOrEqualPredicate          |    598.7200 μs |     255.0838 μs |      66.2444 μs |    626.5000 μs |         - |         - |         - |       52992 B |
| SelectNotInSubqueryNull                 | 63,863.4500 μs | 658,477.8189 μs | 101,900.1712 μs | 18,768.1500 μs | 3000.0000 | 3000.0000 | 2000.0000 | 12683826104 B |
| SelectBetweenLikeOrderBy                |    571.9400 μs |     607.2108 μs |     157.6907 μs |    540.1000 μs |         - |         - |         - |       70512 B |
| CteMaterializedHint                     |      6.1200 μs |      12.3203 μs |       3.1995 μs |      5.4000 μs |         - |         - |         - |             - |
| SelectCteMaterializedHint               |      7.1600 μs |      15.8219 μs |       4.1089 μs |      6.4000 μs |         - |         - |         - |             - |
| DistinctOnProjection                    |      7.2600 μs |      11.9946 μs |       3.1150 μs |      7.3000 μs |         - |         - |         - |             - |
| SelectDistinctOnProjection              |      4.1100 μs |      12.5651 μs |       3.2631 μs |      6.1500 μs |         - |         - |         - |             - |
| OrderByNameMatrix                       |    500.6400 μs |     241.7595 μs |      62.7842 μs |    516.3000 μs |         - |         - |         - |       60712 B |
| SelectOrderByName                       |    665.9800 μs |     381.8650 μs |      99.1691 μs |    661.9000 μs |         - |         - |         - |       60712 B |
| SelectOrderByNameMatrix                 |    524.4400 μs |     108.9149 μs |      28.2849 μs |    511.0000 μs |         - |         - |         - |       60712 B |
| OrderByOrdinalMatrix                    |    614.9750 μs |     344.3448 μs |      53.2877 μs |    619.8000 μs |         - |         - |         - |       65376 B |
| SelectOrderByOrdinal                    |    818.3900 μs |     509.9945 μs |     132.4440 μs |    774.4500 μs |         - |         - |         - |       65376 B |
| SelectOrderByOrdinalMatrix              |    598.7800 μs |     410.9635 μs |     106.7259 μs |    616.4000 μs |         - |         - |         - |       65376 B |
| OrderByNameDescendingMatrix             |    536.6800 μs |     503.0420 μs |     130.6384 μs |    498.5000 μs |         - |         - |         - |       61248 B |
| SelectOrderByNameDescending             |    433.6000 μs |     332.3730 μs |      86.3162 μs |    402.0000 μs |         - |         - |         - |       61248 B |
| SelectOrderByNameDescendingMatrix       |    524.0300 μs |     626.8649 μs |     162.7948 μs |    461.6500 μs |         - |         - |         - |       61248 B |
| NamePaginationMatrix                    |    712.6400 μs |     153.9009 μs |      39.9676 μs |    727.3000 μs |         - |         - |         - |       78544 B |
| SelectNamePaginationMatrix              |    652.3900 μs |     388.9286 μs |     101.0035 μs |    671.9500 μs |         - |         - |         - |       78544 B |
| GroupByNameInitialMatrix                |  3,146.8800 μs |   1,043.1610 μs |     270.9056 μs |  3,195.3000 μs |         - |         - |         - |      266080 B |
| SelectGroupByNameInitialMatrix          |  2,252.9250 μs |     125.6934 μs |      19.4512 μs |  2,253.7500 μs |         - |         - |         - |      266080 B |
| GroupByNameHavingMatrix                 |    932.2250 μs |     146.4049 μs |      22.6563 μs |    925.3500 μs |         - |         - |         - |       87840 B |
| SelectGroupByNameHaving                 |    778.2000 μs |     291.9375 μs |      45.1776 μs |    767.7500 μs |         - |         - |         - |       87840 B |
| SelectGroupByNameHavingMatrix           |    715.4100 μs |     259.7964 μs |      67.4683 μs |    713.0500 μs |         - |         - |         - |       87840 B |
| GroupByOrdinalMatrix                    |      5.7200 μs |       8.6120 μs |       2.2365 μs |      5.3000 μs |         - |         - |         - |             - |
| SelectGroupByOrdinal                    |      1.7000 μs |       6.3424 μs |       0.9815 μs |      1.3000 μs |         - |         - |         - |             - |
| SelectGroupByOrdinalMatrix              |      6.7200 μs |      12.5350 μs |       3.2553 μs |      6.4000 μs |         - |         - |         - |             - |
| DistinctOrderByOrdinalMatrix            |    532.2000 μs |     380.1688 μs |      58.8315 μs |    520.4000 μs |         - |         - |         - |       69184 B |
| SelectDistinctOrderByOrdinal            |    595.3600 μs |     267.5001 μs |      69.4689 μs |    579.4000 μs |         - |         - |         - |       69184 B |
| SelectDistinctOrderByOrdinalMatrix      |    805.0600 μs |     658.2429 μs |     170.9436 μs |    747.0000 μs |         - |         - |         - |       69184 B |
| DistinctLikeOrderByOrdinalMatrix        |    795.7750 μs |     174.2832 μs |      26.9705 μs |    790.0500 μs |         - |         - |         - |       75992 B |
| SelectDistinctLikeOrderByOrdinal        |    851.8750 μs |     429.4254 μs |      66.4541 μs |    841.4000 μs |         - |         - |         - |       75992 B |
| SelectDistinctLikeOrderByOrdinalMatrix  |    862.7250 μs |     453.9845 μs |      70.2546 μs |    857.2000 μs |         - |         - |         - |       75992 B |
| JoinTypedExpressionMatrix               |  2,327.3750 μs |     484.0228 μs |      74.9031 μs |  2,339.7500 μs |         - |         - |         - |      326696 B |
| JoinNullAggregateMatrix                 |  1,787.7750 μs |     354.0028 μs |      54.7823 μs |  1,799.2000 μs |         - |         - |         - |      348232 B |
| JoinCastNullMatrix                      |  1,241.0000 μs |     242.7920 μs |      37.5723 μs |  1,230.0000 μs |         - |         - |         - |      324280 B |
| JoinCastTextComparisonMatrix            |  1,925.5400 μs |   1,014.3266 μs |     263.4174 μs |  1,792.0000 μs |         - |         - |         - |      342880 B |
| JoinHavingCastMatrix                    |  2,797.6250 μs |     394.3100 μs |      61.0199 μs |  2,790.3000 μs |         - |         - |         - |      345240 B |
| JoinLengthNumericMatrix                 |  2,026.2000 μs |     536.8662 μs |      83.0806 μs |  2,012.7000 μs |         - |         - |         - |      362888 B |
| JoinTextCaseLengthMatrix                |  1,551.3750 μs |     346.0126 μs |      53.5458 μs |  1,575.4500 μs |         - |         - |         - |      342176 B |
| JoinDistinctCaseMatrix                  |  1,283.8000 μs |     641.9556 μs |      99.3433 μs |  1,284.2000 μs |         - |         - |         - |      296032 B |
| JoinDistinctHavingMatrix                |  2,574.1800 μs |     878.0692 μs |     228.0318 μs |  2,520.9000 μs |         - |         - |         - |      346136 B |
| SelectJoinTypedExpressionMatrix         |  1,813.0250 μs |     757.1215 μs |     117.1654 μs |  1,821.0000 μs |         - |         - |         - |      326696 B |
| SelectJoinNullAggregateMatrix           |  1,859.3250 μs |     551.9397 μs |      85.4133 μs |  1,878.2500 μs |         - |         - |         - |      348232 B |
| SelectJoinCastNullMatrix                |  1,547.0200 μs |     675.3395 μs |     175.3835 μs |  1,441.1000 μs |         - |         - |         - |      324280 B |
| SelectJoinCastTextComparisonMatrix      |  2,414.4500 μs |     421.1262 μs |      65.1698 μs |  2,416.0500 μs |         - |         - |         - |      342880 B |
| SelectJoinHavingCastMatrix              |  3,054.6750 μs |     669.9086 μs |     103.6691 μs |  3,066.1000 μs |         - |         - |         - |      345240 B |
| SelectJoinLengthNumericMatrix           |  4,030.7000 μs |   1,305.2389 μs |     338.9664 μs |  3,901.1000 μs |         - |         - |         - |      362888 B |
| SelectJoinTextCaseLengthMatrix          |    952.3750 μs |     336.5625 μs |      52.0834 μs |    963.4000 μs |         - |         - |         - |      342176 B |
| SelectJoinDistinctCaseMatrix            |    885.2600 μs |     615.1961 μs |     159.7645 μs |    836.8000 μs |         - |         - |         - |      296032 B |
| SelectJoinDistinctHavingMatrix          |  1,474.7400 μs |     644.1981 μs |     167.2962 μs |  1,433.3000 μs |         - |         - |         - |      346136 B |
| SelectJoinTemporalMatrix                |  1,566.1250 μs |     538.7050 μs |      83.3652 μs |  1,534.1500 μs |         - |         - |         - |      298312 B |
| SelectJoinWindowMatrix                  |  1,871.5250 μs |     286.1508 μs |      44.2822 μs |  1,871.0500 μs |         - |         - |         - |      281056 B |
| SelectJoinWindowTemporalMatrix          |  2,081.8750 μs |     598.9030 μs |      92.6809 μs |  2,083.8000 μs |         - |         - |         - |      327744 B |
| SelectJoinWindowAggregateTemporalMatrix |  3,021.3250 μs |     291.0758 μs |      45.0443 μs |  3,003.1000 μs |         - |         - |         - |      420480 B |
| StringSplitProjection                   |    698.0500 μs |     302.5943 μs |      78.5828 μs |    716.8500 μs |         - |         - |         - |       95448 B |
| SelectStringSplitFunction               |    915.9000 μs |     193.1094 μs |      29.8839 μs |    925.5500 μs |         - |         - |         - |       95448 B |
| ForJsonPathProjection                   |  1,013.3250 μs |     275.7659 μs |      42.6751 μs |  1,014.0500 μs |         - |         - |         - |      125368 B |
| SelectForJsonPath                       |  1,367.2000 μs |     352.9149 μs |      54.6140 μs |  1,387.1500 μs |         - |         - |         - |      125368 B |
| JoinWindowTemporalMatrix                |  1,485.7000 μs |     380.5644 μs |      58.8928 μs |  1,489.1500 μs |         - |         - |         - |      327744 B |
| JoinTemporalMatrix                      |  1,699.4000 μs |     680.9390 μs |     105.3761 μs |  1,678.7500 μs |         - |         - |         - |      298312 B |
| JoinWindowMatrix                        |  1,121.5000 μs |     321.1795 μs |      49.7029 μs |  1,101.3000 μs |         - |         - |         - |      281056 B |
| JoinWindowAggregateTemporalMatrix       |  2,753.6000 μs |   1,021.5200 μs |     158.0814 μs |  2,761.4000 μs |         - |         - |         - |      420480 B |
| ApplyTemporalComposite                  |  5,411.3250 μs |   1,868.0636 μs |     289.0849 μs |  5,286.4500 μs |         - |         - |         - |     1093184 B |
| SelectApplyTemporalComposite            |  8,752.4000 μs |   8,279.3050 μs |   1,281.2316 μs |  8,462.5500 μs |         - |         - |         - |     1093184 B |
| ApplyWindowTemporalComposite            |  4,551.3250 μs |     767.8833 μs |     118.8308 μs |  4,590.6500 μs |         - |         - |         - |     1172528 B |
| SelectApplyWindowTemporalComposite      |  6,580.3000 μs |   5,602.7244 μs |     867.0278 μs |  6,808.7500 μs |         - |         - |         - |     1172528 B |
| PartitionPruningSelect                  |    830.6400 μs |     345.4599 μs |      89.7148 μs |    835.0000 μs |         - |         - |         - |       89608 B |
| SelectPartitionPruning                  |  1,184.9600 μs |     338.3244 μs |      87.8618 μs |  1,199.8000 μs |         - |         - |         - |       89608 B |
| WindowLead                              |  1,433.6800 μs |     483.3854 μs |     125.5336 μs |  1,430.3000 μs |         - |         - |         - |       61360 B |
| WindowRankDenseRank                     |  2,136.2500 μs |     851.8404 μs |     221.2203 μs |  2,047.7500 μs |         - |         - |         - |      174384 B |
| WindowFirstLastValue                    |    761.6600 μs |     308.4620 μs |      80.1066 μs |    734.6000 μs |         - |         - |         - |      111144 B |
| WindowNtile                             |    901.3100 μs |     609.2760 μs |     158.2270 μs |    838.7500 μs |         - |         - |         - |       94384 B |
| WindowPercentRankCumeDist               |  1,522.3100 μs |     662.4877 μs |     172.0460 μs |  1,597.1500 μs |         - |         - |         - |      137400 B |
| WindowNthValue                          |      0.4600 μs |       1.3776 μs |       0.3578 μs |      0.5000 μs |         - |         - |         - |             - |
| SelectWindowRankDenseRank               |  1,672.7200 μs |     559.6974 μs |     145.3516 μs |  1,668.0000 μs |         - |         - |         - |      174384 B |
| SelectWindowFirstLastValue              |    698.6100 μs |     461.0433 μs |     119.7315 μs |    665.8500 μs |         - |         - |         - |      111144 B |
| SelectWindowNtile                       |    811.3400 μs |     766.4401 μs |     199.0421 μs |    828.2000 μs |         - |         - |         - |       94384 B |
| SelectWindowPercentRankCumeDist         |  1,356.3800 μs |     399.1360 μs |     103.6544 μs |  1,344.4000 μs |         - |         - |         - |      137400 B |
| SelectWindowNthValue                    |      0.3000 μs |       1.1552 μs |       0.3000 μs |      0.4000 μs |         - |         - |         - |             - |
| InsertBatch10                           |  5,206.6000 μs |     578.8273 μs |      89.5742 μs |  5,198.9500 μs |         - |         - |         - |      678824 B |
| BatchInsert10                           |  2,794.8600 μs |   1,318.7907 μs |     342.4858 μs |  2,624.1000 μs |         - |         - |         - |      418128 B |
| BatchInsert100                          | 16,012.1000 μs |  26,071.3815 μs |   6,770.6550 μs | 12,182.4000 μs |         - |         - |         - |     1611000 B |
| BatchMixedReadWrite                     |  2,684.7500 μs |   1,019.6700 μs |     157.7951 μs |  2,689.1000 μs |         - |         - |         - |      404040 B |
| BatchScalar                             |  3,371.0250 μs |   1,084.0199 μs |     167.7533 μs |  3,396.0000 μs |         - |         - |         - |      390184 B |
| BatchNonQuery                           |  3,123.3000 μs |   1,505.6792 μs |     391.0201 μs |  2,874.0000 μs |         - |         - |         - |      382824 B |
| BatchReaderMultiResult                  |  3,542.7000 μs |   1,527.8390 μs |     396.7749 μs |  3,470.9000 μs |         - |         - |         - |      387920 B |
| BatchTransactionControl                 |  2,657.3500 μs |   1,584.3530 μs |     245.1804 μs |  2,583.8500 μs |         - |         - |         - |      321488 B |
| ParseMultiStatementBatch                |     17.8800 μs |      27.1551 μs |       7.0521 μs |     22.4000 μs |         - |         - |         - |        2488 B |
| RowCountInBatch                         |  2,592.7000 μs |     944.1258 μs |     146.1045 μs |  2,563.1500 μs |         - |         - |         - |      332488 B |
| BatchRowCountInBatch                    |  4,293.1000 μs |   3,046.2247 μs |     791.0949 μs |  4,069.5000 μs |         - |         - |         - |      332488 B |
| RowCountAfterInsert                     |  3,240.1500 μs |   2,386.7235 μs |     369.3481 μs |  3,226.1500 μs |         - |         - |         - |      284784 B |
| RowCountAfterUpdate                     |  3,770.5400 μs |   1,429.9059 μs |     371.3420 μs |  3,846.7000 μs |         - |         - |         - |      350416 B |
| RowCountAfterSelect                     |    891.0100 μs |     931.8291 μs |     241.9931 μs |    773.6500 μs |         - |         - |         - |       39592 B |
| ConnectionOpen                          |    115.3700 μs |     169.3991 μs |      43.9924 μs |     96.0500 μs |         - |         - |         - |       17448 B |
| CreateSchema                            |  1,347.5750 μs |     168.5604 μs |      26.0849 μs |  1,346.2000 μs |         - |         - |         - |      214848 B |
| CreateTable                             |  1,641.7000 μs |     573.8915 μs |     149.0378 μs |  1,622.5000 μs |         - |         - |         - |      214848 B |
| InsertSingle                            |  3,989.8250 μs |   1,333.0400 μs |     206.2894 μs |  3,919.2500 μs |         - |         - |         - |      343344 B |
| InsertCustomStartId                     |  3,376.1200 μs |     711.8688 μs |     184.8701 μs |  3,339.8000 μs |         - |         - |         - |      478712 B |
| InsertDefaultColumns                    |  3,992.5200 μs |   2,517.0464 μs |     653.6690 μs |  3,633.2000 μs |         - |         - |         - |      359288 B |
| InsertNullableColumns                   |  1,856.4500 μs |     111.0942 μs |      17.1920 μs |  1,853.4500 μs |         - |         - |         - |      173768 B |
| InsertNotNullWithoutDefault             |    817.7500 μs |     718.2393 μs |     111.1483 μs |    790.3500 μs |         - |         - |         - |       93800 B |
| CheckConstraintsValidInsert             |  2,541.9000 μs |     308.2511 μs |      47.7022 μs |  2,538.0500 μs |         - |         - |         - |      239448 B |
| CheckConstraintsInvalidInsert           |  1,906.1000 μs |     719.9305 μs |     111.4100 μs |  1,868.5500 μs |         - |         - |         - |      168000 B |
| CheckConstraintsInvalidUpdate           |  2,963.2500 μs |     820.1325 μs |     126.9164 μs |  2,929.4500 μs |         - |         - |         - |      273064 B |
| InsertBatch100                          | 29,264.1800 μs |   6,002.0676 μs |   1,558.7179 μs | 29,583.6000 μs |         - |         - |         - |     4047640 B |
| InsertBatch100Parallel                  | 31,943.3200 μs |  15,647.0888 μs |   4,063.4993 μs | 32,134.4000 μs |         - |         - |         - |     5928824 B |
| SelectByPk                              |    308.7800 μs |     293.1914 μs |      76.1409 μs |    315.8000 μs |         - |         - |         - |       39376 B |
| SelectJoin                              |    871.7000 μs |     250.3320 μs |      65.0104 μs |    897.9000 μs |         - |         - |         - |       95272 B |
| SelectJoinCount                         |    804.0000 μs |     355.5631 μs |      92.3386 μs |    752.4000 μs |         - |         - |         - |       95272 B |
| AllRowsCount                            |    857.8200 μs |     237.6162 μs |      61.7082 μs |    851.0000 μs |         - |         - |         - |       86312 B |
| SelectAllRowsCount                      |  1,060.8800 μs |     630.6606 μs |     163.7805 μs |  1,106.0000 μs |         - |         - |         - |       86312 B |
| AllRowsSnapshot                         |    977.1250 μs |     908.4108 μs |     140.5776 μs |    990.7500 μs |         - |         - |         - |       93480 B |
| SelectAllRowsSnapshot                   |  1,077.6400 μs |     754.4285 μs |     195.9227 μs |    982.5000 μs |         - |         - |         - |       93480 B |
| UpdateByPk                              |  5,164.1300 μs |   6,563.3206 μs |   1,704.4735 μs |  4,601.8500 μs |         - |         - |         - |      400536 B |
| UpdateDeleteRoundTrip                   |  3,641.3250 μs |     781.6898 μs |     120.9674 μs |  3,669.9500 μs |         - |         - |         - |      434568 B |
| ParameterUpdateDeleteRoundTrip          |  4,170.8000 μs |     758.9001 μs |     117.4406 μs |  4,214.0500 μs |         - |         - |         - |      434576 B |
| DeleteByPk                              |  3,283.8750 μs |     552.3600 μs |      85.4783 μs |  3,261.3500 μs |         - |         - |         - |      394992 B |
| ParameterProjection                     |  3,666.5300 μs |   1,812.9393 μs |     470.8146 μs |  3,422.0500 μs |         - |         - |         - |      356512 B |
| ParameterInsertSingle                   |  3,445.5500 μs |     982.4612 μs |     152.0370 μs |  3,473.8000 μs |         - |         - |         - |      340488 B |
| ParameterInsertRoundTrip                |  7,713.4750 μs |     801.6596 μs |     124.0577 μs |  7,684.7500 μs |         - |         - |         - |      606160 B |
| ParameterInsertNullRoundTrip            |  4,024.9250 μs |     324.3474 μs |      50.1931 μs |  4,042.1000 μs |         - |         - |         - |      421488 B |
| ParameterSelectByNameMatrix             |    634.7000 μs |     147.1578 μs |      38.2164 μs |    618.9000 μs |         - |         - |         - |       69888 B |
| ParameterSelectByIdMatrix               |    886.9800 μs |     356.6136 μs |      92.6114 μs |    840.4000 μs |         - |         - |         - |       54584 B |
| ParameterRoundTripMatrix                |  3,920.1750 μs |     547.5743 μs |      84.7377 μs |  3,898.0000 μs |         - |         - |         - |      421712 B |
| ParameterTypeMatrix                     |  2,580.6600 μs |     322.7099 μs |      83.8067 μs |  2,601.4000 μs |         - |         - |         - |      382152 B |
| ParameterDateCurrencyMatrix             |  2,725.7000 μs |     518.3724 μs |     134.6197 μs |  2,674.7000 μs |         - |         - |         - |      294296 B |
| SelectParameterByName                   |    789.3500 μs |     421.0930 μs |     109.3565 μs |    774.4500 μs |         - |         - |         - |       69888 B |
| SelectParameterById                     |    636.7000 μs |     216.2713 μs |      56.1650 μs |    605.8000 μs |         - |         - |         - |       54584 B |
| SelectParameterRoundTripMatrix          |  4,738.7750 μs |   1,232.2024 μs |     190.6847 μs |  4,653.6000 μs |         - |         - |         - |      421744 B |
| SelectParameterTypeMatrix               |  3,411.9250 μs |     754.7881 μs |     116.8043 μs |  3,426.9000 μs |         - |         - |         - |      382152 B |
| SelectParameterDateCurrencyMatrix       |  2,434.0250 μs |     641.4583 μs |      99.2664 μs |  2,437.2500 μs |         - |         - |         - |      291736 B |
| TypedFieldStorageMatrix                 |  7,504.4000 μs |   4,228.6656 μs |     654.3907 μs |  7,378.9000 μs |         - |         - |         - |      822800 B |
| TypedFieldFunctionMatrix                |  6,233.4200 μs |   2,390.4101 μs |     620.7819 μs |  5,813.8000 μs |         - |         - |         - |      682128 B |
| TypedFieldCalculationMatrix             |  8,699.1200 μs |   4,570.7610 μs |   1,187.0121 μs |  8,254.4000 μs |         - |         - |         - |      716776 B |
| TypedFieldAndFunctionBlend              | 10,267.7200 μs |   4,708.7550 μs |   1,222.8487 μs | 10,471.0000 μs |         - |         - |         - |     1100928 B |
| TypedFieldCompoundPredicateMatrix       |  3,090.7750 μs |   1,118.2556 μs |     173.0513 μs |  3,027.3000 μs |         - |         - |         - |      448312 B |
| TypedFieldCastCalculationMatrix         |  7,832.7000 μs |   3,298.2376 μs |     856.5418 μs |  7,374.7000 μs |         - |         - |         - |      803336 B |
| CastCalculationMatrix                   |  7,389.7800 μs |   1,452.4175 μs |     377.1882 μs |  7,255.7000 μs |         - |         - |         - |      803304 B |
| TypedFieldNullComparisonMatrix          |  8,575.5100 μs |   1,242.4203 μs |     322.6526 μs |  8,583.7500 μs |         - |         - |         - |      738224 B |
| NullComparisonMatrix                    | 10,158.2000 μs |   2,770.7665 μs |     428.7792 μs | 10,111.7500 μs |         - |         - |         - |      738256 B |
| TypedFieldTextLengthMatrix              | 10,607.2600 μs |   4,129.5015 μs |   1,072.4184 μs | 10,558.8000 μs |         - |         - |         - |      835408 B |
| TextLengthMatrix                        |  8,046.3500 μs |   2,720.8798 μs |     421.0592 μs |  8,060.2000 μs |         - |         - |         - |      829624 B |
| TypedFieldTextCaseMatrix                |  7,339.1800 μs |   2,188.2656 μs |     568.2856 μs |  7,123.5000 μs |         - |         - |         - |      739232 B |
| TextCaseMatrix                          |  8,655.5500 μs |   1,278.6513 μs |     197.8727 μs |  8,649.3500 μs |         - |         - |         - |      739264 B |
| TypedFieldPredicateMatrix               |  9,625.6200 μs |   3,938.6673 μs |   1,022.8594 μs |  9,394.6000 μs |         - |         - |         - |      607080 B |
| StoredProcedureCall                     |    552.6600 μs |     248.4296 μs |      64.5164 μs |    556.0000 μs |         - |         - |         - |       12776 B |
| SequenceNextValue                       |    819.1250 μs |     390.1787 μs |      60.3806 μs |    798.7500 μs |         - |         - |         - |       63344 B |
| SequenceNextValues                      |    942.7400 μs |     279.7645 μs |      72.6540 μs |    947.0000 μs |         - |         - |         - |       61768 B |
| SequenceCurrentValue                    |    731.8750 μs |     443.2772 μs |      68.5976 μs |    731.0000 μs |         - |         - |         - |       65640 B |
| SequenceInsertRoundTrip                 |  5,904.6700 μs |   2,768.4554 μs |     718.9591 μs |  5,481.4500 μs |         - |         - |         - |      454976 B |
| SequenceInsertExpression                |  4,630.2000 μs |     605.3945 μs |      93.6855 μs |  4,669.0000 μs |         - |         - |         - |      418112 B |
| SequenceSelectProjection                |    883.1500 μs |     496.5142 μs |      76.8361 μs |    877.5500 μs |         - |         - |         - |       44776 B |
| SequenceExpressionFilter                |  4,527.3750 μs |     382.2762 μs |      59.1577 μs |  4,546.9500 μs |         - |         - |         - |      427360 B |
| SequenceCaseWhereMatrix                 |    875.2500 μs |   1,220.3742 μs |     188.8543 μs |    819.1000 μs |         - |         - |         - |       56056 B |
| SequenceTemporalMatrix                  |  1,439.4500 μs |     823.8235 μs |     127.4876 μs |  1,423.0000 μs |         - |         - |         - |      114584 B |
| SequenceJoinAggregate                   | 14,056.2700 μs |  13,289.3362 μs |   3,451.1984 μs | 12,852.7500 μs |         - |         - |         - |     1295960 B |
| ExecutionPlan                           |    451.4500 μs |     203.5082 μs |      31.4931 μs |    443.2500 μs |         - |         - |         - |       38896 B |
| ExecutionPlanSelect                     |    574.5000 μs |     725.2763 μs |     188.3519 μs |    531.3000 μs |         - |         - |         - |       38896 B |
| ExecutionPlanJoin                       |    810.5500 μs |     386.9469 μs |      59.8805 μs |    785.1500 μs |         - |         - |         - |       80656 B |
| ExecutionPlanDml                        |    646.0250 μs |     565.8409 μs |      87.5645 μs |    647.3000 μs |         - |         - |         - |       36024 B |
| DebugTraceSelect                        |    643.3750 μs |     146.4762 μs |      22.6674 μs |    651.3500 μs |         - |         - |         - |       46104 B |
| DebugTraceBatch                         |  1,192.8200 μs |     441.1621 μs |     114.5684 μs |  1,216.4000 μs |         - |         - |         - |       94032 B |
| DebugTraceJson                          |    133.1800 μs |      51.0921 μs |      13.2685 μs |    133.6000 μs |         - |         - |         - |         968 B |
| LastExecutionPlansHistory               |    906.1000 μs |     404.6062 μs |      62.6133 μs |    905.1500 μs |         - |         - |         - |       56760 B |
| ParseStringAggregateWithinGroup         |     21.3300 μs |      40.5219 μs |      10.5234 μs |     23.7500 μs |         - |         - |         - |        1144 B |
| Upsert                                  |  3,416.2000 μs |   1,298.8690 μs |     201.0014 μs |  3,363.9000 μs |         - |         - |         - |      444552 B |
| MergeInsertThenUpdate                   |      6.5800 μs |       9.2472 μs |       2.4015 μs |      5.7000 μs |         - |         - |         - |             - |
| UpsertInsertThenUpdate                  |  4,821.6000 μs |     344.4018 μs |      53.2966 μs |  4,835.4000 μs |         - |         - |         - |      500336 B |
| StringAggregate                         |    643.3000 μs |     308.8763 μs |      47.7990 μs |    654.1500 μs |         - |         - |         - |       52624 B |
| DateScalar                              |    212.5250 μs |      84.9063 μs |      13.1393 μs |    208.2000 μs |         - |         - |         - |       11072 B |
| ScalarTemporalMatrix                    |  1,008.7000 μs |     273.7965 μs |      42.3703 μs |  1,012.6000 μs |         - |         - |         - |      128256 B |
| MathFunctions                           |  2,235.6250 μs |     744.7443 μs |     115.2500 μs |  2,236.3500 μs |         - |         - |         - |      398288 B |
| MathLogBaseFunction                     |    432.2100 μs |     303.9608 μs |      78.9377 μs |    447.6500 μs |         - |         - |         - |       33728 B |
| MathLog2Function                        |      6.6000 μs |       4.6528 μs |       1.2083 μs |      6.7000 μs |         - |         - |         - |             - |
| MathPiFunction                          |    409.5000 μs |     285.2559 μs |      74.0801 μs |    413.1000 μs |         - |         - |         - |       32616 B |
| MathRandFunction                        |    469.9100 μs |     222.1931 μs |      57.7028 μs |    445.2500 μs |         - |         - |         - |       32776 B |
| MathRemainderFunction                   |      4.6600 μs |      11.4118 μs |       2.9636 μs |      3.1000 μs |         - |         - |         - |             - |
| MathTruncFunction                       |      4.9500 μs |      10.7990 μs |       2.8045 μs |      5.6500 μs |         - |         - |         - |             - |
| MathCotFunction                         |    464.2400 μs |     346.5989 μs |      90.0106 μs |    420.8000 μs |         - |         - |         - |       32720 B |
| MySqlUtilityMathFunctions               |      5.7800 μs |      13.3457 μs |       3.4658 μs |      8.1000 μs |         - |         - |         - |             - |
| GreatestLeastModFunctions               |      5.3400 μs |      10.8319 μs |       2.8130 μs |      6.7000 μs |         - |         - |         - |             - |
| Db2AliasMathFunctions                   |      6.8200 μs |       9.0117 μs |       2.3403 μs |      7.3000 μs |         - |         - |         - |             - |
| FirebirdAliasMathFunctions              |      6.1400 μs |      11.5731 μs |       3.0055 μs |      7.2000 μs |         - |         - |         - |             - |
| MathTranscendentalFunctions             |  1,407.3250 μs |     268.5687 μs |      41.5613 μs |  1,393.8500 μs |         - |         - |         - |      261144 B |
| SqlServerMetadataFunctions              |    360.3400 μs |     264.1808 μs |      68.6069 μs |    386.4000 μs |         - |         - |         - |       51528 B |
| ScopeIdentity                           |    485.5500 μs |     162.6724 μs |      25.1737 μs |    486.3000 μs |         - |         - |         - |       67848 B |
| SqlServerSystemFunctions                |    251.7000 μs |     192.6129 μs |      50.0209 μs |    278.4000 μs |         - |         - |         - |       24808 B |
| SqlServerSpecialFunctions               |  1,156.1500 μs |     327.2058 μs |      50.6355 μs |  1,169.7500 μs |         - |         - |         - |      129944 B |
| SqlServerContextFunctions               |    752.4500 μs |     399.2988 μs |      61.7919 μs |    745.0000 μs |         - |         - |         - |       99864 B |
| SqlServerTransactionStateFunctions      |  1,228.2400 μs |     770.6005 μs |     200.1225 μs |  1,214.8000 μs |         - |         - |         - |       70664 B |
| SqlServerSessionFunctions               |  2,387.3200 μs |     505.6124 μs |     131.3059 μs |  2,345.0000 μs |         - |         - |         - |      412496 B |
| StringBasicFunctions                    |    607.9500 μs |     304.3512 μs |      47.0987 μs |    593.9000 μs |         - |         - |         - |      131672 B |
| StringUtilityFunctions                  |  1,509.8500 μs |     376.8053 μs |      58.3110 μs |  1,515.3500 μs |         - |         - |         - |      335872 B |
| StringMetadataFunctions                 |    748.9200 μs |     520.9730 μs |     135.2950 μs |    726.1000 μs |         - |         - |         - |      109424 B |
| StringEscape                            |    361.1500 μs |     181.2282 μs |      28.0453 μs |    363.1000 μs |         - |         - |         - |       41200 B |
| Translate                               |    492.2000 μs |     195.2783 μs |      30.2195 μs |    500.5000 μs |         - |         - |         - |       36472 B |
| FormatMessage                           |    584.2000 μs |     312.3752 μs |      81.1228 μs |    586.9000 μs |         - |         - |         - |       36824 B |
| IsJson                                  |    395.7500 μs |     170.4369 μs |      26.3753 μs |    395.3000 μs |         - |         - |         - |       33200 B |
| Format                                  |    428.7400 μs |     136.3056 μs |      35.3981 μs |    429.0000 μs |         - |         - |         - |       34040 B |
| ParseFamily                             |  1,156.8250 μs |     467.2804 μs |      72.3122 μs |  1,166.5000 μs |         - |         - |         - |      175640 B |
| Soundex                                 |    729.3000 μs |     273.0500 μs |      42.2548 μs |    732.0000 μs |         - |         - |         - |       68544 B |
| Compression                             |    928.5600 μs |     216.6983 μs |      56.2759 μs |    919.8000 μs |         - |         - |         - |       72632 B |
| ApproxCountDistinct                     |    596.1700 μs |     175.4545 μs |      45.5650 μs |    613.8500 μs |         - |         - |         - |       48464 B |
| PercentileAggregateFunctions            |    847.8250 μs |     242.8243 μs |      37.5773 μs |    845.5500 μs |         - |         - |         - |       98096 B |
| SqlServerAggregateFunctions             |  2,211.8800 μs |     968.6427 μs |     251.5534 μs |  2,156.8000 μs |         - |         - |         - |      310448 B |
| StringAggregateOrdered                  |    870.3250 μs |     125.4829 μs |      19.4186 μs |    871.4000 μs |         - |         - |         - |       66024 B |
| StringAggregateDistinct                 |    881.4200 μs |     133.1208 μs |      34.5710 μs |    884.9000 μs |         - |         - |         - |       78288 B |
| StringAggregateCustomSeparator          |    926.9500 μs |     312.9385 μs |      48.4276 μs |    930.0500 μs |         - |         - |         - |       66024 B |
| StringAggregateLargeGroup               |    705.8500 μs |     149.8267 μs |      23.1858 μs |    706.6000 μs |         - |         - |         - |       69888 B |
| StringAggregateSummaryMatrix            |  1,667.8800 μs |     557.6368 μs |     144.8165 μs |  1,638.9000 μs |         - |         - |         - |      192856 B |
| StringAggregateGroupCaseMatrix          |    953.3250 μs |     231.5283 μs |      35.8293 μs |    967.2000 μs |         - |         - |         - |      120200 B |
| StringAggregationSummaryMatrix          |  1,743.2700 μs |     424.4511 μs |     110.2286 μs |  1,734.9500 μs |         - |         - |         - |      192856 B |
| StringAggregationGroupCaseMatrix        |    929.2250 μs |     125.9169 μs |      19.4858 μs |    924.9500 μs |         - |         - |         - |      120200 B |
| StringAggregationVariants               |  2,766.2750 μs |     568.1676 μs |      87.9246 μs |  2,756.6500 μs |         - |         - |         - |      332848 B |
| SequenceNextValue                       |    688.5250 μs |     227.2890 μs |      35.1732 μs |    687.8500 μs |         - |         - |         - |       58816 B |
| ParseJsonExtract                        |     14.1000 μs |      10.5489 μs |       2.7395 μs |     13.9000 μs |         - |         - |         - |         800 B |
| JsonInsertCast                          |    320.8000 μs |     296.9405 μs |      77.1145 μs |    335.6000 μs |         - |         - |         - |       15656 B |
| JsonInsertCastReturnsNull               |    250.2800 μs |     140.1236 μs |      36.3897 μs |    263.2000 μs |         - |         - |         - |       15656 B |
| JsonScalarRead                          |    245.9750 μs |     133.5912 μs |      20.6734 μs |    246.2500 μs |         - |         - |         - |       15160 B |
| JsonPathRead                            |    238.1300 μs |     303.9699 μs |      78.9400 μs |    252.7500 μs |         - |         - |         - |       15808 B |
| JsonMissingPathRead                     |    286.0500 μs |     114.0176 μs |      17.6444 μs |    287.2500 μs |         - |         - |         - |       15056 B |
| JsonMissingPathReturnsNull              |    236.4200 μs |     316.3011 μs |      82.1424 μs |    194.3000 μs |         - |         - |         - |       15056 B |
| JsonQueryRootFragment                   |    210.1800 μs |      92.5267 μs |      24.0289 μs |    215.9000 μs |         - |         - |         - |       15224 B |
| JsonModifyReplace                       |    527.9600 μs |     155.8659 μs |      40.4779 μs |    517.9000 μs |         - |         - |         - |       39504 B |
| JsonTypedFieldMatrix                    |  6,345.5250 μs |     510.2237 μs |      78.9577 μs |  6,373.4000 μs |         - |         - |         - |      690296 B |
| JsonEachFromArray                       |      5.2000 μs |      10.5700 μs |       2.7450 μs |      5.6000 μs |         - |         - |         - |             - |
| JsonEachFromObject                      |      7.8500 μs |       6.4728 μs |       1.0017 μs |      7.5500 μs |         - |         - |         - |             - |
| JsonTreeStructure                       |      6.7800 μs |      17.0375 μs |       4.4246 μs |      5.3000 μs |         - |         - |         - |             - |
| OpenJsonArray                           |    292.3750 μs |     254.8004 μs |      39.4306 μs |    297.6000 μs |         - |         - |         - |       33936 B |
| CreateTableWithFK                       |  2,685.3500 μs |     988.6912 μs |     256.7600 μs |  2,539.1500 μs |         - |         - |         - |      412192 B |
| CreateTableWithFKInsert                 |  2,091.0500 μs |     225.1710 μs |      34.8455 μs |  2,086.9500 μs |         - |         - |         - |      412304 B |
| InsertInTableWithFK                     |  2,153.7750 μs |     369.0757 μs |      57.1149 μs |  2,146.4500 μs |         - |         - |         - |      412304 B |
| DropTable                               |  1,333.4750 μs |     211.6209 μs |      32.7486 μs |  1,344.6000 μs |         - |         - |         - |      214848 B |
| TempTableCreateAndUse                   |  2,448.5000 μs |   1,202.7687 μs |     312.3552 μs |  2,386.8000 μs |         - |         - |         - |      303880 B |
| TempTableCrossConnectionIsolation       |  1,245.1500 μs |     736.2505 μs |     113.9356 μs |  1,240.9000 μs |         - |         - |         - |      186096 B |
| ResetVolatileData                       |     90.0000 μs |     210.4519 μs |      54.6537 μs |     88.6000 μs |         - |         - |         - |       18936 B |
| ResetAllVolatileData                    |    101.0000 μs |     102.2888 μs |      15.8293 μs |     98.4500 μs |         - |         - |         - |       18992 B |
| ConnectionReopenAfterClose              |     71.7000 μs |     148.7797 μs |      38.6376 μs |     52.3000 μs |         - |         - |         - |       17936 B |
| FluentSchemaBuild                       |      5.7800 μs |       8.9249 μs |       2.3178 μs |      5.3000 μs |         - |         - |         - |         216 B |
| FluentSeed100                           |     31.2250 μs |      24.6143 μs |       3.8091 μs |     30.3000 μs |         - |         - |         - |        8040 B |
| FluentSeed1000                          |    118.9750 μs |     100.3148 μs |      15.5238 μs |    113.1500 μs |         - |         - |         - |       80040 B |
| FluentScenarioCompose                   |     19.8200 μs |      27.3469 μs |       7.1019 μs |     24.0000 μs |         - |         - |         - |        1320 B |
| SchemaSnapshotExport                    |     43.8200 μs |      78.3109 μs |      20.3371 μs |     48.9000 μs |         - |         - |         - |        1960 B |
| SchemaSnapshotToJson                    |     45.6000 μs |      63.3106 μs |      16.4416 μs |     47.9000 μs |         - |         - |         - |         296 B |
| SchemaSnapshotLoadJson                  |     26.8200 μs |      50.8827 μs |      13.2141 μs |     22.0000 μs |         - |         - |         - |         408 B |
| SchemaSnapshotApply                     |     55.2400 μs |     154.0745 μs |      40.0127 μs |     33.4000 μs |         - |         - |         - |        1960 B |
| SchemaSnapshotRoundTrip                 |    161.7000 μs |      17.7283 μs |       2.7435 μs |    161.3000 μs |         - |         - |         - |        3696 B |
| SchemaSnapshotCompare                   |     84.4000 μs |      61.7269 μs |       9.5523 μs |     85.9500 μs |         - |         - |         - |        7672 B |
| TemporalCurrentTimestamp                |    172.4200 μs |     222.8138 μs |      57.8640 μs |    190.8000 μs |         - |         - |         - |       11072 B |
| TemporalDateAdd                         |    545.6400 μs |     379.0898 μs |      98.4484 μs |    556.0000 μs |         - |         - |         - |       37248 B |
| TemporalNowWhere                        |    215.7200 μs |     240.1718 μs |      62.3718 μs |    199.0000 μs |         - |         - |         - |       15856 B |
| TemporalNowOrderBy                      |    534.1250 μs |     360.9927 μs |      55.8640 μs |    556.5500 μs |         - |         - |         - |       53008 B |
| TemporalFieldMatrix                     |  5,879.2000 μs |     762.3120 μs |     117.9686 μs |  5,842.8500 μs |         - |         - |         - |      685104 B |
| TemporalComparisonMatrix                |  5,285.8250 μs |     964.2862 μs |     149.2244 μs |  5,283.3000 μs |         - |         - |         - |      643712 B |
| TemporalArithmeticMatrix                |  6,767.3600 μs |   1,004.5847 μs |     260.8875 μs |  6,681.0000 μs |         - |         - |         - |      729328 B |
| TemporalDateTrunc                       |  2,095.6200 μs |     638.6190 μs |     165.8473 μs |  2,051.5000 μs |         - |         - |         - |      223440 B |
| TemporalTimeZoneOffset                  |  2,517.8600 μs |     713.9214 μs |     185.4031 μs |  2,480.8000 μs |         - |         - |         - |      383456 B |
| TemporalFromParts                       |  1,883.4200 μs |     720.4812 μs |     187.1067 μs |  1,825.7000 μs |         - |         - |         - |      237584 B |
| TemporalEndOfMonth                      |    432.2200 μs |     240.1009 μs |      62.3534 μs |    422.0000 μs |         - |         - |         - |       33440 B |
| TemporalDateDiffBig                     |  1,198.5600 μs |     377.9770 μs |      98.1594 μs |  1,209.8000 μs |         - |         - |         - |      188608 B |
| SavepointCreate                         |     64.0250 μs |     179.4630 μs |      27.7721 μs |     74.8000 μs |         - |         - |         - |        1496 B |
| RollbackToSavepoint                     |  3,487.5000 μs |   1,185.3765 μs |     183.4383 μs |  3,562.4000 μs |         - |         - |         - |      339624 B |
| ReleaseSavepoint                        |      7.3000 μs |      22.6600 μs |       3.5067 μs |      7.8000 μs |         - |         - |         - |             - |
| NestedSavepointFlow                     |  4,327.2800 μs |   2,336.5089 μs |     606.7840 μs |  4,215.6000 μs |         - |         - |         - |      376648 B |
| TransactionCommit                       |  2,236.7250 μs |     192.6897 μs |      29.8189 μs |  2,224.1500 μs |         - |         - |         - |      302536 B |
| TransactionRollback                     |  2,754.1600 μs |   2,154.7806 μs |     559.5897 μs |  2,381.0000 μs |         - |         - |         - |      307456 B |
| TransactionalUpdateDeleteCommit         |  3,738.8250 μs |   1,082.3585 μs |     167.4962 μs |  3,716.9500 μs |         - |         - |         - |      438240 B |
| ParameterTransactionCommit              |  6,391.0600 μs |   1,465.7290 μs |     380.6452 μs |  6,283.7000 μs |         - |         - |         - |      607728 B |
| ParameterTransactionRollback            |  3,152.3300 μs |   2,126.5011 μs |     552.2456 μs |  2,834.3500 μs |         - |         - |         - |      369440 B |
| TempTableRollback                       |    978.6200 μs |     364.5247 μs |      94.6659 μs |    969.2000 μs |         - |         - |         - |      158704 B |
