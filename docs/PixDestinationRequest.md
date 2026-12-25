# PayZuHub::PixDestinationRequest

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **pix_key** | **String** | Chave Pix a consultar. Envie &#x60;pixKey&#x60; ou &#x60;brCode&#x60;, nunca os dois. | [optional] |
| **pix_key_type** | **String** | Tipo da chave. Só com &#x60;pixKey&#x60;. | [optional] |
| **br_code** | **String** | Pix copia e cola a consultar. | [optional] |

## Example

```ruby
require 'payzu-hub'

instance = PayZuHub::PixDestinationRequest.new(
  pix_key: null,
  pix_key_type: null,
  br_code: null
)
```

