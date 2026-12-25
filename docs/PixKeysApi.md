# PayZuHub::PixKeysApi

All URIs are relative to *https://api.hub.payzu.com.br/api/v1*

| Method | HTTP request | Description |
| ------ | ------------ | ----------- |
| [**delete_pix_key**](PixKeysApi.md#delete_pix_key) | **DELETE** /transactions/pix-keys/{pixKeyId} | Apagar chave Pix |
| [**get_pix_keys**](PixKeysApi.md#get_pix_keys) | **GET** /transactions/pix-keys | Listar chaves Pix |
| [**post_pix_key**](PixKeysApi.md#post_pix_key) | **POST** /transactions/pix-keys | Criar chave Pix |
| [**put_pix_key_default**](PixKeysApi.md#put_pix_key_default) | **PUT** /transactions/pix-keys/{pixKeyId}/default | Definir chave padrão |


## delete_pix_key

> delete_pix_key(pix_key_id)

Apagar chave Pix

Escopo: `PIX_KEY_WRITE`.  Remove a chave da conta e do DICT. A chave padrão não pode ser apagada. Apagar de novo uma chave já apagada responde `404`.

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

api_instance = PayZuHub::PixKeysApi.new
pix_key_id = 'cmu5k2x0a000301s6ab12cd34' # String | Identificador da chave (`id`), não o valor dela.

begin
  # Apagar chave Pix
  api_instance.delete_pix_key(pix_key_id)
rescue PayZuHub::ApiError => e
  puts "Error when calling PixKeysApi->delete_pix_key: #{e}"
end
```

#### Using the delete_pix_key_with_http_info variant

This returns an Array which contains the response data (`nil` in this case), status code and headers.

> <Array(nil, Integer, Hash)> delete_pix_key_with_http_info(pix_key_id)

```ruby
begin
  # Apagar chave Pix
  data, status_code, headers = api_instance.delete_pix_key_with_http_info(pix_key_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => nil
rescue PayZuHub::ApiError => e
  puts "Error when calling PixKeysApi->delete_pix_key_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **pix_key_id** | **String** | Identificador da chave (&#x60;id&#x60;), não o valor dela. |  |

### Return type

nil (empty response body)

### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_pix_keys

> <Array<PixKey>> get_pix_keys

Listar chaves Pix

Escopo: `PIX_KEY_READ`.  Chaves da conta: a padrão primeiro e, entre as outras, da mais antiga para a mais nova.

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

api_instance = PayZuHub::PixKeysApi.new

begin
  # Listar chaves Pix
  result = api_instance.get_pix_keys
  p result
rescue PayZuHub::ApiError => e
  puts "Error when calling PixKeysApi->get_pix_keys: #{e}"
end
```

#### Using the get_pix_keys_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<Array<PixKey>>, Integer, Hash)> get_pix_keys_with_http_info

```ruby
begin
  # Listar chaves Pix
  data, status_code, headers = api_instance.get_pix_keys_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <Array<PixKey>>
rescue PayZuHub::ApiError => e
  puts "Error when calling PixKeysApi->get_pix_keys_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

[**Array&lt;PixKey&gt;**](PixKey.md)

### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## post_pix_key

> <PixKey> post_pix_key(create_pix_key)

Criar chave Pix

Escopo: `PIX_KEY_WRITE`.  Registra uma chave na conta, já ativa no banco parceiro. A primeira chave da conta nasce padrão. O banco parceiro cria `EVP` e `CNPJ`; a de `CPF` depende do banco parceiro da conta.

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

api_instance = PayZuHub::PixKeysApi.new
create_pix_key = PayZuHub::CreatePixKey.new({type: 'EVP'}) # CreatePixKey | 

begin
  # Criar chave Pix
  result = api_instance.post_pix_key(create_pix_key)
  p result
rescue PayZuHub::ApiError => e
  puts "Error when calling PixKeysApi->post_pix_key: #{e}"
end
```

#### Using the post_pix_key_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<PixKey>, Integer, Hash)> post_pix_key_with_http_info(create_pix_key)

```ruby
begin
  # Criar chave Pix
  data, status_code, headers = api_instance.post_pix_key_with_http_info(create_pix_key)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <PixKey>
rescue PayZuHub::ApiError => e
  puts "Error when calling PixKeysApi->post_pix_key_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **create_pix_key** | [**CreatePixKey**](CreatePixKey.md) |  |  |

### Return type

[**PixKey**](PixKey.md)

### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## put_pix_key_default

> put_pix_key_default(pix_key_id)

Definir chave padrão

Escopo: `PIX_KEY_WRITE`.  Define a chave padrão da conta, que recebe cobrança e transferência. A troca vale também no banco parceiro. Responde `204`, sem corpo.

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

api_instance = PayZuHub::PixKeysApi.new
pix_key_id = 'cmu5k2x0a000301s6ab12cd34' # String | Identificador da chave (`id`), não o valor dela.

begin
  # Definir chave padrão
  api_instance.put_pix_key_default(pix_key_id)
rescue PayZuHub::ApiError => e
  puts "Error when calling PixKeysApi->put_pix_key_default: #{e}"
end
```

#### Using the put_pix_key_default_with_http_info variant

This returns an Array which contains the response data (`nil` in this case), status code and headers.

> <Array(nil, Integer, Hash)> put_pix_key_default_with_http_info(pix_key_id)

```ruby
begin
  # Definir chave padrão
  data, status_code, headers = api_instance.put_pix_key_default_with_http_info(pix_key_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => nil
rescue PayZuHub::ApiError => e
  puts "Error when calling PixKeysApi->put_pix_key_default_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **pix_key_id** | **String** | Identificador da chave (&#x60;id&#x60;), não o valor dela. |  |

### Return type

nil (empty response body)

### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

