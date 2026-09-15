```

BenchmarkDotNet v0.15.8, Windows 11 (10.0.26200.9457/25H2/2025Update/HudsonValley2)
Intel Core Ultra 9 285H 2.90GHz, 1 CPU, 16 logical and 16 physical cores
.NET SDK 10.0.401
  [Host] : .NET 8.0.31 (8.0.31, 8.0.3126.42015), X64 RyuJIT x86-64-v3

Job=Full-InProcess-PreProvisioned  Toolchain=InProcessNoEmitToolchain  InvocationCount=1  
IterationCount=5  LaunchCount=1  RunStrategy=Throughput  
UnrollFactor=1  WarmupCount=1  

```
| Method                                  | Mean [μs]     | Error [μs]  | StdDev [μs] | Median [μs]   | Allocated [B] |
|---------------------------------------- |--------------:|------------:|------------:|--------------:|--------------:|
| CteSimple                               |    75.1250 μs |  20.1353 μs |   3.1160 μs |    74.2000 μs |        1960 B |
| SelectCteSimple                         |   111.9700 μs | 129.9335 μs |  33.7433 μs |    99.9500 μs |        2920 B |
| WindowRowNumber                         |   166.4500 μs | 172.3418 μs |  44.7566 μs |   163.5500 μs |        3392 B |
| WindowLag                               |   124.8500 μs | 126.0353 μs |  19.5041 μs |   123.4000 μs |        3304 B |
| SelectExistsPredicate                   |    94.9800 μs |  62.1765 μs |  16.1470 μs |    88.6000 μs |        3128 B |
| SelectNotExistsPredicate                |    84.6500 μs |  94.7403 μs |  14.6612 μs |    90.0500 μs |        2992 B |
| SelectLeftJoinAntiJoin                  |    83.4250 μs | 100.8945 μs |  15.6135 μs |    79.3500 μs |        3272 B |
| SelectCorrelatedCount                   |   109.3800 μs |  65.8581 μs |  17.1031 μs |   108.3000 μs |        3768 B |
| SelectScalarCaseMatrix                  |   104.8250 μs |  97.0022 μs |  15.0112 μs |   110.8000 μs |       28824 B |
| GroupByHaving                           |    86.3300 μs | 107.1546 μs |  27.8277 μs |    70.9500 μs |        2920 B |
| SelectGroupByHaving                     |    76.2250 μs |  27.9507 μs |   4.3254 μs |    77.3000 μs |        2872 B |
| UnionAllProjection                      |   172.9200 μs | 117.1550 μs |  30.4248 μs |   170.1000 μs |        2728 B |
| SelectUnionAllProjection                |    78.2700 μs |  21.3657 μs |   5.5486 μs |    75.8500 μs |        2968 B |
| UnionDistinctProjection                 |    75.9000 μs |  50.8352 μs |   7.8668 μs |    76.2000 μs |        2856 B |
| SelectUnionDistinctProjection           |    95.3250 μs |  36.6358 μs |   5.6694 μs |    95.6000 μs |        3432 B |
| DistinctProjection                      |    78.1900 μs |  45.1623 μs |  11.7285 μs |    75.1500 μs |        2400 B |
| SelectDistinctProjection                |   103.3800 μs | 115.5621 μs |  30.0111 μs |   117.7000 μs |        2304 B |
| MultiJoinAggregate                      |   114.6800 μs | 157.9472 μs |  41.0184 μs |    90.0000 μs |        4592 B |
| SelectMultiJoinAggregate                |    88.7000 μs |  29.0574 μs |   4.4967 μs |    88.7500 μs |        4880 B |
| SelectScalarSubquery                    |    42.6500 μs |  59.2028 μs |   9.1617 μs |    45.8500 μs |        2440 B |
| SelectInSubquery                        |    73.3500 μs |  23.3855 μs |   3.6189 μs |    71.9500 μs |        3000 B |
| SelectNotInSubquery                     |    64.7800 μs |  96.1075 μs |  24.9588 μs |    55.4000 μs |        3144 B |
| SelectBetweenLikeOrderByMatrix          |    60.2000 μs |  53.2530 μs |   8.2410 μs |    57.3500 μs |        9976 B |
| CrossApplyProjection                    |    66.3200 μs |  61.8010 μs |  16.0495 μs |    62.8000 μs |        3840 B |
| SelectCrossApplyProjection              |    66.4200 μs |  26.1878 μs |   6.8009 μs |    69.7000 μs |        4416 B |
| OuterApplyProjection                    |   178.8300 μs | 157.3047 μs |  40.8515 μs |   179.6500 μs |       23704 B |
| SelectOuterApplyProjection              |   285.3500 μs | 833.7036 μs | 129.0165 μs |   227.0500 μs |       23704 B |
| PagedNameProjection                     |   180.9200 μs |  65.5381 μs |  17.0200 μs |   176.3000 μs |        9704 B |
| SelectPagedNameProjection               |   127.8600 μs |  74.1264 μs |  19.2504 μs |   133.2000 μs |       10280 B |
| ParseSimpleSelect                       |     5.1200 μs |   8.2110 μs |   2.1324 μs |     5.0000 μs |        1032 B |
| ParseComplexJoin                        |     8.3300 μs |  10.7591 μs |   2.7941 μs |     9.8500 μs |        2568 B |
| ParseInsertReturning                    |     4.9600 μs |   3.6894 μs |   0.9581 μs |     4.3000 μs |        1712 B |
| ParseOnConflictDoUpdate                 |     4.9200 μs |   3.9775 μs |   1.0330 μs |     4.9000 μs |        1904 B |
| ParseAutoDialectTopLimitFetch           |     6.0800 μs |   6.2530 μs |   1.6239 μs |     6.2000 μs |        1320 B |
| PivotCount                              |    83.0900 μs | 107.7305 μs |  27.9773 μs |    84.3500 μs |        2032 B |
| SelectPivotCount                        |    57.3100 μs |  24.1374 μs |   6.2684 μs |    57.5500 μs |        1696 B |
| ReturningInsert                         |   181.7800 μs |  37.9111 μs |   9.8454 μs |   182.3000 μs |        9112 B |
| BatchReturningInsert                    |   248.7100 μs | 150.0780 μs |  38.9748 μs |   243.1500 μs |        9112 B |
| ReturningUpdate                         |   268.9750 μs |  70.1404 μs |  10.8543 μs |   266.6500 μs |       10568 B |
| MergeBasic                              |   309.7000 μs | 158.7540 μs |  41.2279 μs |   317.9000 μs |       10728 B |
| RelationalComposite                     |   518.9250 μs |  66.7420 μs |  10.3284 μs |   520.6500 μs |       92936 B |
| SelectRelationalComposite               |   466.4800 μs | 108.3477 μs |  28.1376 μs |   464.1000 μs |       92936 B |
| SelectApplyProjection                   |   168.7400 μs | 122.3156 μs |  31.7650 μs |   176.0000 μs |       27568 B |
| SelectWindowFunctions                   |   118.1200 μs |  57.8875 μs |  15.0332 μs |   112.6000 μs |        7088 B |
| SelectScalarSubqueryCaseMatrix          |   114.5100 μs | 170.3958 μs |  44.2512 μs |    85.5500 μs |       29400 B |
| SelectRangeAndPivot                     |   125.8250 μs |  71.0963 μs |  11.0022 μs |   127.9500 μs |       20136 B |
| InListPredicate                         |    37.8250 μs |  10.6623 μs |   1.6500 μs |    37.7000 μs |        3408 B |
| BetweenPredicate                        |    33.1200 μs |  30.4498 μs |   7.9077 μs |    35.6000 μs |        3568 B |
| LikePredicate                           |    35.9750 μs |  48.9788 μs |   7.5795 μs |    38.8000 μs |        3240 B |
| NotLikePredicate                        |    31.4800 μs |  37.3377 μs |   9.6965 μs |    26.2000 μs |        3144 B |
| NotEqualPredicate                       |    35.9000 μs |  47.4247 μs |  12.3160 μs |    38.0000 μs |        3080 B |
| EqualPredicate                          |    38.0200 μs |  31.4581 μs |   8.1696 μs |    39.6000 μs |        2656 B |
| GreaterThanPredicate                    |    27.2000 μs |  20.9940 μs |   5.4521 μs |    24.9000 μs |        3368 B |
| LessThanPredicate                       |    31.0100 μs |  17.4252 μs |   4.5253 μs |    31.7500 μs |        3368 B |
| GreaterThanOrEqualPredicate             |    35.5500 μs |  13.3947 μs |   2.0728 μs |    35.0500 μs |        2960 B |
| LessThanOrEqualPredicate                |   116.8600 μs | 123.5708 μs |  32.0909 μs |   126.5000 μs |        3536 B |
| NotInSubqueryNull                       |    56.6800 μs |  55.4803 μs |  14.4081 μs |    54.0000 μs |        3256 B |
| SelectInListPredicate                   |    35.1600 μs |  22.4242 μs |   5.8235 μs |    36.6000 μs |        3408 B |
| SelectBetweenPredicate                  |    33.0600 μs |  34.1717 μs |   8.8743 μs |    35.3000 μs |        3568 B |
| SelectLikePredicate                     |    51.3600 μs |  27.5066 μs |   7.1434 μs |    55.0000 μs |        3240 B |
| SelectNotLikePredicate                  |    39.6250 μs |  74.5539 μs |  11.5373 μs |    40.4000 μs |        3144 B |
| SelectNotEqualPredicate                 |    79.4300 μs |  57.9278 μs |  15.0437 μs |    70.6500 μs |        3704 B |
| SelectEqualPredicate                    |    45.2000 μs |  57.2647 μs |  14.8714 μs |    44.9000 μs |        3232 B |
| SelectGreaterThanPredicate              |    26.3250 μs |  24.6821 μs |   3.8196 μs |    26.3500 μs |        2408 B |
| SelectLessThanPredicate                 |    34.0800 μs |  20.5232 μs |   5.3298 μs |    34.0000 μs |        3368 B |
| SelectGreaterThanOrEqualPredicate       |    93.6200 μs |  71.2585 μs |  18.5056 μs |    89.5000 μs |        2912 B |
| SelectLessThanOrEqualPredicate          |    50.4250 μs |  29.0544 μs |   4.4962 μs |    51.0500 μs |        3536 B |
| SelectNotInSubqueryNull                 |    41.2100 μs |  26.9361 μs |   6.9952 μs |    39.7500 μs |        3256 B |
| SelectBetweenLikeOrderBy                |    44.9400 μs |  24.4093 μs |   6.3390 μs |    44.6000 μs |       10264 B |
| CteMaterializedHint                     |   111.2250 μs | 100.3134 μs |  15.5236 μs |   117.3500 μs |        2896 B |
| SelectCteMaterializedHint               |    38.2200 μs |  21.3084 μs |   5.5337 μs |    36.7000 μs |        2896 B |
| DistinctOnProjection                    |     0.8250 μs |   0.6187 μs |   0.0957 μs |     0.8500 μs |             - |
| SelectDistinctOnProjection              |     0.6500 μs |   1.7097 μs |   0.2646 μs |     0.6000 μs |             - |
| OrderByNameMatrix                       |    35.8750 μs |   8.9443 μs |   1.3841 μs |    35.5000 μs |       13456 B |
| SelectOrderByName                       |    39.5800 μs |  43.0338 μs |  11.1757 μs |    36.3000 μs |       13456 B |
| SelectOrderByNameMatrix                 |    41.7500 μs |  41.8889 μs |  10.8784 μs |    38.6500 μs |       13456 B |
| OrderByOrdinalMatrix                    |    29.0500 μs |  33.8705 μs |   5.2415 μs |    29.6500 μs |       17408 B |
| SelectOrderByOrdinal                    |    42.3250 μs | 111.3769 μs |  17.2357 μs |    36.5000 μs |       17408 B |
| SelectOrderByOrdinalMatrix              |    64.3400 μs |  62.2952 μs |  16.1779 μs |    66.3000 μs |       17408 B |
| OrderByNameDescendingMatrix             |    34.4200 μs |  44.5955 μs |  11.5813 μs |    27.7000 μs |       13472 B |
| SelectOrderByNameDescending             |    51.9400 μs | 100.0492 μs |  25.9825 μs |    44.0000 μs |       13472 B |
| SelectOrderByNameDescendingMatrix       |    48.4250 μs |  30.1915 μs |   4.6722 μs |    49.2500 μs |       13184 B |
| NamePaginationMatrix                    |    96.7500 μs |  43.0471 μs |   6.6616 μs |    95.2500 μs |       13888 B |
| SelectNamePaginationMatrix              |    65.4500 μs |  27.7414 μs |   4.2930 μs |    65.5500 μs |       13888 B |
| GroupByNameInitialMatrix                |   178.2250 μs | 212.3432 μs |  32.8603 μs |   187.0500 μs |       46672 B |
| SelectGroupByNameInitialMatrix          |   106.6600 μs |  60.3284 μs |  15.6671 μs |    98.4000 μs |       46672 B |
| GroupByNameHavingMatrix                 |    49.0250 μs |  31.4603 μs |   4.8685 μs |    49.3000 μs |       12896 B |
| SelectGroupByNameHaving                 |    66.3000 μs |  23.1822 μs |   3.5875 μs |    66.2500 μs |       12896 B |
| SelectGroupByNameHavingMatrix           |    88.0000 μs | 112.2273 μs |  29.1451 μs |    73.0000 μs |       12896 B |
| GroupByOrdinalMatrix                    |    59.8000 μs |  37.3940 μs |   5.7868 μs |    62.1000 μs |       17032 B |
| SelectGroupByOrdinal                    |    61.0600 μs |  20.4784 μs |   5.3182 μs |    57.7000 μs |       17032 B |
| SelectGroupByOrdinalMatrix              |    66.7750 μs |   8.9287 μs |   1.3817 μs |    67.0000 μs |       17032 B |
| DistinctOrderByOrdinalMatrix            |    53.7500 μs |  31.8872 μs |   4.9346 μs |    53.9500 μs |       16880 B |
| SelectDistinctOrderByOrdinal            |    67.1500 μs | 110.8805 μs |  28.7953 μs |    62.4500 μs |       16880 B |
| SelectDistinctOrderByOrdinalMatrix      |    26.8750 μs |   7.8325 μs |   1.2121 μs |    27.3500 μs |       16880 B |
| DistinctLikeOrderByOrdinalMatrix        |    46.4500 μs |  39.2908 μs |   6.0803 μs |    45.5000 μs |       13744 B |
| SelectDistinctLikeOrderByOrdinal        |    47.2250 μs |  18.3561 μs |   2.8406 μs |    46.5000 μs |       13744 B |
| SelectDistinctLikeOrderByOrdinalMatrix  |    53.2500 μs |  23.2332 μs |   3.5954 μs |    52.8000 μs |       13744 B |
| JoinTypedExpressionMatrix               |   163.4600 μs | 104.1681 μs |  27.0521 μs |   168.6000 μs |       43552 B |
| JoinNullAggregateMatrix                 |   141.8000 μs |  95.3766 μs |  14.7596 μs |   147.3500 μs |       47824 B |
| JoinCastNullMatrix                      |   122.0600 μs |  50.2067 μs |  13.0385 μs |   117.7000 μs |       53928 B |
| JoinCastTextComparisonMatrix            |   108.1500 μs |  33.6458 μs |   5.2067 μs |   108.3500 μs |       54432 B |
| JoinHavingCastMatrix                    |   106.7250 μs | 119.6374 μs |  18.5140 μs |   115.3500 μs |       20904 B |
| JoinLengthNumericMatrix                 |   166.5800 μs | 101.7450 μs |  26.4228 μs |   163.4000 μs |       61288 B |
| JoinTextCaseLengthMatrix                |   124.5200 μs |  57.2966 μs |  14.8798 μs |   118.5000 μs |       64672 B |
| JoinDistinctCaseMatrix                  |    85.7300 μs |  79.2963 μs |  20.5930 μs |    76.1500 μs |       29744 B |
| JoinDistinctHavingMatrix                |    88.2300 μs |  30.6064 μs |   7.9484 μs |    86.2500 μs |       21816 B |
| SelectJoinTypedExpressionMatrix         |   170.3800 μs | 112.5908 μs |  29.2395 μs |   164.8000 μs |       43552 B |
| SelectJoinNullAggregateMatrix           |   147.4200 μs | 142.6567 μs |  37.0475 μs |   136.8000 μs |       47824 B |
| SelectJoinCastNullMatrix                |   146.2200 μs | 166.2891 μs |  43.1847 μs |   143.4000 μs |       53304 B |
| SelectJoinCastTextComparisonMatrix      |   119.9500 μs |  46.3119 μs |   7.1668 μs |   122.0500 μs |       54432 B |
| SelectJoinHavingCastMatrix              |    82.3750 μs |  60.9631 μs |   9.4341 μs |    83.3500 μs |       20904 B |
| SelectJoinLengthNumericMatrix           |   117.4000 μs |  21.4689 μs |   5.5754 μs |   115.7000 μs |       61288 B |
| SelectJoinTextCaseLengthMatrix          |   185.7800 μs | 104.3121 μs |  27.0895 μs |   197.0000 μs |       64672 B |
| SelectJoinDistinctCaseMatrix            |   137.1600 μs |  70.9499 μs |  18.4255 μs |   133.1000 μs |       29744 B |
| SelectJoinDistinctHavingMatrix          |    87.7600 μs |  37.8125 μs |   9.8198 μs |    87.3000 μs |       21816 B |
| SelectJoinTemporalMatrix                |    86.1000 μs |  38.1729 μs |   9.9134 μs |    83.1000 μs |       33968 B |
| SelectJoinWindowMatrix                  |    98.0400 μs |  43.0804 μs |  11.1879 μs |    97.8000 μs |       25696 B |
| SelectJoinWindowTemporalMatrix          |   142.4000 μs |  85.1872 μs |  13.1828 μs |   143.1000 μs |       37432 B |
| SelectJoinWindowAggregateTemporalMatrix |   199.7600 μs |  97.1243 μs |  25.2229 μs |   197.9000 μs |       45368 B |
| StringSplitProjection                   |     3.8000 μs |   5.1948 μs |   1.3491 μs |     4.5000 μs |             - |
| SelectStringSplitFunction               |     0.6400 μs |   1.2358 μs |   0.3209 μs |     0.6000 μs |             - |
| ForJsonPathProjection                   |     0.8500 μs |   1.8265 μs |   0.4743 μs |     0.8500 μs |             - |
| SelectForJsonPath                       |     0.5800 μs |   1.5970 μs |   0.4147 μs |     0.6000 μs |             - |
| JoinWindowTemporalMatrix                |   126.1750 μs |  98.5340 μs |  15.2483 μs |   126.9000 μs |       37432 B |
| JoinTemporalMatrix                      |   121.0600 μs | 156.8263 μs |  40.7273 μs |   101.1000 μs |       33968 B |
| JoinWindowMatrix                        |   102.5750 μs |  11.6001 μs |   1.7951 μs |   102.4500 μs |       25696 B |
| JoinWindowAggregateTemporalMatrix       |   146.8500 μs |  93.7389 μs |  14.5062 μs |   152.0000 μs |       45368 B |
| ApplyTemporalComposite                  |   153.7750 μs |  40.6588 μs |   6.2920 μs |   153.9500 μs |       27576 B |
| SelectApplyTemporalComposite            |   171.2800 μs |  66.2610 μs |  17.2078 μs |   176.6000 μs |       27576 B |
| ApplyWindowTemporalComposite            |   275.8250 μs | 339.6611 μs |  52.5629 μs |   290.5500 μs |       27600 B |
| SelectApplyWindowTemporalComposite      |   223.2000 μs |  85.1496 μs |  13.1770 μs |   226.9500 μs |       27600 B |
| PartitionPruningSelect                  |    37.0400 μs |  38.4193 μs |   9.9774 μs |    35.8000 μs |        3360 B |
| SelectPartitionPruning                  |    30.6250 μs |  42.1910 μs |   6.5291 μs |    29.2000 μs |        3360 B |
| WindowLead                              |    92.2000 μs |  67.2607 μs |  17.4674 μs |    96.6000 μs |        3272 B |
| WindowRankDenseRank                     |   222.4200 μs |  62.9927 μs |  16.3590 μs |   213.1000 μs |       32096 B |
| WindowFirstLastValue                    |   128.5750 μs | 101.8625 μs |  15.7633 μs |   129.7500 μs |       36952 B |
| WindowNtile                             |    95.9700 μs | 101.3467 μs |  26.3194 μs |    81.1500 μs |       22152 B |
| WindowPercentRankCumeDist               |   109.1400 μs |  25.2674 μs |   6.5619 μs |   109.6000 μs |       27432 B |
| WindowNthValue                          |    77.4400 μs |  45.8935 μs |  11.9184 μs |    76.7000 μs |       26456 B |
| SelectWindowRankDenseRank               |   177.8100 μs |  83.2120 μs |  21.6099 μs |   176.1500 μs |       32096 B |
| SelectWindowFirstLastValue              |   156.1000 μs | 203.6723 μs |  52.8931 μs |   180.8000 μs |       36952 B |
| SelectWindowNtile                       |    75.6600 μs |  33.9060 μs |   8.8053 μs |    73.3000 μs |       22152 B |
| SelectWindowPercentRankCumeDist         |   113.4000 μs | 118.8356 μs |  30.8612 μs |   105.3000 μs |       27432 B |
| SelectWindowNthValue                    |    75.3700 μs |  48.6291 μs |  12.6288 μs |    69.3500 μs |       26744 B |
| InsertBatch10                           |   234.0000 μs | 117.0669 μs |  30.4019 μs |   226.4000 μs |       18480 B |
| BatchInsert10                           |   171.0400 μs |  77.8128 μs |  20.2077 μs |   156.8000 μs |       14136 B |
| BatchInsert100                          |   256.2400 μs |  55.6752 μs |  14.4587 μs |   251.6000 μs |       42584 B |
| BatchMixedReadWrite                     |   259.0700 μs | 327.8811 μs |  85.1497 μs |   263.6500 μs |       11520 B |
| BatchScalar                             |   231.1200 μs |  96.0820 μs |  24.9522 μs |   245.3000 μs |       12064 B |
| BatchNonQuery                           |   257.2600 μs | 165.9426 μs |  43.0948 μs |   275.2000 μs |       12232 B |
| BatchReaderMultiResult                  |   223.3600 μs | 106.2400 μs |  27.5902 μs |   229.1000 μs |       10480 B |
| BatchTransactionControl                 |   256.9000 μs | 185.3370 μs |  48.1314 μs |   265.2000 μs |        9976 B |
| ParseMultiStatementBatch                |     5.8750 μs |   4.1335 μs |   0.6397 μs |     6.0500 μs |        3064 B |
| RowCountInBatch                         |   232.7100 μs | 133.3303 μs |  34.6255 μs |   240.5500 μs |        9528 B |
| BatchRowCountInBatch                    |   316.8100 μs |  66.5536 μs |  17.2837 μs |   311.3500 μs |        9528 B |
| RowCountAfterInsert                     |   279.8800 μs |  58.2469 μs |  15.1265 μs |   288.1000 μs |        7696 B |
| RowCountAfterUpdate                     |   198.2750 μs | 189.1531 μs |  29.2716 μs |   195.9000 μs |        9632 B |
| RowCountAfterSelect                     |    45.3250 μs |  13.1204 μs |   2.0304 μs |    45.6500 μs |        2128 B |
| ConnectionOpen                          |    70.0200 μs |  45.0249 μs |  11.6928 μs |    67.4000 μs |        1456 B |
| CreateSchema                            |   150.7600 μs |  56.3443 μs |  14.6324 μs |   147.2000 μs |        4160 B |
| CreateTable                             |   122.1250 μs |  90.2142 μs |  13.9607 μs |   119.2000 μs |        3200 B |
| InsertSingle                            |   184.8750 μs | 157.5307 μs |  24.3780 μs |   194.8000 μs |        9112 B |
| InsertCustomStartId                     |   270.6200 μs |  75.2461 μs |  19.5412 μs |   275.6000 μs |       11632 B |
| InsertDefaultColumns                    |   305.6600 μs |  49.6566 μs |  12.8957 μs |   303.6000 μs |       23016 B |
| InsertNullableColumns                   |   329.8250 μs | 284.9805 μs |  44.1010 μs |   341.1000 μs |       20712 B |
| InsertNotNullWithoutDefault             |   244.8250 μs |  91.1444 μs |  14.1047 μs |   240.0500 μs |       14544 B |
| CheckConstraintsValidInsert             |   424.2400 μs | 311.4872 μs |  80.8922 μs |   451.8000 μs |       20264 B |
| CheckConstraintsInvalidInsert           |   479.6250 μs | 172.7189 μs |  26.7284 μs |   491.6000 μs |       20064 B |
| CheckConstraintsInvalidUpdate           |   407.7500 μs | 189.6690 μs |  29.3515 μs |   409.8500 μs |       26688 B |
| InsertBatch100                          |   528.3500 μs |  94.9722 μs |  14.6971 μs |   522.6500 μs |      111792 B |
| InsertBatch100Parallel                  | 2,465.5800 μs | 391.2066 μs | 101.5951 μs | 2,443.0000 μs |      194536 B |
| SelectByPk                              |    50.8400 μs |  50.7048 μs |  13.1679 μs |    42.5000 μs |        2824 B |
| SelectJoin                              |    48.3250 μs |  35.5091 μs |   5.4951 μs |    47.9500 μs |        2456 B |
| SelectJoinCount                         |    46.5000 μs |  55.7393 μs |  14.4753 μs |    42.7000 μs |        1880 B |
| AllRowsCount                            |    55.1000 μs |  39.4883 μs |  10.2550 μs |    53.3000 μs |        3520 B |
| SelectAllRowsCount                      |   157.1400 μs |  58.4218 μs |  15.1719 μs |   159.7000 μs |        3520 B |
| AllRowsSnapshot                         |   171.9300 μs |  98.0117 μs |  25.4533 μs |   161.1500 μs |        4272 B |
| SelectAllRowsSnapshot                   |    69.7400 μs |  31.1148 μs |   8.0804 μs |    69.1000 μs |        4272 B |
| UpdateByPk                              |   231.7200 μs |  71.3863 μs |  18.5388 μs |   229.6000 μs |       10568 B |
| UpdateDeleteRoundTrip                   |   207.6200 μs | 156.7584 μs |  40.7097 μs |   188.8000 μs |       12224 B |
| ParameterUpdateDeleteRoundTrip          |   219.7000 μs | 149.3400 μs |  23.1105 μs |   226.1000 μs |       12224 B |
| DeleteByPk                              |   182.6250 μs |  58.4810 μs |   9.0500 μs |   183.8000 μs |       10888 B |
| ParameterProjection                     |   637.1800 μs | 496.8161 μs | 129.0216 μs |   567.4000 μs |       27096 B |
| ParameterInsertSingle                   |   293.4000 μs | 180.0865 μs |  46.7679 μs |   266.4000 μs |       17720 B |
| ParameterInsertRoundTrip                |   487.0600 μs | 353.1257 μs |  91.7056 μs |   464.4000 μs |       74680 B |
| ParameterInsertNullRoundTrip            |   492.1400 μs | 134.1292 μs |  34.8329 μs |   489.1000 μs |       35696 B |
| ParameterSelectByNameMatrix             |    75.1000 μs |  68.1830 μs |  17.7069 μs |    72.0000 μs |        8256 B |
| ParameterSelectByIdMatrix               |    41.2250 μs |  34.5998 μs |   5.3544 μs |    41.9000 μs |        7752 B |
| ParameterRoundTripMatrix                |   279.5250 μs |  21.6091 μs |   3.3440 μs |   279.2000 μs |       34920 B |
| ParameterTypeMatrix                     |   418.8200 μs | 232.0968 μs |  60.2748 μs |   395.7000 μs |       54912 B |
| ParameterDateCurrencyMatrix             |   375.4800 μs | 298.7588 μs |  77.5867 μs |   336.6000 μs |       20312 B |
| SelectParameterByName                   |    43.6000 μs |  44.0297 μs |  11.4344 μs |    43.7000 μs |        8256 B |
| SelectParameterById                     |    43.0250 μs |  16.4442 μs |   2.5448 μs |    42.4000 μs |        8328 B |
| SelectParameterRoundTripMatrix          |   264.9750 μs |  67.2448 μs |  10.4062 μs |   268.2000 μs |       34920 B |
| SelectParameterTypeMatrix               |   364.9800 μs | 160.2244 μs |  41.6098 μs |   372.7000 μs |       54912 B |
| SelectParameterDateCurrencyMatrix       |   362.4400 μs | 158.3731 μs |  41.1290 μs |   369.4000 μs |       20312 B |
| TypedFieldStorageMatrix                 |   535.9700 μs | 233.2601 μs |  60.5769 μs |   518.8500 μs |      197912 B |
| TypedFieldFunctionMatrix                |   242.0900 μs | 131.1190 μs |  34.0512 μs |   228.2500 μs |       80056 B |
| TypedFieldCalculationMatrix             |   247.4100 μs | 168.5466 μs |  43.7710 μs |   239.9500 μs |       71424 B |
| TypedFieldAndFunctionBlend              |   245.5000 μs | 131.7002 μs |  34.2021 μs |   228.1000 μs |       21760 B |
| TypedFieldCompoundPredicateMatrix       |   200.8000 μs |  63.7241 μs |   9.8614 μs |   200.2500 μs |       11712 B |
| TypedFieldCastCalculationMatrix         |   261.4000 μs | 159.1225 μs |  41.3236 μs |   281.6000 μs |       80872 B |
| CastCalculationMatrix                   |   379.7250 μs | 254.7141 μs |  39.4173 μs |   396.8000 μs |       80872 B |
| TypedFieldNullComparisonMatrix          |   205.2750 μs |  82.3245 μs |  12.7398 μs |   203.5000 μs |       64328 B |
| NullComparisonMatrix                    |   231.5750 μs |  77.9581 μs |  12.0641 μs |   233.2000 μs |       63752 B |
| TypedFieldTextLengthMatrix              |   333.9200 μs | 167.5644 μs |  43.5159 μs |   314.3000 μs |       68512 B |
| TextLengthMatrix                        |   244.9700 μs | 146.7263 μs |  38.1044 μs |   226.3500 μs |       68512 B |
| TypedFieldTextCaseMatrix                |   257.1600 μs | 154.9303 μs |  40.2349 μs |   269.1000 μs |       85856 B |
| TextCaseMatrix                          |   193.2750 μs |  95.8139 μs |  14.8273 μs |   193.5000 μs |       85856 B |
| TypedFieldPredicateMatrix               |   232.7800 μs | 150.7313 μs |  39.1444 μs |   218.7000 μs |       52264 B |
| StoredProcedureCall                     |     0.8750 μs |   3.0934 μs |   0.4787 μs |     0.9000 μs |             - |
| ExecutionPlan                           |    30.6500 μs |  41.4055 μs |   6.4075 μs |    29.7000 μs |        2192 B |
| ExecutionPlanSelect                     |    23.8500 μs |  16.8879 μs |   2.6134 μs |    23.9500 μs |        2192 B |
| ExecutionPlanJoin                       |    45.4600 μs |  57.1860 μs |  14.8510 μs |    38.7000 μs |        2200 B |
| ExecutionPlanDml                        |    49.1400 μs |  68.3381 μs |  17.7472 μs |    45.2000 μs |        2032 B |
| DebugTraceSelect                        |    54.2500 μs |  56.2972 μs |   8.7121 μs |    53.0500 μs |        2536 B |
| DebugTraceBatch                         |    61.9000 μs |  46.0905 μs |   7.1326 μs |    60.8500 μs |        4328 B |
| DebugTraceJson                          |    30.5750 μs |  38.4850 μs |   5.9556 μs |    31.7000 μs |        1920 B |
| LastExecutionPlansHistory               |    39.4200 μs |  49.7131 μs |  12.9103 μs |    40.5000 μs |        3160 B |
| ParseStringAggregateWithinGroup         |     4.0750 μs |   4.7007 μs |   0.7274 μs |     4.3500 μs |        1720 B |
| Upsert                                  |   215.6700 μs |  67.3100 μs |  17.4802 μs |   218.4500 μs |       10152 B |
| MergeInsertThenUpdate                   |     0.9000 μs |   0.8342 μs |   0.1291 μs |     0.9000 μs |             - |
| UpsertInsertThenUpdate                  |   341.4700 μs | 198.4452 μs |  51.5356 μs |   315.7500 μs |       13448 B |
| StringAggregate                         |    35.1400 μs |  51.1220 μs |  13.2762 μs |    28.8000 μs |        1744 B |
| DateScalar                              |    64.2800 μs |  43.5322 μs |  11.3052 μs |    64.0000 μs |        1480 B |
| ScalarTemporalMatrix                    |   112.7400 μs |  86.0102 μs |  22.3366 μs |   115.8000 μs |        6616 B |
| MathFunctions                           |    57.9250 μs |  24.9122 μs |   3.8552 μs |    57.9500 μs |       12336 B |
| MathLogBaseFunction                     |     1.0250 μs |   3.1822 μs |   0.4924 μs |     1.0500 μs |             - |
| MathLog2Function                        |     1.0100 μs |   0.5166 μs |   0.1342 μs |     0.9500 μs |             - |
| MathPiFunction                          |     2.1000 μs |   1.1192 μs |   0.1732 μs |     2.1000 μs |             - |
| MathRandFunction                        |     2.4250 μs |   3.2685 μs |   0.5058 μs |     2.4500 μs |             - |
| MathRemainderFunction                   |     1.2000 μs |   2.2120 μs |   0.5745 μs |     1.1000 μs |             - |
| MathTruncFunction                       |     1.4000 μs |   2.1754 μs |   0.3367 μs |     1.4000 μs |             - |
| MathCotFunction                         |     1.9100 μs |   1.8785 μs |   0.4879 μs |     1.8500 μs |             - |
| MySqlUtilityMathFunctions               |     1.7500 μs |   2.0091 μs |   0.3109 μs |     1.8500 μs |             - |
| GreatestLeastModFunctions               |     2.1600 μs |   4.8064 μs |   1.2482 μs |     2.3000 μs |             - |
| Db2AliasMathFunctions                   |     1.5400 μs |   2.0843 μs |   0.5413 μs |     1.6000 μs |             - |
| FirebirdAliasMathFunctions              |     0.7100 μs |   1.3776 μs |   0.3578 μs |     0.8500 μs |             - |
| MathTranscendentalFunctions             |     1.2300 μs |   4.2479 μs |   1.1032 μs |     0.7500 μs |             - |
| SqlServerMetadataFunctions              |   145.5800 μs |  69.1045 μs |  17.9462 μs |   153.1000 μs |       24936 B |
| ScopeIdentity                           |   129.6200 μs |  26.6883 μs |   6.9309 μs |   132.4000 μs |       24512 B |
| SqlServerSystemFunctions                |    98.6500 μs |  38.1713 μs |   5.9071 μs |    96.8500 μs |       24848 B |
| SqlServerSpecialFunctions               |   126.6600 μs |  25.6806 μs |   6.6692 μs |   126.9000 μs |       24584 B |
| SqlServerContextFunctions               |   174.4800 μs | 101.5437 μs |  26.3706 μs |   175.4000 μs |       24616 B |
| SqlServerTransactionStateFunctions      |   134.5500 μs | 154.2603 μs |  23.8720 μs |   132.0500 μs |       24664 B |
| SqlServerSessionFunctions               |   147.4250 μs | 118.0764 μs |  18.2725 μs |   154.7500 μs |       24488 B |
| StringBasicFunctions                    |   112.5400 μs |  90.3723 μs |  23.4694 μs |    98.6000 μs |       24544 B |
| StringUtilityFunctions                  |   160.3400 μs | 108.6443 μs |  28.2146 μs |   149.3000 μs |       24632 B |
| StringMetadataFunctions                 |   140.6400 μs |  89.7174 μs |  23.2993 μs |   148.3000 μs |       24600 B |
| StringEscape                            |     2.2700 μs |   4.5186 μs |   1.1735 μs |     2.1500 μs |             - |
| Translate                               |     0.3500 μs |   1.3452 μs |   0.2082 μs |     0.3500 μs |             - |
| FormatMessage                           |     4.4800 μs |   7.4288 μs |   1.9292 μs |     5.7000 μs |             - |
| IsJson                                  |     1.3250 μs |   2.8105 μs |   0.4349 μs |     1.2500 μs |             - |
| Format                                  |     3.2400 μs |   4.0897 μs |   1.0621 μs |     3.2000 μs |             - |
| ParseFamily                             |   187.4750 μs | 104.8163 μs |  16.2204 μs |   191.2000 μs |       24504 B |
| Soundex                                 |   122.3300 μs |  42.9915 μs |  11.1648 μs |   120.0500 μs |       24184 B |
| Compression                             |   141.5400 μs |  82.1486 μs |  21.3337 μs |   146.3000 μs |       24512 B |
| ApproxCountDistinct                     |   145.5250 μs | 154.6801 μs |  23.9369 μs |   146.9500 μs |       24680 B |
| PercentileAggregateFunctions            |     3.2500 μs |   2.4201 μs |   0.6285 μs |     3.1500 μs |             - |
| SqlServerAggregateFunctions             |   100.6000 μs |  17.4114 μs |   2.6944 μs |   100.2500 μs |       24800 B |
| StringAggregateOrdered                  |    51.0600 μs |  67.6452 μs |  17.5672 μs |    43.1000 μs |        2416 B |
| StringAggregateDistinct                 |    61.7600 μs |  84.9190 μs |  22.0532 μs |    51.8000 μs |        2448 B |
| StringAggregateCustomSeparator          |   138.5600 μs |  58.7104 μs |  15.2469 μs |   136.5000 μs |        2416 B |
| StringAggregateLargeGroup               |    49.3500 μs |  57.6664 μs |   8.9239 μs |    50.0000 μs |        1896 B |
| StringAggregateSummaryMatrix            |    62.0000 μs |  25.2321 μs |   3.9047 μs |    62.8500 μs |        5120 B |
| StringAggregateGroupCaseMatrix          |    87.0200 μs |  89.0592 μs |  23.1284 μs |    84.8000 μs |       25224 B |
| StringAggregationSummaryMatrix          |    88.8200 μs | 104.0684 μs |  27.0262 μs |    94.1000 μs |        5696 B |
| StringAggregationGroupCaseMatrix        |    99.0400 μs | 110.0451 μs |  28.5784 μs |    95.8000 μs |       25224 B |
| StringAggregationVariants               |   102.4500 μs |  58.0213 μs |   8.9789 μs |   102.6500 μs |        8232 B |
| ParseJsonExtract                        |     3.8200 μs |   4.6320 μs |   1.2029 μs |     3.7000 μs |        1472 B |
| JsonInsertCast                          |    66.2000 μs |  63.2743 μs |  16.4321 μs |    68.8000 μs |        2048 B |
| JsonInsertCastReturnsNull               |    45.6800 μs |  36.1524 μs |   9.3887 μs |    45.7000 μs |        2048 B |
| JsonScalarRead                          |    54.2600 μs |  76.9968 μs |  19.9958 μs |    47.3000 μs |        2120 B |
| JsonPathRead                            |    88.5400 μs |  26.4023 μs |   6.8566 μs |    89.3000 μs |        1200 B |
| JsonMissingPathRead                     |    28.2000 μs |  15.1593 μs |   2.3459 μs |    28.7500 μs |        2016 B |
| JsonMissingPathReturnsNull              |    39.6800 μs |  61.7938 μs |  16.0476 μs |    34.3000 μs |        2016 B |
| JsonQueryRootFragment                   |     1.7200 μs |   4.1240 μs |   1.0710 μs |     1.6000 μs |             - |
| JsonModifyReplace                       |     3.3600 μs |   3.6184 μs |   0.9397 μs |     3.5000 μs |             - |
| JsonTypedFieldMatrix                    |   486.7200 μs | 369.3421 μs |  95.9170 μs |   455.1000 μs |       80504 B |
| JsonEachFromArray                       |    54.9000 μs |  83.9586 μs |  21.8038 μs |    48.7000 μs |        3032 B |
| JsonEachFromObject                      |   101.4500 μs |  84.3005 μs |  21.8926 μs |   108.3500 μs |        3160 B |
| JsonTreeStructure                       |    47.9000 μs |  63.4614 μs |   9.8207 μs |    46.0000 μs |        5336 B |
| OpenJsonArray                           |     1.3200 μs |   4.0879 μs |   1.0616 μs |     0.9000 μs |             - |
| CreateTableWithFK                       |   214.0750 μs |  92.7866 μs |  14.3588 μs |   218.6000 μs |       11448 B |
| CreateTableWithFKInsert                 |   220.5000 μs | 117.4139 μs |  18.1699 μs |   224.7000 μs |       11560 B |
| InsertInTableWithFK                     |   350.8000 μs | 171.7224 μs |  26.5742 μs |   353.9000 μs |       11560 B |
| DropTable                               |   146.3750 μs |  51.8931 μs |   8.0305 μs |   143.2000 μs |        3872 B |
| TempTableCreateAndUse                   |   113.7250 μs |  68.8626 μs |  10.6566 μs |   109.1000 μs |        4208 B |
| TempTableCrossConnectionIsolation       |   182.0750 μs | 126.4255 μs |  19.5645 μs |   178.8500 μs |        8328 B |
| ResetVolatileData                       |   100.9800 μs |  33.2389 μs |   8.6320 μs |    95.0000 μs |        3200 B |
| ResetAllVolatileData                    |    72.7700 μs |  58.6547 μs |  15.2324 μs |    75.6500 μs |        3200 B |
| ConnectionReopenAfterClose              |    59.1400 μs |  22.5182 μs |   5.8479 μs |    56.1000 μs |        2200 B |
| FluentSchemaBuild                       |     2.3000 μs |   2.3423 μs |   0.6083 μs |     2.0000 μs |         504 B |
| FluentSeed100                           |     8.7200 μs |  12.5911 μs |   3.2699 μs |     7.4000 μs |        8616 B |
| FluentSeed1000                          |    35.6000 μs |  22.3719 μs |   5.8099 μs |    38.0000 μs |       80040 B |
| FluentScenarioCompose                   |     6.6500 μs |   9.9969 μs |   2.5962 μs |     7.7500 μs |        1896 B |
| SchemaSnapshotExport                    |    13.3800 μs |  13.5086 μs |   3.5081 μs |    13.3000 μs |         232 B |
| SchemaSnapshotToJson                    |    13.1500 μs |  19.8717 μs |   3.0752 μs |    12.5500 μs |         992 B |
| SchemaSnapshotLoadJson                  |    32.8200 μs |  44.2115 μs |  11.4816 μs |    29.5000 μs |        1360 B |
| SchemaSnapshotApply                     |    13.1500 μs |  24.1872 μs |   3.7430 μs |    11.9000 μs |         616 B |
| SchemaSnapshotRoundTrip                 |    49.1400 μs |  57.9868 μs |  15.0590 μs |    47.4000 μs |        1752 B |
| SchemaSnapshotCompare                   |    59.3800 μs |  68.1049 μs |  17.6866 μs |    49.9000 μs |        5816 B |
| TemporalCurrentTimestamp                |    74.2200 μs |  72.6004 μs |  18.8541 μs |    86.0000 μs |        1096 B |
| TemporalDateAdd                         |    59.5000 μs |  44.5103 μs |  11.5592 μs |    55.4000 μs |        1496 B |
| TemporalNowWhere                        |    38.6900 μs |  41.5036 μs |  10.7784 μs |    33.7500 μs |        2264 B |
| TemporalNowOrderBy                      |    58.0500 μs |  63.8419 μs |   9.8796 μs |    54.2000 μs |        2344 B |
| TemporalFieldMatrix                     |   283.1800 μs | 177.7445 μs |  46.1597 μs |   291.3000 μs |       65432 B |
| TemporalComparisonMatrix                |   597.1200 μs |  95.2446 μs |  24.7347 μs |   584.8000 μs |       45280 B |
| TemporalArithmeticMatrix                |   395.8200 μs | 388.6383 μs | 100.9281 μs |   332.4000 μs |       53200 B |
| TemporalDateTrunc                       |     0.9750 μs |   0.9693 μs |   0.1500 μs |     0.9000 μs |             - |
| TemporalTimeZoneOffset                  |     2.0800 μs |   3.3833 μs |   0.8786 μs |     1.8000 μs |             - |
| TemporalFromParts                       |     2.7200 μs |   4.1240 μs |   1.0710 μs |     2.5000 μs |             - |
| TemporalEndOfMonth                      |     1.8300 μs |   4.1240 μs |   1.0710 μs |     1.6500 μs |             - |
| TemporalDateDiffBig                     |     1.4800 μs |   3.3503 μs |   0.8701 μs |     1.8000 μs |             - |
| SavepointCreate                         |    52.8250 μs |  11.4187 μs |   1.7671 μs |    52.5000 μs |        3112 B |
| RollbackToSavepoint                     |   481.6000 μs | 357.4089 μs |  92.8180 μs |   506.8000 μs |       14584 B |
| ReleaseSavepoint                        |    33.7200 μs |  30.8909 μs |   8.0223 μs |    35.8000 μs |        3656 B |
| NestedSavepointFlow                     |   405.7400 μs | 299.1779 μs |  77.6955 μs |   371.4000 μs |       16992 B |
| TransactionCommit                       |   490.4000 μs | 339.0922 μs |  88.0612 μs |   482.5000 μs |       12840 B |
| TransactionRollback                     |   505.7750 μs | 160.5657 μs |  24.8477 μs |   502.0000 μs |       12848 B |
| TransactionalUpdateDeleteCommit         |   214.4400 μs | 235.5764 μs |  61.1785 μs |   193.4000 μs |       13552 B |
| ParameterTransactionCommit              |   718.7200 μs | 296.6581 μs |  77.0412 μs |   756.9000 μs |       75568 B |
| ParameterTransactionRollback            |   533.2400 μs | 232.9402 μs |  60.4938 μs |   499.7000 μs |       29904 B |
| TempTableRollback                       |   106.0200 μs |  29.0659 μs |   7.5483 μs |   104.2000 μs |        4776 B |
