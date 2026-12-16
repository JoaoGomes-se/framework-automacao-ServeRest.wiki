# Arquitetura C4 — Nivel 1: Diagrama de Contexto

> **Subpagina 1 de 4** do topico *Arquitetura C4/UML*.

## Visao de Contexto do Sistema

O framework de automacao da equipe **QAtapimbas** atua como cliente automatizado de testes (QA / CI/CD) contra a API REST **ServeRest** (`https://serverest.dev` em nuvem ou `http://localhost:3000` localmente), utilizando **IA Generativa** para apoio na criacao de dados de borda, testes unitarios e analises, e enviando resultados/artefatos para o **GitHub Actions** e sistemas de rastreamento.

``mermaid
C4Context
    title Diagrama de Contexto (C4 Nivel 1) — Framework de Automacao ServeRest

    Person(qa_eng, "Engenheiro de QA / Desenvolvedor", "Escreve, refatora, executa testes e analisa relatorios/logs (Joao, Enio, Kaio, Jonatas)")
    System(fw_testes, "Framework de Automacao ServeRest", "Node.js + Jest + Supertest + Ajv + Winston para validacao funcional, contrato, integracao e E2E")

    System_Ext(serverest_api, "API ServeRest", "API REST de e-commerce simulado (/login, /usuarios, /produtos, /carrinhos) e OpenAPI /swagger.json")
    System_Ext(ci_cd, "GitHub Actions CI/CD", "Executa pipelines em push, PR, manual e cron diario, publicando artifacts e summaries")
    System_Ext(genai, "IA Generativa (Gemini / Claude)", "Apoio na geracao de massas de borda, testes unitarios, comparativos e analise de cobertura")

    Rel(qa_eng, fw_testes, "Executa comandos npm e inspeciona logs/relatorios")
    Rel(fw_testes, serverest_api, "Envia requisicoes HTTPS/HTTP e consulta /swagger.json")
    Rel(ci_cd, fw_testes, "Orquestra execucoes automatizadas e coleta junit.xml, HTML e coverage")
    Rel(qa_eng, genai, "Consulta para apoio em dados, testes unitarios e analises tecnicas")
``

## Fluxograma de Interacao em Alto Nivel

``mermaid
flowchart TD
    A["QA / Desenvolvedor ou GitHub Actions"] --> B["Framework ServeRest (Jest + Supertest)"]
    B --> C{"Ambiente Alvo"}
    C -->|"Nuvem (padrao)"| D["https://serverest.dev"]
    C -->|"Local (carga/testes dedicados)"| E["http://localhost:3000 (ServeRest v3.8.0)"]
    B --> F["Artefatos: reports/, coverage/, logs/"]
``

## Principais Atores e Sistemas Externos

* **Equipe QAtapimbas (Joao, Enio, Kaio, Jonatas):** Mantem os servicos, cenarios de teste, esquemas, pipelines e revisoes por pares.
* **ServeRest API:** Expoem 16 operacoes distribuidas em 9 caminhos nos modulos de `login`, `usuarios`, `produtos` e `carrinhos`, alem da especificacao OpenAPI em `/swagger.json`.
* **GitHub Actions:** Executa jobs de qualidade/unitarios e regressao/relatorios, retendo o artefato `relatorios-e-cobertura` por 14 dias.
* **Ferramentas de IA Generativa:** Utilizadas com revisao humana e validacao contra a documentacao oficial e o codigo.

---
Voltar para: [[Inicio|Home]] | Proxima subpagina: [[C4 — Containers e Estrutura|C4-Containers]]
