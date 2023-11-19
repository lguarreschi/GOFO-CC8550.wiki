| Item                | Descrição |
|---------------------|-----------|
| ID do Caso de Uso   | UC_05     |
| Nome do Caso de Uso | Aprovação dos Dados |
| Atores Envolvidos   | Administrador |
| Descrição           | O administrador revisa e aprova os dados de novos playgrounds registrados pelos proprietários de campo antes de estes se tornarem ativos no sistema. |
| Pré-condições       | Um proprietário de campo registrou seu playground no sistema e submeteu os dados para aprovação. |
| Pós-condições       | O playground é ativado no sistema e disponibilizado para reservas pelos jogadores. |
| Fluxo Principal     | 1. Administrador recebe notificação de pedido de aprovação de um novo playground.<br>2. Administrador revisa os dados submetidos para verificação de autenticidade e completude.<br>3. Se os dados estiverem corretos, o administrador aprova o playground.<br>4. O sistema ativa o playground e notifica o proprietário do campo sobre a aprovação. |
| Fluxo Alternativo   | 1. Se os dados do playground não estiverem completos ou forem inverídicos:<br>   2. O administrador rejeita o registro do playground.<br>   3. O sistema notifica o proprietário do campo sobre a rejeição e solicita a correção dos dados.<br>   4. O proprietário do campo pode corrigir e ressubmeter os dados para nova aprovação. |
| Critério de Aceitação | O playground deve ser aprovado e ativado somente se todos os dados estiverem corretos e autênticos. O proprietário do campo deve ser notificado do resultado da revisão. |