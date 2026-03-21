Idioma: [English](Glossary) | Português (Brasil)

# Glossário

## `DbMock`

O estado do banco em memória usado pelas conexões mockadas de provider.

## `DbConnection` mockada

Uma conexão mockada específica de provider, como `SqliteConnectionMock`, `SqlServerConnectionMock`, `MySqlConnectionMock` ou `MariaDbConnectionMock`.

## `Dados voláteis`

Linhas, estado de identity e outros estados mutáveis de runtime que podem ser resetados entre testes sem reconstruir o schema inteiro.

## `Tabela temporária de escopo de conexão`

Estado temporário ligado a uma sessão específica de conexão.

## `Tabela temporária global`

Uma estrutura temporária com regras de visibilidade mais amplas que as de uma tabela temporária apenas da conexão, mas ainda parte do estado volátil de teste.

## `Schema snapshot`

Uma representação reutilizável exportada da estrutura do banco, que pode ser importada em outra conexão mockada ou fixture.

## `Plano de execução`

Uma representação diagnóstica mockada do caminho executado. Útil para testes, não para tuning de performance de produção.

## `Debug trace`

A informação estruturada de trace retida, que pode ser exportada como texto ou JSON após a execução do SQL.

## `Pipeline de interceptação`

A cadeia de wrappers ADO.NET que adiciona recording, logging, fault injection ou diagnósticos ao redor do uso de `DbConnection`.

## `Interceptor de recording`

`RecordingDbConnectionInterceptor`, que captura em memória eventos de conexão, comando e transação.

## `Fault injection`

Uma forma determinística de injetar latência ou falhas por meio de `FaultInjectionDbConnectionInterceptor`.

## `Compatibility gate`

A regra sensível ao provider que permite ou bloqueia SQL com base no dialeto ou na versão simulada.

## `Savepoint`

Um checkpoint transacional nomeado que pode ser criado, sofrer rollback ou, às vezes, ser liberado dependendo do comportamento do provider.

## Páginas relacionadas

- [Estratégia de Testes](Testing-Strategy.pt-BR)
- [Transações e Dados Voláteis](Transactions-and-Volatile-Data.pt-BR)
- [Snapshots de Schema e Replay](Schema-Snapshots-and-Replay.pt-BR)
- [Interceptação de DbConnection](DbConnection-Interception.pt-BR)
- [Resumo da Matriz de Compatibilidade](Compatibility-Matrix-Summary.pt-BR)
