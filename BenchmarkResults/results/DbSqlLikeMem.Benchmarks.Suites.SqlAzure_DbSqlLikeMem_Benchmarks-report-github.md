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
| Method                                  | Mean [μs]      | Error [μs]     | StdDev [μs]   | Median [μs]    | Allocated [B] |
|---------------------------------------- |---------------:|---------------:|--------------:|---------------:|--------------:|
| CteSimple                               |    557.4000 μs |    156.7486 μs |    40.7071 μs |    533.5000 μs |       47976 B |
| SelectCteSimple                         |    451.2400 μs |    286.1439 μs |    74.3107 μs |    460.6000 μs |       47976 B |
| WindowRowNumber                         |    580.6000 μs |    427.6258 μs |   111.0531 μs |    559.4000 μs |       64104 B |
| WindowLag                               |    696.4400 μs |    534.8235 μs |   138.8920 μs |    713.9000 μs |       74680 B |
| SelectExistsPredicate                   |    629.8750 μs |     48.0897 μs |     7.4419 μs |    628.2500 μs |      134216 B |
| SelectNotExistsPredicate                |    637.0200 μs |    398.7010 μs |   103.5414 μs |    598.1000 μs |      125488 B |
| SelectLeftJoinAntiJoin                  |    806.6200 μs |    443.6128 μs |   115.2048 μs |    823.0000 μs |      201944 B |
| SelectCorrelatedCount                   |  1,138.4000 μs |    346.1178 μs |    53.5621 μs |  1,143.1000 μs |      170624 B |
| SelectScalarCaseMatrix                  |  1,273.8750 μs |    276.7042 μs |    42.8203 μs |  1,267.0000 μs |      332544 B |
| GroupByHaving                           |    821.6000 μs |    466.5558 μs |   121.1631 μs |    751.9000 μs |      197808 B |
| SelectGroupByHaving                     |    650.7750 μs |    285.7877 μs |    44.2260 μs |    646.3500 μs |      197808 B |
| UnionAllProjection                      |    589.2000 μs |    151.0475 μs |    23.3748 μs |    588.8000 μs |       79528 B |
| SelectUnionAllProjection                |    720.7500 μs |    177.7353 μs |    27.5047 μs |    721.7000 μs |       79528 B |
| UnionDistinctProjection                 |    772.7500 μs |    487.5795 μs |   126.6228 μs |    764.4500 μs |      100848 B |
| SelectUnionDistinctProjection           |    717.5600 μs |    444.5667 μs |   115.4526 μs |    669.2000 μs |      100848 B |
| DistinctProjection                      |    658.4200 μs |    443.6190 μs |   115.2065 μs |    619.0000 μs |       58120 B |
| SelectDistinctProjection                |    381.8500 μs |    317.5450 μs |    49.1404 μs |    376.6000 μs |       58120 B |
| MultiJoinAggregate                      |    885.7250 μs |    234.9016 μs |    36.3513 μs |    882.9000 μs |      262312 B |
| SelectMultiJoinAggregate                |  1,187.8100 μs |    763.8243 μs |   198.3628 μs |  1,090.1500 μs |      262312 B |
| SelectScalarSubquery                    |    725.5000 μs |    234.6103 μs |    36.3062 μs |    730.5000 μs |       66552 B |
| SelectInSubquery                        |    899.7600 μs |    409.5951 μs |   106.3705 μs |    954.5000 μs |      115200 B |
| SelectNotInSubquery                     |    996.3800 μs |    491.2449 μs |   127.5747 μs |    991.9000 μs |      115472 B |
| SelectBetweenLikeOrderByMatrix          |    492.4900 μs |    160.7704 μs |    41.7516 μs |    491.7500 μs |       82192 B |
| CrossApplyProjection                    |  1,011.7250 μs |    109.0084 μs |    16.8692 μs |  1,010.9000 μs |      279776 B |
| SelectCrossApplyProjection              |  1,332.4400 μs |    658.7210 μs |   171.0677 μs |  1,352.4000 μs |      279776 B |
| OuterApplyProjection                    |  1,110.3000 μs |    482.1170 μs |   125.2043 μs |  1,116.9000 μs |      303520 B |
| SelectOuterApplyProjection              |  1,036.8750 μs |    383.2341 μs |    59.3059 μs |  1,055.5500 μs |      303520 B |
| PagedNameProjection                     |    579.0200 μs |    304.1127 μs |    78.9771 μs |    558.0000 μs |       77104 B |
| SelectPagedNameProjection               |    416.2750 μs |    284.3233 μs |    43.9993 μs |    425.7000 μs |       77104 B |
| ParseSimpleSelect                       |     11.7700 μs |     13.9540 μs |     3.6238 μs |     12.7500 μs |         360 B |
| ParseComplexJoin                        |     12.4200 μs |     30.0084 μs |     7.7931 μs |     13.6000 μs |        2184 B |
| ParseInsertReturning                    |     15.2400 μs |     13.5530 μs |     3.5197 μs |     15.4000 μs |        1040 B |
| ParseOnConflictDoUpdate                 |     13.8000 μs |     18.9993 μs |     4.9341 μs |     14.4000 μs |        1616 B |
| ParseAutoDialectTopLimitFetch           |     12.3200 μs |     14.5343 μs |     3.7745 μs |     14.0000 μs |         648 B |
| PivotCount                              |    663.1200 μs |    167.9378 μs |    43.6129 μs |    646.6000 μs |       62008 B |
| SelectPivotCount                        |    599.0800 μs |    179.4407 μs |    46.6002 μs |    597.6000 μs |       62008 B |
| ReturningInsert                         |  2,980.9750 μs |    229.8503 μs |    35.5696 μs |  2,980.1500 μs |      306800 B |
| BatchReturningInsert                    |  3,399.7600 μs |    473.1090 μs |   122.8649 μs |  3,455.1000 μs |      306800 B |
| ReturningUpdate                         |  3,269.3000 μs |  1,070.2788 μs |   165.6268 μs |  3,205.7000 μs |      361328 B |
| MergeBasic                              |  3,473.3750 μs |    797.1815 μs |   123.3647 μs |  3,457.4000 μs |      403168 B |
| RelationalComposite                     | 10,581.7000 μs |  1,321.4303 μs |   204.4928 μs | 10,612.8000 μs |     2715840 B |
| SelectRelationalComposite               |  9,141.4250 μs |    400.7720 μs |    62.0199 μs |  9,130.0500 μs |     2715840 B |
| SelectApplyProjection                   |  2,036.6250 μs |    439.5870 μs |    68.0266 μs |  2,020.3500 μs |      582056 B |
| SelectWindowFunctions                   |  1,477.6000 μs |    854.9729 μs |   222.0337 μs |  1,455.6000 μs |      211440 B |
| SelectScalarSubqueryCaseMatrix          |  1,757.5000 μs |    290.5630 μs |    44.9649 μs |  1,752.5500 μs |      332544 B |
| SelectRangeAndPivot                     |  4,127.7500 μs |    810.6076 μs |   125.4424 μs |  4,123.2500 μs |      715088 B |
| InListPredicate                         |    590.8100 μs |    209.8003 μs |    54.4845 μs |    571.1500 μs |       63880 B |
| BetweenPredicate                        |    428.2400 μs |    262.4893 μs |    68.1676 μs |    437.7000 μs |       62976 B |
| LikePredicate                           |    734.6000 μs |    130.7187 μs |    33.9472 μs |    746.1000 μs |       70888 B |
| NotLikePredicate                        |    456.7200 μs |    346.0214 μs |    89.8607 μs |    469.5000 μs |       73304 B |
| NotEqualPredicate                       |    549.0400 μs |    313.6434 μs |    81.4522 μs |    546.9000 μs |       73296 B |
| EqualPredicate                          |    542.1000 μs |    191.0084 μs |    29.5588 μs |    542.9000 μs |       72040 B |
| GreaterThanPredicate                    |    408.9900 μs |    188.5370 μs |    48.9625 μs |    401.7500 μs |       63816 B |
| LessThanPredicate                       |    485.0750 μs |    168.5612 μs |    26.0850 μs |    478.4500 μs |       63816 B |
| GreaterThanOrEqualPredicate             |    481.7200 μs |    418.2755 μs |   108.6248 μs |    433.1000 μs |       64240 B |
| LessThanOrEqualPredicate                |    572.0400 μs |    215.4706 μs |    55.9570 μs |    573.4000 μs |       64240 B |
| NotInSubqueryNull                       |  1,223.6000 μs |    279.0996 μs |    43.1910 μs |  1,222.2500 μs |      273888 B |
| SelectInListPredicate                   |    579.4200 μs |    219.9930 μs |    57.1315 μs |    580.9000 μs |       63880 B |
| SelectBetweenPredicate                  |    499.3750 μs |    312.3775 μs |    48.3408 μs |    513.2500 μs |       62976 B |
| SelectLikePredicate                     |    584.6200 μs |    391.0074 μs |   101.5434 μs |    544.7000 μs |       70888 B |
| SelectNotLikePredicate                  |    571.4400 μs |    196.0773 μs |    50.9207 μs |    571.0000 μs |       73304 B |
| SelectNotEqualPredicate                 |    512.0400 μs |    228.9898 μs |    59.4679 μs |    542.1000 μs |       73296 B |
| SelectEqualPredicate                    |    603.6800 μs |    506.3205 μs |   131.4898 μs |    609.6000 μs |       72040 B |
| SelectGreaterThanPredicate              |    424.0400 μs |    290.3993 μs |    75.4158 μs |    417.8000 μs |       63816 B |
| SelectLessThanPredicate                 |    510.8250 μs |    167.9383 μs |    25.9886 μs |    509.5500 μs |       63816 B |
| SelectGreaterThanOrEqualPredicate       |    593.7200 μs |    365.5467 μs |    94.9313 μs |    604.4000 μs |       64240 B |
| SelectLessThanOrEqualPredicate          |    453.9800 μs |    207.1134 μs |    53.7867 μs |    431.9000 μs |       64240 B |
| SelectNotInSubqueryNull                 |  1,627.1400 μs |  1,052.7283 μs |   273.3902 μs |  1,506.8000 μs |      273888 B |
| SelectBetweenLikeOrderBy                |    593.4300 μs |    383.5415 μs |    99.6045 μs |    581.5500 μs |       82192 B |
| CteMaterializedHint                     |      6.0250 μs |     15.3679 μs |     2.3782 μs |      6.7000 μs |             - |
| SelectCteMaterializedHint               |      4.6500 μs |     12.8781 μs |     3.3444 μs |      6.8500 μs |             - |
| DistinctOnProjection                    |      6.0200 μs |      3.1330 μs |     0.8136 μs |      6.6000 μs |             - |
| SelectDistinctOnProjection              |      7.7800 μs |      3.4160 μs |     0.8871 μs |      7.4000 μs |             - |
| OrderByNameMatrix                       |    483.3100 μs |    338.4134 μs |    87.8849 μs |    450.4500 μs |       67480 B |
| SelectOrderByName                       |    443.8500 μs |    153.3208 μs |    23.7266 μs |    436.5500 μs |       67480 B |
| SelectOrderByNameMatrix                 |    553.5900 μs |    231.6649 μs |    60.1626 μs |    544.5500 μs |       67480 B |
| OrderByOrdinalMatrix                    |    706.2100 μs |    463.6811 μs |   120.4165 μs |    700.9500 μs |       72168 B |
| SelectOrderByOrdinal                    |    529.6600 μs |    268.2286 μs |    69.6581 μs |    514.3000 μs |       72168 B |
| SelectOrderByOrdinalMatrix              |    535.2250 μs |    492.7956 μs |    76.2607 μs |    537.4500 μs |       72168 B |
| OrderByNameDescendingMatrix             |    423.4800 μs |    406.4438 μs |   105.5522 μs |    369.1000 μs |       68032 B |
| SelectOrderByNameDescending             |    467.0800 μs |    312.1358 μs |    81.0607 μs |    446.3000 μs |       68032 B |
| SelectOrderByNameDescendingMatrix       |    479.0000 μs |    234.8510 μs |    36.3435 μs |    485.3500 μs |       68032 B |
| NamePaginationMatrix                    |    615.5600 μs |    312.1250 μs |    81.0579 μs |    603.3000 μs |       93712 B |
| SelectNamePaginationMatrix              |    638.0800 μs |    502.7219 μs |   130.5553 μs |    600.9000 μs |       93712 B |
| GroupByNameInitialMatrix                |  2,968.4200 μs |    922.3152 μs |   239.5223 μs |  3,006.6000 μs |      312104 B |
| SelectGroupByNameInitialMatrix          |  2,450.6250 μs |    479.0583 μs |    74.1348 μs |  2,461.0500 μs |      312104 B |
| GroupByNameHavingMatrix                 |    590.8000 μs |    206.0652 μs |    31.8888 μs |    590.7000 μs |      100328 B |
| SelectGroupByNameHaving                 |    663.9400 μs |    353.8575 μs |    91.8957 μs |    688.6000 μs |      100328 B |
| SelectGroupByNameHavingMatrix           |    611.9000 μs |    315.8421 μs |    48.8769 μs |    618.3500 μs |      100328 B |
| GroupByOrdinalMatrix                    |      4.5750 μs |     12.9065 μs |     1.9973 μs |      5.4000 μs |             - |
| SelectGroupByOrdinal                    |      4.5200 μs |     12.0279 μs |     3.1236 μs |      5.5000 μs |             - |
| SelectGroupByOrdinalMatrix              |      5.8200 μs |     13.1075 μs |     3.4040 μs |      7.3000 μs |             - |
| DistinctOrderByOrdinalMatrix            |    649.4800 μs |    479.1436 μs |   124.4321 μs |    703.9000 μs |       81376 B |
| SelectDistinctOrderByOrdinal            |    493.9600 μs |    219.5439 μs |    57.0148 μs |    487.0000 μs |       81376 B |
| SelectDistinctOrderByOrdinalMatrix      |    522.2750 μs |    341.4896 μs |    52.8459 μs |    525.7000 μs |       81376 B |
| DistinctLikeOrderByOrdinalMatrix        |    602.7400 μs |    310.1473 μs |    80.5443 μs |    592.6000 μs |       87888 B |
| SelectDistinctLikeOrderByOrdinal        |    486.7000 μs |    340.7573 μs |    88.4936 μs |    495.5000 μs |       87888 B |
| SelectDistinctLikeOrderByOrdinalMatrix  |    693.4800 μs |    537.3245 μs |   139.5415 μs |    713.3000 μs |       87888 B |
| JoinTypedExpressionMatrix               |  1,503.4500 μs |    330.0468 μs |    51.0751 μs |  1,490.2500 μs |      348152 B |
| JoinNullAggregateMatrix                 |  1,826.7400 μs |    930.5655 μs |   241.6649 μs |  1,771.3000 μs |      392448 B |
| JoinCastNullMatrix                      |  1,558.0500 μs |    258.0303 μs |    39.9305 μs |  1,564.9500 μs |      368016 B |
| JoinCastTextComparisonMatrix            |  1,669.1500 μs |    667.1269 μs |   103.2386 μs |  1,688.9500 μs |      386528 B |
| JoinHavingCastMatrix                    |  2,600.3600 μs |    825.0199 μs |   214.2551 μs |  2,532.4000 μs |      371576 B |
| JoinLengthNumericMatrix                 |  1,815.5600 μs |    232.8727 μs |    60.4763 μs |  1,807.0000 μs |      405472 B |
| JoinTextCaseLengthMatrix                |  1,365.5500 μs |    631.5115 μs |    97.7271 μs |  1,368.2500 μs |      385288 B |
| JoinDistinctCaseMatrix                  |  1,078.4250 μs |    637.1577 μs |    98.6009 μs |  1,076.8500 μs |      341592 B |
| JoinDistinctHavingMatrix                |  2,137.5200 μs |    761.6468 μs |   197.7972 μs |  2,127.1000 μs |      389472 B |
| SelectJoinTypedExpressionMatrix         |  1,484.7250 μs |    188.6756 μs |    29.1978 μs |  1,492.2000 μs |      348152 B |
| SelectJoinNullAggregateMatrix           |  1,891.2000 μs |    876.9318 μs |   227.7364 μs |  1,883.8000 μs |      392448 B |
| SelectJoinCastNullMatrix                |  1,827.8300 μs |  1,257.6278 μs |   326.6019 μs |  1,845.7500 μs |      368016 B |
| SelectJoinCastTextComparisonMatrix      |  1,504.2250 μs |    476.2661 μs |    73.7027 μs |  1,521.8500 μs |      386528 B |
| SelectJoinHavingCastMatrix              |  2,497.8500 μs |    319.6584 μs |    49.4675 μs |  2,501.7000 μs |      371576 B |
| SelectJoinLengthNumericMatrix           |  1,743.6500 μs |    388.6210 μs |    60.1395 μs |  1,738.0500 μs |      405472 B |
| SelectJoinTextCaseLengthMatrix          |  1,681.4000 μs |    308.0930 μs |    47.6777 μs |  1,681.3500 μs |      385288 B |
| SelectJoinDistinctCaseMatrix            |  1,159.1800 μs |    712.7721 μs |   185.1047 μs |  1,037.2000 μs |      341592 B |
| SelectJoinDistinctHavingMatrix          |  2,075.6500 μs |    557.0164 μs |    86.1989 μs |  2,076.7000 μs |      389472 B |
| SelectJoinTemporalMatrix                |  2,026.4000 μs |    903.4349 μs |   139.8076 μs |  2,047.8500 μs |      341512 B |
| SelectJoinWindowMatrix                  |  1,584.7250 μs |    555.8093 μs |    86.0121 μs |  1,590.7000 μs |      310888 B |
| SelectJoinWindowTemporalMatrix          |  1,881.9250 μs |    543.6000 μs |    84.1227 μs |  1,884.5500 μs |      359408 B |
| SelectJoinWindowAggregateTemporalMatrix |  3,577.1750 μs |    221.6644 μs |    34.3028 μs |  3,563.5000 μs |      482504 B |
| StringSplitProjection                   |    860.9000 μs |    412.6640 μs |   107.1675 μs |    813.2000 μs |       98288 B |
| SelectStringSplitFunction               |    818.8500 μs |    238.4381 μs |    36.8986 μs |    820.8000 μs |       98288 B |
| ForJsonPathProjection                   |  1,197.9250 μs |    444.8488 μs |    68.8408 μs |  1,217.3000 μs |      143600 B |
| SelectForJsonPath                       |  1,434.3250 μs |    237.0117 μs |    36.6778 μs |  1,434.1500 μs |      143600 B |
| JoinWindowTemporalMatrix                |  1,837.2300 μs |    772.2679 μs |   200.5555 μs |  1,801.9500 μs |      359408 B |
| JoinTemporalMatrix                      |  1,517.9000 μs |    262.1036 μs |    40.5608 μs |  1,524.2500 μs |      341512 B |
| JoinWindowMatrix                        |  1,155.7000 μs |    449.3414 μs |    69.5361 μs |  1,134.3000 μs |      310888 B |
| JoinWindowAggregateTemporalMatrix       |  3,597.0250 μs |    843.4371 μs |   130.5228 μs |  3,557.5000 μs |      482504 B |
| ApplyTemporalComposite                  |  3,238.7500 μs |    558.8308 μs |    86.4797 μs |  3,245.1000 μs |      922608 B |
| SelectApplyTemporalComposite            |  3,124.6750 μs |    670.5232 μs |   103.7642 μs |  3,096.3000 μs |      922608 B |
| ApplyWindowTemporalComposite            |  4,125.6500 μs |    545.1819 μs |    84.3675 μs |  4,133.3000 μs |     1249680 B |
| SelectApplyWindowTemporalComposite      |  4,467.5100 μs |  1,715.5503 μs |   445.5230 μs |  4,574.7500 μs |     1249680 B |
| PartitionPruningSelect                  |    792.8250 μs |    362.7122 μs |    56.1301 μs |    811.1500 μs |      139632 B |
| SelectPartitionPruning                  |    858.6250 μs |    276.1614 μs |    42.7363 μs |    859.8000 μs |      139632 B |
| WindowLead                              |    667.8600 μs |    414.0848 μs |   107.5365 μs |    640.2000 μs |       74720 B |
| WindowRankDenseRank                     |  1,543.6000 μs |    297.2941 μs |    46.0066 μs |  1,551.1000 μs |      180984 B |
| WindowFirstLastValue                    |    699.6000 μs |    167.2120 μs |    25.8762 μs |    700.7500 μs |      125064 B |
| WindowNtile                             |    727.6100 μs |    490.8973 μs |   127.4845 μs |    680.2500 μs |       97072 B |
| WindowPercentRankCumeDist               |  1,108.4750 μs |    166.2104 μs |    25.7212 μs |  1,097.1000 μs |      138032 B |
| WindowNthValue                          |      0.3200 μs |      1.7730 μs |     0.4604 μs |      0.0000 μs |             - |
| SelectWindowRankDenseRank               |  2,173.4200 μs |    499.5556 μs |   129.7330 μs |  2,199.6000 μs |      180984 B |
| SelectWindowFirstLastValue              |    741.5250 μs |    563.1767 μs |    87.1522 μs |    749.0500 μs |      125064 B |
| SelectWindowNtile                       |    770.2250 μs |    191.8085 μs |    29.6826 μs |    764.1500 μs |       97072 B |
| SelectWindowPercentRankCumeDist         |  1,100.1250 μs |    338.1666 μs |    52.3317 μs |  1,115.1000 μs |      138032 B |
| SelectWindowNthValue                    |      0.6800 μs |      1.1680 μs |     0.3033 μs |      0.8000 μs |             - |
| InsertBatch10                           |  4,685.0000 μs |    156.8609 μs |    24.2744 μs |  4,678.4500 μs |      648944 B |
| BatchInsert10                           |  3,369.3200 μs |    610.6358 μs |   158.5802 μs |  3,316.8000 μs |      380032 B |
| BatchInsert100                          | 12,955.3600 μs | 14,088.3650 μs | 3,658.7037 μs | 11,041.4000 μs |     1573568 B |
| BatchMixedReadWrite                     |  3,807.5600 μs |  1,057.3001 μs |   274.5775 μs |  3,694.7000 μs |      364960 B |
| BatchScalar                             |  3,064.3100 μs |    812.2467 μs |   210.9379 μs |  3,055.0500 μs |      350224 B |
| BatchNonQuery                           |  3,066.1900 μs |    949.0390 μs |   246.4624 μs |  2,951.6500 μs |      342304 B |
| BatchReaderMultiResult                  |  3,099.0750 μs |    836.3456 μs |   129.4254 μs |  3,118.5000 μs |      348192 B |
| BatchTransactionControl                 |  2,438.7250 μs |    311.6798 μs |    48.2328 μs |  2,434.5000 μs |      285360 B |
| ParseMultiStatementBatch                |     14.0000 μs |      8.2248 μs |     1.2728 μs |     14.5500 μs |        2488 B |
| RowCountInBatch                         |  2,912.6250 μs |    154.4595 μs |    23.9028 μs |  2,920.5500 μs |      294720 B |
| BatchRowCountInBatch                    |  1,990.3250 μs |    352.5063 μs |    54.5507 μs |  2,007.7500 μs |      294720 B |
| RowCountAfterInsert                     |  2,668.1800 μs |    695.2587 μs |   180.5565 μs |  2,619.6000 μs |      250816 B |
| RowCountAfterUpdate                     |  3,492.8000 μs |  1,034.5290 μs |   268.6639 μs |  3,374.0000 μs |      307912 B |
| RowCountAfterSelect                     |    283.6500 μs |     89.7798 μs |    13.8935 μs |    282.4000 μs |       42984 B |
| ConnectionOpen                          |     64.8800 μs |    114.8736 μs |    29.8323 μs |     55.9000 μs |       19128 B |
| CreateSchema                            |  1,328.9500 μs |    499.2707 μs |    77.2627 μs |  1,357.7000 μs |      184272 B |
| CreateTable                             |  1,434.8400 μs |    264.3184 μs |    68.6426 μs |  1,453.5000 μs |      184272 B |
| InsertSingle                            |  2,975.4600 μs |    548.5254 μs |   142.4503 μs |  2,974.0000 μs |      306760 B |
| InsertCustomStartId                     |  3,239.8000 μs |    725.4894 μs |   188.4073 μs |  3,207.1000 μs |      427232 B |
| InsertDefaultColumns                    |  4,126.9900 μs |    829.6655 μs |   215.4615 μs |  4,048.2500 μs |      321280 B |
| InsertNullableColumns                   |  1,765.1500 μs |    374.5708 μs |    97.2748 μs |  1,752.9500 μs |      155136 B |
| InsertNotNullWithoutDefault             |    803.8500 μs |    453.6692 μs |    70.2058 μs |    831.9500 μs |       80696 B |
| CheckConstraintsValidInsert             |  2,988.0500 μs |    257.8727 μs |    66.9687 μs |  2,972.8500 μs |      213888 B |
| CheckConstraintsInvalidInsert           |  1,709.6600 μs |     61.8077 μs |    16.0513 μs |  1,719.0000 μs |      148040 B |
| CheckConstraintsInvalidUpdate           |  2,854.7800 μs |    286.4423 μs |    74.3882 μs |  2,864.3000 μs |      240120 B |
| InsertBatch100                          | 22,758.8500 μs |  3,836.9705 μs |   593.7754 μs | 22,680.6500 μs |     4077336 B |
| InsertBatch100Parallel                  | 34,801.8200 μs | 12,205.5210 μs | 3,169.7351 μs | 36,287.4000 μs |     6074904 B |
| SelectByPk                              |    389.7700 μs |    215.5326 μs |    55.9731 μs |    407.3500 μs |       40528 B |
| SelectJoin                              |    922.6400 μs |    349.5838 μs |    90.7858 μs |    929.2000 μs |       99240 B |
| SelectJoinCount                         |    885.9400 μs |    335.0926 μs |    87.0225 μs |    872.3000 μs |       99240 B |
| AllRowsCount                            |  1,565.9200 μs |    747.1361 μs |   194.0289 μs |  1,483.7000 μs |       87808 B |
| SelectAllRowsCount                      |  2,384.7000 μs |  1,290.0691 μs |   335.0268 μs |  2,330.1000 μs |       87808 B |
| AllRowsSnapshot                         |  1,727.9400 μs |    687.4190 μs |   178.5205 μs |  1,645.0000 μs |       93704 B |
| SelectAllRowsSnapshot                   |    590.7900 μs |    359.0021 μs |    93.2317 μs |    611.2500 μs |       93704 B |
| UpdateByPk                              |  2,244.0800 μs |    691.1172 μs |   179.4809 μs |  2,160.6000 μs |      361328 B |
| UpdateDeleteRoundTrip                   |  3,129.9200 μs |  1,245.1339 μs |   323.3573 μs |  2,928.1000 μs |      391632 B |
| ParameterUpdateDeleteRoundTrip          |  2,739.2400 μs |  1,046.7165 μs |   271.8290 μs |  2,728.3000 μs |      391632 B |
| DeleteByPk                              |  2,920.7600 μs |    625.3051 μs |   162.3897 μs |  2,953.4000 μs |      354392 B |
| ParameterProjection                     |  3,558.8500 μs |    737.0844 μs |   114.0646 μs |  3,557.0000 μs |      313880 B |
| ParameterInsertSingle                   |  2,694.2900 μs |    228.6217 μs |    59.3723 μs |  2,678.3500 μs |      305808 B |
| ParameterInsertRoundTrip                |  6,178.0200 μs |    462.1779 μs |   120.0261 μs |  6,201.4000 μs |      565192 B |
| ParameterInsertNullRoundTrip            |  4,888.3200 μs |    615.9258 μs |   159.9540 μs |  4,814.8000 μs |      377576 B |
| ParameterSelectByNameMatrix             |    641.9750 μs |    433.9976 μs |    67.1616 μs |    653.5000 μs |       81000 B |
| ParameterSelectByIdMatrix               |    571.3500 μs |    209.7049 μs |    32.4521 μs |    569.6500 μs |       55536 B |
| ParameterRoundTripMatrix                |  3,756.6400 μs |    893.2767 μs |   231.9811 μs |  3,690.0000 μs |      377800 B |
| ParameterTypeMatrix                     |  2,647.5200 μs |    629.6421 μs |   163.5160 μs |  2,549.1000 μs |      339456 B |
| ParameterDateCurrencyMatrix             |  2,636.0000 μs |    308.5237 μs |    80.1226 μs |  2,620.6000 μs |      258320 B |
| SelectParameterByName                   |  1,066.2200 μs |    387.7765 μs |   100.7043 μs |  1,051.6000 μs |       81000 B |
| SelectParameterById                     |    652.9250 μs |    196.3668 μs |    30.3880 μs |    653.1000 μs |       55536 B |
| SelectParameterRoundTripMatrix          |  3,501.5000 μs |    613.9449 μs |   159.4395 μs |  3,509.7000 μs |      377800 B |
| SelectParameterTypeMatrix               |  3,261.5000 μs |    498.0577 μs |   129.3440 μs |  3,226.8000 μs |      339488 B |
| SelectParameterDateCurrencyMatrix       |  2,490.5700 μs |    484.2481 μs |   125.7577 μs |  2,564.5500 μs |      258320 B |
| TypedFieldStorageMatrix                 |  6,238.8500 μs |    739.2200 μs |   114.3951 μs |  6,233.4000 μs |      774632 B |
| TypedFieldFunctionMatrix                |  5,341.4750 μs |    593.5923 μs |    91.8591 μs |  5,357.3000 μs |      663560 B |
| TypedFieldCalculationMatrix             |  6,463.7750 μs |  1,045.3646 μs |   161.7713 μs |  6,445.1500 μs |      708456 B |
| TypedFieldAndFunctionBlend              | 11,640.1000 μs |  5,211.8324 μs |   806.5368 μs | 11,958.8500 μs |     1088408 B |
| TypedFieldCompoundPredicateMatrix       |  3,650.5400 μs |  1,069.0224 μs |   277.6217 μs |  3,609.7000 μs |      418056 B |
| TypedFieldCastCalculationMatrix         |  6,443.6250 μs |    283.8809 μs |    43.9309 μs |  6,452.5000 μs |      777352 B |
| CastCalculationMatrix                   |  7,262.2000 μs |  1,159.8448 μs |   301.2080 μs |  7,279.6000 μs |      777352 B |
| TypedFieldNullComparisonMatrix          |  8,114.8200 μs |  2,232.7994 μs |   579.8509 μs |  8,288.5000 μs |      774040 B |
| NullComparisonMatrix                    |  6,036.4500 μs |    361.2872 μs |    55.9096 μs |  6,036.4500 μs |      774040 B |
| TypedFieldTextLengthMatrix              |  7,380.8200 μs |  1,188.1486 μs |   308.5584 μs |  7,330.9000 μs |      830304 B |
| TextLengthMatrix                        |  6,658.6200 μs |  1,356.5352 μs |   352.2879 μs |  6,501.9000 μs |      830336 B |
| TypedFieldTextCaseMatrix                |  7,344.3400 μs |  1,288.5064 μs |   334.6210 μs |  7,335.7000 μs |      735784 B |
| TextCaseMatrix                          |  7,218.8400 μs |  1,248.7214 μs |   324.2890 μs |  7,051.0000 μs |      735816 B |
| TypedFieldPredicateMatrix               |  6,156.9000 μs |  1,370.6705 μs |   212.1128 μs |  6,160.4000 μs |      612072 B |
| StoredProcedureCall                     |    352.0600 μs |    219.6359 μs |    57.0387 μs |    337.2000 μs |       12776 B |
| SequenceNextValue                       |    610.3800 μs |    345.4825 μs |    89.7207 μs |    548.7000 μs |       48112 B |
| SequenceNextValues                      |    658.5200 μs |     80.7086 μs |    20.9598 μs |    655.5000 μs |       48112 B |
| SequenceCurrentValue                    |    653.6250 μs |    341.0651 μs |    52.7802 μs |    666.5500 μs |       52104 B |
| SequenceInsertRoundTrip                 |  4,589.4000 μs |    490.8055 μs |   127.4606 μs |  4,632.2000 μs |      409672 B |
| SequenceInsertExpression                |  3,497.6000 μs |    431.4841 μs |   112.0551 μs |  3,546.8000 μs |      370888 B |
| SequenceSelectProjection                |    453.0600 μs |    216.6378 μs |    56.2601 μs |    473.1000 μs |       36232 B |
| SequenceExpressionFilter                |  3,469.6250 μs |    261.2825 μs |    40.4338 μs |  3,481.1000 μs |      384864 B |
| SequenceCaseWhereMatrix                 |    674.3000 μs |    166.5915 μs |    25.7802 μs |    682.6500 μs |       50584 B |
| SequenceTemporalMatrix                  |  2,269.7400 μs |    651.8405 μs |   169.2809 μs |  2,233.7000 μs |      105736 B |
| SequenceJoinAggregate                   | 13,085.4000 μs |  2,381.2382 μs |   368.4992 μs | 13,100.7000 μs |     1256080 B |
| ExecutionPlan                           |    461.7800 μs |    511.3347 μs |   132.7920 μs |    418.9000 μs |       40048 B |
| ExecutionPlanSelect                     |    675.6000 μs |    480.0347 μs |   124.6635 μs |    749.0000 μs |       40048 B |
| ExecutionPlanJoin                       |    947.8400 μs |    468.4851 μs |   121.6641 μs |    962.7000 μs |       83752 B |
| ExecutionPlanDml                        |    526.1600 μs |    902.7487 μs |   234.4410 μs |    395.6000 μs |       34600 B |
| DebugTraceSelect                        |    513.3600 μs |    203.3041 μs |    52.7974 μs |    512.2000 μs |       46344 B |
| DebugTraceBatch                         |    898.6400 μs |    436.5254 μs |   113.3642 μs |    928.6000 μs |       89704 B |
| DebugTraceJson                          |     83.4900 μs |    131.7839 μs |    34.2239 μs |     70.0500 μs |       17376 B |
| LastExecutionPlansHistory               |    684.3200 μs |    134.1700 μs |    34.8435 μs |    677.1000 μs |       55904 B |
| ParseStringAggregateWithinGroup         |     18.4400 μs |     27.8322 μs |     7.2279 μs |     19.0000 μs |        1144 B |
| Upsert                                  |  5,422.0200 μs |  5,326.4279 μs | 1,383.2564 μs |  4,748.2000 μs |      403200 B |
| MergeInsertThenUpdate                   |      6.0500 μs |     15.4413 μs |     2.3896 μs |      6.7500 μs |             - |
| UpsertInsertThenUpdate                  |  5,148.9000 μs |    571.6899 μs |   148.4660 μs |  5,055.1000 μs |      459072 B |
| StringAggregate                         |    669.0400 μs |     71.9007 μs |    18.6724 μs |    670.5000 μs |       58400 B |
| DateScalar                              |    179.0500 μs |    205.4225 μs |    31.7894 μs |    185.6500 μs |        9464 B |
| ScalarTemporalMatrix                    |  1,091.7250 μs |    337.2648 μs |    52.1921 μs |  1,108.3000 μs |      118400 B |
| MathFunctions                           |  3,966.3500 μs |  4,237.0245 μs |   655.6842 μs |  4,233.0000 μs |      376696 B |
| MathLogBaseFunction                     |    569.4750 μs |    272.9553 μs |    42.2401 μs |    586.4000 μs |       32432 B |
| MathLog2Function                        |      9.4750 μs |      8.2480 μs |     1.2764 μs |      9.3500 μs |             - |
| MathPiFunction                          |    477.3400 μs |    471.8385 μs |   122.5350 μs |    421.5000 μs |       30744 B |
| MathRandFunction                        |    615.7750 μs |    500.2232 μs |    77.4101 μs |    645.0000 μs |       30912 B |
| MathRemainderFunction                   |     13.8750 μs |      9.1443 μs |     1.4151 μs |     14.4000 μs |             - |
| MathTruncFunction                       |     14.1400 μs |     21.9057 μs |     5.6888 μs |     15.1000 μs |             - |
| MathCotFunction                         |    549.4300 μs |     76.5544 μs |    19.8809 μs |    556.8500 μs |       30856 B |
| MySqlUtilityMathFunctions               |      4.9250 μs |     14.3661 μs |     2.2232 μs |      5.5000 μs |             - |
| GreatestLeastModFunctions               |      4.3600 μs |     10.6071 μs |     2.7546 μs |      3.8000 μs |             - |
| Db2AliasMathFunctions                   |      4.4500 μs |      6.9797 μs |     1.0801 μs |      4.7000 μs |             - |
| FirebirdAliasMathFunctions              |      5.0000 μs |      7.6868 μs |     1.9962 μs |      5.8000 μs |             - |
| MathTranscendentalFunctions             |  1,053.9700 μs |    409.3712 μs |   106.3124 μs |    996.4500 μs |      246800 B |
| SqlServerMetadataFunctions              |    426.6600 μs |    272.1682 μs |    70.6812 μs |    418.5000 μs |       42952 B |
| ScopeIdentity                           |    642.0200 μs |    422.8059 μs |   109.8014 μs |    601.5000 μs |       62240 B |
| SqlServerSystemFunctions                |    297.0000 μs |    164.2770 μs |    42.6622 μs |    281.2000 μs |       25336 B |
| SqlServerSpecialFunctions               |  1,541.7250 μs |    690.2490 μs |   106.8168 μs |  1,565.8500 μs |      118424 B |
| SqlServerContextFunctions               |  1,045.8500 μs |    117.9167 μs |    18.2477 μs |  1,046.4000 μs |       94368 B |
| SqlServerTransactionStateFunctions      |    578.2250 μs |    337.0844 μs |    52.1642 μs |    595.7500 μs |       67040 B |
| SqlServerSessionFunctions               |  2,081.4400 μs |    949.5359 μs |   246.5914 μs |  2,059.7000 μs |      389368 B |
| StringBasicFunctions                    |    643.6500 μs |    185.5788 μs |    28.7185 μs |    637.0500 μs |      124264 B |
| StringUtilityFunctions                  |  1,506.9750 μs |    409.1334 μs |    63.3138 μs |  1,513.0000 μs |      317568 B |
| StringMetadataFunctions                 |    998.6200 μs |    839.6903 μs |   218.0649 μs |    956.4000 μs |      104536 B |
| StringEscape                            |    503.8000 μs |    195.2309 μs |    50.7008 μs |    499.4000 μs |       39416 B |
| Translate                               |    653.1200 μs |    233.7062 μs |    60.6928 μs |    680.7000 μs |       34696 B |
| FormatMessage                           |    421.2200 μs |    238.6648 μs |    61.9805 μs |    440.4000 μs |       35072 B |
| IsJson                                  |    348.3600 μs |    201.0461 μs |    52.2110 μs |    361.0000 μs |       31352 B |
| Format                                  |    408.9500 μs |    145.3296 μs |    22.4899 μs |    406.3000 μs |       32216 B |
| ParseFamily                             |  1,538.7200 μs |    600.1233 μs |   155.8501 μs |  1,433.7000 μs |      166520 B |
| Soundex                                 |    586.0600 μs |    174.5652 μs |    45.3340 μs |    586.9000 μs |       64904 B |
| Compression                             |  1,051.1000 μs |    488.8212 μs |   126.9453 μs |  1,004.7000 μs |      208320 B |
| ApproxCountDistinct                     |    998.7600 μs |    497.5931 μs |   129.2233 μs |    997.9000 μs |       79240 B |
| PercentileAggregateFunctions            |  1,149.3000 μs |    442.9902 μs |   115.0431 μs |  1,193.5000 μs |      109400 B |
| SqlServerAggregateFunctions             |    942.4000 μs |    773.0754 μs |   200.7652 μs |    969.9000 μs |       76984 B |
| StringAggregateOrdered                  |  1,415.0200 μs |    597.1360 μs |   155.0743 μs |  1,360.5000 μs |       77024 B |
| StringAggregateDistinct                 |  1,027.3700 μs |    404.0017 μs |   104.9180 μs |  1,036.5500 μs |       89712 B |
| StringAggregateCustomSeparator          |    707.5250 μs |     89.6291 μs |    13.8702 μs |    712.2500 μs |       77024 B |
| StringAggregateLargeGroup               |    670.8200 μs |    267.4038 μs |    69.4439 μs |    654.2000 μs |       86096 B |
| StringAggregateSummaryMatrix            |  1,315.6250 μs |    360.5923 μs |    55.8021 μs |  1,339.6500 μs |      216392 B |
| StringAggregateGroupCaseMatrix          |  3,139.2400 μs |  2,401.2129 μs |   623.5874 μs |  3,178.7000 μs |      564904 B |
| StringAggregationSummaryMatrix          |  1,917.9750 μs |    190.5329 μs |    29.4852 μs |  1,918.6500 μs |      216392 B |
| StringAggregationGroupCaseMatrix        |  3,668.2400 μs |  2,749.0125 μs |   713.9098 μs |  3,223.9000 μs |      566248 B |
| StringAggregationVariants               |  4,063.8600 μs |  1,180.9389 μs |   306.6861 μs |  3,883.8000 μs |      386112 B |
| SequenceNextValue                       |    597.8200 μs |    315.1558 μs |    81.8450 μs |    544.0000 μs |       48112 B |
| ParseJsonExtract                        |      4.5500 μs |      6.9498 μs |     1.0755 μs |      4.4000 μs |         800 B |
| JsonInsertCast                          |    215.9200 μs |    274.9503 μs |    71.4037 μs |    202.1000 μs |       13568 B |
| JsonInsertCastReturnsNull               |    172.6700 μs |    196.4950 μs |    51.0291 μs |    138.9500 μs |       13568 B |
| JsonScalarRead                          |    242.4000 μs |    327.1716 μs |    84.9654 μs |    230.4000 μs |       13072 B |
| JsonPathRead                            |    196.9000 μs |    239.4179 μs |    62.1761 μs |    194.4000 μs |       13720 B |
| JsonMissingPathRead                     |    203.8600 μs |    264.4697 μs |    68.6819 μs |    207.2000 μs |       12968 B |
| JsonMissingPathReturnsNull              |    269.5750 μs |    116.2073 μs |    17.9832 μs |    272.0500 μs |       12968 B |
| JsonQueryRootFragment                   |    257.7400 μs |    231.6601 μs |    60.1614 μs |    262.2000 μs |       13112 B |
| JsonModifyReplace                       |    546.9000 μs |    404.4648 μs |    62.5914 μs |    532.4000 μs |       55016 B |
| JsonTypedFieldMatrix                    |  8,845.5800 μs |  3,259.6522 μs |   846.5213 μs |  9,082.3000 μs |      677064 B |
| JsonEachFromArray                       |      8.3600 μs |      9.3238 μs |     2.4214 μs |      9.0000 μs |             - |
| JsonEachFromObject                      |      8.1000 μs |     12.1768 μs |     3.1623 μs |      9.7000 μs |             - |
| JsonTreeStructure                       |     11.3600 μs |     18.1483 μs |     4.7131 μs |     11.8000 μs |             - |
| OpenJsonArray                           |    300.3200 μs |    195.4369 μs |    50.7543 μs |    276.3000 μs |       34272 B |
| CreateTableWithFK                       |  1,897.8250 μs |     94.4016 μs |    14.6088 μs |  1,896.4000 μs |      355688 B |
| CreateTableWithFKInsert                 |  2,003.8000 μs |    456.2088 μs |    70.5988 μs |  1,993.2000 μs |      355800 B |
| InsertInTableWithFK                     |  2,056.3800 μs |    496.4955 μs |   128.9383 μs |  2,001.0000 μs |      355800 B |
| DropTable                               |  1,228.3200 μs |    420.4711 μs |   109.1950 μs |  1,198.3000 μs |      184272 B |
| TempTableCreateAndUse                   |  2,282.6500 μs |    796.8636 μs |   206.9430 μs |  2,236.3500 μs |      276536 B |
| TempTableCrossConnectionIsolation       |  1,929.1900 μs |    690.5611 μs |   179.3365 μs |  1,945.4500 μs |      168280 B |
| ResetVolatileData                       |    140.4000 μs |    251.1141 μs |    65.2135 μs |    155.9000 μs |       20616 B |
| ResetAllVolatileData                    |    132.0200 μs |    261.1044 μs |    67.8080 μs |    137.7000 μs |       20672 B |
| ConnectionReopenAfterClose              |     93.9000 μs |    108.5396 μs |    16.7966 μs |     95.0500 μs |       19616 B |
| FluentSchemaBuild                       |      8.6250 μs |     12.1166 μs |     1.8751 μs |      9.1500 μs |         216 B |
| FluentSeed100                           |     34.0400 μs |     62.4989 μs |    16.2308 μs |     28.7000 μs |        8576 B |
| FluentSeed1000                          |    107.3500 μs |     55.5643 μs |     8.5986 μs |    107.4000 μs |       80576 B |
| FluentScenarioCompose                   |      6.1000 μs |     15.0070 μs |     2.3224 μs |      6.2500 μs |        1856 B |
| SchemaSnapshotExport                    |     34.1200 μs |     61.7608 μs |    16.0391 μs |     39.9000 μs |        1960 B |
| SchemaSnapshotToJson                    |     54.0800 μs |     44.0351 μs |    11.4358 μs |     50.2000 μs |       16704 B |
| SchemaSnapshotLoadJson                  |     26.7600 μs |     40.9307 μs |    10.6296 μs |     33.3000 μs |        1032 B |
| SchemaSnapshotApply                     |     46.9500 μs |     44.7031 μs |     6.9179 μs |     47.8500 μs |        1960 B |
| SchemaSnapshotRoundTrip                 |    141.1750 μs |    124.7843 μs |    19.3105 μs |    142.8000 μs |       20920 B |
| SchemaSnapshotCompare                   |    214.7600 μs |    223.8214 μs |    58.1257 μs |    204.3000 μs |       24080 B |
| TemporalCurrentTimestamp                |    207.0800 μs |    243.2241 μs |    63.1645 μs |    194.7000 μs |        9464 B |
| TemporalDateAdd                         |    489.8000 μs |    276.2473 μs |    71.7405 μs |    494.2000 μs |       36024 B |
| TemporalNowWhere                        |    262.4600 μs |    258.7522 μs |    67.1971 μs |    266.4000 μs |       14880 B |
| TemporalNowOrderBy                      |    518.8600 μs |    433.2216 μs |   112.5063 μs |    505.3000 μs |       50712 B |
| TemporalFieldMatrix                     |  5,534.4200 μs |  1,833.2627 μs |   476.0925 μs |  5,467.5000 μs |      684272 B |
| TemporalComparisonMatrix                |  8,196.2400 μs |  5,291.3056 μs | 1,374.1353 μs |  8,074.1000 μs |      660272 B |
| TemporalArithmeticMatrix                |  7,591.4500 μs |    355.0830 μs |    92.2139 μs |  7,549.3500 μs |      763640 B |
| TemporalDateTrunc                       |  2,019.3200 μs |    614.8553 μs |   159.6760 μs |  2,049.5000 μs |      213384 B |
| TemporalTimeZoneOffset                  |  2,710.1000 μs |    783.4701 μs |   203.4647 μs |  2,658.4000 μs |      366752 B |
| TemporalFromParts                       |  1,611.2000 μs |    421.9813 μs |    65.3021 μs |  1,619.7000 μs |      227584 B |
| TemporalEndOfMonth                      |    434.3000 μs |    142.4790 μs |    37.0014 μs |    434.3000 μs |       32136 B |
| TemporalDateDiffBig                     |  1,340.1500 μs |    546.7014 μs |    84.6026 μs |  1,373.1000 μs |      180728 B |
| SavepointCreate                         |     72.4200 μs |    149.1195 μs |    38.7259 μs |     83.8000 μs |        2096 B |
| RollbackToSavepoint                     |  2,904.2900 μs |    347.5268 μs |    90.2516 μs |  2,865.0500 μs |      301656 B |
| ReleaseSavepoint                        |      5.2600 μs |     14.9795 μs |     3.8901 μs |      6.4000 μs |             - |
| NestedSavepointFlow                     |  4,790.0250 μs |    499.8828 μs |    77.3574 μs |  4,758.2000 μs |      337048 B |
| TransactionCommit                       |  3,367.5000 μs |    472.7132 μs |   122.7621 μs |  3,333.1000 μs |      266200 B |
| TransactionRollback                     |  3,003.8800 μs |     97.0933 μs |    25.2148 μs |  3,001.0000 μs |      266200 B |
| TransactionalUpdateDeleteCommit         |  3,957.3250 μs |    261.6626 μs |    40.4926 μs |  3,968.6500 μs |      395136 B |
| ParameterTransactionCommit              |  3,674.6250 μs |    433.7070 μs |    67.1166 μs |  3,686.0000 μs |      566488 B |
| ParameterTransactionRollback            |  3,012.6200 μs |    606.2521 μs |   157.4417 μs |  2,956.0000 μs |      333224 B |
| TempTableRollback                       |  1,175.9750 μs |    241.8525 μs |    37.4269 μs |  1,190.4000 μs |      137632 B |
