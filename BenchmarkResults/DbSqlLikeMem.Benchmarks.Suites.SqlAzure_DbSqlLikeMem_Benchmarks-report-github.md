```

BenchmarkDotNet v0.15.8, Windows 11 (10.0.26200.7922/25H2/2025Update/HudsonValley2)
Intel Core Ultra 9 285H 2.90GHz, 1 CPU, 16 logical and 16 physical cores
.NET SDK 10.0.200
  [Host]     : .NET 8.0.25 (8.0.25, 8.0.2526.11203), X64 RyuJIT x86-64-v3
  DefaultJob : .NET 8.0.25 (8.0.25, 8.0.2526.11203), X64 RyuJIT x86-64-v3


```
| Method              | Mean         | Error      | StdDev     | Gen0     | Gen1     | Allocated |
|-------------------- |-------------:|-----------:|-----------:|---------:|---------:|----------:|
| ConnectionOpen      |     4.296 μs |  0.0844 μs |  0.1779 μs |   1.8082 |   0.0916 |  22.17 KB |
| CreateSchema        |    16.369 μs |  0.3219 μs |  0.5553 μs |   3.3264 |   0.1831 |  41.12 KB |
| InsertSingle        |    37.072 μs |  0.7352 μs |  1.6595 μs |   6.1035 |   2.4414 |  75.91 KB |
| InsertBatch100      | 1,212.257 μs | 24.2293 μs | 40.4817 μs | 181.6406 | 179.6875 | 2239.7 KB |
| SelectByPk          |    36.509 μs |  0.7276 μs |  1.7007 μs |   6.1035 |   2.4414 |  75.88 KB |
| SelectJoin          |    89.948 μs |  1.7955 μs |  4.0893 μs |  13.1836 |   6.3477 | 162.46 KB |
| UpdateByPk          |   112.212 μs |  2.2267 μs |  4.8877 μs |  14.1602 |   4.8828 | 176.62 KB |
| DeleteByPk          |   117.615 μs |  2.3247 μs |  4.7488 μs |  15.6250 |   6.8359 | 191.86 KB |
| Upsert              |   153.339 μs |  3.0136 μs |  3.8112 μs |  17.5781 |   0.9766 | 226.38 KB |
| SequenceNextValue   |    20.364 μs |  0.4020 μs |  0.5893 μs |   4.2725 |   0.2747 |  52.55 KB |
| StringAggregate     |    64.626 μs |  1.2817 μs |  2.6469 μs |   9.7656 |   9.2773 |  121.9 KB |
| DateScalar          |    14.257 μs |  0.2822 μs |  0.7960 μs |   3.4790 |   0.1831 |  43.18 KB |
| TransactionCommit   |    37.918 μs |  0.7557 μs |  1.3818 μs |   6.3477 |   2.4414 |  77.95 KB |
| TransactionRollback |    36.637 μs |  0.7295 μs |  1.5546 μs |   6.1035 |   2.4414 |  75.58 KB |
