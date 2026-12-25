# PayZuHub::Infraction

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **protocol** | **String** | Protocolo da contestação. É o identificador usado na consulta e nos webhooks. |  |
| **type** | **String** | Motivo alegado. |  |
| **status** | **String** | Etapa da contestação. &#x60;OPEN&#x60;, &#x60;CLOSED&#x60; e &#x60;CANCELLED&#x60; movem dinheiro; as demais são etapas entre os bancos. A cancelada devolve o valor bloqueado inteiro, sem taxa de análise. |  |
| **reported_by** | **String** | Ponta que abriu a contestação. |  |
| **report_details** | **String** | Relato de quem abriu. |  |
| **analysis_result** | **String** | Desfecho, quando &#x60;CLOSED&#x60;. &#x60;AGREED&#x60;: procedente, o valor volta ao pagador. &#x60;DISAGREED&#x60;: improcedente, o valor fica com você. |  |
| **analysis_details** | **String** | Justificativa do desfecho. |  |
| **end_to_end_id** | **String** | End-to-end do Pix contestado. |  |
| **blocked_amount** | **Integer** | Valor separado do disponível enquanto a análise corre. Em centavos. |  |
| **fee_charged** | **Integer** | Taxa de análise cobrada. &#x60;0&#x60; até o desfecho. Em centavos. |  |
| **settled_amount** | **Integer** | Quanto voltou ao pagador. &#x60;0&#x60; até o desfecho. Em centavos. |  |
| **reported_at** | **Time** | Quando foi aberta. |  |
| **due_at** | **Time** | Prazo para responder. &#x60;null&#x60; quando não há. |  |
| **closed_at** | **Time** | Quando foi encerrada. |  |
| **origin** | [**InfractionOrigin**](InfractionOrigin.md) | Operação contestada. |  |

## Example

```ruby
require 'payzu-hub'

instance = PayZuHub::Infraction.new(
  protocol: null,
  type: null,
  status: null,
  reported_by: null,
  report_details: null,
  analysis_result: null,
  analysis_details: null,
  end_to_end_id: null,
  blocked_amount: null,
  fee_charged: null,
  settled_amount: null,
  reported_at: null,
  due_at: null,
  closed_at: null,
  origin: null
)
```

