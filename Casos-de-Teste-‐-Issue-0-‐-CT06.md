**ID:** CT-06

**Título:** Tentativa de cadastro de servidor com E-mail já existente

**Pré-condições:**

* O sistema deve estar acessível.
* O usuário está na tela de cadastro de servidores
* Já existe um servidor cadastrado no sistema com o e-mail "gabriel@gmail.com".

**Dados:**

* Nome:  Gabriel Santos
* CPF: 333.333.333-33
* E-mail: [gabriel@gmail.com](mailto:gabriel@gmail.com)
* Senha: 1234@Gbl
* Campus: Recife
* Área de Formação: Sistemas de Informação
* Titulação: Especialização

| Passo | Ação/Passos | Resultado Esperado |
| :---- | :---------- | :----------------- |
| 1     | Usuário preenche os dados obrigatórios do sistema informando um E-mail já cadastrado. | Os dados são preenchidos. |
| 2     | O usuário clica no botão cadastrar | O sistema valida as informações, não realiza o cadastro, exibe a mensagem "O cadastro não foi realizado, E-mail já cadastrado", mantém os dados preenchidos no formulário e permanece na página de cadastro. |