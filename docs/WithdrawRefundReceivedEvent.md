# PayZuHub::WithdrawRefundReceivedEvent

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **deposit_id** | **String** | Identificador do crédito da devolução. |  |
| **withdraw_id** | **String** | Saque cujo Pix voltou, o mesmo &#x60;withdrawId&#x60; dos eventos de saque. |  |
| **amount** | **Integer** | Valor devolvido, creditado sem tarifa, em centavos. |  |
| **original_amount** | **Integer** | O que o saque mandou ao destino, sem a tarifa, em centavos. |  |
| **partial** | **Boolean** | &#x60;true&#x60; quando voltou menos do que saiu. |  |
| **end_to_end_id** | **String** | End-to-end da devolução. |  |
| **original_end_to_end_id** | **String** | End-to-end do Pix que saiu. |  |
| **returned_at** | **Time** | Quando a devolução caiu na conta. |  |

## Example

```ruby
require 'payzu-hub'

instance = PayZuHub::WithdrawRefundReceivedEvent.new(
  deposit_id: null,
  withdraw_id: null,
  amount: null,
  original_amount: null,
  partial: null,
  end_to_end_id: null,
  original_end_to_end_id: null,
  returned_at: null
)
```

