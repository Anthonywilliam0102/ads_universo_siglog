# 09 — Observabilidade (`siglog-customer`)

## Três Pilares
1. **Logs Estruturados:** Formato JSON com `timestamp`, `level`, `service=siglog-customer`, `trace_id` e `correlation_id`.
2. **Métricas (Prometheus):** Endpoint `/metrics` e artefatos em `monitoring/prometheus/` (RED: Rate, Errors, Duration).
3. **Traces Distribuídos (OpenTelemetry + Jaeger):** Propagação de contexto W3C TraceContext em chamadas HTTP e mensagens RabbitMQ.

## Dashboards (Grafana)
Armazene painéis exportados em JSON dentro de `monitoring/grafana/`.
