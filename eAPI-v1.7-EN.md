Payment Gateway eAPI
===

ČSOB Payment gateway processes transactions from e-shops using an API named “eAPI”, which has two key functions. It is used (1) for client payments in your e-shop (or a mobile application), but it also (2) enables you to manage the payment life cycle, to make refunds etc. Communication between your e-shop and the payment gateway is secured by electronic signatures of all requests and responses.

This  document describes the method of payment gateway integration into the e-shop environment, both for client payments and payment management. The integration includes API implementation into your e-shop environment and secure communication, i.e. certificate generation and its exchange with the bank.<!-- newV1.7 -->

New functions in eAPI v1.7 (compared to eAPI v1.6)
---
eAPI v1.7 introduces support for MasterPass and ČSOB / Poštovní spořitelna payment button direct e-shop integration. Please read more the new payment methods in dedicated articles on [MasterPass](MasterPass-EN) and [payment buttons](Payment-buttons). Opening MasterPass payment in your e-shop (without redirecting the customer to the payment gateway) requires implementation of several [new API functions](eAPI-v1.7-EN#payment-masterpass-desc). Similar implementation i necessary for payment buttons, for which we introduce [new API functions](eAPI-v1.7-EN#payment-button-desc) as well.
<!-- /newV1.7 -->

Document changelog (small changes without feature impact)
---

- [27.01.2017] added a new result code `500, EET rejected`, [see list](eAPI-v1.7-EN#operation-return-code)
- [4.4.2017] added missing `paymentStatus` in response parameters of `payment/button` operation
- [1.8.2017] added a new currency `HRK` and new languages `HR` and `SI`
- [12.9.2017] updated description of MasterPass.client.checkout integration (mpass@shop)
- [30.11.2017] added description of MasterPass.client.checkout integration (mpass@shop) for js callback
- [24.9.2017] added new currencies `RON`, `NOK` and `SEK`

Glossary
---
**3D Secure** - a standard developed and adopted by Visa and MasterCard, offered to customers under the names MasterCard SecureCode and Verified by Visa. It improves security of online payments by cards

**3D Secure on the card issuer side** – verification of the payment by the card issuer; it is done after redirecting from the payment gateway to the card issuer page. The verification itself is typically in the Czech Republic done by typing an SMS code sent to the cardholder’s contact telephone number. Nonetheless, there may be other methods of verification. Not all cards support 3D Secure on the card issuer’s side – differences are handled by the payment gateway and the payment processing is identical from the merchant’s point of view

**3D Secure on the payment gateway side** - security of payments when the cardholder’s sensitive data are not provided to the merchant but they are entered on the merchant’s bank’s website. 3D Secure standard thus prevents unauthorised use of sensitive payment data by the merchant

**API** - an interface between the payment gateway and a e-shop, the specifications of which are contained in this document

**Bank** - Československá obchodní banka, a.s., operator of payment gateway services at https://platebnibrana.csob.cz

**Merchant’s bank** – see Bank

**Payer’s Bank** – see Card issuer

**Cardholder** – see Payer

**e-shop** – an electronic shop operated through a website or a mobile application

**Card** – the payment instrument used by the payer, an umbrella term for credit, debit, prepaid a charge cards

**Cart** – all items of the purchase, where the sum of all item prices, incl. the applicable VAT, corresponds to the transaction value

**Merchant** – e-shop operator, receiver of payments from payers

**Order** – an order and its internal name in the e-shop, comprising all items in the cart. Orders are created as soon as the cart is confirmed by the payer. Payers may pay for the orders by transactions on the payment gateway. Orders, as well as assignment of transactions to orders, are fully managed by the e-shop. Order management on the e-shop side also includes changes to order statuses to reflect the transaction statuses on the gateway.

**PCI DSS** - Payment Card Industry Data Security Standard (for more information go to www.pcistandard.cz)

**Payment** – see Transaction

**Payer** – a user who has purchased items in an e-shop, confirmed an order and wants to pay by a card

**POS Merchant** – the bank system for transaction management by the merchant’s staff

**Transaction status** – a unique transaction status within its life cycle defined by the payment gateway; it can be detected by the merchant using the API at any moment

**Transaction** – if the order is paid by a card, it is created upon the payer is redirected to the gateway. The transaction has unique identification and it is managed by the gateway through pre-defined statuses

**Payment gateway transaction** – see Transaction

**Card issuer** – a bank or another financial institution maintaining the cardholder’s account, it provides transaction settlement and, during the transaction, it verifies the cardholder within 3D Secure on the issuer side

**E-shop customer** – see Payer.

Payment Process
---
**From the e-shop payer’s point of view**, the payment is done in a standard way; it is similar to other solutions used by banking houses in the Czech Republic. After the purchase has been completed, the payer is redirected to the payment gateway to fill out the card details and to confirm the payment. If the 3D Secure verification has been set up in the card, the payer is redirected to their bank’s page where the verification will take place. In the Czech environment, the verification is typically done by a SMS message which the bank sends to the payer’s mobile telephone; the payer then enters the code in the verification form. Then, the payment is done, the payer is notified about its result and redirected back to the e-shop.

[[img/en/payment-process-highlevel-en.png | height=481px]]

**Under the hat**, much more events take place which the payer cannot see. The operations happening in the background are shown in the figure below. We will describe the steps of the payment process, data transferred between the systems and the events taking place inside.

[[img/en/payment-process-detail-en.png | height=720px]]

The diagram shows that the payer has made the payment; it is assumed that the purchase will be successful and the items will be shipped by the e-shop. In case of any complications, changes or cancellations by the payer or the merchant, there is an interface available in the next process which enables payment management and additional payment cancellation. This will be described in more detail in the section [Transaction Status Management](eAPI-v1.7-EN#transaction-status-management).

----------
Transaction Life Cycle
---
**Payment transactions** are done in several steps influenced by the merchant, payer and the payment card status. The whole life cycle, starting from the payment initiation to the payment completion, including any further statuses initiated by the merchant, are shown in the next diagram. We will describe them in detail:

[[img/en/state-transitions-en.png | height=662px]]

**1) Payment initiated** – this is the initial status after the [payment/init](eAPI-v1.7-EN#payment-init-operation) method is called. If the initiation is successful, the payer is waiting until he/she is redirected from the e-shop to the payment gateway website. If the transaction may not be initiated, e.g. due to an error in entry data or because the merchant is not authorised to do such operation, the request falls into [6) Payment denied](eAPI-v1.7-EN#payment-denied-state) status.

**2) Payment in progress** – After the payer is redirected to the payment gateway page, the transaction changes its status to the payment in progress status. In the background, many steps take place, ranging from the detection whether the card should be 3D secure verified, and the verification by the issuing bank to the card payment. Such steps are hidden for the merchant, the merchant is interested in the result. The result may be:

- [3) Payment cancelled](eAPI-v1.7-EN#payment-cancelled-state) – the payment was cancelled by the payer on the payment gateway;
- [6) Payment denied](eAPI-v1.7-EN#payment-denied-state) – denied by the bank due to the lack of funds, non-confirmation of 3D secure verification by the payer or for another reason, or the process was interrupted, e.g. the payer closed the browser;
- [4) Payment confirmed](eAPI-v1.7-EN#payment-confirmed-state) – the payment was confirmed and it is waiting until the merchant adds it to settlement. Successful payments get into this status if the automatic inclusion in settlement is inactive.
- [7) Waiting for settlement](eAPI-v1.7-EN#waiting-for-settlement-state) – the payment was made and automatically put in the queue for settlement

**3) Payment cancelled** <a name="payment-cancelled-state">&nbsp;</a> – This status happens when the payer clicks on the Cancel button on the payment gateway page. The payer returns automatically to the e-shop (the payment gateway redirects him/her). In terms of the transaction life cycle, the status is final. If the payer wishes to pay by card for the identical order from the e-shop, the e-shop must generate a new payment request.

**4) Payment confirmed** <a name="payment-confirmed-state">&nbsp;</a> – This status happens after the transaction has been made successfully, if the automatic inclusion in settlement is inactive. As early as the payment initiation step, we choose whether we want to send the transaction for settlement and transfer the money to the merchant’s account after it is confirmed or whether the authorised transaction should wait, e.g. until we get prepare the goods, and the transaction is not put in the queue for settlement until the goods have been shipped.

The payment cannot have such status for more than seven days. During this period, the payment is guaranteed by the bank and the funds are blocked on the payer’s card. CAUTION! After the period mentioned above expires, the transaction may not be put on the settlement queue! (The funds on the payer’s card are automatically unblocked by the system and the bank no longer guarantees the payment.)

**5) Payment reversed** – Until the confirmed payment is settled, it can be reversed. This means that the cardholder will not be debited, the blocked funds on the card will be released and no fee will be paid. This status is final and it cannot be unreversed. The number of payments reversed by the merchant is monitored by the bank.  

You can count on the option of payment reversal until the transaction is sent for settlement, i.e. it's possible for transactions in "Payment confirmed" state.  For transactions in "Waiting for settlement" state payment reversal is possible till midnight of the given day, after this moment transactions are sent into settlement process. Only refund operation is possible for settled payments .

**6) Payment denied** <a name="payment-denied-state">&nbsp;</a> – This status was already discussed above. There are many reasons for payment denial, they are differentiated in detail in the [Operation Return Code](eAPI-v1.7-EN#operation-return-code). Basically, they can be divided into several groups:

- Payment initiation contained erroneous data;
- Merchant is not authorised to perform the payment operation;
-  3D secure verification was not correctly performed by the payer;
-  Payer’s bank (card issuer) did not approve card payment;
-  Payer closed the browser and the transaction expired.

Payment denial by the bank is a specific status. Only the return code indicates for which reason the issuing bank denied the transaction. From the merchant’s point of view, this is an unsuccessful payment and this detail is only for the merchant’s information.

If the card payment is unsuccessful, the payer’s card payments are not doomed to failure. The payment gateway offers the payer to **pay with another card**. The reason is that return to the e-shop and payment failure should not discourage the payers from buying. From the merchant’s point of view, this “transaction for the second time” is all the time in the **Payment in progress** status, the payment does not change its status until the final success or failure is known.

**7) Waiting for settlement** <a name="waiting-for-settlement-state">&nbsp;</a> is a status when transactions are already put in a queue and processed depending on the bank’s settlement rules. Until the transaction is settled, it can be reversed, as described earlier.

**8) Payment settled** is the desired final status for the merchant. Everything was done, the transaction was put in the queue for settlement, settlement was done and the money is on the way. This status if final, but the merchant can choose to cancel the transaction (e.g. the customer cancels the order, or the goods are returned within statutory time-limits), the **refund** operation may be triggered.

**9) Refund processing** – if the merchant requests refund processing, the existing transaction gets into this status and the operation is in progress. Refund processing is approved by the bank on the basis of information provided by the merchant, this status may last for several days.

**10) Payment returned** – This phase is reached by the transaction life cycle after refund was approved and after the transaction was made in reverse order to the payer.

