# Squad 02 — `siglog-fleet` (Gestão de Frota, Modais & Roteirização)

Módulo integrante da plataforma **SIG-Log** (ADS 4º Período — Análise de Sistemas II / Universo).

## Informações do Módulo
- **Bounded Context:** Gestão de Frota, Modais & Roteirização
- **Persistência Oficial:** PostgreSQL
- **Porta Padrão (Dev):** `8002`
- **Eventos Publicados:** `RotaOtimizada`, `ViagemIniciada`
- **Eventos Consumidos:** `CargaExpedida`, `MotoristaEscalado`, `SensorTemperaturaAlerta`, `CTeEmitido`, `SinistroRegistrado`, `EntregaAvaliada`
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
