# Raízes do Nordeste — API REST

API REST para gerenciamento de pedidos multicanal da rede de lanchonetes **Raízes do Nordeste**.

---

## Pré-requisitos

- Python 3.12
- pip

---

## Instalação e execução

```bash
# Clone ou descompacte o projeto
cd raizes_nordeste

# Instale as dependências
pip install -r requirements.txt

# Suba o servidor
uvicorn app.main:app --reload
```

A API estará disponível em: **http://127.0.0.1:8000**

Swagger UI: **http://127.0.0.1:8000/docs#/**

---

## Autenticação

1. Crie um usuário com `POST /usuarios`
2. Faça login com `POST /auth/login` → copie o `accessToken`
3. No Swagger, clique em **Authorize** e cole: `Bearer <token>`

---

## Fluxo principal

```
POST /usuarios                → cria usuário (público)
POST /auth/login              → obtém JWT (público)
POST /unidades                → cadastra unidade       🔒 GERENTE | ADMIN_MATRIZ
POST /produtos                → cadastra produto       🔒 GERENTE | ADMIN_MATRIZ
POST /estoque                 → adiciona estoque       🔒 GERENTE | ADMIN_MATRIZ
POST /pedidos                 → cria pedido            🔒 qualquer usuário autenticado
POST /pagamentos/processar    → aprova pagamento       🔒 qualquer usuário autenticado
GET  /fidelidade/saldo        → saldo de pontos        🔒 autenticado + consentimento LGPD
```

---

## Canais de pedido válidos

`APP` · `TOTEM` · `BALCAO` · `PICKUP` · `WEB`

---

## Status do pedido

`AGUARDANDO_PAGAMENTO` → `RECEBIDO` → `EM_PREPARACAO` → `PRONTO` → `ENTREGUE`
(também pode ser `CANCELADO`)

---

## Roles disponíveis

| Role          | Permissões                                              |
|---------------|---------------------------------------------------------|
| `CLIENTE`     | Criar e ver apenas os próprios pedidos, pagar, fidelidade |
| `ATENDENTE`   | Ver todos os pedidos                                    |
| `COZINHA`     | Ver todos os pedidos                                    |
| `GERENTE`     | Todas as anteriores + gerenciar unidades, produtos e estoque |
| `ADMIN_MATRIZ`| Acesso total                                            |

---

## Padrão de erro

Todas as exceções retornam:

```json
{
  "timestamp": "2026-01-01T12:00:00Z",
  "status": 400,
  "error": "Bad Request",
  "message": "Descrição do erro",
  "path": "/rota"
}
```

---

## Estrutura do projeto

```
app/
├── __init__.py   — pacote
├── main.py       — FastAPI app + endpoints (sem lógica de negócio)
├── database.py   — engine SQLite + SessionLocal + Base
├── models.py     — modelos ORM (Usuario, Unidade, Produto, Estoque, Pedido…)
├── schemas.py    — schemas Pydantic (request/response)
├── services.py   — regras de negócio (validar_canal, calcular_total, criar_pedido…)
└── auth.py       — JWT, bcrypt, Depends(get_current_user)
```

---

## Variáveis de ambiente (opcionais)

| Variável                      | Padrão                                   |
|-------------------------------|------------------------------------------|
| `SECRET_KEY`                  | `raizes-nordeste-super-secret-key-2026…` |
| `ACCESS_TOKEN_EXPIRE_MINUTES` | `60`                                     |

---

## LGPD

O endpoint `GET /fidelidade/saldo` retorna `403 Forbidden` se o usuário não
concedeu consentimento explícito (`consentimento_lgpd: false`).

Ações sensíveis (criação de pedido, pagamento) geram registros imutáveis
na tabela `logs_auditoria` dentro da mesma transação.
