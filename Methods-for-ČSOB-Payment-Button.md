### A brief overview

|Method| Description
|---|---
|[button/init](Methods-for-ČSOB-Payment-Button#button-init-operation)|Initiation of the payment button payment (pt@shop).

The parameters in **bold** are mandatory for the calls.

--------
### <i class="icon-refresh"></i>`button/init` method <a name="button-init-operation">&nbsp;</a>

```POST https://api.platebnibrana.csob.cz/api/v1.9/button/init```

This method initialises a payment with the payment button (pt@shop) and prepares parameters for redirecting the user from the e-shop to electronic banking. From electronic banking, the user is redirected back to the merchant's e-shop via the payment gateway, which displays the authorization result.

| Item | Type | Description
|---|---|---
|**merchantId**	|*String*|Merchant ID assigned by the payment gateway.
|**orderNo**	|*String*|The reference number of the order used for matching payments, which will also be stated on the bank statement. Numeric value, maximum length is 10 digits.
|**dttm**|String|Date and time the request was sent in the format `YYYYMMDDHHMMSS`.
|**clientIp**|String|IP address of the customer (the browser IP) accessing the merchant's e-shop, ipv4 or ipv6 format.
|**totalAmount**|*Number*|Total price in hundredths of the base currency. This value will be displayed on the payment gateway as the total amount to be paid.
|**currency**	|*String*|Currency code. Allowed values: `CZK`.
|**returnUrl**	|*String*|URL address to which the client will be redirected back to the e-shop. The maximum length is 300 characters. When redirecting back to the e-shop, the same [parameter set](Basic-methods#eshop-return-params) is passed as in the case of returning from the payment gateway when paying by card.
|**returnMethod**	|*String*|The method of returning to the e-shop URL. Allowed values `POST`, `GET`. The recommended method is `POST`.
|brand	|*String*|The payment button that the customer has chosen, allowed value is `csob`. This item is optional from the version 1.9, default value `csob`. 
|merchantData	|*String*|Any auxiliary data that the merchant passes to the gateway, must be BASE64 encoded. The maximum length after encoding is 255 characters. In the case of the “Marketplace” business model, the merchant must identify its retailer using the ID company number and transfer the amount of the total transaction that belongs to that retailer. The data must be entered within square brackets in the format [CompanyID1:amount1;CompanyID2:amount2;CompanyID3:amount3]; this additional data can be placed anywhere within the merchantData entry. A colon ‘:’ must be used to separate the Company ID and amount for each retailer. A semicolon ‘;’ must separate individual retailers. A period ‘.’ is used in amounts to separate decimal places. No semicolon is allowed after the last entry.
|**language**	|*String*|Preferred language version, which is displayed to the customer at the payment gateway (the payment gateway is displayed when returning from electronic banking back to the e-shop, displaying the result of the authorization). Allowed values: `cs`,`en`,`de`,`fr`,`hu`,`it`,`ja`,`pl`,`pt`,`ro`,`ru`,`sk`,`es`,`tr`,`vi`,`hr`,`sl`,`sv`.
|**signature**	|*String*|Request signature, encoded in BASE64.

------

***Example of request***
```JSON
{
  "merchantId":"M1MIPS0000",
  "orderNo":"11345325",
  "dttm":"20220125131559",
  "clientIp":"193.1.2.3",
  "totalAmount":12300,
  "currency":"CZK",
  "returnUrl":"https://shop.example.com/return",
  "returnMethod":"POST",
  "merchantData":"some-base64-encoded-merchant-data",
  "language":"cs",
  "signature":"base64-encoded-signature-of-payment-request"
}
```

#### Return values <a name="button-init-return-values">&nbsp;</a>

| Item | Type | Description
|---|---|---
|**payId**|*String*|Unique payment ID (assigned by the payment gateway in the init operation, contains a 15-character string).
|**dttm**|*String*|Date and time of the response in the format `YYYYMMDDHHMMSS`.
|**resultCode**|*Number*|The result of the operation, [see list](API-Integration#operation-return-code).
|**resultMessage**|*String*|Text description of the operation result.
|paymentStatus|*Number*|Payment status, see [payment lifecycle](Payment-lifecycle#trx-life-cycle).
|redirect|*Object*|Structure containing the necessary parameters for redirection to electronic banking.
|**signature**|*String*|Response signature, encoded in BASE64.

---
>#### **redirect** - redirection parameters

| Item | Type | Description
|---|---|---
|**method**|*String*|HTTP method type, allowed values are `GET`, `POST`.
|**url**|*String*|Redirection URL.
|params|*Map*|Completed only in case of redirection using `POST`, a map containing key-value values, only "value" values (without keys) are inserted into the response signature verification string in the order in which these arrive in the response.


***Example of return values***
```JSON
{
  "payId":"54de9577040c@HA",
  "dttm":"20220125131601",
  "resultCode": 0,
  "resultMessage":"OK",
  "paymentStatus":1,
  "redirect": {
    "method":"GET",
    "url":"https://platebnibrana.csob.cz/pay/example.com/2c72d818-9788-45a1-878a-9db2a706edc5/pt-detect/csob"
  },
  "signature":"base64-encoded-response-signature"
 }
```

Example of a response signature verification string:

```
54de9577040c@HA|20220125131601|0|OK|1|GET|https://platebnibrana.csob.cz/pay/example.com/2c72d818-9788-45a1-878a-9db2a706edc5/pt-detect/csob
```





