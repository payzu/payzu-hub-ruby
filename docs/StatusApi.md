# PayZuHub::StatusApi

All URIs are relative to *https://api.hub.payzu.com.br/api/v1*

| Method | HTTP request | Description |
| ------ | ------------ | ----------- |
| [**get_status**](StatusApi.md#get_status) | **GET** /status | Saúde do serviço |


## get_status

> <Status> get_status

Saúde do serviço

Não exige credencial. Responde `500` quando o serviço não está saudável.

### Examples

```ruby
require 'time'
require 'payzu-hub'

api_instance = PayZuHub::StatusApi.new

begin
  # Saúde do serviço
  result = api_instance.get_status
  p result
rescue PayZuHub::ApiError => e
  puts "Error when calling StatusApi->get_status: #{e}"
end
```

#### Using the get_status_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<Status>, Integer, Hash)> get_status_with_http_info

```ruby
begin
  # Saúde do serviço
  data, status_code, headers = api_instance.get_status_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <Status>
rescue PayZuHub::ApiError => e
  puts "Error when calling StatusApi->get_status_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

[**Status**](Status.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

