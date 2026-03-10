Idioma: [English](Observability-and-Debugging) | Português (Brasil)

# Observabilidade e Debugging

Quando um teste orientado a SQL falha, o DbSqlLikeMem oferece várias formas de inspecionar o que aconteceu sem precisar saltar imediatamente para um servidor de banco real.

## Comece pelo sintoma

| Sintoma | Melhor primeiro sinal |
| --- | --- |
| Linhas erradas ou caminho SQL errado | `LastExecutionPlan` ou `LastExecutionPlans` |
| Precisa de um artefato retido para CI ou issue | `GetDebugTraceSnapshotJson()` ou `GetLastDebugTraceSnapshotJson()` |
| Precisa validar ordem dos eventos | `RecordingDbConnectionInterceptor` |
| Precisa de saída legível em tempo real | `LoggingDbConnectionInterceptor`, `TextWriterDbConnectionInterceptor` ou `ILoggerDbConnectionInterceptor` |
| Precisa de hooks para telemetria existente | `DiagnosticListenerDbConnectionInterceptor` ou `ActivitySourceDbConnectionInterceptor` |

## Escolha primeiro o sinal certo

- Use `LastExecutionPlan` ou `LastExecutionPlans` quando quiser uma visão rápida do caminho executado.
- Use `GetDebugTraceSnapshotText()` ou `GetDebugTraceSnapshotJson()` quando quiser traces retidos do batch inteiro.
- Use `GetLastDebugTraceSnapshotText()` ou `GetLastDebugTraceSnapshotJson()` quando precisar apenas do último trace retido.
- Use `RecordingDbConnectionInterceptor` quando quiser um log de eventos em memória que possa ser inspecionado.
- Use `LoggingDbConnectionInterceptor`, `TextWriterDbConnectionInterceptor` ou `ILoggerDbConnectionInterceptor` quando quiser saída normalizada de eventos.
- Use `DiagnosticListenerDbConnectionInterceptor` ou `ActivitySourceDbConnectionInterceptor` quando quiser hooks nativos do runtime.
- Use [Integração com MiniProfiler](MiniProfiler-Integration.pt-BR) quando o time já perfila fluxos ADO.NET.

## Um fluxo rápido de debugging

1. Reexecute o teste com falha usando o mesmo provider mockado.
2. Inspecione `LastExecutionPlan` ou `LastExecutionPlans`.
3. Exporte o debug trace retido em texto ou JSON.
4. Adicione recording ou logging por interceptação se ainda faltar contexto.
5. Anexe o artefato em texto ou JSON à saída do teste ou a uma issue.

## Combinações comuns

### Dapper com traces retidos

```csharp
using Dapper;

using var connection = new SqliteConnectionMock(new SqliteDbMock());
connection.Open();

connection.Query<int>("select 1").ToList();
var traceJson = connection.GetLastDebugTraceSnapshotJson();
```

Use isso quando a falha já for reproduzível e você só precisar inspecionar o que foi executado.

### Recording com logging na mesma interceptação

```csharp
using var connection = new SqliteConnectionMock(new SqliteDbMock())
    .WithInterception(options =>
    {
        options.UseRecording();
        options.UseLogging(Console.WriteLine);
    });
```

Use isso quando quiser ao mesmo tempo um fluxo legível para humanos e um recording retido do mesmo cenário.

### Hooks nativos de diagnóstico

```csharp
using var connection = new SqliteConnectionMock(new SqliteDbMock())
    .WithInterception(options =>
    {
        options.DiagnosticListener = new DiagnosticListener("DbSqlLikeMem.Tests");
        options.ActivitySource = new ActivitySource("DbSqlLikeMem.Tests");
    });
```

Use isso quando o host já consome eventos via `DiagnosticListener` ou `ActivitySource`.

## Bons defaults

- Comece com traces retidos antes de adicionar mais wrappers.
- Adicione `RecordingDbConnectionInterceptor` quando precisar fazer asserções sobre o fluxo de eventos.
- Adicione logging legível apenas nos testes ou fixtures em que isso trouxer valor real de debugging.
- Mantenha a análise de performance de produção no provider real.

## Páginas relacionadas

- [Diagnóstico e Planos de Execução](Diagnostics-and-Execution-Plans.pt-BR)
- [Interceptação de DbConnection](DbConnection-Interception.pt-BR)
- [Walkthrough de Dapper com Interceptação](Dapper-and-Interception-Walkthrough.pt-BR)
- [Integração com MiniProfiler](MiniProfiler-Integration.pt-BR)
- [FAQ e Troubleshooting](FAQ-and-Troubleshooting.pt-BR)
- [Performance da Suíte de Testes](Performance-of-Test-Suites.pt-BR)