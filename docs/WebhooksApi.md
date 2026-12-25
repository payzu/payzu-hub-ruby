# PayZuHub::WebhooksApi

All URIs are relative to *https://api.hub.payzu.com.br/api/v1*

| Method | HTTP request | Description |
| ------ | ------------ | ----------- |
| [**delete_webhook**](WebhooksApi.md#delete_webhook) | **DELETE** /transactions/webhooks/{webhookId} | Excluir endpoint de webhook |
| [**get_callback_secret**](WebhooksApi.md#get_callback_secret) | **GET** /transactions/callback-secret | Consultar segredo de callback |
| [**get_webhook_deliveries**](WebhooksApi.md#get_webhook_deliveries) | **GET** /transactions/webhooks/deliveries | Listar entregas de aviso |
| [**get_webhook_delivery**](WebhooksApi.md#get_webhook_delivery) | **GET** /transactions/webhooks/deliveries/{deliveryId} | Consultar entrega de aviso |
| [**get_webhooks**](WebhooksApi.md#get_webhooks) | **GET** /transactions/webhooks | Listar endpoints de webhook |
| [**post_callback_secret**](WebhooksApi.md#post_callback_secret) | **POST** /transactions/callback-secret | Emitir segredo de callback |
| [**post_callback_secret_rotate**](WebhooksApi.md#post_callback_secret_rotate) | **POST** /transactions/callback-secret/rotate | Rotacionar segredo de callback |
| [**post_webhook**](WebhooksApi.md#post_webhook) | **POST** /transactions/webhooks | Cadastrar endpoint de webhook |
| [**post_webhook_delivery_resend**](WebhooksApi.md#post_webhook_delivery_resend) | **POST** /transactions/webhooks/deliveries/{deliveryId}/resend | Reenviar entrega de aviso |
| [**post_webhook_rotate_secret**](WebhooksApi.md#post_webhook_rotate_secret) | **POST** /transactions/webhooks/{webhookId}/rotate-secret | Rotacionar segredo de webhook |
| [**put_webhook**](WebhooksApi.md#put_webhook) | **PUT** /transactions/webhooks/{webhookId} | Alterar endpoint de webhook |


## delete_webhook

> delete_webhook(webhook_id)

Excluir endpoint de webhook

Escopo: `WEBHOOK_WRITE`.  Exclui o endpoint. Endpoint com entrega registrada não pode ser excluído; desative com `isActive: false`.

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

api_instance = PayZuHub::WebhooksApi.new
webhook_id = 'cmu6w1h0k000101s6ef34gh56' # String | Identificador do endpoint.

begin
  # Excluir endpoint de webhook
  api_instance.delete_webhook(webhook_id)
rescue PayZuHub::ApiError => e
  puts "Error when calling WebhooksApi->delete_webhook: #{e}"
end
```

#### Using the delete_webhook_with_http_info variant

This returns an Array which contains the response data (`nil` in this case), status code and headers.

> <Array(nil, Integer, Hash)> delete_webhook_with_http_info(webhook_id)

```ruby
begin
  # Excluir endpoint de webhook
  data, status_code, headers = api_instance.delete_webhook_with_http_info(webhook_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => nil
rescue PayZuHub::ApiError => e
  puts "Error when calling WebhooksApi->delete_webhook_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **webhook_id** | **String** | Identificador do endpoint. |  |

### Return type

nil (empty response body)

### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_callback_secret

> <CallbackSecretStatus> get_callback_secret

Consultar segredo de callback

Escopo: `WEBHOOK_READ`.  Diz se a conta já tem segredo de callback. O valor não é devolvido.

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

api_instance = PayZuHub::WebhooksApi.new

begin
  # Consultar segredo de callback
  result = api_instance.get_callback_secret
  p result
rescue PayZuHub::ApiError => e
  puts "Error when calling WebhooksApi->get_callback_secret: #{e}"
end
```

#### Using the get_callback_secret_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CallbackSecretStatus>, Integer, Hash)> get_callback_secret_with_http_info

```ruby
begin
  # Consultar segredo de callback
  data, status_code, headers = api_instance.get_callback_secret_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CallbackSecretStatus>
rescue PayZuHub::ApiError => e
  puts "Error when calling WebhooksApi->get_callback_secret_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

[**CallbackSecretStatus**](CallbackSecretStatus.md)

### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_webhook_deliveries

> <WebhookDeliveryList> get_webhook_deliveries(opts)

Listar entregas de aviso

Escopo: `WEBHOOK_READ`.  Entregas dos avisos da conta, aos webhooks cadastrados e às `callbackUrl` das operações, da mais recente para a mais antiga, paginadas por cursor. Sem o corpo enviado nem a resposta do endpoint, que estão na consulta da entrega.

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

api_instance = PayZuHub::WebhooksApi.new
opts = {
  limit: 789, # Integer | Itens por página, de 1 a 100.
  cursor: 'cursor_example', # String | `nextCursor` da página anterior.
  webhook_id: 'webhook_id_example', # String | Só as entregas de um webhook cadastrado.
  status: 'PENDING', # String | Estado da entrega.
  event: 'PAYMENT_CREATED' # String | Evento avisado.
}

begin
  # Listar entregas de aviso
  result = api_instance.get_webhook_deliveries(opts)
  p result
rescue PayZuHub::ApiError => e
  puts "Error when calling WebhooksApi->get_webhook_deliveries: #{e}"
end
```

#### Using the get_webhook_deliveries_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<WebhookDeliveryList>, Integer, Hash)> get_webhook_deliveries_with_http_info(opts)

```ruby
begin
  # Listar entregas de aviso
  data, status_code, headers = api_instance.get_webhook_deliveries_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <WebhookDeliveryList>
rescue PayZuHub::ApiError => e
  puts "Error when calling WebhooksApi->get_webhook_deliveries_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **limit** | **Integer** | Itens por página, de 1 a 100. | [optional] |
| **cursor** | **String** | &#x60;nextCursor&#x60; da página anterior. | [optional] |
| **webhook_id** | **String** | Só as entregas de um webhook cadastrado. | [optional] |
| **status** | **String** | Estado da entrega. | [optional] |
| **event** | **String** | Evento avisado. | [optional] |

### Return type

[**WebhookDeliveryList**](WebhookDeliveryList.md)

### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_webhook_delivery

> <WebhookDeliveryDetail> get_webhook_delivery(delivery_id)

Consultar entrega de aviso

Escopo: `WEBHOOK_READ`.  Uma entrega, com o corpo enviado e o trecho da resposta do seu endpoint. Entrega de outra conta responde o mesmo `404` de uma inexistente.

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

api_instance = PayZuHub::WebhooksApi.new
delivery_id = 'cmu1r7x2k000701s6dlvr0007' # String | Identificador da entrega, o `X-Payzu-Delivery` do aviso.

begin
  # Consultar entrega de aviso
  result = api_instance.get_webhook_delivery(delivery_id)
  p result
rescue PayZuHub::ApiError => e
  puts "Error when calling WebhooksApi->get_webhook_delivery: #{e}"
end
```

#### Using the get_webhook_delivery_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<WebhookDeliveryDetail>, Integer, Hash)> get_webhook_delivery_with_http_info(delivery_id)

```ruby
begin
  # Consultar entrega de aviso
  data, status_code, headers = api_instance.get_webhook_delivery_with_http_info(delivery_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <WebhookDeliveryDetail>
rescue PayZuHub::ApiError => e
  puts "Error when calling WebhooksApi->get_webhook_delivery_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **delivery_id** | **String** | Identificador da entrega, o &#x60;X-Payzu-Delivery&#x60; do aviso. |  |

### Return type

[**WebhookDeliveryDetail**](WebhookDeliveryDetail.md)

### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_webhooks

> <Array<Webhook>> get_webhooks

Listar endpoints de webhook

Escopo: `WEBHOOK_READ`.  Endpoints cadastrados na conta, do mais antigo para o mais novo. O segredo não é devolvido.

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

api_instance = PayZuHub::WebhooksApi.new

begin
  # Listar endpoints de webhook
  result = api_instance.get_webhooks
  p result
rescue PayZuHub::ApiError => e
  puts "Error when calling WebhooksApi->get_webhooks: #{e}"
end
```

#### Using the get_webhooks_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<Array<Webhook>>, Integer, Hash)> get_webhooks_with_http_info

```ruby
begin
  # Listar endpoints de webhook
  data, status_code, headers = api_instance.get_webhooks_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <Array<Webhook>>
rescue PayZuHub::ApiError => e
  puts "Error when calling WebhooksApi->get_webhooks_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

[**Array&lt;Webhook&gt;**](Webhook.md)

### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## post_callback_secret

> <CallbackSecret> post_callback_secret

Emitir segredo de callback

Escopo: `WEBHOOK_WRITE`.  Emite o segredo da conta que assina os avisos enviados à `callbackUrl` das operações. Sem ele, operação com `callbackUrl` é recusada. Já existindo segredo, responde `409`.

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

api_instance = PayZuHub::WebhooksApi.new

begin
  # Emitir segredo de callback
  result = api_instance.post_callback_secret
  p result
rescue PayZuHub::ApiError => e
  puts "Error when calling WebhooksApi->post_callback_secret: #{e}"
end
```

#### Using the post_callback_secret_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CallbackSecret>, Integer, Hash)> post_callback_secret_with_http_info

```ruby
begin
  # Emitir segredo de callback
  data, status_code, headers = api_instance.post_callback_secret_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CallbackSecret>
rescue PayZuHub::ApiError => e
  puts "Error when calling WebhooksApi->post_callback_secret_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

[**CallbackSecret**](CallbackSecret.md)

### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## post_callback_secret_rotate

> <CallbackSecret> post_callback_secret_rotate

Rotacionar segredo de callback

Escopo: `WEBHOOK_WRITE`.  Gera um segredo de callback novo. O anterior para de valer na hora.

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

api_instance = PayZuHub::WebhooksApi.new

begin
  # Rotacionar segredo de callback
  result = api_instance.post_callback_secret_rotate
  p result
rescue PayZuHub::ApiError => e
  puts "Error when calling WebhooksApi->post_callback_secret_rotate: #{e}"
end
```

#### Using the post_callback_secret_rotate_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CallbackSecret>, Integer, Hash)> post_callback_secret_rotate_with_http_info

```ruby
begin
  # Rotacionar segredo de callback
  data, status_code, headers = api_instance.post_callback_secret_rotate_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CallbackSecret>
rescue PayZuHub::ApiError => e
  puts "Error when calling WebhooksApi->post_callback_secret_rotate_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

[**CallbackSecret**](CallbackSecret.md)

### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## post_webhook

> <WebhookCreated> post_webhook(create_webhook)

Cadastrar endpoint de webhook

Escopo: `WEBHOOK_WRITE`.  Cadastra um endpoint e devolve o segredo que assina os avisos. O segredo só aparece nesta resposta.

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

api_instance = PayZuHub::WebhooksApi.new
create_webhook = PayZuHub::CreateWebhook.new({url: 'url_example', events: ['PAYMENT_CREATED']}) # CreateWebhook | 

begin
  # Cadastrar endpoint de webhook
  result = api_instance.post_webhook(create_webhook)
  p result
rescue PayZuHub::ApiError => e
  puts "Error when calling WebhooksApi->post_webhook: #{e}"
end
```

#### Using the post_webhook_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<WebhookCreated>, Integer, Hash)> post_webhook_with_http_info(create_webhook)

```ruby
begin
  # Cadastrar endpoint de webhook
  data, status_code, headers = api_instance.post_webhook_with_http_info(create_webhook)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <WebhookCreated>
rescue PayZuHub::ApiError => e
  puts "Error when calling WebhooksApi->post_webhook_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **create_webhook** | [**CreateWebhook**](CreateWebhook.md) |  |  |

### Return type

[**WebhookCreated**](WebhookCreated.md)

### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## post_webhook_delivery_resend

> <WebhookDeliveryDetail> post_webhook_delivery_resend(delivery_id)

Reenviar entrega de aviso

Escopo: `WEBHOOK_WRITE`.  Manda de novo o mesmo corpo, com o mesmo `X-Payzu-Delivery`, assinado com o segredo atual, e devolve a entrega já com o resultado desta tentativa. Uma entrega `DELIVERED` continua `DELIVERED` mesmo se o reenvio falhar. Cota: 20 reenvios por minuto por conta.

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

api_instance = PayZuHub::WebhooksApi.new
delivery_id = 'cmu1r7x2k000701s6dlvr0007' # String | Identificador da entrega, o `X-Payzu-Delivery` do aviso.

begin
  # Reenviar entrega de aviso
  result = api_instance.post_webhook_delivery_resend(delivery_id)
  p result
rescue PayZuHub::ApiError => e
  puts "Error when calling WebhooksApi->post_webhook_delivery_resend: #{e}"
end
```

#### Using the post_webhook_delivery_resend_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<WebhookDeliveryDetail>, Integer, Hash)> post_webhook_delivery_resend_with_http_info(delivery_id)

```ruby
begin
  # Reenviar entrega de aviso
  data, status_code, headers = api_instance.post_webhook_delivery_resend_with_http_info(delivery_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <WebhookDeliveryDetail>
rescue PayZuHub::ApiError => e
  puts "Error when calling WebhooksApi->post_webhook_delivery_resend_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **delivery_id** | **String** | Identificador da entrega, o &#x60;X-Payzu-Delivery&#x60; do aviso. |  |

### Return type

[**WebhookDeliveryDetail**](WebhookDeliveryDetail.md)

### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## post_webhook_rotate_secret

> <WebhookSecretRotated> post_webhook_rotate_secret(webhook_id)

Rotacionar segredo de webhook

Escopo: `WEBHOOK_WRITE`.  Gera um segredo novo para o endpoint e o devolve só nesta resposta. O segredo anterior segue assinando os avisos por 24 horas, em `X-Payzu-Signature-Previous`. Rotacionar de novo nesse prazo, ou trocar a URL do endpoint, encerra na hora a validade do anterior.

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

api_instance = PayZuHub::WebhooksApi.new
webhook_id = 'cmu6w1h0k000101s6ef34gh56' # String | Identificador do endpoint.

begin
  # Rotacionar segredo de webhook
  result = api_instance.post_webhook_rotate_secret(webhook_id)
  p result
rescue PayZuHub::ApiError => e
  puts "Error when calling WebhooksApi->post_webhook_rotate_secret: #{e}"
end
```

#### Using the post_webhook_rotate_secret_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<WebhookSecretRotated>, Integer, Hash)> post_webhook_rotate_secret_with_http_info(webhook_id)

```ruby
begin
  # Rotacionar segredo de webhook
  data, status_code, headers = api_instance.post_webhook_rotate_secret_with_http_info(webhook_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <WebhookSecretRotated>
rescue PayZuHub::ApiError => e
  puts "Error when calling WebhooksApi->post_webhook_rotate_secret_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **webhook_id** | **String** | Identificador do endpoint. |  |

### Return type

[**WebhookSecretRotated**](WebhookSecretRotated.md)

### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## put_webhook

> <Webhook> put_webhook(webhook_id, update_webhook)

Alterar endpoint de webhook

Escopo: `WEBHOOK_WRITE`.  Altera a URL, os eventos ou o estado do endpoint. Envie ao menos um campo. `isActive: false` para os avisos ao endpoint na hora.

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

api_instance = PayZuHub::WebhooksApi.new
webhook_id = 'cmu6w1h0k000101s6ef34gh56' # String | Identificador do endpoint.
update_webhook = PayZuHub::UpdateWebhook.new # UpdateWebhook | 

begin
  # Alterar endpoint de webhook
  result = api_instance.put_webhook(webhook_id, update_webhook)
  p result
rescue PayZuHub::ApiError => e
  puts "Error when calling WebhooksApi->put_webhook: #{e}"
end
```

#### Using the put_webhook_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<Webhook>, Integer, Hash)> put_webhook_with_http_info(webhook_id, update_webhook)

```ruby
begin
  # Alterar endpoint de webhook
  data, status_code, headers = api_instance.put_webhook_with_http_info(webhook_id, update_webhook)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <Webhook>
rescue PayZuHub::ApiError => e
  puts "Error when calling WebhooksApi->put_webhook_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **webhook_id** | **String** | Identificador do endpoint. |  |
| **update_webhook** | [**UpdateWebhook**](UpdateWebhook.md) |  |  |

### Return type

[**Webhook**](Webhook.md)

### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

