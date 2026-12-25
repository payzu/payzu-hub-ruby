# PayZuHub::WithdrawCompletedEvent

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **withdraw_id** | **String** | Identificador do saque: o mesmo &#x60;id&#x60; que a API retorna. Aceito em &#x60;GET /transactions/withdraw/{withdrawId}&#x60;. |  |
| **status** | **String** |  |  |
| **operation** | **String** | &#x60;WITHDRAW&#x60; (saque para chave) ou &#x60;EXTERNAL_PAYMENT&#x60; (pagamento de copia e cola). |  |
| **amount** | **Integer** | O que chega ao destino, em centavos. |  |
| **service_fee** | **Integer** | Tarifa da operação, em centavos, somada por cima do &#x60;amount&#x60;. |  |
| **total_debited** | **Integer** | &#x60;amount + serviceFee&#x60;: o que saiu da conta. |  |
| **pix_key** | **String** | Chave de destino. No saque, a que você enviou; no pagamento de copia e cola, a do recebedor, mascarada quando é CPF, e-mail ou telefone. |  |
| **end_to_end_id** | **String** | End-to-end do Pix, quando o banco parceiro informa. | [optional] |
| **failure_code** | **String** | Só no &#x60;WITHDRAW_FAILED&#x60;: por que o saque falhou — &#x60;INVALID_DESTINATION&#x60;, &#x60;DESTINATION_REFUSED&#x60;, &#x60;LIMIT_EXCEEDED&#x60;, &#x60;TEMPORARY_FAILURE&#x60; ou &#x60;UNKNOWN&#x60;. O mesmo valor do &#x60;failureCode&#x60; da consulta. Num aviso anterior ao campo, reenviado depois, pode faltar: trate a ausência como &#x60;UNKNOWN&#x60;. | [optional] |
| **external_ref** | **String** | A &#x60;externalRef&#x60; enviada na criação. Só quando enviada. | [optional] |
| **metadata** | **Hash&lt;String, Object&gt;** | O &#x60;metadata&#x60; enviado na criação. Só quando enviado e não vazio. | [optional] |
| **idempotency_key** | **String** | A &#x60;Idempotency-Key&#x60; do pedido. Só quando o pedido a trouxe. | [optional] |
| **confirmed_at** | **String** | Só no &#x60;WITHDRAW_COMPLETED&#x60;: quando o dinheiro chegou ao destino (ISO 8601), o mesmo &#x60;confirmedAt&#x60; da consulta. | [optional] |
| **failed_at** | **String** | Só no &#x60;WITHDRAW_FAILED&#x60;: quando o saque falhou e a reserva voltou ao saldo (ISO 8601), o mesmo &#x60;failedAt&#x60; da consulta. | [optional] |

## Example

```ruby
require 'payzu-hub'

instance = PayZuHub::WithdrawCompletedEvent.new(
  withdraw_id: null,
  status: null,
  operation: null,
  amount: null,
  service_fee: null,
  total_debited: null,
  pix_key: null,
  end_to_end_id: null,
  failure_code: null,
  external_ref: null,
  metadata: null,
  idempotency_key: null,
  confirmed_at: null,
  failed_at: null
)
```

