# PayZuHub::WithdrawalsApi

All URIs are relative to *https://api.hub.payzu.com.br/api/v1*

| Method | HTTP request | Description |
| ------ | ------------ | ----------- |
| [**get_withdraw**](WithdrawalsApi.md#get_withdraw) | **GET** /transactions/withdraw/{withdrawId} | Consultar saque |
| [**get_withdraw_receipt**](WithdrawalsApi.md#get_withdraw_receipt) | **GET** /transactions/withdraw/{withdrawId}/receipt | Comprovante do saque |
| [**get_withdraws**](WithdrawalsApi.md#get_withdraws) | **GET** /transactions/withdraw | Listar saques |
| [**post_withdraw**](WithdrawalsApi.md#post_withdraw) | **POST** /transactions/withdraw | Sacar para chave Pix |


## get_withdraw

> <WithdrawDetail> get_withdraw(withdraw_id)

Consultar saque

Escopo: `WITHDRAW_READ`.  Saque ou pagamento de QR Code, com o ciclo completo. Aceita o `id` do saque e o `withdrawId` dos webhooks.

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

api_instance = PayZuHub::WithdrawalsApi.new
withdraw_id = 'P20261005114011R4D8TN2WQZC127431' # String | Identificador do saque ou do pagamento de QR Code.

begin
  # Consultar saque
  result = api_instance.get_withdraw(withdraw_id)
  p result
rescue PayZuHub::ApiError => e
  puts "Error when calling WithdrawalsApi->get_withdraw: #{e}"
end
```

#### Using the get_withdraw_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<WithdrawDetail>, Integer, Hash)> get_withdraw_with_http_info(withdraw_id)

```ruby
begin
  # Consultar saque
  data, status_code, headers = api_instance.get_withdraw_with_http_info(withdraw_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <WithdrawDetail>
rescue PayZuHub::ApiError => e
  puts "Error when calling WithdrawalsApi->get_withdraw_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **withdraw_id** | **String** | Identificador do saque ou do pagamento de QR Code. |  |

### Return type

[**WithdrawDetail**](WithdrawDetail.md)

### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_withdraw_receipt

> <Receipt> get_withdraw_receipt(withdraw_id)

Comprovante do saque

Escopo: `WITHDRAW_READ`.  PDF do comprovante, em base64. Só para saque `CONFIRMED`.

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

api_instance = PayZuHub::WithdrawalsApi.new
withdraw_id = 'P20261005114011R4D8TN2WQZC127431' # String | Identificador do saque ou do pagamento de QR Code.

begin
  # Comprovante do saque
  result = api_instance.get_withdraw_receipt(withdraw_id)
  p result
rescue PayZuHub::ApiError => e
  puts "Error when calling WithdrawalsApi->get_withdraw_receipt: #{e}"
end
```

#### Using the get_withdraw_receipt_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<Receipt>, Integer, Hash)> get_withdraw_receipt_with_http_info(withdraw_id)

```ruby
begin
  # Comprovante do saque
  data, status_code, headers = api_instance.get_withdraw_receipt_with_http_info(withdraw_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <Receipt>
rescue PayZuHub::ApiError => e
  puts "Error when calling WithdrawalsApi->get_withdraw_receipt_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **withdraw_id** | **String** | Identificador do saque ou do pagamento de QR Code. |  |

### Return type

[**Receipt**](Receipt.md)

### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_withdraws

> <WithdrawList> get_withdraws(opts)

Listar saques

Escopo: `WITHDRAW_READ`.  Saques e pagamentos de QR Code da conta, do mais recente para o mais antigo, paginados por cursor. A chave de destino vem mascarada.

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

api_instance = PayZuHub::WithdrawalsApi.new
opts = {
  limit: 789, # Integer | Itens por página, de 1 a 100.
  cursor: 'cursor_example', # String | `nextCursor` da página anterior.
  status: 'PROCESSING', # String | Estado da operação: `PROCESSING`, `CONFIRMED` ou `FAILED`.
  date_from: 'date_from_example', # String | Início do período, sobre a data de criação. ISO 8601 ou `AAAA-MM-DD`; data sem hora, ou instante exatamente à meia-noite UTC, vale o dia inteiro no horário de Brasília.
  date_to: 'date_to_example', # String | Fim do período, sobre a data de criação. ISO 8601 ou `AAAA-MM-DD`; data sem hora, ou instante exatamente à meia-noite UTC, vale o dia inteiro no horário de Brasília.
  end_to_end_id: 'end_to_end_id_example', # String | Identificador end-to-end do Pix, exato.
  date_field: 'createdAt', # String | A data que o período (`dateFrom`/`dateTo`) e a ordem usam: `createdAt` (padrão), o pedido; ou `confirmedAt`, a chegada do dinheiro ao destino. Com `confirmedAt` só vêm saques confirmados, mesmo sem período: o que falhou ou ainda está a caminho não tem a data.
  sort_direction: 'asc' # String | O sentido da ordem pela data da lista: `desc` (padrão) do mais recente para o mais antigo, `asc` do mais antigo para o mais recente. O desempate é pelo identificador, no mesmo sentido.
}

begin
  # Listar saques
  result = api_instance.get_withdraws(opts)
  p result
rescue PayZuHub::ApiError => e
  puts "Error when calling WithdrawalsApi->get_withdraws: #{e}"
end
```

#### Using the get_withdraws_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<WithdrawList>, Integer, Hash)> get_withdraws_with_http_info(opts)

```ruby
begin
  # Listar saques
  data, status_code, headers = api_instance.get_withdraws_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <WithdrawList>
rescue PayZuHub::ApiError => e
  puts "Error when calling WithdrawalsApi->get_withdraws_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **limit** | **Integer** | Itens por página, de 1 a 100. | [optional] |
| **cursor** | **String** | &#x60;nextCursor&#x60; da página anterior. | [optional] |
| **status** | **String** | Estado da operação: &#x60;PROCESSING&#x60;, &#x60;CONFIRMED&#x60; ou &#x60;FAILED&#x60;. | [optional] |
| **date_from** | **String** | Início do período, sobre a data de criação. ISO 8601 ou &#x60;AAAA-MM-DD&#x60;; data sem hora, ou instante exatamente à meia-noite UTC, vale o dia inteiro no horário de Brasília. | [optional] |
| **date_to** | **String** | Fim do período, sobre a data de criação. ISO 8601 ou &#x60;AAAA-MM-DD&#x60;; data sem hora, ou instante exatamente à meia-noite UTC, vale o dia inteiro no horário de Brasília. | [optional] |
| **end_to_end_id** | **String** | Identificador end-to-end do Pix, exato. | [optional] |
| **date_field** | **String** | A data que o período (&#x60;dateFrom&#x60;/&#x60;dateTo&#x60;) e a ordem usam: &#x60;createdAt&#x60; (padrão), o pedido; ou &#x60;confirmedAt&#x60;, a chegada do dinheiro ao destino. Com &#x60;confirmedAt&#x60; só vêm saques confirmados, mesmo sem período: o que falhou ou ainda está a caminho não tem a data. | [optional] |
| **sort_direction** | **String** | O sentido da ordem pela data da lista: &#x60;desc&#x60; (padrão) do mais recente para o mais antigo, &#x60;asc&#x60; do mais antigo para o mais recente. O desempate é pelo identificador, no mesmo sentido. | [optional] |

### Return type

[**WithdrawList**](WithdrawList.md)

### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## post_withdraw

> <Withdraw> post_withdraw(create_withdraw, opts)

Sacar para chave Pix

Escopo: `WITHDRAW`.  Envia dinheiro da conta para uma chave Pix. `amount` é o que chega; a tarifa é somada por cima e debitada junto. A resposta `201` não é dinheiro entregue: a confirmação vem pelo webhook `WITHDRAW_COMPLETED` e a falha por `WITHDRAW_FAILED`. Cota: 5 por minuto por credencial e 10 por conta, somados com pagamento de QR Code e estorno.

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

api_instance = PayZuHub::WithdrawalsApi.new
create_withdraw = PayZuHub::CreateWithdraw.new({amount: 3.56, pix_key: 'pix_key_example'}) # CreateWithdraw | 
opts = {
  idempotency_key: '3d6f0a2b-9c1e-4f7a-8b5d-2e4c6a8f0b1d' # String | Valor único por operação, de 1 a 255 caracteres ASCII visíveis, sem espaço. Repetir a chave com o mesmo valor e destino retorna a operação original; com outro valor ou destino, `409`. `comment`, `callbackUrl`, `externalRef` e `metadata` ficam fora da comparação. Vale por conta, sem expiração. Sem a chave, o pedido ainda é aceito, e a resposta traz `Deprecation` e `Sunset`; a partir de 1º de fevereiro de 2027, sem ela a resposta é `400 WITHDRAW_MISSING_IDEMPOTENCY_KEY`. Se a operação da chave foi recusada, a repetição responde `409 WITHDRAW_ALREADY_REFUSED`, e tentar de novo pede outra chave.
}

begin
  # Sacar para chave Pix
  result = api_instance.post_withdraw(create_withdraw, opts)
  p result
rescue PayZuHub::ApiError => e
  puts "Error when calling WithdrawalsApi->post_withdraw: #{e}"
end
```

#### Using the post_withdraw_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<Withdraw>, Integer, Hash)> post_withdraw_with_http_info(create_withdraw, opts)

```ruby
begin
  # Sacar para chave Pix
  data, status_code, headers = api_instance.post_withdraw_with_http_info(create_withdraw, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <Withdraw>
rescue PayZuHub::ApiError => e
  puts "Error when calling WithdrawalsApi->post_withdraw_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **create_withdraw** | [**CreateWithdraw**](CreateWithdraw.md) |  |  |
| **idempotency_key** | **String** | Valor único por operação, de 1 a 255 caracteres ASCII visíveis, sem espaço. Repetir a chave com o mesmo valor e destino retorna a operação original; com outro valor ou destino, &#x60;409&#x60;. &#x60;comment&#x60;, &#x60;callbackUrl&#x60;, &#x60;externalRef&#x60; e &#x60;metadata&#x60; ficam fora da comparação. Vale por conta, sem expiração. Sem a chave, o pedido ainda é aceito, e a resposta traz &#x60;Deprecation&#x60; e &#x60;Sunset&#x60;; a partir de 1º de fevereiro de 2027, sem ela a resposta é &#x60;400 WITHDRAW_MISSING_IDEMPOTENCY_KEY&#x60;. Se a operação da chave foi recusada, a repetição responde &#x60;409 WITHDRAW_ALREADY_REFUSED&#x60;, e tentar de novo pede outra chave. | [optional] |

### Return type

[**Withdraw**](Withdraw.md)

### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

