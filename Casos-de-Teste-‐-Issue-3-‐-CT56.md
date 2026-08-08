**ID: CT-56**

**Título:** Tentativa de adicionar membro da equipe com Carga Horária igual a zero ou negativa.

**Pré-condições:**
* O sistema deve estar acessível.
* O usuário está autenticado e na tela da aba Equipe.

**Dados:**
* **Nome:** Igor Vitor
* **CPF:** 111.111.111-11
* **Função:** Desenvolvedor
* **Carga Horária (CH):** 0 horas semanais

| Passo | Ação/Passos | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | O usuário clica no botão Adicionar Membro. | O formulário de cadastro do membro é exibido. |
| 2 | O usuário preenche Nome, CPF e Função com dados válidos e Carga Horária igual a 0. | Os dados são preenchidos com valor zerado no campo de carga horária. |
| 3 | O usuário clica no botão Salvar. | O sistema valida as informações, não realiza o cadastro, informa que "o cadastro não foi realizado, a carga horária deve ser maior que zero" e permanece na página de cadastro. |