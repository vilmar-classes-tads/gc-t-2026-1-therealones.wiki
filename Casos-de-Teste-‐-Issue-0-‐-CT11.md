**ID:** CT-11

**Título:** Tentativa de cadastro de servidor com a Titulação vazia

**Pré-condições:**

* O sistema deve estar acessível.
* O usuário está na tela de cadastro de servidores

**Dados:**

* Nome: Rafael Beltrão
* CPF: 111.111.111-11
* E-mail: [rafael@gmail.com](mailto:rafael@gmail.com)
* Senha: 1234@Rfa
* Campus: Recife
* Área de Formação: Ciência da Computação
* Titulação:

| Passo | Ação/Passos | Resultado Esperado |
| :---- | :---------- | :----------------- |
| 1     | Usuário preenche os dados obrigatórios do sistema com a titulação vazia. | Os dados são preenchidos. |
| 2     | O usuário clica no botão cadastrar | O sistema valida as informações, não realiza o cadastro, informa que "o cadastro não foi realizado, a titulação é obrigatória!" e fica na página de cadastro. |