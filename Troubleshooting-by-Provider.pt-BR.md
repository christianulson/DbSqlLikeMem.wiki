Idioma: [English](Troubleshooting-by-Provider) | Português (Brasil)

# Troubleshooting por Provider

Use esta página quando um teste se comporta diferente após trocar de dialeto ou quando um formato de SQL funciona em um provider, mas não em outro.

## Comece pelo sintoma

| Sintoma | Primeiro provider a verificar | Hotspot provável |
| --- | --- | --- |
| `ON CONFLICT` falha | PostgreSQL / Npgsql | Pacote de provider errado ou sintaxe de upsert errada |
| `ON DUPLICATE KEY UPDATE` falha | MySQL | Caminho de escrita específico do MySQL |
| `RETURNING` em escrita da familia MySQL se comporta diferente | MariaDB | Sintaxe de escrita do MariaDB com gates de versão |
| Valores retornados após insert diferem | SQL Server / SQL Azure / PostgreSQL | Expectativas de `OUTPUT` versus `RETURNING` |
| Sintaxe de sequence falha | Oracle / SQL Server / DB2 / PostgreSQL | Forma errada de sequence para o dialeto escolhido |
| Comportamento de savepoint difere | SQL Server primeiro | Semântica de savepoint específica do provider |

## MySQL

### Hotspot comum

`ON DUPLICATE KEY UPDATE` em vez de `ON CONFLICT` no estilo PostgreSQL.

### Boa checagem

Confirme se o teste realmente pertence ao pacote MySQL e não a uma suíte orientada a PostgreSQL.

## SQL Server

### Hotspot comum

Diferenças de sintaxe SQL Server e expectativas de `ReleaseSavepoint`.

### Boa checagem

Reconfirme se o cenário depende de `OUTPUT`, sintaxe de escrita no estilo SQL Server ou semântica de savepoint diferente dos outros providers.

## SQL Azure

### Hotspot comum

Fluxos majoritariamente no estilo SQL Server, mas com expectativas de compatibilidade orientadas a Azure.

### Boa checagem

Mantenha as suposições sensíveis a Azure explícitas em vez de assumir que T-SQL genérico sempre basta.

## PostgreSQL / Npgsql

### Hotspot comum

`ON CONFLICT`, `RETURNING` e uso de sequence específico do PostgreSQL.

### Boa checagem

Se o cenário depende de `RETURNING` ou de upsert no estilo PostgreSQL, mantenha-o na página e nos testes do provider Npgsql.

## Oracle

### Hotspot comum

Sintaxe Oracle de sequence, como `schema.seq_name.NEXTVAL`.

### Boa checagem

Mantenha ramos SQL específicos de Oracle explícitos e evite reaproveitar sintaxe de PostgreSQL ou SQL Server nesses testes.

## SQLite

### Hotspot comum

Loops locais muito compactos podem esconder que o provider de produção tem outro formato SQL.

### Boa checagem

Use SQLite para fluxos locais rápidos, mas mantenha a sintaxe sensível ao provider de produção coberta na suíte correspondente.

## DB2

### Hotspot comum

Sequence em DB2 e caminhos SQL sensíveis ao dialeto.

### Boa checagem

Mantenha a sintaxe sensível ao DB2 e as expectativas de sequence sob cobertura explícita de DB2.

## Loop universal de troubleshooting

1. Reconfirme o pacote de provider selecionado.
2. Consulte a página do provider e o [Resumo da Matriz de Compatibilidade](Compatibility-Matrix-Summary.pt-BR).
3. Vá para [Receitas Específicas por Provider](Provider-Specific-Recipes.pt-BR) para orientação guiada por exemplos.
4. Adicione [Observabilidade e Debugging](Observability-and-Debugging.pt-BR) se a falha ainda precisar de mais contexto.

## Quando criar um teste dedicado por provider

Crie um quando o cenário depender de sintaxe de dialeto, comportamento sensível à versão, formato de sequence, comportamento de tabela temporária ou semântica transacional específica do provider.

## Páginas relacionadas

- [Escolha do Provider](Provider-Selection.pt-BR)
- [Provedores e Compatibilidade](Providers-and-Compatibility.pt-BR)
- [Receitas Específicas por Provider](Provider-Specific-Recipes.pt-BR)
- [Resumo da Matriz de Compatibilidade](Compatibility-Matrix-Summary.pt-BR)
- [Observabilidade e Debugging](Observability-and-Debugging.pt-BR)
