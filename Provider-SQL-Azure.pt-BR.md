Idioma: [English](Provider-SQL-Azure) | Português (Brasil)

# SQL Azure

Pacote: `DbSqlLikeMem.SqlAzure`

## Use este provider quando

- Seu alvo de produção é Azure SQL, não SQL Server on-premises
- Você quer validação orientada a compatibility level nos testes
- Precisa cobrir aliases de provider e naming de Azure SQL na mesma trilha de teste

## Compatibility levels simulados

- 100
- 110
- 120
- 130
- 140
- 150
- 160
- 170

## O que já está coberto

- Mocks de conexão orientados a Azure SQL e setup específico do provider
- Fluxos de teste sensíveis ao compatibility level
- Conexões prontas para interceptação usando a mesma superfície do core
- Sintaxe de sequence do SQL Azure alinhada à família do SQL Server

## Pontos de dialeto para observar

- Formas de alias como `sqlazure`, `azure-sql`, `azuresql` e `azure_sql`
- Sintaxe de sequence do SQL Azure: `NEXT VALUE FOR schema.seq_name`
- Premissas de compatibility level que podem diferir das expectativas de SQL Server on-premises

## Limitações conhecidas

- Valide o comportamento final específico de nuvem no Azure SQL real para ganhar confiança de release
- Use as páginas de compatibilidade antes de depender de semântica avançada específica do dialeto

## Páginas relacionadas

- [Começando](Getting-Started.pt-BR)
- [Provedores e Compatibilidade](Providers-and-Compatibility.pt-BR)
- [Interceptação de DbConnection](DbConnection-Interception.pt-BR)