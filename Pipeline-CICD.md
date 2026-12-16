# Pipeline CI/CD e Execucao Continua

## Diagrama UML de Fluxo — Esteira de Execucao Continua

```mermaid
flowchart LR
    G["Gatilhos: push / PR / manual / cron"] --> J1["Job 1: qualidade-e-unitarios (npm run lint + npm run test:unit:coverage)"]
    J1 -- "Aprovado" --> J2["Job 2: regressao-e-relatorios (npm run test:smoke + npm run test:coverage + artefatos 14d)"]
    J1 -- "Falha" --> STOP["Interrompe antes de rodar contra API externa"]
```

## 1. GitHub Actions (`.github/workflows/ci.yml`)
* **Gatilhos:** `push` na `main`, `pull_request` para `main`, `workflow_dispatch` e `schedule` (`cron: "0 3 * * *"`).
* **Job `qualidade-e-unitarios`:** Checkout, Node 20 com cache `npm`, `npm ci`, `npm run lint` e `npm run test:unit:coverage`.
* **Job `regressao-e-relatorios` (`needs: qualidade-e-unitarios`):** Roda `npm run test:smoke` e `npm run test:coverage`, gera resumo no `$GITHUB_STEP_SUMMARY` via `.github/scripts/summarize-junit.js` e publica o artefato `relatorios-e-cobertura` (`if: always()`, retencao de 14 dias).

## 2. Equivalencia com Estagios GitLab CI (`.gitlab-ci.yml`)
```yaml
stages:
  - compile
  - static_analysis
  - smoke
  - regression_e2e
  - coverage
  - build

compile_job:
  stage: compile
  script:
    - npm ci

lint_job:
  stage: static_analysis
  needs: ["compile_job"]
  script:
    - npm run lint
  rules:
    - changes:
        - "src/**/*.js"
        - "tests/**/*.js"
        - "eslint.config.js"
      when: always
    - when: never

smoke_job:
  stage: smoke
  needs: ["lint_job"]
  script:
    - npm run test:smoke

regression_e2e_job:
  stage: regression_e2e
  needs: ["smoke_job"]
  script:
    - npm run test:regressao
  artifacts:
    when: always
    expire_in: 14 days
    paths:
      - reports/
      - logs/

coverage_job:
  stage: coverage
  needs: ["regression_e2e_job"]
  script:
    - npm run test:coverage
  artifacts:
    when: always
    expire_in: 14 days
    paths:
      - coverage/

build_artifact_job:
  stage: build
  needs: ["coverage_job"]
  script:
    - npm run report
  artifacts:
    when: always
    expire_in: 14 days
    paths:
      - reports/
```

---
Voltar para: [[Inicio|Home]]
