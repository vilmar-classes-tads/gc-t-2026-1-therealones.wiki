**ID:** CT-66

**Título:** Tentativa de download de arquivos em projetos sem anexos cadastrados

**Pré-condições:**

* O sistema deve estar acessível
* O usuário está autenticado na tela de listagem de projetos

**Dados**

* Projeto cadastrado na listagem que não possui arquivos de Anexos ou Planos vinculados

| Passo | Ação/Passos | Resultado Esperado |
| :---- | :---------- | :----------------- |
| 1     | O usuário localiza o projeto sem anexos na listagem | O sistema exibe os botões de download desabilitados ou indica visualmente a ausência de arquivos |
| 2     | O usuário tenta clicar nos botões de download | O sistema impede a ação de download e exibe um alerta informando que o projeto não possui arquivos anexados |