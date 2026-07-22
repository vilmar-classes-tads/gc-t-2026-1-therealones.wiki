**ID:** CT-16

**Título:** Tentativa de cadastro de edital com data de avaliação inicial maior que a final

**Pré-condições:**

* O sistema deve estar acessível.
* O usuário está logado como Administrador e na tela de cadastro de editais.

**Dados:**

* Título: Edital PIBIC 2026
* Número: 03
* Ano: 2026
* Data de Início da Submissão: 01/08/2026
* Data de Fim da Submissão: 31/08/2026
* Data de Início da Avaliação: 20/09/2026
* Data de Fim da Avaliação: 10/09/2026

| Passo | Ação/Passos | Resultado Esperado |
| :---- | :---------- | :----------------- |
| 1     | Administrador preenche os dados do edital informando uma data de início de avaliação posterior à data de fim. | Os dados são preenchidos. |
| 2     | O Administrador clica no botão cadastrar. | O sistema valida as informações, não realiza o cadastro, informa que "Período inválido: a data inicial não pode ser depois da data final.", mantém os dados e fica na página de cadastro. |