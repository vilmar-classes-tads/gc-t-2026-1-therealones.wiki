**ID:** CT-23

**Título:** Tentativa de cadastro de edital com Data de Início da Avaliação vazia

**Pré-condições:**

* O sistema deve estar acessível.
* O usuário está logado como Administrador e na tela de cadastro de editais.

**Dados:**

* Título: Edital Projetos Sociais
* Número: 09
* Ano: 2026
* Data Início Avaliação: [Vazio]
* Demais Datas: Válidas

| Passo | Ação/Passos | Resultado Esperado |
| :---- | :---------- | :----------------- |
| 1     | Administrador deixa o campo Data de Início da Avaliação em branco. | O campo fica sem preenchimento. |
| 2     | O Administrador clica em salvar/cadastrar. | O sistema impede o cadastro e notifica que a Data de Início da Avaliação é obrigatória. |