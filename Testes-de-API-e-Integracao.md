# Testes de API e Testes de Integracao (Postman e Newman)

## 1. Planejamento e Cenarios (Lab 1)
Casos de teste `TC-[Modulo]-[nº]` (Positivo, Negativo, Limite e E2E) cobrindo `/login`, `/usuarios`, `/produtos` e `/carrinhos`.

## 2. Automacao no Postman (Lab 2)
Colecao organizada por modulo com extracao de `auth_token` no `POST /login`, `produto_id` no `POST /produtos`, `{{$randomInt}}` e limpeza preventiva de carrinho.

## 3. Execucao CLI com Newman (Lab 3)
```bash
newman run ServeRest.postman_collection.json -e ServeRest.postman_environment.json -r cli,htmlextra --reporter-htmlextra-export relatorio-newman.html
```
* **Resultado registrado:** `16` requisicoes, `7` testes aprovados (`0` falhas), tempo medio de `296 ms` (`min: 250 ms`, `max: 592 ms`) em `5.9s`.

## 4. Testes de Integracao em Codigo (Jest + Supertest)
Encadeamento de fluxos e modulos via `AuthService`, `UserService`, `ProductService`, `CartService`, `RequestManager` e `TestContext`.

---
Voltar para: [[Inicio|Home]]
