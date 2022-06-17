Buying on a consumer loan in an e-shop is already commonplace. However, the customer is usually dependent on the offer of one particular lender. The customer does not have to trust this provider or is not sure about the benefits of the offer. Therefore, in cooperation with the [Ušetřeno.cz](https://www.usetreno.cz) portal. We have created a new method of payment NEJsplátka loan which compares the offers of credit companies directly during the payment in the e-shop. Moreover, NEJsplátka loan allows the customer to obtain a loan online.

This new payment option is also very easy to integrate into the e-shop, as it is fully integrated into the payment process at the ČSOB payment gateway. As soon as the customer obtains an online loan, the ČSOB payment gateway guarantees the merchant a payment of the purchase amount. In addition, the goods can (as in the case of payment cards) be dispatched immediately. Transaction reimbursements, statements and refunds work in the same way as other payment methods.

NEJsplátka loan is a payment for the purchase of natural persons / natural persons of entrepreneurs (for private purposes) by comparing loans connected to the [Ušetřeno.cz](https://www.usetreno.cz) portal. The customer thus has a unique opportunity to choose from the offer of the lending provider who will pay for their purchase in your e-shop with a loan. Connected lenders allow you to arrange a loan fully online, so everything can be done quickly. During the comparison and subsequent processing of the loan application, you will be continuously informed about the current state of events.
After selecting the payment method NEJsplátka loan in your e-shop, the customer enters directly into the environment [Ušetřeno.cz](https://www.usetreno.cz), the payment gateway in the background ensures the transfer of the necessary information to process the payment and subsequent settlement of the payment similarly as this is the case, for example, with payment cards. The processed payment will thus appear on the same statement as other payments made through the payment gateway.

## NEJsplátka loan: Advantages of implementing 
As the customer has the option to choose a loan provider directly during the purchase process, the customer does not have to interrupt the purchase process and process the loan elsewhere if the loan provider (if any) currently offered by the e-shop does not suit him for various reasons. Thanks to this, we expect an increase in the share of the use of purchase in instalments. Along with a larger offer of lenders, we expect an increase in the conversion ratio to a successfully completed purchase, because in the event that a customer is rejected by one provider, he still has the opportunity to try the application under the offer [Ušetřeno.cz](https: //www.usetreno.cz) elsewhere.
You do not pay anything for using NEJsplátka loan payment method, the service is free of charge, on the contrary, it can be a source of earnings for you in the form of a commission for agreed loans.

## NEJsplátka loan: Method of integrating into the e-shop via the ČSOB payment gateway
If you want to offer your customers NEJsplátka loan directly in the e-shop, you need to implement several new [API functions for handling NEJsplátka loan](Methods-for-NEJsplátka-loan). Implementation of this payment method is not complicated - all communication between the e-shop and the payment gateway continues through eAPI (NEJsplátka loan is supported in version 1.9). As a merchant, you do not have to communicate with [Ušetřeno.cz](https://www.usetreno.cz) or individual lenders, the payment gateway will ensure all communication. During the transaction, you will be informed about its status and after the transaction, it will notify you of its result and your e-shop will complete the client service.

## Transaction reimbursements
The settlement of transactions itself takes place in the same way as for payment cards and you will find the transaction on the same account statement. From the moment the loan is approved, the funds are guaranteed, which means you can ship the goods immediately. You will receive the amount (of the transaction) paid after the delivery of goods to the customer.

## How NEJsplátka loan works from the point of view of the e-shop
The customer inserts the required goods/services into the shopping cart of your e-shop and, when completing the purchase, chooses NEJsplátka loan payment method in the e-shop. Subsequently, the e-shop calls the payment gateway, which returns the parameters for redirecting the customer to the [Ušetřeno.cz](https://www.usetreno.cz) environment. By providing the payment gateway with the customer information needed to process the loan application, you can simplify and speed up the loan process.

In [Ušetřeno.cz](https://www.usetreno.cz) portal, the customer selects the lender and handles the loan. During the process, you are informed about current events by means of states and microstates of the transaction.

As soon as the loan is approved and the contract is signed with the selected lender, the payment gateway will provide you with a guarantee of the payment of the customer's order. This order is conditional on the delivery of the order to the client. This moment is the moment to start the delivery of the order. As soon as the order is delivered to the customer, you inform the payment gateway (call [`loan/logistics`](Methods-for-NEJsplátka-loan#loan-logistics-operation)) and you will receive the money in the account the next working day. The goods must be delivered within 14 days, otherwise, we will cancel the payment.

Any refunds are made to the client's credit account. As with other payment methods, refunds are settled through the payment gateway. The refund can be entered via eAPI or manually in [ČSOB POS Merchant](https://posman.csob.cz/posmerchant/). You can send multiple refunds for one transaction, however, always only up to the amount of the original transaction.

The logo of the NEJsplátka loan payment method for placement in the e-shop and the rules of presentation of the NEJsplátka loan payment method in your e-shop can be found [here](Payment-method-presentation).

## FAQ

### How long will it take to get paid?
The loan should be processed within approximately 30 minutes and then it will depend on the delivery speed of the order to the customer. After confirming the order delivery to the customer, you will receive money to your account the next day.
For example, in cases where the lender will verify the customer's receipt, the processing time may be longer than 30 minutes. The technical limit is 30 days. During this period, which may be too long for many types of goods, you can cancel the transaction using the [`loan/cancel`](Methods-for-NEJsplátka-loan#loan-cancel-operation) function.

### Why is the order reimbursed first after the delivery of the goods?
Lenders do not want to finance a purchase that the customer does not yet have in hand, thus eliminating possible refunds in the event of non-delivery or non-collection of the order.

### What if I don't deliver the order?
Send the transaction cancellation ([`loan/cancel`](Methods-for-NEJsplátka-loan#loan-cancel-operation)) to the payment gateway. The transaction may expire after thirty days.

### Do I need a credit intermediary license?
No, the credit intermediary is Ušetřeno Finanční Služby, a.s., the e-shop does not need any license.

### Can I use this payment method as a tied agent of a lender?
Yes, unless your contractual relationship with your current lender prevents you from doing so. NEJsplátka loan can be a complementary payment method to the already offered instalment purchase in your e-shop for cases in which the customer wants to take a loan from another lender.

###  How is the order of loan offers established on the portal?
The primary order is according to the total overpayment for the selected maturity. The customer can change the order according to other available attributes, such as the amount of the instalment or the speed of processing.