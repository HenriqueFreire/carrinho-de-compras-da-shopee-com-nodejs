# Carrinho de Compras da Shopee com Node.js

Desafio de projeto da formação **Node.js Fundamentals (DIO)**: sistema de carrinho de compras inspirado na Shopee executado no terminal com **Node.js** e **ECMAScript Modules (`ESM`)**.

## Domínio e entidades

- **Domínio:** carrinho de compras.
- **Entidades representadas:**
  - **Carrinho (`cart`):** armazena os itens, gerencia adições/remoções e calcula o valor total.
  - **Item (`item`):** representa cada produto com nome, preço, quantidade e cálculo automático do subtotal.

## Arquitetura

Organização inspirada em camadas (*N-Layers*):

- **`src/index.js` (Controller):** ponto de entrada que orquestra as operações sobre o carrinho e a lista de desejos (`myWishList`).
- **`src/services/cart.js` (Service):** regras de negócio do carrinho (`addItem`, `deleteItem`, `removeItem`, `displaycart`, `calculateTotal`).
- **`src/services/item.js` (Service):** criação de itens com cálculo dinâmico de `subtotal()`.

## Funcionalidades

- Criação de itens com `name`, `price`, `quantity` e `subtotal()` dinâmico.
- Adição de itens ao carrinho (`myCart`) e reaproveitamento do mesmo serviço na lista de desejos (`myWishList`).
- Remoção de **1 unidade** por vez (`removeItem`) — exclui o item automaticamente quando `quantity == 1`.
- Exclusão completa de um item pelo nome (`deleteItem`).
- Exibição detalhada dos itens do carrinho (`displaycart`) e cálculo do valor total (`calculateTotal`).

## Estrutura

```text
├── Dockerfile
├── package.json
├── src/
│   ├── index.js
│   └── services/
│       ├── cart.js
│       └── item.js
└── README.md
```

## Como executar

Com Node.js instalado localmente:

```bash
node src/index.js
```

Ou com Docker (Node 26):

```bash
docker build -t shopee-cart-node .
docker run --rm shopee-cart-node
```
