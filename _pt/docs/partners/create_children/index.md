---
parent: Parceiros
nav_order: 1
permalink: /pt/docs/partners/create_children/
title: Cadastro personalizado
---
# Cadastro personalizado

Como parceiro oficial da DSPLAY, você pode cadastrar contas filhas a partir do seu próprio site. A conta filha fica vinculada à sua assim que é criada.

## Fluxo de cadastro personalizado

![Flow]({{ '/docs/partners/create_children/assets/flow.jpg' | relative_url }})

>**IMPORTANTE!**
>
>Envie a requisição `/createChildAccount` SEMPRE A PARTIR DE UM SERVIÇO BACK-END: a chave do projeto nunca pode ser exposta na UI.

## Endpoint

```
POST https://api.dsplay.io/project/createChildAccount/<sua_project_key>
```

`<sua_project_key>` é a chave do seu projeto, exibida na visualização de informações do projeto. As contas filhas precisam estar habilitadas nesse projeto: fale com o suporte da DSPLAY.

>**Já tem uma integração?** Muda apenas o nome do host, para `api.dsplay.io`.

>**Correção: `payment.frequency`** é o número de **meses** entre os pagamentos (`1` é mensal, `12` é anual). Esta página descrevia o campo como o número de faturas por ano, que é o contrário. Se você seguiu aquela descrição, confira os valores que a sua integração envia.

>**Correção: `settings.quota`** é em **MB**. Esta página dizia bytes: se a sua integração envia bytes, converta o valor.

## Requisição

### Headers

