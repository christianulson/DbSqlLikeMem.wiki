```

BenchmarkDotNet v0.15.8, Windows 11 (10.0.26200.8037/25H2/2025Update/HudsonValley2)
Intel Core Ultra 9 285H 2.90GHz, 1 CPU, 16 logical and 16 physical cores
.NET SDK 10.0.200
  [Host]     : .NET 8.0.25 (8.0.25, 8.0.2526.11203), X64 RyuJIT x86-64-v3
  Job-ZDAPPP : .NET 8.0.25 (8.0.25, 8.0.2526.11203), X64 RyuJIT x86-64-v3

IterationCount=3  LaunchCount=1  RunStrategy=Throughput  
WarmupCount=1  

```
| Method              | Mean [μs]      | Error [μs]   | StdDev [μs]  | Allocated [B] |
|-------------------- |---------------:|-------------:|-------------:|--------------:|
| ConnectionOpen      |       375.5 μs |     630.6 μs |     34.56 μs |         816 B |
| CreateSchema        |   139,924.7 μs | 200,645.5 μs | 10,998.06 μs |        3041 B |
| InsertSingle        |    89,469.8 μs | 101,340.2 μs |  5,554.80 μs |        3365 B |
| InsertBatch100      | 1,136,082.6 μs | 162,659.8 μs |  8,915.93 μs |       65104 B |
| SelectByPk          |   109,077.7 μs |  91,909.1 μs |  5,037.85 μs |        3360 B |
| SelectJoin          |   228,365.4 μs | 170,739.0 μs |  9,358.78 μs |        5932 B |
| UpdateByPk          |   125,625.0 μs | 148,677.5 μs |  8,149.52 μs |        4008 B |
| DeleteByPk          |   102,578.9 μs |  59,160.8 μs |  3,242.80 μs |        4456 B |
| Upsert              |   100,757.1 μs |  99,083.8 μs |  5,431.12 μs |        4053 B |
| StringAggregate     |   119,549.8 μs |  50,439.4 μs |  2,764.76 μs |        4632 B |
| DateScalar          |       795.3 μs |     663.6 μs |     36.37 μs |        1600 B |
| TransactionCommit   |   106,335.1 μs | 133,891.7 μs |  7,339.05 μs |        3765 B |
| TransactionRollback |   102,843.1 μs | 129,999.9 μs |  7,125.73 μs |        3752 B |
