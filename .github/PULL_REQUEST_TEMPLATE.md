## Squad Responsável
<!-- Marque com [x] a squad (ou camada) responsável por este Pull Request -->
- [ ] Squad 01 — `siglog-wms` (WMS & Estoque/CD)
- [ ] Squad 02 — `siglog-fleet` (Frota, Modais & Roteirização)
- [ ] Squad 03 — `siglog-track` (Rastreamento & Telemetria IoT)
- [ ] Squad 04 — `siglog-finance` (Financeiro & Faturamento)
- [ ] Squad 05 — `siglog-people` (RH, Jornada & Escalonamento)
- [ ] Squad 06 — `siglog-customer` (CRM, SAC & Portal do Cliente)
- [ ] Camada Corporativa / Governança (`corporate/` ou `.github/`)

## Marco / Encontro
<!-- Ex.: Marco 1 — Modelagem DDD & Contratos | Marco 2 — Implementação & CI/CD | Encontro 05 -->
- **Marco / Encontro:** 

## Descrição do Problema
<!-- Explique o contexto, a necessidade ou o bug tratado neste PR. Vincule a issue relacionada. -->
Closes #

## Solução Aplicada
<!-- Liste de forma objetiva o que foi criado ou alterado (documentos, endpoints, eventos, módulos, testes). -->
- 

## Testes e Evidências
<!-- Descreva como foi validado (ex.: saída do pytest com cobertura >= 75%, lint flake8/black, validação OpenAPI, build Docker, print ou log). -->
- 

## Riscos e Impactos de Integração
<!-- Informe se há impacto em outros Bounded Contexts, mudança de contrato OpenAPI/Evento, variáveis de ambiente novas ou risco de rollback. -->
- 

---

## Checklist — Definition of Done Corporativa (DOD-01 a DOD-12)
<!-- Marque os itens aplicáveis à entrega deste PR antes de solicitar revisão -->
- [ ] **DOD-01 (Critérios de Aceitação):** Todos os cenários Gherkin da User Story / Issue vinculada foram atendidos.
- [ ] **DOD-02 (Testes & Cobertura):** Testes unitários/integração/contrato implementados e passando (`pytest` com cobertura ≥ 75%, quando houver código).
- [ ] **DOD-03 (Contrato OpenAPI):** Especificação OpenAPI 3.0 atualizada e válida (quando houver alteração de API).
- [ ] **DOD-04 (Contrato de Eventos):** Eventos JSON seguem o envelope corporativo (`eventType`, `version`, `eventId`, `occurredAt`, `producer`, `payload`) e catálogo em `corporate/event_catalog.md`.
- [ ] **DOD-05 (Observabilidade):** Logs estruturados (JSON), métricas Prometheus (`/metrics`) e traces OpenTelemetry configurados (quando aplicável).
- [ ] **DOD-06 (Resiliência & Erros):** Tratamento de erros padronizado, validação de entrada (Pydantic) e idempotência no consumo de mensagens.
- [ ] **DOD-07 (GitFlow):** Branch de origem e destino seguem o padrão (`feature/*`, `bugfix/*`, `docs/*`, `hotfix/*` → `develop`; apenas `develop`/`release/*`/`hotfix/*` → `main`).
- [ ] **DOD-08 (Commits Semânticos):** Título do PR e commits seguem Conventional Commits (`feat:`, `fix:`, `docs:`, `test:`, `refactor:`, `chore:`, `ci:`).
- [ ] **DOD-09 (Code Review):** Revisão solicitada e aprovada por pelo menos **1 colega** da equipe (sem auto-aprovação).
- [ ] **DOD-10 (Padronização de Código):** `flake8 --max-line-length=120` e `black --check` aprovados sem erros (quando houver código Python).
- [ ] **DOD-11 (Container & Segurança):** `Dockerfile` não roda como `root`, imagem < 150 MB, Trivy sem falhas `CRITICAL` e pipeline CI verde.
- [ ] **DOD-12 (Documentação & Zero Segredos):** `README.md` / `docs/` / `.env.example` atualizados e nenhum arquivo `.env` ou segredo foi versionado.
