# PayZuHub::Balance

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **total** | **Integer** | &#x60;available + blocked&#x60;. Em centavos. |  |
| **available** | **Integer** | Saldo disponível para saque, pagamento de QR Code e estorno. É o total das linhas do extrato. Em centavos. |  |
| **blocked** | **Integer** | Saldo na conta que não pode ser usado: a soma dos três campos abaixo. Em centavos. |  |
| **blocked_by_security** | **Integer** | Preso por contestação MED em andamento e por outros bloqueios que não são de saque nem de estorno, como a reserva de uma transferência sem desfecho. Em centavos. |  |
| **blocked_by_withdraw** | **Integer** | Preso por saque em andamento. Em centavos. |  |
| **blocked_by_refund** | **Integer** | Preso por estorno em andamento. Em centavos. |  |
| **synced_at** | **Time** | Instante da resposta. |  |

## Example

```ruby
require 'payzu-hub'

instance = PayZuHub::Balance.new(
  total: null,
  available: null,
  blocked: null,
  blocked_by_security: null,
  blocked_by_withdraw: null,
  blocked_by_refund: null,
  synced_at: null
)
```

