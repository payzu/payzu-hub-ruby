# PayZuHub::CreateWithdraw

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **amount** | **Integer** | Valor que chega ao destino. A tarifa é somada por cima. Em centavos. |  |
| **pix_key** | **String** | Chave Pix de destino. |  |
| **pix_key_type** | **String** | Tipo da chave. Conferido contra a chave; sem ele, o tipo é deduzido do formato, e 11 dígitos podem ser CPF ou celular. | [optional] |
| **comment** | **String** | Texto enviado ao destinatário, quando o banco dele exibe. | [optional] |
| **callback_url** | **String** | URL HTTPS pública que recebe todos os avisos desta operação, além dos endpoints cadastrados. Até 2048 caracteres. Exige o segredo de callback da conta. | [optional] |
| **external_ref** | **String** | Sua referência para o saque, retornada na resposta, nas consultas e nos avisos &#x60;WITHDRAW_CREATED&#x60;, &#x60;WITHDRAW_COMPLETED&#x60; e &#x60;WITHDRAW_FAILED&#x60;. Não é única: repetir a referência em outro pedido cria outro saque. | [optional] |
| **metadata** | **Hash&lt;String, Object&gt;** | Objeto livre, retornado como veio na resposta, nas consultas e nos avisos &#x60;WITHDRAW_CREATED&#x60;, &#x60;WITHDRAW_COMPLETED&#x60; e &#x60;WITHDRAW_FAILED&#x60;. Até 20 chaves e 4 KB. | [optional] |

## Example

```ruby
require 'payzu-hub'

instance = PayZuHub::CreateWithdraw.new(
  amount: null,
  pix_key: null,
  pix_key_type: null,
  comment: null,
  callback_url: null,
  external_ref: null,
  metadata: null
)
```

