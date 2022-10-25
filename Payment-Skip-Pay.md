[[img/shared/skip-pay/skip-pay-logo.png | height=50px]]

ℹ️ By 6 October 2022 mallpay rebranded to Skip Pay. Except the name everything remains the same. Only in the eAPI section here in the wiki and in API code mallpay is still being used (operations and parameters). Methods for mallpay (Skip Pay) remain functional.

# Why offer Skip Pay to your customers?
 
Skip Pay payment is a secure payment for the customer. Moreover, it is absolutely free. Skip Pay payment replaces cash on delivery and helps to remove customer concerns about online purchases.
The customer chooses the method in the shopping cart in the e-shop among other payment methods. Skip Pay may also be shown sooner, for example, in the product detail.
Once the customer chooses a Skip Pay payment, the automatic and invisible verification of the customer's creditworthiness starts. If this is declined, the customer is immediately offered another payment method with which he or she can complete the order. In the vast majority of cases, however, the customer’s application is approved and he or she goes to Skip Pay, where he or she completes the order. The customer does not come into contact with the payment gateway which in this case only provides for the exchange of information between the merchant and Skip Pay. The gateway provides only settlements important for the merchant.
The customer takes over the purchase according to the selected type of transport (at the post office, from the carrier), and then pays the order in the Skip Pay customer zone within 14 days. Payment can be made by bank transfer, card, payment button.
 
## Skip Pay General Terms and Conditions
 
* Skip Pay is only available to adult individuals who are not limited to legal capacity,
* By purchasing goods in the e-shop, the customer concludes a purchase agreement with the merchant (“Purchase Agreement”), in accordance with the relevant provisions of Act No. 89/2012 Coll., The Civil Code, as amended,
* The maximum limit for your first purchase is $200, additional purchases are up to $500,
* It is necessary to pay the first purchase, so that the customer can make unlimited purchases up to the limit, even repeatedly, including multiple purchases from different e-shops at the same time
 

## User Experience

**First order with Skip Pay**
A customer can only have one unpaid order. Order maturity is always 16 or 14 days from dispatch/delivery of goods. We continuously communicate the due date and payment instructions to the customer.

**Second and subsequent orders with Skip Pay**
A customer can have any number of orders up to their assigned purchase limit. Order maturity is always 16 or 14 days from dispatch / delivery of goods. It is possible to pay for all orders under one variable symbol. The deadline for returning the goods remains legally set 14 days from the delivery of the goods.

**Skip Pay Client Shopping Zone**
When you first use Skip Pay, customers will have access to a secure environment where they can see all their orders where Skip Pay has been selected as their payment method. Customers can open a Skip Pay account for free by entering their first name, last name, e-mail and phone number on the registration page. After the registration, you will receive a link to complete the registration where the customer chooses their access password to the Skip Pay account. The e-mail address is used to communicate with the customer as well as the login name. The phone number is used to authorise purchases and communicate with the customer. To enter the secured Client Zone, the customer chooses his/her secret and specific password, verifies his/her phone number if we do not know it from the previous order.
 
 
### What does the self-care zone allow the customer to see
 
* overview of Skip Pay payments/orders (product details, information)
* the financial value of orders
* due dates, payment instructions
* personal information (e-mail, phone, national, billing or delivery addresses)
* currently valid and valid GTC
* various marketing events including referral program and rewards (collecting points for purchases)
 
 
# Why is Skip Pay an interesting payment method for your e-shop?
 
The Skip Pay payment method allows merchants to sell goods to undecided customers without risk for possible late payments. This risk is assumed by Skip Pay through the assignment of a claim from the merchant. The merchant will enable a Skip Pay payment on their website. If the customer uses it and is approved by Skip Pay, then the merchant is credited with the payment within two business days of receiving shipping or delivery information. Any complaints or returns of goods are then handled in a standard manner as with other purchases and payment methods.
Another advantage of this payment method is its integration with other payment methods in terms of integration and subsequent statement. A standard eAPI payment gateway is used for communication and status transfer. We will send payments to your bank account just like card payments. The statements have the same format and data structure. Thanks to this you can easily integrate Skip Pay into financial processes in the e-shop.
 
# Financial Principles of the Skip Pay payment method
 
## Purchase of a receivable
 
