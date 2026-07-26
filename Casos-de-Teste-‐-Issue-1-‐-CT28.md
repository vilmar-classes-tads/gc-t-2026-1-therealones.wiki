**ID:** CT-28

**Título:** Tentativa de edição de edital apagando campo obrigatório (Título)

**Pré-condições:**

* O sistema deve estar acessível.
* O usuário está logado como Administrador.
* Existir edital cadastrado.

**Dados:**

* Título: [Apagado / Vazio]

| Passo | Ação/Passos | Resultado Esperado |
| :---- | :---------- | :----------------- |
| 1     | Administrador clica em "Editar" em um edital existente. | A tela de edição carrega os dados atuais. |
| 2     | O Administrador apaga todo o conteúdo do campo Título. | O campo Título fica em branco. |
| 3     | O Administrador clica em salvar/atualizar. | O sistema impede a atualização, retém as demais informações e exibe alerta de campo obrigatório. |