# PayZuHub::PaymentRefunded

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** | Identificador da cobrança, no formato &#x60;P&#x60; + data e hora de Brasília (&#x60;AAAAMMDDhhmmss&#x60;) + 10 caracteres + &#x60;C&#x60; + número da conta. |  |
| **method** | **String** | Meio de pagamento. |  |
| **status** | **String** | &#x60;PENDING&#x60;: aguardando pagamento. &#x60;PAID&#x60;: paga. &#x60;REFUNDED&#x60;: estornada por inteiro. &#x60;EXPIRED&#x60;: venceu sem pagamento. |  |
| **amount** | **Integer** | Valor cobrado. Em centavos. |  |
| **description** | **String** | Texto exibido para quem paga. |  |
| **service_fee** | **Integer** | Tarifa do recebimento, descontada do valor. Em centavos. |  |
| **net_amount** | **Integer** | &#x60;amount − serviceFee&#x60;: o que é creditado na conta. Em centavos. |  |
| **refunded_amount** | **Integer** | Quanto já voltou ao pagador, só estornos concluídos. Em centavos. |  |
| **refund_fee** | **Integer** | Tarifa cobrada nos estornos concluídos. Em centavos. |  |
| **refund_in_progress_amount** | **Integer** | Estorno pedido e ainda sem desfecho. Em centavos. |  |
| **refundable_amount** | **Integer** | Quanto ainda pode ser estornado. &#x60;0&#x60; enquanto não pagou, enquanto há estorno em andamento e enquanto há contestação MED aberta. Em centavos. |  |
| **open_infraction_protocol** | **String** | Protocolo da contestação MED aberta sobre a cobrança. &#x60;null&#x60; quando não há. |  |
| **external_ref** | **String** | Sua referência, como enviada. |  |
| **idempotency_key** | **String** | &#x60;Idempotency-Key&#x60; enviada na criação, como veio. &#x60;null&#x60; quando a criação não a enviou. |  |
| **callback_url** | **String** | A &#x60;callbackUrl&#x60; enviada na criação, como foi aceita. &#x60;null&#x60; quando não houve. |  |
| **created_at** | **Time** | Data e hora em ISO 8601, UTC. |  |
| **paid_at** | **Time** | Quando foi paga. &#x60;null&#x60; até pagar. |  |
| **refunded_at** | **Time** | Quando foi estornada por inteiro. &#x60;null&#x60; até lá. |  |
| **pix** | [**PaymentPix**](PaymentPix.md) | Dados do QR Code. |  |
| **customer** | [**PaymentCustomer**](PaymentCustomer.md) | Pagador como informado na criação. |  |
| **payer** | [**PaymentPayer**](PaymentPayer.md) | Quem de fato pagou, como o banco informou. &#x60;null&#x60; até pagar. |  |
| **refunds** | [**Array&lt;RefundAttempt&gt;**](RefundAttempt.md) | Estornos da cobrança, do mais recente para o mais antigo. |  |
| **refunded_breakdown** | [**PaymentRefundedBreakdown**](PaymentRefundedBreakdown.md) | Decomposição de refundedAmount por causa. |  |
| **expires_at** | **Time** | Até quando o QR Code pode ser pago; nulo quando o banco não informa validade. |  |
| **expired_at** | **Time** | Data e hora em que a cobrança deixou de ser pagável (vencimento ou cancelamento). |  |
| **canceled_at** | **Time** | Data e hora do cancelamento da cobrança; nulo se não foi cancelada. |  |
| **refund** | [**RefundOutcome**](RefundOutcome.md) | Tentativa deste pedido: a que ele criou ou, na repetição com a mesma &#x60;Idempotency-Key&#x60;, a que a chave já tinha criado. É a mesma de &#x60;refunds&#x60;, com a chave junto. |  |

## Example

```ruby
require 'payzu-hub'

instance = PayZuHub::PaymentRefunded.new(
  id: null,
  method: null,
  status: null,
  amount: null,
  description: null,
  service_fee: null,
  net_amount: null,
  refunded_amount: null,
  refund_fee: null,
  refund_in_progress_amount: null,
  refundable_amount: null,
  open_infraction_protocol: null,
  external_ref: null,
  idempotency_key: null,
  callback_url: null,
  created_at: null,
  paid_at: null,
  refunded_at: null,
  pix: null,
  customer: null,
  payer: null,
  refunds: null,
  refunded_breakdown: null,
  expires_at: null,
  expired_at: null,
  canceled_at: null,
  refund: null
)
```

