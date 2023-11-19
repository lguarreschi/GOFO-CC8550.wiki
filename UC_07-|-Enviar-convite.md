| Item                | Descrição |
|---------------------|-----------|
| ID do Caso de Uso   | UC_07     |
| Nome do Caso de Uso | Enviar Convite |
| Atores Envolvidos   | Jogador |
| Descrição           | Jogadores podem enviar convites por e-mail para membros do seu time ou outros jogadores para participar de um jogo no campo reservado. |
| Pré-condições       | Jogador deve estar registrado e logado no sistema. Deve estar criando um time (UC_06). |
| Pós-condições       | Convites são enviados aos membros do time ou jogadores selecionados. |
| Fluxo Principal     | 1. O jogador esta criando um time <br> 2. o sistema solicita o email do jogador. <br> 3. o jogador fornece o email do jogador que deseja enviar o convite<br> o sistema envia um convite ao jogador desejado |
| Fluxo Alternativo   | 1. Se o sistema não conseguir enviar o convite devido a um erro de e-mail:<br>   2. O sistema notifica o jogador sobre o erro de envio.<br>   3. O jogador pode tentar enviar o convite novamente ou verificar os endereços de e-mail. |
| Critério de Aceitação | Os convites são considerados bem-sucedidos quando o jogador recebe uma confirmação de que foram enviados e os destinatários recebem os convites por e-mail. |