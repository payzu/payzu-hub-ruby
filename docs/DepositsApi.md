# PayZuHub::DepositsApi

All URIs are relative to *https://api.hub.payzu.com.br/api/v1*

| Method | HTTP request | Description |
| ------ | ------------ | ----------- |
| [**get_deposit**](DepositsApi.md#get_deposit) | **GET** /transactions/deposit/{depositId} | Consultar depósito |
| [**get_deposit_receipt**](DepositsApi.md#get_deposit_receipt) | **GET** /transactions/deposit/{depositId}/receipt | Comprovante do depósito |
| [**get_deposits**](DepositsApi.md#get_deposits) | **GET** /transactions/deposit | Listar depósitos |
| [**post_deposit_refund**](DepositsApi.md#post_deposit_refund) | **POST** /transactions/deposit/{depositId}/refund | Devolver depósito |


## get_deposit

> <Deposit> get_deposit(deposit_id)

Consultar depósito

Escopo: `DEPOSIT_READ`.  Pix recebido numa chave da conta sem cobrança. O `id` vem no webhook `DEPOSIT_RECEIVED`.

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

api_instance = PayZuHub::DepositsApi.new
deposit_id = 'cmu4a1b2c000001s6xyz98765' # String | Identificador do depósito.

begin
  # Consultar depósito
  result = api_instance.get_deposit(deposit_id)
  p result
rescue PayZuHub::ApiError => e
  puts "Error when calling DepositsApi->get_deposit: #{e}"
end
```

#### Using the get_deposit_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<Deposit>, Integer, Hash)> get_deposit_with_http_info(deposit_id)

```ruby
begin
  # Consultar depósito
  data, status_code, headers = api_instance.get_deposit_with_http_info(deposit_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <Deposit>
rescue PayZuHub::ApiError => e
  puts "Error when calling DepositsApi->get_deposit_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **deposit_id** | **String** | Identificador do depósito. |  |

### Return type

[**Deposit**](Deposit.md)

### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_deposit_receipt

> <Receipt> get_deposit_receipt(deposit_id)

Comprovante do depósito

Escopo: `DEPOSIT_READ`.  PDF do comprovante, em base64.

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

api_instance = PayZuHub::DepositsApi.new
deposit_id = 'cmu4a1b2c000001s6xyz98765' # String | Identificador do depósito.

begin
  # Comprovante do depósito
  result = api_instance.get_deposit_receipt(deposit_id)
  p result
rescue PayZuHub::ApiError => e
  puts "Error when calling DepositsApi->get_deposit_receipt: #{e}"
end
```

#### Using the get_deposit_receipt_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<Receipt>, Integer, Hash)> get_deposit_receipt_with_http_info(deposit_id)

```ruby
begin
  # Comprovante do depósito
  data, status_code, headers = api_instance.get_deposit_receipt_with_http_info(deposit_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <Receipt>
rescue PayZuHub::ApiError => e
  puts "Error when calling DepositsApi->get_deposit_receipt_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **deposit_id** | **String** | Identificador do depósito. |  |

### Return type

[**Receipt**](Receipt.md)

### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_deposits

> <DepositList> get_deposits(opts)

Listar depósitos

Escopo: `DEPOSIT_READ`.  Pix recebidos nas chaves da conta sem cobrança, do mais recente para o mais antigo pela data do recebimento, paginados por cursor. Cada item tem a forma da consulta do depósito.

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

api_instance = PayZuHub::DepositsApi.new
opts = {
  limit: 789, # Integer | Itens por página, de 1 a 100.
  cursor: 'cursor_example', # String | `nextCursor` da página anterior.
  end_to_end_id: 'end_to_end_id_example', # String | Identificador end-to-end do Pix, exato.
  date_from: 'date_from_example', # String | Início do período, sobre a data do recebimento. ISO 8601 ou `AAAA-MM-DD`; data sem hora, ou instante exatamente à meia-noite UTC, vale o dia inteiro no horário de Brasília.
  date_to: 'date_to_example', # String | Fim do período, sobre a data do recebimento. ISO 8601 ou `AAAA-MM-DD`; data sem hora, ou instante exatamente à meia-noite UTC, vale o dia inteiro no horário de Brasília.
  sort_direction: 'asc' # String | O sentido da ordem pela data da lista: `desc` (padrão) do mais recente para o mais antigo, `asc` do mais antigo para o mais recente. O desempate é pelo identificador, no mesmo sentido.
}

begin
  # Listar depósitos
  result = api_instance.get_deposits(opts)
  p result
rescue PayZuHub::ApiError => e
  puts "Error when calling DepositsApi->get_deposits: #{e}"
end
```

#### Using the get_deposits_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<DepositList>, Integer, Hash)> get_deposits_with_http_info(opts)

```ruby
begin
  # Listar depósitos
  data, status_code, headers = api_instance.get_deposits_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <DepositList>
rescue PayZuHub::ApiError => e
  puts "Error when calling DepositsApi->get_deposits_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **limit** | **Integer** | Itens por página, de 1 a 100. | [optional] |
| **cursor** | **String** | &#x60;nextCursor&#x60; da página anterior. | [optional] |
| **end_to_end_id** | **String** | Identificador end-to-end do Pix, exato. | [optional] |
| **date_from** | **String** | Início do período, sobre a data do recebimento. ISO 8601 ou &#x60;AAAA-MM-DD&#x60;; data sem hora, ou instante exatamente à meia-noite UTC, vale o dia inteiro no horário de Brasília. | [optional] |
| **date_to** | **String** | Fim do período, sobre a data do recebimento. ISO 8601 ou &#x60;AAAA-MM-DD&#x60;; data sem hora, ou instante exatamente à meia-noite UTC, vale o dia inteiro no horário de Brasília. | [optional] |
| **sort_direction** | **String** | O sentido da ordem pela data da lista: &#x60;desc&#x60; (padrão) do mais recente para o mais antigo, &#x60;asc&#x60; do mais antigo para o mais recente. O desempate é pelo identificador, no mesmo sentido. | [optional] |

### Return type

[**DepositList**](DepositList.md)

### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## post_deposit_refund

> <DepositRefunded> post_deposit_refund(deposit_id, opts)

Devolver depósito

Escopo: `REFUND`.  Devolve ao pagador um Pix recebido sem cobrança. A TED recebida não aceita devolução: o pedido responde `422` `REFUND_TED_NOT_SUPPORTED`, ou `DEPOSIT_BLOCKED` se o depósito estiver retido. Liberar o depósito e pedir de novo vale só para o Pix: a TED liberada segue recusada com `REFUND_TED_NOT_SUPPORTED`. Sem corpo ou sem `amount`, devolve o que resta. Corpo que não é JSON válido responde `400` `SCHEMA_MALFORMED_BODY`, e campo diferente de `amount` responde `400` `SCHEMA_INVALID`. A tarifa de estorno é somada por cima. Uma devolução de cada vez, e nenhuma enquanto o depósito estiver retido; o desfecho chega pelos webhooks `REFUND_COMPLETED` ou `REFUND_FAILED`, com `depositId`. Com `Idempotency-Key`, repetir o pedido depois de um `502` ou de um tempo esgotado devolve a mesma tentativa, sem uma segunda devolução.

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

api_instance = PayZuHub::DepositsApi.new
deposit_id = 'cmu4a1b2c000001s6xyz98765' # String | Identificador do depósito.
opts = {
  idempotency_key: '5f0c1d2e-8a7b-4c3d-9e1f-2a3b4c5d6e7f', # String | Valor único por pedido de devolução, de 1 a 255 caracteres ASCII visíveis, sem espaço. Repetir a chave com o mesmo pedido (o mesmo depósito e o mesmo `amount`, ou de novo sem `amount`) devolve a tentativa original no estado em que está, sem novo envio ao banco; com outro pedido, `409`. Vale por conta, sem expiração. Sem a chave, o pedido ainda é aceito, e a resposta traz `Deprecation` e `Sunset`; a partir de 1º de fevereiro de 2027, sem ela a resposta é `400 REFUND_MISSING_IDEMPOTENCY_KEY`. Se a operação da chave foi recusada, a repetição responde `409 REFUND_ALREADY_REFUSED`, e tentar de novo pede outra chave.
  create_refund: PayZuHub::CreateRefund.new # CreateRefund | 
}

begin
  # Devolver depósito
  result = api_instance.post_deposit_refund(deposit_id, opts)
  p result
rescue PayZuHub::ApiError => e
  puts "Error when calling DepositsApi->post_deposit_refund: #{e}"
end
```

#### Using the post_deposit_refund_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<DepositRefunded>, Integer, Hash)> post_deposit_refund_with_http_info(deposit_id, opts)

```ruby
begin
  # Devolver depósito
  data, status_code, headers = api_instance.post_deposit_refund_with_http_info(deposit_id, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <DepositRefunded>
rescue PayZuHub::ApiError => e
  puts "Error when calling DepositsApi->post_deposit_refund_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **deposit_id** | **String** | Identificador do depósito. |  |
| **idempotency_key** | **String** | Valor único por pedido de devolução, de 1 a 255 caracteres ASCII visíveis, sem espaço. Repetir a chave com o mesmo pedido (o mesmo depósito e o mesmo &#x60;amount&#x60;, ou de novo sem &#x60;amount&#x60;) devolve a tentativa original no estado em que está, sem novo envio ao banco; com outro pedido, &#x60;409&#x60;. Vale por conta, sem expiração. Sem a chave, o pedido ainda é aceito, e a resposta traz &#x60;Deprecation&#x60; e &#x60;Sunset&#x60;; a partir de 1º de fevereiro de 2027, sem ela a resposta é &#x60;400 REFUND_MISSING_IDEMPOTENCY_KEY&#x60;. Se a operação da chave foi recusada, a repetição responde &#x60;409 REFUND_ALREADY_REFUSED&#x60;, e tentar de novo pede outra chave. | [optional] |
| **create_refund** | [**CreateRefund**](CreateRefund.md) |  | [optional] |

### Return type

[**DepositRefunded**](DepositRefunded.md)

### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

