*ID:* CT-18
*Título:* Tentativa de cadastro de membro com CPF Errado
*Pré-condições:*
* O sistema deve estar acessível.
* O usuário está na tela de cadastro de membros
*Dados:*
* Nome: Discente 1
* CPF: 111.111.111-12
* Função: Colaborador
* CH: 2h

| Passo | Ação/Passos | Resultado Esperado |
| :--- | :--- | :--- |
| *1* | Usuário preenche os dados obrigatórios do sistema com um CPF inválido. | Os dados são preenchidos. |
| *2* | O usuário clica no botão cadastrar | O sistema valida as informações, não realiza o cadastro, informa que "o cadastro não foi realizado, CPF inválido!" e fica na página de cadastro. |