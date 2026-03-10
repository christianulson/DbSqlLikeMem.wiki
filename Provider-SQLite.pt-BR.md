Idioma: [English](Provider-SQLite) | Português (Brasil)

# SQLite

Pacote: `DbSqlLikeMem.Sqlite`

## Use este provider quando

- Você quer uma trilha leve de testes com comportamento inspirado em SQLite
- Seu time valoriza execução local rápida e setup simples
- O comportamento da sua aplicação gira em torno da semântica do SQLite

## Versões simuladas

- 3

## O que já está coberto

- Mocks ADO.NET orientados a SQLite para ciclos rápidos de teste local
- Setup fluente de schema e dados com baixo atrito
- Uso amigável com Dapper sobre a mesma superfície padrão de conexão
- Comportamento sensível ao dialeto para testes comuns no estilo SQLite

## Pontos de dialeto para observar

- SQLite tem uma família de versões mais estreita do que providers no estilo servidor
- O formato SQL e as expectativas de feature diferem de providers enterprise como SQL Server, Oracle ou DB2
- Use as páginas específicas de provider quando sua suíte também cobre múltiplos dialetos

## Limitações conhecidas

- Mantenha a página de compatibilidade por perto quando comparar premissas de SQLite com outras famílias de banco
- Valide o comportamento final no provider real se SQLite não for seu único alvo de deploy

## Páginas relacionadas

- [Começando](Getting-Started.pt-BR)
- [Provedores e Compatibilidade](Providers-and-Compatibility.pt-BR)
- [ADO.NET e Dapper](ADO.NET-and-Dapper.pt-BR)