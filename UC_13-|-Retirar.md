| Item                | Descrição |
|---------------------|-----------|
| ID do Caso de Uso   | UC_13     |
| Nome do Caso de Uso | Retirar |
| Atores Envolvidos   | Jogador, Proprietário do Campo |
| Descrição           | Permite aos usuários (jogadores e proprietários de campo) retirar fundos de suas carteiras eletrônicas no sistema. |
| Pré-condições       | Usuário deve estar registrado e logado no sistema. Deve ter saldo disponível na carteira eletrônica. |
| Pós-condições       | O saldo da carteira eletrônica do usuário é reduzido pelo valor retirado. |
| Fluxo Principal     | 1. O usuário acessa a funcionalidade de retirada na carteira eletrônica.<br>2. O usuário insere o valor que deseja retirar.<br>3. O sistema processa a transação e deduz o valor do saldo da carteira eletrônica do usuário.<br>4. O usuário recebe uma confirmação da retirada bem-sucedida. |
| Fluxo Alternativo   | 1. Se o valor a ser retirado for maior do que o saldo disponível:<br>   2. O sistema notifica o usuário sobre a insuficiência de fundos.<br>   3. O usuário é solicitado a inserir um valor menor ou a depositar mais fundos na carteira (UC_12). |
| Critério de Aceitação | A retirada é considerada bem-sucedida quando o valor é deduzido do saldo da carteira eletrônica do usuário e uma confirmação é recebida sem erros. |