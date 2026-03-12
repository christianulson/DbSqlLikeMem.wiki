```

BenchmarkDotNet v0.15.8, Windows 11 (10.0.26200.8037/25H2/2025Update/HudsonValley2)
Intel Core Ultra 9 285H 2.90GHz, 1 CPU, 16 logical and 16 physical cores
.NET SDK 10.0.200
  [Host]     : .NET 8.0.25 (8.0.25, 8.0.2526.11203), X64 RyuJIT x86-64-v3
  Job-ZDAPPP : .NET 8.0.25 (8.0.25, 8.0.2526.11203), X64 RyuJIT x86-64-v3

IterationCount=3  LaunchCount=1  RunStrategy=Throughput  
WarmupCount=1  

```
| Method              | Mean [μs]    | Error [μs]  | StdDev [μs] | Gen0     | Gen1     | Allocated [KB] |
|-------------------- |-------------:|------------:|------------:|---------:|---------:|---------------:|
| ConnectionOpen      |     3.335 μs |   0.9622 μs |   0.0527 μs |   1.6251 |   0.0801 |       19.95 KB |
| CreateSchema        |    15.702 μs |  11.6195 μs |   0.6369 μs |   3.1128 |   0.1678 |        38.3 KB |
| InsertSingle        |    41.706 μs | 193.8100 μs |  10.6234 μs |   5.8594 |   2.1973 |       74.05 KB |
| InsertBatch100      | 1,112.228 μs | 497.0678 μs |  27.2460 μs | 183.5938 | 181.6406 |     2254.04 KB |
| SelectByPk          |    51.531 μs | 450.6509 μs |  24.7017 μs |   5.8594 |   2.4414 |        73.5 KB |
| SelectJoin          |   109.313 μs | 449.7370 μs |  24.6516 μs |  12.6953 |   6.3477 |      161.35 KB |
| UpdateByPk          |    51.885 μs | 171.2807 μs |   9.3885 μs |   7.5684 |   7.3242 |       92.91 KB |
| DeleteByPk          |    90.756 μs | 492.3863 μs |  26.9894 μs |   8.7891 |   8.3008 |      108.43 KB |
| Upsert              |    51.016 μs |  48.9294 μs |   2.6820 μs |   8.3008 |   4.8828 |      102.53 KB |
| SequenceNextValue   |    15.680 μs |   8.4627 μs |   0.4639 μs |   3.9978 |   0.2441 |       49.32 KB |
| StringAggregate     |   111.163 μs | 662.3308 μs |  36.3046 μs |   9.7656 |   9.2773 |      120.66 KB |
| DateScalar          |    12.830 μs |  18.1702 μs |   0.9960 μs |   3.2959 |   0.1831 |       40.92 KB |
| TransactionCommit   |    49.227 μs | 163.3504 μs |   8.9538 μs |   6.1035 |   2.4414 |       76.09 KB |
| TransactionRollback |    47.478 μs | 163.6922 μs |   8.9725 μs |   5.8594 |   2.1973 |       73.72 KB |