Payment Process Steps
---
**Payment initiation** *[payment/init](eAPI-v1.7-EN#payment-init-operation)*
As soon as the final phase of a purchase is initiated in the e-shop, the payer proceeds to payment and chooses to pay by a card, the e-shop initiates a payment on the payment gateway. Besides standard information, such as merchant identification, amount and *order reference number*, the e-shop can forward purchase details, incl. cart items, to the payment gateway to make the payment process clearer and more transparent and to increase the customer confidence in the correct process of operations in the e-shop and payment gateway.  

*Order reference number* is assigned by the merchant’s e-shop. Finally, the order reference number will appear on the bank statement of transactions. The number is thus used in the merchant’s system (accounting) for pairing of payments with orders. Therefore, the symbol is obligatory (numeric value with maximum 10 digits). Order reference number is displayed as *Variable symbol* in POSMerchant application.

After payment initiation, the payment gateway assigns payID, a *unique payment ID*, to each transaction. This identifier returns in the response to payment/init and it accompanies the payment transaction in all its statuses.

Order number, which the merchant forwards to the payment gateway upon the payment initiation, must be unique in the merchant’s e-shop. If the merchant initiates two transactions with the identical order number on the payment gateway, the transactions will have different payId’s, but they will appear as two payments with the identical variable symbol on the bank statement.

If the customer has logged in to the e-shop and his/her identity is known, it is possible to forward the customer’s unique identifier. This will enable the customer to have the gateway remember his/her payment card securely on the gateway and to use it again without having to enter the card’s long number.

**Redirecting to gateway** *[payment/process](eAPI-v1.7-EN#payment-process-operation)*

If the payment was successfully initiated on the gateway, the e-shop may redirect the payer to the gateway in the following steps. the e-shop forwards only the payment’s unique identifier in  the link, all the other details about the payment operation, as well as the content of the cart and the merchant’s identity, have been ready on the gateway since the payment initiation step.

>*The Redirecting to the gateway* operation must be used if the customer moves repeatedly between the e-shop and the payment gateway (e.g. using the navigation in the browser). The *payment initiation* operation with the identical *order number* may not be called for the initiated payment with a set-up order number, where a unique `payID` was assigned to such payment by the gateway, a new payment with a duplicate *order number* would be created.

**Payment status detection** *[payment/status](eAPI-v1.7-EN#payment-status-operation)*
The e-shop system may at any time detect the status of any of its payments on the gateway. Calling this method, the merchant will get information whether the payment is in progress, which step is taking place, and after the payment is completed, the merchant will also get information about the result of the payment.  

This call is optional; it may not be used for simple e-shop implementations. In this case, the e-shop waits until the payer is redirected byck to the e-shop’s return URL.


----------
Transaction Status Management
---
As described earlier, the e-shop may verify the transaction status after its completion. The transaction is kept in the active section of the gateway 48 hours following the transaction completion. If the payer, e.g. by mistake, calls the payment gate from the browser’s history, there will be no complications. The payer will see the payment gateway’s confirmation page with the information about the payment result.

The [Transaction Life Cycle](eAPI-v1.7-EN#transaction-life-cycle) section suggests that after the transaction has been successfully completed, there are still a few steps in which the merchant can manage its status:

**Transaction reversal** *[payment/reverse](eAPI-v1.7-EN#payment-reverse-operation)*
This method will reverse the successfully completed transaction and will exclude it from the system; the transaction will not be carried out and the funds on the card will be unblocked. The method may be used for unsettled transactions only. It is necessary to be aware that if the method is called in the [7) Waiting for settlement](eAPI-v1.7-EN#waiting-for-settlement-state) status, the transaction settlement processing may be done, the method will return an error and the transaction will be settled.

**Putting transaction in the queue for settlement** *[payment/close](eAPI-v1.7-EN#payment-close-operation)*
This operation is called only if the transaction is not put in the queue for settlement automatically (this option is inactive during the payment initiation step). Calling this function will put the transaction in the queue for settlement; it can for instance be linked to the goods shipment in the e-shop.

**Refund request** *[payment/refund](eAPI-v1.7-EN#payment-refund-operation)*
This operation is called if money is to be refunded to the payer. A typical example is a complaint, order cancellation or a withdrawal from the purchase in the e-shop within statutory time-limits.<!-- newV1.5 -->eAPI v1.5 and higher allows you to send a partial refund, which is lower than the original transaction. This feature is best used when returning money to the customer for only one item, while the customer keeps the rest of her/his purchase.<!-- /newV1.5 -->


----------
Additional Interface Functions
---

**Gateway verification** *[echo](eAPI-v1.7-EN#echo-operation)*
The method is used to verify the functionality of the gateway interface and to verify the correctness of signatures of both parties. The response includes the time of the gateway system.

**Customer verification** *[customer/info](eAPI-v1.7-EN#customer-info-operation)*
If the payer has logged in to the e-shop and his/her identity is known, he/she can remember card details for next visits of the e-shop. This method will enable the merchant to find out if the payer is known for the gateway and if the payer has any cards remembered for next payments. For security reasons, the gateway does not provide any other details. The function can also be used to promote payments by the remembered card.

------------

Integration Process, Keys and where to get them
---
**eCommerce** is operated in the open internet; data traveling between the e-shop system and the payment gateway must be secured against external attacks. The communication channel is secured by the SSL protocol. To verify the merchant’s authenticity, all the requests sent to the payment gateway are signed by the merchant’s *private key*.

The payment gateway knows the *public key*, which it can use to verify whether the request was generated by this particular merchant. In order to function correctly, the *private key + public key* pair must be generated, the private key must be forwarded to the merchant’s system (e-shop, backoffice, etc.) and the public key must be forwarded to the payment gateway, i.e. the bank. This process is part of the merchant and gateway integration.

**Phase One** of the integration follows after the eCommerce service is approved by the bank. The bank assigned the *MerchantID* and the merchant notified the bank about the email address for communication purposes. At this moment, the merchant’s identity exists in the payment gateway system. Further steps are to take place, as follows:

[[img/en/keys-concept-en.png | height=718px]]


**Test key generation** Tools for test key generation are available at the [bank's website](https://iplatebnibrana.csob.cz/keygen). The merchant downloads a JavaScript application containing the key generator to the merchant’s website. The generator wizard will perform the following steps:

 1. It will request the payer to enter the MerchantID and registered e-mail address;
 2.	It will check on the payment gateway whether the merchant is registered and in which phase the registration is;
 3.	It will offer only the option to generate test keys;
 4.	It locally generates a pair of test keys *(private key/public key)*;
 5.	The *private key* is stored in the merchant’s computer;
 6.	The *public key* is forwarded to the payment gateway through a secure channel.

**Integration** - At this moment, the merchant may launch its solution (e-shop) integration with the payment gateway. The private key is forwarded to development; it can be developed and tested on the public iGateway. The key is automatically implemented there after it has been generated.

> **Integration environment (for testing)**
>
> For testing and integration of eshop to payment gateway merchant should use integration environment (sandbox) available at https://iapi.iplatebnibrana.csob.cz.
>
> 3DS autentization and payment Authorisation is processed against simulator, the rest of payment gateway functionality including eAPI and user interface is identical to production environment. Merchant can test  redirecting from eshop to payment gateway and back (parameters exchange) as well as checking user interface of payment gateway - merchant's logo, contact details, cart content or custom color scheme.

**Approval** - After the integration process has been completed, the merchant notifies the bank and does a series of [prescribed tests](How-to-Switch-to-the-Live-Environment). The bank will verify their result against the records of the test iGateway. If the answer is affirmative, the merchant is activated.  

**Live key generation** - At this moment, the merchant may generate new, live keys, which will be used for the operating environment. The merchant uses the production key generator available at the [bank’s website](https://platebnibrana.csob.cz/keygen), which works as follows:

 1. It will request the payer to enter the MerchantID and registered e-mail address;
 2. It will check on the payment gateway whether the merchant is registered and in which phase the registration is;
 3. It will find out that the merchant has been activated and the integration tests have been fulfilled;
 4. It locally generates a pair of live keys (*private key/public key*);
 5. The *private key* is stored in the merchant’s computer;
 6. The *public key* is forwarded to the payment gateway through a secure channel;
 7. The payment gateway sends an activation code to the merchant’s registered address.

**Confirmation of live key by merchant** To increase security, but also if the merchant needs to exchange the key on the fly, there is one more step compared with the test environment:

The merchant has access to the PosMerchant system where the newly generated key appears in the eCommerce section. This is the point where the merchant confirms and activates the key. To perform this operation, the merchant must have a one-time activation code, which the gateway sent to the merchant’s email address after the gateway received the public key. After this activation, the key is forwarded to the payment gateway and it starts to use it straight away. This step provides double security of the key forwarding and the merchant also decides when the key is implemented on the gateway.


> **Public sandbox**
>
> The system enables API implementation and preparation for the e-shop integration before visiting the bank and without any obligations. This process is referred to as the “anonymous development”. This means that it is possible to involve the development first, to verify the functionality of the connection and then proceed to Phase One, visit the bank and to connect to the test environment with the merchantID obtained from the bank.
>
> In reality, everything is done in the same way as Phase One. The merchant chooses the Anonymous development option in the key generation wizard (no merchantID or email address details are filled out) and the wizard requests the gateway to assign a development merchantID.  The merchant then generates keys on the computer for such merchantID, the public key is forwarded to the payment gateway and the private is stored in a file.
>
> The test access for anonymous development is valid for one month, as the test keys. Accesses using anonymous development are monitored and in case they do not correspond to development and testing purposes, such services may be limited for this merchantID.

<!-- newV1.5 -->
Oneclick payment <a name="payment-recurrent-desc">&nbsp;</a>
---
Oneclick payments is a quick payment - without the need to redirect the customer to the payment gateway. It is available for customers who already purchased with you, registered a customer account in your shop and agreed to have their payment data stored for future purchases (all the three conditions must be met). All the data necessary for the payment execution is stored on the payment gateway (not by your shop). It is not possible to use oneclick payment for guest checkouts.

**The oneclick payment function is not available for all merchants. Please contact ČSOB to get access to oneclick payments.**

The first transaction stores the card on the gateway during a normal payment:

- customer gives a consent with oneclick payments to the e-shop (usually using a checkbox such as “save card for my next purchases”)
- when starting a “normal” payment transaction using `payment/init`, you need to set `payOperation` to `oneclickPayment` (the payment gateway then calls this transaction *template for oneclick payments*),
- the transaction as such is then processed as any other card payment, i.e. the customer is redirected to the gateway using `payment/process`, enters the card details, passes 3D-Secure authentication, the transaction is authorised and its result is returned to the shop.

Oneclick payments are then executed using a new method:

<!-- newV1.6 -->
- merchant calls the eAPI `payment/oneclick/init` first. Parameters of this call link to the previously authorised payment in order to retrieve *stored payment credentials*.
- the payment gateway validates the parameters of the `payment/oneclick/init` call and assign a unique `payId`, which is then returned to the merchant
- merchant calls `payment/oneclick/start` to execute the actual payment, using the assigned `payId`. Payment gateway retrieves the stored payment credentials and attempts the payment authorisation.
- merchant checks the result of the payment using the `payment/status` call.
<!-- /newV1.6 -->

Please read the [business and design focused article](One-Click-Payment) that describes the oneclick payment in the business context and compliance rules of the bank and card associations. We have also prepared a few best practices for oneclick payment implementation.

> Please note that the processing of the oneclick payment is executed between the e-shop and payment gateway. There is no interaction between the customer and the gateway, even no involvement of the customer's web browser.

> Note: the payment gateway distinguishes between *remembered cards* and *oneclick payments*. The *remembered card* simplifies payments for customers by showing them cards they used in previous purchases on the gateway. There is no need to enter the card number and expiration date again, but the CVC needs to be entered and 3D-Secure authentication needs to be completed. On the other hand the *oneclick payment* is a completely automated payment that uses the stored payment credentials to execute the payment without redirecting the customer to the payment gateway.

Closing the payment only partially <a name="payment-close-desc">&nbsp;</a>
---
eAPI v1.5 and higher also newly allows you to close payment with an amount that is smaller than the originally authorised amount.

Use this feature when delivering the order to customer only partially (i.e. you are unable to ship part of the purchase because the item is not available anymore or in time), or in case the price for the purchase known only when when shipping the purchase (i.e. groceries sold by weight).
However - you can always foresee these cases and all you need to do is not to close the payment automatically (`"closePayment": true`), but keep the payment “open” and close it when you know the exact amount.

<!-- /newV1.5 -->

<!-- newV1.7 -->
MasterPass payment <a name="payment-masterpass-desc">&nbsp;</a>
---

MasterPass is a globally interoperable wallet infrastructure provided by MasterCard. Please refer to a [dedicated article](MasterPass-EN) for a more general information on MasterPass. ČSOB Payment Gateway offers two MasterPass integration models: *basic* and *standard*.

The *basic* model allows for a simple MasterPass payment processing. Your customer clicks the MasterPass checkout button on your checkout page, which invokes the MasterPass wallet login window in a lightbox. Customer logs in and selects card for the payment. The MasterPass wallet is then closed and the payment is processed by the payment gateway on the background. The authorised transaction amount is the one set n the `payment/init` call.

[[img/en/masterpass/mpass-shop-basic-en.png]]

The *standard* model is a little bit more complex, but adds the ability to retrieve customer's address and loyalty cards from the MasterPass wallet. Customers do not need to fill in the delivery address into the checkout form in the e-shop. Therefore the MasterPass checkout button is in this case placed at the very beginning of the checkout. Customer selects not only the card for payment, but also the address and loyalty ID (if applicable). All this data is retrieved from MasterPass by the payment gateway. Payment data (card number) is being kept on the gateway and the rest of the checkout data is passed on to the e-shop. Customer can continue with the checkout by selecting the shipping method. As the availability of shipping methods and related costs might depend on the delivery address, merchant can re-calculate the final order price in this step. When the final price is known, merchant sends this final price to the gateway in order to process payment for the final price (MasterPass standard method allows to change the price during the transaction, which is not possible in case of MasterPass basic).

[[img/en/masterpass/mpass-shop-standard-en.png]]

eAPI v1.7 adds the following API functions to process MasterPass *basic* and *standard* transactions:

|operation| description
|---|---
|[/masterpass/basic/checkout](eAPI-v1.7#masterpass-basic-checkout-operation)|retrieves the parameters required to invoke the `basic` checkout scenario
|[/masterpass/basic/finish](eAPI-v1.7#masterpass-basic-finish-operation)|completes the checkout and starts transaction authorisation for the `basic` scenario
|[/masterpass/standard/checkout](eAPI-v1.7#masterpass-standard-checkout-operation)|retrieves the parameters required to invoke the `standard` checkout scenario
|[/masterpass/standard/extract](eAPI-v1.7#masterpass-standard-extract-operation)|completes the checkout and retrieves customer information (address, loyalty ID) for the `standard` checkout scenario
|[/masterpass/standard/finish](eAPI-v1.7#masterpass-standard-finish-operation)|starts transaction authorization of the final price for the `standard` checkout scenario

### MasterPass javascript integration in the e-shop

The following steps need to be taken when implementing the direct integration of MasterPass with your e-shop:

#### Link MasterPass.client.js

Link the MasterPass javascript (which is hosted by MasterCard) on the page where MasterPass checkout button will be placed. Place the script into the header of the page ( `<header>` element).

```
<script type="text/javascript" src="https://masterpass.com/lightbox/Switch/integration/MasterPass.client.js"></script>
```

⚠️ For testing on the integration environment, please use the following script that allows you to use our MasterPass simulator for easier integration testing:

```
<script type="text/javascript" src="https://impass.iplatebnibrana.csob.cz/MasterPass.client.js"></script>
```

#### Include js functions with the MasterPass checkout button

In the next step, you need to include the following javascript into the header of the checkout page. It will process the click event on the MasterPass checkout button.
This function will use the AJAX call described more in detail below (in our example `/my-eshop/mpass-checkout-handler`) to retrieve the data required to call `MasterPass.client.checkout`. Payment processing is transfered back to `callbackUrl` after wallet is closed (in case wallet was displayed in full screen mode) or is transfered via callback function (there are `successCallback`, `cancelCallback` or `failureCallback` calls according to wallet processing result, in example below there is used common `mpassCallback`, which results in AJAX call to e-shop server (`/my-eshop/mpass-finish-handler`, see below) and subsequent trx processing.

```
<script>
function handleBuyWithMasterPass() {
    console.log("handleBuyWithMasterPass started ...");
    Ajax.get("/my-eshop/mpass-checkout-handler").then(function (data) {

        var mpassCallback = function(response) {
	     console.log(response);
	     // merchant's implementation of AJAX call to /my-eshop/mpass-finish-handler
             // and processing result
	};

        MasterPass.client.checkout({
             "requestToken": data.requestToken,
             "callbackUrl": data.callbackUrl,
             "failureCallback": mpassCallback,
             "cancelCallback": mpassCallback,
             "successCallback": mpassCallback,
             "merchantCheckoutId":data.merchantCheckoutId,
             "allowedCardTypes":data.allowedCardTypes,
             "suppressShippingAddressEnable": data.suppressShippingAddressEnable,
             "loyaltyEnabled" : data.loyaltyEnabled,
             "version":data.version,
             "shippingLocationProfile":data.shippingLocationProfile
        });
    });
}
</script>
```

#### Place the MasterPass checkout button on checkout page

The button itself (the gif or png asset) is hosted by MasterCard. The following example uses the button size 147x34px. However the are different sizes available. Please refer to the [branding tutorial and requirements](wiki/Acceptance Marks of payment methods & card associations) for more information and rules how to use the checkout button.

```
<a href="#" onClick="handleBuyWithMasterPass()">
  <img src="https://www.mastercard.com/mc_us/wallet/img/en/CZ/mcpp_wllt_btn_chk_147x034px.gif" alt="Buy with MasterPass">
</a>
```

#### Set-up endpoint for AJAX call for MasterPass trx initialization

The next step is implementation of the MasterPass checkout hander, which will provide the above described MasterPass javascript with the required parameters. Throughout in this documentation, we use `GET /my-eshop/mpass-checkout-handler` as an example.

The handler communicates with the payment gateway and calls `masterpass/basic/checkout` or `masterpass/standard/checkout` (depending on the chosen integration model) and is responsible for full handling of the communication with the gateway (set-up the call, calculate the signature, retrieve the checkout parameters and validate the signature in the reply) and returns response in JSON format back to browser js.

#### Set-up endpoint for callbackUrl service

The next step is customer's return from MasterPass wallet back to the shop for non-js calls. It requires implementation of a `GET` endpoint defined by the `callbackUrl` parameter in every `masterpass/basic/checkout` or `masterpass/standard/checkout` call. You are therefore free to name the endpoint.

Merchant retrieves the parameters `mpstatus`, `oauth_token` and `checkout_resource_url` and passes them on to the payment gateway in `masterpass/basic/finish` or `masterpass/standard/extract` call.

The transaction then continues differently for both MasterPass basic and MasterPass standard scenarios:
- for MasterPass *basic* the merchant calls `payment/status` to get the transaction authorisation result
- for MasterPass *standard* the merchant leads the customer throughout the checkout process (calculates the final order price) and calls `masterpass/standard/finish` upon customer's purchase confirmation. The last step is `payment/status` call to get the transaction authorisation result.

#### Set-up endpoint for AJAX call for finishing MasterPass trx

The last step is implementation of endpoint for handling AJAX calls to finish MasterPass transaction (`/my-eshop/mpass-finish-handler` endpoint in example above). Input JSON data contains parametrs `mpstatus` and optional `oauth_token`, `checkout_resource_url` and `oauth_verifier`.

Merchant retrieves the input parameters and passes them on to the payment gateway in `masterpass/basic/finish` or `masterpass/standard/extract` call.

The subsequent processing is similar to processing described in endpoint for callbackUrl service.

<!-- /newV1.7 -->
<!-- newV1.7-pt -->

Payment buttons of ČSOB and Poštovní spořitelna <a name="payment-button-desc">&nbsp;</a>
---

Direct invoke of the payment button functionality (without redirecting the customer to the payment gateway, but directly to the internet banking) is further referred to as `pt@shop`. 
Please read also [this article](Payment-Buttons) for more detailed information product description of payment buttons.

Click on the payment button in your e-shop redirects your customer to the ČSOB or Poštovní spořitelna Internet banking. As soon as the payment is confirmed (authorised) by the customer, she/he is redirected back to your shop. The gateway processes the payment confirmation in one of the redirect steps and merchant receives the payment confirmation at the moment the customer returns to the e-shop. 

[[img/en/paymentbutton/pt-shop-en.png]]

Should the transaction happen in the mobile context (smartphone or tablet), the behaviour is a little different. Customer is not redirected to the internet banking, but to a mobile selector of preferred channel. The transaction can be completed using traditional internet banking, or using the ČSOB / Poštovní spořitelna mobile application, which is available for iOS, Android and Windows Phone. Transactions are not automatically directed to the SmartBanking app as the customer may not have the app on her/his phone. 

eAPI 1.7 supports new operation for direct processing of payment button transactions:

|operation| description
|---|---
|[/payment/button](eAPI-v1.7-EN#payment-button-operation)|retrieves redirect parameters to ČSOB / Poštovní spořitelna Internetbanking, or to the mobile selector 

⚠️ authorised payment button transactions can not be reversed, i.e. it is not possible to call `payment/reverse`. Please use `payment/refund` at all times (payment button transactions are settled from customer's current account immediately, i.e. there is no "end of day processing" as it is the case for payment cards. Therefore the transaction can not be reversed in the meaning of "being totally forgotten" and not even shown on customers' statements.)

#### Embedding ČSOB / Poštovní spořitelna payment buttons

Please follow the instructions [in the branding article](Acceptance-Marks-of-payment-methods-&-card-associations#Čsob-and-era-payment-button). The following first example is valid for english version of the ČSOB payment button site 160x36, the second example shows the czech version of the Poštovní spořitelna button 290x64. Please refer to the linked article for more information on minimum sizing and general branding of the payment method.

```
<a href="/my-eshop/payment-button-handler-csob">
  <img src="https://platebnibrana.csob.cz/images/pay-csob-en-160x36.png" alt="ČSOB Payment">
</a>

<a href="/my-eshop/payment-button-handler-era">
  <img src="https://platebnibrana.csob.cz/images/pay-era-cz-290x64.png" alt="Poštovní spořitelna Payment">
</a>
```

#### Endpoints for payment buttons in e-shop

Merchant implements custom endpoint that receives the customer's click on the payment button and further manages the calls to the payment gateway. In our following examples, this endpoint is `GET /my-eshop/payment-button-handler-csob` and another endpoint for `GET /my-eshop/payment-button-handler-era`.

Merchant then calls the eAPI operation `payment/button`, receives the response from the gateway, validates the signature and redirects the customer, using the retrieved redirect parameters.

<!-- /newV1.7-pt -->

----------
eAPI calls
---
To develop and integrate the solution, the testing payment gateway is available for merchants at https://iapi.iplatebnibrana.csob.cz/. Migration to the production environment, after the solution has been approved by the bank, may be carried out by exchanging the test keys for production ones and redirecting api to https://api.platebnibrana.csob.cz/.

> **Authorisation constraint in integration environment**
>
> To minimize problems of switching between integration and production environment, integration environment allows only successful Authorisation for [test cards](https://github.com/csob/paymentgateway/wiki/Credit-Cards-for-Testing) only. Payment Authorisation in integration environment is processed against simulator, there is no real "live" Authorisation of payment cards. Simulation of rejected payment Authorisation by CVC code remains unchanged.
>
> This constraint prevents damage in case, where "live eshop" is switched unintentionally from production environment back to integration.

eAPI is based on the REST API principles, it is available through HTTPS protocol; data are sent in the JSON format. The operations are implemented using the following HTTP methods:

| Call method | Description
|:-:|---
| POST   | Transaction generation
| GET	 | Getting current transaction status
| PUT	 | Transaction status change

Responses to eAPI calls use the following HTTP status codes:

| Code | Meaning | Description
|:-:|:--|---
|`200`|OK|The request was fulfilled. Standard response.
|`400`|Bad Request|The request cannot be handled. The request has bad syntax.
|`403`|Forbidden|Access denied.
|`404`|Not Found|The source was not found.
|`405`|Method Not Allowed|The requested method is not supported.
|`429`|Too Many Requests|The user has sent too many requests.
|`503`|Service Unavailable|The service is temporarily unavailable.

When a request is being processed, basic parameters are checked first and the request signature is verified. If an error is detected, the response contains only a general HTTP status code, in terms of security, such as  `400 Bad Request` or  `403 Forbidden`.

Description of Method Parameters
---
Parameters in **bold** are mandatory for calls.

--------
#### <i class="icon-refresh"></i> `POST` https://api.platebnibrana.csob.cz/api/v1.7/payment/init <a name="payment-init-operation">&nbsp;</a>

| Item | Type | Description
|---|---|---
|**merchantId**	|*String*|Merchant’s ID assigned by the payment gateway
|**orderNo**	|*String*|Reference number of the order used to match payments. The number will also be indicated on the bank statement. A numeric value, 10 digits max.
|**dttm**|String|Date and time of sending the request in the YYYYMMDDHHMMSS format
|**payOperation**|*String*|Type of payment operation. Approved values: `payment`<!-- newV1.6 -->`oneclickPayment`<!-- /newV1.6 -->
|**payMethod**	|*String*|Type of implicit payment method to be offered to the customer.  Approved values:  `card`
|**totalAmount**|*Number*|Total amount in hundredths of the basic currency. This value will appear on the payment gateway as the total amount to be paid
|**currency**	|*String*|Currency code. Approved values: `CZK`, `EUR`, `USD`, `GBP`, `HUF`, `PLN`, `HRK`, `RON`, `NOK`, `SEK`
|**closePayment**|*Boolean*|It indicates whether the payment should automatically be put in the queue for settlement and paid. Approved values: `true` / `false`
|**returnUrl**	|*String*|URL to which the customer will be redirected after the payment has been completed. Maximum length is 300 characters. The [content of parameters transmitted](eAPI-v1.7-EN#return-params) during redirecting is given below
|**returnMethod**	|*String*|The return method to e-shop’s URL. Approved values `POST`, `GET`. Recommended method is `POST`
|**cart**			|*Object*	|A list of items to be displayed on the payment gateway. It contains *Item*, the description is [given below](eAPI-v1.7-EN#cart-items)
|**description**	|*String*|Brief description of the purchase for 3DS page: In case of customer verification on the issuing bank’s side, the detail of the cart cannot be displayed as it is possible on the payment gateway. Therefore, a brief description is sent to the bank. Maximum length is 255 characters
|merchantData	|*String*|Any additional data which are returned in the redirect from the payment gateway to the merchant’s page. Such data may be used to keep continuity of the process in the e-shop, they must be BASE64 encoded. Maximum length for encoding is 255 characters
|customerId		|*String*|Unique customer ID assigned by the e-shop. Maximum length is 50 characters. It is used if the customer’s card is remembered on the gateway and will be used to simplify next payments
|language		|*String*|Preferred language mutation to be displayed on the payment gateway. <!-- newV1.6 -->Approved values: `CZ`, `EN`, `DE`, `FR`, `HU`, `IT`, `JP`, `PL`, `PT`, `RO`, `RU`, `SK`, `ES`, `TR`, `VN`, `HR`, `SI`. The same languages can be used in eAPI v1, v1.5 and v1.6 as well. This parameter is mandatory for eAPI 1.6 and higher (there is no fallback to Czech when no language is provided (as in eAPI 1 and 1.5)<!-- /newV1.6 -->
|ttlSec	|*Number*|<!-- newV1.6 -->Transaction lifetime in seconds, min. 300, max. 1800 (5-30 min). Use in case you need to limit the time the customer can <!-- /newV1.6 -->
|logoVersion	|*Number*|<!-- newV1.6 -->Version of the merchant logo. Approved version must be provided (if not, available approved version will be used). Should no approved logo be available for merchant, default placeholder will be shown.<!-- /newV1.6 -->
|colorSchemeVersion	|*Number*|<!-- newV1.6 -->Version of the merchant colour scheme. Approved version must be provided (if not, available approved version will be used). Should no approved logo be available for merchant, default placeholder will be shown.<!-- /newV1.6 -->
|**signature**	|*String*|Request signature, BASE64 encoded

<!-- newV1.6 -->
> Please note: when `payOperation` is set to `oneclickPayment`, the `customerId` parameter is ignored. Your customer will always need to enter the card details, it is not possible to convert a previously remembered card on the gateway to a *template for oneclick payments*.
<!-- /newV1.6 -->
-----
>#### **item** - Cart item (object *cart*) <a name="cart-items">&nbsp;</a>
>Items are specified in lines. Each line of the card contains the item’s name, quantity, price for the quantity of the items and optional auxiliary signature.

| Item | Type | Description
|---|---|---
|**name**|*String*|Item’s name, maximum length 20 characters
|**quantity**|*Number*|Quantity, must be >=1, integer only
|**amount**|*Number*|Total price for the quantity of the items in hundredths of the currency. The item *currency* of all the requests will be automatically used as the price.
|description|*String*|Cart item’s description, maximum length 40 characters

***Note:** If the amount=0, the cart content display on the payment gateway will indicate the text FREE*

<!-- newV1.6 -->
**CAUTION:** At least 1 item (e.g. “Your purchase”) and at most 2 items must be in the cart (e.g. “Your purchase” and “Shipping & Handling”).
<!-- /newV1.6 -->

------

***Example of call:***
```
curl -v –X POST https://api.platebnibrana.csob.cz/api/v1.7/payment/init \
-H "Content-Type:application/json" \
-d '{
  "merchantId":"012345",
  "orderNo":"5547",
  "dttm":"20140425131559",
  "payOperation":"payment",
  "payMethod":"card",
  "totalAmount":1789600,
  "currency":"CZK",
  "closePayment": true,
  "returnUrl":"https://yourshop.com/gateway-return",
  "returnMethod":"POST",
  "cart":[
    {
      "name": "Purchase on yourshop.com",
      "quantity": 1,
      "amount": 1789600,
      "description":"Lenovo ThinkPad Edge E540"
    },
    {
      "name": "Shipping",
      "quantity": 1,
      "amount": 0,
      "description": "DHL Express"
    }
  ],
  "description":"Purchase on yourshop.com (Lenovo ThinkPad Edge E540, DHL Express)",
  "merchantData":"some-base64-encoded-merchant-data",
  "language":"CZ",
  "signature":"base64-encoded-signature-of-payment-request"
}'
```


#### Return values <a name="payment-init-return-values">&nbsp;</a>

eAPI returns for `payment/init`,  `payment/status`, `payment/close`, `payment/reverse` and `payment/refund` operations a uniform set of parameters describing the current state of the payment request, the operation result (code and text description), and an Authorisation code for successfully authorised requests, if applicable. For calls of functions, we only give examples of return values with reference to this definition.

| Item | Type | Description
|---|---|---
|**payId**|*String*|Unique payment ID (assigned by the payment gateway in the init operation, it's 15 characters long string)
|**dttm**|*String*|Date and time of the response in the YYYYMMDDHHMMSS format
|**resultCode**|*Number*|Operation result, [see the List](eAPI-v1.7-EN#operation-return-code)
|**resultMessage**|*String*|Text description of operation result
|paymentStatus|*Number*|Payment status, see [Transaction Life Cycle](eAPI-v1.7-EN#transaction-life-cycle), will be set only if `resultCode` is `0`
|authCode|*String*|Payment Authorisation code. It returns only if the payment’s status is *Payment confirmed* (4) or *Waiting for settlement* (7) or *payment settled* (8)
|**signature**|*String*|Response signature, BASE64 encoded


------


***Example of return values for payment/init – successfully initiated transaction:***
```
{
  "payId":"d165e3c4b624fBD",
  "dttm":"20140425131559",
  "resultCode": 0,
  "resultMessage":"OK",
  "paymentStatus": 1,
  "signature":"base64-encoded-response-signature"
 }
```

***Example of return values for payment/init – unsuccessfully initiated transaction:***
```
{
  "payId":"d165e3c4b624fBD",
  "dttm":"20140425131559",
  "resultCode": 100,
  "resultMessage":"Missing parameter 'totalAmount'",
  "paymentStatus": 6,
  "signature":"base64-encoded-response-signature"
 }
```

----------


#### <i class="icon-refresh"></i>`GET`  https://api.platebnibrana.csob.cz/api/v1.7/payment/process <a name="payment-process-operation">&nbsp;</a>

The request contains items directly in the URL
https://api.platebnibrana.csob.cz/api/v1.7/payment/process/{merchantId}/{payId}/{dttm}/{signature}

Redirecting to the payment gateway after the previous payment initiation. Unlike the other eAPI operations (which can be sent using any http of the client from the merchant’s system and returns return values in the JSON format), the GET request must be sent from the payer’s browser in this case, the result is the payment gateway page.

| Item | Type | Description
|---|---|---
|**merchantId**	|*String*|Merchant’s ID assigned by the payment gateway
|**payId**		|*String*|Unique payment ID (assigned by the payment gateway in the init operation)
|**dttm**		|*String*|Date and time of sending the request in the YYYYMMDDHHMMSS format
|**signature**	|*String*|Request signature, BASE64 encoded


------

***Example of call:***
```
curl -v –X GET https://api.platebnibrana.csob.cz/api/v1.7/payment/process/012345/d165e3c4b624fBD/20140425131559/base64-encoded-request-signature
```
The server returns redirect to the payment gateway page to display the request processing result …
```
HTTP/1.1 303 See Other
Location: https://platebnibrana.csob.cz/pay/vasobchod.cz/6544-4564-sd65111-GF544DS/
```
If the request is processed correctly, the payment gateway page appears to enter necessary payment details; if the request fails to be processed (invalid parameters, bad request signature, payment does not exist, etc.), the payment gateway page appears describing the error.

#### **Return URL** - return to do e-shop <a name="return-params">&nbsp;</a>
At this point it should be clarified what parameters the redirect from the payment gateway to the e-shop will contain.

Return values are identical with the definition described with the [payment/init](eAPI-v1.7-EN#payment-init-return-values) operation supplemented by the merchantData parameter. They are forwarded to the e-shop’s return address (`returnUrl` parameter obtained in the`payment/init`) via the payer’s browser using the `POST` or `GET` (`returnMethod` parameter) .

<!-- newV1.6 -->
Note: e-shop must support response processing of both `GET` and/or `POST` http methods (payment gateway will execute redirect according to  `returnMethod` parameter, but for specific actions -- e.g. cancel payment by user --  `GET` redirect is always performed).
<!-- /newV1.6 -->

***Example of return values when redirected from the payment gateway to the e-shop using the POST method:***
```
Http-Method: POST
Address: https://yourshop.com/gateway-return
Payload:
payId=d165e3c4b624fBD&dttm=20140425131559&resultCode=0&resultMessage=OK&paymentStatus=4
&authCode=F7A23E&merchantData=base64-encoded-merchant-data&signature=base64-encoded-response-signature
```
Note: parameters listed above are sent in FORM url encoded format in request body of POST request.

***Example of return values when redirected from the payment gateway to the e-shop using the GET method:***
```
Http-Method: GET
Address: https://yourshop.com/gateway-return?payId=d165e3c4b624fBD&dttm=20140425131559&resultCode=0&resultMessage=OK&paymentStatus=4
&authCode=F7A23E&merchantData=base64-encoded-merchant-data&signature=base64-encoded-response-signature
```
Note: Parameter values are “URL encoded“.

--------
#### <i class="icon-refresh"></i>`GET` https://api.platebnibrana.csob.cz/api/v1.7/payment/status <a name="payment-status-operation">&nbsp;</a>

The request contains items directly in the URL
https://api.platebnibrana.csob.cz/api/v1.7/payment/status/{merchantId}/{payId}/{dttm}/{signature}

| Item | Type | Description
|---|---|---
|**merchantId**	|*String*|Merchant’s ID assigned by the payment gateway
|**payId**		|*String*|Unique payment ID (assigned by the payment gateway in the init operation)
|**dttm**		|*String*|Date and time of sending the request in the YYYYMMDDHHMMSS format
|**signature**	|*String*|Request signature, BASE64 encoded


------

***Example of call:***
```
curl -v –X GET https://api.platebnibrana.csob.cz/api/v1.7/payment/status/012345/d165e3c4b624fBD/20140425131559/base64-encoded-request-signature
```

#### Return values

Return values are identical with the definition contained in the [payment/init](eAPI-v1.7-EN#payment-init-return-values) operation.


***Example of return values for payment/status:***
```
{
  "payId":"d165e3c4b624fBD",
  "dttm":"20140425131559",
  "resultCode": 0,
  "resultMessage":"OK",
  "paymentStatus": 4,
  "authCode":"F7A23E",
  "signature":"base64-encoded-response-signature"
 }
```



--------
#### <i class="icon-refresh"></i>`PUT` https://api.platebnibrana.csob.cz/api/v1.7/payment/reverse <a name="payment-reverse-operation">&nbsp;</a>

The operation reverses (i.e. cancels before the transaction is sent to the end-of-day procedure) an already authorised transaction. If such function is called for a transaction which has already left for the EoD procedure, an error returns. In this case a request for refund must be entered to reverse the transaction.

| Item | Type | Description
|---|---|---
|**merchantId**	|*String*|Merchant’s ID assigned by the payment gateway
|**payId**		|*String*|Unique payment ID (assigned by the payment gateway in the init operation)
|**dttm**		|*String*|Date and time of sending the request in the YYYYMMDDHHMMSS format
|**signature**	|*String*|Request signature, BASE64 encoded


------

***Example of call:***
```
curl -v –X PUT https://api.platebnibrana.csob.cz/api/v1.7/payment/reverse \
-H "Content-Type:application/json" \
-d '{
  "merchantId":"012345",
  "payId":"d165e3c4b624fBD",
  "dttm":"20140425131559",
  "signature":"base64-encoded-request-signature"
}'
```

#### Return values

Return values are identical with the definition contained in the [payment/init](eAPI-v1.7-EN#payment-init-return-values) operation.

***Example of return values for payment/reverse:***
```
{
  "payId":"d165e3c4b624fBD",
  "dttm":"20140425131559",
  "resultCode": 0,
  "resultMessage":"OK",
  "paymentStatus": 5,
  "signature":"base64-encoded-response-signature"
 }
```


--------
#### <i class="icon-refresh"></i>`PUT`https://api.platebnibrana.csob.cz/api/v1.7/payment/close <a name="payment-close-operation">&nbsp;</a>

The operation will add the transaction to settlement.

Update/Fixed doc 22.2.2019: A new optional parameter `totalAmount` added to `payment/close` operation (putting transaction in the queue for settlement with a specific amount)

| Item | Type | Description
|---|---|---
|**merchantId**	|*String*|Merchant’s ID assigned by the payment gateway
|**payId**		|*String*|Unique payment ID (assigned by the payment gateway in the init operation)
|**dttm**		|*String*|Date and time of sending the request in the YYYYMMDDHHMMSS format
|totalAmount		|*Number*|Total amount in hundredths of the basic currency. Value must be positive and less or equal than original amount (see totalAmount parametr in payment/init operation)
|**signature**	|*String*|Request signature, BASE64 encoded


------

***Example of call:***
```
curl -v –X PUT https://api.platebnibrana.csob.cz/api/v1.7/payment/close \
-H "Content-Type:application/json" \
-d '{
  "merchantId":"012345",
  "payId":"d165e3c4b624fBD",
  "dttm":"20140425131559",
  "signature":"base64-encoded-request-signature"
}'
```

***Example of call (with specific amount):***
```
curl -v –X PUT https://api.platebnibrana.csob.cz/api/v1.7/payment/close \
-H "Content-Type:application/json" \
-d '{
  "merchantId":"012345",
  "payId":"d165e3c4b624fBD",
  "dttm":"20140425131559",
  "totalAmount":10000,
  "signature":"base64-encoded-request-signature"
}'
```

#### Return values

Return values are identical with the definition contained in the [payment/init](eAPI-v1.7-EN#payment-init-return-values) operation.

***Example of return values for payment/close:***
```
{
  "payId":"d165e3c4b624fBD",
  "dttm":"20140425131559",
  "resultCode": 0,
  "resultMessage":"OK",
  "paymentStatus": 7,
  "authCode":"F7A23E",
  "signature":"base64-encoded-response-signature"
 }
```

--------
#### <i class="icon-refresh"></i>`PUT`https://api.platebnibrana.csob.cz/api/v1.7/payment/refund <a name="payment-refund-operation">&nbsp;</a>

------

By calling the operation, a request for refund to the payer is made. This is applied to transactions already added to settlement.<!-- newV1.5 -->eAPI v1.5 and higher supports partial refunds (by setting the `amount` parameter). This partial refund can be called multiple times, but the sum of refunds can not exceed the original transaction amount.<!-- /newV1.5 -->

| Item | Type | Description
|---|---|---
|**merchantId**	|*String*|Merchant’s ID assigned by the payment gateway
|**payId**		|*String*|Unique payment ID (assigned by the payment gateway in the init operation)
|**dttm**		|*String*|Date and time of sending the request in the YYYYMMDDHHMMSS format
|amount		|*Number*|<!-- newV1.5 -->Requested refund amount for the partial refund in hundredths of the original currency<!-- /newV1.5 -->
|**signature**	|*String*|Request signature, BASE64 encoded


------

***Example of call:***
```
curl -v –X PUT https://api.platebnibrana.csob.cz/api/v1.7/payment/refund \
-H "Content-Type:application/json" \
-d '{
  "merchantId":"012345",
  "payId":"d165e3c4b624fBD",
  "dttm":"20140425131559",
  "signature":"base64-encoded-request-signature"
}'
```

#### Return values

Return values are identical with the definition contained in the [payment/init](eAPI-v1.7-EN#payment-init-return-values) operation.

This operation is processed asynchronously on payment gateway side, response parameter `paymentStatus` contains current payment status (which will be *Settled payment*), monitoring of payment changes is available  via  `payment/status` operation.

***Example of return values for payment/refund:***
```
{
  "payId":"d165e3c4b624fBD",
  "dttm":"20140425131559",
  "resultCode": 0,
  "resultMessage":"OK",
  "paymentStatus": 9,
  "signature":"base64-encoded-response-signature"
 }
```

--------
#### <i class="icon-refresh"></i>`GET`/`POST` https://api.platebnibrana.csob.cz/api/v1.7/echo <a name="echo-operation">&nbsp;</a>

An additional operation which is used to verify the correctness of the request signature, and to check the response signature during the application development. The operation may be called using the POST method (parameters are sent in the request body in the JSON format) or using the GET method – the request contains items directly in the URL:
https://api.platebnibrana.csob.cz/api/v1.7/echo/{merchantId}/{dttm}/{signature}

| Item | Type | Description
|---|---|---
|**merchantId**	|*String*|Merchant’s ID assigned by the payment gateway
|**dttm**		|*String*|Date and time of sending the request in the YYYYMMDDHHMMSS format
|**signature**	|*String*|Request signature, BASE64 encoded


------

***Example of call using the POST method:***
```
curl -v –X POST https://api.platebnibrana.csob.cz/api/v1.7/echo \
-H "Content-Type:application/json" \
-d '{
  "merchantId":"012345",
  "dttm":"20140425131559",
  "signature":"base64-encoded-request-signature"
}'
```

***Example of call using the GET method:***
```
curl -v –X GET https://api.platebnibrana.csob.cz/api/v1.7/echo/012345/20140425131559/base64-encoded-request-signature
```
Note: Parameter values must be “URL encoded“.


#### Return values

| Item | Type | Description
|---|---|---
|**dttm**		|*String*|DDate and time of the response in the YYYYMMDDHHMMSS format
|**resultCode**|*Number*|Operation result, [see the List](eAPI-v1.7-EN#operation-return-code)
|**resultMessage**|*String*|Text description of the operation result
|**signature**	|*String*|Request signature, BASE64 encoded

***Example of return values for echo:***
```
{
  "dttm":"20140425131559",
  "resultCode": 0,
  "resultMessage":"OK",
  "signature":"base64-encoded-response-signature"
 }
```

--------
#### <i class="icon-refresh"></i>`GET`https://api.platebnibrana.csob.cz/api/v1.7/customer/info <a name="customer-info-operation">&nbsp;</a>

The operation to find out information about customers with remembered cards. The request contains items directly in the URL  :
https://api.platebnibrana.csob.cz/api/v1.7/customer/info/{merchantId}/{customerId}/{dttm}/{signature}

| Item | Type | Description
|---|---|---
|**merchantId**	|*String*|Merchant’s ID assigned by the payment gateway
|**customerId**	|*String*|Customer’s ID assigned in the e-shop, maximum length 50 characters
|**dttm**		|*String*|Date and time of sending the request in the YYYYMMDDHHMMSS format
|**signature**	|*String*|Request signature, BASE64 encoded


------

***Example of call:***
```
curl -v –X GET https://api.platebnibrana.csob.cz/api/v1.7/customer/info/012345/cust123%40mail.com/20140425131559/base64-encoded-request-signature
```
Note: parametr values must be „URL encoded“.

#### Return values


| Item | Type | Description
|---|---|---
|**customerId**	|*String*|customer ID from e-shop
|**dttm**		|*String*|Date and time of sending the request in the YYYYMMDDHHMMSS format
|**signature**	|*String*|Request signature
|**resultCode**|*Number*|Operation result, [see the List](eAPI-v1.7-EN#operation-return-code)
|**resultMessage**|*String*|Text description of the operation result
|**signature**	|*String*|Request signature, BASE64 encoded

***Example of return values:***
```
{
  "customerId":"cust123@mail.com",
  "dttm":"20140425131559",
  "resultCode": 800,
  "resultMessage":"Customer not found",
  "signature":"base64-encoded-response-signature",
 }
```
<!-- newV1.6 -->
--------
#### <i class="icon-refresh"></i>`POST` https://api.platebnibrana.csob.cz/api/v1.7/payment/oneclick/init <a name="payment-oneclick-init-operation">&nbsp;</a>

Operation initiates one click payment (using card on file for the particular customer, saved in a secure environment of the payment gateway). Successfully authorised payment (_template for one click payments_) must exist on the gateway in order to initiate the one click payment.

| Item | Type | Description
|---|---|---
|**merchantId**	|*String*|Merchant’s ID assigned by the payment gateway
|**origPayId**		|*String*|payID of the previously created *template for one click payments*
|**orderNo**		|*String*|Reference number of the order used to match payments. The number will also be indicated on the bank statement. A numeric value, 10 digits max.
|**dttm**		|*String*|Date and time of sending the request in the YYYYMMDDHHMMSS format
|totalAmount		|*Number*|Total amount in hundredths of the basic currency. The value of the *template for one click payments* will be used when this parameter is blank. If totalAmount is set, parameter currency must be set too.
|currency		|*String*|Currency code. Approved values: `CZK`, `EUR`, `USD`, `GBP`, `HUF`, `PLN`, `HRK`, `RON`, `NOK`, `SEK`. The value of the *template for one click payment* will be used when this parameter is blank. If currency is set, parameter `totalAmount` must be set too.
|description		|*String*|Brief description of the purchase. Maximum length is 255 characters. The value of the *template for one click payment* will be used when this parameter is blank.
|**signature**	|*String*|Request signature, BASE64 encoded

Note: the recurrent transaction will use the `closePayment` and `merchantData` parameters from the *template for one click payment*.

------

***Example of call:***
```
curl -v –X POST https://api.platebnibrana.csob.cz/api/v1.7/payment/oneclick/init \
-H "Content-Type:application/json" \
-d '{
  "merchantId":"012345",
  "origPayId":"ef08b6e9f2234BC",
  "orderNo":"5547123",
  "dttm":"20140425131559",
  "signature":"base64-encoded-request-signature"
}'
```

#### Return values

Return values are identical to those defined for [payment/init](eAPI-v1.7#payment-init-return-values).

***Return values example for payment/oneclick/init -- transaction successfully initiated:***
```
{
  "payId":"c165e8c4b624fBD",
  "dttm":"20140425131559",
  "resultCode": 0,
  "resultMessage":"OK",
  "paymentStatus": 1,
  "signature":"base64-encoded-response-signature"
 }
```

***Return values example for payment/oneclick/init -- transaction declined (invalid parameters):***
```
{
  "payId":"c165e8c4b624fBD",
  "dttm":"20140425131559",
  "resultCode": 110,
  "resultMessage":"Invalid 'totalAmount' parameter, must be positive",
  "paymentStatus": 6,
  "signature":"base64-encoded-response-signature"
 }
```

--------
#### <i class="icon-refresh"></i>`POST` https://api.platebnibrana.csob.cz/api/v1.7/payment/oneclick/start <a name="payment-oneclick-start-operation">&nbsp;</a>

Operation starts authorisation of the on click payment.

| Item | Type | Description
|---|---|---
|**merchantId**	|*String*|Merchant’s ID assigned by the payment gateway
|**payId**		|*String*|payID assigned by the gateway as a result of the `payment/oneclick/init` operation
|**dttm**		|*String*|Date and time of sending the request in the YYYYMMDDHHMMSS format
|**signature**	|*String*|Request signature, BASE64 encoded

Note: the one click transaction will use the `closePayment` and `merchantData` parameters from the template for one click payment.

------

***Example of call:***
```
curl -v –X POST https://api.platebnibrana.csob.cz/api/v1.7/payment/oneclick/start \
-H "Content-Type:application/json" \
-d '{
  "merchantId":"012345",
  "payId":"c165e8c4b624fBD",
  "dttm":"20140425131559",
  "signature":"base64-encoded-request-signature"
}'
```

#### Return values

Return values are identical to those defined for [payment/init](eAPI-v1.7#payment-init-return-values).

***Example of return values for payment/oneclick/start***
```
{
  "payId":"c165e8c4b624fBD",
  "dttm":"20140425131559",
  "resultCode": 0,
  "resultMessage":"OK",
  "paymentStatus": 2,
  "signature":"base64-encoded-response-signature"
 }
```

Note: We recommend to call `payment/status` not earlier than 2-3 seconds after `payment/oneclick/start` call. Should the payment status be still `2` (in progress), please poll the status every 5 seconds. The gateway depends performance of multiple systems beyond our control while authorising the transaction, which can (in the worst case) take up to 60 seconds.

***Example of return values for payment/oneclick/start -- not authorised (card expired):***
```
{
  "payId":"c165e8c4b624fBD",
  "dttm":"20140425131559",
  "resultCode": 0,
  "resultMessage":"Card for payment/oneclick expired",
  "paymentStatus": 6,
  "signature":"base64-encoded-response-signature"
 }
```

<!-- newV1.7 -->

--------
#### <i class="icon-refresh"></i>`POST`https://api.platebnibrana.csob.cz/api/v1.7/masterpass/basic/checkout <a name="masterpass-basic-checkout-operation">&nbsp;</a>

------

Result of this call is the initialised MasterPass session (payment gateway retrieves the request token and initialises the "MasterPass shopping cart". Merchant receives parameters to include in the javascript used to open the MasterPass wallet lightbox.

| Item | Type | Description
|---|---|---
|**merchantId**	|*String*|Merchant’s ID assigned by the payment gateway
|**payId**		|*String*|Unique payment ID (assigned by the payment gateway in the init operation)
|**dttm**		|*String*|Date and time of sending the request in the YYYYMMDDHHMMSS format
|**callbackUrl**	|*String*|Callback URL will be used by MasterPass to return the parameters back to the shop, after the customer selects card in the wallet (including `http://` or `https://`)
|**signature**	|*String*|Request signature, BASE64 encoded


------

***Example of call:***
```
curl -v –X POST https://api.platebnibrana.csob.cz/api/v1.7/masterpass/basic/checkout \
-H "Content-Type:application/json" \
-d '{
  "merchantId":"012345",
  "payId":"d165e3c4b624fBD",
  "callbackUrl":"https://www.vasobchod.cz/masterpass/callback",
  "dttm":"20140425131559",
  "signature":"base64-encoded-request-signature"
}'
```

#### Return values <a name="masterpass-basic-checkout-return-values">&nbsp;</a>

| Item | Type | Description
|---|---|---
|**payId**		|*String*|Unique payment ID (assigned by the payment gateway in the init operation)
|**dttm**		|*String*|Date and time of sending the request in the YYYYMMDDHHMMSS format
|**resultCode**|*Number*|Operation result, [see the List](eAPI-v1.7-EN#operation-return-code)
|**resultMessage**|*String*|Text description of the operation result
|paymentStatus|*Number*|Payment status, see [Transaction Life Cycle](eAPI-v1.7-EN#transaction-life-cycle), will be set only if `resultCode` is `0`
|lightboxParams|*Object*|Parameters used by the merchant to invoke the MasterPass lightbox, will be set only if  `resultCode` is `0`
|**signature**|*String*|Response signature, BASE64 encoded


For object `lightboxParams`: data type is intentionally String (you just need to take the response and include it in `MasterPass.client.checkout` without any changes)


| Item | Type | Description
|---|---|---
|**requestToken**|*String*|Session ID for MasterPass wallet
|**callbackUrl**|*String*|Callback URL set by the merchant in the call
|**merchantCheckoutId**|*String*|Merchant identification as registered by ČSOB in MasterPass
|**allowedCardTypes**|*String*|Allowed card types that will be available to the customer for selection in the wallet (filled by the payment gateway based on the merchant settings)
|**suppressShippingAddressEnable**|*String*|Allow/not allow address selection in the wallet. For MasterPass  `basic` scenario (payment only) will always be set to `true` (= address selection is not allowed)
|**loyaltyEnabled**|*String*|Allow/not allow loyalty card selection in the wallet. For MasterPass  `basic` scenario (payment only) will always be set to `false` (= loyalty selection is not allowed)
|**version**|*String*|MasterPass wallet version
|**shippingLocationProfile**|*String*|shipping address restriction

------


***Example of return values for masterpass/basic/checkout -- MasterPass wallet successfully initialised:***
```
{
  "payId":"d165e3c4b624fBD",
  "dttm":"20140425131559",
  "resultCode": 0,
  "resultMessage":"OK",
  "paymentStatus": 1,
  "lightboxParams": {
    "requestToken": "6a79bf9e320a0460d08aee7ad154f7dab4e19503",
    "callbackUrl": "https://www.vasobchod.cz/masterpass/callback",
    "merchantCheckoutId": "a4a6w4vzajswviqy5oeu11irc2e3yb51ws",
    "allowedCardTypes": "master,visa",
    "suppressShippingAddressEnable": "true",
    "loyaltyEnabled": "false",
    "version": "v6",
    "shippingLocationProfile": "SP-0001"
  },
  "signature":"base64-encoded-response-signature"
 }
```

#### Example call of MasterPass.client.checkout

Merchant uses the parameters obtained in `masterpass/basic/checkout` call to fill necessary parameters of the javascript call:

```
MasterPass.client.checkout({
  "requestToken":"6a79bf9e320a0460d08aee7ad154f7dab4e19503",
  "callbackUrl":"https://www.vasobchod.cz/masterpass/callback",
  "failureCallback": mpassCallback,
  "cancelCallback": mpassCallback,
  "successCallback": mpassCallback,
  "merchantCheckoutId":"a4a6w4vzajswviqy5oeu11irc2e3yb51ws",
  "allowedCardTypes":"master,visa",
  "suppressShippingAddressEnable": "true",
  "loyaltyEnabled" : "false",
  "version":"v6",
  "shippingLocationProfile":"SP-0001"
});
```


--------
#### <i class="icon-refresh"></i>`POST`https://api.platebnibrana.csob.cz/api/v1.7/masterpass/basic/finish <a name="masterpass-basic-finish-operation">&nbsp;</a>

------

Merchant uses this operation to pass the callback parameters from MasterPass to the payment gateway that starts transaction authorisation (after checks and validation). Merchant then uses the standard `payment/status` call to retrieve the transaction result code.

| Item | Type | Description
|---|---|---
|**merchantId**	|*String*|Merchant’s ID assigned by the payment gateway
|**payId**		|*String*|Unique payment ID (assigned by the payment gateway in the init operation)
|**dttm**		|*String*|Date and time of sending the request in the YYYYMMDDHHMMSS format
|**callbackParams**	|*Object*|Structure containing parameters retrieved by the merchant from the MasterPass wallet (more detail in the further description below)
|**signature**	|*String*|Request signature, BASE64 encoded

Object `callbackParams` description:

| Item | Type | Description
|---|---|---
|**mpstatus**	|*String*| MasterPass wallet checkout status - value retrieved from the `mpstatus` provided by MasterPass to the merchant via `callbackUrl`
|oauthToken	|*String*| Verification token - value retrieved from the `oauth_token` provided by MasterPass to the merchant via `callbackUrl`
|checkoutResourceUrl|*String*| URL used by the payment gateway to complete the transaction with MasterPass in case the customer chose card for payment - value retrieved from the `checkout_resource_url` provided by MasterPass to the merchant via `callbackUrl`
|oauthVerifier	|*String*| Verification string - value retrieved from the `oauth_verifier` provided by MasterPass to the merchant via `callbackUrl`
------

***Example of call: (customer selected card in MasterPass wallet)***
```
curl -v –X POST https://api.platebnibrana.csob.cz/api/v1.7/masterpass/basic/finish \
-H "Content-Type:application/json" \
-d '{
  "merchantId":"012345",
  "payId":"d165e3c4b624fBD",
  "dttm":"20140425131559",
  "callbackParams": {
    "mpstatus":"success",
    "oauthToken": "6a79bf9e320a0460d08aee7ad154f7dab4e19503",
    "checkoutResourceUrl":"https://sandbox.api.mastercard.com/masterpass/v6/checkout/616764812",
    "oauthVerifier":"fc8f41bb76ed7d43ea6d714cb8fdefa606611a7d"
  },
  "signature":"base64-encoded-request-signature"
}'
```

***Example of call: (customer did not select card, closed (left) MasterPass wallet)***
```
curl -v –X POST https://api.platebnibrana.csob.cz/api/v1.7/masterpass/basic/finish \
-H "Content-Type:application/json" \
-d '{
  "merchantId":"012345",
  "payId":"d165e3c4b624fBD",
  "dttm":"20140425131559",
  "callbackParams": {
    "mpstatus":"cancel"
  },
  "signature":"base64-encoded-request-signature"
}'
```

#### Return values <a name="masterpass-basic-finish-return-values">&nbsp;</a>

| Item | Type | Description
|---|---|---
|**payId**|*String*|Unique payment ID (assigned by the payment gateway in the init operation, it's 15 characters long string)
|**dttm**|*String*|Date and time of the response in the YYYYMMDDHHMMSS format
|**resultCode**|*Number*|Operation result, [see the List](eAPI-v1.7-EN#operation-return-code)
|**resultMessage**|*String*|Text description of operation result
|paymentStatus|*Number*|Payment status, see [Transaction Life Cycle](eAPI-v1.7-EN#transaction-life-cycle), will be set only if `resultCode` is `0`
|**signature**|*String*|Response signature, BASE64 encoded

------

***Example of return value for masterpass/basic/finish -- authorisation launched, payment in progress***
```
{
  "payId":"d165e3c4b624fBD",
  "dttm":"20140425131559",
  "resultCode": 0,
  "resultMessage":"OK",
  "paymentStatus": 2,
  "signature":"base64-encoded-response-signature"
 }
```


--------
#### <i class="icon-refresh"></i>`POST`https://api.platebnibrana.csob.cz/api/v1.7/masterpass/standard/checkout <a name="masterpass-standard-checkout-operation">&nbsp;</a>

------

Result of this call is the initialised MasterPass session (payment gateway retrieves the request token and initialises the "MasterPass shopping cart". Merchant receives parameters to include in the javascript used to open the MasterPass wallet lightbox.

| Item | Type | Description
|---|---|---
|**merchantId**	|*String*|Merchant’s ID assigned by the payment gateway
|**payId**		|*String*|Unique payment ID (assigned by the payment gateway in the init operation)
|**dttm**		|*String*|Date and time of sending the request in the YYYYMMDDHHMMSS format
|**callbackUrl**	|*String*|Callback URL will be used by MasterPass to return the parameters back to the shop, after the customer selects card in the wallet (including `http://` or `https://`)
|shippingLocationProfile|*String*|shipping address location restriction, optional parameter, if not set, payment gateway will set up default value `SP-0001` in `MasterPass.client.checkout` call.
|**signature**	|*String*|Request signature, BASE64 encoded


------

***Example of call:***
```
curl -v –X POST https://api.platebnibrana.csob.cz/api/v1.7/masterpass/standard/checkout \
-H "Content-Type:application/json" \
-d '{
  "merchantId":"012345",
  "payId":"d165e3c4b624fBD",
  "callbackUrl":"https://www.vasobchod.cz/masterpass/callback",
  "dttm":"20140425131559",
  "signature":"base64-encoded-request-signature"
}'
```

***Example of call including shippingLocationProfile parameter:***

```
curl -v –X POST https://api.platebnibrana.csob.cz/api/v1.7/masterpass/standard/checkout \
-H "Content-Type:application/json" \
-d '{
  "merchantId":"012345",
  "payId":"d165e3c4b624fBD",
  "callbackUrl":"https://www.vasobchod.cz/masterpass/callback",
  "shippingLocationProfile":"CSOBCZ001",
  "dttm":"20140425131559",
  "signature":"base64-encoded-request-signature"
}'
```

#### Return values <a name="masterpass-standard-checkout-return-values">&nbsp;</a>

| Item | Type | Description
|---|---|---
|**payId**|*String*|Unique payment ID (assigned by the payment gateway in the init operation, it's 15 characters long string)
|**dttm**|*String*|Date and time of the response in the YYYYMMDDHHMMSS format
|**resultCode**|*Number*|Operation result, [see the List](eAPI-v1.7-EN#operation-return-code)
|**resultMessage**|*String*|Text description of operation result
|paymentStatus|*Number*|Payment status, see [Transaction Life Cycle](eAPI-v1.7-EN#transaction-life-cycle), will be set only if `resultCode` is `0`
|lightboxParams|*Object*|Parameters used to call the MasterPass lightbox and open MasterPass wallet. Filled only in case the `resultCode` is `0`
|**signature**|*String*|Response signature, BASE64 encoded

For object `lightboxParams`: data type is intentionally String (you just need to take the response and include it in `MasterPass.client.checkout` without any changes)

| Item | Type | Description
|---|---|---
|**requestToken**|*String*|Session ID for MasterPass wallet
|**callbackUrl**|*String*|Callback URL set by the merchant in the call
|**merchantCheckoutId**|*String*|Merchant identification as registered by ČSOB in MasterPass
|**allowedCardTypes**|*String*|Allowed card types that will be available to the customer for selection in the wallet (filled by the payment gateway based on the merchant settings)
|**suppressShippingAddressEnable**|*String*|Allow/not allow address selection in the wallet. For MasterPass  `basic` scenario (payment only) will always be set to `true` (= address selection is not allowed)
|**loyaltyEnabled**|*String*|Allow/not allow loyalty card selection in the wallet. For MasterPass  `basic` scenario (payment only) will always be set to `false` (= loyalty selection is not allowed)
|**version**|*String*|MasterPass wallet version
|**shippingLocationProfile**|*String*|shipping address restriction

------


***Example of return values for masterpass/standard/checkout -- MasterPass wallet successfully initialized:***
```
{
  "payId":"d165e3c4b624fBD",
  "dttm":"20140425131559",
  "resultCode": 0,
  "resultMessage":"OK",
  "paymentStatus": 1,
  "lightboxParams": {
    "requestToken": "6a79bf9e320a0460d08aee7ad154f7dab4e19503",
    "callbackUrl": "https://www.vasobchod.cz/masterpass/callback",
    "merchantCheckoutId": "a4a6w4vzajswviqy5oeu11irc2e3yb51ws",
    "allowedCardTypes": "master,visa",
    "suppressShippingAddressEnable": "false",
    "loyaltyEnabled": "true",
    "version": "v6"
  },
  "signature":"base64-encoded-response-signature"
 }
```

***Example of return values for masterpass/standard/checkout -- MasterPass wallet successfully initialized including shipping location profile parameter:***

```
{
  "payId":"d165e3c4b624fBD",
  "dttm":"20140425131559",
  "resultCode": 0,
  "resultMessage":"OK",
  "paymentStatus": 1,
  "lightboxParams": {
    "requestToken": "6a79bf9e320a0460d08aee7ad154f7dab4e19503",
    "callbackUrl": "https://www.vasobchod.cz/masterpass/callback",
    "merchantCheckoutId": "a4a6w4vzajswviqy5oeu11irc2e3yb51ws",
    "allowedCardTypes": "master,visa",
    "suppressShippingAddressEnable": "false",
    "loyaltyEnabled": "true",
    "version": "v6",
    "shippingLocationProfile": "CSOBCZ001"
  },
  "signature":"base64-encoded-response-signature"
 }
```

#### Example of call MasterPass.client.checkout

Parameters retrieved from `masterpass/standard/checkout` are subsequently used to call the MasterPass javascript.

```
MasterPass.client.checkout({
  "requestToken":"6a79bf9e320a0460d08aee7ad154f7dab4e19503",
  "callbackUrl":"https://www.vasobchod.cz/masterpass/callback",
  "failureCallback": mpassCallback,
  "cancelCallback": mpassCallback,
  "successCallback": mpassCallback,
  "merchantCheckoutId":"a4a6w4vzajswviqy5oeu11irc2e3yb51ws",
  "allowedCardTypes":"master,visa",
  "suppressShippingAddressEnable": "false",
  "loyaltyEnabled" : "true",
  "version":"v6",
  "shippingLocationProfile":"CSOBCZ001"
});
```

--------
#### <i class="icon-refresh"></i>`POST`https://api.platebnibrana.csob.cz/api/v1.7/masterpass/standard/extract <a name="masterpass-standard-extract-operation">&nbsp;</a>

------

Merchant uses this operation to pass the callback parameters from MasterPass to the payment gateway that uses them to extract checkout data from MasterPass. Address and loyalty information is provided to the merchant in the response. Card number is not provided to the merchant.


| Item | Type | Description
|---|---|---
|**merchantId**	|*String*|Merchant’s ID assigned by the payment gateway
|**payId**		|*String*|Unique payment ID (assigned by the payment gateway in the init operation)
|**dttm**		|*String*|Date and time of sending the request in the YYYYMMDDHHMMSS format
|**callbackParams**	|*Object*|Structure containing parameters retrieved by the merchant from the MasterPass wallet (more detail in the further description below)
|**signature**	|*String*|Request signature, BASE64 encoded

Object `callbackParams` description:

| Item | Type | Description
|---|---|---
|**mpstatus**	|*String*| MasterPass wallet checkout status - value retrieved from the `mpstatus` provided by MasterPass to the merchant via `callbackUrl`
|oauthToken	|*String*| Verification token - value retrieved from the `oauth_token` provided by MasterPass to the merchant via `callbackUrl`
|checkoutResourceUrl|*String*| URL used by the payment gateway to complete the transaction with MasterPass in case the customer chose card for payment - value retrieved from the `checkout_resource_url` provided by MasterPass to the merchant via `callbackUrl`
|oauthVerifier	|*String*| Verification string - value retrieved from the `oauth_verifier` provided by MasterPass to the merchant via `callbackUrl`

------

***Example of call: (customer chose card and address in the MasterPass wallet)***
```
curl -v –X POST https://api.platebnibrana.csob.cz/api/v1.7/masterpass/standard/extract \
-H "Content-Type:application/json" \
-d '{
  "merchantId":"012345",
  "payId":"d165e3c4b624fBD",
  "dttm":"20140425131559",
  "callbackParams": {
    "mpstatus":"success",
    "oauthToken": "6a79bf9e320a0460d08aee7ad154f7dab4e19503",
    "checkoutResourceUrl":"https://sandbox.api.mastercard.com/masterpass/v6/checkout/616764812",
    "oauthVerifier":"fc8f41bb76ed7d43ea6d714cb8fdefa606611a7d"
  },
  "signature":"base64-encoded-request-signature"
}'
```

***Example of call: (customer left the wallet without choosing a card)***
```
curl -v –X POST https://api.platebnibrana.csob.cz/api/v1.7/masterpass/standard/extract \
-H "Content-Type:application/json" \
-d '{
  "merchantId":"012345",
  "payId":"d165e3c4b624fBD",
  "dttm":"20140425131559",
  "callbackParams": {
    "mpstatus":"cancel"
  },
  "signature":"base64-encoded-request-signature"
}'
```

#### Return values <a name="masterpass-standard-extract-return-values">&nbsp;</a>

| Item | Type | Description
|---|---|---
|**payId**|*String*|Unique payment ID (assigned by the payment gateway in the init operation, it's 15 characters long string)
|**dttm**|*String*|Date and time of the response in the YYYYMMDDHHMMSS format
|**resultCode**|*Number*|Operation result, [see the List](eAPI-v1.7-EN#operation-return-code)
|**resultMessage**|*String*|Text description of operation result
|paymentStatus|*Number*|Payment status, see [Transaction Life Cycle](eAPI-v1.7-EN#transaction-life-cycle), will be set only if `resultCode` is `0`
|**checkoutParams**|*Object*|Parameters retrieved from MasterPass wallet after the customer selected card, delivery address and loyalty scheme. This is structure is filled only when the `resultCode` is `0`.
|**signature**|*String*|Response signature, BASE64 encoded

Object `checkoutParams` structure:

| Item | Type | Description
|---|---|---
|**card**|*Object*|card selected by the customer
|shippingAddress|*Object*|delivery address selected by the customer
|contact|*Object*|customer contact data
|rewardProgram|*Object*|loyalty card / ID selected by the customer

Object `card` structure:

| Item | Type | Description
|---|---|---
|**maskedCln**|*String*|Masked card number in (`****XXXX`, where `XXXX` are the last 4 digits of the card number)
|**expiration**|*String*|Card expiration date (`MM/YY`).
|**billingAddress**|*Object*|billing address selected by the customer

Object `billingAddress` structure

| Item | Type | Description
|---|---|---
|**city**|*String*|Billing address - city
|**country**|*String*|Billing address - country
|countrySubdivision|*String*|Billing address - region - state
|**line1**|*String*|Billing address - fist line
|line2|*String*|Billing address - second line
|line3|*String*|Billing address - third line
|postalCode|*String*|Billing address - postal code

Object `shippingAddress` structure (contains customer's information including address)

| Item | Type | Description
|---|---|---
|**recipientName**|*String*|Name and surname
|**recipientPhoneNumber**|*String*|Phone number
|**city**|*String*|Delivery address - city
|**country**|*String*|Delivery address - country
|countrySubdivision|*String*|Delivery address - region / state
|**line1**|*String*|Delivery address - fist line
|line2|*String*|Delivery address - second line
|line3|*String*|Delivery address - third line
|postalCode|*String*|Delivery address - postal code

Object structure `contact`

| Item | Type | Description
|---|---|---
|**firstName**|*String*|First name
|middleName|*String*|Middle name or initials
|**lastName**|*String*|Last name
|**country**|*String*|country
|**emailAddress**|*String*|email
|**phoneNumber**|*String*|phone number

Object `rewardProgram` structure:

| Item | Type | Description
|---|---|---
|**rewardNumber**|*String*|Loyalty card number
|**rewardId**|*String*|Loyalty card identification
|**rewardName**|*String*|Loyalty scheme name
|**expiration**|*String*|Loyalty card expiration (`MM/YY`).

------

***Example of return values for masterpass/standard/extract***
```
{
  "payId":"d165e3c4b624fBD",
  "dttm":"20140425131559",
  "resultCode": 0,
  "resultMessage":"OK",
  "paymentStatus": 1,
  "checkoutParams": {
    "card": {
      "maskedCln":"****4145",
      "expiration":"11/19",
      "billingAddress": {
        "city":"Praha 1",
        "country":"CZ",
        "line1":"Jindřišská 16",
        "postalCode":"11150"
      }
    },
    "shippingAddress": {
      "recipientName":"Jan Novák",
      "recipientPhoneNumber":"+420602123456",
      "city":"Praha 1",
      "country":"CZ",
      "line1":"Dlouhá 23",
      "postalCode":"11150"
    }
  },
  "signature":"base64-encoded-response-signature"
 }
```


--------
#### <i class="icon-refresh"></i>`POST`https://api.platebnibrana.csob.cz/api/v1.7/masterpass/standard/finish <a name="masterpass-standard-finish-operation">&nbsp;</a>

------

Merchant confirms the MasterPass payment and final price of the order. Payment gateway starts authorisation of the transaction (with the final price). Transaction result is called using the standard `payment/status` operation.

| Item | Type | Description
|---|---|---
|**merchantId**	|*String*|Merchant’s ID assigned by the payment gateway
|**payId**		|*String*|Unique payment ID (assigned by the payment gateway in the init operation)
|**dttm**		|*String*|Date and time of sending the request in the YYYYMMDDHHMMSS format
|**oauthToken**		|*String*|Verification token obtained from MasterPass as `oauth_token` via `callbackUrl` (used by the payment gateway to identify the MasterPass checkout session)
|**totalAmount**	|*Number*|Total amount in hundredths of the basic currency. This is the final price, calculated by the merchant using the delivery address data retrieved from MasterPass and customer's shipping method selection.
|**signature**	|*String*|Request signature, BASE64 encoded



------

***Example of call:***
```
curl -v –X POST https://api.platebnibrana.csob.cz/api/v1.7/masterpass/standard/finish \
-H "Content-Type:application/json" \
-d '{
  "merchantId":"012345",
  "payId":"d165e3c4b624fBD",
  "dttm":"20140425131559",
  "oauthToken":"6a79bf9e320a0460d08aee7ad154f7dab4e19503",
  "totalAmount":10500,
  "signature":"base64-encoded-request-signature"
}'
```

:memo: it is not possible to change the `currency`, which remains the same as in `payment/init`

#### Return values <a name="masterpass-standard-finish-return-values">&nbsp;</a>

| Item | Type | Description
|---|---|---
|**payId**|*String*|Unique payment ID (assigned by the payment gateway in the init operation, it's 15 characters long string)
|**dttm**|*String*|Date and time of the response in the YYYYMMDDHHMMSS format
|**resultCode**|*Number*|Operation result, [see the List](eAPI-v1.7-EN#operation-return-code)
|**resultMessage**|*String*|Text description of operation result
|paymentStatus|*Number*|Payment status, see [Transaction Life Cycle](eAPI-v1.7-EN#transaction-life-cycle), will be set only if `resultCode` is `0`
|**signature**|*String*|Response signature, BASE64 encoded

------

***Example of return values for masterpass/standard/finish -- authorization launched, payment in progress***
```
{
  "payId":"d165e3c4b624fBD",
  "dttm":"20140425131559",
  "resultCode": 0,
  "resultMessage":"OK",
  "paymentStatus": 2,
  "signature":"base64-encoded-response-signature"
 }
```
<!-- /newV1.7 -->

<!-- newV1.7-pt -->

--------
#### <i class="icon-refresh"></i>`POST` https://api.platebnibrana.csob.cz/api/v1.7/payment/button <a name="payment-button-operation">&nbsp;</a>

Returns parameters used by the merchant to redirect the customer to ČSOB / ERA electronic banking.

| Item | Type | Description
|---|---|---
|**merchantId**	|*String*|Merchant’s ID assigned by the payment gateway
|**payId**	|*String*|Unique payment ID (assigned by the payment gateway in the init operation)
|**brand**	|*String*|Payment button brand selected by the customer, allowed values are `csob`, `era`
|**dttm**	|*String*|Date and time of sending the request in the YYYYMMDDHHMMSS format
|**signature**	|*String*|Request signature, BASE64 encoded

------

***Example of call:***
```
curl -v –X POST https://api.platebnibrana.csob.cz/api/v1.7/payment/button \
-H "Content-Type:application/json" \
-d '{
  "merchantId":"012345",
  "payId":"d165e3c4b624fBD",
  "brand":"csob",
  "dttm":"20140425131559",
  "signature":"base64-encoded-signature-of-payment-request"
}'
```

#### Return values

| Item | Type | Description
|---|---|---
|**payId**|*String*|Unique payment ID (assigned by the payment gateway in the init operation, it's 15 characters long string)
|**dttm**|*String*|Date and time of sending the request in the YYYYMMDDHHMMSS format
|**resultCode**|*Number*|Operation result, [see the List](eAPI-v1.7-EN#operation-return-code)
|**resultMessage**|*String*|Text description of operation result
|paymentStatus|*Number*|Payment status, see [Transaction Life Cycle](eAPI-v1.7-EN#transaction-life-cycle), will be set only if `resultCode` is `0`
|redirect|*Object*|redirect parameters to be passed to the electronic banking when redirecting the customer
|**signature**|*String*|Response signature, BASE64 encoded

>#### **parameters for redirect**

| Item | Type | Description
|---|---|---
|**method**|*String*|HTTP method, value is either `GET`, or `POST`
|**url**|*String*|URL for redirect
|params|*Map*|Used only when method `POST` is selected. Contains key-value pairs. When calculating the response signature verification, use only "values" (without keys) in the same order as received.


***Example of return values***
```
{
  "payId":"d165e3c4b624fBD",
  "dttm":"20140425131559",
  "resultCode": 0,
  "resultMessage":"OK",
  "paymentStatus":1,
  "redirect": {
    "method":"GET",
    "url":"https://platebnibrana.csob.cz/pay/vasobchod.cz/2c72d818-9788-45a1-878a-9db2a706edc5/pt-detect/csob"
  },
  "signature":"base64-encoded-response-signature"
 }
```

Example of redirect parameters:

```
d165e3c4b624fBD|20140425131559|0|OK|1|GET|https://platebnibrana.csob.cz/pay/vasobchod.cz/2c72d818-9788-45a1-878a-9db2a706edc5/pt-detect/csob
```
<!-- /newV1.7-pt -->
--------

Call signature construction
---

The date sent to the server can be used to construct the `MESSAGE_STRING` by ordering data items in the order in which they are contained in the specification. A delimiter “`|`” is used to separate the items. The construction will include all the parameters sent in the request. If any of the optional parameters is not used, it will not appear in the final string.

If the content of the message is another encapsulated object, the parsing continues down through the inner object value. In case of a list (e.g. items in the payment initiation), the items are added to the final string in the order in which they are mentioned in the message.

Numbers are represented in the v ASCII form, the characters are entered in their binary form (entities `\uXXXX` are not allowed).

To construct the signature, the merchant’s private key is used:
```
signature = BASE64_ENCODE(RSA_SIGN(MESSAGE_STRING))
```

If the signature of GET operations is verified on the payment gateway, the signature includes the values of the parameters which are “URL decoded”.   

<!-- newV1.5 -->
Use SHA-1 based algorithms for signing. For example in Java, you need to initiate class `java.security.Signature` with "SHA1withRSA", for PHP use "OPENSSL_ALGO_SHA1", which is a default algorithm for functions `openssl_sign()` and `openssl_verify()`.
<!-- /newV1.5 -->

***Example of signature construction for a request sent by the POST method:***

In the *Payment initiation* operation, the parameters are signed as follows …

```
curl -v –X POST https://api.platebnibrana.csob.cz/api/v1.7/payment/init \
-H "Content-Type:application/json" \
-d '{
  "merchantId":"012345",
  "orderNo":"5547",
  "dttm":"20140425131559",
  "payOperation":"payment",
  "payMethod":"card",
  "totalAmount":1789600,
  "currency":"CZK",
  "closePayment": true,
  "cart":[
    {
      "name": "Purchase on yourshop.com",
      "quantity": 1,
      "amount": 1789600,
      "description":"Lenovo ThinkPad Edge E540"
    },
    {
      "name": "Shipping",
      "quantity": 1,
      "amount": 0,
      "description": "DHL Express"
    }
  ],
  "description":"Purchase on yourshop.com (Lenovo ThinkPad Edge E540, DHL Express)",
  "merchantData":"some-base64-encoded-merchant-data",
  "language":"CZ",
  "returnUrl":"https://yourshop.com/gateway-return",
  "returnMethod":"POST",
  "signature":"base64-encoded-signature-of-payment-request"
}'
```
```
MESSAGE_STRING = "012345|5547|20140425131559|payment|card|1789600|CZK|true|https://yourshop.com/gateway-return|POST|Purchase on yourshop.com|1|1789600|Lenovo ThinkPad Edge E540|Shipping|1|0|DHL Express|Purchase on yourshop.com (Lenovo ThinkPad Edge E540, DHL Express)|some-base64-encoded-merchant-data|CZ"

signature = BASE64_ENCODE(RSA_SIGN(MESSAGE_STRING))
```
As suggested, the optional `customerID` parameter is not filled out in the request, thus it is not included in the `MESSAGE_STRING`, the `merchantDATA` value is followed by the `language` parameter – it is not necessary to insert an extra delimiter `|` for a parameter which is not filled out.

When constructing the `MESSAGE_STRING` value, the order of the items in the JSON request does not matter, what matters is the order of the parameters indicated in this specification – see the example of the location of the `returnUrl` and the `returnMethod` parameters.


***Example of signature construction for a request sent using the PUT method:***

In the *adding transaction to settlement* operation, the `merchantID`, `payID` and `dttm` are signed as follows …
```
curl -v –X PUT https://api.platebnibrana.csob.cz/api/v1.7/payment/close \
-H "Content-Type:application/json" \
-d '{
  "merchantId":"012345",
  "payId":"d165e3c4b624fBD",
  "dttm":"20140425131559",
  "signature":"base64-encoded-request-signature",
}'
```
```
MESSAGE_STRING = "012345|d165e3c4b624fBD|20140425131559"
signature = BASE64_ENCODE(RSA_SIGN(MESSAGE_STRING))
```


***Example of signature construction for a request sent by the GET method:***

In the operation for *finding information about customers with remembered cards* we sign the `merchantId`, `customerId` and `dttm` parameters as follows...

Transmitted parameters must be “URL encoded“.


```
curl -v –X GET https://api.platebnibrana.csob.cz/api/v1.7/customer/info/012345/cust123%40mail.com/20140425131559/url-encoded-signature
```
```
MESSAGE_STRING = "012345|cust123@mail.com|20140425131559"
signature = BASE64_ENCODE(RSA_SIGN(MESSAGE_STRING))
```



Response signature verification procedure
---
Like the construction of the request signature, in order to verify the response signature, response items are used to create `MESSAGE_STRING` and to verify the signature, the public key of the payment gateway is used. This can be used from the information portal of the payment gateway.

For response of `payment/init` operation like
```
{
  "payId":"d165e3c4b624fBD",
  "dttm":"20140425131559",
  "resultCode": 0,
  "resultMessage":"OK",
  "paymentStatus": 1,
  "signature":"base64-encoded-response-signature"
 }
```
we will create following string for signature verification:

```
MESSAGE_STRING = "d165e3c4b624fBD|20140425131559|0|OK|1"
```

Example of response of `payment/status` or `payment/close` operations in state `4` or `7` (parameter `authCode` is set)
```
{
  "payId":"d165e3c4b624fBD",
  "dttm":"20140425131559",
  "resultCode": 0,
  "resultMessage":"OK",
  "paymentStatus": 4,
  "authCode": "qwFDF32",
  "signature":"base64-encoded-response-signature"
 }
```
String for message signature verification contains also `authCode` value as follows ...
```
MESSAGE_STRING = "d165e3c4b624fBD|20140425131559|0|OK|4|qwFDF32"
```

Example of response while redirecting from payment gateway to e-shop -- parametr `merchantData` from `payment/init` operation is present) ...
```
{
  "payId":"d165e3c4b624fBD",
  "dttm":"20140425131559",
  "resultCode": 0,
  "resultMessage":"OK",
  "paymentStatus": 7,
  "authCode": "qwFDF32",
  "merchantData": "base64-encoded-merchant-data",
  "signature":"base64-encoded-response-signature"
 }
```
String for message signature verification contains also `merchantData` value ...
```
MESSAGE_STRING = "d165e3c4b624fBD|20140425131559|0|OK|7|qwFDF32|base64-encoded-merchant-data"
```
It's important to note, that parameters `paymentStatus`, `authCode` and `merchantData` are optional (e.g. for cancelled transaction with status `3` parameter `authCode` is not set, but message string will contain parameter `merchantData`, format of message string will be `payId|dttm|resultCode|resultMessage|paymentStatus|merchantData`).


Return Code Register <a name="operation-return-code">&nbsp;</a>
---


| resultCode | resultMessage
|---|---
|0		|**OK** (operation was done correctly, transaction was initiated, status updated, etc.)
|100	|**Missing parameter {name}** (missing mandatory parameter)
|110	|**Invalid parameter {name}** (bad format of parameter)
|120	|**Merchant blocked** (merchant is not authorised to accept payments)
|130	| **Session expired** (request validity expired)
|140	| **Payment not found**
|150	| **Payment not in valid state** (bad payment state, operation cannot be performed)
|180	| **Operation not allowed**
|220	| <!-- newV1.7 -->**mpass@shop disabled** (direct MasterPass integration is not allowed for the merchant)<!-- /newV1.7 -->
|230	| <!-- newV1.7 -->**Merchant not onboarded for MasterPass** (merchant is not enrolled in MasterPass)<!-- /newV1.7 -->
|240	| <!-- newV1.7 -->**MasterPass request token already initialized**<!-- /newV1.7 -->
|250	| <!-- newV1.7 -->**MasterPass request token does not exist**<!-- /newV1.7 -->
|260	| <!-- newV1.7 -->**MasterPass server error** (MasterPass payment can not be completed due to a technical error)<!-- /newV1.7 -->
|270    | <!-- newV1.7 -->**MasterPass canceled by user** (customer did not finish card selection in the wallet)<!-- /newV1.7 -->
|400    | <!-- newV1.7 -->**pt@shop (CSOB IB) disabled** (payment method pt@shop - CSOB IB - is not allowed for the merchant)<!-- /newV1.7 -->
|410    | <!-- newV1.7 -->**pt@shop (ERA IB) disabled** (payment method pt@shop - ERA IB - is not allowed for the merchant)<!-- /newV1.7 -->
|420    | <!-- newV1.7 -->**pt@shop (CSOB IB) unavailable** (payment method is unavailable at the moment)<!-- /newV1.7 -->
|430    | <!-- newV1.7 -->**pt@shop (ERA IB) unavailable** (payment method is unavailable at the moment)<!-- /newV1.7 -->
|500    | <!-- newV1.7 -->**EET Rejected** (EET report was rejected by FS)<!-- /newV1.7 -->
|800	|**Customer not found** (customer identified by customerId not found)
|810	|**Customer found, no remembered card(s)**
|820	|**Customer found, found remebered card(s)**
|900	|**Internal error** (internal error in request processing)