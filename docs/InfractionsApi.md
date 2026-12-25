# PayZuHub::InfractionsApi

All URIs are relative to *https://api.hub.payzu.com.br/api/v1*

| Method | HTTP request | Description |
| ------ | ------------ | ----------- |
| [**get_infraction**](InfractionsApi.md#get_infraction) | **GET** /transactions/infractions/{protocol} | Consultar contestação MED |
| [**get_infractions**](InfractionsApi.md#get_infractions) | **GET** /transactions/infractions | Listar contestações MED |


## get_infraction

> <Infraction> get_infraction(protocol)

Consultar contestação MED

Escopo: `INFRACTION_READ`.  Contestação pelo protocolo, que vem no webhook `INFRACTION_OPENED`.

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

api_instance = PayZuHub::InfractionsApi.new
protocol = 'b1c2d3e4-5f60-4a7b-8c9d-0e1f2a3b4c5d' # String | Protocolo da contestação.

begin
  # Consultar contestação MED
  result = api_instance.get_infraction(protocol)
  p result
rescue PayZuHub::ApiError => e
  puts "Error when calling InfractionsApi->get_infraction: #{e}"
end
```

#### Using the get_infraction_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<Infraction>, Integer, Hash)> get_infraction_with_http_info(protocol)

```ruby
begin
  # Consultar contestação MED
  data, status_code, headers = api_instance.get_infraction_with_http_info(protocol)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <Infraction>
rescue PayZuHub::ApiError => e
  puts "Error when calling InfractionsApi->get_infraction_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **protocol** | **String** | Protocolo da contestação. |  |

### Return type

[**Infraction**](Infraction.md)

### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_infractions

> <InfractionList> get_infractions(opts)

Listar contestações MED

Escopo: `INFRACTION_READ`.  Contestações abertas contra a conta, da mais recente para a mais antiga pela data de abertura, paginadas por cursor. A resposta a uma contestação é feita no painel.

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

api_instance = PayZuHub::InfractionsApi.new
opts = {
  limit: 789, # Integer | Itens por página, de 1 a 100.
  cursor: 'cursor_example', # String | `nextCursor` da página anterior.
  date_from: 'date_from_example', # String | Início do período, sobre a data de abertura. ISO 8601 ou `AAAA-MM-DD`; data sem hora, ou instante exatamente à meia-noite UTC, vale o dia inteiro no horário de Brasília.
  date_to: 'date_to_example', # String | Fim do período, sobre a data de abertura. ISO 8601 ou `AAAA-MM-DD`; data sem hora, ou instante exatamente à meia-noite UTC, vale o dia inteiro no horário de Brasília.
  status: 'OPEN', # String | Um estado exato. Com `status`, o `open` é ignorado.
  open: true, # Boolean | `true` traz só as que ainda correm: todo estado que não é `CLOSED` nem `CANCELLED`.
  type: 'REFUND_REQUEST', # String | Motivo alegado.
  analysis_result: 'AGREED', # String | Desfecho.
  sort_direction: 'asc' # String | O sentido da ordem pela data da lista: `desc` (padrão) do mais recente para o mais antigo, `asc` do mais antigo para o mais recente. O desempate é pelo identificador, no mesmo sentido.
}

begin
  # Listar contestações MED
  result = api_instance.get_infractions(opts)
  p result
rescue PayZuHub::ApiError => e
  puts "Error when calling InfractionsApi->get_infractions: #{e}"
end
```

#### Using the get_infractions_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<InfractionList>, Integer, Hash)> get_infractions_with_http_info(opts)

```ruby
begin
  # Listar contestações MED
  data, status_code, headers = api_instance.get_infractions_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <InfractionList>
rescue PayZuHub::ApiError => e
  puts "Error when calling InfractionsApi->get_infractions_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **limit** | **Integer** | Itens por página, de 1 a 100. | [optional] |
| **cursor** | **String** | &#x60;nextCursor&#x60; da página anterior. | [optional] |
| **date_from** | **String** | Início do período, sobre a data de abertura. ISO 8601 ou &#x60;AAAA-MM-DD&#x60;; data sem hora, ou instante exatamente à meia-noite UTC, vale o dia inteiro no horário de Brasília. | [optional] |
| **date_to** | **String** | Fim do período, sobre a data de abertura. ISO 8601 ou &#x60;AAAA-MM-DD&#x60;; data sem hora, ou instante exatamente à meia-noite UTC, vale o dia inteiro no horário de Brasília. | [optional] |
| **status** | **String** | Um estado exato. Com &#x60;status&#x60;, o &#x60;open&#x60; é ignorado. | [optional] |
| **open** | **Boolean** | &#x60;true&#x60; traz só as que ainda correm: todo estado que não é &#x60;CLOSED&#x60; nem &#x60;CANCELLED&#x60;. | [optional] |
| **type** | **String** | Motivo alegado. | [optional] |
| **analysis_result** | **String** | Desfecho. | [optional] |
| **sort_direction** | **String** | O sentido da ordem pela data da lista: &#x60;desc&#x60; (padrão) do mais recente para o mais antigo, &#x60;asc&#x60; do mais antigo para o mais recente. O desempate é pelo identificador, no mesmo sentido. | [optional] |

### Return type

[**InfractionList**](InfractionList.md)

### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

