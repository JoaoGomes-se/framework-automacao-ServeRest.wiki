# Arquitetura C4 — Nivel 2: Diagrama de Containers e Estrutura de Pastas

> **Subpagina 2 de 4** do topico *Arquitetura C4/UML*.

## Diagrama UML de Containers e Componentes Principais

```mermaid
flowchart TB
    subgraph Runner["Executor de Testes (Jest)"]
        T["Suites: unitarios, funcionais, integracao, contrato, e2e"]
    end

    subgraph Framework["Modulos do Framework (src/)"]
        SVC["Servicos: authService, userService, productService, cartService"]
        CORE["Nucleo: RequestManager (Singleton), TestContext, logger (Winston)"]
        CFG["Config/Helpers/Data: api.js, utils.js, logReport.js, fetchSchema.js, *.json"]
    end

    subgraph Externos["Alvos e Persistencia"]
        API["API ServeRest + /swagger.json"]
        FS["Arquivos: .env, logs/*.log, reports/*, coverage/*"]
    end

    T --> SVC
    SVC --> CORE
    CORE --> CFG
    CORE --> API
    CFG --> API
    CORE --> FS
    CFG --> FS
```

## Estrutura de Diretorios do Repositorio

```text
framework-automacao-ServeRest/
├── .github/
│   ├── scripts/
│   │   └── summarize-junit.js
│   └── workflows/
│       └── ci.yml
├── docs/
│   ├── arquitetura.md
│   ├── estrutura.md
│   ├── singleton-request-manager.md
│   ├── convencoes-logger.md
│   └── dados-genai.md
├── src/
│   ├── config/
│   │   └── api.js
│   ├── core/
│   │   ├── requestManager.js
│   │   ├── context.js
│   │   └── logger.js
│   ├── services/
│   │   ├── authService.js
│   │   ├── userService.js
│   │   ├── productService.js
│   │   └── cartService.js
│   ├── helpers/
│   │   ├── utils.js
│   │   ├── logReport.js
│   │   └── fetchSchema.js
│   └── data/
│       ├── openapi_schemas.json
│       └── *.edge.json
├── tests/
│   ├── unitarios/
│   ├── funcionais/
│   ├── integracao/
│   ├── contrato/
│   │   ├── schemas.js
│   │   ├── validar.js
│   │   └── contrato.test.js
│   └── e2e/
│       └── fluxoCompraCompleto.test.js
├── logs/
├── reports/
├── coverage/
├── .env.example
├── .env.staging
├── eslint.config.js
├── jest.config.js
├── .prettierrc
└── package.json
```

---
Anterior: [[C4 — Contexto do Sistema|C4-Contexto]] | Proxima: [[C4 — Classes e Diagrama Singleton|C4-Classes-e-Singleton]]
