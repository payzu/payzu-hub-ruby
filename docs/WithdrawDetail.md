# PayZuHub::WithdrawDetail

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** | Identificador do saque, no formato &#x60;P&#x60; + data e hora de Brasília (&#x60;AAAAMMDDhhmmss&#x60;) + 10 caracteres + &#x60;C&#x60; + número da conta. |  |
| **status** | **String** | &#x60;PROCESSING&#x60;: a caminho, com o valor reservado. &#x60;CONFIRMED&#x60;: dinheiro entregue. &#x60;FAILED&#x60;: não saiu, e a reserva voltou ao saldo. |  |
| **operation** | **String** | &#x60;WITHDRAW&#x60;: saque para uma chave. &#x60;EXTERNAL_PAYMENT&#x60;: pagamento de QR Code. |  |
| **amount** | **Integer** | Valor que chega ao destino. Em centavos. |  |
| **service_fee** | **Integer** | Tarifa, somada por cima. Em centavos. |  |
| **total_debited** | **Integer** | &#x60;amount + serviceFee&#x60;: o que sai da conta. Em centavos. |  |
| **destination** | [**WithdrawDetailDestination**](WithdrawDetailDestination.md) | Destino do saque. |  |
| **comment** | **String** | Texto enviado ao destinatário. |  |
| **end_to_end_id** | **String** | End-to-end do Pix. &#x60;null&#x60; até o banco registrar. |  |
| **failure_reason** | **String** | Mensagem fixa, para exibir, quando a operação foi recusada. Não traz o motivo detalhado. &#x60;null&#x60; quando não houve recusa. |  |
| **callback_url** | **String** | A &#x60;callbackUrl&#x60; enviada na criação, como foi aceita. &#x60;null&#x60; quando não houve. |  |
| **created_at** | **Time** | Data e hora em ISO 8601, UTC. |  |
| **confirmed_at** | **Time** | Quando o dinheiro chegou ao destino. |  |
| **failed_at** | **Time** | Quando o saque falhou. &#x60;null&#x60; se não falhou e no saque pedido pelo painel que não foi aprovado. |  |
| **external_ref** | **String** | A &#x60;externalRef&#x60; enviada na criação. &#x60;null&#x60; quando não houve. |  |
| **metadata** | **Hash&lt;String, Object&gt;** | O &#x60;metadata&#x60; enviado na criação, como veio. &#x60;null&#x60; quando não houve ou veio vazio. |  |
| **idempotency_key** | **String** | A &#x60;Idempotency-Key&#x60; do pedido. &#x60;null&#x60; quando o pedido não a trouxe. |  |
| **failure_code** | **String** | Categoria da falha do saque ou pagamento de QR Code; nulo quando não falhou. |  |

## Example

```ruby
require 'payzu-hub'

instance = PayZuHub::WithdrawDetail.new(
  id: null,
  status: null,
  operation: null,
  amount: null,
  service_fee: null,
  total_debited: null,
  destination: null,
  comment: null,
  end_to_end_id: null,
  failure_reason: null,
  callback_url: null,
  created_at: null,
  confirmed_at: null,
  failed_at: null,
  external_ref: null,
  metadata: null,
  idempotency_key: null,
  failure_code: null
)
```

