**ID:** CT-13

**Título:** Cadastro de servidor com sucesso preenchendo campos opcionais

**Pré-condições:**

* O sistema deve estar acessível.
* O usuário está na tela de cadastro de servidores
* Não possuir servidor cadastrado com os dados de teste.

**Dados:**

* Nome: Thiago Oliveira
* Nome Social: Thiago Lins
* CPF: 555.555.555-55
* E-mail: [thiago@gmail.com](mailto:thiago@gmail.com)
* Senha: 1234@Tgo
* Sexo: HOMEM_CIS
* Campus: Recife
* Área de Formação: Ciência da Computação
* Titulação: Doutorado
* URL do Lattes: [http://lattes.cnpq.br/555555555555](https://www.google.com/search?q=http://lattes.cnpq.br/555555555555)
* Telefone: (81) 99999-9999

| Passo | Ação/Passos | Resultado Esperado |
| :---- | :---------- | :----------------- |
| 1     | Usuário preenche todos os campos obrigatórios e opcionais do formulário. | Os dados são preenchidos. |
| 2     | O usuário clica no botão cadastrar | O sistema valida as informações, realiza o cadastro salvando a senha criptografada e atribuindo por padrão os perfis ROLE_COORDENADOR e ROLE_AVALIADOR, informa que "o cadastro foi realizado com sucesso" e redireciona para a página de login.|