- **`Content-Type`**: `application/json`
- **`Accept-Language: pt-BR`** (opcional): as mensagens vêm em português quando `pt-BR` é o idioma preferido, e em inglês por padrão. Também define como as datas com barras são lidas (veja [Datas](#datas)).

O corpo da requisição é limitado a 64 KB.

### Exemplo

```json
{
  "company": {
    "name": "A Child Account",
    "website": "https://example.com",
    "phone": "+55 11 5555 0100",
    "email": "main@example.com",
    "address": {
      "address": "Some Street",
      "number": "100b",
      "city": "Some City",
      "state": "Some State",
      "countryCode": "br",
      "postalCode": "11111-111"
    }
  },
  "billingInfo": {
    "accountType": "business",
    "taxId": "12345678000190",
    "email": "billing@example.com",
    "address": {
      "addressExtra": "Some Neighborhood"
    },
    "payment": {
      "method": "bank-slip",
      "frequency": 1,
      "day": 10,
      "dueInterval": 5,
      "withholdingPct": 0,
      "externalReferenceCode": "CUST-0001"
    }
  },
  "user": {
    "name": "Child Account Manager",
    "email": "manager@example.com",
    "username": "child_manager",
    "password": "Ch1ld_Acc0unt!",
    "active": false
  },
  "settings": {
    "timezone": "America/Recife",
    "theme": "dsplay-light",
    "maxTerminals": 10,
    "quota": 1024,
    "active": true,
    "evaluationPeriodDays": 15,
    "qrCodesEnabled": true,
    "terminalStatusNotificationEnabled": false
  }
}
```

### Parâmetros

Só os campos marcados como **obrigatório** precisam ser enviados. Os campos booleanos são `true` ou `false` e o padrão é `false`. Campos de texto aceitam até 255 caracteres, salvo indicação contrária, e não aceitam emoji.

#### `user`

| Campo | Tipo | Descrição |
|:--|:--|:--|
| `username` | string | **Obrigatório.** De 3 a 45 caracteres: letras minúsculas, números e `_`. |
| `name` | string | **Obrigatório.** Nome do usuário principal da conta. |
| `email` | string | **Obrigatório.** E-mail do usuário principal. |
| `password` | string | **Obrigatório.** De 8 a 100 caracteres: letras (sem acentos), números e `_ ! @ # $ % & ( ) *`. Senhas fracas são recusadas; misturar minúsculas, maiúsculas e números ou símbolos evita isso. |
| `active` | boolean | `false` (padrão): o usuário só consegue entrar depois da [ativação](#ativação). |

O nome de usuário e o e-mail não podem estar em uso.

#### `company`

| Campo | Tipo | Descrição |
|:--|:--|:--|
| `name` | string | **Obrigatório.** Nome da nova conta. |
| `website` | string | Uma URL. `http://` é acrescentado quando não há esquema. |
| `phone` | string | Dígitos, espaços e `-`, com um `+` opcional no início. Até 45 caracteres. |
| `email` | string | Padrão: `user.email`. |
| `address.address` | string | **Obrigatório.** Logradouro. |
| `address.number` | string | **Obrigatório.** Até 10 caracteres. |
| `address.city` | string | **Obrigatório.** Até 100 caracteres. |
| `address.state` | string | **Obrigatório.** Até 100 caracteres. |
| `address.countryCode` | string | **Obrigatório.** Código [ISO 3166-1 alpha-2](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2#Officially_assigned_code_elements), como `br`. |
| `address.postalCode` | string | Até 45 caracteres. |

#### `billingInfo`

| Campo | Tipo | Descrição |
|:--|:--|:--|
| `accountType` | string | **Obrigatório.** `personal` ou `business`. |
| `taxId` | string | **Obrigatório.** Até 200 caracteres. É armazenado em minúsculas, só com letras e números. |
| `birthDate` | string | **Obrigatório** para `personal`. Data e hora completas em ISO 8601, como `1980-01-01T00:00:00Z`. |
| `name` | string | Padrão: `company.name`. Até 200 caracteres. |
| `email` | string | Padrão: `company.email`. Separe vários endereços com vírgulas. |
| `phone` | string | Padrão: `company.phone`. |
| `address.address` | string | Padrão: o da empresa. |
| `address.number` | string | Padrão: o da empresa. Até 45 caracteres. |
| `address.city` | string | Padrão: a da empresa. |
| `address.state` | string | Padrão: o da empresa. |
| `address.countryCode` | string | Padrão: o da empresa. |
| `address.postalCode` | string | Padrão: o da empresa. |
| `address.addressExtra` | string | Bairro. **Obrigatório** quando o país de cobrança é `br`. |

#### `billingInfo.payment`

Todos os campos são opcionais.

| Campo | Tipo | Descrição |
|:--|:--|:--|
| `method` | string | `bank-slip`, `booklet`, `payment-link`, `subscription`, `credit-card` ou `bank-transfer`. |
| `frequency` | integer | **Meses** entre os pagamentos: `1` mensal, `3` trimestral, `6` semestral, `12` anual. De `1` a `24`; envie números inteiros. |
| `day` | integer | Dia preferido para pagamento, de `1` a `31`. |
| `dueInterval` | integer | Intervalo de vencimento em dias, de `1` a `31`. |
| `withholdingPct` | number | Imposto retido na fonte, de `0` a `100`. |
| `withholdingFromInvoiceEnabled` | boolean | Desconta o imposto no boleto. |
| `withholdingFromTaxInvoiceEnabled` | boolean | Desconta o imposto na nota fiscal. |
| `externalReferenceCode` | string | A sua própria referência para este cliente, em texto simples. Um objeto JSON é recusado. |

#### `settings`

| Campo | Tipo | Descrição |
|:--|:--|:--|
| `timezone` | string | **Obrigatório.** Um [identificador de fuso horário](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones) como `America/Recife`, respeitando maiúsculas e minúsculas. |
| `theme` | string | `dsplay-light` ou `dsplay-dark`. Padrão: o tema do seu projeto. |
| `maxTerminals` | integer | Terminais que a conta pode ativar; `0` não permite nenhum. Ausente ou `null`: ilimitado. Valores negativos são recusados. |
| `quota` | integer | Armazenamento em **MB**. Padrão: `256` (também quando `null`). `0` é ilimitado. |
| `active` | boolean | Se a conta está ativa. Padrão: `false`: os usuários dela não conseguem entrar no seu próprio domínio enquanto a conta não estiver ativa, mesmo depois da [ativação](#ativação). |
| `evaluationPeriodDays` | integer | Período de avaliação em dias. Padrão: `15`; `0` é sem avaliação. Envie um número, não uma string. |
| `qrCodesEnabled` | boolean | Habilita QR Codes. |
| `terminalStatusNotificationEnabled` | boolean | Habilita as notificações de status dos terminais. |
| `autoBillingEnabled` | boolean | Gera faturas automaticamente. |
| `autoLatePaymentBlockEnabled` | boolean | Bloqueia a conta automaticamente por atraso no pagamento. |
| `activationDate` | string | [Data](#datas) de ativação. |
| `gracePeriodEndDate` | string | Fim do período de carência, uma [data](#datas). |

### Datas

`settings.activationDate` e `settings.gracePeriodEndDate` aceitam `yyyy-MM-dd`, que sempre funciona. Datas com barras são lidas como `MM/dd/yyyy`, ou como `dd/MM/yyyy` quando o `Accept-Language` é `pt-BR`.

`billingInfo.birthDate` é diferente: só aceita data e hora completas em ISO 8601.

## Resposta

O status HTTP é igual ao campo `status`.

### Exemplo de sucesso

A resposta à requisição acima. `links` tem um link para cada domínio do seu projeto, além do link em `app.dsplay.tv`.

```json
{
  "status": 200,
  "data": {
    "parent": {
      "id": 1,
      "name": "My Awesome Company"
    },
    "project": {
      "id": 19,
      "name": "A Child Account",
      "key": "0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef",
      "address": {
        "address": "Some Street",
        "number": "100b",
        "city": "Some City",
        "state": "Some State",
        "country": "Brazil",
        "countryCode": "br",
        "postalCode": "11111-111"
      },
      "creation": "2027-01-15T00:00:00+00:00",
      "expiration": "2027-01-30T00:00:00+00:00",
      "active": true,
      "evaluation": true,
      "qrCodesEnabled": true,
      "autoBillingEnabled": false,
      "autoLatePaymentBlockEnabled": false,
      "theme": "dsplay-light",
      "parentId": 1,
      "maxTerminals": 10,
      "quota": 1024,
      "terminalStatusNotificationEnabled": false,
      "links": [
        "https://signage.example.com/project/19",
        "https://app.dsplay.tv/project/19"
      ]
    },
    "billingInfo": {
      "accountType": "business",
      "birthDate": null,
      "taxId": "12345678000190",
      "email": "billing@example.com",
      "phone": "+55 11 5555 0100",
      "address": {
        "address": "Some Street",
        "number": "100b",
        "city": "Some City",
        "state": "Some State",
        "country": "Brazil",
        "countryCode": "br",
        "postalCode": "11111-111",
        "addressExtra": "Some Neighborhood"
      },
      "payment": {
        "method": "bank-slip",
        "frequency": 1,
        "day": 10,
        "due_interval": 5,
        "withholdingPct": 0,
        "withholdingFromInvoiceEnabled": false,
        "withholdingFromTaxInvoiceEnabled": false,
        "externalReferenceCode": "CUST-0001"
      }
    },
    "user": {
      "id": 25,
      "name": "Child Account Manager",
      "username": "child_manager",
      "email": "manager@example.com",
      "registration": "2027-01-15T00:00:00+00:00",
      "active": false,
      "activationCode": "0123456789abcdef0123456789abcdef",
      "activationLinks": [
        "https://api.dsplay.io/user/activate?email=manager%40example.com&activationCode=0123456789abcdef0123456789abcdef"
      ]
    }
  }
}
```

### Ativação

Com `user.active: false`, o usuário não consegue entrar enquanto o link em `data.user.activationLinks` não for aberto. Entregue esse link ao usuário: ao abri-lo, o usuário é ativado e vai para a página de login, no seu próprio domínio quando o seu painel DSPLAY tem um.

O link ativa o usuário, não a conta: envie também `settings.active: true`.

### Erros

| Status | `message` | Causa |
|:--|:--|:--|
| 400 | `Chave de projeto pai inválida` | Chave errada, ou contas filhas não habilitadas no seu projeto: fale com o suporte da DSPLAY. |
| 400 | `Erros de Validação` | Um ou mais campos foram recusados, listados em `errors`. |
| 404 | `Não encontrado` | Um método diferente de `POST`. |
| 413 | `Requisição muito grande` | O corpo passa de 64 KB. |
| 429 | `Muitas requisições. Tente novamente em um minuto.` | Limite de requisições. Aguarde o tempo do header `Retry-After`. |
| 500 | `Erro ao criar a nova conta!` | Falha do nosso lado. |

`errors` é uma lista vazia (`[]`) quando nenhum campo tem problema. Caso contrário, é agrupado por `user`, `project`, `billingInfo` e `settings`, com uma lista de mensagens por campo. A exceção é `settings.evaluationPeriodDays`, uma string simples. Baseie-se no status e nas chaves, não no texto da mensagem.

```json
{
  "status": 400,
  "message": "Erros de Validação",
  "errors": {
    "user": {
      "username": [
        "Login já utilizado"
      ],
      "email": [
        "Email já utilizado"
      ]
    }
  }
}
```

As chaves em `errors` nem sempre são iguais às da requisição. Os campos de `company` e de `settings` aparecem em `project`, exceto `evaluationPeriodDays`. Estes nomes mudam:

| Campo na requisição | Chave em `errors` |
|:--|:--|
| `user.password` | `user.newPassword` |
| `company.address.address`, `.number` | `project.address`, `project.addressNum` |
| `company.address.postalCode` | `project.zipcode` |
| `settings.qrCodesEnabled` | `project.qrcodesEnabled` |
| `billingInfo.taxId` | `billingInfo.taxNumber` |
| `billingInfo.address.number`, `.postalCode` | `billingInfo.addressNum`, `billingInfo.zipcode` |
| `billingInfo.address` (demais campos) | `billingInfo.<campo>`, como `billingInfo.city` |
| `billingInfo.payment.method`, `.frequency`, `.day`, `.dueInterval` | `billingInfo.paymentMethod`, `.paymentFrequency`, `.paymentDay`, `.paymentDueInterval` |
| `billingInfo.payment` (demais campos) | `billingInfo.<campo>`, como `billingInfo.withholdingPct` |
