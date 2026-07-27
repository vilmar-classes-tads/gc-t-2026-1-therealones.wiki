**ID:** CT-45

**Título:** Tentativa de edição de projeto em status Em Correção limpando campo obrigatório

**Pré-condições:**

* O usuário está logado como Coordenador.
* O projeto possui o status Em Correção.
* O Coordenador está na tela de edição do projeto.

**Dados:**

* Palavras-chave: [Apagado / Vazio]

| Passo | Ação/Passos | Resultado Esperado |
| :---- | :---------- | :----------------- |
| 1     | Coordenador apaga totalmente as Palavras-chave durante o processo de correção. | O campo fica em branco. |
| 2     | O Coordenador clica em Salvar. | O sistema bloqueia o reenvio do projeto e sinaliza que o campo Palavras-chave não pode ficar vazio. |