# Uso de IA para criação de JASON, Simulação de cenarios para testes em massa. 

A equipe utilizou **Gemini** e **Claude** com revisao humana, conferencia na documentacao oficial, adequacao ao contexto da ServeRest e validacao com `npm run lint` e execucao dos testes manualmente.

## Prompts Principais Registrados

1. **Comparacao de clientes HTTP e test runners:** Comparou Supertest, Axios, Playwright API, REST Assured e Requests, bem como Jest, Mocha, Vitest, Playwright Test, Cypress e pytest, levando a escolha de **Jest + Supertest**.
2. **Git Flow, commits, PRs e CI:** Apoiou a definicao de padroes de branch, commits, revisao de PR e fluxo de CI para a equipe de 4 integrantes.
3. **Massas de dados de borda em JSON:** Gerou casos em `src/data/*.edge.json` para `POST /usuarios` e `POST /produtos` cobrindo campos vazios, valores extremos, 255 caracteres e acentuacao/caracteres especiais.
4. **Testes unitarios offline:** Gerou rascunhos para `requestManager.test.js`, `utils.test.js`, `apiConfig.test.js`, `logger.test.js` e `services.test.js`, ajustados manualmente para isolamento de estado, exportacoes e mascaramento de tokens, elevando a cobertura para `99,2%`.
5. **Cobertura de operacoes da API:** Auxiliou na contagem de operacoes cobertas com assercao propria vs. setup/limpeza antes da criacao da suite E2E.

---
Voltar para: [[Inicio|Home]]
