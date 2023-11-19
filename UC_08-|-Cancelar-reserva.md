| Item                | Descrição |
|---------------------|-----------|
| ID do Caso de Uso   | UC_08     |
| Nome do Caso de Uso | Cancelar Reserva |
| Atores Envolvidos   | Jogador |
| Descrição           | Permite que jogadores cancelem uma reserva de campo de futebol feita anteriormente, sujeito a políticas de cancelamento. |
| Pré-condições       | Jogador deve estar registrado e logado no sistema e deve ter uma reserva de campo ativa. |
| Pós-condições       | A reserva é cancelada e o campo fica disponível para outros jogadores reservarem. Dependendo da política de cancelamento, pode haver reembolso para o eWallet do jogador. |
| Fluxo Principal     | 1. Jogador acessa suas reservas ativas.<br>2. Jogador seleciona a reserva que deseja cancelar.<br>3. Jogador confirma a intenção de cancelar a reserva.<br>4. O sistema verifica a política de cancelamento e processa o cancelamento.<br>5. O sistema atualiza o status da reserva e notifica o jogador sobre o cancelamento bem-sucedido. |
| Fluxo Alternativo   | 1. Se o jogador tentar cancelar a reserva fora do período permitido pela política de cancelamento:<br>   2. O sistema informa ao jogador que o cancelamento não é permitido.<br>   3. A reserva permanece ativa e o jogador é informado das políticas de cancelamento. |
| Critério de Aceitação | Cancelamento bem-sucedido com atualização de status no sistema e notificação ao jogador. Se aplicável, reembolso processado corretamente no eWallet do jogador. |