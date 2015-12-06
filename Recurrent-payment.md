### How to you recurrent payment and what is it actually good for

Your returning customers can pay on "one click" with recurrent payment. When making the first payment, the customer agrees to have her/his card saved on the payment gateway (usually in a form of a checkbox that says "save my card for next purchases"). This transaction is a standard payment transaction (customer is redirected to the gateway, enters card details, completes the 3D-Secure authentication and the transaction is then authorised) and will be stored by the payment gateway as *template for recurrent payment*. The subsequent transactions are way easier to pay - the customer just selects the "saved card" as payment option and the shop system executes the transaction call to the payment gateway - using the *template for recurrent payment*, without redirecting the customer. As soon as the transaction is authorised, the customer is informed about successful payment in the last step of the merchant's checkout. 

### Difference between the recurrent payment and card remembered on the gateway

The recurring payment is processed without the need for the customer to enter CVC and pass 3D-Secure authentication again. Customer does not leave the shop. On the other hand the transaction with remembered card is processed on the gateway. It only simplifies payments for customers by showing them cards they used in previous purchases on the gateway. There is no need to enter the card number and expiration date again, but the CVC needs to be entered and 3D-Secure authentication needs to be completed. 

The second key difference is contractual. While the option of remembered cards is active automatically for all merchants, the recurrent payment is activated by ČSOB on a case-by-case basis. 

### Best practices for recurrent payments

1. **Always get the customer's consent with the recurrent payment before the transaction, not afterwards.** 
In order to establish the recurrent payment for the customer, you need to tell this to the gateway when initiating the payment. And there is one more reason. Your client's focus on shopping with you is stronger before the payment than after the payment (when everything is done).

2. **Explain the customer value of the recurrent payment** and explain that card data is saved with the bank, not your shop. Always tailor this explanation. Value of recurrent payment is different for quick food delivery than when selling computers. 

3. **Use recurrent payment actively on mobile webs and in apps.** The value of the recurrent payment in the mobile channel is even higher than on desktop. "One click payment" is the most convenient payment on the mobile and solves one of the largest problems of m-commerce - cumbersome payments. 

4. **When the recurrent payment is not authorised, explain the situation and offer alternative.** Should the transaction not be authorised, keep the customer in the loop. Explain what happened and what the causes might be. Offer an alternative payment - one of them is a standard card payment (redirect to the gateway, use a new card).

### Merchant duties for recurrent payment execution

When starting the recurrent payment (i.e. creating the *template for recurrent payment*), the merchant needs to obtain customer consent (usually in a form of a checkbox that says "save my card for next purchases"). You also need to secure your shop, i.e. use SSL for all communication between the customer and the shop (not only on the checkout pages).

### When does the ability to call recurrent payments end, or is cancelled?

Your customer can not cancel the recurring payment (i.e. recall the consent) on merchant's e-shop pages. However, the customer can ask her/his card issuer to stop the recurring. Apart from the situation when the card expires, there are also other cases that result in the inability to execute further recurring transactions.

1. The original transaction (*template for recurrent payment*) has not been completely authorised, cleared and settled (e.g. customer initiated recurring payment, but the transaction was later refunded as she/he returned the goods).

2. No transaction based on the *template for recurrent payment* has been performed in the past 12 months.

3. The original transaction (*template for recurrent payment*) or any other following transaction is subject to a chargeback or other dispute initiated by the customer's card issuer.

4. The cardholder asked his/her card issuer not to honour any recurrent payments initiated by the merchant.