# PayZuHub::PaymentList

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **data** | [**Array&lt;PaymentListItem&gt;**](PaymentListItem.md) | Cobranças da conta, da mais recente para a mais antiga. |  |
| **next_cursor** | **String** | Cursor da próxima página. Ausente na última página. | [optional] |

## Example

```ruby
require 'payzu-hub'

instance = PayZuHub::PaymentList.new(
  data: null,
  next_cursor: null
)
```

