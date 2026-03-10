Idioma: [English](DbConnection-Interception) | Português (Brasil)

# Interceptação de DbConnection

O pacote core inclui um pipeline de interceptação ADO.NET que encapsula qualquer `DbConnection`, permitindo compor diagnósticos, logging, injeção de falha e comportamentos complementares em torno da mesma conexão usada pelos testes.

## Pontos de entrada principais

- `WithInterceptors(...)`
- `WithInterception(...)`
- `WithInterceptionFactory(...)`
- `WithRegisteredInterceptors(...)`
- `DbInterceptionPipeline.Wrap(...)`
- `DbMockConnectionFactory.Create*WithTablesIntercepted(...)`

## Interceptors nativos

- `RecordingDbConnectionInterceptor`
- `FaultInjectionDbConnectionInterceptor`
- `LoggingDbConnectionInterceptor`
- `TextWriterDbConnectionInterceptor`
- `ILoggerDbConnectionInterceptor`
- `DiagnosticListenerDbConnectionInterceptor`
- `ActivitySourceDbConnectionInterceptor`

## Uso típico

```csharp
using var intercepted = connection.WithInterception(options =>
{
    options.UseRecording();
    options.UseLogging(Console.WriteLine);
    options.UseFaultInjection(new FaultInjectionDbConnectionInterceptor
    {
        Latency = TimeSpan.FromMilliseconds(25)
    });
});
```

## Onde isso ajuda mais

- Registrar eventos de conexão, comando e transação em testes
- Publicar logs normalizados sem alterar a estrutura do teste
- Injetar latência ou falhas determinísticas em cenários de resiliência
- Reutilizar o mesmo pipeline por factories ou DI
- Manter Dapper e outras bibliotecas consumidoras sobre uma `DbConnection` padrão

## Páginas relacionadas

- [ADO.NET e Dapper](ADO.NET-and-Dapper.pt-BR)
- [Diagnóstico e Planos de Execução](Diagnostics-and-Execution-Plans.pt-BR)
- [Extensões e Ecossistema](Extensions-and-Ecosystem.pt-BR)
- [Integração com MiniProfiler](MiniProfiler-Integration.pt-BR)