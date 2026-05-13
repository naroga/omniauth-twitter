# Arquitetura

> **Baseline** — gerado automaticamente a partir do código em 2026-05-13.
> Revisado por: TBD. Refine antes de tratar como autoritativo.

## Visão geral

`omniauth-twitter` é uma gem Ruby que fornece estratégias OmniAuth para autenticação OAuth 1.0a contra a API do Twitter. A gem registra duas estratégias (`twitter` e `twitter_ads`), ambas subclasses de `OmniAuth::Strategies::OAuth` (fornecida pela gem `omniauth-oauth`). (`lib/omniauth-twitter.rb:1-3`, `omniauth-twitter.gemspec:20`)

A gem é consumida por aplicações Rack/Rails como middleware OmniAuth — não tem entrypoint executável próprio.

## Layout do repositório

```
.
├── lib/
│   ├── omniauth-twitter.rb              # entrypoint da gem (requires)
│   ├── omniauth-twitter/
│   │   └── version.rb                   # constante VERSION
│   └── omniauth/
│       └── strategies/
│           ├── twitter.rb               # estratégia OAuth1 padrão
│           └── twitter_ads.rb           # variante para Twitter Ads
├── spec/
│   ├── spec_helper.rb                   # config rspec/webmock/simplecov
│   └── omniauth/strategies/
│       └── twitter_spec.rb              # specs da estratégia twitter
├── omniauth-twitter.gemspec             # metadados e dependências da gem
├── Gemfile                              # deps de desenvolvimento/teste
├── Rakefile                             # task default :spec
└── .travis.yml                          # matriz CI (Ruby 2.1–2.5, jruby, rbx)
```

## Ponto de entrada

`lib/omniauth-twitter.rb` faz `require` de três arquivos: a constante de versão e as duas estratégias. (`lib/omniauth-twitter.rb:1-3`) Ao ser carregada num app OmniAuth, isso registra `OmniAuth::Strategies::Twitter` e `OmniAuth::Strategies::TwitterAds` no `Rack::Builder` do consumidor.

## Ciclo de vida de uma requisição OAuth

Herdado de `OmniAuth::Strategies::OAuth` (dependência externa, gem `omniauth-oauth`):

1. **Request phase** — usuário acessa `/auth/twitter`; `request_phase` constrói parâmetros de autorização e redireciona para `https://api.twitter.com/oauth/authenticate` (ou `/oauth/authorize` se `use_authorize` estiver setado). (`lib/omniauth/strategies/twitter.rb:42-62`)
2. **Twitter autentica e redireciona** para o `callback_url` (sobrescritível via param da request — `lib/omniauth/strategies/twitter.rb:66-72`).
3. **Callback phase** — gem-pai consome `oauth_token`/`oauth_verifier`, troca por access token.
4. **Info hash** — `raw_info` chama `GET /1.1/account/verify_credentials.json` com `include_email=true` para popular `info` e `extra`. (`lib/omniauth/strategies/twitter.rb:34-38`)

## Dependências externas

- `omniauth-oauth` `~> 1.1` — base `OAuth` strategy (`omniauth-twitter.gemspec:20`)
- `rack` — sem versão fixada (`omniauth-twitter.gemspec:21`)
- API do Twitter `api.twitter.com` — endpoint `/1.1/account/verify_credentials.json` (`lib/omniauth/strategies/twitter.rb:35`)

## Pontos a investigar

- TBD: `twitter.rb` e `twitter_ads.rb` são byte-a-byte idênticos exceto pelo `option :name`. Por que duas classes? (Possivelmente para registrar dois providers OmniAuth distintos com escopos/credenciais diferentes na app consumidora — não há comentário no código.)
- TBD: a gem fixa Ruby `>= 1.9.3` (`omniauth-twitter.gemspec:18`) e o `.travis.yml` testa até 2.5; o fork pode ter requisitos de Ruby diferentes do registrado.
