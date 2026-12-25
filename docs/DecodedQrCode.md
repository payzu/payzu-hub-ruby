# PayZuHub::DecodedQrCode

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **pix_key** | **String** | Chave Pix que o código carrega, inteira. &#x60;null&#x60; em código dinâmico. |  |
| **url** | **String** | Endereço do payload, em código dinâmico. &#x60;null&#x60; no estático. |  |
| **amount** | **Integer** | Valor fixado no código. &#x60;null&#x60; quando o pagador escolhe. Em centavos. |  |
| **merchant_name** | **String** | Nome escrito por quem gerou o código. Não é verificado. |  |
| **merchant_city** | **String** | Cidade escrita por quem gerou o código. Não é verificada. |  |
| **txid** | **String** | Identificador que o recebedor pôs no código. |  |
| **is_dynamic** | **Boolean** | &#x60;true&#x60; quando o código é de uso único. |  |
| **is_amount_fixed** | **Boolean** | &#x60;true&#x60; quando &#x60;amount&#x60; não é &#x60;null&#x60;. |  |

## Example

```ruby
require 'payzu-hub'

instance = PayZuHub::DecodedQrCode.new(
  pix_key: null,
  url: null,
  amount: null,
  merchant_name: null,
  merchant_city: null,
  txid: null,
  is_dynamic: null,
  is_amount_fixed: null
)
```

