# PayZuHub::CreatePaymentCustomer

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **name** | **String** | Nome de quem paga. |  |
| **document** | **String** | CPF ou CNPJ, com ou sem pontuação. O dígito verificador é conferido. |  |
| **email** | **String** | E-mail de quem paga. | [optional] |
| **phone** | **String** | Telefone de quem paga. | [optional] |

## Example

```ruby
require 'payzu-hub'

instance = PayZuHub::CreatePaymentCustomer.new(
  name: null,
  document: null,
  email: null,
  phone: null
)
```

