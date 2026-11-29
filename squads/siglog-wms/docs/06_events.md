# 06 — Eventos de Domínio & Integração (`siglog-wms`)

Consulte o catálogo oficial em [`corporate/event_catalog.md`](../../../corporate/event_catalog.md).

## Eventos Publicados por `siglog-wms`
- `CargaRecebidaNoCD`, `CargaExpedida`

## Eventos Consumidos por `siglog-wms`
- `PedidoCriado`, `RotaOtimizada`, `SensorTemperaturaAlerta`, `EntregaAvaliada`

## Exemplos de Payload (Contrato Corporativo Obrigatório)
Todo bloco ` ```json ` de evento neste arquivo deve conter as 6 chaves obrigatórias: `eventType`, `version`, `eventId`, `occurredAt`, `producer`, `payload`.

<!-- Adicione aqui exemplos JSON específicos dos eventos desta squad -->
