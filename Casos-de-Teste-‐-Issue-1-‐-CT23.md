**ID:** CT-23

**Título:** Tentativa de cadastro de edital com Ano vazio

**Pré-condições:**

* O sistema deve estar acessível.
* O usuário está logado como Administrador e na tela de cadastro de editais.

**Dados:**

* Título: Edital Cultura e Arte
* Número: 06
* Ano: [Vazio]
* Datas: Válidas

| Passo | Ação/Passos | Resultado Esperado |
| :---- | :---------- | :----------------- |
| 1     | Administrador preenche os campos mantendo o campo Ano em branco. | O campo Ano permanece não preenchido. |
| 2     | O Administrador clica em salvar/cadastrar. | O sistema impede o cadastro e exibe mensagem de alerta informando a obrigatoriedade do Ano. |