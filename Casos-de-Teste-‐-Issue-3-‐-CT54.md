**ID:** CT-54

**Título:** Tentativa de adicionar membro da equipe com carga horária vazia.

**Pré-condições:**

* O sistema deve estar acessível.
* O usuário está autenticado e na tela da aba "Equipe".

**Dados:**

* Nome: Igor Vitor
* CPF: 111.111.111-11
* Função: Desenvolvedor
* Carga Horária (CH):

| Passo | Ação/Passos | Resultado Esperado |
| :---- | :---------- | :----------------- |
| 1     | O usuário clica no botão "Adicionar Membro". | O formulário de cadastro do membro é exibido. |
| 2     | O usuário preenche Nome, CPF e função com informações válidas. | Os dados são preenchidos com a carga horária vazia nos campos. |
| 3     | O usuário clica no botão "Salvar". | O sistema valida as informações, não realiza o cadastro, informa que "o cadastro não foi realizado, a carga horária é obrigatório!" e fica na página de cadastro. |