---
name: create-story
description: "Crie uma nova história/tarefa local para a gem omniauth-twitter em `.claude/stories/<id>.md`. Conduza uma entrevista breve com o usuário para capturar user story, escopo, edge cases, critérios de aceitação, e grave o arquivo de história pronto para `/implement-feature`. Use sempre que o usuário pedir para criar uma história, abrir uma nova tarefa, registrar um bug a ser implementado, ou planejar uma feature."
---

# create-story

Skill que cria uma nova história/tarefa **localmente** em `.claude/stories/<id>.md`. O projeto NÃO usa GitHub Issues, Linear, Trello ou Jira para rastreamento de histórias — apenas arquivos locais.

## Argumento

Descrição breve da feature/bug em linguagem natural (uma frase).

## Fluxo

### Fase 1 — Explorar o código (read-only)

Antes de entrevistar o usuário, faça uma exploração paralela do código para fundamentar as perguntas. Lance até 3 agents `Explore` em paralelo, focados em:

1. **Módulo relevante** — geralmente `lib/omniauth/strategies/twitter.rb` e seu spec.
2. **Padrões similares** — features análogas já implementadas (info hash fields, options, helpers).
3. **Configuração e dependências** — `omniauth-twitter.gemspec`, `Gemfile`, `spec/spec_helper.rb`.

Resuma o achado em 3-5 bullets antes de prosseguir.

### Fase 2 — Entrevista com o usuário

Use `AskUserQuestion` para coletar (de forma adaptativa, não como checklist fixo):

- **User story**: "Como <papel>, quero <ação>, para <resultado>." Confirme o papel (consumidor da gem, end-user, mantenedor).
- **Escopo**: o que está dentro e o que está fora.
- **Edge cases**: campos opcionais ausentes, respostas inesperadas do Twitter/X, falhas de rede, tokens expirados.
- **Integração**: a mudança afeta API pública (info hash, options, callbacks)? É breaking change?
- **Critérios de aceitação**: lista verificável (specs novos, README atualizado, etc.).
- **Importância**: baixa / média / alta — para priorização do usuário.

As perguntas devem ser dinâmicas e contextuais. Se a Fase 1 já respondeu algo, não pergunte de novo.

### Fase 3 — Definir o ID da história

- ID é um número sequencial inteiro. Olhe os arquivos existentes em `.claude/stories/` (ignore subdiretórios) e use o próximo número livre. Se o diretório estiver vazio, comece em `1`.
- Padronize como inteiro sem zeros à esquerda: `1`, `2`, `42`.

### Fase 4 — Confirmar com o usuário

Mostre ao usuário:
- ID atribuído.
- Título proposto.
- Body completo (preview).

Pergunte se quer editar algo. Só prossiga após "ok".

### Fase 5 — Gravar a história

Crie `.claude/stories/<id>.md` com este template:

```markdown
---
id: <id>
title: <título imperativo curto>
status: todo
created: <YYYY-MM-DD>
importance: <baixa|média|alta>
---

## User story

Como <papel>, quero <ação>, para <resultado>.

## Escopo

Dentro:
- ...

Fora:
- ...

## Edge cases

- ...

## Integração

- API pública afetada? <sim/não>
- Breaking change? <sim/não>
- Documentação a atualizar: <README.md, docs/...>

## Critérios de aceitação

- [ ] ...
- [ ] `bundle exec rspec` 100% verde.
- [ ] README atualizado (se API pública mudou).

## Notas de implementação

<contexto adicional coletado na Fase 1>
```

### Fase 6 — Reportar

Reporte ao usuário:
- Caminho do arquivo: `.claude/stories/<id>.md`.
- ID da história (para passar ao `/implement-feature`).
- Resumo de uma linha do que foi capturado.

## Regras

- **Idioma**: a prosa do arquivo de história é em **pt-BR**. Identificadores, nomes de arquivo, comandos e código permanecem em inglês.
- **Sem assinaturas de IA** no body da história.
- **Sem URLs hardcoded** no body.
- Se o usuário pedir para criar uma história e o diretório `.claude/stories/` não existir, crie-o.
- Perguntas são dinâmicas e contextuais, NÃO um checklist fixo.
- Nunca pule a confirmação da Fase 4 — o usuário precisa aprovar antes da gravação.
