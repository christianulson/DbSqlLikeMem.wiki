Idioma: [English](Snapshot-Fixture-in-CI) | Português (Brasil)

# Fixture com Snapshot em CI

Este walkthrough é para times que querem estrutura reutilizável de fixture em CI sem reconstruir um schema grande em todo caso de teste.

## O que este walkthrough resolve

- Mantém o setup estrutural consistente em muitos testes.
- Reduz código repetido de construção de schema.
- Combina reuso de snapshot com reset de dados voláteis para feedback rápido em CI.

## Passo 1: exporte o schema snapshot uma vez

```csharp
using var sourceConnection = new SqliteConnectionMock(sourceDb);
var json = sourceConnection.ExportSchemaSnapshotJson();
```

Se o time preferir artefatos em arquivo, use `ExportSchemaSnapshotToFile(path)`.

## Passo 2: importe o snapshot na fixture

```csharp
using var targetConnection = new SqliteConnectionMock(targetDb);
targetConnection.ImportSchemaSnapshot(json, ensureCompatibility: true);
```

O modo estrito de compatibilidade é útil quando a fixture deve falhar cedo se o provider ou a versão simulada não corresponderem à expectativa.

## Passo 3: mantenha os dados de teste locais e resete entre os casos

```csharp
targetDb.ResetVolatileData();
```

Use `db.ResetVolatileData()` quando o schema deve permanecer intacto e apenas o estado mutável do teste precisa ser limpo.

## Passo 4: use reset completo só quando o estado temporário da conexão importar

```csharp
targetConnection.ResetAllVolatileData();
```

Use isso apenas quando a fixture também precisar limpar tabelas temporárias de escopo de conexão, estado transacional ativo ou savepoints.

## Padrão amigável para CI

- Construa ou exporte a estrutura uma vez por fixture.
- Importe o mesmo snapshot em mocks frescos ou instâncias novas da fixture.
- Resete dados voláteis entre os casos.
- Mantenha diagnósticos pesados desligados, a menos que a falha do CI precise de contexto extra.

## Quando não usar este padrão

- O teste precisa de um schema muito pequeno e o setup inline é mais claro.
- O cenário valida comportamento de migration ou infraestrutura que pertence ao provider real.
- A fixture muda de forma tão frequente que o snapshot fica mais difícil de manter do que o setup local.

## Páginas relacionadas

- [Snapshots de Schema e Replay](Schema-Snapshots-and-Replay.pt-BR)
- [Performance da Suíte de Testes](Performance-of-Test-Suites.pt-BR)
- [Migração de Testes com Banco Real](Migration-from-Real-DB-Tests.pt-BR)
- [Transações e Dados Voláteis](Transactions-and-Volatile-Data.pt-BR)
- [Exemplos por Arquitetura](Examples-by-Architecture.pt-BR)