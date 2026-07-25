ID: CT-27

**Título:** Tentativa de adicionar o 5º plano de trabalho excedendo o limite da regra de negócio.

**Pré-condições:**

* O sistema deve estar acessível.
* O usuário está na tela de "Planos de Trabalho".
* O projeto já possui o limite máximo de 4 planos de trabalho cadastrados.

**Dados:**

* Título do Plano
* Tipo

| Passo | Ação/Passos | Resultado Esperado |
| :---- | :---------- | :----------------- |
| 1     | O usuário tenta acionar a adição do 5º plano de trabalho. | O sistema bloqueia a ação (botão desabilitado) ou exibe a mensagem de erro "Limite máximo de 4 planos de trabalho já atingido". |