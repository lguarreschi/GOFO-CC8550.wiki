| Item                | Descrição |
|---------------------|-----------|
| ID do Caso de Uso   | UC_15     |
| Nome do Caso de Uso | Aprovar Dados do Campo |
| Atores Envolvidos   | Administrador |
| Descrição           | O administrador avalia e aprova os dados submetidos pelos proprietários de campo após o registro de um novo campo de futebol. |
| Pré-condições       | O proprietário do campo deve ter submetido o registro de um novo campo com todas as informações necessárias. |
| Pós-condições       | O campo de futebol é aprovado e fica disponível para reservas pelos jogadores no sistema. |
| Fluxo Principal     | 1. Administrador recebe a notificação de um novo registro de campo submetido para aprovação.<br>2. Administrador decide se quer ou não aprovar o campo.<br>3. O sistema atualiza o status do campo para 'ativo' ou não o insere no sistema e notifica o proprietário do campo. |
| Fluxo Alternativo   | 1. Se os dados do campo estiverem incompletos ou não atenderem aos critérios:<br>   2. O administrador rejeita o registro do campo.<br>   3. O sistema notifica o proprietário do campo da rejeição e solicita correções.<br>   4. O proprietário do campo pode corrigir os dados e ressubmeter para aprovação. |
| Critério de Aceitação | A aprovação do campo é bem-sucedida quando o administrador valida e aceita o registro. O sistema deve refletir a mudança de status e notificar o proprietário do campo. |