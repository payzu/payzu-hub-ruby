# PayZuHub::InternalTransferReceivedEvent

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **transfer_id** | **String** | Identificador da transferência: o mesmo &#x60;id&#x60; que a API retorna, e o mesmo nas duas pontas. |  |
| **status** | **String** |  |  |
| **amount** | **Integer** | O que entrou, em centavos. |  |
| **origin_account** | [**InternalTransferSentEventDestinationAccount**](InternalTransferSentEventDestinationAccount.md) | Agência e número da conta que enviou. |  |
| **confirmed_at** | **String** | Quando o dinheiro entrou (ISO 8601), o mesmo &#x60;confirmedAt&#x60; da consulta e do lado de quem pagou. Sempre vem em aviso novo; pode faltar no reenvio de um aviso anterior ao campo. | [optional] |

## Example

```ruby
require 'payzu-hub'

instance = PayZuHub::InternalTransferReceivedEvent.new(
  transfer_id: null,
  status: null,
  amount: null,
  origin_account: null,
  confirmed_at: null
)
```

