```

BenchmarkDotNet v0.15.8, Windows 11 (10.0.26200.8037/25H2/2025Update/HudsonValley2)
Intel Core Ultra 9 285H 2.90GHz, 1 CPU, 16 logical and 16 physical cores
.NET SDK 10.0.200
  [Host]     : .NET 8.0.25 (8.0.25, 8.0.2526.11203), X64 RyuJIT x86-64-v3
  Job-ZDAPPP : .NET 8.0.25 (8.0.25, 8.0.2526.11203), X64 RyuJIT x86-64-v3

IterationCount=3  LaunchCount=1  RunStrategy=Throughput  
WarmupCount=1  

```
| Method              | Mean [μs]    | Error [μs]   | StdDev [μs] | Gen0     | Gen1     | Allocated [KB] |
|-------------------- |-------------:|-------------:|------------:|---------:|---------:|---------------:|
| ConnectionOpen      |     3.214 μs |     4.303 μs |   0.2358 μs |   1.5068 |   0.0725 |        18.5 KB |
| CreateSchema        |    13.857 μs |     7.158 μs |   0.3923 μs |   3.0060 |   0.1678 |       36.85 KB |
| InsertSingle        |    45.123 μs |   148.285 μs |   8.1280 μs |   5.6152 |   2.6855 |       71.63 KB |
| InsertBatch100      | 1,219.748 μs | 1,294.877 μs |  70.9766 μs | 179.6875 | 177.7344 |     2220.76 KB |
| SelectByPk          |    49.638 μs |   341.370 μs |  18.7116 μs |   5.6152 |   2.6855 |       71.62 KB |
| SelectJoin          |   111.595 μs |   304.732 μs |  16.7034 μs |  12.6953 |   6.3477 |      157.58 KB |
| UpdateByPk          |   196.555 μs | 1,647.949 μs |  90.3296 μs |  13.6719 |   4.3945 |      172.19 KB |
| DeleteByPk          |   190.982 μs | 1,540.313 μs |  84.4298 μs |  15.1367 |   7.3242 |      187.29 KB |
| Upsert              |   171.833 μs |   608.055 μs |  33.3296 μs |  18.0664 |   0.4883 |      221.96 KB |
| SequenceNextValue   |    22.310 μs |    80.462 μs |   4.4104 μs |   3.9063 |   0.1221 |       48.43 KB |
| StringAggregate     |   109.762 μs |   704.288 μs |  38.6044 μs |   9.2773 |   8.7891 |      117.33 KB |
| DateScalar          |    13.419 μs |     8.165 μs |   0.4475 μs |   3.1738 |   0.1831 |       39.36 KB |
| TransactionCommit   |    50.344 μs |   272.291 μs |  14.9252 μs |   5.8594 |   2.4414 |       73.67 KB |
| TransactionRollback |    43.934 μs |   149.872 μs |   8.2150 μs |   5.6152 |   2.6855 |       71.31 KB |
