Idioma: [English](Provider-Selection) | Português (Brasil)

# Escolha do Provider

## Escolha o pacote pelo dialeto

| Provider | Pacote | Melhor uso |
| --- | --- | --- |
| MySQL | `DbSqlLikeMem.MySql` | Repositórios, serviços e testes com Dapper orientados a MySQL |
| SQL Server | `DbSqlLikeMem.SqlServer` | Aplicações orientadas a T-SQL e fluxos de teste específicos de SQL Server |
| SQL Azure | `DbSqlLikeMem.SqlAzure` | Validação em nível de compatibilidade com Azure SQL |
| PostgreSQL | `DbSqlLikeMem.Npgsql` | Aplicações PostgreSQL usando Npgsql |
| Oracle | `DbSqlLikeMem.Oracle` | SQL no estilo Oracle, uso de sequence e testes sensíveis ao dialeto |
| SQLite | `DbSqlLikeMem.Sqlite` | Suítes locais leves e comportamento no estilo SQLite |
| DB2 | `DbSqlLikeMem.Db2` | Repositórios orientados a DB2 e comportamento SQL específico do provider |

## Checklist de seleção

- Combine o pacote do provider com o dialeto SQL usado em produção.
- Verifique a faixa de versão simulada antes de depender de sintaxe sensível à versão.
- Prefira um pacote de provider por projeto ou suíte de testes quando possível.
- Use [Provedores e Compatibilidade](Providers-and-Compatibility.pt-BR) antes de documentar suposições de suporte no seu código.

## Boas próximas páginas

- Use [Resumo da Matriz de Compatibilidade](Compatibility-Matrix-Summary.pt-BR) para uma comparação rápida dos hotspots.
- Use [Receitas Específicas por Provider](Provider-Specific-Recipes.pt-BR) quando o time precisar de orientação por exemplos de dialeto.
- Use [Troubleshooting por Provider](Troubleshooting-by-Provider.pt-BR) quando um formato SQL funcionar em um provider, mas falhar em outro.

## Páginas relacionadas

- [Começando](Getting-Started.pt-BR)
- [Provedores e Compatibilidade](Providers-and-Compatibility.pt-BR)
- [Resumo da Matriz de Compatibilidade](Compatibility-Matrix-Summary.pt-BR)
- [Troubleshooting por Provider](Troubleshooting-by-Provider.pt-BR)
- [MySQL](Provider-MySQL.pt-BR)
- [SQL Server](Provider-SQL-Server.pt-BR)
- [SQL Azure](Provider-SQL-Azure.pt-BR)
- [PostgreSQL / Npgsql](Provider-PostgreSQL-Npgsql.pt-BR)
- [Oracle](Provider-Oracle.pt-BR)
- [SQLite](Provider-SQLite.pt-BR)
- [DB2](Provider-DB2.pt-BR)