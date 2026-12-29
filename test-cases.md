# Casos de teste — API de produtos (DummyJSON)

Base: `https://dummyjson.com` (variável `{{baseUrl}}` no Postman).
Observação: as operações de escrita são simuladas pela DummyJSON e não persistem dados; a validação é sobre o contrato da resposta.

---

## CT-API-01 — Listar produtos

- **Objetivo:** validar que a listagem retorna produtos com a estrutura esperada.
- **Pré-condições:** API disponível.
- **Passos:**
  1. Enviar `GET {{baseUrl}}/products`.
- **Resultado esperado:**
  - Status `200`;
  - tempo de resposta inferior a 2.000 ms;
  - corpo JSON com `products` (array não vazio), `total`, `skip` e `limit`;
  - cada produto com `id` (número), `title` (texto) e `price` (número).

## CT-API-02 — Consultar produto por ID existente

- **Objetivo:** validar a consulta individual e os tipos dos campos.
- **Pré-condições:** existir produto com ID 1.
- **Passos:**
  1. Enviar `GET {{baseUrl}}/products/1`.
- **Resultado esperado:**
  - Status `200`;
  - `id` igual a 1;
  - `title`, `description` e `category` como texto;
  - `price` e `rating` como número;
  - `stock` como número inteiro maior ou igual a zero.

## CT-API-03 — Consultar produto inexistente (cenário negativo)

- **Objetivo:** validar o tratamento de erro para recurso que não existe.
- **Pré-condições:** não existir produto com ID 9999.
- **Passos:**
  1. Enviar `GET {{baseUrl}}/products/9999`.
- **Resultado esperado:**
  - Status `404`;
  - corpo JSON com mensagem de erro (`message`).

## CT-API-04 — Buscar produtos por termo

- **Objetivo:** validar que a busca retorna apenas itens relacionados ao termo.
- **Pré-condições:** API disponível.
- **Passos:**
  1. Enviar `GET {{baseUrl}}/products/search?q=phone`.
- **Resultado esperado:**
  - Status `200`;
  - `products` como array;
  - `total` maior que zero;
  - títulos dos resultados relacionados ao termo buscado.

## CT-API-05 — Criar produto (escrita simulada)

- **Objetivo:** validar a criação e o retorno dos dados enviados.
- **Pré-condições:** API disponível.
- **Passos:**
  1. Enviar `POST {{baseUrl}}/products/add` com corpo JSON contendo `title`, `price`, `stock` e `category`.
- **Resultado esperado:**
  - Status `201`;
  - resposta com `id` gerado;
  - `title` e `price` iguais aos enviados.

## CT-API-06 — Atualizar produto (escrita simulada)

- **Objetivo:** validar a atualização parcial de um produto.
- **Pré-condições:** existir produto com ID 1.
- **Passos:**
  1. Enviar `PUT {{baseUrl}}/products/1` com novo `title` e novo `price`.
- **Resultado esperado:**
  - Status `200`;
  - `id` igual a 1;
  - `title` e `price` atualizados na resposta.

## CT-API-07 — Excluir produto (escrita simulada)

- **Objetivo:** validar a exclusão e a marcação retornada pela API.
- **Pré-condições:** existir produto com ID 1.
- **Passos:**
  1. Enviar `DELETE {{baseUrl}}/products/1`.
- **Resultado esperado:**
  - Status `200`;
  - `isDeleted` igual a `true`;
  - `deletedOn` preenchido com a data/hora da exclusão.
