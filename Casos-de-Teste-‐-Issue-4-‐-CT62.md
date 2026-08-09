**ID:** CT-62

**Título:** Restrição de visualização de Campus e Status para Diretor

**Pré-condições:**

* O sistema deve estar acessível
* O usuário está autenticado como Gestor/Diretor de um Campus específico (ex: Campus A)

**Dados**

* Projetos cadastrados no Campus A e em outros Campi com diversos status

| Passo | Ação/Passos | Resultado Esperado |
| :---- | :---------- | :----------------- |
| 1     | O usuário acessa a listagem de projetos | O sistema exibe apenas os projetos vinculados ao Campus A e com status pertinentes à etapa de gestão do usuário |
| 2     | O usuário abre o menu de filtros | Os filtros exibem apenas os status permitidos para a etapa atual e o filtro de Campus permanece restrito ao Campus do Gestor/Diretor |