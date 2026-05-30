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
| Method                                  | Mean [μs]    | Error [μs]   | StdDev [μs] | Median [μs]  | Allocated [B] |
|---------------------------------------- |-------------:|-------------:|------------:|-------------:|--------------:|
| CteSimple                               |   178.270 μs |   170.177 μs |  44.1943 μs |   182.150 μs |        1960 B |
| SelectCteSimple                         |   133.550 μs |   123.699 μs |  19.1425 μs |   138.900 μs |        1960 B |
| WindowRowNumber                         |   181.320 μs |   213.338 μs |  55.4032 μs |   201.300 μs |        2720 B |
| WindowLag                               |   168.630 μs |   156.052 μs |  40.5261 μs |   182.250 μs |        2344 B |
| SelectExistsPredicate                   |   184.375 μs |   369.305 μs |  57.1504 μs |   192.900 μs |        2744 B |
| SelectNotExistsPredicate                |   171.060 μs |   176.922 μs |  45.9460 μs |   180.500 μs |        2608 B |
| SelectLeftJoinAntiJoin                  |   152.140 μs |   177.219 μs |  46.0232 μs |   173.100 μs |        2600 B |
| SelectCorrelatedCount                   |   191.225 μs |   150.799 μs |  23.3363 μs |   183.900 μs |        3384 B |
| SelectScalarCaseMatrix                  |   280.200 μs |   280.899 μs |  72.9486 μs |   314.200 μs |       28488 B |
| GroupByHaving                           |   144.220 μs |   156.522 μs |  40.6484 μs |   138.700 μs |        2536 B |
| SelectGroupByHaving                     |   162.820 μs |   139.579 μs |  36.2483 μs |   181.100 μs |        2536 B |
| UnionAllProjection                      |   117.540 μs |   199.898 μs |  51.9130 μs |    90.400 μs |        2344 B |
| SelectUnionAllProjection                |   140.350 μs |    51.471 μs |   7.9651 μs |   141.250 μs |        2344 B |
| UnionDistinctProjection                 |   203.910 μs |   229.904 μs |  59.7054 μs |   215.850 μs |        2472 B |
| SelectUnionDistinctProjection           |   227.300 μs |   305.857 μs |  79.4302 μs |   229.500 μs |        2472 B |
| DistinctProjection                      |   143.800 μs |   143.942 μs |  37.3813 μs |   140.400 μs |        2016 B |
| SelectDistinctProjection                |   135.140 μs |    76.622 μs |  19.8984 μs |   135.200 μs |        2016 B |
| MultiJoinAggregate                      |   239.940 μs |   250.856 μs |  65.1466 μs |   233.500 μs |        3920 B |
| SelectMultiJoinAggregate                |   250.940 μs |   161.476 μs |  41.9347 μs |   265.200 μs |        3920 B |
| SelectScalarSubquery                    |   102.620 μs |   139.907 μs |  36.3335 μs |   100.700 μs |        1528 B |
| SelectInSubquery                        |   185.100 μs |   207.255 μs |  32.0729 μs |   196.650 μs |        2664 B |
| SelectNotInSubquery                     |   149.990 μs |   110.205 μs |  28.6198 μs |   166.950 μs |        2520 B |
| SelectBetweenLikeOrderByMatrix          |   128.240 μs |   171.075 μs |  44.4276 μs |   102.000 μs |        9352 B |
| CrossApplyProjection                    |   182.150 μs |   233.444 μs |  60.6247 μs |   151.450 μs |        3504 B |
| SelectCrossApplyProjection              |   218.180 μs |   166.641 μs |  43.2762 μs |   226.200 μs |        3504 B |
| OuterApplyProjection                    |   281.420 μs |   229.122 μs |  59.5022 μs |   263.000 μs |       23368 B |
| SelectOuterApplyProjection              |   401.775 μs |   465.974 μs |  72.1100 μs |   405.050 μs |       23368 B |
| PagedNameProjection                     |   248.400 μs |   127.461 μs |  33.1013 μs |   240.200 μs |        9368 B |
| SelectPagedNameProjection               |   239.250 μs |   238.213 μs |  36.8638 μs |   226.450 μs |        9368 B |
| ParseSimpleSelect                       |    10.620 μs |    18.887 μs |   4.9048 μs |    12.600 μs |         360 B |
| ParseComplexJoin                        |    11.575 μs |    27.158 μs |   4.2027 μs |    12.300 μs |        2184 B |
| ParseInsertReturning                    |    11.760 μs |    14.060 μs |   3.6514 μs |    12.300 μs |        1040 B |
| ParseOnConflictDoUpdate                 |    16.860 μs |    18.592 μs |   4.8284 μs |    15.900 μs |        1616 B |
| ParseAutoDialectTopLimitFetch           |    14.600 μs |    13.311 μs |   2.0599 μs |    14.050 μs |         648 B |
| PivotCount                              |   244.270 μs |   153.649 μs |  39.9022 μs |   224.050 μs |        1408 B |
| SelectPivotCount                        |   205.460 μs |   144.663 μs |  37.5686 μs |   188.300 μs |        1408 B |
| ReturningInsert                         |   548.790 μs |   383.029 μs |  99.4714 μs |   574.750 μs |        8216 B |
| BatchReturningInsert                    |   468.840 μs |   294.058 μs |  76.3659 μs |   496.600 μs |        8216 B |
| ReturningUpdate                         |   410.820 μs |   309.283 μs |  80.3198 μs |   446.500 μs |        9768 B |
| MergeBasic                              |   414.880 μs |   342.275 μs |  88.8877 μs |   366.300 μs |        9928 B |
| RelationalComposite                     | 1,212.975 μs |   364.722 μs |  56.4411 μs | 1,232.850 μs |       93368 B |
| SelectRelationalComposite               | 1,338.680 μs |   767.829 μs | 199.4029 μs | 1,267.600 μs |       93368 B |
| SelectApplyProjection                   |   448.875 μs |   188.093 μs |  29.1075 μs |   453.200 μs |       27280 B |
| SelectWindowFunctions                   |   611.450 μs |   366.320 μs |  56.6884 μs |   624.300 μs |        6896 B |
| SelectScalarSubqueryCaseMatrix          |   277.010 μs |   661.601 μs | 171.8157 μs |   199.650 μs |       28488 B |
| SelectRangeAndPivot                     |   384.070 μs |   266.448 μs |  69.1958 μs |   414.650 μs |       20328 B |
| InListPredicate                         |   108.280 μs |   207.101 μs |  53.7835 μs |   116.900 μs |        2496 B |
| BetweenPredicate                        |   106.840 μs |   196.777 μs |  51.1023 μs |    99.300 μs |        2656 B |
| LikePredicate                           |   103.920 μs |   169.155 μs |  43.9291 μs |   101.700 μs |        2328 B |
| NotLikePredicate                        |    92.425 μs |   117.322 μs |  18.1557 μs |    97.600 μs |        2808 B |
| NotEqualPredicate                       |   113.100 μs |   153.993 μs |  39.9914 μs |   110.300 μs |        2792 B |
| EqualPredicate                          |   136.820 μs |    59.707 μs |  15.5057 μs |   136.800 μs |        2320 B |
| GreaterThanPredicate                    |   150.400 μs |   188.890 μs |  49.0542 μs |   167.600 μs |        2456 B |
| LessThanPredicate                       |   184.150 μs |    95.220 μs |  24.7283 μs |   191.250 μs |        2456 B |
| GreaterThanOrEqualPredicate             |   156.110 μs |   190.531 μs |  49.4804 μs |   188.050 μs |        2624 B |
| LessThanOrEqualPredicate                |   306.980 μs |   155.435 μs |  40.3659 μs |   298.200 μs |        2624 B |
| NotInSubqueryNull                       |   223.940 μs |   194.947 μs |  50.6271 μs |   230.700 μs |        2344 B |
| SelectInListPredicate                   |   191.875 μs |    74.018 μs |  11.4544 μs |   189.150 μs |        2496 B |
| SelectBetweenPredicate                  |   151.550 μs |   248.340 μs |  38.4309 μs |   148.550 μs |        2656 B |
| SelectLikePredicate                     |   263.300 μs |   237.847 μs |  36.8070 μs |   277.350 μs |        2328 B |
| SelectNotLikePredicate                  |   212.550 μs |   141.207 μs |  21.8520 μs |   215.050 μs |        2808 B |
| SelectNotEqualPredicate                 |    62.075 μs |    85.967 μs |  13.3035 μs |    60.150 μs |        2792 B |
| SelectEqualPredicate                    |   124.460 μs |   199.280 μs |  51.7523 μs |    97.400 μs |        2320 B |
| SelectGreaterThanPredicate              |   270.675 μs |   137.056 μs |  21.2095 μs |   272.000 μs |        2456 B |
| SelectLessThanPredicate                 |   237.240 μs |   326.776 μs |  84.8627 μs |   260.200 μs |        2456 B |
| SelectGreaterThanOrEqualPredicate       |   205.270 μs |   180.832 μs |  46.9615 μs |   208.750 μs |        2624 B |
| SelectLessThanOrEqualPredicate          |   275.540 μs |   260.526 μs |  67.6579 μs |   235.800 μs |        2624 B |
| SelectNotInSubqueryNull                 |   158.050 μs |   245.238 μs |  37.9509 μs |   162.250 μs |        2344 B |
| SelectBetweenLikeOrderBy                |    82.325 μs |   105.190 μs |  16.2783 μs |    76.000 μs |        9352 B |
| CteMaterializedHint                     |   112.960 μs |   138.331 μs |  35.9241 μs |   119.000 μs |        1984 B |
| SelectCteMaterializedHint               |   136.680 μs |   168.948 μs |  43.8753 μs |   137.100 μs |        1984 B |
| DistinctOnProjection                    |     5.525 μs |    20.115 μs |   3.1127 μs |     5.650 μs |             - |
| SelectDistinctOnProjection              |     4.920 μs |    11.257 μs |   2.9235 μs |     5.200 μs |             - |
| OrderByNameMatrix                       |   140.680 μs |   176.682 μs |  45.8838 μs |   156.900 μs |       12544 B |
| SelectOrderByName                       |   159.860 μs |    40.972 μs |  10.6404 μs |   157.600 μs |       12544 B |
| SelectOrderByNameMatrix                 |   143.825 μs |   224.851 μs |  34.7959 μs |   146.150 μs |       12544 B |
| OrderByOrdinalMatrix                    |   166.020 μs |   218.968 μs |  56.8653 μs |   181.900 μs |       16496 B |
| SelectOrderByOrdinal                    |   193.810 μs |   224.619 μs |  58.3328 μs |   197.250 μs |       16496 B |
| SelectOrderByOrdinalMatrix              |   171.200 μs |   274.080 μs |  42.4141 μs |   178.500 μs |       16496 B |
| OrderByNameDescendingMatrix             |   108.060 μs |   241.446 μs |  62.7029 μs |    84.500 μs |       12560 B |
| SelectOrderByNameDescending             |   240.750 μs |   112.327 μs |  17.3828 μs |   242.250 μs |       12560 B |
| SelectOrderByNameDescendingMatrix       |   136.920 μs |   188.008 μs |  48.8252 μs |   150.200 μs |       12560 B |
| NamePaginationMatrix                    |   292.040 μs |   310.262 μs |  80.5741 μs |   269.900 μs |       12976 B |
| SelectNamePaginationMatrix              |   215.520 μs |    89.142 μs |  23.1499 μs |   219.600 μs |       12976 B |
| GroupByNameInitialMatrix                |   296.430 μs |   314.201 μs |  81.5969 μs |   273.650 μs |       45760 B |
| SelectGroupByNameInitialMatrix          |   312.700 μs |   335.195 μs |  87.0492 μs |   274.200 μs |       45760 B |
| GroupByNameHavingMatrix                 |   195.120 μs |   306.003 μs |  79.4681 μs |   206.400 μs |       11984 B |
| SelectGroupByNameHaving                 |   169.220 μs |   113.231 μs |  29.4057 μs |   174.000 μs |       11984 B |
| SelectGroupByNameHavingMatrix           |   144.000 μs |   174.454 μs |  45.3050 μs |   163.000 μs |       11984 B |
| GroupByOrdinalMatrix                    |   291.470 μs |   126.839 μs |  32.9396 μs |   297.750 μs |       16120 B |
| SelectGroupByOrdinal                    |   209.040 μs |   232.239 μs |  60.3118 μs |   241.000 μs |       16120 B |
| SelectGroupByOrdinalMatrix              |   230.500 μs |    92.366 μs |  23.9872 μs |   230.500 μs |       16120 B |
| DistinctOrderByOrdinalMatrix            |   206.880 μs |   325.933 μs |  84.6438 μs |   214.900 μs |       15968 B |
| SelectDistinctOrderByOrdinal            |   155.710 μs |   179.703 μs |  46.6683 μs |   150.950 μs |       15968 B |
| SelectDistinctOrderByOrdinalMatrix      |   181.575 μs |    44.227 μs |   6.8442 μs |   183.050 μs |       15968 B |
| DistinctLikeOrderByOrdinalMatrix        |   162.880 μs |   235.205 μs |  61.0819 μs |   128.700 μs |       12832 B |
| SelectDistinctLikeOrderByOrdinal        |   168.880 μs |   194.596 μs |  50.5359 μs |   203.900 μs |       12832 B |
| SelectDistinctLikeOrderByOrdinalMatrix  |   181.340 μs |   165.712 μs |  43.0348 μs |   190.500 μs |       12832 B |
| JoinTypedExpressionMatrix               |   337.660 μs |   253.932 μs |  65.9452 μs |   344.500 μs |       42640 B |
| JoinNullAggregateMatrix                 |   361.560 μs |   249.650 μs |  64.8334 μs |   336.400 μs |       46912 B |
| JoinCastNullMatrix                      |   502.175 μs |   117.069 μs |  18.1165 μs |   510.250 μs |       53016 B |
| JoinCastTextComparisonMatrix            |   456.425 μs |   379.312 μs |  58.6990 μs |   480.650 μs |       53520 B |
| JoinHavingCastMatrix                    |   397.260 μs |   400.770 μs | 104.0786 μs |   337.300 μs |       19992 B |
| JoinLengthNumericMatrix                 |   584.600 μs |   497.578 μs | 129.2194 μs |   570.500 μs |       60376 B |
| JoinTextCaseLengthMatrix                |   405.625 μs |    66.449 μs |  10.2831 μs |   405.750 μs |       63760 B |
| JoinDistinctCaseMatrix                  |   292.750 μs |   168.826 μs |  26.1260 μs |   288.600 μs |       28832 B |
| JoinDistinctHavingMatrix                |   273.560 μs |   289.149 μs |  75.0910 μs |   246.700 μs |       20904 B |
| SelectJoinTypedExpressionMatrix         |   393.530 μs |   113.914 μs |  29.5832 μs |   396.450 μs |       42640 B |
| SelectJoinNullAggregateMatrix           |   484.160 μs |   496.945 μs | 129.0549 μs |   434.800 μs |       46912 B |
| SelectJoinCastNullMatrix                |   414.020 μs |   367.624 μs |  95.4708 μs |   427.700 μs |       53016 B |
| SelectJoinCastTextComparisonMatrix      |   382.040 μs |   168.686 μs |  43.8073 μs |   380.800 μs |       53520 B |
| SelectJoinHavingCastMatrix              |   313.300 μs |   138.432 μs |  35.9502 μs |   327.000 μs |       19992 B |
| SelectJoinLengthNumericMatrix           |   389.600 μs |   216.243 μs |  33.4639 μs |   398.150 μs |       60376 B |
| SelectJoinTextCaseLengthMatrix          |   446.820 μs |   178.245 μs |  46.2897 μs |   466.500 μs |       63760 B |
| SelectJoinDistinctCaseMatrix            |   304.670 μs |   184.407 μs |  47.8899 μs |   327.050 μs |       28832 B |
| SelectJoinDistinctHavingMatrix          |   299.025 μs |   286.540 μs |  44.3424 μs |   311.500 μs |       20904 B |
| SelectJoinTemporalMatrix                |   266.420 μs |   146.685 μs |  38.0937 μs |   254.300 μs |       33056 B |
| SelectJoinWindowMatrix                  |   280.380 μs |   368.681 μs |  95.7452 μs |   247.600 μs |       24784 B |
| SelectJoinWindowTemporalMatrix          |   381.000 μs |   221.464 μs |  57.5135 μs |   382.700 μs |       36520 B |
| SelectJoinWindowAggregateTemporalMatrix |   544.775 μs |   327.856 μs |  50.7360 μs |   553.950 μs |       44456 B |
| StringSplitProjection                   |     4.360 μs |     8.863 μs |   2.3017 μs |     4.500 μs |             - |
| SelectStringSplitFunction               |     4.700 μs |     7.638 μs |   1.9837 μs |     5.500 μs |             - |
| ForJsonPathProjection                   |     8.300 μs |    10.264 μs |   2.6655 μs |     7.900 μs |             - |
| SelectForJsonPath                       |     5.700 μs |     8.450 μs |   1.3077 μs |     6.250 μs |             - |
| JoinWindowTemporalMatrix                |   416.760 μs |   431.400 μs | 112.0332 μs |   412.700 μs |       36520 B |
| JoinTemporalMatrix                      |   355.850 μs |   261.806 μs |  67.9902 μs |   349.950 μs |       33056 B |
| JoinWindowMatrix                        |   338.340 μs |   260.244 μs |  67.5845 μs |   372.600 μs |       24784 B |
| JoinWindowAggregateTemporalMatrix       |   531.440 μs |   273.735 μs |  71.0880 μs |   563.100 μs |       44456 B |
| ApplyTemporalComposite                  |   467.460 μs |   314.607 μs |  81.7026 μs |   501.300 μs |       27288 B |
| SelectApplyTemporalComposite            |   395.475 μs |   276.249 μs |  42.7498 μs |   404.300 μs |       27288 B |
| ApplyWindowTemporalComposite            |   392.260 μs |   303.594 μs |  78.8424 μs |   374.000 μs |       27312 B |
| SelectApplyWindowTemporalComposite      | 1,253.210 μs |   994.763 μs | 258.3368 μs | 1,286.150 μs |       27312 B |
| PartitionPruningSelect                  |   139.500 μs |   214.167 μs |  33.1426 μs |   140.550 μs |        2448 B |
| SelectPartitionPruning                  |   140.600 μs |    42.533 μs |   6.5820 μs |   140.100 μs |        2448 B |
| WindowLead                              |   201.225 μs |   155.240 μs |  24.0235 μs |   205.900 μs |        2360 B |
| WindowRankDenseRank                     |   768.500 μs |   448.471 μs |  69.4014 μs |   739.850 μs |       89840 B |
| WindowFirstLastValue                    |   236.420 μs |   268.199 μs |  69.6503 μs |   220.700 μs |       36040 B |
| WindowNtile                             |   177.810 μs |   180.044 μs |  46.7568 μs |   196.350 μs |       21240 B |
| WindowPercentRankCumeDist               |   272.480 μs |   206.672 μs |  53.6719 μs |   265.900 μs |       26520 B |
| WindowNthValue                          |   120.200 μs |    84.307 μs |  13.0466 μs |   114.800 μs |       25832 B |
| SelectWindowRankDenseRank               | 1,086.160 μs |   766.759 μs | 199.1250 μs | 1,022.700 μs |       89840 B |
| SelectWindowFirstLastValue              |   238.000 μs |   261.082 μs |  40.4028 μs |   251.600 μs |       36040 B |
| SelectWindowNtile                       |   302.440 μs |    84.209 μs |  21.8689 μs |   306.700 μs |       21240 B |
| SelectWindowPercentRankCumeDist         |   305.160 μs |   262.306 μs |  68.1201 μs |   331.300 μs |       26520 B |
| SelectWindowNthValue                    |   280.275 μs |   100.941 μs |  15.6208 μs |   274.600 μs |       25832 B |
| InsertBatch10                           |   631.075 μs |   326.440 μs |  50.5170 μs |   638.950 μs |       18016 B |
| BatchInsert10                           |   396.175 μs |   155.542 μs |  24.0704 μs |   388.050 μs |       13336 B |
| BatchInsert100                          | 1,029.925 μs |   154.839 μs |  23.9615 μs | 1,019.350 μs |       41784 B |
| BatchMixedReadWrite                     |   472.060 μs |   249.839 μs |  64.8824 μs |   473.800 μs |       10816 B |
| BatchScalar                             |   524.680 μs |   211.240 μs |  54.8584 μs |   523.400 μs |       11360 B |
| BatchNonQuery                           |   404.340 μs |   120.809 μs |  31.3738 μs |   411.000 μs |       11576 B |
| BatchReaderMultiResult                  |   477.600 μs |   337.510 μs |  87.6502 μs |   479.200 μs |        9680 B |
| BatchTransactionControl                 |   465.080 μs |   158.279 μs |  41.1045 μs |   468.400 μs |        9176 B |
| ParseMultiStatementBatch                |    17.375 μs |    35.949 μs |   5.5632 μs |    19.450 μs |        2488 B |
| RowCountInBatch                         |   436.650 μs |   139.745 μs |  21.6257 μs |   439.300 μs |        8680 B |
| BatchRowCountInBatch                    |   440.360 μs |   294.806 μs |  76.5603 μs |   460.900 μs |        8680 B |
| RowCountAfterInsert                     |   348.260 μs |   333.608 μs |  86.6370 μs |   302.200 μs |        6752 B |
| RowCountAfterUpdate                     |   450.040 μs |   212.450 μs |  55.1726 μs |   456.400 μs |        8784 B |
| RowCountAfterSelect                     |   116.500 μs |    81.668 μs |  12.6382 μs |   121.850 μs |        1216 B |
| ConnectionOpen                          |   100.140 μs |   110.325 μs |  28.6511 μs |    82.200 μs |         496 B |
| CreateSchema                            |   347.200 μs |   218.794 μs |  56.8202 μs |   368.400 μs |        3296 B |
| CreateTable                             |   275.900 μs |   316.449 μs |  82.1809 μs |   296.900 μs |        3296 B |
| InsertSingle                            |   426.325 μs |   134.469 μs |  20.8092 μs |   429.300 μs |        8216 B |
| InsertCustomStartId                     |   461.490 μs |   221.934 μs |  57.6355 μs |   466.650 μs |       10880 B |
| InsertDefaultColumns                    |   689.750 μs |   122.206 μs |  18.9115 μs |   681.350 μs |       22120 B |
| InsertNullableColumns                   |   589.620 μs |   173.945 μs |  45.1731 μs |   588.500 μs |       19816 B |
| InsertNotNullWithoutDefault             |   503.180 μs |   375.563 μs |  97.5325 μs |   544.900 μs |       13984 B |
| CheckConstraintsValidInsert             |   763.760 μs |   314.514 μs |  81.6783 μs |   784.500 μs |       19368 B |
| CheckConstraintsInvalidInsert           |   827.200 μs |   371.514 μs |  57.4921 μs |   852.300 μs |       20512 B |
| CheckConstraintsInvalidUpdate           |   993.440 μs |   399.848 μs | 103.8391 μs | 1,020.600 μs |       26224 B |
| InsertBatch100                          | 2,134.460 μs | 1,205.956 μs | 313.1830 μs | 2,061.100 μs |      115648 B |
| InsertBatch100Parallel                  | 5,567.360 μs |   949.298 μs | 246.5296 μs | 5,450.800 μs |      198392 B |
| SelectByPk                              |   129.100 μs |    73.195 μs |  11.3270 μs |   133.950 μs |        1912 B |
| SelectJoin                              |    68.150 μs |    83.164 μs |  12.8697 μs |    64.500 μs |        1544 B |
| SelectJoinCount                         |   105.500 μs |   150.689 μs |  39.1336 μs |   119.600 μs |        1544 B |
| AllRowsCount                            |   166.620 μs |   214.327 μs |  55.6600 μs |   194.500 μs |        2704 B |
| SelectAllRowsCount                      |   156.425 μs |   141.610 μs |  21.9143 μs |   155.900 μs |        2704 B |
| AllRowsSnapshot                         |   207.970 μs |   102.027 μs |  26.4961 μs |   196.750 μs |        3456 B |
| SelectAllRowsSnapshot                   |   182.140 μs |   171.024 μs |  44.4145 μs |   172.600 μs |        3456 B |
| UpdateByPk                              |   461.660 μs |   195.773 μs |  50.8417 μs |   488.400 μs |        9768 B |
| UpdateDeleteRoundTrip                   |   527.040 μs |   272.453 μs |  70.7553 μs |   545.700 μs |       11520 B |
| ParameterUpdateDeleteRoundTrip          |   522.200 μs |   327.840 μs |  85.1390 μs |   461.300 μs |       11520 B |
| DeleteByPk                              |   508.320 μs |   305.204 μs |  79.2606 μs |   493.800 μs |       10088 B |
| ParameterProjection                     |   729.500 μs |   220.371 μs |  57.2298 μs |   729.200 μs |       26152 B |
| ParameterInsertSingle                   |   820.780 μs |   288.925 μs |  75.0330 μs |   825.700 μs |       16824 B |
| ParameterInsertRoundTrip                | 1,268.490 μs |   829.333 μs | 215.3750 μs | 1,177.250 μs |       73928 B |
| ParameterInsertNullRoundTrip            |   788.920 μs |   288.384 μs |  74.8923 μs |   752.800 μs |       34800 B |
| ParameterSelectByNameMatrix             |   135.280 μs |   270.605 μs |  70.2752 μs |   108.600 μs |        7344 B |
| ParameterSelectByIdMatrix               |   160.070 μs |   225.905 μs |  58.6667 μs |   196.050 μs |        7416 B |
| ParameterRoundTripMatrix                |   875.300 μs |   245.446 μs |  63.7414 μs |   862.800 μs |       34024 B |
| ParameterTypeMatrix                     |   741.050 μs |   162.679 μs |  42.2471 μs |   733.450 μs |       53968 B |
| ParameterDateCurrencyMatrix             |   747.775 μs |    69.240 μs |  10.7149 μs |   745.650 μs |       19368 B |
| SelectParameterByName                   |   159.800 μs |    71.874 μs |  11.1226 μs |   159.350 μs |        7344 B |
| SelectParameterById                     |   229.680 μs |    94.497 μs |  24.5406 μs |   238.700 μs |        7416 B |
| SelectParameterRoundTripMatrix          | 1,103.330 μs |   400.177 μs | 103.9248 μs | 1,039.350 μs |       34024 B |
| SelectParameterTypeMatrix               |   880.440 μs |   288.279 μs |  74.8650 μs |   910.000 μs |       53968 B |
| SelectParameterDateCurrencyMatrix       |   971.060 μs |   312.068 μs |  81.0430 μs |   984.600 μs |       19368 B |
| TypedFieldStorageMatrix                 | 1,887.875 μs |   601.550 μs |  93.0905 μs | 1,912.500 μs |      197192 B |
| TypedFieldFunctionMatrix                |   617.750 μs |   467.241 μs | 121.3411 μs |   589.150 μs |       79256 B |
| TypedFieldCalculationMatrix             |   618.660 μs |   349.425 μs |  90.7446 μs |   620.400 μs |       70624 B |
| TypedFieldAndFunctionBlend              |   612.010 μs |   265.742 μs |  69.0122 μs |   627.550 μs |       21488 B |
| TypedFieldCompoundPredicateMatrix       |   425.620 μs |   299.994 μs |  77.9074 μs |   392.100 μs |       10912 B |
| TypedFieldCastCalculationMatrix         |   600.175 μs |   378.862 μs |  58.6294 μs |   587.250 μs |       80072 B |
| CastCalculationMatrix                   |   687.380 μs |   551.241 μs | 143.1554 μs |   641.600 μs |       80072 B |
| TypedFieldNullComparisonMatrix          |   577.300 μs |   186.359 μs |  28.8392 μs |   581.850 μs |       63528 B |
| NullComparisonMatrix                    |   643.275 μs |   385.942 μs |  59.7250 μs |   636.450 μs |       63528 B |
| TypedFieldTextLengthMatrix              |   535.925 μs |   113.862 μs |  17.6203 μs |   531.200 μs |       67712 B |
| TextLengthMatrix                        |   784.025 μs |   339.748 μs |  52.5764 μs |   776.450 μs |       67712 B |
| TypedFieldTextCaseMatrix                |   733.900 μs |   328.023 μs |  85.1866 μs |   752.100 μs |       85056 B |
| TextCaseMatrix                          |   690.580 μs |   504.792 μs | 131.0928 μs |   634.900 μs |       85056 B |
| TypedFieldPredicateMatrix               |   688.570 μs |   364.108 μs |  94.5576 μs |   651.750 μs |       51464 B |
| StoredProcedureCall                     |     4.760 μs |    16.773 μs |   4.3558 μs |     2.600 μs |             - |
| ExecutionPlan                           |   135.160 μs |   309.350 μs |  80.3372 μs |   125.600 μs |        1280 B |
| ExecutionPlanSelect                     |   116.780 μs |    70.865 μs |  18.4035 μs |   114.300 μs |        1280 B |
| ExecutionPlanJoin                       |   148.000 μs |   200.697 μs |  52.1202 μs |   147.400 μs |        1576 B |
| ExecutionPlanDml                        |   155.340 μs |   227.860 μs |  59.1744 μs |   163.700 μs |        1120 B |
| DebugTraceSelect                        |   145.900 μs |   252.199 μs |  65.4952 μs |   118.700 μs |        1624 B |
| DebugTraceBatch                         |   155.000 μs |   190.671 μs |  29.5065 μs |   152.300 μs |        3560 B |
| DebugTraceJson                          |    60.620 μs |   102.952 μs |  26.7362 μs |    75.500 μs |         960 B |
| LastExecutionPlansHistory               |   124.560 μs |   256.422 μs |  66.5921 μs |   100.400 μs |        2296 B |
| ParseStringAggregateWithinGroup         |    10.160 μs |    21.048 μs |   5.4661 μs |    11.900 μs |        1144 B |
| Upsert                                  |   370.780 μs |   206.213 μs |  53.5527 μs |   339.500 μs |        9928 B |
| MergeInsertThenUpdate                   |     6.240 μs |    11.738 μs |   3.0484 μs |     7.500 μs |             - |
| UpsertInsertThenUpdate                  |   864.900 μs |   374.137 μs |  97.1623 μs |   837.300 μs |       12648 B |
| StringAggregate                         |    95.260 μs |   162.983 μs |  42.3263 μs |   104.200 μs |        1408 B |
| DateScalar                              |    80.700 μs |   113.187 μs |  29.3943 μs |    94.600 μs |        1144 B |
| ScalarTemporalMatrix                    |   241.880 μs |   227.308 μs |  59.0311 μs |   265.800 μs |        6232 B |
| MathFunctions                           |   213.020 μs |   134.802 μs |  35.0075 μs |   221.200 μs |       11952 B |
| MathLogBaseFunction                     |     4.280 μs |     9.789 μs |   2.5420 μs |     4.900 μs |             - |
| MathLog2Function                        |     4.610 μs |    10.968 μs |   2.8483 μs |     4.150 μs |             - |
| MathPiFunction                          |     7.440 μs |    11.583 μs |   3.0080 μs |     8.700 μs |             - |
| MathRandFunction                        |     4.850 μs |    12.771 μs |   3.3166 μs |     5.150 μs |             - |
| MathRemainderFunction                   |     5.320 μs |    12.157 μs |   3.1571 μs |     6.700 μs |             - |
| MathTruncFunction                       |     5.880 μs |    12.787 μs |   3.3207 μs |     6.600 μs |             - |
| MathCotFunction                         |     5.900 μs |    14.655 μs |   3.8059 μs |     7.200 μs |             - |
| MySqlUtilityMathFunctions               |     6.325 μs |     5.206 μs |   0.8057 μs |     6.500 μs |             - |
| GreatestLeastModFunctions               |     5.240 μs |     4.713 μs |   1.2239 μs |     4.900 μs |             - |
| Db2AliasMathFunctions                   |     3.940 μs |    12.738 μs |   3.3080 μs |     2.300 μs |             - |
| FirebirdAliasMathFunctions              |     4.560 μs |    13.029 μs |   3.3835 μs |     2.900 μs |             - |
| MathTranscendentalFunctions             |     5.550 μs |    15.585 μs |   2.4118 μs |     6.500 μs |             - |
| SqlServerMetadataFunctions              |   301.930 μs |   255.114 μs |  66.2523 μs |   291.250 μs |       24600 B |
| ScopeIdentity                           |   249.440 μs |   281.356 μs |  73.0673 μs |   206.100 μs |       24176 B |
| SqlServerSystemFunctions                |   265.780 μs |   248.645 μs |  64.5724 μs |   278.700 μs |       24512 B |
| SqlServerSpecialFunctions               |   440.150 μs |    62.145 μs |   9.6170 μs |   443.950 μs |       24248 B |
| SqlServerContextFunctions               |   270.825 μs |   250.125 μs |  38.7071 μs |   285.100 μs |       24280 B |
| SqlServerTransactionStateFunctions      |   145.375 μs |    70.735 μs |  10.9463 μs |   141.950 μs |       24328 B |
| SqlServerSessionFunctions               |   318.000 μs |   156.028 μs |  40.5199 μs |   309.000 μs |       24440 B |
| StringBasicFunctions                    |   171.650 μs |    82.229 μs |  12.7250 μs |   169.400 μs |       24208 B |
| StringUtilityFunctions                  |   291.975 μs |   280.880 μs |  43.4664 μs |   308.000 μs |       24296 B |
| StringMetadataFunctions                 |   273.375 μs |   243.787 μs |  37.7263 μs |   280.200 μs |       24264 B |
| StringEscape                            |     6.490 μs |    10.736 μs |   2.7880 μs |     6.850 μs |             - |
| Translate                               |     4.280 μs |    13.298 μs |   3.4535 μs |     3.300 μs |             - |
| FormatMessage                           |     6.540 μs |     6.945 μs |   1.8036 μs |     7.100 μs |             - |
| IsJson                                  |     3.260 μs |    13.100 μs |   3.4019 μs |     1.800 μs |             - |
| Format                                  |     4.420 μs |     8.202 μs |   2.1300 μs |     5.000 μs |             - |
| ParseFamily                             |   220.125 μs |    84.279 μs |  13.0423 μs |   219.800 μs |       24168 B |
| Soundex                                 |   200.340 μs |    76.587 μs |  19.8895 μs |   209.300 μs |       24136 B |
| Compression                             |   154.725 μs |    98.729 μs |  15.2784 μs |   149.900 μs |       24176 B |
| ApproxCountDistinct                     |   630.140 μs |   513.137 μs | 133.2601 μs |   601.900 μs |       24344 B |
| PercentileAggregateFunctions            |     5.230 μs |    12.529 μs |   3.2538 μs |     5.250 μs |             - |
| SqlServerAggregateFunctions             |   288.820 μs |   164.504 μs |  42.7213 μs |   273.900 μs |       24464 B |
| StringAggregateOrdered                  |   117.020 μs |   137.758 μs |  35.7754 μs |   123.000 μs |        1504 B |
| StringAggregateDistinct                 |    86.440 μs |    99.092 μs |  25.7338 μs |    82.400 μs |        1536 B |
| StringAggregateCustomSeparator          |   193.100 μs |   123.013 μs |  19.0365 μs |   199.800 μs |        1504 B |
| StringAggregateLargeGroup               |   107.675 μs |   120.542 μs |  18.6539 μs |   111.850 μs |        1560 B |
| StringAggregateSummaryMatrix            |   148.620 μs |   144.896 μs |  37.6291 μs |   142.500 μs |        4928 B |
| StringAggregateGroupCaseMatrix          |   210.900 μs |   221.969 μs |  57.6447 μs |   235.200 μs |       24312 B |
| StringAggregationSummaryMatrix          |   222.860 μs |   211.793 μs |  55.0019 μs |   187.700 μs |        4928 B |
| StringAggregationGroupCaseMatrix        |   255.680 μs |   228.121 μs |  59.2422 μs |   262.500 μs |       24312 B |
| StringAggregationVariants               |   210.130 μs |   271.586 μs |  70.5301 μs |   232.350 μs |        7512 B |
| ParseJsonExtract                        |    14.620 μs |    16.909 μs |   4.3911 μs |    16.200 μs |         800 B |
| JsonInsertCast                          |   119.720 μs |    84.548 μs |  21.9568 μs |   117.900 μs |        1136 B |
| JsonInsertCastReturnsNull               |    63.260 μs |   112.402 μs |  29.1905 μs |    55.200 μs |        1136 B |
| JsonScalarRead                          |   100.970 μs |   114.761 μs |  29.8031 μs |    86.550 μs |        1208 B |
| JsonPathRead                            |    85.730 μs |   142.658 μs |  37.0479 μs |    93.950 μs |        1248 B |
| JsonMissingPathRead                     |    88.310 μs |   104.787 μs |  27.2127 μs |    99.550 μs |        1104 B |
| JsonMissingPathReturnsNull              |    71.640 μs |   108.337 μs |  28.1347 μs |    76.800 μs |        1104 B |
| JsonQueryRootFragment                   |     6.580 μs |    14.737 μs |   3.8271 μs |     6.800 μs |             - |
| JsonModifyReplace                       |     4.340 μs |    12.105 μs |   3.1437 μs |     3.400 μs |             - |
| JsonTypedFieldMatrix                    |   964.360 μs |   406.404 μs | 105.5418 μs |   931.000 μs |       79704 B |
| JsonEachFromArray                       |   167.800 μs |    76.348 μs |  11.8150 μs |   169.750 μs |        2120 B |
| JsonEachFromObject                      |   115.100 μs |   141.622 μs |  36.7787 μs |   114.500 μs |        2248 B |
| JsonTreeStructure                       |   158.590 μs |   146.204 μs |  37.9687 μs |   170.650 μs |        4424 B |
| OpenJsonArray                           |     5.600 μs |     8.214 μs |   2.1331 μs |     6.700 μs |             - |
| CreateTableWithFK                       |   571.870 μs |   509.803 μs | 132.3941 μs |   582.150 μs |       10776 B |
| CreateTableWithFKInsert                 |   597.880 μs |   479.793 μs | 124.6007 μs |   616.500 μs |       10888 B |
| InsertInTableWithFK                     |   692.480 μs |   410.452 μs | 106.5932 μs |   753.900 μs |       10888 B |
| DropTable                               |   244.980 μs |   232.701 μs |  60.4318 μs |   224.000 μs |        3296 B |
| TempTableCreateAndUse                   |   291.650 μs |   199.463 μs |  51.7999 μs |   298.750 μs |        3440 B |
| TempTableCrossConnectionIsolation       |   372.125 μs |   155.081 μs |  23.9989 μs |   375.750 μs |        8280 B |
| ResetVolatileData                       |   153.650 μs |   259.678 μs |  40.1854 μs |   171.150 μs |        2240 B |
| ResetAllVolatileData                    |   140.860 μs |   125.539 μs |  32.6022 μs |   154.000 μs |        2240 B |
| ConnectionReopenAfterClose              |   148.140 μs |   155.420 μs |  40.3621 μs |   159.700 μs |        1240 B |
| FluentSchemaBuild                       |     6.260 μs |    19.539 μs |   5.0742 μs |     2.800 μs |         216 B |
| FluentSeed100                           |    27.125 μs |    17.302 μs |   2.6775 μs |    27.000 μs |        8040 B |
| FluentSeed1000                          |    91.625 μs |    67.170 μs |  10.3947 μs |    89.350 μs |       80040 B |
| FluentScenarioCompose                   |    18.160 μs |    25.063 μs |   6.5087 μs |    18.800 μs |        1320 B |
| SchemaSnapshotExport                    |    21.680 μs |    19.586 μs |   5.0865 μs |    23.900 μs |         232 B |
| SchemaSnapshotToJson                    |    34.620 μs |    87.337 μs |  22.6811 μs |    20.600 μs |         320 B |
| SchemaSnapshotLoadJson                  |    37.200 μs |    83.605 μs |  21.7119 μs |    41.600 μs |         400 B |
| SchemaSnapshotApply                     |    15.100 μs |    64.194 μs |   9.9341 μs |    11.550 μs |         232 B |
| SchemaSnapshotRoundTrip                 |    69.400 μs |   100.793 μs |  26.1757 μs |    77.300 μs |        1080 B |
| SchemaSnapshotCompare                   |   174.350 μs |    59.811 μs |   9.2558 μs |   174.300 μs |        4856 B |
| TemporalCurrentTimestamp                |    76.010 μs |   110.565 μs |  28.7135 μs |    81.350 μs |        1144 B |
| TemporalDateAdd                         |   108.950 μs |   186.170 μs |  28.8100 μs |   121.900 μs |        1160 B |
| TemporalNowWhere                        |   179.710 μs |   187.355 μs |  48.6555 μs |   149.950 μs |        1352 B |
| TemporalNowOrderBy                      |   101.400 μs |   117.949 μs |  18.2528 μs |   100.350 μs |        1432 B |
| TemporalFieldMatrix                     |   609.775 μs |   408.687 μs |  63.2448 μs |   613.200 μs |       64632 B |
| TemporalComparisonMatrix                | 1,068.300 μs |   455.879 μs | 118.3903 μs | 1,067.600 μs |       44480 B |
| TemporalArithmeticMatrix                |   915.840 μs |   344.760 μs |  89.5332 μs |   887.400 μs |       52400 B |
| TemporalDateTrunc                       |     6.530 μs |    12.705 μs |   3.2995 μs |     6.950 μs |             - |
| TemporalTimeZoneOffset                  |     5.140 μs |    11.776 μs |   3.0583 μs |     6.400 μs |             - |
| TemporalFromParts                       |     4.880 μs |    12.000 μs |   3.1164 μs |     6.500 μs |             - |
| TemporalEndOfMonth                      |     8.460 μs |     4.760 μs |   1.2361 μs |     8.300 μs |             - |
| TemporalDateDiffBig                     |     8.820 μs |     6.831 μs |   1.7740 μs |     8.400 μs |             - |
| SavepointCreate                         |   119.420 μs |   197.960 μs |  51.4096 μs |   121.200 μs |        2296 B |
| RollbackToSavepoint                     | 1,000.050 μs |   357.909 μs |  55.3868 μs |   983.450 μs |       14264 B |
| ReleaseSavepoint                        |   111.300 μs |   128.265 μs |  19.8491 μs |   119.900 μs |        2888 B |
| NestedSavepointFlow                     |   800.860 μs |    92.006 μs |  23.8936 μs |   807.700 μs |       16480 B |
| TransactionCommit                       |   783.775 μs |   268.785 μs |  41.5947 μs |   778.850 μs |       12040 B |
| TransactionRollback                     |   806.090 μs |   136.119 μs |  35.3497 μs |   807.850 μs |       12048 B |
| TransactionalUpdateDeleteCommit         |   545.060 μs |   371.240 μs |  96.4099 μs |   528.500 μs |       12944 B |
| ParameterTransactionCommit              | 1,039.950 μs |    52.668 μs |   8.1505 μs | 1,041.100 μs |       74912 B |
| ParameterTransactionRollback            |   845.220 μs |   245.273 μs |  63.6967 μs |   860.400 μs |       29200 B |
| TempTableRollback                       |   161.100 μs |   308.157 μs |  47.6877 μs |   177.500 μs |        4056 B |
