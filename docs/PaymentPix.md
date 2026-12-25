# PayZuHub::PaymentPix

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **qr_code_text** | **String** | Pix copia e cola (BR Code). O QR Code é desenhado a partir deste texto. |  |
| **end_to_end_id** | **String** | End-to-end do Pix que pagou. &#x60;null&#x60; até pagar. |  |

## Example

```ruby
require 'payzu-hub'

instance = PayZuHub::PaymentPix.new(
  qr_code_text: null,
  end_to_end_id: null
)
```

