# Uso de IA Generativa na Refatoracao, Testes e Analises

A equipe utilizou **Gemini** e **Claude** com revisao humana, conferencia na documentacao oficial, adequacao ao contexto da ServeRest e validacao com `npm run lint` e execucao dos testes.

## Prompts Principais Registrados

1. **Comparacao de clientes HTTP e test runners (Lab 3 — Secoes 2.3 e 3.3):** Comparou Supertest, Axios, Playwright API, REST Assured e Requests, bem como Jest, Mocha, Vitest, Playwright Test, Cypress e pytest, levando a escolha de **Jest + Supertest**.
2. **Git Flow, commits, PRs e CI (Lab 3 — Secao 4.5):** Apoiou a definicao de padroes de branch, commits, revisao de PR e fluxo de CI para a equipe de 4 integrantes.
3. **Massas de dados de borda em JSON (Lab 4 — Secao 4.3):** Gerou casos em `src/data/*.edge.json` para `POST /usuarios` e `POST /produtos` cobrindo campos vazios, valores extremos, 255 caracteres e acentuacao/caracteres especiais.
4. **Testes unitarios offline (Lab 5 — Secoes 3.3, 4.1 e 4.2):** Gerou rascunhos para `requestManager.test.js`, `utils.test.js`, `apiConfig.test.js`, `logger.test.js` e `services.test.js`, ajustados manualmente para isolamento de estado, exportacoes e mascaramento de tokens, elevando a cobertura para `99,2%`.
5. **Cobertura de operacoes da API (Lab 6 — Secao 1.2):** Auxiliou na contagem de operacoes cobertas com assercao propria vs. setup/limpeza antes da criacao da suite E2E.

---
Voltar para: [[Inicio|Home]]
