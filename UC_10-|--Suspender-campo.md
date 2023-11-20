| Item                | Descrição |
|---------------------|-----------|
| ID do Caso de Uso   | UC_10     |
| Nome do Caso de Uso | Suspender Campo |
| Atores Envolvidos   | Administrador |
| Descrição           | Permite ao administrador suspender um campo devido a atividades fraudulentas ou muitas reclamações dos jogadores. |
| Pré-condições       | O administrador deve estar logado no sistema. Deve haver razões válidas para a suspensão, como fraudes ou reclamações. |
| Pós-condições       | O campo é suspenso, não estando disponível para novas reservas até que seja reativado. |
| Fluxo Principal     | 1. Administrador acessa a funcionalidade de suspender campos.<br>2. O sistema solicita o nome do campo a ser suspendido.<br>3.o administrador fornce o nome do campo<br>4. O sistema suspende o campo e atualiza seu status. |
| Fluxo Alternativo   | 1. Administrador acessa a funcionalidade de suspender campos.<br>2. O sistema solicita o nome do campo a ser suspendido.<br>3. O administrador fornce o nome do campo<br>4. O sistema não encontra o nome do campo solicitado e solicita novamente o nome do campo |
| Critério de Aceitação | A suspensão do campo é bem-sucedida se o status do campo for atualizado no sistema e o proprietário for notificado. O campo não deve estar disponível para reservas durante o período de suspensão. |