# PayZuHub::InternalTransferCounterparty

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **name** | **String** | Nome da outra conta: o nome fantasia, ou a razão social quando não há. |  |
| **document** | **String** | Documento da outra conta: CPF mascarado ou CNPJ formatado. Vazio quando não é conhecido. |  |
| **bank** | [**WithdrawBank**](WithdrawBank.md) | Instituição da outra conta. &#x60;null&#x60; quando não informada. |  |
| **account** | [**InternalTransferSentEventDestinationAccount**](InternalTransferSentEventDestinationAccount.md) | Agência e número da outra conta: a de destino, se você enviou; a de origem, se você recebeu. |  |

## Example

```ruby
require 'payzu-hub'

instance = PayZuHub::InternalTransferCounterparty.new(
  name: null,
  document: null,
  bank: null,
  account: null
)
```

