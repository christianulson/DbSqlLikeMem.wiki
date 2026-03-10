Idioma: [English](Provider-MySQL) | Português (Brasil)

# MySQL

Pacote: `DbSqlLikeMem.MySql`

## Use este provider quando

- Sua aplicação roda sobre MySQL
- Você precisa de comportamento SQL com sabor de MySQL em testes de repositório ou serviço
- Quer testes com Dapper ou ADO.NET sem subir um servidor MySQL

## Versões simuladas

- 3
- 4
- 5
- 8

## O que já está coberto

- Mocks ADO.NET específicos para testes orientados a MySQL
- Setup fluente de schema e dados em memória
- Parsing e execução sensíveis ao dialeto para fluxos práticos de teste
- Uso amigável com Dapper sobre a mesma conexão mockada

## Pontos de dialeto para observar

- Caminhos de UPSERT específicos do MySQL, como `ON DUPLICATE KEY UPDATE`
- Paginação e diferenças de sintaxe em relação a SQL Server ou PostgreSQL
- Sequence não é um caminho principal no MySQL; prefira setup com identity ou auto-increment quando modelar esses cenários

## Limitações conhecidas

- Use as páginas de compatibilidade antes de assumir paridade completa com sintaxe avançada de MySQL
- Mantenha uma pequena fatia de testes no provider real para fluxos críticos de release

## Páginas relacionadas

- [Começando](Getting-Started.pt-BR)
- [Provedores e Compatibilidade](Providers-and-Compatibility.pt-BR)
- [Integração com MiniProfiler](MiniProfiler-Integration.pt-BR)