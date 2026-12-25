# PayZuHub::ChargesApi

All URIs are relative to *https://api.hub.payzu.com.br/api/v1*

| Method | HTTP request | Description |
| ------ | ------------ | ----------- |
| [**get_payment**](ChargesApi.md#get_payment) | **GET** /transactions/payment/{paymentId} | Consultar cobrança |
| [**get_payment_receipt**](ChargesApi.md#get_payment_receipt) | **GET** /transactions/payment/{paymentId}/receipt | Comprovante da cobrança |
| [**get_payments**](ChargesApi.md#get_payments) | **GET** /transactions/payment | Listar cobranças |
| [**post_payment**](ChargesApi.md#post_payment) | **POST** /transactions/payment | Criar cobrança Pix |
| [**post_payment_cancel**](ChargesApi.md#post_payment_cancel) | **POST** /transactions/payment/{paymentId}/cancel | Cancelar uma cobrança pendente |
| [**post_payment_refund**](ChargesApi.md#post_payment_refund) | **POST** /transactions/payment/{paymentId}/refund | Estornar cobrança |


## get_payment

> <Payment> get_payment(payment_id)

Consultar cobrança

Escopo: `PAYMENT_READ`.  Cobrança com o QR Code, o pagador e os estornos. Aceita o `id` da cobrança e o `paymentId` dos webhooks. Cobrança de outra conta responde o mesmo `404` de uma inexistente.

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

api_instance = PayZuHub::ChargesApi.new
payment_id = 'P20261005113205K7Q2M9XB4TC127431' # String | Identificador da cobrança.

begin
  # Consultar cobrança
  result = api_instance.get_payment(payment_id)
  p result
rescue PayZuHub::ApiError => e
  puts "Error when calling ChargesApi->get_payment: #{e}"
end
```

#### Using the get_payment_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<Payment>, Integer, Hash)> get_payment_with_http_info(payment_id)

```ruby
begin
  # Consultar cobrança
  data, status_code, headers = api_instance.get_payment_with_http_info(payment_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <Payment>
rescue PayZuHub::ApiError => e
  puts "Error when calling ChargesApi->get_payment_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **payment_id** | **String** | Identificador da cobrança. |  |

### Return type

[**Payment**](Payment.md)

### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_payment_receipt

> <Receipt> get_payment_receipt(payment_id)

Comprovante da cobrança

Escopo: `PAYMENT_READ`.  PDF do comprovante, em base64. Só para cobrança `PAID` ou `REFUNDED`.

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

api_instance = PayZuHub::ChargesApi.new
payment_id = 'P20261005113205K7Q2M9XB4TC127431' # String | Identificador da cobrança.

begin
  # Comprovante da cobrança
  result = api_instance.get_payment_receipt(payment_id)
  p result
rescue PayZuHub::ApiError => e
  puts "Error when calling ChargesApi->get_payment_receipt: #{e}"
end
```

#### Using the get_payment_receipt_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<Receipt>, Integer, Hash)> get_payment_receipt_with_http_info(payment_id)

```ruby
begin
  # Comprovante da cobrança
  data, status_code, headers = api_instance.get_payment_receipt_with_http_info(payment_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <Receipt>
rescue PayZuHub::ApiError => e
  puts "Error when calling ChargesApi->get_payment_receipt_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **payment_id** | **String** | Identificador da cobrança. |  |

### Return type

[**Receipt**](Receipt.md)

### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_payments

> <PaymentList> get_payments(opts)

Listar cobranças

Escopo: `PAYMENT_READ`.  Cobranças da conta, da mais recente para a mais antiga, paginadas por cursor. `payerName` e `payerDocument` são o cliente informado na criação.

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

api_instance = PayZuHub::ChargesApi.new
opts = {
  limit: 789, # Integer | Itens por página, de 1 a 100.
  cursor: 'cursor_example', # String | `nextCursor` da página anterior.
  method: 'PIX', # String | Meio de pagamento.
  status: 'PENDING', # String | Estado da cobrança.
  date_from: 'date_from_example', # String | Início do período, sobre a data de criação. ISO 8601 ou `AAAA-MM-DD`; data sem hora, ou instante exatamente à meia-noite UTC, vale o dia inteiro no horário de Brasília.
  date_to: 'date_to_example', # String | Fim do período, sobre a data de criação. ISO 8601 ou `AAAA-MM-DD`; data sem hora, ou instante exatamente à meia-noite UTC, vale o dia inteiro no horário de Brasília.
  search: 'search_example', # String | Id, nome ou documento do cliente informado na criação. De 3 a 120 caracteres.
  external_ref: 'pedido-4821', # String | Sua referência, exata.
  end_to_end_id: 'end_to_end_id_example', # String | Identificador end-to-end do Pix, exato.
  date_field: 'createdAt', # String | A data que o período (`dateFrom`/`dateTo`) e a ordem usam: `createdAt` (padrão), a criação da cobrança; ou `paidAt`, o pagamento. Com `paidAt` só vêm cobranças pagas, mesmo sem período: a que nunca foi paga não tem a data.
  sort_direction: 'asc' # String | O sentido da ordem pela data da lista: `desc` (padrão) do mais recente para o mais antigo, `asc` do mais antigo para o mais recente. O desempate é pelo identificador, no mesmo sentido.
}

begin
  # Listar cobranças
  result = api_instance.get_payments(opts)
  p result
rescue PayZuHub::ApiError => e
  puts "Error when calling ChargesApi->get_payments: #{e}"
end
```

#### Using the get_payments_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<PaymentList>, Integer, Hash)> get_payments_with_http_info(opts)

```ruby
begin
  # Listar cobranças
  data, status_code, headers = api_instance.get_payments_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <PaymentList>
rescue PayZuHub::ApiError => e
  puts "Error when calling ChargesApi->get_payments_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **limit** | **Integer** | Itens por página, de 1 a 100. | [optional] |
| **cursor** | **String** | &#x60;nextCursor&#x60; da página anterior. | [optional] |
| **method** | **String** | Meio de pagamento. | [optional] |
| **status** | **String** | Estado da cobrança. | [optional] |
| **date_from** | **String** | Início do período, sobre a data de criação. ISO 8601 ou &#x60;AAAA-MM-DD&#x60;; data sem hora, ou instante exatamente à meia-noite UTC, vale o dia inteiro no horário de Brasília. | [optional] |
| **date_to** | **String** | Fim do período, sobre a data de criação. ISO 8601 ou &#x60;AAAA-MM-DD&#x60;; data sem hora, ou instante exatamente à meia-noite UTC, vale o dia inteiro no horário de Brasília. | [optional] |
| **search** | **String** | Id, nome ou documento do cliente informado na criação. De 3 a 120 caracteres. | [optional] |
| **external_ref** | **String** | Sua referência, exata. | [optional] |
| **end_to_end_id** | **String** | Identificador end-to-end do Pix, exato. | [optional] |
| **date_field** | **String** | A data que o período (&#x60;dateFrom&#x60;/&#x60;dateTo&#x60;) e a ordem usam: &#x60;createdAt&#x60; (padrão), a criação da cobrança; ou &#x60;paidAt&#x60;, o pagamento. Com &#x60;paidAt&#x60; só vêm cobranças pagas, mesmo sem período: a que nunca foi paga não tem a data. | [optional] |
| **sort_direction** | **String** | O sentido da ordem pela data da lista: &#x60;desc&#x60; (padrão) do mais recente para o mais antigo, &#x60;asc&#x60; do mais antigo para o mais recente. O desempate é pelo identificador, no mesmo sentido. | [optional] |

### Return type

[**PaymentList**](PaymentList.md)

### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## post_payment

> <Payment> post_payment(create_payment, opts)

Criar cobrança Pix

Escopo: `PAYMENT_WRITE`.  Cria uma cobrança e devolve o Pix copia e cola em `pix.qrCodeText`. A cobrança nasce `PENDING`; o saldo muda quando o pagamento é confirmado, e o aviso é o webhook `PAYMENT_PAID`. Cota: 60 por minuto por credencial e 120 por conta.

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

api_instance = PayZuHub::ChargesApi.new
create_payment = PayZuHub::CreatePayment.new({amount: 3.56, method: 'PIX', customer: PayZuHub::CreatePaymentCustomer.new({name: 'name_example', document: 'document_example'})}) # CreatePayment | 
opts = {
  idempotency_key: '7c1e9a04-5b2d-4f86-a3c1-0d9e8f7a6b5c' # String | Opcional, de 1 a 255 caracteres ASCII visíveis, sem espaço. A mesma chave com o mesmo pedido devolve a cobrança que ela criou, com `200` e `Idempotent-Replayed: true`; com outro pedido, inclusive outro `externalRef`, a resposta é `409 PAYMENT_IDEMPOTENCY_KEY_REUSED`, com os campos diferentes em `details.fields`. `callbackUrl` fica fora da comparação. Convive com o `externalRef`: basta um dos dois. Vale por conta, sem expiração.
}

begin
  # Criar cobrança Pix
  result = api_instance.post_payment(create_payment, opts)
  p result
rescue PayZuHub::ApiError => e
  puts "Error when calling ChargesApi->post_payment: #{e}"
end
```

#### Using the post_payment_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<Payment>, Integer, Hash)> post_payment_with_http_info(create_payment, opts)

```ruby
begin
  # Criar cobrança Pix
  data, status_code, headers = api_instance.post_payment_with_http_info(create_payment, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <Payment>
rescue PayZuHub::ApiError => e
  puts "Error when calling ChargesApi->post_payment_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **create_payment** | [**CreatePayment**](CreatePayment.md) |  |  |
| **idempotency_key** | **String** | Opcional, de 1 a 255 caracteres ASCII visíveis, sem espaço. A mesma chave com o mesmo pedido devolve a cobrança que ela criou, com &#x60;200&#x60; e &#x60;Idempotent-Replayed: true&#x60;; com outro pedido, inclusive outro &#x60;externalRef&#x60;, a resposta é &#x60;409 PAYMENT_IDEMPOTENCY_KEY_REUSED&#x60;, com os campos diferentes em &#x60;details.fields&#x60;. &#x60;callbackUrl&#x60; fica fora da comparação. Convive com o &#x60;externalRef&#x60;: basta um dos dois. Vale por conta, sem expiração. | [optional] |

### Return type

[**Payment**](Payment.md)

### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## post_payment_cancel

> <Payment> post_payment_cancel(payment_id)

Cancelar uma cobrança pendente

Cancela uma cobrança Pix ainda pendente, encerrando o QR Code como `EXPIRED` com `canceledAt` preenchido.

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

api_instance = PayZuHub::ChargesApi.new
payment_id = 'P20261005113205K7Q2M9XB4TC127431' # String | Identificador da cobrança.

begin
  # Cancelar uma cobrança pendente
  result = api_instance.post_payment_cancel(payment_id)
  p result
rescue PayZuHub::ApiError => e
  puts "Error when calling ChargesApi->post_payment_cancel: #{e}"
end
```

#### Using the post_payment_cancel_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<Payment>, Integer, Hash)> post_payment_cancel_with_http_info(payment_id)

```ruby
begin
  # Cancelar uma cobrança pendente
  data, status_code, headers = api_instance.post_payment_cancel_with_http_info(payment_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <Payment>
rescue PayZuHub::ApiError => e
  puts "Error when calling ChargesApi->post_payment_cancel_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **payment_id** | **String** | Identificador da cobrança. |  |

### Return type

[**Payment**](Payment.md)

### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## post_payment_refund

> <PaymentRefunded> post_payment_refund(payment_id, opts)

Estornar cobrança

Escopo: `REFUND`.  Devolve ao pagador. Sem corpo ou sem `amount`, devolve o que resta. Corpo que não é JSON válido responde `400` `SCHEMA_MALFORMED_BODY`, e campo diferente de `amount` responde `400` `SCHEMA_INVALID`. A tarifa de estorno é somada por cima. Um estorno de cada vez por cobrança; o desfecho chega pelos webhooks `REFUND_COMPLETED` ou `REFUND_FAILED`. Conta na cota do saque. Com `Idempotency-Key`, repetir o pedido depois de um `502` ou de um tempo esgotado devolve a mesma tentativa, sem uma segunda devolução.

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

api_instance = PayZuHub::ChargesApi.new
payment_id = 'P20261005113205K7Q2M9XB4TC127431' # String | Identificador da cobrança.
opts = {
  idempotency_key: '5f0c1d2e-8a7b-4c3d-9e1f-2a3b4c5d6e7f', # String | Valor único por pedido de devolução, de 1 a 255 caracteres ASCII visíveis, sem espaço. Repetir a chave com o mesmo pedido (a mesma cobrança e o mesmo `amount`, ou de novo sem `amount`) devolve a tentativa original no estado em que está, sem novo envio ao banco; com outro pedido, `409`. Vale por conta, sem expiração. Sem a chave, o pedido ainda é aceito, e a resposta traz `Deprecation` e `Sunset`; a partir de 1º de fevereiro de 2027, sem ela a resposta é `400 REFUND_MISSING_IDEMPOTENCY_KEY`. Se a operação da chave foi recusada, a repetição responde `409 REFUND_ALREADY_REFUSED`, e tentar de novo pede outra chave.
  create_refund: PayZuHub::CreateRefund.new # CreateRefund | 
}

begin
  # Estornar cobrança
  result = api_instance.post_payment_refund(payment_id, opts)
  p result
rescue PayZuHub::ApiError => e
  puts "Error when calling ChargesApi->post_payment_refund: #{e}"
end
```

#### Using the post_payment_refund_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<PaymentRefunded>, Integer, Hash)> post_payment_refund_with_http_info(payment_id, opts)

```ruby
begin
  # Estornar cobrança
  data, status_code, headers = api_instance.post_payment_refund_with_http_info(payment_id, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <PaymentRefunded>
rescue PayZuHub::ApiError => e
  puts "Error when calling ChargesApi->post_payment_refund_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **payment_id** | **String** | Identificador da cobrança. |  |
| **idempotency_key** | **String** | Valor único por pedido de devolução, de 1 a 255 caracteres ASCII visíveis, sem espaço. Repetir a chave com o mesmo pedido (a mesma cobrança e o mesmo &#x60;amount&#x60;, ou de novo sem &#x60;amount&#x60;) devolve a tentativa original no estado em que está, sem novo envio ao banco; com outro pedido, &#x60;409&#x60;. Vale por conta, sem expiração. Sem a chave, o pedido ainda é aceito, e a resposta traz &#x60;Deprecation&#x60; e &#x60;Sunset&#x60;; a partir de 1º de fevereiro de 2027, sem ela a resposta é &#x60;400 REFUND_MISSING_IDEMPOTENCY_KEY&#x60;. Se a operação da chave foi recusada, a repetição responde &#x60;409 REFUND_ALREADY_REFUSED&#x60;, e tentar de novo pede outra chave. | [optional] |
| **create_refund** | [**CreateRefund**](CreateRefund.md) |  | [optional] |

### Return type

[**PaymentRefunded**](PaymentRefunded.md)

### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

