Idioma: [English](Recipes-and-Common-Scenarios) | Português (Brasil)

# Receitas e Cenários Comuns

Esta página reúne padrões curtos e úteis para copiar em suítes reais de teste.

## Criar `DbMock` e `DbConnection` em uma chamada

```csharp
var (db, connection) = DbMockConnectionFactory.CreateSqliteWithTables(
    d => d.AddTable("Users",
        [new Col("Id", DataTypeDef.Int32()), new Col("Name", DataTypeDef.String())],
        [new Dictionary<int, object?> { [0] = 1, [1] = "Ana" }]));

connection.Open();
```

Use isso quando quiser um setup compacto para um teste que não precisa de um fixture builder maior.

## Adicionar recording e logging na mesma conexão

```csharp
using var intercepted = connection.WithInterception(options =>
{
    options.UseRecording();
    options.UseLogging(Console.WriteLine);
});
```

Use isso quando quiser manter o mesmo fluxo SQL do teste e também capturar eventos de conexão, comando e transação.

## Resetar estado volátil entre casos de teste

```csharp
var db = new SqliteDbMock();
var users = db.AddTable("users");
users.AddColumn("id", DbType.Int32, false, identity: true);
users.AddColumn("name", DbType.String, false);

// ... setup e execução do teste ...

db.ResetVolatileData();
```

Use `db.ResetVolatileData()` quando quiser limpar linhas e resetar identidades mantendo as definições das tabelas.

## Resetar todo o estado volátil do lado da conexão

```csharp
using var connection = new SqliteConnectionMock(db);
connection.Open();

using var tx = connection.BeginTransaction();
connection.CreateSavepoint("sp_reset");

connection.ResetAllVolatileData();
```

Use `connection.ResetAllVolatileData()` quando quiser limpar linhas voláteis, resetar identidades, remover tabelas temporárias de conexão e invalidar savepoints ativos em uma única operação.

## Exportar e reaplicar um snapshot de schema

```csharp
using var sourceConnection = new SqliteConnectionMock(sourceDb);
var json = sourceConnection.ExportSchemaSnapshotJson();

using var targetConnection = new SqliteConnectionMock(targetDb);
targetConnection.ImportSchemaSnapshot(json, ensureCompatibility: true);
```

Use isso quando quiser bootstrap determinístico de fixture sem redeclarar toda a estrutura manualmente.

## Salvar snapshot de schema em arquivo

```csharp
sourceConnection.ExportSchemaSnapshotToFile(path);
targetConnection.ImportSchemaSnapshotFromFile(path, ensureCompatibility: true);
```

Use os helpers baseados em arquivo quando o time quiser artefatos reutilizáveis de snapshot em fluxos locais ou de CI.

## Capturar debug traces sem reexecutar SQL

```csharp
connection.DebugSqlBatch("SELECT 1 AS Id; SELECT 2 AS Id;");

var batchText = connection.GetDebugTraceSnapshotText();
var lastTraceJson = connection.GetLastDebugTraceSnapshotJson();
```

Use as APIs de snapshot de trace quando quiser inspecionar o que já aconteceu sem rodar mais SQL só para produzir diagnóstico.

## Páginas relacionadas

- [Começando](Getting-Started.pt-BR)
- [Transações e Dados Voláteis](Transactions-and-Volatile-Data.pt-BR)
- [Snapshots de Schema e Replay](Schema-Snapshots-and-Replay.pt-BR)
- [FAQ e Troubleshooting](FAQ-and-Troubleshooting.pt-BR)