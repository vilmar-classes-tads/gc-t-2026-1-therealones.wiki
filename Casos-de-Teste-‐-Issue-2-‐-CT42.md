**ID:** CT-42

**Título:** Tentativa de edição de rascunho apagando campo obrigatório (Resumo)

**Pré-condições:**

* O usuário está logado como Coordenador.
* Existe um projeto em status Rascunho.
* O Coordenador está na tela de edição do rascunho.

**Dados:**

* Resumo: [Apagado / Vazio]

| Passo | Ação/Passos | Resultado Esperado |
| :---- | :---------- | :----------------- |
| 1     | Coordenador apaga o texto do Resumo. | O campo Resumo fica em branco. |
| 2     | O Coordenador clica em salvar. | O sistema bloqueia o salvamento e solicita o preenchimento do Resumo. |