Idioma: [English](Transactions-and-Volatile-Data) | Português (Brasil)

# Transações e Dados Voláteis

DbSqlLikeMem foi pensado para manter o setup de testes determinístico mesmo quando os cenários usam transações, savepoints, identity e tabelas temporárias.

## Dois níveis de reset

### Reset no nível do banco

Use `db.ResetVolatileData(...)` quando quiser:

- limpar linhas de tabelas regulares
- resetar contadores de identidade
- manter as definições das tabelas
- opcionalmente preservar ou limpar linhas de tabelas temporárias globais

### Reset no nível da conexão

Use `connection.ResetAllVolatileData()` quando quiser:

- limpar linhas voláteis do banco associado
- limpar linhas de tabelas temporárias globais preservando definições
- remover tabelas temporárias no escopo da conexão
- invalidar transações e savepoints ativos
- resetar o estado volátil do lado da conexão em uma única etapa

## Expectativas práticas

- Tabelas temporárias de conexão têm escopo de sessão e não devem ser tratadas como fixtures globais do banco.
- `db.ResetVolatileData(...)` não apaga tabelas temporárias no escopo da conexão.
- `connection.ResetAllVolatileData()` invalida savepoints ativos ao limpar o estado transacional atual.
- Fechar a conexão limpa o estado de sessão, incluindo transação ativa e tabelas temporárias de conexão.

## Exemplo: preservar temporárias globais primeiro e limpar depois

```csharp
db.ResetVolatileData(includeGlobalTemporaryTables: false);
// aqui as linhas de temporárias globais são preservadas

db.ResetVolatileData(includeGlobalTemporaryTables: true);
// aqui as linhas de temporárias globais são limpas
```

## Exemplo: reset após um cenário com savepoint

```csharp
using var transaction = connection.BeginTransaction();
connection.CreateSavepoint("sp_reset");

connection.ResetAllVolatileData();
```

Depois desse reset, o teste deve tratar o fluxo transacional como encerrado e iniciar outro se precisar.

## Páginas relacionadas

- [Receitas e Cenários Comuns](Recipes-and-Common-Scenarios.pt-BR)
- [Provedores e Compatibilidade](Providers-and-Compatibility.pt-BR)
- [Limitações e Gaps Conhecidos](Limitations-and-Known-Gaps.pt-BR)