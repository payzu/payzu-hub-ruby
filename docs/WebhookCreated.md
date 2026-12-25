# PayZuHub::WebhookCreated

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** | Identificador do endpoint. |  |
| **url** | **String** | URL do endpoint. |  |
| **events** | **Array&lt;String&gt;** | Eventos assinados. |  |
| **is_active** | **Boolean** | Se o endpoint recebe avisos. |  |
| **created_at** | **Time** | Data e hora em ISO 8601, UTC. |  |
| **updated_at** | **Time** | Data e hora em ISO 8601, UTC. |  |
| **secret** | **String** | Segredo do endpoint. Assina os avisos e só aparece nesta resposta. |  |

## Example

```ruby
require 'payzu-hub'

instance = PayZuHub::WebhookCreated.new(
  id: null,
  url: null,
  events: null,
  is_active: null,
  created_at: null,
  updated_at: null,
  secret: null
)
```

