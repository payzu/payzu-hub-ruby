# PayZuHub::InfractionOpenedEvent

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **protocol** | **String** | Protocolo da infração. Aceito em &#x60;GET /transactions/infractions/{protocol}&#x60;. |  |
| **status** | **String** |  |  |
| **payment_id** | **String** | Quando a infração é sobre uma cobrança. | [optional] |
| **deposit_id** | **String** | Quando a infração é sobre um depósito. Vem um dos dois. | [optional] |
| **amount** | **Integer** | Valor da cobrança ou do depósito contestado, em centavos. |  |
| **report_details** | **String** | Relato de quem contestou. |  |
| **due_at** | **Time** | Prazo de resposta, quando há. | [optional] |
| **blocked_amount** | **Integer** | O que foi separado do saldo, em centavos. Só quando maior que zero. | [optional] |
| **metadata** | **Hash&lt;String, Object&gt;** | O &#x60;metadata&#x60; enviado na criação da cobrança. Só quando a infração é sobre uma cobrança, e ele foi enviado e não está vazio. | [optional] |
| **closed_at** | **String** | Só no &#x60;INFRACTION_CLOSED&#x60; com &#x60;status&#x60; &#x60;CLOSED&#x60;: quando a contestação foi encerrada (ISO 8601), o mesmo &#x60;closedAt&#x60; da consulta. Some no &#x60;CANCELLED&#x60;. | [optional] |
| **external_ref** | **String** | A &#x60;externalRef&#x60; enviada na criação da cobrança. Só quando a infração é sobre uma cobrança e ela foi enviada. | [optional] |

## Example

```ruby
require 'payzu-hub'

instance = PayZuHub::InfractionOpenedEvent.new(
  protocol: null,
  status: null,
  payment_id: null,
  deposit_id: null,
  amount: null,
  report_details: null,
  due_at: null,
  blocked_amount: null,
  metadata: null,
  closed_at: null,
  external_ref: null
)
```

