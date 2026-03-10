Idioma: [English](Providers-and-Compatibility) | Português (Brasil)

# Provedores e Compatibilidade

## Providers suportados

- MySQL
- SQL Server
- SQL Azure
- Oracle
- PostgreSQL / Npgsql
- SQLite
- DB2

## O que a compatibilidade cobre

- Parsing e execução sensíveis ao dialeto para fluxos comuns de DDL e DML
- Sintaxes específicas por provider, como `ON DUPLICATE`, `ON CONFLICT`, variantes de paginação e sequence
- Mocks ADO.NET para comandos, readers, transações e ciclo de vida de conexão
- Uso amigável com Dapper sobre a superfície padrão de `DbConnection`
- Planos de execução diagnósticos e métricas de runtime voltadas a testes

## Pontos que merecem checagem cedo

- Comportamento SQL sensível à versão por provider
- Formato de UPSERT por dialeto
- Sintaxe de paginação por família de banco
- Sintaxe de sequence e qualificação por schema
- Comportamento de tabelas temporárias e expectativas transacionais
- Caminhos específicos de ORM ou tooling no ecossistema mais amplo

## Páginas de referência

- [MySQL](Provider-MySQL.pt-BR)
- [SQL Server](Provider-SQL-Server.pt-BR)
- [SQL Azure](Provider-SQL-Azure.pt-BR)
- [PostgreSQL / Npgsql](Provider-PostgreSQL-Npgsql.pt-BR)
- [Oracle](Provider-Oracle.pt-BR)
- [SQLite](Provider-SQLite.pt-BR)
- [DB2](Provider-DB2.pt-BR)

## Expectativas importantes

- A compatibilidade é prática e orientada a testes, não uma promessa de espelhar todos os detalhes do engine de produção.
- Construções não suportadas devem falhar de forma clara para expor gaps cedo.
- Métricas de plano de execução em modo mock são diagnósticas e não devem ser usadas como benchmark de produção.

## Referências mais profundas no repositório

- [Matriz de compatibilidade SQL](https://github.com/christianulson/DbSqlLikeMem/blob/main/docs/sql-compatibility-matrix.md)
- [Backlog funcional](https://github.com/christianulson/DbSqlLikeMem/blob/main/docs/features-backlog/index.md)
- [Notas de compatibilidade do repositório](https://github.com/christianulson/DbSqlLikeMem/blob/main/docs/old/providers-and-features.md)