# Processo TO-BE (BPMN): Cadastro/Login e Compras  
<img width="1439" height="733" alt="image" src="https://github.com/user-attachments/assets/15f44443-75fd-4877-b18e-d47fce871e3b" />

---
# Descrição De Tarefas
- Usuário informa os dados: O usuário preenche os dados solicitados pelo sistema para iniciar o processo, informando as informações necessárias para identificação, autenticação ou cadastro. Esses dados são utilizados para verificar se o cliente já possui registro na base do sistema. <br>
- Autenticação do cliente: O sistema realiza a autenticação do cliente a partir dos dados informados, validando as credenciais de acesso para permitir a continuidade no processo de compra. <br>
- Cadastro do cliente: Caso o cliente não possua cadastro, o sistema direciona para a etapa de cadastro, na qual são coletadas e registradas as informações necessárias para criação de uma nova conta. <br>
- Sistema verifica o cadastro do cliente: O sistema consulta a base de dados para verificar se o cliente informado já está cadastrado. Essa verificação define se o fluxo seguirá para autenticação, cadastro ou encerramento do processo. <br>
- Cliente não encontrado na base de dados: Quando o cliente não é localizado na base de dados após a verificação, o sistema informa essa condição e encerra o fluxo, impedindo o avanço para as etapas de compra. <br>
- Exibir lista de shows: Após a validação do cliente, o sistema apresenta a lista de shows disponíveis na plataforma, permitindo que o usuário visualize as opções relacionadas aos eventos cadastrados. <br>
- Exibir produtos: O sistema exibe os produtos disponíveis no catálogo, organizando os itens que poderão ser consultados e posteriormente selecionados pelo usuário durante a compra. <br>
- Consultar catálogo: O usuário acessa o catálogo da plataforma para navegar entre as opções disponíveis de compra, visualizando os itens relacionados a shows e vestuário. <br>
- Exibir vestuário: Quando o usuário opta pelo fluxo de roupas, o sistema apresenta os itens de vestuário disponíveis, com suas respectivas informações para consulta. <br>
- Exibir ingresso: Quando o usuário opta pelo fluxo de shows, o sistema apresenta os ingressos disponíveis, exibindo as opções relacionadas ao evento selecionado. <br>
- Consultar disponibilidade: O sistema verifica a disponibilidade do item escolhido pelo usuário, consultando a base de dados para validar estoque, quantidade ou existência de ingressos disponíveis. <br>
- Escolher produto: O usuário seleciona o produto desejado no catálogo, definindo o item que pretende adicionar ao carrinho, de acordo com a opção exibida pelo sistema. <br>
- Adicionar item ao carrinho: Após a seleção e validação da disponibilidade, o sistema registra o item escolhido no carrinho de compras do usuário, armazenando as informações necessárias para continuidade do pedido. <br>
- Consultar carrinho: O usuário acessa o carrinho para visualizar os itens adicionados e conferir o conteúdo da compra antes de prosseguir para a próxima etapa. <br>
- Exibir resumo do carrinho: O sistema apresenta um resumo do carrinho contendo os itens selecionados, permitindo ao usuário revisar as informações da compra antes de avançar para o pagamento. <br>
- Ir para pagamento: Após a conferência do carrinho, o sistema direciona o usuário para a etapa de pagamento, finalizando o processo modelado neste BPMN. <br>
---

# Regras de negócio
RN01 - O processo de compra só pode ser iniciado após o usuário informar seus dados de identificação. <br>
RN02 - Quando o usuário indicar que já possui cadastro, o sistema deve direcioná-lo para a etapa de autenticação. <br>
RN03 - Quando o usuário indicar que não possui cadastro, o sistema deve direcioná-lo para a etapa de cadastro do cliente. <br>
RN04 - Toda solicitação de autenticação ou cadastro deve passar por verificação do sistema na base de dados do cliente. <br>
RN05 - Caso o cliente não seja encontrado na base de dados após a verificação, o processo deve ser encerrado. <br>
RN06 - Somente clientes validados pelo sistema podem prosseguir para a consulta do catálogo. <br>
RN07 - Após a validação do cliente, o sistema deve disponibilizar a lista de shows e os produtos vinculados ao catálogo. <br>
RN08 - Na consulta ao catálogo, o usuário deve escolher um tipo de navegação por vez: visualizar roupas ou visualizar shows. <br>
RN09 - Quando o usuário optar pelo fluxo de roupas, o sistema deve exibir os itens de vestuário disponíveis. <br>
RN10 - Quando o usuário optar pelo fluxo de shows, o sistema deve exibir os ingressos correspondentes. <br>
RN11 - Antes de permitir a seleção final do item, o sistema deve consultar sua disponibilidade. <br>
RN12 - Apenas itens com disponibilidade confirmada podem ser selecionados pelo usuário. <br>
RN13 - Um item só pode ser adicionado ao carrinho após a escolha do produto pelo usuário e a validação de disponibilidade pelo sistema. <br>
RN14 - O direcionamento para o pagamento só pode ocorrer após a inclusão de pelo menos um item no carrinho. <br>
RN15 - O carrinho deve armazenar os itens selecionados no catálogo, independentemente de serem ingressos ou vestuário.


---

# Diagrama de casos de uso
<img width="979" height="546" alt="image" src="https://github.com/user-attachments/assets/50df6378-c842-4fce-9979-f69cd23fa525" />

---

# Requisitos não funcionais
RNF01 – Segurança (Autenticação): O sistema deve criptografar as credenciais do usuário durante o processo de "Autenticação do cliente" utilizando protocolos de segurança, garantindo que os dados informados não sejam interceptados.

RNF02 – Desempenho (Tempo de Resposta): A transição entre "Consultar disponibilidade" e a exibição do produto para o usuário deve ocorrer em, no máximo, 2 segundos, mesmo em momentos de alta demanda (como abertura de vendas de shows).

RNF03 – Disponibilidade: O serviço de "Cadastro do cliente" e consulta de banco de dados deve estar disponível 99,9% do tempo, para evitar que novos usuários sejam impedidos de entrar no fluxo de compra.

RNF04 – Integridade de Dados: O sistema deve garantir a consistência do inventário no "Adicionar item ao carrinho", realizando o bloqueio temporário do item para o usuário por um período determinado (ex: 15 minutos) até a finalização do pagamento.

RNF05 – Usabilidade (Responsividade): A interface de "Exibir resumo do carrinho" deve ser totalmente responsiva, permitindo que o usuário visualize e valide seus itens com clareza tanto em dispositivos desktop quanto em dispositivos móveis.

---