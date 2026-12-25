# PayZuHub::DepositRefunded

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** | Identificador do depósito. |  |
| **blocked_amount** | **Integer** | Valor líquido retido por controle de depósito, em centavos. &#x60;0&#x60; sem retenção. Não inclui o bloqueio de MED. |  |
| **blocked_at** | **Time** | Quando a retenção foi registrada. &#x60;null&#x60; se não houve retenção. |  |
| **released_at** | **Time** | Quando a PayZu liberou a retenção. &#x60;null&#x60; se não houve liberação. |  |
| **method** | **String** | Como o dinheiro entrou: &#x60;PIX&#x60; ou &#x60;TED&#x60; recebida. |  |
| **amount** | **Integer** | Valor que o pagador mandou. Em centavos. |  |
| **service_fee** | **Integer** | Tarifa do recebimento. Em centavos. |  |
| **net_amount** | **Integer** | &#x60;amount − serviceFee&#x60;: o que foi creditado. Em centavos. |  |
| **end_to_end_id** | **String** | End-to-end do Pix recebido. &#x60;null&#x60; quando &#x60;method&#x60; é &#x60;TED&#x60;, que não tem end-to-end. |  |
| **receiver_pix_key** | **String** | Chave da sua conta que recebeu. |  |
| **payer** | [**PaymentPayer**](PaymentPayer.md) | Quem pagou, como o banco informou. |  |
| **paid_at** | **Time** | Quando o Pix caiu. |  |
| **created_at** | **Time** | Data e hora em ISO 8601, UTC. |  |
| **refunded_amount** | **Integer** | Quanto já foi devolvido, só devoluções concluídas. Em centavos. |  |
| **refund_in_progress_amount** | **Integer** | Devolução em andamento. Em centavos. |  |
| **refundable_amount** | **Integer** | Quanto ainda pode ser devolvido, em centavos. &#x60;0&#x60; enquanto há retenção do depósito, devolução a caminho ou infração MED aberta. Sempre &#x60;0&#x60; quando &#x60;method&#x60; é &#x60;TED&#x60;, que não aceita devolução. |  |
| **open_infraction_protocol** | **String** | Protocolo da contestação MED aberta sobre o depósito. &#x60;null&#x60; quando não há. |  |
| **refunds** | [**Array&lt;RefundAttempt&gt;**](RefundAttempt.md) | Devoluções do depósito, da mais recente para a mais antiga. |  |
| **withdraw_id** | **String** | Identificador do saque de origem quando o depósito é devolução de um saque seu. |  |
| **refunded_breakdown** | [**DepositRefundedBreakdown**](DepositRefundedBreakdown.md) | Decomposição de refundedAmount por causa. |  |
| **refund** | [**RefundOutcome**](RefundOutcome.md) | Tentativa deste pedido: a que ele criou ou, na repetição com a mesma &#x60;Idempotency-Key&#x60;, a que a chave já tinha criado. É a mesma de &#x60;refunds&#x60;, com a chave junto. |  |

## Example

```ruby
require 'payzu-hub'

instance = PayZuHub::DepositRefunded.new(
  id: null,
  blocked_amount: null,
  blocked_at: null,
  released_at: null,
  method: null,
  amount: null,
  service_fee: null,
  net_amount: null,
  end_to_end_id: null,
  receiver_pix_key: null,
  payer: null,
  paid_at: null,
  created_at: null,
  refunded_amount: null,
  refund_in_progress_amount: null,
  refundable_amount: null,
  open_infraction_protocol: null,
  refunds: null,
  withdraw_id: null,
  refunded_breakdown: null,
  refund: null
)
```

