# Carrinho de Compras da Shopee com Node.js

Desafio de projeto da formação **Node.js Fundamentals (DIO)**: sistema de carrinho de compras inspirado na Shopee executado no terminal com **Node.js** e **ECMAScript Modules (`ESM`)**.

## Domínio e entidades

- **Domínio:** carrinho de compras.
- **Entidades representadas:**
  - **Carrinho (`cart`):** armazena os itens, gerencia adições/remoções e calcula o valor total.
  - **Item (`item`):** representa cada produto com nome, preço, quantidade e cálculo automático do subtotal.

## Funcionalidades

- Em construção aula a aula (gerenciamento de itens e carrinho: adicionar, deletar, remover unidade, exibir itens e calcular subtotal/total).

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
