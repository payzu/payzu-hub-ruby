# PayZuHub::AuthenticationApi

All URIs are relative to *https://api.hub.payzu.com.br/api/v1*

| Method | HTTP request | Description |
| ------ | ------------ | ----------- |
| [**post_oauth_token**](AuthenticationApi.md#post_oauth_token) | **POST** /oauth/token | Obter token de acesso |


## post_oauth_token

> <OAuthToken> post_oauth_token(o_auth_token_request)

Obter token de acesso

Troca `client_id` e `client_secret` por um token de 15 minutos. A credencial vai no header `Authorization: Basic` ou no corpo, em `application/x-www-form-urlencoded` ou JSON. A rota limita as trocas por `client_id` e IP. A lista de IPs da credencial vale aqui também.

### Examples

```ruby
require 'time'
require 'payzu-hub'
# setup authorization
PayZuHub.configure do |config|
  # Configure HTTP basic authorization: BasicAuth
  config.username = 'YOUR USERNAME'
  config.password = 'YOUR PASSWORD'
end

api_instance = PayZuHub::AuthenticationApi.new
o_auth_token_request = PayZuHub::OAuthTokenRequest.new({grant_type: 'client_credentials'}) # OAuthTokenRequest | 

begin
  # Obter token de acesso
  result = api_instance.post_oauth_token(o_auth_token_request)
  p result
rescue PayZuHub::ApiError => e
  puts "Error when calling AuthenticationApi->post_oauth_token: #{e}"
end
```

#### Using the post_oauth_token_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<OAuthToken>, Integer, Hash)> post_oauth_token_with_http_info(o_auth_token_request)

```ruby
begin
  # Obter token de acesso
  data, status_code, headers = api_instance.post_oauth_token_with_http_info(o_auth_token_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <OAuthToken>
rescue PayZuHub::ApiError => e
  puts "Error when calling AuthenticationApi->post_oauth_token_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **o_auth_token_request** | [**OAuthTokenRequest**](OAuthTokenRequest.md) |  |  |

### Return type

[**OAuthToken**](OAuthToken.md)

### Authorization

[BasicAuth](../README.md#BasicAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

