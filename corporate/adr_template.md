# ADR-XXX: [Título da Decisão Arquitetural]

- **Squad / Escopo:** `[ex.: Corporativo | siglog-wms | siglog-fleet | ...]`
- **Data:** `AAAA-MM-DD`
- **Autores:** `[@usuario1, @usuario2]`

## Status

`Proposta` | `Aceita` | `Depreciada` | `Substituída por ADR-YYY`

## Contexto

Descreva o problema técnico ou arquitetural enfrentado, as restrições do projeto (prazo, stack oficial, requisitos não-funcionais como latência, disponibilidade, segurança ou custo) e por que uma decisão precisa ser tomada agora.

## Alternativas consideradas

1. **Alternativa A — [Nome]:**
   - Prós: ...
   - Contras: ...
2. **Alternativa B — [Nome]:**
   - Prós: ...
   - Contras: ...
3. **Alternativa C — [Nome] (opcional):**
   - Prós: ...
   - Contras: ...

## Decisão

Descreva de forma clara e objetiva qual alternativa foi escolhida e como ela será aplicada no módulo ou na plataforma SIG-Log.

## Motivação

Explique os critérios técnicos e de negócio que justificaram a escolha da alternativa vencedora em detrimento das demais (ex.: aderência ao DDD, simplicidade operacional, menor acoplamento, desempenho nos testes do K6).

## Consequências

### Positivas
- [Benefício esperado 1]
- [Benefício esperado 2]

### Negativas
- [Trade-off, dívida técnica ou risco assumido 1]
- [Plano de mitigação para o risco]

## Como validar

Defina critérios objetivos e verificáveis para confirmar que a decisão foi implementada corretamente (ex.: teste automatizado em `tests/contract/`, validação no OpenAPI 3.0, métrica no Prometheus/Grafana, resultado de teste de carga no K6 ou inspeção em PR).
