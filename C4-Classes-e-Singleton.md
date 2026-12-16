# Arquitetura C4 — Nivel 3 (Componentes/Classes) e Diagrama Singleton do RequestManager

> **Subpagina 3 de 4** do topico *Arquitetura C4/UML*.

## Diagrama de Classes UML — Nucleo, Servicos e Helpers

``mermaid
classDiagram
    class RequestManager {
        -static #instance : RequestManager | null
        +baseUrl : string
        +timeoutMs : number
        +authToken : string | null
        +defaultHeaders : Object
        -constructor()
        +static getInstance() RequestManager
        +static resetInstance() void
        +setAuthToken(token : string) void
        +getAuthToken() string | null
        +clearAuthToken() void
        -#applyHeaders(req, method, endpoint) SuperTestRequest
        +get(endpoint : string) SuperTestRequest
        +post(endpoint : string) SuperTestRequest
        +put(endpoint : string) SuperTestRequest
        +delete(endpoint : string) SuperTestRequest
    }

    class TestContext {
        -static #store : Map
        +static set(key : string, value : any) void
        +static get(key : string) any
        +static has(key : string) boolean
        +static delete(key : string) boolean
        +static clear() void
        +static all() Object
    }

    class LoggerWinston {
        +log(info : Object) void
        +info(msg : string, meta : Object) void
        +warn(msg : string, meta : Object) void
        +error(msg : string, meta : Object) void
        +debug(msg : string, meta : Object) void
    }

    class AuthService {
        -requestManager : RequestManager
        +login(credenciais : Object) Request
    }

    class UserService {
        -requestManager : RequestManager
        +cadastrar(payload : Object) Request
        +listar(params : Object) Request
        +buscarPorId(id : string) Request
        +editar(id : string, payload : Object) Request
        +excluir(id : string) Request
    }

    class ProductService {
        -requestManager : RequestManager
        +cadastrar(payload : Object, token : string) Request
        +listar(params : Object) Request
        +buscarPorId(id : string) Request
        +editar(id : string, payload : Object, token : string) Request
        +excluir(id : string, token : string) Request
    }

    class CartService {
        -requestManager : RequestManager
        +cadastrar(payload : Object, token : string) Request
        +listar(params : Object) Request
        +buscarPorId(id : string) Request
        +concluirCompra(token : string) Request
        +cancelarCompra(token : string) Request
    }

    AuthService --> RequestManager : getInstance()
    UserService --> RequestManager : getInstance()
    ProductService --> RequestManager : getInstance()
    CartService --> RequestManager : getInstance()
    RequestManager --> LoggerWinston : registra HTTP / 429 / lentidao
``

## Diagrama Especifico do Padrao Singleton — `RequestManager`

``mermaid
flowchart TD
    Start(["Chamada a RequestManager.getInstance()"]) --> Check{"RequestManager.#instance<br/>esta nulo?"}
    Check -->|"Sim"| Create["Executa new RequestManager()<br/>(valida que #instance ainda e nulo)"]
    Create --> Init["Configura baseUrl, timeoutMs,<br/>authToken = null e defaultHeaders JSON"]
    Init --> Save["Armazena em RequestManager.#instance"]
    Save --> ReturnInst["Retorna RequestManager.#instance"]
    Check -->|"Nao"| ReturnInst

    DirectNew(["Chamada externa: new RequestManager()"]) --> HasInst{"Ja existe<br/>#instance?"}
    HasInst -->|"Sim"| ThrowErr["Lanca Error:<br/>Instancia ja existente. Utilize RequestManager.getInstance()"]
    HasInst -->|"Nao"| Create

    Reset(["RequestManager.resetInstance()<br/>(usado em testes unitarios)"]) --> ClearRef["RequestManager.#instance = null"]
``

## Diagrama de Sequencia — Chamada Autenticada via Servico e Singleton

``mermaid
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
    RM-->>Svc: instancia unica #instance
    Svc->>RM: post("/produtos").send(payload)
    RM->>RM: #applyHeaders(req, "POST", "/produtos")
    RM->>API: HTTP POST /produtos (Headers + Timeout)
    API-->>RM: Resposta HTTP (ex.: 201 Created / 401 / 403 / 429)
    RM->>Log: grava linha estruturada (mascarando token)
    RM-->>Svc: resposta Supertest
    Svc-->>Test: retorna resposta para assercoes expect()
    Test->>Ctx: set("produtoId", res.body._id)
``

---
Anterior: [[C4 — Containers e Estrutura|C4-Containers]] | Proxima: [[C4 — Quatro Camadas e ADRs|C4-Camadas-e-ADRs]]
