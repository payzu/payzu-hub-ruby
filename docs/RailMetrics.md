# PayZuHub::RailMetrics

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **method** | **String** | Meio de pagamento. |  |
| **created** | **Integer** | Cobranças criadas no período. |  |
| **paid** | **Integer** | Cobranças do período que foram pagas, inclusive as estornadas depois. |  |
| **conversion_rate** | **Integer** | &#x60;paid / created&#x60;, em basis points. &#x60;null&#x60; sem cobranças. |  |
| **paid_amount** | **Integer** | Soma bruta do que foi pago. Em centavos. |  |
| **fee_amount** | **Integer** | Tarifa cobrada sobre as cobranças pagas, em centavos. A devolução depois não a devolve. |  |
| **net_amount** | **Integer** | &#x60;paidAmount − feeAmount&#x60;: o que as cobranças pagas creditaram, em centavos. |  |
| **average_ticket** | **Integer** | &#x60;paidAmount / paid&#x60;. &#x60;null&#x60; sem pagamentos. Em centavos. |  |
| **refunded_amount** | **Integer** | Devolvido ao pagador, inclusive estorno parcial. Em centavos. |  |
| **refund_rate** | **Integer** | Proporção estornada, em basis points. &#x60;null&#x60; sem base. |  |
| **disputed_amount** | **Integer** | Valor sob contestação MED. Em centavos. |  |
| **dispute_rate** | **Integer** | Proporção contestada, em basis points. &#x60;null&#x60; sem base. |  |
| **pending** | **Integer** | Cobranças do período ainda não pagas. |  |
| **pending_amount** | **Integer** | Soma das cobranças não pagas. Em centavos. |  |
| **refunded** | **Integer** | Cobranças com devolução, total ou parcial. |  |

## Example

```ruby
require 'payzu-hub'

instance = PayZuHub::RailMetrics.new(
  method: null,
  created: null,
  paid: null,
  conversion_rate: null,
  paid_amount: null,
  fee_amount: null,
  net_amount: null,
  average_ticket: null,
  refunded_amount: null,
  refund_rate: null,
  disputed_amount: null,
  dispute_rate: null,
  pending: null,
  pending_amount: null,
  refunded: null
)
```

