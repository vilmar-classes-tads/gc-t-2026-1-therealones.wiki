**ID:** CT-25

**Título:** Tentativa de cadastro de edital com Data de Fim da Submissão vazia

**Pré-condições:**

* O sistema deve estar acessível.
* O usuário está logado como Administrador e na tela de cadastro de editais.

**Dados:**

* Título: Edital Tecnologia e Inovação
* Número: 08
* Ano: 2026
* Data Fim Submissão: [Vazio]
* Demais Datas: Válidas

| Passo | Ação/Passos | Resultado Esperado |
| :---- | :---------- | :----------------- |
| 1     | Administrador deixa a Data de Fim da Submissão em branco e preenche o restante. | O campo permanece em branco. |
| 2     | O Administrador clica em salvar/cadastrar. | O sistema impede a ação e exibe mensagem de erro referente ao campo obrigatório ausente. |