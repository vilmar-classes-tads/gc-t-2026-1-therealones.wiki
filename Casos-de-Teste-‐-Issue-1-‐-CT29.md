**ID:** CT-29

**Título:** Tentativa de edição de edital inserindo intervalo de datas inválido

**Pré-condições:**

* O sistema deve estar acessível.
* O usuário está logado como Administrador na tela de edição do edital.

**Dados:**

* Data Fim Submissão: 01/08/2026 (Anterior à Data de Início existente: 10/08/2026)

| Passo | Ação/Passos | Resultado Esperado |
| :---- | :---------- | :----------------- |
| 1     | Administrador altera a Data de Fim da Submissão para um dia anterior ao Início da Submissão. | O novo valor é inserido no campo. |
| 2     | O Administrador clica em salvar/atualizar. | O sistema recusa as alterações, mantém a edição aberta e exibe mensagem de inconsistência de datas. |