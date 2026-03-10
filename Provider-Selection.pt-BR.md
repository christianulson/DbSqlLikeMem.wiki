Idioma: [English](Provider-Selection) | Português (Brasil)

# Escolha do Provider

## Escolha o pacote pelo dialeto

| Provider | Pacote | Melhor uso |
| --- | --- | --- |
| MySQL | `DbSqlLikeMem.MySql` | Repositórios, serviços e testes Dapper focados em MySQL |
| SQL Server | `DbSqlLikeMem.SqlServer` | Aplicações orientadas a T-SQL e fluxos específicos de SQL Server |
| SQL Azure | `DbSqlLikeMem.SqlAzure` | Validação de compatibilidade com Azure SQL |
| PostgreSQL | `DbSqlLikeMem.Npgsql` | Aplicações PostgreSQL usando Npgsql |
| Oracle | `DbSqlLikeMem.Oracle` | SQL no estilo Oracle, uso de sequence e testes sensíveis ao dialeto |
| SQLite | `DbSqlLikeMem.Sqlite` | Suítes leves de teste local e comportamento inspirado em SQLite |
| DB2 | `DbSqlLikeMem.Db2` | Repositórios orientados a DB2 e SQL específico do provider |

## Checklist de escolha

- Alinhe o pacote do provider com o dialeto SQL que sua aplicação usa em produção.
- Verifique o range de versões simuladas antes de depender de sintaxe sensível à versão.
- Quando possível, prefira um provider por projeto de teste ou por suíte.
- Use [Provedores e Compatibilidade](Providers-and-Compatibility.pt-BR) antes de documentar premissas de suporte no seu próprio código.

## Páginas relacionadas

- [Começando](Getting-Started.pt-BR)
- [Provedores e Compatibilidade](Providers-and-Compatibility.pt-BR)
- [MySQL](Provider-MySQL.pt-BR)
- [SQL Server](Provider-SQL-Server.pt-BR)
- [SQL Azure](Provider-SQL-Azure.pt-BR)
- [PostgreSQL / Npgsql](Provider-PostgreSQL-Npgsql.pt-BR)
- [Oracle](Provider-Oracle.pt-BR)
- [SQLite](Provider-SQLite.pt-BR)
- [DB2](Provider-DB2.pt-BR)