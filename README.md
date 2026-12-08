# 🍔 AluraFood — Microsserviços com Spring Cloud

Projeto de estudo de uma plataforma de delivery construída com **arquitetura de microsserviços** em Java e Spring. Ele mostra, na prática, comunicação síncrona e assíncrona entre serviços, service discovery, API Gateway, circuit breaker e mensageria com RabbitMQ.

## 📐 Arquitetura

```
                        ┌───────────────────────┐
     Cliente  ────────▶ │   Gateway  (:8082)    │
                        └──────────┬────────────┘
                                   │ roteia via Eureka
                ┌──────────────────┼──────────────────┐
                ▼                                     ▼
     ┌─────────────────────┐   OpenFeign +   ┌─────────────────────┐
     │ pagamentos-ms :8083 │ ──────────────▶ │  pedidos-ms  :8084  │
     │       (MySQL)       │ Circuit Breaker │       (MySQL)       │
     └──────────┬──────────┘                 └──────────▲──────────┘
                │ publica                               │ consome
                ▼                                       │
     ┌─────────────────────────────────────────────────────────────┐
     │ RabbitMQ — exchange fanout "pagamentos.ex"                  │
     │   ├─ fila pagamentos.detalhes-pedido     → pedidos-ms       │
     │   └─ fila pagamentos.detalhes-avaliacao  → avaliacao :8086  │
     │        └─ DLX "pagamentos.dlx" → pagamentos.detalhes-avaliacao-dlq
     └─────────────────────────────────────────────────────────────┘

     Todos os serviços (menos avaliacao) se registram no Eureka Server (:8081)
```

## 🧩 Serviços

| Módulo       | Porta | Descrição |
|--------------|-------|-----------|
| `server`     | 8081  | **Eureka Server** — registro e descoberta de serviços. |
| `gateway`    | 8082  | **Spring Cloud Gateway** — ponto de entrada único; roteia as requisições pelos nomes registrados no Eureka. |
| `pagamentos` | 8083  | CRUD de pagamentos, confirmação de pagamento e publicação de eventos no RabbitMQ. Chama `pedidos-ms` via OpenFeign com **Resilience4j Circuit Breaker**. |
| `pedidos`    | 8084  | Gerenciamento de pedidos e seus itens; consome eventos de pagamento. |
| `avaliacao`  | 8086  | Consome eventos de pagamento para gerar registros de avaliação, com **retry** e **Dead Letter Queue**. |

## 🛠️ Tecnologias

- Java 17
- Spring Boot 2.6 / 2.7
- Spring Cloud 2021.0.x (Netflix Eureka, Gateway, OpenFeign)
- Resilience4j (Circuit Breaker)
- Spring AMQP + RabbitMQ
- Spring Data JPA + MySQL
- Flyway (migrations)
- ModelMapper, Lombok, Bean Validation
- Maven

## ✅ Pré-requisitos

- **JDK 17+**
- **MySQL** rodando em `localhost:3306` (usuário `root` / senha `root`)
- **RabbitMQ** rodando em `localhost:5672` (usuário `guest` / senha `guest`)

Os bancos `alurafood-pedidos` e `alurafood-pagamento` são criados automaticamente (`createDatabaseIfNotExist=true`) e as tabelas pelo Flyway.

Subindo MySQL e RabbitMQ rapidamente com Docker:

```bash
docker run -d --name mysql -p 3306:3306 -e MYSQL_ROOT_PASSWORD=root mysql:8

docker run -d --name rabbitmq -p 5672:5672 -p 15672:15672 rabbitmq:3-management
```

O painel do RabbitMQ fica em http://localhost:15672 (`guest` / `guest`).

## ▶️ Como executar

Suba os serviços **nesta ordem**, cada um em um terminal:

```bash
# 1. Service Discovery
cd server && ./mvnw spring-boot:run

# 2. API Gateway
cd gateway && ./mvnw spring-boot:run

# 3. Pedidos
cd pedidos && ./mvnw spring-boot:run

# 4. Pagamentos
cd pagamentos && ./mvnw spring-boot:run

# 5. Avaliação
cd avaliacao && mvn spring-boot:run
```

