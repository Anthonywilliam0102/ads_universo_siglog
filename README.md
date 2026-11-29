# Plataforma SIG-Log — ADS 4º Período (Análise de Sistemas II)

Repositório oficial do projeto integrado **SIG-Log** da disciplina **Análise de Sistemas II** (4º Período do curso de Análise e Desenvolvimento de Sistemas — Universo).

O repositório centraliza a **arquitetura corporativa**, os **contratos de integração** e os **6 Bounded Contexts (microsserviços)** desenvolvidos pelas squads da turma.

---

## Stack Oficial
- **Linguagem & API:** Python 3.11, FastAPI, OpenAPI 3.0
- **Mensageria & Dados:** RabbitMQ, PostgreSQL e MongoDB
- **Qualidade & Segurança:** pytest (cobertura ≥ 75%), Flake8, Black, Trivy
- **Empacotamento & CI/CD:** Docker, Docker Compose, GitHub Actions, GHCR
- **Observabilidade & Performance:** OpenTelemetry, Prometheus, Jaeger, Grafana e K6

---

## As 6 Squads (Bounded Contexts)

| Squad | Módulo | Domínio / Responsabilidade | Persistência | Documentação |
| --- | --- | --- | --- | --- |
| **Squad 01** | `siglog-wms` | WMS & Gestão de Estoque/CD | PostgreSQL | [squads/siglog-wms](squads/siglog-wms/README.md) |
| **Squad 02** | `siglog-fleet` | Gestão de Frota, Modais & Roteirização | PostgreSQL | [squads/siglog-fleet](squads/siglog-fleet/README.md) |
| **Squad 03** | `siglog-track` | Rastreamento de Cargas & Telemetria IoT | MongoDB ou PostgreSQL | [squads/siglog-track](squads/siglog-track/README.md) |
| **Squad 04** | `siglog-finance` | Gestão Financeira & Faturamento Logístico | PostgreSQL | [squads/siglog-finance](squads/siglog-finance/README.md) |
| **Squad 05** | `siglog-people` | RH, Jornada & Escalonamento | PostgreSQL | [squads/siglog-people](squads/siglog-people/README.md) |
| **Squad 06** | `siglog-customer` | CRM, SAC & Portal do Cliente | PostgreSQL | [squads/siglog-customer](squads/siglog-customer/README.md) |

---

## Camada Corporativa (`corporate/`)
- [Catálogo Oficial de Eventos (`event_catalog.md`)](corporate/event_catalog.md) — Os 10 eventos corporativos e o contrato mínimo JSON obrigatório.
- [Context Map Corporativo (`context_map.md`)](corporate/context_map.md) — Mapa estratégico DDD de integração entre os 6 Bounded Contexts.
- [Template de ADR (`adr_template.md`)](corporate/adr_template.md) — Padrão oficial para registro de Decisões Arquiteturais.

---

## Como Contribuir (GitFlow + Esteira Automática)
Leia obrigatoriamente o [Guia de Contribuição (`CONTRIBUTING.md`)](CONTRIBUTING.md) antes de abrir qualquer Pull Request.

### Fluxo de Branches (GitFlow)
- `main`: Branch de produção/entregas consolidadas (aceita apenas PRs de `develop`, `release/*` ou `hotfix/*`).
- `develop`: Branch de integração contínua das squads (aceita PRs de `feature/*`, `bugfix/*`, `docs/*` ou `hotfix/*`).

### Esteiras Automatizadas (GitHub Actions)
1. **Governança de PRs ([`pr-governance.yml`](.github/workflows/pr-governance.yml)):** Valida política GitFlow, Conventional Commits, preenchimento da descrição e aplica labels automáticas.
2. **Docs & Contratos ([`ci-docs-and-contracts.yml`](.github/workflows/ci-docs-and-contracts.yml)):** Valida sintaxe YAML/JSON, especificações OpenAPI 3.0 e o envelope mínimo dos eventos corporativos.
3. **Código & Containers ([`ci-code-and-containers.yml`](.github/workflows/ci-code-and-containers.yml)):** *Path-aware* — executa `flake8`, `black`, `pytest` (≥ 75%), build Docker (usuário não-root, aviso > 150 MB), scan Trivy (`CRITICAL`) e publicação no GHCR apenas para as squads alteradas que já possuam código (`requirements.txt` ou `Dockerfile`). PRs exclusivos de documentação não falham por ausência de código.
