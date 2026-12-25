# PayZuHub::AccountUnblockedEvent

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **status** | **String** |  |  |
| **blocked_operations** | **Array&lt;String&gt;** | Sempre vazia: nenhuma operação fica recusada. |  |
| **changed_at** | **Time** | Quando a situação da conta mudou. |  |

## Example

```ruby
require 'payzu-hub'

instance = PayZuHub::AccountUnblockedEvent.new(
  status: null,
  blocked_operations: null,
  changed_at: null
)
```

