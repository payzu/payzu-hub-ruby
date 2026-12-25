# PayZuHub::Receipt

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **filename** | **String** | Nome do arquivo. |  |
| **content_type** | **String** | Sempre &#x60;application/pdf&#x60;. |  |
| **file_base64** | **String** | PDF do comprovante, em base64. |  |

## Example

```ruby
require 'payzu-hub'

instance = PayZuHub::Receipt.new(
  filename: null,
  content_type: null,
  file_base64: null
)
```

