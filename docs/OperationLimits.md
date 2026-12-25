# PayZuHub::OperationLimits

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **ticket_min** | **Integer** | Menor valor por operação. Em centavos. |  |
| **ticket_max** | **Integer** | Maior valor por operação. Em centavos. |  |
| **fee_fixed** | **Integer** | Parte fixa da tarifa. Em centavos. |  |
| **fee_percentage** | **Integer** | Parte percentual da tarifa, em basis points (&#x60;150&#x60; &#x3D; 1,5%). |  |

## Example

```ruby
require 'payzu-hub'

instance = PayZuHub::OperationLimits.new(
  ticket_min: null,
  ticket_max: null,
  fee_fixed: null,
  fee_percentage: null
)
```

