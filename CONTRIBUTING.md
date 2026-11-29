# Guia de Contribuição — Projeto SIG-Log

Bem-vindo(a) ao repositório oficial da plataforma **SIG-Log** (4º Período de ADS — Análise de Sistemas II / Universo).  
Este guia explica o passo a passo obrigatório para enviar entregas por **Pull Request (PR)** sem bloquear a esteira de automação.

> **Regra de Ouro:** Nunca faça `git push` direto para `main` ou `develop`. Toda alteração entra por Pull Request revisado e aprovado nos checks automáticos.

---

## 1. Sincronizar `develop` e criar sua branch (GitFlow)

Antes de iniciar qualquer tarefa, atualize a branch `develop` e crie sua branch seguindo o prefixo oficial:

```bash
git checkout develop
git pull origin develop

# Padrão recomendado para novas funcionalidades:
git checkout -b feature/squad01-recebimento-carga
```

### Prefixos aceitos pelo pipeline (`gitflow-policy`)
- **PRs para `develop`:**
  - `feature/...` — novas funcionalidades ou artefatos (ex.: `feature/squad02-endpoint-rotas`)
  - `bugfix/...` — correções de bugs (ex.: `bugfix/squad03-filtro-telemetria`)
  - `docs/...` — alterações exclusivas de documentação (ex.: `docs/squad04-ddd-faturamento`)
  - `hotfix/...` — correções urgentes
- **PRs para `main`:**
  - Apenas `develop`, `release/*` ou `hotfix/*` (PRs de `feature/*` direto para `main` são **bloqueados**).

---

## 2. Commits Semânticos (Conventional Commits)

O título do Pull Request **e todos os commits** da branch são validados pela regex:

```text
^(feat|fix|test|docs|refactor|chore|ci)(\([a-z0-9-]+\))?: .+
```

| Tipo | Quando usar | Exemplo válido |
| --- | --- | --- |
| `feat` | Nova funcionalidade | `feat(siglog-wms): implementar recebimento de carga` |
| `fix` | Correção de bug | `fix(siglog-fleet): corrigir cálculo de autonomia` |
| `docs` | Documentação / contratos MD | `docs(siglog-track): preencher visão do produto e DDD` |
| `test` | Adição ou ajuste de testes | `test(siglog-finance): adicionar testes unitários de CT-e` |
| `refactor` | Refatoração sem mudar comportamento | `refactor(siglog-people): extrair validador de CNH` |
| `chore` | Tarefas de manutenção/configuração | `chore(siglog-customer): configurar .env.example` |
| `ci` | Workflows e automação | `ci: ajustar threshold do trivy` |

**Exemplos inválidos (serão rejeitados):**
- `atualização` (sem tipo e dois pontos)
- `feat:adicionar endpoint` (falta espaço após `:`)
- `Feat(WMS): algo` (tipo e escopo devem ser minúsculos)

---

## 3. Abrir o Pull Request e pedir revisão

1. Envie sua branch para o GitHub:
   ```bash
   git push -u origin feature/squad01-recebimento-carga
   ```
2. No GitHub, abra um **Pull Request** com:
   - **Base:** `develop`
   - **Compare:** `feature/squad01-recebimento-carga`
3. Defina o **título do PR** no padrão Conventional Commits (ex.: `feat(siglog-wms): adicionar caso de uso de expedição`).
4. Preencha **todos os campos do template**:
   - Marque com `[x]` sua Squad em **Squad Responsável**.
   - Informe o Marco/Encontro, Descrição do problema (com `Closes #numero`), Solução aplicada, Testes/evidências e Riscos.
   - Marque os itens aplicáveis da **Definition of Done (DOD-01 a DOD-12)**.
5. No menu lateral direito (**Reviewers**), solicite revisão de pelo menos **1 colega** da equipe.

---

## 4. Como interpretar e corrigir falhas nos checks automáticos

### ❌ Falha em `gitflow-policy`
- **Causa:** Você abriu um PR de `feature/*` direto para `main`, ou criou uma branch sem prefixo (`minha-branch` em vez de `feature/squadXX-...`).
- **Solução:**
  - Se o destino estiver errado, clique em **Edit** no topo do PR e mude **base** para `develop`.
  - Se o nome da branch estiver fora do padrão:
    ```bash
    git checkout -b feature/squadXX-nome-correto
    git push -u origin feature/squadXX-nome-correto
    ```
    Feche o PR antigo e abra um novo com a branch correta.

### ❌ Falha em `conventional-commits`
- **Causa:** O título do PR ou algum commit da branch não segue `tipo(escopo): descrição`.
- **Solução para o título:** Clique em **Edit** ao lado do título do PR no GitHub e corrija.
- **Solução para o último commit local:**
  ```bash
  git commit --amend -m "feat(siglog-wms): mensagem corrigida"
  git push --force-with-lease
  ```
- **Se houver vários commits antigos fora do padrão:**
  ```bash
  git rebase -i origin/develop
  # Troque 'pick' por 'reword' nos commits errados, salve e envie:
  git push --force-with-lease
  ```

### ❌ Falha em `pr-hygiene-and-labels`
- **Causa:** Descrição vazia, template intacto sem preenchimento, texto muito curto (< 50 caracteres úteis) ou nenhuma squad marcada com `[x]`.
- **Solução:** Edite a descrição do PR no GitHub, marque `[x]` na sua squad e preencha os detalhes reais da entrega.

### ❌ Falha em `validate-yaml-and-json`, `validate-openapi` ou `validate-event-contracts`
- **Causa:** Erro de indentação YAML, JSON malformado, `openapi.yaml` fora da especificação OpenAPI 3.0 ou exemplo de evento sem alguma das 6 chaves obrigatórias (`eventType`, `version`, `eventId`, `occurredAt`, `producer`, `payload`).
- **Solução:** Valide o arquivo localmente e consulte [`corporate/event_catalog.md`](corporate/event_catalog.md).

### ❌ Falha em `lint-and-test` (`flake8`, `black`, `pytest`)
- **Causa:** Formatação fora do padrão Black, violações Flake8 (`max-line-length=120`) ou cobertura de testes abaixo de **75%**.
- **Solução (execute dentro da pasta `squads/siglog-<sua-squad>/`):**
  ```bash
  black src/
  flake8 src/ --max-line-length=120
  PYTHONPATH=. pytest --cov=src --cov-report=term-missing --cov-fail-under=75 tests/
  ```

### ❌ Falha em `docker-build-and-scan` (non-root ou Trivy `CRITICAL`)
- **Causa 1 (root):** O `Dockerfile` não definiu um usuário não-root antes do `CMD`/`ENTRYPOINT`.
  - **Solução:** Crie e ative um usuário dedicado no `Dockerfile`:
    ```dockerfile
    RUN useradd --create-home --shell /bin/bash appuser
    USER appuser
    ```
- **Causa 2 (Trivy):** A imagem base ou alguma biblioteca possui vulnerabilidade `CRITICAL`.
  - **Solução:** Atualize a imagem base (ex.: `python:3.11-slim`) e as versões das dependências no `requirements.txt`.
- **Aviso (> 150 MB):** Use *multi-stage build* e `--no-cache-dir` no `pip install` para manter a imagem enxuta.
