# 05 — Contrato de API REST / OpenAPI 3.0 (`siglog-customer`)

> Ao criar a especificação formal em `squads/siglog-customer/docs/openapi.yaml` (ou `.yml`), o workflow `ci-docs-and-contracts.yml` validará automaticamente a conformidade com **OpenAPI 3.0**.

## Endpoints Planejados
| Método | Rota | Descrição | Autenticação | Status Codes |
| --- | --- | --- | --- | --- |
| `GET` | `/health` | Healthcheck do serviço e dependências | Pública | `200`, `503` |
| `GET` | `/metrics` | Métricas Prometheus | Interna | `200` |

## Padrão de Erros (RFC 7807 / Problem Details)
<!-- Documente os códigos de erro e payloads padronizados da API. -->
