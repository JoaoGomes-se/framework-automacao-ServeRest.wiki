# [Opcional] Testes de Regressao e Execucao Paralela

* **Comandos:** `npm run test:regressao` e `npm test` (`jest --runInBand --verbose`).
* **Repetibilidade (Lab 5):** 3 execucoes consecutivas sem falhas intermitentes (`8` suites, `27` testes).
* **Sequencial vs. Paralelo (Lab 6 — 3 rodadas em 14 suites / 55 testes):** `npm run test:paralelo` reduziu o tempo medio do Jest de `49,66 s` para `14,15 s` (`-71,51%`), mantendo `55/55` aprovados; `--runInBand` permanece padrao para estabilidade contra a API publica.

---
Voltar para: [[Inicio|Home]]
