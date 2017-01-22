MasterPass is an online wallet offered by wallet providers (banks and others) on a global infrastructure provided by MasterCard. Customers in the Czech Republic can use the local MasterPass by MasterCard (ex. InCard MasterPass) wallet. As the MasterPass infrastructure is common for all wallet providers and merchants, the wallets can be used globally. 

To use any MasterPass wallet, customers must enrol their card (or cards) to the wallet. Both MasterCard and Visa cards work with MasterPass. The payment itself is faster and more convenient than traditional online card payment. Another benefit for customers in the Central European region is the 3D-Secure waiver applicable for transactions up to €250.

## How to accept MasterPass in my e-shop?

ČSOB Payment Gateway offers two integration scenarios. MasterPass functionality is offered on the payment gateway - as one of the payment options after the redirect from the shop to the gateway. This feature is automatically active for all merchants, without the need to change anything in the (existing) integration between e-shop and gateway.

The second scenario offers a direct integration of MasterPass into your shop, which requires some implementation effort. You need to be on eAPI 1.7 or higher and implement new API methods for invoking and processing MasterPass payment. There is however no need to integrate directly with MasterPass - all the communication is facilitated by the payment gateway. As soon as the MasterPass payment is completed, the payment gateway provides you with the result information and the payment is settled as any other online card payment. 

## What are the benefits of direct integration?

Direct integration makes the payment faster and the whole experience much smoother. There is no redirect to the payment gateway as the MasterPass payment window (lightbox) is opened directly on top of your checkout page. Customers don't leave checkout for payment and we strongly recommend direct integration to all merchants.

## How can I retrieve and use customers' address from MasterPass?

Merchants using the direct integration method can retrieve delivery address during checkout. This feature allows you to "reverse" the checkout flow - the customer does not need to enter delivery and payment details. Everything is drawn from MasterPass. 

ČSOB Payment Gateway supports two integration models:

1. **MasterPass Basic**: your customer goes through the usual checkout flow (selects address, shipping method, final price is calculated) and only at the end of the process, MasterPass is used for payment. 

1. **MasterPass Standard**: customer's address is retrieved from the MasterPass wallet. Merchant uses this address to calculate the final price (which might me location dependent) and calls the payment gateway to finish the transaction using MasterPass. 

The main difference between MasterPass Basic and Standard implementation on the ČSOB payment gateway is the moment the MasterPass wallet is opened for the customer to log-in and select payment/shipping data. When using MasterPass Basic, the wallet is opened at the very end of the checkout process. On the other hand MasterPass Standard flow opens the wallet as soon as the shopping cart is taken to the checkout. Customer selects the delivery/payment data and returns back to the shop for the subsequent steps (order finalisation, final price calculation). The payment itself does not require new interaction of the customer with MasterPass - the payment is processed between the merchant and payment gateway (using set of backend API calls, customer stays in the shop). 

To simplify the implementation for merchants and distinguish between these two MasterPass checkout options, the payment gateway's eAPI uses two distinct API operations for the above described integration models. Please consult the eAPI 1.7 integration documentation (`masterpass/basic` and `masterpass/standard` groups of operations). 

Please note that the MasterPass Standard model requires changes in the process of checkout completion. Additional value for customers can only be created when retrieving the shipping data from MasterPass and skipping the manual step of entering the shipping address during the checkout. 
 
MasterPass Connected Checkout ands MasterPass Express Checkout is currently not supported by the gateway. 

## Which fees apply to MasterPass payments?

MasterPass is now an integral part of the ČSOB Payment Gateway and acceptance of MasterPass payments is not associated with any additional fees. There is no additional monthly fee and transaction fees are the same as for acceptance of "standard" card transactions. 

## I need MasterPass acceptance logo and/or checkout button for my e-shop. How can I get it?

All assets are hosted by MasterCard and shall not be stored locally. All asset links and mandatories for use are summarised in our [documentation](Acceptance-Marks-of-payment-methods-&-card-associations).

## How can I get a wallet? 

Just download the free [MasterPass by MasterCard](http://www.mastercardmobile.cz/en/digital-wallets) application (Apple iOS and Android available, Windows Phone under development). Add one or multiple cards and you are all set. 

## Do I need an actual wallet to implement and test MasterPass direct integration?

We provide a "wallet simulator" as a part of the integration environment for developers. However as soon as you are finished with implementation and testing, you may want to try a real MasterPass transaction on the production system, using a real wallet ([MasterPass by MasterCard](http://www.mastercardmobile.cz/en/digital-wallets) or any other MasterPass wallet). 