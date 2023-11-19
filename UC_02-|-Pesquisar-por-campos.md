| Item                | Descrição |
|---------------------|-----------|
| ID do Caso de Uso   | UC_01     |
| Nome do Caso de Uso | Registrar |
| Atores Envolvidos   | Jogador, Proprietário do Campo |
| Descrição           | Usuários se registram no sistema para criar um perfil, o que lhes permite acessar e utilizar as funcionalidades do sistema, incluindo visualização e reserva de campos de futebol. |
| Pré-condições       | Nenhuma pré-condição; qualquer pessoa pode se registrar. |
| Pós-condições       | Um perfil de usuário é criado; o usuário pode agora logar e utilizar o sistema. |
| Fluxo Principal     | 1. O usuário acessa a funcionalidade de registro no sistema.<br>2. O usuário fornece informações necessárias como nome, ID, senha, e-mail, telefone e localização padrão.<br>3. O sistema valida as informações e cria o perfil do usuário.<br>4. O usuário recebe uma confirmação do registro bem-sucedido. |
| Fluxo Alternativo   | 1. O usuário acessa a funcionalidade de registro no sistema.<br>2. O usuário fornece informações necessárias como nome, ID, senha, e-mail, telefone padrão.<br>3.O usuário digita uma localização errada<br>4. O sistema valida as informações e cria o perfil do usuário.<br>5. o Sistema solicita novamente esta informação ao usuário<br>6. O usuário digita novamente a informação corretamente<br>7. O usuário recebe uma confirmação do registro bem-sucedido.
| Critério de Aceitação | O usuário deve ser capaz de completar o registro e logar no sistema com sucesso. O sistema deve validar as entradas para garantir a integridade dos dados. |
<br><br><br><br><br>

| Item                | Descrição |
|---------------------|-----------|
| ID do Caso de Uso   | UC_02     |
| Nome do Caso de Uso | Pesquisar por campos |
| Atores Envolvidos   | Jogador |
| Descrição           | O jogador pode pesquisar campos de futebol disponíveis para reserva com base na localização ou nome dos campos. |
| Pré-condições       | Jogador deve estar registrado e logado no sistema. |
| Pós-condições       | Uma lista de campos disponíveis, de acordo com os critérios de pesquisa, é apresentada ao jogador. |
| Fluxo Principal     | 1. Jogador acessa a funcionalidade de pesquisa no sistema.<br>2. Jogador insere critérios de pesquisa como localização ou nome do campo.<br>3. O sistema processa a pesquisa e exibe uma lista de campos disponíveis que atendem aos critérios.<br>4. Jogador visualiza os resultados e escolher um campo para reserva.<br>5. o jogado seleciona por quantas horas quer reservar o campo <br>6. o jogador seleciona o dia que quer reservar o campo<br>7. O sistema calcula quanto o jogador deve ao proprietário do campo<br>8. o jogador paga pela reserva<br>9. o sistema reserva o campo para o jogador. |
| Fluxo Alternativo   | 1. Jogador acessa a funcionalidade de pesquisa no sistema.<br>2. Jogador insere critérios de pesquisa como localização ou nome do campo.<br>3. O sistema processa a pesquisa e exibe uma lista de campos disponíveis que atendem aos critérios.<br>4. Não há nenhum campo que atende os critérios de busca do jogador<br>5. o sistema solicita novamente outra pesquisa do jogador |
| Critério de Aceitação | Jogador deve ser capaz de realizar uma pesquisa e receber resultados precisos com base nos critérios fornecidos. A interface de usuário deve ser intuitiva e os resultados devem ser apresentados de forma clara. |

