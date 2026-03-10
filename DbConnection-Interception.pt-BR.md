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

## Modos de adoção

### Encapsulamento direto

```csharp
using var intercepted = connection.WithInterceptors(
    new RecordingDbConnectionInterceptor(),
    new LoggingDbConnectionInterceptor(Console.WriteLine));
```

### Composição por opções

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

### Encapsulamento por factory

```csharp
var factory = new Func<DbConnection>(() => new SqliteConnectionMock(new SqliteDbMock()))
    .WithInterceptionFactory(options => options.UseRecording());

using var interceptedConnection = factory.CreateOpenConnection();
```

### Caminho com dependency injection

Para setups baseados em container, a trilha de interceptação também inclui helpers como:

- `AddDbInterception(...)`
- `AddDbInterceptionRecording(...)`
- `AddDbInterceptionLogging(...)`
- `AddDbInterceptionLogger(...)`
- `AddDbInterceptionTextWriter(...)`
- `AddDbInterceptionConnectionFactory(...)`

Use `WithRegisteredInterceptors(serviceProvider)` quando os interceptors forem resolvidos por DI mais tarde no mesmo fluxo de teste ou host.

## Onde isso ajuda mais

- Registrar eventos de conexão, comando e transação em testes
- Publicar logs normalizados sem alterar a estrutura do teste
- Injetar latência ou falhas determinísticas em cenários de resiliência
- Reutilizar o mesmo pipeline por factories ou DI
- Manter Dapper e outras bibliotecas consumidoras sobre uma `DbConnection` padrão

## Interceptação e Dapper

Os wrappers permanecem na superfície normal de `DbConnection`, então o Dapper continua podendo usar a conexão interceptada diretamente.

## Páginas relacionadas

- [ADO.NET e Dapper](ADO.NET-and-Dapper.pt-BR)
- [Diagnóstico e Planos de Execução](Diagnostics-and-Execution-Plans.pt-BR)
- [Receitas e Cenários Comuns](Recipes-and-Common-Scenarios.pt-BR)
- [Extensões e Ecossistema](Extensions-and-Ecosystem.pt-BR)
- [Integração com MiniProfiler](MiniProfiler-Integration.pt-BR)