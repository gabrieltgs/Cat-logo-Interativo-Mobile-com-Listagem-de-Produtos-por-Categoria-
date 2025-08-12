Catálogo Interativo Mobile com Listagem de Produtos por Categoria
Este projeto é a primeira versão de um aplicativo mobile responsivo e leve, desenvolvido para apresentar produtos de uma loja online, com foco na listagem de produtos por categoria, navegação entre telas e consumo de uma API REST simulada.

Tecnologias Utilizadas
React Native (com Expo): Framework para construção de aplicativos móveis multiplataforma.

React Navigation: Solução para navegação entre telas.

Axios (simulado): Biblioteca para fazer requisições HTTP a APIs externas (simulada para este projeto).

Redux Toolkit (opcional/conceitual): Ferramenta para gerenciamento de estado (o uso neste projeto é mais conceitual para armazenamento temporário via useState e useContext).

Funcionalidades Implementadas
O aplicativo possui as seguintes telas e funcionalidades principais:

Tela de Login:

Simulação de login com validação básica de campos (utilizador/palavra-passe fixos: test/password).

Armazenamento temporário dos dados do utilizador (simulado via useContext).

Tela de Lista de Produtos com Tabs:

Organização de produtos por categorias (masculina e feminina) utilizando navegação por abas.

Listagem de produtos para as seguintes categorias (simuladas):

Masculinas: Camisas, Sapatos, Relógios

Femininas: Vestidos, Bolsas, Joias, Sapatos, Relógios

Simulação de consumo de dados via API dummyjson.com.

Tela de Detalhes do Produto:

Exibição de nome, descrição, preço, desconto e imagem do produto.

Navegação para esta tela com passagem de parâmetro de ID do produto.

Cálculo do preço final com desconto.

Logout Funcional:

Botão para sair da aplicação e retornar à tela de login.

Limpeza dos dados temporários do utilizador ao fazer logout.

Como Executar o Projeto
Para rodar este projeto em seu ambiente local, siga os passos abaixo:

Clone o repositório:

git clone <URL_DO_SEU_REPOSITORIO_AQUI>
cd <NOME_DA_PASTA_DO_PROJETO>

Instale as dependências:

npm install
# ou
yarn install

Inicie o aplicativo com Expo:

npx expo start

Após executar este comando, o Expo CLI será iniciado. Você poderá:

Escanear o código QR com o aplicativo Expo Go no seu telemóvel (Android ou iOS).

Pressionar a para abrir no emulador Android.

Pressionar i para abrir no simulador iOS.

Pressionar w para abrir no navegador web.

Estrutura do Projeto (Exemplo)
O código-fonte é organizado em uma estrutura modular para facilitar a manutenção e a escalabilidade:

.
├── App.js
├── src/
│   ├── components/
│   │   └── ProductCard.js  (Exemplo: para itens individuais da lista)
│   ├── screens/
│   │   ├── LoginScreen.js
│   │   ├── ProductListTabs.js
│   │   ├── ProductDetailsScreen.js
│   │   └── CategoryScreens.js (Componentes para cada aba de categoria)
│   └── services/
│       └── api.js        (Simulação de chamadas para dummyjson.com)
└── README.md

Prints das Telas (Exemplos)
Aqui você colocaria screenshots das principais telas do seu aplicativo.

1. Tela de Login
2. Tela de Lista de Produtos (Aba Masculina)
3. Tela de Lista de Produtos (Aba Feminina)
4. Tela de Detalhes do Produto
Breve Explicação das Funcionalidades
Este aplicativo demonstra a capacidade de construir uma interface de utilizador responsiva e interativa em React Native. A tela de login, embora simulada, ilustra a validação de entrada e o gerenciamento de estado do utilizador. A listagem de produtos com navegação por abas exemplifica a organização de conteúdo por categorias, enquanto a tela de detalhes do produto mostra a exibição de informações enriquecidas e a passagem de parâmetros entre telas. O término de sessão garante a gestão do ciclo de vida da sessão do utilizador. A arquitetura do código visa a separação de preocupações, facilitando a reutilização e a manutenção.
