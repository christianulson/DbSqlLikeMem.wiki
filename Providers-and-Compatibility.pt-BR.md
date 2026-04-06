Idioma: [English](Providers-and-Compatibility) | Português (Brasil)

# Provedores e Compatibilidade

## Providers suportados

- MySQL
- MariaDB
- Firebird
- SQL Server
- SQL Azure
- Oracle
- PostgreSQL / Npgsql
- SQLite
- DB2

## O que a história de compatibilidade cobre

- Parsing e execução sensíveis ao dialeto para fluxos comuns de DDL e DML
- Sintaxe específica por provider, como `ON DUPLICATE`, `ON CONFLICT`, variantes de paginação e sintaxe de sequence
- Mocks compatíveis com ADO.NET para comandos, readers, transações e ciclo de vida da conexão
- Uso amigável com Dapper sobre a superfície padrão de `DbConnection`
- Planos de execução diagnósticos e métricas de runtime voltadas a feedback de teste

## Melhores páginas para consultar primeiro

- [Resumo da Matriz de Compatibilidade](Compatibility-Matrix-Summary.pt-BR) para um mapa rápido dos hotspots
- [Receitas Específicas por Provider](Provider-Specific-Recipes.pt-BR) para orientação guiada por exemplos
- [Escolha do Provider](Provider-Selection.pt-BR) para decidir o pacote correto em uma nova suíte

## Hotspots de compatibilidade para checar cedo

- Comportamento SQL sensível à versão por provider
- Forma de UPSERT por dialeto
- Sintaxe de paginação por família de banco
- Sintaxe de sequence e qualificação por schema
- Comportamento de tabelas temporárias e expectativas transacionais
- Caminhos de adoção específicos de ORM ou tooling no ecossistema mais amplo

## Páginas de referência

- [MySQL](Provider-MySQL.pt-BR)
- [MariaDB](Provider-MariaDB.pt-BR)
- [Firebird](Provider-Firebird.pt-BR)
- [SQL Server](Provider-SQL-Server.pt-BR)
- [SQL Azure](Provider-SQL-Azure.pt-BR)
- [PostgreSQL / Npgsql](Provider-PostgreSQL-Npgsql.pt-BR)
- [Oracle](Provider-Oracle.pt-BR)
- [SQLite](Provider-SQLite.pt-BR)
- [DB2](Provider-DB2.pt-BR)

## Expectativas importantes

- A compatibilidade é intencionalmente prática e orientada a testes, não uma promessa de espelhar todo detalhe do engine de produção.
- Construções não suportadas devem falhar de forma clara para que os gaps apareçam cedo.
- Métricas de plano de execução são diagnósticos relativos em modo mock e não devem ser usadas como benchmark de produção.

## Referências mais profundas do repositório

- [Matriz SQL de compatibilidade](https://github.com/christianulson/DbSqlLikeMem/blob/main/docs/sql-compatibility-matrix.md)
- [Backlog funcional](https://github.com/christianulson/DbSqlLikeMem/blob/main/docs/features-backlog/index.md)
- [Notas antigas de compatibilidade](https://github.com/christianulson/DbSqlLikeMem/blob/main/docs/old/providers-and-features.md)
