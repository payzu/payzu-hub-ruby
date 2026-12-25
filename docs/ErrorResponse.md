# PayZuHub::ErrorResponse

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **message** | **String** | Descrição em português, pronta para exibir. Pode mudar sem aviso. |  |
| **code** | **String** | Código estável do erro. É por ele que o seu sistema decide o que fazer. |  |
| **details** | **Hash&lt;String, Object&gt;** | Contexto estruturado do erro, quando existe. | [optional] |
| **request_id** | **String** | Identificador da requisição, o mesmo do cabeçalho X-Request-Id. |  |

## Example

```ruby
require 'payzu-hub'

instance = PayZuHub::ErrorResponse.new(
  message: null,
  code: null,
  details: null,
  request_id: null
)
```

