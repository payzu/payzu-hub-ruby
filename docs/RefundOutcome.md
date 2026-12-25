# PayZuHub::RefundOutcome

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** | Identificador do estorno. É o &#x60;refundId&#x60; dos webhooks &#x60;REFUND_COMPLETED&#x60; e &#x60;REFUND_FAILED&#x60;. |  |
| **status** | **String** | &#x60;PROCESSING&#x60;: valor reservado e devolução a caminho. &#x60;SETTLED&#x60;: devolvido ao pagador. &#x60;RELEASED&#x60;: recusado, com o valor de volta ao saldo. |  |
| **amount** | **Integer** | Valor devolvido ao pagador. Em centavos. |  |
| **service_fee** | **Integer** | Tarifa do estorno. Em centavos. |  |
| **total_debited** | **Integer** | &#x60;amount + serviceFee&#x60;: o que sai da conta. Em centavos. |  |
| **end_to_end_id** | **String** | End-to-end do Pix de devolução. &#x60;null&#x60; até concluir. |  |
| **rejected_reason** | **String** | Mensagem fixa, para exibir, preenchida quando o banco recusou o estorno. |  |
| **requested_at** | **Time** | Quando o estorno foi pedido. ISO 8601, UTC. |  |
| **settled_at** | **Time** | Quando o estorno foi concluído. &#x60;null&#x60; até concluir. |  |
| **released_at** | **Time** | Quando o valor voltou ao saldo, após recusa. &#x60;null&#x60; se não houve recusa. |  |
| **idempotency_key** | **String** | &#x60;Idempotency-Key&#x60; do pedido, como veio. &#x60;null&#x60; quando o pedido não a enviou. |  |

## Example

```ruby
require 'payzu-hub'

instance = PayZuHub::RefundOutcome.new(
  id: null,
  status: null,
  amount: null,
  service_fee: null,
  total_debited: null,
  end_to_end_id: null,
  rejected_reason: null,
  requested_at: null,
  settled_at: null,
  released_at: null,
  idempotency_key: null
)
```

