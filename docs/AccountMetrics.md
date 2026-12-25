# PayZuHub::AccountMetrics

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **period** | [**AccountMetricsPeriod**](AccountMetricsPeriod.md) | Período efetivamente usado. |  |
| **rails** | [**Array&lt;RailMetrics&gt;**](RailMetrics.md) | Um item por meio de pagamento da conta com números no período. |  |
| **withdrawals** | [**AccountMetricsWithdrawals**](AccountMetricsWithdrawals.md) | Saques do período que não falharam. |  |
| **deposits** | [**AccountMetricsWithdrawals**](AccountMetricsWithdrawals.md) | Pix recebidos sem cobrança, pela data em que caíram. |  |
| **refunds** | [**AccountMetricsWithdrawals**](AccountMetricsWithdrawals.md) | Devoluções concluídas no período, de cobrança e de depósito, pela data em que concluíram. |  |
| **infractions** | [**AccountMetricsWithdrawals**](AccountMetricsWithdrawals.md) | Infrações MED encerradas no período, pela data do desfecho. As canceladas não contam. |  |
| **fees** | [**AccountMetricsFees**](AccountMetricsFees.md) | Tarifas do período, somadas sobre todos os blocos. |  |
| **pix_inflow** | [**AccountMetricsWithdrawals**](AccountMetricsWithdrawals.md) | Tudo o que entrou por Pix: cobranças pagas e depósitos. &#x60;null&#x60; quando a conta não tem Pix. |  |

## Example

```ruby
require 'payzu-hub'

instance = PayZuHub::AccountMetrics.new(
  period: null,
  rails: null,
  withdrawals: null,
  deposits: null,
  refunds: null,
  infractions: null,
  fees: null,
  pix_inflow: null
)
```

