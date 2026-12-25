# PayZuHub::InfractionDeadlineEvent

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **protocol** | **String** | Protocolo da infração. Aceito em &#x60;GET /transactions/infractions/{protocol}&#x60;. |  |
| **payment_id** | **String** | Quando a infração é sobre uma cobrança. | [optional] |
| **deposit_id** | **String** | Quando a infração é sobre um depósito. Vem um dos dois. | [optional] |
| **amount** | **Integer** | Valor contestado, em centavos. |  |
| **due_at** | **Time** | Prazo de resposta. |  |
| **hours_remaining** | **Integer** | &#x60;48&#x60;, &#x60;24&#x60; ou &#x60;6&#x60;: o marco do aviso. |  |
| **metadata** | **Hash&lt;String, Object&gt;** | O &#x60;metadata&#x60; enviado na criação da cobrança. Só quando a infração é sobre uma cobrança, e ele foi enviado e não está vazio. | [optional] |
| **external_ref** | **String** | A &#x60;externalRef&#x60; enviada na criação da cobrança. Só quando a infração é sobre uma cobrança e ela foi enviada. | [optional] |

## Example

```ruby
require 'payzu-hub'

instance = PayZuHub::InfractionDeadlineEvent.new(
  protocol: null,
  payment_id: null,
  deposit_id: null,
  amount: null,
  due_at: null,
  hours_remaining: null,
  metadata: null,
  external_ref: null
)
```

