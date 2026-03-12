```

BenchmarkDotNet v0.15.8, Windows 11 (10.0.26200.7922/25H2/2025Update/HudsonValley2)
Intel Core Ultra 9 285H 2.90GHz, 1 CPU, 16 logical and 16 physical cores
.NET SDK 10.0.200
  [Host]     : .NET 8.0.25 (8.0.25, 8.0.2526.11203), X64 RyuJIT x86-64-v3
  DefaultJob : .NET 8.0.25 (8.0.25, 8.0.2526.11203), X64 RyuJIT x86-64-v3


```
| Method              | Mean            | Error           | StdDev          | Median          | Gen0   | Allocated |
|-------------------- |----------------:|----------------:|----------------:|----------------:|-------:|----------:|
| ConnectionOpen      |        218.0 ns |         4.26 ns |         4.73 ns |        218.3 ns | 0.0165 |     208 B |
| CreateSchema        |  2,936,584.9 ns |    70,627.42 ns |   208,246.56 ns |  2,934,444.3 ns |      - |    1456 B |
| InsertSingle        |  2,638,431.0 ns |    83,460.04 ns |   244,773.88 ns |  2,618,753.1 ns |      - |    1272 B |
| InsertBatch100      | 45,565,842.9 ns | 2,090,090.60 ns | 6,162,679.73 ns | 45,791,300.0 ns |      - |   19864 B |
| SelectByPk          |  2,564,505.9 ns |    77,070.68 ns |   227,244.65 ns |  2,569,433.0 ns |      - |    1320 B |
| SelectJoin          |  5,180,791.6 ns |   147,857.65 ns |   435,961.64 ns |  5,222,234.0 ns |      - |    2168 B |
| UpdateByPk          |  3,372,664.6 ns |   174,922.39 ns |   496,225.74 ns |  3,283,960.9 ns |      - |    1469 B |
| DeleteByPk          |  4,765,143.1 ns |   232,232.96 ns |   635,734.03 ns |  4,722,906.2 ns |      - |    1512 B |
| Upsert              |  4,520,258.0 ns |   394,336.52 ns | 1,092,704.71 ns |  4,397,207.8 ns |      - |    1576 B |
| SequenceNextValue   |  1,896,780.3 ns |    59,069.94 ns |   172,309.79 ns |  1,893,456.1 ns |      - |    1113 B |
| StringAggregate     |  3,495,197.6 ns |   122,155.13 ns |   360,177.18 ns |  3,488,996.5 ns |      - |    1632 B |
| DateScalar          |    437,704.5 ns |    18,903.60 ns |    55,441.00 ns |    423,026.7 ns |      - |     648 B |
| TransactionCommit   |  3,185,634.0 ns |    95,195.48 ns |   276,179.37 ns |  3,147,959.0 ns |      - |    1325 B |
| TransactionRollback |  3,159,528.1 ns |    84,459.27 ns |   247,704.43 ns |  3,140,862.9 ns |      - |    1397 B |
