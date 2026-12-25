# PayZuHub::AccountApi

All URIs are relative to *https://api.hub.payzu.com.br/api/v1*

| Method | HTTP request | Description |
| ------ | ------------ | ----------- |
| [**get_account**](AccountApi.md#get_account) | **GET** /transactions/account | Consultar a conta |
| [**get_balance**](AccountApi.md#get_balance) | **GET** /transactions/balance | Consultar saldo |
| [**get_limits**](AccountApi.md#get_limits) | **GET** /transactions/limits | Consultar limites e tarifas |
| [**get_metrics**](AccountApi.md#get_metrics) | **GET** /transactions/metrics | Consultar métricas |
| [**get_statement**](AccountApi.md#get_statement) | **GET** /transactions/statement | Consultar extrato |


## get_account

> <MerchantAccount> get_account

Consultar a conta

Retorna os dados da conta vinculada à credencial: identificador, situação operacional, operações bloqueadas, titular e dados bancários.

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

api_instance = PayZuHub::AccountApi.new

begin
  # Consultar a conta
  result = api_instance.get_account
  p result
rescue PayZuHub::ApiError => e
  puts "Error when calling AccountApi->get_account: #{e}"
end
```

#### Using the get_account_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<MerchantAccount>, Integer, Hash)> get_account_with_http_info

```ruby
begin
  # Consultar a conta
  data, status_code, headers = api_instance.get_account_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <MerchantAccount>
rescue PayZuHub::ApiError => e
  puts "Error when calling AccountApi->get_account_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

[**MerchantAccount**](MerchantAccount.md)

### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_balance

> <Balance> get_balance

Consultar saldo

Escopo: `STATEMENT_READ`.  Saldo disponível e bloqueado. `available` é o total das linhas do extrato.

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

api_instance = PayZuHub::AccountApi.new

begin
  # Consultar saldo
  result = api_instance.get_balance
  p result
rescue PayZuHub::ApiError => e
  puts "Error when calling AccountApi->get_balance: #{e}"
end
```

#### Using the get_balance_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<Balance>, Integer, Hash)> get_balance_with_http_info

```ruby
begin
  # Consultar saldo
  data, status_code, headers = api_instance.get_balance_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <Balance>
rescue PayZuHub::ApiError => e
  puts "Error when calling AccountApi->get_balance_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

[**Balance**](Balance.md)

### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_limits

> <AccountLimits> get_limits

Consultar limites e tarifas

Escopo: `STATEMENT_READ`.  Limites, tarifas e tetos diários vigentes para a conta, já resolvidos. Valores em centavos e percentuais em basis points.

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

api_instance = PayZuHub::AccountApi.new

begin
  # Consultar limites e tarifas
  result = api_instance.get_limits
  p result
rescue PayZuHub::ApiError => e
  puts "Error when calling AccountApi->get_limits: #{e}"
end
```

#### Using the get_limits_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<AccountLimits>, Integer, Hash)> get_limits_with_http_info

```ruby
begin
  # Consultar limites e tarifas
  data, status_code, headers = api_instance.get_limits_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <AccountLimits>
rescue PayZuHub::ApiError => e
  puts "Error when calling AccountApi->get_limits_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

[**AccountLimits**](AccountLimits.md)

### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_metrics

> <AccountMetrics> get_metrics(opts)

Consultar métricas

Escopo: `STATEMENT_READ`.  Números do período: cobranças, conversão, estornos, contestações, saques, depósitos e tarifas. Calculado a cada chamada, sem cache.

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

api_instance = PayZuHub::AccountApi.new
opts = {
  date_from: '2026-09-01', # String | Início do período. Sem `dateFrom` e `dateTo`, vale os últimos 30 dias.
  date_to: '2026-09-30' # String | Fim do período. ISO 8601 ou `AAAA-MM-DD`.
}

begin
  # Consultar métricas
  result = api_instance.get_metrics(opts)
  p result
rescue PayZuHub::ApiError => e
  puts "Error when calling AccountApi->get_metrics: #{e}"
end
```

#### Using the get_metrics_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<AccountMetrics>, Integer, Hash)> get_metrics_with_http_info(opts)

```ruby
begin
  # Consultar métricas
  data, status_code, headers = api_instance.get_metrics_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <AccountMetrics>
rescue PayZuHub::ApiError => e
  puts "Error when calling AccountApi->get_metrics_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **date_from** | **String** | Início do período. Sem &#x60;dateFrom&#x60; e &#x60;dateTo&#x60;, vale os últimos 30 dias. | [optional] |
| **date_to** | **String** | Fim do período. ISO 8601 ou &#x60;AAAA-MM-DD&#x60;. | [optional] |

### Return type

[**AccountMetrics**](AccountMetrics.md)

### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_statement

> <Statement> get_statement(opts)

Consultar extrato

Escopo: `STATEMENT_READ`.  Lançamentos que mexeram no saldo disponível, paginados por cursor. Cada linha é um lançamento, não uma operação: a cobrança paga entra já sem a tarifa e o saque entra como reserva de `amount + serviceFee`. Os filtros valem juntos, e parâmetro desconhecido responde `400`.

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

api_instance = PayZuHub::AccountApi.new
opts = {
  limit: 789, # Integer | Itens por página, de 1 a 100.
  cursor: 'cursor_example', # String | `nextCursor` da página anterior.
  date_from: 'date_from_example', # String | Início do período, sobre a data de criação. ISO 8601 ou `AAAA-MM-DD`; data sem hora, ou instante exatamente à meia-noite UTC, vale o dia inteiro no horário de Brasília.
  date_to: 'date_to_example', # String | Fim do período, sobre a data de criação. ISO 8601 ou `AAAA-MM-DD`; data sem hora, ou instante exatamente à meia-noite UTC, vale o dia inteiro no horário de Brasília.
  amount: 789, # Integer | Valor em centavos, sem sinal. Casa a entrada e a saída desse valor, e também o valor bruto da operação.
  end_to_end_id: 'end_to_end_id_example', # String | End-to-end do Pix.
  document: 'document_example', # String | Documento de quem pagou; pontuação é ignorada. Nas saídas, busca na chave de destino.
  name: 'name_example', # String | A partir de 2 caracteres, sem diferenciar maiúsculas. Nome de quem pagou nas entradas, chave nas saídas.
  status: 'PROCESSING', # String | `PROCESSING`, `SETTLED` e `RETURNED` filtram pelo `status` da linha e trazem só as linhas com esse valor: em andamento, concluída, ou recusada ou cancelada, com o valor de volta ao saldo. Só linhas de saque, de pagamento de QR Code, de estorno e de transferência têm `status`. Com eles, a página pode vir com menos itens que o `limit`, ou vazia, e ainda trazer `nextCursor`. Os outros cinco filtram pelo estado da operação de origem, não pelo `status` da linha, e trazem todas as linhas dela. `PENDING`: cobrança aguardando pagamento ou saque sem desfecho. `COMPLETED`: cobrança paga, saque pago ou Pix recebido. `CANCELED`: cobrança vencida ou saque recusado. `REFUNDED`: cobrança com estorno concluído. `WAITING_FOR_REFUND`: cobrança com estorno em andamento. Com estes cinco, linhas de transferência e de contestação ficam de fora.
  sort_by: 'postedAt', # String | Campo de ordenação.
  sort_direction: 'asc' # String | Direção da ordenação.
}

begin
  # Consultar extrato
  result = api_instance.get_statement(opts)
  p result
rescue PayZuHub::ApiError => e
  puts "Error when calling AccountApi->get_statement: #{e}"
end
```

#### Using the get_statement_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<Statement>, Integer, Hash)> get_statement_with_http_info(opts)

```ruby
begin
  # Consultar extrato
  data, status_code, headers = api_instance.get_statement_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <Statement>
rescue PayZuHub::ApiError => e
  puts "Error when calling AccountApi->get_statement_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **limit** | **Integer** | Itens por página, de 1 a 100. | [optional] |
| **cursor** | **String** | &#x60;nextCursor&#x60; da página anterior. | [optional] |
| **date_from** | **String** | Início do período, sobre a data de criação. ISO 8601 ou &#x60;AAAA-MM-DD&#x60;; data sem hora, ou instante exatamente à meia-noite UTC, vale o dia inteiro no horário de Brasília. | [optional] |
| **date_to** | **String** | Fim do período, sobre a data de criação. ISO 8601 ou &#x60;AAAA-MM-DD&#x60;; data sem hora, ou instante exatamente à meia-noite UTC, vale o dia inteiro no horário de Brasília. | [optional] |
| **amount** | **Integer** | Valor em centavos, sem sinal. Casa a entrada e a saída desse valor, e também o valor bruto da operação. | [optional] |
| **end_to_end_id** | **String** | End-to-end do Pix. | [optional] |
| **document** | **String** | Documento de quem pagou; pontuação é ignorada. Nas saídas, busca na chave de destino. | [optional] |
| **name** | **String** | A partir de 2 caracteres, sem diferenciar maiúsculas. Nome de quem pagou nas entradas, chave nas saídas. | [optional] |
| **status** | **String** | &#x60;PROCESSING&#x60;, &#x60;SETTLED&#x60; e &#x60;RETURNED&#x60; filtram pelo &#x60;status&#x60; da linha e trazem só as linhas com esse valor: em andamento, concluída, ou recusada ou cancelada, com o valor de volta ao saldo. Só linhas de saque, de pagamento de QR Code, de estorno e de transferência têm &#x60;status&#x60;. Com eles, a página pode vir com menos itens que o &#x60;limit&#x60;, ou vazia, e ainda trazer &#x60;nextCursor&#x60;. Os outros cinco filtram pelo estado da operação de origem, não pelo &#x60;status&#x60; da linha, e trazem todas as linhas dela. &#x60;PENDING&#x60;: cobrança aguardando pagamento ou saque sem desfecho. &#x60;COMPLETED&#x60;: cobrança paga, saque pago ou Pix recebido. &#x60;CANCELED&#x60;: cobrança vencida ou saque recusado. &#x60;REFUNDED&#x60;: cobrança com estorno concluído. &#x60;WAITING_FOR_REFUND&#x60;: cobrança com estorno em andamento. Com estes cinco, linhas de transferência e de contestação ficam de fora. | [optional] |
| **sort_by** | **String** | Campo de ordenação. | [optional] |
| **sort_direction** | **String** | Direção da ordenação. | [optional] |

### Return type

[**Statement**](Statement.md)

### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

