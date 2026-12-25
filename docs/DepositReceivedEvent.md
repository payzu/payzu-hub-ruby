# PayZuHub::DepositReceivedEvent

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **deposit_id** | **String** | Identificador do depósito. Aceito em &#x60;GET /transactions/deposit/{depositId}&#x60;. |  |
| **amount** | **Integer** | Valor recebido, em centavos. |  |
| **service_fee** | **Integer** | Tarifa do recebimento, em centavos. |  |
| **net_amount** | **Integer** | &#x60;amount − serviceFee&#x60;: o que foi creditado. |  |
| **blocked_amount** | **Integer** | Quanto do &#x60;netAmount&#x60; entrou retido, em centavos. &#x60;0&#x60; quando o depósito entrou livre; igual ao &#x60;netAmount&#x60; quando o recebimento de depósitos está desabilitado na conta. Enquanto retido, o valor não paga saque, pagamento nem devolução. |  |
| **method** | **String** | Como o dinheiro entrou: &#x60;PIX&#x60; ou &#x60;TED&#x60; recebida. |  |
| **end_to_end_id** | **String** | End-to-end do Pix recebido. &#x60;null&#x60; quando &#x60;method&#x60; é &#x60;TED&#x60;, que não tem end-to-end. |  |
| **payer_name** | **String** | Nome do pagador, quando o banco parceiro informa. | [optional] |
| **payer_document** | **String** | CPF ou CNPJ do pagador, inteiro, como o banco parceiro informou. Só quando informado. | [optional] |
| **paid_at** | **String** | Quando o PIX caiu (ISO 8601): a hora que o banco parceiro informou ou, sem ela, a hora em que recebemos o aviso dele. O mesmo &#x60;paidAt&#x60; da consulta. Sempre vem em aviso novo; pode faltar no reenvio de um aviso anterior ao campo. | [optional] |
| **receiver_pix_key** | **String** | A chave da sua conta que recebeu o PIX, a mesma da consulta. Só quando o banco parceiro informa. | [optional] |

## Example

```ruby
require 'payzu-hub'

instance = PayZuHub::DepositReceivedEvent.new(
  deposit_id: null,
  amount: null,
  service_fee: null,
  net_amount: null,
  blocked_amount: null,
  method: null,
  end_to_end_id: null,
  payer_name: null,
  payer_document: null,
  paid_at: null,
  receiver_pix_key: null
)
```

