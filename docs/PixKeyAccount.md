# PayZuHub::PixKeyAccount

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **bank** | [**WithdrawBank**](WithdrawBank.md) | Instituição da conta. |  |
| **branch** | **String** | Agência da conta. &#x60;null&#x60; enquanto o banco parceiro não informou. |  |
| **number** | **String** | Número da conta, completo. &#x60;null&#x60; enquanto o banco parceiro não informou. |  |

## Example

```ruby
require 'payzu-hub'

instance = PayZuHub::PixKeyAccount.new(
  bank: null,
  branch: null,
  number: null
)
```

