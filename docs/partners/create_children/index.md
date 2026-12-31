---
parent: Partners
nav_order: 1
---
# Custom Registration

As an official DSPLAY partner, you can register child accounts from your own website. The child account is attached to yours as soon as it is created.

## Custom Registration Flow

![Flow](./assets/flow.jpg)

>**IMPORTANT!**
>
>Always send the `/createChildAccount` request FROM A BACK-END service: the project key must never be exposed on the UI.

## Endpoint

```
POST https://api.dsplay.io/project/createChildAccount/<your_project_key>
```

`<your_project_key>` is the key of your project, shown in the project information view. Child accounts must be enabled for that project: ask DSPLAY support.

>**Already integrated?** Only the hostname changes, to `api.dsplay.io`.

>**Correction: `payment.frequency`** is the number of **months** between payments (`1` is monthly, `12` is yearly). This page used to describe it as invoices per year, which is the opposite. If you followed that description, check the values your integration sends.

>**Correction: `settings.quota`** is in **MB**. This page used to say bytes: if your integration sends bytes, convert the value.

## Request

### Headers

- **`Content-Type`**: `application/json`
- **`Accept-Language`** (optional): messages are in English by default, and in Portuguese when `pt-BR` is the preferred language. It also sets how dates with slashes are read (see [Dates](#dates)).

The body is limited to 64 KB.

### Example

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

### Parameters

Only the fields marked **required** must be sent. Flags are `true` or `false` and default to `false`. Text fields take up to 255 characters unless stated otherwise, and no emoji.

#### `user`

| Field | Type | Description |
|:--|:--|:--|
| `username` | string | **Required.** 3 to 45 characters: lowercase letters, numbers and `_`. |
| `name` | string | **Required.** Name of the account's main user. |
| `email` | string | **Required.** E-mail of the main user. |
| `password` | string | **Required.** 8 to 100 characters: letters (no accents), numbers and `_ ! @ # $ % & ( ) *`. Weak passwords are refused; mixing lowercase, uppercase and numbers or symbols avoids it. |
| `active` | boolean | `false` (default): the user signs in only after [activation](#activation). |

Username and e-mail must not be in use.

#### `company`

| Field | Type | Description |
|:--|:--|:--|
| `name` | string | **Required.** Name of the new account. |
| `website` | string | A URL. `http://` is added when there is no scheme. |
| `phone` | string | Digits, spaces and `-`, with an optional leading `+`. Up to 45 characters. |
| `email` | string | Default: `user.email`. |
| `address.address` | string | **Required.** Street. |
| `address.number` | string | **Required.** Up to 10 characters. |
| `address.city` | string | **Required.** Up to 100 characters. |
| `address.state` | string | **Required.** Up to 100 characters. |
| `address.countryCode` | string | **Required.** [ISO 3166-1 alpha-2](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2#Officially_assigned_code_elements) code, e.g. `br`. |
| `address.postalCode` | string | Up to 45 characters. |

#### `billingInfo`

| Field | Type | Description |
|:--|:--|:--|
| `accountType` | string | **Required.** `personal` or `business`. |
| `taxId` | string | **Required.** Up to 200 characters. Stored in lowercase, with letters and numbers only. |
| `birthDate` | string | **Required** for `personal`. Full ISO 8601 date and time, e.g. `1980-01-01T00:00:00Z`. |
| `name` | string | Default: `company.name`. Up to 200 characters. |
| `email` | string | Default: `company.email`. Separate several addresses with commas. |
| `phone` | string | Default: `company.phone`. |
| `address.address` | string | Default: company's. |
| `address.number` | string | Default: company's. Up to 45 characters. |
| `address.city` | string | Default: company's. |
| `address.state` | string | Default: company's. |
| `address.countryCode` | string | Default: company's. |
| `address.postalCode` | string | Default: company's. |
| `address.addressExtra` | string | Neighborhood. **Required** when the billing country is `br`. |

#### `billingInfo.payment`

All fields are optional.

| Field | Type | Description |
|:--|:--|:--|
| `method` | string | `bank-slip`, `booklet`, `payment-link`, `subscription`, `credit-card` or `bank-transfer`. |
| `frequency` | integer | **Months** between payments: `1` monthly, `3` quarterly, `6` every six months, `12` yearly. From `1` to `24`; send whole numbers. |
| `day` | integer | Preferred payment day, `1` to `31`. |
| `dueInterval` | integer | Payment due interval in days, `1` to `31`. |
| `withholdingPct` | number | Withholding at source, `0` to `100`. |
| `withholdingFromInvoiceEnabled` | boolean | Deduct the withholding from the invoice (bank slip). |
| `withholdingFromTaxInvoiceEnabled` | boolean | Deduct the withholding from the tax invoice. |
| `externalReferenceCode` | string | Your own reference for this customer, in plain text. A JSON object is refused. |

#### `settings`

| Field | Type | Description |
|:--|:--|:--|
| `timezone` | string | **Required.** A [time zone identifier](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones) such as `America/Recife`, case-sensitive. |
| `theme` | string | `dsplay-light` or `dsplay-dark`. Default: your project's theme. |
| `maxTerminals` | integer | Terminals the account can activate; `0` allows none. Absent or `null`: unlimited. Negative values are refused. |
| `quota` | integer | Storage in **MB**. Default: `256` (also when `null`). `0` is unlimited. |
| `active` | boolean | Whether the account is active. Default: `false`: its users cannot sign in on your own domain until the account is active, even after [activation](#activation). |
| `evaluationPeriodDays` | integer | Evaluation period in days. Default: `15`; `0` is no evaluation. Send a number, not a string. |
| `qrCodesEnabled` | boolean | Enables QR Codes. |
| `terminalStatusNotificationEnabled` | boolean | Enables terminal status notifications. |
| `autoBillingEnabled` | boolean | Generates invoices automatically. |
| `autoLatePaymentBlockEnabled` | boolean | Blocks the account automatically on late payment. |
| `activationDate` | string | Activation [date](#dates). |
| `gracePeriodEndDate` | string | End of the grace period, a [date](#dates). |

### Dates

`settings.activationDate` and `settings.gracePeriodEndDate` take `yyyy-MM-dd`, which always works. Dates with slashes are read as `MM/dd/yyyy`, or as `dd/MM/yyyy` when `Accept-Language` is `pt-BR`.

`billingInfo.birthDate` is different: it only takes a full ISO 8601 date and time.

## Response

The HTTP status equals the `status` field.

### Success Example

The response to the request above. `links` has one link for each domain of your project, plus the one on `app.dsplay.tv`.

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

### Activation

With `user.active: false`, the user cannot sign in until the link in `data.user.activationLinks` is opened. Deliver that link to the user: opening it activates the user and goes to the sign-in page, on your own domain when your DSPLAY dashboard has one.

The link activates the user, not the account: send `settings.active: true` as well.

### Errors

| Status | `message` | Cause |
|:--|:--|:--|
| 400 | `Invalid parent key` | Wrong key, or child accounts are not enabled for your project: ask DSPLAY support. |
| 400 | `Validation Errors` | One or more fields were refused, listed in `errors`. |
| 404 | `Not found` | A method other than `POST`. |
| 413 | `Request too large` | The body is over 64 KB. |
| 429 | `Too many requests. Try again in a minute.` | Rate limit. Wait for the `Retry-After` header. |
| 500 | `Error creating the new account!` | Failure on our side. |

`errors` is an empty list (`[]`) when no field is at fault. Otherwise it is grouped by `user`, `project`, `billingInfo` and `settings`, with a list of messages per field. The exception is `settings.evaluationPeriodDays`, a plain string. Rely on the status and the keys, not on the message text.

```json
{
  "status": 400,
  "message": "Validation Errors",
  "errors": {
    "user": {
      "username": [
        "Username already taken"
      ],
      "email": [
        "Email already taken"
      ]
    }
  }
}
```

The keys in `errors` do not always match the request. Fields of `company` and of `settings` are reported under `project`, except `evaluationPeriodDays`. These names change:

| Request field | Key in `errors` |
|:--|:--|
| `user.password` | `user.newPassword` |
| `company.address.address`, `.number` | `project.address`, `project.addressNum` |
| `company.address.postalCode` | `project.zipcode` |
| `settings.qrCodesEnabled` | `project.qrcodesEnabled` |
| `billingInfo.taxId` | `billingInfo.taxNumber` |
| `billingInfo.address.number`, `.postalCode` | `billingInfo.addressNum`, `billingInfo.zipcode` |
| `billingInfo.address` (other fields) | `billingInfo.<field>`, e.g. `billingInfo.city` |
| `billingInfo.payment.method`, `.frequency`, `.day`, `.dueInterval` | `billingInfo.paymentMethod`, `.paymentFrequency`, `.paymentDay`, `.paymentDueInterval` |
| `billingInfo.payment` (other fields) | `billingInfo.<field>`, e.g. `billingInfo.withholdingPct` |
