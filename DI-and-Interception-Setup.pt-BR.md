Idioma: [English](DI-and-Interception-Setup) | Português (Brasil)

# Setup de DI e Interceptação

Esta página mostra as formas mais úteis de adicionar o pipeline de interceptação do DbSqlLikeMem em testes locais, factories compartilhadas e setups baseados em injeção de dependência.

## Escolha o setup mais simples que resolver o caso

- Use wrapping direto para um teste isolado ou uma fixture pequena.
- Use `WithInterception(...)` quando quiser configurar interceptors nativos por `DbInterceptionOptions`.
- Use `WithInterceptionFactory(...)` quando a aplicação já cria conexões por delegates ou factories.
- Use `WithRegisteredInterceptors(...)` e os helpers `AddDbInterception*` quando o host já usa `IServiceCollection`.

## Wrapping direto com interceptors explícitos

```csharp
var recorder = new RecordingDbConnectionInterceptor();

using var connection = new SqliteConnectionMock(new SqliteDbMock())
    .WithInterceptors(
        recorder,
        new LoggingDbConnectionInterceptor(Console.WriteLine));

connection.Open();
```

Use este caminho quando o teste controla tudo localmente e você quer o menor número possível de peças móveis.

## Wrapping por opções com helpers nativos

```csharp
using var connection = new SqliteConnectionMock(new SqliteDbMock())
    .WithInterception(options =>
    {
        options.UseRecording();
        options.UseLogging(Console.WriteLine);
        options.UseFaultInjection(new FaultInjectionDbConnectionInterceptor
        {
            Latency = TimeSpan.FromMilliseconds(25)
        });
    });
```

Use este caminho quando você quiser um setup mais limpo e legível em torno de `DbInterceptionOptions` em vez de instanciar manualmente cada interceptor no call site.

## Entrada estática do pipeline

```csharp
var inner = new SqliteConnectionMock(new SqliteDbMock());
using var wrapped = DbInterceptionPipeline.Wrap(inner, options => options.UseRecording());
```

Use `DbInterceptionPipeline.Wrap(...)` quando preferir a entrada estática ou quando estiver compondo wrappers fora de extension methods.

## Setup baseado em factory

```csharp
var factory = new Func<DbConnection>(() => new SqliteConnectionMock(new SqliteDbMock()))
    .WithInterceptionFactory(options =>
    {
        options.UseRecording();
        options.UseLogging(Console.WriteLine);
    });

using var connection = factory.CreateOpenConnection();
```

Use factory quando a aplicação ou o host de teste já centraliza a criação de conexões e você quer que toda nova conexão seja encapsulada de forma consistente.

## Registrar interceptors em DI

```csharp
using Microsoft.Extensions.DependencyInjection;

var services = new ServiceCollection();
var recorder = new RecordingDbConnectionInterceptor();

services.AddDbInterceptionRecording(recorder);
services.AddDbInterceptionLogging(Console.WriteLine);

using var provider = services.BuildServiceProvider();
using var connection = new SqliteConnectionMock(new SqliteDbMock())
    .WithRegisteredInterceptors(provider);
```

Use este caminho quando a mesma cadeia de interceptação deve ser resolvida pelo container da aplicação.

## Compor opções a partir de serviços já registrados

```csharp
using Microsoft.Extensions.DependencyInjection;

var services = new ServiceCollection();
services.AddSingleton(new RecordingDbConnectionInterceptor());

services.AddDbInterception((serviceProvider, options) =>
{
    options.RecordingInterceptor = serviceProvider.GetRequiredService<RecordingDbConnectionInterceptor>();
    options.LogAction = Console.WriteLine;
});
```

Use esta sobrecarga quando os interceptors nativos dependem de objetos que já estão registrados no DI.

## Registrar uma connection factory com interceptação no DI

```csharp
using Microsoft.Extensions.DependencyInjection;

var services = new ServiceCollection();
services.AddDbInterceptionRecording();
services.AddDbInterceptionConnectionFactory(
    _ => new SqliteConnectionMock(new SqliteDbMock()));

using var provider = services.BuildServiceProvider();
var factory = provider.GetRequiredService<IDbInterceptionConnectionFactory>();
using var connection = factory.CreateOpenConnection();
```

Use isto quando o código consumidor resolve uma factory em vez de criar conexões diretamente.

## Bons defaults

- Comece com `RecordingDbConnectionInterceptor` quando quiser traces inspecionáveis.
- Adicione `LoggingDbConnectionInterceptor`, `TextWriterDbConnectionInterceptor` ou `ILoggerDbConnectionInterceptor` quando quiser saída normalizada de eventos.
- Adicione `FaultInjectionDbConnectionInterceptor` apenas em cenários focados em resiliência.
- Prefira um setup compartilhado por fixture em vez de reconstruir um grafo grande de interceptação em todo teste.

## Páginas relacionadas

- [Interceptação de DbConnection](DbConnection-Interception.pt-BR)
- [ADO.NET e Dapper](ADO.NET-and-Dapper.pt-BR)
- [Integração com MiniProfiler](MiniProfiler-Integration.pt-BR)
- [Estratégia de Testes](Testing-Strategy.pt-BR)
- [Integrações com ORM e Testes](ORM-and-Test-Integrations.pt-BR)