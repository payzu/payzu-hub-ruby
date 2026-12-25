# PayZuHub::DailyLimit

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **limit** | **Integer** | Teto diário. &#x60;null&#x60; é sem teto; &#x60;0&#x60; bloqueia toda operação. Em centavos. |  |
| **used** | **Integer** | Quanto do teto já foi usado hoje, no horário de Brasília. Sem teto, &#x60;0&#x60;. Em centavos. |  |

## Example

```ruby
require 'payzu-hub'

instance = PayZuHub::DailyLimit.new(
  limit: null,
  used: null
)
```

