# Fiel Store — E-commerce Corinthians

Uma plataforma completa de e-commerce inspirada no Corinthians, construída com tecnologias web modernas e otimizada para desempenho, responsividade e experiência do usuário.

## Visão Geral

A Fiel Store é um e-commerce full-stack voltado para a venda de produtos temáticos do Corinthians.
O sistema conta com uma interface responsiva para os clientes e um painel administrativo eficiente para gerenciamento de produtos, pedidos e estoque.

## Principais Funcionalidades

*   **Catálogo de Produtos**: Lista organizada de produtos oficiais e temáticos do Corinthians.
*   **Carrinho de Compras**: Adicionar, remover e atualizar produtos com total calculado automaticamente.
*   **Autenticação de Usuário**: Login seguro para clientes e administradores.
*   **Painel Admin**: Gerenciamento completo de produtos e estoque.
*   **Design Responsivo**: Layout otimizado para qualquer dispositivo.

## Tecnologias

*   **Frontend**: HTML, CSS, JavaScript
*   **Backend**: Node.js, Express.js
*   **Banco de Dados**: MySQL

## Primeiros Passos

### Pré-requisitos

*   Node.js (v14+)
*   MySQL
*   npm

### Configuração

1.  **Clonar o repositório**:
    ```bash
    git clone 
    cd fielstore
    ```
2.  **Instalar dependências do backend**:
    ```bash
    cd BackEnd
    npm install
    ```
3.  **Configurar Ambiente**:
    Crie um arquivo `.env` no diretório `BackEnd` com suas credenciais de banco de dados e segredo JWT:
    ```
    DB_HOST=localhost
    DB_USER=seu_usuario
    DB_PASS=sua_senha
    DB_NAME=ecom
    JWT_SECRET=sua_chave_secreta_super_segura
    ```
4.  **Sincronizar Banco de Dados**:
    ```bash
    node sync.js
    ```
5.  **Executar o Servidor Backend**:
    ```bash
    npm start
    ```
6.  **Executar o Frontend**:
    Abra `fielstore/FrontEnd/index.html` em seu navegador web.

## Autor

**Helena Neis da Silva**