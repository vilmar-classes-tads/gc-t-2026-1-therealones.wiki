**ID:** CT-24

**Título:** Tentativa de cadastro de edital com Data de Início da Submissão vazia

**Pré-condições:**

* O sistema deve estar acessível.
* O usuário está logado como Administrador e na tela de cadastro de editais.

**Dados:**

* Título: Edital Esporte e Lazer
* Número: 07
* Ano: 2026
* Data Início Submissão: [Vazio]
* Demais Datas: Válidas

| Passo | Ação/Passos | Resultado Esperado |
| :---- | :---------- | :----------------- |
| 1     | Administrador preenche os dados do edital sem informar a Data de Início da Submissão. | O campo fica sem preenchimento. |
| 2     | O Administrador clica em salvar/cadastrar. | O cadastro é bloqueado e o sistema sinaliza que a Data de Início da Submissão é obrigatória. |