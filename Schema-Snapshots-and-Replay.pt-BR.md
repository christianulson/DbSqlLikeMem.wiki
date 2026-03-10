Idioma: [English](Schema-Snapshots-and-Replay) | Português (Brasil)

# Snapshots de Schema e Replay

O suporte a snapshot de schema ajuda o time a fazer bootstrap de fixtures, comparar estrutura e reaplicar um schema conhecido em um mock novo sem reconstruir tudo manualmente.

## Principais helpers na conexão

- `ExportSchemaSnapshot()`
- `ExportSchemaSnapshotJson()`
- `ExportSchemaSnapshotToFile(path)`
- `ImportSchemaSnapshot(json)`
- `ImportSchemaSnapshot(json, ensureCompatibility: true)`
- `ImportSchemaSnapshotFromFile(path)`
- `ImportSchemaSnapshotFromFile(path, ensureCompatibility: true)`
- `GetSchemaSnapshotSupportProfile()`
- `GetSchemaSnapshotSupportProfileText()`

## Onde isso ajuda mais

- Reutilizar um schema conhecido em muitos testes
- Mover uma estrutura de um mock para outro
- Guardar a estrutura de fixture como JSON ou artefato em arquivo
- Falhar cedo quando dialeto ou versão não são compatíveis com o destino
- Comparar o schema atual com um snapshot esperado

## Expectativas práticas

Hoje a trilha de snapshot cobre replay estrutural de schema, não replay de linhas das tabelas. Para o subconjunto exato suportado, trate `GetSchemaSnapshotSupportProfileText()` como a fonte de verdade da conexão usada.

## Exemplo: round-trip em JSON

```csharp
using var sourceConnection = new SqliteConnectionMock(sourceDb);
var json = sourceConnection.ExportSchemaSnapshotJson();

using var targetConnection = new SqliteConnectionMock(targetDb);
targetConnection.ImportSchemaSnapshot(json, ensureCompatibility: true);
```

## Exemplo: round-trip por arquivo

```csharp
sourceConnection.ExportSchemaSnapshotToFile(path);
targetConnection.ImportSchemaSnapshotFromFile(path, ensureCompatibility: true);
```

## Observação de compatibilidade

O modo estrito de importação é útil quando o provider ou a versão de destino precisam respeitar as expectativas do snapshot de origem. Se a compatibilidade falhar, o import deve ser rejeitado antes de mutar a estrutura de destino.

## Páginas relacionadas

- [Receitas e Cenários Comuns](Recipes-and-Common-Scenarios.pt-BR)
- [Provedores e Compatibilidade](Providers-and-Compatibility.pt-BR)
- [Recursos para Mantenedores](Maintainer-Resources.pt-BR)