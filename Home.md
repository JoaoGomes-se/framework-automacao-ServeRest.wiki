# Framework de Automacao de Testes de API — ServeRest

> **Instituicao:** Jala University  
> **Disciplina:** Engenharia de Qualidade de Software 3 (Desenvolvimento de Software 4)  
> **Equipe:** **QAtapimbas**  
> **Aplicacao Alvo:** ServeRest API (`https://serverest.dev` e instancia local `v3.8.0` em `http://localhost:3000`)  
> **Repositorio Principal:** `https://github.com/JoaoGomes-se/framework-automacao-ServeRest`

## Integrantes do Grupo e Responsabilidades

| Integrante | Modulos / Frentes Principais |
| :--- | :--- |
| **Joao Victor Gomes de Araujo** | Carrinhos, Arquitetura e Linter, Organizacao por Tipo e Melhorias, Cobertura Manual e Esquemas com Ajv, Cargas e Jest/Supertest |
| **Enio Martins** | Produtos, Newman CLI, Configuracao/Ambiente, Refatoracao Pos-Singleton e Logger Winston, Status/Manutencao/Testes Unitarios/Execucoes Consecutivas, E2E/OpenAPI/Soft Assertions/Revisao Geral, Erro 429/Comparacao Local vs. Nuvem/Demo |
| **Kaio De Jesus Dias** | Login / Autenticacao, Supertest e Migracao, Refatoracao Inicial, Singleton RequestManager e TestContext, Fumaca/Regressao/Refatoracao/Monitoramento CI, Comparacao Cobertura e Ferramentas de Schema/Paralelismo, Proposta k6/Melhorias Recentes/Retrospectiva |
| **Jonatas Pereira da Silva** | Gerenciamento de Usuarios, Estrutura/Diagrama Singleton/LogReport/GenAI/Docs, Relatorios/Cobertura/Prompts IA/Estrutura CI, Cobertura via IA/Bail/Paralelismo/Relatorios, Demo Final/Defeitos/Conclusao/Referencias |

## Diagrama UML de Fluxo — Arquitetura e Evolucao Tecnica do Framework

```mermaid
flowchart LR
    E1["Planejamento e Testes Exploratorios"] --> E2["Colecao Postman e Encadeamento"]
    E2 --> E3["Newman CLI e Base Jest/Supertest"]
    E3 --> E4["4 Camadas, Singleton, Contexto e Winston"]
    E4 --> E5["Fumaca/Regressao, Cobertura 99,2% e CI"]
    E5 --> E6["Cobertura IA, Ajv, OpenAPI, E2E e Paralelo"]
    E6 --> E7["Carga Postman/Local, Erro 429, k6 e Demo"]
```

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
