**ID:** CT-51

**Título:** Tentativa de adicionar membro da equipe com nome vazio.

**Pré-condições:**

* O sistema deve estar acessível.
* O usuário está autenticado e na tela da aba "Equipe".

**Dados:**

* Nome:
* CPF: 111.111.111-11
* Função: Desenvolvedor
* Carga Horária (CH): 44 horas semanais

| Passo | Ação/Passos | Resultado Esperado |
| :---- | :---------- | :----------------- |
| 1     | O usuário clica no botão "Adicionar Membro". | O formulário de cadastro do membro é exibido. |
| 2     | O usuário preenche CPF, Função e Carga Horária (CH) com informações válidas. | Os dados são preenchidos com o nome vazio nos campos. |
| 3     | O usuário clica no botão "Salvar". | O sistema valida as informações, não realiza o cadastro, informa que "o cadastro não foi realizado, o nome é obrigatório!" e fica na página de cadastro. |