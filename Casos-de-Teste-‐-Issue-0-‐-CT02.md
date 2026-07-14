**ID:** CT-02

**Título:** Tentativa de cadastro de servidor com CPF Errado

**Pré-condições:**

* O sistema deve estar acessível.
* O usuário está na tela de cadastro de servidores

**Dados:**

* Nome: Vilmar Nepomuceno
* CPF: 111.111.111-12
* E-mail: [vilmar@gmail.com](mailto:vilmar@gmail.com)
* Senha: 1234@Vsn
* Campus: Recife
* Área de Formação: Ciência da Computação
* Titulação: Doutorado

| Passo | Ação/Passos | Resultado Esperado |
| :---- | :---------- | :----------------- |
| 1     | Usuário preenche os dados obrigatórios do sistema com um CPF inválido. | Os dados são preenchidos. |
| 2     | O usuário clica no botão cadastrar | O sistema valida as informações, não realiza o cadastro, informa que "o cadastro não foi realizado, CPF inválido!" e fica na página de cadastro. |