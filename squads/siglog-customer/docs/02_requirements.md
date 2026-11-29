# 02 — Requisitos Funcionais e Não-Funcionais (`siglog-customer`)

## Requisitos Funcionais (RF)
| ID | Requisito | User Story / Issue | Prioridade |
| --- | --- | --- | --- |
| RF-01 | <!-- Exemplo --> | # | Alta |

## Requisitos Não-Funcionais (RNF)
- **Desempenho:** Latência p95 < 300 ms para consultas principais (validar no K6).
- **Disponibilidade & Resiliência:** Idempotência no consumo de eventos RabbitMQ.
- **Segurança:** Autenticação/autorização e validação estrita de entrada (Pydantic).
- **Observabilidade:** Logs estruturados JSON, métricas Prometheus e traces OpenTelemetry.
- **Qualidade:** Cobertura mínima de testes ≥ 75% (`pytest --cov=src`).
