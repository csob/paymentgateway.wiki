eAPI 1.6 extension - masked card number for visual card identification & card expiration date for the One Click Payment templates
===

This [extension](eAPI-1.6-extension-concept) returns to the merchant new information related to the One Click Payment Template in addition to the `payment/status` response. In case the payment transaction used to set up the One Click Payment Template was successfully authorised, this extension returns masked card number and expiration.

This extension is not available in the basic setup. Please contact the bank for activation of the extension for your merchant account. 

Impact and extension handling in eAPI 1.6
---

#### Extension parameters in payment/status response

Newly added parameter is `extensions`, contains list of all activated extensions for given operation. Extension `maskClnRP` will be returned only in `payment/status` response in case the payment transaction used to set up the One Click Payment Template was successfully authorised.

##### Description of maskClnRP extension parameters

Parameters in **bold** will always be returned

| Item | Type | Description
|---|---|---
|**extension**|*String*|Extension ID (assigned by the gateway). It is always `maskClnRP` for this particular extension.
|**dttm**|*String*|Date and Time (YYYYMMDDHHMMSS)
|**maskedCln**|*String*|Short masked card number `****XXXX`, where `XXXX` are the last four digits of the card number
|**expiration**|*String*|Card expiration date (`MM/YY`)
|**longMaskedCln**|*String*|Long masked card number `PPPPPP****XXXX`, where `PPPPPP` are the first six digits and `XXXX` are the last four digits of the card number
|**signature**|*String*|Extension signature, BASE64 encoded

Example of a response to `payment/status` call with the `maskClnRP` extension

```
{
  "dttm": "20151119113916",
  "signature": "base64-encoded-response-signature",
  "payId": "3090adf87eda7AK",
  "resultCode": 0,
  "resultMessage": "OK",
  "paymentStatus": 7,
  "authCode": "453708",
  "extensions": [
    {
      "dttm": "20151119113916",
      "signature": "base64-encoded-extension-signature",
      "extension": "maskClnRP",
      "longMaskedCln": "415461****0209",
      "maskedCln": "****0209",
      "expiration": "11/16"
    }
  ]
}
```

Cryptographic signature calculation is based on the string of parameters in exactly the same order as listed in the specification (see above).

```
maskClnRP|20151119113916|****0209|11/16|415461****0209
```

Note: Signature of the core parameters remains unchanged. The `extensions` item does not affect the calculation of the `payment/status` response. Each extension has its own signature. Extension signature and its validation uses the same algorithm (SHA1withRSA).