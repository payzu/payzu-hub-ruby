# PayZuHub::PixApi

All URIs are relative to *https://api.hub.payzu.com.br/api/v1*

| Method | HTTP request | Description |
| ------ | ------------ | ----------- |
| [**post_pix_decode**](PixApi.md#post_pix_decode) | **POST** /transactions/pix/decode | Ler Pix copia e cola |
| [**post_pix_destination**](PixApi.md#post_pix_destination) | **POST** /transactions/pix/destination | Consultar destinatário |
| [**post_pix_qr_payment**](PixApi.md#post_pix_qr_payment) | **POST** /transactions/pix/qr-payments | Pagar Pix copia e cola |


## post_pix_decode

> <DecodedQrCode> post_pix_decode(decode_qr_code)

Ler Pix copia e cola

Escopo: `PIX_DICT_READ`.  Lê o código sem consultar o banco: não gasta cota, não diz quem é o titular e não paga nada. Código dinâmico traz só a `url`.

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

api_instance = PayZuHub::PixApi.new
decode_qr_code = PayZuHub::DecodeQrCode.new({br_code: 'br_code_example'}) # DecodeQrCode | 

begin
  # Ler Pix copia e cola
  result = api_instance.post_pix_decode(decode_qr_code)
  p result
rescue PayZuHub::ApiError => e
  puts "Error when calling PixApi->post_pix_decode: #{e}"
end
```

#### Using the post_pix_decode_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<DecodedQrCode>, Integer, Hash)> post_pix_decode_with_http_info(decode_qr_code)

```ruby
begin
  # Ler Pix copia e cola
  data, status_code, headers = api_instance.post_pix_decode_with_http_info(decode_qr_code)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <DecodedQrCode>
rescue PayZuHub::ApiError => e
  puts "Error when calling PixApi->post_pix_decode_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **decode_qr_code** | [**DecodeQrCode**](DecodeQrCode.md) |  |  |

### Return type

[**DecodedQrCode**](DecodedQrCode.md)

### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## post_pix_destination

> <PixDestination> post_pix_destination(pix_destination_request)

Consultar destinatário

Escopo: `PIX_DICT_READ`.  Diz quem recebe antes de pagar: o titular e a instituição de uma chave Pix ou de um Pix copia e cola. Cota: 30 consultas por minuto por conta.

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

api_instance = PayZuHub::PixApi.new
pix_destination_request = PayZuHub::PixDestinationRequest.new # PixDestinationRequest | 

begin
  # Consultar destinatário
  result = api_instance.post_pix_destination(pix_destination_request)
  p result
rescue PayZuHub::ApiError => e
  puts "Error when calling PixApi->post_pix_destination: #{e}"
end
```

#### Using the post_pix_destination_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<PixDestination>, Integer, Hash)> post_pix_destination_with_http_info(pix_destination_request)

```ruby
begin
  # Consultar destinatário
  data, status_code, headers = api_instance.post_pix_destination_with_http_info(pix_destination_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <PixDestination>
rescue PayZuHub::ApiError => e
  puts "Error when calling PixApi->post_pix_destination_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **pix_destination_request** | [**PixDestinationRequest**](PixDestinationRequest.md) |  |  |

### Return type

[**PixDestination**](PixDestination.md)

### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## post_pix_qr_payment

> <Withdraw> post_pix_qr_payment(pay_qr_code, opts)

Pagar Pix copia e cola

Escopo: `WITHDRAW`.  Paga um Pix copia e cola, estático ou dinâmico. É um saque: mesma resposta, mesmos limites, teto diário e cota, com a tarifa de pagamento de QR Code (`externalPayment` em limites). A `Idempotency-Key` também compara o código pago; em código dinâmico, o código é resolvido antes de conferir a repetição. A chave de destino vem mascarada. O acompanhamento é pelos webhooks `WITHDRAW_*` e pela consulta de saque, com `operation: EXTERNAL_PAYMENT`.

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

api_instance = PayZuHub::PixApi.new
pay_qr_code = PayZuHub::PayQrCode.new({br_code: 'br_code_example'}) # PayQrCode | 
opts = {
  idempotency_key: '5f0c1d2e-8a7b-4c3d-9e1f-2a3b4c5d6e7f' # String | Valor único por operação, de 1 a 255 caracteres ASCII visíveis, sem espaço. Repetir a chave com o mesmo código e o mesmo valor retorna a operação original; com outro código ou valor, `409`. `comment`, `callbackUrl`, `externalRef` e `metadata` ficam fora da comparação. Vale por conta, sem expiração. Sem a chave, o pedido ainda é aceito, e a resposta traz `Deprecation` e `Sunset`; a partir de 1º de fevereiro de 2027, sem ela a resposta é `400 WITHDRAW_MISSING_IDEMPOTENCY_KEY`. Se a operação da chave foi recusada, a repetição responde `409 WITHDRAW_ALREADY_REFUSED`, e tentar de novo pede outra chave.
}

begin
  # Pagar Pix copia e cola
  result = api_instance.post_pix_qr_payment(pay_qr_code, opts)
  p result
rescue PayZuHub::ApiError => e
  puts "Error when calling PixApi->post_pix_qr_payment: #{e}"
end
```

#### Using the post_pix_qr_payment_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<Withdraw>, Integer, Hash)> post_pix_qr_payment_with_http_info(pay_qr_code, opts)

```ruby
begin
  # Pagar Pix copia e cola
  data, status_code, headers = api_instance.post_pix_qr_payment_with_http_info(pay_qr_code, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <Withdraw>
rescue PayZuHub::ApiError => e
  puts "Error when calling PixApi->post_pix_qr_payment_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **pay_qr_code** | [**PayQrCode**](PayQrCode.md) |  |  |
| **idempotency_key** | **String** | Valor único por operação, de 1 a 255 caracteres ASCII visíveis, sem espaço. Repetir a chave com o mesmo código e o mesmo valor retorna a operação original; com outro código ou valor, &#x60;409&#x60;. &#x60;comment&#x60;, &#x60;callbackUrl&#x60;, &#x60;externalRef&#x60; e &#x60;metadata&#x60; ficam fora da comparação. Vale por conta, sem expiração. Sem a chave, o pedido ainda é aceito, e a resposta traz &#x60;Deprecation&#x60; e &#x60;Sunset&#x60;; a partir de 1º de fevereiro de 2027, sem ela a resposta é &#x60;400 WITHDRAW_MISSING_IDEMPOTENCY_KEY&#x60;. Se a operação da chave foi recusada, a repetição responde &#x60;409 WITHDRAW_ALREADY_REFUSED&#x60;, e tentar de novo pede outra chave. | [optional] |

### Return type

[**Withdraw**](Withdraw.md)

### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

