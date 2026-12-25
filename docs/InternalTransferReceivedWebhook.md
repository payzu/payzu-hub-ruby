# PayZuHub::InternalTransferReceivedWebhook

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **event** | **String** | Evento. O mesmo de &#x60;X-Payzu-Event&#x60;. |  |
| **id** | **String** | Identificador da entrega, o mesmo de &#x60;X-Payzu-Delivery&#x60;. Igual em todas as tentativas e no reenvio. |  |
| **event_id** | **String** | Identificador do evento, o mesmo de &#x60;X-Payzu-Event-Id&#x60;. Igual em todos os destinos do mesmo evento, em todas as tentativas e no reenvio. Use para não processar o mesmo evento duas vezes. |  |
| **sent_at** | **Time** | Quando a primeira tentativa foi montada. Não muda na retentativa nem no reenvio. |  |
| **account_id** | **String** | Conta que produziu o evento. |  |
| **data** | [**InternalTransferReceivedEvent**](InternalTransferReceivedEvent.md) | Corpo do evento. |  |

## Example

```ruby
require 'payzu-hub'

instance = PayZuHub::InternalTransferReceivedWebhook.new(
  event: null,
  id: null,
  event_id: null,
  sent_at: null,
  account_id: null,
  data: null
)
```

