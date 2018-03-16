Payment buttons offer a convenient payment for ČSOB and Poštovní spořitelna bank customers. Contrary to the standard wire transfer, this payment method offers real-time payment guarantee (similar as cards) independent from the time of day or weekend. Merchant receives payment confirmation in the response from the payment gateway and can e.g. ship the goods immediately. Payment settlement follows then in the morning of the next bank day.

Adding payment button support to your existing ČSOB eAPI implementation is very easy. Any pre-eAPI 1.7 implementation is a valuable stepping stone:

1. The payment lifecycle is still the same. There has been no change since eAPI 1.0 and payment buttons have the same lifecycle as card payments. In case you currently use ČSOB Payment button as part of the PaySec system, you can now remove the PaySec API from your system and use only eAPI.
1. Transaction settlement and statements are identical for payment button and card transactions. 
1. If you prefer no implementation at all, your customers can still use payment buttons. We will offer them selection of payment methods after they are redirected to the payment gateway. 
1. The most convenient payment using the buttons is directly from your e-shop. Customers will "skip" the payment gateway and go directly to their internet banking to confirm the payment. For existing eAPI integrations - just use what you already have and add one new call (`/payment/button`) as described in the [eAPI specs](eAPI-v1.7-EN#payment-button-operation).

### How to pay using a payment button (on the payment gateway) 

Your customer is redirected to the payment gateway (as for any other payment) and selects the button as preferred payment method on the gateway. Clicking the payment button redirects the customer to her/his ČSOB / Poštovní spořitelna internet banking. Sign-in (using standard credentials, SMS key or [ČSOB Smart key app](https://www.csob.cz/portal/lide/produkty/internetove-a-mobilni-bankovnictvi/csob-smart-klic)). Upon successful sign-in, the internet banking systems allows only for one operation - confirmation of the payment. It is neither possible to change the payment data (except for adding e.g. a note), nor to perform any other actions in the internet banking. Upon payment confirmation, the customer returns back to the payment gateway. Meanwhile, the payment is processed on the background and the merchant receives the result of the payment as soon as the customer returns to the shop. Should the payment fail (i.e. due to insufficient funds), we offer alternative payment methods on the gateway (instead of a direct return to the shop). 

### How to pay using a payment button (direct e-shop integration) 

Direct integration offers faster and more convenient way to pay. The payment confirmation itself is the same as described above, however there is just one redirect - from the shop directly to the internet banking. The payment gateway is not visible for the customer, acting only as an intermediary and communicating only to the shop and banking backends. To use this direct link, you will need to implement new `/payment/button` API method ([as described in the eAPI specs](eAPI-v1.7-EN#payment-button-operation)). The necessary payment button assets ("button images") are available [here](Acceptance-Marks-of-payment-methods-&-card-associations).

### Mobile payment button in the ČSOB and Poštovní spořitelna SmartBanking Apps

Users of ČSOB and Poštovní spořitelna SmartBanking apps have payment button payments a bit easier. When shopping on a smartphone or tablet, the transaction can be confirmed (authorised) by the customer in the SmartBanking application. Payment gateway recognises the mobile device and offers payment confirmation either in Internet Banking or in the SmartBanking App. The payment process for you (as an e-shop) don't change, the mobile payment process is fully managed by the gateway.

### Payment settlement and statements

Payment button transactions are settled to your merchant account once a day, usually in the morning of the next bank day. Transactions will be included in one statement (alongside the credit card transactions). Pairing and internal reconciliation of payments in your e-shop can, therefore, use the very same logic for cards and payment buttons.

### Refunds

Refunds are settled to the current account used by the customer for the payment. You shall not transfer the refund back to the customer's account using a standard wire transfer - use the refund function `/payment/refund` of the eAPI (or manually in POS Merchant system). Refunds work in the same way as for cards - you can send multiple refunds for one payment, however the sum of refunds may never exceed the value of the original payment.