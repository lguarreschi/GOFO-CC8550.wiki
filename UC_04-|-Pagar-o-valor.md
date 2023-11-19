| Item                | Descrição |
|---------------------|-----------|
| ID do Caso de Uso   | UC_04     |
| Nome do Caso de Uso | Pagar o valor |
| Atores Envolvidos   | Jogador |
| Descrição           | Após escolher um horário de reserva, o jogador realiza o pagamento através do sistema de eWallet integrado ao sistema. |
| Pré-condições       | Jogador deve ter realizado uma reserva de campo com sucesso (UC_03). |
| Pós-condições       | O pagamento é registrado no sistema, o saldo do eWallet do jogador é debitado, e o do proprietário do campo é creditado. |
| Fluxo Principal     | 1. Jogador opta por pagar o valor devido pela reserva do campo.<br>2. Jogador é direcionado para a interface de pagamento do eWallet.<br>3. Jogador confirma o valor e as informações de pagamento.<br>4. O sistema processa o pagamento e atualiza as carteiras eletrônicas respectivas.<br>5. Jogador recebe uma confirmação do pagamento efetuado. |
| Fluxo Alternativo   | 1. Se o saldo do eWallet do jogador for insuficiente para cobrir o custo da reserva:<br>   2. O sistema notifica o jogador e o redireciona o jogar para o menu do jogador |
| Critério de Aceitação | O pagamento é considerado bem-sucedido quando o jogador recebe uma confirmação, o saldo do eWallet é atualizado corretamente, e a reserva é mantida no sistema. |