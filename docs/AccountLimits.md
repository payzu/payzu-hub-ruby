# PayZuHub::AccountLimits

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **payment** | [**OperationLimits**](OperationLimits.md) | Cobrança. |  |
| **withdraw** | [**OperationLimits**](OperationLimits.md) | Saque para chave. O mínimo e o máximo valem para toda saída por Pix. |  |
| **external_payment** | [**OperationLimits**](OperationLimits.md) | Pagamento de QR Code: limites do saque, com tarifa própria. |  |
| **refund** | [**OperationLimits**](OperationLimits.md) | Estorno e devolução de depósito. O máximo por operação é o do saque; o mínimo não é conferido. |  |
| **internal_transfer** | [**OperationLimits**](OperationLimits.md) | Transferência entre contas PayZu. |  |
| **daily_withdraw** | [**DailyLimit**](DailyLimit.md) | Teto diário das saídas por Pix. |  |
| **daily_internal_transfer** | [**DailyLimit**](DailyLimit.md) | Teto diário das transferências entre contas. |  |
| **infraction** | [**AccountLimitsInfraction**](AccountLimitsInfraction.md) | Contestação MED. |  |

## Example

```ruby
require 'payzu-hub'

instance = PayZuHub::AccountLimits.new(
  payment: null,
  withdraw: null,
  external_payment: null,
  refund: null,
  internal_transfer: null,
  daily_withdraw: null,
  daily_internal_transfer: null,
  infraction: null
)
```

