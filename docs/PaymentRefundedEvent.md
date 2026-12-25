# PayZuHub::PaymentRefundedEvent

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **payment_id** | **String** | Identificador da cobrança: o mesmo &#x60;id&#x60; que a API retorna. Aceito em &#x60;GET /transactions/payment/{paymentId}&#x60;. |  |
| **status** | **String** |  |  |
| **amount** | **Integer** | Valor cobrado, em centavos. |  |
| **service_fee** | **Integer** | Tarifa do recebimento, em centavos. |  |
| **net_amount** | **Integer** | &#x60;amount − serviceFee&#x60;: o que foi creditado no recebimento. |  |
| **debited_amount** | **Integer** | O que saiu da conta, o valor cheio, em centavos. |  |
| **end_to_end_id** | **String** | End-to-end do Pix, quando o banco parceiro informa. | [optional] |
| **metadata** | **Hash&lt;String, Object&gt;** | O &#x60;metadata&#x60; enviado na criação. Só quando enviado e não vazio. | [optional] |
| **external_ref** | **String** | A &#x60;externalRef&#x60; enviada na criação. Só quando enviada. | [optional] |
| **paid_at** | **String** | Só no &#x60;PAYMENT_PAID&#x60;: quando a cobrança foi paga (ISO 8601), o mesmo &#x60;paidAt&#x60; da consulta. | [optional] |
| **refunded_at** | **String** | Só no &#x60;PAYMENT_REFUNDED&#x60;: quando o valor inteiro voltou ao pagador (ISO 8601), o mesmo &#x60;refundedAt&#x60; da consulta. | [optional] |
| **payer** | [**PaymentPaidEventPayer**](PaymentPaidEventPayer.md) | Só no &#x60;PAYMENT_PAID&#x60;: quem de fato pagou, como o banco informou, com o documento mascarado. O mesmo &#x60;payer&#x60; da consulta. Some quando o banco não informou nada. | [optional] |

## Example

```ruby
require 'payzu-hub'

instance = PayZuHub::PaymentRefundedEvent.new(
  payment_id: null,
  status: null,
  amount: null,
  service_fee: null,
  net_amount: null,
  debited_amount: null,
  end_to_end_id: null,
  metadata: null,
  external_ref: null,
  paid_at: null,
  refunded_at: null,
  payer: null
)
```

