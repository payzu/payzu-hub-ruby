# PayZuHub::WithdrawDetailDestination

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **pix_key** | **String** | Chave de destino, mascarada: CPF, e-mail e telefone saem mascarados; CNPJ e chave aleatória, legíveis. |  |
| **pix_key_type** | **String** | Tipo da chave, deduzido do formato. |  |
| **bank** | [**WithdrawBank**](WithdrawBank.md) | Instituição de destino. &#x60;null&#x60; quando não informada. |  |

## Example

```ruby
require 'payzu-hub'

instance = PayZuHub::WithdrawDetailDestination.new(
  pix_key: null,
  pix_key_type: null,
  bank: null
)
```

