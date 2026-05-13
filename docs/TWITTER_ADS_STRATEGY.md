# Twitter Ads Strategy

> **Baseline** — gerado automaticamente a partir do código em 2026-05-13.
> Revisado por: TBD. Refine antes de tratar como autoritativo.

## Propósito

Estratégia OmniAuth registrada como `twitter_ads`. O código é uma cópia byte-a-byte de `OmniAuth::Strategies::Twitter`, divergindo apenas em `option :name, 'twitter_ads'`. (`lib/omniauth/strategies/twitter_ads.rb:6-7`, comparar com `lib/omniauth/strategies/twitter.rb:6-7`)

Provavelmente existe para permitir que uma aplicação consumidora registre dois providers OmniAuth distintos (um para login geral, outro para acesso à API de Anúncios do Twitter) com credenciais OAuth diferentes. **Não há comentário no código que confirme essa interpretação.**

## Superfície pública

Idêntica a `OmniAuth::Strategies::Twitter` — ver `docs/TWITTER_STRATEGY.md`. Resumo:

- `OmniAuth::Strategies::TwitterAds` — classe da estratégia. (`lib/omniauth/strategies/twitter_ads.rb:6`)
- Bloco `uid`, `info`, `extra`, métodos `raw_info`, `request_phase`, `callback_url`, `callback_path`, `image_url` — mesmas assinaturas e corpos. (`lib/omniauth/strategies/twitter_ads.rb:13-98`)

## Dependências

- `omniauth-oauth` (`lib/omniauth/strategies/twitter_ads.rb:1`)
- `json` (`lib/omniauth/strategies/twitter_ads.rb:2`)
- `ENV['http_proxy']` (`lib/omniauth/strategies/twitter_ads.rb:11`)

## Invariantes visíveis

Idênticas a `Twitter`. Em particular, `verify_credentials.json` é chamado com a mesma query string — `include_email=true&include_entities=false&skip_status=true`. (`lib/omniauth/strategies/twitter_ads.rb:35`)

## Pontos a investigar

- TBD: por que `twitter_ads.rb` duplica integralmente `twitter.rb` em vez de herdar de `OmniAuth::Strategies::Twitter` e sobrescrever apenas `option :name`? Qualquer divergência futura entre os dois precisa ser feita manualmente nos dois arquivos.
- TBD: a API de Twitter Ads usa endpoints próprios (`https://ads-api.twitter.com`). Esta estratégia usa o mesmo `site` (`https://api.twitter.com`) e o mesmo `verify_credentials.json` da estratégia genérica. É intencional (apenas para identificação) ou está faltando configuração específica de Ads?
- TBD: nenhum spec cobre `OmniAuth::Strategies::TwitterAds` (`spec/omniauth/strategies/` só contém `twitter_spec.rb`). Regressões aqui passam despercebidas.

## Testes

Nenhum spec dedicado. Veja `docs/TESTING.md` para o estado geral da cobertura.
