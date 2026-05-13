# omniauth-twitter — Diretrizes para Agentes

Este arquivo restringe o comportamento do Claude neste repositório. Leia-o no
início de cada sessão. Em caso de dúvida, **pergunte** — não infira a partir
de conhecimento prévio nem assuma convenções locais.

Contexto: fork do `arunagw/omniauth-twitter` mantido pela organização
`buzzmonitor`. O remoto `upstream` aponta para o repositório original e
**não deve ser modificado**. PRs vão de forks pessoais para
`buzzmonitor/omniauth-twitter:master`.

## Índice de documentação

- Nenhuma documentação interna em `docs/` ainda. A ser preenchida quando
  houver necessidade.

## Regras de fluxo de trabalho

### Antes de começar

- Pesquise por implementações existentes antes de escrever código novo.
  Duplicação custa mais caro do que reuso levemente subótimo.
- Se a documentação (este arquivo, README, comentários) contradisser o
  comportamento real do código, **pergunte** qual lado está correto. Não
  reconcilie em silêncio.
- Para mudanças não triviais, exponha o plano antes de implementar.

### Durante o trabalho

- Siga as convenções já presentes no arquivo que você está editando. Se o
  arquivo tem um estilo, espelhe-o.
- **Sem falhas silenciosas, sem fallbacks que mascarem o problema.** Coisas
  quebradas devem fazer barulho para serem consertadas. Não capture-e-ignore
  exceções; não mascare configuração faltante com defaults; não adicione
  `rescue` que engole erros sem registrar e re-lançar.
- **Postura de TDD: pragmática.** Escreva testes para lógica não trivial
  (estratégias OmniAuth, parsing de resposta da API, normalização do
  `auth_hash`). Exceções aceitáveis sem teste: ajustes puramente
  declarativos no gemspec, mudanças apenas em README/comentários, e
  configuração de CI.
- Mantenha compatibilidade com a faixa de versões Ruby suportada pelo
  gemspec. Não adicione sintaxe ou dependências que quebrem versões já
  declaradas como suportadas sem alinhar antes.

### Antes de finalizar uma tarefa

- Rode a suíte de testes: `bundle exec rspec`. Não bypasse falhas.
- Se houver linter configurado no repositório (ver
  `chore/bootstrap-quality-gates` / PR #1), rode-o também antes de declarar
  a tarefa concluída. Quando o recipe `bundle exec rake` (ou equivalente)
  consolidar lint + testes, use-o.
- Se você alterou código referenciado em documentação, atualize a
  documentação na mesma mudança. Se adicionou uma nova regra ou processo,
  atualize este arquivo.

### Commits e PRs

- **Conventional commits** — `feat:`, `fix:`, `refactor:`, `docs:`,
  `chore:`, `test:`. Assunto ≤72 caracteres, modo imperativo.
- **Sempre crie um branch de feature** — nunca commite direto em `master`.
- Faça stage explicitamente por caminho. Nunca `git add .` ou `git add -A`
  — eles capturam estado sujo não relacionado.
- Um PR por mudança lógica. Não misture refatoração não relacionada com
  trabalho de feature.
- **Todos os PRs miram `master`** (default branch) — nunca empilhe PRs
  contra branches de feature no GitHub. Stacking local é ok; rebase antes
  de publicar para deixar só os commits da mudança.
- Títulos e descrições de PR em **português (pt-BR)**. Código, caminhos e
  mensagens de commit permanecem em inglês.
- Abra PRs do fork pessoal (`naroga/omniauth-twitter`) contra
  `buzzmonitor/omniauth-twitter:master`. Não envie pushes para `origin`
  (somente leitura) nem para `upstream`.

### Documentação desatualizada

Se encontrar docs que não batem com a realidade, **não atualize em
silêncio**. Pergunte ao usuário qual lado está correto: a doc ou o código.
A divergência muitas vezes esconde um bug real ou um requisito perdido.

### Atualizando este arquivo

Quando adicionar uma regra, processo ou convenção que sessões futuras
precisem seguir, anexe-a aqui. Quando adicionar um doc em `docs/`,
inclua-o no índice acima. Mantenha este arquivo como fonte única da
verdade sobre o comportamento esperado do agente.

## Comandos do stack

- Testes: `bundle exec rspec`
- Build do gem: `bundle exec rake build`
- Default task (testes): `bundle exec rake`
- Instalação de dependências: `bundle install`

> Lint (RuboCop) e recipe consolidado de precommit estão sendo introduzidos
> em `chore/bootstrap-quality-gates` (PR #1). Quando esse PR for mesclado,
> atualize esta seção com os comandos exatos (`bundle exec rubocop`,
> recipe consolidado, etc.) e remova esta nota.

## Contexto do projeto

- **Tipo:** gem Ruby — estratégia OmniAuth para autenticação OAuth com o
  Twitter/X.
- **Maturidade:** produção. Há consumidores externos do gem; preserve
  compatibilidade retroativa da API pública (nomes de classes, formato do
  `auth_hash`, opções aceitas) a menos que receba instrução explícita para
  quebrar.
- **Fork:** este repositório é um fork mantido por `buzzmonitor`. Mudanças
  específicas da organização ficam aqui; não tente sincronizar contra
  `upstream` sem instrução explícita.
