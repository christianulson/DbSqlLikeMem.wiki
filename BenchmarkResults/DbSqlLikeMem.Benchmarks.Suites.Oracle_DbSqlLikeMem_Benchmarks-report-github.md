```

BenchmarkDotNet v0.15.8, Windows 11 (10.0.26200.7922/25H2/2025Update/HudsonValley2)
Intel Core Ultra 9 285H 2.90GHz, 1 CPU, 16 logical and 16 physical cores
.NET SDK 10.0.200
  [Host]     : .NET 8.0.25 (8.0.25, 8.0.2526.11203), X64 RyuJIT x86-64-v3
  DefaultJob : .NET 8.0.25 (8.0.25, 8.0.2526.11203), X64 RyuJIT x86-64-v3


```
| Method              | Mean         | Error      | StdDev     | Gen0     | Gen1    | Allocated  |
|-------------------- |-------------:|-----------:|-----------:|---------:|--------:|-----------:|
| ConnectionOpen      |     3.301 μs |  0.0647 μs |  0.1857 μs |   1.5030 |  0.0687 |   18.51 KB |
| CreateSchema        |    15.319 μs |  0.3012 μs |  0.6674 μs |   3.0212 |  0.1526 |   37.11 KB |
| InsertSingle        |    36.701 μs |  0.8422 μs |  2.4833 μs |   5.8594 |  2.1973 |      74 KB |
| InsertBatch100      | 1,467.293 μs | 28.5923 μs | 30.5934 μs | 189.4531 | 93.7500 | 2325.11 KB |
| SelectByPk          |    35.868 μs |  0.7144 μs |  1.4912 μs |   6.1035 |  2.4414 |   75.67 KB |
| SelectJoin          |    91.174 μs |  1.8077 μs |  3.9679 μs |  13.1836 |  6.3477 |  164.61 KB |
| UpdateByPk          |    52.584 μs |  1.0448 μs |  2.7887 μs |   7.8125 |  7.3242 |   96.83 KB |
| DeleteByPk          |    59.944 μs |  1.3722 μs |  4.0027 μs |   8.7891 |  8.3008 |  109.46 KB |
| Upsert              |   132.322 μs |  2.6253 μs |  6.2393 μs |  15.6250 |  0.9766 |  197.72 KB |
| SequenceNextValue   |    18.076 μs |  0.3584 μs |  0.5580 μs |   3.9368 |  0.2441 |   48.52 KB |
| StringAggregate     |    75.843 μs |  1.4993 μs |  3.9233 μs |  11.2305 |  5.3711 |  140.61 KB |
| DateScalar          |    13.871 μs |  0.2628 μs |  0.6923 μs |   3.4637 |  0.2289 |   42.49 KB |
| TransactionCommit   |    38.005 μs |  0.8360 μs |  2.3986 μs |   6.1035 |  2.1973 |   76.03 KB |
| TransactionRollback |    38.210 μs |  1.1386 μs |  3.3393 μs |   5.8594 |  2.1973 |   73.67 KB |
