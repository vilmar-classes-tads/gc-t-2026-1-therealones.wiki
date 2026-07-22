**ID:** CT-14

**Título:** Cadastro de edital com dados válidos

**Pré-condições:**

* O sistema deve estar acessível.
* O usuário está logado como Administrador e na tela de cadastro de editais.
* Não possuir edital cadastrado com o mesmo número e ano.

**Dados:**

* Título: Edital PIVICT 2026
* Número: 01
* Ano: 2026
* Data de Início da Submissão: 01/08/2026
* Data de Fim da Submissão: 31/08/2026
* Data de Início da Avaliação: 01/09/2026
* Data de Fim da Avaliação: 15/09/2026

| Passo | Ação/Passos | Resultado Esperado |
| :---- | :---------- | :----------------- |
| 1     | Administrador preenche todos os campos obrigatórios com dados válidos. | Os dados são preenchidos. |
| 2     | O Administrador clica no botão salvar/cadastrar. | O sistema valida as informações, realiza o cadastro do edital, informa que "o edital foi cadastrado com sucesso" e redireciona para a página de listagem de editais. |