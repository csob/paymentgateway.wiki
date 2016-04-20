eAPI 1.6 extension - Detailed transaction processing and settlement date/time
===

This [extension](eAPI-1.6-extension-concept) returns to merchant new information of date and time of transaction creation and authorisation and settlement date in addition to `payment/status` response. 

This extension is not available in the basic setup. Please contact the bank for activation of the extension for your merchant account.

### Transaction creation date

Date and time of transaction creation on payment gateway during `payment/init` call. Format is timestamp, `YYYY-MM-DD'T'HH:MM:SS.SSS'Z'`.

### Authorisation date and time

Date and time of authorisation, more precisely it's time of start of authorisation process on the payment gateway (after parameters are validated, before authorisation request is sent to authorisation processor system). Format is `YYYYMMDDHHMMSS`.

### Settlement date

Date of transaction settlement, according to settlement date, transaction is included to daily settlement report. Format is `YYYYMMDD`.


Impact and extension handling in eAPI 1.6
---

#### Extension parameters in payment/status response

Newly added parameter is `extensions`, which contains list of all activated extensions for given operation. Extension `trxDates` will be returned only in `payment/status` response. 

##### Description of trxDates extension parameters

Parameters in **bold** will always be returned

| Item | Type | Description
|---|---|---
|**extension**|*String*|Extension ID (assigned by the gateway). It is always `trxDates` for this particular extension.
|**dttm**|*String*|Date and time of response `YYYYMMDDHHMMSS`
|**createdDate**|*String*|Date and time of transaction creation, `YYYY-MM-DD'T'HH:MM:SS.SSS'Z'` format.
|*authDate*|*String*|Date and time of authorisation, `YYYYMMDDHHMMSS` format, present only if transaction is in authorised
|*settlementDate*|*String*|Date of transaction settlement, `YYYYMMDD` format, present only if transaction is waiting for settlement or settled.
|**signature**|*String*|Extension signature, BASE64 encoded

Example of a response to payment/status call with the `trxDates` extension:

```
{
  "dttm": "20151119113916",
  "signature": "base64-encoded-response-signature",
  "payId": "e80cfaedc3a85BD",
  "resultCode": 0,
  "resultMessage": "OK",
  "paymentStatus": 7,
  "authCode": "453708",
  "extensions": [
    {
      "dttm": "20151119113916",
      "signature": "base64-encoded-extension-signature",
      "extension": "trxDates",
      "createdDate": "2016-04-12T12:06:20.848Z",
      "authDate": "160412100635",
      "settlementDate": "20160412"
    }
  ]
}
```

Cryptographic signature calculation is based on the string of parameters in exactly the same order as listed in the specification (see above).

```
trxDates|20151119113916|2016-04-12T12:06:20.848Z|160412100635|20160412
```

Note: Signature of the core parameters remains unchanged. The extensions item does not affect the calculation of the payment/status response. Each extension has its own signature. Extension signature and its validation uses the same algorithm (SHA1withRSA).