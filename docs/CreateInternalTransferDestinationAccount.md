# PayZuHub::CreateInternalTransferDestinationAccount

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **branch** | **String** | Agência da conta de destino: até 4 dígitos, sem o verificador. Zeros à esquerda são opcionais. |  |
| **number** | **String** | Número da conta de destino: até 20 dígitos, com o verificador opcional depois de um hífen. Zeros à esquerda são opcionais. |  |

## Example

```ruby
require 'payzu-hub'

instance = PayZuHub::CreateInternalTransferDestinationAccount.new(
  branch: null,
  number: null
)
```

