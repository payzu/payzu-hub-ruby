# PayZuHub::CreateRefund

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **amount** | **Integer** | Valor a devolver. Sem ele, devolve o que resta. Em centavos. | [optional] |

## Example

```ruby
require 'payzu-hub'

instance = PayZuHub::CreateRefund.new(
  amount: null
)
```

