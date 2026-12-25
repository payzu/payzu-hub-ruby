# PayZuHub::InfractionList

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **data** | [**Array&lt;Infraction&gt;**](Infraction.md) | Contestações da conta, pela data de abertura, da mais recente para a mais antiga. |  |
| **next_cursor** | **String** | Cursor da próxima página. Ausente na última página. | [optional] |

## Example

```ruby
require 'payzu-hub'

instance = PayZuHub::InfractionList.new(
  data: null,
  next_cursor: null
)
```

