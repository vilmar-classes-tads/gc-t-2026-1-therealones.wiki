**ID: CT-55**

**Título:** Tentativa de adicionar membro da equipe com CPF em formato inválido.

**Pré-condições:**
* O sistema deve estar acessível.
* O usuário está autenticado e na tela da aba "Equipe".

**Dados:**
* **Nome:** Igor Vitor
* **CPF:** 111.111.111-1
* **Função:** Desenvolvedor
* **Carga Horária (CH):** 44 horas semanais

| Passo | Ação/Passos | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | O usuário clica no botão Adicionar Membro. | O formulário de cadastro do membro é exibido. |
| 2 | O usuário preenche Nome, Função e Carga Horária com dados válidos e o CPF com dígitos incorretos. | Os dados são preenchidos com o CPF inválido no campo. |
| 3 | O usuário clica no botão Salvar". | O sistema valida as informações, não realiza o cadastro, informa que "o cadastro não foi realizado, CPF inválido" e permanece na página de cadastro. |