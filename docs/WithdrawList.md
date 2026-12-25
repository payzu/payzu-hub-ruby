# PayZuHub::WithdrawList

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **data** | [**Array&lt;WithdrawListItem&gt;**](WithdrawListItem.md) | Saques e pagamentos de QR Code da conta, da mais recente para a mais antiga. |  |
| **next_cursor** | **String** | Cursor da próxima página. Ausente na última página. | [optional] |

## Example

```ruby
require 'payzu-hub'

instance = PayZuHub::WithdrawList.new(
  data: null,
  next_cursor: null
)
```

