# modelagem-chamados-sql

Estudo de modelagem relacional e SQL para um sistema simples de controle de chamados.

## Estrutura atual
- `usuarios`: dados básicos de quem abre o chamado (`email` único).
- `chamados`: título, status padrão (`aberto`) e `usuario_id` como chave estrangeira.

## Decisão de modelagem
Um usuário pode abrir vários chamados (1:N), então `usuario_id` fica em `chamados`.

## Próximos passos
- Adicionar tabela de categorias.
- Incluir consultas com `WHERE`, `JOIN` e `GROUP BY`.

