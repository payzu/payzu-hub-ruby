# PayZuHub::InternalTransferSentEvent

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **transfer_id** | **String** | Identificador da transferência: o mesmo &#x60;id&#x60; que a API retorna, e o mesmo nas duas pontas. |  |
| **status** | **String** |  |  |
| **amount** | **Integer** | O que foi para o destino, em centavos. |  |
| **service_fee** | **Integer** | Tarifa, em centavos. |  |
| **total_debited** | **Integer** | &#x60;amount + serviceFee&#x60;: o que saiu da conta. |  |
| **destination_account** | [**InternalTransferSentEventDestinationAccount**](InternalTransferSentEventDestinationAccount.md) | Agência e número da conta que recebeu. |  |
| **external_ref** | **String** | A &#x60;externalRef&#x60; enviada na criação. Só quando enviada. | [optional] |
| **metadata** | **Hash&lt;String, Object&gt;** | O &#x60;metadata&#x60; enviado na criação. Só quando enviado e não vazio. | [optional] |
| **idempotency_key** | **String** | A &#x60;Idempotency-Key&#x60; do pedido. Só quando o pedido a trouxe. | [optional] |
| **confirmed_at** | **String** | Quando o dinheiro chegou ao destino (ISO 8601), o mesmo &#x60;confirmedAt&#x60; da consulta. Sempre vem em aviso novo; pode faltar no reenvio de um aviso anterior ao campo. | [optional] |

## Example

```ruby
require 'payzu-hub'

instance = PayZuHub::InternalTransferSentEvent.new(
  transfer_id: null,
  status: null,
  amount: null,
  service_fee: null,
  total_debited: null,
  destination_account: null,
  external_ref: null,
  metadata: null,
  idempotency_key: null,
  confirmed_at: null
)
```

