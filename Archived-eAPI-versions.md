### New features in the Gateway v1.6 (and the eAPI 1.6)

[eAPI v1.6 documentation](https://github.com/csob/paymentgateway/wiki/eAPI-v1.6-EN)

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

### eAPI 1.5

[eAPI v1.5 documentation](https://github.com/csob/paymentgateway/wiki/eAPI-1.5-EN)

### eAPI 1.0

[eAPI v1 documentation](https://github.com/csob/paymentgateway/wiki/eAPI-v1-(English-version))