* The receivable is a concluded Purchase Agreement between the Merchant and the Customer.
* E-shop can proceed to Skip Pay a Receivable from each concluded Purchase Contract approved by Skip Pay.
* Skip Pay approval is a promise of future payment to the Merchant in terms of the logistical status of the order.
* Receivables are paid to the Merchant within the daily statement from the ČSOB payment gateway. Skip Pay includes receivables 2 working days after notification of logistic status of the order (dispatch or delivery of the order) in the statement.
* The claim is fully paid, i.e. including transport, additional services, eventually discounts and vouchers, so the merchant is paid the full amount for the order.
* Skip Pay guarantees the payment of claims and it takes up the risk of non-payment by the Customer.
 
### Including in statement by logistics statuses
 
The assigned receivables are included in the statement within logistic statuses. A logistic status means the moment of dispatch (the moment when the purchase/shipment leaves the merchant's warehouse or the moment when the shipment is handed over to the carrier) or the moment of delivery of the shipment to the customer. The transfer of logistics information is anchored in the contractual settings. The Merchant hereby undertakes to transmit this information to Skip Pay via the payment gateway.
 
### Recommendations for the relationship between the statement and the purchase of receivables
 
For most merchants, it is difficult to share tracking of shipments from their carriers. So, our current partners choose the logistics status for the moment of shipment (shipped status). However, if the merchant can hand over the Logistics Inbox status (handover of the shipment to the customer either through the delivery point or directly from the carrier), this status is more user-friendly.
 
The moment of delivery and the subsequent purchase of receivables from the merchant is user-friendly mainly from the customer's point of view. This can avoid the customer's negative user experience such as not picking up or cancelling an order, even if the shipment has already been shipped. If such a situation occurs and the moment of invoicing is set for shipping from the warehouse, Skip Pay buys the receivable and the merchant must then financially deal with Skip Pay.
 
## Refunds and complaints
 
The Information on uncollected or returned goods as well as complaints can be processed through the [`mallpay/refund`](Methods-for-Skip-Pay#mallpay-refund-operation) feature of the payment gateway. The refund statement is processed at the payment gateway's daily bill:
* For uncollected or returned orders as well as complaints, the merchants do not send money but reduce the amount paid for payments received as a part of their daily bill
* Funds under [`mallpay/refund`](Methods-for-Skip-Pay#mallpay-refund-operation) transactions may be reduced by postage, packaging cost and other – i.e. the refund may be partial and the amount refunded may not equal the total amount of the transaction (the complaint amount)
* The ČSOB payment gateway informs Skip Pay about this fact
* In case of the Skip Pay payments, the e-shop must never return funds to the customer
* If the e-shop does not use the Refund feature, then the refunds, complaints and uncollected shipments are handled manually by [ČSOB POS Merchant](https://posman.csob.cz/posmerchant/) admin
 
### Cancellation, Refunds & Complaints - Best Practices
 
**What if a customer requests an order or an item cancellation.?** Customers, of course, have the opportunity to cancel items from the order, as well as the merchant if some goods are not in stock. The merchant should pass this information through the ČSOB payment gateway to Skip Pay only before the moment of dispatch (in case of an item cancellation). The merchant then technically calls a cancellation order. In case of 'partial removal', the merchant shall transmit the information which items he/she has dispatched or delivered.
 
**The customer has returned the goods but he/she has already paid for the order at Skip Pay.** This can happen. However, the order is overcharged from the customer's point of view as soon as the merchant gives us the return information and settles financially with Skip Pay. The Skip Pay Customer Center will contact the customer with this information, request an account number, and the Skip Pay department will send the payment back to the customer.
 
**The customer did not pick up the shipment.** In this case the shipment should be returned to the e-shop that considers the item a standard refund. Since Skip Pay is leaving transaction communication to the customer with a reminder of the approaching due date, the customer will usually contact Skip Pay with this information. Skip Pay verifies the fact with the merchant and adjusts the order internally, so that the customer no longer communicates. Then the customer waits for confirmation of the refund and settlement between Skip Pay and the merchant.
 
## Commission statement
 
* Once a month, Skip Pay bills an e-shop service fee, calculated as % of the payment volume.
* The fee is agreed individually with the merchant and entered into the ACQ Agreement on Acceptance of Payment Cards and Other Payment Methods.
 
* The difference between charging for using Skip Pay and using a payment gateway is that the payment gateway charges fees for card transactions and other operations automatically. Then, the merchant's account is credited with the net amount free of charge. The merchant pays the fee for using the Skip Pay service only on the basis of the issued Skip Pay invoice, i.e. via a normal payment order.
* We will send the invoice to the contact given (usually your company's financial department).
 
## Documents and other requirements

* The customer receives an invoice for the goods from the e-shop; a copy of the invoice can be manually handed over to the Skip Pay administrative interface.
* The customer pays for orders under the variable symbol given by Skip Pay (transaction e-mails); the payment information will be directly in his Skip Pay customer account.
* If the customer returns the order or its part (withdraws from the Purchase contract within 14 days) or complains, then e-shop issues so-called Merchant credit note (accounting document compared to the original invoice).

### Invoice requirements

a) The document indicates:
Payment method: Skip Pay
Including a note: The claim was assigned to Skip Pay s.r.o.
Bank connection: Merchant’s account

b) The marked maturity of the invoice should be +14 days from delivery or +16 days from the date of dispatch of the goods (in accordance with the concluded Purchase Agreement between the Merchant and the Customer)

### Credit notes requirements

a) The document indicates:
Payment method: Skip Pay
Must include a note: The claim was assigned to Skip Pay s.r.o.
Bank connection: Merchant’s account
The credit note is issued in the name of the Customer (same as the name of the Customer on the invoice)

b) The credit note should be delivered to the Customer electronically (usually via e-mail if the refund was delivered by the carrier directly to the warehouse) or issued in person (if the Customer returns or complains about the goods directly in shop). The same credit note must also be delivered to Skip Pay (which can be solved via e-mail: finance@skippay.cz or by manual upload to the Skip Pay admin).

# Detailed description of the order processing and use of transaction state information from the payment gateway

## Request (order) initiation and redirecting to Skip Pay

The merchant initiates the request (customer’s order) using the [`mallpay/init`](Methods-for-Skip-Pay#mallpay-init-operation) on the eAPI payment gateway. Unlike other methods, the merchant must provide detailed information about the customer (personal data) and their purchase (cart items).
The payment gateway performs a so-called pre-check with the Skip Pay system, which indicates whether the customer will be allowed to process Skip Pay payment or not.
For example, pre-check filters out customers who are blacklisted in the Skip Pay or have exceeded their limits (i.e. they have to repay parts of their previous purchases in order to continue shopping). Upon successful pre-check, the process continues and the Request is successfully initiated in Skip Pay. When a transaction at the payment gateway and a Skip Pay request are initiated, the merchant will get redirection parameters. The merchant then redirects the customer to the Skip Pay payment environment. _**From the moment of initiation, the transaction is in state 2 - "Payment in progress"**_

## Request processing

The customer goes through the Skip Pay approval process in a Skip Pay environment. The merchant is waiting for the result, _** the transaction is still in state 2 - "Payment in progress"**_. The result of the Request processing is its approval or denial by the Skip Pay system.
The time for the Request evaluation is set by default in the parameterization of the Skip Pay payment method. The timeout for the possibility of completing the Request is set at 12 hours, i.e. during this time the customer is able to return to the order, for example if they lack some data or do not want to complete the request on their mobile phone. The merchant can shorten this period if necessary in the transaction init (typically for fast-moving goods - food).
Most customers complete the request in tens of seconds, they only authorise the order with an SMS code sent by Skip Pay.

## Approval, denial or expiration of the request

After approval or denial of the Request, the customer is redirected from the Skip Pay environment via the payment gateway back to the e-shop. In case of denial, offer the customer another payment method. _**In case of approval, the transaction will go to state 4 - "Payment confirmed"**_ and the merchant begins to deal with the logistics of the shipment - personal collection, delivery to the carrier, or in case of virtual goods/services direct delivery. The approval of the receivable by Skip Pay is a promise of future payment to the Merchant if the logistical status of the order is announced.
The result may also be **non-completion of the Request** if the customer does not complete (leave) the order. In this case _**the transaction at the payment gateway will go to status 3**_ (_**"Payment cancelled"**_ if the customer has cancelled the processing of the Request in Skip Pay and returned to the e-shop), _**or 6**_ (_**"Payment declined"**_ if the customer has left Skip Pay entirely and the Request has expired after the time limit). If the customer cancels the Request processing, they are redirected to the e-shop. If the customer does not return to the e-shop before the end of the transaction life, the merchant will find out the current status of the transaction using the `payment/status` function after the transaction life expires.

## Transfer of logistics status

Subsequently, the merchant must pass to the payment gateway information about the removal or delivery of the purchase to the customer using the [`mallpay/logistics`](Methods-for-Skip-Pay#mallpay-logistics-operation) function. The call also includes the identification of items from the shopping cart. If the merchant delivers only a part of the purchase, in the logistics call they identify the items that were actually sent or delivered to the customer. The merchant can pass on logistics information either at the time of dispatch, or upon delivery. This information is anchored in the contractual settings. _**Upon successful transmission of shipping or delivery information, the transaction goes into state 7 - "Waiting for settlement".**_ 
The merchant can also enter the logistics information status manually in the [ČSOB POS Merchant](https://posman.csob.cz/posmerchant/). The merchant chooses from two options: “delivered” or “sent” (depending on the contractual settings with Skip Pay depending on its logistics capabilities and tracking of shipments from carriers). The payment gateway then passes this information on to the Skip Pay. The merchant can also edit the order directly in the Skip Pay backoffice system and record the logistics status (“delivered” / “sent”). All options (API, POS Merchant and Skip Pay merchant backoffice) are equal.

_**Once the transaction has been paid by Skip Pay and the amount of the transaction is ready to be transferred to the merchant's account, the transaction goes to status 8 - "Payment settled".**_

## Transaction states for Skip Pay payment method

[[img/en_CZ/states-skip-pay-en.png | height=600px]]

## Cancellation of the request (order)

The merchant can cancel the Skip Pay request only when the customer changes something in their order (number of goods, mode of transport) or usually if they find that the items in the order are not/will not be held in stock (stock unavailability). The merchant must send the order cancellation request before sending the logistics status. The cancellation is done using the [`mallpay/cancel`](Methods-for-Skip-Pay#mallpay-cancel-operation) function on eAPI and the merchant will state the mandatory reasons for the cancellation. (see technical specification).

## Returns and complaints

* The customer withdraws from the contract within the statutory period for part of the purchase
* The customer withdraws from the contract within the statutory period for the entire purchase
* The customer advertises the goods as part of his purchase
* The customer claims the goods as a whole

Returns and complaints are made by the merchant by passing this information to Skip Pay via the payment gateway and its so-called Refund payment functionality. The merchant calls [`mallpay/refund`](Methods-for-Skip-Pay#mallpay-refund-operation) for a partial or full return.

# Privacy and GDPR

For orders with a valid Skip Pay payment, both the merchant and the Skip Pay s.r.o. are customer data controllers. The customer agrees with the terms and conditions of the merchant's GTC, ideally containing information about the Skip Pay payment. Skip Pay s.r.o. does not in any way interfere with the right to withdraw from the Purchase Agreement or other agreements between the customer and the e-shop.

* The customer agrees to the terms and conditions of the merchant's GTC, ideally containing information about the Skip Pay payment.
* We recommend merchants to show customers the GTC and the Information Memorandum of the Skip Pay payment in the cart according to their possibilities, either directly when selecting the payment method in the cart, or when confirming and completing the order in the merchant's cart. Ideally, therefore, incorporate the terms of service into your GTC and link to them with a URL.
* Consent is optional information in a technical call; if the merchant does not give us client’s consent, the Skip Pay payment gateway invokes the request for "direct" customer consent here.

Link to GTC - business conditions -> [[https://skippay.cz/vseobecne-obchodni-podminky](https://skippay.cz/vseobecne-obchodni-podminky)](https://mallpay.cz/vseobecne-obchodni-podminky](https://mallpay.cz/vseobecne-obchodni-podminky))

Link to Information Memorandum -> [https://skippay.cz/informacni-memorandum](https://skippay.cz/informacni-memorandum)


### Client and Purchase Data

Skip Pay payment requires the transfer of the following customer information and purchase from the e-shop.
The merchant passes:

_**Customer information**_
* Name and surname
* E-mail
* Telephone number

_**Information about order**_
* Order Number
* Total price including VAT
* Total VAT broken down by rates
* Address (delivery and/or invoicing, at least invoicing adress is mandatory)
* Earth
* City/Town
* Street
* House number, postcode
* Address type

_**Purchase information - for each item**_
* Code
* Item name
* Total price per item
* VAT from the total price

## How to communicate Skip Pay effectively on your e-shop?

The offer and display of available payments at merchants is different and variable. The Skip Pay payment can only be displayed as text by the name of the payment (Skip Pay), the logo or, for example, the sales claim of the payment "Buy now, pay in 14 days", "I will pay within 14 days", "I will check it out and I will pay within 14 days", etc. Always consult us about a specific claim in advance. After the integration of the Skip Pay payment, we recommend merchants to promote the service in product detail, payment methods and also on the merchant's homepage. Ideally, create a microsite about the payment on your website, where the service is described in more detail. We will be happy to help you create the site, contact us at marketing@skippay.cz.

# What to look out for during implementation or differences between Skip Pay and card transactions

Thanks to the integration of Skip Pay into the ČSOB payment gateway, the differences between card payment and a payment by deferred payment are minimal. From a technical point of view, the merchant must transfer more data. From a process point of view, it is then necessary to count on longer deadlines for processing the payment.

Differences between Skip Pay and card transaction:
* Transaction initiation using the [`mallpay/init`](Methods-for-Skip-Pay#mallpay-init-operation) function requires the transfer of customer and purchase information;
* The transaction can have a lifespan of up to 12 hours (card 30 minutes) and can be cancelled in progress using the [`mallpay/cancel`](Methods-for-Skip-Pay#mallpay-cancel-operation) function (not possible for cards);
* It is necessary to send information about delivery or dispatch of the purchase using the [`mallpay/logistics`](Methods-for-Skip-Pay#mallpay-logistics-operation) function or by entering in [ČSOB POS Merchant](https://posman.csob.cz/posmerchant/). Without delivery / dispatch information, the transaction will not be reimbursed!
* In the functions: [`mallpay/logistics`](Methods-for-Skip-Pay#mallpay-logistics-operation) and [`mallpay/refund`](Methods-for-Skip-Pay#mallpay-refund-operation) it is necessary to identify the purchase items that were included in the transaction initiation function: [`mallpay/init`](Methods-for-Skip-Pay#mallpay-init-operation;
* Skip Pay has an impact on credit note invoicing processes (see document requirements);
* The refund of a purchase paid by the Skip Pay payment method is in no case allowed to be returned by any method other than by entering the transaction refund using the [`mallpay/refund`](Methods-for-Skip-Pay#mallpay-refund-operation) function of the payment gateway, or to [ČSOB POS Merchant](https://posman.csob.cz/posmerchant/);
* Payments of the transactions (claims) are credited to the merchant's account one to two days later than payments from payment cards. Payments are in full amount, fees are not automatically deducted. The Skip Pay fees are invoiced once a month and the merchant pays the invoice by regular bank transfer;
* If you bind "order payment" to state 7 in your integration (because you use automatic card transactions and transactions transitions from state 2 directly to state 7), note that the state relevant for Skip Pay is state 4 "Payment confirmed" (i.e. same as in the case of manual card transactions).

# Testing and integration

After completing the integration of the payment gateway card functions into the e-shop and performing integration tests, continue by integrating Skip Pay-specific functions:
1. [`mallpay/init`](Methods-for-Skip-Pay#mallpay-init-operation)  for a Skip Pay payment request initiation
1. [`mallpay/logistics`](Methods-for-Skip-Pay#mallpay-logistics-operation) to pass on information about dispatching or delivering a purchase
1. [`mallpay/cancel`](Methods-for-Skip-Pay#mallpay-cancel-operation) for the ability to cancel a Skip Pay payment in progress (before passing dispatch or delivery information)
1. [`mallpay/refund`](Methods-for-Skip-Pay#mallpay-refund-operation) for refund including fulfilment of refund reason parameters

You can test the integration in the payment gateway (iGate) integration environment. The processing of test transactions does not take place directly in the Skip Pay system, but in the test simulator at the payment gateway, where for each test transaction you can choose how the transaction should turn out (approval of the Request, denial, customer return to the e-shop). Please test your integration on all these results and create and expire at least one test transaction (in this case you can set the minimum value of `ttlsec` in the [`mallpay/init`](Methods-for-Skip-Pay#mallpay-init-operation)) call.