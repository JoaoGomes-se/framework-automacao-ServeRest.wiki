# Cobertura de Testes e Cobertura de Codigo

## 1. Cobertura Estrutural de Codigo do Framework (`src/**/*.js`)

| Arquivo / Camada | Baseline Inicial (Stmts / Branch / Funcs) | Apos Expansao Unitaria (Stmts / Branch / Funcs) |
| :--- | :---: | :---: |
| `src/config/api.js` | 100% / 100% / 100% | 100% / 100% / 100% |
| `src/core/context.js` | 100% / 100% / 100% | 100% / 100% / 100% |
| `src/core/logger.js` | 94,11% / 50% / 100% | 94,11% / 50% / 100% |
| `src/core/requestManager.js` | 100% / 83,33% / 100% | 100% / 83,33% / 100% |
| `src/helpers/utils.js` | 100% / 100% / 100% | 100% / 100% / 100% |
| `src/services/authService.js` | 100% / 100% / 100% | 100% / 100% / 100% |
| `src/services/cartService.js` | 68,75% / 22,22% / 60% | 100% / 100% / 100% |
| `src/services/productService.js` | 93,75% / 66,66% / 100% | 100% / 100% / 100% |
| `src/services/userService.js` | 90% / 66,66% / 100% | 100% / 100% / 100% |
| **Total Geral (All files)** | **93,65% / 70,58% / 94,73%** | **99,2% / 92,15% / 100%** |

* **Estado consolidado final (14 suites, 59 testes):** `99,25%` Statements/Lines, `91,8%` Branches e `100%` Functions.

## 2. Cobertura Funcional de Operacoes da API ServeRest

* **Analise manual e com IA (antes da suite E2E):** `11 de 16 operacoes (68,75%)` no criterio amplo e `10 de 16 operacoes (62,50%)` no criterio estrito.
* **Com a suite E2E (`tests/e2e/fluxoCompraCompleto.test.js`):** Cobertura elevada para **16/16 operacoes (100%)** da API ServeRest.

---
Voltar para: [[Inicio|Home]]
