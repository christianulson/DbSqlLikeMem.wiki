```

BenchmarkDotNet v0.15.8, Windows 11 (10.0.26200.7922/25H2/2025Update/HudsonValley2)
Intel Core Ultra 9 285H 2.90GHz, 1 CPU, 16 logical and 16 physical cores
.NET SDK 10.0.200
  [Host]     : .NET 8.0.25 (8.0.25, 8.0.2526.11203), X64 RyuJIT x86-64-v3
  DefaultJob : .NET 8.0.25 (8.0.25, 8.0.2526.11203), X64 RyuJIT x86-64-v3


```
| Method              | Mean            | Error           | StdDev           | Median          | Gen0   | Allocated |
|-------------------- |----------------:|----------------:|-----------------:|----------------:|-------:|----------:|
| ConnectionOpen      |        339.5 ns |        10.90 ns |         29.28 ns |        335.6 ns | 0.0162 |     208 B |
| CreateSchema        |  5,200,626.6 ns |   357,616.57 ns |    984,979.95 ns |  4,927,639.1 ns |      - |    1456 B |
| InsertSingle        |  4,379,982.5 ns |   293,085.05 ns |    821,841.98 ns |  4,202,347.7 ns |      - |    1288 B |
| InsertBatch100      | 71,661,345.5 ns | 5,195,878.47 ns | 14,310,959.32 ns | 66,623,687.5 ns |      - |   20008 B |
| SelectByPk          |  4,268,401.1 ns |   228,226.39 ns |    639,971.31 ns |  4,156,702.3 ns |      - |    1329 B |
| SelectJoin          |  8,371,700.0 ns |   445,484.05 ns |  1,226,992.54 ns |  8,198,234.4 ns |      - |    2198 B |
| UpdateByPk          |  5,086,534.9 ns |   334,976.30 ns |    922,622.09 ns |  4,894,814.1 ns |      - |    1464 B |
| DeleteByPk          |  6,062,454.9 ns |   439,682.19 ns |  1,225,658.28 ns |  5,724,132.8 ns |      - |    1500 B |
| Upsert              |  5,477,155.0 ns |   293,828.87 ns |    833,543.66 ns |  5,595,050.0 ns |      - |    1576 B |
| SequenceNextValue   |  2,614,092.1 ns |   151,027.02 ns |    413,434.07 ns |  2,473,079.3 ns |      - |    1115 B |
| StringAggregate     |  5,984,256.6 ns |   437,076.81 ns |  1,225,610.33 ns |  5,593,799.2 ns |      - |    1616 B |
| DateScalar          |    661,254.3 ns |    37,434.63 ns |    103,731.20 ns |    640,078.8 ns |      - |     649 B |
| TransactionCommit   |  5,094,122.2 ns |   328,083.41 ns |    930,718.08 ns |  4,737,818.8 ns |      - |    1336 B |
| TransactionRollback |  4,826,785.0 ns |   281,964.98 ns |    776,613.50 ns |  4,572,209.8 ns |      - |    1380 B |
