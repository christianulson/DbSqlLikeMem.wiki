Idioma: [English](MiniProfiler-Integration) | Português (Brasil)

# Integração com MiniProfiler

O caminho empacotado atual para MiniProfiler está centrado em `DbSqlLikeMem.MySql.MiniProfiler`, permitindo compor profiling com o mesmo modelo de conexão mock usada no core para fluxos orientados a MySQL.

## Quando usar

- Quando seu setup de teste já usa MiniProfiler
- Quando você quer profiling sobre uma conexão mockada de MySQL
- Quando também quer compor [Interceptação de DbConnection](DbConnection-Interception.pt-BR) para recording, logging ou injeção de falha

## Exemplo

```csharp
var profiled = new ProfiledDbConnection(
    new MySqlConnectionMock(new MySqlDbMock()),
    MiniProfiler.Current);

using var intercepted = profiled.WithInterception(options =>
{
    options.UseRecording();
    options.UseLogging(Console.WriteLine);
});
```

## Páginas relacionadas

- [Interceptação de DbConnection](DbConnection-Interception.pt-BR)
- [Extensões e Ecossistema](Extensions-and-Ecosystem.pt-BR)
- [MySQL](Provider-MySQL.pt-BR)