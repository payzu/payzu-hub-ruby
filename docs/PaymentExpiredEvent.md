# PayZuHub::PaymentExpiredEvent

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **payment_id** | **String** | Identificador da cobrança: o mesmo &#x60;id&#x60; que a API retorna. Aceito em &#x60;GET /transactions/payment/{paymentId}&#x60;. |  |
| **status** | **String** |  |  |
| **amount** | **Integer** | Valor cobrado, em centavos. |  |
| **metadata** | **Hash&lt;String, Object&gt;** | O &#x60;metadata&#x60; enviado na criação. Só quando enviado e não vazio. | [optional] |
| **external_ref** | **String** | A &#x60;externalRef&#x60; enviada na criação. Só quando enviada. | [optional] |
| **expired_at** | **Time** | Data e hora em que a cobrança expirou ou foi cancelada. |  |
| **canceled_at** | **Time** | Data e hora do cancelamento da cobrança; nulo se venceu pelo prazo. |  |

## Example

```ruby
require 'payzu-hub'

instance = PayZuHub::PaymentExpiredEvent.new(
  payment_id: null,
  status: null,
  amount: null,
  metadata: null,
  external_ref: null,
  expired_at: null,
  canceled_at: null
)
```

