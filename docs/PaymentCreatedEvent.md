# PayZuHub::PaymentCreatedEvent

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **payment_id** | **String** | Identificador da cobrança: o mesmo &#x60;id&#x60; que a API retorna. Aceito em &#x60;GET /transactions/payment/{paymentId}&#x60;. |  |
| **status** | **String** |  |  |
| **amount** | **Integer** | Valor cobrado, em centavos. |  |
| **method** | **String** | Meio de pagamento. |  |
| **created_at** | **Time** | Data de criação, ISO 8601. |  |
| **qr_code** | **String** | Pix copia e cola, quando o banco parceiro informa. | [optional] |
| **metadata** | **Hash&lt;String, Object&gt;** | O &#x60;metadata&#x60; enviado na criação. Só quando enviado e não vazio. | [optional] |
| **external_ref** | **String** | A &#x60;externalRef&#x60; enviada na criação. Só quando enviada. | [optional] |
| **expires_at** | **Time** | Até quando o QR Code pode ser pago. |  |

## Example

```ruby
require 'payzu-hub'

instance = PayZuHub::PaymentCreatedEvent.new(
  payment_id: null,
  status: null,
  amount: null,
  method: null,
  created_at: null,
  qr_code: null,
  metadata: null,
  external_ref: null,
  expires_at: null
)
```

