### Life cycle of NEJsplátka loan

The NEJsplátka loan follows the same status as a regular card payment on the payment gateway. The importance of the different states varies only slightly with regards to the processing of the delivery receipts. 

After initialisation of the NEJsplátka loan (using the method [`loan/init`](Methods-for-NEJsplátka-loan#loan-init-operation)) payment is in state 2 (Payment in progress). The customer chooses from the loan offer and goes through the loan application. If the loan cannot be obtained, the payment will go into status 3 (Payment cancelled) or 6 (Payment declined). The meanings are the same for the e-shop, the order will not be paid by the NEJsplátka loan. Status 3 (Payment cancelled) represents a situation where the customer has terminated the credit process himself. Status 6 (Payment declined) summarises situations in which a decline has occurred or the customer has left the payment process.

If the loan application is approved, the status changes to 4 (Payment confirmed). This typically occurs with online loans within thirty minutes. Technical deadline at the background is 30 days. For the e-shop, the transition to state 4 (Payment confirmed) signals that the goods should be delivered to the customer. The payment gateway can be continuously informed about the status of order processing using the [`loan/logistics`](Methods-for-NEJsplátka-loan#loan-logistics-operation) method and the "ready for pickup" event and the "dispatched"(delivery to address - sent).

If anything should happen resulting in a cancellation before the loan application is approved, please cancel the payment using the `loan/cancel` method. The payment will then go to state 3 (Payment cancelled). Cancellations can be made at any time during the time the payment is in status 2 (Payment in progress) and 4 (Payment confirmed). The use of e-shop payment cancellation for a payment in state 4 should be exceptional, because the customer already has a loan approved at that moment and is awaiting the goods delivery. The option to cancel the payment at this point is available more for dealing with emergencies, unavailability of goods or a customer requests for the change of purchase.

After sending information about the purchase items delivery to the customer (via method [`loan/logistics`](Methods-for-NEJsplátka-loan#loan-logistics-operation)) from the e-shop to the payment gateway, the status changes to 8 (Payment settled). Caution, the "picked_up" (personal pickup - picked up), "delivered" (delivery to address - delivered) events cause the status to change to 8 (Payment settled). The "ready_for_pickup" and "dispatched" events are for information only.

Payment in status 8 (Payment settled) will be paid the next business day. If the delivery information is not provided to the payment gateway within 14 days, the payment will be cancelled. 

The states 1, 5 and 7 are not used for the NEJsplátka loan. During the payment, the current status can be detected using the `payments/status` payment. If you are interested in the more precise status of obtaining a loan or the reason for the cancellation or rejection of a payment, you can also process [detailed status](Methods-for-NEJsplátka-loan#status-detail) of the transaction.

***

### A brief overview of the API methods

|Method| Description
|---|---
|[loan/init](Methods-for-NEJsplátka-loan#loan-init-operation)|Initialisation of the NEJsplátka loan.
|[loan/logistics](Methods-for-NEJsplátka-loan#loan-logistics-operation)|Using this operation, the merchant passes on the data about the delivery or dispatch of the goods to the customer.
|[loan/cancel](Methods-for-NEJsplátka-loan#loan-cancel-operation)|Via this operation the merchant can cancel the NEJsplátka loan.
|[loan/refund](Methods-for-NEJsplátka-loan#loan-refund-operation)|Execution of a refund for the NEJsplátka loan.

The parameters in **Bold** are mandatory for calls.

--------
### <i class="icon-refresh"></i>`loan/init` method <a name="loan-init-operation">&nbsp;</a>

```POST https://api.platebnibrana.csob.cz/api/v1.9/loan/init```

The operation initialises the NEJsplátku payment (loan@shop). 

| Item | Type | Description
|---|---|---
|**merchantId**	|*String*|Merchant ID assigned by the payment gateway.
|**orderNo**	|*String*|The reference number of the order used for matching payments, which will also be stated on the bank statement. Numeric value, maximum length is 10 digits.
|**purchaseId**	|*String*|Customer order identification, such as cart identification at the merchant. The payment gateway checks the uniqueness of payments of the NEJsplátka type for the given merchant, i.e. it is not possible to initialise two NEJsplátka loans with the same `purchaseId` for one basket. However, it is possible to pay for one basket by another payment method (e.g. after rejecting the NEJsplátky payment). The maximum length is 50 characters.
|**dttm**|String|Date and time the request was sent in the format `YYYYMMDDHHMMSS`.
|**clientIp**|String|IP address of the customer (the browser IP) accessing the merchant's e-shop, ipv4 or ipv6 format.
|**totalAmount**|*Number*|Total price in hundredths of the base currency. This value will be displayed on the payment gateway as the total amount to be paid.
|**currency**	|*String*|Currency code. Allowed values: `CZK`.
|**returnUrl**	|*String*|URL address to which the client will be redirected back to the e-shop in case of cancellation by the customer. The maximum length is 300 characters. When redirecting back to the e-shop, the same [parameter set](Basic-methods#eshop-return-params) is passed as in the case of returning from the payment gateway when paying by card.
|**returnMethod**	|*String*|The method of returning to the e-shop URL. Allowed values `POST`, `GET`. The recommended method is `POST`.
|customer	|*Object*	|Customer information that will be used to settle the NEJsplátky payment at the financial institution. Description of parameters - [see list](Methods-for-NEJsplátka-loan#customer).
|merchantData	|*String*|Any auxiliary data that will be returned in the redirect from the payment gateway to the merchant's site. Can serve for example to maintain the continuous process on the e-shop, must be coded in BASE64. The maximum length after encoding is 255 characters.
|**language**	|*String*|Preferred language version that is displayed to the customer at the payment gateway (the payment gateway is displayed if the customer has cancelled the comparison and is redirected back to the merchant). Allowed values: `cs`,`en`,`de`,`fr`,`hu`,`it`,`ja`,`pl`,`pt`,`ro`,`ru`,`sk`,`es`,`tr`,`vi`,`hr`,`sl`,`sv`.
|**signature**	|*String*|Request signature, encoded in BASE64.

-----
>#### **customer** - customer data <a name="customer">&nbsp;</a>

| Item | Type | Description
|---|---|---
|firstName|*String*|Customer's first name, max. Length 20 characters.
|lastName|*String*|Customer surname, max. Length 20 characters.
|email|*String*|Email address, max. Length 20 characters.
|phone|*String*|Customer's phone, max. Length 16 characters.
|billingAddress|*String*|Customer billing address, description of parameters - [see list](Methods-for-NEJsplátka-loan#customer).
|shippingAddress|*String*|Customer delivery address, description of parameters - [see list](Methods-for-NEJsplátka-loan#customer).

-----
>#### **address** - customer address <a name="address">&nbsp;</a>

| Item | Type | Description
|---|---|---
|address1|*String*|The first line of the address, max. Length 25 characters.
|address2|*String*|The second line of the address, max. Length 25 characters.
|city|*String*|City, max. Length 20 characters.
|zip|*String*|ZIP code, max. Length 10 characters.
|country|*String*|Country, max. Length 20 characters.

------

***Example of request (without customer information):***
```JSON
{
  "merchantId":"M1MIPS0000",
  "orderNo":"51966",
  "purchaseId":"ZA0019S51966-1",
  "dttm":"20220125131559",
  "clientIp":"192.0.2.2",
  "totalAmount":1789600,
  "currency":"CZK",
  "returnUrl":"https://shop.example.com/return",
  "returnMethod":"POST",
  "merchantData":"some-base64-encoded-merchant-data",
  "language":"cs",
  "signature":"base64-encoded-signature-of-payment-request"
}
```

***Example of request (including customer information):***
```JSON
{
  "merchantId":"M1MIPS0000",
  "orderNo":"51966",
  "purchaseId":"ZA0019S51966-1",
  "dttm":"20220125131559",
  "clientIp":"2001:db8:1:2:3:4:5:6",
  "totalAmount":1789600,
  "currency":"CZK",
  "returnUrl":"https://shop.example.com/return",
  "returnMethod":"POST",
  "customer": {
      "firstName": "Adam",
      "lastName": "Nový",
      "email": "adam@example.com",
      "phone": "+420800300300",
      "billingAddress": {
        "address1":"Radlická 333",
        "city":"Praha 5",
        "zip":"15000",
        "country":"CZ"
      }
  },
  "merchantData":"some-base64-encoded-merchant-data",
  "language":"cs",
  "signature":"base64-encoded-signature-of-payment-request"
}
```

#### Return values <a name="loan-init-return-values">&nbsp;</a>

| Item | Type | Description
|---|---|---
|**payId**|*String*|Unique payment ID (assigned by the payment gateway in the init operation, contains a 15-character string).
|**dttm**|*String*|Date and time of the response in the format `YYYYMMDDHHMMSS`.
|**resultCode**|*Number*|The result of the operation, [see list](API-Integration#operation-return-code).
|**resultMessage**|*String*|Text description of the operation result.
|paymentStatus|*Number*|Payment status, see [payment lifecycle](Payment-lifecycle#trx-life-cycle).
|comparisonUrl|*String*|URL for redirecting the customer for comparison, filled in if `resultCode` is` 0`. 
|**signature**|*String*|Response signature, encoded in BASE64.

***Example of return values for loan/init operation --successfully initialised payment:***
```JSON
{
  "payId":"cae6684c199e@HA",
  "dttm":"20220125131601",
  "resultCode": 0,
  "resultMessage":"OK",
  "paymentStatus": 2,
  "comparisonUrl": "https://www.usetreno.cz/...",
  "signature":"base64-encoded-response-signature"
 }
```


In the event of an invalid request, the payment gateway returns a response containing a description of the error. A detailed description can be found on the [API Integration](API-Integration).

--------
### <i class="icon-refresh"></i>`loan/logistics` method <a name="loan-logistics-operation">&nbsp;</a>

```PUT https://api.platebnibrana.csob.cz/api/v1.9/loan/logistics```

Using this operation, the merchant transmits the details of the delivery or dispatch of the goods to the customer.

| Item | Type | Description
|---|---|---
|**merchantId**	|*String*|Merchant ID assigned by the payment gateway.
|**payId**		|*String*|payID of payment.
|**event**		|*String*|method of delivery of goods, Allowed values: `delivered`, `picked_up`, `dispatched`, `ready_for_pickup`.
|**dttm**		|*String*|Date and time the request was sent in the format `YYYYMMDDHHMMSS`.
|**signature**	|*String*|Request signature, encoded in BASE64.

------

***Example of request***
```JSON
{
  "merchantId":"M1MIPS0000",
  "payId":"cae6684c199e@HA",
  "event":"delivered",
  "dttm":"20220125131610",
  "signature":"base64-encoded-request-signature"
}
```

#### Return values

| Item | Type | Description
|---|---|---
|**payId**|*String*|Unique payment ID (assigned by the payment gateway in the `loan / init` operation, contains a 15-character string).
|**dttm**|*String*|Date and time of the response in the format `YYYYMMDDHHMMSS`.
|**resultCode**|*Number*|The result of the operation, [see list](API-Integration#operation-return-code).
|**resultMessage**|*String*|Text description of the operation result.
|paymentStatus|*Number*|Payment status, see [payment lifecycle](Payment-lifecycle#trx-life-cycle).
|statusDetail|*String*|Detailed status of payment [detailed status](Payment-lifecycle#status-detail), contains, for example, the reason for refusing the payment, for possible values see [list](Methods-for-NEJsplátka-loan#status-detail).
|**signature**|*String*|Response signature, encoded in BASE64.

***Example of return values for loan/logistics operation:***

```JSON
{
  "payId":"cae6684c199e@HA",
  "dttm":"20220125131612",
  "resultCode": 0,
  "resultMessage":"OK",
  "paymentStatus": 7,
  "signature":"base64-encoded-response-signature"
 }
```


--------
### <i class="icon-refresh"></i>`loan/cancel` method <a name="loan-cancel-operation">&nbsp;</a>

```PUT https://api.platebnibrana.csob.cz/api/v1.9/loan/cancel```

Using this operation, the merchant can cancel the NEJsplátky payment, the reason for the cancellation is provided in the input parameters.

| Item | Type | Description
|---|---|---
|**merchantId** |*String*|Merchant ID assigned by the payment gateway.
|**payId**    |*String*|PayID of payment.
|**reason**   |*String*|Reason for cancellation of payment by the merchant, Allowed values:<br/> `aborted`for a customer cancelled order<br/>`other_payment` for a situation where the customer has decided to change the method of payment<br/>`undeliverable` in case the order was cancelled due to non-delivery (for example: an uncollected parcel)<br/>`unavailable` in case of order cancellation due to unavailability of goods<br/> `abandoned` in case the customer does not complete the order (only if the e-shop requires additional steps to complete the order after confirmation of the NEJsplátky payment)<br/>`changed` in case the customer has changed the order and it has therefore expired<br/>`unprocessed` for other reasons on the part of the e-shop, which led to the impossibility to complete/fulfil the order.
|**dttm**   |*String*|Date and time the request was sent in the format `YYYYMMDDHHMMSS`.
|**signature**  |*String*|Request signature, encoded in BASE64.

------

***Example of request***
```JSON
{
  "merchantId":"M1MIPS0000",
  "payId":"cae6684c199e@HA",
  "reason":"aborted",
  "dttm":"20220125131630",
  "signature":"base64-encoded-request-signature"
}
```

#### Return values

| Item | Type | Description
|---|---|---
|**payId**|*String*|Unique payment ID (assigned by the payment gateway in the `loan/init` operation, contains a 15-character string).
|**dttm**|*String*|Date and time of the response in the format `YYYYMMDDHHMMSS`.
|**resultCode**|*Number*|The result of the operation, [see list](API-Integration#operation-return-code).
|**resultMessage**|*String*|Text description of the operation result.
|paymentStatus|*Number*|Payment status, see [payment lifecycle](Payment-lifecycle#trx-life-cycle).
|statusDetail|*String*|Detailed status of payment [detailed status](Payment-lifecycle#status-detail), contains, for example, the reason for the rejection of the payment, for possible values see [list](Methods-for-NEJsplátka-loan#status-detail).
|**signature**|*String*|Response signature, encoded in BASE64.

***Example of return values for loan/cancel operation:***

```JSON
{
  "payId":"cae6684c199e@HA",
  "dttm":"20220125131633",
  "resultCode": 0,
  "resultMessage":"OK",
  "paymentStatus": 3,
  "signature":"base64-encoded-response-signature"
 }
```


--------
### <i class="icon-refresh"></i>`loan/refund` method <a name="loan-refund-operation">&nbsp;</a>

```PUT https://api.platebnibrana.csob.cz/api/v1.9/loan/refund```

By calling the operation, the buyer is asked to return the funds. Applies to payments that have already been processed. It is also possible to make a so-called partial return by filling in the optional parameter `amount`. The partial refund can be performed repeatedly, provided that the amount in the `amount` parameter must be less than the difference between the original authorized amount and the amount of the partial returns made (approved) so far.

| Item | Type | Description
|---|---|---
|**merchantId**	|*String*|Merchant ID assigned by the payment gateway.
|**payId**		|*String*|Unique payment ID (assigned by the payment gateway in the init operation).
|**dttm**		|*String*|Date and time the request was sent in the format `YYYYMMDDHHMMSS`.
|amount		|*Number*|Required amount for a partial return in hundredths of the base currency. Optional for a full return.
|**reason**		|*String*|The reason of return, Allowed values:<br/>`law_partial` - withdrawal from the contract within the legal deadline, apply for part of the purchase<br/>`law_full` - withdrawal from the contract within the legal deadline, the whole purchase<br/>`partial` - the customer returned part of the purchase<br/>`full` - the customer returned the entire purchase, termination of the purchase agreement.
|**date**		|*String*|Date of the goods customer´s return, format `YYYYMMDD`
|**signature**	|*String*|Request signature, encoded in BASE64.

------

***Example of request***
```JSON
{
  "merchantId":"M1MIPS0000",
  "payId":"cae6684c199e@HA",
  "dttm":"20220125131715",
  "reason":"law_partial",
  "date":"20190830",
  "signature":"base64-encoded-request-signature"
}
```


#### Return values

| Item | Type | Description
|---|---|---
|**payId**|*String*|Unique payment ID (assigned by the payment gateway in the `loan/init` operation, contains a 15-character string).
|**dttm**|*String*|Date and time of the response in the format `YYYYMMDDHHMMSS`.
|**resultCode**|*Number*|The result of the operation, [see list](API-Integration#operation-return-code).
|**resultMessage**|*String*|Text description of the operation result.
|paymentStatus|*Number*|Payment status, see [payment lifecycle](Payment-lifecycle#trx-life-cycle).
|statusDetail|*String*|Detailed status of payment [detailed status](Payment-lifecycle#status-detail), contains, for example, the reason for the rejection of the payment, for possible values see [list](Methods-for-NEJsplátka-loan#status-detail).
|**signature**|*String*|Response signature, encoded in BASE64.


Processing of this operation is asynchronous, the parameter `paymentStatus` in the return values therefore contains the current status of the payment request (*Payment settled*), the status of the payment request can be monitored via` payment/status`.

***Example of return values for loan/refund operation:***

```JSON
{
  "payId":"cae6684c199e@HA",
  "dttm":"20220125131718",
  "resultCode": 0,
  "resultMessage":"OK",
  "paymentStatus": 8,
  "signature":"base64-encoded-response-signature"
 }
```


## Detailed status of the NEJsplátka loan method <a name="status-detail">&nbsp;</a>

The payment method NEJsplátka supports [detailed status](Payment-lifecycle#status-detail) only payment states 2, 3, 6 and 10.

### Detailed status of NEJsplátka loan | state 2 "Payment in progress"

For payments in state `2 - Payment in progress` the payment gateway distinguishes the following detailed statuses:

| statusDetail | Description
|---|---
|`processing.initiated#loan`|payment initiated, buyer redirected to Ušetřeno.cz page
|`processing.initiating#loan`|buyer is redirected to Ušetřeno.cz page
|`processing.comparing#loan`|a comparison is in progress
|`processing.declined#loan`|the buyer is back on Ušetřeno.cz page due to rejection by the financial institution
|`processing.expired#loan`|the buyer is back on Ušetřeno.cz page due to expiration of the application at the financial institution
|`processing.cancelled#loan`|the buyer is back on Ušetřeno.cz page due to cancellation by the buyer by the financial institution
|`processing.provider_selected#loan`|the buyer is at the financial institution
|`processing.contracting#loan`|the buyer is in process of completing the loan application
|`processing.scoring-in-progress#loan`|scoring in progress
|`processing.approved#loan`|the loan is approved
|`processing.signed#loan`|contract is signed

### Detailed status of NEJsplátka loan | state 3 "Payment cancelled"

For payments cancelled by the merchant (after the merchant called the operation [`loan/cancel`](Methods-for-NEJsplátka-loan#loan-cancel-operation)) the payment gateway distinguishes the following detailed statuses:

| statusDetail | Description
|---|---
|`canceled.back-to-shop#loan`|the customer on Ušetřeno.cz page clicked on “cancel the request and return to the e-shop”
|`canceled.aborted#loan`|cancellation by the merchant - the buyer cancelled the order
|`canceled.other_payment#loan`|cancellation by the merchant - the buyer requested to use a different method of payment
|`canceled.undeliverable#loan`|cancellation by the merchant - the buyer did not pick up the goods/undeliverable
|`canceled.unavailable#loan`|cancellation by the merchant - goods unavailable
|`canceled.abandoned#loan`|cancelled by the merchant - the order was not completed by client/customer
|`canceled.changed#loan`|cancelled by the merchant - the client/customer has changed the order
|`canceled.unprocessed#loan`|cancelled by the merchant - the order cannot be processed

### Detailed status of NEJsplátka loan | state 6 "Payment declined"

For rejected payments, the payment gateway distinguishes the following detailed statuses:

| statusDetail | Description
|---|---
|`declined.not_started#loan`|the buyer did not arrive from the e-shop to first step on Ušetřeno.cz page
|`declined.abandoned#loan`|buyer left the Ušetřeno.cz page
|`declined.comparison#loan`|declined in Ušetřeno.cz
|`declined.expired#loan`|expiry of the application in Ušetřeno.cz
|`declined.not_guaranteed#loan`|the financial institution does not provide a guarantee of payment within the limit (timeout)
|`declined.undelivered#loan`|the merchant did not deliver the goods within the limit (timeout)

### Detailed status of NEJsplátka loan | state 10 "Payment refunded"

For payments that have been refunded, the payment gateway distinguishes between the following detailed statuses:

| statusDetail | Description
|---|---
|`refunded.full#loan`|full refund made (one or several partial refunds)
|`refunded.partial#loan`|partial refund made (one or several partial refunds, where the amount of the original payment has not been reached)




