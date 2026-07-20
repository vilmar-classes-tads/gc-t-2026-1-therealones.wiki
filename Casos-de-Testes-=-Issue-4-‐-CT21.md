# CT21 - Tentar adicionar membro sem preencher campos obrigatórios

| Campo | Conteúdo |
| :--- | :--- |
| *ID* | CT05 |
| *Título* | Validação de campos obrigatórios ao cadastrar membro |
| *Pré-condições* | Usuário autenticado na tela do formulário de membros |
| *Dados de Entrada* | Nome: "" (Vazio), CPF: "" (Vazio), Função: "Voluntário", CH: "" (Vazio) |

### Passos da Ação

| Passo | Ação | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | Acessar a aba "Equipe" e clicar em "Adicionar Membro". | O formulário de adição é exibido. |
| 2 | Deixar os campos obrigatórios (Nome, CPF, CH) em branco e clicar em "Salvar". | O formulário não é enviado e o sistema destaca os campos com mensagens de alerta de preenchimento obrigatório. |