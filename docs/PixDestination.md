# PayZuHub::PixDestination

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **source** | **String** | O que foi consultado: &#x60;PIX_KEY&#x60; ou &#x60;BR_CODE&#x60;. |  |
| **pix_key** | **String** | Chave de destino. CPF, e-mail e telefone saem mascarados; CNPJ e chave aleatória, legíveis. |  |
| **pix_key_type** | **String** | Tipo da chave, deduzido do formato. &#x60;null&#x60; quando o formato não é reconhecido. |  |
| **holder** | [**PixDestinationHolder**](PixDestinationHolder.md) | Titular da chave. &#x60;null&#x60; quando não há nome nem documento. |  |
| **bank** | [**WithdrawBank**](WithdrawBank.md) | Instituição de destino. &#x60;null&#x60; quando a consulta ao DICT não aconteceu ou não trouxe nada. |  |
| **branch** | **String** | Agência de destino. &#x60;null&#x60; quando não informada. |  |
| **account_number** | **String** | Conta de destino, com os quatro últimos dígitos visíveis. &#x60;null&#x60; quando não informada. |  |
| **amount** | **Integer** | Valor fixado no código. Sempre &#x60;null&#x60; para chave. Em centavos. |  |
| **is_amount_fixed** | **Boolean** | &#x60;true&#x60; quando &#x60;amount&#x60; não é &#x60;null&#x60;. |  |
| **is_verified** | **Boolean** | &#x60;true&#x60; quando o nome veio do DICT; &#x60;false&#x60; quando veio do próprio QR Code. |  |

## Example

```ruby
require 'payzu-hub'

instance = PayZuHub::PixDestination.new(
  source: null,
  pix_key: null,
  pix_key_type: null,
  holder: null,
  bank: null,
  branch: null,
  account_number: null,
  amount: null,
  is_amount_fixed: null,
  is_verified: null
)
```

