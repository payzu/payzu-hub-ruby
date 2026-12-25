# PayZuHub::OAuthToken

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **access_token** | **String** | Token de acesso. Vai no header &#x60;Authorization: Bearer&#x60; das demais rotas. |  |
| **token_type** | **String** | Sempre &#x60;Bearer&#x60;. |  |
| **expires_in** | **Integer** | Validade do token, em segundos. |  |
| **scope** | **String** | Escopos da credencial, separados por espaço. |  |

## Example

```ruby
require 'payzu-hub'

instance = PayZuHub::OAuthToken.new(
  access_token: null,
  token_type: null,
  expires_in: null,
  scope: null
)
```

