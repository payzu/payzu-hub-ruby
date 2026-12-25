# PayZuHub::AccountLimitsInfraction

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **fee_fixed** | **Integer** | Parte fixa da taxa de análise de contestação improcedente. Em centavos. |  |
| **fee_percentage** | **Integer** | Parte percentual da taxa de análise, em basis points. |  |
| **blocks_balance** | **Boolean** | Se o valor contestado sai do disponível enquanto a análise corre. |  |

## Example

```ruby
require 'payzu-hub'

instance = PayZuHub::AccountLimitsInfraction.new(
  fee_fixed: null,
  fee_percentage: null,
  blocks_balance: null
)
```

