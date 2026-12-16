# [Opcional] Testes E2E (End-to-End)

## Diagrama UML de Atividades — Fluxo Completo (`tests/e2e/fluxoCompraCompleto.test.js`)

```mermaid
flowchart TD
    S1["1. Cadastro de Usuario Admin (POST /usuarios -> 201)"] --> S2["2. Atualizacao de Usuario (PUT /usuarios/{_id} -> 200)"]
    S2 --> S3["3. Autenticacao (POST /login -> 200)"]
    S3 --> S4["4. Cadastro e Atualizacao de Produto (POST / PUT /produtos)"]
    S4 --> S5["5. Criacao e Consulta de Carrinho (POST / GET /carrinhos)"]
    S5 --> S6["6. Conclusao da Compra e Baixa de Estoque (DELETE /carrinhos/concluir-compra)"]
    S6 --> S7["7. Limpeza no afterAll"]
```

* **Arquivo principal:** `tests/e2e/fluxoCompraCompleto.test.js` (Lab 6).
* **Impacto:** Elevou a cobertura de operacoes documentadas da ServeRest para **16/16 (100%)**.

---
Voltar para: [[Inicio|Home]]
