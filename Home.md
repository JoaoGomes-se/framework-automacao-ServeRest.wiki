# Framework de Automacao de Testes de API — ServeRest

> **Instituicao:** Jala University  
> **Disciplina:** Engenharia de Qualidade de Software 3 (Desenvolvimento de Software 4)  
> **Equipe:** **QAtapimbas**  
> **Aplicacao Alvo:** ServeRest API (`https://serverest.dev` e instancia local `v3.8.0` em `http://localhost:3000`)  
> **Repositorio Principal:** `https://github.com/JoaoGomes-se/framework-automacao-ServeRest`

## Integrantes do Grupo e Responsabilidades

| Integrante | Modulos / Frentes Principais nos Laboratorios |
| :--- | :--- |
| **Joao Victor Gomes de Araujo** | Carrinhos (Lab 1), Arquitetura e Linter (Lab 4), Organizacao por Tipo e Melhorias (Lab 5), Cobertura Manual e Esquemas com Ajv (Lab 6), Cargas e Jest/Supertest (Lab 7) |
| **Enio Martins** | Produtos (Lab 1), Newman CLI (Lab 3), Configuracao/Ambiente, Refatoracao Pos-Singleton e Logger Winston (Lab 4), Status/Manutencao/Testes Unitarios/Execucoes Consecutivas (Lab 5), E2E/OpenAPI/Soft Assertions/Revisao Geral (Lab 6), Erro 429/Comparacao Local vs. Nuvem/Demo (Lab 7) |
| **Kaio De Jesus Dias** | Login / Autenticacao (Lab 1), Supertest e Migracao (Lab 3), Refatoracao Inicial, Singleton RequestManager e TestContext (Lab 4), Fumaca/Regressao/Refatoracao/Monitoramento CI (Lab 5), Comparacao Cobertura e Ferramentas de Schema/Paralelismo (Lab 6), Proposta k6/Melhorias Recentes/Retrospectiva (Lab 7) |
| **Jonatas Pereira da Silva** | Gerenciamento de Usuarios (Lab 1), Estrutura/Diagrama Singleton/LogReport/GenAI/Docs (Lab 4), Relatorios/Cobertura/Prompts IA/Estrutura CI (Lab 5), Cobertura via IA/Bail/Paralelismo/Relatorios (Lab 6), Demo Final/Defeitos/Conclusao/Referencias (Lab 7) |

## Visao Geral do Fluxo de Evolucao (Labs 1 a 7)

``mermaid
flowchart LR
    L1["Lab 1<br/>Planejamento &<br/>Exploratorios"] --> L2["Lab 2<br/>Colecao Postman &<br/>Encadeamento"]
    L2 --> L3["Lab 3<br/>Newman CLI &<br/>PoC Jest/Supertest"]
    L3 --> L4["Lab 4<br/>4 Camadas, Singleton,<br/>Contexto & Winston"]
    L4 --> L5["Lab 5<br/>Fumaca/Regressao,<br/>Cobertura 99,2% & CI"]
    L5 --> L6["Lab 6<br/>Cobertura IA, Ajv,<br/>OpenAPI, E2E & Paralelo"]
    L6 --> L7["Lab 7<br/>Carga Postman/Local,<br/>Erro 429, k6 & Demo"]
``

## Indice do Checklist na Wiki

1. **Arquitetura C4/UML (4 subpaginas):**
   - [[C4 — Contexto do Sistema|C4-Contexto]]
   - [[C4 — Containers e Estrutura|C4-Containers]]
   - [[C4 — Classes e Diagrama Singleton|C4-Classes-e-Singleton]]
   - [[C4 — Quatro Camadas e ADRs|C4-Camadas-e-ADRs]]
2. **Cobertura:** [[Cobertura de Testes e Codigo|Cobertura]]
3. **Testes de API / Integracao (Postman e Newman):** [[Testes de API e Integracao com Postman e Newman|Testes-de-API-e-Integracao]]
4. **Ferramentas Utilizadas:** [[Stack e Ferramentas Utilizadas|Ferramentas-Utilizadas]]
5. **Uso de IA Generativa:** [[Uso de IA Generativa na Refatoracao e Testes|Uso-de-IA]]
6. **Gerenciamento de Erros e Excecoes:** [[Gerenciamento de Erros e Excecoes|Gerenciamento-de-Erros-e-Excecoes]]
7. **Pipeline CI/CD:** [[Pipeline CI/CD e Execucao Continua|Pipeline-CICD]]
8. **Teste de Esquemas (Contract Tests):** [[Testes de Esquema e Contrato com Ajv|Teste-de-Esquemas]]
9. **Load Tests:** [[Testes de Carga e Desempenho|Load-Tests]]
10. **Analise Estatica:** [[Analise Estatica com ESLint e Prettier|Analise-Estatica]]
11. **Opcional — Smoke Tests:** [[Smoke Tests|Smoke-Tests]]
12. **Opcional — E2E Tests:** [[Testes E2E (End-to-End)|E2E-Tests]]
13. **Opcional — Regression Tests:** [[Testes de Regressao e Execucao Paralela|Regression-Tests]]
