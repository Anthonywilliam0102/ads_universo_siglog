# Squad 03 — `siglog-track` (Rastreamento de Cargas & Telemetria IoT)

Módulo integrante da plataforma **SIG-Log** (ADS 4º Período — Análise de Sistemas II / Universo).

## Informações do Módulo
- **Bounded Context:** Rastreamento de Cargas & Telemetria IoT
- **Persistência Oficial:** MongoDB ou PostgreSQL
- **Porta Padrão (Dev):** `8003`
- **Eventos Publicados:** `SensorTemperaturaAlerta`, `SinistroRegistrado`
- **Eventos Consumidos:** `CargaRecebidaNoCD`, `CargaExpedida`, `ViagemIniciada`, `MotoristaEscalado`
- **Stack:** Python 3.11, FastAPI, OpenAPI 3.0, RabbitMQ, Docker, pytest (≥ 75%), Flake8/Black, Trivy, OpenTelemetry + Prometheus + Jaeger + Grafana e K6.

## Estrutura do Módulo
- `docs/` — Documentação arquitetural e contratos (`01_product_vision.md` a `11_atam.md`)
- `src/` — Código-fonte em camadas (`domain/`, `application/`, `infrastructure/`, `api/`)
- `tests/` — Testes automatizados (`unit/`, `integration/`, `contract/`)
- `monitoring/` — Configurações Prometheus e dashboards Grafana

## Referências Corporativas
- [Catálogo de Eventos](../../corporate/event_catalog.md)
- [Context Map Corporativo](../../corporate/context_map.md)
- [Template de ADR](../../corporate/adr_template.md)
- [Guia de Contribuição](../../CONTRIBUTING.md)
