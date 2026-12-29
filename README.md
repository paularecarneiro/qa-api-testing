# QA API Testing

Projeto de testes de API REST com Postman: cenários positivos e negativos, scripts de validação automatizados nas respostas e registro dos resultados de execução.

## Sobre este projeto

Testes de API fazem parte do meu dia a dia, em projetos do setor financeiro. Montei este projeto para mostrar como trabalho: não valido apenas o status da resposta, mas a estrutura, os tipos e a regra de negócio por trás dela — inclusive cenários negativos, que muita gente esquece.

## Objetivo

Demonstrar, de forma prática e reproduzível, como valido APIs REST:

- códigos de status HTTP esperados para cada operação;
- tempo de resposta dentro de um limite aceitável;
- estrutura do JSON retornado (campos obrigatórios presentes);
- tipos de dados de cada campo;
- regras de negócio (por exemplo: produto criado retorna os dados enviados; recurso inexistente retorna 404).

## API utilizada

[DummyJSON](https://dummyjson.com), API pública de testes. As operações de escrita (POST, PUT e DELETE) são **simuladas** pela DummyJSON: a API responde como se tivesse persistido os dados, mas nada é gravado de verdade. Por isso, os testes validam o contrato da resposta, e não a persistência.

## Escopo dos testes

| # | Cenário | Método e rota | Resultado esperado |
| --- | --- | --- | --- |
| CT-API-01 | Listar produtos | `GET /products` | 200, lista com produtos e total |
| CT-API-02 | Consultar produto por ID | `GET /products/1` | 200, produto com campos e tipos corretos |
| CT-API-03 | Consultar produto inexistente | `GET /products/9999` | 404 com mensagem de erro |
| CT-API-04 | Buscar produtos por termo | `GET /products/search?q=phone` | 200, resultados relacionados à busca |
| CT-API-05 | Criar produto (simulado) | `POST /products/add` | 201, produto criado com os dados enviados |
| CT-API-06 | Atualizar produto (simulado) | `PUT /products/1` | 200, campos atualizados na resposta |
| CT-API-07 | Excluir produto (simulado) | `DELETE /products/1` | 200, marcação de exclusão na resposta |

O detalhamento de cada caso está em [test-cases.md](test-cases.md) e os resultados da execução em [test-results.md](test-results.md).

## Estrutura do projeto

```
qa-api-testing/
├── postman/
│   ├── qa-api-testing.postman_collection.json   # coleção com requisições e scripts de teste
│   └── dummyjson.postman_environment.json       # ambiente com a variável baseUrl
├── test-cases.md                                # casos de teste documentados
└── test-results.md                              # resultados da execução
```

## Como executar

1. Importe a coleção `postman/qa-api-testing.postman_collection.json` no Postman.
2. Importe o ambiente `postman/dummyjson.postman_environment.json` e selecione-o (variável `baseUrl` = `https://dummyjson.com`).
3. Execute as requisições individualmente ou use o **Collection Runner** para rodar todas de uma vez.
4. Confira o resultado dos scripts na aba **Test Results** de cada resposta.

Cada requisição possui scripts `pm.test` que validam status, tempo de resposta, estrutura/tipos do JSON e regras de negócio. Se algum contrato mudar, o teste correspondente falha e aponta o problema.

## Tecnologias

Postman · REST API · JSON · Git/GitHub

## Autora

Paula Renata Carneiro — Analista de QA Sênior, CTFL (ISTQB), com experiência em testes de software desde 2012.
LinkedIn: https://www.linkedin.com/in/paula-renata-carneiro/
