```

BenchmarkDotNet v0.15.8, Windows 11 (10.0.26200.7922/25H2/2025Update/HudsonValley2)
Intel Core Ultra 9 285H 2.90GHz, 1 CPU, 16 logical and 16 physical cores
.NET SDK 10.0.200
  [Host]     : .NET 8.0.25 (8.0.25, 8.0.2526.11203), X64 RyuJIT x86-64-v3
  DefaultJob : .NET 8.0.25 (8.0.25, 8.0.2526.11203), X64 RyuJIT x86-64-v3


```
| Method              | Mean         | Error      | StdDev     | Gen0     | Gen1     | Allocated  |
|-------------------- |-------------:|-----------:|-----------:|---------:|---------:|-----------:|
| ConnectionOpen      |     3.750 μs |  0.0686 μs |  0.0608 μs |   1.6251 |   0.0801 |   19.95 KB |
| CreateSchema        |    15.531 μs |  0.3077 μs |  0.4699 μs |   3.1128 |   0.1526 |   38.29 KB |
| InsertSingle        |    36.646 μs |  0.7738 μs |  2.2815 μs |   5.8594 |   2.1973 |   74.05 KB |
| InsertBatch100      | 1,212.967 μs | 24.0279 μs | 34.4601 μs | 183.5938 | 181.6406 | 2254.01 KB |
| SelectByPk          |    34.725 μs |  0.6910 μs |  1.7712 μs |   5.8594 |   2.4414 |   73.51 KB |
| SelectJoin          |    89.122 μs |  1.7738 μs |  5.0606 μs |  12.6953 |   6.3477 |  161.35 KB |
| UpdateByPk          |    49.822 μs |  0.9957 μs |  2.4237 μs |   7.3242 |   6.8359 |   92.92 KB |
| DeleteByPk          |    57.775 μs |  1.1541 μs |  2.8955 μs |   8.7891 |   8.3008 |  108.44 KB |
| Upsert              |    51.979 μs |  1.0379 μs |  2.7344 μs |   8.3008 |   5.3711 |  102.54 KB |
| SequenceNextValue   |    18.146 μs |  0.3563 μs |  0.5854 μs |   3.9978 |   0.2441 |   49.32 KB |
| StringAggregate     |    62.191 μs |  1.2406 μs |  2.8999 μs |   9.7656 |   9.2773 |  120.65 KB |
| DateScalar          |    12.865 μs |  0.2561 μs |  0.7265 μs |   3.2959 |   0.1831 |   40.92 KB |
| TransactionCommit   |    36.681 μs |  0.7300 μs |  1.9360 μs |   6.1035 |   2.4414 |   76.09 KB |
| TransactionRollback |    35.747 μs |  0.7073 μs |  1.7745 μs |   5.8594 |   2.4414 |   73.73 KB |
