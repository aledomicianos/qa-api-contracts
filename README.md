# qa-api-contracts

![API tests](https://github.com/aledomicianos/qa-api-contracts/actions/workflows/api-tests.yml/badge.svg)

Coleção **Postman** executada com **Newman** no GitHub Actions, validando contrato, filtros e erros da API pública [JSONPlaceholder](https://jsonplaceholder.typicode.com).

## Problema e risco de negócio
Quando o backend muda um campo ou um status code sem aviso, o frontend e as integrações quebram. Testes de contrato detectam isso antes do usuário.

## O que a coleção valida
| Categoria | Verificações |
|---|---|
| Contrato | schema JSON (campos obrigatórios e tipos), Content-Type |
| CRUD | GET, POST (201), PUT, DELETE |
| Filtros | `?userId=1` retorna só itens do usuário |
| Negativos | recurso inexistente e rota inválida retornam 404 |
| Não funcional | tempo de resposta abaixo de 1500 ms |

## Como rodar
**Postman:** importe os dois arquivos da pasta `postman/` (coleção e ambiente `local`).

**Terminal:**
```bash
npm install -g newman
newman run postman/jsonplaceholder.postman_collection.json -e postman/local.postman_environment.json
```

## Trade-offs
- JSONPlaceholder **simula** escritas: POST/PUT/DELETE respondem como sucesso, mas não persistem. Por isso não verifico persistência com um GET posterior.
- A API é pública e não exige autenticação, então cenários de 401/403 não se aplicam aqui.

## O que eu faria com mais tempo
- Suíte equivalente em Playwright API testing (TypeScript) para comparar com Postman.
- Testes de contrato consumer-driven (Pact).
- Cenários de autenticação contra uma API que exija token.
