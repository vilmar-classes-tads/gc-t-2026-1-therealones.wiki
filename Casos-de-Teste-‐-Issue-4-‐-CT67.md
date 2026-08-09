**ID:** CT-67

**Título:** Persistência de filtros ao navegar pela paginação

**Pré-condições:**

* O sistema deve estar acessível
* O usuário está autenticado como Admin Geral na tela de listagem
* Existem mais de uma página de resultados para o filtro aplicado

**Dados**

* Lista com múltiplos projetos cadastrados em um mesmo filtro (ex: Status "Em Análise")

| Passo | Ação/Passos | Resultado Esperado |
| :---- | :---------- | :----------------- |
| 1     | O Admin aplica um filtro que retorna mais de uma página de resultados | O sistema exibe a primeira página com a lista filtrada e o componente de paginação |
| 2     | O Admin clica para avançar para a página 2 | O sistema carrega a página 2 mantendo os filtros selecionados aplicados na busca |