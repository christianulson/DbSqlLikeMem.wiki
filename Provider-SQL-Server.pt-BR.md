Idioma: [English](Provider-SQL-Server) | Português (Brasil)

# SQL Server

Pacote: `DbSqlLikeMem.SqlServer`

## Use este provider quando

- Seu código depende de comportamento T-SQL
- Você precisa de testes de repositório e serviço orientados a SQL Server
- Quer feedback local rápido antes de rodar integrações com SQL Server real

## Versões simuladas

- 7
- 2000
- 2005
- 2008
- 2012
- 2014
- 2016
- 2017
- 2019
- 2022

## O que já está coberto

- Mocks ADO.NET com sabor de SQL Server
- Parsing e execução sensíveis ao dialeto para fluxos comuns de teste
- Uso amigável com Dapper pela superfície padrão de `DbConnection`
- Setup e execução de sequence com sintaxe do SQL Server

## Pontos de dialeto para observar

- Comportamento T-SQL sensível à versão
- Sintaxe de sequence do SQL Server: `NEXT VALUE FOR schema.seq_name`
- Diferenças de paginação e estratégia de UPSERT em relação a outros providers

## Limitações conhecidas

- O comportamento exato do otimizador e do engine continua pertencendo à validação com SQL Server real
- Use a página de compatibilidade antes de depender de sintaxe avançada específica do fornecedor em asserts de teste

## Páginas relacionadas

- [Começando](Getting-Started.pt-BR)
- [Provedores e Compatibilidade](Providers-and-Compatibility.pt-BR)
- [Interceptação de DbConnection](DbConnection-Interception.pt-BR)