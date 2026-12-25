# PayZuHub::WebhookSecretRotated

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** | Identificador do endpoint. |  |
| **url** | **String** | URL do endpoint. |  |
| **events** | **Array&lt;String&gt;** | Eventos assinados. |  |
| **is_active** | **Boolean** | Se o endpoint recebe avisos. |  |
| **created_at** | **Time** | Data e hora em ISO 8601, UTC. |  |
| **updated_at** | **Time** | Data e hora em ISO 8601, UTC. |  |
| **secret** | **String** | Segredo novo do endpoint. Assina os avisos e só aparece nesta resposta. |  |
| **previous_secret_expires_at** | **Time** | Até quando o segredo anterior também assina os avisos, em &#x60;X-Payzu-Signature-Previous&#x60;: 24 horas depois da rotação. ISO 8601, UTC. |  |

## Example

```ruby
require 'payzu-hub'

instance = PayZuHub::WebhookSecretRotated.new(
  id: null,
  url: null,
  events: null,
  is_active: null,
  created_at: null,
  updated_at: null,
  secret: null,
  previous_secret_expires_at: null
)
```

