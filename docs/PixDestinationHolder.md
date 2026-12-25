# PayZuHub::PixDestinationHolder

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **name** | **String** | Nome do titular, por extenso. |  |
| **document** | **String** | CPF mascarado ou CNPJ formatado. |  |

## Example

```ruby
require 'payzu-hub'

instance = PayZuHub::PixDestinationHolder.new(
  name: null,
  document: null
)
```

