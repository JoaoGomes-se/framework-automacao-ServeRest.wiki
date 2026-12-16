# Analise Estatica de Codigo (ESLint 9 e Prettier)

* **Configuracao:** ESLint 9 (`eslint.config.js`) com regras de JavaScript e Jest + Prettier (`.prettierrc`), ignorando `node_modules/`, `logs/`, `reports/` e `coverage/`.
* **Comandos:** `npm run lint`, `npm run lint:fix` e `npm run format`.
* **Evidencias:** Execucao limpa de validacao estatica (`exit code 0`) e registro de `DEF-09` (`11` avisos `jest/expect-expect` em helper de contrato para ajuste de `assertFunctionNames`).

---
Voltar para: [[Inicio|Home]]
