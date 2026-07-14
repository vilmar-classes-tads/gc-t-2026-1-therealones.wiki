# Casos de Teste ‐ Issue 0 ‐ CT01

**ID**: CT-01

**Título** Tentativa de cadastro de servidor com dados válidos

**Pré-condições:**

* O sistema deve estar acessível.
* O usuário está na tela de cadastro de servidores
* Não possuir servidor cadastrado com os dados de teste

**Dados:**

* Nome: Vilmar Nepomuceno
* CPF: 111.111.111-11
* E-mail: [vilmar@gmail.com](mailto:vilmar@gmail.com)
* Senha: 1234@Vsn
* Campus: Recife
* Área de Formação: Ciência da Computação
* Titulação: Doutorado

| Passo  | Ação/Passos | Resultado Esperado |
| ------ | ----------- | ------------------ |
|1       | Usuário preenche os dados obrigatórios do sistema. | Os dados são preenchidos. |
|2       | O usuário clica no botão cadastrar | O sistema valida as informações, realiza o cadastro, informa que "o cadastro foi realizado com sucesso" e redireciona para a página de login. |