```

BenchmarkDotNet v0.15.8, Windows 11 (10.0.26200.7922/25H2/2025Update/HudsonValley2)
Intel Core Ultra 9 285H 2.90GHz, 1 CPU, 16 logical and 16 physical cores
.NET SDK 10.0.200
  [Host]     : .NET 8.0.25 (8.0.25, 8.0.2526.11203), X64 RyuJIT x86-64-v3
  DefaultJob : .NET 8.0.25 (8.0.25, 8.0.2526.11203), X64 RyuJIT x86-64-v3


```
| Method              | Mean         | Error      | StdDev     | Gen0     | Gen1     | Allocated  |
|-------------------- |-------------:|-----------:|-----------:|---------:|---------:|-----------:|
| ConnectionOpen      |     3.696 μs |  0.0735 μs |  0.1614 μs |   1.6174 |   0.0763 |    19.9 KB |
| CreateSchema        |    15.243 μs |  0.2941 μs |  0.3612 μs |   3.0518 |   0.1678 |   37.56 KB |
| InsertSingle        |    36.465 μs |  0.7243 μs |  1.3604 μs |   5.8594 |   2.6855 |   73.56 KB |
| InsertBatch100      | 1,181.119 μs | 23.5810 μs | 40.6761 μs | 183.5938 | 181.6406 | 2252.74 KB |
| SelectByPk          |    34.756 μs |  0.6716 μs |  1.6725 μs |   5.8594 |   2.4414 |   73.02 KB |
| SelectJoin          |    94.494 μs |  1.8760 μs |  5.4427 μs |  12.6953 |   6.3477 |  160.53 KB |
| UpdateByPk          |    53.258 μs |  1.0613 μs |  1.7438 μs |   7.3242 |   6.8359 |   92.42 KB |
| DeleteByPk          |    57.200 μs |  1.1398 μs |  2.0553 μs |   8.7891 |   8.3008 |  107.92 KB |
| Upsert              |    52.526 μs |  1.0487 μs |  2.0945 μs |   8.3008 |   5.3711 |  101.99 KB |
| StringAggregate     |    65.223 μs |  1.2502 μs |  3.3587 μs |   9.7656 |   9.2773 |  123.12 KB |
| DateScalar          |    13.006 μs |  0.2580 μs |  0.5876 μs |   3.2959 |   0.1831 |    40.8 KB |
| TransactionCommit   |    36.792 μs |  0.7242 μs |  1.5895 μs |   6.1035 |   2.4414 |   75.59 KB |
| TransactionRollback |    36.031 μs |  0.7120 μs |  1.4861 μs |   5.8594 |   2.4414 |   73.23 KB |
