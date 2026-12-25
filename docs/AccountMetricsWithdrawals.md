# PayZuHub::AccountMetricsWithdrawals

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **count** | **Integer** | Saques do período que não falharam. |  |
| **amount** | **Integer** | Total debitado por eles, com a tarifa, em centavos. |  |
| **fee_amount** | **Integer** | Tarifa deles, em centavos. |  |
| **net_amount** | **Integer** | &#x60;amount − feeAmount&#x60;: o que chegou ao destino, em centavos. |  |

## Example

```ruby
require 'payzu-hub'

instance = PayZuHub::AccountMetricsWithdrawals.new(
  count: null,
  amount: null,
  fee_amount: null,
  net_amount: null
)
```

