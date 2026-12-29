# Resultados da execução — API de produtos (DummyJSON)

- **Data da execução:** 29/12/2026
- **Ambiente:** API pública DummyJSON (`https://dummyjson.com`)
- **Ferramenta:** Postman, com scripts de validação automatizados (`pm.test`) em cada requisição

> As operações de escrita (POST, PUT e DELETE) são simuladas pela DummyJSON e não persistem dados. Os resultados abaixo validam o contrato das respostas.

| Caso | Cenário | Resultado obtido | Status |
| --- | --- | --- | --- |
| CT-API-01 | `GET /products` — listar produtos | 200, lista retornada com produtos, total, skip e limit | ✅ Passou |
| CT-API-02 | `GET /products/1` — consultar por ID | 200, produto retornado com campos e tipos corretos | ✅ Passou |
| CT-API-03 | `GET /products/9999` — produto inexistente | 404 com mensagem de erro, conforme esperado | ✅ Passou |
| CT-API-04 | `GET /products/search?q=phone` — busca | 200, busca retornou produtos relacionados ao termo | ✅ Passou |
| CT-API-05 | `POST /products/add` — criar produto (simulado) | 201, produto criado retornado com os dados enviados | ✅ Passou |
| CT-API-06 | `PUT /products/1` — atualizar produto (simulado) | 200, campos atualizados na resposta | ✅ Passou |
| CT-API-07 | `DELETE /products/1` — excluir produto (simulado) | 200, resposta com marcação de exclusão | ✅ Passou |

**Resumo:** 7 casos executados, 7 aprovados, 0 falhas.

## Observações

- Todos os tempos de resposta ficaram abaixo do limite de 2.000 ms definido nos scripts.
- O cenário negativo (CT-API-03) confirmou que a API responde 404 com mensagem de erro para IDs inexistentes, sem expor detalhes internos.
- Como a escrita é simulada, uma consulta posterior ao POST/PUT/DELETE não reflete a alteração — comportamento esperado e documentado da DummyJSON.

## Execução automatizada da coleção (Newman)

Em 29/12/2026 a coleção completa foi executada de forma automatizada com Newman (executor de coleções do Postman):

- **Requisições executadas:** 7, **falhas:** 0
- **Validações automatizadas (assertions):** 24, **falhas:** 0
- **Tempo médio de resposta:** 395 ms (mín. 147 ms, máx. 804 ms)
- **Duração total da execução:** 2,9 s
