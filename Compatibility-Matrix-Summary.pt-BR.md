Idioma: [English](Compatibility-Matrix-Summary) | Português (Brasil)

# Resumo da Matriz de Compatibilidade

Esta página é um mapa rápido de compatibilidade para times que querem ver os principais hotspots por provider em um só lugar antes de mergulhar nas páginas específicas.

## Guia rápido de leitura

- Se o SQL usa `ON CONFLICT` ou `RETURNING`, verifique PostgreSQL / Npgsql primeiro.
- Se o SQL usa `ON DUPLICATE KEY UPDATE`, verifique MySQL primeiro.
- Se o SQL usa `ON DUPLICATE KEY UPDATE` com gates de versão de MariaDB, verifique MariaDB primeiro.
- Se o SQL usa `OUTPUT` ou fluxos de escrita no estilo SQL Server, verifique SQL Server ou SQL Azure primeiro.
- Se o SQL usa `NEXT VALUE FOR`, verifique SQL Server, SQL Azure ou DB2.
- Se o SQL usa `NEXTVAL` no estilo Oracle, verifique Oracle.

## Resumo rápido

| Provider | Hotspot principal | Melhor próxima página | Detalhes |
| --- | --- | --- | --- |
| MySQL | `ON DUPLICATE KEY UPDATE` e formato de escrita específico de MySQL | [Receitas Específicas por Provider](Provider-Specific-Recipes.pt-BR) | [MySQL](Provider-MySQL.pt-BR) |
| MariaDB | SQL da família MySQL com gates de versão específicos do MariaDB | [Receitas Específicas por Provider](Provider-Specific-Recipes.pt-BR) | [MariaDB](Provider-MariaDB.pt-BR) |
| SQL Server | Fluxos de escrita T-SQL, `OUTPUT` e expectativas de `ReleaseSavepoint` | [Troubleshooting por Provider](Troubleshooting-by-Provider.pt-BR) | [SQL Server](Provider-SQL-Server.pt-BR) |
| SQL Azure | Compatibilidade orientada a Azure sobre sintaxe no estilo SQL Server | [Receitas Específicas por Provider](Provider-Specific-Recipes.pt-BR) | [SQL Azure](Provider-SQL-Azure.pt-BR) |
| PostgreSQL / Npgsql | `ON CONFLICT`, `RETURNING` e uso de sequence no estilo PostgreSQL | [Receitas Específicas por Provider](Provider-Specific-Recipes.pt-BR) | [PostgreSQL / Npgsql](Provider-PostgreSQL-Npgsql.pt-BR) |
| Oracle | Sintaxe Oracle de sequence e ramos SQL específicos de Oracle | [Troubleshooting por Provider](Troubleshooting-by-Provider.pt-BR) | [Oracle](Provider-Oracle.pt-BR) |
| SQLite | Loops locais rápidos e comportamento no estilo SQLite | [Exemplos por Arquitetura](Examples-by-Architecture.pt-BR) | [SQLite](Provider-SQLite.pt-BR) |
| DB2 | Sintaxe específica de DB2 e expectativas de sequence | [Troubleshooting por Provider](Troubleshooting-by-Provider.pt-BR) | [DB2](Provider-DB2.pt-BR) |

## Como usar esta página

- Use como página rápida de triagem para decidir onde um novo teste sensível a dialeto deve ficar.
- Vá para a página do provider antes de fechar a sintaxe SQL da suíte.
- Combine com [Receitas Específicas por Provider](Provider-Specific-Recipes.pt-BR) quando quiser orientação guiada por exemplos.

## Expectativa importante

Isto é um resumo para desenho de testes, não um contrato completo de features. Use as páginas dos providers e o material de compatibilidade do repositório para mais profundidade.

## Páginas relacionadas

- [Provedores e Compatibilidade](Providers-and-Compatibility.pt-BR)
- [Receitas Específicas por Provider](Provider-Specific-Recipes.pt-BR)
- [Escolha do Provider](Provider-Selection.pt-BR)
- [Troubleshooting por Provider](Troubleshooting-by-Provider.pt-BR)
- [MySQL](Provider-MySQL.pt-BR)
- [MariaDB](Provider-MariaDB.pt-BR)
- [SQL Server](Provider-SQL-Server.pt-BR)
- [SQL Azure](Provider-SQL-Azure.pt-BR)
- [PostgreSQL / Npgsql](Provider-PostgreSQL-Npgsql.pt-BR)
- [Oracle](Provider-Oracle.pt-BR)
- [SQLite](Provider-SQLite.pt-BR)
- [DB2](Provider-DB2.pt-BR)
