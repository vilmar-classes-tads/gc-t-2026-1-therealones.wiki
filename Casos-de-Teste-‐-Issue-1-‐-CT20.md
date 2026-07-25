**ID:** CT-20

**Título:** Tentativa de cadastro de edital sem preencher campos obrigatórios

**Pré-condições:**

* O sistema deve estar acessível.
* O usuário deve estar autenticado com perfil de Administrador.
* O usuário está na tela de cadastro de editais.

**Dados:**

* Título: Vazio
* Número: Vazio
* Ano: Vazio
* Data de Início da Submissão: 01/08/2026
* Data de Fim da Submissão: 31/08/2026
* Data de Início da Avaliação: 01/09/2026
* Data de Fim da Avaliação: 15/09/2026

| Passo | Ação/Passos | Resultado Esperado |
| :---- | :---------- | :----------------- |
| 1     | Usuário deixa em branco os campos obrigatórios (Título, Número e Ano) e preenche os demais campos do formulário. | Os campos obrigatórios permanecem vazios. |
| 2     | O usuário clica no botão de salvar/cadastrar. | O sistema impede o cadastro e exibe mensagens de validação destacando os campos obrigatórios que não foram preenchidos. |