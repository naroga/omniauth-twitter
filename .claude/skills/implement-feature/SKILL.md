---
name: implement-feature
description: "Orquestra a implementação de uma história local de `.claude/stories/<id>.md` para a gem omniauth-twitter. Quebra em sub-tasks por onda (wave-based), invoca o agent `backend-implementer` em paralelo quando aplicável, garante specs verdes, e abre um PR via `/open-pull-request`. Use quando o usuário disser 'implemente a história N', 'rode a história X', ou 'implemente a feature descrita em .claude/stories/<id>.md'."
---

# implement-feature

Skill orquestradora. **O orquestrador NÃO edita código de aplicação** — apenas coordena agents, faz operações git/gh, e mantém o estado em `.claude/stories/`.

## Argumento

ID da história (número), por exemplo `42`. Equivale a `.claude/stories/42.md`.

## Fluxo

### Fase 1 — Carregar a história

- Leia `.claude/stories/<id>.md`. Se não existir, peça ao usuário para rodar `/create-story` primeiro e pare.
- Confirme título, critérios de aceitação e escopo com o usuário antes de prosseguir.

### Fase 2 — Planejamento por ondas

Quebre a história em sub-tasks. Princípios:

- **Isolamento por arquivo**: sub-tasks da mesma onda NÃO podem tocar o mesmo arquivo.
- **Ondas sequenciais, paralelas dentro da onda**: Wave 1 são fundações (constantes, helpers base, novos métodos públicos), Wave 2+ adiciona features que dependem de Wave 1.
- **Specs vivem na mesma sub-task** da implementação que cobrem.
- Máximo 6 sub-tasks por história. Se passar disso, reconsidere o escopo.
- Para mudanças pequenas (1 arquivo de `lib/` + 1 spec), use uma única sub-task em Wave 1 e pule a paralelização.

Para cada sub-task, capture:
- Número (`<n>`).
- Onda (`wave: 1`, `wave: 2`, etc.).
- Título.
- Arquivos que serão modificados (lista explícita, sem sobreposição entre sub-tasks da mesma onda).
- Critérios de aceitação específicos.
- Agent responsável (na gem omniauth-twitter, sempre `backend-implementer`).

Mostre o plano ao usuário e peça confirmação antes de seguir.

### Fase 3 — Criar a branch

- Formato: `<id>-<kebab-description>`. Exemplo: `42-add-verified-field`.
- Crie a partir da branch padrão (`master`).
- Se já existir uma branch com esse prefixo, reutilize-a (com `git pull --ff-only`).

### Fase 4 — Gravar sub-tasks

Crie um diretório `.claude/stories/<id>/` e grave um arquivo por sub-task:

```markdown
---
parent: <id>
sub: <n>
wave: <wave-number>
status: todo
agent: backend-implementer
files:
  - lib/omniauth/strategies/twitter.rb
  - spec/omniauth/strategies/twitter_spec.rb
---

## Título

<título da sub-task>

## Critérios de aceitação

- [ ] ...
- [ ] `bundle exec rspec` 100% verde.

## Contexto

<resumo de 3-5 linhas do que essa sub-task entrega>
```

### Fase 5 — Executar ondas

Para cada onda em ordem:

1. Identifique todas as sub-tasks da onda atual com `status: todo`.
2. Invoque o agent `backend-implementer` para CADA sub-task, em paralelo (uma invocação por sub-task, mesma mensagem). Passe ao agent:
   - Caminho do sub-task: `.claude/stories/<id>/sub-<n>.md`.
   - Caminho da história pai: `.claude/stories/<id>.md`.
   - Nome da branch.
3. Aguarde todos os agents da onda concluírem (cada um faz seu commit e push).
4. Após a onda, faça `git pull origin <branch>` localmente para sincronizar.
5. Rode `bundle exec rspec` na raiz para garantir que a integração das mudanças permanece verde. Se quebrar, abra uma sub-task de correção (Wave N+1) antes da próxima onda planejada.

### Fase 6 — Abrir o PR

Após todas as ondas concluírem com specs verdes:

- Invoque a skill `/open-pull-request` para criar o PR.
- O PR deve mirar a branch padrão (`master`) e conter apenas commits desta história.

### Fase 7 — Loop de CI

Após o PR aberto:

- Monitore checks com `gh pr checks <pr-number> --watch`.
- Se algum check falhar, leia o log do check, identifique o arquivo/teste quebrado, abra uma sub-task corretiva (Wave N+1), invoque `backend-implementer`, push, e re-monitore.
- Continue até todos os checks passarem.

### Fase 8 — Loop de review

- Leia comentários do PR com `gh api repos/<owner>/<repo>/pulls/<pr>/comments`.
- Para cada feedback acionável: abra sub-task corretiva, invoque `backend-implementer`, push.
- Repita até que não haja feedback pendente.

### Fase 9 — Reportar

Reporte ao usuário:
- URL do PR.
- Status dos checks.
- Sub-tasks concluídas e arquivos modificados.

## Regras invioláveis

- **Orquestrador nunca edita código.** Só git/gh/leitura/coordenação.
- **Branch alvo do PR é a branch padrão** (`master`), não outra feature branch.
- **Sub-tasks da mesma onda não tocam os mesmos arquivos.** Se precisar, reorganize.
- **Specs verdes obrigatórios** antes do PR. Sem `xit`/`pending` adicionados para esconder falhas.
- **Sem assinaturas de IA** nos commits, body do PR, ou arquivos de sub-task.
- **Sem URLs hardcoded.**
- **Idioma**: prosa em pt-BR; identificadores/comandos/código em inglês.
- **Agents disponíveis**: `backend-implementer`. Não invoque agents que não foram scaffoldados.
- **Atualização de status**: ao final de cada onda, atualize `status:` para `done` no front-matter de cada `sub-<n>.md` concluído, e ao final da história atualize `.claude/stories/<id>.md` para `status: done`.
