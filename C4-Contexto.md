# Arquitetura C4 — Nivel 1: Diagrama de Contexto (Visao UML de Contexto)

> **Subpagina 1 de 4** do topico *Arquitetura C4/UML*.

## Diagrama UML de Contexto e Fluxo de Interacao

```mermaid
flowchart TD
    QA["Ator: Engenheiro de QA / Dev (Joao, Enio, Kaio, Jonatas)"] --> FW["Sistema: Framework de Automacao ServeRest (Node.js + Jest + Supertest + Ajv + Winston)"]
    CI["Sistema Externo: GitHub Actions CI/CD"] --> FW
    FW --> API_CLOUD["Sistema Externo: ServeRest Cloud (https://serverest.dev)"]
    FW --> API_LOCAL["Sistema Externo: ServeRest Local v3.8.0 (http://localhost:3000)"]
    QA --> GENAI["Sistema Externo: IA Generativa (Gemini / Claude)"]
    FW --> ART["Artefatos: reports/, coverage/, logs/"]
```

## Principais Atores e Sistemas Externos

* **Equipe QAtapimbas (Joao, Enio, Kaio, Jonatas):** Mantem os servicos, cenarios de teste, esquemas, pipelines e revisoes por pares.
* **ServeRest API:** Expoem 16 operacoes distribuidas em 9 caminhos nos modulos de `login`, `usuarios`, `produtos` e `carrinhos`, alem da especificacao OpenAPI em `/swagger.json`.
* **GitHub Actions:** Executa jobs de qualidade/unitarios e regressao/relatorios, retendo o artefato `relatorios-e-cobertura` por 14 dias.
* **Ferramentas de IA Generativa:** Utilizadas com revisao humana e validacao contra a documentacao oficial e o codigo.

---
Voltar para: [[Inicio|Home]] | Proxima subpagina: [[C4 — Containers e Estrutura|C4-Containers]]
