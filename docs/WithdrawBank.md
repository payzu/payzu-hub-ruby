# PayZuHub::WithdrawBank

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **name** | **String** | Nome da instituição. &#x60;null&#x60; quando não informado. |  |
| **ispb** | **String** | ISPB da instituição, com oito dígitos. &#x60;null&#x60; quando não informado. |  |

## Example

```ruby
require 'payzu-hub'

instance = PayZuHub::WithdrawBank.new(
  name: null,
  ispb: null
)
```

