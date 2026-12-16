# Testes de Carga e Desempenho (Load Tests)

## Comparativo Postman — Nuvem (`serverest.dev`) vs. Local (`localhost:3000` — ServeRest v3.8.0)

| Carga | Ambiente | VUs | Vazao (req/s) | Tempo Medio (ms) | p95 (ms) | p99 (ms) | Falha HTTP 429 (%) |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Leve** | Nuvem | 5 | 19,76 | 202,0 | 253,0 | 280,0 | 49,83% |
| **Leve** | Local | 5 | 1.134,64 | 4,4 | 7,7 | 11,3 | 0,00% |
| **Media** | Nuvem | 10 | 42,42 | 198,0 | 249,0 | 274,0 | 76,38% |
| **Media** | Local | 10 | 845,76 | 11,8 | 21,1 | 27,0 | 0,00% |
| **Alta** | Nuvem | 20 | 86,93 | 199,0 | 250,0 | 320,0 | 88,68% |
| **Alta** | Local | 20 | 729,56 | 27,3 | 45,0 | 55,0 | 0,00% |

* **Conclusoes:** A instancia publica limita a taxa efetiva em torno de `~10 req/s` (`HTTP 429`), enquanto a instancia local atende sem bloqueio `429` nem `5xx` e permite avaliar latencia real e impacto do tamanho de payload. Para carga em codigo, a equipe propos **Grafana k6** em `tests/performance/*.perf.js` contra `http://localhost:3000`.

---
Voltar para: [[Inicio|Home]]
