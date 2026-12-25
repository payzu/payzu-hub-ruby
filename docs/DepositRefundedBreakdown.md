# PayZuHub::DepositRefundedBreakdown

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **refunds** | **Integer** | Devoluções concluídas que você pediu, em centavos. |  |
| **infractions** | **Integer** | Infrações MED encerradas a favor do pagador, em centavos. |  |

## Example

```ruby
require 'payzu-hub'

instance = PayZuHub::DepositRefundedBreakdown.new(
  refunds: null,
  infractions: null
)
```

