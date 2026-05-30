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
| Method                                  | Mean [μs]         | Error [μs]        | StdDev [μs]       | Median [μs]       | Allocated [B] |
|---------------------------------------- |------------------:|------------------:|------------------:|------------------:|--------------:|
| CteSimple                               |     2,722.2700 μs |       666.5518 μs |       173.1014 μs |     2,719.8500 μs |       22624 B |
| SelectCteSimple                         |     2,311.7600 μs |     1,487.4450 μs |       386.2848 μs |     2,379.5000 μs |       22624 B |
| WindowRowNumber                         |     2,850.0700 μs |     1,636.6720 μs |       425.0385 μs |     2,953.8500 μs |       24728 B |
| WindowLag                               |     4,038.1500 μs |     2,190.6719 μs |       339.0089 μs |     4,129.9000 μs |       24504 B |
| SelectExistsPredicate                   |     6,648.0200 μs |     9,530.2761 μs |     2,474.9824 μs |     5,189.8000 μs |       24448 B |
| SelectNotExistsPredicate                |     1,863.2250 μs |       734.6228 μs |       113.6837 μs |     1,892.3000 μs |       23936 B |
| SelectLeftJoinAntiJoin                  |     1,884.7800 μs |       649.7557 μs |       168.7395 μs |     1,904.1000 μs |       23928 B |
| SelectCorrelatedCount                   |     2,702.6300 μs |     2,129.5634 μs |       553.0409 μs |     2,525.4500 μs |       26016 B |
| SelectScalarCaseMatrix                  |     2,442.1600 μs |     1,637.9300 μs |       425.3652 μs |     2,600.0000 μs |       54408 B |
| GroupByHaving                           |     2,648.7250 μs |       867.3459 μs |       134.2227 μs |     2,701.4500 μs |       23320 B |
| SelectGroupByHaving                     |     2,321.6600 μs |     1,405.4266 μs |       364.9848 μs |     2,171.6000 μs |       23320 B |
| UnionAllProjection                      |     1,503.6800 μs |       799.1001 μs |       207.5238 μs |     1,423.1000 μs |       23560 B |
| SelectUnionAllProjection                |     2,281.0000 μs |       995.8065 μs |       154.1022 μs |     2,313.6500 μs |       23560 B |
| UnionDistinctProjection                 |     2,314.3900 μs |     1,763.5381 μs |       457.9852 μs |     2,437.6500 μs |       24000 B |
| SelectUnionDistinctProjection           |     1,735.4000 μs |     1,132.9406 μs |       294.2211 μs |     1,669.9000 μs |       24000 B |
| DistinctProjection                      |     2,370.2750 μs |       854.4157 μs |       132.2218 μs |     2,428.5500 μs |       22944 B |
| SelectDistinctProjection                |     1,717.3700 μs |     1,070.7907 μs |       278.0809 μs |     1,579.0500 μs |       22944 B |
| MultiJoinAggregate                      |     2,172.2000 μs |     1,490.6898 μs |       387.1274 μs |     2,303.9000 μs |       27136 B |
| SelectMultiJoinAggregate                |     1,666.6250 μs |       954.4831 μs |       147.7073 μs |     1,716.2000 μs |       27136 B |
| SelectScalarSubquery                    |     1,452.3500 μs |       512.0708 μs |        79.2435 μs |     1,431.5500 μs |       22176 B |
| SelectInSubquery                        |     1,409.7250 μs |       541.6312 μs |        83.8180 μs |     1,411.8500 μs |       24280 B |
| SelectNotInSubquery                     |     1,890.7500 μs |     1,585.3219 μs |       411.7031 μs |     1,888.2500 μs |       23768 B |
| SelectBetweenLikeOrderByMatrix          |     1,619.0500 μs |     1,015.4729 μs |       263.7151 μs |     1,518.0500 μs |       30600 B |
| CrossApplyProjection                    |     1,696.6200 μs |       859.3872 μs |       223.1801 μs |     1,778.2000 μs |       26192 B |
| SelectCrossApplyProjection              |     3,034.1750 μs |     1,184.7330 μs |       183.3387 μs |     3,038.7500 μs |       26192 B |
| OuterApplyProjection                    |     2,743.9600 μs |     1,282.2176 μs |       332.9878 μs |     2,675.3000 μs |       26856 B |
| SelectOuterApplyProjection              |     1,761.2400 μs |     1,637.6230 μs |       425.2855 μs |     1,722.3000 μs |       26856 B |
| PagedNameProjection                     |     1,778.5600 μs |       966.9546 μs |       251.1150 μs |     1,734.2000 μs |       30632 B |
| SelectPagedNameProjection               |     1,829.8500 μs |     1,328.4080 μs |       205.5726 μs |     1,830.1500 μs |       30632 B |
| ParseSimpleSelect                       |         7.3250 μs |         5.3385 μs |         0.8261 μs |         7.6500 μs |         360 B |
| ParseComplexJoin                        |         6.9200 μs |        20.1477 μs |         5.2323 μs |         4.8000 μs |        2184 B |
| ParseInsertReturning                    |         5.1200 μs |        18.9630 μs |         4.9246 μs |         2.0000 μs |        1040 B |
| ParseOnConflictDoUpdate                 |         8.5500 μs |        21.6420 μs |         3.3491 μs |         8.4500 μs |        1616 B |
| ParseAutoDialectTopLimitFetch           |         2.9250 μs |         9.0986 μs |         1.4080 μs |         2.3500 μs |         648 B |
| PivotCount                              |     1,348.9000 μs |       565.3063 μs |        87.4818 μs |     1,332.0500 μs |       21952 B |
| SelectPivotCount                        |     1,653.5400 μs |     1,302.5889 μs |       338.2782 μs |     1,530.4000 μs |       21952 B |
| ReturningInsert                         |   791,505.0700 μs |   438,011.7235 μs |   113,750.2539 μs |   803,982.0500 μs |       33896 B |
| BatchReturningInsert                    |   864,716.7400 μs |   334,669.2653 μs |    86,912.5456 μs |   809,475.8000 μs |       33896 B |
| ReturningUpdate                         |   603,862.1000 μs |    10,388.8924 μs |     1,607.6926 μs |   603,398.4500 μs |       38736 B |
| MergeBasic                              |   570,217.1000 μs |    84,634.4644 μs |    13,097.2770 μs |   572,531.6500 μs |       39832 B |
| RelationalComposite                     |    30,269.0400 μs |     9,943.3754 μs |     2,582.2630 μs |    31,416.0000 μs |      432128 B |
| SelectRelationalComposite               |    24,267.4600 μs |     3,786.6565 μs |       983.3827 μs |    24,835.7000 μs |      432128 B |
| SelectApplyProjection                   |     3,004.1200 μs |     1,036.5881 μs |       269.1986 μs |     2,923.3000 μs |       50552 B |
| SelectWindowFunctions                   |     4,603.6750 μs |       388.3437 μs |        60.0966 μs |     4,594.8500 μs |       69184 B |
| SelectScalarSubqueryCaseMatrix          |     2,853.4400 μs |     1,497.9457 μs |       389.0117 μs |     3,038.4000 μs |       54408 B |
| SelectRangeAndPivot                     |   165,758.9700 μs |   140,341.7566 μs |    36,446.3086 μs |   158,706.3500 μs |      101440 B |
| InListPredicate                         |     2,638.7200 μs |       891.9902 μs |       231.6470 μs |     2,609.5000 μs |       24080 B |
| BetweenPredicate                        |     1,605.6500 μs |     1,264.6186 μs |       328.4174 μs |     1,553.3500 μs |       24592 B |
| LikePredicate                           |     1,803.8000 μs |       604.2242 μs |        93.5044 μs |     1,810.3000 μs |       23488 B |
| NotLikePredicate                        |     2,086.5400 μs |     1,016.4919 μs |       263.9797 μs |     2,068.1000 μs |       25128 B |
| NotEqualPredicate                       |     1,579.5900 μs |     1,012.3234 μs |       262.8972 μs |     1,641.2500 μs |       25104 B |
| EqualPredicate                          |     2,211.5600 μs |     1,123.3953 μs |       291.7422 μs |     2,330.8000 μs |       23472 B |
| GreaterThanPredicate                    |     1,452.7600 μs |       581.0399 μs |       150.8942 μs |     1,464.5000 μs |       23976 B |
| LessThanPredicate                       |     1,973.6000 μs |     1,089.4018 μs |       168.5861 μs |     2,001.0500 μs |       23976 B |
| GreaterThanOrEqualPredicate             |     1,914.8400 μs |     1,134.6995 μs |       294.6778 μs |     1,978.5000 μs |       24520 B |
| LessThanOrEqualPredicate                |     1,389.3750 μs |       986.5958 μs |       152.6768 μs |     1,364.3000 μs |       32728 B |
| NotInSubqueryNull                       |     2,178.7100 μs |     1,101.0926 μs |       285.9502 μs |     2,183.7500 μs |       23152 B |
| SelectInListPredicate                   |     2,037.2600 μs |       900.5931 μs |       233.8812 μs |     1,992.5000 μs |       24080 B |
| SelectBetweenPredicate                  |     1,347.3250 μs |       536.7320 μs |        83.0599 μs |     1,370.0500 μs |       24592 B |
| SelectLikePredicate                     |     2,115.7000 μs |     1,126.4396 μs |       292.5328 μs |     2,016.7000 μs |       23488 B |
| SelectNotLikePredicate                  |     1,185.5250 μs |       557.4994 μs |        86.2736 μs |     1,169.4500 μs |       25128 B |
| SelectNotEqualPredicate                 |     1,930.7250 μs |     1,717.0603 μs |       265.7170 μs |     2,028.1500 μs |       25104 B |
| SelectEqualPredicate                    |     2,026.9800 μs |       599.2676 μs |       155.6279 μs |     2,084.6000 μs |       23472 B |
| SelectGreaterThanPredicate              |     2,378.9600 μs |     1,308.5829 μs |       339.8348 μs |     2,359.0000 μs |       23976 B |
| SelectLessThanPredicate                 |     1,579.1000 μs |       677.9198 μs |       176.0536 μs |     1,677.8000 μs |       23976 B |
| SelectGreaterThanOrEqualPredicate       |     1,626.2200 μs |     1,445.4215 μs |       375.3714 μs |     1,805.0000 μs |       24520 B |
| SelectLessThanOrEqualPredicate          |     1,651.9200 μs |       773.2176 μs |       200.8021 μs |     1,541.2000 μs |       24520 B |
| SelectNotInSubqueryNull                 |     1,397.7400 μs |       435.7771 μs |       113.1699 μs |     1,415.9000 μs |       23152 B |
| SelectBetweenLikeOrderBy                |     1,707.5000 μs |       788.0920 μs |       121.9581 μs |     1,719.8500 μs |       30600 B |
| CteMaterializedHint                     |         0.8250 μs |         2.4393 μs |         0.3775 μs |         0.8500 μs |             - |
| SelectCteMaterializedHint               |         3.2200 μs |         8.9869 μs |         2.3339 μs |         2.7000 μs |             - |
| DistinctOnProjection                    |         3.1800 μs |        10.5819 μs |         2.7481 μs |         1.8000 μs |             - |
| SelectDistinctOnProjection              |         4.7600 μs |        13.1306 μs |         3.4100 μs |         4.3000 μs |             - |
| OrderByNameMatrix                       |     2,099.8800 μs |       882.7416 μs |       229.2452 μs |     2,072.1000 μs |       34040 B |
| SelectOrderByName                       |     1,763.3200 μs |     1,604.1286 μs |       416.5871 μs |     1,690.8000 μs |       34040 B |
| SelectOrderByNameMatrix                 |     1,664.3700 μs |       902.8875 μs |       234.4770 μs |     1,734.7500 μs |       34040 B |
| OrderByOrdinalMatrix                    |     1,558.7500 μs |       505.9300 μs |        78.2932 μs |     1,568.8500 μs |       38928 B |
| SelectOrderByOrdinal                    |     1,261.3750 μs |       807.9675 μs |       125.0339 μs |     1,250.8500 μs |       42304 B |
| SelectOrderByOrdinalMatrix              |     1,570.3600 μs |     1,128.0285 μs |       292.9454 μs |     1,446.3000 μs |       38928 B |
| OrderByNameDescendingMatrix             |     1,778.4500 μs |     1,125.1102 μs |       174.1120 μs |     1,795.2500 μs |       34064 B |
| SelectOrderByNameDescending             |     1,889.9750 μs |     1,216.0742 μs |       188.1888 μs |     1,844.9000 μs |       34064 B |
| SelectOrderByNameDescendingMatrix       |     1,678.1200 μs |     1,303.1889 μs |       338.4340 μs |     1,493.1000 μs |       34064 B |
| NamePaginationMatrix                    |     1,821.3500 μs |       852.2023 μs |       131.8793 μs |     1,818.9000 μs |       34768 B |
| SelectNamePaginationMatrix              |     1,470.0400 μs |       575.1695 μs |       149.3697 μs |     1,429.3000 μs |       34768 B |
| GroupByNameInitialMatrix                |     1,499.2400 μs |     1,010.5265 μs |       262.4305 μs |     1,375.5000 μs |       75728 B |
| SelectGroupByNameInitialMatrix          |     2,348.6600 μs |     2,453.4614 μs |       637.1561 μs |     2,256.8000 μs |       75728 B |
| GroupByNameHavingMatrix                 |     2,631.7300 μs |       686.9111 μs |       178.3886 μs |     2,673.9500 μs |       34040 B |
| SelectGroupByNameHaving                 |     2,228.5400 μs |       935.6807 μs |       242.9933 μs |     2,230.5000 μs |       34040 B |
| SelectGroupByNameHavingMatrix           |     2,154.9600 μs |     1,242.9017 μs |       322.7776 μs |     2,042.6000 μs |       34040 B |
| GroupByOrdinalMatrix                    |         3.6000 μs |         8.8271 μs |         2.2924 μs |         4.4000 μs |             - |
| SelectGroupByOrdinal                    |         4.2200 μs |         5.1114 μs |         1.3274 μs |         4.0000 μs |             - |
| SelectGroupByOrdinalMatrix              |         5.1000 μs |         8.3424 μs |         1.2910 μs |         5.4000 μs |             - |
| DistinctOrderByOrdinalMatrix            |     2,272.9250 μs |       552.4522 μs |        85.4926 μs |     2,306.6000 μs |       37896 B |
| SelectDistinctOrderByOrdinal            |     1,755.5000 μs |       544.7062 μs |        84.2939 μs |     1,753.8000 μs |       37896 B |
| SelectDistinctOrderByOrdinalMatrix      |     2,226.0200 μs |       866.8124 μs |       225.1084 μs |     2,275.3000 μs |       37896 B |
| DistinctLikeOrderByOrdinalMatrix        |     1,613.9300 μs |     1,148.4240 μs |       298.2421 μs |     1,483.4500 μs |       34464 B |
| SelectDistinctLikeOrderByOrdinal        |     2,211.3800 μs |       867.9457 μs |       225.4027 μs |     2,260.7000 μs |       34464 B |
| SelectDistinctLikeOrderByOrdinalMatrix  |     1,512.3750 μs |       645.6450 μs |        99.9143 μs |     1,513.0000 μs |       34464 B |
| JoinTypedExpressionMatrix               |     1,651.9500 μs |     1,220.5135 μs |       188.8758 μs |     1,712.1000 μs |       75160 B |
| JoinNullAggregateMatrix                 |     1,770.8300 μs |       731.4999 μs |       189.9682 μs |     1,772.0500 μs |       78616 B |
| JoinCastNullMatrix                      |     2,095.6000 μs |     1,220.0518 μs |       316.8436 μs |     2,157.2000 μs |       84128 B |
| JoinCastTextComparisonMatrix            |     1,692.1800 μs |     1,133.3899 μs |       294.3378 μs |     1,681.9000 μs |       84792 B |
| JoinHavingCastMatrix                    |     2,068.7800 μs |       762.5079 μs |       198.0209 μs |     1,995.2000 μs |       46352 B |
| JoinLengthNumericMatrix                 |     1,801.5800 μs |     1,336.0748 μs |       346.9744 μs |     1,745.3000 μs |       92728 B |
| JoinTextCaseLengthMatrix                |     2,133.4400 μs |       867.3390 μs |       225.2452 μs |     2,089.8000 μs |       96984 B |
| JoinDistinctCaseMatrix                  |     1,288.0750 μs |        62.1771 μs |         9.6220 μs |     1,290.6500 μs |       55528 B |
| JoinDistinctHavingMatrix                |     1,591.6400 μs |     1,243.5386 μs |       322.9430 μs |     1,512.2000 μs |       46672 B |
| SelectJoinTypedExpressionMatrix         |     1,938.4750 μs |       760.4372 μs |       117.6785 μs |     1,935.5000 μs |       75160 B |
| SelectJoinNullAggregateMatrix           |     2,221.5500 μs |       605.8313 μs |        93.7531 μs |     2,239.5000 μs |       78616 B |
| SelectJoinCastNullMatrix                |     1,622.1200 μs |       921.6073 μs |       239.3385 μs |     1,579.7000 μs |       84128 B |
| SelectJoinCastTextComparisonMatrix      |     1,897.5250 μs |       546.0529 μs |        84.5023 μs |     1,912.6000 μs |       84792 B |
| SelectJoinHavingCastMatrix              |     1,973.0200 μs |     1,249.1456 μs |       324.3991 μs |     2,013.9000 μs |       46352 B |
| SelectJoinLengthNumericMatrix           |     2,634.2400 μs |     1,355.0013 μs |       351.8895 μs |     2,764.6000 μs |       92728 B |
| SelectJoinTextCaseLengthMatrix          |     1,898.6000 μs |     1,183.6765 μs |       307.3970 μs |     1,727.9000 μs |       96984 B |
| SelectJoinDistinctCaseMatrix            |     2,146.8400 μs |     2,015.0730 μs |       523.3081 μs |     2,040.5000 μs |       55528 B |
| SelectJoinDistinctHavingMatrix          |     1,784.3600 μs |       866.6089 μs |       225.0556 μs |     1,836.2000 μs |       46672 B |
| SelectJoinTemporalMatrix                |     1,721.2600 μs |       926.4614 μs |       240.5991 μs |     1,774.3000 μs |       61152 B |
| SelectJoinWindowMatrix                  |     1,765.5100 μs |     1,489.3176 μs |       386.7710 μs |     1,637.7500 μs |       50496 B |
| SelectJoinWindowTemporalMatrix          |     1,692.3750 μs |       761.5955 μs |       117.8577 μs |     1,715.1500 μs |       65552 B |
| SelectJoinWindowAggregateTemporalMatrix |     1,979.9000 μs |     2,287.5298 μs |       594.0642 μs |     1,816.1000 μs |       76752 B |
| StringSplitProjection                   |         3.5600 μs |         8.5697 μs |         2.2255 μs |         4.2000 μs |             - |
| SelectStringSplitFunction               |         3.7800 μs |         6.8904 μs |         1.7894 μs |         4.0000 μs |             - |
| ForJsonPathProjection                   |         2.9000 μs |         8.6375 μs |         1.3367 μs |         3.5000 μs |             - |
| SelectForJsonPath                       |         2.9000 μs |         4.7863 μs |         1.2430 μs |         3.4000 μs |             - |
| JoinWindowTemporalMatrix                |     2,026.7500 μs |       599.5803 μs |        92.7857 μs |     2,037.3500 μs |       65552 B |
| JoinTemporalMatrix                      |     1,724.3750 μs |     1,522.7222 μs |       235.6429 μs |     1,755.1500 μs |       61152 B |
| JoinWindowMatrix                        |     1,709.8600 μs |     1,454.2313 μs |       377.6592 μs |     1,721.0000 μs |       50496 B |
| JoinWindowAggregateTemporalMatrix       |     1,697.5000 μs |     1,319.3311 μs |       342.6261 μs |     1,785.9000 μs |       76752 B |
| ApplyTemporalComposite                  |     5,779.2700 μs |     2,105.7847 μs |       546.8656 μs |     5,610.7500 μs |      109448 B |
| SelectApplyTemporalComposite            |     5,140.3400 μs |     3,033.2329 μs |       787.7209 μs |     5,462.1000 μs |      109448 B |
| ApplyWindowTemporalComposite            |     7,526.6400 μs |     2,362.6471 μs |       613.5719 μs |     7,359.3000 μs |      161880 B |
| SelectApplyWindowTemporalComposite      |     6,257.6600 μs |     3,475.2014 μs |       902.4988 μs |     5,766.3000 μs |      161880 B |
| PartitionPruningSelect                  |     1,750.7600 μs |     1,389.1217 μs |       360.7505 μs |     1,535.9000 μs |       22952 B |
| SelectPartitionPruning                  |     1,665.1000 μs |       963.8499 μs |       250.3088 μs |     1,703.2000 μs |       22952 B |
| WindowLead                              |     1,838.9600 μs |       686.0765 μs |       178.1719 μs |     1,914.9000 μs |       24528 B |
| WindowRankDenseRank                     |     3,004.1000 μs |     1,207.2692 μs |       313.5240 μs |     3,144.4000 μs |      109144 B |
| WindowFirstLastValue                    |     1,924.6250 μs |     2,295.6196 μs |       355.2497 μs |     1,791.5000 μs |       61608 B |
| WindowNtile                             |     1,702.3300 μs |     1,256.7123 μs |       326.3642 μs |     1,543.3500 μs |       44400 B |
| WindowPercentRankCumeDist               |     1,791.3200 μs |     1,312.3781 μs |       340.8204 μs |     1,702.0000 μs |       61816 B |
| WindowNthValue                          |     1,719.5750 μs |     1,296.7172 μs |       200.6684 μs |     1,743.2000 μs |       49600 B |
| SelectWindowRankDenseRank               |     3,027.5500 μs |     1,365.9839 μs |       354.7417 μs |     3,034.3500 μs |      109144 B |
| SelectWindowFirstLastValue              |     1,638.6500 μs |     1,053.6261 μs |       273.6234 μs |     1,603.2500 μs |       61608 B |
| SelectWindowNtile                       |     1,733.1600 μs |       696.0629 μs |       180.7653 μs |     1,692.2000 μs |       44400 B |
| SelectWindowPercentRankCumeDist         |     1,906.0600 μs |     1,466.6733 μs |       380.8904 μs |     1,901.5000 μs |       61816 B |
| SelectWindowNthValue                    |     1,706.4600 μs |       702.2072 μs |       182.3610 μs |     1,607.8000 μs |       49600 B |
| InsertBatch10                           |   594,418.2600 μs |   148,746.5264 μs |    38,629.0006 μs |   578,713.4000 μs |       65088 B |
| BatchInsert10                           |   523,254.8000 μs |    66,857.7446 μs |    17,362.7440 μs |   521,091.0000 μs |       38168 B |
| BatchInsert100                          |   535,287.2000 μs |    75,068.5344 μs |    19,495.0600 μs |   542,079.5000 μs |       87864 B |
| BatchMixedReadWrite                     |   532,076.7400 μs |    79,059.4382 μs |    20,531.4851 μs |   522,480.0000 μs |       38528 B |
| BatchScalar                             |   524,553.4200 μs |   127,249.8982 μs |    33,046.3945 μs |   530,903.0000 μs |       55608 B |
| BatchNonQuery                           |   504,573.8250 μs |    52,692.1896 μs |     8,154.1747 μs |   506,037.8500 μs |       40952 B |
| BatchReaderMultiResult                  |   548,572.3500 μs |    62,156.1551 μs |     9,618.7338 μs |   551,924.2000 μs |       54984 B |
| BatchTransactionControl                 |   513,780.0400 μs |    41,717.4953 μs |    10,833.9011 μs |   513,873.1000 μs |       15256 B |
| ParseMultiStatementBatch                |         5.9500 μs |        18.0974 μs |         2.8006 μs |         6.0500 μs |        2488 B |
| RowCountInBatch                         |   552,685.3800 μs |   130,831.0159 μs |    33,976.3994 μs |   546,387.1000 μs |       35688 B |
| BatchRowCountInBatch                    |   521,475.5600 μs |    89,121.0392 μs |    23,144.4509 μs |   523,474.2000 μs |       35688 B |
| RowCountAfterInsert                     |   543,005.5200 μs |    92,173.7009 μs |    23,937.2175 μs |   534,033.8000 μs |       11864 B |
| RowCountAfterUpdate                     |   542,122.4500 μs |   136,490.3837 μs |    21,122.0379 μs |   550,735.5000 μs |       17960 B |
| RowCountAfterSelect                     |     2,206.2700 μs |     1,324.1275 μs |       343.8717 μs |     2,228.9500 μs |       29344 B |
| ConnectionOpen                          |     6,272.4000 μs |     1,001.5977 μs |       260.1117 μs |     6,386.4000 μs |       12960 B |
| CreateSchema                            |   531,430.2500 μs |    33,573.9721 μs |     5,195.6093 μs |   530,963.7000 μs |        6576 B |
| CreateTable                             |   535,180.4500 μs |    88,307.7874 μs |    13,665.7278 μs |   537,021.7500 μs |        6576 B |
| InsertSingle                            |   538,239.9000 μs |    42,759.2798 μs |    11,104.4492 μs |   533,910.6000 μs |       33896 B |
| InsertCustomStartId                     |   556,743.0000 μs |    42,629.8522 μs |     6,597.0168 μs |   553,599.3000 μs |       58592 B |
| InsertDefaultColumns                    |   565,675.6800 μs |    35,676.0797 μs |     9,264.9646 μs |   569,425.4000 μs |       51912 B |
| InsertNullableColumns                   |   336,658.9600 μs |    30,558.5495 μs |     7,935.9583 μs |   338,804.8000 μs |       49520 B |
| InsertNotNullWithoutDefault             |   323,310.5000 μs |    48,989.7390 μs |    12,722.4797 μs |   326,632.8000 μs |       20568 B |
| CheckConstraintsValidInsert             |   498,351.6600 μs |   157,585.7826 μs |    40,924.5274 μs |   480,954.4000 μs |       50968 B |
| CheckConstraintsInvalidInsert           |   410,478.4300 μs |    67,938.0941 μs |    17,643.3073 μs |   403,332.8500 μs |       48576 B |
| CheckConstraintsInvalidUpdate           |   415,415.7400 μs |   116,977.5884 μs |    30,378.7083 μs |   414,038.5000 μs |       61008 B |
| InsertBatch100                          | 2,062,166.0400 μs | 4,265,879.5966 μs | 1,107,835.3868 μs | 1,303,361.4000 μs |      379472 B |
| InsertBatch100Parallel                  | 2,387,078.2800 μs |   424,595.7299 μs |   110,266.1629 μs | 2,321,263.5000 μs |     1742304 B |
| SelectByPk                              |     1,923.0000 μs |     1,040.0931 μs |       160.9556 μs |     1,924.9000 μs |       22512 B |
| SelectJoin                              |    11,322.1600 μs |     6,992.7004 μs |     1,815.9821 μs |    11,806.9000 μs |       22704 B |
| SelectJoinCount                         |    15,250.5400 μs |    40,351.3111 μs |    10,479.1074 μs |     8,836.8000 μs |       22704 B |
| AllRowsCount                            |    11,525.2000 μs |     3,134.1472 μs |       485.0127 μs |    11,413.2500 μs |       34648 B |
| SelectAllRowsCount                      |    11,057.1500 μs |     2,763.1854 μs |       427.6060 μs |    10,971.3500 μs |       34648 B |
| AllRowsSnapshot                         |    10,432.6000 μs |     4,550.1294 μs |       704.1376 μs |    10,257.0500 μs |       28160 B |
| SelectAllRowsSnapshot                   |    11,079.2750 μs |     1,160.9134 μs |       179.6526 μs |    11,121.0500 μs |       28160 B |
| UpdateByPk                              |   577,438.7600 μs |    32,959.6185 μs |     8,559.5083 μs |   575,358.6000 μs |       38528 B |
| UpdateDeleteRoundTrip                   |   572,788.8900 μs |    75,332.4932 μs |    19,563.6093 μs |   563,496.2500 μs |       60448 B |
| ParameterUpdateDeleteRoundTrip          |   608,856.4800 μs |   111,295.5690 μs |    28,903.1059 μs |   609,823.8000 μs |       60656 B |
| DeleteByPk                              |   566,659.8500 μs |   106,000.3801 μs |    27,527.9622 μs |   565,361.3500 μs |       39544 B |
| ParameterProjection                     |   551,008.6200 μs |    77,585.8296 μs |    20,148.7936 μs |   551,134.7000 μs |       79032 B |
| ParameterInsertSingle                   |   909,395.2750 μs | 1,428,553.3622 μs |   221,070.2137 μs |   862,718.4000 μs |       45600 B |
| ParameterInsertRoundTrip                | 1,050,771.8200 μs |   408,835.0046 μs |   106,173.1526 μs | 1,092,906.0000 μs |      183600 B |
| ParameterInsertNullRoundTrip            | 1,138,570.0200 μs |   234,828.7197 μs |    60,984.2729 μs | 1,145,944.2000 μs |       74232 B |
| ParameterSelectByNameMatrix             |     1,349.2250 μs |       555.6423 μs |        85.9863 μs |     1,334.4000 μs |       29432 B |
| ParameterSelectByIdMatrix               |     1,921.8700 μs |     1,994.4177 μs |       517.9439 μs |     1,630.4500 μs |       29648 B |
| ParameterRoundTripMatrix                | 1,004,787.4600 μs |   489,630.3326 μs |   127,155.4428 μs |   958,000.3000 μs |       74400 B |
| ParameterTypeMatrix                     |   551,324.7000 μs |    95,905.9992 μs |    14,841.5595 μs |   550,807.8000 μs |      103112 B |
| ParameterDateCurrencyMatrix             |   533,813.2600 μs |    37,847.5601 μs |     9,828.8912 μs |   536,851.6000 μs |       46296 B |
| SelectParameterByName                   |     1,857.9000 μs |       454.6734 μs |        70.3612 μs |     1,858.1500 μs |       29432 B |
| SelectParameterById                     |     2,273.6200 μs |     2,188.7712 μs |       568.4169 μs |     2,169.9000 μs |       29648 B |
| SelectParameterRoundTripMatrix          |   455,678.8500 μs |    64,179.3917 μs |     9,931.8319 μs |   458,212.8500 μs |       74192 B |
| SelectParameterTypeMatrix               |   451,493.3000 μs |    53,717.5829 μs |    13,950.2857 μs |   451,069.2000 μs |      103112 B |
| SelectParameterDateCurrencyMatrix       |   493,903.7800 μs |   114,504.3060 μs |    29,736.4047 μs |   496,821.9000 μs |       46504 B |
| TypedFieldStorageMatrix                 |   477,508.0600 μs |    73,420.1476 μs |    19,066.9792 μs |   474,818.1000 μs |      313560 B |
| TypedFieldFunctionMatrix                |   383,058.3500 μs |    66,492.8202 μs |    10,289.8375 μs |   385,629.1000 μs |      124280 B |
| TypedFieldCalculationMatrix             |   385,164.5800 μs |    85,502.4291 μs |    22,204.7094 μs |   389,992.4000 μs |      118304 B |
| TypedFieldAndFunctionBlend              |   407,411.9500 μs |    87,344.9197 μs |    13,516.7230 μs |   405,608.4000 μs |      254720 B |
| TypedFieldCompoundPredicateMatrix       |   400,901.4800 μs |    68,148.9326 μs |    17,698.0614 μs |   404,480.0000 μs |       40376 B |
| TypedFieldCastCalculationMatrix         |   475,476.5400 μs |   171,140.2446 μs |    44,444.5781 μs |   484,876.2000 μs |      125568 B |
| CastCalculationMatrix                   |   467,210.1600 μs |    67,514.6077 μs |    17,533.3293 μs |   461,616.5000 μs |      125568 B |
| TypedFieldNullComparisonMatrix          |   530,143.5400 μs |    72,670.2860 μs |    18,872.2425 μs |   531,335.2000 μs |      106080 B |
| NullComparisonMatrix                    |   527,221.0600 μs |   156,955.4506 μs |    40,760.8322 μs |   516,184.3000 μs |      106080 B |
| TypedFieldTextLengthMatrix              |   537,899.6400 μs |   145,582.6148 μs |    37,807.3428 μs |   526,570.9000 μs |      111072 B |
| TextLengthMatrix                        |   613,113.6600 μs |   472,218.5650 μs |   122,633.6620 μs |   536,650.2000 μs |      111072 B |
| TypedFieldTextCaseMatrix                |   537,994.8250 μs |   102,483.3495 μs |    15,859.4117 μs |   544,674.5500 μs |      131616 B |
| TextCaseMatrix                          |   591,799.1200 μs |   274,394.9054 μs |    71,259.4857 μs |   566,767.6000 μs |      131616 B |
| TypedFieldPredicateMatrix               |   564,286.9600 μs |    66,566.1106 μs |    17,287.0076 μs |   559,261.7000 μs |       89760 B |
| StoredProcedureCall                     |         3.8600 μs |         3.2628 μs |         0.8473 μs |         4.0000 μs |             - |
| SequenceNextValue                       |    26,115.6250 μs |    16,514.6107 μs |     2,555.6543 μs |    26,834.5000 μs |       47712 B |
| SequenceNextValues                      |    24,386.1800 μs |    11,139.3086 μs |     2,892.8431 μs |    22,758.3000 μs |       47712 B |
| SequenceCurrentValue                    |    25,836.0750 μs |    17,185.2374 μs |     2,659.4345 μs |    25,901.3000 μs |       86480 B |
| SequenceInsertRoundTrip                 |   578,857.6000 μs |    88,670.2649 μs |    23,027.3863 μs |   573,963.6000 μs |       84024 B |
| SequenceInsertExpression                |   664,404.8000 μs |   502,154.6167 μs |   130,407.9596 μs |   601,091.0000 μs |       45032 B |
| SequenceSelectProjection                |    23,824.0200 μs |    11,642.1860 μs |     3,023.4387 μs |    23,308.1000 μs |       28472 B |
| SequenceExpressionFilter                |   531,543.7000 μs |    59,611.8267 μs |    15,481.0021 μs |   537,937.3000 μs |       58008 B |
| SequenceCaseWhereMatrix                 |    25,717.5000 μs |     6,075.0371 μs |     1,577.6678 μs |    25,086.3000 μs |       73424 B |
| SequenceTemporalMatrix                  |    28,197.8400 μs |    14,573.8376 μs |     3,784.7794 μs |    27,891.3000 μs |       72520 B |
| SequenceJoinAggregate                   | 1,036,156.7750 μs |    44,344.6812 μs |     6,862.3885 μs | 1,036,270.5000 μs |      234096 B |
| ExecutionPlan                           |     2,188.7300 μs |     1,157.8426 μs |       300.6881 μs |     2,323.2500 μs |       21720 B |
| ExecutionPlanSelect                     |     2,534.1750 μs |       701.2836 μs |       108.5244 μs |     2,540.8500 μs |       21720 B |
| ExecutionPlanJoin                       |     2,060.5200 μs |     1,379.1299 μs |       358.1557 μs |     1,914.6000 μs |       22200 B |
| ExecutionPlanDml                        |     5,393.9250 μs |     1,743.2372 μs |       269.7679 μs |     5,323.7500 μs |        3920 B |
| DebugTraceSelect                        |     1,839.3900 μs |     1,011.8755 μs |       262.7809 μs |     1,876.7500 μs |       22176 B |
| DebugTraceBatch                         |    17,438.4400 μs |    12,299.2205 μs |     3,194.0685 μs |    17,700.9000 μs |       11968 B |
| DebugTraceJson                          |        19.4800 μs |        56.0003 μs |        14.5431 μs |        10.7000 μs |         960 B |
| LastExecutionPlansHistory               |     2,744.5000 μs |       485.3225 μs |       126.0367 μs |     2,736.0000 μs |       41224 B |
| ParseStringAggregateWithinGroup         |         9.1000 μs |         5.5588 μs |         0.8602 μs |         9.0000 μs |        1144 B |
| Upsert                                  |   587,757.3300 μs |    54,012.8210 μs |    14,026.9581 μs |   593,418.7500 μs |       39624 B |
| MergeInsertThenUpdate                   |         3.4750 μs |         4.2333 μs |         0.6551 μs |         3.7500 μs |             - |
| UpsertInsertThenUpdate                  |   556,901.9600 μs |    96,671.6343 μs |    25,105.3165 μs |   544,272.2000 μs |       59536 B |
| StringAggregate                         |     1,741.7600 μs |       917.5782 μs |       238.2921 μs |     1,631.3000 μs |       22120 B |
| DateScalar                              |     1,786.6500 μs |     1,588.5439 μs |       245.8289 μs |     1,863.4000 μs |       21824 B |
| ScalarTemporalMatrix                    |     6,181.0000 μs |     2,127.7923 μs |       552.5809 μs |     6,471.7000 μs |      101120 B |
| MathFunctions                           |     3,749.6800 μs |     1,034.9522 μs |       268.7738 μs |     3,607.2000 μs |      138840 B |
| MathLogBaseFunction                     |         7.5400 μs |         4.7909 μs |         1.2442 μs |         7.7000 μs |             - |
| MathLog2Function                        |         4.1250 μs |        16.9281 μs |         2.6196 μs |         3.7500 μs |             - |
| MathPiFunction                          |         4.6400 μs |         7.9130 μs |         2.0550 μs |         4.3000 μs |             - |
| MathRandFunction                        |     4,213.5200 μs |       731.4224 μs |       189.9481 μs |     4,283.6000 μs |      146280 B |
| MathRemainderFunction                   |         1.3500 μs |         1.6262 μs |         0.2517 μs |         1.3000 μs |             - |
| MathTruncFunction                       |         2.8200 μs |         9.8452 μs |         2.5568 μs |         1.2000 μs |             - |
| MathCotFunction                         |     4,202.2250 μs |       879.0362 μs |       136.0318 μs |     4,251.0000 μs |      147656 B |
| MySqlUtilityMathFunctions               |         6.1750 μs |         4.0312 μs |         0.6238 μs |         6.1000 μs |             - |
| GreatestLeastModFunctions               |         3.9000 μs |         4.3904 μs |         1.1402 μs |         4.3000 μs |             - |
| Db2AliasMathFunctions                   |     3,614.7250 μs |       315.3916 μs |        48.8072 μs |     3,629.6500 μs |      149336 B |
| FirebirdAliasMathFunctions              |         2.9750 μs |        10.7144 μs |         1.6581 μs |         3.7000 μs |             - |
| MathTranscendentalFunctions             |    15,959.6600 μs |     4,339.4571 μs |     1,126.9432 μs |    15,967.9000 μs |      158304 B |
| SqlServerMetadataFunctions              |       182.1600 μs |        55.8938 μs |        14.5154 μs |       183.5000 μs |       25144 B |
| ScopeIdentity                           |       135.9000 μs |        75.8117 μs |        19.6881 μs |       145.4000 μs |       24720 B |
| SqlServerSystemFunctions                |       130.1100 μs |       147.0459 μs |        38.1873 μs |       108.6500 μs |       25056 B |
| SqlServerSpecialFunctions               |       135.7600 μs |        66.2633 μs |        17.2084 μs |       133.7000 μs |       24792 B |
| SqlServerContextFunctions               |        96.8750 μs |        41.7632 μs |         6.4629 μs |        96.3500 μs |       24824 B |
| SqlServerTransactionStateFunctions      |       111.5100 μs |       110.8700 μs |        28.7926 μs |       108.6500 μs |       24864 B |
| SqlServerSessionFunctions               |       168.4600 μs |        53.8324 μs |        13.9801 μs |       172.1000 μs |       24984 B |
| StringBasicFunctions                    |       169.7750 μs |       140.4532 μs |        21.7353 μs |       168.7500 μs |       24752 B |
| StringUtilityFunctions                  |       142.5250 μs |       119.4348 μs |        18.4827 μs |       143.5000 μs |       24832 B |
| StringMetadataFunctions                 |       162.0400 μs |        67.7284 μs |        17.5889 μs |       165.3000 μs |       24800 B |
| StringEscape                            |         2.9000 μs |         9.1539 μs |         1.4166 μs |         3.4500 μs |             - |
| Translate                               |        15.4250 μs |         4.9319 μs |         0.7632 μs |        15.3000 μs |             - |
| FormatMessage                           |         3.0250 μs |         8.4151 μs |         1.3022 μs |         2.6500 μs |             - |
| IsJson                                  |        10.3000 μs |         7.7003 μs |         1.1916 μs |        10.6500 μs |             - |
| Format                                  |         4.4750 μs |         1.7795 μs |         0.2754 μs |         4.4500 μs |             - |
| ParseFamily                             |       189.7600 μs |       163.5650 μs |        42.4773 μs |       170.4000 μs |       24696 B |
| Soundex                                 |       170.8000 μs |        28.3298 μs |         4.3841 μs |       171.3500 μs |       24672 B |
| Compression                             |       152.1600 μs |        58.4598 μs |        15.1818 μs |       149.0000 μs |       24712 B |
| ApproxCountDistinct                     |       142.4750 μs |       133.9149 μs |        20.7235 μs |       149.4000 μs |       24872 B |
| PercentileAggregateFunctions            |         5.9000 μs |         5.6919 μs |         1.4782 μs |         6.7000 μs |             - |
| SqlServerAggregateFunctions             |       208.7100 μs |       237.9919 μs |        61.8057 μs |       174.8500 μs |       25000 B |
| StringAggregateOrdered                  |     1,514.7500 μs |     1,613.1571 μs |       249.6379 μs |     1,451.9000 μs |       22120 B |
| StringAggregateDistinct                 |     1,655.0400 μs |       492.5373 μs |       127.9104 μs |     1,651.0000 μs |       22288 B |
| StringAggregateCustomSeparator          |     1,807.7000 μs |     1,251.2228 μs |       193.6281 μs |     1,798.6500 μs |       22120 B |
| StringAggregateLargeGroup               |     1,147.9800 μs |       465.7706 μs |       120.9592 μs |     1,086.6000 μs |       22176 B |
| StringAggregateSummaryMatrix            |     5,094.3500 μs |     2,897.7511 μs |       448.4302 μs |     5,256.4500 μs |       81008 B |
| StringAggregateGroupCaseMatrix          |     1,944.3100 μs |     1,189.2578 μs |       308.8465 μs |     2,002.8500 μs |       50120 B |
| StringAggregationSummaryMatrix          |     6,083.3600 μs |     5,230.3615 μs |     1,358.3083 μs |     5,625.3000 μs |       81008 B |
| StringAggregationGroupCaseMatrix        |     2,668.0200 μs |     3,555.4439 μs |       923.3375 μs |     2,320.3000 μs |       50120 B |
| StringAggregationVariants               |     7,800.4500 μs |     4,797.8665 μs |     1,245.9907 μs |     7,477.9500 μs |      102632 B |
| SequenceNextValue                       |    23,442.8500 μs |    11,751.7401 μs |     1,818.5948 μs |    24,097.0500 μs |       47712 B |
| ParseJsonExtract                        |         6.1500 μs |         6.0734 μs |         0.9399 μs |         6.0500 μs |         800 B |
| JsonInsertCast                          |     2,330.1000 μs |     1,131.6637 μs |       293.8895 μs |     2,263.7000 μs |       21712 B |
| JsonInsertCastReturnsNull               |     2,611.7000 μs |     1,367.1917 μs |       355.0553 μs |     2,597.7000 μs |       21712 B |
| JsonScalarRead                          |     2,630.2800 μs |       602.8731 μs |       156.5642 μs |     2,645.0000 μs |       21880 B |
| JsonPathRead                            |     2,550.1800 μs |     1,192.9774 μs |       309.8125 μs |     2,602.0000 μs |       21952 B |
| JsonMissingPathRead                     |     3,079.3800 μs |       837.7055 μs |       217.5494 μs |     3,079.3000 μs |       21656 B |
| JsonMissingPathReturnsNull              |     2,622.7250 μs |     1,459.5377 μs |       225.8651 μs |     2,663.7000 μs |       21656 B |
| JsonQueryRootFragment                   |     1,815.5500 μs |     1,483.5465 μs |       229.5805 μs |     1,835.7000 μs |       22048 B |
| JsonModifyReplace                       |         1.7750 μs |         4.2661 μs |         0.6602 μs |         1.8000 μs |             - |
| JsonTypedFieldMatrix                    |   577,331.8800 μs |    46,888.7833 μs |    12,176.8682 μs |   584,433.9000 μs |      138056 B |
| JsonEachFromArray                       |         3.6750 μs |         5.8367 μs |         0.9032 μs |         3.8000 μs |             - |
| JsonEachFromObject                      |         2.3750 μs |         8.9753 μs |         1.3889 μs |         2.2500 μs |             - |
| JsonTreeStructure                       |         3.6250 μs |         9.3103 μs |         1.4408 μs |         4.1500 μs |             - |
| OpenJsonArray                           |         2.8000 μs |         9.7716 μs |         1.5122 μs |         2.8500 μs |             - |
| CreateTableWithFK                       | 1,142,574.5750 μs |    10,143.3982 μs |     1,569.7021 μs | 1,142,710.9000 μs |       20656 B |
| CreateTableWithFKInsert                 | 1,139,561.3500 μs |    73,182.9120 μs |    11,325.1366 μs | 1,140,027.5000 μs |       20768 B |
| InsertInTableWithFK                     | 1,163,931.7400 μs |    91,099.6030 μs |    23,658.2777 μs | 1,166,370.5000 μs |       20976 B |
| DropTable                               |   524,597.7700 μs |    72,368.3232 μs |    18,793.8238 μs |   526,692.5500 μs |        6368 B |
| TempTableCreateAndUse                   |    28,937.9800 μs |    23,018.3947 μs |     5,977.8040 μs |    25,648.3000 μs |       37632 B |
| TempTableCrossConnectionIsolation       |    10,673.0000 μs |       396.8233 μs |        61.4088 μs |    10,689.8500 μs |       47920 B |
| ResetVolatileData                       |    12,029.4400 μs |     3,505.5230 μs |       910.3732 μs |    11,582.4000 μs |       21168 B |
| ResetAllVolatileData                    |    13,903.7800 μs |       475.3455 μs |       123.4457 μs |    13,916.3000 μs |       21168 B |
| ConnectionReopenAfterClose              |    21,641.5700 μs |    13,073.1851 μs |     3,395.0647 μs |    22,340.5500 μs |       20120 B |
| FluentSchemaBuild                       |         4.9400 μs |         9.3556 μs |         2.4296 μs |         4.1000 μs |         216 B |
| FluentSeed100                           |        13.5000 μs |        24.1325 μs |         3.7345 μs |        14.4000 μs |        8576 B |
| FluentSeed1000                          |        49.5250 μs |        51.5540 μs |         7.9780 μs |        49.5500 μs |       80576 B |
| FluentScenarioCompose                   |        12.5200 μs |        19.2097 μs |         4.9887 μs |        14.2000 μs |        1856 B |
| SchemaSnapshotExport                    |        14.8000 μs |        24.6336 μs |         6.3973 μs |        15.8000 μs |         264 B |
| SchemaSnapshotToJson                    |        25.2000 μs |        53.2791 μs |         8.2450 μs |        27.3500 μs |       16752 B |
| SchemaSnapshotLoadJson                  |        16.5500 μs |        23.1462 μs |         3.5819 μs |        17.5500 μs |         992 B |
| SchemaSnapshotApply                     |        20.4400 μs |        20.2307 μs |         5.2539 μs |        19.3000 μs |         264 B |
| SchemaSnapshotRoundTrip                 |        45.3800 μs |        70.4728 μs |        18.3016 μs |        53.5000 μs |       17984 B |
| SchemaSnapshotCompare                   |        60.0100 μs |       135.4088 μs |        35.1652 μs |        53.0500 μs |       21264 B |
| TemporalCurrentTimestamp                |     1,609.3400 μs |     1,153.2600 μs |       299.4980 μs |     1,513.0000 μs |       21824 B |
| TemporalDateAdd                         |     1,585.5800 μs |       373.0984 μs |        96.8925 μs |     1,532.5000 μs |       21736 B |
| TemporalNowWhere                        |     1,745.1000 μs |       251.8554 μs |        38.9749 μs |     1,743.6000 μs |       21888 B |
| TemporalNowOrderBy                      |     2,405.3000 μs |     1,605.4147 μs |       416.9211 μs |     2,416.6000 μs |       22040 B |
| TemporalFieldMatrix                     |   570,396.3500 μs |    22,584.0267 μs |     5,865.0000 μs |   571,049.7500 μs |      105488 B |
| TemporalComparisonMatrix                |   544,463.9000 μs |    27,739.7268 μs |     7,203.9190 μs |   541,351.6000 μs |       83736 B |
| TemporalArithmeticMatrix                |   556,167.9000 μs |    95,742.5327 μs |    24,864.0318 μs |   550,686.1000 μs |       93912 B |
| TemporalDateTrunc                       |         4.4500 μs |        14.3722 μs |         2.2241 μs |         4.9500 μs |             - |
| TemporalTimeZoneOffset                  |         3.5000 μs |         9.4825 μs |         1.4674 μs |         4.2000 μs |             - |
| TemporalFromParts                       |         3.7800 μs |         6.1272 μs |         1.5912 μs |         3.6000 μs |             - |
| TemporalEndOfMonth                      |         6.3200 μs |        12.7520 μs |         3.3116 μs |         7.0000 μs |             - |
| TemporalDateDiffBig                     |         5.7250 μs |         5.4418 μs |         0.8421 μs |         5.7500 μs |             - |
| SavepointCreate                         |     2,039.5000 μs |       752.2943 μs |       116.4184 μs |     2,058.4500 μs |        3680 B |
| RollbackToSavepoint                     |   552,111.5600 μs |    33,850.3571 μs |     8,790.8303 μs |   551,838.3000 μs |       43648 B |
| ReleaseSavepoint                        |     3,027.2600 μs |     1,639.5944 μs |       425.7975 μs |     3,147.9000 μs |        6008 B |
| NestedSavepointFlow                     |   547,488.4000 μs |    41,124.3335 μs |     6,364.0361 μs |   545,910.2500 μs |       51304 B |
| TransactionCommit                       |   528,232.9700 μs |    52,918.3508 μs |    13,742.7277 μs |   526,564.1500 μs |       35784 B |
| TransactionRollback                     |   552,317.8400 μs |    74,316.5213 μs |    19,299.7646 μs |   548,543.1000 μs |       35784 B |
| TransactionalUpdateDeleteCommit         |   538,468.4000 μs |    58,703.7940 μs |    15,245.1889 μs |   529,670.4000 μs |       60608 B |
| ParameterTransactionCommit              |   547,257.4800 μs |    97,773.7997 μs |    25,391.5453 μs |   554,462.6000 μs |      164400 B |
| ParameterTransactionRollback            |   556,453.5400 μs |   121,509.0072 μs |    31,555.5034 μs |   548,202.7000 μs |       91256 B |
| TempTableRollback                       |     2,524.5250 μs |     1,462.0297 μs |       226.2507 μs |     2,619.2000 μs |       27232 B |
