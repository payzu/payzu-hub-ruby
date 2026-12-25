# PayZuHub::UpdateWebhook

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **url** | **String** | Nova URL HTTPS pública. | [optional] |
| **events** | **Array&lt;String&gt;** | Nova lista de eventos. Ao menos um. | [optional] |
| **is_active** | **Boolean** | &#x60;false&#x60; para de enviar avisos ao endpoint na hora. | [optional] |

## Example

```ruby
require 'payzu-hub'

instance = PayZuHub::UpdateWebhook.new(
  url: null,
  events: null,
  is_active: null
)
```

