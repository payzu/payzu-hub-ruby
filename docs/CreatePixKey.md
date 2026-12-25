# PayZuHub::CreatePixKey

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **type** | **String** | Tipo da chave. O banco parceiro cria &#x60;EVP&#x60; e &#x60;CNPJ&#x60;; a de &#x60;CPF&#x60; depende do banco parceiro da conta. |  |
| **key** | **String** | Valor da chave. Obrigatório, exceto em &#x60;EVP&#x60;, em que não deve ser enviado. CPF e CNPJ precisam ser do titular da conta. | [optional] |

## Example

```ruby
require 'payzu-hub'

instance = PayZuHub::CreatePixKey.new(
  type: null,
  key: null
)
```

