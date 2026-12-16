# Arquitetura C4 — Quatro Camadas e ADRs (Architecture Decision Records)

> **Subpagina 4 de 4** do topico *Arquitetura C4/UML*.

## Separacao em Quatro Camadas Unidirecionais

``mermaid
flowchart TB
    subgraph L1["1. Camada de Testes (tests/)"]
        T1["unitarios / funcionais / integracao / contrato / e2e"]
    end

    subgraph L2["2. Camada de Servicos (src/services/)"]
        S1["authService.js | userService.js | productService.js | cartService.js"]
    end

    subgraph L3["3. Camada de Nucleo (src/core/)"]
        N1["RequestManager (Singleton) | TestContext | logger.js (Winston)"]
    end

    subgraph L4["4. Camada de Configuracao, Helpers e Dados (src/config, src/helpers, src/data)"]
        D1["api.js (.env / .env.staging) | utils.js | logReport.js | fetchSchema.js | *.json"]
    end

    L1 -->|"Chama operacoes de negocio (sem assercoes no servico)"| L2
    L2 -->|"Usa gerenciador HTTP unico e interceptacao"| L3
    L3 -->|"Le variaveis, utilitarios e grava logs/relatorios"| L4
``

| Camada | Diretorio | Responsabilidades |
| :--- | :--- | :--- |
| **1. Testes** | `tests/` | Define cenarios `describe`/`it`, gerencia ciclo de vida com hooks, executa assercoes (`expect`) e validacoes de esquema. |
| **2. Servicos** | `src/services/` | Encapsula endpoints e parametros HTTP por modulo (`login`, `usuarios`, `produtos`, `carrinhos`), sem assercoes de teste. |
| **3. Nucleo** | `src/core/` | Prove `RequestManager` (Singleton), `TestContext` e `logger.js` (Winston com mascaramento). |
| **4. Configuracao e Dados** | `src/config/`, `src/helpers/`, `src/data/` | Carrega variaveis de ambiente (`dotenv`), gera dados unicos, consolida logs, sincroniza esquemas OpenAPI e guarda massas de borda. |

## Architecture Decision Records (ADRs)

### ADR-001: Arquitetura em Quatro Camadas com Dependencia Unidirecional
* **Status:** Aceita (Lab 4).
* **Decisao:** Separar o codigo em **Testes**, **Servicos**, **Nucleo** e **Configuracao/Dados**, mantendo servicos livres de assercoes e dependencia apenas descendente.

### ADR-002: Padrao Singleton no `RequestManager`
* **Status:** Aceita (Lab 4).
* **Decisao:** Implementar `RequestManager` com campo estatico privado `#instance`, bloqueio de `new RequestManager()` quando ja existe instancia ativa e `resetInstance()` exclusivo para testes unitarios.

### ADR-003: Uso de `TestContext` em Memoria e Dados Dinamicos
* **Status:** Aceita (Labs 3–5).
* **Decisao:** Centralizar estado temporario no `TestContext`, gerar e-mails/produtos unicos e limpar dados/carrinhos nos hooks para evitar conflitos na API publica.

### ADR-004: Logger Estruturado com Winston e Mascaramento de Tokens
* **Status:** Aceita (Labs 4 e 7).
* **Decisao:** Registrar eventos em `logs/execucao_YYYY-MM-DD_HH-mm-ss.log` com mascaramento de tokens Bearer e alertas para HTTP `429` e lentidao (`> SLOW_REQUEST_THRESHOLD_MS`).

### ADR-005: Jest + Supertest para Testes Funcionais/Contrato/E2E e Grafana k6 para Carga
* **Status:** Aceita (Labs 3, 6 e 7).
* **Decisao:** Usar Jest + Supertest + Ajv para suites funcionais, de integracao, contrato e E2E, e reservar Grafana k6 (em proposta `tests/performance/*.perf.js` contra `http://localhost:3000`) para carga.

---
Anterior: [[C4 — Classes e Diagrama Singleton|C4-Classes-e-Singleton]] | Voltar para: [[Inicio|Home]]
