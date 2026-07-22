ID: CT-20

**Título:** Bloquear a edição de projetos já cadastrados

**Pré-condições:**

* O sistema deve estar acessível.
* O usuário está na tela de visualização de projetos.
* Não possuir projeto com os dados de teste.

**Dados:**

* Visualização de dados já existentes

| Passo | Ação/Passos | Resultado Esperado |
| :---- | :---------- | :----------------- |
| 1     | O usuário clica no botão de editar projeto | O sistema bloqueia todas as edições em projetos com status diferente de correção, informa que "A edição de projetos só é permitida para projetos com status 'em correção'" |