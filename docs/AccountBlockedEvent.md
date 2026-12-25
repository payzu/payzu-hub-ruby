# PayZuHub::AccountBlockedEvent

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **status** | **String** |  |  |
| **blocked_operations** | **Array&lt;String&gt;** | O que a API recusa enquanto o bloqueio vigora. &#x60;PIX_IN&#x60; vale para a cobrança, e &#x60;PIX_OUT&#x60; para o saque, o pagamento de copia e cola e a devolução. Um bloqueio que a PayZu não reconhece prende as quatro. |  |
| **changed_at** | **Time** | Quando a situação da conta mudou. |  |

## Example

```ruby
require 'payzu-hub'

instance = PayZuHub::AccountBlockedEvent.new(
  status: null,
  blocked_operations: null,
  changed_at: null
)
```

