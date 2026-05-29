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
| CteSimple                               |    426.6000 μs |    136.9149 μs |    21.1877 μs |    419.6000 μs |       47824 B |
| SelectCteSimple                         |    481.7800 μs |    408.1113 μs |   105.9852 μs |    478.1000 μs |       47824 B |
| WindowRowNumber                         |    776.3400 μs |    677.4869 μs |   175.9412 μs |    668.1000 μs |       63952 B |
| WindowLag                               |    538.1000 μs |    354.1525 μs |    91.9723 μs |    520.8000 μs |       74528 B |
| SelectExistsPredicate                   |    708.6800 μs |    417.3343 μs |   108.3804 μs |    749.5000 μs |      134064 B |
| SelectNotExistsPredicate                |    690.3000 μs |    418.4751 μs |   108.6767 μs |    635.6000 μs |      125336 B |
| SelectLeftJoinAntiJoin                  |    673.6750 μs |    114.2334 μs |    17.6777 μs |    675.8000 μs |      201792 B |
| SelectCorrelatedCount                   |  1,132.0800 μs |    508.5489 μs |   132.0685 μs |  1,155.7000 μs |      170472 B |
| SelectScalarCaseMatrix                  |  2,086.1200 μs |    936.7120 μs |   243.2611 μs |  1,939.5000 μs |      332392 B |
| GroupByHaving                           |    782.6250 μs |    615.8013 μs |    95.2959 μs |    783.6000 μs |      197656 B |
| SelectGroupByHaving                     |    986.6750 μs |    368.4201 μs |    57.0134 μs |  1,005.6500 μs |      197656 B |
| UnionAllProjection                      |    742.3250 μs |    280.3989 μs |    43.3920 μs |    746.5000 μs |       79376 B |
| SelectUnionAllProjection                |    794.0400 μs |    274.2469 μs |    71.2211 μs |    763.8000 μs |       79376 B |
| UnionDistinctProjection                 |    611.7250 μs |    212.5503 μs |    32.8924 μs |    619.9000 μs |      100696 B |
| SelectUnionDistinctProjection           |    847.7750 μs |    201.8255 μs |    31.2327 μs |    847.5000 μs |      100696 B |
| DistinctProjection                      |    407.2900 μs |    351.6743 μs |    91.3287 μs |    382.9500 μs |       57968 B |
| SelectDistinctProjection                |    614.8000 μs |    203.5291 μs |    31.4963 μs |    627.1500 μs |       57968 B |
| MultiJoinAggregate                      |    788.8250 μs |    107.4419 μs |    16.6268 μs |    785.9000 μs |      262160 B |
| SelectMultiJoinAggregate                |  1,061.3500 μs |    202.1116 μs |    31.2770 μs |  1,050.3000 μs |      262160 B |
| SelectScalarSubquery                    |    813.7600 μs |    203.8463 μs |    52.9382 μs |    812.5000 μs |       66400 B |
| SelectInSubquery                        |    690.7000 μs |    329.9381 μs |    85.6839 μs |    648.1000 μs |      115048 B |
| SelectNotInSubquery                     |    680.1500 μs |    461.7876 μs |    71.4621 μs |    671.3000 μs |      115320 B |
| SelectBetweenLikeOrderByMatrix          |    532.8800 μs |    411.3661 μs |   106.8305 μs |    506.5000 μs |       82040 B |
| CrossApplyProjection                    |  1,268.6400 μs |    787.1778 μs |   204.4276 μs |  1,285.4000 μs |      279624 B |
| SelectCrossApplyProjection              |  1,557.7000 μs |    820.2134 μs |   213.0068 μs |  1,431.1000 μs |      279624 B |
| OuterApplyProjection                    |  1,239.6200 μs |    526.2151 μs |   136.6564 μs |  1,206.7000 μs |      303368 B |
| SelectOuterApplyProjection              |  1,208.0250 μs |    493.4465 μs |    76.3614 μs |  1,198.1500 μs |      303368 B |
| PagedNameProjection                     |    698.0900 μs |    384.2310 μs |    99.7836 μs |    697.2500 μs |       76952 B |
| SelectPagedNameProjection               |    464.8800 μs |    381.3628 μs |    99.0387 μs |    448.0000 μs |       76952 B |
| ParseSimpleSelect                       |     12.6200 μs |     14.7344 μs |     3.8265 μs |     11.4000 μs |         360 B |
| ParseComplexJoin                        |     18.7000 μs |     18.3725 μs |     4.7713 μs |     20.7000 μs |        2184 B |
| ParseInsertReturning                    |     15.4400 μs |     24.0004 μs |     6.2328 μs |     15.8000 μs |        1040 B |
| ParseOnConflictDoUpdate                 |     12.6100 μs |     19.5619 μs |     5.0802 μs |     15.4500 μs |        1616 B |
| ParseAutoDialectTopLimitFetch           |      9.6250 μs |     15.1398 μs |     2.3429 μs |     10.3500 μs |         648 B |
| PivotCount                              |    873.3500 μs |    333.6125 μs |    86.6381 μs |    840.6500 μs |       61856 B |
| SelectPivotCount                        |    696.7300 μs |    167.0140 μs |    43.3730 μs |    712.8500 μs |       61856 B |
| ReturningInsert                         |  2,801.0500 μs |    401.4660 μs |    62.1273 μs |  2,811.5500 μs |      306184 B |
| BatchReturningInsert                    |  2,695.2000 μs |    390.2749 μs |    60.3955 μs |  2,716.3000 μs |      306192 B |
| ReturningUpdate                         |  3,704.0500 μs |    833.3586 μs |   128.9632 μs |  3,698.2000 μs |      360416 B |
| MergeBasic                              |  3,380.0250 μs |    592.5623 μs |    91.6997 μs |  3,350.7500 μs |      402192 B |
| RelationalComposite                     | 11,062.1500 μs |  1,355.6415 μs |   209.7870 μs | 11,091.6000 μs |     2713104 B |
| SelectRelationalComposite               | 10,800.9000 μs |    546.6320 μs |    84.5919 μs | 10,794.8500 μs |     2713104 B |
| SelectApplyProjection                   |  2,330.5750 μs |    686.3049 μs |   106.2064 μs |  2,298.3500 μs |      581752 B |
| SelectWindowFunctions                   |  1,370.6300 μs |    615.3821 μs |   159.8128 μs |  1,409.7500 μs |      210984 B |
| SelectScalarSubqueryCaseMatrix          |  1,796.7900 μs |    892.1306 μs |   231.6835 μs |  1,674.2500 μs |      332392 B |
| SelectRangeAndPivot                     |  3,961.7500 μs |    498.9801 μs |    77.2177 μs |  3,968.2000 μs |      711440 B |
| InListPredicate                         |    671.2600 μs |    394.0922 μs |   102.3445 μs |    687.4000 μs |       63728 B |
| BetweenPredicate                        |    441.2200 μs |    246.8962 μs |    64.1181 μs |    446.2000 μs |       62824 B |
| LikePredicate                           |    615.3000 μs |    537.6746 μs |   139.6324 μs |    680.2000 μs |       70736 B |
| NotLikePredicate                        |    590.6250 μs |    342.8276 μs |    53.0530 μs |    612.1500 μs |       73152 B |
| NotEqualPredicate                       |    479.0750 μs |    199.1617 μs |    30.8205 μs |    486.7000 μs |       73144 B |
| EqualPredicate                          |    627.0400 μs |    626.2199 μs |   162.6273 μs |    584.7000 μs |       71888 B |
| GreaterThanPredicate                    |    656.6000 μs |    336.5018 μs |    87.3884 μs |    602.9000 μs |       63664 B |
| LessThanPredicate                       |    559.5700 μs |    526.0114 μs |   136.6035 μs |    511.9500 μs |       63664 B |
| GreaterThanOrEqualPredicate             |    564.0200 μs |    351.3716 μs |    91.2501 μs |    548.2000 μs |       64088 B |
| LessThanOrEqualPredicate                |    460.0250 μs |    290.7528 μs |    44.9943 μs |    445.1500 μs |       64088 B |
| NotInSubqueryNull                       |  1,705.2100 μs |    811.0110 μs |   210.6170 μs |  1,629.3500 μs |      273736 B |
| SelectInListPredicate                   |    479.9800 μs |    282.6230 μs |    73.3963 μs |    463.1000 μs |       63728 B |
| SelectBetweenPredicate                  |    626.8300 μs |    295.3574 μs |    76.7034 μs |    615.6500 μs |       62824 B |
| SelectLikePredicate                     |    582.5600 μs |    322.7316 μs |    83.8124 μs |    611.8000 μs |       70736 B |
| SelectNotLikePredicate                  |    469.4300 μs |    182.0449 μs |    47.2765 μs |    460.2500 μs |       73152 B |
| SelectNotEqualPredicate                 |    735.8500 μs |    546.1452 μs |    84.5166 μs |    751.8000 μs |       73144 B |
| SelectEqualPredicate                    |    509.3700 μs |    262.5322 μs |    68.1788 μs |    476.1500 μs |       71888 B |
| SelectGreaterThanPredicate              |    564.0750 μs |    382.1892 μs |    59.1442 μs |    538.7500 μs |       63664 B |
| SelectLessThanPredicate                 |    488.7250 μs |    139.6093 μs |    21.6047 μs |    491.8500 μs |       63664 B |
| SelectGreaterThanOrEqualPredicate       |    479.9750 μs |    267.8915 μs |    41.4565 μs |    475.6500 μs |       64088 B |
| SelectLessThanOrEqualPredicate          |    520.1900 μs |    301.8721 μs |    78.3952 μs |    513.7500 μs |       64088 B |
| SelectNotInSubqueryNull                 |  1,391.1500 μs |    583.8169 μs |    90.3463 μs |  1,424.9500 μs |      273736 B |
| SelectBetweenLikeOrderBy                |    530.0600 μs |    297.2278 μs |    77.1891 μs |    531.1000 μs |       82040 B |
| CteMaterializedHint                     |      4.6400 μs |     12.8163 μs |     3.3284 μs |      6.3000 μs |             - |
| SelectCteMaterializedHint               |      5.4800 μs |     11.6523 μs |     3.0261 μs |      6.0000 μs |             - |
| DistinctOnProjection                    |      5.9600 μs |     12.3118 μs |     3.1973 μs |      6.8000 μs |             - |
| SelectDistinctOnProjection              |      6.0750 μs |     16.7046 μs |     2.5851 μs |      7.1000 μs |             - |
| OrderByNameMatrix                       |    619.5250 μs |    476.3935 μs |    73.7224 μs |    610.6000 μs |       67328 B |
| SelectOrderByName                       |    416.1400 μs |    205.3974 μs |    53.3411 μs |    397.7000 μs |       67328 B |
| SelectOrderByNameMatrix                 |    434.6500 μs |    236.9412 μs |    61.5329 μs |    419.2500 μs |       67328 B |
| OrderByOrdinalMatrix                    |    507.6000 μs |    294.7874 μs |    76.5553 μs |    496.6000 μs |       72016 B |
| SelectOrderByOrdinal                    |    890.1200 μs |    296.9672 μs |    77.1214 μs |    913.2000 μs |       72016 B |
| SelectOrderByOrdinalMatrix              |    498.4500 μs |    127.9827 μs |    19.8055 μs |    496.5500 μs |       72016 B |
| OrderByNameDescendingMatrix             |    479.5000 μs |    260.9270 μs |    40.3787 μs |    491.2000 μs |       67880 B |
| SelectOrderByNameDescending             |    414.2900 μs |    323.2301 μs |    83.9418 μs |    369.4500 μs |       67880 B |
| SelectOrderByNameDescendingMatrix       |    400.0200 μs |    355.5289 μs |    92.3297 μs |    337.3000 μs |       67880 B |
| NamePaginationMatrix                    |    606.1750 μs |    383.2925 μs |    59.3149 μs |    608.4500 μs |       93560 B |
| SelectNamePaginationMatrix              |    590.6000 μs |    198.6141 μs |    30.7358 μs |    591.1500 μs |       93560 B |
| GroupByNameInitialMatrix                |  2,440.1000 μs |    585.3423 μs |    90.5824 μs |  2,460.4500 μs |      311952 B |
| SelectGroupByNameInitialMatrix          |  2,406.5500 μs |    420.8571 μs |    65.1281 μs |  2,415.0000 μs |      311952 B |
| GroupByNameHavingMatrix                 |    797.3250 μs |    628.0108 μs |    97.1854 μs |    761.7000 μs |      100176 B |
| SelectGroupByNameHaving                 |    691.3000 μs |    269.5515 μs |    41.7134 μs |    694.3000 μs |      100176 B |
| SelectGroupByNameHavingMatrix           |    634.9000 μs |    412.7211 μs |   107.1824 μs |    599.4000 μs |      100176 B |
| GroupByOrdinalMatrix                    |      4.7600 μs |      9.6673 μs |     2.5106 μs |      5.9000 μs |             - |
| SelectGroupByOrdinal                    |      5.0400 μs |      9.7361 μs |     2.5284 μs |      6.2000 μs |             - |
| SelectGroupByOrdinalMatrix              |      6.6400 μs |      7.7951 μs |     2.0244 μs |      6.8000 μs |             - |
| DistinctOrderByOrdinalMatrix            |    500.1250 μs |    382.9917 μs |    59.2684 μs |    510.5000 μs |       81224 B |
| SelectDistinctOrderByOrdinal            |    547.3500 μs |    291.8883 μs |    75.8025 μs |    530.7500 μs |       81224 B |
| SelectDistinctOrderByOrdinalMatrix      |    489.2000 μs |    310.1570 μs |    80.5468 μs |    463.4000 μs |       81224 B |
| DistinctLikeOrderByOrdinalMatrix        |    484.9800 μs |    298.1361 μs |    77.4250 μs |    497.1000 μs |       87736 B |
| SelectDistinctLikeOrderByOrdinal        |    830.8800 μs |    660.3736 μs |   171.4969 μs |    783.2000 μs |       87736 B |
| SelectDistinctLikeOrderByOrdinalMatrix  |    637.0800 μs |    381.1273 μs |    98.9776 μs |    598.9000 μs |       87736 B |
| JoinTypedExpressionMatrix               |  1,608.7250 μs |    261.8243 μs |    40.5176 μs |  1,613.2000 μs |      348000 B |
| JoinNullAggregateMatrix                 |  1,676.8250 μs |    576.4095 μs |    89.2000 μs |  1,678.3500 μs |      392296 B |
| JoinCastNullMatrix                      |  1,770.8300 μs |    796.3227 μs |   206.8025 μs |  1,725.2500 μs |      367864 B |
| JoinCastTextComparisonMatrix            |  1,470.3500 μs |    519.6258 μs |    80.4127 μs |  1,441.0000 μs |      386376 B |
| JoinHavingCastMatrix                    |  2,458.7000 μs |    294.1242 μs |    45.5160 μs |  2,458.5000 μs |      371424 B |
| JoinLengthNumericMatrix                 |  1,459.9000 μs |    401.0866 μs |    62.0686 μs |  1,445.6000 μs |      405320 B |
| JoinTextCaseLengthMatrix                |  1,345.1750 μs |    355.5400 μs |    55.0202 μs |  1,326.4000 μs |      385136 B |
| JoinDistinctCaseMatrix                  |  1,182.8000 μs |    328.7133 μs |    50.8688 μs |  1,168.6000 μs |      341440 B |
| JoinDistinctHavingMatrix                |  1,633.8500 μs |    191.0277 μs |    29.5617 μs |  1,633.1500 μs |      389320 B |
| SelectJoinTypedExpressionMatrix         |  1,713.9750 μs |    572.6395 μs |    88.6166 μs |  1,676.5000 μs |      348000 B |
| SelectJoinNullAggregateMatrix           |  1,686.8500 μs |    313.8126 μs |    48.5628 μs |  1,690.8000 μs |      392296 B |
| SelectJoinCastNullMatrix                |  1,564.4100 μs |    668.9267 μs |   173.7181 μs |  1,521.9500 μs |      367864 B |
| SelectJoinCastTextComparisonMatrix      |  1,792.7200 μs |    706.0058 μs |   183.3475 μs |  1,698.7000 μs |      386376 B |
| SelectJoinHavingCastMatrix              |  2,522.0750 μs |    376.7871 μs |    58.3082 μs |  2,505.6500 μs |      371424 B |
| SelectJoinLengthNumericMatrix           |  1,803.2500 μs |    537.4287 μs |    83.1677 μs |  1,807.3000 μs |      405320 B |
| SelectJoinTextCaseLengthMatrix          |  1,893.9000 μs |    291.2664 μs |    45.0738 μs |  1,886.0000 μs |      385136 B |
| SelectJoinDistinctCaseMatrix            |  1,196.0750 μs |    379.0647 μs |    58.6607 μs |  1,176.6500 μs |      341440 B |
| SelectJoinDistinctHavingMatrix          |  1,764.9000 μs |    548.6716 μs |    84.9075 μs |  1,777.8500 μs |      389320 B |
| SelectJoinTemporalMatrix                |  1,628.3100 μs |    547.7554 μs |   142.2503 μs |  1,622.0500 μs |      341360 B |
| SelectJoinWindowMatrix                  |  1,295.8800 μs |    834.7081 μs |   216.7710 μs |  1,214.4000 μs |      310736 B |
| SelectJoinWindowTemporalMatrix          |  1,948.8800 μs |    603.9532 μs |   156.8447 μs |  1,883.0000 μs |      359256 B |
| SelectJoinWindowAggregateTemporalMatrix |  3,817.1000 μs |  1,141.5351 μs |   296.4530 μs |  3,861.8000 μs |      482352 B |
| StringSplitProjection                   |    805.3500 μs |    486.5383 μs |    75.2923 μs |    819.8500 μs |       97832 B |
| SelectStringSplitFunction               |    810.8200 μs |    631.4908 μs |   163.9961 μs |    743.1000 μs |       97832 B |
| ForJsonPathProjection                   |  1,313.8250 μs |    264.8162 μs |    40.9806 μs |  1,307.9500 μs |      143144 B |
| SelectForJsonPath                       |  1,339.3400 μs |    406.3276 μs |   105.5220 μs |  1,268.2000 μs |      143144 B |
| JoinWindowTemporalMatrix                |  1,851.6250 μs |    754.7023 μs |   116.7910 μs |  1,806.9000 μs |      359256 B |
| JoinTemporalMatrix                      |  1,412.4000 μs |    344.7038 μs |    53.3433 μs |  1,389.9000 μs |      341360 B |
| JoinWindowMatrix                        |  1,065.8000 μs |    253.6499 μs |    39.2526 μs |  1,049.6500 μs |      310736 B |
| JoinWindowAggregateTemporalMatrix       |  2,848.8750 μs |    239.3609 μs |    37.0414 μs |  2,854.8500 μs |      482352 B |
| ApplyTemporalComposite                  |  3,377.1500 μs |    640.5033 μs |    99.1186 μs |  3,410.3500 μs |      922152 B |
| SelectApplyTemporalComposite            |  3,280.9000 μs |    403.8728 μs |    62.4998 μs |  3,295.7000 μs |      922152 B |
| ApplyWindowTemporalComposite            |  4,949.6250 μs |    686.9088 μs |   106.2999 μs |  4,953.3500 μs |     1249072 B |
| SelectApplyWindowTemporalComposite      |  5,243.0750 μs |  2,003.0279 μs |   309.9708 μs |  5,172.0000 μs |     1249072 B |
| PartitionPruningSelect                  |    885.6200 μs |    428.1777 μs |   111.1964 μs |    821.2000 μs |      139480 B |
| SelectPartitionPruning                  |    810.6750 μs |    387.0343 μs |    59.8940 μs |    820.6000 μs |      139480 B |
| WindowLead                              |    665.0100 μs |    355.4442 μs |    92.3077 μs |    621.7500 μs |       74568 B |
| WindowRankDenseRank                     |  1,624.9500 μs |    549.6017 μs |    85.0515 μs |  1,611.4500 μs |      180832 B |
| WindowFirstLastValue                    |    882.5250 μs |    134.9658 μs |    20.8861 μs |    879.9000 μs |      124912 B |
| WindowNtile                             |    624.3700 μs |    400.6239 μs |   104.0407 μs |    627.0500 μs |       96920 B |
| WindowPercentRankCumeDist               |  1,268.0200 μs |    423.9823 μs |   110.1069 μs |  1,262.8000 μs |      137880 B |
| WindowNthValue                          |      0.3300 μs |      1.7037 μs |     0.4424 μs |      0.0500 μs |             - |
| SelectWindowRankDenseRank               |  1,660.7600 μs |    701.3826 μs |   182.1468 μs |  1,609.9000 μs |      180832 B |
| SelectWindowFirstLastValue              |  1,088.9750 μs |    249.8294 μs |    38.6614 μs |  1,085.7000 μs |      124912 B |
| SelectWindowNtile                       |    593.4250 μs |    165.8642 μs |    25.6677 μs |    595.0000 μs |       96920 B |
| SelectWindowPercentRankCumeDist         |  1,391.7500 μs |    698.8883 μs |   108.1537 μs |  1,390.9500 μs |      137880 B |
| SelectWindowNthValue                    |      0.0250 μs |      0.3231 μs |     0.0500 μs |      0.0000 μs |             - |
| InsertBatch10                           |  5,403.3400 μs |  1,628.2018 μs |   422.8388 μs |  5,275.4000 μs |      647000 B |
| BatchInsert10                           |  3,432.7000 μs |    498.8452 μs |    77.1968 μs |  3,418.1500 μs |      379424 B |
| BatchInsert100                          | 11,914.6800 μs | 12,990.2876 μs | 3,373.5364 μs |  9,914.8000 μs |     1572960 B |
| BatchMixedReadWrite                     |  3,905.2200 μs |  1,131.3237 μs |   293.8012 μs |  3,983.4000 μs |      364056 B |
| BatchScalar                             |  2,801.6300 μs |    724.4579 μs |   188.1394 μs |  2,735.9500 μs |      349312 B |
| BatchNonQuery                           |  3,046.3700 μs |    601.6226 μs |   156.2395 μs |  3,016.5500 μs |      341240 B |
| BatchReaderMultiResult                  |  3,291.3750 μs |    365.8507 μs |    56.6158 μs |  3,291.7000 μs |      347280 B |
| BatchTransactionControl                 |  2,661.4200 μs |    769.2672 μs |   199.7763 μs |  2,675.0000 μs |      284752 B |
| ParseMultiStatementBatch                |     14.2500 μs |     40.1286 μs |     6.2099 μs |     15.1500 μs |        2488 B |
| RowCountInBatch                         |  2,383.9600 μs |    738.5174 μs |   191.7906 μs |  2,288.6000 μs |      293960 B |
| BatchRowCountInBatch                    |  2,764.9500 μs |    532.2840 μs |    82.3715 μs |  2,798.6500 μs |      293960 B |
| RowCountAfterInsert                     |  2,396.3900 μs |    806.8281 μs |   209.5307 μs |  2,333.9500 μs |      250360 B |
| RowCountAfterUpdate                     |  2,552.2100 μs |    458.2014 μs |   118.9934 μs |  2,537.3500 μs |      307152 B |
| RowCountAfterSelect                     |    460.5000 μs |    384.0356 μs |    99.7328 μs |    424.7000 μs |       42832 B |
| ConnectionOpen                          |     67.3000 μs |    139.7914 μs |    36.3034 μs |     52.0000 μs |       19080 B |
| CreateSchema                            |  1,315.6250 μs |    355.0342 μs |    54.9419 μs |  1,305.2000 μs |      183968 B |
| CreateTable                             |  1,826.8300 μs |    459.8360 μs |   119.4180 μs |  1,845.7500 μs |      183968 B |
| InsertSingle                            |  3,067.1400 μs |    486.7554 μs |   126.4088 μs |  3,071.8000 μs |      306192 B |
| InsertCustomStartId                     |  3,653.8600 μs |  1,159.9316 μs |   301.2306 μs |  3,582.5000 μs |      426168 B |
| InsertDefaultColumns                    |  3,159.6500 μs |    752.3227 μs |   116.4228 μs |  3,137.5500 μs |      320512 B |
| InsertNullableColumns                   |  1,934.5200 μs |    556.2026 μs |   144.4441 μs |  1,881.9000 μs |      154368 B |
| InsertNotNullWithoutDefault             |    963.1750 μs |    293.5301 μs |    45.4241 μs |    958.6000 μs |       80240 B |
| CheckConstraintsValidInsert             |  2,696.2800 μs |    462.5341 μs |   120.1186 μs |  2,714.0000 μs |      213120 B |
| CheckConstraintsInvalidInsert           |  2,254.0200 μs |    475.7475 μs |   123.5501 μs |  2,192.4000 μs |      147272 B |
| CheckConstraintsInvalidUpdate           |  2,874.2500 μs |    315.7115 μs |    81.9893 μs |  2,880.8500 μs |      239200 B |
| InsertBatch100                          | 26,211.4100 μs | 10,471.5382 μs | 2,719.4252 μs | 25,408.3500 μs |     4061680 B |
| InsertBatch100Parallel                  | 25,520.0800 μs |  9,303.8474 μs | 2,416.1796 μs | 25,574.2000 μs |     6054624 B |
| SelectByPk                              |    408.6200 μs |    197.0442 μs |    51.1717 μs |    423.9000 μs |       40376 B |
| SelectJoin                              |  1,060.6750 μs |    736.0387 μs |   113.9028 μs |  1,073.2000 μs |       99088 B |
| SelectJoinCount                         |    966.8400 μs |    349.6758 μs |    90.8097 μs |    915.5000 μs |       99088 B |
| AllRowsCount                            |  1,019.2200 μs |    268.2120 μs |    69.6538 μs |  1,016.0000 μs |       87352 B |
| SelectAllRowsCount                      |    778.6100 μs |    357.0327 μs |    92.7203 μs |    805.4500 μs |       87352 B |
| AllRowsSnapshot                         |    858.8500 μs |    253.4168 μs |    39.2165 μs |    854.5500 μs |       93248 B |
| SelectAllRowsSnapshot                   |    888.5800 μs |    282.0616 μs |    73.2505 μs |    909.7000 μs |       93248 B |
| UpdateByPk                              |  2,982.8500 μs |    572.9996 μs |    88.6723 μs |  2,966.4500 μs |      360416 B |
| UpdateDeleteRoundTrip                   |  3,428.1750 μs |    479.0993 μs |    74.1411 μs |  3,416.6500 μs |      390416 B |
| ParameterUpdateDeleteRoundTrip          |  4,029.7800 μs |    919.5344 μs |   238.8002 μs |  3,979.0000 μs |      390384 B |
| DeleteByPk                              |  2,858.6250 μs |    425.7673 μs |    65.8880 μs |  2,859.2500 μs |      353480 B |
| ParameterProjection                     |  2,715.6600 μs |    245.7127 μs |    63.8108 μs |  2,744.0000 μs |      313232 B |
| ParameterInsertSingle                   |  3,021.9600 μs |    231.7378 μs |    60.1816 μs |  3,028.1000 μs |      305032 B |
| ParameterInsertRoundTrip                |  6,290.0250 μs |  2,857.8131 μs |   442.2497 μs |  6,319.6000 μs |      563968 B |
| ParameterInsertNullRoundTrip            |  3,746.8200 μs |    538.2383 μs |   139.7788 μs |  3,721.0000 μs |      376776 B |
| ParameterSelectByNameMatrix             |    701.5400 μs |    442.5479 μs |   114.9283 μs |    656.9000 μs |       80848 B |
| ParameterSelectByIdMatrix               |    609.7400 μs |    230.5948 μs |    59.8847 μs |    594.9000 μs |       55384 B |
| ParameterRoundTripMatrix                |  3,968.1800 μs |  1,222.2725 μs |   317.4203 μs |  3,946.6000 μs |      377032 B |
| ParameterTypeMatrix                     |  2,598.1600 μs |    360.1941 μs |    93.5413 μs |  2,640.6000 μs |      338872 B |
| ParameterDateCurrencyMatrix             |  2,284.0900 μs |    436.4005 μs |   113.3318 μs |  2,251.0500 μs |      257704 B |
| SelectParameterByName                   |    709.8800 μs |    412.9136 μs |   107.2324 μs |    667.4000 μs |       80848 B |
| SelectParameterById                     |    605.7200 μs |    265.2246 μs |    68.8780 μs |    610.5000 μs |       55384 B |
| SelectParameterRoundTripMatrix          |  4,930.8800 μs |  1,420.3243 μs |   368.8537 μs |  4,777.2000 μs |      377000 B |
| SelectParameterTypeMatrix               |  3,062.4200 μs |  2,093.3033 μs |   543.6242 μs |  2,740.9000 μs |      338872 B |
| SelectParameterDateCurrencyMatrix       |  2,662.4000 μs |    368.7619 μs |    95.7663 μs |  2,629.8000 μs |      257704 B |
| TypedFieldStorageMatrix                 |  6,294.9400 μs |  1,267.2015 μs |   329.0882 μs |  6,333.7000 μs |      773408 B |
| TypedFieldFunctionMatrix                |  6,355.8250 μs |  1,167.1051 μs |   180.6108 μs |  6,340.0500 μs |      662648 B |
| TypedFieldCalculationMatrix             |  7,011.1750 μs |    848.1161 μs |   131.2469 μs |  6,975.8500 μs |      707544 B |
| TypedFieldAndFunctionBlend              |  7,606.9100 μs |  2,721.3098 μs |   706.7155 μs |  7,567.2500 μs |     1083296 B |
| TypedFieldCompoundPredicateMatrix       |  4,016.2600 μs |  1,058.4031 μs |   274.8639 μs |  3,852.1000 μs |      417144 B |
| TypedFieldCastCalculationMatrix         |  8,029.0900 μs |  2,812.5118 μs |   730.4004 μs |  7,863.4500 μs |      776440 B |
| CastCalculationMatrix                   |  7,271.1400 μs |  1,311.7762 μs |   340.6641 μs |  7,270.8000 μs |      776440 B |
| TypedFieldNullComparisonMatrix          |  7,498.3250 μs |  1,475.5556 μs |   228.3439 μs |  7,521.7500 μs |      773128 B |
| NullComparisonMatrix                    |  6,924.7400 μs |  1,729.0139 μs |   449.0194 μs |  6,808.0000 μs |      773128 B |
| TypedFieldTextLengthMatrix              |  7,575.6250 μs |  1,021.9078 μs |   158.1414 μs |  7,523.9000 μs |      829392 B |
| TextLengthMatrix                        |  7,921.7000 μs |    746.4343 μs |   115.5115 μs |  7,899.4500 μs |      829456 B |
| TypedFieldTextCaseMatrix                |  7,013.4750 μs |    880.0140 μs |   136.1831 μs |  7,010.1500 μs |      734904 B |
| TextCaseMatrix                          |  6,282.8000 μs |  1,310.7316 μs |   202.8372 μs |  6,347.9500 μs |      734904 B |
| TypedFieldPredicateMatrix               |  4,435.5500 μs |    551.3540 μs |    85.3226 μs |  4,405.0000 μs |      611144 B |
| StoredProcedureCall                     |    364.4000 μs |    279.9203 μs |    43.3180 μs |    373.3000 μs |       12464 B |
| SequenceNextValue                       |    605.9000 μs |    446.9022 μs |    69.1586 μs |    639.0500 μs |       47504 B |
| SequenceNextValues                      |    652.0000 μs |    382.1877 μs |    99.2529 μs |    628.7000 μs |       47504 B |
| SequenceCurrentValue                    |    661.1600 μs |    228.4442 μs |    59.3262 μs |    652.3000 μs |       51192 B |
| SequenceInsertRoundTrip                 |  4,371.5300 μs |    736.8781 μs |   191.3649 μs |  4,300.1500 μs |      408304 B |
| SequenceInsertExpression                |  4,659.8250 μs |  2,322.4002 μs |   359.3940 μs |  4,484.5000 μs |      369840 B |
| SequenceSelectProjection                |    510.5900 μs |    106.0140 μs |    27.5315 μs |    521.3500 μs |       35776 B |
| SequenceExpressionFilter                |  3,686.8250 μs |    647.1246 μs |   100.1432 μs |  3,686.4000 μs |      383800 B |
| SequenceCaseWhereMatrix                 |    565.7600 μs |    239.6335 μs |    62.2320 μs |    526.8000 μs |       50296 B |
| SequenceTemporalMatrix                  |  2,526.1800 μs |    847.4887 μs |   220.0901 μs |  2,573.2000 μs |      104976 B |
| SequenceJoinAggregate                   | 12,795.0700 μs |  1,690.4306 μs |   438.9994 μs | 13,032.6500 μs |     1253248 B |
| ExecutionPlan                           |    344.1200 μs |    180.7352 μs |    46.9364 μs |    356.9000 μs |       39896 B |
| ExecutionPlanSelect                     |    228.1400 μs |    214.4639 μs |    55.6956 μs |    215.4000 μs |       39896 B |
| ExecutionPlanJoin                       |    605.9600 μs |    354.8684 μs |    92.1582 μs |    573.9000 μs |       83600 B |
| ExecutionPlanDml                        |    359.6500 μs |    406.3300 μs |    62.8800 μs |    360.1000 μs |       34448 B |
| DebugTraceSelect                        |    788.6600 μs |    288.6356 μs |    74.9577 μs |    815.4000 μs |       46192 B |
| DebugTraceBatch                         |  2,338.3200 μs |    481.4861 μs |   125.0404 μs |  2,360.0000 μs |       89096 B |
| DebugTraceJson                          |     73.1000 μs |     87.5833 μs |    22.7451 μs |     61.8000 μs |       17376 B |
| LastExecutionPlansHistory               |    442.8200 μs |    267.0827 μs |    69.3605 μs |    431.4000 μs |       55600 B |
| ParseStringAggregateWithinGroup         |      9.8200 μs |     28.9598 μs |     7.5208 μs |      6.0000 μs |        1144 B |
| Upsert                                  |  2,480.2200 μs |    922.8572 μs |   239.6631 μs |  2,431.9000 μs |      402160 B |
| MergeInsertThenUpdate                   |      5.3800 μs |      4.9116 μs |     1.2755 μs |      5.6000 μs |             - |
| UpsertInsertThenUpdate                  |  4,368.4000 μs |    300.4649 μs |    78.0298 μs |  4,397.8000 μs |      458152 B |
| StringAggregate                         |    666.8600 μs |    132.5605 μs |    34.4255 μs |    682.3000 μs |       58248 B |
| DateScalar                              |    139.2000 μs |    203.3348 μs |    52.8054 μs |    121.9000 μs |        9312 B |
| ScalarTemporalMatrix                    |    933.4000 μs |     62.1349 μs |     9.6154 μs |    934.5000 μs |      117640 B |
| MathFunctions                           |  2,347.0000 μs |  1,110.5222 μs |   288.3991 μs |  2,258.7000 μs |      374872 B |
| MathLogBaseFunction                     |    439.2900 μs |    373.2687 μs |    96.9367 μs |    417.9500 μs |       32280 B |
| MathLog2Function                        |      4.9400 μs |      6.9076 μs |     1.7939 μs |      5.2000 μs |             - |
| MathPiFunction                          |    372.7200 μs |    225.3149 μs |    58.5136 μs |    369.0000 μs |       30592 B |
| MathRandFunction                        |    345.9750 μs |    295.5258 μs |    45.7329 μs |    364.0500 μs |       30760 B |
| MathRemainderFunction                   |      5.9000 μs |     10.2423 μs |     2.6599 μs |      6.9000 μs |             - |
| MathTruncFunction                       |      6.7200 μs |     19.6466 μs |     5.1022 μs |      7.1000 μs |             - |
| MathCotFunction                         |    353.3200 μs |    234.0533 μs |    60.7829 μs |    340.9000 μs |       30704 B |
| MySqlUtilityMathFunctions               |      6.7100 μs |      8.9589 μs |     2.3266 μs |      7.1500 μs |             - |
| GreatestLeastModFunctions               |      5.2800 μs |      9.8376 μs |     2.5548 μs |      5.4000 μs |             - |
| Db2AliasMathFunctions                   |      6.7100 μs |     14.0181 μs |     3.6405 μs |      7.5500 μs |             - |
| FirebirdAliasMathFunctions              |      7.5000 μs |     11.4714 μs |     2.9791 μs |      7.6000 μs |             - |
| MathTranscendentalFunctions             |  1,605.5000 μs |    414.7472 μs |   107.7085 μs |  1,535.6000 μs |      245584 B |
| SqlServerMetadataFunctions              |    404.4000 μs |    357.1375 μs |    92.7475 μs |    394.2000 μs |       42344 B |
| ScopeIdentity                           |  1,404.2750 μs |    444.8929 μs |    68.8477 μs |  1,390.9000 μs |       61784 B |
| SqlServerSystemFunctions                |    509.7800 μs |    278.5581 μs |    72.3407 μs |    487.4000 μs |       25352 B |
| SqlServerSpecialFunctions               |  1,725.1200 μs |    724.9334 μs |   188.2629 μs |  1,835.3000 μs |      117664 B |
| SqlServerContextFunctions               |  1,153.5400 μs |  1,199.1192 μs |   311.4075 μs |    941.2000 μs |       93912 B |
| SqlServerTransactionStateFunctions      |    559.5500 μs |    307.6971 μs |    79.9079 μs |    578.2500 μs |       66736 B |
| SqlServerSessionFunctions               |  2,060.4750 μs |    422.7081 μs |    65.4145 μs |  2,067.1000 μs |      387680 B |
| StringBasicFunctions                    |    768.8600 μs |    463.8883 μs |   120.4703 μs |    772.2000 μs |      123656 B |
| StringUtilityFunctions                  |  1,588.7200 μs |    886.6871 μs |   230.2698 μs |  1,485.3000 μs |      316048 B |
| StringMetadataFunctions                 |    766.5500 μs |    304.0261 μs |    47.0484 μs |    773.4500 μs |      104080 B |
| StringEscape                            |    517.1750 μs |    114.5850 μs |    17.7322 μs |    523.3500 μs |       39264 B |
| Translate                               |    439.2400 μs |    147.6386 μs |    38.3413 μs |    428.4000 μs |       34544 B |
| FormatMessage                           |    477.0750 μs |    235.8944 μs |    36.5049 μs |    486.8500 μs |       34920 B |
| IsJson                                  |    391.6600 μs |    151.8899 μs |    39.4453 μs |    393.9000 μs |       31200 B |
| Format                                  |    360.3500 μs |    198.9828 μs |    30.7928 μs |    360.4000 μs |       32064 B |
| ParseFamily                             |  1,102.4600 μs |    346.3181 μs |    89.9377 μs |  1,142.1000 μs |      165760 B |
| Soundex                                 |    592.4800 μs |    360.7373 μs |    93.6823 μs |    618.9000 μs |       64600 B |
| Compression                             |    997.7600 μs |    260.0489 μs |    67.5339 μs |    957.7000 μs |      208016 B |
| ApproxCountDistinct                     |    733.2600 μs |    352.2338 μs |    91.4740 μs |    692.0000 μs |       79096 B |
| PercentileAggregateFunctions            |  1,174.6500 μs |    512.1593 μs |   133.0061 μs |  1,146.2500 μs |      109096 B |
| SqlServerAggregateFunctions             |  1,125.8700 μs |    800.0072 μs |   207.7593 μs |  1,053.3500 μs |       76840 B |
| StringAggregateOrdered                  |  1,200.7800 μs |    544.7469 μs |   141.4690 μs |  1,174.4000 μs |       76872 B |
| StringAggregateDistinct                 |  1,125.4000 μs |    517.7453 μs |    80.1217 μs |  1,143.6000 μs |       89560 B |
| StringAggregateCustomSeparator          |    900.2500 μs |    426.1813 μs |    65.9520 μs |    895.3500 μs |       76872 B |
| StringAggregateLargeGroup               |    746.2000 μs |    175.5539 μs |    45.5908 μs |    763.1000 μs |       85944 B |
| StringAggregateSummaryMatrix            |  1,329.6400 μs |    360.1378 μs |    93.5266 μs |  1,311.0000 μs |      215784 B |
| StringAggregateGroupCaseMatrix          |  2,254.1400 μs |  1,720.9057 μs |   446.9138 μs |  2,081.2000 μs |      564768 B |
| StringAggregationSummaryMatrix          |  1,591.5800 μs |  1,278.6392 μs |   332.0585 μs |  1,546.6000 μs |      215784 B |
| StringAggregationGroupCaseMatrix        |  3,185.2600 μs |  2,731.9116 μs |   709.4688 μs |  2,893.9000 μs |      566104 B |
| StringAggregationVariants               |  4,385.1200 μs |  1,362.1986 μs |   353.7586 μs |  4,311.6000 μs |      385352 B |
| SequenceNextValue                       |    505.5250 μs |    273.5676 μs |    42.3349 μs |    522.0500 μs |       47504 B |
| ParseJsonExtract                        |      9.2500 μs |     20.8159 μs |     3.2213 μs |     10.1000 μs |         800 B |
| JsonInsertCast                          |    197.0000 μs |    133.3874 μs |    34.6403 μs |    190.3000 μs |       13416 B |
| JsonInsertCastReturnsNull               |    186.6900 μs |    157.0635 μs |    40.7889 μs |    173.0500 μs |       13416 B |
| JsonScalarRead                          |    172.0800 μs |    195.5838 μs |    50.7925 μs |    161.4000 μs |       12920 B |
| JsonPathRead                            |    173.7400 μs |    129.3168 μs |    33.5832 μs |    171.5000 μs |       13568 B |
| JsonMissingPathRead                     |    230.7500 μs |    187.0293 μs |    28.9430 μs |    228.9000 μs |       12816 B |
| JsonMissingPathReturnsNull              |    231.5750 μs |    132.6376 μs |    20.5258 μs |    236.7500 μs |       12816 B |
| JsonQueryRootFragment                   |    226.6200 μs |    267.3361 μs |    69.4263 μs |    217.2000 μs |       12960 B |
| JsonModifyReplace                       |    568.6750 μs |    357.3374 μs |    55.2984 μs |    572.4000 μs |       54864 B |
| JsonTypedFieldMatrix                    |  8,817.8750 μs |    966.3513 μs |   149.5439 μs |  8,815.1500 μs |      676024 B |
| JsonEachFromArray                       |      1.7500 μs |      4.2864 μs |     0.6633 μs |      1.5500 μs |             - |
| JsonEachFromObject                      |      6.4500 μs |     12.7669 μs |     1.9757 μs |      7.3000 μs |             - |
| JsonTreeStructure                       |      5.6100 μs |     12.0440 μs |     3.1278 μs |      5.8500 μs |             - |
| OpenJsonArray                           |    479.1000 μs |    418.6214 μs |   108.7146 μs |    422.3000 μs |       34120 B |
| CreateTableWithFK                       |  2,525.0250 μs |    356.0661 μs |    55.1016 μs |  2,505.0000 μs |      354776 B |
| CreateTableWithFKInsert                 |  2,373.5400 μs |    754.5672 μs |   195.9587 μs |  2,400.0000 μs |      354888 B |
| InsertInTableWithFK                     |  2,586.9250 μs |    539.8118 μs |    83.5365 μs |  2,581.7000 μs |      354888 B |
| DropTable                               |  1,631.7200 μs |    729.3131 μs |   189.4003 μs |  1,594.5000 μs |      183968 B |
| TempTableCreateAndUse                   |  2,329.5000 μs |    506.8960 μs |    78.4427 μs |  2,336.6500 μs |      274968 B |
| TempTableCrossConnectionIsolation       |  1,636.0600 μs |    643.0184 μs |   166.9898 μs |  1,556.8000 μs |      167272 B |
| ResetVolatileData                       |    138.8000 μs |    169.6277 μs |    26.2501 μs |    126.8000 μs |       20568 B |
| ResetAllVolatileData                    |    107.8500 μs |    197.4407 μs |    30.5542 μs |    117.2000 μs |       20624 B |
| ConnectionReopenAfterClose              |    113.5750 μs |     48.7680 μs |     7.5469 μs |    111.8500 μs |       19568 B |
| FluentSchemaBuild                       |      8.9000 μs |      8.3424 μs |     1.2910 μs |      9.4000 μs |         216 B |
| FluentSeed100                           |     23.6250 μs |     50.9702 μs |     7.8877 μs |     23.4500 μs |        8576 B |
| FluentSeed1000                          |    112.5750 μs |     82.3160 μs |    12.7385 μs |    114.6000 μs |       80576 B |
| FluentScenarioCompose                   |     16.3000 μs |     14.0786 μs |     2.1787 μs |     15.9000 μs |        1856 B |
| SchemaSnapshotExport                    |     39.2600 μs |     55.4463 μs |    14.3992 μs |     37.9000 μs |        1960 B |
| SchemaSnapshotToJson                    |     40.0500 μs |     61.0638 μs |     9.4497 μs |     38.4500 μs |       16704 B |
| SchemaSnapshotLoadJson                  |     25.9500 μs |     17.2145 μs |     2.6640 μs |     27.1000 μs |        1032 B |
| SchemaSnapshotApply                     |     42.2000 μs |    107.2262 μs |    16.5934 μs |     45.0000 μs |        1960 B |
| SchemaSnapshotRoundTrip                 |    129.5800 μs |    177.4387 μs |    46.0803 μs |    140.0000 μs |       20920 B |
| SchemaSnapshotCompare                   |    159.1300 μs |    314.8356 μs |    81.7618 μs |    169.4500 μs |       24080 B |
| TemporalCurrentTimestamp                |    142.6600 μs |    240.7254 μs |    62.5156 μs |    123.4000 μs |        9312 B |
| TemporalDateAdd                         |    437.1400 μs |    136.9895 μs |    35.5757 μs |    455.7000 μs |       35872 B |
| TemporalNowWhere                        |    187.2500 μs |     75.5122 μs |    11.6856 μs |    189.9500 μs |       14728 B |
| TemporalNowOrderBy                      |    551.2800 μs |    315.2479 μs |    81.8689 μs |    575.2000 μs |       50560 B |
| TemporalFieldMatrix                     |  5,913.1000 μs |    525.6277 μs |    81.3415 μs |  5,919.1000 μs |      683368 B |
| TemporalComparisonMatrix                |  6,588.5100 μs |  1,144.1960 μs |   297.1441 μs |  6,572.7500 μs |      659200 B |
| TemporalArithmeticMatrix                |  7,571.0700 μs |    704.3995 μs |   182.9303 μs |  7,625.7500 μs |      762568 B |
| TemporalDateTrunc                       |  2,060.8500 μs |    596.1524 μs |    92.2552 μs |  2,090.7500 μs |      212472 B |
| TemporalTimeZoneOffset                  |  2,949.9500 μs |    685.9424 μs |   106.1503 μs |  2,947.5500 μs |      365232 B |
| TemporalFromParts                       |  1,819.6200 μs |    598.7776 μs |   155.5006 μs |  1,914.9000 μs |      226672 B |
| TemporalEndOfMonth                      |    456.8250 μs |    199.3971 μs |    30.8569 μs |    459.0000 μs |       31984 B |
| TemporalDateDiffBig                     |  1,228.1200 μs |    460.8138 μs |   119.6719 μs |  1,255.2000 μs |      179968 B |
| SavepointCreate                         |     28.0750 μs |     37.5218 μs |     5.8065 μs |     26.0000 μs |        2096 B |
| RollbackToSavepoint                     |  2,659.1900 μs |    234.4185 μs |    60.8777 μs |  2,694.0500 μs |      300896 B |
| ReleaseSavepoint                        |      5.1000 μs |     13.4206 μs |     2.0769 μs |      6.0000 μs |             - |
| NestedSavepointFlow                     |  3,559.9800 μs |    377.3424 μs |    97.9946 μs |  3,522.8000 μs |      336136 B |
| TransactionCommit                       |  2,975.1800 μs |    399.5178 μs |   103.7535 μs |  2,967.3000 μs |      265592 B |
| TransactionRollback                     |  2,663.3750 μs |    222.7849 μs |    34.4762 μs |  2,672.4000 μs |      265592 B |
| TransactionalUpdateDeleteCommit         |  4,210.6250 μs |  1,816.2608 μs |   281.0684 μs |  4,302.2000 μs |      393896 B |
| ParameterTransactionCommit              |  5,152.0200 μs |    395.0509 μs |   102.5935 μs |  5,176.0000 μs |      565304 B |
| ParameterTransactionRollback            |  2,643.1600 μs |    475.7079 μs |   123.5398 μs |  2,618.1000 μs |      332152 B |
| TempTableRollback                       |  1,084.9250 μs |    313.9744 μs |    48.5879 μs |  1,086.7500 μs |      136672 B |
