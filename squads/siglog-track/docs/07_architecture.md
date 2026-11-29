# 07 — Arquitetura do Módulo (`siglog-track`)

## Estilo Arquitetural (Clean / Hexagonal / DDD em Camadas)
- `src/domain/`: Entidades, Value Objects, Agregados, Regras puras e Interfaces de Repositório.
- `src/application/`: Casos de Uso (Use Cases), DTOs e Orquestração.
- `src/infrastructure/`: Persistência (MongoDB ou PostgreSQL), mensageria (RabbitMQ), clientes HTTP e OpenTelemetry.
- `src/api/`: Controllers/Routers FastAPI, schemas Pydantic e middlewares.

## ADRs do Módulo
Registre decisões arquiteturais usando [`corporate/adr_template.md`](../../../corporate/adr_template.md).
