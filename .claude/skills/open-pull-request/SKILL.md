---
name: open-pull-request
description: "Cria um Pull Request para a branch atual da gem omniauth-twitter contra a branch padrão `master` no remote `origin` (buzzmonitor/omniauth-twitter). Infere o ID da história a partir do nome da branch, escreve título imperativo curto e body em pt-BR com contexto, riscos e checklist de docs. Use sempre que o usuário pedir 'abra um PR', 'crie o pull request', ou ao final de `/implement-feature`."
---

# open-pull-request

Cria um PR a partir da branch corrente. **Sempre mira a branch padrão (`master`) do `origin` (buzzmonitor/omniauth-twitter)** — nunca empilha PRs sobre outras feature branches.

## Fluxo

### Fase 1 — Coletar contexto

Rode em paralelo:
- `git status` (sem `-uall`).
- `git diff origin/master...HEAD`.
- `git log origin/master..HEAD --oneline`.
- `git rev-parse --abbrev-ref HEAD` (nome da branch atual).
- `gh repo view --json defaultBranchRef -q .defaultBranchRef.name` (confirma branch padrão).

### Fase 2 — Inferir ID da história

- Branch tem o formato `<id>-<kebab-description>`. Extraia `<id>`.
- Se houver `.claude/stories/<id>.md`, leia título e critérios para enriquecer o body.
- Se a branch não seguir o formato, prossiga sem ID (apenas avise o usuário).

### Fase 3 — Inferir labels

Labels disponíveis no repo são as padrão do GitHub: `bug`, `enhancement`, `documentation`, `question`, `help wanted`, `good first issue`. Escolha de 1 a 3 com base no diff:

- Mudança em `lib/` com novo comportamento → `enhancement`.
- Correção de bug (commit `fix(...)`) → `bug`.
- Mudança apenas em `README.md`/`docs/`/`CLAUDE.md` → `documentation`.

Não invente labels que não existem.

### Fase 4 — Título

- Imperativo curto, abaixo de 70 caracteres.
- Em pt-BR.
- Sem ponto final, sem número de issue, sem prefixo de tipo.
- Exemplo: `Adiciona campo verified ao info hash da estratégia Twitter`.

### Fase 5 — Body

Template (todo em pt-BR, exceto identificadores/comandos):

```markdown
## Resumo

<2-4 bullets do que mudou e por quê>

## Histórias relacionadas

- `.claude/stories/<id>.md`
<se houver issue do GitHub correlata: `Closes: #<n>`>

## Mudanças

- <arquivo>: <descrição breve>
- ...

## Plano de teste

- [ ] `bundle exec rspec` 100% verde localmente
- [ ] Cobertura mantida ou aumentada
- [ ] README atualizado (se API pública mudou)
- [ ] Sem regressões em casos analisados manualmente

## Riscos / Pontos de atenção

<bullets sobre breaking changes, compatibilidade, deprecations>

## Atualização de docs

- [ ] README
- [ ] docs/ (se existir e for afetado)
- [ ] Comentários YARD/RDoc em métodos públicos
```

### Fase 6 — Push se necessário

- `git rev-parse --abbrev-ref --symbolic-full-name @{u}` para checar se a branch tem upstream.
- Se não tiver, faça `git push -u fork HEAD` (o remote pessoal é `fork`).
- O remote `origin` (buzzmonitor) é **read-only** para `naroga`; nunca tente push para `origin`.

### Fase 7 — Criar o PR

- Use `gh pr create`.
- `--repo buzzmonitor/omniauth-twitter`.
- `--base master`.
- `--head naroga:<branch-atual>`.
- `--title "<título>"`.
- `--body-file <arquivo-temp-com-o-body>`.
- `--label <label1>,<label2>` (das labels reais).
- **Sem `--reviewer`** — o repo do buzzmonitor não tem reviewers definidos pelo usuário neste momento.
- **Sem `--assignee`** — auto-assignment opcional.

### Fase 8 — Reportar

- URL do PR.
- Título e labels aplicadas.
- Branch alvo confirmada (`master`).

## Regras

- **PR sempre mira `master` do `buzzmonitor/omniauth-twitter`.** Nunca outra branch.
- **PR contém apenas commits desta feature.** Se houver commits estranhos, pare e peça orientação.
- **Body em pt-BR.** Identificadores, comandos e código em inglês.
- **Sem `Co-Authored-By`** ou qualquer assinatura de IA.
- **Sem URLs hardcoded** no body — referencie via `Closes: #<n>` ou caminhos relativos.
- **Verifique se `gh` está autenticado** (`gh auth status`). Se não, pare e oriente o usuário.
- **Sem `--reviewer`** a menos que o usuário peça explicitamente.
