| Item                | Descrição |
|---------------------|-----------|
| ID do Caso de Uso   | UC_12     |
| Nome do Caso de Uso | Depositar |
| Atores Envolvidos   | Jogador, Proprietário do Campo |
| Descrição           | Permite aos jogadores e proprietários de campo adicionar fundos às suas carteiras eletrônicas no sistema. |
| Pré-condições       | Usuário deve estar registrado e logado no sistema. Acesso à funcionalidade de carteira eletrônica (UC_11). |
| Pós-condições       | O saldo da carteira eletrônica do usuário é aumentado pelo valor depositado. |
| Fluxo Principal     | 1. O usuário acessa a funcionalidade de depósito na carteira eletrônica.<br>2. O usuário insere o valor que deseja depositar.<br>3. O sistema processa a transação e adiciona o valor ao saldo da carteira eletrônica do usuário. |
| Fluxo Alternativo   | 1. Se o sistema não conseguir processar o depósito devido a um problema técnico ou de rede:<br>   2. O sistema notifica o usuário sobre a falha na transação.<br>   3. O usuário pode tentar o depósito novamente mais tarde. |
| Critério de Aceitação | O depósito é considerado bem-sucedido quando o valor é adicionado ao saldo da carteira eletrônica do usuário e uma confirmação é recebida sem erros. |