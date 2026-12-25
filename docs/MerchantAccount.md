# PayZuHub::MerchantAccount

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** | Identificador da conta, o mesmo accountId dos avisos. |  |
| **status** | **String** | Situação operacional da conta. |  |
| **blocked_operations** | **Array&lt;String&gt;** | Operações recusadas enquanto houver bloqueio do banco parceiro. |  |
| **held_by_staff** | **Boolean** | Indica se a PayZu retém a conta para análise. |  |
| **holder** | [**MerchantAccountHolder**](MerchantAccountHolder.md) | Titular da conta. |  |
| **bank** | [**MerchantAccountBank**](MerchantAccountBank.md) | Instituição onde a conta está aberta. |  |
| **branch** | **String** | Agência da conta. |  |
| **number** | **String** | Número da conta. |  |

## Example

```ruby
require 'payzu-hub'

instance = PayZuHub::MerchantAccount.new(
  id: null,
  status: null,
  blocked_operations: null,
  held_by_staff: null,
  holder: null,
  bank: null,
  branch: null,
  number: null
)
```

