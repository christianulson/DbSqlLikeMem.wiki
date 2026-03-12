```

BenchmarkDotNet v0.15.8, Windows 11 (10.0.26200.8037/25H2/2025Update/HudsonValley2)
Intel Core Ultra 9 285H 2.90GHz, 1 CPU, 16 logical and 16 physical cores
.NET SDK 10.0.200
  [Host]     : .NET 8.0.25 (8.0.25, 8.0.2526.11203), X64 RyuJIT x86-64-v3
  Job-ZDAPPP : .NET 8.0.25 (8.0.25, 8.0.2526.11203), X64 RyuJIT x86-64-v3

IterationCount=3  LaunchCount=1  RunStrategy=Throughput  
WarmupCount=1  

```
| Method              | Mean [μs]    | Error [μs] | StdDev [μs] | Gen0     | Gen1     | Allocated [KB] |
|-------------------- |-------------:|-----------:|------------:|---------:|---------:|---------------:|
| ConnectionOpen      |     3.298 μs |   2.529 μs |   0.1386 μs |   1.6212 |   0.0839 |        19.9 KB |
| CreateSchema        |    14.987 μs |   3.098 μs |   0.1698 μs |   3.0212 |   0.1526 |       37.17 KB |
| InsertSingle        |    47.677 μs | 230.045 μs |  12.6095 μs |   5.8594 |   2.6855 |        72.8 KB |
| InsertBatch100      | 1,282.445 μs | 918.837 μs |  50.3646 μs | 181.6406 | 179.6875 |     2227.39 KB |
| SelectByPk          |    52.409 μs | 400.664 μs |  21.9618 μs |   5.8594 |   2.6855 |       72.37 KB |
| SelectJoin          |   116.143 μs | 259.043 μs |  14.1990 μs |  12.6953 |   6.3477 |      158.85 KB |
| UpdateByPk          |    55.886 μs |  94.118 μs |   5.1589 μs |   7.3242 |   7.0801 |       91.57 KB |
| DeleteByPk          |   103.263 μs | 593.353 μs |  32.5237 μs |   8.3008 |   7.8125 |      106.79 KB |
| Upsert              |   127.399 μs | 893.117 μs |  48.9547 μs |   7.8125 |   3.9063 |      101.59 KB |
| StringAggregate     |   106.539 μs | 682.308 μs |  37.3996 μs |   9.7656 |   9.2773 |      120.13 KB |
| DateScalar          |    14.766 μs |   8.801 μs |   0.4824 μs |   3.2959 |   0.1831 |       40.44 KB |
| TransactionCommit   |    49.739 μs | 259.583 μs |  14.2286 μs |   6.1035 |   2.4414 |       74.84 KB |
| TransactionRollback |    51.842 μs | 356.174 μs |  19.5231 μs |   5.8594 |   2.6855 |       72.47 KB |
