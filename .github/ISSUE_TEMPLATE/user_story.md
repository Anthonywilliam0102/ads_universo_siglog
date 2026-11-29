---
name: User Story
about: Template oficial de User Story do projeto SIG-Log
title: '[verbo + resultado]'
labels: ''
assignees: ''
---

## Squad Responsável
- [ ] Squad 01 — `siglog-wms`
- [ ] Squad 02 — `siglog-fleet`
- [ ] Squad 03 — `siglog-track`
- [ ] Squad 04 — `siglog-finance`
- [ ] Squad 05 — `siglog-people`
- [ ] Squad 06 — `siglog-customer`

## História de Usuário
**Como** [persona / ator do sistema],
**quero** [capacidade / funcionalidade desejada],
**para** [benefício / valor de negócio esperado].

## Critérios de Aceitação (Gherkin)

### Cenário 1: [Fluxo Principal / Caminho Feliz]
```gherkin
Dado [contexto inicial e pré-condições]
Quando [ação executada pelo usuário ou evento recebido]
Então [resultado esperado, estado persistido e/ou evento publicado]
```

### Cenário 2: [Fluxo Alternativo ou Tratamento de Erro]
```gherkin
Dado [contexto inicial ou condição inválida]
Quando [ação executada]
Então [resposta de erro esperada e garantia de consistência]
```

## Dependências
<!-- Liste outras User Stories, contratos OpenAPI, eventos corporativos ou squads das quais esta tarefa depende -->
- 

## Risco
- **Nível:** `Baixo` | `Médio` | `Alto`
- **Justificativa e Mitigação:** 

## Evidência Esperada
<!-- O que comprova que esta User Story está pronta (ex.: endpoint + OpenAPI, teste pytest, evento publicado no RabbitMQ, métrica/dashboard, documento revisado) -->
- 
