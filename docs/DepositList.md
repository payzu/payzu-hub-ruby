# PayZuHub::DepositList

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **data** | [**Array&lt;Deposit&gt;**](Deposit.md) | Depósitos da página, do mais recente para o mais antigo pela data do recebimento. |  |
| **next_cursor** | **String** | Cursor da próxima página. Ausente na última página. | [optional] |

## Example

```ruby
require 'payzu-hub'

instance = PayZuHub::DepositList.new(
  data: null,
  next_cursor: null
)
```

