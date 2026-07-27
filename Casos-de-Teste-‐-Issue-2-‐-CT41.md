**ID:** CT-43

**Título:** Tentativa de edição de rascunho apagando campo obrigatório (Título)

**Pré-condições:**

* O usuário está logado como Coordenador.
* Existe um projeto em status "Rascunho".
* O Coordenador está na tela de edição do rascunho.

**Dados:**

* Título: Vazio

| Passo | Ação/Passos | Resultado Esperado |
| :---- | :---------- | :----------------- |
| 1     | Coordenador apaga o conteúdo do campo Título, deixando-o vazio. | O campo Título fica em branco. |
| 2     | O Coordenador clica no botão para salvar o projeto. | O sistema valida os campos, impede a atualização do rascunho sem título e indica o erro de validação no campo. |