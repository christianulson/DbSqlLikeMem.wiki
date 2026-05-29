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
| Method                                  | Mean [μs]      | Error [μs]     | StdDev [μs]    | Median [μs]    | Allocated [B] |
|---------------------------------------- |---------------:|---------------:|---------------:|---------------:|--------------:|
| CteSimple                               |   1,493.840 μs |     455.889 μs |    118.3930 μs |   1,489.600 μs |        3808 B |
| SelectCteSimple                         |   2,266.920 μs |   2,002.209 μs |    519.9673 μs |   2,089.800 μs |        3808 B |
| WindowRowNumber                         |   1,765.060 μs |     824.703 μs |    214.1728 μs |   1,776.800 μs |        4712 B |
| WindowLag                               |   1,600.900 μs |     855.363 μs |    222.1351 μs |   1,649.800 μs |        4352 B |
| SelectExistsPredicate                   |   2,418.260 μs |     663.852 μs |    172.4002 μs |   2,473.100 μs |        5496 B |
| SelectNotExistsPredicate                |   1,396.325 μs |     754.415 μs |    116.7465 μs |   1,407.850 μs |        5632 B |
| SelectLeftJoinAntiJoin                  |   2,249.800 μs |     321.215 μs |     49.7084 μs |   2,245.050 μs |        5352 B |
| SelectCorrelatedCount                   |   1,690.760 μs |     438.457 μs |    113.8658 μs |   1,736.700 μs |        6536 B |
| SelectScalarCaseMatrix                  |   2,729.990 μs |     434.941 μs |    112.9528 μs |   2,801.850 μs |       32616 B |
| GroupByHaving                           |   2,304.725 μs |     974.550 μs |    150.8127 μs |   2,308.400 μs |        5328 B |
| SelectGroupByHaving                     |   2,084.475 μs |   2,232.811 μs |    345.5300 μs |   1,981.350 μs |        5328 B |
| UnionAllProjection                      |   1,837.370 μs |     947.027 μs |    245.9398 μs |   1,788.350 μs |        5064 B |
| SelectUnionAllProjection                |   1,967.660 μs |     732.186 μs |    190.1465 μs |   1,903.700 μs |        5064 B |
| UnionDistinctProjection                 |   2,147.980 μs |     690.662 μs |    179.3628 μs |   2,134.800 μs |        5184 B |
| SelectUnionDistinctProjection           |   1,692.700 μs |     863.027 μs |    133.5545 μs |   1,666.400 μs |        5184 B |
| DistinctProjection                      |   2,270.320 μs |   1,289.821 μs |    334.9623 μs |   2,225.400 μs |        3952 B |
| SelectDistinctProjection                |   2,111.540 μs |   1,236.378 μs |    321.0834 μs |   2,319.400 μs |        3952 B |
| MultiJoinAggregate                      |   1,478.300 μs |     781.658 μs |    202.9941 μs |   1,480.000 μs |        6952 B |
| SelectMultiJoinAggregate                |   2,393.900 μs |   2,089.779 μs |    323.3957 μs |   2,508.750 μs |        6952 B |
| SelectScalarSubquery                    |   2,094.940 μs |   1,496.692 μs |    388.6861 μs |   1,878.200 μs |        3864 B |
| SelectInSubquery                        |   1,744.000 μs |     913.895 μs |    141.4262 μs |   1,747.800 μs |        5376 B |
| SelectNotInSubquery                     |   1,978.625 μs |     740.019 μs |    114.5188 μs |   2,028.150 μs |        5232 B |
| SelectBetweenLikeOrderByMatrix          |   1,758.350 μs |     466.068 μs |     72.1246 μs |   1,781.600 μs |       11264 B |
| CrossApplyProjection                    |   2,193.720 μs |     563.226 μs |    146.2681 μs |   2,206.400 μs |        7408 B |
| SelectCrossApplyProjection              |   2,757.760 μs |     914.445 μs |    237.4784 μs |   2,652.300 μs |        7408 B |
| OuterApplyProjection                    |   2,017.980 μs |     730.907 μs |    189.8143 μs |   2,054.600 μs |        6344 B |
| SelectOuterApplyProjection              |   1,545.825 μs |   1,049.686 μs |    162.4401 μs |   1,599.650 μs |        6344 B |
| PagedNameProjection                     |   2,306.230 μs |   1,253.084 μs |    325.4221 μs |   2,282.550 μs |       11928 B |
| SelectPagedNameProjection               |   1,791.950 μs |     742.738 μs |    114.9395 μs |   1,781.450 μs |       11928 B |
| ParseSimpleSelect                       |      13.650 μs |      13.804 μs |      2.1362 μs |      14.250 μs |         360 B |
| ParseComplexJoin                        |      16.440 μs |      21.194 μs |      5.5039 μs |      17.700 μs |        2184 B |
| ParseInsertReturning                    |      11.020 μs |       9.199 μs |      2.3889 μs |      11.500 μs |        1040 B |
| ParseOnConflictDoUpdate                 |      11.200 μs |      19.322 μs |      5.0180 μs |       9.600 μs |        1616 B |
| ParseAutoDialectTopLimitFetch           |       9.800 μs |      18.004 μs |      4.6755 μs |       6.800 μs |         648 B |
| PivotCount                              |   2,241.760 μs |     956.341 μs |    248.3587 μs |   2,220.500 μs |        3352 B |
| SelectPivotCount                        |   1,431.150 μs |     915.337 μs |    237.7102 μs |   1,282.450 μs |        3352 B |
| ReturningInsert                         |  62,280.790 μs |   9,757.756 μs |  2,534.0582 μs |  62,190.350 μs |       15648 B |
| BatchReturningInsert                    |  68,083.960 μs |  21,794.052 μs |  5,659.8462 μs |  68,044.300 μs |       15648 B |
| ReturningUpdate                         |  61,868.500 μs |  22,162.003 μs |  5,755.4018 μs |  64,551.300 μs |       22216 B |
| MergeBasic                              |  67,131.040 μs |  42,153.265 μs | 10,947.0690 μs |  74,149.900 μs |       22248 B |
| RelationalComposite                     |  25,552.700 μs |   4,057.950 μs |    627.9722 μs |  25,786.300 μs |      107968 B |
| SelectRelationalComposite               |  39,050.370 μs |  18,914.494 μs |  4,912.0341 μs |  40,553.050 μs |      107968 B |
| SelectApplyProjection                   |   3,825.340 μs |   1,743.510 μs |    452.7841 μs |   3,815.500 μs |       13144 B |
| SelectWindowFunctions                   |   4,960.580 μs |   1,066.963 μs |    277.0869 μs |   4,882.400 μs |       12328 B |
| SelectScalarSubqueryCaseMatrix          |   1,894.350 μs |   1,092.443 μs |    283.7040 μs |   1,897.550 μs |       32616 B |
| SelectRangeAndPivot                     | 110,337.420 μs |  30,040.431 μs |  7,801.4046 μs | 111,870.900 μs |       60792 B |
| InListPredicate                         |   2,383.400 μs |     588.428 μs |    152.8129 μs |   2,417.700 μs |        4688 B |
| BetweenPredicate                        |   1,304.300 μs |     537.544 μs |     83.1855 μs |   1,306.850 μs |        4776 B |
| LikePredicate                           |   1,708.725 μs |     190.278 μs |     29.4457 μs |   1,717.900 μs |        4536 B |
| NotLikePredicate                        |   1,851.240 μs |     562.617 μs |    146.1098 μs |   1,836.300 μs |        5008 B |
| NotEqualPredicate                       |   2,416.110 μs |     814.278 μs |    211.4653 μs |   2,402.150 μs |        5000 B |
| EqualPredicate                          |   1,926.940 μs |   1,049.081 μs |    272.4431 μs |   1,774.000 μs |        4528 B |
| GreaterThanPredicate                    |   2,028.520 μs |     879.199 μs |    228.3251 μs |   1,978.700 μs |        4592 B |
| LessThanPredicate                       |   2,353.460 μs |     440.680 μs |    114.4433 μs |   2,372.800 μs |        4592 B |
| GreaterThanOrEqualPredicate             |   1,481.300 μs |     931.738 μs |    144.1875 μs |   1,445.600 μs |        4752 B |
| LessThanOrEqualPredicate                |   2,293.790 μs |   3,327.826 μs |    864.2258 μs |   1,833.350 μs |        4752 B |
| NotInSubqueryNull                       |   1,915.980 μs |     840.508 μs |    218.2773 μs |   1,934.900 μs |        5160 B |
| SelectInListPredicate                   |   1,475.825 μs |   1,539.416 μs |    238.2264 μs |   1,414.600 μs |        4688 B |
| SelectBetweenPredicate                  |   1,441.800 μs |     281.753 μs |     43.6016 μs |   1,453.400 μs |        4776 B |
| SelectLikePredicate                     |   2,181.675 μs |     970.004 μs |    150.1092 μs |   2,189.400 μs |        4536 B |
| SelectNotLikePredicate                  |   1,654.625 μs |     416.277 μs |     64.4193 μs |   1,655.300 μs |        5008 B |
| SelectNotEqualPredicate                 |   2,089.150 μs |     676.303 μs |    104.6586 μs |   2,127.550 μs |        5000 B |
| SelectEqualPredicate                    |   1,326.625 μs |     567.143 μs |     87.7660 μs |   1,347.500 μs |        4528 B |
| SelectGreaterThanPredicate              |   1,836.350 μs |   1,114.418 μs |    172.4575 μs |   1,814.150 μs |        4592 B |
| SelectLessThanPredicate                 |   2,157.225 μs |     762.651 μs |    118.0211 μs |   2,189.450 μs |        4592 B |
| SelectGreaterThanOrEqualPredicate       |   1,472.900 μs |     594.541 μs |    154.4005 μs |   1,549.800 μs |        4752 B |
| SelectLessThanOrEqualPredicate          |   1,876.340 μs |     758.208 μs |    196.9042 μs |   1,830.400 μs |        4752 B |
| SelectNotInSubqueryNull                 |   2,345.250 μs |     449.340 μs |    116.6922 μs |   2,361.350 μs |        5160 B |
| SelectBetweenLikeOrderBy                |     988.200 μs |      83.906 μs |     12.9846 μs |     984.600 μs |       11264 B |
| CteMaterializedHint                     |       3.140 μs |      10.968 μs |      2.8483 μs |       1.400 μs |             - |
| SelectCteMaterializedHint               |       4.890 μs |       8.750 μs |      2.2722 μs |       5.550 μs |             - |
| DistinctOnProjection                    |       7.140 μs |      15.390 μs |      3.9966 μs |       5.300 μs |             - |
| SelectDistinctOnProjection              |       8.025 μs |       4.611 μs |      0.7136 μs |       7.900 μs |             - |
| OrderByNameMatrix                       |   1,443.725 μs |     741.559 μs |    114.7570 μs |   1,481.350 μs |       14520 B |
| SelectOrderByName                       |   1,652.600 μs |   1,200.344 μs |    311.7256 μs |   1,510.700 μs |       14520 B |
| SelectOrderByNameMatrix                 |   1,384.320 μs |     313.247 μs |     81.3493 μs |   1,373.100 μs |       14520 B |
| OrderByOrdinalMatrix                    |   2,014.280 μs |     828.004 μs |    215.0299 μs |   1,959.400 μs |       18744 B |
| SelectOrderByOrdinal                    |   2,172.580 μs |   1,848.260 μs |    479.9873 μs |   1,898.500 μs |       18744 B |
| SelectOrderByOrdinalMatrix              |   1,204.620 μs |     414.763 μs |    107.7126 μs |   1,173.700 μs |       18744 B |
| OrderByNameDescendingMatrix             |   1,646.980 μs |     996.869 μs |    258.8837 μs |   1,638.600 μs |       14528 B |
| SelectOrderByNameDescending             |   1,975.220 μs |   1,160.427 μs |    301.3591 μs |   1,992.800 μs |       14528 B |
| SelectOrderByNameDescendingMatrix       |   1,363.975 μs |     502.670 μs |     77.7887 μs |   1,348.650 μs |       14528 B |
| NamePaginationMatrix                    |   2,229.760 μs |   1,029.282 μs |    267.3013 μs |   2,270.100 μs |       15248 B |
| SelectNamePaginationMatrix              |   2,280.675 μs |   1,346.814 μs |    208.4210 μs |   2,250.250 μs |       15248 B |
| GroupByNameInitialMatrix                |   1,750.270 μs |     172.829 μs |     44.8832 μs |   1,741.250 μs |       53552 B |
| SelectGroupByNameInitialMatrix          |   1,889.420 μs |     620.202 μs |    161.0645 μs |   1,963.900 μs |       53552 B |
| GroupByNameHavingMatrix                 |   2,129.840 μs |   1,012.010 μs |    262.8158 μs |   1,971.400 μs |       13992 B |
| SelectGroupByNameHaving                 |   2,020.300 μs |     963.063 μs |    250.1044 μs |   2,114.200 μs |       13992 B |
| SelectGroupByNameHavingMatrix           |   1,671.180 μs |     279.660 μs |     72.6269 μs |   1,684.900 μs |       13992 B |
| GroupByOrdinalMatrix                    |   1,652.875 μs |     549.879 μs |     85.0944 μs |   1,649.650 μs |       18872 B |
| SelectGroupByOrdinal                    |   2,170.410 μs |     676.989 μs |    175.8119 μs |   2,151.150 μs |       18872 B |
| SelectGroupByOrdinalMatrix              |   2,327.680 μs |   1,073.186 μs |    278.7030 μs |   2,342.800 μs |       18872 B |
| DistinctOrderByOrdinalMatrix            |   2,480.040 μs |   2,444.353 μs |    634.7907 μs |   2,144.500 μs |       17928 B |
| SelectDistinctOrderByOrdinal            |   1,597.740 μs |     184.980 μs |     48.0388 μs |   1,576.800 μs |       17928 B |
| SelectDistinctOrderByOrdinalMatrix      |   1,023.650 μs |     510.264 μs |     78.9639 μs |   1,044.250 μs |       17928 B |
| DistinctLikeOrderByOrdinalMatrix        |   1,729.100 μs |   1,225.199 μs |    318.1803 μs |   1,588.200 μs |       14640 B |
| SelectDistinctLikeOrderByOrdinal        |   1,988.850 μs |   1,259.072 μs |    194.8428 μs |   1,992.350 μs |       14640 B |
| SelectDistinctLikeOrderByOrdinalMatrix  |   2,013.400 μs |     867.501 μs |    225.2871 μs |   2,099.100 μs |       14640 B |
| JoinTypedExpressionMatrix               |   2,554.525 μs |   1,619.903 μs |    250.6818 μs |   2,575.850 μs |       49144 B |
| JoinNullAggregateMatrix                 |   2,405.040 μs |   1,479.765 μs |    384.2902 μs |   2,307.000 μs |       53632 B |
| JoinCastNullMatrix                      |   2,297.080 μs |     869.523 μs |    225.8124 μs |   2,385.800 μs |       59488 B |
| JoinCastTextComparisonMatrix            |   2,649.425 μs |   1,523.973 μs |    235.8366 μs |   2,650.650 μs |       59928 B |
| JoinHavingCastMatrix                    |   2,807.860 μs |   1,173.319 μs |    304.7072 μs |   2,864.400 μs |       26424 B |
| JoinLengthNumericMatrix                 |   2,617.310 μs |   1,098.801 μs |    285.3551 μs |   2,728.950 μs |       66896 B |
| JoinTextCaseLengthMatrix                |   2,353.920 μs |     744.751 μs |    193.4094 μs |   2,298.800 μs |       70176 B |
| JoinDistinctCaseMatrix                  |   1,617.775 μs |     439.254 μs |     67.9750 μs |   1,634.550 μs |       33056 B |
| JoinDistinctHavingMatrix                |   2,249.500 μs |     611.816 μs |    158.8865 μs |   2,225.400 μs |       27096 B |
| SelectJoinTypedExpressionMatrix         |   2,399.000 μs |   1,034.781 μs |    268.7293 μs |   2,315.500 μs |       49144 B |
| SelectJoinNullAggregateMatrix           |   2,499.875 μs |     856.400 μs |    132.5288 μs |   2,526.950 μs |       53632 B |
| SelectJoinCastNullMatrix                |   2,144.080 μs |   1,034.886 μs |    268.7566 μs |   2,320.800 μs |       59488 B |
| SelectJoinCastTextComparisonMatrix      |   2,117.660 μs |     595.503 μs |    154.6503 μs |   2,099.000 μs |       59928 B |
| SelectJoinHavingCastMatrix              |   2,178.940 μs |     740.058 μs |    192.1906 μs |   2,178.700 μs |       26424 B |
| SelectJoinLengthNumericMatrix           |   2,568.310 μs |   1,069.309 μs |    277.6961 μs |   2,528.250 μs |       66896 B |
| SelectJoinTextCaseLengthMatrix          |   2,123.350 μs |   1,019.085 μs |    157.7045 μs |   2,154.950 μs |       70176 B |
| SelectJoinDistinctCaseMatrix            |   1,891.240 μs |     800.928 μs |    207.9984 μs |   1,871.700 μs |       33056 B |
| SelectJoinDistinctHavingMatrix          |   2,088.020 μs |   1,124.621 μs |    292.0606 μs |   2,017.800 μs |       27096 B |
| SelectJoinTemporalMatrix                |   2,406.540 μs |   1,116.290 μs |    289.8971 μs |   2,428.500 μs |       39104 B |
| SelectJoinWindowMatrix                  |   2,805.940 μs |   1,199.232 μs |    311.4367 μs |   2,814.300 μs |       28984 B |
| SelectJoinWindowTemporalMatrix          |   1,472.380 μs |     557.607 μs |    144.8088 μs |   1,447.800 μs |       42720 B |
| SelectJoinWindowAggregateTemporalMatrix |   3,457.240 μs |   3,011.347 μs |    782.0371 μs |   3,117.900 μs |       50744 B |
| StringSplitProjection                   |       5.600 μs |       9.711 μs |      2.5219 μs |       6.500 μs |             - |
| SelectStringSplitFunction               |       3.420 μs |      11.261 μs |      2.9244 μs |       1.600 μs |             - |
| ForJsonPathProjection                   |       5.780 μs |       9.682 μs |      2.5144 μs |       5.800 μs |             - |
| SelectForJsonPath                       |       6.940 μs |      10.981 μs |      2.8518 μs |       7.100 μs |             - |
| JoinWindowTemporalMatrix                |   2,775.230 μs |     642.939 μs |    166.9691 μs |   2,724.650 μs |       42720 B |
| JoinTemporalMatrix                      |   3,539.010 μs |   5,324.173 μs |  1,382.6707 μs |   2,838.450 μs |       39104 B |
| JoinWindowMatrix                        |   1,513.500 μs |     591.365 μs |    153.5756 μs |   1,547.000 μs |       28984 B |
| JoinWindowAggregateTemporalMatrix       |   2,763.360 μs |     776.120 μs |    201.5559 μs |   2,683.100 μs |       50744 B |
| ApplyTemporalComposite                  |   5,853.360 μs |   2,350.609 μs |    610.4458 μs |   5,968.200 μs |       51888 B |
| SelectApplyTemporalComposite            |   5,925.120 μs |     628.370 μs |    163.1857 μs |   5,929.700 μs |       51888 B |
| ApplyWindowTemporalComposite            |   7,382.700 μs |   2,332.826 μs |    361.0074 μs |   7,296.550 μs |       81800 B |
| SelectApplyWindowTemporalComposite      |   6,980.640 μs |   1,786.671 μs |    463.9929 μs |   6,857.300 μs |       81800 B |
| PartitionPruningSelect                  |   1,949.980 μs |   1,310.060 μs |    340.2185 μs |   1,736.700 μs |        4864 B |
| SelectPartitionPruning                  |   1,098.925 μs |     502.298 μs |     77.7311 μs |   1,103.050 μs |        4864 B |
| WindowLead                              |   1,698.000 μs |   1,495.979 μs |    388.5011 μs |   1,475.000 μs |        4368 B |
| WindowRankDenseRank                     |     194.000 μs |     153.497 μs |     23.7539 μs |     196.550 μs |        8296 B |
| WindowFirstLastValue                    |     316.860 μs |     393.065 μs |    102.0778 μs |     276.800 μs |        4448 B |
| WindowNtile                             |     198.580 μs |     154.027 μs |     40.0002 μs |     199.600 μs |        3200 B |
| WindowPercentRankCumeDist               |     250.080 μs |     203.816 μs |     52.9303 μs |     269.600 μs |        4328 B |
| WindowNthValue                          |     177.500 μs |     117.327 μs |     18.1565 μs |     179.500 μs |        3712 B |
| SelectWindowRankDenseRank               |     146.540 μs |     151.712 μs |     39.3990 μs |     129.500 μs |        8440 B |
| SelectWindowFirstLastValue              |     257.250 μs |     180.069 μs |     46.7634 μs |     235.350 μs |        4448 B |
| SelectWindowNtile                       |     242.750 μs |      84.499 μs |     13.0763 μs |     243.850 μs |        3200 B |
| SelectWindowPercentRankCumeDist         |     211.160 μs |     109.017 μs |     28.3113 μs |     213.900 μs |        4328 B |
| SelectWindowNthValue                    |     311.020 μs |     351.278 μs |     91.2259 μs |     294.400 μs |        3712 B |
| InsertBatch10                           | 106,669.270 μs |  37,213.795 μs |  9,664.3045 μs | 106,198.250 μs |       41376 B |
| BatchInsert10                           |  66,135.650 μs |  16,496.997 μs |  2,552.9285 μs |  67,186.150 μs |       22000 B |
| BatchInsert100                          |  72,933.700 μs |   9,913.234 μs |  1,534.0840 μs |  73,322.350 μs |       93800 B |
| BatchMixedReadWrite                     |  66,139.600 μs |   4,340.745 μs |    671.7350 μs |  66,008.100 μs |       22280 B |
| BatchScalar                             |  72,764.540 μs |  12,647.032 μs |  3,284.3942 μs |  72,375.800 μs |       22568 B |
| BatchNonQuery                           |  69,148.150 μs |  10,927.932 μs |  1,691.1095 μs |  69,109.250 μs |       24672 B |
| BatchReaderMultiResult                  |  72,634.910 μs |  23,098.066 μs |  5,998.4943 μs |  70,356.950 μs |       21864 B |
| BatchTransactionControl                 |  68,940.720 μs |  11,583.751 μs |  3,008.2634 μs |  67,484.400 μs |       17432 B |
| ParseMultiStatementBatch                |      12.280 μs |      25.554 μs |      6.6364 μs |       8.700 μs |        2488 B |
| RowCountInBatch                         |  64,249.320 μs |   3,819.829 μs |    991.9974 μs |  63,914.200 μs |       19432 B |
| BatchRowCountInBatch                    |  66,075.200 μs |   7,690.313 μs |  1,190.0845 μs |  66,015.300 μs |       19432 B |
| RowCountAfterInsert                     |  58,806.060 μs |  14,384.632 μs |  3,735.6434 μs |  58,218.900 μs |       14424 B |
| RowCountAfterUpdate                     |  74,121.800 μs |  28,671.459 μs |  4,436.9399 μs |  76,007.700 μs |       19800 B |
| RowCountAfterSelect                     |   1,347.525 μs |   1,278.578 μs |    197.8613 μs |   1,331.100 μs |        3552 B |
| ConnectionOpen                          |   5,773.000 μs |     251.955 μs |     38.9903 μs |   5,764.500 μs |       29608 B |
| CreateSchema                            |  53,555.525 μs |  21,137.535 μs |  3,271.0570 μs |  54,806.950 μs |        8664 B |
| CreateTable                             |  54,739.500 μs |  11,196.031 μs |  2,907.5736 μs |  55,401.100 μs |        8664 B |
| InsertSingle                            |  63,607.640 μs |  14,170.732 μs |  3,680.0941 μs |  62,565.500 μs |       17544 B |
| InsertCustomStartId                     |  72,295.725 μs |  32,349.703 μs |  5,006.1523 μs |  72,681.850 μs |       24520 B |
| InsertDefaultColumns                    |  65,144.640 μs |  12,539.161 μs |  3,256.3803 μs |  63,745.800 μs |       31592 B |
| InsertNullableColumns                   |  54,963.075 μs |   5,724.359 μs |    885.8509 μs |  55,104.950 μs |       27960 B |
| InsertNotNullWithoutDefault             |  54,019.640 μs |   8,465.742 μs |  2,198.5263 μs |  54,701.000 μs |       28608 B |
| CheckConstraintsValidInsert             |  63,267.170 μs |   9,226.184 μs |  2,396.0107 μs |  62,788.950 μs |       28328 B |
| CheckConstraintsInvalidInsert           |  63,779.020 μs |  21,022.616 μs |  5,459.5066 μs |  60,881.900 μs |       39080 B |
| CheckConstraintsInvalidUpdate           |  59,395.225 μs |  14,800.317 μs |  2,290.3654 μs |  59,876.400 μs |       45440 B |
| InsertBatch100                          | 521,415.220 μs | 217,737.302 μs | 56,545.6861 μs | 526,020.700 μs |      278688 B |
| InsertBatch100Parallel                  | 236,507.660 μs |  48,376.028 μs | 12,563.1008 μs | 237,254.100 μs |     3654648 B |
| SelectByPk                              |   2,921.740 μs |   1,403.332 μs |    364.4409 μs |   3,041.500 μs |        4352 B |
| SelectJoin                              |   1,699.240 μs |     555.097 μs |    144.1568 μs |   1,737.300 μs |        3968 B |
| SelectJoinCount                         |   1,670.860 μs |   1,006.555 μs |    261.3991 μs |   1,556.100 μs |        3968 B |
| AllRowsCount                            |  14,297.750 μs |   7,449.181 μs |  1,152.7690 μs |  14,857.600 μs |        8896 B |
| SelectAllRowsCount                      |   9,758.400 μs |   6,136.936 μs |    949.6976 μs |   9,294.350 μs |        8896 B |
| AllRowsSnapshot                         |  11,465.140 μs |   3,457.480 μs |    897.8965 μs |  11,582.800 μs |        9256 B |
| SelectAllRowsSnapshot                   |  11,731.175 μs |   1,660.914 μs |    257.0283 μs |  11,727.900 μs |        9256 B |
| UpdateByPk                              |  71,928.000 μs |  10,533.171 μs |  2,735.4309 μs |  70,902.500 μs |       22216 B |
| UpdateDeleteRoundTrip                   |  79,632.180 μs |  17,750.666 μs |  4,609.7916 μs |  81,732.700 μs |       27128 B |
| ParameterUpdateDeleteRoundTrip          |  73,648.700 μs |  13,169.005 μs |  3,419.9489 μs |  72,613.000 μs |       27128 B |
| DeleteByPk                              |  79,918.160 μs |  10,235.362 μs |  2,658.0911 μs |  80,811.900 μs |       22624 B |
| ParameterProjection                     |  58,241.430 μs |  24,914.598 μs |  6,470.2419 μs |  55,009.350 μs |       36944 B |
| ParameterInsertSingle                   |  64,864.880 μs |  19,686.078 μs |  5,112.4119 μs |  62,321.600 μs |       26264 B |
| ParameterInsertRoundTrip                |  78,102.950 μs |  18,540.105 μs |  4,814.8064 μs |  75,631.250 μs |      108864 B |
| ParameterInsertNullRoundTrip            |  63,409.340 μs |  11,503.805 μs |  2,987.5017 μs |  64,982.600 μs |       46240 B |
| ParameterSelectByNameMatrix             |   1,853.050 μs |     625.567 μs |     96.8072 μs |   1,845.950 μs |        9128 B |
| ParameterSelectByIdMatrix               |   2,078.960 μs |   1,000.814 μs |    259.9081 μs |   2,101.300 μs |        9120 B |
| ParameterRoundTripMatrix                |  62,641.750 μs |  16,334.222 μs |  2,527.7389 μs |  62,270.100 μs |       45728 B |
| ParameterTypeMatrix                     |  62,056.620 μs |   7,063.430 μs |  1,834.3503 μs |  62,256.100 μs |       66264 B |
| ParameterDateCurrencyMatrix             |  57,557.340 μs |   9,036.596 μs |  2,346.7753 μs |  58,038.500 μs |       27032 B |
| SelectParameterByName                   |   1,745.220 μs |     541.878 μs |    140.7240 μs |   1,772.600 μs |        9128 B |
| SelectParameterById                     |   1,974.300 μs |     589.435 μs |    153.0744 μs |   2,014.900 μs |        9120 B |
| SelectParameterRoundTripMatrix          |  65,605.350 μs |   7,615.500 μs |  1,178.5070 μs |  65,993.550 μs |       45728 B |
| SelectParameterTypeMatrix               |  65,487.330 μs |  32,195.394 μs |  8,361.0416 μs |  61,181.050 μs |       66264 B |
| SelectParameterDateCurrencyMatrix       |  71,638.475 μs |  25,507.719 μs |  3,947.3477 μs |  72,012.050 μs |       27032 B |
| TypedFieldStorageMatrix                 |  91,526.450 μs |   8,964.504 μs |  1,387.2669 μs |  91,322.650 μs |      214512 B |
| TypedFieldFunctionMatrix                |  68,495.975 μs |  21,841.759 μs |  3,380.0364 μs |  69,544.600 μs |       91608 B |
| TypedFieldCalculationMatrix             |  90,619.070 μs |  50,314.239 μs | 13,066.4482 μs |  91,833.950 μs |       85168 B |
| TypedFieldAndFunctionBlend              | 100,165.880 μs |  45,628.695 μs | 11,849.6273 μs |  94,716.700 μs |       51392 B |
| TypedFieldCompoundPredicateMatrix       |  84,027.620 μs |  20,408.113 μs |  5,299.9223 μs |  84,971.600 μs |       22928 B |
| TypedFieldCastCalculationMatrix         |  85,168.275 μs |  62,495.747 μs |  9,671.2859 μs |  84,656.100 μs |       94408 B |
| CastCalculationMatrix                   |  72,253.200 μs |   7,324.310 μs |  1,902.1000 μs |  72,130.400 μs |       94408 B |
| TypedFieldNullComparisonMatrix          |  88,459.010 μs |  32,106.553 μs |  8,337.9699 μs |  85,120.350 μs |       75256 B |
| NullComparisonMatrix                    |  66,750.600 μs |  17,967.647 μs |  2,780.5133 μs |  67,129.200 μs |       75256 B |
| TypedFieldTextLengthMatrix              |  84,253.340 μs |  24,384.442 μs |  6,332.5622 μs |  83,137.500 μs |       82336 B |
| TextLengthMatrix                        |  73,704.780 μs |  31,440.691 μs |  8,165.0477 μs |  68,569.300 μs |       82336 B |
| TypedFieldTextCaseMatrix                |  83,538.160 μs |   5,322.088 μs |  1,382.1294 μs |  83,374.300 μs |       99616 B |
| TextCaseMatrix                          |  77,998.560 μs |  13,325.874 μs |  3,460.6871 μs |  77,573.000 μs |       99616 B |
| TypedFieldPredicateMatrix               |  68,095.025 μs |  12,884.676 μs |  1,993.9178 μs |  68,326.800 μs |       63544 B |
| StoredProcedureCall                     |       6.160 μs |       5.670 μs |      1.4724 μs |       6.700 μs |             - |
| SequenceNextValue                       |  67,555.170 μs |  19,606.397 μs |  5,091.7192 μs |  66,711.250 μs |       12736 B |
| SequenceNextValues                      |  63,868.800 μs |  15,200.276 μs |  2,352.2596 μs |  64,547.400 μs |       12736 B |
| SequenceCurrentValue                    |  70,166.780 μs |  17,229.222 μs |  4,474.3743 μs |  67,665.700 μs |       18216 B |
| SequenceInsertRoundTrip                 |     719.540 μs |     173.160 μs |     44.9691 μs |     715.600 μs |       21856 B |
| SequenceInsertExpression                |     675.520 μs |     253.761 μs |     65.9009 μs |     660.500 μs |       21856 B |
| SequenceSelectProjection                |  59,203.725 μs |  10,352.803 μs |  1,602.1078 μs |  59,868.250 μs |       10240 B |
| SequenceExpressionFilter                | 124,566.390 μs |  14,644.951 μs |  3,803.2473 μs | 123,819.050 μs |       24240 B |
| SequenceCaseWhereMatrix                 |  56,501.040 μs |  12,158.597 μs |  3,157.5491 μs |  55,625.700 μs |       19808 B |
| SequenceTemporalMatrix                  |  65,462.170 μs |  21,222.736 μs |  5,511.4772 μs |  62,494.450 μs |       17840 B |
| SequenceJoinAggregate                   |     334.450 μs |     366.041 μs |     56.6452 μs |     358.700 μs |       19400 B |
| ExecutionPlan                           |   1,568.375 μs |     719.952 μs |    111.4134 μs |   1,581.400 μs |        3600 B |
| ExecutionPlanSelect                     |   1,376.800 μs |     640.782 μs |     99.1617 μs |   1,363.800 μs |        3600 B |
| ExecutionPlanJoin                       |   2,195.250 μs |     777.074 μs |    120.2531 μs |   2,193.450 μs |        3960 B |
| ExecutionPlanDml                        |   6,141.560 μs |   4,964.203 μs |  1,289.1877 μs |   6,193.700 μs |        3696 B |
| DebugTraceSelect                        |   1,920.020 μs |     680.803 μs |    176.8025 μs |   1,949.900 μs |        4504 B |
| DebugTraceBatch                         |  18,040.430 μs |   5,631.421 μs |  1,462.4622 μs |  17,296.550 μs |       11576 B |
| DebugTraceJson                          |      50.500 μs |     119.028 μs |     30.9111 μs |      39.300 μs |       17376 B |
| LastExecutionPlansHistory               |   2,735.800 μs |   1,170.222 μs |    181.0932 μs |   2,760.600 μs |        6272 B |
| ParseStringAggregateWithinGroup         |      17.060 μs |      17.120 μs |      4.4461 μs |      18.200 μs |        1144 B |
| Upsert                                  |  67,084.100 μs |   8,745.564 μs |  2,271.1953 μs |  66,037.000 μs |       22248 B |
| MergeInsertThenUpdate                   |       6.275 μs |       4.760 μs |      0.7365 μs |       6.550 μs |             - |
| UpsertInsertThenUpdate                  |  69,110.000 μs |  13,392.611 μs |  3,478.0185 μs |  70,133.900 μs |       24816 B |
| StringAggregate                         |   1,359.400 μs |     416.941 μs |     64.5221 μs |   1,343.500 μs |        3256 B |
| DateScalar                              |   1,939.440 μs |   1,248.427 μs |    324.2126 μs |   1,796.500 μs |        2872 B |
| ScalarTemporalMatrix                    |   6,430.080 μs |     542.173 μs |    140.8006 μs |   6,458.900 μs |       14392 B |
| MathFunctions                           |  14,332.150 μs |   8,940.673 μs |  2,321.8644 μs |  15,890.950 μs |       30416 B |
| MathLogBaseFunction                     |   1,867.325 μs |   1,698.100 μs |    262.7828 μs |   1,817.350 μs |        3496 B |
| MathLog2Function                        |   1,795.000 μs |     774.643 μs |    119.8769 μs |   1,775.350 μs |        2848 B |
| MathPiFunction                          |   1,796.600 μs |   1,391.629 μs |    361.4015 μs |   1,628.800 μs |        2912 B |
| MathRandFunction                        |   1,639.110 μs |   1,896.906 μs |    492.6204 μs |   1,388.950 μs |        2944 B |
| MathRemainderFunction                   |       1.775 μs |       4.550 μs |      0.7042 μs |       1.550 μs |             - |
| MathTruncFunction                       |       5.150 μs |       7.526 μs |      1.9545 μs |       6.150 μs |             - |
| MathCotFunction                         |   1,904.720 μs |   1,816.516 μs |    471.7435 μs |   1,832.500 μs |        2936 B |
| MySqlUtilityMathFunctions               |  10,076.310 μs |     873.584 μs |    226.8671 μs |  10,139.650 μs |       16848 B |
| GreatestLeastModFunctions               |       5.850 μs |       2.569 μs |      0.6671 μs |       5.850 μs |             - |
| Db2AliasMathFunctions                   |       5.175 μs |       9.022 μs |      1.3961 μs |       5.800 μs |             - |
| FirebirdAliasMathFunctions              |       5.320 μs |       9.036 μs |      2.3467 μs |       6.400 μs |             - |
| MathTranscendentalFunctions             |  10,471.400 μs |   1,602.214 μs |    247.9444 μs |  10,564.250 μs |       20432 B |
| SqlServerMetadataFunctions              |     302.450 μs |     193.504 μs |     29.9450 μs |     305.600 μs |       25184 B |
| ScopeIdentity                           |     305.050 μs |      82.590 μs |     12.7808 μs |     307.350 μs |       24760 B |
| SqlServerSystemFunctions                |     295.800 μs |     104.456 μs |     16.1647 μs |     293.600 μs |       25096 B |
| SqlServerSpecialFunctions               |     491.490 μs |     462.553 μs |    120.1234 μs |     462.950 μs |       24832 B |
| SqlServerContextFunctions               |     257.340 μs |     265.386 μs |     68.9199 μs |     256.600 μs |       24864 B |
| SqlServerTransactionStateFunctions      |     214.775 μs |     219.309 μs |     33.9383 μs |     228.750 μs |       24904 B |
| SqlServerSessionFunctions               |     336.000 μs |     278.547 μs |     72.3378 μs |     365.500 μs |       24928 B |
| StringBasicFunctions                    |     304.060 μs |     225.626 μs |     58.5944 μs |     325.300 μs |       24792 B |
| StringUtilityFunctions                  |     452.310 μs |     343.327 μs |     89.1610 μs |     420.450 μs |       24872 B |
| StringMetadataFunctions                 |     239.950 μs |     217.587 μs |     33.6718 μs |     253.850 μs |       24840 B |
| StringEscape                            |       1.225 μs |       3.226 μs |      0.4992 μs |       1.350 μs |             - |
| Translate                               |       4.370 μs |       9.199 μs |      2.3889 μs |       5.150 μs |             - |
| FormatMessage                           |       4.170 μs |      10.017 μs |      2.6013 μs |       4.350 μs |             - |
| IsJson                                  |       5.410 μs |      11.129 μs |      2.8902 μs |       6.150 μs |             - |
| Format                                  |       3.875 μs |      10.779 μs |      1.6681 μs |       4.550 μs |             - |
| ParseFamily                             |     214.720 μs |     135.758 μs |     35.2559 μs |     212.600 μs |       24736 B |
| Soundex                                 |     239.700 μs |     119.032 μs |     30.9121 μs |     236.700 μs |       24712 B |
| Compression                             |     288.900 μs |     330.706 μs |     85.8833 μs |     294.400 μs |       24752 B |
| ApproxCountDistinct                     |     541.160 μs |     601.096 μs |    156.1027 μs |     480.500 μs |       24816 B |
| PercentileAggregateFunctions            |       3.880 μs |       8.887 μs |      2.3080 μs |       4.800 μs |             - |
| SqlServerAggregateFunctions             |     154.650 μs |      94.676 μs |     14.6512 μs |     149.250 μs |       24944 B |
| StringAggregateOrdered                  |   1,772.550 μs |     753.282 μs |    195.6248 μs |   1,715.950 μs |        3344 B |
| StringAggregateDistinct                 |   1,632.500 μs |     701.653 μs |    108.5816 μs |   1,639.700 μs |        3408 B |
| StringAggregateCustomSeparator          |   1,567.870 μs |     761.568 μs |    197.7768 μs |   1,454.850 μs |        3344 B |
| StringAggregateLargeGroup               |   1,535.975 μs |     703.794 μs |    108.9129 μs |   1,512.700 μs |        3400 B |
| StringAggregateSummaryMatrix            |   4,482.900 μs |   1,575.947 μs |    409.2683 μs |   4,504.900 μs |       11384 B |
| StringAggregateGroupCaseMatrix          |   3,828.350 μs |   2,171.198 μs |    335.9953 μs |   3,889.150 μs |      507280 B |
| StringAggregationSummaryMatrix          |   5,816.560 μs |   2,705.652 μs |    702.6493 μs |   6,242.300 μs |       11384 B |
| StringAggregationGroupCaseMatrix        |   4,495.210 μs |   3,402.337 μs |    883.5761 μs |   4,311.750 μs |      507280 B |
| StringAggregationVariants               |  12,719.425 μs |   3,432.389 μs |    531.1660 μs |  12,835.800 μs |       15688 B |
| SequenceNextValue                       |  58,508.220 μs |  12,051.211 μs |  3,129.6613 μs |  57,683.300 μs |       12736 B |
| ParseJsonExtract                        |       5.575 μs |      14.663 μs |      2.2692 μs |       5.200 μs |         800 B |
| JsonInsertCast                          |   1,092.850 μs |     546.099 μs |     84.5093 μs |   1,103.950 μs |        3048 B |
| JsonInsertCastReturnsNull               |     954.775 μs |     666.616 μs |    103.1595 μs |     941.500 μs |        3048 B |
| JsonScalarRead                          |   1,567.575 μs |     417.584 μs |     64.6216 μs |   1,569.450 μs |        3056 B |
| JsonPathRead                            |   1,189.775 μs |     881.930 μs |    136.4796 μs |   1,171.550 μs |        3080 B |
| JsonMissingPathRead                     |   1,088.175 μs |     639.208 μs |     98.9182 μs |   1,075.050 μs |        3024 B |
| JsonMissingPathReturnsNull              |   1,775.625 μs |     824.908 μs |    127.6554 μs |   1,794.350 μs |        3024 B |
| JsonQueryRootFragment                   |       7.440 μs |       3.629 μs |      0.9423 μs |       7.800 μs |             - |
| JsonModifyReplace                       |       5.460 μs |       6.827 μs |      1.7729 μs |       6.200 μs |             - |
| JsonTypedFieldMatrix                    |  92,489.360 μs |  65,426.931 μs | 16,991.1662 μs |  86,306.300 μs |       90632 B |
| JsonEachFromArray                       |       6.920 μs |      14.524 μs |      3.7719 μs |       7.900 μs |             - |
| JsonEachFromObject                      |       5.220 μs |      11.675 μs |      3.0318 μs |       6.000 μs |             - |
| JsonTreeStructure                       |       5.480 μs |      16.697 μs |      4.3361 μs |       3.300 μs |             - |
| OpenJsonArray                           |       7.020 μs |       7.369 μs |      1.9136 μs |       6.600 μs |             - |
| CreateTableWithFK                       | 117,732.440 μs |   8,747.121 μs |  2,271.5996 μs | 117,811.800 μs |       18344 B |
| CreateTableWithFKInsert                 | 142,393.020 μs |  49,591.194 μs | 12,878.6756 μs | 141,197.500 μs |       18456 B |
| InsertInTableWithFK                     | 128,518.460 μs |  11,731.292 μs |  3,046.5793 μs | 129,514.200 μs |       18456 B |
| DropTable                               |  54,037.740 μs |   9,509.338 μs |  2,469.5450 μs |  53,543.600 μs |        8712 B |
| TempTableCreateAndUse                   |  23,218.740 μs |   2,206.710 μs |    573.0756 μs |  23,326.300 μs |       10992 B |
| TempTableCrossConnectionIsolation       |  12,477.850 μs |   7,119.408 μs |  1,101.7363 μs |  12,444.200 μs |       55648 B |
| ResetVolatileData                       |   9,785.500 μs |   2,887.581 μs |    749.8957 μs |   9,472.000 μs |       50288 B |
| ResetAllVolatileData                    |   9,142.120 μs |   7,037.522 μs |  1,827.6222 μs |   8,108.800 μs |       50288 B |
| ConnectionReopenAfterClose              |   9,914.380 μs |   1,864.099 μs |    484.1007 μs |  10,056.300 μs |       49288 B |
| FluentSchemaBuild                       |       8.680 μs |       8.625 μs |      2.2399 μs |       9.000 μs |         216 B |
| FluentSeed100                           |      27.880 μs |      33.572 μs |      8.7185 μs |      27.100 μs |        8576 B |
| FluentSeed1000                          |      92.675 μs |      42.950 μs |      6.6465 μs |      92.250 μs |       80576 B |
| FluentScenarioCompose                   |      23.650 μs |       7.128 μs |      1.1030 μs |      23.150 μs |        1856 B |
| SchemaSnapshotExport                    |      19.275 μs |      20.627 μs |      3.1920 μs |      19.650 μs |         192 B |
| SchemaSnapshotToJson                    |      34.450 μs |      80.589 μs |     12.4712 μs |      33.900 μs |       16696 B |
| SchemaSnapshotLoadJson                  |      30.275 μs |      59.570 μs |      9.2186 μs |      32.350 μs |        1032 B |
| SchemaSnapshotApply                     |      20.725 μs |      61.556 μs |      9.5259 μs |      24.150 μs |         192 B |
| SchemaSnapshotRoundTrip                 |      42.975 μs |      43.192 μs |      6.6840 μs |      40.050 μs |       17984 B |
| SchemaSnapshotCompare                   |      86.280 μs |     151.072 μs |     39.2330 μs |      78.500 μs |       21224 B |
| TemporalCurrentTimestamp                |   1,970.590 μs |   1,624.816 μs |    421.9595 μs |   1,713.150 μs |        2872 B |
| TemporalDateAdd                         |   1,930.700 μs |   2,269.522 μs |    589.3877 μs |   1,565.000 μs |        2904 B |
| TemporalNowWhere                        |   1,538.700 μs |     555.829 μs |    144.3470 μs |   1,586.400 μs |        3216 B |
| TemporalNowOrderBy                      |   1,595.300 μs |     648.231 μs |    168.3436 μs |   1,585.800 μs |        3280 B |
| TemporalFieldMatrix                     |  72,496.460 μs |  11,043.043 μs |  2,867.8432 μs |  73,644.700 μs |       79344 B |
| TemporalComparisonMatrix                |  73,281.660 μs |  17,756.037 μs |  4,611.1865 μs |  73,037.100 μs |       58864 B |
| TemporalArithmeticMatrix                |  82,054.680 μs |  24,985.763 μs |  6,488.7233 μs |  79,644.300 μs |       67120 B |
| TemporalDateTrunc                       |       3.540 μs |      12.179 μs |      3.1628 μs |       2.200 μs |             - |
| TemporalTimeZoneOffset                  |       4.060 μs |      10.614 μs |      2.7564 μs |       3.400 μs |             - |
| TemporalFromParts                       |       6.620 μs |      10.718 μs |      2.7833 μs |       7.400 μs |             - |
| TemporalEndOfMonth                      |       7.460 μs |       8.809 μs |      2.2876 μs |       7.500 μs |             - |
| TemporalDateDiffBig                     |       4.425 μs |       9.385 μs |      1.4523 μs |       4.350 μs |             - |
| SavepointCreate                         |   4,233.300 μs |   3,447.619 μs |    895.3356 μs |   3,959.300 μs |        1984 B |
| RollbackToSavepoint                     |  75,188.250 μs |  12,008.942 μs |  3,118.6840 μs |  76,064.950 μs |       18960 B |
| ReleaseSavepoint                        |   3,711.860 μs |   1,424.368 μs |    369.9038 μs |   3,743.500 μs |        2592 B |
| NestedSavepointFlow                     |  70,141.275 μs |   8,382.262 μs |  1,297.1644 μs |  70,037.350 μs |       20888 B |
| TransactionCommit                       |  81,496.820 μs |  24,216.143 μs |  6,288.8554 μs |  82,883.900 μs |       16976 B |
| TransactionRollback                     |  63,763.300 μs |  13,728.476 μs |  2,124.4969 μs |  63,017.550 μs |       16976 B |
| TransactionalUpdateDeleteCommit         |  69,780.325 μs |  10,144.698 μs |  1,569.9033 μs |  70,086.800 μs |       27576 B |
| ParameterTransactionCommit              |  68,395.780 μs |   5,902.638 μs |  1,532.8963 μs |  67,888.500 μs |      108760 B |
| ParameterTransactionRollback            |  68,708.340 μs |   3,885.115 μs |  1,008.9520 μs |  68,781.700 μs |       44368 B |
| TempTableRollback                       |   5,024.500 μs |   1,669.112 μs |    258.2969 μs |   5,151.050 μs |        9424 B |
