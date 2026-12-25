# PayZuHub::PaymentPayer

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **name** | **String** | Nome de quem pagou. |  |
| **document** | **String** | CPF mascarado (&#x60;***.982.247-**&#x60;) ou CNPJ formatado. |  |
| **bank** | [**WithdrawBank**](WithdrawBank.md) | Instituição de quem pagou. &#x60;null&#x60; quando o banco não informou. |  |

## Example

```ruby
require 'payzu-hub'

instance = PayZuHub::PaymentPayer.new(
  name: null,
  document: null,
  bank: null
)
```

