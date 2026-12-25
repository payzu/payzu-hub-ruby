# PayZuHub::PaymentListItem

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** | Identificador da cobrança. |  |
| **method** | **String** | Meio de pagamento. |  |
| **status** | **String** | Estado da cobrança. |  |
| **amount** | **Integer** | Valor cobrado. Em centavos. |  |
| **net_amount** | **Integer** | O que é creditado na conta, já sem a tarifa. Em centavos. |  |
| **refunded_amount** | **Integer** | Quanto já voltou ao pagador, só estornos concluídos. Em centavos. |  |
| **refund_in_progress_amount** | **Integer** | Estorno em andamento. Em centavos. |  |
| **description** | **String** | Texto exibido para quem paga. |  |
| **payer_name** | **String** | Nome do pagador informado na criação. |  |
| **payer_document** | **String** | Documento do pagador informado na criação, só dígitos. |  |
| **created_at** | **Time** | Data e hora em ISO 8601, UTC. |  |
| **paid_at** | **Time** | Quando foi paga. &#x60;null&#x60; até pagar. |  |
| **service_fee** | **Integer** | Tarifa do recebimento, em centavos. |  |
| **refunded_at** | **Time** | Data e hora da devolução total. |  |
| **external_ref** | **String** | Sua referência, como enviada na criação. |  |
| **end_to_end_id** | **String** | ID end-to-end do Pix que pagou. |  |
| **expires_at** | **Time** | Até quando o QR Code pode ser pago. |  |
| **expired_at** | **Time** | Data e hora em que deixou de ser pagável. |  |
| **canceled_at** | **Time** | Data e hora do cancelamento. |  |

## Example

```ruby
require 'payzu-hub'

instance = PayZuHub::PaymentListItem.new(
  id: null,
  method: null,
  status: null,
  amount: null,
  net_amount: null,
  refunded_amount: null,
  refund_in_progress_amount: null,
  description: null,
  payer_name: null,
  payer_document: null,
  created_at: null,
  paid_at: null,
  service_fee: null,
  refunded_at: null,
  external_ref: null,
  end_to_end_id: null,
  expires_at: null,
  expired_at: null,
  canceled_at: null
)
```

