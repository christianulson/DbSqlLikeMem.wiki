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
| Method                                  | Mean [μs]    | Error [μs]   | StdDev [μs]   | Median [μs]  | Allocated [B] |
|---------------------------------------- |-------------:|-------------:|--------------:|-------------:|--------------:|
| CteSimple                               |   178.780 μs |   105.996 μs |    27.5268 μs |   168.100 μs |        1960 B |
| SelectCteSimple                         |   101.140 μs |   157.809 μs |    40.9825 μs |   126.300 μs |        1960 B |
| WindowRowNumber                         |   195.780 μs |   242.030 μs |    62.8544 μs |   220.100 μs |        2720 B |
| WindowLag                               |   162.810 μs |   105.524 μs |    27.4043 μs |   174.250 μs |        2344 B |
| SelectExistsPredicate                   |   156.800 μs |   121.127 μs |    31.4563 μs |   151.200 μs |        3280 B |
| SelectNotExistsPredicate                |   170.980 μs |   253.157 μs |    65.7440 μs |   169.700 μs |        3144 B |
| SelectLeftJoinAntiJoin                  |   200.650 μs |    54.782 μs |     8.4776 μs |   199.700 μs |        3136 B |
| SelectCorrelatedCount                   |   138.520 μs |   197.232 μs |    51.2205 μs |   107.100 μs |        3920 B |
| SelectScalarCaseMatrix                  |   241.020 μs |   232.086 μs |    60.2719 μs |   253.400 μs |       29536 B |
| GroupByHaving                           |   159.380 μs |   176.335 μs |    45.7936 μs |   185.500 μs |        3072 B |
| SelectGroupByHaving                     |   167.040 μs |   139.021 μs |    36.1033 μs |   170.700 μs |        3072 B |
| UnionAllProjection                      |   149.820 μs |   212.326 μs |    55.1405 μs |   161.600 μs |        2880 B |
| SelectUnionAllProjection                |   134.820 μs |    58.648 μs |    15.2308 μs |   141.600 μs |        2880 B |
| UnionDistinctProjection                 |   153.430 μs |   139.521 μs |    36.2332 μs |   155.750 μs |        3008 B |
| SelectUnionDistinctProjection           |   182.340 μs |    41.464 μs |    10.7681 μs |   185.100 μs |        3008 B |
| DistinctProjection                      |   112.620 μs |   167.175 μs |    43.4149 μs |    84.900 μs |        2016 B |
| SelectDistinctProjection                |   119.625 μs |   165.375 μs |    25.5920 μs |   126.650 μs |        2016 B |
| MultiJoinAggregate                      |   210.480 μs |   205.109 μs |    53.2661 μs |   232.900 μs |        4456 B |
| SelectMultiJoinAggregate                |   191.860 μs |   175.684 μs |    45.6247 μs |   196.700 μs |        4456 B |
| SelectScalarSubquery                    |   151.900 μs |   189.940 μs |    29.3934 μs |   155.000 μs |        2064 B |
| SelectInSubquery                        |   155.940 μs |   173.520 μs |    45.0627 μs |   171.400 μs |        3200 B |
| SelectNotInSubquery                     |   152.120 μs |    71.600 μs |    18.5944 μs |   146.100 μs |        3056 B |
| SelectBetweenLikeOrderByMatrix          |   157.380 μs |   225.713 μs |    58.6169 μs |   179.000 μs |        9352 B |
| CrossApplyProjection                    |   203.280 μs |   146.134 μs |    37.9505 μs |   199.800 μs |        4552 B |
| SelectCrossApplyProjection              |   188.820 μs |   176.832 μs |    45.9226 μs |   201.700 μs |        4552 B |
| OuterApplyProjection                    |   241.260 μs |   137.754 μs |    35.7744 μs |   245.500 μs |       23896 B |
| SelectOuterApplyProjection              |   452.025 μs |   290.974 μs |    45.0286 μs |   442.800 μs |       23896 B |
| PagedNameProjection                     |   186.060 μs |   200.313 μs |    52.0207 μs |   188.400 μs |        9904 B |
| SelectPagedNameProjection               |   176.580 μs |   250.760 μs |    65.1217 μs |   148.300 μs |        9904 B |
| ParseSimpleSelect                       |    11.440 μs |    22.058 μs |     5.7283 μs |    11.300 μs |         360 B |
| ParseComplexJoin                        |    28.875 μs |    73.264 μs |    11.3377 μs |    31.050 μs |        2184 B |
| ParseInsertReturning                    |    15.660 μs |    19.660 μs |     5.1057 μs |    12.800 μs |        1040 B |
| ParseOnConflictDoUpdate                 |    10.290 μs |    22.677 μs |     5.8892 μs |    11.550 μs |        1616 B |
| ParseAutoDialectTopLimitFetch           |    10.825 μs |    16.102 μs |     2.4918 μs |    11.800 μs |         648 B |
| PivotCount                              |    90.000 μs |   167.368 μs |    43.4649 μs |    64.600 μs |        1408 B |
| SelectPivotCount                        |   105.790 μs |   221.722 μs |    57.5804 μs |   108.950 μs |        1408 B |
| ReturningInsert                         |   437.675 μs |   112.278 μs |    17.3751 μs |   441.950 μs |        8752 B |
| BatchReturningInsert                    |   626.425 μs |   428.114 μs |    66.2511 μs |   642.850 μs |        8752 B |
| ReturningUpdate                         |   925.940 μs |   254.127 μs |    65.9959 μs |   952.400 μs |       10304 B |
| MergeBasic                              |   644.820 μs |   182.983 μs |    47.5202 μs |   636.600 μs |       10464 B |
| RelationalComposite                     |   989.530 μs |   229.907 μs |    59.7060 μs |   977.550 μs |       94944 B |
| SelectRelationalComposite               |   809.850 μs |   121.964 μs |    18.8741 μs |   812.200 μs |       94944 B |
| SelectApplyProjection                   |   224.700 μs |   177.749 μs |    46.1608 μs |   206.800 μs |       28856 B |
| SelectWindowFunctions                   |   306.720 μs |   286.092 μs |    74.2972 μs |   304.800 μs |        6896 B |
| SelectScalarSubqueryCaseMatrix          |   216.720 μs |   378.084 μs |    98.1872 μs |   158.200 μs |       29536 B |
| SelectRangeAndPivot                     |   473.040 μs |   329.997 μs |    85.6992 μs |   518.000 μs |       20864 B |
| InListPredicate                         |    85.780 μs |   170.100 μs |    44.1744 μs |    57.700 μs |        2496 B |
| BetweenPredicate                        |   111.380 μs |    49.203 μs |    12.7780 μs |   114.500 μs |        2656 B |
| LikePredicate                           |    92.760 μs |   125.323 μs |    32.5460 μs |   103.100 μs |        2328 B |
| NotLikePredicate                        |    94.470 μs |   118.687 μs |    30.8226 μs |   107.050 μs |        2808 B |
| NotEqualPredicate                       |   120.780 μs |   109.666 μs |    28.4799 μs |   119.800 μs |        2792 B |
| EqualPredicate                          |    49.625 μs |    71.553 μs |    11.0729 μs |    47.650 μs |        2320 B |
| GreaterThanPredicate                    |   108.190 μs |   146.466 μs |    38.0367 μs |   124.350 μs |        2456 B |
| LessThanPredicate                       |   118.440 μs |   114.969 μs |    29.8572 μs |   128.300 μs |        2456 B |
| GreaterThanOrEqualPredicate             |   159.400 μs |   104.258 μs |    27.0755 μs |   164.300 μs |        2624 B |
| LessThanOrEqualPredicate                |   115.340 μs |   187.001 μs |    48.5635 μs |   104.000 μs |        2624 B |
| NotInSubqueryNull                       |   149.720 μs |   179.338 μs |    46.5734 μs |   164.700 μs |        2880 B |
| SelectInListPredicate                   |   176.220 μs |   199.003 μs |    51.6805 μs |   179.400 μs |        2496 B |
| SelectBetweenPredicate                  |   220.940 μs |   170.293 μs |    44.2245 μs |   218.500 μs |        2656 B |
| SelectLikePredicate                     |   168.120 μs |    42.206 μs |    10.9607 μs |   166.900 μs |        2328 B |
| SelectNotLikePredicate                  |   207.760 μs |   287.498 μs |    74.6623 μs |   215.900 μs |        2808 B |
| SelectNotEqualPredicate                 |   155.800 μs |   202.777 μs |    52.6605 μs |   181.900 μs |        2792 B |
| SelectEqualPredicate                    |   180.900 μs |   241.612 μs |    37.3897 μs |   178.900 μs |        2320 B |
| SelectGreaterThanPredicate              |   133.470 μs |   198.528 μs |    51.5572 μs |   134.050 μs |        2456 B |
| SelectLessThanPredicate                 |   213.825 μs |   173.563 μs |    26.8591 μs |   214.000 μs |        2456 B |
| SelectGreaterThanOrEqualPredicate       |   238.640 μs |   148.203 μs |    38.4878 μs |   225.600 μs |        2624 B |
| SelectLessThanOrEqualPredicate          |   121.450 μs |   193.460 μs |    29.9382 μs |   109.450 μs |        2624 B |
| SelectNotInSubqueryNull                 |   201.625 μs |   216.392 μs |    33.4869 μs |   190.200 μs |        2880 B |
| SelectBetweenLikeOrderBy                |   134.390 μs |   112.741 μs |    29.2784 μs |   129.550 μs |        9352 B |
| CteMaterializedHint                     |    98.420 μs |   115.891 μs |    30.0966 μs |   110.700 μs |        1984 B |
| SelectCteMaterializedHint               |    91.000 μs |   103.285 μs |    26.8227 μs |    99.800 μs |        1984 B |
| DistinctOnProjection                    |     3.140 μs |     6.272 μs |     1.6288 μs |     3.700 μs |             - |
| SelectDistinctOnProjection              |     5.225 μs |     3.707 μs |     0.5737 μs |     5.250 μs |             - |
| OrderByNameMatrix                       |    93.080 μs |   176.133 μs |    45.7413 μs |    72.900 μs |       12544 B |
| SelectOrderByName                       |   106.920 μs |   102.441 μs |    26.6035 μs |   108.600 μs |       12544 B |
| SelectOrderByNameMatrix                 |   123.675 μs |   147.110 μs |    22.7654 μs |   134.050 μs |       12544 B |
| OrderByOrdinalMatrix                    |   160.550 μs |   200.825 μs |    52.1536 μs |   185.350 μs |       16496 B |
| SelectOrderByOrdinal                    |   261.590 μs |   201.240 μs |    52.2613 μs |   249.050 μs |       16496 B |
| SelectOrderByOrdinalMatrix              |   148.980 μs |   198.944 μs |    51.6651 μs |   174.200 μs |       16496 B |
| OrderByNameDescendingMatrix             |   157.240 μs |   179.500 μs |    46.6156 μs |   146.600 μs |       12560 B |
| SelectOrderByNameDescending             |   133.480 μs |   114.517 μs |    29.7398 μs |   133.400 μs |       12560 B |
| SelectOrderByNameDescendingMatrix       |   164.300 μs |   163.423 μs |    42.4404 μs |   174.700 μs |       12560 B |
| NamePaginationMatrix                    |   228.200 μs |   126.778 μs |    32.9238 μs |   241.100 μs |       12976 B |
| SelectNamePaginationMatrix              |   180.210 μs |   213.000 μs |    55.3155 μs |   154.750 μs |       12976 B |
| GroupByNameInitialMatrix                |   317.200 μs |   293.116 μs |    45.3601 μs |   332.900 μs |       49416 B |
| SelectGroupByNameInitialMatrix          |   360.150 μs |   255.285 μs |    39.5057 μs |   376.050 μs |       49416 B |
| GroupByNameHavingMatrix                 |   229.200 μs |   188.075 μs |    48.8424 μs |   232.900 μs |       11984 B |
| SelectGroupByNameHaving                 |   210.300 μs |   196.138 μs |    50.9364 μs |   228.100 μs |       11984 B |
| SelectGroupByNameHavingMatrix           |   145.620 μs |   298.756 μs |    77.5860 μs |   102.000 μs |       11984 B |
| GroupByOrdinalMatrix                    |   213.025 μs |    54.192 μs |     8.3862 μs |   215.750 μs |       16656 B |
| SelectGroupByOrdinal                    |   209.720 μs |   166.784 μs |    43.3132 μs |   209.400 μs |       16656 B |
| SelectGroupByOrdinalMatrix              |   171.760 μs |   163.129 μs |    42.3641 μs |   188.900 μs |       16656 B |
| DistinctOrderByOrdinalMatrix            |   127.875 μs |   205.273 μs |    31.7662 μs |   138.850 μs |       15968 B |
| SelectDistinctOrderByOrdinal            |   136.620 μs |   103.430 μs |    26.8603 μs |   137.900 μs |       15968 B |
| SelectDistinctOrderByOrdinalMatrix      |   164.030 μs |   234.263 μs |    60.8373 μs |   161.850 μs |       15968 B |
| DistinctLikeOrderByOrdinalMatrix        |   150.775 μs |   244.727 μs |    37.8718 μs |   144.850 μs |       12832 B |
| SelectDistinctLikeOrderByOrdinal        |   159.550 μs |   219.252 μs |    56.9390 μs |   135.450 μs |       12832 B |
| SelectDistinctLikeOrderByOrdinalMatrix  |   178.250 μs |   262.787 μs |    40.6666 μs |   190.300 μs |       12832 B |
| JoinTypedExpressionMatrix               |   453.700 μs |   380.943 μs |    98.9296 μs |   506.100 μs |       45248 B |
| JoinNullAggregateMatrix                 |   377.110 μs |   319.855 μs |    83.0653 μs |   354.450 μs |       49520 B |
| JoinCastNullMatrix                      |   397.800 μs |   176.757 μs |    27.3534 μs |   409.300 μs |       55624 B |
| JoinCastTextComparisonMatrix            |   480.740 μs |   225.226 μs |    58.4904 μs |   453.500 μs |       56128 B |
| JoinHavingCastMatrix                    |   296.980 μs |   212.964 μs |    55.3060 μs |   312.300 μs |       22600 B |
| JoinLengthNumericMatrix                 |   406.320 μs |   277.993 μs |    72.1939 μs |   406.300 μs |       62984 B |
| JoinTextCaseLengthMatrix                |   376.800 μs |   145.442 μs |    22.5073 μs |   378.700 μs |       65832 B |
| JoinDistinctCaseMatrix                  |   281.920 μs |   290.438 μs |    75.4257 μs |   298.300 μs |       29880 B |
| JoinDistinctHavingMatrix                |   272.300 μs |   142.478 μs |    37.0011 μs |   279.900 μs |       22976 B |
| SelectJoinTypedExpressionMatrix         |   399.260 μs |   246.675 μs |    64.0606 μs |   383.600 μs |       45248 B |
| SelectJoinNullAggregateMatrix           |   355.150 μs |   352.031 μs |    91.4213 μs |   306.650 μs |       49520 B |
| SelectJoinCastNullMatrix                |   279.120 μs |   358.223 μs |    93.0294 μs |   220.000 μs |       55624 B |
| SelectJoinCastTextComparisonMatrix      |   347.260 μs |   261.015 μs |    67.7848 μs |   370.000 μs |       56128 B |
| SelectJoinHavingCastMatrix              |   268.250 μs |   350.507 μs |    54.2413 μs |   274.300 μs |       22600 B |
| SelectJoinLengthNumericMatrix           |   367.025 μs |   226.201 μs |    35.0049 μs |   369.000 μs |       62984 B |
| SelectJoinTextCaseLengthMatrix          |   356.900 μs |   279.876 μs |    72.6830 μs |   338.300 μs |       65832 B |
| SelectJoinDistinctCaseMatrix            |   274.525 μs |   138.799 μs |    21.4794 μs |   273.900 μs |       29880 B |
| SelectJoinDistinctHavingMatrix          |   311.100 μs |   233.592 μs |    36.1487 μs |   321.950 μs |       22976 B |
| SelectJoinTemporalMatrix                |   394.460 μs |   265.224 μs |    68.8780 μs |   400.500 μs |       35128 B |
| SelectJoinWindowMatrix                  |   341.600 μs |   107.656 μs |    27.9578 μs |   353.000 μs |       25832 B |
| SelectJoinWindowTemporalMatrix          |   387.790 μs |   257.885 μs |    66.9719 μs |   405.450 μs |       38592 B |
| SelectJoinWindowAggregateTemporalMatrix |   467.250 μs |   182.286 μs |    47.3390 μs |   458.950 μs |       46528 B |
| StringSplitProjection                   |     4.720 μs |    14.817 μs |     3.8480 μs |     3.700 μs |             - |
| SelectStringSplitFunction               |     5.020 μs |     8.238 μs |     2.1394 μs |     5.500 μs |             - |
| ForJsonPathProjection                   |     5.730 μs |    13.376 μs |     3.4738 μs |     7.150 μs |             - |
| SelectForJsonPath                       |     5.620 μs |     8.954 μs |     2.3253 μs |     6.500 μs |             - |
| JoinWindowTemporalMatrix                |   366.620 μs |   211.321 μs |    54.8794 μs |   373.900 μs |       38592 B |
| JoinTemporalMatrix                      |   309.480 μs |   178.173 μs |    46.2710 μs |   304.100 μs |       35128 B |
| JoinWindowMatrix                        |   339.150 μs |   239.505 μs |    62.1987 μs |   368.050 μs |       25832 B |
| JoinWindowAggregateTemporalMatrix       |   439.950 μs |   306.930 μs |    79.7088 μs |   419.050 μs |       46528 B |
| ApplyTemporalComposite                  |   399.850 μs |   181.214 μs |    28.0430 μs |   413.400 μs |       28864 B |
| SelectApplyTemporalComposite            |   462.060 μs |   165.772 μs |    43.0505 μs |   470.100 μs |       28864 B |
| ApplyWindowTemporalComposite            |   497.000 μs |   389.688 μs |    60.3047 μs |   517.950 μs |       28888 B |
| SelectApplyWindowTemporalComposite      |   985.640 μs |   379.823 μs |    98.6387 μs | 1,016.800 μs |       28888 B |
| PartitionPruningSelect                  |   208.220 μs |   572.633 μs |   148.7109 μs |   145.300 μs |        2984 B |
| SelectPartitionPruning                  |   100.360 μs |   187.697 μs |    48.7444 μs |    74.500 μs |        2984 B |
| WindowLead                              |   148.340 μs |    74.724 μs |    19.4055 μs |   140.500 μs |        2360 B |
| WindowRankDenseRank                     |   674.180 μs |   320.479 μs |    83.2273 μs |   659.500 μs |       94496 B |
| WindowFirstLastValue                    |   162.720 μs |   188.915 μs |    49.0606 μs |   144.000 μs |       36040 B |
| WindowNtile                             |   153.000 μs |   166.883 μs |    43.3390 μs |   161.300 μs |       21240 B |
| WindowPercentRankCumeDist               |   248.780 μs |   112.741 μs |    29.2784 μs |   237.400 μs |       27056 B |
| WindowNthValue                          |   198.930 μs |    89.780 μs |    23.3156 μs |   208.750 μs |       25832 B |
| SelectWindowRankDenseRank               |   862.320 μs |   356.865 μs |    92.6768 μs |   807.500 μs |       94496 B |
| SelectWindowFirstLastValue              |   256.280 μs |   155.883 μs |    40.4824 μs |   245.600 μs |       36040 B |
| SelectWindowNtile                       |   246.440 μs |    98.640 μs |    25.6165 μs |   238.500 μs |       21240 B |
| SelectWindowPercentRankCumeDist         |   341.775 μs |    96.367 μs |    14.9129 μs |   347.700 μs |       27056 B |
| SelectWindowNthValue                    |   266.160 μs |   179.456 μs |    46.6041 μs |   238.100 μs |       25832 B |
| InsertBatch10                           |   568.350 μs |   425.418 μs |    65.8339 μs |   586.650 μs |       18552 B |
| BatchInsert10                           |   454.340 μs |   190.812 μs |    49.5533 μs |   441.000 μs |       13872 B |
| BatchInsert100                          |   923.450 μs |   241.881 μs |    37.4314 μs |   920.850 μs |       42320 B |
| BatchMixedReadWrite                     |   528.700 μs |   272.939 μs |    70.8813 μs |   559.300 μs |       11352 B |
| BatchScalar                             |   478.225 μs |   143.702 μs |    22.2380 μs |   488.850 μs |       11896 B |
| BatchNonQuery                           |   519.640 μs |    47.453 μs |    12.3235 μs |   524.300 μs |       12112 B |
| BatchReaderMultiResult                  |   615.625 μs |   176.426 μs |    27.3021 μs |   613.900 μs |       10216 B |
| BatchTransactionControl                 |   463.725 μs |   414.667 μs |    64.1702 μs |   489.800 μs |        9712 B |
| ParseMultiStatementBatch                |    14.060 μs |     7.723 μs |     2.0057 μs |    14.500 μs |        2488 B |
| RowCountInBatch                         |   385.530 μs |   302.676 μs |    78.6041 μs |   374.550 μs |        9216 B |
| BatchRowCountInBatch                    |   404.540 μs |   261.937 μs |    68.0242 μs |   444.500 μs |        9216 B |
| RowCountAfterInsert                     |   391.075 μs |    89.559 μs |    13.8594 μs |   389.150 μs |        7288 B |
| RowCountAfterUpdate                     |   555.440 μs |   241.658 μs |    62.7577 μs |   571.000 μs |        9320 B |
| RowCountAfterSelect                     |   126.970 μs |   179.029 μs |    46.4933 μs |   117.250 μs |        1216 B |
| ConnectionOpen                          |    75.520 μs |    86.818 μs |    22.5463 μs |    80.000 μs |         496 B |
| CreateSchema                            |   261.550 μs |   187.810 μs |    29.0638 μs |   273.400 μs |        3296 B |
| CreateTable                             |   286.100 μs |   304.440 μs |    79.0621 μs |   304.200 μs |        3296 B |
| InsertSingle                            |   490.880 μs |   282.689 μs |    73.4133 μs |   509.300 μs |        8752 B |
| InsertCustomStartId                     |   467.140 μs |   250.550 μs |    65.0670 μs |   491.400 μs |       11416 B |
| InsertDefaultColumns                    |   764.730 μs |   251.663 μs |    65.3561 μs |   752.350 μs |       22656 B |
| InsertNullableColumns                   |   760.175 μs |   362.288 μs |    56.0645 μs |   773.800 μs |       20352 B |
| InsertNotNullWithoutDefault             |   634.725 μs |   332.728 μs |    51.4900 μs |   642.300 μs |       14520 B |
| CheckConstraintsValidInsert             |   630.640 μs |   174.558 μs |    45.3321 μs |   637.900 μs |       19904 B |
| CheckConstraintsInvalidInsert           |   959.700 μs |   177.885 μs |    46.1960 μs |   965.500 μs |       21048 B |
| CheckConstraintsInvalidUpdate           | 1,026.900 μs |   334.846 μs |    86.9584 μs | 1,004.000 μs |       26760 B |
| InsertBatch100                          | 3,192.420 μs | 4,158.115 μs | 1,079.8493 μs | 3,037.900 μs |      116184 B |
| InsertBatch100Parallel                  | 5,651.600 μs | 1,087.329 μs |   168.2653 μs | 5,701.950 μs |      198928 B |
| SelectByPk                              |   111.800 μs |   173.225 μs |    44.9859 μs |   123.700 μs |        2448 B |
| SelectJoin                              |   119.300 μs |   112.180 μs |    29.1327 μs |   123.500 μs |        2080 B |
| SelectJoinCount                         |   126.325 μs |   136.021 μs |    21.0494 μs |   126.850 μs |        2080 B |
| AllRowsCount                            |   193.300 μs |   154.910 μs |    40.2295 μs |   205.300 μs |        3240 B |
| SelectAllRowsCount                      |   155.770 μs |   196.963 μs |    51.1506 μs |   139.750 μs |        3240 B |
| AllRowsSnapshot                         |   189.720 μs |    78.752 μs |    20.4516 μs |   192.500 μs |        3992 B |
| SelectAllRowsSnapshot                   |   199.260 μs |   233.841 μs |    60.7277 μs |   198.700 μs |        3992 B |
| UpdateByPk                              |   508.100 μs |   297.491 μs |    77.2575 μs |   513.900 μs |       10304 B |
| UpdateDeleteRoundTrip                   |   454.850 μs |   330.925 μs |    85.9401 μs |   431.050 μs |       12056 B |
| ParameterUpdateDeleteRoundTrip          |   442.475 μs |   440.309 μs |    68.1383 μs |   466.250 μs |       12056 B |
| DeleteByPk                              |   443.960 μs |   222.375 μs |    57.7501 μs |   462.000 μs |       10624 B |
| ParameterProjection                     | 1,017.800 μs |   323.995 μs |    84.1404 μs | 1,035.100 μs |       29272 B |
| ParameterInsertSingle                   |   982.290 μs |   388.823 μs |   100.9761 μs | 1,019.450 μs |       17360 B |
| ParameterInsertRoundTrip                | 1,442.720 μs |   620.045 μs |   161.0236 μs | 1,381.400 μs |       92640 B |
| ParameterInsertNullRoundTrip            |   849.325 μs |   199.836 μs |    30.9248 μs |   839.250 μs |       35848 B |
| ParameterSelectByNameMatrix             |   185.560 μs |   143.747 μs |    37.3307 μs |   198.500 μs |        7344 B |
| ParameterSelectByIdMatrix               |   176.975 μs |   255.159 μs |    39.4861 μs |   185.150 μs |        7416 B |
| ParameterRoundTripMatrix                |   888.960 μs |   464.370 μs |   120.5953 μs |   859.500 μs |       35072 B |
| ParameterTypeMatrix                     |   977.200 μs |   284.928 μs |    44.0929 μs |   997.300 μs |       57088 B |
| ParameterDateCurrencyMatrix             |   668.840 μs |   182.060 μs |    47.2805 μs |   676.600 μs |       19904 B |
| SelectParameterByName                   |   157.990 μs |   216.711 μs |    56.2791 μs |   149.350 μs |        7344 B |
| SelectParameterById                     |   165.940 μs |   134.348 μs |    34.8897 μs |   164.800 μs |        7416 B |
| SelectParameterRoundTripMatrix          | 1,177.540 μs |   420.885 μs |   109.3025 μs | 1,165.900 μs |       35072 B |
| SelectParameterTypeMatrix               | 1,092.450 μs |   252.319 μs |    39.0467 μs | 1,095.250 μs |       57088 B |
| SelectParameterDateCurrencyMatrix       |   910.820 μs |   152.555 μs |    39.6180 μs |   932.400 μs |       19904 B |
| TypedFieldStorageMatrix                 | 1,302.480 μs |   273.004 μs |    70.8981 μs | 1,320.400 μs |      199264 B |
| TypedFieldFunctionMatrix                |   685.800 μs |   383.422 μs |    99.5735 μs |   675.000 μs |       79256 B |
| TypedFieldCalculationMatrix             |   691.325 μs |   601.750 μs |    93.1215 μs |   720.150 μs |       72696 B |
| TypedFieldAndFunctionBlend              |   537.775 μs |   231.081 μs |    35.7601 μs |   542.300 μs |       22024 B |
| TypedFieldCompoundPredicateMatrix       |   427.925 μs |   418.297 μs |    64.7319 μs |   458.250 μs |       10912 B |
| TypedFieldCastCalculationMatrix         |   670.560 μs |   363.609 μs |    94.4280 μs |   692.000 μs |       83192 B |
| CastCalculationMatrix                   |   707.525 μs |   500.544 μs |    77.4597 μs |   702.000 μs |       83192 B |
| TypedFieldNullComparisonMatrix          |   628.450 μs |   378.811 μs |    58.6214 μs |   652.050 μs |       63528 B |
| NullComparisonMatrix                    |   545.340 μs |   367.662 μs |    95.4807 μs |   583.700 μs |       63528 B |
| TypedFieldTextLengthMatrix              |   673.800 μs |   450.648 μs |    69.7382 μs |   683.700 μs |       69784 B |
| TextLengthMatrix                        |   989.460 μs |   597.844 μs |   155.2581 μs |   950.200 μs |       69784 B |
| TypedFieldTextCaseMatrix                |   596.400 μs |   408.259 μs |    63.1785 μs |   596.950 μs |       87664 B |
| TextCaseMatrix                          |   744.260 μs |   423.539 μs |   109.9918 μs |   733.200 μs |       87664 B |
| TypedFieldPredicateMatrix               |   621.175 μs |   243.409 μs |    37.6678 μs |   636.050 μs |       51464 B |
| StoredProcedureCall                     |     3.600 μs |    10.039 μs |     1.5535 μs |     4.200 μs |             - |
| ExecutionPlan                           |    74.630 μs |   130.902 μs |    33.9948 μs |    60.150 μs |        1816 B |
| ExecutionPlanSelect                     |    47.850 μs |    66.892 μs |    10.3517 μs |    44.400 μs |        1816 B |
| ExecutionPlanJoin                       |   134.720 μs |   129.122 μs |    33.5326 μs |   145.900 μs |        2112 B |
| ExecutionPlanDml                        |   110.025 μs |   151.913 μs |    23.5088 μs |   107.950 μs |        1656 B |
| DebugTraceSelect                        |   111.840 μs |   291.968 μs |    75.8232 μs |    68.500 μs |        2160 B |
| DebugTraceBatch                         |   172.225 μs |   350.724 μs |    54.2749 μs |   191.800 μs |        4096 B |
| DebugTraceJson                          |    67.140 μs |    67.769 μs |    17.5995 μs |    71.300 μs |       17368 B |
| LastExecutionPlansHistory               |   139.270 μs |   137.294 μs |    35.6548 μs |   147.250 μs |        2832 B |
| ParseStringAggregateWithinGroup         |    18.820 μs |     9.916 μs |     2.5753 μs |    18.700 μs |        1144 B |
| Upsert                                  |   478.800 μs |   229.602 μs |    59.6268 μs |   493.700 μs |       10464 B |
| MergeInsertThenUpdate                   |     5.600 μs |     9.677 μs |     2.5130 μs |     6.100 μs |             - |
| UpsertInsertThenUpdate                  |   964.975 μs |   242.950 μs |    37.5968 μs |   980.250 μs |       13184 B |
| StringAggregate                         |   115.450 μs |   177.384 μs |    27.4503 μs |   126.950 μs |        1408 B |
| DateScalar                              |    34.375 μs |    79.351 μs |    12.2796 μs |    33.000 μs |        1144 B |
| ScalarTemporalMatrix                    |   226.820 μs |   166.517 μs |    43.2439 μs |   233.600 μs |        6232 B |
| MathFunctions                           |   211.460 μs |   162.937 μs |    42.3141 μs |   228.700 μs |       12488 B |
| MathLogBaseFunction                     |     1.550 μs |     3.008 μs |     0.4655 μs |     1.450 μs |             - |
| MathLog2Function                        |     4.440 μs |    11.386 μs |     2.9569 μs |     2.600 μs |             - |
| MathPiFunction                          |     4.880 μs |     8.398 μs |     2.1811 μs |     5.800 μs |             - |
| MathRandFunction                        |     5.240 μs |     7.014 μs |     1.8215 μs |     5.700 μs |             - |
| MathRemainderFunction                   |     3.980 μs |    12.120 μs |     3.1475 μs |     2.700 μs |             - |
| MathTruncFunction                       |     7.260 μs |     6.723 μs |     1.7459 μs |     7.700 μs |             - |
| MathCotFunction                         |     3.370 μs |    11.684 μs |     3.0343 μs |     2.250 μs |             - |
| MySqlUtilityMathFunctions               |     6.370 μs |     9.179 μs |     2.3837 μs |     6.350 μs |             - |
| GreatestLeastModFunctions               |     6.225 μs |     3.670 μs |     0.5679 μs |     6.450 μs |             - |
| Db2AliasMathFunctions                   |     4.020 μs |    10.960 μs |     2.8464 μs |     2.600 μs |             - |
| FirebirdAliasMathFunctions              |     5.460 μs |     7.544 μs |     1.9591 μs |     6.400 μs |             - |
| MathTranscendentalFunctions             |     5.025 μs |    13.205 μs |     2.0435 μs |     5.850 μs |             - |
| SqlServerMetadataFunctions              |   379.720 μs |   230.374 μs |    59.8275 μs |   391.500 μs |       25128 B |
| ScopeIdentity                           |   285.030 μs |   168.099 μs |    43.6549 μs |   276.150 μs |       24704 B |
| SqlServerSystemFunctions                |   184.925 μs |    84.129 μs |    13.0191 μs |   182.500 μs |       25040 B |
| SqlServerSpecialFunctions               |   472.480 μs |   365.892 μs |    95.0209 μs |   487.300 μs |       24776 B |
| SqlServerContextFunctions               |   291.380 μs |   506.212 μs |   131.4617 μs |   263.200 μs |       24808 B |
| SqlServerTransactionStateFunctions      |   292.220 μs |   146.641 μs |    38.0821 μs |   287.200 μs |       24856 B |
| SqlServerSessionFunctions               |   230.820 μs |   257.393 μs |    66.8441 μs |   198.400 μs |       24872 B |
| StringBasicFunctions                    |   286.200 μs |   186.208 μs |    28.8159 μs |   297.150 μs |       24736 B |
| StringUtilityFunctions                  |   213.150 μs |   220.895 μs |    57.3656 μs |   209.950 μs |       24824 B |
| StringMetadataFunctions                 |   229.575 μs |   118.258 μs |    18.3005 μs |   236.100 μs |       24792 B |
| StringEscape                            |     4.640 μs |    11.732 μs |     3.0468 μs |     5.800 μs |             - |
| Translate                               |     6.900 μs |     7.039 μs |     1.0893 μs |     6.700 μs |             - |
| FormatMessage                           |     4.160 μs |     9.232 μs |     2.3975 μs |     4.500 μs |             - |
| IsJson                                  |     2.980 μs |     7.616 μs |     1.9779 μs |     2.200 μs |             - |
| Format                                  |     3.450 μs |    10.998 μs |     1.7020 μs |     4.250 μs |             - |
| ParseFamily                             |   209.230 μs |   244.196 μs |    63.4169 μs |   189.850 μs |       24696 B |
| Soundex                                 |   186.600 μs |   138.178 μs |    35.8844 μs |   185.700 μs |       24664 B |
| Compression                             |   228.525 μs |   250.939 μs |    38.8331 μs |   230.250 μs |       24704 B |
| ApproxCountDistinct                     |   451.480 μs |   176.355 μs |    45.7988 μs |   457.600 μs |       24776 B |
| PercentileAggregateFunctions            |     8.825 μs |     5.233 μs |     0.8098 μs |     9.100 μs |             - |
| SqlServerAggregateFunctions             |   317.500 μs |   343.213 μs |    53.1126 μs |   335.600 μs |       24896 B |
| StringAggregateOrdered                  |   116.710 μs |   125.665 μs |    32.6347 μs |   110.850 μs |        1504 B |
| StringAggregateDistinct                 |    77.880 μs |   148.693 μs |    38.6150 μs |    61.100 μs |        1536 B |
| StringAggregateCustomSeparator          |   145.540 μs |   194.859 μs |    50.6044 μs |   179.000 μs |        2040 B |
| StringAggregateLargeGroup               |    99.930 μs |   106.683 μs |    27.7053 μs |   108.750 μs |        1560 B |
| StringAggregateSummaryMatrix            |   121.700 μs |   198.982 μs |    51.6749 μs |    98.200 μs |        4928 B |
| StringAggregateGroupCaseMatrix          | 1,413.010 μs | 1,446.206 μs |   375.5750 μs | 1,346.650 μs |      465744 B |
| StringAggregationSummaryMatrix          |   120.360 μs |   191.192 μs |    49.6520 μs |    93.400 μs |        4928 B |
| StringAggregationGroupCaseMatrix        | 2,835.410 μs | 3,252.626 μs |   844.6966 μs | 2,838.350 μs |      467032 B |
| StringAggregationVariants               |   184.375 μs |   109.271 μs |    16.9098 μs |   180.950 μs |        8048 B |
| ParseJsonExtract                        |    14.760 μs |    20.766 μs |     5.3929 μs |    17.800 μs |         800 B |
| JsonInsertCast                          |    72.370 μs |    73.620 μs |    19.1188 μs |    77.050 μs |        1136 B |
| JsonInsertCastReturnsNull               |    28.175 μs |    41.973 μs |     6.4953 μs |    26.600 μs |        1136 B |
| JsonScalarRead                          |    69.560 μs |   123.395 μs |    32.0454 μs |    68.900 μs |        1208 B |
| JsonPathRead                            |    68.660 μs |   116.733 μs |    30.3152 μs |    85.700 μs |        1248 B |
| JsonMissingPathRead                     |    60.630 μs |    90.469 μs |    23.4946 μs |    71.450 μs |        1104 B |
| JsonMissingPathReturnsNull              |    70.620 μs |    83.042 μs |    21.5656 μs |    71.400 μs |        1104 B |
| JsonQueryRootFragment                   |     5.120 μs |    12.233 μs |     3.1768 μs |     5.600 μs |             - |
| JsonModifyReplace                       |     6.850 μs |    12.424 μs |     1.9227 μs |     7.350 μs |             - |
| JsonTypedFieldMatrix                    | 1,630.100 μs |   314.824 μs |    48.7194 μs | 1,623.050 μs |       82312 B |
| JsonEachFromArray                       |   159.475 μs |   148.486 μs |    22.9785 μs |   162.050 μs |        2120 B |
| JsonEachFromObject                      |   137.940 μs |   121.954 μs |    31.6712 μs |   150.500 μs |        2248 B |
| JsonTreeStructure                       |   152.980 μs |   191.526 μs |    49.7387 μs |   174.900 μs |        4424 B |
| OpenJsonArray                           |     5.380 μs |     8.336 μs |     2.1649 μs |     5.900 μs |             - |
| CreateTableWithFK                       |   495.740 μs |   258.594 μs |    67.1561 μs |   520.700 μs |       12848 B |
| CreateTableWithFKInsert                 |   519.610 μs |   354.302 μs |    92.0111 μs |   552.750 μs |       12960 B |
| InsertInTableWithFK                     |   498.100 μs |   252.454 μs |    39.0675 μs |   498.400 μs |       12960 B |
| DropTable                               |   270.080 μs |   190.839 μs |    49.5602 μs |   249.100 μs |        3296 B |
| TempTableCreateAndUse                   |   298.180 μs |   271.143 μs |    70.4151 μs |   254.500 μs |        3976 B |
| TempTableCrossConnectionIsolation       |   375.730 μs |   250.122 μs |    64.9559 μs |   376.250 μs |        8816 B |
| ResetVolatileData                       |   164.850 μs |   142.803 μs |    22.0989 μs |   171.150 μs |        2240 B |
| ResetAllVolatileData                    |   167.660 μs |   202.513 μs |    52.5919 μs |   138.900 μs |        2240 B |
| ConnectionReopenAfterClose              |   172.440 μs |   138.621 μs |    35.9993 μs |   167.000 μs |        1240 B |
| FluentSchemaBuild                       |     9.660 μs |    15.827 μs |     4.1101 μs |     9.300 μs |         216 B |
| FluentSeed100                           |    36.600 μs |    54.593 μs |    14.1776 μs |    31.200 μs |        8576 B |
| FluentSeed1000                          |    87.025 μs |    47.551 μs |     7.3586 μs |    87.250 μs |       80576 B |
| FluentScenarioCompose                   |    16.950 μs |    21.895 μs |     3.3882 μs |    17.950 μs |        1856 B |
| SchemaSnapshotExport                    |    17.750 μs |    13.395 μs |     2.0728 μs |    17.650 μs |         232 B |
| SchemaSnapshotToJson                    |    40.240 μs |    48.724 μs |    12.6536 μs |    38.200 μs |       16728 B |
| SchemaSnapshotLoadJson                  |    23.360 μs |    39.175 μs |    10.1736 μs |    26.900 μs |        1024 B |
| SchemaSnapshotApply                     |    23.775 μs |    28.703 μs |     4.4418 μs |    25.100 μs |         232 B |
| SchemaSnapshotRoundTrip                 |    74.625 μs |   106.083 μs |    16.4165 μs |    81.950 μs |       18024 B |
| SchemaSnapshotCompare                   |   156.300 μs |   192.313 μs |    49.9430 μs |   169.900 μs |       21264 B |
| TemporalCurrentTimestamp                |   116.110 μs |   102.249 μs |    26.5538 μs |   107.550 μs |        1144 B |
| TemporalDateAdd                         |   111.050 μs |   142.121 μs |    36.9083 μs |   125.450 μs |        1160 B |
| TemporalNowWhere                        |   172.120 μs |   179.438 μs |    46.5994 μs |   149.000 μs |        1352 B |
| TemporalNowOrderBy                      |   186.750 μs |   125.246 μs |    32.5260 μs |   172.650 μs |        1432 B |
| TemporalFieldMatrix                     |   719.820 μs |   193.742 μs |    50.3141 μs |   736.500 μs |       67240 B |
| TemporalComparisonMatrix                |   928.320 μs |   270.403 μs |    70.2228 μs |   919.600 μs |       48136 B |
| TemporalArithmeticMatrix                |   930.475 μs |   180.053 μs |    27.8634 μs |   940.150 μs |       55008 B |
| TemporalDateTrunc                       |     5.600 μs |    10.799 μs |     2.8045 μs |     5.900 μs |             - |
| TemporalTimeZoneOffset                  |     5.140 μs |     7.549 μs |     1.9604 μs |     5.500 μs |             - |
| TemporalFromParts                       |     5.520 μs |     9.905 μs |     2.5724 μs |     6.400 μs |             - |
| TemporalEndOfMonth                      |     4.240 μs |     8.804 μs |     2.2865 μs |     5.000 μs |             - |
| TemporalDateDiffBig                     |     4.700 μs |    17.383 μs |     4.5144 μs |     1.800 μs |             - |
| SavepointCreate                         |    93.760 μs |   157.313 μs |    40.8538 μs |    97.300 μs |        2832 B |
| RollbackToSavepoint                     |   989.900 μs |   195.408 μs |    30.2395 μs |   993.550 μs |       14800 B |
| ReleaseSavepoint                        |   102.400 μs |   110.118 μs |    28.5974 μs |   113.500 μs |        3424 B |
| NestedSavepointFlow                     |   937.140 μs |   379.660 μs |    98.5966 μs |   978.100 μs |       17016 B |
| TransactionCommit                       |   944.850 μs |   267.015 μs |    41.3209 μs |   962.950 μs |       12576 B |
| TransactionRollback                     |   907.800 μs |   308.818 μs |    47.7900 μs |   912.700 μs |       12584 B |
| TransactionalUpdateDeleteCommit         |   580.620 μs |   311.278 μs |    80.8378 μs |   618.700 μs |       13480 B |
| ParameterTransactionCommit              |   960.075 μs |   278.379 μs |    43.0795 μs |   973.600 μs |       93624 B |
| ParameterTransactionRollback            |   835.800 μs |   427.822 μs |   111.1039 μs |   824.800 μs |       30248 B |
| TempTableRollback                       |   149.720 μs |   154.686 μs |    40.1715 μs |   153.100 μs |        4592 B |
