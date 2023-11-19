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