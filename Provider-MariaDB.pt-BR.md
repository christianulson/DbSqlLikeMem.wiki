Idioma: [English](Provider-MariaDB) | Português (Brasil)

# MariaDB

Pacote: `DbSqlLikeMem.MariaDb`

## Use este provider quando

- Sua aplicação roda sobre MariaDB
- Você precisa de comportamento SQL da familia MySQL com gates de versao especificos do MariaDB
- Quer testes com Dapper ou ADO.NET sem subir um servidor MariaDB

## Versões simuladas

- 10.3
- 10.5
- 10.6
- 11.0

## O que já está coberto

- Mocks ADO.NET específicos para testes orientados a MariaDB
- Setup fluente de schema e dados em memória
- Parsing e execução sensíveis ao dialeto para fluxos práticos de teste
- Uso amigável com Dapper sobre a mesma conexão mockada

## Pontos de dialeto para observar

- Fluxos de `ON DUPLICATE KEY UPDATE` específicos do MariaDB
- Suporte a sequence a partir do MariaDB 10.3
- `RETURNING` a partir do MariaDB 10.5
- `JSON_TABLE` a partir do MariaDB 10.6

## Limitações conhecidas

- `UPDATE ... RETURNING` continua bloqueado no contrato atual do MariaDB
- Use as páginas de compatibilidade antes de assumir paridade completa com o engine real
- Mantenha uma pequena fatia de testes no provider real para fluxos críticos de release

## Páginas relacionadas

- [Começando](Getting-Started.pt-BR)
- [Provedores e Compatibilidade](Providers-and-Compatibility.pt-BR)
- [Resumo da Matriz de Compatibilidade](Compatibility-Matrix-Summary.pt-BR)
