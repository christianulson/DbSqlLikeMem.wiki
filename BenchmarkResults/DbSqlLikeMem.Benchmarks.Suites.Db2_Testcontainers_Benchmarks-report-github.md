```

BenchmarkDotNet v0.15.8, Windows 11 (10.0.26200.7922/25H2/2025Update/HudsonValley2)
Intel Core Ultra 9 285H 2.90GHz, 1 CPU, 16 logical and 16 physical cores
.NET SDK 10.0.200
  [Host]     : .NET 8.0.25 (8.0.25, 8.0.2526.11203), X64 RyuJIT x86-64-v3
  DefaultJob : .NET 8.0.25 (8.0.25, 8.0.2526.11203), X64 RyuJIT x86-64-v3


```
| Method              | Mean    | Error    | StdDev   | Median  | Allocated |
|-------------------- |--------:|---------:|---------:|--------:|----------:|
| ConnectionOpen      | 1.164 s | 0.0156 s | 0.0146 s | 1.158 s |  18.45 KB |
| CreateSchema        | 2.191 s | 0.0149 s | 0.0139 s | 2.189 s |  27.55 KB |
| InsertSingle        | 2.212 s | 0.0214 s | 0.0190 s | 2.217 s |  46.24 KB |
| InsertBatch100      | 2.201 s | 0.0137 s | 0.0128 s | 2.199 s | 297.47 KB |
| SelectByPk          | 2.224 s | 0.0160 s | 0.0141 s | 2.227 s |  46.39 KB |
| SelectJoin          | 2.189 s | 0.0108 s | 0.0090 s | 2.188 s |  55.63 KB |
| UpdateByPk          | 2.185 s | 0.0103 s | 0.0097 s | 2.182 s |  48.65 KB |
| DeleteByPk          | 2.222 s | 0.0172 s | 0.0160 s | 2.230 s |  50.94 KB |
| Upsert              | 2.028 s | 0.1274 s | 0.3757 s | 2.190 s |  49.85 KB |
| SequenceNextValue   | 1.210 s | 0.0115 s | 0.0108 s | 1.212 s |  43.16 KB |
| StringAggregate     | 2.203 s | 0.0105 s | 0.0099 s | 2.204 s |  51.23 KB |
| DateScalar          | 1.211 s | 0.0134 s | 0.0118 s | 1.211 s |  39.09 KB |
| TransactionCommit   | 2.170 s | 0.0632 s | 0.1854 s | 2.205 s |   46.4 KB |
| TransactionRollback | 2.192 s | 0.0186 s | 0.0174 s | 2.191 s |  46.18 KB |
