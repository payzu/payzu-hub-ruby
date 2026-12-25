# PayZuHub::StatementEntryCounterparty

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **name** | **String** | Nome de quem pagou, nas entradas; de quem recebeu, nas saídas. Numa cobrança, o cliente que você informou. &#x60;null&#x60; quando não é conhecido. |  |
| **document** | **String** | Documento dessa pessoa: inteiro na cobrança; mascarado no Pix recebido sem cobrança e nas saídas. &#x60;null&#x60; quando não é conhecido. |  |
| **bank** | [**WithdrawBank**](WithdrawBank.md) | Instituição da outra parte. &#x60;null&#x60; quando não informada. |  |
| **pix_key** | **String** | Nas saídas por Pix, a chave de destino, mascarada. &#x60;null&#x60; nas entradas e na transferência entre contas. |  |
| **account** | [**InternalTransferSentEventDestinationAccount**](InternalTransferSentEventDestinationAccount.md) | Na transferência entre contas, a agência e o número da outra conta. &#x60;null&#x60; nas outras operações. |  |

## Example

```ruby
require 'payzu-hub'

instance = PayZuHub::StatementEntryCounterparty.new(
  name: null,
  document: null,
  bank: null,
  pix_key: null,
  account: null
)
```

