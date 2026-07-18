**ID:** CT-05

**Título:** Tentativa de cadastro de servidor com CPF já existente

**Pré-condições:**

* O sistema deve estar acessível.
* O usuário está na tela de cadastro de servidores
* Já existe um servidor cadastrado no sistema com o CPF "222.222.222-22".

**Dados:**

* Nome: Bruno Costa
* CPF: 222.222.222-22
* E-mail: [bruno@gmail.com](mailto:bruno@gmail.com)
* Senha: 1234@Bno
* Campus: Recife
* Área de Formação: Engenharia de Software
* Titulação: Mestrado

| Passo | Ação/Passos | Resultado Esperado |
| :---- | :---------- | :----------------- |
| 1     | Usuário preenche os dados obrigatórios do sistema informando um CPF já cadastrado. | Os dados são preenchidos. |
| 2     | O usuário clica no botão cadastrar | O sistema valida as informações, não realiza o cadastro, exibe a mensagem "O cadastro não foi realizado, CPF já cadastrado", mantém os dados preenchidos no formulário e permanece na página de cadastro. |