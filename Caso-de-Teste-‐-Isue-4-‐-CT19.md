*ID:* CT-19
*Título:* Tentativa de cadastro de membro com CPF vazio
*Pré-condições:*
* O sistema deve estar acessível.
* O usuário está na tela de cadastro de membros
*Dados:*
* Nome: Discente 1
* CPF: 
* Função: Colaborador
* CH: 2h

| Passo | Ação/Passos | Resultado Esperado |
| :--- | :--- | :--- |
| *1* | Usuário preenche os dados obrigatórios do sistema com o CPF vazio. | Os dados são preenchidos. |
| *2* | O usuário clica no botão cadastrar | O sistema valida as informações, não realiza o cadastro, informa que "o cadastro não foi realizado, CPF é obrigatório!" e fica na página de cadastro. |