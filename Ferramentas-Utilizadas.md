# Stack e Ferramentas Utilizadas

| Categoria | Ferramenta / Biblioteca | Finalidade |
| :--- | :--- | :--- |
| **Runtime** | **Node.js** (CommonJS) | Execucao dos testes e scripts |
| **Test Runner** | **Jest** (`29.7.0`) | Suites, hooks, assercoes, cobertura e execucao |
| **Cliente HTTP** | **Supertest** (`7.3.2`) | Requisicoes HTTP contra a ServeRest API |
| **Esquemas** | **Ajv** | Validacao de JSON Schema nas respostas |
| **Logger** | **Winston** | Logs em `logs/execucao_*.log` com mascaramento e alertas |
| **Ambiente** | **dotenv** | `.env`, `.env.example`, `.env.staging`, `REQUEST_TIMEOUT`, `SLOW_REQUEST_THRESHOLD_MS` |
| **Qualidade** | **ESLint 9** + **Prettier** | Analise estatica (`npm run lint`) e formatacao (`npm run format`) |
| **Relatorios** | **jest-html-reporter**, **jest-junit**, `logReport.js` | HTML, JUnit XML, cobertura e consolidado Markdown |
| **CI/CD** | **GitHub Actions** (`.github/workflows/ci.yml`) | Automacao em `push`, `pull_request`, `workflow_dispatch` e `cron` |
| **Carga** | **Postman**, **ServeRest v3.8.0** (local), **Grafana k6** (proposta) | Comparativo nuvem vs. local e proposta de carga em codigo |

---
Voltar para: [[Inicio|Home]]
