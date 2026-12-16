# Arquitetura C4 — Nivel 2: Diagrama de Containers e Estrutura de Pastas

> **Subpagina 2 de 4** do topico *Arquitetura C4/UML*.

## Diagrama de Containers (C4 Nivel 2)

``mermaid
C4Container
    title Diagrama de Containers (C4 Nivel 2) — Framework ServeRest

    Person(qa, "Engenheiro de QA / CI Runner", "Dispara scripts npm e analisa saidas")

    Container_Boundary(fw_boundary, "Framework de Automacao (Node.js / CommonJS)") {
        Container(test_runner, "Executor de Testes (Jest)", "Executa suites unitarias, funcionais, integracao, contrato e E2E; gera HTML, JUnit e coverage")
        Container(fw_layers, "Modulos do Framework (src/)", "Camadas de Servicos, Nucleo (RequestManager Singleton, TestContext, logger) e Config/Dados/Helpers")
        Container(schema_sync, "Sincronizador OpenAPI", "fetchSchema.js consulta /swagger.json e gera src/data/openapi_schemas.json")
        Container(log_reporter, "Consolidador de Logs", "logReport.js le logs/execucao_*.log e gera relatorios em Markdown em reports/")
    }

    ContainerDb(local_fs, "Sistema de Arquivos Local / Artifact Store", ".env / .env.staging, src/data/*.json, logs/*.log, reports/*, coverage/*")
    System_Ext(api_target, "ServeRest API", "Endpoints REST + /swagger.json")

    Rel(qa, test_runner, "Executa npm test, test:smoke, test:regressao, test:contrato, test:coverage")
    Rel(qa, schema_sync, "Executa npm run schema:update")
    Rel(qa, log_reporter, "Executa npm run report")
    Rel(test_runner, fw_layers, "Invoca services, context, helpers e esquemas Ajv")
    Rel(fw_layers, api_target, "Envia requisicoes HTTP via Supertest (RequestManager)")
    Rel(schema_sync, api_target, "Baixa especificacao OpenAPI 3.0")
    Rel(fw_layers, local_fs, "Le configuracoes e escreve logs estruturados com Winston")
    Rel(log_reporter, local_fs, "Le logs/ e grava relatorio_consolidado.md em reports/")
``

## Estrutura de Diretorios do Repositorio

``text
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
``

---
Anterior: [[C4 — Contexto do Sistema|C4-Contexto]] | Proxima: [[C4 — Classes e Diagrama Singleton|C4-Classes-e-Singleton]]
