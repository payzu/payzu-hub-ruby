# PayZuHub::RefundCompletedEvent

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **refund_id** | **String** | Identificador da devolução: o &#x60;id&#x60; dentro de &#x60;refunds&#x60;, na cobrança ou no depósito. |  |
| **payment_id** | **String** | Quando a devolução é de uma cobrança. | [optional] |
| **deposit_id** | **String** | Quando a devolução é de um depósito. Vem um dos dois. | [optional] |
| **status** | **String** |  |  |
| **amount** | **Integer** | O que volta ao pagador, em centavos. |  |
| **total_debited** | **Integer** | &#x60;amount&#x60; mais a tarifa de devolução, em centavos. |  |
| **end_to_end_id** | **String** | End-to-end do Pix de devolução, quando o banco parceiro informa. | [optional] |
| **metadata** | **Hash&lt;String, Object&gt;** | O &#x60;metadata&#x60; enviado na criação da cobrança. Só quando a devolução é de uma cobrança, e ele foi enviado e não está vazio. | [optional] |
| **settled_at** | **String** | Só no &#x60;REFUND_COMPLETED&#x60;: quando o estorno foi concluído (ISO 8601), o mesmo &#x60;settledAt&#x60; do item em &#x60;refunds[]&#x60;. | [optional] |
| **released_at** | **String** | Só no &#x60;REFUND_FAILED&#x60;: quando o valor voltou ao saldo (ISO 8601), o mesmo &#x60;releasedAt&#x60; do item em &#x60;refunds[]&#x60;. | [optional] |
| **external_ref** | **String** | A &#x60;externalRef&#x60; enviada na criação da cobrança. Só quando a devolução é de uma cobrança e ela foi enviada. | [optional] |

## Example

```ruby
require 'payzu-hub'

instance = PayZuHub::RefundCompletedEvent.new(
  refund_id: null,
  payment_id: null,
  deposit_id: null,
  status: null,
  amount: null,
  total_debited: null,
  end_to_end_id: null,
  metadata: null,
  settled_at: null,
  released_at: null,
  external_ref: null
)
```

