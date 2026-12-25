# PayZuHub::InfractionOrigin

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **kind** | **String** | &#x60;PAYMENT&#x60;: cobrança. &#x60;DEPOSIT&#x60;: Pix recebido sem cobrança. |  |
| **amount** | **Integer** | Valor recebido. Em centavos. |  |
| **paid_at** | **Time** | Quando foi recebido. |  |
| **payer_name** | **String** | Numa cobrança, o cliente informado; num depósito, o pagador informado pelo banco. |  |
| **payer_document** | **String** | CPF mascarado ou CNPJ formatado. |  |
| **payment_id** | **String** | Identificador da cobrança contestada: o mesmo &#x60;id&#x60; que a API retorna e o &#x60;paymentId&#x60; dos avisos. &#x60;null&#x60; quando a origem é um depósito. |  |
| **deposit_id** | **String** | Identificador do depósito contestado, o mesmo do aviso &#x60;DEPOSIT_RECEIVED&#x60;. &#x60;null&#x60; quando a origem é uma cobrança. |  |

## Example

```ruby
require 'payzu-hub'

instance = PayZuHub::InfractionOrigin.new(
  kind: null,
  amount: null,
  paid_at: null,
  payer_name: null,
  payer_document: null,
  payment_id: null,
  deposit_id: null
)
```