> No Windows, use `mvnw.cmd` no lugar de `./mvnw`. O módulo `avaliacao` não tem Maven Wrapper, então precisa do Maven instalado (ou rode pela IDE).

Painel do Eureka: http://localhost:8081

## 🔌 Endpoints

As requisições podem ser feitas pelo gateway usando o nome do serviço no caminho:

```
http://localhost:8082/pedidos-ms/...
http://localhost:8082/pagamentos-ms/...
```

### Pedidos (`/pedidos`)

| Método | Rota                   | Descrição |
|--------|------------------------|-----------|
| GET    | `/pedidos`             | Lista todos os pedidos |
| GET    | `/pedidos/{id}`        | Detalha um pedido |
| POST   | `/pedidos`             | Cria um pedido |
| PUT    | `/pedidos/{id}/status` | Atualiza o status do pedido |
| PUT    | `/pedidos/{id}/pago`   | Marca o pedido como pago |
| GET    | `/pedidos/porta`       | Mostra a porta da instância que respondeu (útil para testar balanceamento de carga) |

Exemplo — criar pedido:

```json
POST /pedidos-ms/pedidos
{
  "itens": [
    { "quantidade": 2, "descricao": "Pizza de calabresa" }
  ]
}
```

Status possíveis: `REALIZADO`, `CANCELADO`, `PAGO`, `NAO_AUTORIZADO`, `CONFIRMADO`, `PRONTO`, `SAIU_PARA_ENTREGA`, `ENTREGUE`.

### Pagamentos (`/pagamentos`)

| Método | Rota                          | Descrição |
|--------|-------------------------------|-----------|
| GET    | `/pagamentos`                 | Lista paginada (10 por página) |
| GET    | `/pagamentos/{id}`            | Detalha um pagamento |
| POST   | `/pagamentos`                 | Cria um pagamento e publica o evento no RabbitMQ |
| PUT    | `/pagamentos/{id}`            | Atualiza um pagamento |
| DELETE | `/pagamentos/{id}`            | Remove um pagamento |
| PATCH  | `/pagamentos/{id}/confirmar`  | Confirma o pagamento e avisa o serviço de pedidos |

Exemplo — criar pagamento:

```json
POST /pagamentos-ms/pagamentos
{
  "valor": 59.90,
  "nome": "Maria Silva",
  "numero": "1234123412341234",
  "expiracao": "12/30",
  "codigo": "123",
  "formaDePagamentoId": 1,
  "pedidoId": 1
}
```

Status possíveis: `CRIADO`, `CONFIRMADO`, `CONFIRMADO_SEM_INTEGRACAO`, `CANCELADO`.

## 🛡️ Resiliência

### Circuit Breaker
Ao confirmar um pagamento, `pagamentos-ms` chama `pedidos-ms` via OpenFeign. Se o serviço de pedidos estiver fora do ar, o circuit breaker `atualizaPedido` aciona o fallback e o pagamento fica com status **`CONFIRMADO_SEM_INTEGRACAO`**, para ser conciliado depois.

Configuração: janela de 3 chamadas, mínimo de 2 chamadas e 50 s em estado aberto.

### Retry e Dead Letter Queue
O serviço `avaliacao` tenta processar cada mensagem até **5 vezes**, com backoff exponencial (começa em 5 s, multiplica por 2, máximo de 300 s). Se todas as tentativas falharem, a mensagem vai para a fila **`pagamentos.detalhes-avaliacao-dlq`** pela exchange `pagamentos.dlx`.

> 💡 Para testar: crie um pagamento com `"numero": "0000"`. O listener lança uma exceção de propósito e a mensagem acaba na DLQ.

## 📁 Estrutura

```
alurafood/
├── server/       # Eureka Server
├── gateway/      # API Gateway
├── pedidos/      # Microsserviço de pedidos
├── pagamentos/   # Microsserviço de pagamentos
└── avaliacao/    # Consumidor de eventos para avaliações
```

## 📚 Créditos

Projeto desenvolvido durante os cursos de microsserviços da [Alura](https://www.alura.com.br).
