# 🎫 Concert Reservation Microservices

Sistema distribuído de reservas de ingressos para shows, com controle de concorrência e comunicação assíncrona entre microserviços.

## 🎯 Problema Resolvido

**Cenário:** Venda de ingressos para shows com alta demanda (ex: abertura de vendas de artistas populares).

**Desafio técnico:** Evitar venda dupla - garantir que o sistema nunca venda mais ingressos do que existem, mesmo com milhares de requisições simultâneas.

**Resultado:** Sistema testado com **1500 requisições simultâneas** disputando **1000 ingressos** - nenhuma venda duplicada.

## 🏗️ Arquitetura

```
┌─────────────────┐                              ┌─────────────────┐
│   MS-RESERVAS   │                              │   MS-PAYMENT    │
│                 │                              │                 │
│  ┌───────────┐  │                              │  ┌───────────┐  │
│  │ Controller│  │                              │  │ Consumer  │  │
│  └─────┬─────┘  │                              │  └─────┬─────┘  │
│        ▼        │                              │        ▼        │
│  ┌───────────┐  │    PaymentRequestedEvent     │  ┌───────────┐  │
│  │  Service  │──┼──────────────────────────────┼─►│  Service  │  │
│  │   🔒      │  │         RabbitMQ             │  │           │  │
│  └─────┬─────┘  │      payment.queue           │  └─────┬─────┘  │
│        │        │                              │        │        │
│  ┌─────▼─────┐  │    PaymentResponseEvent      │  ┌─────▼─────┐  │
│  │ Consumer  │◄─┼──────────────────────────────┼──│ Producer  │  │
│  └─────┬─────┘  │         RabbitMQ             │  └───────────┘  │
│        │        │   payment.response.queue     │        │        │
│        ▼        │                              │        ▼        │
│  ┌───────────┐  │                              │  ┌───────────┐  │
│  │PostgreSQL │  │                              │  │PostgreSQL │  │
│  └───────────┘  │                              │  └───────────┘  │
└─────────────────┘                              └─────────────────┘
```

## 🛠️ Tecnologias

| Tecnologia | Uso |
|------------|-----|
| Java 17 | Linguagem principal |
| Spring Boot 3.5 | Framework |
| PostgreSQL | Persistência com ACID |
| RabbitMQ | Mensageria assíncrona |
| JPA/Hibernate | ORM com Pessimistic Locking |
| Docker | Containerização |

## ⚡ Decisões Técnicas

### Controle de Concorrência: Pessimistic Locking

```java
@Lock(LockModeType.PESSIMISTIC_WRITE)
@Query("SELECT e FROM Event e WHERE e.id = :eventId")
Optional<Event> findByIdWithLock(@Param("eventId") Long eventId);
```

**Por que não usar:**
- `synchronized` do Java? → Não funciona com múltiplas instâncias do serviço
- Optimistic Locking? → Alta taxa de retry em cenários de contenção extrema
- Fila de processamento? → Adiciona latência desnecessária

**Por que Pessimistic Locking?**
- Garante consistência em ambiente distribuído
- Lock é feito no banco de dados (PostgreSQL)
- Funciona mesmo com N instâncias do microsserviço atrás de load balancer

### Comunicação: RabbitMQ (Padrão Request-Reply)

```
MS-Reservas                         MS-Payment
     │                                   │
     │── PaymentRequestedEvent ────────► │
     │                                   │ (processa pagamento)
     │◄── PaymentResponseEvent ──────────│
     │                                   │
     │ (atualiza status da reserva)      │
```

**Por que não HTTP direto?**
- Desacoplamento entre serviços
- Resiliência a falhas temporárias
- MS-Reservas não precisa esperar o pagamento finalizar

## 🚀 Como Executar

### Pré-requisitos
- Docker e Docker Compose
- Java 17
- Maven

### Subir toda a infraestrutura

```bash
# Clone este repositório
git clone https://github.com/hubpedro/concert-reservation-microservices.git
cd concert-reservation-microservices

# Subir infraestrutura (PostgreSQL + RabbitMQ)
docker-compose up -d

# Em um terminal - subir MS-Reservas
cd ms-reservas
mvn spring-boot:run

# Em outro terminal - subir MS-Payment
cd ms-payment
mvn spring-boot:run
```

### Testar uma reserva

```bash
curl -X POST http://localhost:8080/reservations \
  -H "Content-Type: application/json" \
  -d '{
    "eventId": 1,
    "userEmail": "usuario@teste.com"
  }'
```

### Acessar RabbitMQ Management
- URL: http://localhost:15672
- Usuário: admin
- Senha: admin

## 📊 Teste de Carga

Simulação de cenário real de alta demanda:

| Métrica | Valor |
|---------|-------|
| Requisições simultâneas | 1500 |
| Ingressos disponíveis | 1000 |
| Overselling | **0** |
| Reservas confirmadas | 1000 |
| Reservas rejeitadas | 500 |

## 📁 Estrutura dos Repositórios

- **[ms-reservas](https://github.com/hubpedro/msreservas)** - Microsserviço de reservas
- **[ms-payment](https://github.com/hubpedro/mspayment)** - Microsserviço de pagamentos

## 📝 Aprendizados

Este projeto foi construído para demonstrar conhecimento em:

- Controle de concorrência em sistemas distribuídos
- Transações ACID e integridade de dados
- Comunicação assíncrona entre microserviços
- Padrão Request-Reply com mensageria
- Separação de responsabilidades entre domínios

## 👤 Autor

**Pedro** - [GitHub](https://github.com/hubpedro)

---

*Projeto desenvolvido como estudo aprofundado de arquitetura de microserviços e sistemas distribuídos.*