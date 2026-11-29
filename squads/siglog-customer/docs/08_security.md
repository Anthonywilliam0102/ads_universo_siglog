# 08 — Segurança e DevSecOps (`siglog-customer`)

## Controles Obrigatórios
- **Zero Segredos:** Nenhuma credencial em código ou commits (`.env` bloqueado via `.gitignore`).
- **Container Seguro:** `Dockerfile` multi-stage com usuário não-root (`USER appuser`) e imagem < 150 MB.
- **Scan de Vulnerabilidades:** Trivy em CI sem vulnerabilidades `CRITICAL`.
- **Validação & Autorização:** Validação via Pydantic, sanitização de entradas e princípio do menor privilégio.

## Matriz de Riscos (STRIDE / OWASP API Top 10)
<!-- Mapeie ameaças específicas deste módulo e suas mitigações. -->
