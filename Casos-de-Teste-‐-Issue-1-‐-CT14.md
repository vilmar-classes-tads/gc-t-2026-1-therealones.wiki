**ID:** CT-01

**Título:** Tentativa de cadastro de edital com dados válidos

**Pré-condições:**

* O sistema deve estar acessível.
* O usuário está na tela de cadastro de edital
* Não possuir servidor cadastrado com os dados de teste

**Dados:**

* Título
* Número
* Ano
* Data inicio
* Data final

| Passo  | Ação/Passos | Resultado Esperado |
| :------ | :----------- | :------------------ |
|1       | Usuário preenche os dados obrigatórios do sistema. | Os dados são preenchidos. |
|2       | O usuário clica no botão cadastrar | O sistema valida as informações, realiza o cadastro, informa que "o cadastro foi realizado com sucesso" e persiste o edital no sistema. |