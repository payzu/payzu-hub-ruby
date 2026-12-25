# PayZuHub::PixKey

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** | Identificador da chave. É o que vai nas rotas de apagar e de definir a padrão. |  |
| **key** | **String** | Valor da chave, inteiro. |  |
| **type** | **String** | Tipo da chave. |  |
| **is_default** | **Boolean** | Se é a chave padrão da conta. |  |
| **created_at** | **Time** | Data e hora em ISO 8601, UTC. |  |
| **updated_at** | **Time** | Data e hora em ISO 8601, UTC. |  |
| **account** | [**PixKeyAccount**](PixKeyAccount.md) | Conta onde a chave foi criada. |  |

## Example

```ruby
require 'payzu-hub'

instance = PayZuHub::PixKey.new(
  id: null,
  key: null,
  type: null,
  is_default: null,
  created_at: null,
  updated_at: null,
  account: null
)
```

