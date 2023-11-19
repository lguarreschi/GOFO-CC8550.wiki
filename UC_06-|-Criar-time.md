| Item                | Descrição |
|---------------------|-----------|
| ID do Caso de Uso   | UC_06     |
| Nome do Caso de Uso | Criar Time |
| Atores Envolvidos   | Jogador |
| Descrição           | Jogadores podem criar um time, armazenando informações dos membros para facilitar convites para jogos futuros. |
| Pré-condições       | Jogador deve estar registrado e logado no sistema. |
| Pós-condições       | Um time é criado com os membros especificados, e o jogador pode convidar facilmente o time para jogos futuros. |
| Fluxo Principal     | 1. Jogador acessa a funcionalidade de criação de times no sistema.<br>2. Jogador insere informações dos membros do time, incluindo nomes e e-mails.<br>3. O sistema valida as informações e cria o time.<br>4. O jogador recebe uma confirmação de que o time foi criado com sucesso. |
| Fluxo Alternativo   | 1. Se as informações de um membro estiverem incompletas ou incorretas:<br>   2. O sistema notifica que não jogador com estas informações.<br>   3. O jogador é solicitado a corrigir as informações e tentar novamente. |
| Critério de Aceitação | A criação do time é bem-sucedida somente se todas as informações dos membros forem validadas e o time for criado sem erros. O jogador deve receber uma notificação de confirmação. |