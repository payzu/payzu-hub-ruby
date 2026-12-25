# PayZuHub::PaymentPaidEventPayer

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **bank** | [**WithdrawBank**](WithdrawBank.md) | Instituição da contraparte. &#x60;null&#x60; quando não informada. |  |
| **name** | **String** | Nome de quem pagou. &#x60;null&#x60; quando o banco não informou. |  |
| **document** | **String** | Documento de quem pagou: CPF mascarado (&#x60;***.982.247-**&#x60;) ou CNPJ formatado. &#x60;null&#x60; quando o banco não informou. |  |

## Example

```ruby
require 'payzu-hub'

instance = PayZuHub::PaymentPaidEventPayer.new(
  bank: null,
  name: null,
  document: null
)
```

