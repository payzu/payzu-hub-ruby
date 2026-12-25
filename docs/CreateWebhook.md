# PayZuHub::CreateWebhook

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **url** | **String** | URL HTTPS pública do endpoint. Até 2048 caracteres. |  |
| **events** | **Array&lt;String&gt;** | Eventos que o endpoint recebe. Ao menos um. |  |
| **is_active** | **Boolean** | Se o endpoint recebe avisos. | [optional] |

## Example

```ruby
require 'payzu-hub'

instance = PayZuHub::CreateWebhook.new(
  url: null,
  events: null,
  is_active: null
)
```

