# PayZuHub::PaymentRefundedBreakdown

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **refunds** | **Integer** | Devoluções concluídas que você pediu, em centavos. |  |
| **infractions** | **Integer** | Infrações MED encerradas a favor do pagador, em centavos. |  |
| **provider** | **Integer** | Valor devolvido pelo banco parceiro por conta própria, em centavos. |  |

## Example

```ruby
require 'payzu-hub'

instance = PayZuHub::PaymentRefundedBreakdown.new(
  refunds: null,
  infractions: null,
  provider: null
)
```

