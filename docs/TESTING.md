# Testes

> **Baseline** — gerado automaticamente a partir do código em 2026-05-13.
> Revisado por: TBD. Refine antes de tratar como autoritativo.

## Runner

RSpec 3.2+. (`Gemfile:17`) Task default do `Rakefile` é `:spec`. (`Rakefile:4-8`)

## Como rodar

```sh
bundle exec rake          # via task default
bundle exec rspec         # direto
```

## Layout

```
spec/
├── spec_helper.rb                       # config global
└── omniauth/strategies/
    └── twitter_spec.rb                  # specs de OmniAuth::Strategies::Twitter
```

## Configuração global (`spec/spec_helper.rb`)

- Adiciona `spec/` e `lib/` ao `$LOAD_PATH`. (`spec/spec_helper.rb:1-2`)
- Inicia `SimpleCov` com `minimum_coverage(94.59)` — abaixo desse limiar a suíte falha. (`spec/spec_helper.rb:3-6`)
- Inclui `WebMock::API` e `Rack::Test::Methods` em todos os specs. (`spec/spec_helper.rb:14-15`)
- Estende `OmniAuth::Test::StrategyMacros` para specs marcados com `:type => :strategy`. (`spec/spec_helper.rb:16`)
- Configura `rspec-expectations` com sintaxe `:expect` apenas. (`spec/spec_helper.rb:17-19`)

## Cobertura atual

- `OmniAuth::Strategies::Twitter` — coberto: client options, info hash, `image_size`, `skip_info`, `request_phase` (force_login, x_auth_access_type, use_authorize, callback_url, default callback_path). (`spec/omniauth/strategies/twitter_spec.rb:15-187`)
- `OmniAuth::Strategies::TwitterAds` — **sem specs.**
- `raw_info` (chamada HTTP a `verify_credentials.json`) — não há spec que exerça a chamada real; o método é stubado (`allow(subject).to receive(:raw_info).and_return(...)`). (`spec/omniauth/strategies/twitter_spec.rb:31,64,73,82,88,99`)

## Matriz CI (`.travis.yml`)

Rubies testadas: 2.1.10, 2.2.9, 2.3.6, 2.4.3, 2.5.0, jruby-1.7.26, rbx-3 (rbx permitido falhar). (`.travis.yml:3-12`) Note que essa matriz é antiga; o fork pode rodar outra CI.

## Pontos a investigar

- TBD: `minimum_coverage(94.59)` é um número muito específico — provavelmente "trava" a cobertura atual. Adicionar código novo sem testes derruba a suíte.
- TBD: por que `webmock` está nas deps se nenhum spec faz HTTP real? Stubs OAuth foram planejados e não chegaram?
- TBD: sem specs para `TwitterAds`. Considerar copiar `twitter_spec.rb` adaptando ou refatorar para herança.
