```

BenchmarkDotNet v0.15.8, Windows 11 (10.0.26200.7922/25H2/2025Update/HudsonValley2)
Intel Core Ultra 9 285H 2.90GHz, 1 CPU, 16 logical and 16 physical cores
.NET SDK 10.0.200
  [Host]     : .NET 8.0.25 (8.0.25, 8.0.2526.11203), X64 RyuJIT x86-64-v3
  DefaultJob : .NET 8.0.25 (8.0.25, 8.0.2526.11203), X64 RyuJIT x86-64-v3


```
| Method              | Mean | Error |
|-------------------- |-----:|------:|
| ConnectionOpen      |   NA |    NA |
| CreateSchema        |   NA |    NA |
| InsertSingle        |   NA |    NA |
| InsertBatch100      |   NA |    NA |
| SelectByPk          |   NA |    NA |
| SelectJoin          |   NA |    NA |
| UpdateByPk          |   NA |    NA |
| DeleteByPk          |   NA |    NA |
| Upsert              |   NA |    NA |
| SequenceNextValue   |   NA |    NA |
| StringAggregate     |   NA |    NA |
| DateScalar          |   NA |    NA |
| TransactionCommit   |   NA |    NA |
| TransactionRollback |   NA |    NA |

Benchmarks with issues:
  Db2_Testcontainers_Benchmarks.ConnectionOpen: DefaultJob
  Db2_Testcontainers_Benchmarks.CreateSchema: DefaultJob
  Db2_Testcontainers_Benchmarks.InsertSingle: DefaultJob
  Db2_Testcontainers_Benchmarks.InsertBatch100: DefaultJob
  Db2_Testcontainers_Benchmarks.SelectByPk: DefaultJob
  Db2_Testcontainers_Benchmarks.SelectJoin: DefaultJob
  Db2_Testcontainers_Benchmarks.UpdateByPk: DefaultJob
  Db2_Testcontainers_Benchmarks.DeleteByPk: DefaultJob
  Db2_Testcontainers_Benchmarks.Upsert: DefaultJob
  Db2_Testcontainers_Benchmarks.SequenceNextValue: DefaultJob
  Db2_Testcontainers_Benchmarks.StringAggregate: DefaultJob
  Db2_Testcontainers_Benchmarks.DateScalar: DefaultJob
  Db2_Testcontainers_Benchmarks.TransactionCommit: DefaultJob
  Db2_Testcontainers_Benchmarks.TransactionRollback: DefaultJob
