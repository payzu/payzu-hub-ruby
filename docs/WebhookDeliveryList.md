# PayZuHub::WebhookDeliveryList

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **data** | [**Array&lt;WebhookDelivery&gt;**](WebhookDelivery.md) | Entregas da página, da mais recente para a mais antiga. |  |
| **next_cursor** | **String** | Cursor da próxima página. Ausente na última página. | [optional] |

## Example

```ruby
require 'payzu-hub'

instance = PayZuHub::WebhookDeliveryList.new(
  data: null,
  next_cursor: null
)
```

