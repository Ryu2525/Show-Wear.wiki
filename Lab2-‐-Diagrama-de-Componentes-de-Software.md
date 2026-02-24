## Casos de uso

UC-02: Selecionar produtos
Este caso de uso reflete a etapa onde o usuário escolhe os produtos, englobando tanto os ingressos para os shows quanto o vestuário temático.
- Ator Principal: Usuário
- Fluxo Principal:
  1. O Usuário acessa o catálogo do sistema e seleciona um show ou um produto de vestuário.
  2. O Usuário define as especificações do item, como a quantidade de ingressos ou o tamanho da peça de roupa.
  3. O sistema consulta o banco de dados (Supabase) para verificar a disponibilidade e o estoque do item selecionado.
  4. O sistema confirma a disponibilidade e disponibiliza o item para ser inserido no carrinho.

UC-03: Adicionar carrinho
Este caso de uso foca no reaproveitamento da lógica para gerenciar o pedido unificado antes de fechar a compra.
- Ator Principal: Usuário
- Fluxo Principal:
  1. O Usuário clica na opção de adicionar o item selecionado ao carrinho.
  2. O sistema agrupa os itens (produtos de vestuário e ingressos) na mesma estrutura e calcula o valor total do pedido.
  3. O Usuário acessa a tela do carrinho para revisar os itens, podendo atualizar quantidades ou remover produtos.
  4. O Usuário clica em "Finalizar Compra" para avançar para a etapa de pagamento.

UC-04: Fazer pagamento
Este caso de uso lida com a conclusão financeira do pedido, utilizando o gateway de pagamento.
- Ator Principal: Usuário (e sistema externo de API)
- Fluxo Principal:
  1. O Usuário revisa o valor total e insere suas informações de pagamento.
  2. O sistema envia os dados do pedido e do pagamento para a API externa (como o Stripe) para executar o fluxo de checkout.
  3. A API de pagamento processa a transação e retorna o status (confirmação) para o sistema.
  4. O sistema atualiza o status do pedido e exibe uma mensagem de sucesso para o usuário.

---------------------------------------------------------------------------------------------------------------------------------------------
## Interfaces do sistema

<<interface>>
Sistema ShowWear
---------------------------------------------------------
+ cadastrarUsuario(dadosUsuario) 
+ autenticarUsuario(email, senha) 
+ listarShowsAtivos() 
+ listarVestuarioTematico(idShow) 
+ adicionarAoCarrinho(idUsuario, idItem, tipo, quantidade) 
+ processarPagamento(idPedido, dadosPagamento)
+ processarEnvio(idUsuario, dadosUsuario, idPedido)

---------------------------------------------------------------------------------------------------------------------------------------------
Identificação de interfaces

1. Interface de Usuário / Autenticação
<<interface>>
IUsuarioService
-----------------------------------------
+ cadastrarUsuario(dadosUsuario)
+ realizarLogin(email, senha)

2. Interface de Catálogo (Compra)
<<interface>>
ICatalogoService
-----------------------------------------
+ buscarShowsAtivos()
+ buscarVestuarioTematico(idShow)
+ verificarDisponibilidade(idItem)

3. Interface de Carrinho
<<interface>>
ICarrinhoService
-----------------------------------------
+ adicionarItem(idItem, tipo, quantidade)
+ removerItem(idItem)
+ calcularTotal()

4. Interface de Pagamento
<<interface>>
IPagamentoService
-----------------------------------------
+ processarPagamento(idPedido, dadosPagamento)

5. Interface de Envio (Logística)
<<interface>>
IEnvioService
-----------------------------------------
+ calcularFrete(cepDestino)
+ registrarEnvio(idPedido, endereco)
Identificar componentes

---------------------------------------------------------------------------------------------------------------------------------------------
## Identificar componentes

---------------------------------------------------------------------------------------------------------------------------------------------
## Contratos das operações:

Interface IUsuarioService
- Operação: realizarLogin(email, senha)
- Pré-condição:
  - O e-mail informado não pode ser nulo e deve ter um formato válido.
  - A senha informada não pode ser vazia.
- Pós-condição:
  - Usuário autenticado com sucesso e token de sessão gerado.
  ou
  - Mensagem de "Credenciais inválidas" retornada ao usuário.

Interface ICatalogoService
- Operação: verificarDisponibilidade(idItem)
- Pré-condição:
  - O identificador do item (idItem) deve ser válido e existir no banco de dados (Supabase).
- Pós-condição:
  - Retorna a quantidade em estoque (para vestuário) ou ingressos disponíveis do lote.
  - Se não houver estoque, retorna o status de "Esgotado".

Interface ICarrinhoService
- Operação: adicionarItem(idItem, tipo, quantidade)
- Pré-condição:
  - O usuário deve estar autenticado no sistema.
  - O item deve existir no catálogo.
  - A quantidade em estoque/lote deve ser maior ou igual à quantidade solicitada.
- Pós-condição:
  - O item é adicionado à estrutura unificada do carrinho de compras.
  - O valor total do carrinho é recalculado e atualizado.

Interface IPagamentoService
- Operação: processarPagamento(idPedido, dadosPagamento)
- Pré-condição:
  - O pedido (idPedido) deve existir e ter valor total maior que zero.
  - Os dados de pagamento do cliente devem estar preenchidos.
- Pós-condição:
  - O pagamento é processado pela API do Stripe.
  - O status do pedido é atualizado para "Aprovado" ou "Recusado" com base no retorno da API.

Interface IEnvioService
- Operação: registrarEnvio(idPedido, endereco)
- Pré-condição:
  - O pedido deve estar com o status de pagamento "Aprovado".
  - O pedido deve conter itens do tipo "Vestuário" (produtos físicos).
  - O endereço de entrega não pode ser nulo.
- Pós-condição:
  - O envio é registrado no sistema.
  - O status do pedido muda para "Em separação/Preparando Envio".

---------------------------------------------------------------------------------------------------------------------------------------------
## Modelagem das Dependências





