ID: CT-21

**Título:** Validação de campos obrigatórios ao adicionar membro da equipe.

**Pré-condições:**

* O sistema deve estar acessível.
* O usuário está na tela/modal de cadastro de membros da equipe.

**Dados:**

* Campos Nome, CPF e CH em branco (vazio)

| Passo | Ação/Passos | Resultado Esperado |
| :---- | :---------- | :----------------- |
| 1     | O usuário clica no botão "Salvar" sem preencher os campos obrigatórios (Nome, CPF e CH). | O sistema impede o envio do formulário e destaca os campos obrigatórios não preenchidos com alertas visual/mensagem. |