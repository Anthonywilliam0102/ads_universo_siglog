# Context Map Corporativo — Plataforma SIG-Log

Este documento centraliza o mapeamento estratégico de **Domain-Driven Design (DDD)** entre os **6 Bounded Contexts** da plataforma SIG-Log. Cada squad deve detalhar suas fronteiras locais em `squads/siglog-<squad>/docs/04_context_map.md` e manter este mapa corporativo sincronizado via Pull Request.

---

## 1. Visão Geral dos Bounded Contexts

| Squad | Módulo | Bounded Context | Persistência Oficial | Responsabilidade Central |
| --- | --- | --- | --- | --- |
| Squad 01 | `siglog-wms` | Armazenagem & Estoque (WMS) | PostgreSQL | Recebimento, endereçamento, inventário, separação (*picking*) e expedição no CD. |
| Squad 02 | `siglog-fleet` | Frota, Modais & Roteirização | PostgreSQL | Cadastro de veículos, manutenção, modais, otimização de rotas e execução de viagens. |
| Squad 03 | `siglog-track` | Rastreamento & Telemetria IoT | MongoDB ou PostgreSQL | Ingestão de GPS/sensores, geofencing, alertas de temperatura e sinistros. |
| Squad 04 | `siglog-finance` | Financeiro & Faturamento | PostgreSQL | Cálculo de frete, emissão de CT-e, faturas, cobrança e apuração de sinistros. |
| Squad 05 | `siglog-people` | Pessoas, Jornada & Escala | PostgreSQL | Cadastro de motoristas/operadores, validade de CNH, controle de jornada e escalas. |
| Squad 06 | `siglog-customer` | CRM, SAC & Portal do Cliente | PostgreSQL | Portal do cliente, criação de pedidos, acompanhamento de entregas, SAC e NPS. |

---

## 2. Diagrama de Fluxo e Integração (Template Inicial)

```mermaid
flowchart LR
    CUS["Squad 06: siglog-customer\n(CRM / Pedidos / SAC)"]
    WMS["Squad 01: siglog-wms\n(Estoque / CD)"]
    FLT["Squad 02: siglog-fleet\n(Frota / Rotas)"]
    TRK["Squad 03: siglog-track\n(Telemetria IoT)"]
    FIN["Squad 04: siglog-finance\n(CT-e / Faturamento)"]
    PPL["Squad 05: siglog-people\n(RH / Escalas)"]
    BUS(("RabbitMQ\nsiglog.events"))

    CUS -- "PedidoCriado" --> BUS
    WMS -- "CargaRecebidaNoCD / CargaExpedida" --> BUS
    FLT -- "RotaOtimizada / ViagemIniciada" --> BUS
    TRK -- "SensorTemperaturaAlerta / SinistroRegistrado" --> BUS
    FIN -- "CTeEmitido" --> BUS
    PPL -- "MotoristaEscalado" --> BUS
    CUS -- "EntregaAvaliada" --> BUS

    BUS --> WMS
    BUS --> FLT
    BUS --> TRK
    BUS --> FIN
    BUS --> PPL
    BUS --> CUS
```

---

## 3. Matriz de Relacionamentos (Upstream / Downstream)

| Upstream (Provedor) | Downstream (Consumidor) | Canal | Padrão DDD Sugerido | Contrato / Evento Envolvido |
| --- | --- | --- | --- | --- |
| `siglog-customer` | `siglog-wms`, `siglog-finance` | Assíncrono (RabbitMQ) | Published Language | `PedidoCriado` |
| `siglog-wms` | `siglog-fleet`, `siglog-track`, `siglog-finance` | Assíncrono (RabbitMQ) | Published Language + ACL | `CargaRecebidaNoCD`, `CargaExpedida` |
| `siglog-people` | `siglog-fleet` | Assíncrono (RabbitMQ) + REST | Customer-Supplier / OHS | `MotoristaEscalado`, consulta de disponibilidade |
| `siglog-fleet` | `siglog-track`, `siglog-wms`, `siglog-customer` | Assíncrono (RabbitMQ) | Published Language | `RotaOtimizada`, `ViagemIniciada` |
| `siglog-track` | `siglog-fleet`, `siglog-wms`, `siglog-finance`, `siglog-customer` | Assíncrono (RabbitMQ) | Published Language + ACL | `SensorTemperaturaAlerta`, `SinistroRegistrado` |
| `siglog-finance` | `siglog-fleet`, `siglog-customer` | Assíncrono (RabbitMQ) + REST | Open Host Service (OHS) | `CTeEmitido`, consulta de situação fiscal |
| `siglog-customer` | `siglog-fleet`, `siglog-people`, `siglog-wms` | Assíncrono (RabbitMQ) | Published Language | `EntregaAvaliada` |

> **Regra de Arquitetura:** Nunca acesse diretamente o banco de dados de outra squad. Toda comunicação entre módulos deve ocorrer via **API REST documentada em OpenAPI 3.0** (consultas síncronas) ou **Eventos de Domínio via RabbitMQ** (notificações assíncronas), protegida por **Anti-Corruption Layer (ACL)** quando necessário.
