**ID:** CT-21

**Título:** Tentativa de cadastro de edital com Título vazio

**Pré-condições:**

* O sistema deve estar acessível.
* O usuário está logado como Administrador e na tela de cadastro de editais.

**Dados:**

* Título: [Vazio]
* Número: 05
* Ano: 2026
* Datas: Válidas

| Passo | Ação/Passos | Resultado Esperado |
| :---- | :---------- | :----------------- |
| 1     | Administrador preenche todos os campos obrigatórios, deixando o campo Título em branco. | O campo Título permanece em branco. |
| 2     | O Administrador clica em salvar/cadastrar. | O sistema impede o envio e exibe alerta de campo obrigatório no campo Título. |