# PayZuHub::OAuthTokenRequest

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **grant_type** | **String** | Sempre &#x60;client_credentials&#x60;. |  |
| **client_id** | **String** | &#x60;client_id&#x60; da credencial. Alternativa ao header &#x60;Authorization: Basic&#x60;; o header tem precedência. | [optional] |
| **client_secret** | **String** | &#x60;client_secret&#x60; da credencial. Alternativa ao header &#x60;Authorization: Basic&#x60;. | [optional] |

## Example

```ruby
require 'payzu-hub'

instance = PayZuHub::OAuthTokenRequest.new(
  grant_type: null,
  client_id: null,
  client_secret: null
)
```

