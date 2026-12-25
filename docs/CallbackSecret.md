# PayZuHub::CallbackSecret

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **secret** | **String** | Segredo de callback da conta. Assina os avisos enviados à &#x60;callbackUrl&#x60; e só aparece nesta resposta. |  |

## Example

```ruby
require 'payzu-hub'

instance = PayZuHub::CallbackSecret.new(
  secret: null
)
```

