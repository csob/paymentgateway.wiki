### New features in the Gateway v1.7 (and the eAPI 1.7)

**MasterPass**

Payment gateway now supports digital wallets based on the global MasterPass standard. The new payment method is available for all merchants and their customers on the payment gateway (without the need to implement MasterPass functionality in the e-shop). We also offer new API integration of MasterPass for merchants who want to offer their customers a more convenient way to pay with MasterPass without leaving the shop. New API operation (`payment/masterpass`) allows you to extract shipping and billing data from the digital wallet, making your checkout experience faster and more convenient (as the customer do not need to type their address and other data). 

We expect to launch MasterPass support by mid February 2017. However you can develop and test already now, based on eAPI 1.7 documentation.

**Payment Button ČSOB and ERA**

Payment buttons of ČSOB and ERA (invoke of transfer from a current account with a real time payment guarantee) . 
Similar to MasterPass, the payment buttons are available both on the payment gateway and for direct implementation in your e-shop (using new eAPI operation `payment/button`).

We expect to launch full support for payment buttons in April 2017. However you can develop and test already now, based on eAPI 1.7 documentation.

### New features in the Gateway v1.6 (and the eAPI 1.6)

**One click Payment**

One click Payment is an improved versions of the "recurrent payment" available in eAPI 1.5. Processing is now more reliable as we added measures to improve resilience to communication issues between the shop and gateway. This payment methods allows you to process returning customers' payments just with one click. 

**Dynamic transaction time (TTL)**

Customers has a fixed time of 30 minutes to complete the transaction on the gateway in versions 1 and 1.5. Starting with 1.6, you can dynamically set this time for each transaction. This feature will help you e.g. when selling services that rely on external reservation systems (e.g. when settling tickets that you are able to hold in external system for 15 minutes). Limiting the transaction processing time on the gateway will help you to prevent payments from customers received after their ticket hold expired. 

**Ability to generate encryption keys entirely on your own**

We offer all merchant a convenient and secure way of generating keys online (using our own online generator, that stores locally your keys and submits the public key to the bank). If you want to generate key completely on your own now, you can do so. 

**Multibranding support**

Shops selling under multiple brands (the seller being one entity) can use the multibrading feature of the gateway. Both colour scheme and merchant logo can be set for each transaction, using parameters newly introduced in eAPI 1.6. 

**API extension concept**

API extensions bring new functionality without any impact on the core API methods. It is easier to add them, because the extension do not impact calculation of the cryptographic signature. The extension, rolled out with eAPI 1.6, adds settlement date to the transaction response. You can therefore streamline your accounting processes, knowing the settlement date to your merchant account already at the moment of transaction authorisation. 