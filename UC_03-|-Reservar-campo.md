| Item                | Descrição |
|---------------------|-----------|
| ID do Caso de Uso   | UC_03     |
| Nome do Caso de Uso | Reservar campo |
| Atores Envolvidos   | Jogador |
| Descrição           | O jogador reserva um tempo disponível em um campo de futebol para jogar. A reserva envolve verificar a disponibilidade, escolher o horário, calcular o preço e efetuar o pagamento. |
| Pré-condições       | Jogador deve estar registrado e logado no sistema. Deve ter encontrado um campo disponível através de UC_02. |
| Pós-condições       | O campo escolhido é reservado para o jogador, o pagamento é processado e o status do campo é atualizado para refletir a reserva. |
| Fluxo Principal     | 1. Jogador seleciona um campo disponível a partir dos resultados da pesquisa.<br>2. Jogador escolhe o(s) horário(s) desejado(s).<br>3. O sistema calcula o preço total com base no tempo de reserva.<br>4. Jogador confirma a reserva e procede ao pagamento.<br>5. O sistema processa o pagamento e atualiza o status do campo como reservado. |
| Fluxo Alternativo   | 1. Jogador seleciona um campo disponível a partir dos resultados da pesquisa.<br>2. Jogador escolhe o(s) horário(s) desejado(s).<br>3. O sistema calcula o preço total com base no tempo de reserva.<br>4. Jogador confirma a reserva e procede ao pagamento.<br>5. o Jogador não possui saldo o suficiente para a reserva do campoo <br> 6. o sistema retorna o jogador para o menu de jogador |
| Critério de Aceitação | A reserva é bem-sucedida apenas se o pagamento for concluído e o sistema atualizar o status de reserva corretamente. O jogador deve receber confirmação da reserva. |