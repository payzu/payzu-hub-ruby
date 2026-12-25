# PayZuHub::AccountMetricsFees

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **total** | **Integer** | Soma do &#x60;feeAmount&#x60; de &#x60;rails&#x60;, &#x60;withdrawals&#x60;, &#x60;deposits&#x60;, &#x60;refunds&#x60; e &#x60;infractions&#x60;, em centavos. |  |

## Example

```ruby
require 'payzu-hub'

instance = PayZuHub::AccountMetricsFees.new(
  total: null
)
```

