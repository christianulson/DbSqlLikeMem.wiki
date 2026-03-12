```

BenchmarkDotNet v0.15.8, Windows 11 (10.0.26200.8037/25H2/2025Update/HudsonValley2)
Intel Core Ultra 9 285H 2.90GHz, 1 CPU, 16 logical and 16 physical cores
.NET SDK 10.0.200
  [Host]     : .NET 8.0.25 (8.0.25, 8.0.2526.11203), X64 RyuJIT x86-64-v3
  Job-ZDAPPP : .NET 8.0.25 (8.0.25, 8.0.2526.11203), X64 RyuJIT x86-64-v3

IterationCount=3  LaunchCount=1  RunStrategy=Throughput  
WarmupCount=1  

```
| Method              | Mean [μs]    | Error [μs]   | StdDev [μs] | Gen0     | Gen1    | Allocated [KB] |
|-------------------- |-------------:|-------------:|------------:|---------:|--------:|---------------:|
| ConnectionOpen      |     2.758 μs |     1.152 μs |   0.0631 μs |   1.5068 |  0.0725 |       18.51 KB |
| CreateSchema        |    13.540 μs |    10.019 μs |   0.5492 μs |   3.0212 |  0.1678 |       37.13 KB |
| InsertSingle        |    46.927 μs |   210.800 μs |  11.5547 μs |   5.8594 |  2.1973 |       73.99 KB |
| InsertBatch100      | 1,171.060 μs |   199.545 μs |  10.9377 μs | 189.4531 | 93.7500 |     2325.15 KB |
| SelectByPk          |    48.735 μs |   365.551 μs |  20.0371 μs |   6.1035 |  2.4414 |       75.67 KB |
| SelectJoin          |   108.792 μs |   342.112 μs |  18.7523 μs |  13.1836 |  6.3477 |      164.59 KB |
| UpdateByPk          |    50.875 μs |   114.278 μs |   6.2640 μs |   7.8125 |  7.5684 |       96.82 KB |
| DeleteByPk          |    97.396 μs |   699.921 μs |  38.3650 μs |   8.7891 |  8.3008 |      109.44 KB |
| Upsert              |   419.289 μs | 2,745.083 μs | 150.4673 μs |  15.6250 |  0.9766 |      197.92 KB |
| SequenceNextValue   |    15.363 μs |     4.842 μs |   0.2654 μs |   3.9520 |  0.2594 |       48.52 KB |
| StringAggregate     |   102.955 μs |   356.056 μs |  19.5167 μs |  11.2305 |  5.3711 |      140.61 KB |
| DateScalar          |    12.317 μs |     9.024 μs |   0.4946 μs |   3.4180 |  0.1831 |       42.49 KB |
| TransactionCommit   |    45.077 μs |   228.047 μs |  12.5000 μs |   6.1035 |  2.1973 |       76.03 KB |
| TransactionRollback |    46.220 μs |   217.837 μs |  11.9404 μs |   5.8594 |  2.4414 |       73.67 KB |
