**ID:** CT-27

**Título:** Tentativa de cadastro de edital com Data de Fim da Avaliação vazia

**Pré-condições:**

* O sistema deve estar acessível.
* O usuário está logado como Administrador e na tela de cadastro de editais.

**Dados:**

* Título: Edital Inclusão Digital
* Número: 10
* Ano: 2026
* Data Fim Avaliação: [Vazio]
* Demais Datas: Válidas

| Passo | Ação/Passos | Resultado Esperado |
| :---- | :---------- | :----------------- |
| 1     | Administrador deixa o campo Data de Fim da Avaliação em branco. | O campo permanece em branco. |
| 2     | O Administrador clica em salvar/cadastrar. | O sistema invalida o envio e exige o preenchimento da Data de Fim da Avaliação. |