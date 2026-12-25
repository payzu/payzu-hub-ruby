# PayZuHub::CreateInternalTransfer

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **amount** | **Integer** | Valor que chega ao destino. A tarifa é somada por cima. Em centavos. |  |
| **destination_account** | [**CreateInternalTransferDestinationAccount**](CreateInternalTransferDestinationAccount.md) | A conta PayZu que recebe, pela agência e pelo número. |  |
| **comment** | **String** | Texto que aparece no comprovante. | [optional] |
| **callback_url** | **String** | URL HTTPS pública que recebe todos os avisos desta operação, além dos endpoints cadastrados. Até 2048 caracteres. Exige o segredo de callback da conta. O aviso &#x60;INTERNAL_TRANSFER_RECEIVED&#x60;, da conta de destino, não vai para ela. | [optional] |
| **external_ref** | **String** | Sua referência para a transferência, retornada na resposta, nas consultas e no aviso &#x60;INTERNAL_TRANSFER_SENT&#x60;. Não é única: repetir a referência em outro pedido cria outra transferência. A conta de destino não a vê. | [optional] |
| **metadata** | **Hash&lt;String, Object&gt;** | Objeto livre, retornado como veio na resposta, nas consultas e no aviso &#x60;INTERNAL_TRANSFER_SENT&#x60;. Até 20 chaves e 4 KB. A conta de destino não o vê. | [optional] |

## Example

```ruby
require 'payzu-hub'

instance = PayZuHub::CreateInternalTransfer.new(
  amount: null,
  destination_account: null,
  comment: null,
  callback_url: null,
  external_ref: null,
  metadata: null
)
```

