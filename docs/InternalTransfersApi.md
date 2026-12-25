# PayZuHub::InternalTransfersApi

All URIs are relative to *https://api.hub.payzu.com.br/api/v1*

| Method | HTTP request | Description |
| ------ | ------------ | ----------- |
| [**get_internal_transfer**](InternalTransfersApi.md#get_internal_transfer) | **GET** /transactions/internal-transfer/{transferId} | Consultar transferência |
| [**get_internal_transfer_receipt**](InternalTransfersApi.md#get_internal_transfer_receipt) | **GET** /transactions/internal-transfer/{transferId}/receipt | Comprovante da transferência |
| [**get_internal_transfers**](InternalTransfersApi.md#get_internal_transfers) | **GET** /transactions/internal-transfer | Listar transferências |
| [**post_internal_transfer**](InternalTransfersApi.md#post_internal_transfer) | **POST** /transactions/internal-transfer | Transferir para outra conta PayZu |


## get_internal_transfer

> <InternalTransfer> get_internal_transfer(transfer_id)

Consultar transferência

Escopo: `INTERNAL_TRANSFER_READ`.  Transferência enviada ou recebida. Aceita o `id` da transferência e o `transferId` dos webhooks. A recebida que não está `CONFIRMED` responde `404`.

### Examples

```ruby
require 'time'
require 'payzu-hub'
# setup authorization
PayZuHub.configure do |config|
  # Configure HTTP basic authorization: BasicAuth
  config.username = 'YOUR USERNAME'
  config.password = 'YOUR PASSWORD'

  # Configure Bearer authorization: BearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = PayZuHub::InternalTransfersApi.new
transfer_id = 'P20261005120244L9G3VH6KMAC127431' # String | Identificador da transferência.

begin
  # Consultar transferência
  result = api_instance.get_internal_transfer(transfer_id)
  p result
rescue PayZuHub::ApiError => e
  puts "Error when calling InternalTransfersApi->get_internal_transfer: #{e}"
end
```

#### Using the get_internal_transfer_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<InternalTransfer>, Integer, Hash)> get_internal_transfer_with_http_info(transfer_id)

```ruby
begin
  # Consultar transferência
  data, status_code, headers = api_instance.get_internal_transfer_with_http_info(transfer_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <InternalTransfer>
rescue PayZuHub::ApiError => e
  puts "Error when calling InternalTransfersApi->get_internal_transfer_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **transfer_id** | **String** | Identificador da transferência. |  |

### Return type

[**InternalTransfer**](InternalTransfer.md)

### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_internal_transfer_receipt

> <Receipt> get_internal_transfer_receipt(transfer_id)

Comprovante da transferência

Escopo: `INTERNAL_TRANSFER_READ`.  PDF do comprovante, em base64. Só para transferência `CONFIRMED`. Não é comprovante de Pix e não tem end-to-end. Para quem recebeu, a que não está `CONFIRMED` responde `404`.

### Examples

```ruby
require 'time'
require 'payzu-hub'
# setup authorization
PayZuHub.configure do |config|
  # Configure HTTP basic authorization: BasicAuth
  config.username = 'YOUR USERNAME'
  config.password = 'YOUR PASSWORD'

  # Configure Bearer authorization: BearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = PayZuHub::InternalTransfersApi.new
transfer_id = 'P20261005120244L9G3VH6KMAC127431' # String | Identificador da transferência.

begin
  # Comprovante da transferência
  result = api_instance.get_internal_transfer_receipt(transfer_id)
  p result
rescue PayZuHub::ApiError => e
  puts "Error when calling InternalTransfersApi->get_internal_transfer_receipt: #{e}"
end
```

#### Using the get_internal_transfer_receipt_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<Receipt>, Integer, Hash)> get_internal_transfer_receipt_with_http_info(transfer_id)

```ruby
begin
  # Comprovante da transferência
  data, status_code, headers = api_instance.get_internal_transfer_receipt_with_http_info(transfer_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <Receipt>
rescue PayZuHub::ApiError => e
  puts "Error when calling InternalTransfersApi->get_internal_transfer_receipt_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **transfer_id** | **String** | Identificador da transferência. |  |

### Return type

[**Receipt**](Receipt.md)

### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_internal_transfers

> <InternalTransferList> get_internal_transfers(opts)

Listar transferências

Escopo: `INTERNAL_TRANSFER_READ`.  Transferências enviadas e recebidas pela conta, da mais recente para a mais antiga, paginadas por cursor. As recebidas só aparecem quando `CONFIRMED`, com qualquer filtro.

### Examples

```ruby
require 'time'
require 'payzu-hub'
# setup authorization
PayZuHub.configure do |config|
  # Configure HTTP basic authorization: BasicAuth
  config.username = 'YOUR USERNAME'
  config.password = 'YOUR PASSWORD'

  # Configure Bearer authorization: BearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = PayZuHub::InternalTransfersApi.new
opts = {
  limit: 789, # Integer | Itens por página, de 1 a 100.
  cursor: 'cursor_example', # String | `nextCursor` da página anterior.
  status: 'AWAITING_APPROVAL', # String | Estado da transferência.
  side: 'SENT', # String | Só um lado: `SENT` ou `RECEIVED`. Sem ele, vêm os dois.
  date_from: 'date_from_example', # String | Início do período, sobre a data de criação. ISO 8601 ou `AAAA-MM-DD`; data sem hora, ou instante exatamente à meia-noite UTC, vale o dia inteiro no horário de Brasília.
  date_to: 'date_to_example', # String | Fim do período, sobre a data de criação. ISO 8601 ou `AAAA-MM-DD`; data sem hora, ou instante exatamente à meia-noite UTC, vale o dia inteiro no horário de Brasília.
  end_to_end_id: 'end_to_end_id_example', # String | Identificador end-to-end do Pix, exato.
  sort_direction: 'asc', # String | O sentido da ordem pela data da lista: `desc` (padrão) do mais recente para o mais antigo, `asc` do mais antigo para o mais recente. O desempate é pelo identificador, no mesmo sentido.
  date_field: 'createdAt' # String | A data que o período (`dateFrom`/`dateTo`) e a ordem usam: `createdAt` (padrão), o pedido; ou `confirmedAt`, a confirmação. Com `confirmedAt` só vêm transferências confirmadas, mesmo sem período: a que não confirmou não tem a data.
}

begin
  # Listar transferências
  result = api_instance.get_internal_transfers(opts)
  p result
rescue PayZuHub::ApiError => e
  puts "Error when calling InternalTransfersApi->get_internal_transfers: #{e}"
end
```

#### Using the get_internal_transfers_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<InternalTransferList>, Integer, Hash)> get_internal_transfers_with_http_info(opts)

```ruby
begin
  # Listar transferências
  data, status_code, headers = api_instance.get_internal_transfers_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <InternalTransferList>
rescue PayZuHub::ApiError => e
  puts "Error when calling InternalTransfersApi->get_internal_transfers_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **limit** | **Integer** | Itens por página, de 1 a 100. | [optional] |
| **cursor** | **String** | &#x60;nextCursor&#x60; da página anterior. | [optional] |
| **status** | **String** | Estado da transferência. | [optional] |
| **side** | **String** | Só um lado: &#x60;SENT&#x60; ou &#x60;RECEIVED&#x60;. Sem ele, vêm os dois. | [optional] |
| **date_from** | **String** | Início do período, sobre a data de criação. ISO 8601 ou &#x60;AAAA-MM-DD&#x60;; data sem hora, ou instante exatamente à meia-noite UTC, vale o dia inteiro no horário de Brasília. | [optional] |
| **date_to** | **String** | Fim do período, sobre a data de criação. ISO 8601 ou &#x60;AAAA-MM-DD&#x60;; data sem hora, ou instante exatamente à meia-noite UTC, vale o dia inteiro no horário de Brasília. | [optional] |
| **end_to_end_id** | **String** | Identificador end-to-end do Pix, exato. | [optional] |
| **sort_direction** | **String** | O sentido da ordem pela data da lista: &#x60;desc&#x60; (padrão) do mais recente para o mais antigo, &#x60;asc&#x60; do mais antigo para o mais recente. O desempate é pelo identificador, no mesmo sentido. | [optional] |
| **date_field** | **String** | A data que o período (&#x60;dateFrom&#x60;/&#x60;dateTo&#x60;) e a ordem usam: &#x60;createdAt&#x60; (padrão), o pedido; ou &#x60;confirmedAt&#x60;, a confirmação. Com &#x60;confirmedAt&#x60; só vêm transferências confirmadas, mesmo sem período: a que não confirmou não tem a data. | [optional] |

### Return type

[**InternalTransferList**](InternalTransferList.md)

### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## post_internal_transfer

> <InternalTransfer> post_internal_transfer(create_internal_transfer, opts)

Transferir para outra conta PayZu

Escopo: `INTERNAL_TRANSFER`.  Move saldo para outra conta PayZu, informada pela agência e pelo número, sem passar pelo Pix. É síncrona: `CONFIRMED` na resposta é dinheiro entregue. A tarifa é somada por cima. Num `502` sem resposta do banco parceiro, ou com recusa temporária, a transferência fica `REQUESTED` e só a mesma `Idempotency-Key` devolve a original; recusa definitiva deixa a transferência `FAILED`. Cota: 5 por minuto por credencial e 10 por conta.

### Examples

```ruby
require 'time'
require 'payzu-hub'
# setup authorization
PayZuHub.configure do |config|
  # Configure HTTP basic authorization: BasicAuth
  config.username = 'YOUR USERNAME'
  config.password = 'YOUR PASSWORD'

  # Configure Bearer authorization: BearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = PayZuHub::InternalTransfersApi.new
create_internal_transfer = PayZuHub::CreateInternalTransfer.new({amount: 3.56, destination_account: PayZuHub::CreateInternalTransferDestinationAccount.new({branch: 'branch_example', number: 'number_example'})}) # CreateInternalTransfer | 
opts = {
  idempotency_key: 'a4b8c2d6-1e3f-4a5b-9c7d-6e8f0a1b2c3d' # String | Valor único por operação, de 1 a 255 caracteres ASCII visíveis, sem espaço. Repetir a chave com o mesmo valor e destino retorna a operação original; com outro valor ou destino, `409`. `comment`, `callbackUrl`, `externalRef` e `metadata` ficam fora da comparação. Vale por conta, sem expiração. Sem a chave, o pedido ainda é aceito, e a resposta traz `Deprecation` e `Sunset`; a partir de 1º de fevereiro de 2027, sem ela a resposta é `400 TRANSFER_MISSING_IDEMPOTENCY_KEY`. Se a operação da chave foi recusada, a repetição responde `409 TRANSFER_ALREADY_REFUSED`, e tentar de novo pede outra chave.
}

begin
  # Transferir para outra conta PayZu
  result = api_instance.post_internal_transfer(create_internal_transfer, opts)
  p result
rescue PayZuHub::ApiError => e
  puts "Error when calling InternalTransfersApi->post_internal_transfer: #{e}"
end
```

#### Using the post_internal_transfer_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<InternalTransfer>, Integer, Hash)> post_internal_transfer_with_http_info(create_internal_transfer, opts)

```ruby
begin
  # Transferir para outra conta PayZu
  data, status_code, headers = api_instance.post_internal_transfer_with_http_info(create_internal_transfer, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <InternalTransfer>
rescue PayZuHub::ApiError => e
  puts "Error when calling InternalTransfersApi->post_internal_transfer_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **create_internal_transfer** | [**CreateInternalTransfer**](CreateInternalTransfer.md) |  |  |
| **idempotency_key** | **String** | Valor único por operação, de 1 a 255 caracteres ASCII visíveis, sem espaço. Repetir a chave com o mesmo valor e destino retorna a operação original; com outro valor ou destino, &#x60;409&#x60;. &#x60;comment&#x60;, &#x60;callbackUrl&#x60;, &#x60;externalRef&#x60; e &#x60;metadata&#x60; ficam fora da comparação. Vale por conta, sem expiração. Sem a chave, o pedido ainda é aceito, e a resposta traz &#x60;Deprecation&#x60; e &#x60;Sunset&#x60;; a partir de 1º de fevereiro de 2027, sem ela a resposta é &#x60;400 TRANSFER_MISSING_IDEMPOTENCY_KEY&#x60;. Se a operação da chave foi recusada, a repetição responde &#x60;409 TRANSFER_ALREADY_REFUSED&#x60;, e tentar de novo pede outra chave. | [optional] |

### Return type

[**InternalTransfer**](InternalTransfer.md)

### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

