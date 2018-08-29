**CAUTION: these cards are for use on the integration environment only (which is simulating the payment authorization). Using a card which is not listed here will not allow you to progress with the transaction beyond the main payment page of the gateway.**

If you are looking for a way how to perform the acceptance test transactions required by the bank after contract conclusion in order to activate the payments on your page, please use the following [test case steps guide](https://github.com/csob/paymentgateway/wiki/How-to-Switch-to-the-Live-Environment) and only the cards listed in the guide.  

***

The integration environment of the payment gateway performs simulated authentication and authorization in order to test your integration without actually “moving the money”. All the processes are the same as in the live environment, i.e. the gateway detects the 3D-Secure status of the card first and then (depending on the result of the 3D-Secure) continues to authorization. In order to simulate the various transaction combinations, we provide test cards and CVC values you can combine to achieve the desired transaction scenarios. 

Please choose the CVC value to simulate the transaction authorization result (i.e. paid / not paid and the various reasons why the transaction is not paid for). Use the card number to simulate the various 3D-Secure results. 

If you want to test as fast as possible, use the card without 3D-Secure (listed below). You will not be redirected to the simulated 3D-Secure process (which takes some 10-15 seconds to complete). Please make sure you test your shop integration for both authorized and declined transactions! We recommend implementation of a very user friendly graceful exit from the “payment declined” situation in order to let the customer pay using a different channel and not to lose the sale. 

## VISA cards for testing

| Card number | Description
|:-:|---
|**4154610001000209**|VISA card **without 3D-Secure**. Continues to authorization without redirect to authentication. 
|**4125010001000208**|3DS VISA card. Simulation of **successful** cardholder authentication in 3D-Secure, continues to authorization
|4140920001000209|3DS VISA card. Simulation of  **unsuccessful** cardholder authentication in 3D-Secure, does not continue to authorization, customer has to use a different card.
|4154610001000225|3DS VISA card. Simulation of  **incomplete** cardholder authentication in 3D-Secure, continues to authorization
|4154610001000217|3DS VISA card. Simulation of 3D-Secure error in the issuer's system, customer has to use a different card.
|4154610001000308|VISA card. Simulation of VISA 3D-Secure server unavailability. Continues to authorization without redirect to authentication. 
|4154610001000407|VISA card. Simulation of a wrong reply from the VISA 3D-Secure server. Continues to authorization without redirect to authentication.  

## Mastercard cards for testing

| Card number | Description
|:-:|---
|**5542860001000224**|MC card **without 3D-Secure**. Continues to authorization without redirect to authentication. 
|**5168440001000202**|3DS MC card. Simulation of **successful** cardholder authentication in 3D-Secure, continues to authorization
|5402980001000211|3DS MC card. Simulation of  **unsuccessful** cardholder authentication in 3D-Secure, does not continue to authorization, customer has to use a different card.
|5542860001000232|3DS MC card. Simulation of  **incomplete** cardholder authentication in 3D-Secure, continues to authorization
|5542860001000323|MC card. Simulation of MC 3D-Secure server unavailability. Continues to authorization without redirect to authentication. 
|5542860001000216|3DS MC card. Simulation of 3D-Secure error in the issuer's system, customer has to use a different card.
|5542860001000422|MC card. Simulation of a wrong reply from the MC 3D-Secure server. Continues to authorization without redirect to authentication.  

## DINERS cards for testing

| Card number | Description
|:-:|---
|30569309025904|DINERS card (no 3DS verification).
|38520000023237|DINERS card (no 3DS verification).

## Oneclick payment tests

| Card number | Description
|:-:|---
|**5332290001000202**|Use this card to test declined oneclick payment (e.g. due to insufficient funds) when using the `payment/recurrent` method (v1 and v1.5) or `payment/oneclick/start` (v1.6). Register this card for oneclick payment (this transaction will be authorised). Then try to pay using this card under the oneclick payment scheme and make your e-shop processes the transaction decline properly.

## Testing of issuer and regional limitations

| Card number | Description
|:-:|---
|**4407520211155310**|If you intend to limit your card acceptance to ČSOB cards only, please use this card for testing. All other cards will not be usable - you will receive the in-line validation error "merchant accepts ČSOB cards only" when entering the card to the gateway. 
|**4550550001000207**|Simulates card issued in the CZ & SK region. Use this card in case you want to test acceptance limitation to cards issues only in the Czech republic and Slovakia. This card simulates a card issued in other European country. 
|**4543320001000205**|Simulates card issued outside of Europe. Use this card in case you want to test acceptance limitation to cards issues only in Europe. This card simulates a card issued in the USA. 

## Transaction authorization rules

### CVC/CVV value

| CVC/CVV | Description
|:-:|---
| 200|General decline
| 300|Insufficient funds
| 400|Blocked card
| 500|Simulation of authorization technical error (result will be shown only after 30 seconds timeout)
| xxx|Any other value results in **successful authorization** when you use the above listed test cards

### Expiry Date

You can enter any current or future value for MM/RR. The value does not impact the result of the authorization in any way.