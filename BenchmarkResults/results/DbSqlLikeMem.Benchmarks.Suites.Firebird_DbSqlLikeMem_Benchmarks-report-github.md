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
| Method                                  | Mean [μs]      | Error [μs]    | StdDev [μs]   | Median [μs]    | Allocated [B] |
|---------------------------------------- |---------------:|--------------:|--------------:|---------------:|--------------:|
| CteSimple                               |    637.1300 μs |   362.1794 μs |    94.0568 μs |    637.8500 μs |       58832 B |
| SelectCteSimple                         |    711.9200 μs |   437.1588 μs |   113.5287 μs |    660.5000 μs |       58832 B |
| WindowRowNumber                         |    899.5800 μs |   536.1364 μs |   139.2329 μs |    845.0000 μs |       74904 B |
| WindowLag                               |    557.3000 μs |   379.0058 μs |    58.6516 μs |    555.9500 μs |       86576 B |
| SelectExistsPredicate                   |  1,097.9250 μs |   355.1910 μs |    54.9662 μs |  1,113.1000 μs |      159120 B |
| SelectNotExistsPredicate                |  1,241.3000 μs |   462.8669 μs |   120.2051 μs |  1,223.8000 μs |      151160 B |
| SelectLeftJoinAntiJoin                  |  1,120.4000 μs |   101.5780 μs |    15.7193 μs |  1,124.5500 μs |      218048 B |
| SelectCorrelatedCount                   |  1,633.6800 μs |   724.8061 μs |   188.2299 μs |  1,564.2000 μs |      221784 B |
| SelectScalarCaseMatrix                  |  2,608.2750 μs |   684.9000 μs |   105.9890 μs |  2,586.5000 μs |      426168 B |
| GroupByHaving                           |  1,424.5500 μs |   835.4228 μs |   129.2826 μs |  1,464.9000 μs |      217712 B |
| SelectGroupByHaving                     |  1,117.4600 μs |   593.2336 μs |   154.0609 μs |  1,141.5000 μs |      217712 B |
| UnionAllProjection                      |  1,041.1400 μs |   542.3354 μs |   140.8428 μs |  1,046.7000 μs |       97880 B |
| SelectUnionAllProjection                |    986.7000 μs |   322.9183 μs |    83.8609 μs |    961.2000 μs |       97880 B |
| UnionDistinctProjection                 |  1,269.4200 μs |   566.4563 μs |   147.1069 μs |  1,217.8000 μs |      121952 B |
| SelectUnionDistinctProjection           |    839.9500 μs |   408.1013 μs |    63.1541 μs |    844.4000 μs |      121952 B |
| DistinctProjection                      |    438.4000 μs |   305.8640 μs |    47.3328 μs |    434.9500 μs |       62328 B |
| SelectDistinctProjection                |    559.3500 μs |   315.8506 μs |    82.0254 μs |    571.0500 μs |       62328 B |
| MultiJoinAggregate                      |  1,394.9000 μs |   362.7692 μs |    56.1389 μs |  1,390.7500 μs |      288104 B |
| SelectMultiJoinAggregate                |  1,271.0250 μs |   349.3263 μs |    54.0586 μs |  1,270.0000 μs |      288104 B |
| SelectScalarSubquery                    |    561.2400 μs |   183.9342 μs |    47.7671 μs |    544.1000 μs |       50232 B |
| SelectInSubquery                        |  1,307.5250 μs | 1,199.1763 μs |   185.5739 μs |  1,316.6000 μs |      132568 B |
| SelectNotInSubquery                     |  1,192.6700 μs |   440.9384 μs |   114.5103 μs |  1,144.8500 μs |      133360 B |
| SelectBetweenLikeOrderByMatrix          |  1,078.7500 μs |   250.0545 μs |    38.6962 μs |  1,092.4000 μs |       93456 B |
| CrossApplyProjection                    |  1,891.8000 μs |   589.0195 μs |    91.1514 μs |  1,884.2500 μs |      220920 B |
| SelectCrossApplyProjection              |  3,080.5100 μs | 2,795.3161 μs |   725.9347 μs |  3,046.9500 μs |      220920 B |
| OuterApplyProjection                    |  1,813.1300 μs | 1,042.4172 μs |   270.7124 μs |  1,743.0500 μs |      172088 B |
| SelectOuterApplyProjection              |  1,264.5250 μs |   335.4971 μs |    51.9185 μs |  1,260.7000 μs |      172088 B |
| PagedNameProjection                     |    720.6500 μs |   323.0254 μs |    49.9885 μs |    718.8500 μs |       81472 B |
| SelectPagedNameProjection               |    702.2750 μs |   263.5147 μs |    40.7792 μs |    700.0000 μs |       81472 B |
| ParseSimpleSelect                       |     14.9300 μs |     7.9027 μs |     2.0523 μs |     14.5500 μs |         360 B |
| ParseComplexJoin                        |     18.2400 μs |    13.9705 μs |     3.6281 μs |     19.8000 μs |        2184 B |
| ParseInsertReturning                    |     11.4500 μs |    20.2772 μs |     5.2659 μs |      9.1500 μs |        1040 B |
| ParseOnConflictDoUpdate                 |     16.0400 μs |    38.1006 μs |     9.8946 μs |     13.7000 μs |        1616 B |
| ParseAutoDialectTopLimitFetch           |     14.8800 μs |    32.1228 μs |     8.3422 μs |     16.5000 μs |         648 B |
| PivotCount                              |    679.2600 μs |   268.4596 μs |    69.7181 μs |    696.4000 μs |       62488 B |
| SelectPivotCount                        |    643.2750 μs |   244.4144 μs |    37.8234 μs |    648.0000 μs |       62488 B |
| ReturningInsert                         |  2,577.9700 μs |   636.9374 μs |   165.4106 μs |  2,519.9500 μs |      242264 B |
| BatchReturningInsert                    |  2,247.4600 μs |   647.3102 μs |   168.1044 μs |  2,178.1000 μs |      242232 B |
| ReturningUpdate                         |  3,209.5800 μs | 1,991.9132 μs |   517.2935 μs |  2,892.5000 μs |      292384 B |
| MergeBasic                              |  3,149.7600 μs | 1,003.7827 μs |   260.6792 μs |  3,065.2000 μs |      333848 B |
| RelationalComposite                     | 21,523.6750 μs | 6,448.2283 μs |   997.8705 μs | 21,816.8000 μs |     2876936 B |
| SelectRelationalComposite               | 18,885.7750 μs | 1,681.5910 μs |   260.2281 μs | 18,954.9000 μs |     2876936 B |
| SelectApplyProjection                   |  2,601.2000 μs |   788.7699 μs |   122.0630 μs |  2,607.0500 μs |      392064 B |
| SelectWindowFunctions                   |  2,044.2400 μs |   791.5931 μs |   205.5742 μs |  1,968.7000 μs |      247112 B |
| SelectScalarSubqueryCaseMatrix          |  2,536.3750 μs |   224.3178 μs |    34.7134 μs |  2,537.1000 μs |      426168 B |
| SelectRangeAndPivot                     |  4,104.3250 μs |   653.6681 μs |   101.1559 μs |  4,098.7500 μs |      676424 B |
| InListPredicate                         |    800.0500 μs |   282.5865 μs |    43.7306 μs |    800.6500 μs |       74456 B |
| BetweenPredicate                        |    791.1400 μs |   416.9020 μs |   108.2681 μs |    783.5000 μs |       73608 B |
| LikePredicate                           |    712.8250 μs |   380.3203 μs |    58.8550 μs |    735.8500 μs |       80320 B |
| NotLikePredicate                        |    701.5000 μs |   339.3182 μs |    52.5099 μs |    708.7500 μs |       83224 B |
| NotEqualPredicate                       |    671.6750 μs |   311.8803 μs |    48.2638 μs |    666.8000 μs |       82512 B |
| EqualPredicate                          |    764.9800 μs |   409.5705 μs |   106.3641 μs |    743.2000 μs |       81056 B |
| GreaterThanPredicate                    |    688.4200 μs |   412.4408 μs |   107.1096 μs |    725.0000 μs |       73216 B |
| LessThanPredicate                       |    656.8800 μs |   357.2847 μs |    92.7857 μs |    644.6000 μs |       73216 B |
| GreaterThanOrEqualPredicate             |    719.6600 μs |   450.2516 μs |   116.9289 μs |    700.4000 μs |       73680 B |
| LessThanOrEqualPredicate                |    737.7800 μs |   640.7217 μs |   166.3934 μs |    661.0000 μs |       73680 B |
| NotInSubqueryNull                       |  1,852.7750 μs |   354.6286 μs |    54.8792 μs |  1,855.4500 μs |      307296 B |
| SelectInListPredicate                   |    832.3400 μs |   461.6878 μs |   119.8988 μs |    837.1000 μs |       74456 B |
| SelectBetweenPredicate                  |    649.0800 μs |   415.2412 μs |   107.8368 μs |    658.9000 μs |       73608 B |
| SelectLikePredicate                     |    735.0800 μs |   254.4882 μs |    66.0898 μs |    707.8000 μs |       80320 B |
| SelectNotLikePredicate                  |    692.9750 μs |   498.3811 μs |    77.1250 μs |    712.1500 μs |       83224 B |
| SelectNotEqualPredicate                 |    765.4400 μs |   334.6524 μs |    86.9082 μs |    743.9000 μs |       82512 B |
| SelectEqualPredicate                    |    614.3250 μs |   402.9955 μs |    62.3640 μs |    589.0000 μs |       81056 B |
| SelectGreaterThanPredicate              |    910.3000 μs |   278.4095 μs |    43.0842 μs |    923.1500 μs |       73216 B |
| SelectLessThanPredicate                 |    795.1600 μs |   667.7017 μs |   173.4000 μs |    691.0000 μs |       73216 B |
| SelectGreaterThanOrEqualPredicate       |    789.5000 μs |   276.2241 μs |    71.7345 μs |    802.0000 μs |       73680 B |
| SelectLessThanOrEqualPredicate          |    633.6500 μs |   333.9149 μs |    86.7166 μs |    596.2500 μs |       73680 B |
| SelectNotInSubqueryNull                 |  1,923.2750 μs |   651.4477 μs |   100.8122 μs |  1,915.9000 μs |      307296 B |
| SelectBetweenLikeOrderBy                |    851.0600 μs |   379.6806 μs |    98.6018 μs |    806.2000 μs |       93456 B |
| CteMaterializedHint                     |      6.0600 μs |    10.0139 μs |     2.6006 μs |      7.1000 μs |             - |
| SelectCteMaterializedHint               |      6.4000 μs |     4.0527 μs |     0.6272 μs |      6.4500 μs |             - |
| DistinctOnProjection                    |      7.0250 μs |    20.4440 μs |     3.1637 μs |      8.4500 μs |             - |
| SelectDistinctOnProjection              |      8.5400 μs |    11.1788 μs |     2.9031 μs |      8.8000 μs |             - |
| OrderByNameMatrix                       |    631.3000 μs |   401.0991 μs |   104.1642 μs |    578.2000 μs |       71848 B |
| SelectOrderByName                       |    553.2000 μs |   206.7043 μs |    53.6804 μs |    535.5000 μs |       71848 B |
| SelectOrderByNameMatrix                 |    585.6200 μs |   255.6221 μs |    66.3842 μs |    576.5000 μs |       71848 B |
| OrderByOrdinalMatrix                    |    543.9750 μs |   389.7554 μs |    60.3151 μs |    517.0000 μs |       78664 B |
| SelectOrderByOrdinal                    |    620.1800 μs |   335.2175 μs |    87.0549 μs |    590.7000 μs |       78664 B |
| SelectOrderByOrdinalMatrix              |    649.1000 μs |   130.5396 μs |    20.2012 μs |    647.8500 μs |       78664 B |
| OrderByNameDescendingMatrix             |    595.3750 μs |   168.9522 μs |    26.1455 μs |    595.7500 μs |       72504 B |
| SelectOrderByNameDescending             |    745.1800 μs |   457.9594 μs |   118.9306 μs |    725.3000 μs |       72504 B |
| SelectOrderByNameDescendingMatrix       |    640.3600 μs |   767.8569 μs |   199.4100 μs |    536.4000 μs |       72504 B |
| NamePaginationMatrix                    |    903.1600 μs |   327.8277 μs |    85.1358 μs |    878.1000 μs |      114488 B |
| SelectNamePaginationMatrix              |  1,077.7200 μs |   438.4378 μs |   113.8609 μs |  1,084.9000 μs |      114488 B |
| GroupByNameInitialMatrix                |  4,343.2000 μs | 1,991.7669 μs |   517.2555 μs |  4,497.0000 μs |      383952 B |
| SelectGroupByNameInitialMatrix          |  3,065.4750 μs |   471.7460 μs |    73.0032 μs |  3,045.9000 μs |      383952 B |
| GroupByNameHavingMatrix                 |    769.3250 μs |   388.1920 μs |    60.0731 μs |    796.6500 μs |      111912 B |
| SelectGroupByNameHaving                 |    927.6200 μs |   805.7541 μs |   209.2518 μs |    820.0000 μs |      111912 B |
| SelectGroupByNameHavingMatrix           |  1,074.9600 μs |   399.3146 μs |   103.7007 μs |  1,047.8000 μs |      111912 B |
| GroupByOrdinalMatrix                    |  1,345.8200 μs |   496.0477 μs |   128.8220 μs |  1,290.2000 μs |      170248 B |
| SelectGroupByOrdinal                    |  1,315.3250 μs |   372.4145 μs |    57.6316 μs |  1,312.9500 μs |      170248 B |
| SelectGroupByOrdinalMatrix              |  1,152.4000 μs |   251.9331 μs |    38.9869 μs |  1,158.0000 μs |      170248 B |
| DistinctOrderByOrdinalMatrix            |    775.5500 μs |   455.6152 μs |    70.5070 μs |    759.5500 μs |       85568 B |
| SelectDistinctOrderByOrdinal            |    639.0000 μs |   478.9222 μs |    74.1137 μs |    660.5000 μs |       85568 B |
| SelectDistinctOrderByOrdinalMatrix      |    670.7900 μs |   481.5974 μs |   125.0693 μs |    657.9500 μs |       85568 B |
| DistinctLikeOrderByOrdinalMatrix        |    967.0100 μs |   555.0117 μs |   144.1348 μs |    971.2500 μs |       98400 B |
| SelectDistinctLikeOrderByOrdinal        |  1,071.1000 μs |   562.5187 μs |   146.0843 μs |    985.2000 μs |       98400 B |
| SelectDistinctLikeOrderByOrdinalMatrix  |    772.3000 μs |   247.3516 μs |    38.2779 μs |    775.5000 μs |       98400 B |
| JoinTypedExpressionMatrix               |  3,055.1750 μs |   576.5170 μs |    89.2166 μs |  3,050.7000 μs |      448184 B |
| JoinNullAggregateMatrix                 |  2,922.3000 μs | 1,409.8700 μs |   366.1388 μs |  2,833.7000 μs |      478120 B |
| JoinCastNullMatrix                      |  3,130.1250 μs |   545.3205 μs |    84.3890 μs |  3,167.5500 μs |      455664 B |
| JoinCastTextComparisonMatrix            |  3,316.3400 μs | 1,153.0079 μs |   299.4325 μs |  3,167.4000 μs |      501280 B |
| JoinHavingCastMatrix                    |  3,967.8750 μs |   495.0610 μs |    76.6112 μs |  3,990.5000 μs |      457704 B |
| JoinLengthNumericMatrix                 |  4,032.8250 μs |   552.7383 μs |    85.5369 μs |  4,029.0000 μs |      529984 B |
| JoinTextCaseLengthMatrix                |  3,655.4800 μs | 1,239.0268 μs |   321.7713 μs |  3,767.2000 μs |      502056 B |
| JoinDistinctCaseMatrix                  |  2,397.0600 μs | 1,138.2022 μs |   295.5875 μs |  2,437.4000 μs |      405704 B |
| JoinDistinctHavingMatrix                |  3,418.0500 μs | 1,118.0506 μs |   173.0196 μs |  3,371.7000 μs |      464248 B |
| SelectJoinTypedExpressionMatrix         |  3,933.6300 μs | 1,003.6340 μs |   260.6406 μs |  3,794.5500 μs |      448184 B |
| SelectJoinNullAggregateMatrix           |  2,990.2000 μs |   555.7378 μs |    86.0010 μs |  2,960.3000 μs |      478120 B |
| SelectJoinCastNullMatrix                |  2,665.8500 μs |   453.3037 μs |    70.1492 μs |  2,692.0000 μs |      455664 B |
| SelectJoinCastTextComparisonMatrix      |  3,027.7250 μs |   588.0920 μs |    91.0079 μs |  3,012.2000 μs |      501280 B |
| SelectJoinHavingCastMatrix              |  3,328.6000 μs | 1,005.3542 μs |   155.5797 μs |  3,378.8500 μs |      457704 B |
| SelectJoinLengthNumericMatrix           |  2,465.1000 μs |   724.2606 μs |   112.0801 μs |  2,453.8500 μs |      529984 B |
| SelectJoinTextCaseLengthMatrix          |  3,021.2000 μs | 1,165.0382 μs |   302.5567 μs |  2,849.8000 μs |      502056 B |
| SelectJoinDistinctCaseMatrix            |  1,816.5000 μs |   721.8361 μs |   111.7049 μs |  1,831.8000 μs |      405704 B |
| SelectJoinDistinctHavingMatrix          |  2,489.3750 μs |   556.4628 μs |    86.1132 μs |  2,492.1500 μs |      464248 B |
| SelectJoinTemporalMatrix                |  2,464.0000 μs |   345.9408 μs |    53.5347 μs |  2,443.9500 μs |      414056 B |
| SelectJoinWindowMatrix                  |  1,851.5000 μs |   545.7193 μs |   141.7216 μs |  1,847.8000 μs |      350496 B |
| SelectJoinWindowTemporalMatrix          |  2,605.9000 μs |   575.0089 μs |    88.9833 μs |  2,619.9500 μs |      418280 B |
| SelectJoinWindowAggregateTemporalMatrix |  3,229.4750 μs |   649.0524 μs |   100.4416 μs |  3,198.5000 μs |      560792 B |
| StringSplitProjection                   |      3.7400 μs |    11.5795 μs |     3.0072 μs |      4.8000 μs |             - |
| SelectStringSplitFunction               |      5.7200 μs |     1.3723 μs |     0.3564 μs |      5.8000 μs |             - |
| ForJsonPathProjection                   |      5.3000 μs |     9.8436 μs |     2.5564 μs |      5.8000 μs |             - |
| SelectForJsonPath                       |      6.3250 μs |    13.0779 μs |     2.0238 μs |      7.2500 μs |             - |
| JoinWindowTemporalMatrix                |  2,157.0250 μs |   517.5069 μs |    80.0848 μs |  2,141.8500 μs |      418280 B |
| JoinTemporalMatrix                      |  2,101.7750 μs |   182.9077 μs |    28.3052 μs |  2,091.9000 μs |      414056 B |
| JoinWindowMatrix                        |  1,728.0700 μs |   725.5377 μs |   188.4198 μs |  1,693.0500 μs |      350496 B |
| JoinWindowAggregateTemporalMatrix       |  3,476.7250 μs |   434.4929 μs |    67.2383 μs |  3,453.1500 μs |      560792 B |
| ApplyTemporalComposite                  |  5,170.7000 μs |   383.7664 μs |    59.3883 μs |  5,160.3500 μs |      805696 B |
| SelectApplyTemporalComposite            |  4,218.9900 μs | 1,538.9687 μs |   399.6653 μs |  3,962.9500 μs |      805696 B |
| ApplyWindowTemporalComposite            |  5,759.1750 μs |   735.3031 μs |   113.7890 μs |  5,774.2000 μs |     1159240 B |
| SelectApplyWindowTemporalComposite      |  5,970.0400 μs | 1,692.4241 μs |   439.5172 μs |  5,660.4000 μs |     1159240 B |
| PartitionPruningSelect                  |    868.9000 μs |   428.0386 μs |    66.2394 μs |    866.6500 μs |      139816 B |
| SelectPartitionPruning                  |    815.7700 μs |   251.2309 μs |    65.2439 μs |    799.0500 μs |      139816 B |
| WindowLead                              |    829.2800 μs |   342.5235 μs |    88.9523 μs |    839.6000 μs |       86608 B |
| WindowRankDenseRank                     |  1,862.6000 μs |   442.9333 μs |    68.5444 μs |  1,867.5500 μs |      200496 B |
| WindowFirstLastValue                    |  1,178.3250 μs |   264.4859 μs |    40.9295 μs |  1,186.4000 μs |      148416 B |
| WindowNtile                             |    720.4250 μs |   254.0054 μs |    39.3076 μs |    715.1000 μs |      109792 B |
| WindowPercentRankCumeDist               |  3,380.1200 μs |   809.8112 μs |   210.3054 μs |  3,250.6000 μs |      406736 B |
| WindowNthValue                          |    850.4750 μs |   445.1047 μs |    68.8804 μs |    857.9000 μs |      122024 B |
| SelectWindowRankDenseRank               |  1,912.5200 μs |   723.7271 μs |   187.9496 μs |  1,876.7000 μs |      200496 B |
| SelectWindowFirstLastValue              |  1,263.9600 μs |   530.3151 μs |   137.7211 μs |  1,290.4000 μs |      148416 B |
| SelectWindowNtile                       |    885.2400 μs |   259.6813 μs |    67.4384 μs |    864.9000 μs |      109792 B |
| SelectWindowPercentRankCumeDist         |  3,856.1000 μs | 1,058.7330 μs |   163.8401 μs |  3,891.9500 μs |      406736 B |
| SelectWindowNthValue                    |    763.1000 μs |   233.7475 μs |    36.1727 μs |    751.0500 μs |      122024 B |
| InsertBatch10                           |  3,724.2000 μs |   749.4821 μs |   115.9832 μs |  3,704.9000 μs |      541536 B |
| BatchInsert10                           |  3,467.8750 μs |   756.2641 μs |   117.0327 μs |  3,477.4000 μs |      429648 B |
| BatchInsert100                          |  9,031.1250 μs |   471.6669 μs |    72.9910 μs |  9,038.9500 μs |     2040864 B |
| BatchMixedReadWrite                     |  2,200.2000 μs |   349.4230 μs |    54.0736 μs |  2,199.1500 μs |      295584 B |
| BatchScalar                             |  2,446.6000 μs |   775.0917 μs |   201.2889 μs |  2,430.7000 μs |      280736 B |
| BatchNonQuery                           |  2,663.1750 μs |   375.9528 μs |    58.1791 μs |  2,680.7000 μs |      272864 B |
| BatchReaderMultiResult                  |  2,107.6750 μs |   534.7640 μs |    82.7553 μs |  2,103.0000 μs |      279064 B |
| BatchTransactionControl                 |  1,956.8000 μs |   536.3511 μs |   139.2887 μs |  2,005.1000 μs |      215848 B |
| ParseMultiStatementBatch                |     16.5800 μs |    20.9009 μs |     5.4279 μs |     18.1000 μs |        2488 B |
| RowCountInBatch                         |  1,962.4000 μs |   499.3359 μs |    77.2728 μs |  1,993.4000 μs |      225616 B |
| BatchRowCountInBatch                    |  1,763.2600 μs |   624.6125 μs |   162.2099 μs |  1,709.1000 μs |      225616 B |
| RowCountAfterInsert                     |  1,649.9400 μs |   279.9125 μs |    72.6924 μs |  1,685.4000 μs |      186448 B |
| RowCountAfterUpdate                     |  2,410.8400 μs |   875.9455 μs |   227.4803 μs |  2,530.2000 μs |      238992 B |
| RowCountAfterSelect                     |    230.8250 μs |   273.4052 μs |    42.3098 μs |    218.6500 μs |       46184 B |
| ConnectionOpen                          |     85.6600 μs |    86.5833 μs |    22.4854 μs |     81.0000 μs |       18536 B |
| CreateSchema                            |  1,126.2000 μs |   465.2715 μs |   120.8295 μs |  1,048.3000 μs |      135400 B |
| CreateTable                             |  1,180.0500 μs |   470.1210 μs |    72.7517 μs |  1,180.9000 μs |      135400 B |
| InsertSingle                            |  2,100.5400 μs |   503.8880 μs |   130.8581 μs |  2,117.6000 μs |      242256 B |
| InsertCustomStartId                     |  2,975.1250 μs |   550.7370 μs |    85.2272 μs |  2,989.4500 μs |      353344 B |
| InsertDefaultColumns                    |  2,757.7400 μs |   102.7915 μs |    26.6946 μs |  2,746.0000 μs |      261416 B |
| InsertNullableColumns                   |  2,223.7400 μs | 1,276.7794 μs |   331.5756 μs |  2,103.9000 μs |      146992 B |
| InsertNotNullWithoutDefault             |    875.5900 μs |   310.5069 μs |    80.6377 μs |    879.3500 μs |       72480 B |
| CheckConstraintsValidInsert             |  2,107.6400 μs |   446.1003 μs |   115.8508 μs |  2,154.4000 μs |      201152 B |
| CheckConstraintsInvalidInsert           |  1,811.3000 μs |   396.5742 μs |    61.3703 μs |  1,825.4500 μs |      135000 B |
| CheckConstraintsInvalidUpdate           |  2,456.3500 μs |   370.5613 μs |    96.2336 μs |  2,457.8500 μs |      227344 B |
| InsertBatch100                          | 18,015.6000 μs | 5,156.7892 μs |   798.0188 μs | 17,744.2000 μs |     3542296 B |
| InsertBatch100Parallel                  | 22,942.5200 μs | 8,848.7023 μs | 2,297.9799 μs | 23,291.0000 μs |     5534344 B |
| SelectByPk                              |    481.0800 μs |   281.2559 μs |    73.0413 μs |    486.1000 μs |       46600 B |
| SelectJoin                              |    890.2300 μs |   311.6852 μs |    80.9437 μs |    873.8500 μs |       99296 B |
| SelectJoinCount                         |    799.3200 μs |   287.4115 μs |    74.6398 μs |    777.3000 μs |       99296 B |
| AllRowsCount                            |    602.9500 μs |   565.2825 μs |    87.4781 μs |    622.0500 μs |       86856 B |
| SelectAllRowsCount                      |    669.8100 μs |   425.4677 μs |   110.4926 μs |    686.7500 μs |       86856 B |
| AllRowsSnapshot                         |    880.0000 μs |   308.4503 μs |    80.1036 μs |    873.8000 μs |       94528 B |
| SelectAllRowsSnapshot                   |    965.2800 μs |   333.2615 μs |    86.5470 μs |    925.6000 μs |       94528 B |
| UpdateByPk                              |  2,492.5000 μs |   718.9615 μs |   111.2601 μs |  2,485.4500 μs |      292384 B |
| UpdateDeleteRoundTrip                   |  2,317.9500 μs |   639.6574 μs |    98.9877 μs |  2,308.9500 μs |      322568 B |
| ParameterUpdateDeleteRoundTrip          |  2,932.4500 μs |   269.1781 μs |    41.6556 μs |  2,926.9500 μs |      322568 B |
| DeleteByPk                              |  2,170.7000 μs |   351.1158 μs |    54.3356 μs |  2,176.8500 μs |      285040 B |
| ParameterProjection                     |      0.3250 μs |     1.7795 μs |     0.2754 μs |      0.3500 μs |             - |
| ParameterInsertSingle                   |  2,972.4750 μs |   316.5519 μs |    48.9868 μs |  2,993.1500 μs |      245336 B |
| ParameterInsertRoundTrip                |  3,645.2700 μs |   775.4477 μs |   201.3813 μs |  3,545.5500 μs |      485528 B |
| ParameterInsertNullRoundTrip            |  3,126.3100 μs |   298.2923 μs |    77.4656 μs |  3,123.4500 μs |      315936 B |
| ParameterSelectByNameMatrix             |    795.3400 μs |   132.8251 μs |    34.4942 μs |    799.8000 μs |       80304 B |
| ParameterSelectByIdMatrix               |    518.8400 μs |   286.6080 μs |    74.4312 μs |    520.8000 μs |       54840 B |
| ParameterRoundTripMatrix                |  3,268.2500 μs | 1,059.8856 μs |   164.0185 μs |  3,310.0000 μs |      316792 B |
| ParameterTypeMatrix                     |      0.2600 μs |     1.2054 μs |     0.3130 μs |      0.1000 μs |             - |
| ParameterDateCurrencyMatrix             |  2,534.9000 μs |   377.4803 μs |    98.0304 μs |  2,482.6000 μs |      229448 B |
| SelectParameterByName                   |    661.8000 μs |   242.5390 μs |    37.5332 μs |    672.2500 μs |       80304 B |
| SelectParameterById                     |    649.2600 μs |   278.2713 μs |    72.2662 μs |    636.8000 μs |       54840 B |
| SelectParameterRoundTripMatrix          |  2,722.3600 μs |   332.0663 μs |    86.2366 μs |  2,699.2000 μs |      316760 B |
| SelectParameterTypeMatrix               |      0.2500 μs |     1.0457 μs |     0.2716 μs |      0.2500 μs |             - |
| SelectParameterDateCurrencyMatrix       |  2,820.2400 μs | 1,488.3762 μs |   386.5266 μs |  2,650.8000 μs |      229512 B |
| TypedFieldStorageMatrix                 |      0.3200 μs |     1.7091 μs |     0.4438 μs |      0.0000 μs |             - |
| TypedFieldFunctionMatrix                |  5,481.7250 μs | 1,564.4202 μs |   242.0958 μs |  5,455.1000 μs |      607008 B |
| TypedFieldCalculationMatrix             |  5,501.2250 μs | 1,134.5553 μs |   175.5737 μs |  5,479.6500 μs |      651632 B |
| TypedFieldAndFunctionBlend              | 12,093.3300 μs | 7,318.7756 μs | 1,900.6628 μs | 11,780.0500 μs |     1100072 B |
| TypedFieldCompoundPredicateMatrix       |  3,621.6600 μs | 1,151.0773 μs |   298.9311 μs |  3,546.5000 μs |      358936 B |
| TypedFieldCastCalculationMatrix         |  5,879.2600 μs | 1,272.4016 μs |   330.4387 μs |  5,734.0000 μs |      736344 B |
| CastCalculationMatrix                   |  5,869.4200 μs |   969.4783 μs |   251.7704 μs |  5,786.8000 μs |      736312 B |
| TypedFieldNullComparisonMatrix          |  5,459.3700 μs | 1,345.0209 μs |   349.2976 μs |  5,312.8500 μs |      716512 B |
| NullComparisonMatrix                    |  6,243.0000 μs | 1,034.2070 μs |   160.0447 μs |  6,293.8000 μs |      716512 B |
| TypedFieldTextLengthMatrix              |  5,529.8000 μs |   543.7197 μs |    84.1412 μs |  5,520.4000 μs |      774968 B |
| TextLengthMatrix                        |  7,217.8750 μs | 1,384.2397 μs |   214.2126 μs |  7,151.1500 μs |      774968 B |
| TypedFieldTextCaseMatrix                |  6,831.0600 μs | 1,484.5033 μs |   385.5208 μs |  6,662.1000 μs |      685504 B |
| TextCaseMatrix                          |  5,326.2000 μs |   888.5993 μs |   137.5117 μs |  5,318.7500 μs |      685472 B |
| TypedFieldPredicateMatrix               |  4,807.3000 μs | 1,359.8670 μs |   353.1531 μs |  4,625.7000 μs |      552680 B |
| StoredProcedureCall                     |    399.7200 μs |    83.2721 μs |    21.6255 μs |    398.9000 μs |       12360 B |
| SequenceNextValue                       |    779.4000 μs |    88.0413 μs |    13.6245 μs |    779.3000 μs |       95856 B |
| SequenceNextValues                      |    892.3700 μs |   304.7450 μs |    79.1413 μs |    869.9500 μs |       95856 B |
| SequenceCurrentValue                    |  1,594.4200 μs |   533.4904 μs |   138.5458 μs |  1,559.2000 μs |      180688 B |
| SequenceInsertRoundTrip                 |  3,625.5200 μs |   373.9452 μs |    97.1124 μs |  3,599.1000 μs |      389592 B |
| SequenceInsertExpression                |  3,065.2250 μs |   456.3651 μs |    70.6230 μs |  3,082.1500 μs |      307352 B |
| SequenceSelectProjection                |    734.7000 μs |   438.8076 μs |    67.9060 μs |    746.6500 μs |       58216 B |
| SequenceExpressionFilter                |  3,173.6000 μs |   670.0693 μs |   103.6940 μs |  3,162.4000 μs |      317136 B |
| SequenceCaseWhereMatrix                 |  1,926.6600 μs |   510.6223 μs |   132.6070 μs |  1,861.6000 μs |      256392 B |
| SequenceTemporalMatrix                  |  2,063.3000 μs |   638.7405 μs |    98.8458 μs |  2,065.6000 μs |      201904 B |
| SequenceJoinAggregate                   |  7,146.8600 μs | 2,079.9869 μs |   540.1660 μs |  7,105.1000 μs |     1171272 B |
| ExecutionPlan                           |    457.8750 μs |   291.8771 μs |    45.1683 μs |    462.9000 μs |       46064 B |
| ExecutionPlanSelect                     |    524.2000 μs |   452.4445 μs |   117.4984 μs |    485.4000 μs |       46064 B |
| ExecutionPlanJoin                       |    630.5000 μs |   262.8926 μs |    40.6829 μs |    611.9000 μs |       83808 B |
| ExecutionPlanDml                        |    313.7500 μs |   378.6250 μs |    58.5926 μs |    296.6500 μs |       29296 B |
| DebugTraceSelect                        |    461.6700 μs |   226.6804 μs |    58.8682 μs |    465.6500 μs |       45728 B |
| DebugTraceBatch                         |    703.5200 μs |   370.1310 μs |    96.1218 μs |    759.8000 μs |       81920 B |
| DebugTraceJson                          |     33.4300 μs |    69.1388 μs |    17.9551 μs |     31.0500 μs |         968 B |
| LastExecutionPlansHistory               |    670.4900 μs |   236.4298 μs |    61.4001 μs |    673.6500 μs |       55304 B |
| ParseStringAggregateWithinGroup         |     11.7200 μs |    11.5050 μs |     2.9878 μs |     12.0000 μs |        1144 B |
| Upsert                                  |  2,841.3500 μs |   820.2787 μs |   213.0238 μs |  2,769.3500 μs |      333848 B |
| MergeInsertThenUpdate                   |      5.4500 μs |     2.8296 μs |     0.7348 μs |      5.8500 μs |             - |
| UpsertInsertThenUpdate                  |  3,241.3800 μs |   704.0612 μs |   182.8425 μs |  3,249.2000 μs |      395328 B |
| StringAggregate                         |    565.7400 μs |   289.1184 μs |    75.0831 μs |    553.6000 μs |       60736 B |
| DateScalar                              |    288.6600 μs |   217.7417 μs |    56.5468 μs |    268.0000 μs |       28024 B |
| ScalarTemporalMatrix                    |  1,060.9000 μs |   552.8943 μs |    85.5610 μs |  1,061.2000 μs |      151304 B |
| MathFunctions                           |  2,167.2000 μs | 1,196.7757 μs |   310.7988 μs |  1,973.7000 μs |      379912 B |
| MathLogBaseFunction                     |    369.8400 μs |   135.6451 μs |    35.2266 μs |    375.2000 μs |       32120 B |
| MathLog2Function                        |      5.4400 μs |    10.9341 μs |     2.8395 μs |      6.5000 μs |             - |
| MathPiFunction                          |    322.0900 μs |   294.0827 μs |    76.3723 μs |    287.4500 μs |       30848 B |
| MathRandFunction                        |    433.5600 μs |   172.8962 μs |    44.9006 μs |    431.6000 μs |       30928 B |
| MathRemainderFunction                   |      5.6500 μs |     6.6417 μs |     1.7248 μs |      4.9500 μs |             - |
| MathTruncFunction                       |      4.8300 μs |    11.1350 μs |     2.8917 μs |      5.0500 μs |             - |
| MathCotFunction                         |    383.8400 μs |   314.8798 μs |    81.7733 μs |    374.8000 μs |       31072 B |
| MySqlUtilityMathFunctions               |      5.5800 μs |    12.1262 μs |     3.1491 μs |      4.5000 μs |             - |
| GreatestLeastModFunctions               |    654.1200 μs |   329.3061 μs |    85.5197 μs |    648.5000 μs |       98776 B |
| Db2AliasMathFunctions                   |      5.9200 μs |     7.2776 μs |     1.8900 μs |      6.2000 μs |             - |
| FirebirdAliasMathFunctions              |  1,199.6400 μs |   516.6397 μs |   134.1697 μs |  1,151.7000 μs |      208880 B |
| MathTranscendentalFunctions             |  1,184.8900 μs |   460.6054 μs |   119.6178 μs |  1,198.8500 μs |      239024 B |
| SqlServerMetadataFunctions              |    273.9700 μs |   160.4299 μs |    41.6631 μs |    255.8500 μs |       24656 B |
| ScopeIdentity                           |    360.0000 μs |   331.1150 μs |    85.9895 μs |    352.2000 μs |       24232 B |
| SqlServerSystemFunctions                |    731.7900 μs |   576.8113 μs |   149.7961 μs |    734.0500 μs |       24576 B |
| SqlServerSpecialFunctions               |    752.3500 μs |   480.8729 μs |    74.4156 μs |    746.0500 μs |       24304 B |
| SqlServerContextFunctions               |    440.2750 μs |   358.3569 μs |    55.4561 μs |    430.4500 μs |       24336 B |
| SqlServerTransactionStateFunctions      |    410.5250 μs |   235.2681 μs |    36.4080 μs |    410.8000 μs |       24392 B |
| SqlServerSessionFunctions               |    293.4000 μs |   108.6857 μs |    16.8192 μs |    301.4000 μs |       24400 B |
| StringBasicFunctions                    |    166.2250 μs |    99.4060 μs |    15.3832 μs |    169.4000 μs |       24264 B |
| StringUtilityFunctions                  |    260.6750 μs |   238.1261 μs |    36.8503 μs |    261.7500 μs |       24360 B |
| StringMetadataFunctions                 |    248.3000 μs |   216.0012 μs |    56.0948 μs |    252.7000 μs |       24312 B |
| StringEscape                            |      4.7000 μs |     7.1987 μs |     1.8695 μs |      4.9000 μs |             - |
| Translate                               |      3.0100 μs |     8.8841 μs |     2.3072 μs |      1.8500 μs |             - |
| FormatMessage                           |      6.6600 μs |    18.8320 μs |     4.8906 μs |      5.2000 μs |             - |
| IsJson                                  |      5.3500 μs |     3.3989 μs |     0.5260 μs |      5.2000 μs |             - |
| Format                                  |      4.2600 μs |     8.4653 μs |     2.1984 μs |      5.2000 μs |             - |
| ParseFamily                             |    246.1400 μs |   245.2606 μs |    63.6934 μs |    291.2000 μs |       24232 B |
| Soundex                                 |    265.5100 μs |   199.8445 μs |    51.8990 μs |    271.9500 μs |       24184 B |
| Compression                             |    219.9000 μs |   230.0783 μs |    59.7506 μs |    189.1000 μs |       24224 B |
| ApproxCountDistinct                     |    408.9500 μs |   218.0432 μs |    56.6251 μs |    410.0500 μs |       24312 B |
| PercentileAggregateFunctions            |      9.5400 μs |     7.1761 μs |     1.8636 μs |     10.0000 μs |             - |
| SqlServerAggregateFunctions             |    268.3000 μs |   185.0115 μs |    48.0469 μs |    283.7000 μs |       24416 B |
| StringAggregateOrdered                  |    802.3750 μs |   569.1682 μs |    88.0794 μs |    799.0500 μs |       75904 B |
| StringAggregateDistinct                 |    611.7000 μs |   247.1302 μs |    64.1789 μs |    603.7000 μs |       76040 B |
| StringAggregateCustomSeparator          |    410.4200 μs |   310.8334 μs |    80.7224 μs |    374.4000 μs |       60736 B |
| StringAggregateLargeGroup               |    451.2300 μs |   262.0937 μs |    68.0649 μs |    459.3500 μs |       69704 B |
| StringAggregateSummaryMatrix            |  1,397.4800 μs |   716.0413 μs |   185.9536 μs |  1,418.8000 μs |      216832 B |
| StringAggregateGroupCaseMatrix          |  2,995.0700 μs | 2,160.7624 μs |   561.1431 μs |  2,867.5500 μs |      591168 B |
| StringAggregationSummaryMatrix          |  1,300.9750 μs |    89.1386 μs |    13.7943 μs |  1,304.1500 μs |      216832 B |
| StringAggregationGroupCaseMatrix        |  3,563.5800 μs | 2,753.0442 μs |   714.9568 μs |  3,393.5000 μs |      592504 B |
| StringAggregationVariants               |  2,643.7250 μs |   492.7563 μs |    76.2546 μs |  2,630.1000 μs |      343120 B |
| SequenceNextValue                       |    854.0600 μs |   302.5746 μs |    78.5777 μs |    834.0000 μs |       95856 B |
| ParseJsonExtract                        |      9.6400 μs |    20.0411 μs |     5.2046 μs |     10.8000 μs |         800 B |
| JsonInsertCast                          |      0.3200 μs |     0.3222 μs |     0.0837 μs |      0.3000 μs |             - |
| JsonInsertCastReturnsNull               |    236.0000 μs |   160.3332 μs |    41.6380 μs |    240.8000 μs |       24272 B |
| JsonScalarRead                          |      0.2000 μs |     0.9031 μs |     0.2345 μs |      0.1000 μs |             - |
| JsonPathRead                            |      0.3600 μs |     0.7985 μs |     0.2074 μs |      0.4000 μs |             - |
| JsonMissingPathRead                     |     15.0750 μs |     5.9547 μs |     0.9215 μs |     15.5000 μs |             - |
| JsonMissingPathReturnsNull              |      6.0200 μs |    11.2575 μs |     2.9235 μs |      5.7000 μs |             - |
| JsonQueryRootFragment                   |      5.0800 μs |    16.2628 μs |     4.2234 μs |      5.8000 μs |             - |
| JsonModifyReplace                       |      5.0200 μs |     8.3985 μs |     2.1811 μs |      5.5000 μs |             - |
| JsonTypedFieldMatrix                    |      4.2800 μs |    10.7453 μs |     2.7905 μs |      5.8000 μs |             - |
| JsonEachFromArray                       |      4.6500 μs |    12.3821 μs |     3.2156 μs |      5.6500 μs |             - |
| JsonEachFromObject                      |      6.2000 μs |    10.9625 μs |     2.8469 μs |      6.6000 μs |             - |
| JsonTreeStructure                       |      5.9500 μs |     6.5156 μs |     1.0083 μs |      5.9500 μs |             - |
| OpenJsonArray                           |      5.1700 μs |    12.0033 μs |     3.1172 μs |      6.2500 μs |             - |
| ExecuteBlockSqlState23000               |  1,628.8200 μs |   559.7968 μs |   145.3775 μs |  1,637.5000 μs |      212928 B |
| CreateTableWithFK                       |  1,925.5100 μs |   507.9015 μs |   131.9004 μs |  1,931.6500 μs |      264064 B |
| CreateTableWithFKInsert                 |  1,940.7500 μs |   449.5627 μs |    69.5703 μs |  1,951.8000 μs |      264176 B |
| InsertInTableWithFK                     |  1,988.6250 μs |   533.1279 μs |    82.5021 μs |  1,999.5500 μs |      264176 B |
| DropTable                               |  1,483.9750 μs |   734.7086 μs |   113.6970 μs |  1,503.5000 μs |      135400 B |
| TempTableCreateAndUse                   |  1,880.6250 μs |   579.1621 μs |    89.6260 μs |  1,873.4000 μs |      284944 B |
| TempTableCrossConnectionIsolation       |  1,509.0600 μs |   678.7882 μs |   176.2791 μs |  1,550.6000 μs |      154296 B |
| ResetVolatileData                       |    107.4250 μs |   147.9794 μs |    22.9000 μs |    108.8000 μs |       20048 B |
| ResetAllVolatileData                    |     99.5800 μs |   141.1174 μs |    36.6477 μs |    111.1000 μs |       20120 B |
| ConnectionReopenAfterClose              |     96.2500 μs |    98.2768 μs |    15.2084 μs |    100.8500 μs |       19048 B |
| FluentSchemaBuild                       |      6.7250 μs |    22.9279 μs |     3.5481 μs |      7.2000 μs |         216 B |
| FluentSeed100                           |     23.7250 μs |    30.9563 μs |     4.7905 μs |     24.3500 μs |        8040 B |
| FluentSeed1000                          |    106.0750 μs |   103.3331 μs |    15.9909 μs |    108.3500 μs |       80040 B |
| FluentScenarioCompose                   |     14.2000 μs |    27.3816 μs |     7.1109 μs |     12.6000 μs |        1320 B |
| SchemaSnapshotExport                    |     46.4000 μs |   133.9258 μs |    34.7801 μs |     28.5000 μs |        3912 B |
| SchemaSnapshotToJson                    |     39.8500 μs |    68.6037 μs |    10.6165 μs |     42.7500 μs |         288 B |
| SchemaSnapshotLoadJson                  |     32.0500 μs |    67.5074 μs |    10.4468 μs |     35.2500 μs |         408 B |
| SchemaSnapshotApply                     |     55.9100 μs |   147.8917 μs |    38.4070 μs |     34.4500 μs |        3912 B |
| SchemaSnapshotRoundTrip                 |    222.2500 μs |   210.7672 μs |    32.6165 μs |    222.7000 μs |        8880 B |
| SchemaSnapshotCompare                   |    220.6400 μs |   245.7560 μs |    63.8220 μs |    249.9000 μs |       14808 B |
| TemporalCurrentTimestamp                |    521.2250 μs |   111.4843 μs |    17.2523 μs |    518.8000 μs |       28024 B |
| TemporalDateAdd                         |    454.5400 μs |   271.8022 μs |    70.5862 μs |    434.9000 μs |       33512 B |
| TemporalNowWhere                        |    263.1200 μs |   233.1220 μs |    60.5410 μs |    254.8000 μs |       14600 B |
| TemporalNowOrderBy                      |    442.2750 μs |   209.3541 μs |    32.3978 μs |    446.4000 μs |       47144 B |
| TemporalFieldMatrix                     |  5,384.7250 μs | 1,221.7285 μs |   189.0638 μs |  5,363.1000 μs |      615816 B |
| TemporalComparisonMatrix                |  5,572.2000 μs |   950.9101 μs |   147.1544 μs |  5,631.8000 μs |      571504 B |
| TemporalArithmeticMatrix                |  6,097.8700 μs |   628.4880 μs |   163.2164 μs |  6,030.5500 μs |      666296 B |
| TemporalDateTrunc                       |      5.3000 μs |    13.4206 μs |     2.0769 μs |      5.9500 μs |             - |
| TemporalTimeZoneOffset                  |      5.7200 μs |     9.8074 μs |     2.5470 μs |      6.4000 μs |             - |
| TemporalFromParts                       |      5.9200 μs |    10.4940 μs |     2.7253 μs |      7.3000 μs |             - |
| TemporalEndOfMonth                      |      5.0500 μs |     7.6627 μs |     1.9900 μs |      5.5500 μs |             - |
| TemporalDateDiffBig                     |      5.7600 μs |    12.3869 μs |     3.2168 μs |      5.5000 μs |             - |
| SavepointCreate                         |     92.2500 μs |    44.4877 μs |     6.8845 μs |     93.4000 μs |        3248 B |
| RollbackToSavepoint                     |  2,655.2800 μs |   338.4378 μs |    87.8912 μs |  2,643.7000 μs |      235872 B |
| ReleaseSavepoint                        |    132.8400 μs |    76.7794 μs |    19.9394 μs |    128.3000 μs |        6208 B |
| NestedSavepointFlow                     |  2,426.0750 μs |   253.9347 μs |    39.2967 μs |  2,423.5000 μs |      270088 B |
| TransactionCommit                       |  2,245.2200 μs |   294.1301 μs |    76.3847 μs |  2,218.6000 μs |      201456 B |
| TransactionRollback                     |  2,175.2000 μs |   218.9251 μs |    33.8789 μs |  2,172.4500 μs |      201456 B |
| TransactionalUpdateDeleteCommit         |  2,519.1300 μs |   510.5223 μs |   132.5810 μs |  2,561.6500 μs |      325648 B |
| ParameterTransactionCommit              |  4,559.8200 μs |   487.8752 μs |   126.6996 μs |  4,564.3000 μs |      486504 B |
| ParameterTransactionRollback            |  2,558.1300 μs |   417.5769 μs |   108.4434 μs |  2,525.2500 μs |      269976 B |
| TempTableRollback                       |  1,183.8700 μs |   440.5833 μs |   114.4181 μs |  1,177.5500 μs |      144072 B |
