# CT20 - Tentar adicionar o 5º plano de trabalho (Análise de Valor Limite - Excedido)

| Campo | Conteúdo |
| :--- | :--- |
| *ID* | CT04 |
| *Título* | Bloqueio ao tentar ultrapassar o limite de 4 planos de trabalho |
| *Pré-condições* | Usuário autenticado; o projeto já possui exatamente 4 planos de trabalho cadastrados |
| *Dados de Entrada* | Título do Plano: "Plano de Testes Extra" |

### Passos da Ação

| Passo | Ação | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | Acessar a aba "Planos de Trabalho". | A lista com os 4 planos cadastrados é exibida. |
| 2 | Observar o botão "Adicionar Plano de Trabalho" ou tentar acioná-lo. | O botão está desabilitado ou, ao tentar salvar um 5º plano, o sistema bloqueia e exibe a mensagem: "Limite máximo de 4 planos de trabalho atingido". |