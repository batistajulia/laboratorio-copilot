# AGENTS — Orientações rápidas para agentes

## Checklist obrigatório de desenvolvimento
- [ ] Lint: `uv run ruff check .`
- [ ] Build / deps: `uv sync`
- [ ] Test: `uv run pytest`

Siga esta checklist antes de abrir PRs; mantenha tudo verde.

## Resumo curto (meta)
- Objetivo: ser sucinto — ajude contribuidores a iterar rápido.
- Foque em mudanças pequenas, testáveis e com cobertura de testes.

## Comandos úteis
- Iniciar servidor: `uv run uvicorn app.main:app --reload --host 0.0.0.0 --port 8000`
- Rodar testes rápidos: `uv run pytest -q`

## Onde olhar primeiro
- Código principal: `app/` — rotas em `app/main.py`, lógica em `app/game_logic.py`.
- Testes: `tests/` — use como especificação viva.
- Documentação: [README.md](README.md), [CONTRIBUTING.md](CONTRIBUTING.md), `workshop/` para exemplos.

## Regras mínimas para agentes
- Não modifique arquivos de build/CI sem justificativa.
- Prefira pequenas mudanças e crie PRs com uma descrição curta e checklist preenchido.

## Links úteis
- Guia do repositório: [README.md](README.md)
