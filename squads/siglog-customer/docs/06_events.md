# 06 — Eventos de Domínio & Integração (`siglog-customer`)

Consulte o catálogo oficial em [`corporate/event_catalog.md`](../../../corporate/event_catalog.md).

## Eventos Publicados por `siglog-customer`
- `PedidoCriado`, `EntregaAvaliada`

## Eventos Consumidos por `siglog-customer`
- `CargaRecebidaNoCD`, `ViagemIniciada`, `SensorTemperaturaAlerta`, `CTeEmitido`, `SinistroRegistrado`

## Exemplos de Payload (Contrato Corporativo Obrigatório)
Todo bloco ` ```json ` de evento neste arquivo deve conter as 6 chaves obrigatórias: `eventType`, `version`, `eventId`, `occurredAt`, `producer`, `payload`.

<!-- Adicione aqui exemplos JSON específicos dos eventos desta squad -->
