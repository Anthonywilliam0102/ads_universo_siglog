# 10 — Testes de Carga e Performance — K6 (`siglog-customer`)

## Cenários de Teste (K6)
- **Smoke Test:** Validação funcional mínima sob carga baixa.
- **Load Test:** Carga nominal esperada em produção.
- **Stress / Spike Test:** Comportamento sob pico e recuperação.

## Metas de Desempenho (SLOs)
| Cenário | VUs | Duração | p95 Alvo | Taxa de Erro Máx. |
| --- | --- | --- | --- | --- |
| <!-- Endpoint crítico --> | 50 | 2m | < 300ms | < 1% |
