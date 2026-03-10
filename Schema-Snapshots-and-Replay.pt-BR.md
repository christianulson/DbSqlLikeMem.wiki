Idioma: [English](Schema-Snapshots-and-Replay) | Português (Brasil)

# Snapshots de Schema e Replay

O suporte a schema snapshot ajuda times a inicializar fixtures, comparar estrutura e reaplicar um schema conhecido em um banco mockado novo sem reconstruir tudo à mão.

## Principais helpers da conexão

- `ExportSchemaSnapshot()`
- `ExportSchemaSnapshotJson()`
- `ExportSchemaSnapshotToFile(path)`
- `ImportSchemaSnapshot(json)`
- `ImportSchemaSnapshot(json, ensureCompatibility: true)`
- `ImportSchemaSnapshotFromFile(path)`
- `ImportSchemaSnapshotFromFile(path, ensureCompatibility: true)`
- `GetSchemaSnapshotSupportProfile()`
- `GetSchemaSnapshotSupportProfileText()`

## Para que isso serve melhor

- Reutilizar um schema conhecido em muitos testes
- Mover uma estrutura de um banco mockado para outro
- Armazenar estrutura de fixture como JSON ou artefatos em arquivo
- Falhar cedo quando dialeto ou versão não combinam com o destino
- Comparar o estado atual do schema com um snapshot esperado

## Expectativas práticas

A história atual de snapshot cobre replay estrutural de schema, não replay de linhas de tabela. Para o subset exato suportado, trate `GetSchemaSnapshotSupportProfileText()` como a fonte da verdade da conexão em uso.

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

Para uma versão desse padrão orientada a CI, veja [Fixture com Snapshot em CI](Snapshot-Fixture-in-CI.pt-BR).

## Nota de compatibilidade

O modo estrito de importação é útil quando o provider ou a versão do destino devem corresponder às expectativas do snapshot de origem. Se a compatibilidade falhar, a importação deve ser rejeitada antes de mutar a estrutura de destino.

## Páginas relacionadas

- [Fixture com Snapshot em CI](Snapshot-Fixture-in-CI.pt-BR)
- [Receitas e Cenários Comuns](Recipes-and-Common-Scenarios.pt-BR)
- [Provedores e Compatibilidade](Providers-and-Compatibility.pt-BR)
- [Performance da Suíte de Testes](Performance-of-Test-Suites.pt-BR)
- [Recursos para Mantenedores](Maintainer-Resources.pt-BR)