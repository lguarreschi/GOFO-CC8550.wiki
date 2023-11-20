| Cenários  | Fluxo Principal | Fluxo Alternativo |
|-----------|-----------------|-------------------|
| Cenário 1 | Fluxo principal | -                 |
| Cenário 2 | Fluxo principal | Fluxo alternativo |

<br>

| Item              | Descrição |
|-------------------|-----------|
| Contador          | Cenário 1 - Fluxo Principal |
| Criticidade       | Alta |
| Localização       | Painel administrativo de gerenciamento de campos no sistema |
| Objetos de Teste  | Funcionalidade de suspensão de campo |
| Casos de Teste    | Teste de suspensão bem-sucedida de campo de futebol |
| Pré-Condição      | O administrador está logado no sistema e identificou um campo para suspensão devido a atividades fraudulentas ou reclamações. |
| Procedimento      | 1. Acessar a funcionalidade de suspensão de campos no painel administrativo.<br>2. O sistema solicita o nome do campo a ser suspendido.<br>3. O administrador fornece o nome do campo.<br>4. O sistema suspende o campo e atualiza seu status para 'suspenso'. |
| Resultado Esperado| O campo é suspenso com sucesso, seu status é atualizado no sistema, e o proprietário do campo é notificado sobre a suspensão. |

<br>

| Item              | Descrição |
|-------------------|-----------|
| Contador          | Cenário 2 - Fluxo Alternativo |
| Criticidade       | Média |
| Localização       | Painel administrativo de gerenciamento de campos no sistema com erro de identificação |
| Objetos de Teste  | Funcionalidade de suspensão de campo com entrada de dados incorreta |
| Casos de Teste    | Teste de tentativa de suspensão de campo com nome incorreto |
| Pré-Condição      | O administrador está logado no sistema e tenta suspender um campo com nome incorreto ou inexistente. |
| Procedimento      | 1. Acessar a funcionalidade de suspensão de campos no painel administrativo.<br>2. O sistema solicita o nome do campo a ser suspendido.<br>3. O administrador fornece um nome de campo que não existe ou está incorreto.<br>4. O sistema não encontra o campo e solicita novamente o nome do campo. |
| Resultado Esperado| O sistema não encontra o campo com o nome fornecido e solicita que o administrador forneça um nome válido para prosseguir com a suspensão. |
