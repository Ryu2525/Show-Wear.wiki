# Descrição dos dois componentes implementados

### Componente Usuário
O **Componente Usuário** é responsável pelas funcionalidades de **cadastro**, **autenticação** e **controle da navegação inicial do sistema**. Em termos práticos, esse componente representa o ponto de entrada da aplicação, pois permite que o usuário se identifique por meio de login e, após a autenticação, tenha acesso às funcionalidades de catálogo.

No projeto implementado, esse componente concentra a lógica associada à entrada do usuário no sistema, ao gerenciamento da sessão e ao direcionamento para as demais funcionalidades disponíveis. Assim, sua principal responsabilidade é garantir que apenas usuários autenticados consigam prosseguir para as etapas de consulta e interação com os itens oferecidos pela plataforma.

### Componente Catálogo
O **Componente Catálogo** é responsável pela **apresentação dos shows disponíveis**, pela **exploração das categorias de produtos** e pela **exibição de informações relacionadas a ingressos e vestuário temático**. Esse componente concentra a navegação pelas opções de compra do sistema, organizando a consulta dos itens disponibilizados ao usuário.

Sua implementação tem como objetivo oferecer uma visualização estruturada do conteúdo da plataforma, permitindo que o usuário selecione shows, consulte os produtos associados e visualize as opções disponíveis no sistema. Dessa forma, o componente atua como módulo de exibição e organização das informações de catálogo, sem assumir responsabilidades ligadas ao processo de autenticação.

----------------------------------------------------------------------------------
# Interfaces fornecidas
### Usuário
- login_page()
- catalog_page()

### Catálogo
- show_catalog()
- render_selecao_show()
- render_escolha_categoria()
- render_vestuarios()
- render_ingressos()

# Interfaces Requeridas
### Usuário 
- cadastrarUsuario()
- realizarLogin()
- show_catalog()

### Catálogo
- buscarShowsAtivos()
- buscarVestuarioTematico()
- buscar_ingressos_por_show()
- verificarDisponibilidade()
---
# Explicação de como ocorre a comunicação entre os componentes

A comunicação entre os dois componentes implementados ocorre de forma organizada e orientada por responsabilidades bem definidas.

Inicialmente, o usuário interage com o **Componente Usuário**, realizando operações de cadastro ou autenticação. Esse componente, ao validar o acesso do usuário, atua como porta de entrada do sistema. Após a autenticação bem-sucedida, ocorre a liberação do **Componente Catálogo**, que passa a assumir a responsabilidade pela apresentação dos shows, produtos e ingressos disponíveis.

Dessa forma, o fluxo de comunicação segue a seguinte lógica:

1. o usuário acessa o sistema por meio do Componente Usuário;
2. o Componente Usuário realiza a validação das informações necessárias para autenticação;
3. após a autenticação, o Componente Usuário aciona o Componente Catálogo;
4. o Componente Catálogo consulta os dados necessários por meio das interfaces apropriadas;
5. as informações são então exibidas ao usuário de forma organizada.

Essa estrutura garante que cada componente participe apenas da etapa correspondente à sua função, sem invadir a responsabilidade do outro. O componente de usuário não executa a lógica de catálogo, e o componente de catálogo não executa a lógica de autenticação. A comunicação ocorre, portanto, por meio das interfaces disponibilizadas entre os módulos.

---
# Justificativa de como foi evitado o acoplamento direto
O acoplamento direto foi evitado por meio da **separação de responsabilidades** e da **interação entre componentes por interfaces**, e não pelo acesso direto às implementações internas uns dos outros.

O **Componente Usuário** não possui embutida a lógica de exibição de shows, ingressos e vestuários. Sua responsabilidade limita-se ao controle de acesso e à navegação inicial. Quando o sistema necessita apresentar o catálogo, esse componente apenas aciona a funcionalidade exposta pelo Componente Catálogo, sem depender dos detalhes de como esse catálogo foi implementado.

De modo semelhante, o **Componente Catálogo** não concentra a lógica de autenticação nem assume internamente as rotinas de persistência e recuperação de dados. Ele depende de serviços externos especializados para obter as informações necessárias, mantendo seu foco apenas na organização e apresentação do catálogo.

Essa estratégia contribui para a redução do acoplamento porque mudanças internas em um componente tendem a não impactar diretamente os demais, desde que as interfaces permaneçam estáveis. Em termos arquiteturais, isso favorece:

- maior modularidade;
- melhor manutenção do código;
- possibilidade de substituição ou evolução de componentes;
- maior clareza na divisão de responsabilidades.

Assim, a solução implementada demonstra a aplicação prática do princípio de **baixo acoplamento e alta coesão**, amplamente valorizado no desenvolvimento de software orientado à arquitetura de componentes.

---
# Instruções para execução do projeto
Para executar o projeto, é necessário possuir um ambiente com os requisitos básicos da aplicação devidamente configurados, incluindo a linguagem e as bibliotecas utilizadas no desenvolvimento.

De forma geral, o processo de execução consiste nas seguintes etapas:

1. clonar o repositório do projeto;
2. acessar a pasta principal do sistema;
3. instalar as dependências necessárias;
4. executar o componente inicial da aplicação.

Como a aplicação foi desenvolvida com interface em **Streamlit**, a execução pode ser realizada a partir do arquivo principal do componente de usuário com um comando semelhante ao seguinte:

```bash
#instalar o streamlit na maquina
pip install streamlit

#run no usuario
streamlit run usuario.py
```
---
# Telas
## Login
<img width="1515" height="509" alt="image" src="https://github.com/user-attachments/assets/d8574a17-8f50-4984-ae4f-1668194075b3" />

## Cadastro
<img width="1519" height="506" alt="image" src="https://github.com/user-attachments/assets/bde6e311-2ee6-47c0-9e77-5f7199f08071" />

## Pós Login
<img width="1511" height="502" alt="image" src="https://github.com/user-attachments/assets/aa3ee364-5d27-4b06-86fc-dba3e55639fe" />

## Catálogo
<img width="1515" height="508" alt="image" src="https://github.com/user-attachments/assets/bb3c877e-0a52-4d6d-8b28-5b1ef5f80a96" />
<img width="1519" height="510" alt="image" src="https://github.com/user-attachments/assets/91ab703c-4ae6-4b66-bb13-301f7b3134bc" />
<img width="1514" height="505" alt="image" src="https://github.com/user-attachments/assets/119f95cb-9e7c-4775-b67d-e7c28793fa05" />
<img width="1518" height="505" alt="image" src="https://github.com/user-attachments/assets/b737d6b3-bbf9-4b2d-a2af-c9144e2738da" />
