# Catálogo Oficial de Eventos Corporativos — SIG-Log

Este documento define o **contrato mínimo obrigatório** e os **10 eventos corporativos oficiais** trocados entre os Bounded Contexts da plataforma SIG-Log via **RabbitMQ**.

> **Validação Automática (CI):** Todo arquivo `.json` de exemplo em `corporate/` ou `squads/*/docs/` e todo bloco ` ```json ` com envelope de evento em `corporate/event_catalog.md` ou `squads/*/docs/06_events.md` é validado automaticamente pelo workflow `ci-docs-and-contracts.yml`.

---

## 1. Contrato Mínimo JSON (Envelope Corporativo)

Todo evento publicado no barramento RabbitMQ **deve** seguir exatamente este envelope JSON com as 6 chaves obrigatórias na raiz:

| Campo | Tipo | Obrigatório | Descrição e Regra |
| --- | --- | --- | --- |
| `eventType` | `string` | Sim | Nome oficial do evento em `PascalCase` (ex.: `PedidoCriado`). |
| `version` | `string` | Sim | Versão semântica ou de contrato (ex.: `"1.0"`). |
| `eventId` | `string` | Sim | UUID v4 único por ocorrência (usado para **idempotência** nos consumidores). |
| `occurredAt` | `string` | Sim | Timestamp UTC em formato ISO-8601 (ex.: `"2026-10-15T14:30:00Z"`). |
| `producer` | `string` | Sim | Identificador do módulo produtor (ex.: `"siglog-wms"`). |
| `payload` | `object` | Sim | Objeto JSON com os dados específicos do domínio do evento. |

### Convenções de Mensageria (RabbitMQ)
- **Exchange principal:** `siglog.events` (tipo `topic`, `durable=true`).
- **Routing Key:** `<modulo_curto>.<evento_snake_case>` (ex.: `customer.pedido_criado`, `wms.carga_expedida`, `track.sensor_temperatura_alerta`).
- **Idempotência:** Consumidores **devem** registrar `eventId` processados (ex.: tabela `processed_events` ou coleção dedicada) para evitar reprocessamento em entregas *at-least-once*.
- **Versionamento:** Mudanças *breaking* no `payload` exigem incremento de versão (`"2.0"`) e período de convivência documentado no Context Map.

---

## 2. Os 10 Eventos Corporativos Oficiais

| # | `eventType` | Produtor (`producer`) | Consumidores Principais | Routing Key Sugerida | Descrição |
| --- | --- | --- | --- | --- | --- |
| 1 | `PedidoCriado` | `siglog-customer` | `siglog-wms`, `siglog-finance` | `customer.pedido_criado` | Novo pedido logístico registrado pelo cliente no portal/CRM. |
| 2 | `CargaRecebidaNoCD` | `siglog-wms` | `siglog-track`, `siglog-customer` | `wms.carga_recebida_no_cd` | Carga conferida, endereçada e armazenada no Centro de Distribuição. |
| 3 | `CargaExpedida` | `siglog-wms` | `siglog-fleet`, `siglog-track`, `siglog-finance` | `wms.carga_expedida` | Carga separada, embalada e liberada na doca para embarque. |
| 4 | `RotaOtimizada` | `siglog-fleet` | `siglog-wms`, `siglog-people` | `fleet.rota_otimizada` | Roteirização concluída com sequência de paradas, modal e veículo alocado. |
| 5 | `ViagemIniciada` | `siglog-fleet` | `siglog-track`, `siglog-customer`, `siglog-people` | `fleet.viagem_iniciada` | Veículo iniciou o trajeto com motorista e manifesto vinculados. |
| 6 | `SensorTemperaturaAlerta` | `siglog-track` | `siglog-fleet`, `siglog-wms`, `siglog-customer` | `track.sensor_temperatura_alerta` | Telemetria IoT detectou temperatura fora da faixa contratada da carga. |
| 7 | `CTeEmitido` | `siglog-finance` | `siglog-fleet`, `siglog-customer` | `finance.cte_emitido` | Conhecimento de Transporte Eletrônico (CT-e) autorizado e faturamento iniciado. |
| 8 | `MotoristaEscalado` | `siglog-people` | `siglog-fleet`, `siglog-track` | `people.motorista_escalado` | Motorista apto (CNH, jornada e descanso validados) alocado à viagem. |
| 9 | `SinistroRegistrado` | `siglog-track` | `siglog-fleet`, `siglog-finance`, `siglog-customer`, `siglog-people` | `track.sinistro_registrado` | Ocorrência crítica (acidente, roubo, avaria grave) registrada em trânsito. |
| 10 | `EntregaAvaliada` | `siglog-customer` | `siglog-fleet`, `siglog-people`, `siglog-wms` | `customer.entrega_avaliada` | Cliente final registrou NPS/avaliação após conclusão da entrega. |

---

## 3. Especificação Resumida dos Payloads

1. **`PedidoCriado` (`siglog-customer`)**: `pedidoId`, `clienteId`, `origem`, `destino`, `itens[]`, `tipoCarga` (`SECA` | `REFRIGERADA` | `PERIGOSA`), `slaHoras`.
2. **`CargaRecebidaNoCD` (`siglog-wms`)**: `cargaId`, `pedidoId`, `cdId`, `docaRecebimento`, `pesoKg`, `cubagemM3`, `lote`.
3. **`CargaExpedida` (`siglog-wms`)**: `cargaId`, `pedidoId`, `cdId`, `docaExpedicao`, `manifestoId`, `volumes`.
4. **`RotaOtimizada` (`siglog-fleet`)**: `rotaId`, `veiculoId`, `modal`, `paradas[]`, `distanciaKm`, `tempoEstimadoMin`.
5. **`ViagemIniciada` (`siglog-fleet`)**: `viagemId`, `rotaId`, `veiculoId`, `motoristaId`, `cargas[]`, `previsaoChegadaAt`.
6. **`SensorTemperaturaAlerta` (`siglog-track`)**: `dispositivoId`, `viagemId`, `cargaId`, `temperaturaAtualC`, `limiteMinC`, `limiteMaxC`, `latitude`, `longitude`, `severidade`.
7. **`CTeEmitido` (`siglog-finance`)**: `cteId`, `chaveAcesso`, `pedidoId`, `viagemId`, `valorFreteBRL`, `statusSefaz`.
8. **`MotoristaEscalado` (`siglog-people`)**: `escalaId`, `motoristaId`, `viagemId`, `inicioJornadaAt`, `fimPrevistoAt`, `cnhCategoria`.
9. **`SinistroRegistrado` (`siglog-track`)**: `sinistroId`, `viagemId`, `cargaId`, `tipoSinistro`, `latitude`, `longitude`, `descricao`, `boletimOcorrencia`.
10. **`EntregaAvaliada` (`siglog-customer`)**: `avaliacaoId`, `pedidoId`, `viagemId`, `nota` (`1..5`), `comentario`, `entregueNoPrazo`.

---

## 4. Exemplos Válidos do Envelope JSON

### Exemplo 1 — `PedidoCriado`

```json
{
  "eventType": "PedidoCriado",
  "version": "1.0",
  "eventId": "f47ac10b-58cc-4372-a567-0e02b2c3d479",
  "occurredAt": "2026-10-15T14:30:00Z",
  "producer": "siglog-customer",
  "payload": {
    "pedidoId": "PED-2026-000142",
    "clienteId": "CLI-9981",
    "origem": "São Paulo - SP",
    "destino": "Belo Horizonte - MG",
    "tipoCarga": "REFRIGERADA",
    "slaHoras": 24,
    "itens": [
      {
        "sku": "VAC-001",
        "quantidade": 120,
        "pesoKg": 240.5
      }
    ]
  }
}
```

### Exemplo 2 — `SensorTemperaturaAlerta`

```json
{
  "eventType": "SensorTemperaturaAlerta",
  "version": "1.0",
  "eventId": "9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d",
  "occurredAt": "2026-10-15T18:45:12Z",
  "producer": "siglog-track",
  "payload": {
    "dispositivoId": "IOT-TEMP-402",
    "viagemId": "VGM-2026-0088",
    "cargaId": "CRG-2026-0311",
    "temperaturaAtualC": 9.4,
    "limiteMinC": 2.0,
    "limiteMaxC": 8.0,
    "latitude": -21.7642,
    "longitude": -43.3503,
    "severidade": "ALTA"
  }
}
```
