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
| Method                                  | Mean [μs]     | Error [μs]    | StdDev [μs]   | Median [μs]   | Allocated [B] |
|---------------------------------------- |--------------:|--------------:|--------------:|--------------:|--------------:|
| CteSimple                               |    557.970 μs |    460.035 μs |   119.4696 μs |    489.950 μs |       50552 B |
| SelectCteSimple                         |    463.975 μs |    285.743 μs |    44.2190 μs |    477.800 μs |       50552 B |
| WindowRowNumber                         |    613.050 μs |    649.270 μs |   100.4752 μs |    576.200 μs |       59496 B |
| WindowLag                               |    676.220 μs |    471.843 μs |   122.5361 μs |    657.000 μs |       77696 B |
| SelectExistsPredicate                   |    902.180 μs |    373.443 μs |    96.9818 μs |    875.300 μs |      149712 B |
| SelectNotExistsPredicate                |    955.650 μs |    236.959 μs |    36.6697 μs |    949.150 μs |      141776 B |
| SelectLeftJoinAntiJoin                  |    741.710 μs |    357.465 μs |    92.8326 μs |    726.150 μs |      206904 B |
| SelectCorrelatedCount                   |  1,770.560 μs |    375.922 μs |    97.6258 μs |  1,775.100 μs |      214824 B |
| SelectScalarCaseMatrix                  |  2,448.650 μs |    247.912 μs |    38.3646 μs |  2,447.200 μs |      420984 B |
| GroupByHaving                           |    869.850 μs |    414.393 μs |    64.1278 μs |    856.450 μs |      209688 B |
| SelectGroupByHaving                     |    859.260 μs |    506.884 μs |   131.6361 μs |    793.000 μs |      209688 B |
| UnionAllProjection                      |    677.840 μs |    234.642 μs |    60.9359 μs |    654.500 μs |       81448 B |
| SelectUnionAllProjection                |    718.830 μs |    389.572 μs |   101.1706 μs |    654.050 μs |       81448 B |
| UnionDistinctProjection                 |    839.325 μs |    457.427 μs |    70.7873 μs |    856.150 μs |      105304 B |
| SelectUnionDistinctProjection           |    882.600 μs |    344.704 μs |    89.5186 μs |    896.500 μs |      105304 B |
| DistinctProjection                      |    448.750 μs |    286.769 μs |    44.3779 μs |    435.600 μs |       47040 B |
| SelectDistinctProjection                |    579.750 μs |    569.329 μs |    88.1042 μs |    563.500 μs |       47040 B |
| MultiJoinAggregate                      |  1,576.250 μs |    233.126 μs |    36.0764 μs |  1,575.750 μs |      267896 B |
| SelectMultiJoinAggregate                |  1,316.450 μs |    631.213 μs |    97.6809 μs |  1,315.350 μs |      267896 B |
| SelectScalarSubquery                    |    631.200 μs |     73.039 μs |    11.3028 μs |    631.350 μs |       60224 B |
| SelectInSubquery                        |    790.240 μs |    330.605 μs |    85.8571 μs |    756.500 μs |      122240 B |
| SelectNotInSubquery                     |    871.700 μs |    406.857 μs |    62.9616 μs |    895.900 μs |      123072 B |
| SelectBetweenLikeOrderByMatrix          |    520.460 μs |    247.964 μs |    64.3954 μs |    512.500 μs |       76488 B |
| CrossApplyProjection                    |  1,490.700 μs |    548.584 μs |   142.4656 μs |  1,489.800 μs |      214416 B |
| SelectCrossApplyProjection              |  2,354.520 μs |    695.969 μs |   180.7408 μs |  2,382.800 μs |      214416 B |
| OuterApplyProjection                    |    402.820 μs |    452.756 μs |   117.5794 μs |    462.400 μs |       23936 B |
| SelectOuterApplyProjection              |    546.225 μs |    256.005 μs |    39.6171 μs |    557.700 μs |       23936 B |
| PagedNameProjection                     |    524.300 μs |    433.647 μs |    67.1074 μs |    557.450 μs |       64792 B |
| SelectPagedNameProjection               |  1,171.275 μs |    593.516 μs |    91.8472 μs |  1,191.150 μs |       64792 B |
| ParseSimpleSelect                       |     26.000 μs |     26.709 μs |     4.1332 μs |     26.450 μs |         360 B |
| ParseComplexJoin                        |     12.700 μs |     21.745 μs |     5.6471 μs |     13.200 μs |        2184 B |
| ParseInsertReturning                    |     17.660 μs |     11.502 μs |     2.9871 μs |     18.000 μs |        1040 B |
| ParseOnConflictDoUpdate                 |      6.550 μs |      6.950 μs |     1.0755 μs |      6.400 μs |        1616 B |
| ParseAutoDialectTopLimitFetch           |     12.380 μs |     14.727 μs |     3.8245 μs |     11.600 μs |         648 B |
| PivotCount                              |    828.450 μs |    415.554 μs |   107.9180 μs |    773.150 μs |       53256 B |
| SelectPivotCount                        |  1,104.975 μs |    430.772 μs |    66.6625 μs |  1,096.400 μs |       53256 B |
| ReturningInsert                         |  1,895.350 μs |    355.074 μs |    54.9480 μs |  1,901.900 μs |      195752 B |
| BatchReturningInsert                    |  2,068.000 μs |    604.796 μs |    93.5929 μs |  2,056.600 μs |      195752 B |
| ReturningUpdate                         |  1,982.050 μs |    135.964 μs |    21.0406 μs |  1,977.350 μs |      230560 B |
| MergeBasic                              |  2,126.980 μs |    464.218 μs |   120.5560 μs |  2,174.000 μs |      240240 B |
| RelationalComposite                     | 15,030.000 μs |  2,912.123 μs |   450.6543 μs | 14,915.950 μs |     2498952 B |
| SelectRelationalComposite               | 16,595.700 μs | 12,392.940 μs | 1,917.8211 μs | 17,037.100 μs |     2498952 B |
| SelectApplyProjection                   |  2,412.720 μs |  1,471.674 μs |   382.1890 μs |  2,539.200 μs |      238224 B |
| SelectWindowFunctions                   |  1,873.325 μs |    711.946 μs |   110.1744 μs |  1,877.750 μs |      213320 B |
| SelectScalarSubqueryCaseMatrix          |  2,323.775 μs |    256.120 μs |    39.6348 μs |  2,327.100 μs |      420984 B |
| SelectRangeAndPivot                     |  2,528.125 μs |    575.206 μs |    89.0137 μs |  2,543.550 μs |      477048 B |
| InListPredicate                         |    409.820 μs |    240.946 μs |    62.5730 μs |    394.600 μs |       57496 B |
| BetweenPredicate                        |    540.200 μs |    350.116 μs |    54.1809 μs |    557.950 μs |       64064 B |
| LikePredicate                           |    606.475 μs |    210.483 μs |    32.5724 μs |    599.850 μs |       63920 B |
| NotLikePredicate                        |    607.925 μs |    120.777 μs |    18.6903 μs |    604.000 μs |       66504 B |
| NotEqualPredicate                       |    620.880 μs |    438.780 μs |   113.9498 μs |    632.400 μs |       66120 B |
| EqualPredicate                          |    641.675 μs |    215.314 μs |    33.3201 μs |    637.950 μs |       64872 B |
| GreaterThanPredicate                    |    464.350 μs |    195.277 μs |    30.2194 μs |    471.000 μs |       64264 B |
| LessThanPredicate                       |    557.250 μs |    285.272 μs |    44.1462 μs |    561.500 μs |       64264 B |
| GreaterThanOrEqualPredicate             |    536.350 μs |    428.165 μs |    66.2590 μs |    563.100 μs |       64672 B |
| LessThanOrEqualPredicate                |    426.375 μs |     52.427 μs |     8.1131 μs |    427.600 μs |       64672 B |
| NotInSubqueryNull                       |  1,524.050 μs |    237.439 μs |    36.7440 μs |  1,527.800 μs |      275088 B |
| SelectInListPredicate                   |    639.325 μs |    361.200 μs |    55.8962 μs |    656.750 μs |       57496 B |
| SelectBetweenPredicate                  |    748.380 μs |    593.189 μs |   154.0492 μs |    669.000 μs |       64064 B |
| SelectLikePredicate                     |    804.890 μs |    618.545 μs |   160.6343 μs |    850.750 μs |       63920 B |
| SelectNotLikePredicate                  |    668.590 μs |    508.843 μs |   132.1448 μs |    606.750 μs |       66504 B |
| SelectNotEqualPredicate                 |    541.080 μs |    250.583 μs |    65.0755 μs |    516.000 μs |       66120 B |
| SelectEqualPredicate                    |    602.225 μs |    435.531 μs |    67.3989 μs |    603.700 μs |       64872 B |
| SelectGreaterThanPredicate              |    769.825 μs |    651.538 μs |   100.8263 μs |    769.450 μs |       64264 B |
| SelectLessThanPredicate                 |    592.920 μs |    284.515 μs |    73.8877 μs |    609.400 μs |       64264 B |
| SelectGreaterThanOrEqualPredicate       |    739.980 μs |    310.016 μs |    80.5102 μs |    770.100 μs |       64672 B |
| SelectLessThanOrEqualPredicate          |    690.630 μs |    308.055 μs |    80.0009 μs |    668.250 μs |       64672 B |
| SelectNotInSubqueryNull                 |  1,451.125 μs |    364.764 μs |    56.4476 μs |  1,446.550 μs |      275088 B |
| SelectBetweenLikeOrderBy                |    566.950 μs |    391.802 μs |    60.6318 μs |    574.950 μs |       76488 B |
| CteMaterializedHint                     |    453.280 μs |    298.914 μs |    77.6271 μs |    484.500 μs |       52968 B |
| SelectCteMaterializedHint               |    714.050 μs |    198.545 μs |    30.7251 μs |    705.750 μs |       52968 B |
| DistinctOnProjection                    |      5.810 μs |     11.467 μs |     2.9779 μs |      5.850 μs |             - |
| SelectDistinctOnProjection              |      9.860 μs |      3.979 μs |     1.0334 μs |      9.400 μs |             - |
| OrderByNameMatrix                       |    625.725 μs |    216.282 μs |    33.4698 μs |    620.600 μs |       56640 B |
| SelectOrderByName                       |  1,525.580 μs |  1,040.219 μs |   270.1416 μs |  1,554.900 μs |       56640 B |
| SelectOrderByNameMatrix                 |    277.825 μs |    188.727 μs |    29.2058 μs |    275.600 μs |       56640 B |
| OrderByOrdinalMatrix                    |    292.475 μs |    116.283 μs |    17.9949 μs |    300.300 μs |       63248 B |
| SelectOrderByOrdinal                    |    327.340 μs |    239.140 μs |    62.1038 μs |    293.600 μs |       63248 B |
| SelectOrderByOrdinalMatrix              |    335.980 μs |    293.259 μs |    76.1583 μs |    297.800 μs |       63248 B |
| OrderByNameDescendingMatrix             |    321.075 μs |    116.964 μs |    18.1003 μs |    319.850 μs |       57288 B |
| SelectOrderByNameDescending             |    388.140 μs |    294.409 μs |    76.4571 μs |    368.900 μs |       57288 B |
| SelectOrderByNameDescendingMatrix       |    453.825 μs |    217.071 μs |    33.5919 μs |    459.150 μs |       57288 B |
| NamePaginationMatrix                    |    776.300 μs |    300.325 μs |    77.9933 μs |    769.300 μs |      105392 B |
| SelectNamePaginationMatrix              |    665.750 μs |    213.219 μs |    32.9959 μs |    679.100 μs |      105392 B |
| GroupByNameInitialMatrix                |  2,832.925 μs |    149.310 μs |    23.1059 μs |  2,836.250 μs |      357408 B |
| SelectGroupByNameInitialMatrix          |  2,840.560 μs |    804.001 μs |   208.7966 μs |  2,812.200 μs |      357408 B |
| GroupByNameHavingMatrix                 |    638.900 μs |    414.890 μs |   107.7457 μs |    572.400 μs |       95912 B |
| SelectGroupByNameHaving                 |    655.175 μs |     98.148 μs |    15.1885 μs |    652.650 μs |       95912 B |
| SelectGroupByNameHavingMatrix           |    680.325 μs |    145.250 μs |    22.4776 μs |    678.200 μs |       95912 B |
| GroupByOrdinalMatrix                    |  1,148.960 μs |    584.179 μs |   151.7096 μs |  1,118.300 μs |      147184 B |
| SelectGroupByOrdinal                    |  1,071.340 μs |    337.804 μs |    87.7267 μs |  1,038.700 μs |      147184 B |
| SelectGroupByOrdinalMatrix              |    919.760 μs |    488.636 μs |   126.8972 μs |    917.800 μs |      147184 B |
| DistinctOrderByOrdinalMatrix            |    510.560 μs |    527.368 μs |   136.9559 μs |    472.000 μs |       70320 B |
| SelectDistinctOrderByOrdinal            |    488.000 μs |    528.395 μs |    81.7697 μs |    494.250 μs |       70320 B |
| SelectDistinctOrderByOrdinalMatrix      |    385.900 μs |    261.415 μs |    67.8886 μs |    370.200 μs |       70320 B |
| DistinctLikeOrderByOrdinalMatrix        |    569.125 μs |    224.381 μs |    34.7232 μs |    564.000 μs |       81896 B |
| SelectDistinctLikeOrderByOrdinal        |    559.075 μs |    154.054 μs |    23.8401 μs |    569.250 μs |       81896 B |
| SelectDistinctLikeOrderByOrdinalMatrix  |    560.175 μs |    297.622 μs |    46.0573 μs |    566.250 μs |       81896 B |
| JoinTypedExpressionMatrix               |  3,339.300 μs |    996.937 μs |   258.9015 μs |  3,244.800 μs |      457296 B |
| JoinNullAggregateMatrix                 |  2,143.050 μs |    587.260 μs |    90.8792 μs |  2,110.250 μs |      480880 B |
| JoinCastNullMatrix                      |  2,624.660 μs |    716.180 μs |   185.9896 μs |  2,560.400 μs |      445472 B |
| JoinCastTextComparisonMatrix            |  3,015.300 μs |    363.941 μs |    56.3203 μs |  3,035.650 μs |      488496 B |
| JoinHavingCastMatrix                    |  2,980.350 μs |    585.927 μs |    90.6729 μs |  3,013.350 μs |      442096 B |
| JoinLengthNumericMatrix                 |  2,585.180 μs |    846.245 μs |   219.7672 μs |  2,572.600 μs |      520008 B |
| JoinTextCaseLengthMatrix                |  2,363.850 μs |    721.062 μs |   111.5851 μs |  2,380.600 μs |      491672 B |
| JoinDistinctCaseMatrix                  |  1,804.520 μs |    832.997 μs |   216.3267 μs |  1,782.500 μs |      396120 B |
| JoinDistinctHavingMatrix                |  2,682.050 μs |    594.953 μs |    92.0696 μs |  2,682.550 μs |      453872 B |
| SelectJoinTypedExpressionMatrix         |  2,938.440 μs |  1,129.552 μs |   293.3410 μs |  2,911.600 μs |      457296 B |
| SelectJoinNullAggregateMatrix           |  2,453.600 μs |    286.022 μs |    44.2623 μs |  2,443.150 μs |      480880 B |
| SelectJoinCastNullMatrix                |  2,061.525 μs |    349.533 μs |    54.0906 μs |  2,074.150 μs |      445472 B |
| SelectJoinCastTextComparisonMatrix      |  3,117.550 μs |  1,201.591 μs |   185.9475 μs |  3,114.600 μs |      488496 B |
| SelectJoinHavingCastMatrix              |  2,793.650 μs |    679.284 μs |   105.1199 μs |  2,818.400 μs |      442096 B |
| SelectJoinLengthNumericMatrix           |  2,543.000 μs |    494.307 μs |    76.4946 μs |  2,521.100 μs |      520008 B |
| SelectJoinTextCaseLengthMatrix          |  2,705.575 μs |    303.009 μs |    46.8910 μs |  2,703.000 μs |      491672 B |
| SelectJoinDistinctCaseMatrix            |  1,372.570 μs |    796.768 μs |   206.9180 μs |  1,274.150 μs |      396120 B |
| SelectJoinDistinctHavingMatrix          |  1,851.500 μs |    791.504 μs |   205.5512 μs |  1,727.000 μs |      453872 B |
| SelectJoinTemporalMatrix                |  2,105.125 μs |    559.812 μs |    86.6315 μs |  2,129.800 μs |      415168 B |
| SelectJoinWindowMatrix                  |  1,963.590 μs |    449.624 μs |   116.7660 μs |  1,951.050 μs |      333472 B |
| SelectJoinWindowTemporalMatrix          |  2,222.440 μs |    623.050 μs |   161.8040 μs |  2,205.200 μs |      410488 B |
| SelectJoinWindowAggregateTemporalMatrix |  3,875.830 μs |    914.093 μs |   237.3870 μs |  3,964.750 μs |      552760 B |
| StringSplitProjection                   |      5.040 μs |     12.989 μs |     3.3731 μs |      6.800 μs |             - |
| SelectStringSplitFunction               |      6.720 μs |      8.582 μs |     2.2287 μs |      6.500 μs |             - |
| ForJsonPathProjection                   |      5.910 μs |      6.816 μs |     1.7700 μs |      5.850 μs |             - |
| SelectForJsonPath                       |      5.180 μs |      3.073 μs |     0.7981 μs |      5.100 μs |             - |
| JoinWindowTemporalMatrix                |  2,434.340 μs |    575.319 μs |   149.4086 μs |  2,390.000 μs |      410488 B |
| JoinTemporalMatrix                      |  2,445.550 μs |    362.884 μs |    56.1567 μs |  2,447.150 μs |      415168 B |
| JoinWindowMatrix                        |  1,440.825 μs |    188.904 μs |    29.2331 μs |  1,450.000 μs |      333472 B |
| JoinWindowAggregateTemporalMatrix       |  5,745.980 μs |  2,340.505 μs |   607.8217 μs |  5,499.800 μs |      552760 B |
| ApplyTemporalComposite                  |  1,662.320 μs |    419.133 μs |   108.8476 μs |  1,664.700 μs |      238240 B |
| SelectApplyTemporalComposite            |  1,891.420 μs |    702.782 μs |   182.5101 μs |  1,848.600 μs |      238240 B |
| ApplyWindowTemporalComposite            |  4,149.210 μs |  5,024.754 μs | 1,304.9126 μs |  3,519.750 μs |      238256 B |
| SelectApplyWindowTemporalComposite      |  1,704.725 μs |    970.431 μs |   150.1753 μs |  1,686.700 μs |      238256 B |
| PartitionPruningSelect                  |    498.240 μs |    387.838 μs |   100.7203 μs |    443.000 μs |      130808 B |
| SelectPartitionPruning                  |    732.325 μs |    109.994 μs |    17.0216 μs |    730.800 μs |      130808 B |
| WindowLead                              |    585.010 μs |    315.398 μs |    81.9079 μs |    544.050 μs |       77728 B |
| WindowRankDenseRank                     |  1,605.060 μs |    292.933 μs |    76.0737 μs |  1,573.100 μs |      189368 B |
| WindowFirstLastValue                    |    641.525 μs |    123.520 μs |    19.1148 μs |    640.950 μs |      138744 B |
| WindowNtile                             |    470.650 μs |    195.087 μs |    30.1899 μs |    470.050 μs |       93968 B |
| WindowPercentRankCumeDist               |    928.820 μs |    228.016 μs |    59.2149 μs |    946.500 μs |      147104 B |
| WindowNthValue                          |    523.775 μs |     54.371 μs |     8.4140 μs |    523.250 μs |      112944 B |
| SelectWindowRankDenseRank               |  1,731.125 μs |    512.726 μs |    79.3449 μs |  1,753.850 μs |      189368 B |
| SelectWindowFirstLastValue              |    960.040 μs |    301.771 μs |    78.3691 μs |    984.600 μs |      138744 B |
| SelectWindowNtile                       |    679.475 μs |    373.451 μs |    57.7920 μs |    678.350 μs |       93968 B |
| SelectWindowPercentRankCumeDist         |  1,556.760 μs |    425.061 μs |   110.3869 μs |  1,553.300 μs |      147104 B |
| SelectWindowNthValue                    |    843.375 μs |    279.447 μs |    43.2447 μs |    827.600 μs |      112944 B |
| InsertBatch10                           |  3,957.425 μs |    405.389 μs |    62.7344 μs |  3,970.000 μs |      432120 B |
| BatchInsert10                           |  2,092.060 μs |    497.135 μs |   129.1043 μs |  2,038.900 μs |      258664 B |
| BatchInsert100                          |  9,379.620 μs | 13,704.830 μs | 3,559.1009 μs |  7,103.100 μs |     1211904 B |
| BatchMixedReadWrite                     |  2,243.000 μs |    791.395 μs |   205.5227 μs |  2,166.800 μs |      234192 B |
| BatchScalar                             |  2,262.800 μs |    589.388 μs |   153.0622 μs |  2,297.600 μs |      227624 B |
| BatchNonQuery                           |  1,730.175 μs |    241.413 μs |    37.3589 μs |  1,742.300 μs |      212080 B |
| BatchReaderMultiResult                  |  1,978.480 μs |    439.224 μs |   114.0651 μs |  1,923.200 μs |      225560 B |
| BatchTransactionControl                 |  1,638.050 μs |    416.333 μs |    64.4280 μs |  1,662.300 μs |      172080 B |
| ParseMultiStatementBatch                |     16.500 μs |     22.970 μs |     5.9653 μs |     15.900 μs |        2488 B |
| RowCountInBatch                         |  1,921.225 μs |    502.425 μs |    77.7509 μs |  1,902.300 μs |      181160 B |
| BatchRowCountInBatch                    |  1,876.620 μs |    598.717 μs |   155.4849 μs |  1,862.300 μs |      181160 B |
| RowCountAfterInsert                     |  1,369.020 μs |    517.036 μs |   134.2727 μs |  1,357.100 μs |      149232 B |
| RowCountAfterUpdate                     |  1,872.960 μs |    236.409 μs |    61.3946 μs |  1,902.200 μs |      186216 B |
| RowCountAfterSelect                     |    172.900 μs |    186.967 μs |    28.9334 μs |    170.000 μs |       38184 B |
| ConnectionOpen                          |     78.200 μs |     83.566 μs |    12.9320 μs |     82.450 μs |       19072 B |
| CreateSchema                            |    837.975 μs |    173.504 μs |    26.8500 μs |    842.100 μs |      104736 B |
| CreateTable                             |    856.875 μs |    156.017 μs |    24.1438 μs |    865.600 μs |      104736 B |
| InsertSingle                            |  1,933.080 μs |    362.405 μs |    94.1154 μs |  1,941.800 μs |      195752 B |
| InsertCustomStartId                     |  2,262.425 μs |     66.723 μs |    10.3255 μs |  2,260.450 μs |      283552 B |
| InsertDefaultColumns                    |  2,562.740 μs |    356.101 μs |    92.4782 μs |  2,589.200 μs |      213872 B |
| InsertNullableColumns                   |  1,649.150 μs |    516.344 μs |    79.9048 μs |  1,656.900 μs |      124560 B |
| InsertNotNullWithoutDefault             |    749.175 μs |    312.770 μs |    48.4015 μs |    771.400 μs |       66760 B |
| CheckConstraintsValidInsert             |  2,457.725 μs |    369.595 μs |    57.1952 μs |  2,472.300 μs |      175440 B |
| CheckConstraintsInvalidInsert           |  2,063.900 μs |    530.059 μs |   137.6548 μs |  2,067.100 μs |      126496 B |
| CheckConstraintsInvalidUpdate           |  2,211.240 μs |    635.272 μs |   164.9781 μs |  2,161.900 μs |      200816 B |
| InsertBatch100                          | 17,926.760 μs |  3,876.886 μs | 1,006.8150 μs | 17,527.300 μs |     2788912 B |
| InsertBatch100Parallel                  | 19,842.700 μs |  1,914.024 μs |   296.1973 μs | 19,789.150 μs |     4870008 B |
| SelectByPk                              |    315.800 μs |     61.704 μs |     9.5488 μs |    317.350 μs |       38520 B |
| SelectJoin                              |    762.010 μs |    423.797 μs |   110.0588 μs |    723.750 μs |       88992 B |
| SelectJoinCount                         |    687.275 μs |    385.667 μs |    59.6823 μs |    706.850 μs |       88992 B |
| AllRowsCount                            |    626.580 μs |    442.396 μs |   114.8888 μs |    590.100 μs |       63608 B |
| SelectAllRowsCount                      |    659.300 μs |     72.325 μs |    11.1924 μs |    660.600 μs |       63608 B |
| AllRowsSnapshot                         |    732.650 μs |    185.522 μs |    28.7097 μs |    740.600 μs |       70432 B |
| SelectAllRowsSnapshot                   |    563.320 μs |    252.221 μs |    65.5010 μs |    595.400 μs |       70432 B |
| UpdateByPk                              |  2,038.960 μs |    483.933 μs |   125.6759 μs |  2,073.800 μs |      230560 B |
| UpdateDeleteRoundTrip                   |  2,227.920 μs |    683.823 μs |   177.5866 μs |  2,211.600 μs |      252336 B |
| ParameterUpdateDeleteRoundTrip          |  2,584.760 μs |    462.412 μs |   120.0870 μs |  2,567.400 μs |      252336 B |
| DeleteByPk                              |  1,801.710 μs |    324.109 μs |    84.1701 μs |  1,769.450 μs |      223704 B |
| ParameterProjection                     |  2,400.780 μs |    435.846 μs |   113.1879 μs |  2,398.300 μs |      248176 B |
| ParameterInsertSingle                   |  2,073.320 μs |    296.908 μs |    77.1060 μs |  2,085.900 μs |      198304 B |
| ParameterInsertRoundTrip                |  3,273.900 μs |    477.593 μs |   124.0294 μs |  3,253.600 μs |      438096 B |
| ParameterInsertNullRoundTrip            |  2,643.590 μs |    349.843 μs |    90.8530 μs |  2,667.750 μs |      269560 B |
| ParameterSelectByNameMatrix             |    490.070 μs |    324.430 μs |    84.2536 μs |    448.850 μs |       64904 B |
| ParameterSelectByIdMatrix               |    473.540 μs |    284.684 μs |    73.9315 μs |    491.700 μs |       46328 B |
| ParameterRoundTripMatrix                |  2,941.100 μs |    311.530 μs |    80.9032 μs |  2,966.000 μs |      270408 B |
| ParameterTypeMatrix                     |  2,368.700 μs |    380.577 μs |    58.8948 μs |  2,390.500 μs |      273568 B |
| ParameterDateCurrencyMatrix             |  1,415.500 μs |    361.141 μs |    55.8870 μs |  1,430.900 μs |      171256 B |
| SelectParameterByName                   |    512.850 μs |    377.002 μs |    58.3416 μs |    521.400 μs |       64904 B |
| SelectParameterById                     |    507.075 μs |    355.256 μs |    54.9763 μs |    531.450 μs |       46328 B |
| SelectParameterRoundTripMatrix          |  2,320.150 μs |    193.482 μs |    50.2467 μs |  2,340.750 μs |      270408 B |
| SelectParameterTypeMatrix               |  2,718.550 μs |     88.661 μs |    13.7204 μs |  2,722.500 μs |      273568 B |
| SelectParameterDateCurrencyMatrix       |  1,965.130 μs |    595.407 μs |   154.6252 μs |  1,889.150 μs |      171256 B |
| TypedFieldStorageMatrix                 |  5,402.780 μs |  1,447.810 μs |   375.9916 μs |  5,538.100 μs |      643648 B |
| TypedFieldFunctionMatrix                |  4,365.825 μs |    586.820 μs |    90.8110 μs |  4,352.950 μs |      544472 B |
| TypedFieldCalculationMatrix             |  5,216.340 μs |    922.380 μs |   239.5392 μs |  5,346.600 μs |      588216 B |
| TypedFieldAndFunctionBlend              |  6,762.440 μs |  4,215.768 μs | 1,094.8215 μs |  6,673.600 μs |      862096 B |
| TypedFieldCompoundPredicateMatrix       |  3,020.180 μs |    666.921 μs |   173.1972 μs |  3,029.300 μs |      291312 B |
| TypedFieldCastCalculationMatrix         |  6,042.300 μs |    670.824 μs |   103.8108 μs |  6,080.250 μs |      650760 B |
| CastCalculationMatrix                   |  5,757.660 μs |  2,296.610 μs |   596.4225 μs |  5,805.300 μs |      650760 B |
| TypedFieldNullComparisonMatrix          |  5,179.175 μs |    763.324 μs |   118.1253 μs |  5,126.150 μs |      653776 B |
| NullComparisonMatrix                    |  5,329.925 μs |    514.434 μs |    79.6092 μs |  5,331.350 μs |      653776 B |
| TypedFieldTextLengthMatrix              |  6,589.760 μs |  1,680.465 μs |   436.4113 μs |  6,681.800 μs |      715664 B |
| TextLengthMatrix                        |  6,282.825 μs |  1,114.744 μs |   172.5079 μs |  6,262.250 μs |      715664 B |
| TypedFieldTextCaseMatrix                |  6,065.875 μs |    635.827 μs |    98.3949 μs |  6,094.700 μs |      616488 B |
| TextCaseMatrix                          |  5,624.325 μs |    414.478 μs |    64.1409 μs |  5,623.700 μs |      616488 B |
| TypedFieldPredicateMatrix               |  3,349.100 μs |    137.967 μs |    21.3505 μs |  3,345.700 μs |      487976 B |
| StoredProcedureCall                     |    478.320 μs |    141.247 μs |    36.6815 μs |    494.600 μs |       14672 B |
| ExecutionPlan                           |    463.025 μs |    249.676 μs |    38.6377 μs |    450.300 μs |       45728 B |
| ExecutionPlanSelect                     |    460.450 μs |    217.541 μs |    33.6647 μs |    470.300 μs |       45728 B |
| ExecutionPlanJoin                       |    770.390 μs |    217.348 μs |    56.4445 μs |    773.750 μs |       83048 B |
| ExecutionPlanDml                        |    439.550 μs |    466.099 μs |    72.1294 μs |    423.700 μs |       30256 B |
| DebugTraceSelect                        |    560.860 μs |    373.110 μs |    96.8955 μs |    513.100 μs |       37544 B |
| DebugTraceBatch                         |    553.060 μs |    275.185 μs |    71.4646 μs |    555.600 μs |       50880 B |
| DebugTraceJson                          |     66.500 μs |     57.608 μs |    14.9606 μs |     72.100 μs |       17368 B |
| LastExecutionPlansHistory               |    615.600 μs |    340.108 μs |    88.3250 μs |    658.100 μs |       54544 B |
| ParseStringAggregateWithinGroup         |     20.480 μs |     14.499 μs |     3.7652 μs |     21.700 μs |        1144 B |
| Upsert                                  |  2,164.880 μs |    558.864 μs |   145.1352 μs |  2,100.200 μs |      240240 B |
| MergeInsertThenUpdate                   |      5.920 μs |      8.929 μs |     2.3188 μs |      7.300 μs |             - |
| UpsertInsertThenUpdate                  |  3,080.300 μs |    303.757 μs |    78.8848 μs |  3,054.500 μs |      266640 B |
| StringAggregate                         |    552.100 μs |    469.069 μs |   121.8157 μs |    549.200 μs |       54120 B |
| DateScalar                              |    144.125 μs |    120.368 μs |    18.6271 μs |    146.150 μs |        8664 B |
| ScalarTemporalMatrix                    |    666.520 μs |    287.376 μs |    74.6307 μs |    653.100 μs |       85176 B |
| MathFunctions                           |  1,900.675 μs |    151.399 μs |    23.4291 μs |  1,893.500 μs |      285008 B |
| MathLogBaseFunction                     |      4.625 μs |     12.412 μs |     1.9207 μs |      5.500 μs |             - |
| MathLog2Function                        |      7.140 μs |      8.565 μs |     2.2244 μs |      6.400 μs |             - |
| MathPiFunction                          |      5.650 μs |      9.345 μs |     2.4269 μs |      6.150 μs |             - |
| MathRandFunction                        |      6.690 μs |     11.360 μs |     2.9501 μs |      7.250 μs |             - |
| MathRemainderFunction                   |      3.275 μs |     32.556 μs |     5.0381 μs |      1.000 μs |             - |
| MathTruncFunction                       |      5.730 μs |     14.499 μs |     3.7652 μs |      6.750 μs |             - |
| MathCotFunction                         |      5.375 μs |      7.280 μs |     1.1266 μs |      5.100 μs |             - |
| MySqlUtilityMathFunctions               |      5.400 μs |      7.706 μs |     2.0012 μs |      5.700 μs |             - |
| GreatestLeastModFunctions               |      5.130 μs |      8.216 μs |     2.1335 μs |      5.650 μs |             - |
| Db2AliasMathFunctions                   |      5.200 μs |     14.478 μs |     2.2405 μs |      6.150 μs |             - |
| FirebirdAliasMathFunctions              |      4.500 μs |     10.400 μs |     2.7009 μs |      5.000 μs |             - |
| MathTranscendentalFunctions             |      5.400 μs |     18.489 μs |     2.8612 μs |      6.500 μs |             - |
| SqlServerMetadataFunctions              |    314.820 μs |    117.035 μs |    30.3935 μs |    296.900 μs |       25168 B |
| ScopeIdentity                           |    237.420 μs |    202.740 μs |    52.6510 μs |    250.400 μs |       24752 B |
| SqlServerSystemFunctions                |    252.320 μs |    219.617 μs |    57.0339 μs |    275.700 μs |       25080 B |
| SqlServerSpecialFunctions               |    565.840 μs |    332.181 μs |    86.2663 μs |    611.100 μs |       24824 B |
| SqlServerContextFunctions               |    235.480 μs |    193.831 μs |    50.3373 μs |    247.400 μs |       24856 B |
| SqlServerTransactionStateFunctions      |    195.420 μs |    237.453 μs |    61.6658 μs |    161.800 μs |       24896 B |
| SqlServerSessionFunctions               |    270.800 μs |    101.268 μs |    26.2989 μs |    284.700 μs |       24920 B |
| StringBasicFunctions                    |    168.680 μs |    212.179 μs |    55.1023 μs |    136.100 μs |       24784 B |
| StringUtilityFunctions                  |    252.625 μs |    199.753 μs |    30.9121 μs |    264.600 μs |       24864 B |
| StringMetadataFunctions                 |    313.760 μs |    112.622 μs |    29.2475 μs |    322.300 μs |       24840 B |
| StringEscape                            |      6.020 μs |      9.578 μs |     2.4874 μs |      7.000 μs |             - |
| Translate                               |      4.560 μs |     13.457 μs |     3.4947 μs |      6.000 μs |             - |
| FormatMessage                           |      3.750 μs |     13.562 μs |     3.5221 μs |      1.350 μs |             - |
| IsJson                                  |      4.650 μs |      1.055 μs |     0.1633 μs |      4.650 μs |             - |
| Format                                  |      3.640 μs |      7.040 μs |     1.8284 μs |      4.700 μs |             - |
| ParseFamily                             |    187.160 μs |     47.846 μs |    12.4255 μs |    187.200 μs |       24736 B |
| Soundex                                 |    216.640 μs |    108.473 μs |    28.1700 μs |    224.500 μs |       24712 B |
| Compression                             |    234.930 μs |    108.572 μs |    28.1959 μs |    234.850 μs |       24752 B |
| ApproxCountDistinct                     |    515.320 μs |    372.627 μs |    96.7700 μs |    517.600 μs |       24816 B |
| PercentileAggregateFunctions            |     10.180 μs |      8.854 μs |     2.2993 μs |     10.100 μs |             - |
| SqlServerAggregateFunctions             |    267.120 μs |    194.745 μs |    50.5746 μs |    260.100 μs |       24944 B |
| StringAggregateOrdered                  |    480.870 μs |    221.939 μs |    57.6369 μs |    501.550 μs |       69552 B |
| StringAggregateDistinct                 |    452.400 μs |    212.176 μs |    32.8345 μs |    462.000 μs |       70416 B |
| StringAggregateCustomSeparator          |    610.860 μs |    225.875 μs |    58.6590 μs |    615.800 μs |       69712 B |
| StringAggregateLargeGroup               |    543.930 μs |    323.770 μs |    84.0821 μs |    537.350 μs |       80968 B |
| StringAggregateSummaryMatrix            |  1,177.120 μs |    503.252 μs |   130.6928 μs |  1,147.600 μs |      184576 B |
| StringAggregateGroupCaseMatrix          |  3,386.890 μs |  2,565.482 μs |   666.2475 μs |  3,059.450 μs |      584400 B |
| StringAggregationSummaryMatrix          |  1,592.080 μs |  1,027.518 μs |   266.8432 μs |  1,430.000 μs |      184576 B |
| StringAggregationGroupCaseMatrix        |  4,274.120 μs |  2,866.338 μs |   744.3788 μs |  3,841.100 μs |      585736 B |
| StringAggregationVariants               |  3,298.050 μs |    468.443 μs |    72.4921 μs |  3,316.100 μs |      342624 B |
| ParseJsonExtract                        |     10.050 μs |     20.301 μs |     3.1417 μs |     11.250 μs |         800 B |
| JsonInsertCast                          |    165.800 μs |    129.044 μs |    19.9697 μs |    171.500 μs |       13208 B |
| JsonInsertCastReturnsNull               |    192.740 μs |    113.383 μs |    29.4451 μs |    193.200 μs |       13208 B |
| JsonScalarRead                          |    154.225 μs |     74.655 μs |    11.5529 μs |    155.700 μs |       12760 B |
| JsonPathRead                            |    153.825 μs |     16.076 μs |     2.4878 μs |    154.500 μs |       13384 B |
| JsonMissingPathRead                     |    146.090 μs |    167.283 μs |    43.4430 μs |    150.950 μs |       12656 B |
| JsonMissingPathReturnsNull              |    152.600 μs |    153.342 μs |    39.8225 μs |    178.600 μs |       12656 B |
| JsonQueryRootFragment                   |      4.780 μs |      9.586 μs |     2.4894 μs |      4.200 μs |             - |
| JsonModifyReplace                       |      6.700 μs |      3.805 μs |     0.5888 μs |      6.700 μs |             - |
| JsonTypedFieldMatrix                    |  6,685.575 μs |    450.402 μs |    69.7001 μs |  6,702.700 μs |      558376 B |
| JsonEachFromArray                       |    516.620 μs |    265.852 μs |    69.0410 μs |    513.400 μs |       29848 B |
| JsonEachFromObject                      |    474.840 μs |    397.580 μs |   103.2502 μs |    493.700 μs |       30696 B |
| JsonTreeStructure                       |    613.460 μs |    405.547 μs |   105.3192 μs |    644.300 μs |       48720 B |
| OpenJsonArray                           |      5.440 μs |     11.076 μs |     2.8763 μs |      6.400 μs |             - |
| CreateTableWithFK                       |  1,329.200 μs |    290.434 μs |    44.9449 μs |  1,311.850 μs |      205552 B |
| CreateTableWithFKInsert                 |  1,307.075 μs |    319.437 μs |    49.4333 μs |  1,284.200 μs |      205664 B |
| InsertInTableWithFK                     |  1,460.600 μs |    330.407 μs |    51.1308 μs |  1,453.000 μs |      205664 B |
| DropTable                               |    905.460 μs |    387.565 μs |   100.6495 μs |    882.800 μs |      104736 B |
| TempTableCreateAndUse                   |  2,243.500 μs |    443.602 μs |   115.2021 μs |  2,279.800 μs |      243752 B |
| TempTableCrossConnectionIsolation       |  1,745.775 μs |    921.670 μs |   142.6295 μs |  1,804.900 μs |      175744 B |
| ResetVolatileData                       |    161.775 μs |    214.488 μs |    33.1923 μs |    149.600 μs |       20584 B |
| ResetAllVolatileData                    |     97.750 μs |    180.570 μs |    27.9435 μs |    109.900 μs |       20616 B |
| ConnectionReopenAfterClose              |    115.760 μs |    168.030 μs |    43.6369 μs |    120.200 μs |       19584 B |
| FluentSchemaBuild                       |     12.420 μs |     11.750 μs |     3.0516 μs |     12.500 μs |         216 B |
| FluentSeed100                           |     35.100 μs |     58.396 μs |    15.1653 μs |     31.500 μs |        8576 B |
| FluentSeed1000                          |     86.500 μs |     34.731 μs |     5.3746 μs |     85.650 μs |       80576 B |
| FluentScenarioCompose                   |     18.975 μs |     47.919 μs |     7.4155 μs |     21.700 μs |        1856 B |
| SchemaSnapshotExport                    |     39.950 μs |     74.405 μs |    11.5142 μs |     45.300 μs |        1960 B |
| SchemaSnapshotToJson                    |     33.740 μs |     86.092 μs |    22.3577 μs |     23.400 μs |       16688 B |
| SchemaSnapshotLoadJson                  |     23.870 μs |     46.034 μs |    11.9548 μs |     26.750 μs |        1024 B |
| SchemaSnapshotApply                     |     49.825 μs |     27.413 μs |     4.2421 μs |     49.200 μs |        1960 B |
| SchemaSnapshotRoundTrip                 |    111.300 μs |    154.309 μs |    40.0736 μs |     93.000 μs |       20912 B |
| SchemaSnapshotCompare                   |    111.410 μs |    223.637 μs |    58.0778 μs |     91.250 μs |       24048 B |
| TemporalCurrentTimestamp                |    150.660 μs |    169.421 μs |    43.9981 μs |    163.600 μs |        8664 B |
| TemporalDateAdd                         |    239.800 μs |    333.086 μs |    86.5014 μs |    252.900 μs |       14112 B |
| TemporalNowWhere                        |    250.360 μs |    101.048 μs |    26.2419 μs |    244.700 μs |       14384 B |
| TemporalNowOrderBy                      |    308.920 μs |    195.300 μs |    50.7189 μs |    325.000 μs |       41496 B |
| TemporalFieldMatrix                     |  4,873.200 μs |  1,095.550 μs |   284.5108 μs |  4,834.300 μs |      544992 B |
| TemporalComparisonMatrix                |  4,689.720 μs |    479.614 μs |   124.5544 μs |  4,696.700 μs |      514968 B |
| TemporalArithmeticMatrix                |  6,053.875 μs |  1,466.471 μs |   226.9380 μs |  6,149.300 μs |      611872 B |
| TemporalDateTrunc                       |      6.320 μs |      9.223 μs |     2.3952 μs |      6.600 μs |             - |
| TemporalTimeZoneOffset                  |      3.850 μs |     11.774 μs |     3.0578 μs |      3.350 μs |             - |
| TemporalFromParts                       |      4.690 μs |      6.254 μs |     1.6242 μs |      5.250 μs |             - |
| TemporalEndOfMonth                      |      6.160 μs |      5.025 μs |     1.3050 μs |      6.000 μs |             - |
| TemporalDateDiffBig                     |      6.975 μs |      5.126 μs |     0.7932 μs |      7.300 μs |             - |
| SavepointCreate                         |     64.900 μs |    150.777 μs |    39.1563 μs |     55.600 μs |        2776 B |
| RollbackToSavepoint                     |  2,343.650 μs |    344.607 μs |    53.3283 μs |  2,363.600 μs |      189912 B |
| ReleaseSavepoint                        |    124.920 μs |    101.155 μs |    26.2697 μs |    119.600 μs |        4784 B |
| NestedSavepointFlow                     |  2,207.840 μs |    128.731 μs |    33.4310 μs |  2,213.900 μs |      215432 B |
| TransactionCommit                       |  2,217.360 μs |    520.426 μs |   135.1530 μs |  2,211.900 μs |      164336 B |
| TransactionRollback                     |  1,632.840 μs |    222.035 μs |    57.6617 μs |  1,637.400 μs |      164336 B |
| TransactionalUpdateDeleteCommit         |  2,411.430 μs |    428.360 μs |   111.2436 μs |  2,445.650 μs |      255808 B |
| ParameterTransactionCommit              |  4,431.380 μs |    673.649 μs |   174.9444 μs |  4,459.400 μs |      439496 B |
| ParameterTransactionRollback            |  2,630.500 μs |  1,319.119 μs |   342.5710 μs |  2,478.600 μs |      226424 B |
| TempTableRollback                       |  1,360.100 μs |    429.767 μs |   111.6090 μs |  1,358.000 μs |      147088 B |
