# PayZuHub::InternalTransferList

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **data** | [**Array&lt;InternalTransfer&gt;**](InternalTransfer.md) | Transferências enviadas e recebidas, da mais recente para a mais antiga. |  |
| **next_cursor** | **String** | Cursor da próxima página. Ausente na última página. | [optional] |

## Example

```ruby
require 'payzu-hub'

instance = PayZuHub::InternalTransferList.new(
  data: null,
  next_cursor: null
)
```

