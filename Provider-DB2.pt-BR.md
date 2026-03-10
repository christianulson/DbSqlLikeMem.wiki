Idioma: [English](Provider-DB2) | Português (Brasil)

# DB2

Pacote: `DbSqlLikeMem.Db2`

## Use este provider quando

- Sua aplicação usa DB2 e precisa de testes conscientes do provider
- Você quer validar repositórios orientados a DB2 sem depender de infraestrutura externa em toda execução
- Seus cenários dependem do comportamento de sequence e sintaxe relacionada do DB2

## Versões simuladas

- 8
- 9
- 10
- 11

## O que já está coberto

- Mocks ADO.NET orientados a DB2 para harnesses práticos de teste
- Parsing e execução sensíveis ao dialeto para fluxos comuns no estilo DB2
- Suporte a sequence com sintaxe do DB2
- Uso amigável com Dapper sobre a superfície de conexão mockada

## Pontos de dialeto para observar

- Sintaxe de sequence do DB2: `NEXT VALUE FOR schema.seq_name` e `PREVIOUS VALUE FOR schema.seq_name`
- Diferenças de formato SQL e paginação em relação a SQL Server, PostgreSQL ou MySQL
- Expectativas sensíveis à versão quando sua aplicação depende de uma faixa mais estreita de feature no DB2

## Limitações conhecidas

- Valide SQL crítico específico de DB2 no provider real
- Use os guias de compatibilidade antes de assumir cobertura de combinações avançadas de sintaxe do DB2

## Páginas relacionadas

- [Começando](Getting-Started.pt-BR)
- [Provedores e Compatibilidade](Providers-and-Compatibility.pt-BR)
- [Interceptação de DbConnection](DbConnection-Interception.pt-BR)