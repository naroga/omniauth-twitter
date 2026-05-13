# Twitter Strategy

> **Baseline** — gerado automaticamente a partir do código em 2026-05-13.
> Revisado por: TBD. Refine antes de tratar como autoritativo.

## Propósito

Estratégia OmniAuth OAuth 1.0a para autenticar usuários via Twitter. Subclasse de `OmniAuth::Strategies::OAuth` que customiza `client_options`, expõe `uid` baseado no `user_id` retornado pelo access token, e enriquece o hash `info` consultando `/1.1/account/verify_credentials.json`. (`lib/omniauth/strategies/twitter.rb:6-13`, `lib/omniauth/strategies/twitter.rb:34-38`)

## Superfície pública

- `OmniAuth::Strategies::Twitter` — classe da estratégia, registrada com `option :name, 'twitter'`. (`lib/omniauth/strategies/twitter.rb:6-7`)
- Bloco `uid` — retorna `access_token.params[:user_id]`. (`lib/omniauth/strategies/twitter.rb:13`)
- Bloco `info` — devolve `nickname`, `name`, `email`, `location`, `image`, `description`, `urls` (Website e Twitter). (`lib/omniauth/strategies/twitter.rb:15-28`)
- Bloco `extra` — devolve `{ raw_info: ... }` salvo quando `skip_info?` é true. (`lib/omniauth/strategies/twitter.rb:30-32`)
- `#raw_info` — cacheia a resposta JSON de `verify_credentials.json`. (`lib/omniauth/strategies/twitter.rb:34-38`)
- `#request_phase` — sobrescreve o herdado; aceita params de query `force_login`, `lang`, `screen_name`, `x_auth_access_type`, `use_authorize`, depois delega a `old_request_phase`. (`lib/omniauth/strategies/twitter.rb:42-62`)
- `#callback_url` — sobrescritível por param `callback_url` na request. (`lib/omniauth/strategies/twitter.rb:66-72`)
- `#callback_path` — deriva path do `callback_url` armazenado em `session['omniauth.params']`. (`lib/omniauth/strategies/twitter.rb:74-82`)

## Opções configuráveis

| Opção | Efeito | Origem |
|---|---|---|
| `client_options` | Hash repassado ao cliente OAuth (site, authorize_path, proxy) | `lib/omniauth/strategies/twitter.rb:9-11` |
| `use_authorize` | Troca `authorize_path` de `/oauth/authenticate` para `/oauth/authorize` | `lib/omniauth/strategies/twitter.rb:55-59` |
| `secure_image_url` | Usa `profile_image_url_https` em vez de `profile_image_url` | `lib/omniauth/strategies/twitter.rb:87` |
| `image_size` | `mini`, `bigger`, `original` — manipula a URL substituindo o sufixo `_normal` | `lib/omniauth/strategies/twitter.rb:88-97` |
| `skip_info` | Quando truthy, omite `raw_info` do `extra`. Herdado de OmniAuth. | `lib/omniauth/strategies/twitter.rb:31` |

## Parâmetros de request aceitos via query string

- `force_login`, `lang`, `screen_name` — copiados para `authorize_params`. (`lib/omniauth/strategies/twitter.rb:43-47`)
- `x_auth_access_type` — copiado para `request_params`. (`lib/omniauth/strategies/twitter.rb:49-53`)
- `use_authorize=true` — equivale a setar `options[:use_authorize]`. (`lib/omniauth/strategies/twitter.rb:55`)
- `callback_url` — sobrescreve URL de callback para esse fluxo. (`lib/omniauth/strategies/twitter.rb:67`)

## Dependências

- `omniauth-oauth` — fornece `OmniAuth::Strategies::OAuth` e o `access_token`. (`lib/omniauth/strategies/twitter.rb:1`)
- `json` (stdlib) — para parse de `verify_credentials.json`. (`lib/omniauth/strategies/twitter.rb:2`, `lib/omniauth/strategies/twitter.rb:35`)
- Variável de ambiente `http_proxy` — se setada, configura proxy no client. (`lib/omniauth/strategies/twitter.rb:11`)

## Invariantes visíveis

- Endpoint `verify_credentials.json` é chamado com `include_entities=false&skip_status=true&include_email=true` — a flag de email é fixa. (`lib/omniauth/strategies/twitter.rb:35`)
- `Errno::ETIMEDOUT` na chamada de `raw_info` é re-erguido como `Timeout::Error`. (`lib/omniauth/strategies/twitter.rb:36-37`)
- `callback_path` retorna o `path` do `callback_url` da sessão *apenas* se ele existir — caso contrário delega ao `super`. (`lib/omniauth/strategies/twitter.rb:74-82`)
- `request_phase` é aliasado como `old_request_phase` antes de ser sobrescrito; o mesmo vale para `callback_url`. Múltiplos requires desse arquivo quebrariam o alias. (`lib/omniauth/strategies/twitter.rb:40,64`)

## Pontos a investigar

- TBD: `include_email=true` requer permissão explícita no app do Twitter; o código presume isso silenciosamente. Deveria haver fallback?
- TBD: `image_url` faz `original_url.sub('normal', 'mini')` — se a URL não contiver `normal`, a substituição é no-op silencioso. Pretendido?
- TBD: `callback_path` lê `session['omniauth.params']` mas `callback_url` lê `request.params['callback_url']` — fluxos divergentes. É intencional ou bug latente?

## Testes

- `spec/omniauth/strategies/twitter_spec.rb` — cobre client options, info hash, image_size, skip_info, request_phase com vários cenários (force_login, x_auth_access_type, use_authorize, callback_url). (`spec/omniauth/strategies/twitter_spec.rb:1-188`)
- Sem specs dedicadas para `OmniAuth::Strategies::TwitterAds`. Ver `docs/TWITTER_ADS_STRATEGY.md`.
