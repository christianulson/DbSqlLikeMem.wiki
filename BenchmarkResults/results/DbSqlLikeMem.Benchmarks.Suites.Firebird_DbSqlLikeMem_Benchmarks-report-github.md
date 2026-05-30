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
| Method                                  | Mean [μs]      | Error [μs]      | StdDev [μs]    | Median [μs]    | Gen0      | Gen1      | Gen2      | Allocated [B] |
|---------------------------------------- |---------------:|----------------:|---------------:|---------------:|----------:|----------:|----------:|--------------:|
| CteSimple                               |    277.1600 μs |      98.8876 μs |     25.6808 μs |    284.3000 μs |         - |         - |         - |       60192 B |
| SelectCteSimple                         |    274.6750 μs |      87.1169 μs |     13.4814 μs |    273.0000 μs |         - |         - |         - |       60192 B |
| WindowRowNumber                         |    322.0400 μs |     195.5167 μs |     50.7751 μs |    329.1000 μs |         - |         - |         - |       68832 B |
| WindowLag                               |    308.9250 μs |     273.7593 μs |     42.3646 μs |    318.0500 μs |         - |         - |         - |       74160 B |
| SelectExistsPredicate                   |    394.8750 μs |     263.1738 μs |     40.7264 μs |    405.1000 μs |         - |         - |         - |      143592 B |
| SelectNotExistsPredicate                |    445.4000 μs |     221.0214 μs |     57.3986 μs |    431.4000 μs |         - |         - |         - |      140112 B |
| SelectLeftJoinAntiJoin                  |    364.6750 μs |     213.4038 μs |     33.0245 μs |    354.5000 μs |         - |         - |         - |      209384 B |
| SelectCorrelatedCount                   |    657.2000 μs |     198.8644 μs |     51.6445 μs |    674.3000 μs |         - |         - |         - |      203296 B |
| SelectScalarCaseMatrix                  |    932.1200 μs |     366.9386 μs |     95.2928 μs |    898.6000 μs |         - |         - |         - |      351904 B |
| GroupByHaving                           |    492.7400 μs |     351.6111 μs |     91.3123 μs |    517.9000 μs |         - |         - |         - |      201912 B |
| SelectGroupByHaving                     |    473.5600 μs |     308.3483 μs |     80.0771 μs |    488.7000 μs |         - |         - |         - |      201912 B |
| UnionAllProjection                      |    390.9800 μs |     116.6842 μs |     30.3025 μs |    377.6000 μs |         - |         - |         - |       98984 B |
| SelectUnionAllProjection                |    420.3400 μs |     177.8503 μs |     46.1872 μs |    409.0000 μs |         - |         - |         - |       98984 B |
| UnionDistinctProjection                 |    459.1400 μs |     338.2916 μs |     87.8532 μs |    425.6000 μs |         - |         - |         - |      111952 B |
| SelectUnionDistinctProjection           |    415.0000 μs |     190.3444 μs |     29.4560 μs |    423.0500 μs |         - |         - |         - |      111952 B |
| DistinctProjection                      |    327.9800 μs |     169.8619 μs |     44.1126 μs |    325.1000 μs |         - |         - |         - |       56376 B |
| SelectDistinctProjection                |    246.3600 μs |     152.5163 μs |     39.6080 μs |    249.4000 μs |         - |         - |         - |       56376 B |
| MultiJoinAggregate                      |    594.6750 μs |     290.7639 μs |     44.9960 μs |    599.1500 μs |         - |         - |         - |      275144 B |
| SelectMultiJoinAggregate                |    501.8500 μs |     100.1678 μs |     15.5011 μs |    498.3500 μs |         - |         - |         - |      275144 B |
| SelectScalarSubquery                    |    253.0500 μs |     125.7667 μs |     32.6612 μs |    257.4500 μs |         - |         - |         - |       52472 B |
| SelectInSubquery                        |    503.3750 μs |     240.4667 μs |     37.2125 μs |    499.1000 μs |         - |         - |         - |      124152 B |
| SelectNotInSubquery                     |    438.3750 μs |      67.3710 μs |     10.4257 μs |    440.3000 μs |         - |         - |         - |      127000 B |
| SelectBetweenLikeOrderByMatrix          |    394.0400 μs |     365.4016 μs |     94.8936 μs |    370.2000 μs |         - |         - |         - |       82464 B |
| CrossApplyProjection                    |    589.7400 μs |     138.0939 μs |     35.8626 μs |    601.6000 μs |         - |         - |         - |      205568 B |
| SelectCrossApplyProjection              |    763.2500 μs |      99.6090 μs |     15.4146 μs |    763.9000 μs |         - |         - |         - |      205568 B |
| OuterApplyProjection                    |    535.5200 μs |     232.7494 μs |     60.4443 μs |    520.6000 μs |         - |         - |         - |      152720 B |
| SelectOuterApplyProjection              |    546.8000 μs |     135.6043 μs |     20.9849 μs |    554.6500 μs |         - |         - |         - |      152720 B |
| PagedNameProjection                     |    267.3000 μs |     184.4850 μs |     28.5493 μs |    259.4500 μs |         - |         - |         - |       69904 B |
| SelectPagedNameProjection               |    260.0750 μs |     219.2398 μs |     33.9276 μs |    265.7500 μs |         - |         - |         - |       69904 B |
| ParseSimpleSelect                       |      6.1800 μs |       4.8814 μs |      1.2677 μs |      6.1000 μs |         - |         - |         - |         360 B |
| ParseComplexJoin                        |      9.1500 μs |       1.9386 μs |      0.3000 μs |      9.2000 μs |         - |         - |         - |        2184 B |
| ParseInsertReturning                    |      8.2400 μs |       9.0001 μs |      2.3373 μs |      8.8000 μs |         - |         - |         - |        1040 B |
| ParseOnConflictDoUpdate                 |      6.0600 μs |      10.8831 μs |      2.8263 μs |      5.1000 μs |         - |         - |         - |        1616 B |
| ParseAutoDialectTopLimitFetch           |      6.1800 μs |       2.4566 μs |      0.6380 μs |      6.1000 μs |         - |         - |         - |         648 B |
| PivotCount                              |    318.0200 μs |     293.6089 μs |     76.2493 μs |    288.9000 μs |         - |         - |         - |       58416 B |
| SelectPivotCount                        |    289.5000 μs |     169.2852 μs |     26.1971 μs |    298.2000 μs |         - |         - |         - |       58416 B |
| ReturningInsert                         |    916.7250 μs |     101.3584 μs |     15.6853 μs |    916.8500 μs |         - |         - |         - |      277992 B |
| BatchReturningInsert                    |  1,015.1250 μs |     588.3743 μs |     91.0516 μs |    988.9500 μs |         - |         - |         - |      278000 B |
| ReturningUpdate                         |  1,145.0000 μs |     304.4070 μs |     47.1073 μs |  1,161.0000 μs |         - |         - |         - |      329888 B |
| MergeBasic                              |  1,190.2000 μs |     408.9022 μs |     63.2781 μs |  1,201.6000 μs |         - |         - |         - |      373488 B |
| RelationalComposite                     |  5,795.5750 μs |   1,169.7480 μs |    181.0198 μs |  5,756.6000 μs |         - |         - |         - |     2632376 B |
| SelectRelationalComposite               |  6,354.2000 μs |     816.6090 μs |    126.3711 μs |  6,338.7000 μs |         - |         - |         - |     2632376 B |
| SelectApplyProjection                   |  1,176.3600 μs |     428.9939 μs |    111.4084 μs |  1,128.0000 μs |         - |         - |         - |      357408 B |
| SelectWindowFunctions                   |    654.1500 μs |     157.5652 μs |     24.3834 μs |    653.7500 μs |         - |         - |         - |      216208 B |
| SelectScalarSubqueryCaseMatrix          |  1,051.1000 μs |     145.3330 μs |     22.4904 μs |  1,046.9500 μs |         - |         - |         - |      351904 B |
| SelectRangeAndPivot                     |  1,487.7250 μs |      46.4016 μs |      7.1807 μs |  1,488.1000 μs |         - |         - |         - |      635888 B |
| InListPredicate                         |    330.9250 μs |     120.4156 μs |     18.6344 μs |    335.1500 μs |         - |         - |         - |       69632 B |
| BetweenPredicate                        |    300.3200 μs |     152.6872 μs |     39.6524 μs |    289.0000 μs |         - |         - |         - |       63448 B |
| LikePredicate                           |    377.2750 μs |     129.9394 μs |     20.1083 μs |    380.4000 μs |         - |         - |         - |       70704 B |
| NotLikePredicate                        |    310.9000 μs |      46.7978 μs |      7.2420 μs |    312.1500 μs |         - |         - |         - |       73016 B |
| NotEqualPredicate                       |    487.4000 μs |     390.2193 μs |    101.3387 μs |    514.1000 μs |         - |         - |         - |       72376 B |
| EqualPredicate                          |    250.8500 μs |     199.2701 μs |     30.8373 μs |    245.5000 μs |         - |         - |         - |       71424 B |
| GreaterThanPredicate                    |    325.8250 μs |     277.9068 μs |     43.0064 μs |    336.5000 μs |         - |         - |         - |       63448 B |
| LessThanPredicate                       |    258.0000 μs |     160.4506 μs |     41.6685 μs |    235.8000 μs |         - |         - |         - |       63448 B |
| GreaterThanOrEqualPredicate             |    292.0250 μs |      54.0993 μs |      8.3719 μs |    291.6500 μs |         - |         - |         - |       63728 B |
| LessThanOrEqualPredicate                |    264.4200 μs |      90.1908 μs |     23.4223 μs |    251.0000 μs |         - |         - |         - |       63728 B |
| NotInSubqueryNull                       | 29,899.8500 μs | 315,800.6941 μs | 48,870.5069 μs |  7,785.7000 μs | 5000.0000 | 5000.0000 | 1000.0000 | 12683865760 B |
| SelectInListPredicate                   |    466.7600 μs |     359.4047 μs |     93.3363 μs |    474.9000 μs |         - |         - |         - |       69632 B |
| SelectBetweenPredicate                  |    338.2750 μs |     180.8167 μs |     27.9816 μs |    329.8500 μs |         - |         - |         - |       63448 B |
| SelectLikePredicate                     |    474.6600 μs |     458.5762 μs |    119.0908 μs |    442.4000 μs |         - |         - |         - |       70704 B |
| SelectNotLikePredicate                  |    335.2000 μs |     162.4510 μs |     25.1395 μs |    329.3500 μs |         - |         - |         - |       73016 B |
| SelectNotEqualPredicate                 |    368.1400 μs |     118.9882 μs |     30.9009 μs |    367.0000 μs |         - |         - |         - |       72376 B |
| SelectEqualPredicate                    |    324.5200 μs |     152.2635 μs |     39.5423 μs |    319.0000 μs |         - |         - |         - |       71424 B |
| SelectGreaterThanPredicate              |    291.0200 μs |     208.2870 μs |     54.0915 μs |    298.4000 μs |         - |         - |         - |       63448 B |
| SelectLessThanPredicate                 |    280.1000 μs |     206.3157 μs |     53.5795 μs |    279.1000 μs |         - |         - |         - |       63448 B |
| SelectGreaterThanOrEqualPredicate       |    299.1400 μs |     158.0415 μs |     41.0429 μs |    289.0000 μs |         - |         - |         - |       63728 B |
| SelectLessThanOrEqualPredicate          |    323.8000 μs |     231.0818 μs |     60.0112 μs |    299.5000 μs |         - |         - |         - |       63728 B |
| SelectNotInSubqueryNull                 | 27,702.1250 μs | 294,097.0517 μs | 45,511.8442 μs |  7,081.4000 μs | 3000.0000 | 3000.0000 | 2000.0000 | 12683864672 B |
| SelectBetweenLikeOrderBy                |    469.2400 μs |     375.3743 μs |     97.4835 μs |    451.8000 μs |         - |         - |         - |       82464 B |
| CteMaterializedHint                     |      3.1000 μs |       6.2920 μs |      1.6340 μs |      3.8000 μs |         - |         - |         - |             - |
| SelectCteMaterializedHint               |      2.4000 μs |       6.7907 μs |      1.7635 μs |      1.5000 μs |         - |         - |         - |             - |
| DistinctOnProjection                    |      3.7750 μs |       6.6817 μs |      1.0340 μs |      3.8000 μs |         - |         - |         - |             - |
| SelectDistinctOnProjection              |      3.0600 μs |       4.4955 μs |      1.1675 μs |      3.6000 μs |         - |         - |         - |             - |
| OrderByNameMatrix                       |    298.2500 μs |     301.3816 μs |     78.2678 μs |    286.9500 μs |         - |         - |         - |       65928 B |
| SelectOrderByName                       |    230.5800 μs |     114.9878 μs |     29.8620 μs |    219.3000 μs |         - |         - |         - |       65928 B |
| SelectOrderByNameMatrix                 |    319.3400 μs |     186.1484 μs |     48.3421 μs |    305.4000 μs |         - |         - |         - |       65928 B |
| OrderByOrdinalMatrix                    |    281.1500 μs |     114.3151 μs |     17.6904 μs |    278.3500 μs |         - |         - |         - |       73200 B |
| SelectOrderByOrdinal                    |    287.2750 μs |     168.1669 μs |     26.0240 μs |    281.3500 μs |         - |         - |         - |       73200 B |
| SelectOrderByOrdinalMatrix              |    266.9800 μs |     104.5141 μs |     27.1420 μs |    256.7000 μs |         - |         - |         - |       73200 B |
| OrderByNameDescendingMatrix             |    268.7500 μs |     117.4169 μs |     18.1704 μs |    263.6500 μs |         - |         - |         - |       66472 B |
| SelectOrderByNameDescending             |    225.6500 μs |     246.1130 μs |     38.0863 μs |    210.5000 μs |         - |         - |         - |       66472 B |
| SelectOrderByNameDescendingMatrix       |    260.3000 μs |      90.6692 μs |     14.0312 μs |    255.4500 μs |         - |         - |         - |       66472 B |
| NamePaginationMatrix                    |    407.7200 μs |     220.1111 μs |     57.1622 μs |    411.7000 μs |         - |         - |         - |      101016 B |
| SelectNamePaginationMatrix              |    507.8000 μs |     332.8725 μs |     86.4459 μs |    460.0000 μs |         - |         - |         - |      101016 B |
| GroupByNameInitialMatrix                |  1,198.8250 μs |     185.5528 μs |     28.7145 μs |  1,204.8500 μs |         - |         - |         - |      331784 B |
| SelectGroupByNameInitialMatrix          |  1,188.3250 μs |     139.4127 μs |     21.5743 μs |  1,179.5500 μs |         - |         - |         - |      331768 B |
| GroupByNameHavingMatrix                 |    499.4700 μs |     182.7339 μs |     47.4554 μs |    511.7500 μs |         - |         - |         - |      100664 B |
| SelectGroupByNameHaving                 |    377.4200 μs |     172.6891 μs |     44.8468 μs |    373.3000 μs |         - |         - |         - |      100664 B |
| SelectGroupByNameHavingMatrix           |    405.8000 μs |     206.9428 μs |     53.7424 μs |    378.8000 μs |         - |         - |         - |      100664 B |
| GroupByOrdinalMatrix                    |    435.1500 μs |     109.3490 μs |     16.9219 μs |    434.6500 μs |         - |         - |         - |      147984 B |
| SelectGroupByOrdinal                    |    473.4750 μs |     342.6241 μs |     53.0215 μs |    469.6500 μs |         - |         - |         - |      147984 B |
| SelectGroupByOrdinalMatrix              |    474.7250 μs |     158.4671 μs |     24.5230 μs |    464.1500 μs |         - |         - |         - |      147984 B |
| DistinctOrderByOrdinalMatrix            |    292.1250 μs |     176.7212 μs |     27.3478 μs |    297.5000 μs |         - |         - |         - |       74224 B |
| SelectDistinctOrderByOrdinal            |    247.3800 μs |     184.9926 μs |     48.0420 μs |    218.5000 μs |         - |         - |         - |       74224 B |
| SelectDistinctOrderByOrdinalMatrix      |    321.9800 μs |     235.5278 μs |     61.1658 μs |    337.0000 μs |         - |         - |         - |       74224 B |
| DistinctLikeOrderByOrdinalMatrix        |    329.4000 μs |     103.5566 μs |     26.8933 μs |    319.3000 μs |         - |         - |         - |       87576 B |
| SelectDistinctLikeOrderByOrdinal        |    376.0800 μs |     206.7418 μs |     53.6902 μs |    389.2000 μs |         - |         - |         - |       87576 B |
| SelectDistinctLikeOrderByOrdinalMatrix  |    336.0800 μs |     150.3881 μs |     39.0553 μs |    334.1000 μs |         - |         - |         - |       87576 B |
| JoinTypedExpressionMatrix               |  1,170.9000 μs |     207.9787 μs |     32.1849 μs |  1,172.2000 μs |         - |         - |         - |      426120 B |
| JoinNullAggregateMatrix                 |  1,073.5250 μs |     207.3163 μs |     32.0824 μs |  1,070.8500 μs |         - |         - |         - |      426400 B |
| JoinCastNullMatrix                      |  1,019.5750 μs |     279.6394 μs |     43.2745 μs |  1,010.2500 μs |         - |         - |         - |      397888 B |
| JoinCastTextComparisonMatrix            |  1,113.7000 μs |     324.3013 μs |     50.1860 μs |  1,089.9500 μs |         - |         - |         - |      435136 B |
| JoinHavingCastMatrix                    |  1,460.2750 μs |     451.0825 μs |     69.8055 μs |  1,456.2500 μs |         - |         - |         - |      421208 B |
| JoinLengthNumericMatrix                 |  1,177.1750 μs |     309.7207 μs |     47.9296 μs |  1,183.7500 μs |         - |         - |         - |      467216 B |
| JoinTextCaseLengthMatrix                |  1,138.2500 μs |     301.0577 μs |     46.5890 μs |  1,144.0500 μs |         - |         - |         - |      438144 B |
| JoinDistinctCaseMatrix                  |    774.2750 μs |     431.4904 μs |     66.7736 μs |    755.6000 μs |         - |         - |         - |      345264 B |
| JoinDistinctHavingMatrix                |    888.0250 μs |     133.6496 μs |     20.6824 μs |    880.4000 μs |         - |         - |         - |      406808 B |
| SelectJoinTypedExpressionMatrix         |  1,295.9250 μs |     360.7084 μs |     55.8200 μs |  1,294.2000 μs |         - |         - |         - |      426120 B |
| SelectJoinNullAggregateMatrix           |  1,105.5250 μs |     263.0722 μs |     40.7107 μs |  1,111.1000 μs |         - |         - |         - |      426400 B |
| SelectJoinCastNullMatrix                |  1,076.9600 μs |     445.9480 μs |    115.8113 μs |  1,039.6000 μs |         - |         - |         - |      397888 B |
| SelectJoinCastTextComparisonMatrix      |  1,120.9500 μs |      67.1684 μs |     10.3944 μs |  1,120.1500 μs |         - |         - |         - |      435136 B |
| SelectJoinHavingCastMatrix              |  1,294.4750 μs |     286.5649 μs |     44.3462 μs |  1,281.7500 μs |         - |         - |         - |      421208 B |
| SelectJoinLengthNumericMatrix           |  1,298.6400 μs |     687.1121 μs |    178.4408 μs |  1,220.5000 μs |         - |         - |         - |      467216 B |
| SelectJoinTextCaseLengthMatrix          |  1,206.0000 μs |     476.5144 μs |     73.7411 μs |  1,215.3000 μs |         - |         - |         - |      438144 B |
| SelectJoinDistinctCaseMatrix            |    714.3000 μs |     304.0914 μs |     47.0585 μs |    707.6500 μs |         - |         - |         - |      345264 B |
| SelectJoinDistinctHavingMatrix          |    944.2000 μs |     209.0458 μs |     32.3501 μs |    945.7000 μs |         - |         - |         - |      406808 B |
| SelectJoinTemporalMatrix                |    980.4200 μs |     343.0947 μs |     89.1006 μs |    968.6000 μs |         - |         - |         - |      348544 B |
| SelectJoinWindowMatrix                  |    791.6000 μs |     171.1399 μs |     26.4841 μs |    797.6500 μs |         - |         - |         - |      322080 B |
| SelectJoinWindowTemporalMatrix          |    991.0750 μs |     208.7148 μs |     32.2989 μs |    996.3000 μs |         - |         - |         - |      376528 B |
| SelectJoinWindowAggregateTemporalMatrix |  1,305.5750 μs |     183.1921 μs |     28.3492 μs |  1,303.9000 μs |         - |         - |         - |      489832 B |
| StringSplitProjection                   |      2.3700 μs |       4.4190 μs |      1.1476 μs |      2.3500 μs |         - |         - |         - |             - |
| SelectStringSplitFunction               |      3.4600 μs |       2.7580 μs |      0.7162 μs |      3.2000 μs |         - |         - |         - |             - |
| ForJsonPathProjection                   |      2.6300 μs |       3.3169 μs |      0.8614 μs |      2.8500 μs |         - |         - |         - |             - |
| SelectForJsonPath                       |      3.5800 μs |       7.6695 μs |      1.9917 μs |      3.7000 μs |         - |         - |         - |             - |
| JoinWindowTemporalMatrix                |  1,165.9200 μs |     551.9376 μs |    143.3364 μs |  1,081.5000 μs |         - |         - |         - |      376528 B |
| JoinTemporalMatrix                      |    958.1250 μs |     355.2184 μs |     54.9704 μs |    950.3000 μs |         - |         - |         - |      348544 B |
| JoinWindowMatrix                        |    812.3500 μs |     233.2951 μs |     36.1027 μs |    820.6500 μs |         - |         - |         - |      322080 B |
| JoinWindowAggregateTemporalMatrix       |  1,623.4250 μs |     185.7065 μs |     28.7383 μs |  1,625.3000 μs |         - |         - |         - |      489832 B |
| ApplyTemporalComposite                  |  2,793.3800 μs |   1,418.5168 μs |    368.3843 μs |  2,708.3000 μs |         - |         - |         - |      979464 B |
| SelectApplyTemporalComposite            |  5,064.5500 μs |   2,365.4206 μs |    366.0515 μs |  5,018.4500 μs |         - |         - |         - |      979464 B |
| ApplyWindowTemporalComposite            |  3,269.1500 μs |     801.0818 μs |    123.9683 μs |  3,262.1500 μs |         - |         - |         - |     1055240 B |
| SelectApplyWindowTemporalComposite      |  2,931.4250 μs |     906.3236 μs |    140.2546 μs |  2,942.2500 μs |         - |         - |         - |     1055240 B |
| PartitionPruningSelect                  |    432.0600 μs |     216.6798 μs |     56.2711 μs |    408.0000 μs |         - |         - |         - |       90120 B |
| SelectPartitionPruning                  |    347.8500 μs |     250.1730 μs |     64.9691 μs |    309.1500 μs |         - |         - |         - |       90120 B |
| WindowLead                              |    376.0250 μs |     155.8303 μs |     24.1149 μs |    379.5500 μs |         - |         - |         - |       74192 B |
| WindowRankDenseRank                     |  1,022.7500 μs |     529.0110 μs |     81.8650 μs |  1,061.0500 μs |         - |         - |         - |      198952 B |
| WindowFirstLastValue                    |    743.4800 μs |      77.2711 μs |     20.0671 μs |    752.9000 μs |         - |         - |         - |      135536 B |
| WindowNtile                             |    420.4600 μs |     234.0261 μs |     60.7758 μs |    424.7000 μs |         - |         - |         - |      107848 B |
| WindowPercentRankCumeDist               |  1,017.6500 μs |     193.7293 μs |     29.9798 μs |  1,022.0500 μs |         - |         - |         - |      282144 B |
| WindowNthValue                          |    331.2000 μs |     157.8494 μs |     24.4274 μs |    320.7500 μs |         - |         - |         - |      109504 B |
| SelectWindowRankDenseRank               |    971.6600 μs |     630.3487 μs |    163.6996 μs |    879.3000 μs |         - |         - |         - |      198952 B |
| SelectWindowFirstLastValue              |    555.9600 μs |     210.5825 μs |     54.6876 μs |    543.4000 μs |         - |         - |         - |      135536 B |
| SelectWindowNtile                       |    399.1750 μs |      72.1921 μs |     11.1718 μs |    400.4500 μs |         - |         - |         - |      107848 B |
| SelectWindowPercentRankCumeDist         |  1,281.6250 μs |     452.6381 μs |     70.0462 μs |  1,312.5500 μs |         - |         - |         - |      282144 B |
| SelectWindowNthValue                    |    393.1000 μs |     174.1791 μs |     26.9544 μs |    381.7000 μs |         - |         - |         - |      109504 B |
| InsertBatch10                           |  1,913.5800 μs |     503.7191 μs |    130.8142 μs |  1,960.1000 μs |         - |         - |         - |      576280 B |
| BatchInsert10                           |  1,718.8300 μs |   1,055.8531 μs |    274.2017 μs |  1,649.7500 μs |         - |         - |         - |      477304 B |
| BatchInsert100                          |  4,146.2800 μs |   1,568.1709 μs |    407.2490 μs |  4,173.8000 μs |         - |         - |         - |     2160904 B |
| BatchMixedReadWrite                     |  1,539.4200 μs |   1,018.5083 μs |    264.5034 μs |  1,463.9000 μs |         - |         - |         - |      332960 B |
| BatchScalar                             |  1,351.2000 μs |   1,347.9788 μs |    350.0658 μs |  1,128.5000 μs |         - |         - |         - |      319168 B |
| BatchNonQuery                           |  1,063.0800 μs |     771.0798 μs |    200.2470 μs |    926.0000 μs |         - |         - |         - |      311680 B |
| BatchReaderMultiResult                  |  1,144.4000 μs |     778.2702 μs |    120.4382 μs |  1,109.4500 μs |         - |         - |         - |      317328 B |
| BatchTransactionControl                 |  1,085.2400 μs |   1,101.6264 μs |    286.0889 μs |    927.6000 μs |         - |         - |         - |      250512 B |
| ParseMultiStatementBatch                |     10.4250 μs |       5.6918 μs |      0.8808 μs |     10.2000 μs |         - |         - |         - |        2488 B |
| RowCountInBatch                         |  1,009.8500 μs |     878.6380 μs |    135.9702 μs |    976.6500 μs |         - |         - |         - |      261920 B |
| BatchRowCountInBatch                    |  1,099.0250 μs |     616.6344 μs |     95.4249 μs |  1,079.3500 μs |         - |         - |         - |      261920 B |
| RowCountAfterInsert                     |  1,023.9250 μs |     682.5234 μs |    105.6213 μs |  1,015.9000 μs |         - |         - |         - |      224288 B |
| RowCountAfterUpdate                     |  1,360.1200 μs |     384.7147 μs |     99.9092 μs |  1,326.6000 μs |         - |         - |         - |      274536 B |
| RowCountAfterSelect                     |    276.5500 μs |     178.1240 μs |     27.5649 μs |    276.1000 μs |         - |         - |         - |       43224 B |
| ConnectionOpen                          |     59.2600 μs |     119.7605 μs |     31.1014 μs |     58.0000 μs |         - |         - |         - |       17392 B |
| CreateSchema                            |    609.9700 μs |     177.0504 μs |     45.9794 μs |    589.2500 μs |         - |         - |         - |      166192 B |
| CreateTable                             |    502.5750 μs |     126.1345 μs |     19.5195 μs |    508.8000 μs |         - |         - |         - |      166192 B |
| InsertSingle                            |  1,018.1500 μs |     323.2220 μs |     50.0190 μs |  1,007.0500 μs |         - |         - |         - |      281344 B |
| InsertCustomStartId                     |  1,392.7500 μs |     190.6732 μs |     29.5069 μs |  1,398.1000 μs |         - |         - |         - |      398808 B |
| InsertDefaultColumns                    |  1,692.2000 μs |     306.6201 μs |     79.6283 μs |  1,658.7000 μs |         - |         - |         - |      298672 B |
| InsertNullableColumns                   |  1,069.1500 μs |     222.8493 μs |     34.4862 μs |  1,070.8000 μs |         - |         - |         - |      168672 B |
| InsertNotNullWithoutDefault             |    455.9400 μs |     210.6961 μs |     54.7171 μs |    471.9000 μs |         - |         - |         - |       84560 B |
| CheckConstraintsValidInsert             |  1,081.2750 μs |     747.2790 μs |    115.6422 μs |  1,058.5500 μs |         - |         - |         - |      224984 B |
| CheckConstraintsInvalidInsert           |    858.8200 μs |     217.6698 μs |     56.5282 μs |    856.0000 μs |         - |         - |         - |      154024 B |
| CheckConstraintsInvalidUpdate           |  1,463.5000 μs |     639.1945 μs |     98.9161 μs |  1,440.1000 μs |         - |         - |         - |      253200 B |
| InsertBatch100                          | 25,636.5000 μs |  12,278.4475 μs |  1,900.1033 μs | 24,958.6500 μs |         - |         - |         - |     3437352 B |
| InsertBatch100Parallel                  | 30,402.3000 μs |  24,251.2389 μs |  3,752.9061 μs | 31,525.2500 μs |         - |         - |         - |     5313008 B |
| SelectByPk                              |    463.1250 μs |     184.0774 μs |     28.4862 μs |    466.8000 μs |         - |         - |         - |       46896 B |
| SelectJoin                              |    659.7200 μs |     448.4610 μs |    116.4639 μs |    625.7000 μs |         - |         - |         - |       95656 B |
| SelectJoinCount                         |    516.7600 μs |     220.5660 μs |     57.2803 μs |    521.4000 μs |         - |         - |         - |       95656 B |
| AllRowsCount                            |    394.4750 μs |     206.8929 μs |     32.0169 μs |    383.8000 μs |         - |         - |         - |       85560 B |
| SelectAllRowsCount                      |    496.6750 μs |     250.5588 μs |     38.7743 μs |    512.4000 μs |         - |         - |         - |       85560 B |
| AllRowsSnapshot                         |    554.4000 μs |     288.8333 μs |     44.6973 μs |    551.8500 μs |         - |         - |         - |       94384 B |
| SelectAllRowsSnapshot                   |    542.8600 μs |     380.0947 μs |     98.7094 μs |    507.5000 μs |         - |         - |         - |       94384 B |
| UpdateByPk                              |  1,522.9000 μs |   1,147.8597 μs |    177.6326 μs |  1,451.0000 μs |         - |         - |         - |      329888 B |
| UpdateDeleteRoundTrip                   |  1,828.3250 μs |     354.5960 μs |     54.8741 μs |  1,817.7000 μs |         - |         - |         - |      363832 B |
| ParameterUpdateDeleteRoundTrip          |  1,616.6750 μs |     295.8102 μs |     45.7770 μs |  1,621.2500 μs |         - |         - |         - |      363832 B |
| DeleteByPk                              |  1,588.3500 μs |     937.7812 μs |    145.1227 μs |  1,638.5000 μs |         - |         - |         - |      324088 B |
| ParameterProjection                     |      0.2500 μs |       0.9722 μs |      0.2525 μs |      0.2500 μs |         - |         - |         - |             - |
| ParameterInsertSingle                   |  1,710.3000 μs |     752.7406 μs |    116.4874 μs |  1,697.0000 μs |         - |         - |         - |      280016 B |
| ParameterInsertRoundTrip                |  2,867.4000 μs |     338.4450 μs |     52.3747 μs |  2,890.3000 μs |         - |         - |         - |      544496 B |
| ParameterInsertNullRoundTrip            |  2,127.3500 μs |     362.9934 μs |     56.1736 μs |  2,105.5000 μs |         - |         - |         - |      360848 B |
| ParameterSelectByNameMatrix             |    444.4250 μs |     212.8696 μs |     32.9418 μs |    453.4000 μs |         - |         - |         - |       69728 B |
| ParameterSelectByIdMatrix               |    378.4600 μs |     256.7729 μs |     66.6831 μs |    339.1000 μs |         - |         - |         - |       54424 B |
| ParameterRoundTripMatrix                |  2,199.8200 μs |   1,158.9450 μs |    300.9743 μs |  2,089.7000 μs |         - |         - |         - |      361008 B |
| ParameterTypeMatrix                     |      0.4100 μs |       1.5724 μs |      0.4084 μs |      0.5500 μs |         - |         - |         - |             - |
| ParameterDateCurrencyMatrix             |  3,259.6000 μs |   2,757.9869 μs |    426.8015 μs |  3,301.5000 μs |         - |         - |         - |      262648 B |
| SelectParameterByName                   |  1,963.6700 μs |     630.8609 μs |    163.8326 μs |  2,014.2500 μs |         - |         - |         - |       69728 B |
| SelectParameterById                     |    703.0300 μs |     548.3517 μs |    142.4052 μs |    665.9500 μs |         - |         - |         - |       54424 B |
| SelectParameterRoundTripMatrix          |  2,183.2500 μs |     680.1686 μs |    105.2568 μs |  2,189.7000 μs |         - |         - |         - |      361008 B |
| SelectParameterTypeMatrix               |      0.4600 μs |       1.9559 μs |      0.5079 μs |      0.4000 μs |         - |         - |         - |             - |
| SelectParameterDateCurrencyMatrix       |  2,123.7750 μs |   1,343.8813 μs |    207.9671 μs |  2,196.5000 μs |         - |         - |         - |      262648 B |
| TypedFieldStorageMatrix                 |      0.2800 μs |       1.1358 μs |      0.2950 μs |      0.3000 μs |         - |         - |         - |             - |
| TypedFieldFunctionMatrix                |  2,928.9500 μs |     692.6805 μs |    107.1931 μs |  2,933.7000 μs |         - |         - |         - |      625704 B |
| TypedFieldCalculationMatrix             |  3,379.8750 μs |     672.2362 μs |    104.0293 μs |  3,373.8000 μs |         - |         - |         - |      654088 B |
| TypedFieldAndFunctionBlend              |  5,935.3200 μs |   2,604.3140 μs |    676.3321 μs |  5,951.5000 μs |         - |         - |         - |     1115480 B |
| TypedFieldCompoundPredicateMatrix       |  1,821.1700 μs |     476.3967 μs |    123.7187 μs |  1,777.6500 μs |         - |         - |         - |      388976 B |
| TypedFieldCastCalculationMatrix         |  4,432.8000 μs |   1,029.4764 μs |    159.3126 μs |  4,422.5000 μs |         - |         - |         - |      763456 B |
| CastCalculationMatrix                   |  3,801.7500 μs |     708.7703 μs |    109.6830 μs |  3,771.7000 μs |         - |         - |         - |      763440 B |
| TypedFieldNullComparisonMatrix          |  3,586.9250 μs |     720.1104 μs |    111.4379 μs |  3,601.2500 μs |         - |         - |         - |      680632 B |
| NullComparisonMatrix                    |  3,499.3000 μs |     293.0069 μs |     45.3431 μs |  3,513.3000 μs |         - |         - |         - |      680632 B |
| TypedFieldTextLengthMatrix              |  4,170.8250 μs |     918.8475 μs |    142.1927 μs |  4,174.0000 μs |         - |         - |         - |      772688 B |
| TextLengthMatrix                        |  4,262.4200 μs |   1,086.5198 μs |    282.1657 μs |  4,251.3000 μs |         - |         - |         - |      772688 B |
| TypedFieldTextCaseMatrix                |  4,112.8500 μs |   1,279.5236 μs |    198.0077 μs |  4,147.2000 μs |         - |         - |         - |      690936 B |
| TextCaseMatrix                          |  4,114.8000 μs |     577.1764 μs |     89.3187 μs |  4,084.8000 μs |         - |         - |         - |      690936 B |
| TypedFieldPredicateMatrix               |  3,252.4400 μs |     845.5679 μs |    219.5913 μs |  3,232.0000 μs |         - |         - |         - |      548656 B |
| StoredProcedureCall                     |    334.0200 μs |     151.1951 μs |     39.2649 μs |    344.3000 μs |         - |         - |         - |       12360 B |
| SequenceNextValue                       |    787.3000 μs |     903.6497 μs |    139.8408 μs |    733.7000 μs |         - |         - |         - |      108304 B |
| SequenceNextValues                      |    739.0250 μs |     580.4338 μs |     89.8228 μs |    724.7000 μs |         - |         - |         - |      103776 B |
| SequenceCurrentValue                    |  1,718.2200 μs |   2,269.5393 μs |    589.3921 μs |  1,388.2000 μs |         - |         - |         - |      192312 B |
| SequenceInsertRoundTrip                 |  2,834.1200 μs |     256.8058 μs |     66.6917 μs |  2,852.7000 μs |         - |         - |         - |      430232 B |
| SequenceInsertExpression                |  2,300.6500 μs |     149.5030 μs |     23.1358 μs |  2,301.5000 μs |         - |         - |         - |      346328 B |
| SequenceSelectProjection                |    542.0000 μs |     133.9062 μs |     20.7221 μs |    542.9500 μs |         - |         - |         - |       69040 B |
| SequenceExpressionFilter                |  1,860.8250 μs |     498.9675 μs |     77.2158 μs |  1,831.0500 μs |         - |         - |         - |      356864 B |
| SequenceCaseWhereMatrix                 |  1,494.1000 μs |     782.1422 μs |    121.0374 μs |  1,498.6500 μs |         - |         - |         - |      247416 B |
| SequenceTemporalMatrix                  |  1,207.3250 μs |     446.5549 μs |     69.1049 μs |  1,189.5500 μs |         - |         - |         - |      199048 B |
| SequenceJoinAggregate                   |  5,688.1500 μs |   1,774.3240 μs |    274.5786 μs |  5,789.4000 μs |         - |         - |         - |     1202608 B |
| ExecutionPlan                           |    395.5750 μs |     244.0445 μs |     37.7662 μs |    407.6500 μs |         - |         - |         - |       46360 B |
| ExecutionPlanSelect                     |    317.7500 μs |     169.1356 μs |     43.9240 μs |    303.2500 μs |         - |         - |         - |       46360 B |
| ExecutionPlanJoin                       |    538.6750 μs |     263.4994 μs |     40.7768 μs |    549.4500 μs |         - |         - |         - |       81040 B |
| ExecutionPlanDml                        |    368.3300 μs |     579.8082 μs |    150.5744 μs |    286.4500 μs |         - |         - |         - |       30504 B |
| DebugTraceSelect                        |    344.3750 μs |     160.1534 μs |     24.7839 μs |    348.5000 μs |         - |         - |         - |       46024 B |
| DebugTraceBatch                         |    577.6600 μs |     208.1141 μs |     54.0466 μs |    569.7000 μs |         - |         - |         - |       85248 B |
| DebugTraceJson                          |     53.2200 μs |      94.4827 μs |     24.5368 μs |     64.1000 μs |         - |         - |         - |         968 B |
| LastExecutionPlansHistory               |    386.0250 μs |     194.2243 μs |     30.0564 μs |    379.3000 μs |         - |         - |         - |       56696 B |
| ParseStringAggregateWithinGroup         |      8.0200 μs |      26.8738 μs |      6.9790 μs |      4.4000 μs |         - |         - |         - |        1144 B |
| Upsert                                  |  1,847.7000 μs |     468.5716 μs |     72.5120 μs |  1,839.1000 μs |         - |         - |         - |      379368 B |
| MergeInsertThenUpdate                   |      4.2800 μs |       9.7734 μs |      2.5381 μs |      5.1000 μs |         - |         - |         - |             - |
| UpsertInsertThenUpdate                  |  2,346.6200 μs |     435.3215 μs |    113.0516 μs |  2,384.9000 μs |         - |         - |         - |      436288 B |
| StringAggregate                         |    334.0500 μs |     133.4673 μs |     20.6542 μs |    328.5000 μs |         - |         - |         - |       52624 B |
| DateScalar                              |    282.9800 μs |     241.5208 μs |     62.7222 μs |    265.6000 μs |         - |         - |         - |       28904 B |
| ScalarTemporalMatrix                    |    839.9000 μs |     500.3885 μs |    129.9493 μs |    894.3000 μs |         - |         - |         - |      152520 B |
| MathFunctions                           |  1,304.8500 μs |     372.5505 μs |     57.6526 μs |  1,299.9000 μs |         - |         - |         - |      402048 B |
| MathLogBaseFunction                     |    301.4250 μs |      83.7775 μs |     12.9647 μs |    299.6000 μs |         - |         - |         - |       33952 B |
| MathLog2Function                        |      4.8000 μs |      12.2042 μs |      3.1694 μs |      4.0000 μs |         - |         - |         - |             - |
| MathPiFunction                          |    266.5800 μs |     116.5567 μs |     30.2694 μs |    269.0000 μs |         - |         - |         - |       32720 B |
| MathRandFunction                        |    319.4500 μs |     454.3719 μs |     70.3146 μs |    336.4000 μs |         - |         - |         - |       32792 B |
| MathRemainderFunction                   |      5.1250 μs |       6.2956 μs |      0.9743 μs |      5.4500 μs |         - |         - |         - |             - |
| MathTruncFunction                       |      4.0200 μs |       9.4807 μs |      2.4621 μs |      3.6000 μs |         - |         - |         - |             - |
| MathCotFunction                         |    363.0800 μs |     303.3675 μs |     78.7836 μs |    346.2000 μs |         - |         - |         - |       32936 B |
| MySqlUtilityMathFunctions               |      5.1500 μs |       8.9618 μs |      1.3868 μs |      5.4500 μs |         - |         - |         - |             - |
| GreatestLeastModFunctions               |    590.4800 μs |     405.1864 μs |    105.2256 μs |    554.3000 μs |         - |         - |         - |      104128 B |
| Db2AliasMathFunctions                   |      5.4000 μs |       8.2272 μs |      2.1366 μs |      6.4000 μs |         - |         - |         - |             - |
| FirebirdAliasMathFunctions              |    738.9400 μs |     502.5100 μs |    130.5002 μs |    733.7000 μs |         - |         - |         - |      214640 B |
| MathTranscendentalFunctions             |    784.8600 μs |     480.6823 μs |    124.8317 μs |    753.1000 μs |         - |         - |         - |      245656 B |
| SqlServerMetadataFunctions              |    244.2750 μs |     101.1769 μs |     15.6572 μs |    247.0500 μs |         - |         - |         - |       24664 B |
| ScopeIdentity                           |    206.2750 μs |     117.6004 μs |     18.1988 μs |    205.6500 μs |         - |         - |         - |       24240 B |
| SqlServerSystemFunctions                |    211.8250 μs |     242.7687 μs |     37.5687 μs |    224.9500 μs |         - |         - |         - |       24584 B |
| SqlServerSpecialFunctions               |    382.8250 μs |     298.2549 μs |     46.1553 μs |    394.5500 μs |         - |         - |         - |       24312 B |
| SqlServerContextFunctions               |    183.0500 μs |     163.9546 μs |     25.3722 μs |    176.8500 μs |         - |         - |         - |       24344 B |
| SqlServerTransactionStateFunctions      |    311.6100 μs |     554.8329 μs |    144.0883 μs |    244.9500 μs |         - |         - |         - |       24400 B |
| SqlServerSessionFunctions               |    222.1400 μs |     162.4654 μs |     42.1917 μs |    222.2000 μs |         - |         - |         - |       24504 B |
| StringBasicFunctions                    |    241.6200 μs |     327.8785 μs |     85.1490 μs |    205.9000 μs |         - |         - |         - |       24272 B |
| StringUtilityFunctions                  |    184.4000 μs |     227.0729 μs |     58.9701 μs |    199.6000 μs |         - |         - |         - |       24368 B |
| StringMetadataFunctions                 |    234.9800 μs |     259.8697 μs |     67.4873 μs |    217.8000 μs |         - |         - |         - |       24320 B |
| StringEscape                            |      1.1000 μs |       3.2094 μs |      0.4967 μs |      0.9500 μs |         - |         - |         - |             - |
| Translate                               |      5.3400 μs |       9.7779 μs |      2.5393 μs |      5.7000 μs |         - |         - |         - |             - |
| FormatMessage                           |      4.5000 μs |      14.2457 μs |      2.2045 μs |      5.5000 μs |         - |         - |         - |             - |
| IsJson                                  |      3.6800 μs |      10.0095 μs |      2.5994 μs |      3.4000 μs |         - |         - |         - |             - |
| Format                                  |      5.0000 μs |       7.5800 μs |      1.9685 μs |      4.7000 μs |         - |         - |         - |             - |
| ParseFamily                             |    116.3250 μs |      89.2151 μs |     13.8061 μs |    116.3000 μs |         - |         - |         - |       24240 B |
| Soundex                                 |    227.1000 μs |     120.8664 μs |     31.3886 μs |    227.4000 μs |         - |         - |         - |       24192 B |
| Compression                             |    115.3750 μs |      39.9020 μs |      6.1749 μs |    115.6000 μs |         - |         - |         - |       24232 B |
| ApproxCountDistinct                     |    171.4200 μs |     160.9448 μs |     41.7969 μs |    168.4000 μs |         - |         - |         - |       24416 B |
| PercentileAggregateFunctions            |      0.9000 μs |       5.3548 μs |      0.8287 μs |      0.6000 μs |         - |         - |         - |             - |
| SqlServerAggregateFunctions             |    209.5250 μs |     109.8239 μs |     16.9954 μs |    210.4500 μs |         - |         - |         - |       24520 B |
| StringAggregateOrdered                  |    503.8500 μs |     134.5077 μs |     20.8152 μs |    507.5500 μs |         - |         - |         - |       67088 B |
| StringAggregateDistinct                 |    533.1200 μs |     320.0391 μs |     83.1131 μs |    572.2000 μs |         - |         - |         - |       67176 B |
| StringAggregateCustomSeparator          |    355.8750 μs |      47.4927 μs |      7.3495 μs |    354.9000 μs |         - |         - |         - |       52624 B |
| StringAggregateLargeGroup               |    413.7200 μs |     138.3055 μs |     35.9175 μs |    420.6000 μs |         - |         - |         - |       56384 B |
| StringAggregateSummaryMatrix            |    942.7000 μs |     546.4681 μs |     84.5665 μs |    953.8500 μs |         - |         - |         - |      195008 B |
| StringAggregateGroupCaseMatrix          |    894.4250 μs |     434.2070 μs |     67.1940 μs |    892.8500 μs |         - |         - |         - |      153984 B |
| StringAggregationSummaryMatrix          |    792.7000 μs |     425.6055 μs |    110.5284 μs |    738.5000 μs |         - |         - |         - |      195008 B |
| StringAggregationGroupCaseMatrix        |    944.9000 μs |      89.5322 μs |     13.8552 μs |    950.4000 μs |         - |         - |         - |      153984 B |
| StringAggregationVariants               |  1,313.3000 μs |     385.4333 μs |     59.6462 μs |  1,316.6000 μs |         - |         - |         - |      295896 B |
| SequenceNextValue                       |    673.9500 μs |     730.9750 μs |    113.1192 μs |    654.4000 μs |         - |         - |         - |      103744 B |
| ParseJsonExtract                        |     11.4000 μs |      24.3521 μs |      6.3242 μs |     11.0000 μs |         - |         - |         - |         800 B |
| JsonInsertCast                          |      0.5300 μs |       0.8348 μs |      0.2168 μs |      0.4500 μs |         - |         - |         - |             - |
| JsonInsertCastReturnsNull               |    206.7000 μs |     263.9662 μs |     68.5512 μs |    178.4000 μs |         - |         - |         - |       24280 B |
| JsonScalarRead                          |      0.2600 μs |       1.3776 μs |      0.3578 μs |      0.0000 μs |         - |         - |         - |             - |
| JsonPathRead                            |      0.4100 μs |       1.9888 μs |      0.5165 μs |      0.1500 μs |         - |         - |         - |             - |
| JsonMissingPathRead                     |      9.3600 μs |      18.4361 μs |      4.7878 μs |     11.3000 μs |         - |         - |         - |             - |
| JsonMissingPathReturnsNull              |      0.8000 μs |       3.4598 μs |      0.5354 μs |      0.8500 μs |         - |         - |         - |             - |
| JsonQueryRootFragment                   |      5.1200 μs |      14.8522 μs |      3.8571 μs |      7.0000 μs |         - |         - |         - |             - |
| JsonModifyReplace                       |      3.7200 μs |       8.0790 μs |      2.0981 μs |      3.1000 μs |         - |         - |         - |             - |
| JsonTypedFieldMatrix                    |      4.7400 μs |       7.9271 μs |      2.0586 μs |      4.4000 μs |         - |         - |         - |             - |
| JsonEachFromArray                       |      5.1000 μs |       2.5103 μs |      0.6519 μs |      4.8000 μs |         - |         - |         - |             - |
| JsonEachFromObject                      |      5.0800 μs |       8.1475 μs |      2.1159 μs |      4.5000 μs |         - |         - |         - |             - |
| JsonTreeStructure                       |      3.0400 μs |       7.9551 μs |      2.0659 μs |      3.5000 μs |         - |         - |         - |             - |
| OpenJsonArray                           |      5.8400 μs |       3.5250 μs |      0.9154 μs |      5.7000 μs |         - |         - |         - |             - |
| ExecuteBlockSqlState23000               |  1,079.4000 μs |     110.9871 μs |     17.1754 μs |  1,085.5500 μs |         - |         - |         - |      240512 B |
| CreateTableWithFK                       |  1,266.3250 μs |     387.6699 μs |     59.9924 μs |  1,280.4500 μs |         - |         - |         - |      317344 B |
| CreateTableWithFKInsert                 |  1,703.3500 μs |     798.7745 μs |    123.6112 μs |  1,733.3500 μs |         - |         - |         - |      317456 B |
| InsertInTableWithFK                     |  1,400.6500 μs |     374.9664 μs |     58.0265 μs |  1,400.1000 μs |         - |         - |         - |      317456 B |
| DropTable                               |    800.0400 μs |     274.4891 μs |     71.2840 μs |    827.2000 μs |         - |         - |         - |      166192 B |
| TempTableCreateAndUse                   |  1,611.7500 μs |     213.9563 μs |     33.1100 μs |  1,599.7000 μs |         - |         - |         - |      304752 B |
| TempTableCrossConnectionIsolation       |  1,026.4250 μs |     259.3593 μs |     40.1361 μs |  1,016.6500 μs |         - |         - |         - |      165824 B |
| ResetVolatileData                       |     72.5300 μs |     171.2516 μs |     44.4735 μs |     49.0500 μs |         - |         - |         - |       18904 B |
| ResetAllVolatileData                    |    102.1700 μs |     121.0602 μs |     31.4389 μs |    104.1500 μs |         - |         - |         - |       18976 B |
| ConnectionReopenAfterClose              |     62.2000 μs |     115.6594 μs |     17.8984 μs |     67.1500 μs |         - |         - |         - |       17904 B |
| FluentSchemaBuild                       |      5.7500 μs |      19.0272 μs |      2.9445 μs |      5.8000 μs |         - |         - |         - |         216 B |
| FluentSeed100                           |     18.7250 μs |      30.7398 μs |      4.7570 μs |     19.3000 μs |         - |         - |         - |        8040 B |
| FluentSeed1000                          |    113.8500 μs |      81.3330 μs |     12.5864 μs |    119.7500 μs |         - |         - |         - |       80040 B |
| FluentScenarioCompose                   |     15.9400 μs |      35.7007 μs |      9.2714 μs |     11.2000 μs |         - |         - |         - |        1320 B |
| SchemaSnapshotExport                    |     42.8000 μs |      72.6909 μs |     11.2490 μs |     40.2000 μs |         - |         - |         - |        3912 B |
| SchemaSnapshotToJson                    |     35.9000 μs |      72.1377 μs |     18.7339 μs |     41.8000 μs |         - |         - |         - |         288 B |
| SchemaSnapshotLoadJson                  |     35.6200 μs |      50.7609 μs |     13.1825 μs |     38.1000 μs |         - |         - |         - |         408 B |
| SchemaSnapshotApply                     |     53.6250 μs |     104.9556 μs |     16.2420 μs |     57.7000 μs |         - |         - |         - |        3912 B |
| SchemaSnapshotRoundTrip                 |    173.2000 μs |     193.8318 μs |     50.3375 μs |    150.4000 μs |         - |         - |         - |        8880 B |
| SchemaSnapshotCompare                   |    169.2000 μs |     325.5046 μs |     84.5325 μs |    126.4000 μs |         - |         - |         - |       14808 B |
| TemporalCurrentTimestamp                |    316.2000 μs |     124.0932 μs |     32.2266 μs |    314.4000 μs |         - |         - |         - |       28904 B |
| TemporalDateAdd                         |    381.4500 μs |      40.8913 μs |      6.3280 μs |    380.2500 μs |         - |         - |         - |       34704 B |
| TemporalNowWhere                        |    227.9700 μs |     212.9266 μs |     55.2964 μs |    244.8500 μs |         - |         - |         - |       16112 B |
| TemporalNowOrderBy                      |    380.7600 μs |     433.7443 μs |    112.6420 μs |    352.6000 μs |         - |         - |         - |       43896 B |
| TemporalFieldMatrix                     |  3,933.0000 μs |     964.5553 μs |    149.2660 μs |  3,924.5000 μs |         - |         - |         - |      623216 B |
| TemporalComparisonMatrix                |  3,611.8400 μs |     547.4407 μs |    142.1686 μs |  3,663.7000 μs |         - |         - |         - |      562480 B |
| TemporalArithmeticMatrix                |  4,709.4500 μs |     218.7391 μs |     33.8501 μs |  4,708.6500 μs |         - |         - |         - |      641680 B |
| TemporalDateTrunc                       |      5.7700 μs |       9.2792 μs |      2.4098 μs |      5.9500 μs |         - |         - |         - |             - |
| TemporalTimeZoneOffset                  |      5.1800 μs |       6.6939 μs |      1.7384 μs |      6.0000 μs |         - |         - |         - |             - |
| TemporalFromParts                       |      4.3100 μs |       9.4659 μs |      2.4583 μs |      5.0500 μs |         - |         - |         - |             - |
| TemporalEndOfMonth                      |      5.8250 μs |       7.3749 μs |      1.1413 μs |      5.3500 μs |         - |         - |         - |             - |
| TemporalDateDiffBig                     |      3.8600 μs |      11.0822 μs |      2.8780 μs |      3.3000 μs |         - |         - |         - |             - |
| SavepointCreate                         |     96.0500 μs |     123.8102 μs |     19.1598 μs |     97.1500 μs |         - |         - |         - |        4848 B |
| RollbackToSavepoint                     |  1,937.0000 μs |     743.9399 μs |    115.1255 μs |  1,902.0500 μs |         - |         - |         - |      275576 B |
| ReleaseSavepoint                        |     90.0900 μs |     189.1285 μs |     49.1161 μs |     74.3500 μs |         - |         - |         - |        9408 B |
| NestedSavepointFlow                     |  2,317.1250 μs |     348.4366 μs |     53.9210 μs |  2,299.1500 μs |         - |         - |         - |      313872 B |
| TransactionCommit                       |  1,918.9400 μs |   1,459.0049 μs |    378.8989 μs |  1,686.9000 μs |         - |         - |         - |      241944 B |
| TransactionRollback                     |  2,011.3800 μs |   1,543.9659 μs |    400.9630 μs |  1,764.4000 μs |         - |         - |         - |      237080 B |
| TransactionalUpdateDeleteCommit         |  2,587.4800 μs |   2,241.2155 μs |    582.0366 μs |  2,342.0000 μs |         - |         - |         - |      373792 B |
| ParameterTransactionCommit              |  4,067.1800 μs |   1,732.1842 μs |    449.8427 μs |  3,922.2000 μs |         - |         - |         - |      545712 B |
| ParameterTransactionRollback            |  2,100.2250 μs |     403.6771 μs |     62.4695 μs |  2,098.9500 μs |         - |         - |         - |      310512 B |
| TempTableRollback                       |  1,191.1750 μs |     664.0878 μs |    102.7683 μs |  1,238.1000 μs |         - |         - |         - |      155688 B |
