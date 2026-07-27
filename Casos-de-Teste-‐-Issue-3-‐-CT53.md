**ID:** CT-53

**Título:** Tentativa de adicionar membro da equipe com função vazia.

**Pré-condições:**

* O sistema deve estar acessível.
* O usuário está autenticado e na tela da aba "Equipe".

**Dados:**

* Nome: Igor Vitor
* CPF: 111.111.111-11
* Função:
* Carga Horária (CH): 44 horas semanais

| Passo | Ação/Passos | Resultado Esperado |
| :---- | :---------- | :----------------- |
| 1     | O usuário clica no botão "Adicionar Membro". | O formulário de cadastro do membro é exibido. |
| 2     | O usuário preenche Nome, CPF e Carga Horária (CH) com informações válidas. | Os dados são preenchidos com a função vazia nos campos. |
| 3     | O usuário clica no botão "Salvar". | O sistema valida as informações, não realiza o cadastro, informa que "o cadastro não foi realizado, a função é obrigatório!" e fica na página de cadastro. |