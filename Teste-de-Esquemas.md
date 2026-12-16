# Testes de Esquema e Contrato (Contract Tests com Ajv e OpenAPI)

* **Ferramenta escolhida:** **Ajv** (JSON Schema), por integrar-se ao Jest, validar tipos e obrigatoriedade de campos e listar todos os erros estruturais da resposta.
* **Sincronizacao OpenAPI:** `src/helpers/fetchSchema.js` (`npm run schema:update`) consome `/swagger.json` da ServeRest e gera `src/data/openapi_schemas.json`.
* **Arquivos em `tests/contrato/`:** `schemas.js`, `validar.js` e `contrato.test.js` (`npm run test:contrato`).

---
Voltar para: [[Inicio|Home]]
