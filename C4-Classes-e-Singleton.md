# Arquitetura C4 — Nivel 3 (Classes UML) e Padrao Singleton do RequestManager

> **Subpagina 3 de 4** do topico *Arquitetura C4/UML*.

## Diagrama de Classes UML — Nucleo, Servicos e Helpers

```mermaid
classDiagram
    class RequestManager {
        -static #instance
        +string baseUrl
        +number timeoutMs
        +string authToken
        -constructor()
        +static getInstance() RequestManager
        +static resetInstance() void
        +setAuthToken(token) void
        +getAuthToken() string
        +clearAuthToken() void
        +get(endpoint) Request
        +post(endpoint) Request
        +put(endpoint) Request
        +delete(endpoint) Request
    }

    class TestContext {
        -static #store
        +static set(key, value) void
        +static get(key) any
        +static has(key) boolean
        +static delete(key) boolean
        +static clear() void
        +static all() Object
    }

    class LoggerWinston {
        +info(msg, meta) void
        +warn(msg, meta) void
        +error(msg, meta) void
        +debug(msg, meta) void
    }

    class AuthService {
        +login(credenciais) Request
    }

    class UserService {
        +cadastrar(payload) Request
        +listar(params) Request
        +buscarPorId(id) Request
        +editar(id, payload) Request
        +excluir(id) Request
    }

    class ProductService {
        +cadastrar(payload, token) Request
        +listar(params) Request
        +buscarPorId(id) Request
        +editar(id, payload, token) Request
        +excluir(id, token) Request
    }

    class CartService {
        +cadastrar(payload, token) Request
        +listar(params) Request
        +buscarPorId(id) Request
        +concluirCompra(token) Request
        +cancelarCompra(token) Request
    }

    AuthService --> RequestManager
    UserService --> RequestManager
    ProductService --> RequestManager
    CartService --> RequestManager
    RequestManager --> LoggerWinston
```

## Diagrama UML de Atividades — Padrao Singleton no `RequestManager`

```mermaid
flowchart TD
    Start["RequestManager.getInstance()"] --> Check{"#instance existe?"}
    Check -- "Sim" --> ReturnInst["Retorna #instance"]
    Check -- "Nao" --> Create["Cria instancia unica, configura baseUrl, timeoutMs e headers, salva em #instance"]
    Create --> ReturnInst

    NewCall["new RequestManager()"] --> HasInst{"#instance ja existe?"}
    HasInst -- "Sim" --> ThrowErr["Lanca Error de instancia duplicada"]
    HasInst -- "Nao" --> Create

    Reset["RequestManager.resetInstance()"] --> Clear["#instance = null (isolamento em testes unitarios)"]
```

## Diagrama UML de Sequencia — Chamada Autenticada via Servico e Singleton

```mermaid
sequenceDiagram
    autonumber
    participant Test as Suite de Teste (Jest)
    participant Ctx as TestContext
    participant Svc as ProductService / AuthService
    participant RM as RequestManager (Singleton)
    participant Log as Logger (Winston)
    participant API as ServeRest API

    Test->>Svc: login(credenciais) / cadastrar(payload, token)
    Svc->>RM: getInstance()
    RM-->>Svc: instancia unica
    Svc->>RM: post("/produtos").send(payload)
    RM->>API: HTTP POST /produtos (Headers + Timeout)
    API-->>RM: Resposta HTTP (201 / 401 / 403 / 429)
    RM->>Log: registra evento (mascarando token)
    RM-->>Svc: resposta Supertest
    Svc-->>Test: retorna resposta para expect()
    Test->>Ctx: set("produtoId", res.body._id)
```

---
Anterior: [[C4 — Containers e Estrutura|C4-Containers]] | Proxima: [[C4 — Quatro Camadas e ADRs|C4-Camadas-e-ADRs]]
