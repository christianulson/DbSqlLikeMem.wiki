Idioma: [English](Provider-Firebird) | Português (Brasil)

# Firebird

Pacote: `DbSqlLikeMem.Firebird`

## Use este provider quando

- O SQL de produção depende de sintaxe específica do Firebird
- Você precisa de testes de repositório e serviço orientados a Firebird
- Quer feedback local rápido antes de rodar integrações com Firebird real

## Versões simuladas

- 2.1
- 2.5
- 3.0
- 4.0
- 5.0

## O que já está coberto

- Mocks ADO.NET com sabor de Firebird
- Parsing e execução sensíveis ao dialeto para fluxos comuns de teste Firebird
- Uso amigável com Dapper pela superfície padrão de `DbConnection`
- `FIRST`, `SKIP`, `ROWS`, `RETURNING`, `MERGE`, `EXECUTE BLOCK`, `EXECUTE STATEMENT`, `EXECUTE STATEMENT ... INTO`, `GEN_ID`, sequences e variáveis de contexto do Firebird
- `AS CURSOR` em loops `FOR SELECT` e `FOR EXECUTE STATEMENT` no subset suportado de `EXECUTE BLOCK`
- `WITH AUTONOMOUS TRANSACTION` em `EXECUTE STATEMENT` no subset suportado de `EXECUTE BLOCK`
- `WITH COMMON TRANSACTION` em statements `ON EXTERNAL` mantém a operacao presa à transacao externa no mock
- Tratamento básico de `WHEN ANY DO` / `WHEN SQLCODE [<codigo>] DO` / `WHEN SQLSTATE <codigo> DO` / `WHEN GDSCODE [<nome>] DO` / `WHEN EXCEPTION <nome> DO` em `EXECUTE BLOCK`, com preservação do primeiro handler quando ha varios blocos `WHEN ... DO`, `WHEN EXCEPTION` comparando o nome lógico da excecao simulada (`E_FAIL`), `WHEN SQLCODE` comparando o código de erro simulado do Firebird e também cobrindo a forma Firebird `-803` de violação de constraint, `WHEN SQLSTATE` cobrindo `23000` para as falhas de integridade simuladas, e `WHEN GDSCODE` reconhecendo um pequeno mapa de aliases específico do provider para falhas simuladas no estilo Firebird, como `no_dup`, `unique_key_violation`, `primary_key`, `primary_key_violation`, `primary_key_exists`, `primary_key_notnull`, `not_valid`, `foreign_key`, `foreign_key_violation`, `referenced_row` e `not_null_violation`, incluindo listas separadas por virgula nos seletores de `WHEN SQLCODE` e `WHEN GDSCODE`
- Sintaxe de `ON EXTERNAL [DATA SOURCE]`, `AS USER`, `PASSWORD` e `ROLE` no `EXECUTE STATEMENT` do subset suportado, com ordem das clausulas opcionais coberta por testes, `AS USER`/`ROLE` refletidos em `CURRENT_USER`/`CURRENT_ROLE` durante a execucao, e a ConnectionString da conexao externa clonada preservando valores observaveis de `DATA SOURCE`, `USER`, `ROLE` e `PASSWORD` tanto na instrucao simples quanto em `FOR EXECUTE STATEMENT`, com `DataSource` derivado da mesma string

## Pontos de dialeto para observar

- Gates de versão do Firebird para DDL e `MERGE`
- Formas de paginação `FIRST/SKIP` e `ROWS ... TO ...`
- Fluxo de controle e parâmetros com escopo em `EXECUTE BLOCK`
- Aliases de sequence e sintaxe legada de generator do Firebird

## Limitações conhecidas

- O comportamento exato do optimizer e do engine continua pertencendo à validação com Firebird real
- Use a página de compatibilidade antes de depender de PSQL avançado ou SQL dinâmico do Firebird em asserts de teste
- O suporte a `EXECUTE STATEMENT` externo ainda é uma aproximacao do mock para roteamento de fonte de dados e isolamento
- O catálogo de benchmark já inclui Firebird, e tanto a suíte em memória quanto a suíte Firebird Testcontainers agora cobrem o slice `ExecuteBlockSqlState23000` de `EXECUTE BLOCK` com `WHEN SQLSTATE`; uma cobertura mais ampla de benchmark Firebird ainda está pendente

## Páginas relacionadas

- [Começando](Getting-Started.pt-BR)
- [Provedores e Compatibilidade](Providers-and-Compatibility.pt-BR)
- [Interceptação de DbConnection](DbConnection-Interception.pt-BR)
