**ID:** CT-22

**Título:** Tentativa de cadastro de edital com Número vazio

**Pré-condições:**

* O sistema deve estar acessível.
* O usuário está logado como Administrador e na tela de cadastro de editais.

**Dados:**

* Título: Edital de Extensão 2026
* Número: Vazio
* Ano: 2026
* Datas: Válidas

| Passo | Ação/Passos | Resultado Esperado |
| :---- | :---------- | :----------------- |
| 1     | Administrador preenche todos os campos obrigatórios, exceto o campo Número. | O campo Número permanece em branco. |
| 2     | O Administrador clica em cadastrar. | O sistema impede o envio e destaca a obrigatoriedade do campo Número. |