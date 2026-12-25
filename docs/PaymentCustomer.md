# PayZuHub::PaymentCustomer

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **name** | **String** | Nome informado. |  |
| **document** | **String** | Documento informado, só dígitos. |  |
| **email** | **String** | E-mail informado. |  |
| **phone** | **String** | Telefone informado. |  |

## Example

```ruby
require 'payzu-hub'

instance = PayZuHub::PaymentCustomer.new(
  name: null,
  document: null,
  email: null,
  phone: null
)
```

