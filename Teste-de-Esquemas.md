# Testes de Esquema e Contrato (Contract Tests com Ajv e OpenAPI)

## Diagrama UML de Fluxo — Validacao de Contrato com OpenAPI e Ajv

```mermaid
flowchart LR
    SW["ServeRest /swagger.json (OpenAPI 3.0)"] --> SYNC["fetchSchema.js (npm run schema:update)"]
    SYNC --> DATA["src/data/openapi_schemas.json"]
    DATA --> SCH["tests/contrato/schemas.js"]
    RES["Resposta JSON da API"] --> VAL["tests/contrato/validar.js (Ajv)"]
    SCH --> VAL
    VAL --> TEST["tests/contrato/contrato.test.js"]
```

* **Ferramenta escolhida:** **Ajv** (JSON Schema), por integrar-se ao Jest, validar tipos e obrigatoriedade de campos e listar todos os erros estruturais da resposta.
* **Sincronizacao OpenAPI:** `src/helpers/fetchSchema.js` (`npm run schema:update`) consome `/swagger.json` da ServeRest e gera `src/data/openapi_schemas.json`.
* **Arquivos em `tests/contrato/`:** `schemas.js`, `validar.js` e `contrato.test.js` (`npm run test:contrato`).

---
Voltar para: [[Inicio|Home]]
