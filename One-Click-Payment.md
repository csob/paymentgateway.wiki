### How to initiate One Click Payment and what is it actually good for

Your returning customers can pay on "one click". When making the first payment, the customer agrees to have her/his card saved on the payment gateway (usually in a form of a checkbox that says "save my card for next purchases"). This transaction is a standard payment transaction (customer is redirected to the gateway, enters card details, completes the 3D-Secure authentication and the transaction is then authorised) and will be stored by the payment gateway as *template for one click payments*. The subsequent transactions are way easier to pay - the customer just selects the "saved card" as payment option and the shop system executes the transaction call to the payment gateway - on the background, using the *template for one click payment*, without redirecting the customer to the gateway. As soon as the transaction is authorised, the customer is informed about successful payment in the last step of the merchant's checkout. 

### Difference between the One Click Payment and card remembered on the gateway

The one click payment is processed without the need for the customer to enter CVC and pass 3D-Secure authentication again. Customer does not leave the shop. On the other hand the transaction with remembered card is processed on the gateway. It only simplifies payments for customers by showing them cards they used in previous purchases on the gateway. There is no need to enter the card number and expiration date again, but the CVC needs to be entered and 3D-Secure authentication needs to be completed. 

The second key difference is contractual. While the option of remembered cards is active automatically for all merchants, one click payment is activated by ČSOB on a case-by-case basis. 

### Best practices for One Click Payments

1. **Always get the customer's consent with the repeated "one click" payment before the transaction, not afterwards.** 
In order to establish the one click payment for the customer, you need to tell this to the gateway when initiating the payment. And there is one more reason. Your client's focus on shopping with you is stronger before the payment than after the payment (when everything is done).

2. **Explain the customer value of one click payment** and explain that card data is saved with the bank, not your shop. Always tailor this explanation. Value of fast one click payment is different for quick food delivery than when selling computers. 

3. **Use one click payments actively on mobile webs and in apps.** The value of the one click payment in the mobile channel is even higher than on desktop. It is the most convenient payment on the mobile and solves one of the largest problems of m-commerce - cumbersome payments. 

4. **When one click payment is not authorised, explain the situation and offer alternative.** Should the transaction fail, keep the customer in the loop. Explain what happened and what the causes might be. Offer an alternative payment - one of them is a standard card payment (redirect to the gateway, use a new card).

### Merchant duties for One Click Payment execution

When starting the one click payment (i.e. creating the *template for one click payment*), the merchant needs to obtain customer's consent (usually in a form of a checkbox that says "save my card for next purchases"). You also need to secure your shop, i.e. use SSL for all communication between the customer and the shop (not only on the checkout pages).

### When does the ability to use the template for One Click Payment end, or is cancelled?

Your customer can not cancel the one click payment (i.e. recall the consent) on merchant's e-shop pages. However, the customer can ask her/his card issuer to stop any future "one click" transactions from your shop. Apart from the situation when the card expires, there are also other cases that result in the inability to execute further recurring transactions.

1. The original transaction (*template for one click payment*) has not been completely authorised, cleared and settled (e.g. customer initiated recurring payment, but the transaction was later refunded as she/he returned the goods).

2. No transaction based on the *template for one click payment* has been performed in the past 12 months.

3. The original transaction (*template for one click payment*) or any other following transaction is subject to a chargeback or other dispute initiated by the customer's card issuer.

4. The cardholder asked his/her card issuer not to honour any future payments initiated by the merchant without direct entry of card details on the payment gateway.

### One Click Payment & MasterPass 

The original transaction can not be completed using MasterPass wallet. The customer has to enter the card number, including the CVC code, on the payment gateway. 