# PayZu Conta Hub para Ruby

SDK oficial da API PayZu Conta Hub: cobranças e saques Pix, chaves, transferências, extrato, infrações e webhooks.

IA: leia o [AGENTS.md](https://github.com/payzu/payzu-hub-ruby/blob/main/AGENTS.md).

## Instalação

```bash
gem install payzu-hub
```

Ruby 3.0 ou superior.

## Primeira chamada

```ruby
require 'payzu-hub'

PayZuHub.configure do |config|
  config.host = 'api.hub.payzu.com.br'
  config.base_path = '/api/v1'
  config.server_index = nil
  config.access_token = ENV.fetch('PAYZU_TOKEN')
end

payment = PayZuHub::ChargesApi.new.post_payment(
  PayZuHub::CreatePayment.new(
    amount: 1500,
    method: 'PIX',
    external_ref: 'pedido-1234',
    customer: PayZuHub::CreatePaymentCustomer.new(name: 'Maria Silva', document: '52998224725')
  ),
  idempotency_key: 'pedido-1234'
)

puts "#{payment.id} #{payment.pix.qr_code_text}"
```

Valores são inteiros em centavos: `9990` é R$ 99,90.

## Ambientes

| Ambiente | Endereço |
|---|---|
| Produção | `https://api.hub.payzu.com.br/api/v1` |

Não há ambiente de teste: toda chamada age na conta de verdade.

## Erros

```ruby
begin
  # chamada
rescue PayZuHub::ApiError => error
  body = JSON.parse(error.response_body)
  warn "#{error.code} #{body['code']}"
end
```

Decida pelo código, que não muda, e não pela mensagem.

## Classes

`AuthenticationApi`, `ChargesApi`, `WithdrawalsApi`, `PixApi`, `PixKeysApi`, `InternalTransfersApi`, `DepositsApi`, `AccountApi`, `InfractionsApi`, `WebhooksApi`, `StatusApi`.

As operações e os campos de cada uma estão em [docs](https://github.com/payzu/payzu-hub-ruby/tree/main/docs).

## Documentação

[docs.payzu.com.br](https://docs.payzu.com.br)

## Licença

MIT
