**ID:** CT-12

**Título:** Tentativa de cadastro de servidor com senha menor que 6 caracteres

**Pré-condições:**

* O sistema deve estar acessível.
* O usuário está na tela de cadastro de servidores

**Dados:**

* Nome: Felipe Melo
* CPF: 444.444.444-44
* E-mail: [felipe@gmail.com](mailto:felipe@gmail.com)
* Senha: 123@F
* Campus: Recife
* Área de Formação: Ciência da Computação
* Titulação: Doutorado

| Passo | Ação/Passos | Resultado Esperado |
| :---- | :---------- | :----------------- |
| 1     | Usuário preenche os dados obrigatórios utilizando uma senha com menos de 6 caracteres. | Os dados são preenchidos. |
| 2     | O usuário clica no botão cadastrar | O sistema valida as informações, não realiza o cadastro, exibe a mensagem "O cadastro não foi realizado, a senha deve ter no mínimo 6 caracteres", mantém os dados preenchidos no formulário e permanece na página de cadastro. |