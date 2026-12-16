# Gerenciamento de Erros e Excecoes

## No Framework
* **Singleton `RequestManager`:** Bloqueia nova instancia direta quando ja existe instancia ativa (`new Error(...)`) e oferece `resetInstance()` para testes unitarios.
* **Isolamento e dados unicos:** `TestContext.clear()`, geradores de e-mail/produto unicos e limpeza nos hooks evitam colisoes no banco compartilhado.
* **Timeouts e logger:** `REQUEST_TIMEOUT` padrao de `15000 ms`, mascaramento de tokens Bearer no **Winston** e alertas para **HTTP `429`** e respostas acima de `SLOW_REQUEST_THRESHOLD_MS` (`2000 ms`).

## Na API ServeRest
| Status | Cenarios Validados |
| :---: | :--- |
| **400** | Campos vazios, duplicidade de e-mail/produto, valores negativos/invalidos, ID inexistente, segundo carrinho ativo, exclusao bloqueada por carrinho ativo |
| **401** | Credenciais invalidas e ausencia/invalidade de token Bearer em rotas protegidas |
| **403** | Usuario autenticado sem perfil de administrador tentando operar sobre produtos |
| **429** | Excesso de taxa de requisicoes na instancia publica (`~10 req/s` efetivos sob concorrencia) |

---
Voltar para: [[Inicio|Home]]
