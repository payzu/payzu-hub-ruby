# PayZuHub::InfractionClosedEvent

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **protocol** | **String** | Protocolo da infração. Aceito em &#x60;GET /transactions/infractions/{protocol}&#x60;. |  |
| **status** | **String** | &#x60;CLOSED&#x60; quando foi encerrada; &#x60;CANCELLED&#x60; quando foi cancelada. |  |
| **payment_id** | **String** | Quando a infração é sobre uma cobrança. | [optional] |
| **deposit_id** | **String** | Quando a infração é sobre um depósito. Vem um dos dois. | [optional] |
| **amount** | **Integer** | Valor da cobrança ou do depósito contestado, em centavos. |  |
| **report_details** | **String** | Relato de quem contestou. |  |
| **analysis_result** | **String** | &#x60;AGREED&#x60; (procedente) ou &#x60;DISAGREED&#x60; (improcedente), quando há. | [optional] |
| **due_at** | **Time** | Prazo de resposta, quando há. | [optional] |
| **blocked_amount** | **Integer** | O que foi separado do saldo, em centavos. Só quando maior que zero. | [optional] |
| **settled_amount** | **Integer** | O que voltou ao pagador, em centavos. Pode ser &#x60;0&#x60;. |  |
| **fee_charged** | **Integer** | Taxa de análise cobrada, em centavos. Pode ser &#x60;0&#x60;. |  |
| **metadata** | **Hash&lt;String, Object&gt;** | O &#x60;metadata&#x60; enviado na criação da cobrança. Só quando a infração é sobre uma cobrança, e ele foi enviado e não está vazio. | [optional] |
| **closed_at** | **String** | Só no &#x60;INFRACTION_CLOSED&#x60; com &#x60;status&#x60; &#x60;CLOSED&#x60;: quando a contestação foi encerrada (ISO 8601), o mesmo &#x60;closedAt&#x60; da consulta. Some no &#x60;CANCELLED&#x60;. | [optional] |
| **external_ref** | **String** | A &#x60;externalRef&#x60; enviada na criação da cobrança. Só quando a infração é sobre uma cobrança e ela foi enviada. | [optional] |

## Example

```ruby
require 'payzu-hub'

instance = PayZuHub::InfractionClosedEvent.new(
  protocol: null,
  status: null,
  payment_id: null,
  deposit_id: null,
  amount: null,
  report_details: null,
  analysis_result: null,
  due_at: null,
  blocked_amount: null,
  settled_amount: null,
  fee_charged: null,
  metadata: null,
  closed_at: null,
  external_ref: null
)
```

