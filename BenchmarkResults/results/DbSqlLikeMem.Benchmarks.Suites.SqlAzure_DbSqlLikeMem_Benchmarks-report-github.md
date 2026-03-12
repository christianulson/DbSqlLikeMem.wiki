```

BenchmarkDotNet v0.15.8, Windows 11 (10.0.26200.8037/25H2/2025Update/HudsonValley2)
Intel Core Ultra 9 285H 2.90GHz, 1 CPU, 16 logical and 16 physical cores
.NET SDK 10.0.200
  [Host]     : .NET 8.0.25 (8.0.25, 8.0.2526.11203), X64 RyuJIT x86-64-v3
  Job-ZDAPPP : .NET 8.0.25 (8.0.25, 8.0.2526.11203), X64 RyuJIT x86-64-v3

IterationCount=3  LaunchCount=1  RunStrategy=Throughput  
WarmupCount=1  

```
| Method              | Mean [μs]    | Error [μs]   | StdDev [μs] | Median [μs]  | Gen0     | Gen1     | Allocated [KB] |
|-------------------- |-------------:|-------------:|------------:|-------------:|---------:|---------:|---------------:|
| ConnectionOpen      |     3.758 μs |     1.478 μs |   0.0810 μs |     3.795 μs |   1.8082 |   0.0916 |       22.17 KB |
| CreateSchema        |    14.718 μs |     4.280 μs |   0.2346 μs |    14.661 μs |   3.3264 |   0.1831 |       41.11 KB |
| InsertSingle        |    45.611 μs |   146.310 μs |   8.0197 μs |    46.475 μs |   6.1035 |   2.4414 |        75.9 KB |
| InsertBatch100      | 1,153.734 μs |   222.020 μs |  12.1697 μs | 1,153.255 μs | 181.6406 | 179.6875 |     2239.72 KB |
| SelectByPk          |    48.604 μs |   288.305 μs |  15.8030 μs |    46.107 μs |   6.1035 |   2.4414 |       75.88 KB |
| SelectJoin          |   112.908 μs |   343.789 μs |  18.8442 μs |   108.912 μs |  13.1836 |   6.3477 |      162.44 KB |
| UpdateByPk          |   208.635 μs | 1,928.803 μs | 105.7242 μs |   163.642 μs |  14.1602 |   4.8828 |      176.61 KB |
| DeleteByPk          |   184.447 μs | 1,015.226 μs |  55.6480 μs |   164.663 μs |  15.6250 |   7.3242 |      191.85 KB |
| Upsert              |   189.322 μs |   671.620 μs |  36.8137 μs |   186.078 μs |  18.0664 |   0.4883 |      226.38 KB |
| SequenceNextValue   |    24.681 μs |    90.988 μs |   4.9874 μs |    26.187 μs |   4.2725 |   0.2441 |       52.55 KB |
| StringAggregate     |    98.214 μs |   540.646 μs |  29.6346 μs |    84.927 μs |   9.7656 |   9.2773 |      121.92 KB |
| DateScalar          |    13.319 μs |    12.967 μs |   0.7108 μs |    13.503 μs |   3.4790 |   0.1831 |       43.18 KB |
| TransactionCommit   |    49.220 μs |   179.585 μs |   9.8437 μs |    47.767 μs |   6.3477 |   2.4414 |       77.94 KB |
| TransactionRollback |    44.875 μs |   216.542 μs |  11.8694 μs |    44.417 μs |   6.1035 |   2.4414 |       75.57 KB |
