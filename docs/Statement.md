# PayZuHub::Statement

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **data** | [**Array&lt;StatementEntry&gt;**](StatementEntry.md) | Linhas do extrato. |  |
| **next_cursor** | **String** | Cursor da próxima página. Ausente na última página. | [optional] |
| **balance** | **Integer** | Saldo disponível agora, igual a &#x60;available&#x60; do saldo. Em centavos. |  |

## Example

```ruby
require 'payzu-hub'

instance = PayZuHub::Statement.new(
  data: null,
  next_cursor: null,
  balance: null
)
```

