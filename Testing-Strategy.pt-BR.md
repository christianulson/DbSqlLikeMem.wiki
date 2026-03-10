Idioma: [English](Testing-Strategy) | Português (Brasil)

# Estratégia de Testes

DbSqlLikeMem funciona melhor como a camada rápida de testes orientados a SQL. Ele entrega comportamento SQL realista o suficiente para feedback de desenvolvimento, enquanto uma suíte menor contra o provider real continua protegendo os caminhos críticos da release.

## Onde ele encaixa melhor

### Testes unitários puros

Use testes unitários comuns quando o cenário não precisa de SQL.

### Testes de repositório e serviço orientados a SQL

Use DbSqlLikeMem quando o cenário depende do formato da query, seed de linhas, transações, savepoints ou parsing sensível ao provider, mas não precisa de um servidor de banco em execução.

### Testes de integração com provider real

Mantenha uma suíte menor contra o provider real para comportamento específico do engine, validação de migrations, planos de execução de produção e casos sensíveis à infraestrutura.

## Camadas recomendadas

- Deixe a maior parte dos testes de repositório e serviço do dia a dia em DbSqlLikeMem para feedback rápido.
- Adicione testes direcionados para ramos sensíveis ao dialeto, como `RETURNING`, `OUTPUT`, tabelas temporárias ou comportamento transacional específico do provider.
- Mantenha cenários end-to-end e de gate final no engine real.

## Boa estrutura de suíte

### 1. Comece com cenários compactos

Use `DbMockConnectionFactory.Create*WithTables(...)` quando quiser um setup curto dentro do próprio teste.

```csharp
var (db, connection) = DbMockConnectionFactory.CreateSqliteWithTables(
    d => d.AddTable("Users",
        [new Col("Id", DataTypeDef.Int32()), new Col("Name", DataTypeDef.String())],
        [new Dictionary<int, object?> { [0] = 1, [1] = "Ana" }]));

connection.Open();
```

### 2. Leve estruturas repetidas para fixtures

Quando muitos testes compartilham o mesmo schema, promova esse setup para uma fixture ou use snapshots de schema para que cada teste comece de uma estrutura conhecida com menos boilerplate.

### 3. Resete estado volátil em vez de reconstruir tudo

Use `db.ResetVolatileData()` quando quiser manter as definições de tabela, mas limpar linhas e resetar identity. Use `connection.ResetAllVolatileData()` quando também precisar limpar estado temporário da conexão e invalidar savepoints.

### 4. Adicione interceptação só onde ela agrega valor

Use interceptação para recording, logging, tracing ou simulação de resiliência. Mantenha o caminho padrão dos testes simples, a menos que o cenário realmente precise de observabilidade extra.

## Como escolher a superfície de API

- Use ADO.NET puro quando quiser controle máximo sobre comandos, readers e transações.
- Use Dapper quando o código de produção já usa Dapper ou quando você quiser testes de acesso a dados mais concisos.
- Use os pacotes de ORM e ecossistema quando a aplicação cria conexões por EF Core, LinqToDB ou outros adaptadores de nível mais alto.

## Erros comuns de estratégia

- Tratar métricas mockadas de execução como benchmark de produção.
- Pular a escolha do provider e assumir que SQL é igual em todos os dialetos.
- Reconstruir schemas complexos em todo teste em vez de usar fixtures ou snapshots.
- Tentar substituir todos os testes com provider real em vez de manter uma camada menor de verificação final.

## Um padrão prático

Um bom default é:

- escrever a maior parte dos testes de repositório orientados a SQL com DbSqlLikeMem,
- manter cenários específicos de provider próximos da página do provider correspondente,
- adicionar interceptação apenas para diagnóstico ou resiliência,
- manter uma suíte menor com banco real para confiança final.

## Páginas relacionadas

- [Começando](Getting-Started.pt-BR)
- [Escolha do Provider](Provider-Selection.pt-BR)
- [ADO.NET e Dapper](ADO.NET-and-Dapper.pt-BR)
- [Setup de DI e Interceptação](DI-and-Interception-Setup.pt-BR)
- [Transações e Dados Voláteis](Transactions-and-Volatile-Data.pt-BR)