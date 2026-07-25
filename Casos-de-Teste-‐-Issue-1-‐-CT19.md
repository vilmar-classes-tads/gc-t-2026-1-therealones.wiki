**ID:** CT-19

**Título:** Tentativa de cadastro de edital com data inicial de avaliação anterior à data final de submissão

**Pré-condições:**

* O sistema deve estar acessível.
* O usuário deve estar autenticado com perfil de Administrador.
* O usuário está na tela de cadastro de editais.

**Dados:**

* Título: Edital de Extensão PIBIEX 2026
* Número: 01/2026
* Ano: 2026
* Data de Início da Submissão: 01/08/2026
* Data de Fim da Submissão: 31/08/2026
* Data de Início da Avaliação: 15/08/2026
* Data de Fim da Avaliação: 15/09/2026

| Passo | Ação/Passos | Resultado Esperado |
| :---- | :---------- | :----------------- |
| 1     | Usuário preenche as informações do edital, informando a data inicial de avaliação anterior à data final de submissão. | Os dados são inseridos nos campos do formulário. |
| 2     | O usuário clica no botão de salvar/cadastrar. | O sistema impede o cadastro, retém os dados preenchidos no formulário e exibe uma mensagem de erro indicando que a data inicial da avaliação não pode ser anterior à data final de submissão. |