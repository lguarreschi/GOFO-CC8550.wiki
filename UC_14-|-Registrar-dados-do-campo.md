| Item                | Descrição |
|---------------------|-----------|
| ID do Caso de Uso   | UC_14     |
| Nome do Caso de Uso | Registrar Dados do Campo |
| Atores Envolvidos   | Proprietário do Campo |
| Descrição           | Permite aos proprietários de campo registrar informações detalhadas sobre seus campos de futebol, incluindo nome, localização, tamanho, horas disponíveis, preço por hora e período de cancelamento. |
| Pré-condições       | O proprietário do campo deve estar registrado e logado no sistema. |
| Pós-condições       | Os dados do campo são registrados no sistema e submetidos para aprovação pelo administrador (UC_015). |
| Fluxo Principal     | 1. O proprietário do campo acessa a funcionalidade de registrar um novo campo.<br>2. O proprietário insere detalhes do campo, incluindo nome, localização, tamanho, disponibilidade, preço e política de cancelamento.<br>3. O sistema valida as informações e registra os dados do campo.<br>4. O sistema envia os dados do campo para aprovação pelo administrador. |
| Fluxo Alternativo   | 1. Se as informações fornecidas estiverem incompletas ou incorretas:<br>   2. O sistema notifica o proprietário do campo sobre os erros.<br>   3. O proprietário é solicitado a corrigir e ressubmeter as informações. |
| Critério de Aceitação | O registro do campo é bem-sucedido quando todas as informações são validadas pelo sistema e submetidas para aprovação pelo administrador. O proprietário do campo deve receber uma notificação sobre o status da submissão. |