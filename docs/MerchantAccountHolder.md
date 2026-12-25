# PayZuHub::MerchantAccountHolder

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **name** | **String** | Razão social ou nome do titular. |  |
| **document** | **String** | CNPJ formatado ou CPF mascarado do titular. |  |

## Example

```ruby
require 'payzu-hub'

instance = PayZuHub::MerchantAccountHolder.new(
  name: null,
  document: null
)
```

